---
sidebar_position: 1
title: "ISP Overview"
description: "RDK S100/S600 ISP hardware block diagram, input/output paths, and hardware specifications"
---

# ISP Overview

## Overview

ISP (Image Signal Processing) is a key unit for processing the output signals of front-end image sensors. Its main function is to adapt to image sensors from different vendors to achieve the best image quality and performance.

This document introduces the ISP hardware block diagram, input/output paths, and hardware specifications. For ISP software development, refer to the other two articles in this directory: [ISP HBN API](./02_isp_hbn_api.md) and [ISP Tuning API](./03_isp_tuning_api.md).

## Hardware Block Diagram

::::doc_scope{products="RDK S100"}
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/video-path-hw.png" alt="S100 video path hardware block diagram (Sensor → MIPI RX → CIM → ISP → PYM, CPE0 / CPE1 / CPE Lite groups + AXI bus)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

S100 has **2** ISP hardware instances (ISP0 / ISP1), and the two ISP cores can process video streams in parallel.

The figure above divides the media modules into three groups of continuous online processing units — **CPE (Camera Process Engine)**. Each CPE consists of MIPI RX + CIM + ISP + YNR + PYM, and S100 has three groups in total: CPE0 / CPE1 / CPE Lite.

:::tip YNR Noise Reduction
S100 has **1** YNR hardware instance (YNR1), supporting 2DNR / 3DNR. Only the second stage of the CPE1 path, ISP1, can be directly connected to YNR (`ISP1 → YNR1 → PYM1` fully online link); outputting directly via `ISP → PYM` without YNR is also possible.
:::
::::

:::doc_scope{products="RDK S600"}
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/s600-video-path-hw.png" alt="S600 video path hardware block diagram (Sensor → MIPI RX → CIM → ISP → PYM + AXI bus)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

S600 has **4** ISP hardware instances (ISP0 ~ ISP3), with the same path composition as S100 (Sensor → MIPI RX → CIM → ISP → PYM). S600 capabilities:

- **ISP**: 4 (ISP0 ~ ISP3).
- **YNR**: 4 (YNR0 ~ YNR3), of which **YNR0-2 support only 2DNR, and YNR3 supports 2DNR & 3DNR**.
:::

Next, look inside the ISP. In the ISP diagram below, the processing pipeline is fixed as four stages `MCFE → RAW Domain → RGB Domain → Output Formatter`, which successively perform multi-channel scheduling, RAW domain correction, RGB domain color processing, and output format conversion:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/isp-pipeline.png" alt="ISP image signal processing hardware pipeline (CIM → MCFE → RAW Domain → Demosaic → RGB Domain → Output Formatter → 3DNR → PYM)" style={{ width: '100%', maxWidth: '1300px', height: 'auto', display: 'block', margin: '0 auto' }} />

**MCFE**: Multi-Context Front End, used for ISP multi-channel scheduling control and buffer management, performing Multi-camera image processing per channel.

**RAW Domain**: RAW domain image processing, responsible for the various corrections and processing after RAW data enters the ISP. It is divided by function into the following categories:

- **Input and format**: input port (including input crop), channel switch, input formatter, sensor offset linear, digital gain.
- **Gamma / bit depth processing**: gamma FE (i.e. decompander), gamma_sqrt, gamma_sq, gamma BE.
- **Defective pixel and noise**: raw frontend, static defect pixel, sinter.
- **White balance and calibration**: static white balance, radial shading correction, mesh shading correction, chromatic aberration.
- **Gain and demosaic**: digital gain iridix, iridix, demosaic.

**RGB Domain**: RGB domain image processing, responsible for color correction and format adjustment of RGB data:

- **Color correction**: purple fringe correction, color matrix, RGB gamma.
- **Cropping and noise reduction**: crop, cnr.
- **Forward/reverse gamma**: gamma RGB forward SQ, gamma RGB reverse SQ.

**Output Formatter**: CS (color space) conversion, converting RGB channel data into formats such as YUV, followed by output control via output control.

## ISP Input/Output Paths

Each ISP supports both online and offline access modes, with 12 input channels in total. Choose according to the scenario:

- **online direct input (4 channels, `ISP Ch0 ~ Ch3`)**: directly connected from CIM to ISP, with data not passing through DDR. Advantages are low latency and saved memory bandwidth; the limitation is that it can only receive data from the CIM of the preceding stage in the same CPE group (on S100, ISP0 ← CIM0, ISP1 ← CIM1).
- **offline memory input (8 channels, `ISP Ch4 ~ Ch11`)**: reads data written by CIM from DDR. Offline paths are **not limited to the same CPE group** — each ISP can select the data output by any CIM (for example, both ISP0 and ISP1 can take the CIM output of CPE0 or CPE1). This provides flexible networking at the cost of an extra memory read/write hop (bandwidth and latency overhead).

ISP output supports two modes, which can run in parallel:

- **streaming output**: the processing result goes directly to the downstream module (YNR / PYM) through the online output link.
- **offline output**: the processing result is written to DDR for the downstream module or CPU to read from memory.

During software configuration, the input mode is distinguished by `slot_id` (online uses 0 to 3, offline uses 4 to 11), and the output mode is configured through `ochn_attr`. See [Data Structures Used by HBN Framework APIs](./02_isp_hbn_api.md#数据结构).

## ISP Hardware Specifications

Main features of the ISP hardware IP itself:

- **Multi-camera support**: each ISP hardware IP supports 16 channels, and software can connect up to 12 sensors, with the other 4 channels used for safety slots.
- **Maximum resolution**: 4096 × 2160.
- **Support for flexible Color Filter Array (CFA) formats**: RGGB, RCCB, RCCG, RYYCy.
- **Module data formats**:
  - Linear data: Raw 8, 10, 12, 14, 16, 20, 22, 24-bit.
  - Compressed data: Raw 8, 10, 12, 14, 16-bit; Decompanding: Log-1, PWL.
- **Functional safety features**: built-in self-test (BIST); dedicated functional safety circuits for continuous inspection; abnormal interrupt controller.

## API Usage Scenarios

**Streaming scenario**: when you need to connect the ISP into a video path (create a vnode node, configure attributes, bind upstream and downstream), use [ISP HBN API](./02_isp_hbn_api.md) to connect the ISP as a processing node in the pipeline.

**Tuning scenario**: after the stream starts, when you need to control the ISP at runtime (switch 2A between auto/manual, set exposure/white balance, retrieve statistics), use [ISP Tuning API](./03_isp_tuning_api.md).
