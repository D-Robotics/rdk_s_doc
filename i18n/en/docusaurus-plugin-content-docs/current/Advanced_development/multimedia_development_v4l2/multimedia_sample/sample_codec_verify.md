---
sidebar_position: 9
title: "Hardware Codec Verification"
description: "ffmpeg and gstreamer hardware codec verification: wave5 node check, device tree mode switching and verification scripts"
---

import DocScope from '@site/src/components/DocScope';

# Hardware Codec Verification

`sample_ffmpeg` and `sample_gstreamer` verify V4L2 capture with VPU hardware codecs. Hardware codecs run on the `wave5` V4L2 M2M node; the `mediacodec` and `v4l2m2m` device tree modes are mutually exclusive — only one is active at a time.

:::note Encoder nodes shift camera node numbers
In `v4l2m2m` mode with `wave5` loaded, the wave5 codec nodes take `/dev/video0` and `/dev/video1` and the camera nodes shift (for example from `video0~3` to `video2~5`). In both modes, confirm node identities with `v4l2-ctl --list-devices` or `cat /sys/class/video4linux/videoN/name` before passing them to the scripts.
:::

<DocScope versions=">=5.3.0" products="RDK S100">

On S100 switch with `codec_mode.sh`; the change takes effect after a reboot. In `v4l2m2m` mode load `wave5` once after the reboot:

```bash
cd /app/multimedia_v4l2/sample_codec_mode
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
sh /app/multimedia_v4l2/sample_ffmpeg/ffmpeg_verify.sh /dev/video0 60 /tmp/ffmpeg_verify

# gstreamer: capture -> hardware H.264 encode
sh /app/multimedia_v4l2/sample_gstreamer/gst_verify.sh /dev/video0 30 /tmp/gst_verify
```

The scripts read the actual frame size and rate from the node, drop a few warm-up frames after stream-on before encoding, verify the frame count with `ffprobe` at the end, and exit non-zero with `FAIL` if any step fails.

## Sample output

ffmpeg hardware path (`v4l2m2m` mode, og05d1s camera 2592 x 1944 @ 30 fps):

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

- `hardware encoder: /dev/video1` means a `wave5-enc` node was found and the hardware path runs; with `none (mediacodec mode)` the script automatically runs the software path (libx264 encode + software decode, also ending with `PASS`).
- `height=1952`: the wave5 encoder aligns 1944 up to a multiple of 16 — expected behaviour.

gstreamer hardware path:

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

- The gstreamer `v4l2h264enc` element registers only when a `wave5-enc` node exists; the script probes both the node and the element.
- Without a `wave5-enc` node (mediacodec mode) the script falls back to a `jpegenc` capture path to verify the camera chain, showing `missing` under `== encoder elements`.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| No node after `modprobe wave5`, dmesg shows `can't request region ... error -16` | Device tree still in mediacodec mode; the vendor VPU node holds the register region | Run `codec_mode.sh v4l2m2m`, reboot, then `modprobe wave5` |
| Script prints `hardware encoder: none` | mediacodec mode, or `wave5` not loaded | Confirm mode and node, or accept the software-path result |
| gstreamer shows `v4l2h264enc: missing` | No `wave5-enc` node, element not registered | Same as above; rerun the script once the node is present |
| Script exits with `FAIL` | Encoded frame count mismatch or a step failed | Follow the failing step printed by the script to check the camera and encoder nodes |
