---
sidebar_position: 1
title: "Example Code Introduction"
description: "V4L2 sample code overview: directory layout, build and run instructions, and troubleshooting"
---

# Example Code Introduction

This section introduces the V4L2 sample code, covering capture, metadata reading, encoding, display, BPU inference and multi-channel stitching. The samples share one capture core and demonstrate the driver-allocated and hbmem buffer modes in zero-copy chains. Use the samples for quick evaluation and as a reference for building your own applications.

## Source directory layout

All samples are installed on the board at `/app/multimedia_samples/multimedia_v4l2`, named by function and scenario:

```text
.
├── common              # shared capture core v4l2_video_capture.c
├── Makefile.in         # build configuration
├── sample_codec_mode   # switch the VPU device tree mode (v4l2m2m / mediacodec)
├── sample_ffmpeg       # ffmpeg capture and hardware codec verification script
├── sample_gstreamer    # gstreamer capture and hardware encoding verification script
├── sample_v4l2_bpu     # capture into BPU inference (YOLOv5x), with GDC mesh configs
├── sample_v4l2_capture # minimal capture sample
├── sample_v4l2_drm     # multi-channel capture into DRM display
├── sample_v4l2_encode  # capture into VPU encoding
├── sample_v4l2_gdc_bpu_drm # full chain of GDC correction, BPU inference and DRM display
├── sample_v4l2_meta_ts # metadata node reading and timestamp parsing
└── sample_v4l2_stitch_drm # multi-channel capture stitched through HBN STITCH and displayed
```

## Usage guide

The sources are deployed on the board with the image. Enter the directory, build, and run — taking `sample_v4l2_capture` as an example:

```text
# 1. enter the source directory
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_capture

# 2. build
make

# 3. run
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30
```

`sample_ffmpeg` and `sample_gstreamer` are shell scripts; run them directly with `sh`, no build needed.

Most samples accept `--hbmem` to switch the buffer allocation mode: the default is driver allocation (mmap); `--hbmem` allocates with hbmem and imports the buffers as dmabuf. The differences are described in [Buffer Management and Zero-Copy](../01_multimedia_api/05_buffer.md).

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| Build fails | Missing headers or library mismatch on the board | Confirm the image is 5.3.0; retry after `make clean` |
| `--hbmem` mode fails to queue | `mops` is `ion` | Switch `mops=dma` and reload, see [Switching to V4L2 Mode](../01_multimedia_api/02_mode_switch.md) |
| Codec scripts take the software path | No `wave5-enc` node | Check the device tree mode and node per Hardware Codec Verification |
| Stitch sample has no output | One channel produces no frames | Verify each node single-channel first, then combine |
