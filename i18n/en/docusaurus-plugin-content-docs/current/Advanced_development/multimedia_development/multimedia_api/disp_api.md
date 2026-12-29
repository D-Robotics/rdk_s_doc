---
sidebar_position: 9
title: "Display Output - Display"
description: "RDK S100/S600 display output subsystem: IDU display controller, MIPI DSI output and HDMI display, based on the standard DRM framework"
---

# Display Output - Display

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Module Description

<DocScope products="RDK S100">

The Display subsystem is the video display engine in the S100 project; its main function is to provide video output at different resolutions for display.

</DocScope>
<DocScope products="RDK S600">

The Display subsystem is the video display engine in the S600 project; its main function is to provide video output at different resolutions for display.

</DocScope>

### Hardware Architecture

The display hardware of RDK S100/S600 consists of the SoC's internal **IDE** and the **LT9611UXD** bridge chip: the IDE integrates 2 IDUs internally and can output two video streams simultaneously, each supporting two output modes, MIPI DSI and MIPI CSI; the RDK development board outputs via MIPI DSI to an external LT9611UXD bridge chip, which converts the signal to HDMI for HDMI display output.

#### IDE Architecture:

IDE (Image Display Engine) includes the Image Display Unit (IDU) and image data output modules (MIPI CSI-2 Device and MIPI DSI). The IDU reads image data from memory for processing; inside the IDE, pixel format conversion (RGB2YUV) and pixel structure conversion (DPI2IPI) are supported, so that IDU output data can be output via MIPI DSI or MIPI CSI-2 Device; the MIPI DSI and MIPI CSI-2 Device controllers share one MIPI D-PHY.

After layer processing, the IDU sends the pixel stream out through the DPI interface, and finally it is serialized and output by the MIPI D-PHY TX, in two output modes:

- **MIPI DSI output** (see the <span style={{ color: '#4954e6' }}>blue path</span> in the figure below): the DPI interface directly connects to the MIPI DSI TX after RGB2YUV conversion, packets are output as DSI protocol packets, used for displays with a MIPI DSI interface
- **MIPI CSI output** (see the <span style={{ color: '#3ef61f' }}>green path</span> in the figure below): after DPI2IPI conversion, the DPI interface sends data via the IPI interface to the MIPI CSI TX, packets are output as CSI-2 packets, used for scenarios such as connecting to serial displays via a serializer (**currently not supported by software**)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/display/disp_ide_framework.png" alt="IDE architecture diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The modules are described as follows:
- **IDU**: Image Display Unit; reads layer buffers from memory, performs layer composition and scaling, and outputs a pixel stream according to display timing
- **DPI**: Display Pixel Interface; the IDU's parallel RGB pixel output interface, feeding MIPI DSI TX
- **IPI**: Image Pixel Interface; the pixel input of MIPI CSI TX; the IDU's DPI stream is sent in after conversion by the DPI2IPI module
- **MIPI DSI TX**: packets the IDU output pixel stream into DSI protocol packets
- **MIPI CSI TX**: the device-side CSI-2 protocol controller, packets the pixel stream from the IPI interface into CSI-2 packets and outputs them
- **MIPI D-PHY TX**: the MIPI output physical layer, performing high-speed serialization

#### S100/S600 HDMI Output Link

Because the SoC has no native HDMI output interface, the display signal must be sent out using the MIPI DSI protocol; therefore the development board has an external LT9611UXD bridge chip that converts MIPI DSI signals to HDMI signals for HDMI display output. The complete output link is shown in the figure below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/display/disp_framework.png" alt="S100/S600 HDMI output link" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The modules are described as follows:
- **LT9611UXD**: bridge chip that converts MIPI DSI signals to HDMI 2.0 signals for output
- **Other modules**: same as the module descriptions in the IDE architecture

:::info[Note]

The current development board implements only one HDMI output; users can extend a second video output according to their own needs.

:::

#### IDU Architecture:

The IDU is internally divided into two regions, AXI IF and Controller: pixel data of 6 layers is read from memory via AXI IF (RDMA → Async FIFO → LBUF), uniformly converted to YUV444 and sent to the Controller, where 6-layer overlay blending and post-processing (brightness/contrast/saturation, Gamma, Dither) are performed, and the pixel stream is finally output via the DPI interface; it also supports converting the composited image to YUV422/YUV420 and writing it back to memory.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/display/disp_idu_framework.png" alt="IDU architecture diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The modules are described as follows:

- **AXI IF**: AXI bus interface region; reads layer data from DDR and writes back data via RDMA/WDMA
- **Controller**: core region of the display controller; performs layer overlay blending and display timing generation, and outputs the DPI pixel stream
- **RDMA / WDMA**: read/write DMA, responsible for reading layer data from memory and writing writeback data back to memory respectively
- **Async FIFO**: asynchronous FIFO, buffers layer data across clock domains
- **LBUF**: Line Buffer; buffers layer data line by line
- **CLUT**: Color Look-Up Table; used for color mapping of 8-bpp palette formats (RGB layers only)
- **Upscaling**: upsampling module for YUV layers, achieving layer scaling (up to 6×)
- **LBUF scaling**: scaled line buffer
- **Overlay & Alpha-Blending**: layer overlay and alpha blending module; composites the 6 layers and the background layer by priority into one video stream
- **VPG**: Video Pattern Generator, used for debug display when there is no input
- **Brightness/Contrast/Saturation**: brightness, contrast, and saturation adjustment (Color-Adjust)
- **Gamma**: Gamma correction
- **Dither**: dithering, reducing color gradation distortion at low color depths
- **DPI**: Display Pixel Interface; the IDU's parallel RGB pixel output interface, feeding MIPI DSI TX

### Specifications

#### IDU

- The IDU module supports 6 channels in total: channels 0, 1, 4, and 5 are YUV layer channels; channels 2 and 3 are RGB layer channels
- Each channel supports a maximum input resolution of 2880x2160
- All 6 channels support Crop, with configurable crop width/height and crop origin coordinates
- YUV layers support UYVY Interleaved YUV422, VYUY Interleaved YUV422, YUYV Interleaved YUV422, YVYU Interleaved YUV422, UV Semi-planar YUV422, VU Semi-planar YUV422, UV Semi-planar YUV420, VU Semi-planar YUV420, Planar YUV422(YU YV), Planar YUV422(YV YU), Planar YUV420(YU YV), Planar YUV420(YV YU)
- RGB layers support 8-bpp (CLUT, palette), RGB565, Unpacked RGB888, Packed RGB888, ARGB, RGBA. Among them, the 8-bpp format has no endian issue; RGB565, Unpacked RGB888, and Packed RGB888 support little-endian only; ARGB and RGBA support little-endian or big-endian
- Supports overlay & alpha blending and key-color between the 6 layers, the background layer, and the hardware cursor (HW Cursor); alpha values and overlay layer priorities are configurable
- YUV layers support Up-Scale, with a maximum magnification of 6×
- Output supports Color-Adjust (contrast, saturation, brightness, hue, gamma, Dithering)
- Supports writeback; writeback formats include: UYVY, VYUY, YUYV, YVYU, NV12, NV21, Unpacked RGB888
- Output modes support MIPI CSI TX or MIPI DSI
<DocScope products="RDK S100">

- IDU output formats: RGB888, RGB565, RGB666, and conversion to YUV422, YCbCr via the RGB2YUV module
- Maximum pixel rate: 600 MHz; maximum output resolution 3840x2160

</DocScope>
<DocScope products="RDK S600">

- IDU output formats: RGB888, RGB565, RGB666, YUV444, and conversion to YUV422, YCbCr via the RGB2YUV module
- Maximum pixel rate: 625 MHz; maximum output resolution 3840x2160

</DocScope>

#### LT9611UXD

- Supported output resolution: 2560x1440@60FPS
- MIPI input: up to 2-Port, each Port configurable as 1/2/3/4 Lane, up to 2.5 Gbps per Lane; supports DSI V1.3
- MIPI input supports three transmission modes: Non-Burst Mode with Sync Pulses / Non-Burst Mode with Sync Events / Burst Mode
- Input data formats: DSI — RGB565, RGB666, RGB8/10/12bpc, Loosely 20bit YCbCr422, 20/24bit YCbCr422, 16bit YCbCr422, 12bit YCbCr420
- Only supports Video Mode, not Command Mode
- MIPI Clock supports Continuous Mode and Non-Continuous Mode
- When input via MIPI DSI, no initialization commands need to be sent via DCS; if the SoC's DSI driver sends DCS commands, LT9611UXD ignores them
- HDMI output: compatible with CEA/VESA standard resolutions; non-standard resolutions require writing the full video timing via I2C
- Supports HDCP, CEC, DDC/CI
- Supports Normal / Standby / Sleep power modes

#### MIPI TX

- The MIPI CSI TX controller is MIPI CSI-2 v2.0
- IDE has two MIPI TX outputs in total, configurable as CSI or DSI output; the two controllers share one D-PHY
- MIPI D-PHY supports up to 4 lanes x 2.5Gbps

## Software Description

### DRM Framework Overview

The S100/S600 display subsystem uses the standard Linux **DRM (Direct Rendering Manager)** framework, which consists of the user-space libdrm library and the kernel-space DRM driver (`hobot-drm`).

DRM abstracts the display subsystem into several standard components; their correspondence with the S100/S600 hardware is as follows:

| DRM Concept | Meaning | S100/S600 Hardware Correspondence |
| ------- | ---- | ------------- |
| CRTC | Display controller abstraction; reads layers, composites, and generates scan timing | IDU (`hobot-drm`) |
| Plane | Layer; carries the image buffer to be displayed; supports position/scaling/composition | IDU internal layers |
| Encoder | Signal conversion between CRTC and Connector | MIPI DSI Host (DSI protocol encapsulation) |
| Bridge | External protocol conversion chip after the Encoder | LT9611UXD (MIPI DSI → HDMI 2.0) |
| Connector | Physical output interface abstraction (status/EDID/hotplug) | HDMI interface (connector name `HDMI-A-1`) |
| Framebuffer / GEM | Display memory object; supports dma-buf zero-copy import | Image buffer (can be shared with PYM output buffer) |

### Correspondence between DRM Debug Information and Hardware

When using DRM, the main components of interest are Planes, CRTC, and Connector. After the system boots, you can use the modetest command to view these resources

#### Running modetest

> Note: the information printed by modetest may appear differently across versions.

Run `modetest -M hobot-drm -a`; typical output is as follows (some properties omitted):

```text
root@ubuntu:/# modetest -M hobot-drm -a
Encoders:
id  crtc    type    possible crtcs  possible clones
89  0   Virtual 0x00000001  0x00000000
153 0   Virtual 0x00000002  0x00000000
156 0   Virtual 0x00000001  0x00000000
158 0   Virtual 0x00000002  0x00000000
160 0   DSI     0x00000001  0x00000000

Connectors:
id  encoder status       name        size (mm)  modes  encoders
94  0       unknown      Writeback-1 0x0        0      89
  props:
    [...]
155 0       unknown      Writeback-2 0x0        0      153
  props:
    [...]
157 0       disconnected Virtual-1   0x0        0      156
  props:
    [...]
159 0       disconnected Virtual-2   0x0        0      158
  props:
    [...]
161 0       connected    HDMI-A-1    520x320    20     160
  modes:
    index name refresh (Hz) hdisp hss hse htot vdisp vss vse vtot
  #0 1920x1080 60.00 1920 2008 2052 2200 1080 1084 1089 1125 148500 flags: phsync, pvsync; type: preferred, driver
  #1 1920x1080 60.00 1920 2008 2052 2200 1080 1084 1089 1125 148500 flags: phsync, pvsync; type: driver
    [...]
  props:
    [...]

CRTCs:
id  fb  pos size
31  0   (0,0)   (0x0)
  #0  nan 0 0 0 0 0 0 0 0 0 flags: ; type:
  props:
    [...]
95  0   (0,0)   (0x0)
  #0  nan 0 0 0 0 0 0 0 0 0 flags: ; type:
  props:
    [...]

Planes:
id  crtc  fb  CRTC x,y  x,y gamma size  possible crtcs
35  0     0   0,0      0,0 0             0x00000001
  formats: UYVY VYUY YUYV YVYU NV16 NV61 NV12 NV21 YU16 YV16 YU12 YV12
  props:
    [...]
44  0     0   0,0      0,0 0             0x00000001
  formats: UYVY VYUY YUYV YVYU NV16 NV61 NV12 NV21 YU16 YV16 YU12 YV12
  props:
    [...]
53  0     0   0,0      0,0 0             0x00000001
  formats: R8 RG16 XR24 RG24 AR24 RA24
  props:
    [...]
62  0     0   0,0      0,0 0             0x00000001
  formats: R8 RG16 XR24 RG24 AR24 RA24
  props:
    [...]
71  0     0   0,0      0,0 0             0x00000001
  formats: UYVY VYUY YUYV YVYU NV16 NV61 NV12 NV21 YU16 YV16 YU12 YV12
  props:
    [...]
80  0     0   0,0      0,0 0             0x00000001
  formats: UYVY VYUY YUYV YVYU NV16 NV61 NV12 NV21 YU16 YV16 YU12 YV12
  props:
    [...]
99  0     0   0,0      0,0 0             0x00000002
  formats: UYVY VYUY YUYV YVYU NV16 NV61 NV12 NV21 YU16 YV16 YU12 YV12
  props:
    [...]
108 0     0   0,0      0,0 0             0x00000002
  formats: UYVY VYUY YUYV YVYU NV16 NV61 NV12 NV21 YU16 YV16 YU12 YV12
  props:
    [...]
117 0     0   0,0      0,0 0             0x00000002
  formats: R8 RG16 XR24 RG24 AR24 RA24
  props:
    8 type:
        flags: immutable enum
        enums: Overlay=0 Primary=1 Cursor=2
        value: 1
    [...]
126 0     0   0,0      0,0 0             0x00000002
  formats: R8 RG16 XR24 RG24 AR24 RA24
  props:
    [...]
135 0     0   0,0      0,0 0             0x00000002
  formats: UYVY VYUY YUYV YVYU NV16 NV61 NV12 NV21 YU16 YV16 YU12 YV12
  props:
    [...]
144 0     0   0,0      0,0 0             0x00000002
  formats: UYVY VYUY YUYV YVYU NV16 NV61 NV12 NV21 YU16 YV16 YU12 YV12
  props:
    [...]

Frame buffers:
id  size  pitch
```

#### Analyzing modetest Information

Taking the measured output above as an example, the correspondence between DRM debug information and hardware is described as follows (specific IDs are subject to actual output):

1、CRTC:

- 31 -> IDU 0
- 95 -> IDU 1

2、Encoders:

- 160 -> MIPI DSI Host (type DSI, encoder of the HDMI path)
- 89 -> IDU 0 writeback path (Virtual)
- 153 -> IDU 1 writeback path (Virtual)
- 156 -> IDU 0 CSI-TX path (Virtual)
- 158 -> IDU 1 CSI-TX path (Virtual)

3、Connectors:

- 94 -> Writeback-1 (IDU 0 writeback output)
- 155 -> Writeback-2 (IDU 1 writeback output)
- 157 -> Virtual-1 (MIPI CSI-TX output path of IDU 0)
- 159 -> Virtual-2 (MIPI CSI-TX output path of IDU 1)
- 161 -> HDMI-A-1 (HDMI interface; link: CRTC 31 -> Encoder 160 -> LT9611UXD bridge -> HDMI)

4、Planes (6 per CRTC, ownership distinguished by possible crtcs):

IDU 0:

- 35 -> yuv layer 0 (Overlay, zpos 0, YUV format, supports scaling + reflect-x/y)
- 44 -> yuv layer 1 (Overlay, zpos 1, same as above)
- 53 -> Primary Plane (RGB layer, zpos 2, no scaling/rotation support)
- 62 -> rgb layer 1 (Overlay, zpos 3, RGB format, supports scaling)
- 71 -> yuv layer 2 (Overlay, zpos 4)
- 80 -> yuv layer 3 (Overlay, zpos 5)

IDU 1 (layer layout and capabilities completely identical to IDU 0):

- 99 -> yuv layer 0
- 108 -> yuv layer 1
- 117 -> Primary Plane (RGB layer)
- 126 -> rgb layer 1 (Overlay, RGB format)
- 135 -> yuv layer 2
- 144 -> yuv layer 3

### DRM Quick Start

Based on the information obtained from modetest, you can run the following command to test HDMI functionality; before running, connect a monitor that supports 1080P@60Hz mode:

```sh
modetest -M hobot-drm -a -s 161@31:1920x1080 -P 35@31:1920x1080@NV12
```

After the command completes, the display should show the SMPTE test color bars ECR-1-1978:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/display/display_subsystem_smpte_patten.png" alt="SMPTE test color bars" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## API Reference

Refer to the open-source code: [drm lib](https://gitlab.freedesktop.org/mesa/libdrm/-/blob/main/xf86drmMode.h)

## Interface Reference

Refer to the open-source code: [drm lib](https://gitlab.freedesktop.org/mesa/libdrm/-/blob/main/xf86drmMode.h)

## Data Structures

Refer to the open-source code: [drm lib](https://gitlab.freedesktop.org/mesa/libdrm/-/blob/main/xf86drmMode.h)

## Return Values

Refer to the open-source code: [drm lib](https://gitlab.freedesktop.org/mesa/libdrm/-/blob/main/xf86drmMode.h)
