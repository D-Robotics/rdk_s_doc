---
sidebar_position: 5
title: "sample_capture_display User Guide"
description: "Display sample: lays one capture channel onto a DRM plane, zero copy when the sizes match, CPU scaling before display when they do not"
---

# sample_capture_display User Guide

## Overview

`sample_capture_display` captures one V4L2 node and lays it out on one DRM (Direct Rendering Manager) video plane for display. When the camera output size matches the display mode the path is zero copy: the dma-buf fd of the camera buffer is handed directly to the plane for scanout, and the CPU never reads the frame data. When the sizes differ, each frame is scaled to the display mode by the CPU (NEON instructions plus OpenMP parallelism, `common/resize.cpp`) and written into a ring of 3 hbmem buffers, and the plane's fd points to this buffer set. Scaling is done on the CPU because the IDU hardware display layers of the `hobot-drm` driver cannot scale down and the kernel rejects frame buffers wider than 2880, so a 4K or non-standard-size camera fills a 1080p screen only after scaling. At startup the program fixes the plane's `COLOR_ENCODING` to BT.601 limited, which prevents the NV12 colour cast caused by the out-of-range driver default.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 capture node<br/>mmap buffers]
    B -->|size equals display mode| D[DRM video plane<br/>dma-buf fd scanned out directly]
    B -->|size differs from display mode| C[CPU scaling<br/>3 hbmem buffers]
    C --> D
    D --> E[Monitor]
```

## Source code and directory layout

The sample sources are at `/app/multimedia_samples_v4l2/sample_capture_display`, laid out as follows:

```shell
── sample_capture_display
   ├── sample_capture_display.c   # sample main program
   ├── Makefile                   # builds the main program and the capture, scaling and DRM display modules under ../common; links libhbmem and libdrm
   ├── *.o                        # object files left by make: sample_capture_display.o, v4l2_video_capture.o, drm_display.o, resize.o
   └── sample_capture_display     # executable produced by make
```

The DRM display wrapper lives in `../common/drm_display.c`, copied from the vendor display library under `/app/multimedia_samples/sample_pipeline/common/` in the image; its interface is `drm_display_open()`, `drm_display_setup()`, `drm_display_present()` and `drm_display_close()`.

## Build

Run `make` in the source directory to build the sample:

```shell
cd /app/multimedia_samples_v4l2/sample_capture_display
make
```

## Running

### Preparations before running

#### Verified environment

The node numbers and run output on this page come from the environment below; the overall description of the hardware connection, scenes and node numbers is in [Sample running environment](./overview.md#sample-running-environment).

Before the verification run, the following scripts were executed in turn as root under `/app/multimedia_samples_v4l2`. When using a KANKAN camera module for the first time, first run `sh script/install_dtb_overlay.sh` so that U-Boot loads the camera dtbo of this board (no change is made if it is already configured; the board reboots automatically after a change). For what each script does, see [Board-side configuration scripts](./overview.md#board-side-configuration-scripts); for the manual steps, see [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).

```shell
cd /app/multimedia_samples_v4l2
sh script/switch_hbn_to_v4l2.sh                         # Unload the HBN drivers, load the V4L2 drivers and start isp_service
sh script/install_sensor_sc233hgs_isx031_og05d1s.sh     # Load the deserializer, serializers and sensor drivers of the KANKAN modules
sh script/scene_preset.sh gdc_disable                   # Load scene table T1, which has no GDC
sh script/desktop.sh stop                               # Release the DRM master; run sh script/desktop.sh start after the run to restore the desktop
```

#### Changing the environment

- Wire the cameras according to your own setup: the mapping between the GMSL deserializer ports and the MIPI interfaces, and how the sensor modules are connected, are described in [Hardware usage guide](./overview.md#hardware-usage-guide).
- Switch to V4L2 mode: the steps to unload the HBN drivers, load the V4L2 drivers and start `isp_service` are in [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).
### Running the sample

```shell
cd /app/multimedia_samples_v4l2/sample_capture_display
./sample_capture_display -l              # list the modes supported by the monitor without opening the camera
./sample_capture_display -d 4            # camera fills the monitor's preferred mode (default 1920x1080)
./sample_capture_display -d 4 -m 1280x720
```

The program displays continuously and prints statistics after it is stopped with Ctrl-C.

### Options

| Option | Meaning |
| --- | --- |
| `-d N` | Number of the capture node `/dev/videoN`; when omitted, the first node in sysfs with capture capability whose name does not contain `-meta` is used |
| `-m WxH` | Display mode; must be one of the resolutions listed by `-l`. Defaults to the preferred mode of the monitor's EDID (Extended Display Identification Data), falling back to 1920x1080 when it cannot be read |
| `-l` | List the display modes and exit; neither opens the camera nor claims the DRM master |

Exit code: 1 when the DRM master cannot be acquired, the mode is not in the EDID list or not a single frame is presented; otherwise 0.

### Expected output

RDK S100 connected to a 1080p monitor, og05d1s dual-camera module (2592 x 1944 @ 30 fps). The camera size is larger than the display mode, so the CPU scaling path is taken; stopped with Ctrl-C after 12 s (run recorded on 2026-12-15):

```shell
/dev/video6: NV12 2592x1944 stride=2592 size=7558272 bufs=4 phys=0x404dc0000
Connector 161 modes:
scaling 2592x1944 -> 1920x1080 on the CPU, 3 output buffers
fps=29.0, presented 364 frames, 0 failures
```

When the camera size matches the display mode the zero-copy path is taken, and there is no `scaling` line:

```shell
/dev/video0: NV12 1920x1080 stride=1920 size=3110400 bufs=4 phys=0x404dc0000
Connector 161 modes:
fps=30.0, presented 373 frames, 0 failures
```

- The first line gives the negotiated format of the capture node, the buffer count and the physical address of the first buffer; `scaling WxH -> WxH on the CPU, 3 output buffers` indicates that CPU scaling is enabled.
- During initialization the DRM library prints, in order, `DRM: using /dev/dri/card0 (hobot-drm)`, the CRTC and plane assignment, the mode list under `Connector 161 modes:`, `DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080` and `DRM plane geometry: src ... -> dst ... @ ... within ... output (letterbox: remainder is black)`; `DRM display deinit ok` is printed on exit.
- In the last line, `fps` is the capture frame rate of the most recent second and `presented` is the number of frames committed successfully. Scaling 2592 x 1944 down to 1080p loads the CPU, so a frame rate slightly below 30 fps is normal; the zero-copy path stays at a steady 30 fps.
- The scaling result is written to a cached hbmem mapping; the same scaling takes about 64 ms on an uncached mapping and about 1.6 ms on a cached one.

Without a monitor connected, `-l` still runs but the list is empty; running with the camera fails:

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture_display# ./sample_capture_display -l
DRM: using /dev/dri/card0 (hobot-drm)
display modes (0 EDID entries, distinct sizes/refreshes listed):
root@drobot:/app/multimedia_samples_v4l2/sample_capture_display# ./sample_capture_display -d 6
No connected HDMI connector found on hobot-drm.
mode 1920x1080 not in the EDID list; run ./sample_capture_display/sample_capture_display -l
/dev/video6: NV12 2592x1944 stride=2592 size=7558272 bufs=4 phys=0x404eb0000
DRM: using /dev/dri/card0 (hobot-drm)
```

The program reports the error and exits only after both the camera and DRM have been initialized, with exit code 1. The error lines are interleaved with the capture lines because standard output is buffered through a pipe.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `drmSetMaster failed: stop the desktop first (./toggle_desktop.sh, or: systemctl isolate multi-user.target): Device or resource busy` | The desktop environment holds the DRM master | Run `sh script/desktop.sh stop` to release it and `desktop.sh start` to restore it after the run; `toggle_desktop.sh` in the message is the old script name, superseded by `desktop.sh` |
| `No connected HDMI connector found on hobot-drm.` | No monitor is connected to HDMI, or the cable was not recognised | Check `cat /sys/class/drm/card0-HDMI-A-1/status`; it should read `connected` |
| `mode WxH not in the EDID list; run ... -l` | The monitor does not support the resolution given with `-m`, or there is no EDID | List the available modes with `-l` and pick one of them |
| `outputs 'BG12', not NV12; route it through an ISP or configure the sensor for YUV` | The node is a CIM direct output from a RAW sensor, not NV12 | Switch to a scene whose output goes through the ISP; see [Example Code Introduction](./overview.md#scene-selection) |
| Scaling path frame rate below 30 fps | Time the CPU takes to scale large frames | Expected; use a 1080p camera to take the zero-copy path when the full frame rate is required |
