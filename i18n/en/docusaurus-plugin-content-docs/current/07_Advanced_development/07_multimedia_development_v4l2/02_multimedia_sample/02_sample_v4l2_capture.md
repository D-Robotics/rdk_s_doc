---
sidebar_position: 2
title: "sample_v4l2_capture User Guide"
description: "Minimal capture sample: grabs NV12 frames from a capture node, with driver-allocated or hbmem buffers"
---

# sample_v4l2_capture User Guide

## Overview

Minimal capture sample: grabs NV12 frames from a capture node and saves them. Uses driver-allocated (mmap) buffers by default; `--hbmem` switches to hbmem allocation imported as dmabuf, which additionally carries `share_id`.

## Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_capture
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30 --hbmem
```

### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `-w` / `-h` | Width and height, default 1920 x 1080 |
| `--buffers` | Buffer count, default 6 |
| `--frames` | Frame count |
| `--seconds` | Run time in seconds; alternative to `--frames` |
| `--save` | Output file path |
| `--save-skip` | Frames dropped before saving, waiting for exposure to converge |
| `--hbmem` | Allocate buffers with hbmem |
