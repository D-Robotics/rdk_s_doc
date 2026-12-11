---
sidebar_position: 9
title: "硬编解码验证"
description: "ffmpeg 与 gstreamer 硬编解码验证：wave5 节点确认、设备树模式切换与验证脚本"
---

import DocScope from '@site/src/components/DocScope';

# 硬编解码验证

`sample_ffmpeg` 与 `sample_gstreamer` 验证 V4L2 采集与 VPU 硬件编解码。硬件编解码走 `wave5` 的 V4L2 M2M 节点；`mediacodec` 与 `v4l2m2m` 两种设备树模式二选一，同一时间只有一个生效。

:::note 编码节点会改变相机节点编号
`v4l2m2m` 模式加载 `wave5` 后，`wave5` 编解码节点会占用 `/dev/video0`、`/dev/video1`，相机节点整体后移（例如从 `video0~3` 变为 `video2~5`）。两种模式下都用 `v4l2-ctl --list-devices` 或 `cat /sys/class/video4linux/videoN/name` 确认节点身份后再传给脚本。
:::

<DocScope versions=">=5.3.0" products="RDK S100">

S100 用 `codec_mode.sh` 切换，切换后重启生效；`v4l2m2m` 模式重启后加载一次 `wave5`：

```bash
cd /app/multimedia_v4l2/sample_codec_mode
sh codec_mode.sh v4l2m2m
reboot

# 重启后执行一次
modprobe wave5
v4l2-ctl --list-devices | grep -A1 wave5
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

S600 先用 `v4l2-ctl --list-devices` 确认 `wave5-enc` 节点是否存在；没有该节点时，验证脚本自动走软件路径。

```bash
v4l2-ctl --list-devices | grep -A1 wave5
```

</DocScope>

验证脚本（两平台用法相同，自动探测编码节点并打印实际使用的路径）：

```bash
# ffmpeg 验证：采集 -> 硬件 H.264 编码 -> 硬件解码
sh /app/multimedia_v4l2/sample_ffmpeg/ffmpeg_verify.sh /dev/video0 60 /tmp/ffmpeg_verify

# gstreamer 验证：采集 -> 硬件 H.264 编码
sh /app/multimedia_v4l2/sample_gstreamer/gst_verify.sh /dev/video0 30 /tmp/gst_verify
```

脚本从节点读取实际宽高与帧率，起流后先丢弃若干预热帧再送编码，结束时用 `ffprobe` 校验帧数，任何一步失败都以非零退出码结束并打印 `FAIL`。

## 运行效果

ffmpeg 硬件路径（`v4l2m2m` 模式，og05d1s 相机 2592 x 1944 @ 30 fps）：

```shell
root@ubuntu:~# sh /app/multimedia_v4l2/sample_ffmpeg/ffmpeg_verify.sh /dev/video2 60 /tmp/ffmpeg_verify
camera: /dev/video2 2592x1944 30 fps, 15 warm-up frames dropped
hardware encoder: /dev/video1
== formats of /dev/video2
[video4linux2,v4l2 @ 0xaaaadbf828f0] Raw       :        nv12 :           Y/UV 4:2 0 : 2592x1944
== hardware H.264 encode from /dev/video2
codec_name=h264 width=2592 height=1952 frames=60
== hardware decode
hardware decode ok
PASS
```

- `hardware encoder: /dev/video1` 表示探测到 `wave5-enc` 节点，走硬件路径；显示 `none (mediacodec mode)` 时自动改走软件路径（libx264 编码 + 软解码，同样以 `PASS` 结束）。
- `height=1952`：wave5 编码器将 1944 对齐到 16 的倍数，属正常现象。

gstreamer 硬件路径：

```shell
root@ubuntu:~# sh /app/multimedia_v4l2/sample_gstreamer/gst_verify.sh /dev/video2 30 /tmp/gst_verify
camera: /dev/video2 2592x1944 30 fps, 15 warm-up frames dropped
== v4l2src name=cam device=/dev/video2 num-buffers=45 ! video/x-raw,format=NV12,width=2592,height=1944,framerate=30/1 ! v4l2h264enc extra-controls="controls,video_bitrate=8000000" ! filesink location=/tmp/gst_verify/gst_hw.h264
codec_name=h264 width=2592 height=1944 frames=30
== encoder elements
v4l2h264enc: present
v4l2h265enc: present
PASS
```

- gstreamer 的 `v4l2h264enc` 元件在 `wave5-enc` 节点存在后才注册，脚本同时探测节点与元件。
- 无 `wave5-enc` 节点时（mediacodec 模式），脚本改走 `jpegenc` 抓图路径验证采集链路，`== encoder elements` 处显示 `missing`。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `modprobe wave5` 后无节点、dmesg 报 `can't request region ... error -16` | 设备树仍处于 mediacodec 模式，厂商 VPU 节点占用了寄存器区域 | 执行 `codec_mode.sh v4l2m2m` 并重启后再 `modprobe wave5` |
| 脚本输出 `hardware encoder: none` | 当前为 mediacodec 模式或未加载 `wave5` | 确认模式与节点；或接受软件路径验证结果 |
| gstreamer 显示 `v4l2h264enc: missing` | 无 `wave5-enc` 节点，元件未注册 | 同上；节点就位后重新运行脚本 |
| 脚本以 `FAIL` 退出 | 编码输出帧数与预期不符或某步命令失败 | 按脚本打印的失败步骤排查相机节点与编码节点 |
