---
sidebar_position: 8
title: "Sample Code"
description: "V4L2 sample code: directory layout, build, and how to run each sample with its options"
---

import DocScope from '@site/src/components/DocScope';

# Sample Code

This chapter introduces the V4L2 sample code, covering capture, metadata reading, encoding, display, BPU inference and multi-channel stitching. The samples share one capture core and demonstrate the driver-allocated and hbmem buffer modes in zero-copy chains. Use the samples for quick evaluation and as a reference for building your own applications.

## Source directory layout

All samples are installed on the board at `/app/multimedia_samples/multimedia_v4l2`, named by function and scenario:

```text
.
├── common              # shared capture core v4l2_video_capture.c
├── Makefile.in         # build configuration
├── sample_codec_mode   # switch the VPU device tree mode (v4l2m2m / mediacodec)
├── sample_ffmpeg       # ffmpeg capture and hardware codec verification script
├── sample_gstreamer    # gstreamer capture and hardware encoding verification script
├── sample_v4l2_bpu     # capture into BPU inference (YOLOv5x), with GDC mesh configs
├── sample_v4l2_capture # minimal capture sample
├── sample_v4l2_drm     # multi-channel capture into DRM display
├── sample_v4l2_encode  # capture into VPU encoding
├── sample_v4l2_gdc_bpu_drm # full chain of GDC correction, BPU inference and DRM display
├── sample_v4l2_meta_ts # metadata node reading and timestamp parsing
└── sample_v4l2_stitch_drm # multi-channel capture stitched through HBN STITCH and displayed
```

## Usage guide

The sources are deployed on the board with the image. Enter the directory, build, and run — taking `sample_v4l2_capture` as an example:

```text
# 1. enter the source directory
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_capture

# 2. build
make

# 3. run
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30
```

`sample_ffmpeg` and `sample_gstreamer` are shell scripts; run them directly with `sh`, no build needed.

Most samples accept `--hbmem` to switch the buffer allocation mode: the default is driver allocation (mmap); `--hbmem` allocates with hbmem and imports the buffers as dmabuf. The differences are described in [Buffer Management and Zero-Copy](./05_buffer.md).

## v4l2_capture

### Overview

Minimal capture sample: grabs NV12 frames from a capture node and saves them. Uses driver-allocated (mmap) buffers by default; `--hbmem` switches to hbmem allocation imported as dmabuf, which additionally carries `share_id`.

### Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_capture
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30 --hbmem
```

#### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `-w` / `-h` | Width and height, default 1920 x 1080 |
| `--buffers` | Buffer count, default 6 |
| `--frames` | Frame count |
| `--seconds` | Run time in seconds; alternative to `--frames` |
| `--save` | Output file path |
| `--save-skip` | Frames dropped before saving, waiting for exposure to converge |
| `--hbmem` | Allocate buffers with hbmem |

## v4l2_meta_ts

### Overview

Reads the metadata node paired with the capture node (`vs-videoN-meta`) and prints, per frame, the frame id, camera id and frame-start timestamp of the global time domain from the HBTS record, side by side with the software timestamp of the video frame. Metadata flows only while the video node streams, so the sample runs the capture too.

### Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_meta_ts
./v4l2_meta_ts -d /dev/video6 --frames 90
```

#### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `--frames` | Frame count, default 90 |

## v4l2_encode

### Overview

Captures NV12 frames and encodes them with the VPU as H.264 or H.265. The fd and physical address of the capture buffer go straight into the encoder's external frame buffers — camera and encoder share one buffer with no CPU copy.

### Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_encode
./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 --kbps 8000
```

#### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `-o` | Output bitstream file |
| `--codec` | `h264` or `h265` |
| `-w` / `-h` | Width and height, default 1920 x 1080 |
| `--fps` | Frame rate, default 30 |
| `--kbps` | Bitrate, default 8000 |
| `--frames` / `--seconds` | Frame count or run time |
| `--skip` | Frames dropped after streaming starts |
| `--hbmem` | Allocate buffers with hbmem |

## v4l2_drm

### Overview

Captures one or more video nodes and presents them on DRM planes, zero copy end to end: hbmem buffers are queued as dmabuf and the display scans out the very buffers the camera wrote. An OSD band shows per-path fps and the active CSC; the CPU never reads the frame data.

### Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_drm
./v4l2_drm --dev /dev/video0 --dev /dev/video2 --seconds 0
```

#### Options

| Option | Meaning |
| --- | --- |
| `--dev` | Capture node, repeatable; omitted = all capture nodes of the current scene |
| `--buffers` | Buffers per path, default 4 |
| `--seconds` | Run time in seconds, `0` = run forever |
| `--no-osd` | Disable the OSD band |
| `--hbmem` | Explicitly select hbmem mode (the default) |
| `--list` | List available nodes and exit |

## v4l2_bpu

### Overview

Runs YOLOv5x detection with a v4l2 capture node as the frame source, calling the vendor inference wrapper (pre-process, infer, post-process). The GDC mesh configs under `mesh/` crop and scale the camera input to the 672 x 672 model input; the two JSON files correspond to 1080p and 1536p camera inputs.

### Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_bpu
./v4l2_bpu -d /dev/video0 -m model.hbm -l labels.txt
```

#### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `-m` | Model file |
| `-l` | Label file |
| `-w` / `-H` | Input width and height |
| `-n` | Frame count |
| `-s` / `-N` | Detection score threshold and NMS threshold |
| `-o` / `-e` | Result save directory and save interval |

## v4l2_gdc_bpu_drm

### Overview

Full-chain sample of GDC correction, BPU inference and DRM display: the capture buffer serves as both the BPU input and the DRM scanout surface — zero copy in the frame path; detection boxes are drawn on a separate OSD plane, never into the video buffer.

### Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_gdc_bpu_drm
./v4l2_gdc_bpu_drm -d /dev/video0 --gdc-mesh mesh/gdc672.bin --seconds 0
```

#### Options

| Option | Meaning |
| --- | --- |
| `-d` | Capture node |
| `--gdc-mesh` | GDC mesh bin file |
| `--gdc-in` | GDC input size in `WxH` form |
| `-m` / `-l` | Model file and label file |
| `--frames` / `--seconds` | Frame count or run time |
| `--score` / `--nms` | Detection score threshold and NMS threshold |
| `--no-osd` | Disable the OSD plane |

## v4l2_stitch_drm

### Overview

Stitches multiple captured channels onto a canvas through HBN STITCH and displays it, up to 4 inputs. Zero copy on the input side: capture buffers are queued as hbmem dmabuf, and only the `share_id` is passed to the stitch node — the kernel imports the very camera buffers.

### Running

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_stitch_drm
./v4l2_stitch_drm --dev /dev/video0 --dev /dev/video2 --cols 2 --rows 1
```

#### Options

| Option | Meaning |
| --- | --- |
| `--dev` | Capture node, repeatable, up to 4 |
| `--cols` / `--rows` | Canvas grid columns and rows |
| `--canvas` | Canvas size in `WxH` form |
| `--buffers` | Buffers per path, default 4 |
| `--seconds` | Run time in seconds, `0` = run forever |
| `--size` | Output size per grid cell |
| `--dump` / `--dump-after` / `--dump-every` | Canvas dump file, start frame and interval |
| `--list` | List available nodes and exit |

## Hardware codec verification

`sample_ffmpeg` and `sample_gstreamer` verify V4L2 capture with VPU hardware codecs. Hardware codecs run on the `wave5` V4L2 M2M node; the `mediacodec` and `v4l2m2m` device tree modes are mutually exclusive — only one is active at a time.

<DocScope versions=">=5.3.0" products="RDK S100">

On S100 switch with `codec_mode.sh`; the change takes effect after a reboot. In `v4l2m2m` mode load `wave5` once after the reboot:

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_codec_mode
sh codec_mode.sh v4l2m2m
reboot

# once after the reboot
modprobe wave5
v4l2-ctl --list-devices | grep -A1 wave5
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

On S600 first confirm that a `wave5-enc` node is present in `v4l2-ctl --list-devices`; without the node the verification scripts run the software path automatically.

```bash
v4l2-ctl --list-devices | grep -A1 wave5
```

</DocScope>

Verification scripts (same usage on both platforms; they probe the encoder node and print the path in use):

```bash
# ffmpeg: capture -> hardware H.264 encode -> hardware decode
sh /app/multimedia_samples/multimedia_v4l2/sample_ffmpeg/ffmpeg_verify.sh /dev/video0 60 /tmp/ffmpeg_verify

# gstreamer: capture -> hardware H.264 encode
sh /app/multimedia_samples/multimedia_v4l2/sample_gstreamer/gst_verify.sh /dev/video0 30 /tmp/gst_verify
```

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| Build fails | Missing headers or library mismatch on the board | Confirm the image is 5.3.0; retry after `make clean` |
| `--hbmem` mode fails to queue | `mops` is `ion` | Switch `mops=dma` and reload, see [Switching to V4L2 Mode](./02_mode_switch.md) |
| Codec scripts take the software path | No `wave5-enc` node | Check the device tree mode and node as above |
| Stitch sample has no output | One channel produces no frames | Verify each node single-channel first, then combine |
