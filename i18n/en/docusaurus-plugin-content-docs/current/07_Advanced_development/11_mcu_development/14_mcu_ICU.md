---
sidebar_position: 14
title: "ICU User Guide"
description: "Port configuration, ICU configuration, interrupt registration, and sample usage guide for MCU GPIO interrupts"
---

# ICU User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

ICU (Input Capture Unit) provides a software abstraction and unified management for hardware in the system that has input capture attributes. The hardware-layer IPs involve both PWM and GPIO; this document focuses on the configuration and implementation of GPIO interrupts.

- **Positioning**: Help users configure and use GPIO interrupts on the MCU.
- **Target audience**: Advanced customization developers who need to develop GPIO interrupt functionality on the MCU.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](01_basic_information.md).
- **Relationship with other modules**: Before using a GPIO interrupt, the Port module must first configure the target pin as GPIO; see [Port User Guide](12_mcu_port/01_user_manual.md).

## Hardware Support

<DocScope products="RDK S100">
- GPIO IO groups: 4 groups, namely GPIO0, GPIO1, GPIO2, and GPIO_AON
- Number of MCU domain pins: 88
- Number of AON domain pins: 18
</DocScope>
<DocScope products="RDK S600">
- GPIO IO groups: 5 groups, namely GPIO0, GPIO1, GPIO2, GPIO3, and GPIO_AON
- Number of MCU domain pins: 105
- Number of AON domain pins: 42
</DocScope>

Interrupt trigger modes supported by all pins include: rising edge, falling edge, both edges, and high/low level trigger.

### Interrupt Resources

<DocScope products="RDK S100">
| ISR Function | IRQ | IRQ Define           | Description |
| :----------- | :-- | :------------------- | :---------- |
| Gpio0_ExtIsr | 68  | MCUSYS_GPIO0_INTR    | GPIO Mode   |
| Gpio1_ExtIsr | 69  | MCUSYS_GPIO1_INTR    | GPIO Mode   |
| Gpio2_ExtIsr | 70  | MCUSYS_GPIO2_INTR    | GPIO Mode   |
| Gpio3_ExtIsr | 361 | AON_WAKEUP_GPIO_INTR | GPIO Mode   |
</DocScope>
<DocScope products="RDK S600">
| ISR Function | IRQ | IRQ Define        | Description |
| :----------- | :-- | :---------------- | :---------- |
| Gpio0_ExtIsr | 89  | MCUSYS_GPIO0_INTR | GPIO Mode   |
| Gpio1_ExtIsr | 90  | MCUSYS_GPIO1_INTR | GPIO Mode   |
| Gpio2_ExtIsr | 91  | MCUSYS_GPIO2_INTR | GPIO Mode   |
| Gpio3_ExtIsr | 92  | MCUSYS_GPIO3_INTR | GPIO Mode   |
| Gpio4_ExtIsr | 371 | AON_GPIO_INTR     | GPIO Mode   |
</DocScope>

## Software Architecture

The ICU driver uses a layered design: the application layer receives interrupts through callbacks, the ICU driver accesses GPIO/PWM hardware through the low-level LLD, and callbacks are registered by `GpioChannelNotification`.

```mermaid
flowchart LR
    App["Application layer callback"] --> Icu["ICU driver<br/>Icu.c"]
    Icu --> LLD["Low-level driver<br/>Icu_Lld.c / Icu_Lld_Gpio.c"]
    LLD --> Hw["GPIO / PWM hardware"]
    Icu --> Cfg["Configuration<br/>Icu_PBCfg.c"]
```

## Code Location

```bash
McalCdd/Icu/src/Icu.c              # ICU driver implementation
McalCdd/Icu/src/Icu_Lld.c          # Low-level driver implementation
McalCdd/Icu/src/Icu_Lld_Gpio.c     # GPIO interrupt registration and enable
McalCdd/Icu/inc/Icu.h              # ICU upper-layer interfaces
McalCdd/Icu/inc/Icu_Lld.h          # LLD interfaces
McalCdd/Icu/inc/Icu_Types.h        # Type definitions
McalCdd/Icu/inc/Icu_Lld_Gpio.h     # GPIO LLD interfaces
samples/Interrupt/src/gpio_Interrupt_test.c  # GPIO interrupt sample
```

Board-level configuration:

<DocScope products="RDK S100">
```bash
Config/McalCdd/gen_s100_sip_B_mcu1/Icu/src/Icu_PBCfg.c   # ICU configuration
Config/McalCdd/gen_s100_sip_B_mcu1/Port/src/Port_PBcfg.c # Pin function configuration
```
</DocScope>
<DocScope products="RDK S600">
```bash
Config/McalCdd/gen_s600_md_mcu1/Icu/src/Icu_PBCfg.c   # ICU configuration
Config/McalCdd/gen_s600_md_mcu1/Port/src/Port_PBcfg.c # Pin function configuration
```
</DocScope>

## GPIO Interrupt Configuration

### Configure the Target Pin as GPIO

Each Pin on the MCU supports at least one function, so before using a GPIO interrupt you must configure the Pin's function and attributes through the Port subsystem, that is, the pin redefinition process.

<DocScope products="RDK S100">
Taking `GPIO_MCU[20]` and `GPIO_MCU[21]` as examples, the functions of these two pins are as follows:

| FUNC0     | IO TYPE0 | FUNC1      | IO TYPE1 | FUNC2   | IO TYPE2 | FUNC3        | IO TYPE3 |
| :-------- | :------- | :--------- | :------- | :------ | :------- | :----------- | :------- |
| SPI3_CSN0 | O        | DEBUG_OUT5 | O        | TRC_CTL | O        | GPIO_MCU[20] | IO       |
| SPI3_CSN1 | IO       | PPS_IN0    | I        | TRC_CLK | O        | GPIO_MCU[21] | IO       |
</DocScope>
<DocScope products="RDK S600">
Taking `GPIO_MCU[52]` and `GPIO_MCU[53]` as examples, the functions of these two pins are as follows:

| FUNC0   | IO TYPE0 | FUNC1      | IO TYPE1 | FUNC2     | IO TYPE2 | FUNC3        | IO TYPE3 |
| :------ | :------- | :--------- | :------- | :-------- | :------- | :----------- | :------- |
| PWM4_IO | IO       | SPI11_MISO | I        | USS_PWM17 | IO       | GPIO_MCU[52] | IO       |
| PWM5_IO | IO       | SPI11_SCLK | O        | USS_PWM18 | IO       | GPIO_MCU[53] | IO       |
</DocScope>

Both pins need to be configured as FUNC3, i.e. GPIO mode. For an introduction to and usage of Port, see [Port User Guide](12_mcu_port/01_user_manual.md) and [Port Development Guide](12_mcu_port/02_development_manual.md).

<DocScope products="RDK S100">
```c
static const Port_Lld_PinConfigType Port_McuPinConfigs[PORT_MCU_MAX_NUM]=
{
    ...
    /* Pin Id,  Pin name,      IsUsed,        ModeChang,    SchmittTriger,  InputEnable,     IsUsedGpio,     DirChang,   PinMode,    Config Type,        Pull Type,   Drive Strength,       GpioDir,           GpioData*/
    {(uint8)20, "SPI3_CSN0", (boolean)TRUE, {(boolean)TRUE, (boolean)FALSE, (boolean)TRUE, (boolean)TRUE, (boolean)FALSE, GPIO, PORT_PIN_CONFIG_TYPE0, PORT_PULL_UP, PORT_DRIVE_DEFAULT, PORT_PIN_DIR_IN, PORT_PIN_LEVEL_LOW}},
    /* Pin Id,  Pin name,      IsUsed,        ModeChang,    SchmittTriger,  InputEnable,     IsUsedGpio,     DirChang,   PinMode,    Config Type,        Pull Type,   Drive Strength,       GpioDir,           GpioData*/
    {(uint8)21, "PWR_SHDN_N", (boolean)TRUE, {(boolean)TRUE, (boolean)FALSE, (boolean)TRUE, (boolean)TRUE, (boolean)FALSE, GPIO, PORT_PIN_CONFIG_TYPE0, PORT_PULL_UP, PORT_DRIVE_DEFAULT, PORT_PIN_DIR_IN, PORT_PIN_LEVEL_LOW}},
    ...
}
```
</DocScope>
<DocScope products="RDK S600">
```c
static const Port_Lld_PinConfigType Port_McuPinConfigs[PORT_MCU_MAX_NUM]=
{
    ...
    /* Pin Id,  Pin name,      IsUsed,        ModeChang,    SchmittTriger,  InputEnable,     IsUsedGpio,     DirChang,   PinMode,    Config Type,     Pull Type,   Drive Strength,       GpioDir,           GpioData*/
    {(uint8)52, "PWM4_IO", (boolean)TRUE, {(boolean)TRUE, (boolean)FALSE, (boolean)TRUE, (boolean)TRUE, (boolean)TRUE, GPIO, PORT_PIN_CONFIG_TYPE0, PORT_PULL_DOWN, PORT_DRIVE_DEFAULT, PORT_PIN_DIR_IN, PORT_PIN_LEVEL_LOW}},
    /* Pin Id,  Pin name,      IsUsed,        ModeChang,    SchmittTriger,  InputEnable,     IsUsedGpio,     DirChang,   PinMode,    Config Type,     Pull Type,   Drive Strength,       GpioDir,           GpioData*/
    {(uint8)53, "PWM5_IO", (boolean)TRUE, {(boolean)TRUE, (boolean)FALSE, (boolean)TRUE, (boolean)TRUE, (boolean)TRUE, GPIO, PORT_PIN_CONFIG_TYPE0, PORT_PULL_DOWN, PORT_DRIVE_DEFAULT, PORT_PIN_DIR_IN, PORT_PIN_LEVEL_LOW}},
    ...
}
```

:::info Note
The above shows the target state. In the board-level configuration, these two pins work in PWM mode by default (`PWM4_IO_FUNC0` / `PWM5_IO_FUNC0`, direction output). Before using GPIO interrupts, you must change `PinMode` to `GPIO` and adjust `GpioDir` and the pull-up/pull-down as needed, as shown in the example above.
:::
</DocScope>

### ICU Configuration

GPIO interrupt functionality is uniformly managed by ICU. Detailed pin attributes (such as interrupt type and callback function) must be configured through ICU. The source files involved are:

```text
McalCdd/Icu/src/Icu_Lld_Gpio.c
McalCdd/Icu/src/Icu_Lld.c
McalCdd/Icu/src/Icu.c
McalCdd/Icu/inc/Icu_Lld_Gpio.h
McalCdd/Icu/inc/Icu_Lld.h
McalCdd/Icu/inc/Icu_Types.h
McalCdd/Icu/inc/Icu.h
```

This is implemented by modifying structures such as `Icu_ConfigType`, `Icu_Lld_IpConfigType`, `Gpio_Icu_IpConfigType`, `Icu_Lld_ChannelConfigType`, `Icu_ChannelConfigType`, and `Gpio_Icu_ChannelConfigType`. Among them, `Gpio_Icu_ChannelConfigType` is the key structure, responsible for defining the interrupt callback function, trigger type, interrupt mask bits, and so on.

:::info Note
The following examples are taken from the board-level configuration `Icu_PBCfg.c` of this product.
<DocScope products="RDK S600">
Compared with RDK S100, `instanceNo` is `1`, and the callback function name prefix is `Icu_Gpio_Channel_1_*`.
</DocScope>
:::

#### Icu_ConfigType

```c
#define ICU_CONF_IPS_PB 1
#define ICU_CONF_CHS_PB 2

/** @brief Array of configured Icu channels */
const Icu_ConfigType Icu_Config = {
    /** @brief Number of configured Icu ips */
    .nNumInstances = ICU_CONF_IPS_PB,
    /** @brief Number of configured Icu channels */
    .NumChannels = ICU_CONF_CHS_PB,
    /** @brief Number of configured Icu channels */
    .Icu_ChannelConfigPtr = Icu_ChConfig_PB,
    /** @brief Pointer to array of Icu channels */
    .Icu_LldConfigPtr = Icu_Lld_IpConfig_PB,
};
```

| Parameter            | Description                               |
| :------------------- | :---------------------------------------- |
| nNumInstances        | Number of GPIO controller instances       |
| NumChannels          | Number of channels (or pins)              |
| Icu_ChannelConfigPtr | Pointer to the `Icu_ChannelConfigType` structure |
| Icu_LldConfigPtr     | Pointer to the `Icu_Lld_IpConfigType` structure |

#### Icu_Lld_IpConfigType

```c
#define ICU_CONF_IPS_PB 1

/** @brief Array of high level Icu channel Config Type*/
static Icu_Lld_IpConfigType Icu_Lld_IpConfig_PB[ICU_CONF_IPS_PB] = {
    /** @brief gpio module 0 */
    {
        /**< id of gpio icu module in the Icu configuration */
        .instanceNo = 0,
        /**< The IP type used. */
        .InstanceMode = ICU_GPIO_MODULE,
        /**< gpio IP configure type. */
        .GpioConfig = &Icu_Gpio_IpConfig_PB[0],
    },
};
```

| Parameter    | Description                                  |
| :----------- | :------------------------------------------- |
| instanceNo   | Controller instance (e.g. 0 indicates GPIO0) |
| InstanceMode | GPIO or PWM mode                             |
| GpioConfig   | Pointer to the `Icu_Lld_ChannelConfigType` structure |

#### Gpio_Icu_IpConfigType

```c
#define ICU_GPIO_CONF_MODS_PB 1

/** @brief Array of gpio Icu ip Config Type channels */
static Gpio_Icu_IpConfigType Icu_Gpio_IpConfig_PB[ICU_GPIO_CONF_MODS_PB] = {
    /** @brief gpio module 1 */
    {
        /**< Number of gpio channels in the Icu configuration */
        .NumChannels = 2,
        /**< The Instance index used for the configuration of channel */
        .instanceNo = 0,
        /**< id of gpio icu module in the Icu configuration */
        .ChannelsConfig = Icu_Gpio_ChannelConfig_PB[0],
    },
};
```

| Parameter      | Description                                   |
| :------------- | :-------------------------------------------- |
| NumChannels    | Number of channels                            |
| instanceNo     | Controller instance (e.g. 0 indicates GPIO0)  |
| ChannelsConfig | Pointer to the `Gpio_Icu_ChannelConfigType` structure |

#### Icu_ChannelConfigType

```c
#define ICU_CONF_CHS_PB 2

/** @brief Array of high level Icu channel Config Type*/
static Icu_ChannelConfigType Icu_ChConfig_PB[ICU_CONF_CHS_PB] = {
    /** @brief icu CH 0 */
    {
        /** Assigned ICU channel id*/
        .ChannelId = 0,
        /** @brief Pointer to the lld gpio channel pointer configuration, gpio 4 channel 0 */
        .Icu_LldChannelConfigPtr = &Icu_Lld_Gpio_ChannelConfig_PB[0][0],
    },
    /** @brief icu CH 1 */
    {
        /** Assigned ICU channel id*/
        .ChannelId = 1,
        /** @brief Pointer to the lld gpio channel pointer configuration, gpio 4 channel 1 */
        .Icu_LldChannelConfigPtr = &Icu_Lld_Gpio_ChannelConfig_PB[0][1],
    },
};
```

| Parameter               | Description                                 |
| :---------------------- | :------------------------------------------ |
| ChannelId               | Channel identifier                          |
| Icu_LldChannelConfigPtr | Pointer to the `Icu_Lld_ChannelConfigType` structure |

#### Icu_Lld_ChannelConfigType

```c
#define ICU_GPIO_CONF_MODS_PB 1

/** @brief Array of Gpio Channel ConfigType channels*/
static Icu_Lld_ChannelConfigType Icu_Lld_Gpio_ChannelConfig_PB[ICU_GPIO_CONF_MODS_PB][32] = {
    /** @brief gpio module 0 */
    {
        /** @brief gpio mod 0 channel 20 */
        {
            .ChannelMode = ICU_GPIO_MODULE,
            .instanceNo = 0,
            .gpioHwChannelConfig = &Icu_Gpio_ChannelConfig_PB[0][0],
        },
        /** @brief gpio mod 0 channel 21 */
        {
            .ChannelMode = ICU_GPIO_MODULE,
            .instanceNo = 0,
            .gpioHwChannelConfig = &Icu_Gpio_ChannelConfig_PB[0][1],
        },
    },
};
```

| Parameter           | Description                                   |
| :------------------ | :-------------------------------------------- |
| ChannelMode         | GPIO or PWM mode                              |
| instanceNo          | Controller instance (e.g. 0 indicates GPIO0)  |
| gpioHwChannelConfig | Pointer to the `Gpio_Icu_ChannelConfigType` structure |

#### Gpio_Icu_ChannelConfigType

<DocScope products="RDK S100">
```c
#define ICU_GPIO_CONF_MODS_PB 1

extern void Icu_Gpio_Channel_0_20_ISR(void);
extern void Icu_Gpio_Channel_0_21_ISR(void);

/** @brief Array of Gpio Channel ConfigType channels*/
static Gpio_Icu_ChannelConfigType Icu_Gpio_ChannelConfig_PB[ICU_GPIO_CONF_MODS_PB][32] = {
    /** @brief gpio module 0 */
    {
        /** @brief gpio mod 0 channel 20 */
        {
            /**< Assigned GPIO channel id*/
            .PinId = 20,
            /**< Assigned GPIO ip id*/
            .instanceNo = 1,
            /**< GPIO Default Start Edge */
            .DefaultStartEdge = GPIO_ICU_FALLING_EDGE,
            /**< Notification Enable.*/
            .NotificationEnable = TRUE,
            /**< The notification functions shall have no parameters and no return value.*/
            .GpioChannelNotification = Icu_Gpio_Channel_0_20_ISR,
            /**< The logic channel for which Callback is set. */
            .callbackParam = 20,
            /**< Interrupt Enable or Disable . */
            .IntEnable = TRUE,
            /**< Interrupt Mask or Umask . */
            .IntMask = FALSE,
        },
        /** @brief gpio mod 0 channel 21 */
        {
            /**< Assigned GPIO channel id*/
            .PinId = 21,
            /**< Assigned GPIO ip id*/
            .instanceNo = 0,
            /**< GPIO Default Start Edge */
            .DefaultStartEdge = GPIO_ICU_FALLING_EDGE,
            /**< Notification Enable.*/
            .NotificationEnable = TRUE,
            /**< The notification functions shall have no parameters and no return value.*/
            .GpioChannelNotification = Icu_Gpio_Channel_0_21_ISR,
            /**< The logic channel for which Callback is set. */
            .callbackParam = 21,
            /**< Interrupt Enable or Disable . */
            .IntEnable = TRUE,
            /**< Interrupt Mask or Umask . */
            .IntMask = FALSE,
        },
    },
};
```
</DocScope>
<DocScope products="RDK S600">
```c
#define ICU_GPIO_CONF_MODS_PB 1

extern void Icu_Gpio_Channel_1_20_ISR(void);
extern void Icu_Gpio_Channel_1_21_ISR(void);

/** @brief Array of Gpio Channel ConfigType channels*/
static Gpio_Icu_ChannelConfigType Icu_Gpio_ChannelConfig_PB[ICU_GPIO_CONF_MODS_PB][32] = {
    /** @brief gpio module 1 */
    {
        /** @brief gpio mod 1 channel 20 */
        {
            /**< Assigned GPIO channel id*/
            .PinId = 20,
            /**< Assigned GPIO ip id*/
            .instanceNo = 1,
            /**< GPIO Default Start Edge */
            .DefaultStartEdge = GPIO_ICU_BOTH_EDGES,
            /**< Notification Enable.*/
            .NotificationEnable = TRUE,
            /**< The notification functions shall have no parameters and no return value.*/
            .GpioChannelNotification = Icu_Gpio_Channel_1_20_ISR,
            /**< The logic channel for which Callback is set. */
            .callbackParam = 0,
            /**< Interrupt Enable or Disable . */
            .IntEnable = TRUE,
            /**< Interrupt Mask or Umask . */
            .IntMask = FALSE,
        },
        /** @brief gpio mod 1 channel 21 */
        {
            /**< Assigned GPIO channel id*/
            .PinId = 21,
            /**< Assigned GPIO ip id*/
            .instanceNo = 1,
            /**< GPIO Default Start Edge */
            .DefaultStartEdge = GPIO_ICU_BOTH_EDGES,
            /**< Notification Enable.*/
            .NotificationEnable = TRUE,
            /**< The notification functions shall have no parameters and no return value.*/
            .GpioChannelNotification = Icu_Gpio_Channel_1_21_ISR,
            /**< The logic channel for which Callback is set. */
            .callbackParam = 0,
            /**< Interrupt Enable or Disable . */
            .IntEnable = TRUE,
            /**< Interrupt Mask or Umask . */
            .IntMask = FALSE,
        },
    },
};
```
</DocScope>

| Parameter               | Description                                                                                        |
| :---------------------- | :------------------------------------------------------------------------------------------------- |
| PinId                   | Pin number (or channel number)                                                                     |
| instanceNo              | Controller instance. This field does not participate in driver logic; see the note below          |
| DefaultStartEdge        | Interrupt trigger mode: <br />1. Falling edge <br />2. Rising edge <br />3. Rising edge or falling edge <br />4. High level <br />5. Low level |
| NotificationEnable      | Whether to enable the callback                                                                     |
| GpioChannelNotification | Callback function pointer (no parameters, no return value)                                         |
| IntEnable               | Whether to enable the interrupt: `TRUE` enables the interrupt, `FALSE` disables the interrupt      |
| IntMask                 | Whether to mask the interrupt: `TRUE` masks the interrupt, `FALSE` does not mask the interrupt     |

:::info Note
`Gpio_Icu_ChannelConfigType.instanceNo` does not participate in driver logic. The controller instance actually used by the driver comes from `Gpio_Icu_IpConfigType.instanceNo` in the upper layer, which `Icu_Lld.c` takes as the `Instance` parameter and passes to `Gpio_Icu_Init`. When configuring this structure, the value of this field for each channel does not affect interrupt routing.
:::

Both `IntEnable` and `IntMask` are used for interrupt on/off control. The difference between them is:

- `IntEnable`: When it is `FALSE`, interrupt generation is fundamentally disabled, and the interrupt status register is not set.
- `IntMask`: When it is `TRUE`, only the reporting of the interrupt signal to the CPU is blocked, but the interrupt event still triggers and sets the status register.

Configuration recommendations:

- To enable interrupts: `IntEnable = TRUE` and `IntMask = FALSE`.
- To disable interrupts: `IntEnable = FALSE` and `IntMask = TRUE`.

The callback function is the final entry point after an interrupt is triggered. The complete flow is: interrupt function → ICU interrupt handler → callback function. `NotificationEnable` controls whether the callback function is executed; setting it to `FALSE` skips the callback, but does not affect interrupt generation or flag generation. To fully enable interrupts and callbacks, ensure `NotificationEnable = TRUE`, `IntEnable = TRUE`, `IntMask = FALSE`, and `GpioChannelNotification` points to a specific callback function. Callback function names should reflect their Instance and Channel.

<DocScope products="RDK S100">
The callback functions are defined in `samples/Interrupt/src/gpio_Interrupt_test.c`:

```c
/** GPIO_MCU[20] interrupt callback function */
void Icu_Gpio_Channel_0_20_ISR(void)
{
    TEST_INFO("Enter Icu_Gpio_Channel_0_20_ISR!!!\r\n");
    /** Add user code here */
}

/** GPIO_MCU[21] interrupt callback function */
void Icu_Gpio_Channel_0_21_ISR(void)
{
    TEST_INFO("Enter Icu_Gpio_Channel_0_21_ISR!!!\r\n");
    /** Add user code here */
}
```
</DocScope>
<DocScope products="RDK S600">
The callback functions are defined in `samples/Interrupt/src/gpio_Interrupt_test.c`:

```c
/** GPIO_MCU[52] interrupt callback function */
void Icu_Gpio_Channel_1_20_ISR(void)
{
    TEST_INFO("Enter Icu_Gpio_Channel_1_20_ISR!!!\r\n");
    /** Add user code here */
}

/** GPIO_MCU[53] interrupt callback function */
void Icu_Gpio_Channel_1_21_ISR(void)
{
    TEST_INFO("Enter Icu_Gpio_Channel_1_21_ISR!!!\r\n");
    /** Add user code here */
}
```
</DocScope>

> You only need to implement business logic in the callback function; you do not need to manually clear the interrupt flag, as the ICU driver performs this automatically.

### Interrupt Registration

Interrupt registration, priority configuration, and enable procedures are defined in `McalCdd/Icu/src/Icu_Lld_Gpio.c`. This file distinguishes product differences by `SOC_TYPE`:

```c
void Icu_Gpio_Interrupt_Init(uint8 Instance, uint8 priority)
{
    uint8 cmd = Instance;

    switch (cmd) {
    case 0:
        INT_SYS_InstallHandler(MCUSYS_GPIO0_INTR, Gpio0_ExtIsr, 0);
        INT_SYS_SetPriority(MCUSYS_GPIO0_INTR, priority);
        INT_SYS_EnableIRQ(MCUSYS_GPIO0_INTR);
        break;
    case 1:
        INT_SYS_InstallHandler(MCUSYS_GPIO1_INTR, Gpio1_ExtIsr, 0);
        INT_SYS_SetPriority(MCUSYS_GPIO1_INTR, priority);
        INT_SYS_EnableIRQ(MCUSYS_GPIO1_INTR);
        break;
    case 2:
        INT_SYS_InstallHandler(MCUSYS_GPIO2_INTR, Gpio2_ExtIsr, 0);
        INT_SYS_SetPriority(MCUSYS_GPIO2_INTR, priority);
        INT_SYS_EnableIRQ(MCUSYS_GPIO2_INTR);
        break;
#if ((SOC_TYPE == SOC_TYPE_S100) || (SOC_TYPE == SOC_TYPE_S100P))
    case 3:
        INT_SYS_InstallHandler(AON_WAKEUP_GPIO_INTR, Gpio3_ExtIsr, 0);
        INT_SYS_SetPriority(AON_WAKEUP_GPIO_INTR, priority);
        INT_SYS_EnableIRQ(AON_WAKEUP_GPIO_INTR);
        break;
#endif
#if ((SOC_TYPE == SOC_TYPE_S600) || (SOC_TYPE == SOC_TYPE_S300))
    case 3:
        INT_SYS_InstallHandler(MCUSYS_GPIO3_INTR, Gpio3_ExtIsr, 0);
        INT_SYS_SetPriority(MCUSYS_GPIO3_INTR, priority);
        INT_SYS_EnableIRQ(MCUSYS_GPIO3_INTR);
        break;
    case 4:
        INT_SYS_InstallHandler(AON_GPIO_INTR, Gpio4_ExtIsr, 0);
        INT_SYS_SetPriority(AON_WAKEUP_GPIO_INTR, priority);
        INT_SYS_EnableIRQ(AON_WAKEUP_GPIO_INTR);
        break;
#endif
    default:
        break;
    }
}
```

```c
void Icu_Gpio_Interrupt_DeInit(uint8 Instance)
{
    uint8 cmd = Instance;

    switch (cmd) {
    case 0:
        INT_SYS_DisableIRQ(MCUSYS_GPIO0_INTR);
        break;
    case 1:
        INT_SYS_DisableIRQ(MCUSYS_GPIO1_INTR);
        break;
    case 2:
        INT_SYS_DisableIRQ(MCUSYS_GPIO2_INTR);
        break;
#if ((SOC_TYPE == SOC_TYPE_S100) || (SOC_TYPE == SOC_TYPE_S100P))
    case 3:
        INT_SYS_DisableIRQ(AON_WAKEUP_GPIO_INTR);
        break;
#endif
#if ((SOC_TYPE == SOC_TYPE_S600) || (SOC_TYPE == SOC_TYPE_S300))
    case 3:
        INT_SYS_DisableIRQ(MCUSYS_GPIO3_INTR);
        break;
    case 4:
        INT_SYS_DisableIRQ(AON_WAKEUP_GPIO_INTR);
        break;
#endif
    default:
        break;
    }
}
```

Users only need to call `Icu_Gpio_Interrupt_Init` and `Icu_Gpio_Interrupt_DeInit` to enable and disable interrupts. For usage, refer to `samples/Interrupt/src/gpio_Interrupt_test.c`.

<DocScope products="RDK S100">
```c
/** init interrupt */
Icu_Gpio_Interrupt_Init(0, 30);

/** deinit interrupt */
Icu_Gpio_Interrupt_DeInit(0);
```
</DocScope>
<DocScope products="RDK S600">
```c
/** init interrupt */
Icu_Gpio_Interrupt_Init(1, 30);

/** deinit interrupt */
Icu_Gpio_Interrupt_DeInit(1);
```
</DocScope>

## GPIO Interrupt Sample

Initialize the GPIO interrupt on the MCU1 serial port:

```bash
D-Robotics:/$ gpio_interrupt on
[0975.377836 0]INFO: Start gpio_interrupt test...
```

Connect one end of a jumper wire to the two GPIO pins shown in the figure below, and the other end to ground.

<DocScope products="RDK S100">
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/gpio_interrupt.png" alt="GPIO Wiring Diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

If the serial port prints the following, the GPIO interrupt was triggered successfully:

```bash
# GPIO_MCU[20] callback function 0-instanceNo, 20-PinId
[0667.710363 0]INFO: Enter Icu_Gpio_Channel_0_20_ISR!!!

# GPIO_MCU[21] callback function 0-instanceNo, 21-PinId
[0593.171002 0]INFO: Enter Icu_Gpio_Channel_0_21_ISR!!!
```
</DocScope>
<DocScope products="RDK S600">
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/02_S600/gpio_interrupt.png" alt="GPIO Wiring Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

If the serial port prints the following, the GPIO interrupt was triggered successfully:

```bash
# GPIO_MCU[52] callback function 1-instanceNo, 20-PinId
[0667.710363 0]INFO: Enter Icu_Gpio_Channel_1_20_ISR!!!

# GPIO_MCU[53] callback function 1-instanceNo, 21-PinId
[0593.171002 0]INFO: Enter Icu_Gpio_Channel_1_21_ISR!!!
```
</DocScope>

Disable the GPIO interrupt as follows:

```bash
D-Robotics:/$ gpio_interrupt off
[0673.558143 0]INFO: Stop gpio_interrupt test
```

## Application Programming Interfaces

The `Channel` parameter in this section is the ICU logical channel number, taken from `Icu_ChannelConfigType`'s `ChannelId`. For `Icu_Gpio_Interrupt_Init` / `Icu_Gpio_Interrupt_DeInit` used for interrupt registration, see [Interrupt Registration](#interrupt-registration).

### Icu_Init

**Function Prototype**

`void Icu_Init(const Icu_ConfigType *ConfigPtr)`

**Description**

Initialize the ICU driver, loading controller instances and channels according to the configuration structure. This is a prerequisite for calling other ICU APIs.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ConfigPtr | const Icu_ConfigType * | Yes | None | Pointer to the ICU configuration structure |

**Return Value**

None

### Icu_DeInit

**Function Prototype**

`void Icu_DeInit(void)`

**Description**

Deinitialize the ICU module and release the loaded configuration.

**Parameters**

None

**Return Value**

None

### Icu_SetActivationCondition

**Function Prototype**

`void Icu_SetActivationCondition(Icu_ChannelType Channel, Icu_ActivationType Activation)`

**Description**

Set the interrupt trigger edge for the specified channel. Used to dynamically change the trigger mode at runtime, replacing `DefaultStartEdge` in the configuration structure.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | Icu_ChannelType | Yes | None | ICU logical channel number |
| Activation | Icu_ActivationType | Yes | None | Trigger mode; values are described below |

`Activation` values (`Icu_Types.h`):

| Value | Description |
|---|---|
| `ICU_RISING_EDGE` | Rising edge trigger |
| `ICU_FALLING_EDGE` | Falling edge trigger |
| `ICU_BOTH_EDGES` | Both edges trigger |
| `ICU_BOTH_EDGES_HIGH` | High-level pulse (rising edge followed by falling edge) |
| `ICU_BOTH_EDGES_LOW` | Low-level pulse (falling edge followed by rising edge) |

**Return Value**

None

### Icu_EnableNotification

**Function Prototype**

`void Icu_EnableNotification(Icu_ChannelType Channel)`

**Description**

Enable the notification (callback) function of the specified channel. Corresponds to `NotificationEnable` in the configuration structure and is used to restore callbacks at runtime.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | Icu_ChannelType | Yes | None | ICU logical channel number |

**Return Value**

None

### Icu_DisableNotification

**Function Prototype**

`void Icu_DisableNotification(Icu_ChannelType Channel)`

**Description**

Disable the notification (callback) function of the specified channel. After disabling, interrupts can still be generated and set flags, but the callback is not executed.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | Icu_ChannelType | Yes | None | ICU logical channel number |

**Return Value**

None

### Icu_EnableEdgeDetection

**Function Prototype**

`void Icu_EnableEdgeDetection(Icu_ChannelType Channel)`

**Description**

Enable edge detection for the specified channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | Icu_ChannelType | Yes | None | ICU logical channel number |

**Return Value**

None

### Icu_DisableEdgeDetection

**Function Prototype**

`void Icu_DisableEdgeDetection(Icu_ChannelType Channel)`

**Description**

Disable edge detection for the specified channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | Icu_ChannelType | Yes | None | ICU logical channel number |

**Return Value**

None

### Icu_EnableEdgeCount

**Function Prototype**

`void Icu_EnableEdgeCount(Icu_ChannelType Channel)`

**Description**

Enable edge counting for the specified channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | Icu_ChannelType | Yes | None | ICU logical channel number |

**Return Value**

None

### Icu_DisableEdgeCount

**Function Prototype**

`void Icu_DisableEdgeCount(Icu_ChannelType Channel)`

**Description**

Disable edge counting for the specified channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | Icu_ChannelType | Yes | None | ICU logical channel number |

**Return Value**

None

### Icu_ResetEdgeCount

**Function Prototype**

`void Icu_ResetEdgeCount(Icu_ChannelType Channel)`

**Description**

Clear the counted edge value for the specified channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | Icu_ChannelType | Yes | None | ICU logical channel number |

**Return Value**

None

## Debugging

- **Interrupt self-test**: Trigger a GPIO interrupt and verify whether the callback log (in the form `INFO: Enter Icu_Gpio_Channel_x_xx_ISR!!!`) is printed.
- **Configuration check**: To fully enable interrupts and callbacks, `NotificationEnable = TRUE`, `IntEnable = TRUE`, `IntMask = FALSE`, and `GpioChannelNotification` must point to the callback function.
- **Interrupt number check**: Verify the interrupt number and entry function bound to the target pin. For interrupt numbers, see [Interrupt Resources](#interrupt-resources).

## FAQ

### GPIO interrupts do not generate callbacks

**Symptom**: After triggering a GPIO level change, the serial port does not print the log in the callback function.

**Cause**: The interrupt and callback enable configuration is incomplete; `NotificationEnable`, `IntEnable`, `IntMask`, or `GpioChannelNotification` is not configured as required.

**Solution**: Ensure `NotificationEnable = TRUE`, `IntEnable = TRUE`, `IntMask = FALSE`, and `GpioChannelNotification` points to a specific callback function.

<!-- TODO(Sx): pending collection (add item 2) -->
