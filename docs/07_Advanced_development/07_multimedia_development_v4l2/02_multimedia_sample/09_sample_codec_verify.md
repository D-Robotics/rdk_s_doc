---
sidebar_position: 9
title: "硬编解码验证"
description: "ffmpeg 与 gstreamer 硬编解码验证：wave5 节点确认、设备树模式切换与验证脚本"
---

import DocScope from '@site/src/components/DocScope';

# 硬编解码验证

`sample_ffmpeg` 与 `sample_gstreamer` 验证 V4L2 采集与 VPU 硬件编解码。硬件编解码走 `wave5` 的 V4L2 M2M 节点；`mediacodec` 与 `v4l2m2m` 两种设备树模式二选一，同一时间只有一个生效。

<DocScope versions=">=5.3.0" products="RDK S100">

S100 用 `codec_mode.sh` 切换，切换后重启生效；`v4l2m2m` 模式重启后加载一次 `wave5`：

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_codec_mode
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
sh /app/multimedia_samples/multimedia_v4l2/sample_ffmpeg/ffmpeg_verify.sh /dev/video0 60 /tmp/ffmpeg_verify

# gstreamer 验证：采集 -> 硬件 H.264 编码
sh /app/multimedia_samples/multimedia_v4l2/sample_gstreamer/gst_verify.sh /dev/video0 30 /tmp/gst_verify
```
