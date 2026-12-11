---
sidebar_position: 14
title: "sample_ide User Guide"
description: "spdev display path verification sample: Wayland/DRM dual-path colour output with automatic headless fallback"
---

# sample_ide User Guide

## Overview

`sample_ide` verifies the spdev display path (Wayland/DRM dual path): it generates NV12 colour-cycle frames and presents them over spdev on an HDMI/DP monitor. With a Wayland session available it renders via Wayland/EGL; otherwise it uses DRM+GBM when the DRM master can be acquired; when neither is available it degrades to a headless log mode that still cycles colours and prints information, so the flow can be verified without a display.

```mermaid
flowchart LR
    A[NV12 colour frames] --> B[spdev framework]
    B --> C{Environment}
    C -->|Wayland session| D[Wayland / EGL rendering]
    C -->|DRM master| E[DRM + GBM direct]
    C -->|Neither| F[headless log mode]
    D --> G[Monitor]
    E --> G
```

## Source code and directory layout

The sample sources are at `/app/multimedia_samples/sample_ide`:

```shell
── sample_ide
   ├── sample_ide.c   # sample main program
   ├── README.md      # on-board notes (same content)
   └── Makefile
```

## Build

```shell
cd /app/multimedia_samples/sample_ide
make
```

## Running

### How to run

```bash
cd /app/multimedia_samples/sample_ide
./sample_ide                          # HDMI output, default 1920x1080
./sample_ide -o dp -w 1280 -h 720     # DP output, 1280x720 frame buffer
```

### Options

| Option | Meaning |
| --- | --- |
| `-o` | Output port, `hdmi` (default) or `dp` |
| `-w` / `-h` | Frame buffer width and height, default 1920x1080; the actual display resolution is decided by the monitor EDID and the Wayland surface |

### Sample output

As root without a Wayland session, the DRM/GBM path is selected automatically (HDMI monitor connected):

```shell
root@ubuntu:/app/multimedia_samples/sample_ide# ./sample_ide
HDMI mode
2026/12/11 13:15:21.587 !INFO [OpenDisplay][0133]DRM is available, using GBM for rendering.
2026/12/11 13:15:21.688 !INFO [drm_init_config][0723]Initializing HDMI display.
------------------------------------------------------
Plane 0:
  Plane ID: 35
  Src W: 1920
  Src H: 1080
...(per-plane capability dump)
```

- `DRM is available, using GBM for rendering`: Wayland unavailable, DRM master acquired — the DRM/GBM direct path runs.
- The program keeps presenting colour-cycle frames; exit with `Ctrl+C`.
- Run from a graphical (desktop) session as the desktop user to take the Wayland/EGL path.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| DRM initialization fails | The desktop (gdm/gnome-shell) holds the DRM master, or HDMI is unplugged | `systemctl stop gdm` and retry; check `cat /sys/class/drm/card0-HDMI-A-1/status` shows `connected` |
| Cannot change the output resolution | `-w`/`-h` only affect the rendered frame size; the real resolution comes from the EDID/spdev | Force a mode in the spdev DRM initialization if required |
| Wrong colours on screen | Cable or monitor issue | Try another HDMI cable/port |
