---
sidebar_position: 7
title: "ADC User Guide"
description: "ADC User Guide"
---

# ADC User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the use of the MCU-side ADC driver, including hardware capabilities, the differences between the standard and private drivers, software architecture, code paths, and usage examples.

- **Positioning**: Helps users develop ADC sampling on the MCU.
- **Target audience**: Advanced customization developers who need to develop ADC sampling functionality.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](./basic_information.md).
- **Relationship with other modules**: ADC sampling values are related to board identification; the Sample reads the Board ID and DDR type through ADC channels. Calibration must be completed before sampling; see [FAQ](#faq).

## Hardware Support

<DocScope products="RDK S100">

| Feature | Value |
|---|---|
| Number of ADC hardware units | 1 |
| Available external channels | 13 |
| Pin names | `ADC_IO[0]`, `ADC_IO[1]`, `ADC_IO[3]`~`ADC_IO[13]` (no `ADC_IO[2]`) |
| Resolution | 12 bit |
| Voltage measurement range | 100 mV – 1700 mV |

</DocScope>
<DocScope products="RDK S600">

| Feature | Value |
|---|---|
| Number of ADC hardware units | 2 (ADC0 / ADC1) |
| Available external channels | 9 |
| Pin names | `ADC0_IO7`, `ADC1_IO0`~`ADC1_IO7` |
| Resolution | 12 bit |
| Voltage measurement range | 100 mV – 1700 mV |

:::note Note
In addition to the 9 external channels above, there are 3 board ID channels (`BOARD_ID4`~`BOARD_ID6`) used to identify the baseboard type and version; they are not user sampling channels.
:::

</DocScope>

## Software Driver

The ADC driver uses a layered design: the application layer can choose the standard ADC driver or the private ADC driver. The standard driver accesses registers through the low-level LLD or board-level configuration, while the private driver directly operates hardware registers.

```mermaid
flowchart LR
    App[Application layer] --> Std["Standard ADC driver<br/>Adc.c"]
    App --> Priv["Private ADC driver<br/>Adc_Private.c"]
    Std --> LLD["Low-level driver<br/>Adc_Lld.c"]
    LLD --> Reg["Registers<br/>Adc_Register.h"]
    Priv --> Reg
    Std --> Cfg["Board configuration<br/>Adc_PBcfg / Adc_Cfg"]
```

There are actually two sets of ADC drivers in the code, with the following differences

- Standard ADC Driver
    - Located in the McalCdd/Adc directory; contains the complete ADC module implementation, including Adc.h, Adc.c, Adc_Lld.h, Adc_Lld.c, etc.
    - Provides complete ADC functionality

- Private ADC Driver
    - Located in the McalCdd/Adc directory; contains Adc_Private.h and Adc_Private.c
    - Provides simplified interfaces for internal use

### Usage Flow

- General usage flow of the standard ADC driver:
    ```c
    // 1. Initialize the ADC module
    Adc_Init(NULL_PTR);
    // 2. Set the result buffer
    Adc_SetupResultBuffer(AdcGroup_0, dataBuffer);
    // 3. Start conversion
    Adc_StartGroupConversion(AdcGroup_0);
    // 4. Read results
    Adc_ReadGroup(AdcGroup_0, dataBuffer);
    // 5. Stop conversion
    Adc_StopGroupConversion(AdcGroup_0);
    // 6. De-initialize
    Adc_DeInit();
    ```

- Usage flow of the private ADC driver:
    ```c
    // 1. Initialize ADC hardware
    Adc_Private_Init(0);
    // 2. Read the result of a specific channel
    Adc_Private_ReadChannelResult(0, channel, &result);
    // 3. De-initialize
    Adc_Private_DeInit(0);
    ```

### Key Differences

| Feature         | Standard ADC Driver                              | Private ADC Driver                          |
|--------------|----------------------------------------|-------------------------------------|
| Complexity       | Complete ADC driver implementation with rich functionality              | Simplified interface with limited functionality         |
| Configuration     | Uses the complete configuration structure (including Adc_GroupsCfg) | Directly operates hardware registers         |
| API richness    | Provides complete ADC functional APIs                     | Provides only the most basic initialization and read functions   |
| Interrupt support     | Complete interrupt and callback mechanism                     | Does not use interrupts                 |
| Conversion mode     | Single conversion and multiple conversions                  | Supports single conversion only                  |
| Trigger mode     | Hardware trigger and software trigger                  | Supports software trigger only                  |
| Threshold check     | Software threshold check and hardware threshold check                    |  Does not support threshold check                   |
| Injected conversion support      | Supports injected conversion and normal conversion                 |  Supports normal conversion only                  |
| Error handling     | Complete error detection and reporting mechanism                  | Simple error handling                  |



## Code Paths

```bash
# Driver source code:
McalCdd/Adc/inc/Adc.h                        # Public API interface
McalCdd/Adc/inc/Adc_Lld.h                    # Low-level hardware operation function declarations
McalCdd/Adc/inc/Adc_Private.h                # Private structures, macros, and function declarations
McalCdd/Adc/src/Adc.c                        # Public API implementation
McalCdd/Adc/src/Adc_Lld.c                    # Low-level hardware operation implementation; configures registers directly
McalCdd/Adc/src/Adc_Private.c                # Private function implementation
McalCdd/Common/Register/inc/Adc_Register.h   # Register address and bit field definitions
Platform/Schm/SchM_Adc.h                     # Access permissions and resource protection

# Board configuration source code (gen_xxxx see notes below):
Config/McalCdd/gen_xxxx/Adc/inc/Adc_Cfg.h
Config/McalCdd/gen_xxxx/Adc/inc/Adc_PBcfg.h
Config/McalCdd/gen_xxxx/Adc/src/Adc_PBcfg.c
```

<DocScope products="RDK S100">
The `gen_xxxx` above is `gen_s100_sip_B_mcu1` (MCU1 side) or `gen_s100_sip_B` (MCU0 side).
</DocScope>
<DocScope products="RDK S600">
The `gen_xxxx` above is `gen_s600_md_mcu1` (MCU1 side) or `gen_s600_md` (MCU0 side).
</DocScope>

Sample code (S100 and S600 share the same source; platform behavior is selected at build time by the target platform macros `S100_SIP_B_ADAPTATION` / `MATRIX6P_*_ADAPTATION`):

```bash
samples/Adc/src/Adc_Cmd.c                    # Single-shot sampling, implemented based on Adc_Private
samples/Adc/src/Adc_SoftTrigerContinuous.c  # Continuous sampling, implemented based on the standard driver
```

## Application Sample

Both platforms share one set of sample sources. Command syntax and output format are identical; the number of instances, channels and conversion groups comes from the board configuration (`Adc_Cfg.h` / `Adc_PBcfg.c`), so no platform switch is needed on the command line.

- Single-shot sampling `Adc_Test`: based on the private ADC driver (`Adc_Private`). Each call reads one channel, initializing the driver before the read and de-initializing it afterwards.
- Continuous sampling `Adc_TestNormal`: based on the standard ADC driver (`Adc.c`). After start, every conversion group converts repeatedly; results are fetched by polling `Adc_ReadGroup()`.

### Single-Shot Sampling Adc_Test

#### Command Syntax

```bash
Adc_Test                        # scan every channel of every instance
Adc_Test <instance> <channel>   # read one channel of one instance
```

| Parameter | Range | Description |
|---|---|---|
| `instance` | `0` ～ `number of instances - 1` | ADC hardware instance. S100 has one instance and only accepts `0`; S600 has two and accepts `0` or `1` |
| `channel` | `0` ～ `number of channels - 1`, or `15` | ADC channel. S100 accepts `0` ～ `13`, S600 accepts `0` ～ `7`; `15` is the self-test channel on both platforms |

Both parameters must be given together or omitted together. If only one is given, or a value is out of range, the command prints its usage and returns an error without sampling.

The upper bounds come from configuration macros: instance count from `ADC_MAX_COUNT` (`McalCdd/Common/Register/inc/Adc_Register.h`), channel count from `ADC_CFGSET_GROUP_0_CHANNELS` (`Config/McalCdd/gen_xxxx/Adc/inc/Adc_Cfg.h`).

#### Output Format

One line per sampled channel:

```text
ADC[<instance>] channel[<channel>]: raw=<raw> mv=<mv>
```

`raw` is the 12-bit conversion value; `mv = raw * 1800 / 4095`, in mV.

On S100, Channel 0 ～ 2 are wired to the board-ID resistor ladders on the expansion board. After each of these three sampling lines one extra line with a 4-bit code is printed:

| Channel | Meaning | Example |
|---|---|---|
| Channel 0 | Board ID, most significant part | `BoardIdMsb code=6` |
| Channel 1 | Board ID, least significant part | `BoardIdLsb code=10` |
| Channel 2 | DDR type | `DdrType code=8` |

If the sampled value falls into a gap of the code table, `code=255` is printed. S600 has no such circuitry and prints no code lines.

#### Usage Example

<DocScope products="RDK S100">

Scan all channels (1 instance × 14 channels):

```bash
D-Robotics:/$ Adc_Test
[0521.273588 0]--------------Adc_PrivateApiTest start-----------
[0521.274154 0]ADC0x9
[0521.289699 0]ADC[0] channel[0]: raw=1115 mv=490
[0521.290302 0]BoardIdMsb code=6
[0521.290885 0]ADC[0] channel[1]: raw=2392 mv=1051
[0521.291658 0]BoardIdLsb code=10
[0521.292252 0]ADC[0] channel[2]: raw=1752 mv=770
[0521.293014 0]DdrType code=8
[0521.293576 0]ADC[0] channel[3]: raw=1717 mv=754
[0521.294531 0]ADC[0] channel[4]: raw=1102 mv=484
[0521.295486 0]ADC[0] channel[5]: raw=2086 mv=916
[0521.296440 0]ADC[0] channel[6]: raw=2138 mv=939
[0521.297395 0]ADC[0] channel[7]: raw=2031 mv=892
[0521.298350 0]ADC[0] channel[8]: raw=2138 mv=939
[0521.299305 0]ADC[0] channel[9]: raw=2148 mv=944
[0521.300260 0]ADC[0] channel[10]: raw=2121 mv=932
[0521.301225 0]ADC[0] channel[11]: raw=2159 mv=949
[0521.302191 0]ADC[0] channel[12]: raw=2038 mv=895
[0521.303157 0]ADC[0] channel[13]: raw=2139 mv=940
[0521.304112 0]PASS.
[0521.304351 0]--------------Adc_PrivateApiTest end!-----------
```

Read the self-test channel:

```bash
D-Robotics:/$ Adc_Test 0 15
[0521.273588 0]--------------Adc_PrivateApiTest start-----------
[0521.274154 0]ADC[0] channel[15]: raw=0 mv=0
[0521.274351 0]PASS.
[0521.274500 0]--------------Adc_PrivateApiTest end!-----------
```

</DocScope>
<DocScope products="RDK S600">

Scan all channels (2 instances × 8 channels):

```bash
D-Robotics:/$ Adc_Test
[085232.675058 0]--------------Adc_PrivateApiTest start-----------
[085232.675300 0]ADC[0] channel[0]: raw=2478 mv=1089
[085232.675500 0]ADC[0] channel[1]: raw=590 mv=259
[085232.675700 0]ADC[0] channel[2]: raw=1046 mv=459
[085232.675900 0]ADC[0] channel[3]: raw=776 mv=341
[085232.676100 0]ADC[0] channel[4]: raw=796 mv=349
[085232.676300 0]ADC[0] channel[5]: raw=818 mv=359
[085232.676500 0]ADC[0] channel[6]: raw=796 mv=349
[085232.676700 0]ADC[0] channel[7]: raw=801 mv=352
[085232.676900 0]ADC[1] channel[0]: raw=1789 mv=786
[085232.677100 0]ADC[1] channel[1]: raw=1779 mv=781
[085232.677300 0]ADC[1] channel[2]: raw=1768 mv=777
[085232.677500 0]ADC[1] channel[3]: raw=1758 mv=772
[085232.677700 0]ADC[1] channel[4]: raw=1751 mv=769
[085232.677900 0]ADC[1] channel[5]: raw=1745 mv=767
[085232.678100 0]ADC[1] channel[6]: raw=1740 mv=764
[085232.678300 0]ADC[1] channel[7]: raw=1735 mv=762
[085232.678500 0]PASS.
[085232.678700 0]--------------Adc_PrivateApiTest end!-----------
```

Read a single channel:

```bash
D-Robotics:/$ Adc_Test 1 7
[085232.675058 0]--------------Adc_PrivateApiTest start-----------
[085232.675258 0]ADC[1] channel[7]: raw=1735 mv=762
[085232.675458 0]PASS.
[085232.675608 0]--------------Adc_PrivateApiTest end!-----------
```

</DocScope>

Output for invalid parameters (identical on both platforms; S600 with a non-existent instance 2 shown):

```bash
D-Robotics:/$ Adc_Test 2 0
[085232.675058 0]--------------Adc_PrivateApiTest start-----------
[085232.675158 0]ERROR: invalid instance 2 or channel 0 (instance < 2, channel < 8 or == 15)
[085232.675258 0]FAIL.
[085232.675358 0]--------------Adc_PrivateApiTest end!-----------

D-Robotics:/$ Adc_Test 1
[085232.675058 0]--------------Adc_PrivateApiTest start-----------
[085232.675158 0]Usage: Adc_Test <instance> <channel>
[085232.675258 0]       instance: 0 ~ 1
[085232.675358 0]       channel : 0 ~ 7, or 15 for self-test channel
[085232.675458 0]       Adc_Test                  scan all channels of all instances
[085232.675558 0]--------------Adc_PrivateApiTest end!-----------
```

### Continuous Sampling Adc_TestNormal

#### Command Syntax

```bash
Adc_TestNormal             # start, read once, stop (full sequence)
Adc_TestNormal start       # start continuous conversion of all groups
Adc_TestNormal read        # read the current results of all groups (requires start)
Adc_TestNormal stop        # stop conversion and de-initialize (requires start)
```

`read` may be issued repeatedly after `start`; each call waits for the current conversion round to finish and fetches all channels. Running `read` or `stop` before `start`, running `start` twice, or passing an unknown argument prints the usage and returns an error.

Conversion groups and their channel sets are fixed by the board configuration; the command takes no channel argument:

| Platform | Groups | Channels per group | Configuration file |
|---|---|---|---|
| S100 | 1 (`AdcGroup_0`, ADC0) | Channel 0 ～ 13 | `Config/McalCdd/gen_s100_sip_B_mcu1/Adc/src/Adc_PBcfg.c` |
| S600 | 2 (`AdcGroup_0` on ADC0, `AdcGroup_1` on ADC1) | Channel 0 ～ 7 | `Config/McalCdd/gen_s600_md_mcu1/Adc/src/Adc_PBcfg.c` |

#### Key Configuration

The `Mode` field of each group in `Adc_GroupsCfg[]` selects how the group repeats: S100 uses `ADC_CONV_MODE_CONTINUOUS`; S600 uses `ADC_CONV_MODE_ONESHOT`, and in non-interrupt mode the driver restarts a round on every read, which behaves the same. Keep `AdcWithoutInterrupt` at `STD_ON`.

:::note
`read` fetches data only by polling `Adc_ReadGroup()` and does not depend on interrupts. The ADC normal-conversion-end interrupt is not routed in the current S100 or S600 MCU1 firmware (`ADC_UNIT_x_NORMAL_ISR_USED` is undefined and the vector table has no entry), so there is no notification-based read path.
:::

<DocScope products="RDK S100">
Key fields of `Adc_GroupsCfg[0]` in `Config/McalCdd/gen_s100_sip_B_mcu1/Adc/src/Adc_PBcfg.c`:

```c
static const Adc_GroupCfg Adc_GroupsCfg[] =
{
    {
        0U, /* GroupId */
        (uint8)0, /* UnitId */
        ADC_ACCESS_MODE_SINGLE, /* AccessMode */
        ADC_CONV_MODE_CONTINUOUS, /* Mode */
        ADC_NORMAL_CONV, /* Type */
        ADC_TRIGG_SRC_SW, /* TriggerSource */
        Adc_TestNormal_Notification_0, /* Notification, provided by the sample, never invoked */
        // ...
        (uint8)(STD_ON), /* AdcWithoutInterrupt */
        { { 0x3FFFU } }, /* AssignedChannelMask */
    }
};
```
</DocScope>
<DocScope products="RDK S600">
Both groups in `Config/McalCdd/gen_s600_md_mcu1/Adc/src/Adc_PBcfg.c` are single-shot; the driver restarts them on every read:

```c
static const Adc_GroupCfg Adc_GroupsCfg[] =
{
    {
        0U, /* GroupId */
        (uint8)0, /* UnitId */
        ADC_ACCESS_MODE_SINGLE, /* AccessMode */
        ADC_CONV_MODE_ONESHOT, /* Mode */
        ADC_NORMAL_CONV, /* Type */
        ADC_TRIGG_SRC_SW, /* TriggerSource */
        // ...
        (uint8)(STD_ON), /* AdcWithoutInterrupt */
        { { 0xFFU } }, /* AssignedChannelMask */
    },
    {
        1U, /* GroupId */
        (uint8)1, /* UnitId */
        // ...
    }
};
```
</DocScope>

#### Usage Example

Step 1: start continuous acquisition

<DocScope products="RDK S100">

```bash
D-Robotics:/$ Adc_TestNormal start
[0549.078616 0]Adc test running...
```
</DocScope>
<DocScope products="RDK S600">

```bash
D-Robotics:/$ Adc_TestNormal start
[085362.080136 0]AdcBank8Value:0x4088858e, AdcBank9Value:0x81880404
[085362.080198 0]Adc0EnableFlag:0x1, Adc1EnableFlag:0x1
[085362.080816 0]Adc0 CTRL_TOP_CTRL1:0x8
[085362.097187 0]AdcBank8Value:0x4088858e, AdcBank9Value:0x81880404
[085362.097249 0]Adc0EnableFlag:0x1, Adc1EnableFlag:0x1
[085362.097867 0]Adc1 CTRL_TOP_CTRL1:0x8
[085362.120057 0]Adc test running...
```

Starting prints the eFuse calibration data of both ADCs (`AdcBank8Value`/`AdcBank9Value` are the source data; `Adc0/Adc1 CTRL_TOP_CTRL1` are the values written to the registers).
</DocScope>

Step 2: read the results

`read` prints one line per channel in the same format as `Adc_Test`, wrapped in `#` and `=` separator lines. Running `Adc_TestNormal` without arguments goes through the same read once.

<DocScope products="RDK S100">

```bash
D-Robotics:/$ Adc_TestNormal read
[0913.626802 0]##############################
[0913.627303 0]ADC[0] channel[0]: raw=1089 mv=478
[0913.627835 0]ADC[0] channel[1]: raw=2332 mv=1025
[0913.628377 0]ADC[0] channel[2]: raw=1720 mv=756
[0913.628937 0]ADC[0] channel[3]: raw=1689 mv=742
[0913.629440 0]ADC[0] channel[4]: raw=1087 mv=477
[0913.629994 0]ADC[0] channel[5]: raw=1114 mv=489
[0913.630540 0]ADC[0] channel[6]: raw=1138 mv=500
[0913.631086 0]ADC[0] channel[7]: raw=1161 mv=510
[0913.631632 0]ADC[0] channel[8]: raw=1178 mv=517
[0913.632178 0]ADC[0] channel[9]: raw=1195 mv=525
[0913.632724 0]ADC[0] channel[10]: raw=1213 mv=533
[0913.633270 0]ADC[0] channel[11]: raw=1229 mv=540
[0913.633816 0]ADC[0] channel[12]: raw=1240 mv=545
[0913.634362 0]ADC[0] channel[13]: raw=1253 mv=550
[0913.634802 0]==============================
```
</DocScope>
<DocScope products="RDK S600">

```bash
D-Robotics:/$ Adc_TestNormal read
[085382.593168 0]##############################
[085382.593240 0]ADC[0] channel[0]: raw=1264 mv=555
[085382.593440 0]ADC[0] channel[1]: raw=788 mv=346
[085382.593640 0]ADC[0] channel[2]: raw=817 mv=359
[085382.593840 0]ADC[0] channel[3]: raw=776 mv=341
[085382.594040 0]ADC[0] channel[4]: raw=796 mv=349
[085382.594240 0]ADC[0] channel[5]: raw=818 mv=359
[085382.594440 0]ADC[0] channel[6]: raw=796 mv=349
[085382.594640 0]ADC[0] channel[7]: raw=801 mv=352
[085382.594840 0]ADC[1] channel[0]: raw=1789 mv=786
[085382.595040 0]ADC[1] channel[1]: raw=1779 mv=781
[085382.595240 0]ADC[1] channel[2]: raw=1768 mv=777
[085382.595440 0]ADC[1] channel[3]: raw=1758 mv=772
[085382.595640 0]ADC[1] channel[4]: raw=1751 mv=769
[085382.595840 0]ADC[1] channel[5]: raw=1745 mv=767
[085382.596040 0]ADC[1] channel[6]: raw=1740 mv=764
[085382.596240 0]ADC[1] channel[7]: raw=1735 mv=762
[085382.596440 0]==============================
```
</DocScope>

Step 3: stop continuous acquisition

```bash
D-Robotics:/$ Adc_TestNormal stop
[085396.352902 0]Adc test exit.
```

`read` after `stop`:

```bash
D-Robotics:/$ Adc_TestNormal read
[085396.352902 0]Error: Adc is not running!
[085396.353002 0]Usage: Adc_TestNormal                 start, read once, stop
[085396.353102 0]       Adc_TestNormal start           start continuous conversion
[085396.353202 0]       Adc_TestNormal read            read all groups (polling)
[085396.353302 0]       Adc_TestNormal stop            stop and de-init
```

## Application Programming Interface

### Adc_Init

**Function Prototype**

`void Adc_Init(const Adc_ConfigType * ConfigPtr)`

**Description**

Initializes the ADC hardware unit and driver, and configures conversion groups, channels, and result buffers. It must be executed before calling other interfaces.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `ConfigPtr` | `const Adc_ConfigType *` | Yes | `NULL_PTR` | Configuration set pointer. When precompiled configuration is used (`ADC_PRECOMPILE_SUPPORT = STD_ON`), `NULL_PTR` must be passed; passing a non-null pointer returns a parameter error |

**Return Value**

None

---

### Adc_DeInit

**Function Prototype**

`void Adc_DeInit(void)`

**Description**

Restores the ADC hardware unit to the power-on reset state.

**Parameters**

None

**Return Value**

None

---

### Adc_SetupResultBuffer

**Function Prototype**

`Std_ReturnType Adc_SetupResultBuffer(Adc_GroupType Group, Adc_ValueGroupType * const DataBufferPtr)`

**Description**

Binds the result buffer address for the specified conversion group; conversion results are written to this buffer.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number; for available groups, see [ADC Instances and Channels](#adc-instances-and-channels) |
| `DataBufferPtr` | `Adc_ValueGroupType * const` | Yes | — | Result buffer address |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Buffer pointer set successfully |
| `E_NOT_OK` | Setting failed or a development error occurred |

---

### Adc_StartGroupConversion

**Function Prototype**

`void Adc_StartGroupConversion(Adc_GroupType Group)`

**Description**

Starts conversion of all channels in the specified conversion group. If a conversion group of the same type is already running on the same ADC module, the start fails and `ADC_E_BUSY` is reported.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number; for available groups, see [ADC Instances and Channels](#adc-instances-and-channels) |

**Return Value**

None

---

### Adc_StopGroupConversion

**Function Prototype**

`void Adc_StopGroupConversion(Adc_GroupType Group)`

**Description**

Stops conversion of all channels in the specified conversion group.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number; for available groups, see [ADC Instances and Channels](#adc-instances-and-channels) |

**Return Value**

None

---

### Adc_ReadGroup

**Function Prototype**

`Std_ReturnType Adc_ReadGroup(Adc_GroupType Group, Adc_ValueGroupType * DataBufferPtr)`

**Description**

Reads the most recently completed conversion results of the specified conversion group and writes them to the result buffer in ascending channel number order.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number; for available groups, see [ADC Instances and Channels](#adc-instances-and-channels) |
| `DataBufferPtr` | `Adc_ValueGroupType *` | Yes | — | Result buffer address |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Results are available and have been written to the buffer |
| `E_NOT_OK` | No results available or a development error occurred |

---

<DocScope products="RDK S100">

### Adc_EnableHardwareTrigger

**Function Prototype**

`void Adc_EnableHardwareTrigger(Adc_GroupType Group)`

**Description**

Enables hardware triggering for the specified conversion group.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number |

**Return Value**

None

---

### Adc_DisableHardwareTrigger

**Function Prototype**

`void Adc_DisableHardwareTrigger(Adc_GroupType Group)`

**Description**

Disables hardware triggering for the specified conversion group.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number |

**Return Value**

None

---

</DocScope>

### Adc_EnableGroupNotification

**Function Prototype**

`void Adc_EnableGroupNotification(Adc_GroupType Group)`

**Description**

Enables the conversion completion notification mechanism for the specified conversion group.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number; for available groups, see [ADC Instances and Channels](#adc-instances-and-channels) |

**Return Value**

None

---

### Adc_DisableGroupNotification

**Function Prototype**

`void Adc_DisableGroupNotification(Adc_GroupType Group)`

**Description**

Disables the conversion completion notification mechanism for the specified conversion group.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number; for available groups, see [ADC Instances and Channels](#adc-instances-and-channels) |

**Return Value**

None

---

### Adc_GetGroupStatus

**Function Prototype**

`Adc_StatusType Adc_GetGroupStatus(Adc_GroupType Group)`

**Description**

Returns the current conversion status of the specified conversion group.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number; for available groups, see [ADC Instances and Channels](#adc-instances-and-channels) |

**Return Value**

| Return Value | Description |
|---|---|
| `ADC_IDLE` | Conversion group idle |
| `ADC_BUSY` | Conversion in progress |
| `ADC_COMPLETED` | Conversion completed |
| `ADC_STREAM_COMPLETED` | Stream mode conversion completed |

---

### Adc_GetStreamLastPointer

**Function Prototype**

`Adc_StreamNumSampleType Adc_GetStreamLastPointer(Adc_GroupType Group, Adc_ValueGroupType ** PtrToSamplePtr)`

**Description**

Returns the number of valid samples per channel in the result buffer, and provides through an output parameter a pointer to the latest round of conversion results in the buffer.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | Yes | `AdcGroup_0` | Conversion group number; for available groups, see [ADC Instances and Channels](#adc-instances-and-channels) |
| `PtrToSamplePtr` | `Adc_ValueGroupType **` | Yes | — | Output parameter; returns the result buffer pointer |

**Return Value**

Number of valid samples per channel; returns 0 on error.

---

### Adc_GetVersionInfo

**Function Prototype**

`void Adc_GetVersionInfo(Std_VersionInfoType * versioninfo)`

**Description**

Gets the version information of the ADC module.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `versioninfo` | `Std_VersionInfoType *` | Yes | — | Output parameter; returns module version information |

**Return Value**

None

---

### Adc_SetPowerState

**Function Prototype**

`Std_ReturnType Adc_SetPowerState(Adc_PowerStateRequestResultType * Result)`

**Description**

Sets the ADC module to the prepared power state.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Result` | `Adc_PowerStateRequestResultType *` | Yes | — | Output parameter; returns the power state switch result |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Power state switched |
| `E_NOT_OK` | Request rejected |

---

### Adc_GetCurrentPowerState

**Function Prototype**

`Std_ReturnType Adc_GetCurrentPowerState(Adc_PowerStateType * CurrentPowerState, Adc_PowerStateRequestResultType * Result)`

**Description**

Gets the current power state of the ADC hardware unit.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `CurrentPowerState` | `Adc_PowerStateType *` | Yes | — | Output parameter; returns the current power state |
| `Result` | `Adc_PowerStateRequestResultType *` | Yes | — | Output parameter; returns the query result |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Read succeeded |
| `E_NOT_OK` | Service rejected |

---

### Adc_GetTargetPowerState

**Function Prototype**

`Std_ReturnType Adc_GetTargetPowerState(Adc_PowerStateType * TargetPowerState, Adc_PowerStateRequestResultType * Result)`

**Description**

Gets the target power state of the ADC hardware unit.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `TargetPowerState` | `Adc_PowerStateType *` | Yes | — | Output parameter; returns the target power state |
| `Result` | `Adc_PowerStateRequestResultType *` | Yes | — | Output parameter; returns the query result |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Read succeeded |
| `E_NOT_OK` | Service rejected |

---

### Adc_PreparePowerState

**Function Prototype**

`Std_ReturnType Adc_PreparePowerState(Adc_PowerStateType PowerState, Adc_PowerStateRequestResultType * Result)`

**Description**

Prepares the ADC module to enter the specified power state.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `PowerState` | `Adc_PowerStateType` | Yes | — | Target power state |
| `Result` | `Adc_PowerStateRequestResultType *` | Yes | — | Output parameter; returns the preparation result |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Preparation succeeded |
| `E_NOT_OK` | Service rejected |

---

### Adc_EnableWdgNotification

**Function Prototype**

`void Adc_EnableWdgNotification(Adc_ChannelType ChannelId, uint8 Instance)`

**Description**

Enables notifications for channels with watchdog functionality configured.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `ChannelId` | `Adc_ChannelType` | Yes | — | ADC channel number |
| `Instance` | `uint8` | Yes | `0` | ADC instance number; for values, see [ADC Instances and Channels](#adc-instances-and-channels) |

**Return Value**

None

---

### Adc_DisableWdgNotification

**Function Prototype**

`void Adc_DisableWdgNotification(Adc_ChannelType ChannelId, uint8 Instance)`

**Description**

Disables notifications for channels with watchdog functionality configured.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `ChannelId` | `Adc_ChannelType` | Yes | — | ADC channel number |
| `Instance` | `uint8` | Yes | `0` | ADC instance number; for values, see [ADC Instances and Channels](#adc-instances-and-channels) |

**Return Value**

None

---

### ADC Instances and Channels

<DocScope products="RDK S100">
| Item | Value |
|---|---|
| Number of ADC instances | 1 (`Instance` is 0) |
| Available channels | Channel 0-13 |
| Self-test channel | Channel 15 |
| Conversion groups | 1 (`AdcGroup_0`) |
</DocScope>
<DocScope products="RDK S600">
| Item | Value |
|---|---|
| Number of ADC instances | 2 (`Instance` is 0, 1) |
| Available channels | Channel 0-7 per instance |
| Self-test channel | Channel 15 |
| Conversion groups | 2 (`AdcGroup_0`, `AdcGroup_1`) |
</DocScope>


## Debugging

- **Sampling verification**: Run `Adc_Test` to scan all channels (or `Adc_Test [instance] [ch_num]` to sample a specified channel), and verify that the output raw values and millivolt (mv) values meet expectations.
- **Continuous sampling verification**: Run `Adc_TestNormal start` to start continuous sampling, use `Adc_TestNormal read` to read results, and use `Adc_TestNormal stop` to stop.
- **Configuration check**: Verify that the `AdcWithoutInterrupt` field in `Adc_GroupsCfg` is configured as required.

## FAQ

### Start group conversion returns failure

**Cause**: When a group is already converting on the same ADC module and the group to be started has the same conversion type as the current group, the interface returns `E_NOT_OK` and reports `ADC_E_BUSY`.

**Solution**:
- Wait for the current group conversion to end before starting.

<DocScope products="RDK S100">
- Or change the group to be started to the other conversion type. S100 supports normal conversion and injected conversion, which can run concurrently.
</DocScope>
<DocScope products="RDK S600">
- S600 enables only normal conversion (`ADC_SOFTWARE_INJECTED_CONVERSIONS_USED = STD_OFF`), so this cannot be avoided by changing the conversion type; wait for the current group to end.
</DocScope>

### Large sampling value deviation

**Cause**: At power-on, the ADC reads deviation values from eFuse for calibration. If calibration data has not been programmed into the chip, or the operating temperature differs greatly from the calibration point, the sampled values will deviate.

**Solution**: Call `Adc_Private_Calibrate` or `Adc_Calibrate` to re-run calibration before sampling.

<DocScope products="RDK S100">

### `Adc_TestNormal read` repeatedly prints Wait for notification

Symptom: After executing `Adc_TestNormal read`, `Wait for notification` is printed repeatedly until timeout.

```text
D-Robotics:/$ Adc_TestNormal read
[0560.114004 0]Wait for notification
[0561.114489 0]Wait for notification
[0562.114988 0]Wait for notification
[0563.115488 0]Wait for notification
[0564.115988 0]Wait for notification
```

**Cause**: When `read` is called without parameters, it uses interrupt notification mode by default (`AdcIrq = Adc_WithIrq`), waiting for a conversion completion notification. However, `AdcWithoutInterrupt` in `Adc_GroupsCfg` is configured as `STD_ON` (non-interrupt mode) by default, so the conversion completion callback is not called, and `read` keeps waiting until timeout.

**Solution**: To read using interrupt notification mode, change `AdcWithoutInterrupt` to `STD_OFF`, confirm that the ADC `SAMPLE_DONE` interrupt is enabled and registered, recompile and flash, and then execute `Adc_TestNormal read` or `Adc_TestNormal read irq`.

If it is inconvenient to recompile the firmware, read in non-interrupt mode instead: `Adc_TestNormal read noirq`.

</DocScope>

<!-- TODO(Sx): pending board verification; add measured issue material -->
