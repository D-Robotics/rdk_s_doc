---
sidebar_position: 4
title: "sample_capture_encode User Guide"
description: "Encoding sample: captures NV12 frames and sends them to the VPU for encoding as H.264, H.265 or JPEG; camera and encoder share buffers, with no CPU copy of frame data"
---

# sample_capture_encode User Guide

## Overview

`sample_capture_encode` takes NV12 frames from a V4L2 capture node and sends them to the VPU for encoding as H.264, H.265 or JPEG. The capture buffers are obtained in driver-allocated (mmap) mode; the fd and physical address of each buffer are filled directly into the external frame buffers of the MediaCodec encoder, so the camera and the encoder share the same memory and frame data is never copied by the CPU. The encoding loop is synchronous: after a frame is queued, the program waits for its bitstream to come back and be written to disk before taking the next frame. JPEG differs only at the output end: each frame is written to its own file instead of being appended to the same bitstream file.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 capture node<br/>mmap buffers]
    B --> C[MediaCodec external frame buffers<br/>fd + physical address]
    C --> D[VPU encoder<br/>h264 / h265 / jpeg]
    D --> E[Bitstream file or one JPEG per frame]
```

The encoding parameters are fixed in the program: H.264 and H.265 use 30 fps, a CBR (Constant Bit Rate) target bitrate of 8000 kbps and a GOP (Group of Pictures) of 30 frames. The JPEG quality factor is 90. The program runs until Ctrl-C.

## Source code and directory layout

The sample source is at `/app/multimedia_samples_v4l2/sample_capture_encode`, with the following layout:

```shell
── sample_capture_encode
   ├── sample_capture_encode.c   # sample main program
   ├── Makefile                  # links libhbmem, libalog and libmultimedia
   └── sample_capture_encode     # executable produced by make
```

## Build

Run `make` in the source directory to build the sample:

```shell
cd /app/multimedia_samples_v4l2/sample_capture_encode
make
```

## Running

### Preparations before running

#### Verified environment

The node numbers and run output on this page come from the environment below; the overall description of the hardware connection, scenes and node numbers is in [Sample running environment](./overview.md#sample-running-environment).

Before the verification run, the following scripts were executed in turn as root under `/app/multimedia_samples_v4l2`. When using a KANKAN camera module for the first time, first run `sh script/install_dtb_overlay.sh` so that U-Boot loads the camera dtbo of this board (no change is made if it is already configured; the board reboots automatically after a change). For what each script does, see [Board-side configuration scripts](./overview.md#board-side-configuration-scripts); for the manual steps, see [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).

```shell
cd /app/multimedia_samples_v4l2
sh script/switch_codec_api.sh mediacodec              # Switch the device tree to mediacodec mode; a reboot is required for the change to take effect
reboot
# After the reboot the camera link is back in HBN mode; return to this directory and continue
cd /app/multimedia_samples_v4l2
sh script/switch_hbn_to_v4l2.sh
sh script/install_sensor_sc233hgs_isx031_og05d1s.sh
sh script/scene_preset.sh gdc_disable
```

#### Changing the environment

- Wire the cameras according to your own setup: the mapping between the GMSL deserializer ports and the MIPI interfaces, and how the sensor modules are connected, are described in [Hardware usage guide](./overview.md#hardware-usage-guide).
- Switch to V4L2 mode: the steps to unload the HBN drivers, load the V4L2 drivers and start `isp_service` are in [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).
### Running the sample

```shell
cd /app/multimedia_samples_v4l2/sample_capture_encode
./sample_capture_encode -d 4 --codec h264
./sample_capture_encode -d 4 --codec h265
./sample_capture_encode -d 4 --codec jpeg
```

The program keeps encoding and prints statistics after it is stopped with Ctrl-C.

### Options

| Option | Meaning |
| --- | --- |
| `-d N` | Number of the capture node `/dev/videoN`, required |
| `--codec h264\|h265\|jpeg` | Encoding format, default `h264`; `h265` can also be written `hevc`, `jpeg` can also be written `jpg`, case-insensitive |

The encoding resolution is taken from the negotiated result of the capture node (`G_FMT`) and cannot be specified manually. The output is written to the current directory: `video_<node>_<width>x<height>_30.264` for H.264, `.265` for H.265, and one `video_<node>_<width>x<height>_30_<frame>.jpeg` per frame for JPEG. The 30 in the file name is the frame rate configured on the encoder. Exit code: 0 if at least one frame of bitstream was written, 1 otherwise.

### Expected output

og05d1s stereo module (2592 x 1944 @ 30 fps); in `mediacodec` mode this camera is `/dev/video4`. H.264 encoding, stopped with Ctrl-C after 5 s:

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture_encode# ./sample_capture_encode -d 4 --codec h264
capture: /dev/video4 NV12 2592x1944 stride=2592 sizeimage=7558272 MMAP 12 buffers
buf0: fd=5 phys=0x4051b0000
... (omitted, 12 buffers in total)
encoder: h264 2592x1944 30fps 8000kbps zero-copy
summary: captured=132 encoded=132 bytes=77368090
output: video_4_2592x1944_30.264
bitrate: measured 140669 kbps over 132 frames, target 8000 kbps
bitrate misses the target by more than 25%: the CBR loop keeps
the stream near its initial QP on this platform
```

- On the `summary` line, equal `captured` and `encoded` counts mean every captured frame was encoded, and `bytes` is the total size of the bitstream; `ffprobe` parses the output as an h264 2592x1944 stream.
- The `bitrate:` line converts the measured bitrate from the bitstream size and the encoding frame rate. On this platform the H.264 CBR loop keeps the QP (Quantization Parameter) near its initial value; when the measured bitrate is clearly above the target and exceeds the 25% tolerance, the program prints a notice in the last two lines. This is how the encoding library behaves on this platform; the program does not expose a bitrate parameter.
- The file size grows with the measured bitrate: 77 MB for the 132 frames in this run. Before running for a long time, make sure the partition holding the current directory has enough free space.

H.265 and JPEG:

```shell
./sample_capture_encode -d 4 --codec h265
summary: captured=150 encoded=150 bytes=31850208
output: video_4_2592x1944_30.265
bitrate: measured 50960 kbps over 150 frames, target 8000 kbps

./sample_capture_encode -d 4 --codec jpeg
summary: captured=110 encoded=110 bytes=146531296
output: 110 files, video_4_2592x1944_30_0000.jpeg .. _0109.jpeg
```

The H.265 output is parsed by `ffprobe` as hevc 2592x1944. The JPEG output is mjpeg 2592x1944, the number of files equals the number of encoded frames, and no `bitrate:` line is printed.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| Prints `[VDI] Fail to open vpu driver` and `[MCAPP] Unknown product id: -1`, then exits with status 1 without a `summary` line | The device tree is in `v4l2m2m` mode and `/dev/vpu` does not exist | Run `sh script/switch_codec_api.sh mediacodec` and reboot; after the reboot confirm with `ls /dev/vpu` |
| Measured bitrate far above the 8000 kbps target | The CBR loop on this platform keeps the initial QP, so the bitrate is not pushed down to the target | The program's notice is expected; when a lower bitrate is needed, use the `wave5` encoder as described in [sample_ffmpeg User Guide](./sample_ffmpeg.md) and [sample_gstreamer User Guide](./sample_gstreamer.md) |
| `stride ... refusing to run as packed` | The stride of the capture node output differs from the width; feeding the encoder with a packed layout would misalign the image | Use an NV12 node whose stride equals the width (a node with ISP output) |
| `--codec expects h264, h265 or jpeg` | Invalid encoding format argument | Change it to `h264`, `h265` or `jpeg` as prompted |
| `S_FMT: Invalid argument` | `-d` does not point to a video capture node, or the camera link on that path is not up | Confirm the node with `cat /sys/class/video4linux/videoN/name`; for link problems see Troubleshooting in [sample_capture User Guide](./sample_v4l2_capture.md) |
