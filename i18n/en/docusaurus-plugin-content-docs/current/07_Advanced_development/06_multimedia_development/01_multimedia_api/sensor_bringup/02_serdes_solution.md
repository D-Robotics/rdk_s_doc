---
sidebar_position: 2
title: "SERDES Integration Solution and Limitations"
description: "Camera SERDES integration solution, module limitations, and integration assessment"
---

# SERDES Integration Solution and Limitations

## Overview

:::doc_scope{products="RDK S100"}
S100 has 3 MIPI CSI RX devices and supports up to 12 camera modules, with a number of limitations in integration and use. This document mainly describes the constraints and reasons to note during solution design when connecting to the SoC, and also lists some typical usage scenarios.
:::

:::doc_scope{products="RDK S600"}
S600 has 6 MIPI CSI RX devices and supports up to 24 camera modules, with a number of limitations in integration and use. This document mainly describes the constraints and reasons to note during solution design when connecting to the SoC, and also lists some typical usage scenarios.
:::

## Module Introduction

Schematic of the modules in the Camsys subsystem within the SoC:

<DocScope products="RDK S100">
![Hardware framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/s100_hardware_data_path.svg)
</DocScope>

<DocScope products="RDK S600">
![Hardware framework simplified](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/s600_hardware_framework_simple.png)
</DocScope>

The Camera portion includes Sensor/SerDes/Poc, and the Pipeline includes VIN/ISP/PYM/GDC/STITCH. Basic information for each module is as follows:

:::doc_scope{products="RDK S100"}

| Module   | Device             | Function Description                                                                                                                                                                                            | Performance Metrics                                                                                                                                                                                                               |
| ------ | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Camera | Sensor             | RAW module: no internal ISP, outputs RAW data, internal HDR(PWL), synchronizable; <br/>YUV module: internal ISP, outputs YUV data, synchronizable                                                                                        | Typical resolution 8M/2M; typical frame rate 30 fps; data format RAW12/YUV422; <br/>data volume `width * height * fps * bit/pixel`                                                                                                                |
| SerDes | MAXIM: GMSL1/GMSL2 | MAX9296A (3G/6G, 2 channels combined)<br/>MAX96718 (3G/6G, 2 channels independent)<br/>MAX96712 (3G/6G, 4 channels independent)<br/>MAX96724 (3G/6G, 4 channels independent)<br/>MAX96722 (3G, 4 channels)<br/>TI: FPD-Link III (UB954 2 channels, UB960 4 channels) | Link rate 3G/6G (MAXIM) / 3.8G (TI)                                                                                                                                                                                   |
| Pipeline   | MIPI RX            | MIPI CSI-2 CDPHY                                                                                                                                                                                    | 3 RX channels, up to 12 sensors<br/>Supports RAW/YUV on the same RX<br/>CPHY 2.5Gsps×3trio, DPHY 2.5Gbps×4lane<br/>Each RX supports 4VC (4xIPI), up to 12 channels<br/>Max line length 4096 pixel<br/>If 1 YUV sensor is connected, theoretical bandwidth of that RX is 9.6Gbps |
| Pipeline   | MIPI TX            | MIPI CSI-2 V2.1 DPHY                                                                                                                                                                                | 2 TX channels, supports bypass/idu output; 2.5Gbps×4lane; <br/>bypass can select any RX, idu max 2880x2160                                                                                                                                |
| Pipeline   | CIM                | Connects to RX0/RX1/RX4, each CIM has 4 IPIs                                                                                                                                                              | Supports only online to ISP0/1 or PYM0/1, and also offline to DDR; <br/>if YUV is connected, it can connect directly to PYM0/PYM1, but only 1 channel and must exclusively occupy that PYM                                                                                              |
| Pipeline   | ISP                | ISP0+ISP1, supports raw dump, pass through/manual mode                                                                                                                                                  | 2 x 4K@120fps                                                                                                                                                                                                          |
| Pipeline   | PYM                | PYM0+PYM1 full features; PYM2 partial features (offline only)                                                                                                                                                       | 2 x 4K@120fps + 1 x 4K@60fps; src max 4096x4096                                                                                                                                                                       |
| Pipeline   | GDC                | Only 1 GDC, offline only                                                                                                                                                                             | 3840x2160@60fps; max 3840x2160; min 100x100                                                                                                                                                                          |
:::

:::doc_scope{products="RDK S600"}

| Module   | Device             | Function Description                                                                                                                                                                                            | Performance Metrics                                                                                                                                                                                                                 |
| ------ | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Camera | Sensor             | RAW module: no internal ISP, outputs RAW data, internal HDR(PWL), synchronizable; <br/>YUV module: internal ISP, outputs YUV data, synchronizable                                                                                        | Typical resolution 8M/2M; typical frame rate 30 fps; data format RAW12/YUV422; <br/>data volume `width * height * fps * bit/pixel`                                                                                                                  |
| SerDes | MAXIM: GMSL1/GMSL2 | MAX9296A (3G/6G, 2 channels combined)<br/>MAX96718 (3G/6G, 2 channels independent)<br/>MAX96712 (3G/6G, 4 channels independent)<br/>MAX96724 (3G/6G, 4 channels independent)<br/>MAX96722 (3G, 4 channels)<br/>TI: FPD-Link III (UB954 2 channels, UB960 4 channels) | Link rate 3G/6G (MAXIM) / 3.8G (TI)                                                                                                                                                                                     |
| Pipeline   | MIPI RX            | MIPI CSI-2 CDPHY                                                                                                                                                                                    | 6 RX channels, up to 24 sensors<br/>Supports RAW/YUV on the same RX<br/>CPHY 2.5Gsps×3trio, DPHY 2.5Gbps×4lane<br/>Each RX supports 4VC (4xIPI), up to 24 channels<br/>Max line length 4096 pixel<br/>If 1 YUV sensor is connected, theoretical bandwidth of that RX is 10.72Gbps |
| Pipeline   | MIPI TX            | MIPI CSI-2 V2.1 DPHY                                                                                                                                                                                | 2 TX channels, supports bypass/idu output; 2.5Gbps×4lane                                                                                                                                                                             |
| Pipeline   | CIM                | Connects to RX0/RX1/RX3/RX4, each CIM has 4 IPIs                                                                                                                                                          | Supports only online to ISP0/1/3 or PYM0/1/3, and also offline to DDR<br/>; if YUV is connected, it can connect directly to PYM0/PYM1/PYM3, but only 1 channel and must exclusively occupy that PYM                                                                                       |
| Pipeline   | ISP                | ISP0+ISP1+ISP2+ISP3, supports raw dump, pass through/manual mode                                                                                                                                        | 4 x 4K@120fps                                                                                                                                                                                                            |
| Pipeline   | PYM                | PYM0+PYM1+PYM2+PYM3 full features; PYM4 partial features (offline only)                                                                                                                                             | 4 x 4K@120fps + 1 x 4K@60fps; src max 4096x4096                                                                                                                                                                         |
| Pipeline   | GDC                | 2 GDCs, offline only                                                                                                                                                                             | 3840x2160@60fps; max 3840x2160; min 100x100                                                                                                                                                                            |
:::

## Usage Limitations

When designing an integration solution, note the usage limitations of some modules to avoid scenarios that cannot meet requirements.

### SERDES

#### SER: MAX96717F

Supports only 3G rate; commonly used for 2M modules. When connecting to the MAX9296A, note that it can only use 3G and cannot be mixed with 6G. Only PipeZ is available; note this in the bring-up configuration.

#### SER: MAX96717

Supports 3G/6G; commonly used for 8M modules. Only PipeZ is available; note this in the bring-up configuration (the main difference from MAX9295A).

#### DES: MAX9296A

Has 2 Link channels, but the rates (3G/6G) of the 2 Links cannot be configured separately; both must use 3G or both 6G. For a mixed 2M(3G)+8M(3G/6G) scenario, note that if only 3G is available, transmitting 8M may have insufficient bandwidth, requiring a reduced frame rate; if a mixed 2M(3G)+8M(6G) full-frame-rate requirement exists, MAX96718A or MAX96712 can be used instead. There are 2 CSI outputs, but their CSIs' CLKs are not fully independent and affect each other; if used separately, pay attention to timing and the possibility of frame drops.

#### DES: MAX96718

Has 2 Link channels and is basically compatible with MAX9296A; supports configuring the rates of the 2 Links separately (see the MAX96718 register manual 0x1, 0x4). The main difference from MAX9296A is that the data sources of PipeY and PipeZ need to be configured and selected (see 0x161).

#### DES: MAX96712

Has 4 Link channels; the rates of all 4 Links (3G/6G) can be configured independently. There are 4 CSI outputs, but their CSIs' CLKs are not fully independent and affect each other; if used separately, pay attention to timing and the possibility of frame drops.

#### DES: MAX96722

Has 4 Link channels and is basically compatible with MAX96712, but supports only 3G rate.

#### DES: MAX96724

Has 4 Link channels and is functionally similar to MAX96712, but has only 4 pipes and fewer GPIOs.

:::note SerDes Rate Description
Maxim's SerDes Link rates are 3G/6G, i.e., transmission rates in Gbps; actual effective bandwidth is about 2.6G/5.2G. When connecting sensors, ensure the bandwidth requirements are met.
- 8M@30fps bandwidth requirement: `3840 * 2160 * 30 * 12(raw12) = 2.99Gbps`.
- 2M@30fps bandwidth requirement: `1920 * 1080 * 30 * 12(raw12) = 746.50Mbps`.
:::

:::tip Main Focus Areas of SerDes Solution Design
- The match between the modules used in the integration scenario and the rate (must meet bandwidth requirements; note mixed integration methods).
- The I2C buses of each DES should be as independent as possible; do not attach other devices to avoid conflicts.
- Design the Link interface order to match the recommended order where possible; if different, mark it in advance.
:::

### MIPI-CSI

#### MIPI RX

:::doc_scope{products="RDK S100"}
S100 RX usage notes:

- All 3 RX channels are independent 4lane/3trio, max DPHY 2.5Gbps/lane or CPHY 2.5Gsps/trio; theoretically each RX can connect up to 4x8M, but limited by the deserializer rate, currently only up to 3x8M + 1x2M is supported.
- RX connects to CIM and supports only online to the ISP (raw) or PYM (yuv) within this CPE.
- Regardless of raw or yuv modules, each RX can connect 4 channels.

:::note Main Focus Areas of Solution Design
- YUV module integration has a limitation if used online: it must exclusively occupy the PYM.
- The CIM can use ISP0/ISP1 pass through mode online, but in this mode it exclusively occupies the ISP device.
- Each ISP has 4(online)+8(offline) input paths; if an ISP is exclusively occupied, pay special attention not to exceed the limit.
:::


:::doc_scope{products="RDK S600"}
S600 RX usage notes:

- All 6 RX channels are independent 4lane/3trio, max DPHY 2.5Gbps/lane or CPHY 2.5Gsps/trio; theoretically each RX can connect up to 4x8M, but limited by the deserializer rate, currently only up to 3x8M + 1x2M is supported.
- If a yuv module is connected, the theoretical integration bandwidth of that RX is 10.72Gbps.
- RX connects to CIM and supports only online to the ISP (raw) or PYM (yuv) within this CPE.
- Regardless of raw or yuv modules, each RX can connect 4 channels.

:::note Main Focus Areas of Solution Design
- YUV module integration has a limitation if used online: it must exclusively occupy the PYM.
- The CIM can use ISP0/ISP1/ISP2/ISP3 pass through mode online, but in this mode it exclusively occupies the ISP device.
:::


## Integration Assessment

:::doc_scope{products="RDK S100"}

### Integration Bandwidth Calculation

When integrating a camera, evaluate the theoretical requirements and limits between modules on the path. The integration path generally involves serializer/deserializer, MIPI, CIM, ISP (RAW), PYM, GDC/STITCH (optional), etc. Connected modules are generally divided into RAW/YUV sensors. RAW sensors generally require ISP processing on the path; if processing performance is required, consider the performance and limits of the relevant modules on the path together. For data integration, the upstream deserializer, MIPI, and CIM have more significant impact.

- **On the DES side**: Its MIPI output rate must meet the total bandwidth requirement and also the camera output timing. On S100, the mainstream Maxim deserializer's maximum rate is 2.5G; other vendors or higher rates require additional adaptation.
- **On the MIPI side**: The total IPI bandwidth must be greater than the mipiclk input data bandwidth, otherwise IPI overflow may occur:
  - Its FIFO is small; with data accumulation, the larger the line length, the longer the accumulation time and the more likely overflow is.
  - If the IPI rate is greater than the mipiclk input rate, then theoretically no IPI overflow occurs.
- For limitations of other hardware modules, refer to the module specifications.

The bandwidth calculations here are all based on RAW16; other RAW sizes are converted proportionally. Actual camera integration data volume:

- 1 channel 8M RAW16: `3840x2160*2*8*30 ≈ 4Gbps`.
- 1 channel 2M YUV: `1920x1080*16*30 ≈ 1Gbps`.

### Platform Module Bandwidth

:::doc_scope{products="RDK S100"}

The IPI interface of the S100 CIM uses 48bit mode, with an IPI rate (pix_clk) limit of 600MHz.

- **IPI bandwidth**: 600M × 48bit = **28.8Gbps**

#### MIPI Bandwidth {#mipi-bandwidth-s100}
| Interface Type | Calculation Method | Bandwidth |
| --- | --- | --- |
| DPHY | 4 × 2.5G/lane | 10Gbps |
| CPHY | 2.5 Gsps/trio × (16/7) bit/symbol × 3 trio | ≈ 17.1Gbps |

> Note: Each CPHY symbol carries 16/7 ≈ 2.28bit of effective data; multiply by the corresponding coefficient when calculating.

#### IPI Bandwidth (Shared by DPHY/CPHY) {#ipi-bandwidth-s100}

When IPI transmits different data formats, the number of pixels that can be transmitted per IPI clock differs:

| Data Format | Pixels per IPI Clock | Bandwidth Calculation | Bandwidth |
| --- | --- | --- | --- |
| RAW (bit width ≤ 16bit) | 3 pixels | 600M × 3 × 16 | **28.8Gbps** |
| YUV422-8bit | 1 pixel | 600M × 1 × 16 | **9.6Gbps** |

**Mixed integration scenario**: When RAW and YUV data are connected simultaneously on the same RX, because YUV data is present, the maximum IPI transmission bandwidth is limited to **9.6Gbps**

:::

:::doc_scope{products="RDK S600"}

S600: The IPI interface of the CIM uses 48bit mode, with an IPI rate (pix_clk) limit of 670MHz.

- **IPI bandwidth**: 670M × 48bit = **32.16Gbps**

#### MIPI Bandwidth {#mipi-bandwidth-s600}

| Interface Type | Calculation Method | Bandwidth |
| --- | --- | --- |
| DPHY | 4 × 2.5G/lane | 10Gbps |
| CPHY | 2.5 Gsps/trio × (16/7) bit/symbol × 3 trio | ≈ 17.1Gbps |

> Note: Each CPHY symbol carries 16/7 ≈ 2.28bit of effective data; multiply by the corresponding coefficient when calculating.

#### IPI Bandwidth (Shared by DPHY/CPHY) {#ipi-bandwidth-s600}

When IPI transmits different data formats, the number of pixels that can be transmitted per IPI clock differs:

| Data Format | Pixels per IPI Clock | Bandwidth Calculation | Bandwidth |
| --- | --- | --- | --- |
| RAW (bit width ≤ 16bit) | 3 pixels | 670M × 3 × 16 | **32.16Gbps** |
| YUV422-8bit | 1 pixel | 670M × 1 × 16 | **10.72Gbps** |

**Mixed integration scenario**: When RAW and YUV data are connected simultaneously on the same RX, because YUV data is present, the maximum IPI transmission bandwidth is limited to **10.72Gbps**

:::


:::doc_scope{products="RDK S100"}
### Supported Integration Specifications

The S100 system has 3 RX in total, each with 4 IPIs, theoretically supporting 12 camera channels. It supports CPHY and DPHY, and the bandwidth limits of different PHY types are: C-PHY 17.1Gbps, D-PHY 10Gbps. Integration specifications for a single RX (calculated with RAW12):

**RAW camera integration**:

| Configuration                  | Bandwidth Requirement | C-PHY(17.1G)                | D-PHY(10G)                  | Feasibility                 |
| ---------------------- | -------- | --------------------------- | --------------------------- | ---------------------- |
| 4×8M RAW12 @30fps      | 16.72G   | Supported (PHY limit)            | Not supported (exceeds PHY)            | Requires adjusting sensor blanking |
| 3×8M+1×2M RAW12 @30fps | 13.59G   | Supported (PHY:79.5% IPI:47.2%) | Not supported (exceeds PHY) | Only C-PHY               |
| 3×8M RAW12 @30fps      | 12.54G   | Supported (PHY:73.3% IPI:43.5%) | Not supported (exceeds PHY) | Only C-PHY               |
| 2×8M+1×2M RAW12 @30fps | 9.41G    | Supported (PHY:55.0% IPI:32.7%) | Supported (PHY:94.1% IPI:32.7%) | Both               |

**YUV camera integration**:

| Configuration                | Bandwidth Requirement | C-PHY(17.1G)                | D-PHY(10G)                  | Feasibility         |
| ----------------------- | -------- | --------------------------- | --------------------------- | -------------- |
| 2×8M+1×2M YUV422 @30fps | 10.77G   | Not supported (exceeds IPI)            | Not supported (exceeds IPI+PHY)        | Not feasible         |
| 2×8M YUV422 @30fps      | 9.58G    | Supported (PHY:56.0% IPI:99.8%) | Supported (D-PHY limit)          | Both, near limit |
| 1×8M+3×2M YUV422 @30fps | 8.36G    | Supported (PHY:50.7% IPI:87.1%) | Supported (PHY:83.6% IPI:87.1%) | Both           |
| 1×8M+2×2M YUV422 @30fps | 7.17G    | Supported (PHY:41.9% IPI:74.7%) | Supported (PHY:71.7% IPI:74.7%) | Both           |

**Mixed integration (RAW+YUV)**:

| Configuration            | Bandwidth Requirement | C-PHY(17.1G)     | D-PHY(10G)         | Feasibility                                  |
| ------------------- | -------- | ---------------- | ------------------ | --------------------------------------- |
| 1×8M RAW + 1×8M YUV | 8.97G    | Supported             | Supported (D-PHY limit) | Both, near limit                          |
| 2×8M RAW + 1×2M YUV | 9.36G    | Supported (IPI limit) | Supported (IPI limit)   | Both near IPI limit, requires adjusting sensor blanking |

In addition, the camera path of S100 also supports RAW8/RAW10/RAW16/RAW20; the corresponding integration combinations can be calculated according to the method above.

> Note: The calculations above estimate and evaluate bandwidth under normal conditions; the sensor's actual bandwidth must be confirmed with the module vendor.

:::
