---
sidebar_position: 5
title: "PWM User Guide"
description: "PWM User Guide"
---

# PWM User Guide


```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the use of the MCU-side PWM driver, including hardware support, software architecture, important configuration, and usage examples.

- **Positioning**: Helps users output PWM or perform input capture on the MCU.
- **Target audience**: Advanced customization developers who need to develop PWM output/input capture.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](01_basic_information.md).
- **Relationship with other modules**: Some PWM channels share PIN multiplexing with peripherals such as I2C; configure the PIN function via Port before use.

<DocScope products="RDK S100">
The S100 SIP MCU domain integrates 12 PWM signals (PWM0~PWM11). The MCU-side PWM driver manages one PWM IP (12 channels, corresponding to PWM0~PWM11). The factory default parameters are based on `Pwm_PBCfg.c`. The default configuration is as follows:

| Configuration Item | Default Value |
|---|---|
| Number of PWM signals in the MCU domain | 12 (PWM0~PWM11) |
| Number of PWM IPs | 1 |
| Channels per IP | 12 |
| Total channels | 12 |
</DocScope>
<DocScope products="RDK S600">
The S600 module MCU domain integrates 32 PWM signals (PWM0~PWM11, USS_PWM0~USS_PWM18, USS_PWM22), provided by 3 PWM IPs. The MCU-side PWM driver manages these 3 PWM IPs. The factory default parameters are based on `Pwm_PBCfg.c`. The default configuration is as follows:

| Configuration Item | Default Value |
|---|---|
| Number of PWM signals in the MCU domain | 32 (PWM0~PWM11, USS_PWM0~USS_PWM18, USS_PWM22) |
| Number of PWM IPs | 3 |
| Channels per IP | 12 |
| Total channels | 36 |
</DocScope>

## Hardware Support



- Each channel is independent and supports IRQ request and DMA request.
- Supports configuration of two operating modes: general operating mode (PWM pulse output) and input capture mode.
- Each channel has its own independent clock divider register.
- All channels of each IP share one interrupt.
- When the target edge or pulse type arrives, an interrupt or DMA request is triggered.
- Supports DMA update of period and duty cycle.
- Supports setting the period edge alignment mode, which can be set to edge-aligned or center-aligned.
- Supports configuring the period and duty cycle for each PWM channel, subject to the following constraint:
    - Period configuration granularity is clk_PWM, i.e., the PWM peripheral clock, with a maximum clock count value of 4294967295.

The PWM IP configuration for each platform is as follows (PWM IP refers to the PWM controller instance actually managed by the MCU-side PWM driver; the total number of channels is the number of available channels provided by that IP):

<DocScope products="RDK S100">

| Number of PWM IPs | Channels per IP | Total Channels |
|------|------------|----------|
| 1        | 12 Channels    | 12 Channels |

All 12 PWM signals (PWM0~PWM11) in the S100 MCU domain are provided by this PWM IP; the total number of channels matches the number of physical PWM signals.

</DocScope>

<DocScope products="RDK S600">

| Number of PWM IPs | Channels per IP | Total Channels |
|------|------------|----------|
| 3        | 12 Channels    | 36 Channels |

The S600 MCU domain has 3 PWM IPs (S600_PWM0/1/2), each with 12 channels, for a total of 36 channels. The 32 PWM signals listed in the datasheet (PWM0~PWM11, USS_PWM0~USS_PWM18, USS_PWM22) are pin-level available signals.

</DocScope>

## Software Architecture

The PWM driver uses a layered design: the application layer calls the driver through the Pwm API, the low-level LLD operates the hardware registers directly, and the configuration is provided by PBCfg.

```mermaid
flowchart LR
    App[Application layer Pwm API] --> Drv["Driver layer<br/>Pwm.c"]
    Drv --> LLD["Low-level driver<br/>Pwm_Lld.c"]
    LLD --> Reg["PWM hardware registers"]
    Drv --> PB["Configuration layer<br/>Pwm_PBcfg"]
```

- Supports CPU update of PWM channel period and duty cycle.
- Supports DMA update of PWM channel period and duty cycle.
- Supports enabling and disabling PWM interrupts, setting the interrupt function for PWM channels, and supporting interrupt types: rising edge, falling edge, and both edges.
- Reads the internal state of the PWM output signal and returns it.
- Supports multi-channel synchronous output.


## Code Path

- `Config/McalCdd/gen_xxx/Pwm/src/Pwm_PBCfg.c`: PWM pre-compiled configuration source file, containing specific configuration parameters for channels and instances (such as period, duty cycle, polarity, etc.).
- `Config/McalCdd/gen_xxx/Pwm/inc`: Pre-compiled configuration header file, defining macro switches.
- `McalCdd/Pwm/src/Pwm_Lld.c`: Low-level driver implementation file, directly operating hardware registers and providing low-level interfaces.
- `McalCdd/Pwm/src/Pwm.c`: High-level driver logic implementation, encapsulating API interfaces and handling control logic such as error detection and state management.
- `McalCdd/Pwm/inc/Pwm_Lld.h`: Low-level driver header file, declaring low-level function prototypes, structures, and enumeration types.
- `McalCdd/Pwm/inc/Pwm_Types.h`: Defines common data types, structures, and callback function pointer types for sharing between upper and lower layers.
- `McalCdd/Pwm/inc/Pwm.h`: Main header file, declaring high-level APIs and core structures.
- `samples/Pwm/inc/Pwm_test.h`: Header file for the PWM test sample.
- `samples/Pwm/src/Pwm_test.c`: Source file for the PWM test sample.

## Development and Usage

### Important Configuration Instructions

The configuration source file in the PWM driver is `Pwm_PBCfg.c` (located in `Config/McalCdd/gen_<平台>/Pwm/src/`, with the corresponding directory selected by platform), and supports individual configuration for each channel.

<DocScope products="RDK S600">

The following uses the S600 configuration as an example (the factory configuration enables 2 logical channels, corresponding to ch4/ch5 of PWM0).

1. `Pwm_HwChannelConfig_PB` contains the specific hardware configuration for PWM. Some configurations take effect immediately during PWM initialization.
```c
static Pwm_Lld_ChannelConfigType Pwm_HwChannelConfig_PB[PWM_HW_CONF_MODS_PB][12] = {
    {
        {
            /**< pwm hardware channel PwmHwChId4 */
            .HwChannelId = PwmHwChId4,
            /**< pwm hardware ip id 0 */
            .HwIpId = 0,
            /**< pwm clear mode */
            .ClearMode = FALSE,
            /**< pwm channel clock ratio*/
            .ClockRatio = 0,
            /**< pwm period*/
            .Period = 9900000,
            /**< pwm polarity*/
            .Polarity = PWM_HIGH,
            /**< pwm duty cycle*/
            .DutyCycle = 4950000,
            /**< pwm edge align mode */
            .EdgeAlign = PWM_LLD_GEN_ALIGN_EDGE,
            /**< pwm edge mode */
            .EdgeMode = PWM_LLD_EDGEMODE_RISING,
            /**< hardware triger mask */
            .HwTrigMask = TRUE,
            /**< pwm hardware triger width*/
            .HwTrigWidth = 0,
            /**< the switch of isr notification*/
            .NotificationEnable = FALSE,
            /**< the callback of isr notification */
            .Notification = NULL_PTR,
            /**< the switch of dma complete notification*/
            .DmaCpltCallbackEnable = FALSE,
            /**< the callback of dma complete notification */
            .DmaCpltCallback = NULL_PTR,
        },
        /* ... */
```

2. The `Pwm_Channels_PB` structure array defines the mapping between logical PWM channels and underlying hardware channels; the `Pwm_HwChannelConfig_PB` structure array defines the default hardware parameters for each PWM channel, such as period, duty cycle, polarity, and interrupt enable.
```c
#define PWM_CONF_CHANNELS_PB 2


/** @brief Array of configured Pwm channels */
static Pwm_ChannelConfigType Pwm_Channels_PB[PWM_CONF_CHANNELS_PB] = {
    {
        /* @brief Pwm Channel id */
        .ChannelId = 0,
        /* @brief Pwm Channel Class */
        .PwmChannelClass = PWM_VARIABLE_PERIOD,
        /** @brief Pointer to channel pwm hw channel: pwm 0 - ch 4 */
        .LldChannelCfg = &Pwm_HwChannelConfig_PB[0][0],
    },
    {
        /* @brief Pwm Channel id */
        .ChannelId = 1,
        /* @brief Pwm Channel Class */
        .PwmChannelClass = PWM_VARIABLE_PERIOD,
        /** @brief Pointer to channel pwm hw channel: pwm 0 - ch 5 */
        .LldChannelCfg = &Pwm_HwChannelConfig_PB[0][1],
    },
};

/** @brief Array of configured Pwm channels */
const Pwm_ConfigType Pwm_Config = {
    /** @brief Number of configured Pwm ips */
    .NumInstances = PWM_HW_CONF_MODS_PB,
    /** @brief Number of configured Pwm channels */
    .NumChannels = PWM_CONF_CHANNELS_PB,
    /** @brief Pointer to array of Pwm channels */
    .PwmChannelsConfig = Pwm_Channels_PB,
    /** @brief Pointer to array of Pwm LLD IP configurations */
    .PwmLldIpConfig = Pwm_Lld_IpConfig_PB,
};

```

</DocScope>

<DocScope products="RDK S100">

The S100 configuration structure is the same as the example above and is located in `Config/McalCdd/gen_s100_sip_B_mcu1/Pwm/src/Pwm_PBCfg.c`. The factory configuration enables 12 logical channels (`PWM_CONF_CHANNELS_PB` is 12), corresponding to ch0~ch11 of PWM0; the default configured `HwChannelId` starts from `PwmHwChId0`. To add or remove channels, simply modify the `Pwm_Channels_PB` array and the `PWM_CONF_CHANNELS_PB` macro.

</DocScope>

### Application Sample


<DocScope products="RDK S100">

#### Usage Example
The S100 development board provides access to PWM for user development and learning. The PIN positions and statuses of the accessible PWM channels are as follows:

| PWM Channel | Board                     | Pin Status/Multiplexing      |
|--------|---------------------------|---------------------------|
| pwm0   | MCU expansion board                 |  Multiplexed with I2C9 SCL            |
| pwm1   | MCU expansion board                 |  NONE                     |
| pwm6   | MCU expansion Header of the Mainboard | NONE               |
| pwm7   | MCU expansion Header of the Mainboard | NONE              |
| pwm10  | MCU expansion board                 | Multiplexed with I2C8 SCL            |
| pwm11  | MCU expansion board                 | Multiplexed with I2C8 SDA            |


The `pwmtest` command is used to configure and control PWM (Pulse Width Modulation) channels. Below are the instructions and examples for using the `pwmtest` command.

- Usage

Set the PWM duty cycle:
```sh
pwmtest <pwm_id> <pwm-channel> <period> <duty-cycle>
```

Stop PWM output:
```sh
pwmtest stop <pwm_id> <pwm-channel>
```

For example, to set the period of PWM channel 0 to 1000us and the duty cycle to 50%:
```text
pwmtest 0 0 0x30d40 0x4000
```

- Parameter Description

```sh
<pwm_id>: PWM hardware IP instance ID.
<pwm-channel>: PWM channel number to configure or stop.
<period>: Period of the PWM signal.
<duty-cycle>: Duty cycle of the PWM signal, must be in the range 0x0000 (0%) to 0x8000 (100%).
```

- Period Calculation

PWM period = period register value / clock source frequency

Example: To output a wave with a period of 1000us, with the PWM clock source at 200MHz by default, write 200000000/1000=200000(0x30d40) into the register.


#### Debug Sample

- Usage

```bash
pwmdumpregs <pwm_id> <pwm-channel>
```

For example, dump the registers of PWM channel0:
```bash
D-Robotics:/$ pwmdumpregs 0 0
[06915.231597 0]INFO: Pwm_RegDump pwm channel:0
[06915.231967 0]INFO: Pwm_RegDump channel 0
ch[0]                              PERIOD 22370000 60000 # period
ch[0]                              PERIOD 22370000 48000 # duty cycle
ch[0]                            CAP_TIME 22370004 0
ch[0]                            CAP_TIME 22370004 0
ch[0]               PWM_CTRL_REG.MODE_SEL          0
ch[0]          PWM_CTRL_REG.GEN_ALIGN_SEL          0
ch[0]           PWM_CTRL_REG.GEN_POLARITY          0
ch[0]               PWM_CTRL_REG.INT_MASK          1
ch[0]               PWM_CTRL_REG.DMA_MASK          0
ch[0]           PWM_CTRL_REG.HW_TRIG_MASK          1
ch[0]       PWM_CTRL_REG.GLITCH_FILTER_EN          0
ch[0]       PWM_CTRL_REG.GLITCH_THRESHOLD          0
ch[0]          PWM_CTRL_REG.HW_TRIG_WIDTH          0
ch[0]          PWM_CTRL_REG.CLK_DIV_RATIO          0
ch[0]               PWM_CTRL_REG.EDGE_SEL          0
ch[0]        PWM_CTRL_REG.CPU_HALT_ENABLE          0
ch[0]       PWM_CTRL_REG.TIMER_CLEAR_MODE          0
ch[0]           PWM_CTRL_REG.RESERVED_BIT          0
ch[0]                                  EN 2237000c 1
ch[0]                       COMPARE_STATE 22370010 0
ch[0]                           PIN_STATE 22370014 3
ch[0]                   CAP_CNT_THRESHOLD 22370018 1
ch[0]                             CAP_CNT 2237001c 1539
ch[0]                                 EOI 22370024 0
ch[0]                              INT_ST 22370028 0
ch[0]                                 CNT 2237002c 28991
pwm                                  EOIS 22370300 0
pwm                                INT_ST 22370304 0
pwm                            RAW_INT_ST 22370308 1
pwm                              RESERVED 2237030c 0
pwm                              CAP_MISS 22370310 0
pwm                            CLEAR_MODE 22370314 33c
pwm                             SYNC_MODE 22370318 0
pwm                         CFG_LOCK_MODE 2237031c 0
[06915.263883 0]INFO: Pwm_RegDump end

```


</DocScope>
<DocScope products="RDK S600">
The S600 development board provides access to PWM0 channel4 and PWM0 channel5 for user development and learning; the interface is located on the MCU daughter board.

#### Usage Example

The `pwmtest` command is used to configure and control PWM (Pulse Width Modulation) channels. Below are the instructions and examples for using the `pwmtest` command.

- Usage

Set the PWM duty cycle:
```sh
pwmtest <pwm_hwipid> <pwm_hwchid> <period> <duty_cycle>
```

Stop PWM output:
```sh
pwmtest stop <pwm_hwipid> <pwm_hwchid>
```

**Parameter Description**  
**pwm_hwipid:** PWM hardware IP instance ID (0-2)
**pwm_hwchid:** PWM hardware channel ID (0-11)
**period:** PWM signal period value, 32-bit value  
**duty_cycle:** PWM signal duty cycle, must be in the range of 0x0000 (0%) to 0x8000 (100%)


For example, to set PWM0 channel4 with a period of 0x600000 and a duty cycle of 0x4000 (50%):
```shell
D-Robotics:/$ pwmtest 0x0 0x4 0x600000 0x4000
PWM0-CH4 pwm_period = 0x00600000 pwm_dutycycle = 0x4000
Set PWM pin function to PWM0-CH4
```
Stop the output of PWM0 channel4:
```shell
D-Robotics:/$ pwmtest stop 0x0 0x4
INFO: Stopping PWM0-Ch0004
```


#### Debug Sample

- Usage

```bash
pwmdumpregs <pwm_hwipid> <pwm_hwchid>
```

View the register configuration of PWM0 channel4:
```shell
D-Robotics:/$ pwmdumpregs 0 4
[064961.196947 0]INFO: #####Get Version for Pwm
[064961.197466 0]INFO: Pwm moduleID 121
[064961.197926 0]INFO: Pwm vendorID 196
[064961.198371 0]INFO: Pwm sw_major_version 1
[064961.198885 0]INFO: Pwm sw_minor_version 0
[064961.199395 0]INFO: Pwm sw_patch_version 0
[064961.199906 0]INFO: Pwm_RegDump instance 0 channel 4
[064961.200524 0]ch[4]                              PERIOD 234a00c0 0
[064961.201300 0]ch[4]                              PERIOD 234a00c0 0
[064961.202070 0]ch[4]                            CAP_TIME 234a00c4 0
[064961.202841 0]ch[4]                            CAP_TIME 234a00c4 0
[064961.203632 0]ch[4]               PWM_CTRL_REG.MODE_SEL          0
[064961.204402 0]ch[4]          PWM_CTRL_REG.GEN_ALIGN_SEL          0
[064961.205174 0]ch[4]           PWM_CTRL_REG.GEN_POLARITY          0
[064961.205948 0]ch[4]               PWM_CTRL_REG.INT_MASK          0
[064961.206718 0]ch[4]               PWM_CTRL_REG.DMA_MASK          0
[064961.207491 0]ch[4]           PWM_CTRL_REG.HW_TRIG_MASK          0
[064961.208274 0]ch[4]       PWM_CTRL_REG.GLITCH_FILTER_EN          0
[064961.209049 0]ch[4]       PWM_CTRL_REG.GLITCH_THRESHOLD          0
[064961.209819 0]ch[4]          PWM_CTRL_REG.HW_TRIG_WIDTH          0
[064961.210589 0]ch[4]          PWM_CTRL_REG.CLK_DIV_RATIO          0
[064961.211366 0]ch[4]               PWM_CTRL_REG.EDGE_SEL          0
[064961.212136 0]ch[4]        PWM_CTRL_REG.CPU_HALT_ENABLE          0
[064961.212927 0]ch[4]       PWM_CTRL_REG.TIMER_CLEAR_MODE          0
[064961.213698 0]ch[4]           PWM_CTRL_REG.RESERVED_BIT          0
[064961.214468 0]ch[4]                                  EN 234a00cc 0
[064961.215240 0]ch[4]                       COMPARE_STATE 234a00d0 0
[064961.216014 0]ch[4]                           PIN_STATE 234a00d4 0
[064961.216784 0]ch[4]                   CAP_CNT_THRESHOLD 234a00d8 1
[064961.217557 0]ch[4]                             CAP_CNT 234a00dc 0
[064961.218340 0]ch[4]                                 EOI 234a00e4 0
[064961.219114 0]ch[4]                              INT_ST 234a00e8 0
[064961.219885 0]ch[4]                                 CNT 234a00ec 0
[064961.220659 0]pwm                                  EOIS 234a0300 0
[064961.221432 0]pwm                                INT_ST 234a0304 0
[064961.222202 0]pwm                            RAW_INT_ST 234a0308 0
[064961.222993 0]pwm                              RESERVED 234a030c 0
[064961.223763 0]pwm                              CAP_MISS 234a0310 0
[064961.224534 0]pwm                            CLEAR_MODE 234a0314 fff
[064961.225328 0]pwm                             SYNC_MODE 234a0318 0
[064961.226101 0]pwm                         CFG_LOCK_MODE 234a031c 0
[064961.226872 0]INFO: Pwm_RegDump end

```


</DocScope>


### Application Interface

#### Pwm_Init

**【Function Prototype】**

```c
void Pwm_Init(const Pwm_ConfigType *ConfigPtr);
```

**【Function Description】**

Initializes the PWM driver. Based on the top-level configuration structure pointed to by `ConfigPtr`, it initializes all internal variables and the PWM hardware structures used by the microcontroller. The application layer must call this function to complete initialization before calling other PWM APIs.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ConfigPtr | `const Pwm_ConfigType *` | Yes | — | Pointer to the top-level PWM configuration structure, provided by `Pwm_Config` in `Pwm_PBCfg.c` |

**【Return Value】**

None.

#### Pwm_DeInit

**【Function Prototype】**

```c
void Pwm_DeInit(void);
```

**【Function Description】**

De-initializes the PWM driver. Sets the PWM output signal to the idle state and disables PWM interrupts and edge notifications. Controlled by the pre-compiled switch `PWM_DE_INIT_API`.

**【Parameters】**

None.

**【Return Value】**

None.

#### Pwm_SetDutyCycle

**【Function Prototype】**

```c
void Pwm_SetDutyCycle(Pwm_ChannelType ChannelNumber, uint16 DutyCycle);
```

**【Function Description】**

Sets the duty cycle of the specified PWM channel. When the duty cycle is 0% or 100%, the output state is set according to the configured polarity; when the duty cycle is between 0% and 100%, the output signal is modulated according to the period, duty cycle, and polarity. Controlled by the pre-compiled switch `PWM_SET_DUTY_CYCLE_API`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ChannelNumber | `Pwm_ChannelType` (uint8) | Yes | — | PWM logical channel ID, corresponding to `ChannelId` in `Pwm_Channels_PB` |
| DutyCycle | `uint16` | Yes | — | Duty cycle value, range `0x0000`(0%) ~ `0x8000`(100%) |

**【Return Value】**

None.

#### Pwm_SetPeriodAndDuty

**【Function Prototype】**

```c
void Pwm_SetPeriodAndDuty(Pwm_ChannelType ChannelNumber, Pwm_PeriodType Period, uint16 DutyCycle);
```

**【Function Description】**

Sets the period and duty cycle of the specified PWM channel simultaneously. Applicable to channels of type `PWM_VARIABLE_PERIOD`. Controlled by the pre-compiled switch `PWM_SET_PERIOD_AND_DUTY_API`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ChannelNumber | `Pwm_ChannelType` (uint8) | Yes | — | PWM logical channel ID |
| Period | `Pwm_PeriodType` (uint32) | Yes | — | PWM signal period value, with a granularity of the PWM peripheral clock period |
| DutyCycle | `uint16` | Yes | — | Duty cycle value, range `0x0000`(0%) ~ `0x8000`(100%) |

**【Return Value】**

None.

#### Pwm_SetOutputToIdle

**【Function Prototype】**

```c
void Pwm_SetOutputToIdle(Pwm_ChannelType ChannelNumber);
```

**【Function Description】**

Immediately sets the output of the specified PWM channel to the configured idle state. Controlled by the pre-compiled switch `PWM_SET_OUTPUT_TO_IDLE_API`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ChannelNumber | `Pwm_ChannelType` (uint8) | Yes | — | PWM logical channel ID |

**【Return Value】**

None.

#### Pwm_GetOutputState

**【Function Prototype】**

```c
Pwm_OutputStateType Pwm_GetOutputState(Pwm_ChannelType ChannelNumber);
```

**【Function Description】**

Reads and returns the internal state of the output signal of the specified PWM channel. Controlled by the pre-compiled switch `PWM_GET_OUTPUT_STATE_API`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ChannelNumber | `Pwm_ChannelType` (uint8) | Yes | — | PWM logical channel ID |

**【Return Value】**

Returns a `Pwm_OutputStateType` enumeration value:
- `PWM_HIGH`(0x00): PWM output is at a high level
- `PWM_LOW`(0x01): PWM output is at a low level

#### Pwm_DisableNotification

**【Function Prototype】**

```c
void Pwm_DisableNotification(Pwm_ChannelType ChannelNumber);
```

**【Function Description】**

Disables edge notification for the specified PWM channel. Controlled by the pre-compiled switch `PWM_NOTIFICATION_SUPPORTED`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ChannelNumber | `Pwm_ChannelType` (uint8) | Yes | — | PWM logical channel ID |

**【Return Value】**

None.

#### Pwm_EnableNotification

**【Function Prototype】**

```c
void Pwm_EnableNotification(Pwm_ChannelType ChannelNumber, Pwm_EdgeNotificationType Notification);
```

**【Function Description】**

Enables edge notification for the specified PWM channel according to the specified edge type. When the target edge arrives, the registered notification callback is triggered. Controlled by the pre-compiled switch `PWM_NOTIFICATION_SUPPORTED`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ChannelNumber | `Pwm_ChannelType` (uint8) | Yes | — | PWM logical channel ID |
| Notification | `Pwm_EdgeNotificationType` | Yes | — | Notification edge type: `PWM_FALLING_EDGE`(0x0) falling edge, `PWM_RISING_EDGE`(0x1) rising edge, `PWM_BOTH_EDGES`(0x2) both edges |

**【Return Value】**

None.

#### Pwm_GetVersionInfo

**【Function Prototype】**

```c
void Pwm_GetVersionInfo(Std_VersionInfoType *versioninfo);
```

**【Function Description】**

Returns the version information of the PWM driver module, including module ID, vendor ID, and version number. Controlled by the pre-compiled switch `PWM_VERSION_INFO_API`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| versioninfo | `Std_VersionInfoType *` | Yes | — | Output parameter, pointing to the variable that stores the version information |

**【Return Value】**

None (version information is returned through the `versioninfo` output parameter).

#### Pwm_StartUpdateWithDma

**【Function Prototype】**

```c
void Pwm_StartUpdateWithDma(Pwm_ChannelType ChannelNumber, Pwm_PeriodDutyCycleType *BufferPtr, uint32 Len);
```

**【Function Description】**

Starts DMA-based period/duty cycle updates for the specified PWM channel. The driver writes the period and duty cycle sequence in `BufferPtr` to the hardware sequentially via DMA, without requiring CPU intervention for each update. This is suitable for scenarios requiring high-frequency continuous waveform updates.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ChannelNumber | `Pwm_ChannelType` (uint8) | Yes | — | PWM logical channel ID |
| BufferPtr | `Pwm_PeriodDutyCycleType *` | Yes | — | Pointer to the period/duty cycle sequence buffer; the structure contains two fields, `Period`(uint32) and `DutyCycle`(uint32) |
| Len | `uint32` | Yes | — | Number of elements in the buffer |

**【Return Value】**

None.

#### Pwm_StopUpdateWithDma

**【Function Prototype】**

```c
void Pwm_StopUpdateWithDma(Pwm_ChannelType ChannelNumber);
```

**【Function Description】**

Stops DMA-based period/duty cycle updates for the specified PWM channel. Used in pair with `Pwm_StartUpdateWithDma`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ChannelNumber | `Pwm_ChannelType` (uint8) | Yes | — | PWM logical channel ID |

**【Return Value】**

None.

#### Pwm_SetSyncModePeriod

**【Function Prototype】**

```c
void Pwm_SetSyncModePeriod(uint8 ModuleId, uint32 Period);
```

**【Function Description】**

Sets the synchronous mode period of the specified PWM IP (instance). In synchronous mode, all channels of the same IP share this period, which is used for multi-channel synchronous output scenarios. Supported only on S100/S100P/S300/S600.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ModuleId | `uint8` | Yes | — | PWM hardware IP instance ID (S100: 0; S600: 0-2) |
| Period | `uint32` | Yes | — | Synchronous mode period value, with a granularity of the PWM peripheral clock period |

**【Return Value】**

None.

#### Pwm_SetSyncModeDutyCycle

**【Function Prototype】**

```c
void Pwm_SetSyncModeDutyCycle(uint8 ModuleId, uint32 DutyCycles[12]);
```

**【Function Description】**

Sets the synchronous mode duty cycle for each channel of the specified PWM IP. Each element in the array corresponds to one channel (12 in total), allowing individual duty cycle configuration for each channel during multi-channel synchronous output.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ModuleId | `uint8` | Yes | — | PWM hardware IP instance ID |
| DutyCycles | `uint32[12]` | Yes | — | Array of duty cycle values for 12 channels, each in the range `0x0000`(0%) ~ `0x8000`(100%) |

**【Return Value】**

None.

#### Pwm_SetSyncModePeriodAndDuty

**【Function Prototype】**

```c
void Pwm_SetSyncModePeriodAndDuty(uint8 ModuleId, Pwm_Lld_PeriodType Period, uint32 DutyCycles[12]);
```

**【Function Description】**

Sets the synchronous mode period and the duty cycle of each channel of the specified PWM IP simultaneously. Equivalent to calling `Pwm_SetSyncModePeriod` and `Pwm_SetSyncModeDutyCycle` in sequence, but guarantees atomic updates of period and duty cycle.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ModuleId | `uint8` | Yes | — | PWM hardware IP instance ID |
| Period | `Pwm_Lld_PeriodType` (uint32) | Yes | — | Synchronous mode period value |
| DutyCycles | `uint32[12]` | Yes | — | Array of duty cycle values for 12 channels |

**【Return Value】**

None.

#### Pwm_SetSyncModeToIdle

**【Function Prototype】**

```c
void Pwm_SetSyncModeToIdle(uint8 ModuleId);
```

**【Function Description】**

Sets the synchronous mode output of the specified PWM IP to the idle state. Used to restore all channels to Idle uniformly when stopping synchronous output.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ModuleId | `uint8` | Yes | — | PWM hardware IP instance ID |

**【Return Value】**

None.

## Debugging

- **Output verification**: Use `pwmtest <pwm_id> <通道> <周期> <占空比>` to output a waveform, and verify the period and duty cycle with an oscilloscope or logic analyzer.
- **Register check**: Use `pwmdumpregs <pwm_id> <通道>` to dump channel registers and verify configurations such as period, duty cycle, and interrupt/DMA masks.
- **Period conversion check**: Verify the conversion relationship between the period register value and the clock frequency (period = register value / clock source frequency).

## FAQ

<!-- TODO(Sx): pending collection -->
