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

**Scenario 1: HDMI monitor connected (root user, no Wayland session)** — the DRM/GBM path is selected automatically:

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
...(omitted; per-plane capability details)
```

**Scenario 2: No monitor (HDMI disconnected)** — after the DRM/GBM path fails, the program automatically falls back to headless mode:

```shell
root@ubuntu:/app/multimedia_samples/sample_ide# ./sample_ide
HDMI mode
2026/12/11 14:14:16.013 !INFO [OpenDisplay][0133]DRM is available, using GBM for rendering.
2026/12/11 14:14:16.022 ERROR [drm_init_config][0702]Failed to initialize DRM: No valid display connectors available.
2026/12/11 14:14:16.022 ERROR [vp_display_init][0787]DRM display initialization failed: No valid display connectors found.
...(omitted; falls back to headless colour cycle and log output)
```

- `DRM is available, using GBM for rendering`: Wayland unavailable, DRM master acquired — the DRM/GBM direct path runs.
- With a monitor connected, the program keeps presenting colour-cycle frames; exit with `Ctrl+C`. Without a monitor, it falls back to headless and continues cycling.
- Run from a graphical (desktop) session as the desktop user to take the Wayland/EGL path.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `Failed to initialize DRM: No valid display connectors available` | No monitor is connected to HDMI/DP | Connect a monitor and retry; use `cat /sys/class/drm/card0-HDMI-A-1/status` to confirm `connected`; the automatic fallback to headless mode without a monitor is expected |
| DRM initialization fails (with a monitor connected) | The desktop (gdm/gnome-shell) holds the DRM master | Run `systemctl stop gdm` and retry |
| Cannot change the output resolution | `-w`/`-h` only affect the rendered frame size; the actual resolution is decided by the EDID/spdev | To force a resolution, change the mode in the spdev DRM initialization |
| Wrong colours on screen | Cable or monitor issue | Try another HDMI cable or port |
