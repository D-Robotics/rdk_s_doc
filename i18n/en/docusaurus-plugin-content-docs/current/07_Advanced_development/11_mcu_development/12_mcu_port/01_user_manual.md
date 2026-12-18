---
sidebar_position: 1
title: "Port User Guide"
description: "PIN function configuration and GPIO operation interfaces of the MCU Port subsystem, including the PIN index, PIN name, and GPIO number reference tables"
---

# Port User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

The Port subsystem is the subsystem on the MCU that configures the functions and attributes of PINs.

- **Positioning**: Use the Port_Func module to initialize the functions of PINs or operate GPIO.
- **Target audience**: Advanced customization developers who need to configure MCU PIN multiplexing or operate GPIO.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](../01_basic_information.md).
- **Relationship with other modules**: Peripherals such as UART, SPI, I2C, PWM, and CAN must configure PIN functions via Port before use.

The Port subsystem provides the Port_Func module (user interface) and the low-level Port module (LLD/PinCtrl). The default peripheral PIN configuration is recorded in `McalCdd/Port/inc/Port_Func.h`, in the `PinFunctions` enumeration.

## Software Architecture

```mermaid
flowchart LR
    App["Application layer"] --> Func["Port_Func module<br/>pin function configuration / GPIO"]
    Func --> Port["Port module<br/>PinCtrl / LLD"]
    Port --> Cfg["PIN initial state<br/>Port_PBcfg"]
```

## Code Location

```bash
# Driver source code:
McalCdd/Port/inc/Port.h                      # Public interface of the Port module
McalCdd/Port/inc/Port_Func.h                 # Port_Func module interface and default peripheral PIN configuration (PinFunctions enumeration)
McalCdd/Port/inc/Port_Lld.h                  # Low-level hardware operation function declarations
McalCdd/Port/inc/Port_Private.h              # Private structures, macros, and function declarations
McalCdd/Port/src/Port.c                      # Port module implementation
McalCdd/Port/src/Port_Func.c                 # Port_Func module implementation
McalCdd/Port/src/Port_Lld.c                  # Low-level hardware operation implementation, directly configuring registers
McalCdd/Port/src/Port_Private.c              # Private function implementation
McalCdd/Common/Register/inc/Port_Register.h  # Register address and bit field definitions
Platform/Schm/SchM_Port.h                    # Access permissions and resource protection

# Board configuration source code (see the description of gen_xxxx below):
Config/McalCdd/gen_xxxx/Port/inc/Port_Cfg.h
Config/McalCdd/gen_xxxx/Port/inc/Port_FuncCfg.h
Config/McalCdd/gen_xxxx/Port/inc/Port_PBcfg.h
Config/McalCdd/gen_xxxx/Port/src/Port_FuncCfg.c
Config/McalCdd/gen_xxxx/Port/src/Port_PBcfg.c
```

<DocScope products="RDK S100">
In the above, `gen_xxxx` is `gen_s100_sip_B_mcu1` (MCU1 side) or `gen_s100_sip_B` (MCU0 side).
</DocScope>
<DocScope products="RDK S600">
In the above, `gen_xxxx` is `gen_s600_md_mcu1` (MCU1 side) or `gen_s600_md` (MCU0 side).
</DocScope>

Sample code:

```bash
samples/Spi/src/Spi_sample.c     # SPI sample; Spi_common.c calls Port_SetFunctionPins to configure PIN functions
samples/Gpio/src/Gpio_sample.c   # GPIO operation sample; calls Port_GpioDirectionOutput and other interfaces
```

## List of PIN Names Corresponding to PIN Numbers in the Port_Func Module{#pin_list}
The meanings of the columns in the following table are as follows:
    - PIN Index: **PIN index used in the Port submodule**, i.e. for interfaces such as `Port_SetGpioByIndex`, the `PinIdx` argument;
    - PIN Name: The name of the PIN;
    - GPIO Number: The channel number of the GPIO in its controller, used to determine the register bit corresponding to that GPIO;

:::info Note
- The PIN index is the **global index in the Port submodule**, i.e. for interfaces such as `Port_SetGpioByIndex`, the `PinIdx` argument. It is arranged consecutively with the MCU domain first and the AON domain after: the MCU domain occupies the first `S100_PORT_MCU_PIN_NUM` entries, and the AON domain index = domain-local index + `S100_PORT_MCU_PIN_NUM`.
- **GPIO numbers and PIN indices are not the same numbering scheme**. GPIO numbers are assigned consecutively only to actually available GPIOs, skipping pins that cannot be used as GPIO, so they differ from PIN indices starting from some position. The Port layer converts between the two using `Port_Lld_GpioPinMap`. The argument passed when calling interfaces is always the **PIN index**.
- `Reserved` rows in the table indicate that there is no available GPIO at that PIN index (`N/A`).
:::

<DocScope products="RDK S100">
| PIN Index | PIN Name      | GPIO Number       |
|-------|---------------|--------------|
| 0     | FUSA_ERR0     | GPIO_MCU[0]  |
| 1     | FUSA_ERR1     | GPIO_MCU[1]  |
| 2     | PPS_INOUT     | GPIO_MCU[2]  |
| 3     | LIN1_TXD      | GPIO_MCU[3]  |
| 4     | LIN2_TXD      | GPIO_MCU[4]  |
| 5     | CAN0_TX       | GPIO_MCU[5]  |
| 6     | CAN1_TX       | GPIO_MCU[6]  |
| 7     | CAN2_TX       | GPIO_MCU[7]  |
| 8     | CAN3_TX       | GPIO_MCU[8]  |
| 9     | CAN4_TX       | GPIO_MCU[9]  |
| 10    | CAN5_TX       | GPIO_MCU[10] |
| 11    | CAN6_TX       | GPIO_MCU[11] |
| 12    | CAN7_TX       | GPIO_MCU[12] |
| 13    | CAN8_TX       | GPIO_MCU[13] |
| 14    | CAN9_TX       | GPIO_MCU[14] |
| 15    | SPI2_CSN1     | GPIO_MCU[15] |
| 16    | SPI2_CSN0     | GPIO_MCU[16] |
| 17    | SPI2_MOSI     | GPIO_MCU[17] |
| 18    | SPI2_MISO     | GPIO_MCU[18] |
| 19    | SPI2_SCLK     | GPIO_MCU[19] |
| 20    | SPI3_CSN0     | GPIO_MCU[20] |
| 21    | SPI3_CSN1     | GPIO_MCU[21] |
| 22    | SPI3_MOSI     | GPIO_MCU[22] |
| 23    | SPI3_MISO     | GPIO_MCU[23] |
| 24    | SPI3_SCLK     | GPIO_MCU[24] |
| 25    | SPI4_CSN0     | GPIO_MCU[25] |
| 26    | SPI4_CSN1     | GPIO_MCU[26] |
| 27    | SPI4_MOSI     | GPIO_MCU[27] |
| 28    | SPI4_MISO     | GPIO_MCU[28] |
| 29    | SPI4_SCLK     | GPIO_MCU[29] |
| 30    | SPI5_CSN0     | GPIO_MCU[30] |
| 31    | SPI5_CSN1     | GPIO_MCU[31] |
| 32    | SPI5_MOSI     | GPIO_MCU[32] |
| 33    | SPI5_MISO     | GPIO_MCU[33] |
| 34    | SPI5_SCLK     | GPIO_MCU[34] |
| 35    | SPI6_CSN0     | GPIO_MCU[35] |
| 36    | SPI6_CSN1     | GPIO_MCU[36] |
| 37    | SPI6_MOSI     | GPIO_MCU[37] |
| 38    | SPI6_MISO     | GPIO_MCU[38] |
| 39    | SPI6_SCLK     | GPIO_MCU[39] |
| 40    | XSPI_MOSI_IO0 | GPIO_MCU[40] |
| 41    | XSPI_MISO_IO1 | GPIO_MCU[41] |
| 42    | XSPI_WP_IO2   | GPIO_MCU[42] |
| 43    | XSPI_HOLD_IO3 | GPIO_MCU[43] |
| 44    | XSPI_OCT_IO4  | GPIO_MCU[44] |
| 45    | XSPI_OCT_IO5  | GPIO_MCU[45] |
| 46    | XSPI_OCT_IO6  | GPIO_MCU[46] |
| 47    | XSPI_OCT_IO7  | GPIO_MCU[47] |
| 48    | XSPI_SCLK     | GPIO_MCU[48] |
| 49    | XSPI_SCLK_INV | GPIO_MCU[49] |
| 50    | XSPI_DQS      | GPIO_MCU[50] |
| 51    | EMAC_TX_CLK   | GPIO_MCU[51] |
| 52    | EMAC_TX_EN    | GPIO_MCU[52] |
| 53    | EMAC_TX_D3    | GPIO_MCU[53] |
| 54    | EMAC_TX_D2    | GPIO_MCU[54] |
| 55    | EMAC_TX_D1    | GPIO_MCU[55] |
| 56    | EMAC_TX_D0    | GPIO_MCU[56] |
| 57    | EMAC_RX_CLK   | GPIO_MCU[57] |
| 58    | EMAC_RX_DV    | GPIO_MCU[58] |
| 59    | EMAC_RX_D3    | GPIO_MCU[59] |
| 60    | EMAC_RX_D2    | GPIO_MCU[60] |
| 61    | EMAC_RX_D1    | GPIO_MCU[61] |
| 62    | EMAC_RX_D0    | GPIO_MCU[62] |
| 63    | XSPI_CSN      | GPIO_MCU[63] |
| 64    | XSPI_RST_N    | GPIO_MCU[64] |
| 65    | XSPI_ECC_FAIL | GPIO_MCU[65] |
| 66    | XSPI_HYP_INT  | GPIO_MCU[66] |
| 67    | BIFSPI_CSN    | GPIO_MCU[67] |
| 68    | BIFSPI_SCLK   | GPIO_MCU[68] |
| 69    | BIFSPI_MOSI   | GPIO_MCU[69] |
| 70    | BIFSPI_MISO   | GPIO_MCU[70] |
| 71    | PMIC_ERR0     | GPIO_MCU[71] |
| 72    | JTG_TCK       | GPIO_MCU[72] |
| 73    | JTG_TRSTN     | GPIO_MCU[73] |
| 74    | JTG_TMS       | GPIO_MCU[74] |
| 75    | JTG_TDI       | GPIO_MCU[75] |
| 76    | JTG_TDO       | GPIO_MCU[76] |
| 77    | EMAC_MDC      | GPIO_MCU[77] |
| 78    | EMAC_MDIO     | GPIO_MCU[78] |
| 79    | Reserved      | N/A          |
| 80    | I2C6_SCL      | GPIO_MCU[79] |
| 81    | I2C6_SDA      | GPIO_MCU[80] |
| 82    | I2C7_SCL      | GPIO_MCU[81] |
| 83    | I2C7_SDA      | GPIO_MCU[82] |
| 84    | I2C8_SCL      | GPIO_MCU[83] |
| 85    | I2C8_SDA      | GPIO_MCU[84] |
| 86    | PWM0_IO       | GPIO_MCU[85] |
| 87    | PWM1_IO       | GPIO_MCU[86] |
| 88    | CAN0_RX       | GPIO_AON[0]  |
| 89    | CAN1_RX       | GPIO_AON[1]  |
| 90    | CAN2_RX       | GPIO_AON[2]  |
| 91    | CAN3_RX       | GPIO_AON[3]  |
| 92    | CAN4_RX       | GPIO_AON[4]  |
| 93    | CAN5_RX       | GPIO_AON[5]  |
| 94    | CAN6_RX       | GPIO_AON[6]  |
| 95    | CAN7_RX       | GPIO_AON[7]  |
| 96    | CAN8_RX       | GPIO_AON[8]  |
| 97    | CAN9_RX       | GPIO_AON[9]  |
| 98    | LIN1_RXD      | GPIO_AON[10] |
| 99    | LIN2_RXD      | GPIO_AON[11] |
| 100   | Reserved      | N/A          |
| 101   | Reserved      | N/A          |
| 102   | Reserved      | N/A          |
| 103   | Reserved      | N/A          |
| 104   | Reserved      | N/A          |
| 105   | WAKEUP_IO     | GPIO_AON[12] |
</DocScope>
<DocScope products="RDK S600">
| PIN Index | PIN Name               | GPIO Number       |
|-------|------------------------|--------------|
| 0     | PPS_IN0                | GPIO_MCU[0]  |
| 1     | PPS_INOUT              | GPIO_MCU[1]  |
| 2     | PPS_IN1                | GPIO_MCU[2]  |
| 3     | LIN0_TXD               | GPIO_MCU[3]  |
| 4     | CAN1_TX                | GPIO_MCU[4]  |
| 5     | CAN2_TX                | GPIO_MCU[5]  |
| 6     | CAN3_TX                | GPIO_MCU[6]  |
| 7     | CAN4_TX                | GPIO_MCU[7]  |
| 8     | CAN5_TX                | GPIO_MCU[8]  |
| 9     | CAN6_TX                | GPIO_MCU[9]  |
| 10    | CAN7_TX                | GPIO_MCU[10] |
| 11    | CAN0_TX                | GPIO_MCU[11] |
| 12    | LIN1_TXD               | GPIO_MCU[12] |
| 13    | LIN2_TXD               | GPIO_MCU[13] |
| 14    | LIN3_TXD               | GPIO_MCU[14] |
| 15    | CAN10_TX               | GPIO_MCU[15] |
| 16    | CAN11_TX               | GPIO_MCU[16] |
| 17    | CAN12_TX               | GPIO_MCU[17] |
| 18    | CAN13_TX               | GPIO_MCU[18] |
| 19    | CAN14_TX               | GPIO_MCU[19] |
| 20    | CAN15_TX               | GPIO_MCU[20] |
| 21    | SPI13_MISO             | GPIO_MCU[21] |
| 22    | SPI13_SCLK             | GPIO_MCU[22] |
| 23    | LIN6_TXD               | GPIO_MCU[23] |
| 24    | LIN6_RXD               | GPIO_MCU[24] |
| 25    | LIN7_TXD               | GPIO_MCU[25] |
| 26    | LIN7_RXD               | GPIO_MCU[26] |
| 27    | CAN8_TX                | GPIO_MCU[27] |
| 28    | CAN9_TX                | GPIO_MCU[28] |
| 29    | SPI6_CSN0              | GPIO_MCU[29] |
| 30    | SPI6_MOSI              | GPIO_MCU[30] |
| 31    | SPI6_MISO              | GPIO_MCU[31] |
| 32    | SPI6_SCLK              | GPIO_MCU[32] |
| 33    | LIN4_TXD               | GPIO_MCU[33] |
| 34    | LIN4_RXD               | GPIO_MCU[34] |
| 35    | LIN5_TXD               | GPIO_MCU[35] |
| 36    | LIN5_RXD               | GPIO_MCU[36] |
| 37    | SPI13_CSN1             | GPIO_MCU[37] |
| 38    | SPI13_CSN0             | GPIO_MCU[38] |
| 39    | SPI13_MOSI             | GPIO_MCU[39] |
| 40    | PWM6_IO                | GPIO_MCU[40] |
| 41    | SPI4_CSN0              | GPIO_MCU[41] |
| 42    | SPI4_CSN1              | GPIO_MCU[42] |
| 43    | SPI4_MOSI              | GPIO_MCU[43] |
| 44    | SPI4_MISO              | GPIO_MCU[44] |
| 45    | SPI4_SCLK              | GPIO_MCU[45] |
| 46    | HSM_UART_RXD           | GPIO_MCU[46] |
| 47    | HSM_UART_TXD           | GPIO_MCU[47] |
| 48    | PWM0_IO                | GPIO_MCU[48] |
| 49    | PWM1_IO                | GPIO_MCU[49] |
| 50    | PWM2_IO                | GPIO_MCU[50] |
| 51    | PWM3_IO                | GPIO_MCU[51] |
| 52    | PWM4_IO                | GPIO_MCU[52] |
| 53    | PWM5_IO                | GPIO_MCU[53] |
| 54    | BIFSPI_CSN             | GPIO_MCU[54] |
| 55    | BIFSPI_SCLK            | GPIO_MCU[55] |
| 56    | BIFSPI_MOSI            | GPIO_MCU[56] |
| 57    | BIFSPI_MISO            | GPIO_MCU[57] |
| 58    | PMIC_ERR0              | GPIO_MCU[58] |
| 59    | PMIC_ERR1              | GPIO_MCU[59] |
| 60    | PMIC_ERR2              | GPIO_MCU[60] |
| 61    | PMIC_ERR3              | GPIO_MCU[61] |
| 62    | PMIC_ERR4              | GPIO_MCU[62] |
| 63    | PMIC_ERR5              | GPIO_MCU[63] |
| 64    | PMIC_ERR6              | GPIO_MCU[64] |
| 65    | I2C10_SCL              | GPIO_MCU[65] |
| 66    | I2C10_SDA              | GPIO_MCU[66] |
| 67    | I2C11_SCL              | GPIO_MCU[67] |
| 68    | I2C11_SDA              | GPIO_MCU[68] |
| 69    | I2C12_SCL              | GPIO_MCU[69] |
| 70    | I2C12_SDA              | GPIO_MCU[70] |
| 71    | I2C13_SCL              | GPIO_MCU[71] |
| 72    | I2C13_SDA              | GPIO_MCU[72] |
| 73    | I2C14_SCL              | GPIO_MCU[73] |
| 74    | I2C14_SDA              | GPIO_MCU[74] |
| 75    | XSPI_CSN               | GPIO_MCU[75] |
| 76    | XSPI_RST_N             | GPIO_MCU[76] |
| 77    | XSPI_ECC_FAIL          | GPIO_MCU[77] |
| 78    | DDR_PWROK              | GPIO_MCU[78] |
| 79    | EMAC_MDC               | GPIO_MCU[79] |
| 80    | EMAC_MDIO              | GPIO_MCU[80] |
| 81    | Reserved               | N/A          |
| 82    | EMAC_TX_CLK            | GPIO_MCU[81] |
| 83    | EMAC_TX_EN             | GPIO_MCU[82] |
| 84    | EMAC_TX_D3             | GPIO_MCU[83] |
| 85    | EMAC_TX_D2             | GPIO_MCU[84] |
| 86    | EMAC_TX_D1             | GPIO_MCU[85] |
| 87    | EMAC_TX_D0             | GPIO_MCU[86] |
| 88    | EMAC_RX_CLK            | GPIO_MCU[87] |
| 89    | EMAC_RX_DV             | GPIO_MCU[88] |
| 90    | EMAC_RX_D3             | GPIO_MCU[89] |
| 91    | EMAC_RX_D2             | GPIO_MCU[90] |
| 92    | EMAC_RX_D1             | GPIO_MCU[91] |
| 93    | EMAC_RX_D0             | GPIO_MCU[92] |
| 94    | XSPI_SCLK              | GPIO_MCU[93] |
| 95    | XSPI_SCLK_INV          | GPIO_MCU[94] |
| 96    | XSPI_DQS               | GPIO_MCU[95] |
| 97    | XSPI_MOSI_IO0          | GPIO_MCU[96] |
| 98    | XSPI_MISO_IO1          | GPIO_MCU[97] |
| 99    | XSPI_WP_IO2            | GPIO_MCU[98] |
| 100   | XSPI_HOLD_IO3          | GPIO_MCU[99] |
| 101   | XSPI_OCT_IO4           | GPIO_MCU[100] |
| 102   | XSPI_OCT_IO5           | GPIO_MCU[101] |
| 103   | XSPI_OCT_IO6           | GPIO_MCU[102] |
| 104   | XSPI_OCT_IO7           | GPIO_MCU[103] |
| 105   | WAKEUP_IO0             | GPIO_AON[0]  |
| 106   | WAKEUP_IO1             | GPIO_AON[1]  |
| 107   | WAKEUP_IO2             | GPIO_AON[2]  |
| 108   | WAKEUP_IO3             | GPIO_AON[3]  |
| 109   | WAKEUP_IO4             | GPIO_AON[4]  |
| 110   | CAN8_RX                | GPIO_AON[5]  |
| 111   | CAN9_RX                | GPIO_AON[6]  |
| 112   | CAN10_RX               | GPIO_AON[7]  |
| 113   | CAN11_RX               | GPIO_AON[8]  |
| 114   | CAN12_RX               | GPIO_AON[9]  |
| 115   | CAN13_RX               | GPIO_AON[10] |
| 116   | CAN14_RX               | GPIO_AON[11] |
| 117   | CAN15_RX               | GPIO_AON[12] |
| 118   | SPI8_CSN0              | GPIO_AON[13] |
| 119   | SPI8_SCLK              | GPIO_AON[14] |
| 120   | SPI8_MOSI              | GPIO_AON[15] |
| 121   | SPI8_MISO              | GPIO_AON[16] |
| 122   | LIN0_RXD               | GPIO_AON[17] |
| 123   | LIN1_RXD               | GPIO_AON[18] |
| 124   | LIN2_RXD               | GPIO_AON[19] |
| 125   | LIN3_RXD               | GPIO_AON[20] |
| 126   | Reserved               | N/A          |
| 127   | Reserved               | N/A          |
| 128   | Reserved               | N/A          |
| 129   | Reserved               | N/A          |
| 130   | CAN0_RX                | GPIO_AON[21] |
| 131   | CAN1_RX                | GPIO_AON[22] |
| 132   | CAN2_RX                | GPIO_AON[23] |
| 133   | CAN3_RX                | GPIO_AON[24] |
| 134   | Reserved               | N/A          |
| 135   | Reserved               | N/A          |
| 136   | Reserved               | N/A          |
| 137   | Reserved               | N/A          |
| 138   | Reserved               | N/A          |
| 139   | Reserved               | N/A          |
| 140   | Reserved               | N/A          |
| 141   | CAN4_RX                | GPIO_AON[25] |
| 142   | CAN5_RX                | GPIO_AON[26] |
| 143   | CAN6_RX                | GPIO_AON[27] |
| 144   | CAN7_RX                | GPIO_AON[28] |
| 145   | Reserved               | N/A          |
| 146   | Reserved               | N/A          |
</DocScope>


## Port_Func Module
The Port_Func module is used to initialize the configuration of all PINs under a functional module or perform GPIO operations for that module.

### Configure PIN Functions
#### Code Example
For usage examples, refer to `samples/Spi/src/Spi_common.c` and its `spi_gpio_pinmux()`. The basic usage logic is as follows:
```c
...
#include <Port_Func.h>

...

	/* Configure Pin for SPI5 */
	Port_SetFunctionPins(PORT_FUNC_SPI5);

...
```

#### Default Peripheral Configuration
The default peripheral PIN configuration is recorded in the `McalCdd/Port/inc/Port_Func.h` file, defined by an enum type:
<DocScope products="RDK S100">
```c
...

typedef enum PinFunctions {
    PORT_FUNC_UART4,
    PORT_FUNC_UART5,
    PORT_FUNC_UART6,
    PORT_FUNC_SPI2,
    PORT_FUNC_SPI3,
    PORT_FUNC_SPI4,
    PORT_FUNC_SPI5,
    PORT_FUNC_SPI6,
    PORT_FUNC_SPI7,
    PORT_FUNC_CAN0,
    PORT_FUNC_CAN1,
    PORT_FUNC_CAN2,
    PORT_FUNC_CAN3,
    PORT_FUNC_CAN4,
    PORT_FUNC_CAN5,
    PORT_FUNC_CAN6,
    PORT_FUNC_CAN7,
    PORT_FUNC_CAN8,
    PORT_FUNC_CAN9,
    PORT_FUNC_I2C6,
    PORT_FUNC_I2C7,
    PORT_FUNC_I2C8,
    PORT_FUNC_I2C9,
    PORT_FUNC_PWM0,
    PORT_FUNC_PWM1,
    PORT_FUNC_PWM2,
    PORT_FUNC_PWM3,
    PORT_FUNC_PWM4,
    PORT_FUNC_PWM5,
    PORT_FUNC_PWM6,
    PORT_FUNC_PWM7,
    PORT_FUNC_PWM8,
    PORT_FUNC_PWM9,
    PORT_FUNC_PWM10,
    PORT_FUNC_PWM11,
    PORT_FUNC_PPS_IN0,
    PORT_FUNC_PPS_IN1,
    PORT_FUNC_PPS_IN2,
    PORT_FUNC_PPS_OUT,
    PORT_FUNC_EMAC,
    /* lin1 */
    PORT_FUNC_LIN1,
    PORT_FUNC_MAX,
} PinFunc_e;

...

```

</DocScope>
<DocScope products="RDK S600">
```c
typedef enum PinFunctions {
    /* uart8 - uart11*/
    PORT_FUNC_UART8,
    PORT_FUNC_UART9,
    PORT_FUNC_UART10,
    PORT_FUNC_UART11,
    /* spi4 - spi13*/
    PORT_FUNC_SPI4,
    PORT_FUNC_SPI5,
    PORT_FUNC_SPI6,
    PORT_FUNC_SPI7,
    PORT_FUNC_SPI8,
    PORT_FUNC_SPI9,
    PORT_FUNC_SPI10,
    PORT_FUNC_SPI11,
    PORT_FUNC_SPI12,
    PORT_FUNC_SPI13,
    /* can0 - can15*/
    PORT_FUNC_CAN0,
    ...
    PORT_FUNC_CAN15,
    /* i2c10 - i2c14*/
    PORT_FUNC_I2C10,
    PORT_FUNC_I2C11,
    PORT_FUNC_I2C12,
    PORT_FUNC_I2C13,
    PORT_FUNC_I2C14,
    /* pwm0 - pwm31*/
    PORT_FUNC_PWM0,
    ...
    PORT_FUNC_PWM31,
    /* PPS_IN0 - PPS_OUT */
    PORT_FUNC_PPS_IN0,
    PORT_FUNC_PPS_IN1,
    PORT_FUNC_PPS_IN2,
    PORT_FUNC_PPS_OUT,
    PORT_FUNC_EMAC,
    /* lin2 - lin3 */
    PORT_FUNC_LIN2,
    PORT_FUNC_LIN3,
    PORT_FUNC_MAX,
} PinFunc_e;
```

</DocScope>
### Example of GPIO Operations with Port_Func
The PinIdx used by the GPIO interfaces provided by Port_Func is the [List of PIN Names Corresponding to PIN Numbers in the Port_Func Module](#pin_list)

#### Code Example
For usage examples, refer to `samples/Gpio/src/Gpio_sample.c`. The basic usage logic is as follows:
```c
    /* Configure the "PinIdx" PIN as a GPIO function */
    RetVal = Port_SetGpioByIndex(PinIdx);

    /* Configure the "PinIdx" PIN direction as OUTPUT and set the output level to Level */
    RetVal = Port_GpioDirectionOutput(PinIdx, Level);

    /* Configure the "PinIdx" PIN direction as INPUT */
    RetVal = Port_GpioDirectionInput(PinIdx);

    /* Read the value of the "PinIdx" PIN; the level is returned through output parameter PinLvl */
    RetVal = Port_GpioGetValue(PinIdx, &PinLvl);

...

```

:::info Note

    - The value returned by the `Port_GpioGetValue` function may be affected by the PinCtrl configuration when the external PIN is floating, so the read value may change;
    - The GPIO interfaces provided by the Port_Func module check the GPIO being operated on, and some PINs are not allowed to be operated. For details, refer to `McalCdd/Port/src/Port_Func.c` and its `Gpio_Blacklist` array:
        <DocScope products="RDK S100">
        ```c
        const uint8_t Gpio_Blacklist[] = {
            0,  /* S100 Power related pins */
            5,  /* S100 debug uart tx */
            38, /* S100 Power related pins */
            15, /* S100 Power related pins */
            68, /* S100 Power related pins */
            69, /* S100 Power related pins */
            71, /* S100 Power related pins */
            80, /* S100 Power related pins */
            81, /* S100 Power related pins */
            82, /* S100 Power related pins */
            83, /* S100 Power related pins */
            AON_PIN_NUM(0),  /* S100 debug uart rx */
            AON_PIN_NUM(12), /* S100 Power related pins */
        };
        ```

        </DocScope>
        <DocScope products="RDK S600">

        ```c
        const uint8_t Gpio_Blacklist[] = {
            29, 16, 30, 31, 32,      /* V0P1 limit: SPI6 group */
            11, 16, 18, 34, 36,      /* debug/power related */
            67, 68,                  /* power related */
            46, 47,                  /* hsm uart rx/tx */
            54, 55, 56, 58, 59, 60, 61, 62, 63, 64, 65, 66,
            75, 76, 77, 78, 81,
            94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104,
            AON_PIN_NUM(0), AON_PIN_NUM(1), AON_PIN_NUM(2),
            AON_PIN_NUM(3), AON_PIN_NUM(4),
            AON_PIN_NUM(21), AON_PIN_NUM(22), AON_PIN_NUM(29),
            AON_PIN_NUM(35), AON_PIN_NUM(40), AON_PIN_NUM(41),
            AON_PIN_NUM(8),  /* sleep key pin */
            AON_PIN_NUM(25), /* debug uart rx */
        };
        ```

        </DocScope>
:::

## Debugging

- **PIN function check**: After configuring the PIN function, run the test command of the corresponding peripheral to verify that the peripheral works correctly.
- **GPIO operation verification**: Refer to the Port_Func GPIO operation example and verify that the GPIO level state meets expectations.
- **Configuration check**: Verify that the `Port_Func.h` `PinFunctions` enumeration matches the PIN name list.

## FAQ

### `Port_GpioGetValue` returns unstable values

**Cause**: When the external PIN is floating, the read value is affected by the PinCtrl configuration and may change.

**Solution**: Provide a definite external level for the PIN (pull-up/pull-down or external drive), then read the value again.

### GPIO operations return failure

**Cause**: The Port_Func module checks the GPIO being operated on. Critical PINs such as power supply and debug UART are not allowed to be operated, and are recorded in `McalCdd/Port/src/Port_Func.c`, in the `Gpio_Blacklist` array.

**Solution**: Check the `Gpio_Blacklist` array and switch to a PIN that is not listed in the blacklist.

<!-- TODO(Sx): pending board verification; supplement with actual test issue material -->
