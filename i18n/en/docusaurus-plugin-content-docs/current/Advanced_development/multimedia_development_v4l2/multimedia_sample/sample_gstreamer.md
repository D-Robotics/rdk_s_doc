---
sidebar_position: 10
title: "sample_gstreamer User Guide"
description: "GStreamer hardware encoding sample: v4l2src capture feeding the v4l2h264enc / v4l2h265enc elements on wave5, producing a raw bitstream with fixed profile and level and no AUD"
---

# sample_gstreamer User Guide

## Overview

`sample_gstreamer` uses GStreamer to chain V4L2 capture into `wave5` hardware encoding. The pipeline it builds is `v4l2src ! v4l2h264enc (or v4l2h265enc) ! capsfilter ! filesink`: `v4l2src` captures NV12 frames from `/dev/videoN`, the `v4l2` encoder element hands them to `wave5`, the `capsfilter` pins the profile and level of the bitstream, and `filesink` writes the raw elementary stream to the current directory until the program is stopped with Ctrl-C. Hardware encoding only: the encoder elements are registered only when the `wave5` node exists; without it the program prints `FAIL` and exits, with no fallback to software encoding.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2src<br/>mmap capture]
    B --> C[v4l2h264enc / v4l2h265enc<br/>wave5 hardware encoding]
    C --> D["capsfilter<br/>profile and level pinned<br/>H.264 high 5.1 / H.265 main 5.1"]
    D --> E[filesink<br/>raw bitstream file]
```

Two settings in the pipeline address playback compatibility. First, `wave5` places an AUD (Access Unit Delimiter) NAL (Network Abstraction Layer) unit before every frame, while the raw-stream demuxer of VLC 3.x only probes files that start with an SPS (Sequence Parameter Set) or VPS (Video Parameter Set); the program turns `generate_access_unit_delimiters` off through the encoder element's `extra-controls`. Second, without a `capsfilter` the encoder element negotiates baseline@1.0, and GStreamer writes that level back to the driver at stream-on, so the SPS declares a level that does not match a 1080p or 5-megapixel stream and VLC refuses to play the file; the `capsfilter` pins H.264 to high@5.1 and H.265 to main@5.1, and `extra-controls` cannot replace this setting.

The buffer path is not zero-copy: `v4l2src` captures with mmap (4 buffers), and the encoder element copies each frame into its own 2 mmap input buffers. The dmabuf import path is not usable: the camera node is single-planar and exports one dmabuf per NV12 frame, whereas GStreamer picks NM12 (two planes, two fds) on the multi-planar `wave5` node. The program does not set a bitrate; it is determined by the `wave5` driver default.

## Source code and directory layout

The sample sources are at `/app/multimedia_samples_v4l2/sample_gstreamer`:

```shell
── sample_gstreamer
   ├── sample_gst_capture_encode.c   # Sample main program
   ├── Makefile                      # Includes the parent Makefile.in and pulls in gstreamer-1.0 with pkg-config
   └── sample_gst_capture_encode     # Executable produced by make
```

The program does not depend on the hobot libraries.

## Build

```shell
cd /app/multimedia_samples_v4l2/sample_gstreamer
make
```

## Running

### Preparations before running

#### Verified environment

The node numbers and run output on this page come from the environment below; the overall description of the hardware connection, scenes and node numbers is in [Sample running environment](./overview.md#sample-running-environment).

Before the verification run, the following scripts were executed in turn as root under `/app/multimedia_samples_v4l2`. When using a KANKAN camera module for the first time, first run `sh script/install_dtb_overlay.sh` so that U-Boot loads the camera dtbo of this board (no change is made if it is already configured; the board reboots automatically after a change). For what each script does, see [Board-side configuration scripts](./overview.md#board-side-configuration-scripts); for the manual steps, see [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).

```shell
cd /app/multimedia_samples_v4l2
sh script/switch_codec_api.sh v4l2m2m                 # Switch the device tree to v4l2m2m mode; a reboot is required for the change to take effect
reboot
# After the reboot the camera link is back in HBN mode; return to this directory and continue
cd /app/multimedia_samples_v4l2
sh script/switch_hbn_to_v4l2.sh
sh script/install_sensor_sc233hgs_isx031_og05d1s.sh
sh script/scene_preset.sh gdc_disable
modprobe wave5                                          # In v4l2m2m mode, load wave5 once after the reboot; v4l2-ctl --list-devices then shows the wave5 nodes
```

#### Changing the environment

- Wire the cameras according to your own setup: the mapping between the GMSL deserializer ports and the MIPI interfaces, and how the sensor modules are connected, are described in [Hardware usage guide](./overview.md#hardware-usage-guide).
- Switch to V4L2 mode: the steps to unload the HBN drivers, load the V4L2 drivers and start `isp_service` are in [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).
### Running the sample

```shell
cd /app/multimedia_samples_v4l2/sample_gstreamer
./sample_gst_capture_encode -d 6 --codec h264
./sample_gst_capture_encode -d 6 --codec h265
```

The first Ctrl-C stops the main loop and sets the pipeline to NULL to drain the encoder; if the drain hangs, a second Ctrl-C ends the process directly.

### Options

| Option | Meaning |
| --- | --- |
| `-d <n>` | Camera node number, opened as `/dev/video<n>`, required |
| `--codec h264\|h265` | `h264` maps to `v4l2h264enc`, `h265` maps to `v4l2h265enc`, required |
| `-h` | Print the usage and exit |

Both arguments are required; if either is missing the program prints the usage and exits with status 1. The output is written to the current directory as `video_<n>_<width>x<height>_<fps>.264` or `.265`.

### Expected output

`v4l2m2m` mode, og05d1s stereo module (2592 x 1944 @ 30 fps); when `wave5` is loaded before the camera driver, the camera node is `/dev/video6`. H.264 encoding stopped with Ctrl-C after 6 s:

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_gstreamer# ./sample_gst_capture_encode -d 6 --codec h264
camera: /dev/video6 2592x1944 30 fps
== v4l2src device=/dev/video6 ! v4l2h264enc ! 'video/x-h264,profile=(string)high,level=(string)5.1' ! filesink location=video_6_2592x1944_30.264
Ctrl+C: stopping, draining the encoder
PASS
```

- The `camera:` line is the width, height and frame rate reported by the node; the `==` line is the pipeline actually built.
- `Ctrl+C: stopping, draining the encoder` means the stop signal was received and the encoder is being drained; the trailing `PASS` means the pipeline ended normally.
- `ffprobe` reports H.264 High profile, 2592x1944, level 51 (that is, 5.1); for H.265 it reports Main profile, level 153 (that is, 5.1).
- In this run 6 s produced 22 MB; the bitrate is clearly above the 8 Mbps target of [sample_ffmpeg User Guide](./sample_ffmpeg.md) because the program does not set a bitrate.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `FAIL: element v4l2h264enc not found (wave5 node present? modprobe wave5)` | No `wave5` node: the device tree is in `mediacodec` mode, or `modprobe wave5` was not run after the reboot (the element is likewise not registered when the module is loaded but has no node) | Switch the mode as described in Changing the environment, reboot, load `wave5`, confirm the node with `v4l2-ctl --list-devices`, then run again |
| `FAIL: /dev/videoN reports no usable format or frame rate; the node must support VIDIOC_G_PARM` | The node is a CIM direct-output node that does not report a frame rate | Use a node with ISP output instead, and confirm with `v4l2-ctl -d /dev/videoN --get-parm` that `Frames per second` can be read |
| `FAIL: unknown codec 'xxx'`, or the usage is printed directly | `--codec` has an invalid value, or `-d` / `--codec` is missing | Change it to `h264` or `h265`; both arguments are required |
| A file produced by a hand-built GStreamer pipeline parses with `ffprobe` but VLC does not play it | The pipeline did not pin the profile/level with a `capsfilter`, or left the AUD on | Build the pipeline with the `capsfilter` and `extra-controls` settings of this sample; its output has a fixed profile/level and no AUD |
| Output bitrate higher than expected | The program does not set a bitrate; the `wave5` driver default applies | Edit `EXTRA_CONTROLS` in the source and append `video_bitrate=<bps>`, or use [sample_ffmpeg User Guide](./sample_ffmpeg.md), which is fixed at 8 Mbps |
| Exit code 124 when run under `timeout` | 124 is the value `timeout` returns after sending SIGINT, not the program's own exit code | Add `--preserve-status` when the program's own exit code is needed, or stop it with Ctrl-C directly |
