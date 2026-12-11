---
sidebar_position: 4
title: "sample_v4l2_encode User Guide"
description: "Encoding sample: captures NV12 frames and encodes them with the VPU as H.264 or H.265 with no CPU copy"
---

# sample_v4l2_encode User Guide

## Overview

`sample_v4l2_encode` captures NV12 frames and encodes them with the VPU as an H.264 or H.265 stream. The fd and physical address of the capture buffer go straight into the encoder's external frame buffers — camera and encoder share one buffer with no CPU copy.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 capture node]
    B --> C[Shared frame buffers<br/>fd + phys]
    C --> D[VPU encoder<br/>h264 / h265]
    D --> E[Bitstream file]
```

This sample uses the vendor VPU driver (mediacodec mode). ffmpeg / gstreamer verification on the `wave5` hardware codec is covered in [Hardware Codec Verification](./09_sample_codec_verify.md); the two modes are mutually exclusive.

## Source code and directory layout

The sample sources are at `/app/multimedia_v4l2/sample_v4l2_encode`:

```shell
── sample_v4l2_encode
   ├── v4l2_encode.c   # sample main program
   ├── v4l2_encode     # prebuilt binary
   └── Makefile
```

## Build

```shell
cd /app/multimedia_v4l2/sample_v4l2_encode
make
```

## Running

### How to run

```bash
cd /app/multimedia_v4l2/sample_v4l2_encode
./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 -w 2592 -h 1944 --kbps 8000
```

:::note Encoding size must match the capture
`-w`/`-h` must equal the actual output of the capture node (query with `v4l2-ctl -d /dev/video0 --get-fmt-video`). The sample validates the stride at startup and refuses to run with `stride 2592 != width 1920, refusing to run as packed` when the encoding width does not match the capture stride — pass the actual size as prompted.
:::

### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `-o` | Output bitstream file, suffix `.h264` / `.h265` |
| `--codec` | `h264` or `h265` |
| `-w` / `-h` | Encoding width and height, default 1920 x 1080, must match the capture output |
| `--fps` | Frame rate, default 30 |
| `--kbps` | Target bitrate, default 8000 |
| `--init-qp` | Initial QP, default decided by the encoder library |
| `--frames` / `--seconds` | Frame count or run time |
| `--skip` | Frames dropped after streaming starts |
| `--hbmem` | Allocate buffers with hbmem |

### Sample output

H.264, og05d1s module 2592 x 1944 @ 30 fps, 90 frames:

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_encode# ./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 -w 2592 -h 1944 --kbps 8000 --frames 90
encoder: H264 2592x1944 30fps 8000kbps zero-copy
rate control: CBR, initial QP from the library
capture: NV12 2592x1944 stride=2592 sizeimage=7558272 mode=MMAP(driver)
[ERROR][][vdi_osal.c:166] ... Component venc_reader isn't ready! Please wait for a moment.
...(VPU firmware warm-up logs at stream start, encoding is unaffected)
summary: captured=90 encoded=90 bytes=39097832
bitrate: measured 104261 kbps over 90 frames, target 8000 kbps
bitrate misses the target by more than 25%: the rate controller
keeps the stream near its initial QP, adjust --init-qp
```

- The `summary` line confirms all 90 frames were captured and encoded; the output file is 39 097 832 bytes and ffprobe parses it as an h264 2592x1944 stream.
- `venc_reader isn't ready` is VPU firmware warm-up output at stream start; it disappears once the first frames are encoded and is not an error.
- See troubleshooting below for the measured-bitrate advisory.

H.265 and hbmem modes:

```shell
./v4l2_encode -d /dev/video0 -o /tmp/out.h265 --codec h265 -w 2592 -h 1944 --kbps 8000 --frames 90
./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 -w 2592 -h 1944 --frames 60 --hbmem
```

H.265 also ends with `summary: captured=90 encoded=90`; in hbmem mode the `capture:` line shows `mode=DMABUF(hbmem)`.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `stride ... refusing to run as packed` | `-w`/`-h` do not match the capture output | Pass the actual capture size (2592 x 1944 in this example) |
| Measured bitrate far above the `--kbps` target | The CBR rate controller stays near its initial QP during startup | Raise `--init-qp` as the program suggests, or accept the higher startup bitrate |
| Cannot open the encoder | Device tree is in `v4l2m2m` mode, vendor VPU node disabled | Switch back to mediacodec mode, see [Hardware Codec Verification](./09_sample_codec_verify.md) |
| `--hbmem` mode fails to queue | `mops` is `ion` | Switch `mops=dma` and reload, see [Switching to V4L2 Mode](../01_multimedia_api/02_mode_switch.md) |
