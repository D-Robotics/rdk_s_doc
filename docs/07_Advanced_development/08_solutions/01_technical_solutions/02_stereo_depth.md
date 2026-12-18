---
sidebar_position: 2
title: "双目深度"
description: "以 RDK S100 三进程示例说明双目测距、相机接入与标定、BPU 模型选择，以及在浏览器查看实时深度与点云的方法，并说明 S600 的适配边界。"
toc_max_heading_level: 4
---

# 双目深度

## 概述

双目相机从两个位置拍摄同一场景。两颗镜头的间距称为**基线**；同一个物体在左右图像中的横向位置差称为**视差**，按左图横坐标减右图横坐标计算（`d = xL − xR`），物体离相机越近，正视差通常越大。双目深度示例利用视差估计物体的深度，不需要惯性测量单元（IMU）的数据，也不需要主动投射测距光束。浏览器可以显示左右相机画面、用颜色表示远近的深度图，以及从不同角度观察的三维点云。

验证基线是 RDK S100、5.3.0 镜像、[瞰瞰（KK）5MP 双目模组](../../06_multimedia_development/01_multimedia_api/sensor_bringup/03_bringup/02_hbn/02_serdes/03_max_stereo_camera.md) 和 S100 版 StereoNet V2.4 模型，本文的命令、性能数据与验收结论均来自这一组合。S600 的模型和相机配置不同，需改用 416×640 模型与 640×416 校正表，这些结果不能直接搬到 S600。

## 方案详解

双目模组送到板上的不是距离，而是同一场景的两路图像。硬件决定从哪两个位置、按什么节奏拍摄；软件把左右画面配成一对，比较同一物体在两张图里的位置，再把位置差换算成深度。

### 2.1 硬件方案

#### 2.1.1 SerDes 双目相机模组与开发板连接

本方案采用瞰瞰 5MP SerDes 双目相机模组。左右两颗 OG05D1S 共用模组内的一颗 MAX9295D 加串器。连接 RDK S100 或 RDK S600 时，将模组通过一根配套同轴线接到对应相机扩展板的 **GMSL 接口**，不需要为左右相机分别接线。

![SerDes 双目连接：模组内两颗传感器经 MAX9295D 加串，通过一根 GMSL2 同轴线接到扩展板的 MAX96712，再经 MIPI CSI-2 进入开发板视频输入](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-serdes-connection.svg)

SerDes 指配对使用的加串器和解串器：模组端的 MAX9295D 将两路图像送上同一条 GMSL2 链路，扩展板上的 MAX96712 解串器接收图像，再通过 MIPI CSI-2 送入开发板的视频输入模块（VIN）。左右图像使用不同的虚拟通道，因此板卡可以在同一条链路上区分左右目。

接线前请按实际扩展板核对接口图：[S100 相机扩展板](../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/01_rdk_camera_expansion_board.md)、[S100 十二通道相机扩展板](../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/02_rdk_camera_expansion_board_12l.md) 或 [S600 相机扩展板](../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/03_rdk_s600_camera_expansion_board.md)。示意图只描述信号连接关系，不代表实际端口排布；三种扩展板的 GMSL 接口位置不同，以对应手册为准。

#### 2.1.2 基于 LPWM 的双目帧同步

拍摄运动物体时，如果一颗相机拍得晚，物体自身的运动也会表现为位置差。为使两颗传感器按同一节奏拍摄，除了从模组向板卡传图，还要**从板卡向模组传触发信号**。下图与 2.1.1 的连接图布局相同，只画出反方向的触发路径：S100 的 LPWM 通道输出脉冲，经板级连线进入扩展板的 MAX96712，再沿同一根同轴线送到模组的 MAX9295D，由加串器分发到两颗传感器的帧同步输入（FSIN）。

![触发路径：与上图同一布局，LPWM 经板级连线、解串器、同轴线和加串器到达两颗传感器的 FSIN](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-trigger-sync.svg)

触发与图像共用一根同轴线：图像从模组送往板卡，触发脉冲沿相反方向送到模组，由加串器分发给两颗传感器。示例的触发参数与核对方法见 [双路图像采集与预处理](#222-采集进程双路图像采集与预处理)。

### 2.2 软件方案

相机接入 S100 后，软件先采集左右目图像，经过极线校正和帧配对，得到可送入模型的一对图像。板上的神经网络加速器（BPU）运行 StereoNet，软件根据模型输出恢复视差，再结合相机标定参数换算出深度。用户可以在浏览器中查看深度伪彩图和三维点云，也可以查询某个像素的深度。

#### 2.2.1 软件总体架构与数据流

本示例由采集、推理和渲染三个独立进程组成。采集进程同时向另外两个进程提供数据：推理需要左右图来估计视差，渲染不仅需要视差，还需要相机参数来换算深度、需要左目图像为点云着色。

![三进程架构：采集向推理提供图像对、向渲染提供图像和参数；推理向渲染提供浮点视差](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-process-arch.svg)

| 交接 | 传递内容 | 下游用途 |
|---|---|---|
| 采集 → 推理 | 已校正、已配对的左右目图像 | 比较同一点在两张图中的位置，估计视差 |
| 推理 → 渲染 | 浮点视差图，单位为像素 | 结合焦距与基线换算深度 |
| 采集 → 渲染 | 左右相机图像、校正后的内参和基线 | 显示相机画面、计算三维坐标、给点云着色 |

图像和视差存放在 hbmem 共享内存池中。每发布一帧，写入方通过 ZeroMQ（ZMQ）发送帧引用，告诉下游去哪个池的哪个槽位读取，而不把像素装进消息。共享内存避免了通过消息重复传输整帧，但不是全程零拷贝：采集写入共享池、推理填充 BPU 输入张量、渲染读入本地缓冲时仍有拷贝。

<details>
<summary>接口速查：共享内存池、消息通道与读写进程</summary>

| 数据 | 写入方 | 读取方 | 传递方式 |
|---|---|---|---|
| 左右目 NV12 图像 | 采集 | 推理、渲染 | 像素放在池 0、1，`left`、`right` 通道发送帧引用 |
| 浮点视差图 | 推理 | 渲染 | 视差放在池 2，`disp` 通道发送帧引用 |
| 池描述、校正后的内参和基线 | 采集、推理 | 各订阅进程 | `cam_meta` 发布相机池描述与参数，`stn_meta` 发布视差池描述；周期约 1 秒 |

</details>

#### 2.2.2 采集进程：双路图像采集与预处理

**双路采集。** `cam_app` 是采集程序，此处使用 S100 构建产物。它为左右目分别配置视频输入（VIN）、图像信号处理器（ISP）、降噪模块（YNR）和金字塔模块（PYM），从两路 PYM 输出中各取一帧全分辨率 NV12 图像（亮度 Y 与交错色度 UV）。

**极线校正。** 受镜头畸变和安装角度影响，同一点在原始左右图中不一定落在同一行。采集进程用 CPU 按左右目各自的标定映射表重新采样，在校正的同时生成宽 640、高 352 像素的图像。校正后，模型可以沿同一行寻找对应点。本示例不使用板上的 GDC（几何畸变校正）硬件模块。

**帧配对。** 硬件触发决定何时拍摄，但左右帧分别进入各自的缓冲队列。采集进程按 PYM 帧信息中的 `info.timestamps` 选取时间差在容差内的一对帧，不使用触发时刻字段 `trig_tv`，也不要求两颗传感器的原始帧号相等。它把选中的左右帧写入各自的共享内存池，并发布带相同序号的帧引用，下游据此读取一对已校正、已配对的 640×352 NV12 图像。该时间戳是帧进入软件流水线的时刻，不是传感器的物理曝光时刻；与其它传感器融合时，应另行建立共同时钟。

<details>
<summary>触发配置与同步验证</summary>

触发参数由模组的 sensor 配置给出：`config_index` 置位 `B_TRIG_SHUTTER_SYNC`，`period=33333` 微秒，对应约 30 Hz。**随包配置当前是 `trigger_mode=0`（LPWM 走软件定时器），长时间运行会出现单侧停流**；需要连续采集时，把 `cam/sensor/og05d1sstd/` 下左右两份配置的 `trigger_mode` 改为 `1`（硬件触发）并重新编译 `cam_app`。换模组时以供应商配置为准。

触发是否对齐可以单独核对。相机接口管理器（CIM）会记录每帧的 `trig_tv`，即触发时刻。在 `trigger_mode=1` 的配置下做过一次 25 秒采样，按最近触发时刻匹配，左右差值的中位数和第 95 百分位数均为 0 ms。这个结果比较的是**触发记录**，不是对实际曝光起点的示波器测量，也不表示两路曝光时长、增益相同。

</details>

#### 2.2.3 推理进程：BPU 推理与视差恢复

`stereonet_app` 收到左右目的帧引用后，先核对序号，再从共享内存读取对应的图像对。它把每幅图的 Y、UV 平面分别填入模型的输入张量，在 BPU 上运行 S100 版 StereoNet V2.4。

BPU 输出的是候选视差及其权重。推理进程在 CPU 上将它们融合为一张 640×352 浮点视差图，写入视差池并发布帧引用。**推理进程的输出单位是像素，不是毫米。** 例如，某个有效点的视差为 20，表示同一点在左右校正图中的横坐标相差 20 像素。

<details>
<summary>S100 版 StereoNet V2.4 的输入输出张量与视差恢复公式</summary>

本例每幅输入图像宽 640 像素、高 352 像素。下表按模型的实际顺序列出张量维度。

| 张量 | 形状 | 内容 |
|---|---|---|
| 左右目各一份 Y 输入 | `1×352×640×1`，U8 | 亮度平面 |
| 左右目各一份 UV 输入 | `1×176×320×2`，U8 | 交错色度平面；与 Y 分别填入张量 |
| `disp`、`spx` | 各 `1×9×352×640`，分别为 S32、S16 | 九路候选视差和对应的融合权重 |
| `initdisp`、`initspx` | 各 `1×9×352×640`，分别为 S32、S16 | 可选的不确定度过滤；示例默认关闭 |

对这版模型，推理进程按各张量的量化参数还原数值，再对同一像素的九组视差和权重做乘加。两者空间尺寸相同，不需要插值。其他版本应先核对张量数量、尺寸和类型，不能仅凭模型文件名复用后处理。

```text
D(u,v) = Σ(i=0..8) disp[i](u,v) × spx[i](u,v)
```

</details>

#### 2.2.4 渲染进程：深度换算、展示与使用

`render_app` 根据推理进程发布的帧引用读取浮点视差图。它还从采集进程取得校正后的相机参数和左右目图像：参数用于把视差换算成深度，相机图像用于网页显示和点云着色。下图中，两个进程交接的是视差图，标定参数在渲染侧参与换算。

![推理与渲染进程的交接：stereonet_app 发布浮点视差图（像素），render_app 结合校正后的焦距与基线生成深度图（毫米）](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-depth-pipeline.svg)

**深度换算。** 对每个有效像素，渲染进程用校正后的焦距 `fx`（像素）、基线 `B_m`（米）和视差偏移 `doffs`（像素），将视差 `D`（像素）换算为沿相机光轴的深度 `Z_mm`（毫米）：

```text
Z_mm = 1000 × fx × B_m / (D + doffs)
```

沿用上一节的例子：当 `fx=212.26`、`B_m=0.05999`、`doffs=0` 时，20 像素的视差约对应 **637 毫米**的深度。非正视差对应深度 0，表示该像素没有有效深度。得到深度图后，渲染进程提供以下三种用法：

- **观察远近分布。** 渲染进程将远近映射为伪彩色，并把伪彩图和左右相机画面编码为 JPEG，通过 WebSocket 送到浏览器。用户可以对照相机画面，辨认深度图中的前景、背景和物体边缘。
- **查询像素深度。** 鼠标悬停在深度图上时，浏览器向渲染进程查询该位置最近一帧的深度，以米显示。读数来自毫米深度缓存，不是根据伪彩图的颜色反推的。
- **使用三维点云。** 对有效像素 `(u,v)`，渲染进程先将深度换算为米（`Z = Z_mm / 1000`），再用校正后的焦距和主点计算 `X=(u−cx)×Z/fx`、`Y=(v−cy)×Z/fy`。结合左目对应位置的颜色，即可生成带颜色的三维点并发送到浏览器。

如果下游应用需要**整幅毫米深度图**，应区分内部数据与对外接口：本版在渲染进程内部生成并缓存深度图，没有独立的整幅深度图发布端点。下游可读取已发布的浮点视差和相机参数自行换算，或为深度图增加发布接口。

## 示例程序使用

双目深度示例位于 **S100 板端的 `/app/stereonet_depth/`**，启动入口是该目录下的 **`run_all.sh`**。以下以 5.3.0 验证镜像和瞰瞰 5MP 双目模组为例。使用已部署的配套程序、模型和映射表时，无需编译或重新标定；S600 未按本节流程完成端到端验证。

### 1. 程序位置及目录结构

```text
/app/stereonet_depth/              # 示例工作目录（模型与校正表随包放在 model/）
├── Makefile                      # 编译入口（PLATFORM 由命令行传入）
├── run_all.sh                    # 启动整个示例
├── stop_all.sh                   # 停止示例
├── cam/  stereonet/  render/     # 三个进程的源码
│   └── render/web_viewer/web/index.html  # 与 render_app 配套的网页资源
├── ipc/  proto/  third_party/    # 公共通信代码与第三方依赖
├── tools/                        # 离线推理、订阅调试、生成校正表的脚本
├── model/                        # 运行时读取的模型与校正表
│   ├── dstereo_s100_320_640_352_v2.4.hbm    # S100 模型
│   ├── remap_left_640x352.f32               # 左目校正表
│   ├── remap_right_640x352.f32              # 右目校正表
│   └── stereo_model.json                    # 与校正表配套的内参和基线
├── cam_app                       # 编译产物：双路采集（S100 构建）
├── stereonet_app                 # 编译产物：BPU 推理
└── render_app                    # 编译产物：深度、点云及网页服务
```

这是配套示例的部署位置，不是标准镜像的预装清单。若板上没有示例目录，先从示例提供方取得程序或完整源码、网页资源及配套的模型和标定文件；仅下载模型不能运行示例。若拿到的是源码，先按 [编译](#2-编译) 一节生成可执行文件，再执行下面的启动命令。

### 2. 编译

拿到的是源码、或需要自行修改程序时，先编译再运行；板上已有三个可执行文件时跳过本节。源码目录按进程划分：`cam/`、`stereonet/`、`render/` 分别是三个进程的源码，`ipc/` 与 `proto/` 是三者共用的通信代码，`run_all.sh`、`stop_all.sh` 位于工程根目录。

板端需要 C/C++ 工具链、make、pkg-config、hobot 多媒体/相机/BPU 开发库、cJSON、OpenCV 4、ZeroMQ、Eigen3 和 Boost.System。工程自带 nanopb 运行时和生成好的消息代码，编译无需安装 `protoc`。

**产物名不含平台信息。** 三个可执行文件固定叫 `cam_app`、`stereonet_app` 和 `render_app`，同一套名字在 S100 和 S600 上都能出现。平台差异由 `PLATFORM` 决定：编译时它控制默认模型路径、BPU 核数与对齐方式、采集端的默认分辨率与校正表路径，所以 S100 必须用 `PLATFORM=S100` 编译。Makefile 默认按 S600 编译，省略 `PLATFORM` 不会报错，因此编译时请保留该参数。

```bash
cd /app/stereonet_depth || exit 1
make clean && make PLATFORM=S100 cam_app stereonet_app render_app
```

`build/` 目录不按平台分开，换平台编译或沿用其他板拷来的 `build/` 时必须先 `make clean`，否则会复用另一种平台的目标文件。执行不带目标的 `make` 会额外编译 `tools/` 下的 `stereo_offline` 和 `dump_sub`，调试时才需要。

编译成功后在当前目录得到上述三个可执行文件。编译日志第一行会打印 `PLATFORM=S100` 或 `PLATFORM=S600`，**这是判断产物属于哪个平台的依据**；文件名相同，不能混用。S100 构建默认加载 `dstereo_s100_320_640_352_v2.4.hbm`、使用 640×352 的校正表，S600 构建默认加载 S600 模型、使用 640×416 的校正表，混用会导致模型不兼容或深度结果错误。

接着确认 `render/web_viewer/web/index.html` 与工程内 `model/` 下的模型、校正表就位，再执行下一步启动。程序默认按**工程目录**（当前工作目录）查找这些文件，所以启动前必须先 `cd` 到工程目录。

### 3. 运行示例

确认双目模组已接到 S100 相机扩展板的 **GMSLA** 接口（`MIPI_RX4`、`link=0`）；若还没接线，先在断电状态下接好再上电。启动脚本会先停止同名示例进程。若已有实例正在运行，直接到主机浏览器打开 `http://板卡IP:8080/` 看画面，不要重复启动；尚未运行时，在**板端终端**执行：

```bash
export LD_LIBRARY_PATH="/usr/hobot/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
cd /app/stereonet_depth && bash ./run_all.sh
```

脚本先从板卡设备树识别平台；识别不出时会打印设备树的 `model` 内容并退出，不会默认按某个平台启动。判断完成后脚本等待约 15 秒，依次启动采集、推理和渲染进程。正常启动时，终端会列出：

```text
  [ok] cam_app
  [ok] stereonet_app
  [ok] render_app
```

`[ok]` 表示进程存在。现在到主机浏览器打开 `http://板卡IP:8080/`，按 [运行效果](#4-运行效果) 对照实机画面。如果出现 `[FAIL]` 或没有图像，先看 `/tmp/cam_app.log`、`/tmp/stereonet_app.log`、`/tmp/render_app.log` 中对应进程的报错。部分验证板另配有 `/app/run_pipeline.sh`，可在板端用 `bash /app/run_pipeline.sh` 启动；两个入口**任选其一**，不要依次执行。

<details>
<summary>首次部署、缺少文件或更换模组：相机、模型与标定参数</summary>

**相机配置。** 本例 S100 使用 GMSL 主机 `mipi=4` 和 `link=0`。样例的配置表中 `sensor=0` 为左目、`sensor=1` 为右目；启动时两项都要传，不能只传一路。S600 测试接线曾使用 `mipi=0`，不能把它照搬到这里。

**模型选择。** 首次运行请选 `dstereo_s100_320_640_352_v2.4.hbm`，目标架构为 `nash-e`，输出校正图必须是宽 640、高 352。更换模型时要同时核对目标板、输入尺寸、后处理支持的张量布局。不同版本的精度、量程和速度需要实测，不按版本号推定。`nash-p` 是 S600 的目标架构，两个平台的 HBM 模型不能互换。

**标定选择。** 标定描述这对镜头如何成像以及彼此的相对位置。使用者需要的是**与实际模组、左右顺序和输出尺寸相符的两张映射表，以及同一次校正得到的内参和基线**。按手头的材料选择一条路径：

| 手头已有的材料 | 下一步 |
|---|---|
| 这套模组配套的 640×352 映射表和参数 | 直接使用，**跳过标定**。本文启动命令里的数值只适用于验证用的这套模组 |
| 模组已标定，EEPROM 中有有效内参、畸变和左右外参 | 按模组供应商说明读取参数，核对畸变模型、平移单位、左右顺序，按目标尺寸生成映射表及校正后的内参。不需要再拍标定板；此样例不会因为接上相机就自动完成这一步 |
| 未标定、参数无效，或左右镜头的相对位置已改变 | 先走 [可选的离线标定流程](#可选的离线标定流程)，再回到这里。**从文件运行不要求把结果烧录回 EEPROM** |

映射文件的每个输出像素占两个交错排列的小端 `float32`（源图的 `x,y` 坐标）；640×352 时每个文件为 **1,802,240 字节**。这描述的是本示例的文件格式，不是说极线校正算法不能使用其他映射格式。

在板端检查程序和数据是否齐全。报“缺少”或字节数不符时先修正部署，不要启动：

```bash
(
  set -e
  cd /app/stereonet_depth
  for exe in cam_app stereonet_app render_app; do
    test -x "./$exe" || { echo "缺少可执行程序：$exe"; exit 1; }
  done
  test -r render/web_viewer/web/index.html || { echo '缺少网页资源'; exit 1; }
  cd model
  test -s dstereo_s100_320_640_352_v2.4.hbm || { echo '缺少 S100 模型'; exit 1; }
  for map in remap_left_640x352.f32 remap_right_640x352.f32; do
    test -r "$map" && test "$(wc -c < "$map")" -eq 1802240 || { echo "校正表缺失或尺寸不符：$map"; exit 1; }
  done
  echo '程序、网页、模型及校正表大小检查通过'
)
```

大小检查不能识别左右表互换，也不能判断表是否属于这套模组。验证模组的校正参数为 `fx=fy=212.26` 像素、`cx=320.58`、`cy=175.24` 像素、基线 `0.05999` 米。若使用自己的标定，下一步还要替换这些数值，不能只替换映射文件。

</details>

<details>
<summary>没有启动脚本或需要更换参数时：手动启动</summary>

在没有其他示例实例运行时，从工程目录执行以下命令。命令使用验证板的模型、标定数值和库路径；如使用其他模组，请替换为该模组的校正表、校正后的内参和基线。相邻命令间的三秒用于错开初始化，不是启动成功的判据。

不设置 `VP_REMAP_L/R` 时，采集程序按**编译平台**取默认校正表路径，并打印实际使用的文件：S100 构建取 `model/remap_*_640x352.f32`，S600 构建取 `model/remap_*_640x416.f32`；默认分辨率与主点同样随编译平台变化（S100 为 640×352、`cy=175.24`）。若不确定板上程序由哪个平台编译，请显式设置这些变量，或查看编译日志中的 `PLATFORM=` 与采集启动时打印的路径。

```bash
cd /app/stereonet_depth || exit 1
export LD_LIBRARY_PATH="/usr/hobot/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export VP_ISP=1 VP_SPLIT_HW=0 VP_W=640 VP_H=352
export VP_FX=212.26 VP_FY=212.26 VP_CX=320.58 VP_CY=175.24 VP_B=0.05999
export VP_REMAP_L=./model/remap_left_640x352.f32
export VP_REMAP_R=./model/remap_right_640x352.f32
mkdir -p /tmp/stereo
./cam_app -c "sensor=0 link=0 mipi=4" -c "sensor=1 link=0 mipi=4" > /tmp/cam_app.log 2>&1 &
sleep 3
./stereonet_app --model ./model/dstereo_s100_320_640_352_v2.4.hbm > /tmp/stereonet_app.log 2>&1 &
sleep 3
./render_app > /tmp/render_app.log 2>&1 &
```

保留此终端，在主机浏览器查看 [运行效果](#4-运行效果)。

</details>

### 4. 运行效果

在与板卡互通的主机浏览器中打开 `http://板卡IP:8080/`。例如，板卡地址为 `192.168.127.10` 时，访问 `http://192.168.127.10:8080/`。

![S100 双目深度示例的浏览器实机画面：左上为深度伪彩图，右上为点云，下排分别为左、右相机图像](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-depth-s100-web-result.png)

图中左侧显示连接状态 `Connected`，左上是深度伪彩图，右上是点云，下排从左到右分别是左、右相机画面。

点云图像支持交互：按住鼠标左键拖动可旋转视角，滚轮可放大缩小。

1. 确认页面能显示左右相机图像、深度伪彩图和点云。移动一个纹理清楚的物体，检查**相机图像和深度结果都随之更新**。HTTP 200 或一张静止画面只能说明页面已加载。
2. 把鼠标移动到深度图中的有效物体上，查看该像素的深度读数（米）。让物体靠近相机，该处深度应减小。无效像素不用于测距；此检查只验功能，不验绝对精度。
3. 判断“跑得正常”可看实测读数：三个进程约 30 fps，渲染约 5.6 万点/帧；`lat` 约 59 ms（采集时间戳到推理进程发布视差，不是 BPU 单次耗时），`lat_e2e` 约 67–68 ms（板端渲染完成前，不含网络与浏览器显示）。点数随场景和采样配置变化。

左侧「相机控制菜单」只调整显示，不改变采集与推理结果，可随时复位。展开「深度图像」和「点云图像」后可见以下控件：

![左侧相机控制菜单：深度图像与点云图像展开后的控件](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-web-sidebar.png)

各控件的作用：

| 分组 | 选项 | 作用 |
|---|---|---|
| 深度图像 | 映射模式 | `按深度均匀` 让远近线性分布；`按视差均匀` 在近处给出更细的颜色区分 |
| 深度图像 | 最大深度 | 伪彩色的量程上限，默认 3.0 m；超过该值的像素显示为最远端颜色 |
| 点云图像 | 着色模式 | 用左目颜色（相机真彩）、前向距离、高度或纯白给点上色 |
| 点云图像 | 点大小、最大深度 | 点的显示尺寸，以及只保留多大范围内的点 |
| 点云图像 | 采样步长、最大点数 | 每隔几个像素取一个点：2x 约 5.6 万点，1x 约 22.5 万点；步长越小越细，但更占带宽 |
| 点云图像 | 坐标系、显示地面网格 | 切换点云坐标轴方向（X 右、Y 下、Z 前，或 X 前、Y 左、Z 上），并叠加地面参考网格 |
| 左/右相机图像 | 开关 | 单独隐藏或显示对应相机画面 |

各组末尾的 `Reset` 用于恢复该组默认值；关闭某个分组的开关只影响显示，不会停止对应进程。

<details>
<summary>可选：读取输出数据（视差、深度、图像与点云）</summary>

| 要使用的数据 | 格式和单位 | 从哪里取得 |
|---|---|---|
| 左右相机图像 | 校正后的 640×352 NV12 | 板内共享池 0、1；网页接收编码后的 JPEG，不是原始 NV12 |
| 视差图 | 640×352 `float32`，像素 | 板内订阅 `ipc:///tmp/stereo/disp` 的帧引用，并根据 `stn_meta` 的池描述读取池 2 |
| 单像素深度 | 网页读数为米 | 在深度图上悬停；前端发送 `queryDepth`，渲染进程从最近一帧的毫米深度缓存返回 `hover_depth` |
| 整幅深度图 | 渲染进程内部的 640×352 `uint16`，毫米，0 为无效 | 本版没有独立的整幅深度图发布端点；自定义下游可由视差与内参计算，或另行实现发布 |
| 伪彩图、带颜色的点云 | JPEG、含 XYZ（米）及 RGB 的点云包 | 浏览器通过 WebSocket 接收，图像通道为 `/ws/image`，点云及控制通道为 `/ws` |

</details>

### 5. 停止示例

在**板端终端**执行停止脚本。脚本按进程名停止示例；若同机还有其他同名任务，请改用本次启动的 PID。

```bash
cd /app/stereonet_depth && bash ./stop_all.sh
```

等待三者退出后再重新启动。相机取帧超时时先保存日志，检查是否仍有进程占用设备；必要时按板卡操作规程停止业务并断电重启。一次停流不能单凭 `trigger_mode` 或网页状态判定根因。

### 可选的离线标定流程

**只在当前模组没有可用校正数据时执行。** 先停止深度示例。在板端新开终端，用与本模组配套的采集程序进入交互模式，输出到新目录。提前确认保存位置空间充足（25 个姿态、每目每姿态 3 张，约 0.76 GB）：

```bash
cd /app/stereonet_depth || exit 1
export LD_LIBRARY_PATH="/usr/hobot/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
unset VP_REMAP_L VP_REMAP_R VP_YUV_DUMP
export VP_ISP=1 VP_SPLIT_HW=0 VP_PROMPT=1 VP_BURST=3
VP_PGM_DIR=$(mktemp -d /tmp/stereo-calib.XXXXXX) || exit 1
export VP_PGM_DIR
printf '采集目录：%s\n' "$VP_PGM_DIR"
./cam_app -c "sensor=0 link=0 mipi=4" -c "sensor=1 link=0 mipi=4"
```

每次按提示摆好标定板，按回车后保持静止直到采集完成。覆盖正面、倾斜、滚转、四角及不同距离。将输出拷到主机：文件名中的 `p0`、`p1` 分别代表左右目；按同姿态、相近帧时间戳选取清晰的一对。将每对图像按**上左、下右**拼成一张 PNG，存入只含配对图的新目录，文件名依次用 `combine_000.png`、`combine_001.png` 等。每次标定用独立数据集，避免覆盖上次结果。

在主机上安装 [stereo_calib](https://github.com/D-Robotics/stereo_calib) 的依赖，从含 `calib.py` 的目录运行。以下假定拼接图放在 `./data/kk5m/raw`；6×6、55 mm 边长和 16.5 mm 净间距仅对应本例的 AprilGrid 标定板：

```bash
python3 calib.py --raw_dir=./data/kk5m/raw --board_type=aprilgrid \
  --row=6 --col=6 --tag_size=55 --tag_space=16.5 --model=fish
```

标定工具得到的是两眼内参、畸变、相对旋转和平移。**映射表是下一步的产物**，不是标定 JSON 本身。先检查标定结果和校正图：同一标记应在两幅图中接近同一行，画面中心、边缘都要检查。验证模组的鱼眼标定双目重投影误差为 0.979 像素，未达到标定工具的 0.5 像素阈值；这组参数用于演示，不能据此推算实测测距精度。

<details>
<summary>从鱼眼标定 JSON 生成本示例的两张映射表（主机）</summary>

在包含 `calib_fish.json` 的目录执行下面的 Python 代码，需要 NumPy 和带 `fisheye` 接口的 OpenCV。仅适用于本例的水平双目、同尺寸输入、四系数鱼眼模型，以及以毫米为单位的 `Trans`。其他 EEPROM 布局或畸变模型不能直接套用。代码按宽度缩放、垂直居中裁剪，生成新的 `maps_640x352` 目录；若目录已经存在则停止，不覆盖原表。

```python
import json
from pathlib import Path

import cv2
import numpy as np

cal = json.loads(Path("calib_fish.json").read_text())
left, right = cal["Left"], cal["Right"]
def camera(c):
    k = np.array([[c["Fx"], 0, c["Cx"]], [0, c["Fy"], c["Cy"]], [0, 0, 1]], dtype=float)
    return k, np.asarray(c["D"], dtype=float).reshape(4, 1)

k1, d1 = camera(left)
k2, d2 = camera(right)
src = (left["Width"], left["Height"])
assert src == (right["Width"], right["Height"]) == (2592, 1944)
r, t = np.asarray(cal["Rotate"], dtype=float), np.asarray(cal["Trans"], dtype=float).reshape(3, 1)
r1, r2, p1, p2, _ = cv2.fisheye.stereoRectify(
    k1, d1, k2, d2, src, r, t, flags=cv2.CALIB_ZERO_DISPARITY,
    newImageSize=src, balance=0.0, fov_scale=1.0)
w, h = 640, 352
s = w / src[0]
crop = np.array([[s, 0, 0], [0, s, -(src[1] * s - h) / 2], [0, 0, 1]])
out = Path("maps_640x352")
out.mkdir(exist_ok=False)
for eye, k, d, rect, proj in [("left", k1, d1, r1, p1), ("right", k2, d2, r2, p2)]:
    x, y = cv2.fisheye.initUndistortRectifyMap(k, d, rect, crop @ proj, (w, h), cv2.CV_32FC1)
    np.stack((x, y), axis=-1).astype("<f4").tofile(out / f"remap_{eye}_{w}x{h}.f32")
p = crop @ p1
print("VP_FX=%g VP_FY=%g VP_CX=%g VP_CY=%g VP_B=%g" %
      (p[0, 0], p[1, 1], p[0, 2], p[1, 2], np.linalg.norm(t) / 1000))
```

将两张 `.f32` 表部署到板上，用末行打印的数值替换 [运行示例](#3-运行示例) 中手动启动命令的 `VP_FX` 至 `VP_B`（基线单位为米）。确认左右表未互换后再启动。

</details>
