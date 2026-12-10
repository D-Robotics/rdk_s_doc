---
sidebar_position: 7
title: "sample_v4l2_gdc_bpu_drm User Guide"
description: "Full-chain sample: GDC correction, BPU inference and DRM display with a zero-copy frame path"
---

# sample_v4l2_gdc_bpu_drm User Guide

## Overview

Full-chain sample of GDC correction, BPU inference and DRM display: the capture buffer serves as both the BPU input and the DRM scanout surface — zero copy in the frame path; detection boxes are drawn on a separate OSD plane, never into the video buffer.

## Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_gdc_bpu_drm
./v4l2_gdc_bpu_drm -d /dev/video0 --gdc-mesh mesh/gdc672.bin --seconds 0
```

### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `--gdc-mesh` | GDC mesh bin file |
| `--gdc-in` | GDC input size in `WxH` form |
| `-m` / `-l` | Model file and label file |
| `--frames` / `--seconds` | Frame count or run time |
| `--score` / `--nms` | Detection score threshold and NMS threshold |
| `--no-osd` | Disable the OSD plane |
