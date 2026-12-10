---
sidebar_position: 9
title: "Hardware Codec Verification"
description: "ffmpeg and gstreamer hardware codec verification: wave5 node check, device tree mode switching and verification scripts"
---

import DocScope from '@site/src/components/DocScope';

# Hardware Codec Verification

`sample_ffmpeg` and `sample_gstreamer` verify V4L2 capture with VPU hardware codecs. Hardware codecs run on the `wave5` V4L2 M2M node; the `mediacodec` and `v4l2m2m` device tree modes are mutually exclusive — only one is active at a time.

<DocScope versions=">=5.3.0" products="RDK S100">

On S100 switch with `codec_mode.sh`; the change takes effect after a reboot. In `v4l2m2m` mode load `wave5` once after the reboot:

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_codec_mode
sh codec_mode.sh v4l2m2m
reboot

# once after the reboot
modprobe wave5
v4l2-ctl --list-devices | grep -A1 wave5
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

On S600 first confirm that a `wave5-enc` node is present in `v4l2-ctl --list-devices`; without the node the verification scripts run the software path automatically.

```bash
v4l2-ctl --list-devices | grep -A1 wave5
```

</DocScope>

Verification scripts (same usage on both platforms; they probe the encoder node and print the path in use):

```bash
# ffmpeg: capture -> hardware H.264 encode -> hardware decode
sh /app/multimedia_samples/multimedia_v4l2/sample_ffmpeg/ffmpeg_verify.sh /dev/video0 60 /tmp/ffmpeg_verify

# gstreamer: capture -> hardware H.264 encode
sh /app/multimedia_samples/multimedia_v4l2/sample_gstreamer/gst_verify.sh /dev/video0 30 /tmp/gst_verify
```
