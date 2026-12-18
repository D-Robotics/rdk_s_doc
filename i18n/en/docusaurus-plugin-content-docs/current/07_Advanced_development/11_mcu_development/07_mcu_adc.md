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
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](01_basic_information.md).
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

Sample code:

```bash
samples/Adc/S100/src/Adc_Cmd.c                    # Single sampling, implemented based on Adc_Private
samples/Adc/S100/src/Adc_SoftTrigerContinuous.c  # Continuous sampling, implemented based on the standard driver
```
</DocScope>
<DocScope products="RDK S600">
The `gen_xxxx` above is `gen_s600_md_mcu1` (MCU1 side) or `gen_s600_md` (MCU0 side).

Sample code:

```bash
samples/Adc/S600/src/Adc_Cmd.c    # Single sampling, implemented based on Adc_Private
samples/Adc/S600/src/Adc_Test.c   # Continuous sampling, implemented based on the standard driver
```
</DocScope>

## Application Samples



<DocScope products="RDK S100">

### ADC Software-Triggered Single Conversion Application

The `Adc_Test` application performs a single ADC sampling test on the device. Through the Adc_Private implementation, it can read ADC values from a specific channel or multiple channels, and display the results as raw values and in millivolts (mv).


#### Usage Example


- Syntax

```bash
Adc_Test [instance] [ch_num]
```

`instance` and `ch_num` must be provided as a pair (to specify a sampling channel). When all are omitted, all channels are scanned. If only some parameters are provided, the command prints usage information and does not perform sampling.

- Example

When parameters are incomplete, usage information is printed (`Adc_Test 1` provides only 1 parameter):
```bash
D-Robotics:/$ Adc_Test 1
[0514.648277 0]--------------Adc_PrivateApiTest start-----------!
[0514.648841 0]Usage: Adc_Test [instance] [ch_num]
[0514.649405 0]       Adc_Test (scan all channels)
```


Scan all channels (without parameters):

```bash
D-Robotics:/$ Adc_Test
[0521.273588 0]--------------Adc_PrivateApiTest start-----------!
[0521.274154 0]ADC0x9
[0521.289699 0]AdcCurrentValue Instance[0] Channel[0]: 1115 -> 490 mv
[0521.290302 0]BoradIdMsb code: 6!
[0521.290691 0]
[0521.290885 0]AdcCurrentValue Instance[0] Channel[1]: 2392 -> 1051 mv
[0521.291658 0]BoradIdLsb code: 10!
[0521.292058 0]
[0521.292252 0]AdcCurrentValue Instance[0] Channel[2]: 1752 -> 770 mv
[0521.293014 0]DDR TYPE code: 8!
[0521.293382 0]
[0521.293576 0]AdcCurrentValue Instance[0] Channel[3]: 1717 -> 754 mv
[0521.294338 0]
[0521.294531 0]AdcCurrentValue Instance[0] Channel[4]: 1102 -> 484 mv
[0521.295293 0]
[0521.295486 0]AdcCurrentValue Instance[0] Channel[5]: 2086 -> 916 mv
[0521.296247 0]
[0521.296440 0]AdcCurrentValue Instance[0] Channel[6]: 2138 -> 939 mv
[0521.297202 0]
[0521.297395 0]AdcCurrentValue Instance[0] Channel[7]: 2031 -> 892 mv
[0521.298157 0]
[0521.298350 0]AdcCurrentValue Instance[0] Channel[8]: 2138 -> 939 mv
[0521.299112 0]
[0521.299305 0]AdcCurrentValue Instance[0] Channel[9]: 2148 -> 944 mv
[0521.300067 0]
[0521.300260 0]AdcCurrentValue Instance[0] Channel[10]: 2121 -> 932 mv
[0521.301032 0]
[0521.301225 0]AdcCurrentValue Instance[0] Channel[11]: 2159 -> 949 mv
[0521.301998 0]
[0521.302191 0]AdcCurrentValue Instance[0] Channel[12]: 2038 -> 895 mv
[0521.302964 0]
[0521.303157 0]AdcCurrentValue Instance[0] Channel[13]: 2139 -> 940 mv
[0521.303929 0]
[0521.304112 0]PASS.
[0521.304351 0]--------------Adc_PrivateApiTest end!-----------

```

The sampled values of Channel 0-2 are used to identify expansion board information, and the code values of `BoradIdMsb`, `BoradIdLsb`, and `DDR TYPE` are printed respectively.

</DocScope>
<DocScope products="RDK S600">

### ADC Private API Test

The private API is a oneshot API, used to test the ADC driver.

#### Usage Example


- Syntax

```bash
Adc_Test [instance] [ch_num]
```

**instance:** ADC instance number (required)
**ch_num:** ADC channel number (required)


- Example

```bash
# Test ADC0 channel 0
D-Robotics:/$ Adc_Test 0 0
[085232.675058 0]Adc[0] channel[0] adcvalue:2478 voltage:1088mv

# Test ADC0 channel 1
D-Robotics:/$ Adc_Test 0 1
[085268.763903 0]Adc[0] channel[1] adcvalue:590 voltage:259mv

# Test ADC0 channel 2
D-Robotics:/$ Adc_Test 0 2
[085276.004467 0]Adc[0] channel[2] adcvalue:1046 voltage:459mv
```


</DocScope>

### ADC Software-Triggered Continuous Conversion Application

The ADC software-triggered continuous sampling application is implemented based on the standard ADC driver. Its characteristic is automatic repeated conversion: after one conversion completes, the next conversion starts immediately without an additional trigger. This mode is suitable for scenarios that require continuous signal monitoring; because it runs continuously, power consumption is relatively high.


#### Key Configuration

For continuous sampling, configure the conversion mode to `ADC_CONV_MODE_CONTINUOUS` and notify the upper layer through the notification function whenever each round of conversion completes.

<DocScope products="RDK S100">
Edit `Config/McalCdd/gen_s100_sip_B_mcu1/Adc/src/Adc_PBcfg.c`:

```c
static const Adc_GroupCfg Adc_GroupsCfg[] =
{
    /**< @brief Group0 -- Logical Unit Id 0 -- Hardware Unit ADC0 */
    {
        /**< @brief Index of group */
        0U, /* GroupId */
        /**< @brief ADC Logical Unit Id that the group belongs to */
        (uint8)0, /* UnitId */
        /**< @brief Access mode */
        ADC_ACCESS_MODE_SINGLE, /* AccessMode */
        /**< @brief Conversion mode */
        ADC_CONV_MODE_CONTINUOUS, /* Mode */  // Use continuous conversion mode
        /**< @brief Conversion type */
        ADC_NORMAL_CONV, /* Type */ // Normal or injected conversion can be selected
#if (ADC_PRIORITY_IMPLEMENTATION != ADC_PRIORITY_NONE)
        /**< @brief Priority configured */
        (Adc_GroupPriorityType)ADC_GROUP_PRIORITY(0), /* Priority */
#endif /* (ADC_PRIORITY_IMPLEMENTATION != ADC_PRIORITY_NONE) */
        /**< @brief Trigger source configured */
        ADC_TRIGG_SRC_SW, /* TriggerSource */  // Software trigger
#if (STD_ON == ADC_HW_TRIGGER_API)
        /**< @brief Hardware trigger source for the group */
        0U, /* HwTriggerSource */
#endif /* (STD_ON == ADC_HW_TRIGGER_API) */
#if (STD_ON == ADC_GRP_NOTIF_CAPABILITY)
        /**< @brief Notification function */
        Adc_TestNormal_Notification_0, /* Notification */ // Conversion complete notification function
#endif /* (STD_ON == ADC_GRP_NOTIF_CAPABILITY) */
    ............
        /**< @brief Enables or Disables the ADC and DMA interrupts */
        (uint8)(STD_ON), /* AdcWithoutInterrupt */  // STD_ON: non-interrupt mode; STD_OFF: interrupt mode
#if (ADC_ENABLE_LIMIT_CHECK == STD_ON)
        /**< @brief Enables or disables the usage of limit checking for an ADC group. */
        (boolean)FALSE, /* AdcGroupLimitcheck */
#endif /* (STD_ON == ADC_ENABLE_LIMIT_CHECK) */
        { { 0x3FFFU } }, /* AssignedChannelMask */
#if (ADC_SET_ADC_CONV_TIME_ONCE == STD_OFF)
        &AdcLldGroupConfig_0 /* AdcLldGroupConfigPtr */
#endif /* (ADC_SET_ADC_CONV_TIME_ONCE == STD_OFF) */
    }
};
```
</DocScope>

<DocScope products="RDK S600">
Edit `Config/McalCdd/gen_s600_md_mcu1/Adc/src/Adc_PBcfg.c`:

```c
static const Adc_GroupCfg Adc_GroupsCfg[] =
{
    /**< @brief Group0 -- Logical Unit Id 0 -- Hardware Unit ADC0 */
    {
        /**< @brief Index of group */
        0U, /* GroupId */
        /**< @brief ADC Logical Unit Id that the group belongs to */
        (uint8)0, /* UnitId */
        /**< @brief Access mode */
        ADC_ACCESS_MODE_SINGLE, /* AccessMode */
        /**< @brief Conversion mode */
        ADC_CONV_MODE_CONTINUOUS, /* Mode */  // Use continuous conversion mode
        /**< @brief Conversion type */
        ADC_NORMAL_CONV, /* Type */ // S600 supports normal conversion only
#if (ADC_PRIORITY_IMPLEMENTATION != ADC_PRIORITY_NONE)
        /**< @brief Priority configured */
        (Adc_GroupPriorityType)ADC_GROUP_PRIORITY(0), /* Priority */
#endif /* (ADC_PRIORITY_IMPLEMENTATION != ADC_PRIORITY_NONE) */
        /**< @brief Trigger source configured */
        ADC_TRIGG_SRC_SW, /* TriggerSource */  // Software trigger
    ............
        /**< @brief Enables or Disables the ADC and DMA interrupts */
        (uint8)(STD_ON), /* AdcWithoutInterrupt */  // STD_ON: non-interrupt mode; STD_OFF: interrupt mode
#if (ADC_ENABLE_LIMIT_CHECK == STD_ON)
        /**< @brief Enables or disables the usage of limit checking for an ADC group. */
        (boolean)FALSE, /* AdcGroupLimitcheck */
#endif /* (STD_ON == ADC_ENABLE_LIMIT_CHECK) */
        { { 0xFFU } }, /* AssignedChannelMask */
#if (ADC_SET_ADC_CONV_TIME_ONCE == STD_OFF)
        &AdcLldGroupConfig_0 /* AdcLldGroupConfigPtr */
#endif /* (ADC_SET_ADC_CONV_TIME_ONCE == STD_OFF) */
    }
};
```
</DocScope>

#### Usage Example

- Syntax

<DocScope products="RDK S100">
```bash
Adc_TestNormal start          # Start continuous sampling
Adc_TestNormal read [irq|noirq]   # Read sampling results; irq/noirq selects whether to read via interrupts
Adc_TestNormal stop           # Stop continuous sampling
```
</DocScope>
<DocScope products="RDK S600">
```bash
Adc_TestNormal           # No arguments: run the full sequence start → read → stop
Adc_TestNormal start     # Start continuous sampling
Adc_TestNormal read      # Read sampling results (requires start first)
Adc_TestNormal stop      # Stop continuous sampling
```
</DocScope>

:::tip
Note that the `AdcWithoutInterrupt` field in `Adc_GroupsCfg` must be configured as `STD_ON`.
:::

step1: Start ADC continuous sampling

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

At startup, the eFuse calibration information of both ADCs is printed (`AdcBank8Value`/`AdcBank9Value` are the calibration source data, and `Adc0/Adc1 CTRL_TOP_CTRL1` is the calibration value written to the register).
</DocScope>

step2: Read sampling results

<DocScope products="RDK S100">
The S100 read command takes optional parameters `irq`/`noirq` to select whether to read in interrupt mode:

```bash
D-Robotics:/$ Adc_TestNormal read noirq
[0913.626655 0]not use irq
[0913.626802 0]##############################
[0913.627303 0] ResultBuffer0[0]: 1089 : 478 mv
[0913.627835 0] ResultBuffer0[1]: 2332 : 1025 mv
[0913.628377 0] ResultBuffer0[2]: 1720 : 756 mv
[0913.628909 0] ResultBuffer0[3]: 1689 : 742 mv
[0913.629440 0] ResultBuffer0[4]: 1087 : 477 mv
[0913.629972 0] ResultBuffer0[5]: 1114 : 489 mv
[0913.630504 0] ResultBuffer0[6]: 1138 : 500 mv
[0913.631035 0] ResultBuffer0[7]: 1161 : 510 mv
[0913.631567 0] ResultBuffer0[8]: 1178 : 517 mv
[0913.632099 0] ResultBuffer0[9]: 1195 : 525 mv
[0913.632630 0] ResultBuffer0[10]: 1213 : 533 mv
[0913.633173 0] ResultBuffer0[11]: 1229 : 540 mv
[0913.633715 0] ResultBuffer0[12]: 1240 : 545 mv
[0913.634258 0] ResultBuffer0[13]: 1253 : 550 mv
[0913.634800 0]==============================

```
</DocScope>
<DocScope products="RDK S600">
```bash
D-Robotics:/$ Adc_TestNormal read
[085382.593168 0]##############################
[085382.593191 0]ADC0 channel: 0, sample: 1264 -> 555 mv
[085382.593637 0]ADC0 channel: 1, sample: 788 -> 346 mv
[085382.594256 0]ADC0 channel: 2, sample: 817 -> 359 mv
[085382.594874 0]ADC0 channel: 3, sample: 776 -> 341 mv
[085382.595493 0]ADC0 channel: 4, sample: 796 -> 349 mv
[085382.596111 0]ADC0 channel: 5, sample: 818 -> 359 mv
[085382.596730 0]ADC0 channel: 6, sample: 796 -> 349 mv
[085382.597348 0]ADC0 channel: 7, sample: 801 -> 352 mv
[085382.597967 0]ADC1 channel: 0, sample: 1789 -> 786 mv
[085382.598596 0]ADC1 channel: 1, sample: 1779 -> 781 mv
[085382.599225 0]ADC1 channel: 2, sample: 1768 -> 777 mv
[085382.599854 0]ADC1 channel: 3, sample: 1758 -> 772 mv
[085382.600484 0]ADC1 channel: 4, sample: 1751 -> 769 mv
[085382.601113 0]ADC1 channel: 5, sample: 1745 -> 767 mv
[085382.601742 0]ADC1 channel: 6, sample: 1740 -> 764 mv
[085382.602372 0]ADC1 channel: 7, sample: 1735 -> 762 mv
[085382.603001 0]==============================

```
</DocScope>

step3: Stop ADC continuous sampling

<DocScope products="RDK S100">
```bash
D-Robotics:/$ Adc_TestNormal stop
[0604.487186 0]Adc test exit.
```
</DocScope>
<DocScope products="RDK S600">
```bash
D-Robotics:/$ Adc_TestNormal stop
[085396.352902 0]Adc test exit.
```
</DocScope>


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
