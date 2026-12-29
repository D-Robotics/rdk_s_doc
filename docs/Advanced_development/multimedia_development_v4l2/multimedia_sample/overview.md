---
sidebar_position: 1
title: "示例代码介绍"
description: "V4L2 示例代码总览：目录结构、运行环境、编译与运行方法、常见问题"
---

# 示例代码介绍

本章主要介绍计算平台上基于 V4L2 接口的多媒体示例代码，覆盖抓帧、元数据读取、编码、显示、BPU 推理、GDC 校正与多路拼接等典型链路。示例共用一份采集封装 `common/v4l2_video_capture.c`，演示了驱动分配（mmap）与 hbmem 分配两种缓冲方式在零拷贝链路中的用法。用户可以使用这些示例快速完成功能评测，参考其中的实现代码可帮助用户快速上手并开发适合自身需求的应用。

通过使用本章节提供的示例，用户将能够：

- 理解 V4L2 采集节点、缓冲区分配方式与零拷贝链路的基本用法。
- 学习将采集与编码、显示、BPU 推理、GDC、STITCH 等模块组合，解决实际问题。
- 快速掌握示例代码的编译与使用方法，从而节省开发时间。

## 示例源码目录结构

所有示例代码的源码存放在设备的 `/app/multimedia_samples_v4l2` 目录下。

源码目录结构如下，按照功能和场景进行命名区分。

```text
.
├── Makefile                            # 顶层 Makefile，make 依次编译全部示例
├── Makefile.in                         # 公共编译参数：公共头文件路径与板端依赖目录
├── common                              # 公共代码：v4l2_video_capture 采集封装、v4l2_meta_capture 元数据读取、
│                                       # drm_display DRM 显示、resize CPU 缩放、bpu_mobilenetv2 推理
├── res
│   └── gdc                             # GDC mesh 文件，命名为 <sensor 驱动名>_<宽>x<高>.bin
├── sample_capture                      # 最小抓帧示例：交互式抓帧并落盘
├── sample_capture_bpu                  # 采集接 BPU 推理（MobileNetV2 分类）
├── sample_capture_display              # 采集接 DRM 显示，分辨率不匹配时 CPU 缩放
├── sample_capture_encode               # 采集接 VPU 编码（H.264/H.265/JPEG，MediaCodec 零拷贝）
├── sample_capture_gdc_display          # 采集经 GDC 校正后接 DRM 显示
├── sample_capture_metadata             # 采集并读取配对 meta 节点的硬件时间戳
├── sample_ffmpeg                       # ffmpeg 采集接 wave5 硬编码（v4l2m2m）
├── sample_gstreamer                    # GStreamer 采集接 wave5 硬编码（v4l2m2m）
├── sample_multi_capture_stitch_display # 多路采集经 HBN STITCH 拼接后接 DRM 显示
└── script                              # 板端配置脚本，不是示例程序
```

### 示例说明页面

各示例的参数与运行效果见对应页面：

| 示例目录 | 说明页面 |
| --- | --- |
| `sample_capture` | [sample_capture 使用说明](./sample_v4l2_capture.md) |
| `sample_capture_bpu` | [sample_capture_bpu 使用说明](./sample_v4l2_bpu.md) |
| `sample_capture_display` | [sample_capture_display 使用说明](./sample_v4l2_drm.md) |
| `sample_capture_encode` | [sample_capture_encode 使用说明](./sample_v4l2_encode.md) |
| `sample_capture_gdc_display` | [sample_capture_gdc_display 使用说明](./sample_v4l2_gdc_bpu_drm.md) |
| `sample_capture_metadata` | [sample_capture_metadata 使用说明](./sample_v4l2_meta_ts.md) |
| `sample_ffmpeg` | [sample_ffmpeg 使用说明](./sample_ffmpeg.md) |
| `sample_gstreamer` | [sample_gstreamer 使用说明](./sample_gstreamer.md) |
| `sample_multi_capture_stitch_display` | [sample_multi_capture_stitch_display 使用说明](./sample_v4l2_stitch_drm.md) |

### 板端配置脚本

`script/` 目录不是示例程序，是运行示例前准备相机链路与运行环境的板端脚本，手工步骤的说明见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。各脚本需在板端以 root 执行（`desktop.sh status` 除外）：

| 脚本 | 功能 |
| --- | --- |
| `switch_hbn_to_v4l2.sh` | 卸载 HBN 相机驱动，加载 V4L2 驱动集并启动 `isp_service` |
| `install_dtb_overlay.sh` | 让 U-Boot 通过 `/boot/config.txt` 加载本板的相机 dtbo |
| `install_sensor_sc233hgs_isx031_og05d1s.sh` | 加载 KANKAN 相机模组的 V4L2 sensor 驱动 |
| `switch_scene.sh` | 按场景表重新加载 `vid_v4l2` |
| `scene_preset.sh` | 按平台应用内置的 GDC 或非 GDC 场景表 |
| `switch_codec_api.sh` | 切换 VPU 驱动模式为 `mediacodec` 或 `v4l2m2m` |
| `desktop.sh` | 启停图形桌面以释放或恢复 DRM master |

## 示例运行环境

- 示例按场景规划，不同场景下 pipeline 的连接方式不同。
- 各示例页的「示例验证环境」给出该示例验证时的具体环境，「更换验证环境」给出改变环境的方法。
- 连接关系由 `vid_v4l2` 驱动加载时通过模块参数指定：`scene=<编号>` 选内置场景表，`scene_table=<链路表>` 指定自定义链路表；`script/switch_scene.sh` 是对这两个参数的封装。
- 场景表随实际接入的 Sensor 设计，同一示例换了 Sensor 或链路表，采集节点的数量与输出格式都会变。
- 因此各示例的运行结果基于下述硬件连接与场景设置验证。换了硬件或场景时，先用 `cat /sys/class/video4linux/videoN/name` 重新确认节点。

### 硬件连接

Sensor 按下表接入 MIPI 接口，RDK S100 默认接 MIPI4，RDK S600 默认接 MIPI0：

| 链路 | Sensor 模组 | 目数 | 输出格式 |
| --- | --- | --- | --- |
| link0 | kankan-sc233hgs | 单目 | RAW12 |
| link1 | kankan-isx031 | 单目 | YUV422 |
| link2 | kankan-og05d1s | 双目 | RAW12 |

RDK S100 上 link0 到 link2 依次对应 `cim4-0`、`cim4-1`、`cim4-2` 与 `cim4-3`；RDK S600 上对应的 CIM 编号为 `cim0-1` 到 `cim0-4`。

### 场景指定

各示例验证时使用的场景如下，命令在板端以 root 身份于 `/app/multimedia_samples_v4l2` 下执行。验证环境为 RDK S100 开发板（`S100_RDK_V1P1`，内核 `6.1.158-rt58-DR-5.3.0`），显示类示例的输出取自接 1080p 显示器时的运行记录：

| 示例 | 场景描述 | 场景命令 |
| --- | --- | --- |
| `sample_capture` | 内置场景表 0：CIM 直出 `video`，不经 ISP 与 GDC，节点输出 Sensor 原始格式 | `sh script/switch_scene.sh -s 0` |
| `sample_capture_gdc_display` | 每路经 GDC 输出到 `video`：RAW Sensor 先过 ISP 再进 GDC，YUV422 Sensor 直接进 GDC | `sh script/scene_preset.sh gdc_enable` |
| 其他示例 | 每路不经 GDC：RAW Sensor 经 ISP 输出 NV12，YUV422 Sensor 由 CIM 直出 `video` | `sh script/scene_preset.sh gdc_disable` |

表中的两条命令分别由以下两个脚本执行：

- `switch_scene.sh`：重新加载 `vid_v4l2`，`-s <编号>` 与 `-t <链路表>` 二选一。
  - `-s <编号>`：使用内置场景表，编号 0 到 21。
  - `-t <链路表>`：使用自定义链路表。
- `scene_preset.sh`：按平台自动选择内置链路表，`gdc_enable` 与 `gdc_disable` 二选一。
  - `gdc_enable`：含 GDC 的场景表，S100 为 T2，S600 为 T4。
  - `gdc_disable`（默认）：不含 GDC 的场景表，S100 为 T1，S600 为 T3。

两个脚本都先卸载已加载的 `vid_v4l2` 再加载新场景，并在 `isp_service` 未运行时启动它；`scene_preset.sh` 通过调用 `switch_scene.sh -t <链路表>` 实现。

T1 到 T4 的链路表原文见 `scene_preset.sh` 的注释。

### 设备节点

每个摄像头对应两个节点：一个视频节点（`vs-video<N>`）和一个元数据节点（`vs-video<N>-meta`），`<N>` 为该路在场景表中的序号。`/dev/videoN` 的编号按驱动注册顺序分配，视频节点与元数据节点交替登记。下表为 `vid_v4l2` 先于 `wave5` 加载（或 mediacodec 模式下无 `wave5`）时的编号。

`gdc_enable`（T2，`sample_capture_gdc_display`）的 Sensor 顺序与 T1 相同，对应关系一致。`scene_preset.sh gdc_disable`（T1，其他示例）下的节点如下：

| 摄像头 | 链路 | 视频节点 | 元数据节点 |
| --- | --- | --- | --- |
| kankan-sc233hgs | link0 | `/dev/video0`（`vs-video0`） | `/dev/video1`（`vs-video0-meta`） |
| kankan-isx031 | link1 | `/dev/video2`（`vs-video1`） | `/dev/video3`（`vs-video1-meta`） |
| kankan-og05d1s eye A | link2 | `/dev/video4`（`vs-video2`） | `/dev/video5`（`vs-video2-meta`） |
| kankan-og05d1s eye B | link2 | `/dev/video6`（`vs-video3`） | `/dev/video7`（`vs-video3-meta`） |

`switch_scene.sh -s 0`（内置场景表 0，`sample_capture`）下共 6 路，前两路 `cim0-0` 与 `cim1-0` 在本硬件上未接 Sensor：

| 摄像头 | 链路 | 视频节点 | 元数据节点 |
| --- | --- | --- | --- |
| 未接 Sensor（`cim0-0`） | 无 | `/dev/video0`（`vs-video0`） | `/dev/video1`（`vs-video0-meta`） |
| 未接 Sensor（`cim1-0`） | 无 | `/dev/video2`（`vs-video1`） | `/dev/video3`（`vs-video1-meta`） |
| kankan-sc233hgs | link0 | `/dev/video4`（`vs-video2`） | `/dev/video5`（`vs-video2-meta`） |
| kankan-isx031 | link1 | `/dev/video6`（`vs-video3`） | `/dev/video7`（`vs-video3-meta`） |
| kankan-og05d1s eye A | link2 | `/dev/video8`（`vs-video4`） | `/dev/video9`（`vs-video4-meta`） |
| kankan-og05d1s eye B | link2 | `/dev/video10`（`vs-video5`） | `/dev/video11`（`vs-video5-meta`） |

`wave5` 先于 `vid_v4l2` 加载时，`wave5-dec` 与 `wave5-enc` 占用 `/dev/video0` 与 `/dev/video1`，上表所有编号顺移 2（T1 下视频节点变为 `/dev/video2`、`4`、`6`、`8`）。运行前用 `v4l2-ctl --list-devices` 或 `cat /sys/class/video4linux/videoN/name` 核对：`vs-videoN` 是视频节点，`vs-videoN-meta` 是元数据节点。S600 上 T3 / T4 的节点编号未在硬件上核对。

## 示例使用指南

### 硬件使用指南

V4L2 示例与 HBN 示例使用同一套相机硬件，GMSL 相机经解串器接到 MIPI 接口，S100 与 S600 的解串器端口与 MIPI host 编号见 [HBN 示例代码介绍的硬件使用指南](../../multimedia_development/multimedia_sample/overview.md#硬件使用指南)。

V4L2 示例通过 `-d` 指定采集节点：多数示例传节点编号 `N`（对应 `/dev/videoN`），`sample_capture_metadata` 传设备路径（如 `-d /dev/video4`）。节点与物理相机的对应关系由当前加载的场景表决定，运行前用 `cat /sys/class/video4linux/videoN/name` 确认节点身份。

### 软件使用指南

所有示例程序、依赖的资源文件，默认安装在开发板的 `/app/multimedia_samples_v4l2` 目录下，用户可以直接登录开发板使用这些示例。例如想要使用 sample_capture 示例，可以按照以下命令使用：

```text
#1. 进入源码目录
cd /app/multimedia_samples_v4l2/sample_capture

#2. 编译程序
make

#3. 执行 sample_capture 获取程序的帮助信息

./sample_capture
usage: sample_capture -d N [-s 0|1] [-m 0|1]
  -d N   video node /dev/videoN (required)
  -s     1 save the grabbed frames to files (default), 0 grab without saving
  -m     0 driver-allocated MMAP buffers (default), 1 userspace hbmem buffers
  commands: g grab one frame, l grab 12 frames, h help, q quit
```

其他示例都可以按照这种方式使用，各示例的参数见对应页面。

运行示例前需完成以下准备：

- 相机链路：确认 V4L2 驱动已加载、场景表已选定且 `isp_service` 已启动，手工步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。使用 KANKAN 相机模组时，也可依次执行 `script/` 下的 `switch_hbn_to_v4l2.sh`、`install_dtb_overlay.sh`（dtbo 已配置时跳过，改动后需重启）、`install_sensor_sc233hgs_isx031_og05d1s.sh`、`switch_scene.sh` 或 `scene_preset.sh`，各示例对应的场景命令见 [场景指定](#场景指定)。
- 缓冲区分配：`sample_capture` 默认 `-m 0` 为驱动分配（mmap）模式，`-m 1` 改用 hbmem 分配并经 dmabuf 导入，两种方式都在默认的 `mops=ion` 设置下运行，差异见 [缓冲区管理与零拷贝](../multimedia_api/buffer.md)。
- DRM 显示：`sample_capture_display`、`sample_capture_gdc_display`、`sample_multi_capture_stitch_display` 运行前需释放被桌面占用的 DRM master，执行 `sh /app/multimedia_samples_v4l2/script/desktop.sh stop`，跑完执行 `desktop.sh start` 恢复桌面。

## 示例开发指南

本模块的示例代码的依赖如下:

1. 公共编译参数集中在 `/app/multimedia_samples_v4l2/Makefile.in`，各示例目录下的 Makefile 通过 `include ../Makefile.in` 引入后，再追加自己的源文件、头文件路径与库：

```text
CFLAGS = -Wall -O2
CXXFLAGS = -Wall -O2 -std=c++17 -fopenmp

INCS += -I $(V4L2_SAMPLES_DIR)/common
INCS += -I $(CDEMO_BPU_UTILS)/inc
INCS += -I $(YOLOV5X_DIR)/inc
INCS += -I $(VENDOR_DRM)
```

2. 板端已有代码按路径引用，不随示例拷贝：BPU 工具头文件 `/app/cdev_demo/bpu/utils/`、YOLOv5x 头文件目录（S100 与 S600 镜像路径不同，`Makefile.in` 自动选取第一个存在的目录）、DRM 显示库 `/app/multimedia_samples/sample_pipeline/common/`（`sample_multi_capture_stitch_display` 仍在引用）。
3. 板端库文件：hobot 库位于 `/usr/hobot/lib`（`-lhbmem`、`-ldnn`、`-lhbucp`、`-lmultimedia`、`-lalog`、`-lvpf`、`-lvio`、`-lspcdev`，各示例按需链接），系统库 libdrm、cjson、GStreamer 1.0 与 FFmpeg（libavformat、libavcodec、libavdevice、libavutil，经 `pkg-config` 引入）。
4. `sample_capture_bpu` 编译时读取 `/sys/class/boardinfo/soc_name` 按 SoC 选择模型路径，该值为空时编译报错，因此需在板端编译。

- **整体编译所有示例**

	在 `/app/multimedia_samples_v4l2` 目录下执行 `make`，顶层 Makefile 依次编译全部示例；`make clean` 清理全部产物。

- **单个示例编译方法**

1. 登录到设备中
2. 进入 `/app/multimedia_samples_v4l2/` 目录中各个示例，单独进行开发与编译。例如，单独编译 `sample_capture` 示例：

	```text
	cd /app/multimedia_samples_v4l2/sample_capture
	make
	```
3. 编译生成的可执行程序在当前目录下，可以直接执行：

	```text
	ls
	Makefile  sample_capture  sample_capture.c
	```

## 常见问题

### 编译失败

**问题原因**：板端缺少头文件或库版本不匹配；`sample_capture_bpu` 在非板端环境编译时读不到 `/sys/class/boardinfo/soc_name`。

**解决方法**：确认镜像为 5.3.0，在板端执行 `make clean` 后重试。

### 采集节点起流失败

**问题原因**：示例报 `STREAMON: Remote I/O error`，该路相机链路没有起来，常见于 sensor 驱动未绑定或 GMSL serializer 不应答。

**解决方法**：用 `v4l2-ctl -d /dev/videoN --stream-mmap --stream-count=3` 复现，查看 `dmesg` 中该 sensor 的 `s_stream` 日志，按 [切换到 V4L2 模式](../multimedia_api/mode_switch.md) 重新加载 sensor 驱动并检查硬件连接。

### sample_ffmpeg 与 sample_gstreamer 找不到编码器

**问题原因**：设备树处于 `mediacodec` 模式，或切换到 `v4l2m2m` 重启后未执行 `modprobe wave5`，`wave5` 节点不存在。两个程序在无 `wave5` 节点时直接报错退出，不回退软件编码。

**解决方法**：执行 `sh script/switch_codec_api.sh v4l2m2m` 并重启，重启后执行 `modprobe wave5`，用 `v4l2-ctl --list-devices | grep -A1 wave5` 确认节点（`mediacodec` 模式下 `modprobe wave5` 也能加载成功但不生成节点，不能以 `lsmod` 判断），详见 [sample_ffmpeg 使用说明](./sample_ffmpeg.md) 与 [sample_gstreamer 使用说明](./sample_gstreamer.md)。

### sample_capture_gdc_display 报 mesh 找不到或安装失败

**问题原因**：当前场景表未让相机经过 GDC 实体，或 `res/gdc/` 下没有与 sensor 驱动名、分辨率对应的 `<驱动名>_<宽>x<高>.bin` 文件（仓库只自带 `sc233hgs_1920x1080.bin`）。

**解决方法**：执行 `sh script/scene_preset.sh gdc_enable` 切换到含 GDC 的场景表；核对 `res/gdc/` 下的文件名，或用 `--gdc-file` 指定 mesh 文件。

### 拼接示例无输出

**问题原因**：某一路采集无帧。

**解决方法**：用 `sample_capture` 单路验证各节点后再组合运行。

### 相机节点编号与文档示例不一致

**问题原因**：节点编号随系统内视频设备与驱动加载顺序变化，例如 `v4l2m2m` 模式下 `wave5` 占用两个编号：`wave5` 先于 `vid_v4l2` 加载时占前两个，相机节点整体后移；后加载时排在相机节点之后。

**解决方法**：以 `cat /sys/class/video4linux/videoN/name` 的输出确认节点身份后再传给 `-d`。

### DRM 显示示例初始化失败

**问题原因**：桌面环境占用 DRM master，示例无法接管显示；或 HDMI 未接显示器，报 `No connected HDMI connector found`。

**解决方法**：执行 `sh /app/multimedia_samples_v4l2/script/desktop.sh stop` 释放，跑完执行 `desktop.sh start` 恢复桌面（报错文本中提到的 `toggle_desktop.sh` 是旧脚本名）；显示器问题检查 `cat /sys/class/drm/card0-HDMI-A-1/status` 为 `connected`。
