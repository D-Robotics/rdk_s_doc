---
sidebar_position: 2
title: "sample_capture User Guide"
description: "Minimal capture sample: interactive frame grabbing from a capture node to disk, supporting driver-allocated (mmap) and hbmem buffer modes"
---

# sample_capture User Guide

## Overview

`sample_capture` opens a V4L2 (Video4Linux2) capture node and keeps it streaming, grabbing frames on demand at a command prompt: `g` grabs 1 frame, `l` grabs 12 frames in a row and reports the frame rate of that burst. By default the buffers are allocated by the driver (mmap mode); `-m 1` switches to userspace hbmem allocation, with the buffers imported into the capture node as dmabuf. The buffers carry a `share_id` for downstream modules that need a sharing handle. The node streams continuously from startup; while the program sits at the prompt, completed frames are returned to the driver, and each grab first discards the stale frames in the queue so that the first file is a fresh frame.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[ISP / CIM]
    B --> C[v4l2 capture node]
    C --> D[mmap or hbmem buffers]
    D --> E[Frame files in the current directory]
```

Each frame is written as one file in the current directory at run time, named `video_<node number>_<width>x<height>_<frame index>_<timestamp>.<nv12|raw>`. The timestamp in the file name is the monotonic clock time of the vb2 buffer (ns). The extension follows the actual format reported by the node's `G_FMT`: `.nv12` for nodes that output NV12 through the ISP, and `.raw` for the others (sensor RAW or direct CIM output).

## Source code and directory layout

The sample sources are at `/app/multimedia_samples_v4l2/sample_capture`, with the following layout:

```shell
── sample_capture
   ├── sample_capture.c   # Sample main program: argument parsing, command prompt, frame grabbing and saving to disk
   ├── Makefile           # Includes the parent Makefile.in and links libhbmem
   └── sample_capture     # Executable produced by make
```

Opening, dequeuing from, returning buffers to and closing the capture node are implemented in the shared wrapper `../common/v4l2_video_capture.c`: `v4l2_video_capture_open_mmap()` is the driver allocation mode and `v4l2_video_capture_open_hbmem()` is the hbmem dmabuf mode; for the differences between the two, see [Buffer Management and Zero-Copy](../multimedia_api/buffer.md).

## Build

Run `make` in the source directory to build the sample:

```shell
cd /app/multimedia_samples_v4l2/sample_capture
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
sh script/switch_scene.sh -s 0                          # Built-in scene table 0: direct CIM output without ISP or GDC, the node outputs the sensor's raw format
```

`sample_capture` was verified with built-in scene table 0, so it uses `switch_scene.sh -s 0` instead of the `sh script/scene_preset.sh gdc_disable` (T1, NV12 through the ISP on every stream) used by the other samples; the difference between the two scenes is described in [Scene selection](./overview.md#scene-selection).

#### Changing the environment

- Wire the cameras according to your own setup: the mapping between the GMSL deserializer ports and the MIPI interfaces, and how the sensor modules are connected, are described in [Hardware usage guide](./overview.md#hardware-usage-guide).
- Switch to V4L2 mode: the steps to unload the HBN drivers, load the V4L2 drivers and start `isp_service` are in [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).
### Running the sample

```shell
cd /app/multimedia_samples_v4l2/sample_capture
./sample_capture -d 6            # Driver allocation (mmap) mode
./sample_capture -d 6 -m 1       # hbmem allocation (dmabuf import) mode
```

At the `Command:` prompt, enter a command: `g` grabs 1 frame, `l` grabs 12 frames, `h` prints the command list and `q` quits.

### Options

| Option | Meaning |
| --- | --- |
| `-d N` | Number of the capture node `/dev/videoN`, required |
| `-s 0\|1` | `1` (default) saves the grabbed frames to files, `0` grabs without saving |
| `-m 0\|1` | `0` (default) driver-allocated MMAP buffers, `1` userspace hbmem buffers |

`-s` and `-m` accept only `0` or `1`; any other value prints `<option> expects 0 or 1` and exits. Exit code: 0 if at least 1 frame was grabbed and no file write failed, 1 otherwise.

### Expected output

og05d1s stereo module (2592 x 1944 @ 30 fps), driver allocation mode, running `l`, `l`, `g`, `q` in turn:

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture# ./sample_capture -d 6
capture: /dev/video6 NV12 2592x1944 stride=2592 sizeimage=7558272 bufs=6 mode=MMAP(driver) save=1
buf0: fd=5 share_id=-1 phys=0x404eb0000 virt=0xffffa1be0000
... (omitted, 6 buffers in total)
frame 1: idx=0 share_id=-1 size=7558272 -> video_6_2592x1944_0001_135649644073000.nv12
... (omitted)
burst: 12 frames, 30.03 fps
... (omitted, the 12 frames of the second l)
burst: 12 frames, 30.00 fps
frame 25: idx=0 share_id=-1 size=7558272 -> video_6_2592x1944_0025_135650443642000.nv12
quit
summary: 25 frames grabbed, 25 saved, 188956800 bytes
```

- The `capture:` line gives the negotiated format of the node, the stride, the bytes per frame, the buffer count and the buffer mode; `mode=MMAP(driver)` is the driver allocation mode, and `share_id=-1` means the buffers carry no share handle.
- The `burst:` line is the measured frame rate of the 12 frames grabbed by one `l` command; it should be close to the sensor's nominal frame rate.
- The `summary:` line gives the total frame count, the number saved and the total byte count; in this example each frame is 7 558 272 bytes (2592 x 1944 x 1.5) and 25 frames total 188 956 800 bytes, so make sure the partition holding the current directory has enough free space before saving to disk.

hbmem mode (`-m 1`), running `l`, `q`:

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture# ./sample_capture -d 6 -m 1
capture: /dev/video6 NV12 2592x1944 stride=2592 sizeimage=7558272 bufs=6 mode=DMABUF(hbmem) save=1
buf0: fd=5 share_id=177 phys=0x465700000 virt=0xffff8b720000
... (omitted)
frame 1: idx=0 share_id=177 size=7558272 -> video_6_2592x1944_0001_135720644395000.nv12
... (omitted)
burst: 12 frames, 30.00 fps
quit
summary: 12 frames grabbed, 12 saved, 90699264 bytes, last burst 12 frames at 30.00 fps
```

`mode=DMABUF(hbmem)` together with a `share_id` on every buffer (177 to 182 in this example) means the hbmem sharing path is in use. This mode runs under the default `mops=ion` setting of the 5.3.0 image; there is no need to switch to `mops=dma`.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `STREAMON: Remote I/O error` | The camera link of the channel is not up: the sensor is not bound, the GMSL serializer does not respond, etc. | Reproduce with `v4l2-ctl -d /dev/videoN --stream-mmap --stream-count=3`, then check the `s_stream` log of the sensor in `dmesg`; reload the sensor driver following [Switching to V4L2 Mode](../multimedia_api/mode_switch.md) and check the hardware connection |
| `S_FMT: Invalid argument` | `-d` does not point to a video capture node (for example a `-meta` node or a `wave5` codec node), or the node has not established its format yet | Confirm with `cat /sys/class/video4linux/videoN/name` that the node is named `vs-videoN` |
| The file extension is `.raw` | The scene table routes this channel directly from CIM, so the node outputs the sensor's raw format instead of NV12 | For NV12, switch to a scene whose output goes through the ISP; see [Example Code Introduction](./overview.md#scene-selection) |
| `getframe: Connection timed out` | No frame arrived within 3 s after streaming started | Check the link; the first frame arrives within about 1.2 s at most after streaming starts, so retry once |
