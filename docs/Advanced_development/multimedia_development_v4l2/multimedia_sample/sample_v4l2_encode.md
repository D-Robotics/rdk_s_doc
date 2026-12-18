---
sidebar_position: 4
title: "sample_capture_encode 使用说明"
description: "编码示例：采集 NV12 帧送 VPU 编码为 H.264、H.265 或 JPEG，相机与编码器共享缓冲，帧数据无 CPU 拷贝"
---

# sample_capture_encode 使用说明

## 功能概述

`sample_capture_encode` 从 V4L2 采集节点取 NV12 帧，送 VPU 编码为 H.264、H.265 或 JPEG。采集缓冲以驱动分配（mmap）模式取得，缓冲的 fd 与物理地址直接填入 MediaCodec 编码器的外部帧缓冲，相机与编码器共享同一块内存，帧数据不经 CPU 拷贝。编码循环是同步的：一帧入队后等到它的码流返回并写盘，再取下一帧。JPEG 的区别只在输出端，每帧写一个文件，而不是追加到同一个码流文件。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 采集节点<br/>mmap 缓冲]
    B --> C[MediaCodec 外部帧缓冲<br/>fd + 物理地址]
    C --> D[VPU 编码器<br/>h264 / h265 / jpeg]
    D --> E[码流文件或逐帧 JPEG]
```

编码参数在程序内固定：H.264 与 H.265 为 30 fps、CBR（Constant Bit Rate）目标码率 8000 kbps、GOP（Group of Pictures）30 帧。JPEG 质量因子 90。程序运行到 Ctrl-C 为止。

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples_v4l2/sample_capture_encode`，代码结构如下：

```shell
── sample_capture_encode
   ├── sample_capture_encode.c   # 示例主程序
   ├── Makefile                  # 链接 libhbmem、libalog、libmultimedia
   └── sample_capture_encode     # make 生成的可执行文件
```

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples_v4l2/sample_capture_encode
make
```

## 运行

### 运行前准备

#### 示例验证环境

本页的节点编号与运行输出来自以下验证环境，硬件连接、场景与节点编号的总体说明见 [示例运行环境](./overview.md#示例运行环境)。

验证时在 `/app/multimedia_samples_v4l2` 下以 root 依次执行以下脚本。首次使用 KANKAN 相机模组时先执行 `sh script/install_dtb_overlay.sh`，让 U-Boot 加载本板的相机 dtbo（已配置时不做改动，改动后自动重启）。各脚本的作用见 [板端配置脚本](./overview.md#板端配置脚本)，手工步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。

```shell
cd /app/multimedia_samples_v4l2
sh script/switch_codec_api.sh mediacodec              # 设备树切到 mediacodec 模式，修改后需重启生效
reboot
# 重启后相机链路回到 HBN 模式，重新回到本目录执行
cd /app/multimedia_samples_v4l2
sh script/switch_hbn_to_v4l2.sh
sh script/install_sensor_sc233hgs_isx031_og05d1s.sh
sh script/scene_preset.sh gdc_disable
```

#### 更换验证环境

- 根据自己的实际情况接线：GMSL 解串器端口与 MIPI 接口的对应关系、Sensor 模组的接法见 [硬件使用指南](./overview.md#硬件使用指南)。
- 切换到 V4L2 模式：卸载 HBN 驱动、加载 V4L2 驱动并启动 `isp_service` 的步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。
### 程序运行方法

```shell
cd /app/multimedia_samples_v4l2/sample_capture_encode
./sample_capture_encode -d 4 --codec h264
./sample_capture_encode -d 4 --codec h265
./sample_capture_encode -d 4 --codec jpeg
```

程序持续编码，Ctrl-C 停止后打印统计。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d N` | 采集节点 `/dev/videoN` 的编号，必填 |
| `--codec h264\|h265\|jpeg` | 编码格式，默认 `h264`；`h265` 也可写 `hevc`，`jpeg` 也可写 `jpg`，不区分大小写 |

编码分辨率取采集节点的协商结果（`G_FMT`），不接受手工指定。输出写在当前目录：H.264 为 `video_<节点号>_<宽>x<高>_30.264`，H.265 为 `.265`，JPEG 每帧一个 `video_<节点号>_<宽>x<高>_30_<帧序号>.jpeg`。文件名中的 30 是编码器配置的帧率。退出码：至少写出一帧码流为 0，否则为 1。

### 运行效果

og05d1s 双目模组（2592 x 1944 @ 30 fps），`mediacodec` 模式下该相机为 `/dev/video4`。H.264 编码 5 s 后 Ctrl-C：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture_encode# ./sample_capture_encode -d 4 --codec h264
capture: /dev/video4 NV12 2592x1944 stride=2592 sizeimage=7558272 MMAP 12 buffers
buf0: fd=5 phys=0x4051b0000
...（省略，共 12 个缓冲）
encoder: h264 2592x1944 30fps 8000kbps zero-copy
summary: captured=132 encoded=132 bytes=77368090
output: video_4_2592x1944_30.264
bitrate: measured 140669 kbps over 132 frames, target 8000 kbps
bitrate misses the target by more than 25%: the CBR loop keeps
the stream near its initial QP on this platform
```

- `summary` 行的 `captured` 与 `encoded` 相等表示采集的帧全部编码，`bytes` 是码流总字节数；`ffprobe` 可解析输出为 h264 2592x1944 码流。
- `bitrate:` 行按码流字节数与编码帧率折算实测码率。本平台上 H.264 的 CBR 环路把 QP（Quantization Parameter）保持在初始值附近，实测码率明显高于目标并超出 25% 容差时，程序在最后两行给出提示；这是编码库在该平台上的行为，程序没有暴露码率参数。
- 文件大小随实测码率增长，本次 132 帧即 77 MB，长时间运行前确认当前目录所在分区有足够空间。

H.265 与 JPEG：

```shell
./sample_capture_encode -d 4 --codec h265
summary: captured=150 encoded=150 bytes=31850208
output: video_4_2592x1944_30.265
bitrate: measured 50960 kbps over 150 frames, target 8000 kbps

./sample_capture_encode -d 4 --codec jpeg
summary: captured=110 encoded=110 bytes=146531296
output: 110 files, video_4_2592x1944_30_0000.jpeg .. _0109.jpeg
```

H.265 输出可被 `ffprobe` 解析为 hevc 2592x1944。JPEG 输出为 mjpeg 2592x1944，文件数等于编码帧数，不打印 `bitrate:` 行。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 打印 `[VDI] Fail to open vpu driver` 与 `[MCAPP] Unknown product id: -1` 后以状态 1 退出，没有 `summary` 行 | 设备树处于 `v4l2m2m` 模式，`/dev/vpu` 不存在 | 执行 `sh script/switch_codec_api.sh mediacodec` 并重启，重启后用 `ls /dev/vpu` 确认 |
| 实测码率远高于 8000 kbps 目标 | 本平台 CBR 环路保持初始 QP，码率没有压到目标 | 程序提示属预期；需要低码率时按 [sample_ffmpeg 使用说明](./sample_ffmpeg.md) 或 [sample_gstreamer 使用说明](./sample_gstreamer.md) 走 `wave5` 编码 |
| `stride ... refusing to run as packed` | 采集节点输出的 stride 与宽度不相等，示例按紧密排布喂编码器会错位 | 换用 stride 等于宽度的 NV12 节点（经 ISP 输出的节点） |
| `--codec expects h264, h265 or jpeg` | 编码格式参数不合法 | 按提示改为 `h264`、`h265` 或 `jpeg` |
| `S_FMT: Invalid argument` | `-d` 指向的不是视频采集节点，或该路相机链路未起 | 用 `cat /sys/class/video4linux/videoN/name` 确认节点，链路问题见 [sample_capture 使用说明](./sample_v4l2_capture.md) 的常见问题 |
