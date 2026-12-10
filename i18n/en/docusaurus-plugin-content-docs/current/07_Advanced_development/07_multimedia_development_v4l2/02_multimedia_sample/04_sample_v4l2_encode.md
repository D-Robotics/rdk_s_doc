---
sidebar_position: 4
title: "sample_v4l2_encode User Guide"
description: "Encoding sample: captures NV12 frames and encodes them with the VPU as H.264 or H.265 with no CPU copy"
---

# sample_v4l2_encode User Guide

## Overview

Captures NV12 frames and encodes them with the VPU as H.264 or H.265. The fd and physical address of the capture buffer go straight into the encoder's external frame buffers — camera and encoder share one buffer with no CPU copy.

## Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_encode
./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 --kbps 8000
```

### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `-o` | Output bitstream file |
| `--codec` | `h264` or `h265` |
| `-w` / `-h` | Width and height, default 1920 x 1080 |
| `--fps` | Frame rate, default 30 |
| `--kbps` | Bitrate, default 8000 |
| `--frames` / `--seconds` | Frame count or run time |
| `--skip` | Frames dropped after streaming starts |
| `--hbmem` | Allocate buffers with hbmem |
