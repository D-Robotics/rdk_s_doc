---
sidebar_position: 15
title: "TIMER User Guide"
description: "TIMER User Guide"
---
# TIMER User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the use of the MCU-side TIMER (GPT) driver, including hardware support, software architecture, configuration instructions, and usage examples.

- **Positioning**: Help users use timers on the MCU to implement timing, interrupts, and other functions.
- **Target audience**: Advanced customization developers who need to develop timing/counting functions.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](01_basic_information.md).
- **Relationship with other modules**: Each Channel of the timer can trigger an interrupt; for interrupt numbers and mappings, see Hardware Support below.

The default TIMER configuration is as follows:

<DocScope products="RDK S100">

| Configuration Item | Default Value |
|---|---|
| Number of Instances | 6 |
| Channels per Instance | 4 |
| Default input clock | 200MHz |
| Default bit width | 32bit |
</DocScope>
<DocScope products="RDK S600">

| Configuration Item | Default Value |
|---|---|
| Number of Instances | 10 |
| Channels per Instance | 4 |
| Default input clock | 40MHz |
| Default bit width | 32bit |
</DocScope>

## Hardware Support

<DocScope products="RDK S100">
RDK S100 currently has 6 Instances. Each Instance has 4 Channels with 32-bit counters, and each Channel is a timer that can be used for timing and other functions.
</DocScope>
<DocScope products="RDK S600">
RDK S600 currently has 10 Instances. Each Instance has 4 Channels with 32-bit counters, and each Channel is a timer that can be used for timing and other functions.
</DocScope>

The specific configuration information of the timer is defined in the following macros:

```c
// Path: mcu/McalCdd/Gpt/inc/Gpt_Lld.h

/* Number of instances */
#if ((SOC_TYPE_S100 == SOC_TYPE) || (SOC_TYPE_S100P == SOC_TYPE))
#define GPT_LLD_INSTANCE_NUM                  (6U)
#endif
#if ((SOC_TYPE == SOC_TYPE_S600) || (SOC_TYPE == SOC_TYPE_S300))
#define GPT_LLD_INSTANCE_NUM                  (10U)
#endif

/* Number of channels per instance */
#define GPT_LLD_CHANNEL_NUM_PER_INSTANCE      (4U)

/* Size of each channel */
#define GPT_LLD_CHANNEL_SIZE                  (0x14U)

/* Size of each instance */
#define GPT_LLD_INSTANCE_SIZE                 (0x10000U)

/* Register base address of each instance */
#if ((SOC_TYPE_S100 == SOC_TYPE) || (SOC_TYPE_S100P == SOC_TYPE))
#define GPT_LLD_BASE_OFFSET(n)                ((0X22310000U) + (GPT_LLD_INSTANCE_SIZE) * (n))
#endif
#if ((SOC_TYPE == SOC_TYPE_S600) || (SOC_TYPE == SOC_TYPE_S300))
#define GPT_LLD_BASE_OFFSET(n)                ((0X23570000U) + (GPT_LLD_INSTANCE_SIZE) * (n))
#endif

/* Start address of each channel */
#define GPT_LLD_CHANNEL_OFFEST(n, m)          ((GPT_LLD_BASE_OFFSET(n)) + (GPT_LLD_CHANNEL_SIZE) * (m))
```

Each Channel of the timer can trigger an interrupt. The interrupt numbers corresponding to the Channels are as follows:

<DocScope products="RDK S100">

| ISR Name       | Hardware Interrupt Vector |
| :------------- | :------------------------ |
| Gpt_Ins0Ch0Isr | 79                        |
| Gpt_Ins0Ch1Isr | 80                        |
| Gpt_Ins0Ch2Isr | 81                        |
| Gpt_Ins0Ch3Isr | 82                        |
| Gpt_Ins1Ch0Isr | 83                        |
| Gpt_Ins1Ch1Isr | 84                        |
| Gpt_Ins1Ch2Isr | 85                        |
| Gpt_Ins1Ch3Isr | 86                        |
| Gpt_Ins2Ch0Isr | 87                        |
| Gpt_Ins2Ch1Isr | 88                        |
| Gpt_Ins2Ch2Isr | 89                        |
| Gpt_Ins2Ch3Isr | 90                        |
| Gpt_Ins3Ch0Isr | 91                        |
| Gpt_Ins3Ch1Isr | 92                        |
| Gpt_Ins3Ch2Isr | 93                        |
| Gpt_Ins3Ch3Isr | 94                        |
| Gpt_Ins4Ch0Isr | 95                        |
| Gpt_Ins4Ch1Isr | 96                        |
| Gpt_Ins4Ch2Isr | 97                        |
| Gpt_Ins4Ch3Isr | 98                        |
| Gpt_Ins5Ch0Isr | 99                        |
| Gpt_Ins5Ch1Isr | 100                       |
| Gpt_Ins5Ch2Isr | 101                       |
| Gpt_Ins5Ch3Isr | 102                       |

</DocScope>
<DocScope products="RDK S600">

| ISR Name       | Hardware Interrupt Vector |
| :------------- | :------------------------ |
| Gpt_Ins0Ch0Isr | 105                       |
| Gpt_Ins0Ch1Isr | 106                       |
| Gpt_Ins0Ch2Isr | 107                       |
| Gpt_Ins0Ch3Isr | 108                       |
| Gpt_Ins1Ch0Isr | 109                       |
| Gpt_Ins1Ch1Isr | 110                       |
| Gpt_Ins1Ch2Isr | 111                       |
| Gpt_Ins1Ch3Isr | 112                       |
| Gpt_Ins2Ch0Isr | 113                       |
| Gpt_Ins2Ch1Isr | 114                       |
| Gpt_Ins2Ch2Isr | 115                       |
| Gpt_Ins2Ch3Isr | 116                       |
| Gpt_Ins3Ch0Isr | 117                       |
| Gpt_Ins3Ch1Isr | 118                       |
| Gpt_Ins3Ch2Isr | 119                       |
| Gpt_Ins3Ch3Isr | 120                       |
| Gpt_Ins4Ch0Isr | 121                       |
| Gpt_Ins4Ch1Isr | 122                       |
| Gpt_Ins4Ch2Isr | 123                       |
| Gpt_Ins4Ch3Isr | 124                       |
| Gpt_Ins5Ch0Isr | 125                       |
| Gpt_Ins5Ch1Isr | 126                       |
| Gpt_Ins5Ch2Isr | 127                       |
| Gpt_Ins5Ch3Isr | 128                       |
| Gpt_Ins6Ch0Isr | 129                       |
| Gpt_Ins6Ch1Isr | 130                       |
| Gpt_Ins6Ch2Isr | 131                       |
| Gpt_Ins6Ch3Isr | 132                       |
| Gpt_Ins7Ch0Isr | 133                       |
| Gpt_Ins7Ch1Isr | 134                       |
| Gpt_Ins7Ch2Isr | 135                       |
| Gpt_Ins7Ch3Isr | 136                       |
| Gpt_Ins8Ch0Isr | 137                       |
| Gpt_Ins8Ch1Isr | 138                       |
| Gpt_Ins8Ch2Isr | 139                       |
| Gpt_Ins8Ch3Isr | 140                       |
| Gpt_Ins9Ch0Isr | 141                       |
| Gpt_Ins9Ch1Isr | 142                       |
| Gpt_Ins9Ch2Isr | 143                       |
| Gpt_Ins9Ch3Isr | 144                       |

</DocScope>

## Software Architecture

The TIMER driver uses a layered design: the application layer calls the driver through the Gpt API, the low-level LLD directly operates hardware registers, and the configuration is provided by PBCfg.

```mermaid
flowchart LR
    App["Application layer<br/>Gpt API"] --> Drv["Driver layer<br/>Gpt.c"]
    Drv --> LLD["Low-level driver<br/>Gpt_Lld.c"]
    LLD --> Reg["Registers<br/>Gpt_Register.h"]
    Drv --> PB["Configuration layer<br/>Gpt_PBcfg / Gpt_Cfg"]
```

## Code Location

- `McalCdd/Gpt/src/Gpt.c`: Upper-layer driver logic implementation, encapsulating API interfaces
- `McalCdd/Gpt/src/Gpt_Lld.c`: Low-level driver implementation, directly operating hardware registers
- `McalCdd/Gpt/inc/Gpt.h`: Main header file, declaring high-level APIs
- `McalCdd/Gpt/inc/Gpt_Lld.h`: Low-level driver header file, declaring low-level function prototypes
- `McalCdd/Gpt/inc/Gpt_Types.h`: Defines common data types and structures
- `Config/McalCdd/gen_xxx/Gpt/inc/Gpt_Cfg.h`: Configuration header file
- `Config/McalCdd/gen_xxx/Gpt/inc/Gpt_PBcfg.h`: PB configuration header file
- `Config/McalCdd/gen_xxx/Gpt/src/Gpt_PBcfg.c`: PB configuration source file

## Development and Usage

<DocScope products="RDK S100">
The sample program uses Timer 2 Channel 2 (Timer2 Channel2) by default. The timer input clock on S100 is configured to 200MHz by default.
</DocScope>
<DocScope products="RDK S600">
The sample program uses Timer 2 Channel 2 (Timer2 Channel2) by default. The timer input clock on S600 is configured to 40MHz by default.
</DocScope>
The timer only supports down-counting and does not support the hardware feature of setting a comparison value and counting for comparison. It works in Continue mode by default, that is, the count value is automatically reloaded each time. If One-Shot behavior is needed, stop the Timer in the interrupt function and then reconfigure the count value as needed. The maximum count value supported by the timer is 2^width-1, where width indicates the bit width of the timer. The timer supports three bit widths: 16, 24, and 32bit, with 32bit used by default.

### Configuration

1. The sample code runs on MCU1. First configure the `Gpt_ConfigType` structure for module initialization:

```c
Config/McalCdd/gen_xxx/Gpt/src/Gpt_PBcfg.c
```

Related structure definitions are as follows:

```c
/* Channel configuration structure */
typedef struct
{
    Gpt_ChannelType u8ChannelTotalNum; /* Total number of channels  */
    Gpt_PerChanneInfoType (*pChannelCfg)[]; /* Array of channel configuration information */
    const uint8 (*pChannelId2IdxMap)[]; /* Mapping from channel ID to array index (starting from 0) */
} Gpt_ConfigType;

/* Channel configuration type */
typedef struct
{
    Gpt_NotificationType pfChNotification; /* Callback function pointer */
    Gpt_ValueType u32ChMaxTickVal; /* Maximum tick value supported by the channel */
    Gpt_ChannelModeType eChMode; /* Channel mode (CONTINUOUS / ONESHOT) */
    uint8 u8HwInstance; /* Instance ID */
    uint8 u8HwChannel; /* Channel ID */
} Gpt_PerChanneInfoType;

```

2. The timer used by the sample is Timer2_Channel2. Add the configuration information of this channel to the `pChannelCfg` array; add the Channel ID -> index mapping in `pChannelId2IdxMap`; and increment the macro `GPT_CHANNEL_TOTAL_NUM` by 1 to reflect the added number of channels.
3. Configure the callback function for the corresponding channel. When the timer interrupt is triggered, the driver automatically calls the callback function registered in `Gpt_PerChanneInfoType` according to the Instance ID and Channel ID. The configuration is as follows:

```c

void Timer2ch2_Cbk_GptNotification(void)
{
	LogNotice("Enter Timer2ch2_Cbk_GptNotification\r\n");
	/* User code */
}

Gpt_PerChanneInfoType Gpt_ChannelConfig[GPT_CHANNEL_TOTAL_NUM] =
{
    {
        &Timer2ch2_Cbk_GptNotification,
        (Gpt_ValueType)(4000000000U),
        (GPT_CHANNEL_MODE_CONTINUOUS),
        2,
        2,
    }
};
```

### Application Programming Interfaces

#### Gpt_Init

**Function Prototype**

```c
void Gpt_Init(const Gpt_ConfigType *ConfigPtr);
```

**Description**

Initialize the GPT driver. According to the configuration structure pointed to by `ConfigPtr`, initialize internal data such as channel states and callback functions. The application layer must call this function to complete initialization before calling other GPT APIs.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ConfigPtr | `const Gpt_ConfigType *` | Yes | — | Pointer to the GPT configuration structure, containing the total number of channels, channel configuration array, and ID mapping table |

**Return Value**

None.

#### Gpt_DeInit

**Function Prototype**

```c
void Gpt_DeInit(void);
```

**Description**

Deinitialize the GPT driver and restore all timer channels to the reset state.

**Parameters**

None.

**Return Value**

None.

#### Gpt_StartTimer

**Function Prototype**

```c
void Gpt_StartTimer(Gpt_ChannelType Channel, Gpt_ValueType Value);
```

**Description**

Start the specified timer channel in units of ticks and set the target count value. The timer only supports down-counting; when the count value decrements to 0, an interrupt is triggered (if notification is enabled).

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Gpt_ChannelType` (uint8) | Yes | — | GPT channel ID |
| Value | `Gpt_ValueType` (uint32) | Yes | — | Target time, in timer ticks |

**Return Value**

None.

#### Gpt_StartTimer_S

**Function Prototype**

```c
void Gpt_StartTimer_S(Gpt_ChannelType Channel, Gpt_ValueType Seconds);
```

**Description**

Start the specified timer channel in units of seconds. The driver internally converts seconds to ticks according to the input clock frequency.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Gpt_ChannelType` (uint8) | Yes | — | GPT channel ID |
| Seconds | `Gpt_ValueType` (uint32) | Yes | — | Target time, in seconds |

**Return Value**

None.

#### Gpt_StartTimer_MS

**Function Prototype**

```c
void Gpt_StartTimer_MS(Gpt_ChannelType Channel, Gpt_ValueType Milliseconds);
```

**Description**

Start the specified timer channel in units of milliseconds. The driver internally converts milliseconds to ticks according to the input clock frequency.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Gpt_ChannelType` (uint8) | Yes | — | GPT channel ID |
| Milliseconds | `Gpt_ValueType` (uint32) | Yes | — | Target time, in milliseconds |

**Return Value**

None.

#### Gpt_StartTimer_US

**Function Prototype**

```c
void Gpt_StartTimer_US(Gpt_ChannelType Channel, Gpt_ValueType Microseconds);
```

**Description**

Start the specified timer channel in units of microseconds. The driver internally converts microseconds to ticks according to the input clock frequency.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Gpt_ChannelType` (uint8) | Yes | — | GPT channel ID |
| Microseconds | `Gpt_ValueType` (uint32) | Yes | — | Target time, in microseconds |

**Return Value**

None.

#### Gpt_StopTimer

**Function Prototype**

```c
void Gpt_StopTimer(Gpt_ChannelType Channel);
```

**Description**

Stop counting on the specified timer channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Gpt_ChannelType` (uint8) | Yes | — | GPT channel ID |

**Return Value**

None.

#### Gpt_EnableNotification

**Function Prototype**

```c
void Gpt_EnableNotification(Gpt_ChannelType Channel);
```

**Description**

Enable interrupt notification for the specified timer channel. When the channel count reaches the target value, an interrupt is triggered and the callback function registered in the configuration is called.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Gpt_ChannelType` (uint8) | Yes | — | GPT channel ID |

**Return Value**

None.

#### Gpt_DisableNotification

**Function Prototype**

```c
void Gpt_DisableNotification(Gpt_ChannelType Channel);
```

**Description**

Disable interrupt notification for the specified timer channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Gpt_ChannelType` (uint8) | Yes | — | GPT channel ID |

**Return Value**

None.

#### Gpt_GetTimeRemaining

**Function Prototype**

```c
Gpt_ValueType Gpt_GetTimeRemaining(Gpt_ChannelType Channel);
```

**Description**

Return the remaining time until the target time is reached for the specified timer channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Gpt_ChannelType` (uint8) | Yes | — | GPT channel ID |

**Return Value**

Returns `Gpt_ValueType`(uint32), the remaining time, in the configured timer ticks.

#### Gpt_GetTimeElapsed

**Function Prototype**

```c
Gpt_ValueType Gpt_GetTimeElapsed(Gpt_ChannelType Channel);
```

**Description**

Return the time elapsed since the specified timer channel started.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Gpt_ChannelType` (uint8) | Yes | — | GPT channel ID |

**Return Value**

Returns `Gpt_ValueType`(uint32), the elapsed time, in the configured timer ticks.

#### Gpt_SetMode

**Function Prototype**

```c
void Gpt_SetMode(Gpt_ModeType Mode);
```

**Description**

Set the working mode of the GPT driver (normal mode or sleep mode).

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Mode | `Gpt_ModeType` | Yes | — | Working mode: `GPT_MODE_NORMAL` normal mode / `GPT_MODE_SLEEP` sleep mode (wake-up capable) |

**Return Value**

None.

#### Gpt_GetVersionInfo

**Function Prototype**

```c
void Gpt_GetVersionInfo(Std_VersionInfoType *VersionInfoPtr);
```

**Description**

Return the version information of the GPT driver module.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| VersionInfoPtr | `Std_VersionInfoType *` | Yes | — | Output parameter, pointer to the variable that stores version information |

**Return Value**

None (version information is returned through the `VersionInfoPtr` output parameter).

### Usage Example

Command syntax:

```shell
timer_interrupt on <load> <irq>
timer_interrupt off
timer_interrupt gettime <type>
```

- operation: specifies the operation to perform
    - on - start the timer channel
    - off - close the timer channel
    - gettime - read the current remaining timer count value
- load: timer load value (initial count value), valid only for the on operation
    <DocScope products="RDK S100">
    On S100, the default clock frequency is 200MHz. The relationship between the clock frequency and the load value is as follows:
    </DocScope>
    <DocScope products="RDK S600">
    On S600, the default clock frequency is 40MHz. The relationship between the clock frequency and the load value is as follows:
    </DocScope>
    ```c
    load_value = timer_clk(Hz) × period(s)
```
    <DocScope products="RDK S100">
    For example: when timer_clk = 200MHz, the load_value corresponding to a 1s period is 200000000.
    </DocScope>
    <DocScope products="RDK S600">
    For example: when timer_clk = 40MHz, the load_value corresponding to a 1s period is 40000000.
    </DocScope>
    In addition, load also supports time input in seconds/milliseconds/microseconds.
- type: read remaining time, valid only for the gettime operation
    - 0 - read remaining time in ticks
    - 1 - read remaining time in seconds
    - 2 - read remaining time in milliseconds
    - 3 - read remaining time in microseconds
- irq: timer interrupt switch, required for the on operation (missing causes an error and exit)
    - 0 - disable timer interrupt
    - 1 - start timer interrupt

**Example 1**: Start the timer and set a periodic timer interrupt with a period of 1s

```shell
timer_interrupt on 1s 1
```

Output:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu_timer_case1.png" alt="Usage Example Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**Example 2**: Start the timer and set a periodic timer interrupt with a period of 100us

```shell
timer_interrupt on 100us 1
```

Output:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu_timer_case2.png" alt="Usage Example Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**Example 3**: Start the timer and get the current remaining count value

Set the count period to 20 seconds

```shell
timer_interrupt on 20s 0
```

Read the remaining time according to different types

```shell
timer_interrupt gettime 0

timer_interrupt gettime 1

timer_interrupt gettime 2

timer_interrupt gettime 3
```

Output:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu_timer_case3.png" alt="Usage Example Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Debugging

- **Timing verification**: Use `timer_interrupt on <周期> <irq>` to start the timer, and use `timer_interrupt gettime <type>` to read the remaining count value.
- **Clock check**: Verify that the input clock (200MHz on S100, 40MHz on S600) and the load value calculation are consistent.
- **Interrupt verification**: Use `timer_interrupt on <周期> 1` to start the timer interrupt and verify whether the interrupt triggers at the set period.

## FAQ

<!-- TODO(Sx): pending collection -->
