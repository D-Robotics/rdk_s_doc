---
sidebar_position: 1
title: "Overview"
description: "V4L2 multimedia development overview: document composition, usage and system summary"
---

import DocScope from '@site/src/components/DocScope';

# Overview

V4L2 is the standard Linux interface for camera subsystems. The system runs in HBN mode by default. After the V4L2 drivers are loaded, the camera pipeline is exposed as `/dev/videoN` and can be accessed with standard tools such as `v4l2-ctl`, `media-ctl`, `gstreamer` and OpenCV.

## How to use this guide

### Document composition

This guide consists of two parts:

**Multimedia API Reference** (this part) covers the principles and usage of the V4L2 interface:

- Overview: interface positioning, environment check and quick start (this page)
- Switching to V4L2 mode from HBN mode
- Selecting a scene and locating device nodes
- Capture and integration: format setup and capture with v4l2-ctl, gstreamer, OpenCV and C
- Buffer management and zero-copy (dmabuf, hbmem, userptr)
- GDC distortion correction: pipeline setup and parameter download
- Troubleshooting, localized by driver, node, link and data layers

**Multimedia Application Development** covers the sample code: the sample code introduction and the per-sample user guides, with FFmpeg and GStreamer hardware encoding each on their own page.

### Reading path

1. Read this page, complete the environment check and capture the first frame through the quick start
2. After switching modes per "Switching to V4L2 Mode", choose a built-in scene or write a `scene_table` per "Selecting a Scene and Locating Nodes"
3. Pick a capture path in "Capture and Integration" for application integration; read "Buffer Management and Zero-Copy" when sharing buffers with encoders or GPUs
4. Read "Using GDC Distortion Correction" when distortion correction is needed
5. Localize problems with the layered method of "Troubleshooting"
6. Refer to the complete implementations in the Multimedia Application Development samples

## System summary

Both interfaces cover the same hardware, and only one of them can be bound to the camera hardware at a time.

The V4L2 interface covers camera input and image processing:

| Module | Function |
| --- | --- |
| SerDes | GMSL serializer and deserializer |
| MIPI | MIPI CSI receiver |
| CIM | Camera input, online and offline output |
| ISP | Image signal processing |
| YNR | Temporal and spatial noise reduction |
| PYM | Image scaling and pyramid |
| GDC | Geometric distortion correction |

For hardware block diagrams and module specifications see the [multimedia system overview](/Advanced_development/multimedia_development/multimedia_api); for sensor driver development see the [V4L2 camera bring-up overview](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/v4l2).

Not available through this camera V4L2 device: STITCH and display output. Codec is provided by the VPU, separate from the camera pipeline: in the `v4l2m2m` device tree mode it is the `wave5` V4L2 M2M device used by FFmpeg and GStreamer; in `mediacodec` mode it goes through the vendor MediaCodec interface. The two modes are mutually exclusive; for switching and samples see the sample_ffmpeg, sample_gstreamer and sample_capture_encode User Guides under Multimedia Application Development. These functions coexist with V4L2 mode.

## Environment check

The image ships with the V4L2 drivers and tools. Before switching:

```bash
# driver modules
ls /lib/modules/$(uname -r)/hobot-drivers/camsys/*/*.ko | grep -E "vid_v4l2|v4l2_cim|v4l_mipicsi|hobot_isp_v4l2|pym_v4l_drv|gdc_v4l_drv|hobot_ynr_v4l2"

# userspace tools
which v4l2-ctl media-ctl
```

When all seven driver modules and both tools are present, the switch condition is met.

## Quick start

The commands below take the system from the default HBN mode to the first captured frame, given per platform. The example uses imx219 (MIPI); replace it with the sensor driver of the module in use.

<DocScope versions=">=5.3.0" products="RDK S100">

```bash
# 1. unload HBN drivers
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipidbg \
         hobot_mipicsi hobot_pym_jplus hobot_gdc hobot_ynr \
         hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    rmmod $m 2>/dev/null
done

# 2. load V4L2 drivers, sensor first and vid_v4l2 last (imx219, MIPI)
modprobe hobot_sensor
modprobe imx219
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

```bash
# 1. unload HBN drivers
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipidbg \
         hobot_mipicsi hobot_pym_jplus hobot_gdc hobot_ynr \
         hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    rmmod $m 2>/dev/null
done

# 2. load V4L2 drivers, sensor first and vid_v4l2 last (imx219, MIPI)
modprobe hobot_sensor
modprobe imx219
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

```bash
# 3. start the auto exposure service (required for RAW sensors)
nohup isp_service > /var/log/isp_service.log 2>&1 &

# 4. check nodes and links
ls /dev/video*
media-ctl -p | grep -cE "^[[:space:]]+-> .*\[ENABLED\]"

# 5. capture one frame
v4l2-ctl -d /dev/video0 --list-formats
v4l2-ctl -d /dev/video0 \
    --set-fmt-video=width=1920,height=1080,pixelformat=NV12 \
    --stream-mmap --stream-skip=30 --stream-count=1 \
    --stream-to=/tmp/frame.yuv
```
Expected result: `ls /dev/video*` lists `vs-video*` nodes, the link count is greater than 0, the width and height from `--get-fmt-video` match the sensor output, and `/tmp/frame.yuv` is `Size Image × 1` bytes.

Each step is documented in detail in the following chapters. When the switch fails, nodes are missing or no frame arrives, check the troubleshooting section at the end of "Switching to V4L2 mode".

For a new module, complete the sensor driver and device tree configuration first, then return to this series for capture.
