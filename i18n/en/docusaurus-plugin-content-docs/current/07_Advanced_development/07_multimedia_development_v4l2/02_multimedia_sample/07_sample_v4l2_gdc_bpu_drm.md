---
sidebar_position: 7
title: "sample_v4l2_gdc_bpu_drm User Guide"
description: "Full-chain sample: GDC correction, BPU inference and DRM display with a zero-copy frame path"
---

# sample_v4l2_gdc_bpu_drm User Guide

## Overview

`sample_v4l2_gdc_bpu_drm` demonstrates a zero-copy inference-and-display chain: GDC hardware crops and scales the camera input to 672 x 672 per the mesh, so the capture node outputs the model input size directly; the same capture buffer serves both as the BPU input (sysMem alias of its physical address) and as the DRM scanout surface — no CPU copy anywhere in the frame path. Detection boxes are drawn on a separate ARGB OSD plane, never into the video buffer.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[GDC<br/>mesh crop+scale to 672x672]
    B --> C[v4l2 capture node]
    C --> D[BPU inference YOLOv5x]
    C --> E[DRM video plane]
    F[OSD overlay<br/>boxes in ARGB] --> G[Monitor]
    D -.boxes.-> F
    E --> G
```

## Source code and directory layout

The sample sources are at `/app/multimedia_v4l2/sample_v4l2_gdc_bpu_drm`:

```shell
── sample_v4l2_gdc_bpu_drm
   ├── v4l2_gdc_bpu_drm.c   # sample main program
   ├── v4l2_gdc_bpu_drm     # prebuilt binary
   ├── drm_display.o        # vendor DRM wrapper objects
   ├── drm_osd.o
   └── Makefile
```

The GDC mesh JSON configs and notes live under `../sample_v4l2_bpu/mesh/`.

## Prerequisites

### 1. The scene table must route through a GDC entity

The mesh is delivered with `V4L2_CID_DR_GDC_ATTR` on the capture node, and a video node forwards extended controls only to its directly upstream subdevice — so the `vid_v4l2` scene table must route the camera through a GDC entity, for example:

```bash
# RAW sensor (through the ISP): cim -> isp -> gdc -> video
modprobe vid_v4l2 'scene_table={cim4-0,1,isp0-4,0,1}{isp0-4,0,gdc0-0,0,1}{gdc0-0,0,video,0,1}'
# YUV sensor (direct): cim -> gdc -> video
modprobe vid_v4l2 'scene_table={cim4-2,1,gdc0-2,0,1}{gdc0-2,0,video,0,1}'
```

Without GDC in the scene, the sample fails at `S_EXT_CTRLS(GDC_ATTR)` with `Invalid argument`. See [Switching to V4L2 Mode](../01_multimedia_api/02_mode_switch.md) for loading and changing scene tables.

### 2. Generate the mesh binary

`mesh/` provides JSON configs for common cameras:

| Config | Input size | Camera |
| --- | --- | --- |
| `gdc_672_crop_1080p.json` | 1920 x 1080 | sc233hgs |
| `gdc_672_crop_1536p.json` | 1920 x 1536 | isx031 |
| `gdc_672_crop_5mp.json` | 2592 x 1944 | og05d1s |

The image ships the generator sources; build it and produce the bin from a JSON:

```bash
cd /app/multimedia_samples/sample_gdc/2-generate_bin
gcc -O0 -o generate_bin generate_bin.c gdc_json_parser.c \
    -I/usr/hobot/include -I/usr/include/cjson/ -L/usr/hobot/lib -lvpf -lvio -lcam -lhbmem
./generate_bin -c /app/multimedia_v4l2/sample_v4l2_bpu/mesh/gdc_672_crop_5mp.json -o gdc672_5mp.bin
```

### 3. Release the DRM master

If a desktop session is running, first `systemctl isolate multi-user.target` (see [sample_v4l2_drm](./05_sample_v4l2_drm.md)).

## Build

```shell
cd /app/multimedia_v4l2/sample_v4l2_gdc_bpu_drm
make
```

## Running

### How to run

```bash
cd /app/multimedia_v4l2/sample_v4l2_gdc_bpu_drm
./v4l2_gdc_bpu_drm -d /dev/video0 --gdc-mesh gdc672_5mp.bin --gdc-in 2592x1944 --seconds 15
```

`--gdc-mesh` is required; `--gdc-in` must match the actual camera output.

### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `--gdc-mesh` | GDC mesh bin file, required |
| `--gdc-in` | GDC input size in `WxH` form, matching the camera output |
| `-m` / `-l` | Model file and label file, same defaults as [sample_v4l2_bpu](./06_sample_v4l2_bpu.md) |
| `--frames` / `--seconds` | Frame count or run time |
| `--score` / `--nms` | Detection score threshold and NMS threshold |
| `--no-osd` | Disable the OSD overlay |

### Sample output

og05d1s module (2592 x 1944 @ 30 fps), GDC scene table `cim4-0 -> isp0-4 -> gdc0-0 -> video`, running 15 seconds:

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_gdc_bpu_drm# ./v4l2_gdc_bpu_drm -d /dev/video0 --gdc-mesh gdc672_5mp.bin --gdc-in 2592x1944 --seconds 15
capture: /dev/video0 zero-copy NV12 672x672 (mesh gdc672_5mp.bin, in 2592x1944)
DRM: using /dev/dri/card0 (hobot-drm)
DRM: crtc 31, 6 planes; video 35, spare video 44 71 80, overlay 62 53
...(DRM connector and mode info)
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
drm: 1920x1080, video 1080x1080 at (420,0) scale 1.607
DRM plane geometry: src 672x672 -> dst 1080x1080 @ (420,0) within 1920x1080 output (letterbox: remainder is black)
DRM overlay ok: 1920x1080 @ (0,0) on plane 62
...(detection output)
frame 450: 30.0 fps display, 449 inferred, 0 dets
summary: 450 displayed, 29.98 fps display, 450 inferred, 33.4 ms/frame (GDC->BPU->DRM, zero-copy)
DRM display deinit ok
```

- The `capture:` line confirms the node now outputs the GDC-processed 672 x 672 with a 2592 x 1944 mesh input.
- The 672 x 672 video is scaled up to 1080 x 1080 and centred; the side bars are letterbox.
- The `summary` reports both the display rate (29.98 fps, following the 30 fps camera) and the per-frame inference time (including the zero-copy path feeding the GDC output straight to the BPU).
- Boxes are drawn on the OSD overlay plane (plane 62); the video buffer is never written.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `S_EXT_CTRLS(GDC_ATTR)` returns `Invalid argument` | The scene table has no GDC entity | Reload a `scene_table` with GDC per the prerequisites |
| Wrong aspect ratio | The mesh JSON input size does not match the camera | Pick the matching mesh config and pass `--gdc-in` accordingly |
| DRM initialization fails | Desktop holds the DRM master | `systemctl isolate multi-user.target` and retry |
| Node format anomalies after switching from this sample | With a GDC scene table the node no longer enumerates discrete NV12 frame sizes | Reload the scene table without GDC for samples relying on format enumeration (such as stitch) |
