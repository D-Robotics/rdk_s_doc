---
sidebar_position: 8
title: "sample_multi_capture_stitch_display User Guide"
description: "Stitching display sample: up to 4 capture channels are scaled on the CPU to their grid cells and stitched by HBN STITCH into one canvas, which is sent to DRM for display"
---

# sample_multi_capture_stitch_display User Guide

## Overview

`sample_multi_capture_stitch_display` captures up to 4 V4L2 nodes, scales each channel to its grid cell size and hands it to the HBN STITCH node (the hardware stitching module opened with `hbn_vnode_open(HB_STITCH, ...)`), which stitches the channels into one canvas the size of the display mode; the canvas is then sent to a DRM (Direct Rendering Manager) plane for display. The grid depends on the number of cameras: 1 x 1 for one channel, 2 x 1 for two, and 2 x 2 for three or four. Each channel is stretched to fill its own cell without preserving the aspect ratio.

Capture uses driver-allocated (mmap) buffers, and the CPU reads frames through a cached mapping. The STITCH hardware has no scaling capability, so scaling is placed before it: each frame is scaled to the cell size by the CPU (NEON instructions plus OpenMP parallelism, `common/resize.cpp`) and written to an hbmem buffer dedicated to that camera; after the cache is flushed, STITCH reads it by `share_id` and copies the whole frame 1:1 into the corresponding ROI (Region of Interest) on the canvas, without cropping. The canvas is allocated by HBN and scanned out directly by DRM.

```mermaid
flowchart LR
    A[Camera 0] --> B0[v4l2 capture<br/>mmap buffers]
    A2[Camera 1] --> B1[v4l2 capture<br/>mmap buffers]
    B0 --> C0[CPU scaling<br/>one hbmem buffer per channel]
    B1 --> C1[CPU scaling<br/>one hbmem buffer per channel]
    C0 --> D[HBN STITCH node<br/>copies into grid ROIs]
    C1 --> D
    D --> E[Canvas buffer<br/>display mode size]
    E --> F[DRM display]
```

## Source code and directory layout

The sample sources are at `/app/multimedia_samples_v4l2/sample_multi_capture_stitch_display`, laid out as follows:

```shell
── sample_multi_capture_stitch_display
   ├── sample_multi_capture_stitch_display.c   # sample main program
   ├── Makefile                                # links libvpf, libvio, libhbmem, libspcdev and libdrm
   ├── *.o                                     # object files left by make
   └── sample_multi_capture_stitch_display     # executable produced by make
```

Stitching goes through the hbn interface (`hbn_vnode_open(HB_STITCH, ...)`), which requires the `hobot_stitch` kernel module to be loaded; `lsmod | grep hobot_stitch` confirms this.

## Build

Run `make` in the source directory to build the sample:

```shell
cd /app/multimedia_samples_v4l2/sample_multi_capture_stitch_display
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
cd /app/multimedia_samples_v4l2/sample_multi_capture_stitch_display
./sample_multi_capture_stitch_display -d 4,6               # dual camera, 2 x 1 grid
./sample_multi_capture_stitch_display -d 4,6,0,2           # four channels, 2 x 2 grid
./sample_multi_capture_stitch_display -d 4,6 -m 1280x720   # specify the display mode
./sample_multi_capture_stitch_display -l                   # list the display modes
```

The program displays continuously and prints statistics after it is stopped with Ctrl-C.

### Options

| Option | Meaning |
| --- | --- |
| `-d N[,N...]` | Capture node numbers, comma-separated for multiple channels, up to 4; the first capture node is used when omitted |
| `-m WxH` | Display mode, which is also the canvas size; must be among the resolutions listed by `-l`. Defaults to the preferred mode of the monitor's EDID (Extended Display Identification Data) |
| `-l` | List the display modes and exit |

The canvas size equals the display mode, and the cell size is computed as `mode width / columns` and `mode height / rows` (even values); for example, at 1080p the cells of a 2 x 1 grid are 960 x 1080 and those of a 2 x 2 grid are 960 x 540. Exit code: 1 when a node does not capture NV12, the DRM master cannot be acquired, the mode is not in the EDID list or not a single frame is presented; otherwise 0.

### Expected output

RDK S100 connected to a 1080p monitor, the two channels of an og05d1s dual-camera module (`/dev/video4`, `/dev/video6`, 2592 x 1944 @ 30 fps), 2 x 1 grid running for 20 s (run recorded on 2026-12-16):

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_multi_capture_stitch_display# ./sample_multi_capture_stitch_display -d 4,6
/dev/video4: NV12 2592x1944 stride=2592 bufs=4
/dev/video6: NV12 2592x1944 stride=2592 bufs=4
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
DRM overlay plane available: 62 (AR24)
DRM overlay plane available: 53 (AR24)
cell 0: 960x1080 at +0+0, 2592x1944 -> 960x1080
cell 1: 960x1080 at +960+0, 2592x1944 -> 960x1080
stitch vnode up: 2 inputs, canvas 1920x1080, grid 2x1
DRM plane geometry: src 1920x1080 -> dst 1920x1080 @ (0,0) within 1920x1080 output (letterbox: remainder is black)
presented 1 frames, /dev/video4=26.3 /dev/video6=26.3
presented 32 frames, /dev/video4=30.0 /dev/video6=30.0
... (omitted, one line per second)
presented 556 frames
DRM display deinit ok
```

- One `NV12 WxH stride=... bufs=4` line per channel gives the negotiated format of that node; the DRM library then prints the connector, plane and mode information.
- `cell N: cell width x height at +X+Y, camera width x height -> cell width x height` describes each channel's position on the canvas and its scaled size; the `stitch vnode up` line confirms that the stitch node was set up with N inputs, the canvas size and the grid.
- After the stream starts, the first 60 frames of each channel are dropped while the ISP auto exposure converges, and nothing is presented during this time; afterwards one `presented N frames` line with the frame rate of each channel is printed per second, and 30.0 fps on every channel is normal.
- Stitching works on complete sets of new input: scaling, submission to the stitcher, canvas fetch and presentation happen only once every channel has a new frame, so a stalled stream on any channel freezes the whole picture.

Without a monitor connected, `-l` still runs but the list is empty:

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_multi_capture_stitch_display# ./sample_multi_capture_stitch_display -l
DRM: using /dev/dri/card0 (hobot-drm)
display modes (0 EDID entries, distinct sizes/refreshes listed):
```

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `stitch vnode open failed: N (hobot_stitch loaded?)` | The `hobot_stitch` kernel module is not loaded | Run `modprobe hobot_stitch` and retry |
| No picture for about 2 s after the stream starts | The first 60 warm-up frames are dropped while the auto exposure converges | Expected |
| The picture freezes and `presented` stops increasing | One channel has no new frames, so a complete set of inputs cannot be assembled | Verify the nodes one by one with [sample_capture User Guide](./sample_v4l2_capture.md) and rule out link problems |
| `-d expects up to 4 comma-separated node numbers, e.g. 0,2,4,6; got ...` | Malformed node argument, or more than 4 channels | Change to a comma-separated list of node numbers |
| `outputs 'XXX', not NV12; route it through an ISP or configure the sensor for YUV` | One channel is a RAW node | Switch to a scene whose output goes through the ISP; see [Example Code Introduction](./overview.md#scene-selection) |
| Display-related errors | The desktop holds the DRM master, HDMI is not connected, or the mode is unsupported | See Troubleshooting in [sample_capture_display User Guide](./sample_v4l2_drm.md) |
