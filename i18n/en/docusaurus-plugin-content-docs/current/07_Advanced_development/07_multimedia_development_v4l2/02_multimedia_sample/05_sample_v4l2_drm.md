---
sidebar_position: 5
title: "sample_v4l2_drm User Guide"
description: "Display sample: captures one or more video nodes onto DRM planes, zero copy end to end with an OSD band"
---

# sample_v4l2_drm User Guide

## Overview

Captures one or more video nodes and presents them on DRM planes, zero copy end to end: hbmem buffers are queued as dmabuf and the display scans out the very buffers the camera wrote. An OSD band shows per-path fps and the active CSC; the CPU never reads the frame data.

## Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_drm
./v4l2_drm --dev /dev/video0 --dev /dev/video2 --seconds 0
```

### Options

| Option | Meaning |
| --- | --- |
| `--dev` | Capture node, repeatable; omitted = all capture nodes of the current scene |
| `--buffers` | Buffers per path, default 4 |
| `--seconds` | Run time in seconds, `0` = run forever |
| `--no-osd` | Disable the OSD band |
| `--hbmem` | Explicitly select hbmem mode (the default) |
| `--list` | List available nodes and exit |
