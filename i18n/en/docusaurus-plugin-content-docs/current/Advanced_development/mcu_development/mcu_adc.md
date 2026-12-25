---
sidebar_position: 7
---

# ADC User Guide

```mdx-code-block
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the use of the MCU-side ADC driver, including hardware capabilities, the differences between the standard and private drivers, software architecture, code paths, and usage examples.

- **Positioning**: Helps users develop ADC sampling on the MCU.
- **Target audience**: Advanced customization developers who need to develop ADC sampling features.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](./basic_information.md).
- **Relationship with other modules**: The ADC interface must be called after the power-on self-test (POST) completes.

## Hardware Support

| Feature | S100 ADC | S600 ADC |
|------------------------|-----------------------------------------------|-----------------------------------------------|
| **Number of ADC hardware units** | 1 | 2 (independent ADC modules) |
| **Channel configuration** | Channel 0~13 + Channel 15 (15 channels in total; **no Channel 14**) | Per ADC: Channel 0~7; **2 × 8 = 16 channels** in total |
| **Voltage measurement range** | 100 mV – 1700 mV | 100 mV – 1700 mV |
| **Trigger/Inject mode limitation** | In hardware trigger or Inject mode, **only 1 group can be configured** (globally) | Same as left (**group limit shared across ADCs**, still only 1 group) |
| **Temperature calibration condition** | Calibration is required when ambient temperature changes by **> ±20°C** | Same as left |
| **Interface usage prerequisite** | Must be called **after power-on self-test (POST) completes** | Same as left |
| **Software design note** | Designed for basic scenarios; **extensible but does not cover all product requirements** | Same as left |

## Software Driver

The ADC driver uses a layered design: the application layer can choose the standard ADC driver or the private ADC driver. The standard driver accesses registers through the low-level LLD or board-level configuration, while the private driver directly operates hardware registers.

```mermaid
flowchart LR
    App["Application layer"] --> Std["Standard ADC driver<br/>Adc.c"]
    App --> Priv["Private ADC driver<br/>Adc_Private.c"]
    Std --> LLD["Low-level driver<br/>Adc_Lld.c"]
    LLD --> Reg["Registers<br/>Adc_Register.h"]
    Priv --> Reg
    Std --> Cfg["Board-level config<br/>Adc_PBcfg / Adc_Cfg"]
```

The codebase actually contains two ADC drivers, with the following differences:

- Standard ADC Driver (Main ADC Driver)
    - Located under the `McalCdd/Adc` directory, containing the complete ADC module implementation, including files such as `Adc.h`, `Adc.c`, `Adc_Lld.h`, and `Adc_Lld.c`
    - Provides full ADC functionality

- Private ADC Driver (Private ADC Driver)
    - Located under the `McalCdd/Adc` directory, containing `Adc_Private.h` and `Adc_Private.c`
    - Provides simplified interfaces for internal use

### Usage Flow

- General usage flow of the standard ADC driver:
    ```c
    // 1. Initialize the ADC module
    Adc_Init(&Adc_Config);
    // 2. Set up the result buffer
    Adc_SetupResultBuffer(AdcGroup_0, dataBuffer);
    // 3. Start conversion
    Adc_StartGroupConversion(AdcGroup_0);
    // 4. Read results
    Adc_ReadGroup(AdcGroup_0, dataBuffer);
    // 5. Stop conversion
    Adc_StopGroupConversion(AdcGroup_0);
    // 6. Deinitialize
    Adc_DeInit();
    ```

- Private ADC driver usage flow:
    ```c
    // 1. Initialize ADC hardware
    Adc_Private_Init(0);
    // 2. Read a specific channel result
    Adc_Private_ReadChannelResult(0, channel, &result);
    // 3. Deinitialize
    Adc_Private_DeInit(0);
    ```

### Key Differences

| Feature | Standard ADC Driver | Private ADC Driver |
|--------------|----------------------------------------|-------------------------------------|
| Complexity | Complete ADC driver implementation with rich functionality | Simplified interface with limited functionality |
| Configuration method | Uses complete configuration structures (including `Adc_GroupsCfg`) | Directly operates hardware registers |
| API richness | Provides complete ADC functional APIs | Provides only basic initialization and read functions |
| Interrupt support | Complete interrupt and callback mechanism | Does not use interrupts |
| Conversion mode | Single conversion and multiple conversions | Single conversion only |
| Trigger mode | Hardware trigger and software trigger | Software trigger only |
| Threshold check | Software threshold check and hardware threshold check | Threshold check not supported |
| Inject conversion support | Supports inject conversion and normal conversion | Normal conversion only |
| Error handling | Complete error detection and reporting mechanism | Simple error handling |



## Code Paths

| **File Path** | **Description** |
|-----------------------------------------------|--------------------------------------------------------------------------|
| `McalCdd/Adc/inc/Adc.h` | Public API interface for upper-layer calls. |
| `McalCdd/Adc/inc/Adc_Lld.h` | Declares low-level hardware operation functions. |
| `McalCdd/Adc/inc/Adc_Private.h` | Defines private structures, macros, and function declarations. |
| `McalCdd/Adc/src/Adc.c` | Implements public APIs and calls low-level functions. |
| `McalCdd/Adc/src/Adc_Lld.c` | Implements low-level hardware operations and directly configures registers. |
| `McalCdd/Adc/src/Adc_Private.c` | Implements private functions to assist internal driver logic. |
| `McalCdd/Common/Register/inc/Adc_Register.h` | Defines ADC peripheral register addresses and bit fields. |
| `Platform/Schm/SchM_Adc.h` | Manages ADC access permissions and resource protection (such as interrupt safety). |
| `Config/McalCdd/gen_xxxx/Adc/inc/Adc_PBcfg.h` | Defines board-level peripheral configuration parameters (such as channels and sampling rate). |
| `Config/McalCdd/gen_xxxx/Adc/inc/Adc_Cfg.h` | Provides general configuration macros or default configuration parameters (such as maximum channel count and interrupt priority). |
| `Config/McalCdd/gen_xxx/Adc/src/Adc_PBcfg.c` | Implements board-level configuration data (such as channel mapping and hardware parameters). |
| `samples/Adc/src/Adc_Cmd.c` | Sample code for ADC software-triggered single sampling via `Adc_Private`; shared by S100 and S600, can be used directly in simple scenarios. |
| `samples/Adc/src/Adc_SoftTrigerContinuous.c` | Sample code for ADC software-triggered continuous sampling via standard functions; shared by S100 and S600, suitable for complex scenarios. Platform-specific behavior (notification vs. polling read, group counts) is selected at build time by the target adaptation macros (`S100_SIP_B_ADAPTATION` / `MATRIX6P_*_ADAPTATION`). |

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

### Application Programming Interface

#### void Adc_Init(const Adc_ConfigType* ConfigPtr)

```shell
Description:Initializes the ADC hardware units and driver.

Sync/Async:Synchronous
Parameters(in)
    None
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```



#### Std_ReturnType Adc_SetupResultBuffer(Adc_GroupType Group, const Adc_ValueGroupType* DataBufferPtr)

```shell
Description:Initializes the group specific ADC result buffer pointer as configured
             to point to the pDataBufferPtr address which is passed as parameter.

Sync/Async:Synchronous
Parameters(in)
    Group: Numeric ID of requested ADC channel group.
    DataBufferPtr: pointer to result data buffer.
Parameters(inout)
    None
Parameters(out)
    None
Return value:Std_ReturnType
    E_OK: result buffer pointer initialized correctly
    E_NOT_OK: operation failed or development error occurred
```

#### void Adc_DeInit(void)

```shell
Description:Returns all ADC HW Units to a state comparable to their power on reset state.

Sync/Async:Synchronous
Parameters(in)
    ConfigPtr: Pointer to configuration set in Variant PB
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```

#### void Adc_StartGroupConversion(Adc_GroupType Group)

```shell
Description:Starts the conversion of all channels of the requested ADC Channel group.

Sync/Async:Synchronous
Parameters(in)
    Group: Numeric ID of requested ADC Channel group.
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```

#### Std_ReturnType Adc_ReadGroup(Adc_GroupType Group, Adc_ValueGroupType* DataBufferPt)

```shell
Description:Reads the group conversion result of the last completed conversion round of the requested group
             and stores the channel values starting at the DataBufferPtr address.
             The group channel values are stored in ascending channel number order
             (in contrast to the storage layout of the result buffer if streaming access is configured).

Sync/Async:Synchronous
Parameters(in)
    Group: Numeric ID of requested ADC Channel group.
Parameters(inout)
    None
Parameters(out)
    DataBufferPtr: ADC results of all channels of the selected group are stored in the data buffer
                   addressed with the pointer.
Return value:Std_ReturnType
    E_OK: Aresults are available and written to the data buffer
    E_NOT_OK: no results are available or development error occurred
```

#### void Adc_EnableHardwareTrigger(Adc_GroupType Group)

```shell
Description:Enables the hardware trigger for the requested ADC Channel group.

Sync/Async:Asynchronous
Parameters(in)
    Group: Numeric ID of requested ADC Channel group.
Parameters(inout)
    None
Parameters(out)
    DataBufferPtr: ADC results of all channels of the selected group are stored
                   in the data buffer addressed with the pointer.
Return value:None
```

#### void Adc_DisableHardwareTrigger(Adc_GroupType Group)

```shell
Description:Disables the hardware trigger for the requested ADC Channel group.

Sync/Async:Asynchronous
Parameters(in)
    Group: Numeric ID of requested ADC Channel group.
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```

#### void Adc_EnableGroupNotification(Adc_GroupType Group)

```shell
Description:Enables the notification mechanism for the requested ADC Channel group.

Sync/Async:Asynchronous
Parameters(in)
    Group: Numeric ID of requested ADC Channel group.
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```

#### void Adc_DisableGroupNotification(Adc_GroupType Group)

```shell
Description:Disables the notification mechanism for the requested ADC Channel group.

Sync/Async:Asynchronous
Parameters(in)
    Group: Numeric ID of requested ADC Channel group.
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```

#### Adc_StatusType Adc_GetGroupStatus(Adc_GroupType Group)

```shell
Description:Returns the conversion status of the requested ADC Channel group.

Sync/Async:Asynchronous
Parameters(in)
    Group: Numeric ID of requested ADC Channel group.
Parameters(inout)
    None
Parameters(out)
    None
Return value:Adc_StatusType
	Conversion status for the requested group.
```

#### Adc_StreamNumSampleType Adc_GetStreamLastPointer(Adc_GroupType Group, Adc_ValueGroupType** PtrToSamplePtr)

```shell
Description:Returns the number of valid samples per channel, stored in the result buffer.
             Reads a pointer, pointing to a position in the group result buffer.
             With the pointer position, the results of all group channels of the last
             completed conversion round can be accessed.
             With the pointer and the return value, all valid group conversion results can
             be accessed.

Sync/Async:Synchronous
Parameters(in)
    Group: Numeric ID of requested ADC Channel group.
Parameters(inout)
    None
Parameters(out)
    PtrToSamplePtr: Pointer to result buffer pointer.
Return value:Adc_StreamNum SampleType
	Number of valid samples per channel.
```

#### void Adc_GetVersionInfo(Std_VersionInfoType* versioninfo)

```shell
Description:Returns the version information of this module.

Sync/Async:Synchronous
Parameters(in)
    None
Parameters(inout)
    None
Parameters(out)
    versioninfo: Pointer to where to store the version information of this module.
Return value:None

```

#### Std_ReturnType Adc_SetPowerState(Adc_PowerStateRequestResultType* Result)

```shell
Description:This API configures the Adc module so that it enters the already prepared
             power state, chosen between a predefined set of configured ones.

Sync/Async:Synchronous
Parameters(in)
    None
Parameters(inout)
    None
Parameters(out)
    Result: If the API returns E_OK:
        ADC_SERVICE_ACCEPTED: Power state change executed.
    If the API returns E_NOT_OK:
        ADC_NOT_INIT: ADC Module not initialized.
        ADC_SEQUENCE_ERROR: wrong API call sequence.
        ADC_HW_FAILURE: the HW module has a failure which prevents it to enter the required power state.
Return value:Std_ReturnType
    E_OK: Power Mode changed
    E_NOT_OK: request rejected
```

#### Std_ReturnType Adc_GetCurrentPowerState(Adc_PowerStateType* CurrentPowerState, Adc_PowerStateRequestResultType* Result)

```shell
Description:This API returns the current power state of the ADC HW unit.


Sync/Async:Synchronous
Parameters(in)
    None
Parameters(inout)
    None
Parameters(out)
    CurrentPowerState: The current power mode of the ADC HW Unit is returned in this parameter
    Result: If the API returns E_OK: ADC_SERVICE_ACCEPTED: Current power mode was returned
            If the API returns E_NOT_OK: ADC_NOT_INIT: ADC Module not initialized.
Return value:Std_ReturnType
    E_OK: Mode could be read
    E_NOT_OK: request rejected
```

#### Std_ReturnType Adc_GetTargetPowerState(Adc_PowerStateType* TargetPowerState, Adc_PowerStateRequestResultType* Result)

```shell
Description:This API returns the Target power state of the ADC HW unit.


Sync/Async:Synchronous
Parameters(in)
    None
Parameters(inout)
    None
Parameters(out)
    CurrentPowerState: The current power mode of the ADC HW Unit is returned in this parameter
    Result: If the API returns E_OK: ADC_SERVICE_ACCEPTED: Current power mode was returned
            If the API returns E_NOT_OK: ADC_NOT_INIT: ADC Module not initialized.
Return value:Std_ReturnType
    E_OK: Mode could be read
    E_NOT_OK: request rejected
```

#### Std_ReturnType Adc_PreparePowerState(Adc_PowerStateType PowerState, Adc_PowerStateRequestResultType* Result)

```shell
Description:This API returns the Target power state of the ADC HW unit.

Sync/Async:Synchronous
Parameters(in)
    PowerState: The target power state intended to be attained
Parameters(inout)
    None
Parameters(out)
    Result:
    If the API returns E_OK:
        ADC_SERVICE_ACCEPTED: ADC Module power state preparation was started.
    If the API returns E_NOT_OK:
        ADC_NOT_INIT: ADC Module not initialized.
        ADC_SEQUENCE_ERROR: wrong API call sequence (Current Power State = Target Power State).
        ADC_POWER_STATE_NOT_SUPP: ADC Module does not support the requested power state.
        ADC_TRANS_NOT_POSSIBLE: ADC Module cannot transition directly from the current power
                                state to the requested power state or the HW peripheral is still busy.
Return value:Std_ReturnType
    E_OK: Mode could be read
    E_NOT_OK: request rejected
```

<Tabs groupId="soc_type">
<TabItem value="S100" label="S100">

#### void Adc_EnableWdgNotification(Adc_ChannelType ChannelId)

```shell
Description:Enable notification of a channel that has watchdog functionality
             configured at initialization

Parameters(in)
    Adc_ChannelType: Symbolic name of channel
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```

#### void Adc_DisableWdgNotification(Adc_ChannelType ChannelId)

```shell
Description:Disable notification of a channel that has watchdog functionality
             configured at initialization

Parameters(in)
    Adc_ChannelType: Symbolic name of channel
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```


</TabItem>
<TabItem value="S600" label="S600">

#### void Adc_EnableWdgNotification(Adc_ChannelType ChannelId, uint8 Instance)

```shell
Description:Enable notification of a channel that has watchdog functionality configured at initialization

Parameters(in)
    ChannelId: The channel ID of ADC
    Instance: Index of ADC
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```

#### void Adc_DisableWdgNotification(Adc_ChannelType ChannelId, uint8 Instance)

```shell
Description:Disable notification of a channel that has watchdog functionality configured at initialization

Parameters(in)
    ChannelId: The channel ID of ADC
    Instance: Index of ADC
Parameters(inout)
    None
Parameters(out)
    None
Return value:None
```
</TabItem>
</Tabs>

## Debugging

- **Sampling verification**: Run `Adc_Test <ADC channel>` to perform a single sampling and verify that the output raw value and millivolt (mv) value meet expectations.
- **Continuous sampling verification**: Run `Adc_TestNormal start` to start continuous sampling, `Adc_TestNormal read` to read the results, and `Adc_TestNormal stop` to stop.
- **Configuration check**: Verify whether the `AdcWithoutInterrupt` field in `Adc_GroupsCfg` is configured as required (for example, on S600 it must be set to STD_ON).

## FAQ

<!-- TODO(Sx): pending board verification -->

## Related Documentation

- [MCU Quick Start Guide](./basic_information.md)
