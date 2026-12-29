---
sidebar_position: 17
title: "Multimedia Terms and Abbreviations"
description: "Summary of terms and abbreviations in the Multimedia API Reference: categorized by hardware (module) and software (framework), covering input, ISP, geometry processing, display, codec, AI computing, bus memory, HBN, memory management, media framework, image formats, and more"
---

# Multimedia Terms and Abbreviations

This document summarizes the abbreviations and short forms that appear in the chapters of the *Multimedia API Reference*, organized by **hardware** (by module) and **software** (by framework), with general terms appended.

- For full English names, the official full names given in the documentation take precedence; the rest are common industry full names.
- `-` indicates a proper-noun abbreviation or that the documentation does not provide a corresponding full name.

## Hardware

### Input Interfaces

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| MIPI | Mobile Industry Processor Interface | Mobile industry processor interface standard (developed by the MIPI Alliance) |
| MIPI RX | Mobile Industry Processor Interface Receiver | MIPI receiver; receives image data input from the camera |
| CSI-2 | Camera Serial Interface | MIPI camera serial interface protocol |
| DPHY / CPHY / CDPHY | - | MIPI physical layer protocols; CDPHY is a combined PHY compatible with D-PHY / C-PHY |
| VC | Virtual Channel | MIPI virtual channel; each MIPI RX supports 4 VCs |
| SerDes | Serializer / Deserializer | Serializer/deserializer |
| GMSL | Gigabit Multimedia Serial Link | Gigabit multimedia serial link camera interface standard |
| POC | Power Over Coax | Powers the camera module over coaxial cable |
| I2C | Inter-Integrated Circuit | Inter-chip serial bus used to configure Sensor / SerDes |
| GPIO | General-Purpose Input/Output | General-purpose input/output pin |
| MCLK | Master Clock | Sensor reference master clock |
| MFP | Multi-Function Pin | Multi-function multiplexed pin |

### Acquisition and Input Processing

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| CIM | Camera Interface Manager | Camera access management module, supports online / offline operation |
| VIN | Video Input | Video input module (data source vnode in the HBN framework) |
| IPI | - | On-chip data path from MIPI RX to CIM |
| CPE | Camera Process Engine | Camera processing engine; physical grouping consisting of MIPI RX + CIM + ISP + YNR + PYM |
| TPG | Test Pattern Generator | Test pattern generator; can output images without a sensor connected |
| EMB | Embedded Data | Embedded data output by the sensor along with the image (exposure, temperature, etc.) |
| RAWDS | - | 2x2 downsampling functional block inside CIM |
| LPWM | - | VIN trigger signal module (PWM-like square wave, configurable from 1 Hz to 500 kHz) |
| VCON | - | VIN board-level interface module (I2C/POC/GPIO/PHY mapping) |
| FSYNC | Frame Synchronization | Frame synchronization signal, used for synchronized exposure of multiple cameras |

### ISP Image Signal Processing

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| ISP | Image Signal Processor | Image signal processor |
| MCFE | Multi-Context Front End | ISP front end; multi-channel scheduling control and buffer management |
| CFA | Color Filter Array | Color filter array (Bayer arrangements such as RGGB / RCCB) |
| TDMF | - | ISP time-division multiplexing scheduling mode |
| YNR | Y Noise Reduction | Luminance noise reduction module |
| 2DNR / 3DNR | 2-D / 3-D Noise Reduction | Spatial noise reduction / temporal noise reduction |
| AE / AWB / AF | Auto Exposure / Auto White Balance / Auto Focus | Auto exposure / auto white balance / auto focus |
| 2A | AE + AWB | Collective term for auto exposure and auto white balance (2A algorithm) |
| HDR | High Dynamic Range | High dynamic range composition mode |

### Geometry Processing

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| PYM | Pyramid | Pyramid processing module; image downscaling and ROI multi-layer output |
| DS / BL / SRC | Down Sampling / BiLinear / Source | PYM output layers: downsampling layer / bilinear layer / source layer |
| GDC | Geometric Distortion Correction | Geometric distortion correction module (offline playback only); supports rotation and viewpoint transformation |
| STITCH | - | Image stitching module; positions multiple inputs by ROI and performs Alpha blending |

### Display

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| DISP | Display | Display output module |
| IDU | Image Display Unit | Image display unit |
| IDE | Image Display Engine | Image display engine, including IDU and MIPI TX |
| MIPI TX | Mobile Industry Processor Interface Transmitter | MIPI transmitter; outputs images to display devices |
| DSI | Display Serial Interface | MIPI display serial interface |
| HDMI | High-Definition Multimedia Interface | High-definition multimedia interface |
| VPG | Video Pattern Generator | Test pattern generator (MIPI TX screen-less self-test) |
| HSA / HBP / HFP / VSA / VBP / VFP | Horizontal / Vertical Sync Active, Back / Front Porch | Display timing parameters such as horizontal/vertical sync and blanking back/front porch |

### Codec

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| VPU | Video Processing Unit | Video processing unit; performs H.264 / H.265 encoding and decoding |
| VENC / VDEC | Video Encoder / Video Decoder | Video encoding / video decoding |
| JPU | JPEG Processing Unit | JPEG image processing unit; performs JPEG / MJPEG encoding and decoding |
| JENC / JDEC | JPEG Encoder / JPEG Decoder | JPEG encoding / JPEG decoding |
| CODEC | Coder-Decoder | Codec (collective term for VPU / JPU) |

### AI and Graphics Computing

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| BPU | Brain Processing Unit | AI inference acceleration unit |
| PE | Processing Element | BPU core processing element (CORE_TYPE_4PE / 2PE / 1PE indicates the core type) |
| GPU | Graphics Processing Unit | Graphics processor (Mali-G78AE); supports 2D/3D graphics and general-purpose computing |
| GPGPU | General-Purpose computing on GPU | General-purpose computing on GPU |
| VDSP | - | DSP digital signal processing unit |
| CPU | Central Processing Unit | Central processing unit |

## Software
### HBN Multimedia Framework

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| HBN | - | Core software framework of the multimedia system (includes HBN Framework API / Camera API / ISP API) |
| vnode | Virtual Node | Software abstraction node of HBN for hardware acceleration units (VIN/ISP/PYM/GDC/STITCH, etc.) |
| vflow | Virtual Flow | Video processing pipeline formed by connecting multiple vnodes |
| ichn / ochn | Input / Output Channel | Input channel / output channel of a vnode |
| VPF | Video Processing Framework | Video processing framework (libvpf, hosting hbn_vnode_* / hbn_vflow_* interfaces) |
| libcam | - | Camera-side user-space library (Camera API implementation) |
| camsys | Camera System | Camera subsystem (CIM/ISP/PYM, etc.; supports both HBN and V4L2 operating modes) |
| VPM | - | Pipeline configuration management (vpm_config.json defines the CIM/ISP/YNR path) |
| OTF | On The Fly | Hardware direct connection (corresponds to online mode in software); data does not pass through DDR |
| M2M / m2m | Memory to Memory | Offline data transfer / binding mode via DDR |
| HAL | Hardware Abstraction Layer | Hardware abstraction layer |

### Memory Management Framework

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| hbmem / HB_MEM | - | Shared memory management library libhbmem (hb_mem_* interfaces) |
| ION | - | Kernel memory allocator that manages device-tree reserved memory regions (memory source for hbmem) |
| CMA | Contiguous Memory Allocator | Linux contiguous physical memory allocator (ion_cma / cma_reserved regions) |
| carveout | - | Dedicated memory region reserved as a whole and physically contiguous (ION heap type) |
| dmabuf | DMA Buffer | Linux cross-device DMA buffer sharing mechanism (zero-copy transfer) |
| GBM | Generic Buffer Manager | Graphics buffer management library (libgbm, used with DRM display) |

### Graphics Computing Framework

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| OpenGL | Open Graphics Library | Desktop 3D graphics standard API |
| OpenGL ES | OpenGL for Embedded Systems | Embedded 3D graphics standard API (GPU interface) |
| EGL | - | Interface between rendering APIs and native window systems; manages graphics contexts/surfaces |
| OpenCL | Open Computing Language | Open parallel computing standard API |
| Vulkan | - | Cross-platform graphics / compute API |

### Image and Video Formats

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| YUV | Y luminance + U/V chrominance | Luminance-chrominance color space and pixel formats (4:4:4 / 4:2:2 / 4:2:0 sampling) |
| NV12 / NV21 | - | YUV 4:2:0 dual-plane semi-planar formats (Y plane + UV/VU interleaved plane) |
| NV16 / NV61 / NV24 / NV42 | - | UV(VU) interleaved formats for YUV 4:2:2 / 4:4:4 |
| YUYV / YVYU / UYVY / VYUY | - | YUV 4:2:2 packed formats (16 bpp) |
| YUV420SP | YUV 4:2:0 Semi-Planar | 4:2:0 semi-planar format (i.e., NV12) |
| yuv420p | - | YUV 4:2:0 planar format |
| RAW | - | Sensor raw Bayer image format (RAW8 to RAW24; the number indicates the bit width) |
| RGB | Red Green Blue | RGB color model / pixel format family (RGB565, RGB24, etc.) |
| ARGB / RGBA / ABGR / BGRA | - | 32 bpp packed pixel formats with an Alpha channel |
| RGB888 | - | RGB format with 8 bits per channel (one of the ISP output formats) |
| H.264 | Advanced Video Coding (AVC) | Video coding standard |
| H.265 | High Efficiency Video Coding (HEVC) | Video coding standard |
| JPEG | Joint Photographic Experts Group | Still image compression standard |
| MJPEG | Motion JPEG | Video format using frame-by-frame JPEG encoding |
| BMP | Bitmap | Bitmap image file format |

## General Terms

| Abbreviation | Full English Name | Description |
| --- | --- | --- |
| FPS | Frames Per Second | Frame rate (frames per second) |
| ROI | Region of Interest | Region of interest (crop region in VIN/PYM/GDC/encoding) |
| CRC | Cyclic Redundancy Check | Cyclic redundancy check |
| MCU | Microcontroller Unit | Microcontroller (one of the synchronization trigger sources) |
| RTC | Real-Time Clock | Real-time clock |
| PPS | Pulse Per Second | Pulse-per-second signal (multi-camera / LiDAR synchronization) |
| GPS | Global Positioning System | Global positioning system (external timing source) |
| PHC | PTP Hardware Clock | NIC PTP hardware clock (unified timeline) |
| gPTP | Generalized Precision Time Protocol | Network precision time synchronization protocol |
| LiDAR | Light Detection and Ranging | LiDAR (time-aligned with Camera data) |
| bpp | Bits Per Pixel | Bits per pixel |
| MSB / LSB | Most / Least Significant Bit | Most / least significant bit |
| UUID | Universally Unique Identifier | Universally unique identifier |
| GFLOPS | Giga Floating-point Operations Per Second | Giga floating-point operations per second (computing power unit) |
