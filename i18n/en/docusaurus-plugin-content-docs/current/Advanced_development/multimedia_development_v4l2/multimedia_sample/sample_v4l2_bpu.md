---
sidebar_position: 6
title: "sample_capture_bpu User Guide"
description: "Inference sample: captured frames are scaled by the CPU to 224 x 224 and fed to the BPU for MobileNetV2 classification, with the Top-5 results printed for every frame"
---

# sample_capture_bpu User Guide

## Overview

`sample_capture_bpu` runs MobileNetV2 image classification with a V4L2 capture node as the frame source. Capture always uses the hbmem dmabuf mode. Each frame is scaled by the CPU (NEON instructions plus OpenMP parallelism, `common/resize.cpp`) to the model input size of 224 x 224 and written into an hbmem buffer; after the cache is flushed, the virtual and physical addresses of that buffer are handed directly to the BPU (Brain Processing Unit) for inference, with no extra copy between the scaled result and the model input. The Top-5 classes and scores of each frame are printed to the terminal; nothing is shown on the display. The program runs until Ctrl-C.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 capture node<br/>hbmem buffers]
    B --> C[CPU scaling<br/>NV12 224x224]
    C --> D[BPU inference<br/>MobileNetV2]
    D --> E[Top-5 results on the terminal]
```

The inference module `common/bpu_mobilenetv2.c` is copied from the file of the same name in `/app/multimedia_samples/sample_pipeline/single_3dgpu_bpu/`. The model file is provided by the `hobot-models-basic` package: `/opt/hobot/model/s100/basic/mobilenetv2_224x224_nv12.hbm` on RDK S100 and `/opt/hobot/model/s600/basic/mobilenetv2_224x224_nv12.hbm` on RDK S600; one of them is selected at build time according to `/sys/class/boardinfo/soc_name`.

## Source code and directory layout

The sample source is at `/app/multimedia_samples_v4l2/sample_capture_bpu`, with the following layout:

```shell
── sample_capture_bpu
   ├── sample_capture_bpu.c   # sample main program
   ├── Makefile               # builds the main program and the capture, scaling and inference modules under ../common, links libhbmem, libdnn and libhbucp
   ├── *.o                    # object files left by make: sample_capture_bpu.o, bpu_mobilenetv2.o, v4l2_video_capture.o, resize.o
   └── sample_capture_bpu     # executable produced by make
```

## Build

Run `make` in the source directory to build the sample:

```shell
cd /app/multimedia_samples_v4l2/sample_capture_bpu
make
```

The Makefile reads `/sys/class/boardinfo/soc_name` to decide the model path; this file exists only on the board, and building off the board fails with `SOC_NAME is empty!!!`.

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
cd /app/multimedia_samples_v4l2/sample_capture_bpu
./sample_capture_bpu -d 6
```

The program keeps running inference and prints statistics after it is stopped with Ctrl-C.

### Options

| Option | Meaning |
| --- | --- |
| `-d N` | Number of the capture node `/dev/videoN`, default 0 |

The capture resolution is taken from the negotiated result of the node and does not have to match the model input; the scaling is done by the program.

### Expected output

og05d1s stereo module (2592 x 1944 @ 30 fps), stopped with Ctrl-C after 12 s:

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture_bpu# ./sample_capture_bpu -d 6
[VP]: log level = 3
[HPL]: log level = 3
[UCPT]: log level = 6
capture: /dev/video6 NV12 2592x1944 stride=2592
[INFO] BPU model loaded: mobilenetv2_224x224_nv12 (input: 224x224, outputs: 1)
model: /opt/hobot/model/s100/basic/mobilenetv2_224x224_nv12.hbm
frame 1: hourglass(0.306) fountain(0.171) shower curtain(0.072) water bottle(0.067) cocktail shaker(0.055)
frame 2: shower curtain(0.191) bucket, pail(0.184) water bottle(0.044) breastplate, aegis, egis(0.041) poncho(0.032)
... (omitted, one line per frame)
frame 332: safety pin(0.097) gasmask, respirator, gas helmet(0.094) padlock(0.047) water bottle(0.043) umbrella(0.038)
summary: 332 frames, 332 inferred, 30.07 fps, 2.7 ms/frame (resize 1.5, infer 1.2)
[INFO] BPU model released
```

- The first 3 lines are the log level settings of the inference library; the `[INFO] BPU model loaded` line confirms the model has been loaded onto the BPU.
- One line per frame lists the 5 highest-scoring classes (ImageNet 1000-class labels) with their scores, in descending order of score.
- The cumulative per-frame time is printed once every 30 frames processed, in the format `30 frames: 3.4 ms/frame (resize 1.5, infer 1.9)`; the `summary` line gives the total frame count, the inferred frame count, the overall frame rate and the mean time per frame (with scaling and inference listed separately). Here 2.7 ms per frame is far below the 33.3 ms frame period, so the overall frame rate is determined by the camera.
- In each iteration the program waits for a new frame and then discards stale frames already queued, so processing follows the camera in real time and never replays a backlog.
- ISP auto exposure takes about 1 s to converge; for roughly the first 30 frames after the stream starts the image is over-bright and the classification results are unstable. This is normal.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `S_FMT: Invalid argument` followed by `capture open failed` | The node `-d` points to is not a camera capture node (for example, in `v4l2m2m` mode the default 0 is a `wave5` decoder node) | Find the `vs-videoN` node with `cat /sys/class/video4linux/videoN/name` and pass `-d N` explicitly |
| `capture open failed` without an `S_FMT` error | The camera link on that path is not up, or the node number does not exist | For link problems see Troubleshooting in [sample_capture User Guide](./sample_v4l2_capture.md) |
| The build reports `SOC_NAME is empty!!!` | Building in a non-board environment, where `/sys/class/boardinfo/soc_name` cannot be read | Run `make` on the board |
| Classification results jump around during the first few dozen frames | ISP auto exposure has not converged yet | Wait 1 s before reading the results, or discard the first 30 frames |
| `model buffer alloc failed` | hbmem allocation failed | Confirm that the `hb_mem` library version matches the image, then reboot and retry |
