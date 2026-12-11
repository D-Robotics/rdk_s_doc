---
sidebar_position: 3
title: "sample_v4l2_meta_ts User Guide"
description: "Metadata sample: reads the metadata node paired with a capture node and prints frame id, camera id and timestamps"
---

# sample_v4l2_meta_ts User Guide

## Overview

Every capture node has a paired metadata node (sysfs name `<capture node name>-meta`) that yields one HBTS record per video frame. `sample_v4l2_meta_ts` opens the capture node and its paired metadata node at the same time, prints the frame id, camera id and hardware timestamps from each HBTS record side by side with the software (vb2) timestamp of the video frame, and is used to verify multi-camera time-sync accuracy.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 capture node]
    B --> C[Video frames<br/>vb2 software timestamps]
    B --> D[Paired meta node<br/>HBTS hardware timestamps]
    C --> E[Side-by-side print and stats]
    D --> E
```

## Source code and directory layout

The sample sources are at `/app/multimedia_v4l2/sample_v4l2_meta_ts`:

```shell
── sample_v4l2_meta_ts
   ├── v4l2_meta_ts.c   # sample main program
   ├── v4l2_meta_ts     # prebuilt binary
   └── Makefile
```

The paired metadata node is located automatically from the capture node passed with `-d` by looking up the sysfs name; no manual wiring is needed.

## Build

```shell
cd /app/multimedia_v4l2/sample_v4l2_meta_ts
make
```

## Running

### How to run

```bash
cd /app/multimedia_v4l2/sample_v4l2_meta_ts
./v4l2_meta_ts -d /dev/video0 --frames 20
```

### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node; the paired metadata node is found automatically |
| `--frames` | Frame count, default 90 |

### Sample output

og05d1s module (2592 x 1944 @ 30 fps), 20 frames:

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_meta_ts# ./v4l2_meta_ts -d /dev/video0 --frames 20
video: /dev/video0 NV12 2592x1944 bufs=4 mode=MMAP(driver)
meta node: /dev/video1
meta format: 'HBTS' buffer size 72
f1   v2 rtc+valid fid=274   cam=0 mono=9627752367500 sys=1796915924133056175 trig=9644133269728 fs=9644154358246 fe=9644181610800 dt=0.000ms vb2=9627784384000
f2   v2 rtc+valid fid=275   cam=0 mono=9627785698500 sys=1796915924166387425 trig=9644166595384 fs=9644187739794 fe=9644214991356 dt=33.327ms vb2=9627817717000
...
f20  v2 rtc+valid fid=293   cam=0 mono=9628285767825 sys=1796915925166449025 trig=9644666665710 fs=9644687753648 fe=9644715006222 dt=33.349ms vb2=9628317772000
video: 20 frames, 30.00 fps (vb2 timestamps)
summary: 20 hbts records, hw dt mean 33.333 ms, max 33.349 ms
```

Field description:

| Field | Meaning |
| --- | --- |
| `f` | Video frame number (program counter) |
| `v` | HBTS record version |
| `rtc+valid` | Timestamp domain (rtc) with the metadata-valid bit set |
| `fid` | Hardware frame id, incremented per sensor frame |
| `cam` | Camera id, distinguishing sources in a multi-camera system |
| `mono` | Timestamp in the mono time domain (ns) |
| `sys` | Timestamp in the system time domain (ns) |
| `trig` / `fs` / `fe` | Trigger, frame-start and frame-end timestamps in the global time domain (ns); multi-camera alignment keys on `fs` |
| `dt` | `mono` gap between adjacent HBTS records; staying near the frame period means steady streaming |
| `vb2` | Software timestamp of the video frame at dequeue (ns), printed next to `mono` for comparison |

- The `video:` line reports the fps from vb2 timestamps; the `summary:` line reports the HBTS record count plus the mean and max gap. For a 30 fps camera the mean `dt` should be about 33.3 ms.
- In this example the paired metadata node of `/dev/video0` is `/dev/video1`. Node numbers shift with the set of video devices in the system — trust the `meta node:` line the program prints.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `no paired meta node for /dev/videoN` | A metadata node or non-capture node was passed | Confirm with `v4l2-ctl -d /dev/videoN --all` that the Card type is a `vs-video` capture node |
| `meta format` is not `HBTS` | The image lacks HBTS metadata support | Confirm the image is 5.3.0 or newer |
| `dt` jitter grows over a long run | High system load or power-saving policies | Reduce load and retry; check the CPU frequency policy if needed |
