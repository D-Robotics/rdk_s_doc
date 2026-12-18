---
sidebar_position: 9
title: "sample_ffmpeg 使用说明"
description: "FFmpeg 硬件编码示例：用 FFmpeg 的 v4l2 输入采集 NV12 帧，经 h264_v4l2m2m / hevc_v4l2m2m 编码器交给 wave5 硬编码，输出可被 VLC 播放的裸码流"
---

# sample_ffmpeg 使用说明

## 功能概述

`sample_ffmpeg` 用 FFmpeg 库实现 V4L2 采集到 `wave5` 硬件编码的链路：`v4l2` 输入（libavdevice，以 `input_format=nv12` 打开 `/dev/videoN`）读出 NV12 帧，每个采集包直接包装成引用其 mmap 缓冲的 AVFrame，交给 `h264_v4l2m2m`（H.264）或 `hevc_v4l2m2m`（H.265）编码器，编码器在 `send_frame` 时把帧拷入自己的 OUTPUT 缓冲，AVFrame 到编码器输入之间没有 CPU 拷贝。码流写成裸 elementary stream，运行到 Ctrl-C 为止。程序只走硬件编码：没有 `wave5` 节点时打印 `FAIL` 退出，不回退软件编码。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 采集节点]
    B --> C[FFmpeg v4l2 输入<br/>AVFrame 引用 mmap 缓冲]
    C --> D[h264_v4l2m2m / hevc_v4l2m2m<br/>wave5 硬件编码]
    D --> E[filter_units 去掉 AUD]
    E --> F[裸码流文件]
```

`wave5` 在每帧前放一个 AUD（Access Unit Delimiter）NAL（Network Abstraction Layer）单元，而 VLC 3.x 的裸流解复用器只探测以 SPS（Sequence Parameter Set）或 VPS（Video Parameter Set）开头的文件，带 AUD 的文件无法播放。程序在写文件前用 `filter_units` 位流滤镜删除 AUD（H.264 的 NAL 类型 9，H.265 的 35），输出文件可直接用 VLC 打开。编码参数固定为 GOP（Group of Pictures）30 帧、目标码率 8 000 000 bps。程序退出时不冲刷编码器：`wave5` 在 drain 时不标记最后一个 V4L2 缓冲，冲刷会永久阻塞，所以最后几帧留在编码器内。

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples_v4l2/sample_ffmpeg`，代码结构如下：

```shell
── sample_ffmpeg
   ├── sample_ffmpeg_capture_encode.c   # 示例主程序
   ├── Makefile                         # 直接用 gcc 与 pkg-config 引入 libavformat、libavcodec、libavdevice、libavutil
   └── sample_ffmpeg_capture_encode     # make 生成的可执行文件
```

Makefile 不引用公共的 `Makefile.in`，程序不依赖 hobot 库。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples_v4l2/sample_ffmpeg
make
```

## 运行

### 运行前准备

#### 示例验证环境

本页的节点编号与运行输出来自以下验证环境，硬件连接、场景与节点编号的总体说明见 [示例运行环境](./overview.md#示例运行环境)。

验证时在 `/app/multimedia_samples_v4l2` 下以 root 依次执行以下脚本。首次使用 KANKAN 相机模组时先执行 `sh script/install_dtb_overlay.sh`，让 U-Boot 加载本板的相机 dtbo（已配置时不做改动，改动后自动重启）。各脚本的作用见 [板端配置脚本](./overview.md#板端配置脚本)，手工步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。

```shell
cd /app/multimedia_samples_v4l2
sh script/switch_codec_api.sh v4l2m2m                 # 设备树切到 v4l2m2m 模式，修改后需重启生效
reboot
# 重启后相机链路回到 HBN 模式，重新回到本目录执行
cd /app/multimedia_samples_v4l2
sh script/switch_hbn_to_v4l2.sh
sh script/install_sensor_sc233hgs_isx031_og05d1s.sh
sh script/scene_preset.sh gdc_disable
modprobe wave5                                          # v4l2m2m 模式重启后加载一次 wave5，之后 v4l2-ctl --list-devices 能看到 wave5 节点
```

#### 更换验证环境

- 根据自己的实际情况接线：GMSL 解串器端口与 MIPI 接口的对应关系、Sensor 模组的接法见 [硬件使用指南](./overview.md#硬件使用指南)。
- 切换到 V4L2 模式：卸载 HBN 驱动、加载 V4L2 驱动并启动 `isp_service` 的步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。
### 程序运行方法

```shell
cd /app/multimedia_samples_v4l2/sample_ffmpeg
./sample_ffmpeg_capture_encode -d 6 --codec h264
./sample_ffmpeg_capture_encode -d 6 --codec h265
```

程序持续编码，Ctrl-C 停止后写文件尾并打印统计。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d <n>` | 相机节点编号，按 `/dev/video<n>` 打开，必填 |
| `--codec h264\|h265` | `h264` 对应 `h264_v4l2m2m`，`h265` 对应 `hevc_v4l2m2m`，必填 |
| `-h` | 打印用法后退出 |

两个参数都必填，缺一个即打印用法并以状态 1 退出。输出写在当前目录，命名为 `video_<n>_<宽>x<高>_<帧率>.264` 或 `.265`，宽高与帧率取自节点。

### 运行效果

`v4l2m2m` 模式，og05d1s 双目模组（2592 x 1944 @ 30 fps），`wave5` 先于相机驱动加载时相机节点为 `/dev/video6`、编码器为 `/dev/video1`。H.264 编码 6 s 后 Ctrl-C：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_ffmpeg# ./sample_ffmpeg_capture_encode -d 6 --codec h264
camera: /dev/video6 2592x1944 30/1 fps
[h264_v4l2m2m @ 0xaaaad9e83d20] Using device /dev/video1
[h264_v4l2m2m @ 0xaaaad9e83d20] driver 'wave5-enc' on card 'wave5-enc' in mplane mode
[h264_v4l2m2m @ 0xaaaad9e83d20] requesting formats: output=NV12/nv12 capture=H264/none
video_6_2592x1944_30.264: 169 frames in, 169 packets out (interrupted)
PASS
```

- `camera:` 行给出节点协商的宽高与帧率；`driver 'wave5-enc'` 行表示编码器绑定到了 `wave5` 节点。
- `N frames in, N packets out` 表示送入编码器的帧与写出的码流包数量相等，末尾的 `PASS` 表示输出文件已正常收尾。
- `ffprobe` 读出 h264 2592x1952、169 帧：`wave5` 把 1944 对齐到 16 的倍数 1952，属编码器的对齐行为。H.265 同样输出 `N frames in, N packets out` 与 `PASS`，`ffprobe` 读出 hevc 2592x1952。
- 输出帧数略少于相机采集帧数属正常：程序退出时不冲刷编码器，最后几帧留在编码器内。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `FAIL: open h264_v4l2m2m (wave5 node present? modprobe wave5)`，前面可能有 `can't configure encoder` | 没有 `wave5` 节点：设备树处于 `mediacodec` 模式，或重启后未执行 `modprobe wave5`（模块已加载但无节点时同样报错） | 按「更换验证环境」切换模式、重启、加载 `wave5`，用 `v4l2-ctl --list-devices` 确认节点后再运行 |
| `FAIL: /dev/videoN reports no usable frame rate (0/0); the node must support VIDIOC_G_PARM` | 节点是 CIM 直出，不上报帧率 | 换用经 ISP 输出的节点，用 `v4l2-ctl -d /dev/videoN --get-parm` 确认能读到 `Frames per second` |
| `FAIL: unknown codec 'xxx'` 或直接打印用法 | `--codec` 取值不合法，或缺少 `-d` / `--codec` | 改为 `h264` 或 `h265`，两个参数都必填 |
| 输出文件比预期短几帧 | 程序退出时不冲刷编码器 | 属预期；需要更多帧就延长运行时间 |
| 用 `timeout` 限时运行时退出码为 124 | 124 是 `timeout` 发出 SIGINT 后的返回值，不是程序退出码 | 需要程序自身退出码时加 `--preserve-status`，或直接 Ctrl-C |
