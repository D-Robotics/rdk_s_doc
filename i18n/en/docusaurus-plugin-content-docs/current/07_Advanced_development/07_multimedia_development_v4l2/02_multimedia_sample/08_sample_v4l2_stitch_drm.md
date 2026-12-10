---
sidebar_position: 8
title: "sample_v4l2_stitch_drm User Guide"
description: "Stitching sample: stitches up to 4 captured channels onto a canvas through HBN STITCH, zero copy on the input side"
---

# sample_v4l2_stitch_drm User Guide

## Overview

Stitches multiple captured channels onto a canvas through HBN STITCH and displays it, up to 4 inputs. Zero copy on the input side: capture buffers are queued as hbmem dmabuf, and only the `share_id` is passed to the stitch node — the kernel imports the very camera buffers.

## Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_stitch_drm
./v4l2_stitch_drm --dev /dev/video0 --dev /dev/video2 --cols 2 --rows 1
```

### Options

| Option | Meaning |
| --- | --- |
| `--dev` | Capture node, repeatable, up to 4 |
| `--cols` / `--rows` | Canvas grid columns and rows |
| `--canvas` | Canvas size in `WxH` form |
| `--buffers` | Buffers per path, default 4 |
| `--seconds` | Run time in seconds, `0` = run forever |
| `--size` | Output size per grid cell |
| `--dump` / `--dump-after` / `--dump-every` | Canvas dump file, start frame and interval |
| `--list` | List available nodes and exit |
