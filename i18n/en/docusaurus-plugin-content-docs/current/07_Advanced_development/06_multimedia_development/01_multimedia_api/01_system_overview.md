---
sidebar_position: 1
title: "System Overview"
description: "RDK S100/S600 Multimedia System Overview"
---

# System Overview

## How to Use This Document
### Document Organization
- Section 1: Overall description of the multimedia system
- Section 2: The core software framework of the multimedia system, HBN (some modules of the multimedia system are currently not included in the HBN framework; they are described in detail later)
- Section 3: Debugging methods for the multimedia system
- Sections 4-14: Detailed introduction to each independent module, including basic information, usage, cautions, and so on
- Sections 15-16: Camera connection and image quality debugging methods

### How to Use the Document
1. Understand the multimedia system as a whole and its core framework
    - Read Section 1 of the multimedia chapter carefully to understand the components of the multimedia system (including Sections 4-12 of the multimedia chapter) and the relationships among them
    - Read Section 2 of the multimedia chapter carefully to understand the core software framework HBN of the multimedia system
    - Browse Section 3 of the multimedia chapter to learn what debugging methods the multimedia system provides, so that when you encounter problems later you know what methods are available for debugging
2. Combined with the demos in the [Sample Code](/Advanced_development/multimedia_development/multimedia_sample) chapter, learn the modules in Sections 4-14 of the multimedia chapter one by one; by this point you can build the camera capture and processing pipeline
3. Follow Sections 15-16 of the multimedia chapter to connect the camera and debug image quality


## Overall Overview
The multimedia system integrates multiple hardware acceleration units, allowing the CPU to focus on its strengths: running the operating system and processing business logic.
At the same time, the system provides concise and flexible APIs for efficiently connecting and coordinating hardware acceleration units. The following introduces both hardware and software aspects:
1. Hardware: Details the composition of hardware modules and the data interaction mechanisms among hardware units.
2. Software: Explains the design and functions of software APIs, and how to use APIs to achieve efficient data collaboration among different hardware units.

## Hardware

| Module | Full Name | Description |
| --- | --- | --- |
| MIPI RX | Mobile Industry Processor Interface Receiver | Mobile Industry Processor Interface (receiver side), a standard defined by the MIPI Alliance, used to receive image data input from cameras |
| CIM | Camera Interface Manager | Camera access management module, supports online or offline operation |
| ISP | Image Signal Processor | Image signal processor |
| PYM | Pyramid | Pyramid processing module: image downscaling and ROI |
| GDC | Geometric Distortion Correction | Geometric distortion correction module |
| STITCH | Stitch hardware Module | Image stitching processing module |
| IDU | Image Display Unit | Image display unit |
| MIPI TX | Mobile Industry Processor Interface Transmitter | Mobile Industry Processor Interface (transmitter side), a standard defined by the MIPI Alliance, used to output image data to display devices |
| IDE | Image Display Engine | Contains the image display unit (IDU) and the image data output module (MIPI TX) |
| VPU | Video Processing Unit | Video processing unit, performs video encoding and decoding, supports H.264/H.265 |
| JPU | JPEG Processing Unit | JPEG image processing unit, performs JPEG and MJPEG encoding and decoding |
| 3DGPU | 3D Graphics Processing Unit | Acceleration unit for 3D image rendering |

### Framework
The multimedia chapter includes multiple hardware acceleration units, introduced below in two categories:
1. Camera subsystem related modules: MIPI RX, CIM, ISP, YNR, PYM, GDC, STITCH, IDU, MIPI TX
2. Other multimedia modules: VPU, JPU, 3DGPU

The Camera subsystem related modules are related in hardware, described in detail below:
<DocScope products="RDK S100">
![Simplified hardware framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/s100_hardware_framework_simple.png)
Legend (upper right) explanation:
- OTF: Direct hardware connection, named online mode in software configuration
- DMA IN/ DMA OUT: Interact with DDR through DMA for the input or output of hardware processing units, named offline mode in software configuration

Hardware acceleration unit explanation:
- MIPI RX: 3 CDPHY channels; each channel supports DPHY up to 2.5Gbps/lane x 4lane or CPHY up to 2.5Gsps/trio x 3trio, supports 4VC per channel, and supports up to 12 input channels.
- MIPI TX (not shown in the figure): 2 DPHY channels, each 2.5Gbps/lane x 4lane, supporting RX bypass and IDU output methods.
- CIM: Interfaces with MIPI RX; can connect directly to other modules or store to DDR, from which other modules then read.
- ISP: 2 ISP devices, each ISP supports up to 2x4K@60fps processing.
- YNR: 1 YNR device, each YNR supports up to 2x4K@60fps processing.
- PYM: 3 PYM devices, each PYM supports up to 4K@60fps processing.
- GDC: 1 GDC device, 4K@60fps processing.
- STITCH: 1 STITCH device.
</DocScope>

<DocScope products="RDK S600">
![Simplified hardware framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/s600_hardware_framework_simple.png)

Hardware acceleration unit explanation:
- MIPI RX: 6 CDPHY channels; each channel supports DPHY up to 2.5Gbps/lane x 4lane or CPHY up to 2.5Gsps/trio x 3trio, supports 4VC per channel, and supports up to 24 input channels.
- MIPI TX (not shown in the figure): 2 DPHY channels, each 2.5Gbps/lane x 4lane, supporting RX bypass and IDU output methods.
- CIM: Interfaces with MIPI RX; can connect directly to other modules or store to DDR, from which other modules then read.
- ISP: 4 ISP devices, each ISP supports up to 2x4K@60fps processing.
- YNR: 4 YNR devices; only YNR3 supports 3DNR, and each YNR supports up to 2x4K@60fps processing.
- PYM: 5 PYM devices, each PYM supports up to 4K@60fps processing.
- GDC: 2 GDC devices, 4K@60fps processing.
- STITCH: 1 STITCH device.
</DocScope>

### Data Interaction
The chip has built-in dedicated data channels; camera data received by MIPI RX can be connected directly to modules such as CIM, ISP, and YNR for high-speed direct transfer of video data without reading or writing DDR, thereby saving DDR bandwidth and greatly improving performance.
However, because hardware resources are limited, when more cameras are connected, time-division multiplexing must be used for processing, and video data must be buffered through DDR.

Based on whether data transfer relies on DDR buffering, data interaction between hardware acceleration units can be divided into the following two modes:
1. Offline mode (green arrows in the figure): Data is transferred through DDR; upstream modules write data to DDR, and downstream modules read from DDR.
2. Online mode (red arrows in the figure): Data is passed directly from upstream modules to downstream modules without reading or writing DDR, significantly improving performance.

<DocScope products="RDK S100">
![Hardware framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/s100_hardware_data_path.svg)

- CIM: Can output online to ISP0/ISP1 (RAW) and PYM0/PYM1 (YUV), or go offline to DDR, after which modules read and use the data stream through DDR.
- ISP: 2 ISP devices, each supporting 4 online + 8 offline inputs.
- YNR (not shown in the figure): 1 YNR device; can only connect to ISP1 in online mode.
- PYM: 3 PYM devices; PYM0/PYM1 are full-featured modules supporting online/offline, while PYM4 supports only offline.
- GDC: 1 GDC device, supports only offline mode.
- STITCH: 1 STITCH device, supports only offline mode.
- IDE (bottom of the figure): 2 IDE devices; each IDE includes an IDU and MIPI TX. MIPI RX can connect directly to MIPI TX for output, or read data from DDR through the IDU and then output it.

The input/output data interaction modes supported by each hardware acceleration unit are as follows:

| Hardware Acceleration Unit | Input Mode | Output Mode |
| --- | --- | --- |
| MIPI | online | online |
| CIM0 | online/offline | online/offline |
| CIM1 | online | online/offline |
| CIM4 | online | offline |
| STITCH | offline | offline |
| ISP(0,1) | online/offline | online/offline |
| PYM(0,1) | online/offline | offline |
| PYM(4) | offline | offline |
| GDC | offline | offline |
| YNR | online | online |

</DocScope>

<DocScope products="RDK S600">
![Hardware framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/s600_hardware_framework.png)

- CIM: Can output online to ISP0/ISP1/ISP2/ISP3 (RAW) and PYM0/PYM1/PYM2/PYM3 (YUV), or go offline to DDR, after which modules read and use the data stream through DDR.
- ISP: 4 ISP devices, each supporting 4 online + 8 offline inputs, and each ISP supports up to 2x4K@60fps processing.
- YNR (not shown in the figure): 4 YNR devices; can only connect to ISP1 in online mode.
- PYM: 5 PYM devices; PYM0/PYM1/PYM2/PYM3 are full-featured modules supporting online/offline, while PYM4 supports only offline, with 4K@120fps processing.
- GDC: 2 GDC devices, support only offline mode, with 4K@60fps processing.
- STITCH: 1 STITCH device, supports only offline mode.
- IDE (bottom of the figure): 2 IDE devices; each IDE includes an IDU and MIPI TX. MIPI RX can connect directly to MIPI TX for output, or read data from DDR through the IDU and then output it.

The input/output data interaction modes supported by each hardware acceleration unit are as follows:

| Hardware Acceleration Unit | Input Mode | Output Mode |
| --- | --- | --- |
| MIPI | online | online |
| CIM0 | online | online/offline |
| CIM1 | online | online/offline |
| CIM2 | online | online/offline |
| CIM3 | online/offline | online/offline |
| CIM4 | online | offline |
| CIM5 | online | offline |
| STITCH | offline | offline |
| ISP(0,1,2,3) | online/offline | online/offline |
| PYM(0,1,2,3) | online/offline | offline |
| PYM(4) | offline | offline |
| GDC(0,1) | offline | offline |
| YNR(0,1,2,3) | online | online |

</DocScope>

Note: This is only a basic function description. For typical usage scenarios and related restrictions in specific solution designs, see the description of each module.

## Software
### Framework

![Software framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/soft_framework.jpeg)

The role of each API is introduced below from left to right:
1. HBN API: Includes HBN Framework API, ISP API, and Camera API, covering all modules in the camera capture pipeline
    - HBN Framework API: The core framework of the multimedia system software. It treats each module as a node (vnode) and connects each module to form a pipeline (vflow). It currently covers VIN, ISP, VSE, GDC, and 2DGPU. For details, see the HBN Framework Interface description.
    - ISP API: Used to dynamically configure and obtain ISP module parameters. For details, see Image Quality ISP; static parameter configuration and data flow of the ISP module are implemented in the HBN Framework.
    - Camera API: Used to configure the Camera Sensor. It is not covered by the HBN Framework API, but can be attached to the VIN node through the interface. For details, see Video Input Camera.
2. MediaCodec API: Used to control the VPU and JPU modules, implementing H264, H265, and JPEG encoding and decoding. For details, see Video Codec Codec.
3. OpenGL ES, EGL, OpenCL, Vulkan: Interfaces of 3DGPU, the general 3DGPU framework. For details, see 3DGPU.
4. DRM API: Interface of the video display module. For details, see Video Output Display.
5. HB_MEM API: Implements management of large blocks of physically contiguous memory in user space. For details, see Memory Management Hbmem.
    - Implements video frame data buffering: Memory used by all hardware acceleration units and DMA modules must be physically contiguous.
    - Implements video frame data flow: The underlying layer is based on dmabuf, implementing image data transfer between different drivers in kernel space and between kernel space and user space.

### Data Interaction
When processing video frame data, hardware acceleration units require DDR buffers with physically contiguous addresses. To meet this requirement, the multimedia system software provides the HB_MEM API, which has the following features:

- User-space memory allocation: Supports allocating large blocks of physically contiguous memory in user space to meet video processing requirements.
- Dedicated memory region: Allocated memory comes from the ION region (a memory region reserved in the device tree, which standard Linux system allocators do not use). For details, see the ION System Debugging Guide.
- Zero-copy data transfer: Based on the underlying dmabuf framework, implements direct data transfer between different drivers and between kernel space and user space, avoiding memory copy operations.
- Efficient memory management: Avoids frequent memory allocation and release through a memory pool (mempool), thereby reducing frequent switching between user space and kernel space and improving memory allocation efficiency.
- Video frame structure support: Provides the structure hb_mem_graphic_buf_t to describe the data content and format information of video frames.

Therefore, in the multimedia system software, data exchange between different hardware acceleration units is completed based on the structure hb_mem_graphic_buf_t. For APIs that do not support hb_mem_graphic_buf_t,

conversion can be completed in various ways, as described below:
1. The video frame data structure used by HBN API and MediaCodec API is hb_mem_graphic_buf_t
2. The DRM API is also implemented based on dmabuf at the underlying layer; you can obtain the dmabuf file descriptor from hb_mem_graphic_buf_t and convert it to dma_buf_map_t
