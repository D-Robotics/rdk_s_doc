---
sidebar_position: 3
title: "sample_capture_metadata User Guide"
description: "Metadata reading sample: streams the capture node and its paired meta node at the same time and prints the vb2 timestamp and HBTS hardware timestamp frame by frame"
---

# sample_capture_metadata User Guide

## Overview

Every video capture node in the V4L2 camera stack has a paired metadata node (sysfs name `<capture node name>-meta`), and one HBTS metadata record is produced in step with each frame while the video node is streaming. `sample_capture_metadata` opens the capture node and the paired meta node at the same time, prints the vb2 sequence number and software timestamp of each video frame together with the hardware timestamps in the HBTS record, and after stopping reports the frame rate and the interval between adjacent records; it is used to verify the accuracy of multi-camera time synchronization.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 capture node<br/>vb2 sequence number and software timestamp]
    B --> C[Paired meta node<br/>HBTS hardware timestamps]
    B --> D[Per-frame printing and statistics]
    C --> D
```

All timestamps in an HBTS record are in nanoseconds: `ts` is the monotonic clock (CLOCK_MONOTONIC) reading at the frame-start interrupt, `sys` is the realtime clock reading at the same instant, `trig` is the time of the most recent lpwm trigger pulse, `fs` is the frame-start latch time and `fe` is the frame-end sample time. Multi-camera alignment is based on these hardware timestamps; the vb2 timestamp is the software time recorded by the driver at dequeue and is for reference only.

## Source code and directory layout

The sample sources are at `/app/multimedia_samples_v4l2/sample_capture_metadata`, with the following layout:

```shell
── sample_capture_metadata
   ├── sample_capture_metadata.c   # Sample main program
   ├── Makefile
   └── sample_capture_metadata     # Executable produced by make
```

The paired meta node is found automatically by `v4l2_meta_capture_find_node()` in the shared wrapper `../common/v4l2_meta_capture.c` from the sysfs name of the capture node; no manual specification is needed.

## Build

Run `make` in the source directory to build the sample:

```shell
cd /app/multimedia_samples_v4l2/sample_capture_metadata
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
```

#### Changing the environment

- Wire the cameras according to your own setup: the mapping between the GMSL deserializer ports and the MIPI interfaces, and how the sensor modules are connected, are described in [Hardware usage guide](./overview.md#hardware-usage-guide).
- Switch to V4L2 mode: the steps to unload the HBN drivers, load the V4L2 drivers and start `isp_service` are in [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).
### Running the sample

```shell
cd /app/multimedia_samples_v4l2/sample_capture_metadata
./sample_capture_metadata -d /dev/video6
```

The program runs continuously; stop it with Ctrl-C or SIGTERM.

### Options

| Option | Meaning |
| --- | --- |
| `-d /dev/videoN` | Device path of the capture node, required; the program locates its paired meta node automatically |

### Expected output

og05d1s stereo module (2592 x 1944 @ 30 fps), Ctrl-C after running for 5 s:

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture_metadata# ./sample_capture_metadata -d /dev/video6
video: /dev/video6 NV12 2592x1944 bufs=4 mode=MMAP(driver)
meta: /dev/video7 HBTS bufs=8
[video] /dev/video6 58 135721644481000
[meta] /dev/video7 58 ts=135722370054475 sys=1797567826062903120 trig=135737033325656 fs=135737037720248 fe=135737064972822
[video] /dev/video6 59 135721677810000
[meta] /dev/video7 59 ts=135722403383075 sys=1797567826096231619 trig=135737066651312 fs=135737071076422 fe=135737098298478
... (omitted)
video: 134 frames, 30.00 fps (vb2 timestamps)
summary: 134 hbts records, hw dt mean 33.333 ms, max 33.458 ms
```

Output fields:

| Field | Meaning |
| --- | --- |
| Columns 2 and 3 of the `[video]` line | vb2 sequence number (the driver's frame count) and vb2 timestamp (ns) |
| Column 2 of the `[meta]` line | Frame number of the HBTS record (hardware frame count) |
| `ts` | Monotonic clock timestamp at the frame-start interrupt (ns) |
| `sys` | Realtime clock timestamp at the same instant (ns) |
| `trig` | Timestamp of the most recent lpwm trigger pulse (ns) |
| `fs` / `fe` | Timestamps of the frame-start latch and the frame-end sample (ns) |
| `dt` | Interval between the `ts` of adjacent HBTS records; the `summary` line gives the mean and the maximum |

- The `meta:` line is the paired node found automatically by the program; in this example `/dev/video6` is paired with `/dev/video7`. Node numbers change with the scene and the video devices in the system, so rely on this line.
- For a 30 fps camera the mean `dt` should be about 33.3 ms; a maximum close to the mean indicates that frames are produced evenly.
- The `summary` line reports interval statistics only when there are at least 3 records; otherwise it prints only `summary: N hbts records`.
- Capture nodes routed directly from CIM (bypassing the ISP) also have a paired meta node and HBTS records; this was verified on `/dev/video4` of the isx031 (paired with `/dev/video5`).

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `S_FMT: Invalid argument` | `-d` was given a meta node or another non-capture node | Pass a `vs-videoN` video node instead; meta node names carry the `-meta` suffix |
| `unexpected meta payload ... this module reads HBTS` | The node's metadata format is not HBTS | Confirm the image is 5.3.0 or later |
| `no paired meta node for /dev/videoN` | There is no `<node name>-meta` in sysfs | Confirm the scene is loaded and the node is a `vs-videoN` capture node |
| The `dt` maximum deviates noticeably from the mean | The streaming interval jitters when the system load is high | Reduce the load and retry |
