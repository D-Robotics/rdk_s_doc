---
sidebar_position: 6
title: "sample_v4l2_bpu User Guide"
description: "Inference sample: runs YOLOv5x detection with a v4l2 capture node as the frame source"
---

# sample_v4l2_bpu User Guide

## Overview

`sample_v4l2_bpu` runs YOLOv5x detection with a v4l2 capture node as the frame source, calling the vendor inference wrapper for NV12→BGR conversion, letterbox scaling to the 672 x 672 model input, BPU inference and detection post-processing. It prints detections per frame and can save JPEGs with drawn boxes at an interval. The capture side always uses hbmem buffers.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 capture node<br/>hbmem buffers]
    B --> C[Vendor pre-process<br/>NV12→BGR→letterbox 672x672]
    C --> D[BPU inference YOLOv5x]
    D --> E[Post-process<br/>boxes + classes + scores]
    E --> F[Terminal output / JPEG]
```

This sample demonstrates the standard inference path, with pre-processing inside the vendor wrapper. For a zero-copy crop-scale → infer → display chain, see [sample_v4l2_gdc_bpu_drm](./07_sample_v4l2_gdc_bpu_drm.md).

## Source code and directory layout

The sample sources are at `/app/multimedia_v4l2/sample_v4l2_bpu`:

```shell
── sample_v4l2_bpu
   ├── v4l2_bpu.c       # sample main program
   ├── v4l2_bpu         # prebuilt binary
   ├── mesh             # GDC mesh configs (used by sample_v4l2_gdc_bpu_drm, see its guide)
   └── Makefile
```

The inference wrapper comes from the vendor code shipped in the image (`/app/cdev_demo/bpu`: the YOLOv5x wrapper and BPU utilities), referenced automatically by the Makefile.

## Build

```shell
cd /app/multimedia_v4l2/sample_v4l2_bpu
make
```

## Running

### How to run

```bash
cd /app/multimedia_v4l2/sample_v4l2_bpu
./v4l2_bpu -d /dev/video0 -n 120 -o /tmp/bpu_out -e 60
```

Model and labels have defaults (on the S100 image: `/opt/hobot/model/s100/basic/yolov5x_672x672_nv12.hbm` and `/app/res/labels/coco_classes.names`); no need to pass them explicitly unless required.

### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `-m` | Model file, default the image-built yolov5x 672 x 672 NV12 model |
| `-l` | Label file, default COCO 80 classes |
| `-w` / `-H` | Requested input width and height; the negotiated node format wins |
| `-n` | Frame count, default 300 |
| `-s` / `-N` | Detection score threshold and NMS threshold (percent, default 25 / 45) |
| `-o` / `-e` | Result save directory and save interval (one JPEG every N frames) |

### Sample output

og05d1s module (2592 x 1944 @ 30 fps), 120 frames with a result image every 60 frames:

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_bpu# ./v4l2_bpu -d /dev/video0 -n 120 -o /tmp/bpu_out -e 60
[UCP]: UCP version = 3.16.3
...(inference library version logs)
capture: /dev/video0 NV12 2592x1944
model: /opt/hobot/model/s100/basic/yolov5x_672x672_nv12.hbm, classes: 80
frame 1: scissors 0.31 [22,1101,655,1859]
...(one line per detected object per frame)
frame 120: toothbrush 0.26 [1,1040,657,1672]
frame 120: 32.6 ms/frame, dets=1
summary: 120 frames, 28.88 fps, 32.6 ms/frame infer, 97 detections
```

- One line per detected object: class, score and box coordinates in the camera coordinate system.
- A timing line prints every 30 frames; the `summary` reports total frames, overall fps, mean inference time per frame and total detections.
- With `-o`/`-e`, the save directory receives `bpu_f0060.jpg`, `bpu_f0120.jpg`, … with drawn boxes for verifying detection quality.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| Capture open fails | Camera stack not up, or `mops` is not `dma` (this sample always captures with hbmem) | Confirm `mops=dma` and the chain per [Switching to V4L2 Mode](../01_multimedia_api/02_mode_switch.md) |
| `classes: 0` | Wrong label file path; boxes show class `?` | Point `-l` at a valid label file |
| No detections | Score threshold too high, or no targets in scene | Lower `-s`; check the saved JPEGs for scene content |
| fps well below 30 | Inference time exceeds the frame period — the sample keeps up by draining to the newest frame | Watch the `ms/frame` metric; use a smaller model for higher rates |
