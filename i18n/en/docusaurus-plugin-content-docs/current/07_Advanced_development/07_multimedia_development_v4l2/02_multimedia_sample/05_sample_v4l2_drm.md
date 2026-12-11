---
sidebar_position: 5
title: "sample_v4l2_drm User Guide"
description: "Display sample: captures one or more video nodes onto DRM planes, zero copy end to end with an OSD band"
---

# sample_v4l2_drm User Guide

## Overview

`sample_v4l2_drm` captures one or more video nodes and presents them on DRM video planes. The display scans out the very buffers the camera wrote — the CPU never reads frame data; with `--hbmem` the buffers are queued as hbmem dmabuf, zero copy end to end. An OSD band overlays per-path fps and the active CSC; drawing needs such as detection boxes can use the separate OSD overlay plane.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 capture node]
    B --> C[Frame buffers]
    C --> D[DRM video plane<br/>direct scanout]
    E[OSD overlay plane<br/>ARGB] --> F[Monitor]
    D --> F
```

## Source code and directory layout

The sample sources are at `/app/multimedia_v4l2/sample_v4l2_drm`:

```shell
── sample_v4l2_drm
   ├── v4l2_drm.c   # sample main program
   ├── v4l2_drm     # prebuilt binary
   └── Makefile
```

The DRM presentation wrapper reuses `drm_display.c` from `sample_pipeline` (referenced automatically by the Makefile).

## Build

```shell
cd /app/multimedia_v4l2/sample_v4l2_drm
make
```

## Running

### How to run

```bash
cd /app/multimedia_v4l2/sample_v4l2_drm
./v4l2_drm --dev /dev/video0 --dev /dev/video2 --seconds 0
```

Run `./v4l2_drm --list` first to list all capture nodes of the current scene.

:::note Desktop sessions hold the DRM master
When GNOME or another desktop is running it holds the DRM master and the sample fails to initialize. Release it first and restore afterwards:

```bash
systemctl isolate multi-user.target   # release the DRM master
systemctl isolate graphical.target    # restore the desktop
```
:::

### Options

| Option | Meaning |
| --- | --- |
| `--dev` | Capture node, repeatable; omitted = all capture nodes of the current scene |
| `--buffers` | Buffers per path, default 4 |
| `--seconds` | Run time in seconds, `0` = run forever |
| `--no-osd` | Disable the OSD band |
| `--hbmem` | Use hbmem dmabuf buffers (default is driver-allocated mmap) |
| `--list` | List available nodes and exit |

### Sample output

Dual og05d1s (2592 x 1944 @ 30 fps) displayed for 12 seconds:

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_drm# ./v4l2_drm --dev /dev/video0 --dev /dev/video2 --seconds 12
/dev/video0: NV12 2592x1944 size=7558272 bufs=4 mode=MMAP(driver) share_id=-1..-1 phys=0x404ac0000
/dev/video2: NV12 2592x1944 size=7558272 bufs=4 mode=MMAP(driver) share_id=-1..-1 phys=0x408e40000
DRM: using /dev/dri/card0 (hobot-drm)
DRM: crtc 31, 6 planes; video 35, spare video 44 71 80, overlay 62 53
DRM: 4 video plane(s), 3 spare layer(s) available
Connector 161 modes:
  1920x1080 @ 60Hz
  ...(modes supported by the monitor)
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
DRM plane geometry: src 1920x1080 -> dst 1920x1080 @ (0,0) within 1920x1080 output (letterbox: remainder is black)
/dev/video0: 2592x1944 shown as its centre 960x1024 crop at 1:1 (the display layers do not scale down)
/dev/video2: 2592x1944 shown as its centre 960x1024 crop at 1:1 (the display layers do not scale down)
DRM overlay ok: 640x56 @ (0,0) on plane 62
P0: fps=30.0
P1: fps=30.0
presented 659 frames, 0 failures
DRM overlay off (plane 62)
DRM display deinit ok
```

- Startup prints each path's format, buffer mode and physical addresses, plus the DRM planes, connector and mode.
- When the camera resolution exceeds the output and the display layers cannot scale down, a centre crop is shown 1:1 (here 2592 x 1944 shown as its centre 960 x 1024).
- `P0:` / `P1:` are per-path measured fps; `presented 659 frames, 0 failures` at the end means zero failed commits.
- A single `present_planes drmModeAtomicCommit: Numerical result out of range` line may appear during startup probing; it does not affect display.
- In `--hbmem` mode each path shows `mode=DMABUF(hbmem)` with `share_id`s and requires `mops=dma` (see [Buffer Management and Zero-Copy](../01_multimedia_api/05_buffer.md)).

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| DRM initialization fails | Desktop session holds the DRM master | `systemctl isolate multi-user.target` first, restore afterwards |
| Only the image centre is shown | Display layers cannot scale down; oversized inputs are centre-cropped | Expected; pre-scale with GDC for full-frame display (see [sample_v4l2_gdc_bpu_drm](./07_sample_v4l2_gdc_bpu_drm.md)) |
| `--hbmem` mode fails to queue | `mops` is `ion` | Switch `mops=dma` and reload, see [Switching to V4L2 Mode](../01_multimedia_api/02_mode_switch.md) |
| Black screen | HDMI unplugged or mode negotiation failed | Check `cat /sys/class/drm/card0-HDMI-A-1/status` shows `connected` |
