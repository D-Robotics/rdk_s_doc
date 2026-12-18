---
sidebar_position: 10
title: "sample_gstreamer 使用说明"
description: "GStreamer 硬件编码示例：v4l2src 采集接 v4l2h264enc / v4l2h265enc 元素交给 wave5 硬编码，输出固定 profile 与 level、无 AUD 的裸码流"
---

# sample_gstreamer 使用说明

## 功能概述

`sample_gstreamer` 用 GStreamer 实现 V4L2 采集到 `wave5` 硬件编码的链路，建立的管道为 `v4l2src ! v4l2h264enc（或 v4l2h265enc）! capsfilter ! filesink`：`v4l2src` 从 `/dev/videoN` 采集 NV12 帧，`v4l2` 编码元件把帧交给 `wave5`，`capsfilter` 固定码流的 profile 与 level，`filesink` 把裸 elementary stream 写到当前目录，运行到 Ctrl-C 为止。程序只走硬件编码：编码元件只在 `wave5` 节点存在时才会注册，没有节点时程序打印 `FAIL` 退出，不回退软件编码。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2src<br/>mmap 采集]
    B --> C[v4l2h264enc / v4l2h265enc<br/>wave5 硬件编码]
    C --> D["capsfilter<br/>固定 profile 与 level<br/>H.264 high 5.1 / H.265 main 5.1"]
    D --> E[filesink<br/>裸码流文件]
```

管道里有两处针对播放兼容的处理。第一，`wave5` 在每帧前放一个 AUD（Access Unit Delimiter）NAL（Network Abstraction Layer）单元，而 VLC 3.x 的裸流解复用器只探测以 SPS（Sequence Parameter Set）或 VPS（Video Parameter Set）开头的文件，程序通过编码元件的 `extra-controls` 关闭 `generate_access_unit_delimiters`。第二，没有 `capsfilter` 时编码元件会按 baseline@1.0 协商，GStreamer 在起流时把该 level 写回驱动，SPS 声明的 level 与 1080p 或 500 万像素码流不符，VLC 拒绝播放。`capsfilter` 把 H.264 固定为 high@5.1、H.265 固定为 main@5.1，`extra-controls` 无法替代这一设置。

缓冲路径不是零拷贝：`v4l2src` 以 mmap 采集（4 个缓冲），编码元件把每帧拷入自己的 2 个 mmap 输入缓冲。dmabuf 导入路径不可用：相机节点是单平面的，每帧 NV12 导出一个 dmabuf，而 GStreamer 在多平面的 `wave5` 节点上选择 NM12（两个平面、两个 fd）。程序不设置码率，由 `wave5` 驱动的默认值决定。

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples_v4l2/sample_gstreamer`，代码结构如下：

```shell
── sample_gstreamer
   ├── sample_gst_capture_encode.c   # 示例主程序
   ├── Makefile                      # 引用上级 Makefile.in，用 pkg-config 引入 gstreamer-1.0
   └── sample_gst_capture_encode     # make 生成的可执行文件
```

程序不依赖 hobot 库。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples_v4l2/sample_gstreamer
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
cd /app/multimedia_samples_v4l2/sample_gstreamer
./sample_gst_capture_encode -d 6 --codec h264
./sample_gst_capture_encode -d 6 --codec h265
```

第一次 Ctrl-C 停止主循环并把管道置为 NULL 以排空编码器。若排空卡住，第二次 Ctrl-C 直接结束进程。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d <n>` | 相机节点编号，按 `/dev/video<n>` 打开，必填 |
| `--codec h264\|h265` | `h264` 对应 `v4l2h264enc`，`h265` 对应 `v4l2h265enc`，必填 |
| `-h` | 打印用法后退出 |

两个参数都必填，缺一个即打印用法并以状态 1 退出。输出写在当前目录，命名为 `video_<n>_<宽>x<高>_<帧率>.264` 或 `.265`。

### 运行效果

`v4l2m2m` 模式，og05d1s 双目模组（2592 x 1944 @ 30 fps），`wave5` 先于相机驱动加载时相机节点为 `/dev/video6`。H.264 编码 6 s 后 Ctrl-C：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_gstreamer# ./sample_gst_capture_encode -d 6 --codec h264
camera: /dev/video6 2592x1944 30 fps
== v4l2src device=/dev/video6 ! v4l2h264enc ! 'video/x-h264,profile=(string)high,level=(string)5.1' ! filesink location=video_6_2592x1944_30.264
Ctrl+C: stopping, draining the encoder
PASS
```

- `camera:` 行是节点上报的宽高与帧率；`==` 行是实际建立的管道。
- `Ctrl+C: stopping, draining the encoder` 表示收到停止信号并开始排空编码器，末尾的 `PASS` 表示管道正常结束。
- `ffprobe` 读出 H.264 High profile、2592x1944、level 51（即 5.1）；H.265 为 Main profile、level 153（即 5.1）。
- 本例 6 s 输出 22 MB，码率明显高于 [sample_ffmpeg 使用说明](./sample_ffmpeg.md) 的 8 Mbps 目标，原因是程序没有设置码率。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `FAIL: element v4l2h264enc not found (wave5 node present? modprobe wave5)` | 没有 `wave5` 节点：设备树处于 `mediacodec` 模式，或重启后未执行 `modprobe wave5`（模块已加载但无节点时元件同样不注册） | 按「更换验证环境」切换模式、重启、加载 `wave5`，用 `v4l2-ctl --list-devices` 确认节点后再运行 |
| `FAIL: /dev/videoN reports no usable format or frame rate; the node must support VIDIOC_G_PARM` | 节点是 CIM 直出，不上报帧率 | 换用经 ISP 输出的节点，用 `v4l2-ctl -d /dev/videoN --get-parm` 确认能读到 `Frames per second` |
| `FAIL: unknown codec 'xxx'` 或直接打印用法 | `--codec` 取值不合法，或缺少 `-d` / `--codec` | 改为 `h264` 或 `h265`，两个参数都必填 |
| 自行搭建的 GStreamer 管道输出的文件能用 `ffprobe` 解析但 VLC 不播放 | 管道没有用 `capsfilter` 固定 profile/level，或没有关闭 AUD | 照本示例的 `capsfilter` 与 `extra-controls` 设置管道；本示例的输出已固定 profile/level 且无 AUD |
| 输出码率高于预期 | 程序不设置码率，由 `wave5` 驱动默认值决定 | 修改源码中的 `EXTRA_CONTROLS`，追加 `video_bitrate=<bps>`；或改用固定 8 Mbps 的 [sample_ffmpeg 使用说明](./sample_ffmpeg.md) |
| 用 `timeout` 限时运行时退出码为 124 | 124 是 `timeout` 发出 SIGINT 后的返回值，不是程序退出码 | 需要程序自身退出码时加 `--preserve-status`，或直接 Ctrl-C |
