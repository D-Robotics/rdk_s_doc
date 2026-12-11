---
sidebar_position: 2
title: "sample_v4l2_capture User Guide"
description: "Minimal capture sample: grabs NV12 frames from a capture node, with driver-allocated or hbmem buffers"
---

# sample_v4l2_capture User Guide

## Overview

`sample_v4l2_capture` is the minimal capture sample: it opens one V4L2 capture node, dequeues frames in a loop and optionally saves them as an NV12 file. By default it uses driver-allocated (mmap) buffers; with `--hbmem` it allocates with hbmem and imports the buffers as dmabuf, which additionally carry a `share_id` for sharing with zero-copy downstream modules (encoder, display, stitch).

```mermaid
flowchart LR
    A[Camera Sensor] --> B[ISP / CIM]
    B --> C[v4l2 capture node]
    C --> D[mmap or hbmem buffers]
    D --> E[NV12 file]
```

## Source code and directory layout

The sample sources are at `/app/multimedia_v4l2/sample_v4l2_capture`:

```shell
── sample_v4l2_capture
   ├── v4l2_capture.c   # sample main program
   ├── v4l2_capture     # prebuilt binary
   └── Makefile         # includes the parent Makefile.in
```

The capture core lives in the shared wrapper `common/v4l2_video_capture.c`; this sample only shows the open → dequeue → return → close main loop.

## Build

```shell
cd /app/multimedia_v4l2/sample_v4l2_capture
make
```

## Running

### How to run

```bash
cd /app/multimedia_v4l2/sample_v4l2_capture
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30
```

### Options

| Option | Meaning |
| --- | --- |
| `-d` / `--dev` | Capture node, required |
| `-w` / `--width`, `-h` / `--height` | Requested width and height, default 1920 x 1080; the negotiated node format wins |
| `--buffers` | Buffer count, default 6 |
| `--frames` | Frame count, default 90 |
| `--seconds` | Run time in seconds; alternative to `--frames` — the frame cap is dropped |
| `--save` | Output file path |
| `--save-skip` | Frames dropped before saving, default 30, waiting for exposure to converge |
| `--hbmem` | Allocate buffers with hbmem |

Notes:

- The output width, height and stride are decided by the sensor upstream of the node; `-w`/`-h` are only requests. For example an og05d1s module outputs NV12 2592 x 1944 — the sample prints and saves the negotiated format.
- `--save` writes at most 10 frames after skipping `--save-skip` frames, keeping the file small.

### Sample output

Driver-allocated (mmap) mode, og05d1s stereo module (2592 x 1944 @ 30 fps):

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_capture# ./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30 --frames 90
capture: /dev/video0 NV12 2592x1944 sizeimage=7558272 bufs=6 mode=MMAP(driver)
buf0: fd=5 share_id=-1 phys=0x406980000 virt=0xffffb0bc0000
...(6 buffers in total)
frame 1: idx=0 share_id=-1 phys=0x406980000 size=7558272
frame 2: idx=1 share_id=-1 phys=0x4070c0000 size=7558272
...(one line every 10 frames)
frame 81: idx=2 share_id=-1 phys=0x407800000 size=7558272
summary: 90 frames, 30.00 fps
```

- `mode=MMAP(driver)`: driver allocation; `share_id=-1` means the buffers carry no share handle.
- The `summary` line reports the frame count and measured fps, which should be close to the sensor rate.
- `/tmp/out.nv12` holds 10 raw NV12 frames saved after the 30 skipped ones (7 558 272 bytes each in this example).

With `--hbmem`:

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_capture# ./v4l2_capture -d /dev/video0 --save /tmp/out_hbmem.nv12 --save-skip 30 --frames 90 --hbmem
capture: /dev/video0 NV12 2592x1944 sizeimage=7558272 bufs=6 mode=DMABUF(hbmem)
buf0: fd=5 share_id=169 phys=0x460000000 virt=0xffff99a70000
...
frame 1: idx=0 share_id=169 phys=0x460000000 size=7558272
...
summary: 90 frames, 30.00 fps
```

`mode=DMABUF(hbmem)` with a `share_id` per buffer enters the hbmem sharing path. See [Buffer Management and Zero-Copy](../01_multimedia_api/05_buffer.md) for the differences.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `--hbmem` mode fails to queue | `mops` is `ion` | Switch `mops=dma` and reload, see [Switching to V4L2 Mode](../01_multimedia_api/02_mode_switch.md) |
| Cannot open the node | Camera stack not up, or the node is busy | Confirm the chain per [Switching to V4L2 Mode](../01_multimedia_api/02_mode_switch.md); check with `fuser -v /dev/video*` |
| Saved frames look over-exposed or off-colour | Saved frames fall before exposure converges | Increase `--save-skip`; the default 30 is usually enough |
