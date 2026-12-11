---
sidebar_position: 8
title: "sample_v4l2_stitch_drm User Guide"
description: "Stitching sample: stitches up to 4 captured channels onto a canvas through HBN STITCH, zero copy on the input side"
---

# sample_v4l2_stitch_drm User Guide

## Overview

`sample_v4l2_stitch_drm` feeds multiple v4l2 captures (up to 4) into the HBN STITCH node, lays them onto one canvas in a grid and displays it over DRM. Zero copy on the input side: capture buffers are queued as hbmem dmabuf, the descriptor handed to the stitch node carries only the `share_id`, and the kernel imports and maps the very camera buffers; the stitched canvas is hbn-allocated and scanned out by DRM directly.

```mermaid
flowchart LR
    A[Camera 0] --> B0[v4l2 capture<br/>hbmem share_id]
    A2[Camera 1] --> B1[v4l2 capture<br/>hbmem share_id]
    B0 --> C[HBN STITCH node<br/>grid ROI blending]
    B1 --> C
    C --> D[Canvas buffer]
    D --> E[DRM display]
```

## Source code and directory layout

The sample sources are at `/app/multimedia_v4l2/sample_v4l2_stitch_drm`:

```shell
── sample_v4l2_stitch_drm
   ├── v4l2_stitch_drm.c   # sample main program
   ├── v4l2_stitch_drm     # prebuilt binary
   └── Makefile
```

Stitching goes through the hbn interface (`libvpf` / `libvio`); the wall mode follows the multi-channel stitch sample of `sample_pipeline`: one BLENDING_MODE_SRC ROI per input, centred in its grid cell.

## Build

```shell
cd /app/multimedia_v4l2/sample_v4l2_stitch_drm
make
```

## Running

### How to run

```bash
cd /app/multimedia_v4l2/sample_v4l2_stitch_drm
./v4l2_stitch_drm --dev /dev/video0 --dev /dev/video2 --cols 2 --rows 1 --seconds 12
```

Run `./v4l2_stitch_drm --list` first to list the capture nodes of the current scene. If a desktop session is running, release the DRM master first (see [sample_v4l2_drm](./05_sample_v4l2_drm.md)).

### Options

| Option | Meaning |
| --- | --- |
| `--dev` | Capture node, repeatable, up to 4 |
| `--cols` / `--rows` | Canvas grid columns and rows |
| `--canvas` | Canvas size in `WxH` form, default 1920x1080 |
| `--buffers` | Buffers per path, default 4 |
| `--seconds` | Run time in seconds, `0` = run forever |
| `--size` | Output size per grid cell |
| `--dump` / `--dump-after` / `--dump-every` | Canvas dump file (NV12), start frame and interval |
| `--list` | List available nodes and exit |

### Sample output

Dual og05d1s (2592 x 1944 @ 30 fps), 2 x 1 grid for 12 seconds with one canvas dump:

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_stitch_drm# ./v4l2_stitch_drm --dev /dev/video0 --dev /dev/video2 --cols 2 --rows 1 --seconds 12 --dump /tmp/stitch.nv12 --dump-after 60
  buf0: share_id=165 phys=0x460000000
  ...(4 hbmem buffers per path)
stitch vnode up: 2 inputs, 2 rois, wall 1920x1080, grid 2x1
DRM: using /dev/dri/card0 (hobot-drm)
DRM: crtc 31, 6 planes; video 35, spare video 44 71 80, overlay 62 53
...(DRM connector and mode info)
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
DRM plane geometry: src 1920x1080 -> dst 1920x1080 @ (0,0) within 1920x1080 output (letterbox: remainder is black)
dumped stitched canvas 1920x1080 stride 1920 to /tmp/stitch.nv12
...(periodic progress lines)
stitched=307 fail=0 fps /dev/video0=30.0 /dev/video2=30.0
P0: fps=30.0
P1: fps=30.0
DRM display deinit ok
```

- `stitch vnode up` confirms the stitch node came up with 2 inputs, 2 ROIs, a 1920 x 1080 wall and a 2 x 1 grid.
- Periodic `stitched=N fail=M` lines plus per-path fps; `fail=0` with 30.0 fps per path is healthy.
- `--dump` writes one canvas frame as raw NV12 (1920 x 1080 x 1.5 = 3 110 400 bytes) for offline inspection.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `no discrete NV12 framesize` | With a GDC entity in the scene table the capture node no longer enumerates discrete NV12 frame sizes | Reload the scene table without GDC (see [Switching to V4L2 Mode](../01_multimedia_api/02_mode_switch.md)) |
| No stitched output | One channel produces no frames | Verify each node single-channel (e.g. `v4l2_capture -d /dev/videoN --frames 30`) before combining |
| One grid cell stays black | That path started slowly or its buffers were not ready | Wait a few seconds; a persistent black cell means a broken chain on that path |
| DRM initialization fails | Desktop holds the DRM master | `systemctl isolate multi-user.target` and retry |
