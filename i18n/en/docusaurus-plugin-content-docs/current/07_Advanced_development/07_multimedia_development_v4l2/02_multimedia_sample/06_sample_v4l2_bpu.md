---
sidebar_position: 6
title: "sample_v4l2_bpu User Guide"
description: "Inference sample: runs YOLOv5x detection with a v4l2 capture node as the frame source, with GDC mesh configs"
---

# sample_v4l2_bpu User Guide

## Overview

Runs YOLOv5x detection with a v4l2 capture node as the frame source, calling the vendor inference wrapper (pre-process, infer, post-process). The GDC mesh configs under `mesh/` crop and scale the camera input to the 672 x 672 model input; the two JSON files correspond to 1080p and 1536p camera inputs.

## Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_bpu
./v4l2_bpu -d /dev/video0 -m model.hbm -l labels.txt
```

### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `-m` | Model file |
| `-l` | Label file |
| `-w` / `-H` | Input width and height |
| `-n` | Frame count |
| `-s` / `-N` | Detection score threshold and NMS threshold |
| `-o` / `-e` | Result save directory and save interval |
