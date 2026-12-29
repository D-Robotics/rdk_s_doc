---
sidebar_position: 7
title: "sample_capture_gdc_display 使用说明"
description: "GDC 显示示例：相机经 GDC 实体按 mesh 校正后采集显示，mesh 按 sensor 自动选择，尺寸不匹配时 CPU 缩放"
---

# sample_capture_gdc_display 使用说明

## 功能概述

`sample_capture_gdc_display` 在 [sample_capture_display 使用说明](./sample_v4l2_drm.md) 的基础上加入 GDC（Geometric Distortion Correction）：打开采集节点时把 mesh 文件通过 `V4L2_CID_DR_GDC_ATTR` 下发给链路中的 GDC 实体，相机帧经 GDC 校正后进入采集节点，再按显示示例的规则零拷贝或 CPU 缩放后送 DRM 平面。mesh 是 1:1 的，GDC 的输入与输出尺寸都等于采集节点的帧尺寸，校正只改变像素位置，不裁剪也不缩放。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[ISP]
    B --> C[GDC 实体<br/>按 mesh 校正]
    C --> D[v4l2 采集节点]
    D -->|尺寸与显示模式一致| F[DRM 视频平面]
    D -->|尺寸不一致| E[CPU 缩放]
    E --> F
    F --> G[显示器]
```

mesh 文件不需要在命令行指定：程序沿 media controller 的已启用链路向上游找到类型为 sensor 的实体，实体名 `"<驱动名> <总线>-<地址>"` 的第一段就是 sensor 驱动名。程序再用节点的离散帧尺寸拼出文件名 `../res/gdc/<驱动名>_<宽>x<高>.bin`，路径相对于可执行文件所在目录解析，因此可以在任意工作目录运行。仓库自带的 mesh 只有 `sc233hgs_1920x1080.bin`，其他 sensor 需要用 `--gdc-file` 指定自行生成的 mesh。

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples_v4l2/sample_capture_gdc_display`，代码结构如下：

```shell
── sample_capture_gdc_display
   ├── sample_capture_gdc_display.c   # 示例主程序：sensor 查找、mesh 下发、显示
   ├── Makefile                       # 与 sample_capture_display 相同，链接 libhbmem、libdrm
   ├── *.o                            # make 留下的目标文件
   └── sample_capture_gdc_display     # make 生成的可执行文件
── res
   └── gdc
       └── sc233hgs_1920x1080.bin     # 自带 mesh：<sensor 驱动名>_<宽>x<高>.bin
```

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples_v4l2/sample_capture_gdc_display
make
```

## 运行

### 运行前准备

#### 示例验证环境

本页的节点编号与运行输出来自以下验证环境，硬件连接、场景与节点编号的总体说明见 [示例运行环境](./overview.md#示例运行环境)。

验证时在 `/app/multimedia_samples_v4l2` 下以 root 依次执行以下脚本。首次使用 KANKAN 相机模组时先执行 `sh script/install_dtb_overlay.sh`，让 U-Boot 加载本板的相机 dtbo（已配置时不做改动，改动后自动重启）。各脚本的作用见 [板端配置脚本](./overview.md#板端配置脚本)，手工步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。

```shell
cd /app/multimedia_samples_v4l2
sh script/switch_hbn_to_v4l2.sh                         # 卸载 HBN 驱动、加载 V4L2 驱动并启动 isp_service
sh script/install_sensor_sc233hgs_isx031_og05d1s.sh     # 加载 KANKAN 模组的解串器、串行器与 sensor 驱动
sh script/scene_preset.sh gdc_enable                    # 加载含 GDC 的场景表 T2
sh script/desktop.sh stop                               # 释放 DRM master，跑完执行 sh script/desktop.sh start 恢复桌面
```

#### 更换验证环境

- 根据自己的实际情况接线：GMSL 解串器端口与 MIPI 接口的对应关系、Sensor 模组的接法见 [硬件使用指南](./overview.md#硬件使用指南)。
- 切换到 V4L2 模式：卸载 HBN 驱动、加载 V4L2 驱动并启动 `isp_service` 的步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。
### 场景表经过 GDC 实体

视频节点只把扩展控制转发给直接相连的上游子设备，场景表必须让相机链路以 GDC 实体收尾：RAW sensor 为 `cim -> isp -> gdc -> video`，YUV sensor 为 `cim -> gdc -> video`。用脚本切换到带 GDC 的内置场景表（RDK S100 上为 `scene_preset.sh` 的 T2 表）：

```shell
sh /app/multimedia_samples_v4l2/script/scene_preset.sh gdc_enable
```

场景表不带 GDC 实体时，程序在打开采集节点阶段失败并提示 `the scene must route the camera through a GDC entity`，提示中的 `scene_preset.sh gdc` 对应脚本参数 `gdc_enable`。

### 准备 mesh 文件

| sensor | 节点帧尺寸 | mesh 文件 |
| --- | --- | --- |
| sc233hgs | 1920 x 1080 | 自带 `res/gdc/sc233hgs_1920x1080.bin` |
| 其他 sensor | 由节点决定 | 用 `--gdc-file` 指定，文件内容须与节点帧尺寸一致 |

mesh 由镜像自带的 `/app/multimedia_samples/sample_gdc/2-generate_bin/` 工具从 JSON 配置生成：在该目录执行 `make` 编译出 `generate_bin`，再执行 `./generate_bin -c <配置>.json -o <输出>.bin`，JSON 的 `inputRes` 与 `outputRes` 都填节点的帧尺寸，同目录的 `gdc_bin_custom_config.json` 是配置示例。本次验证只覆盖了自带的 sc233hgs mesh。

### 其他条件

显示器接到 HDMI、释放 DRM master、相机链路就绪，与 [sample_capture_display 使用说明](./sample_v4l2_drm.md) 的前置条件相同。`--no-display` 模式不占用 DRM master，也不需要显示器。

### 程序运行方法

```shell
cd /app/multimedia_samples_v4l2/sample_capture_gdc_display
./sample_capture_gdc_display -d 0                              # 自动选 mesh，显示
./sample_capture_gdc_display -d 0 -m 1280x720                  # 指定显示模式，CPU 缩放
./sample_capture_gdc_display -d 6 --gdc-file /path/to/mesh.bin # 指定 mesh
./sample_capture_gdc_display -d 0 --no-display --save /tmp/frame.nv12   # 只采集，每 30 秒保存一帧为 frame_<序号>.nv12
./sample_capture_gdc_display -l                                # 列出显示模式
```

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d N` | 采集节点 `/dev/videoN` 的编号；不指定时取第一个采集节点 |
| `-m WxH` | 显示模式，须在 `-l` 列出的分辨率之中；默认显示器 EDID（Extended Display Identification Data）的首选模式 |
| `--gdc-file BIN` | 替代自动选择的 mesh，尺寸须与节点帧尺寸一致 |
| `--no-display` | 只采集不显示，不占用 DRM master |
| `--save FILE` | 每 30 秒把当前帧保存为裸 NV12，文件名在扩展名前插入序号（FILE_1、FILE_2，…；Y 平面后接 UV 平面，保留 stride 填充） |
| `-l` | 列出显示模式后退出 |

退出码：mesh 找不到或下发失败、拿不到 DRM master、模式不在 EDID 列表或没有采到帧时为 1，否则为 0。

### 运行效果

RDK S100 接 1080p 显示器，sc233hgs 模组（1920 x 1080 @ 30 fps），`gdc_enable` 场景下链路为 `cim4-0 -> isp1-5 -> gdc0-1 -> /dev/video0`，运行 10 s 后 Ctrl-C（2026-12-16 运行记录，当时目录名为 `/app/multimedia_v4l2`，现为 `/app/multimedia_samples_v4l2`，mesh 路径随之变为 `/app/multimedia_samples_v4l2/sample_capture_gdc_display/../res/gdc/sc233hgs_1920x1080.bin`）：

```shell
/dev/video0: GDC mesh /app/multimedia_v4l2/res/gdc/sc233hgs_1920x1080.bin (1920x1080 in, 1920x1080 out)
/dev/video0: NV12 1920x1080 stride=1920 size=3110400 bufs=4 phys=0x406980000 sensor=sc233hgs
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
fps=30.0, 222 frames captured, 222 presented, 0 failures
```

- `GDC mesh` 行给出选中的 mesh 与它的输入、输出尺寸，两者都等于节点帧尺寸；`sensor=` 是从 media 拓扑识别到的 sensor 驱动名。
- 相机尺寸与显示模式一致，没有 `scaling` 行，走零拷贝路径。
- 末行给出最近一秒的帧率、累计采集帧数、成功上屏帧数与失败次数。

指定 `-m 1280x720` 时走 CPU 缩放路径：

```shell
DRM display initialized ok: connector 161, crtc 31, plane 35, 1280x720
scaling 1920x1080 -> 1280x720 on the CPU, 3 output buffers
fps=30.0, 130 frames captured, 130 presented, 0 failures
```

`--no-display --save /tmp/frame.nv12` 只采集，每 30 秒把当前帧保存到 `/tmp/frame_1.nv12`、`/tmp/frame_2.nv12`，…；首帧后约 30 秒出现第一张，约 60 秒出现第二张，停止时不打印上屏统计。运行约 65 秒后的输出示例（2026-12-25 实测，测试用例运行 70 秒会得到同样的前两张）：

```shell
saved /tmp/frame_1.nv12: NV12 1920x1080 stride 1920, 3110400 bytes
saved /tmp/frame_2.nv12: NV12 1920x1080 stride 1920, 3110400 bytes
fps=30.0, 1921 frames captured
```

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `cannot read GDC mesh .../<驱动名>_<宽>x<高>.bin: No such file or directory` | `res/gdc/` 下没有该 sensor 与分辨率的 mesh（仓库只带 sc233hgs 1080p） | 按前置条件生成 mesh 后用 `--gdc-file` 指定，或把文件按命名规则放到 `res/gdc/` |
| `no sensor found in the media graph; pass --gdc-file` | media 拓扑中找不到 sensor 实体 | 用 `--gdc-file` 指定 mesh |
| `the scene must route the camera through a GDC entity` | 当前场景表不含 GDC 实体，mesh 无法下发 | 执行 `sh script/scene_preset.sh gdc_enable` 后重试 |
| 显示相关的报错与画面问题 | 与显示示例相同 | 见 [sample_capture_display 使用说明](./sample_v4l2_drm.md) 的常见问题 |
