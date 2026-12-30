---
sidebar_position: 9
title: "sample_ffmpeg User Guide"
description: "FFmpeg hardware encoding sample: captures NV12 frames through FFmpeg's v4l2 input, encodes them with h264_v4l2m2m / hevc_v4l2m2m on wave5, and writes a raw bitstream VLC can play"
---

# sample_ffmpeg User Guide

## Overview

`sample_ffmpeg` uses the FFmpeg libraries to chain V4L2 capture into `wave5` hardware encoding: the `v4l2` input (libavdevice, opens `/dev/videoN` with `input_format=nv12`) reads NV12 frames, each captured packet is wrapped into an AVFrame that references its mmap buffer, and the frame is handed to the `h264_v4l2m2m` (H.264) or `hevc_v4l2m2m` (H.265) encoder, which copies it into its own OUTPUT buffers in `send_frame`; there is no CPU copy between the AVFrame and the encoder input. The bitstream is written as a raw elementary stream until the program is stopped with Ctrl-C. Hardware encoding only: without a `wave5` node the program prints `FAIL` and exits, with no fallback to software encoding.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 capture node]
    B --> C[FFmpeg v4l2 input<br/>AVFrame references mmap buffer]
    C --> D[h264_v4l2m2m / hevc_v4l2m2m<br/>wave5 hardware encoding]
    D --> E[filter_units removes AUD]
    E --> F[Raw bitstream file]
```

`wave5` places an AUD (Access Unit Delimiter) NAL (Network Abstraction Layer) unit before every frame, while the raw-stream demuxer of VLC 3.x only probes files that start with an SPS (Sequence Parameter Set) or VPS (Video Parameter Set), so files containing AUDs cannot be played. Before writing, the program removes the AUDs with the `filter_units` bitstream filter (NAL type 9 for H.264, 35 for H.265), so the output file opens directly in VLC. The encoding parameters are fixed at a GOP (Group of Pictures) of 30 frames and a target bitrate of 8 000 000 bps. The program does not flush the encoder on exit: `wave5` does not flag the last V4L2 buffer during drain, so a flush would block forever, and the last few frames stay inside the encoder.

## Source code and directory layout

The sample sources are at `/app/multimedia_samples_v4l2/sample_ffmpeg`:

```shell
── sample_ffmpeg
   ├── sample_ffmpeg_capture_encode.c   # Sample main program
   ├── Makefile                         # Pulls in libavformat, libavcodec, libavdevice and libavutil directly with gcc and pkg-config
   └── sample_ffmpeg_capture_encode     # Executable produced by make
```

The Makefile does not include the shared `Makefile.in`, and the program does not depend on the hobot libraries.

## Build

```shell
cd /app/multimedia_samples_v4l2/sample_ffmpeg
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
cd /app/multimedia_samples_v4l2/sample_ffmpeg
./sample_ffmpeg_capture_encode -d 6 --codec h264
./sample_ffmpeg_capture_encode -d 6 --codec h265
```

The program keeps encoding; Ctrl-C writes the file trailer and prints the statistics.

### Options

| Option | Meaning |
| --- | --- |
| `-d <n>` | Camera node number, opened as `/dev/video<n>`, required |
| `--codec h264\|h265` | `h264` maps to `h264_v4l2m2m`, `h265` maps to `hevc_v4l2m2m`, required |
| `-h` | Print the usage and exit |

Both arguments are required; if either is missing the program prints the usage and exits with status 1. The output is written to the current directory as `video_<n>_<width>x<height>_<fps>.264` or `.265`, with width, height and frame rate taken from the node.

### Expected output

`v4l2m2m` mode, og05d1s stereo module (2592 x 1944 @ 30 fps); when `wave5` is loaded before the camera driver, the camera node is `/dev/video6` and the encoder is `/dev/video1`. H.264 encoding stopped with Ctrl-C after 6 s:

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_ffmpeg# ./sample_ffmpeg_capture_encode -d 6 --codec h264
camera: /dev/video6 2592x1944 30/1 fps
[h264_v4l2m2m @ 0xaaaad9e83d20] Using device /dev/video1
[h264_v4l2m2m @ 0xaaaad9e83d20] driver 'wave5-enc' on card 'wave5-enc' in mplane mode
[h264_v4l2m2m @ 0xaaaad9e83d20] requesting formats: output=NV12/nv12 capture=H264/none
video_6_2592x1944_30.264: 169 frames in, 169 packets out (interrupted)
PASS
```

- The `camera:` line gives the width, height and frame rate negotiated on the node; the `driver 'wave5-enc'` line means the encoder is bound to the `wave5` node.
- `N frames in, N packets out` means the number of frames sent to the encoder equals the number of bitstream packets written; the trailing `PASS` means the output file was finalized properly.
- `ffprobe` reports h264 2592x1952, 169 frames: `wave5` aligns 1944 up to the next multiple of 16, 1952, which is the encoder's alignment behaviour. H.265 likewise prints `N frames in, N packets out` and `PASS`, and `ffprobe` reports hevc 2592x1952.
- The output frame count being slightly lower than the number of frames captured from the camera is normal: the program does not flush the encoder on exit, so the last few frames stay inside the encoder.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `FAIL: open h264_v4l2m2m (wave5 node present? modprobe wave5)`, possibly preceded by `can't configure encoder` | No `wave5` node: the device tree is in `mediacodec` mode, or `modprobe wave5` was not run after the reboot (the same error appears when the module is loaded but has no node) | Switch the mode as described in Changing the environment, reboot, load `wave5`, confirm the node with `v4l2-ctl --list-devices`, then run again |
| `FAIL: /dev/videoN reports no usable frame rate (0/0); the node must support VIDIOC_G_PARM` | The node is a CIM direct-output node that does not report a frame rate | Use a node with ISP output instead, and confirm with `v4l2-ctl -d /dev/videoN --get-parm` that `Frames per second` can be read |
| `FAIL: unknown codec 'xxx'`, or the usage is printed directly | `--codec` has an invalid value, or `-d` / `--codec` is missing | Change it to `h264` or `h265`; both arguments are required |
| The output file is a few frames shorter than expected | The program does not flush the encoder on exit | This is expected; run longer if more frames are needed |
| Exit code 124 when run under `timeout` | 124 is the value `timeout` returns after sending SIGINT, not the program's own exit code | Add `--preserve-status` when the program's own exit code is needed, or stop it with Ctrl-C directly |
