---
sidebar_position: 1
title: Overview
description: RDK S100/S600 multimedia system debugging guide overview: scope, data flow paths, and debugging preparation
---

# Overview

The multimedia chapter contains various hardware acceleration units, and multiple hardware units can be combined into complex pipelines, so a rich set of debugging methods is required.

Debugging methods are closely related to the software framework. As can be seen from the software framework (highlighted parts), there are 5 types of APIs:

![Software framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/debug/API.jpg)

| Interface Type | Hardware Modules | Link |
| --- | --- | --- |
| HBN | VIN, ISP, PYM, GDC, STITCH, Camera related | [HBN Debugging Guide](./02_hbn_debug_guide.md) |
| MediaCodec | VPU, JPU | [MediaCodec Debugging Guide](./03_mediacodec_debug_guide.md) |
| OpenGL ES, OpenCL | 3DGPU | Not available |
| DRM | IDU | Not available |
| HB_MEM | DDR | Not available |

This document introduces system-level debugging methods for the multimedia pipeline. Its content covers debugging and observation nodes across the entire video path, as well as cross-module fault localization approaches.

It helps developers locate system-level issues such as "no image, corrupted display, stuttering and dropped frames, and synchronization anomalies".

:::info Platform Note
The node paths and commands in this document are based on actual board debugfs/procfs output; differences between S100 and S600 are separated using the product switch markers on the page and are not described individually.
:::

## Data Flow Path

Multimedia data flows in the direction of "capture → processing → output":

- **Capture side**: Camera enters CIM/VIN through SerDes and MIPI
- **Processing side**: Image processing and downscaling are performed by modules such as ISP, PYM, GDC, and GPU
- **Output side**: Video encoding/decoding through VENC/VDEC and display output through Display

Scheduling of each module falls into two categories by interface type:

- **Unified scheduling by the HBN framework**: VIN, ISP, PYM, GDC, and STITCH are connected to the Vflow pipeline as vnodes and scheduled uniformly by the HBN framework
- **Controlled by independent interfaces**: Modules such as Display, VENC, VDEC, and GPU are controlled and scheduled through their own independent interfaces

The data flow is shown below:

![Data flow diagram](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/debug/camsys_data_vflow.jpg)

For module concepts and hardware block diagrams, see [Base Framework - HBN](../01_hbn_api.md).
