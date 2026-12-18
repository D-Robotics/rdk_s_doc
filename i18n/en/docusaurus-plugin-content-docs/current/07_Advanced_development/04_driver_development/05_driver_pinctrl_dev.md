---
sidebar_position: 5
title: "Pinctrl Debugging Guide"
description: "Pin multiplexing and electrical attribute configuration, voltage domain settings, including debugfs node query methods"
---

# Pinctrl Debugging Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

The Pinctrl (Pin Control) subsystem is responsible for pin function multiplexing (pinmux), electrical attribute configuration (pinconf), and voltage domain (io-domain) management. It is the foundation for peripheral drivers such as GPIO, UART, SPI, I2C, and PWM.

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams). Suitable for BSP/driver engineers who configure pin multiplexing and pull-up/pull-down and drive capability, or troubleshoot pin multiplexing conflicts.

**Prerequisites**: RDK OS has been flashed and the board can be logged in; familiarity with the Linux pinctrl subsystem and device tree basics.

**Relationships with Other Modules**: This subsystem is the pin multiplexing foundation for peripheral drivers. For GPIO debugging, see "[GPIO Usage](./04_driver_gpio_dev.md)"; for PWM pin multiplexing, see "[PWM Driver Debugging Guide](./07_driver_pwm.md)".

### Hardware Resources

Pins are divided into multiple Pinctrl controllers by domain (sys); each controller independently manages the multiplexing and electrical attributes of pins in its domain.

<DocScope products="RDK S100">

S100 has 3 Pinctrl controllers in total, with 75 software-controllable pins in total:

| Controller | Number of Pins | Base Address | pctldev-name |
|---|---|---|---|
| peri | 40 | 0x39ff5000 | peri |
| cam | 18 | 0x370f3000 | cam |
| video | 17 | 0x36090000 | video |

</DocScope>

<DocScope products="RDK S600">

S600 has 3 Pinctrl controllers in total, with 113 software-controllable pins in total:

| Controller | Number of Pins | Base Address | pctldev-name |
|---|---|---|---|
| hsi | 70 | 0x33801000 | hsi |
| cam | 16 | 0x37121000 | cam |
| peri | 27 | 0x39221000 | peri |

</DocScope>

### Function Description

**Pinmux**: Each pin can be configured as one of multiple multiplexing functions; for example, the same pin can be used as I2C5_SCL or UART2_RXD. In the device tree, the `pinmux` child node's `function` and `pins` properties specify this.

**Pinconf**: Configures the electrical attributes of pins, supporting the following categories:

- Pull-up/pull-down setting
- Drive strength setting
- Voltage mode setting
- Input enable setting
- Schmitt trigger setting
- Slew rate selection

**io-domain**: Manages the voltage domain in which the pin resides. Hardware manuals divide pins by IO Power Domain (such as `VDDIO_TOP_1V8` and `VDDIO_TOP_3V3`), and different pins need to operate in appropriate voltage domains. The driver side configures voltage mode by pin group via `low-power-enable` / `low-power-disable`.

## Driver Code

`pinctrl-hobot.c` contains the Pinctrl main logic shared by S100/S600, responsible for registering devices with the Pinctrl subsystem and providing the initialization entry for SoC data downward.

<DocScope products="RDK S100">

```bash
source/hobot-drivers/pinctrl/pinctrl-hobot.c                # Pinctrl common main logic
source/hobot-drivers/pinctrl/pinctrl-hobot.h                # Pinctrl common header
source/hobot-drivers/pinctrl/pinctrl-hobot-s100.c           # pin, pin group, function definitions
source/hobot-drivers/kernel-dts/drobot-s100-pinctrl.dtsi    # Pinctrl device tree
```

</DocScope>
<DocScope products="RDK S600">

```bash
source/hobot-drivers/pinctrl/pinctrl-hobot.c                # Pinctrl common main logic
source/hobot-drivers/pinctrl/pinctrl-hobot.h                # Pinctrl common header
source/hobot-drivers/pinctrl/pinctrl-hobot-s600.c           # pin, pin group, function definitions
source/hobot-drivers/kernel-dts/drobot-s600-pinctrl.dtsi    # Pinctrl device tree
```

In `pinctrl-hobot-s600.c`, the controller `compatible` is `drobot,s600-pinctrl`.

</DocScope>

### Kernel Configuration

<DocScope products="RDK S100">

Configuration file path: `source/hobot-drivers/configs/drobot_s100_defconfig`

```bash
CONFIG_PINCTRL=y                # Linux Pinctrl subsystem
CONFIG_PINCTRL_HOBOT_S100=y     # Pinctrl driver
```

</DocScope>
<DocScope products="RDK S600">

Configuration file path: `source/hobot-drivers/configs/drobot_s600_defconfig`

```bash
CONFIG_PINCTRL=y                # Linux Pinctrl subsystem
CONFIG_PINCTRL_HOBOT_S600=y     # Pinctrl driver
```

</DocScope>


## Device Tree Configuration

### Controller Nodes

<DocScope products="RDK S100">

The S100 Pinctrl controller definition is located in `source/hobot-drivers/kernel-dts/drobot-s100-pinctrl.dtsi`.

</DocScope>
<DocScope products="RDK S600">

The S600 Pinctrl controller definition is located in `source/hobot-drivers/kernel-dts/drobot-s600-pinctrl.dtsi`.

</DocScope>

:::info Note
The nodes in this file mainly declare common SoC features and are unrelated to specific circuit boards; generally, no modification is required.
:::

### Pinmux and Pinconf Configuration

Pin multiplexing and electrical attributes are configured in pin group nodes. Each pin group contains two child nodes, `pinmux` and `pinconf`:

- `pinmux`: `function` specifies the multiplexing function, and `pins` specifies the pins involved in that function. The number of available functions per pin varies by pin; use `pinmux-functions` to view them.
- `pinconf`: `pins` specifies the pins to be configured, and the remaining properties are the configuration content. When using default values, the `pinconf` child node can be omitted.

<DocScope products="RDK S100">

The following is, in `drobot-s100-pinctrl.dtsi`, the `peri_i2c5` pin group, which multiplexes two pins as I2C5 and configures drive strength and pull-up/pull-down:

```dts
peri_i2c5: peri_i2c5_func {
    pinmux {
        function = "peri_i2c5";
        pins = "peri_i2c5_scl", "peri_i2c5_sda";
    };
    pinconf {
        pins = "peri_i2c5_scl", "peri_i2c5_sda";
        drive-strength = <1>;
        bias-disable;
    };
};
```

</DocScope>
<DocScope products="RDK S600">

The following is, in `drobot-s600-pinctrl.dtsi`, the `hsi_spi3_mosi` pin group:

```dts
hsi_spi3_mosi_spi3_mosi: hsi_spi3_mosi_spi3_mosi_func {
    pinmux {
        function = "hsi_spi3_mosi_spi3_mosi";
        pins = "hsi_spi3_mosi";
    };
    pinconf {
        pins = "hsi_spi3_mosi";
        drive-strength = <1>;
    };
};
```

:::note
When the function name and pin name are the same on S600, they are repeated, such as `hsi_spi3_mosi_spi3_mosi`; when different, the form is "<domain>_<function>_<pin>", such as `hsi_uart0_txd_spi3_mosi`; there are also short names such as `hsi_bpu2` and `hsi_gpio`.
:::

</DocScope>

The actual function names are subject to the definition in the controller; you can query them using the `pinmux-functions` node. Do not spell them out yourself.

### Properties Supported by Pinconf

| Keyword | Property |
| --- | --- |
| bias-pull-up | Pull-up setting |
| bias-pull-down | Pull-down setting |
| bias-disable | Floating setting |
| drive-strength | Drive strength |
| low-power-disable | High voltage mode (3.3V) |
| low-power-enable | Low voltage mode (1.8V) |
| input-disable | Input disable |
| input-enable | Input enable |
| input-schmitt-enable | Schmitt trigger enable |
| input-schmitt-disable | Schmitt trigger disable |

### Voltage Domain Settings

The io-domain setting directly affects whether module functions can operate normally. Incorrect settings may damage components and make the circuit board inoperable.

In practice, follow the process below to confirm that the hardware voltage values are consistent with the software io-domain settings:

1. Align with the software and hardware owners to confirm the io-domain range applicable to the relevant pins. Output the reference values to the "Pin io-domain Setting Manual" (document name is for reference only).
2. Based on the information confirmed in step 1, perform the corresponding io-domain settings in the device tree.
3. Capture the io-domain values of all pins on the prototype board, fill them into the actual values section of the manual, and identify any existing gaps.
4. Pins under the same voltage domain share voltage settings, so the setting of a single pin may affect other pins in the same domain. Therefore, hold alignment meetings to discuss and fix the gaps identified in step 3 until all gaps are eliminated.

## Functional Usage

### Referencing Pinctrl State in Device Nodes

Before a peripheral driver uses pins, it must reference the pin group defined in the previous step in its device node. During driver probe, the `default` state is written to the registers; other states can be explicitly switched in code.

<DocScope products="RDK S100">

The following is, in `rdk-v0p5.dtsi`, the reference method for `ethernet0`:

```dts
&ethernet0 {
    pinctrl-names = "default";
    pinctrl-0 = <&peri_emac>;
};
```

</DocScope>
<DocScope products="RDK S600">

The following is, in `rdk-s600-mcb.dtsi`, the reference method for `i2s1`:

```dts
&i2s1 {
    status = "okay";
    pinctrl-0 = <&hsi_pcm1>;
};
```

</DocScope>

`pinctrl-names` and `pinctrl-N` correspond one-to-one, and multiple states can be declared (such as `default` and `sleep`). To switch states, call `pinctrl_select_state()`:

```c
/**
 * pinctrl_select_state() - select/activate/program a pinctrl state to HW
 * @p: the pinctrl handle for the device that requests configuration
 * @state: the state handle to select/activate/program
 */
int pinctrl_select_state(struct pinctrl *p, struct pinctrl_state *state);
```

### States Available at Runtime

In addition to `default`, some controllers (such as I2C) also register a `gpio` state for pin groups, allowing switching between the two functions. Taking the I2C controller as an example:

<DocScope products="RDK S100">

```bash
device: 39420000.i2c current state: default
  state: default
    type: MUX_GROUP controller cam group: cam_i2c0_scl (8) function: cam_i2c0 (6)
  state: gpio
    type: MUX_GROUP controller cam group: cam_i2c0_scl (8) function: cam_gpio (1)
```

That is, `cam_i2c0_scl` can switch between the I2C0 function and the GPIO function.

</DocScope>
<DocScope products="RDK S600">

```bash
device: 34840000.i2c current state: default
  state: default
    type: MUX_GROUP controller hsi group: hsi_i2c0_scl (16) function: hsi_i2c0 (42)
    type: MUX_GROUP controller hsi group: hsi_i2c0_sda (17) function: hsi_i2c0 (42)
    type: CONFIGS_GROUP controller hsi group hsi_i2c0_scl (16)config 00000109
  state: gpio
    type: MUX_GROUP controller hsi group: hsi_i2c0_scl (16) function: hsi_gpio (3)
    type: MUX_GROUP controller hsi group: hsi_i2c0_sda (17) function: hsi_gpio (3)
    type: CONFIGS_GROUP controller hsi group hsi_i2c0_scl (16)config 00000109
```

That is, `hsi_i2c0_scl` and `hsi_i2c0_sda` can switch between the I2C0 function and the GPIO function.

</DocScope>

To switch states, call `pinctrl_select_state()`; see the previous section for usage.

## Debugging

:::info Note
Non-root users need to add `sudo` before the command.
:::

The Pinctrl debug interfaces are located under `/sys/kernel/debug/pinctrl/`. In addition to the three global nodes `pinctrl-devices`, `pinctrl-handles`, and `pinctrl-maps`, the remaining nodes are located in the subdirectories of each controller, denoted as `<pinctrl_dev>` below.

<DocScope products="RDK S100">

The three controller directories on S100 are `39ff5000.pinctrl-peri`, `370f3000.pinctrl-cam`, and `36090000.pinctrl-video`.

</DocScope>
<DocScope products="RDK S600">

The three controller directories on S600 are `33801000.pinctrl-hsi`, `37121000.pinctrl-cam`, and `39221000.pinctrl-peri`.

</DocScope>

Below, in the examples for each node, S100 uses the `peri` domain and S600 uses the `hsi` domain. The actual output is subject to the device.

### Viewing Pinctrl Devices in the System

```bash
cat /sys/kernel/debug/pinctrl/pinctrl-devices
```

In the output, `[pinmux]` and `[pinconf]` indicate whether the controller has registered the corresponding function.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/pinctrl-devices
name [pinmux] [pinconf]
peri yes yes
cam yes yes
video yes yes
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/pinctrl-devices
name [pinmux] [pinconf]
hsi yes yes
cam yes yes
peri yes yes
```

</DocScope>

### Viewing Pin Configuration Mappings

```bash
cat /sys/kernel/debug/pinctrl/pinctrl-handles
```

Lists the pin configurations that have been requested, including the current state of each device and the function to which each pin is multiplexed.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/pinctrl-handles
Requested pin control handlers their pinmux maps:
device: 394e0000.sdhc current state: default
  state: default
    type: MUX_GROUP controller peri group: peri_sd_wprot (16) function: peri_sd (4)
    type: CONFIGS_GROUP controller peri group peri_sd_wprot (16)config 00000809
device: 39420000.i2c current state: default
  state: default
    type: MUX_GROUP controller cam group: cam_i2c0_scl (8) function: cam_i2c0 (6)
  state: gpio
    type: MUX_GROUP controller cam group: cam_i2c0_scl (8) function: cam_gpio (1)
...
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/pinctrl-handles
Requested pin control handlers their pinmux maps:
device: 3484c000.uart0 current state: default
  state: default
    type: MUX_GROUP controller hsi group: hsi_uart2_txd (59) function: hsi_uart2 (117)
    type: MUX_GROUP controller hsi group: hsi_uart2_rxd (60) function: hsi_uart2 (117)
    type: CONFIGS_GROUP controller hsi group hsi_uart2_txd (59)config 00000209
device: 34840000.i2c current state: default
  state: default
    type: MUX_GROUP controller hsi group: hsi_i2c0_scl (16) function: hsi_i2c0 (42)
  state: gpio
    type: MUX_GROUP controller hsi group: hsi_i2c0_scl (16) function: hsi_gpio (3)
...
```

</DocScope>

### Viewing the Pin Mapping Table

```bash
cat /sys/kernel/debug/pinctrl/pinctrl-maps
```

Lists each pin mapping grouped by device, including the device using the pin, its state, controller, pin group, and multiplexing function.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/pinctrl-maps
Pinctrl maps:
device 394e0000.sdhc
state default
type MUX_GROUP (2)
controlling device 39ff5000.pinctrl
group peri_sd_wprot
function peri_sd
...
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/pinctrl-maps
Pinctrl maps:
device 3484c000.uart0
state default
type MUX_GROUP (2)
controlling device 33801000.pinctrl
group hsi_uart2_txd
function hsi_uart2
...
```

</DocScope>

### Viewing the Correspondence Between GPIO and Pins

```bash
cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/gpio-ranges
```

Lists the mapping range between pins in this domain and GPIO controllers. The format of each line is as follows:

```text
<local gpio start>: <gpio device> GPIOS [global start - global end] PINS [pin start - pin end]
```

GPIO global numbers are the `gpio-index`; their starting value is dynamically allocated by the kernel and cannot be derived from the device tree.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/39ff5000.pinctrl-peri/gpio-ranges
GPIO ranges handled:
0: 394f0000.gpio GPIOS [480 - 511] PINS [2 - 33]
0: 39500000.gpio GPIOS [474 - 479] PINS [34 - 39]
```

The first 32 pins of the `peri` domain (pins 2-33) correspond to `peri_gpio0`, with a starting `gpio-index` of 480.

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/33801000.pinctrl-hsi/gpio-ranges
GPIO ranges handled:
0: 33810000.gpio GPIOS [480 - 511] PINS [0 - 31]
0: 33814000.gpio GPIOS [448 - 471] PINS [32 - 55]
24: 33814000.gpio GPIOS [472 - 479] PINS [59 - 66]
0: 33818000.gpio GPIOS [445 - 447] PINS [67 - 69]
```

The `hsi` domain has 70 pins in total, belonging to 3 GPIO controllers. Note that the local start of line 3 is 24, which is not linear with pin start 59—this is exactly why `gpio-index` cannot be calculated by yourself.

</DocScope>

### Viewing Pin Multiplexing and GPIO Ownership

```bash
cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/pins
```

Lists all pins in the domain line by line, in the format `pin <本地编号> (<引脚名>) <gpio 本地编号>:<gpio 设备>`. `?` indicates that the pin is not mapped to a GPIO.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/39ff5000.pinctrl-peri/pins
registered pins: 40
pin 0 (UFS_REF_CLK) 0:?
pin 1 (UFS_RSTO) 0:?
pin 2 (EMAC_MDC_HSI0) 0:394f0000.gpio
pin 3 (EMAC_MDIO_HSI0) 1:394f0000.gpio
...
```

`UFS_REF_CLK` and `UFS_RSTO` do not occupy a GPIO number, so they show `?`.

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/33801000.pinctrl-hsi/pins
registered pins: 70
pin 0 (SPI3_MOSI) 0:33810000.gpio
pin 1 (SPI3_MISO) 1:33810000.gpio
pin 2 (SPI3_CSN0) 2:33810000.gpio
pin 3 (SPI3_SCLK) 3:33810000.gpio
...
```

</DocScope>

### Viewing Pin Groups

```bash
cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/pingroups
```

Lists all pin groups in the domain. In this driver, each pin is a pin group, and the group name format is `<域>_<引脚名小写>`.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/39ff5000.pinctrl-peri/pingroups
registered pin groups:
group: peri_ufs_ref_clk
pin 0 (UFS_REF_CLK)

group: peri_ufs_rsto
pin 1 (UFS_RSTO)

group: peri_emac_mdc_hsi0
pin 2 (EMAC_MDC_HSI0)
...
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/33801000.pinctrl-hsi/pingroups
registered pin groups:
group: hsi_spi3_mosi
pin 0 (SPI3_MOSI)

group: hsi_spi3_miso
pin 1 (SPI3_MISO)

group: hsi_spi3_csn0
pin 2 (SPI3_CSN0)
...
```

</DocScope>

### Viewing the Multiplexing Function List

```bash
cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/pinmux-functions
```

Lists all multiplexing functions in the domain, in the format `function <编号>: <功能名>, groups = [ ... ]`. Pin groups in `groups` can be multiplexed to this function.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/39ff5000.pinctrl-peri/pinmux-functions
function 0: peri_ufs, groups = [ peri_ufs_ref_clk peri_ufs_rsto ]
function 1: peri_emac, groups = [ peri_emac_mdc_hsi0 peri_emac_mdio_hsi0 ]
function 2: peri_clkout, groups = [ peri_emac_mdc_hsi0 ]
function 3: peri_gpio, groups = [ peri_emac_mdc_hsi0 peri_emac_mdio_hsi0 ... ]
...
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/33801000.pinctrl-hsi/pinmux-functions
function 0: hsi_spi3_mosi_spi3_mosi, groups = [ hsi_spi3_mosi ]
function 1: hsi_uart0_txd_spi3_mosi, groups = [ hsi_spi3_mosi ]
function 2: hsi_bpu2, groups = [ hsi_spi3_mosi ]
function 3: hsi_gpio, groups = [ hsi_spi3_mosi hsi_spi3_miso ... ]
...
```

The same pin group can correspond to multiple functions; for example, `hsi_spi3_mosi` can be used as SPI3_MOSI, UART0_TXD, or BPU2.

</DocScope>

### Viewing Current Pin Multiplexing Status

```bash
cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/pinmux-pins
```

The format is `pin <编号> (<引脚名>): <占用者> <gpio 归属> <hog 标记>`. `(MUX UNCLAIMED)` indicates that the pin is not yet occupied by any driver.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/39ff5000.pinctrl-peri/pinmux-pins
Pinmux settings per pin
Format: pin (name): mux_owner gpio_owner hog?
pin 0 (UFS_REF_CLK): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 1 (UFS_RSTO): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 2 (EMAC_MDC_HSI0): 330f0000.ethernet (GPIO UNCLAIMED) function peri_emac group peri_emac_mdc_hsi0
pin 3 (EMAC_MDIO_HSI0): 330f0000.ethernet (GPIO UNCLAIMED) function peri_emac group peri_emac_mdio_hsi0
...
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/33801000.pinctrl-hsi/pinmux-pins
Pinmux settings per pin
Format: pin (name): mux_owner gpio_owner hog?
pin 0 (SPI3_MOSI): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 1 (SPI3_MISO): (MUX UNCLAIMED) (GPIO UNCLAIMED)
pin 4 (EMAC_MDC_HSI4): 33140000.xgmac1 (GPIO UNCLAIMED) function hsi_emac_mdc_hsi4_emac_mdc_hsi4 group hsi_emac_mdc_hsi4
...
```

</DocScope>

### Viewing Pin Electrical Attributes

```bash
cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/pinconf-pins
```

Prints the actual electrical attribute values by pin. Each item occupies one line, in the format `键=值`.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/39ff5000.pinctrl-peri/pinconf-pins
Pin config settings per pin
Format: pin (name): configs
pin 0 (UFS_REF_CLK):
  bias-pull-up=0
  bias-pull-down=1
  bias-disable=0
  drive-strength=2
  low-power-enable=0 (3.3v)
  input-enable=1
  input-schmitt-enable=0
...
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/33801000.pinctrl-hsi/pinconf-pins
Pin config settings per pin
Format: pin (name): configs
pin 0 (SPI3_MOSI):
  bias-pull-up=0
  bias-pull-down=1
  bias-disable=0
  drive-strength=2
  low-power-enable=0 (3.3v)
  input-enable=1
  input-schmitt-enable=0
...
```

</DocScope>

### Viewing Pin Group Electrical Attributes

```bash
cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/pinconf-groups
```

Prints electrical attributes by pin group. There are two differences from `pinconf-pins`: the field names differ (for example, `input bias pull up` corresponds to `bias-pull-up`); and the field sets also differ—this node additionally outputs `slew rate`, while `pinconf-pins` additionally outputs `low-power-enable`.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/pinctrl/39ff5000.pinctrl-peri/pinconf-groups
Pin config settings per pin group
Format: group (name): configs
0 (peri_ufs_ref_clk):
  input bias disabled=0
  input bias pull down=1
  input bias pull up=0
  output drive strength=2
  input enabled=1
  input schmitt enabled=0
  slew rate=0
...
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/pinctrl/33801000.pinctrl-hsi/pinconf-groups
Pin config settings per pin group
Format: group (name): configs
0 (hsi_spi3_mosi):
  input bias disabled=0
  input bias pull down=1
  input bias pull up=0
  output drive strength=2
  input enabled=1
  input schmitt enabled=0
  slew rate=0
...
```

</DocScope>

### Modifying Pin Multiplexing at Runtime

`pinmux-select` is write-only, in the format `echo "<group> <function>" > pinmux-select`. First use `pinmux-functions` to find the group and function names of the target function, then write them.

:::note
`pinmux-pins` does not change due to this operation. It only reflects the occupancy status of `pinctrl_select_state`, whereas `pinmux-select` writes registers directly and does not update the occupancy record. To confirm the result, read the MUX register.

The MUX register address is `<控制器基地址> + 0x60 + 引脚组编号 * 4`, and the function slot occupies the low 2 bits. The pin group number is the index in the `pingroups` output.
:::

<DocScope products="RDK S100">

This example uses the `video` domain instead, because the multi-function pins in the `peri` domain are all occupied by peripherals, and changes would affect working devices.

Taking as an example the `video` domain's `video_peri_rsto` pin. This pin is unoccupied and can be multiplexed as `video_peri_rsto` (slot 0) or `video_gpio` (slot 3). Its pin group number is 1, and the base address of the `video` domain is `0x36090000`, so the target address is `0x36090064`:

```bash
root@ubuntu:~# cd /sys/kernel/debug/pinctrl/36090000.pinctrl-video/
root@ubuntu:~# devmem 0x36090064 32     # Initial (PERI_RSTO, slot 0)
0x00000000
root@ubuntu:~# echo "video_peri_rsto video_gpio" > pinmux-select
root@ubuntu:~# devmem 0x36090064 32     # GPIO, slot 3
0x00000003
root@ubuntu:~# echo "video_peri_rsto video_peri_rsto" > pinmux-select
root@ubuntu:~# devmem 0x36090064 32     # Change back to PERI_RSTO, slot 0
0x00000000
```

</DocScope>
<DocScope products="RDK S600">

Taking as an example the `hsi` domain's `hsi_spi3_mosi` pin. This pin can be multiplexed as `hsi_spi3_mosi_spi3_mosi` (slot 0), `hsi_uart0_txd_spi3_mosi` (slot 1), `hsi_bpu2` (slot 2), or `hsi_gpio` (slot 3). Its pin group number is 0, and the base address of the `hsi` domain is `0x33801000`, so the target address is `0x33801060`:

```bash
root@drobot:~# devmem 0x33801060 32     # Initial (SPI3_MOSI, slot 0)
0x00000000
root@drobot:~# echo "hsi_spi3_mosi hsi_gpio" > pinmux-select
root@drobot:~# devmem 0x33801060 32     # GPIO, slot 3
0x00000003
root@drobot:~# echo "hsi_spi3_mosi hsi_bpu2" > pinmux-select
root@drobot:~# devmem 0x33801060 32     # BPU2, slot 2
0x00000002
root@drobot:~# echo "hsi_spi3_mosi hsi_spi3_mosi_spi3_mosi" > pinmux-select
root@drobot:~# devmem 0x33801060 32     # Change back to SPI3_MOSI, slot 0
0x00000000
```

</DocScope>

:::danger Danger
This operation **does not check whether the pin is occupied** and directly overwrites the multiplexing register. Executing it on a pin in use will cause the corresponding peripheral to fail immediately. Use it only when debugging unoccupied pins.

This operation also does not synchronize updates to the device tree configuration, and becomes invalid after reboot.
:::

:::note
When writing fails, `dmesg` outputs one of the following errors:

| Error Message | Cause |
|---|---|
| `invalid function <name> in map table` | The function name is not in the `pinmux-functions` list |
| `invalid group <name>` | The group does not belong to that function |
| `can't find the function!` | The pin does not support the selected function (the corresponding slot is `na`) |
:::

## FAQ

### Peripheral has no function after pin multiplexing

**Cause**: The device tree `pinmux`'s `function`/`pins` configuration is incorrect, or the node `status` is not set to `okay`.

**Solution**: Use debugfs `pinmux-pins`/`pins` to view the current multiplexing status, and verify that `function` and `pins` in "Pinmux and Pinconf Configuration" are correct.

### Pull-up/pull-down or drive capability settings do not take effect

**Cause**: The `pinconf` property name is inconsistent with the keywords supported by the driver.

**Solution**: Refer to the keyword table in "Properties Supported by Pinconf" and verify the property spelling and values in the device tree.
