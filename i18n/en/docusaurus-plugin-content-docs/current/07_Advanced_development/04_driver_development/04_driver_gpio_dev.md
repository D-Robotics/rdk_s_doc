---
sidebar_position: 4
title: "GPIO Usage"
description: "GPIO driver configuration, device tree references, and user-space sysfs operations, including the gpio-index calculation method"
---

# GPIO Usage

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

GPIO (General Purpose Input/Output) is the most basic peripheral interface on development boards, used to read pin levels or drive external devices. This driver is implemented based on the DesignWare GPIO controller; each pin can be independently configured as input or output and supports interrupts.

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams). Suitable for BSP/driver engineers who need to operate GPIO pin levels or interrupts, or debug pin multiplexing.

**Prerequisites**: RDK OS has been flashed and the board can be logged in; familiarity with the Linux GPIO subsystem and sysfs/debugfs basics.

**Relationships with Other Modules**: This driver is the underlying implementation of the user-space GPIO application (Expansion Pin Usage); pin multiplexing depends on the Pinctrl subsystem, see "[Pinctrl Debugging Guide](./05_driver_pinctrl_dev.md)".

### Hardware Resources

<DocScope products="RDK S100">

S100 has 4 GPIO controllers in total, belonging to three sys: peri, cam, and video. Each GPIO pin supports interrupts. The specifications of each controller are as follows:

| GPIO Controller | Number of Pins | Base Address | Device Node |
|---|---|---|---|
| peri_gpio0 | 32 | 0x394f0000 | peri_port0 |
| peri_gpio1 | 6 | 0x39500000 | peri_port1 |
| cam_gpio0 | 18 | 0x370f5000 | cam_port0 |
| video_gpio0 | 17 | 0x360b0000 | video_port0 |

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/gpio_devs.png" alt="S100 GPIO device overview" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

S600 has 5 GPIO controllers in total, belonging to three sys: hsi, cam, and peri, declaring 110 GPIO pins in total. Each GPIO pin supports interrupts. The specifications of each controller are as follows:

| GPIO Controller | Number of Pins | Base Address | Device Node |
|---|---|---|---|
| hsi_gpio0 | 32 | 0x33810000 | hsi_port0 |
| hsi_gpio1 | 32 | 0x33814000 | hsi_port1 |
| hsi_gpio2 | 3 | 0x33818000 | hsi_port2 |
| cam_gpio0 | 16 | 0x37130000 | cam_port0 |
| peri_gpio0 | 27 | 0x390b0000 | peri_port0 |

</DocScope>

## Driver Code

```bash
source/kernel/drivers/gpio/gpio-dwapb.c        # DesignWare GPIO controller driver
source/kernel/drivers/gpio/gpiolib.c           # GPIO framework core
source/kernel/drivers/gpio/gpiolib-sysfs.c     # sysfs interface (/sys/class/gpio)
source/kernel/drivers/gpio/gpiolib-cdev.c      # character device interface (new ABI)
source/kernel/drivers/gpio/gpiolib-legacy.c    # legacy integer interface
source/kernel/drivers/gpio/gpio-tpt2955xa.c    # I2C GPIO expander chip driver (tpt2955xa)
```

### Kernel Configuration

<DocScope products="RDK S100">
Configuration file path: `source/hobot-drivers/configs/drobot_s100_defconfig`
</DocScope>
<DocScope products="RDK S600">
Configuration file path: `source/hobot-drivers/configs/drobot_s600_defconfig`
</DocScope>

```bash
CONFIG_GPIO_DWAPB=y        # DesignWare GPIO controller driver
CONFIG_GPIO_SYSFS=y        # sysfs interface; user-space pin read/write depends on this configuration
CONFIG_DEBUG_FS=y          # debugfs; the gpio/gpio-ranges nodes in the debugging section depend on this configuration
CONFIG_GPIO_TPT2955XA=m    # I2C GPIO expander chip driver (module)
```

`GPIO_DWAPB` automatically selects `CONFIG_GPIOLIB`, `CONFIG_GPIO_GENERIC`, `CONFIG_OF_GPIO`, and `CONFIG_GPIOLIB_IRQCHIP`; interrupt support requires no additional configuration.

## Device Tree Configuration

### Controller Nodes

<DocScope products="RDK S100">

The device tree definition of the S100 GPIO controller is located in `source/hobot-drivers/kernel-dts/drobot-s100-pinctrl.dtsi`.

:::info Note
The nodes in this file mainly declare common SoC features and are unrelated to specific circuit boards; generally, no modification is required.
:::

</DocScope>
<DocScope products="RDK S600">

The device tree definition of the S600 GPIO controller is located in `source/hobot-drivers/kernel-dts/drobot-s600-pinctrl.dtsi`.

:::info Note
The nodes in this file mainly declare common SoC features and are unrelated to specific circuit boards; generally, no modification is required.
:::

</DocScope>

### Referencing GPIO in Device Nodes

When users need to configure a specific pin as a GPIO function, they can directly reference the predefined GPIO configuration in the device node. Property names generally have the form `<name>-gpios` or `<name>-gpio`; each entry consists of three parts: "GPIO controller, pin number, flags", and pin numbers start from 0.

<DocScope products="RDK S100">

The following is an actual usage excerpt from the board-level device tree (`source/hobot-drivers/kernel-dts/rdk-v0p5.dtsi`):

```dts
reset-gpios = <&peri_port0 25 GPIO_ACTIVE_HIGH>;
irq-gpios   = <&video_port0 0 IRQ_TYPE_EDGE_FALLING>;
```

Multiple pins can also be referenced in one property, with each `<...>` corresponding to one pin:

```dts
ep-perst-gpios = <&gpio_exp_20 3 GPIO_ACTIVE_LOW>,	/* NVME_PERSTB */
                 <&gpio_exp_24 2 GPIO_ACTIVE_LOW>,	/* WIFI_PERSTB */
                 <&gpio_exp_27 15 GPIO_ACTIVE_LOW>;	/* USBHUB1_PERSTB */
```

</DocScope>
<DocScope products="RDK S600">

The following is an actual usage excerpt from the board-level device tree (`source/hobot-drivers/kernel-dts/rdk-s600-mcb.dtsi`):

```dts
reset-gpios = <&hsi_port1 31 GPIO_ACTIVE_HIGH>;
irq-gpios   = <&hsi_port1 15 IRQ_TYPE_EDGE_FALLING>;
```

Multiple pins can also be referenced in one property, with each `<...>` corresponding to one pin:

```dts
ep-ponrst-gpios = <&gpio_exp_20 0 GPIO_ACTIVE_LOW>,	/* asm3042 hub 0 power on reset */
                  <&gpio_exp_20 7 GPIO_ACTIVE_LOW>,	/* asm3042 hub 1 power on reset */
                  <&gpio_exp_27 6 GPIO_ACTIVE_LOW>;	/* asm3042 hub 2 power on reset */
```

</DocScope>

In the flags field, `GPIO_ACTIVE_HIGH` / `GPIO_ACTIVE_LOW` indicate active-high / active-low; when used as an interrupt, it is the trigger type (such as `IRQ_TYPE_EDGE_FALLING`). The pin number must be less than the number of pins of the corresponding controller (see the controller specification table in "Overview").

## Functional Usage

### Kernel Stage

#### Driver Code Interface

```c
/* include/linux/gpio.h */
/* Request GPIO */
int gpio_request(unsigned gpio, const char *label);
/* Initialize GPIO as output and set the output level */
int gpio_direction_output(unsigned gpio, int value);
/* Initialize GPIO as input */
int gpio_direction_input(unsigned gpio);
/* Get the GPIO level */
int gpio_get_value(unsigned int gpio);
/* Set the GPIO level */
void gpio_set_value(unsigned int gpio, int value);
/* Free GPIO */
void gpio_free(unsigned gpio);
/* Request a GPIO interrupt; the returned value can be passed to request_irq and free_irq */
int gpio_to_irq(unsigned int gpio);
```

:::note
The above are the classic (legacy) GPIO interfaces, declared in `include/linux/gpio.h` and implemented in `drivers/gpio/gpiolib-legacy.c`. New drivers are recommended to use the descriptor interfaces below.
:::

The new interface is based on descriptors (`struct gpio_desc *`), declared in `include/linux/gpio/consumer.h`:

```c
/* Request GPIO; con_id corresponds to the <con_id>-gpios property name in the device tree, e.g. "reset" corresponds to reset-gpios */
struct gpio_desc *gpiod_get(struct device *dev, const char *con_id,
                            enum gpiod_flags flags);

/* Request an optional GPIO (returns NULL instead of an error if the property does not exist) */
struct gpio_desc *gpiod_get_optional(struct device *dev, const char *con_id,
                                     enum gpiod_flags flags);

/* Free GPIO */
void gpiod_put(struct gpio_desc *desc);

/* Initialize GPIO as input / output and set the level */
int gpiod_direction_input(struct gpio_desc *desc);
int gpiod_direction_output(struct gpio_desc *desc, int value);

/* Get / set the GPIO level */
int gpiod_get_value(const struct gpio_desc *desc);
void gpiod_set_value(struct gpio_desc *desc, int value);

/* Get the interrupt number corresponding to the GPIO */
int gpiod_to_irq(const struct gpio_desc *desc);
```

Other managed versions such as `devm_gpiod_get()` / `devm_gpiod_get_optional()` are automatically released when the device is unloaded, and are recommended for use in drivers.

### User-space Usage

#### Control Interface

User space can operate GPIO via the nodes under `/sys/class/gpio`. The usage of each node is as follows:

```bash
# Request GPIO
echo <gpio_num> > /sys/class/gpio/export
# Free GPIO
echo <gpio_num> > /sys/class/gpio/unexport
# Set as output; when dir is out, you can write 1/0 to value to output high/low level
echo out > /sys/class/gpio/gpio<gpio_num>/direction
# Output high level
echo 1 > /sys/class/gpio/gpio<gpio_num>/value
# Output low level
echo 0 > /sys/class/gpio/gpio<gpio_num>/value

# Set as input; when dir is in, cat value reads back the input level (0 is low, 1 is high)
echo in > /sys/class/gpio/gpio<gpio_num>/direction
# Read the GPIO input value
cat /sys/class/gpio/gpio<gpio_num>/value
```

#### sysfs Interface Introduction

**export and unexport**

`/sys/class/gpio/export` and `/sys/class/gpio/unexport` can only be written, not read.

A user program writes the GPIO number to request the kernel to export control of that GPIO to user space. The prerequisite is that the GPIO has not been requested by kernel code. For example, to request GPIO number 480:

```bash
echo 480 > export
```

The above operation creates node gpio480 for GPIO 480; a gpio480 directory will be generated under `/sys/class/gpio`.

`/sys/class/gpio/unexport` has the opposite effect. The command to remove the gpio480 node:

```bash
echo 480 > unexport    # Remove the gpio480 node and release GPIO number 480
```

**direction**

direction indicates the direction of the GPIO port, and the read result is in or out. You can also write to this file. When writing out, the GPIO is set as output; when writing in, it is set as input.

**value**

When dir is in, `cat value` represents the input value (0 is low, 1 is high).

When dir is out, you can `echo 1` or `echo 0` to value, representing output high and low levels respectively.

**edge**

When setting interrupts in user space, direction needs to be set to in, then set the corresponding value to edge.

| edge Value | Meaning |
| --- | --- |
| none | Indicates the pin is input, not an interrupt pin |
| rising | Indicates the pin is interrupt input, rising-edge triggered |
| falling | Indicates the pin is interrupt input, falling-edge triggered |
| both | Indicates the pin is interrupt input, edge-triggered |

## Debugging

:::note
In the output of `cat /sys/kernel/debug/gpio`, the `parent` field can be used to distinguish two types of gpiochip:

- `parent: platform/xxxxxxxx.gpio`: GPIO controllers built into the SoC, i.e., the controllers listed in "Overview → Hardware Resources".
- `parent: i2c/<bus>-<addr>` (such as `i2c/0-0024`): board-level GPIO expander chips mounted via I2C.

Expander chips are not SoC controllers. Their pin numbers are dynamically allocated by the kernel after the SoC controllers. Limited by I2C access speed, expander chips are usually used only for low-frequency control such as reset and enable.

When exporting pins of an expander chip, use the base given by `GPIOs <base>-<base+n>` in the output; do not infer it from the physical order of pins on the board.
:::

:::note
The `gpio-ranges` property in the device tree has a different meaning from the `/sys/kernel/debug/pinctrl/<pinctrl_dev>/gpio-ranges` node:

- Device tree property `gpio-ranges`: describes the mapping between Pinctrl pin numbers and GPIO controller local numbers. The format is `<phandle gpio_offset pin_offset count>`; for example, `<&pinctrl_cam 0 0 16>` means Pinctrl pins 0-15 map in order to GPIO local numbers 0-15.
- debugfs node `gpio-ranges`: prints the GPIO ranges registered at runtime, used to view the correspondence between controllers and pin groups.

Both describe mappings between **local numbers**. The base in gpio-index is dynamically allocated by the kernel and cannot be obtained from this property.
:::

### Viewing GPIO Usage Status

```bash
cat /sys/kernel/debug/gpio
```

Querying the above node obtains the GPIOs currently in use in the system and their status (in, out, IRQ).

You can also view the correspondence between pin groups and GPIO numbers:

```bash
cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/gpio-ranges
```

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/kernel/debug/gpio
gpiochip6: GPIOs 407-422, parent: i2c/0-0027, tpt29555a, can sleep:
gpio-407 (40PIN_GPIO0         )
gpio-408 (40PIN_GPIO1         )
gpio-409 (40PIN_GPIO2         )
gpio-410 (40PIN_GPIO3         )
gpio-411 (40PIN_GPIO4         )
gpio-412 (40PIN_GPIO5         )
gpio-413 (40PIN_GPIO6         )
gpio-414 (40PIN_GPIO7         )
gpio-415 (40PIN_GPIO8         )
gpio-416 (40PIN_GPIO9         )
gpio-417 (ALTER_3v3_N         )
gpio-418 (DES2_POC_EN         )
gpio-419 (DES3_POC_EN         )
gpio-420 (UPE_CLKREQ3         )
gpio-421 (ASM2806_PCIE_RST    |switch-perst        ) out hi ACTIVE LOW
gpio-422 (ASM3042_PCIE_RSTN0  |ep-perst            ) out hi ACTIVE LOW

gpiochip5: GPIOs 423-430, parent: i2c/0-0024, tpt29554a, can sleep:
gpio-423 (SGMII0_PHYRSTB      |reset               ) out hi ACTIVE LOW
gpio-424 (SGMII1_PHYRSTB      |reset               ) out hi ACTIVE LOW
gpio-425 (M2.E_PCIE_RST       |ep-perst            ) out hi ACTIVE LOW
gpio-426 (M2.E_WIFI_REG       |ep-ponrst           ) out hi ACTIVE LOW
gpio-427 (M2.E_BT_REG         |sysfs               ) out hi
gpio-428 (M2.E_SDIO_RST       )
gpio-429 (M2.E_BT_DEVICE_WAKE )

gpiochip4: GPIOs 431-438, parent: i2c/0-0020, tpt29554a, can sleep:
gpio-431 (AMS3042_PORSTN0     |ep-ponrst           ) out hi ACTIVE LOW
gpio-432 (DES3_PWRON          )
gpio-433 (DES1_POC_EN         )
gpio-434 (M2.M_PCIE_RST       |ep-perst            ) out hi ACTIVE LOW
gpio-435 (DES2_PWRON          )
gpio-436 (ASM3042_PCIE_RSTN1  |ep-perst            ) out hi ACTIVE LOW
gpio-437 (M2.M_ALERT          )
gpio-438 (AMS3042_PORSTN1     |ep-ponrst           ) out hi ACTIVE LOW

gpiochip3: GPIOs 439-455, parent: platform/360b0000.gpio, 360b0000.gpio:
gpio-439 (                    |irq                 ) in  hi IRQ

gpiochip2: GPIOs 456-473, parent: platform/370f5000.gpio, 370f5000.gpio:
gpio-463 (                    |io-ext-reset        ) out lo
gpio-464 (                    |scl                 ) out lo
gpio-465 (                    |sda                 ) in  lo
gpio-466 (                    |scl                 ) out lo
gpio-467 (                    |sda                 ) in  lo
gpio-468 (                    |scl                 ) out lo
gpio-469 (                    |sda                 ) in  lo
gpio-470 (                    |scl                 ) out lo
gpio-471 (                    |sda                 ) in  lo
gpio-472 (                    |scl                 ) out lo
gpio-473 (                    |sda                 ) in  lo

gpiochip1: GPIOs 474-479, parent: platform/39500000.gpio, 39500000.gpio:

gpiochip0: GPIOs 480-511, parent: platform/394f0000.gpio, 394f0000.gpio:
gpio-505 (                    |reset               ) out hi
root@ubuntu:~#
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/kernel/debug/gpio
gpiochip7: GPIOs 362-377, parent: i2c/9-0027, tpt29555a, can sleep:
gpio-362 (DES0_POC_EN         )
gpio-363 (DES1_POC_EN         )
gpio-364 (DES2_POC_EN         )
gpio-365 (DES3_POC_EN         )
gpio-366 (NC_4                )
gpio-367 (NC_5                )
gpio-368 (AMS3042_PORSTN2     |ep-ponrst           ) out hi ACTIVE LOW
gpio-369 (MAIN_CAN_STB        |sysfs               ) out hi
gpio-370 (DES3_POC_INT        )
gpio-371 (DES2_POC_INT        )
gpio-372 (ALERT               )
gpio-373 (DES1_POC_INT        )
gpio-374 (DES0_POC_INT        )
gpio-375 (UPE_CLKREQ3         )
gpio-376 (ASM2806_PCIE_RST    |switch-perst        ) out hi ACTIVE LOW
gpio-377 (ASM3042_PCIE_RSTN0  |ep-perst            ) out hi ACTIVE LOW

gpiochip6: GPIOs 378-393, parent: i2c/9-0024, tpt29555a, can sleep:
gpio-378 (88X3520_P0_RESET    )
gpio-379 (88X3520_P1_RESET    )
gpio-380 (M2.E_PCIE_RST       |ep-perst            ) out hi ACTIVE LOW
gpio-381 (M2.E_WIFI_REG       |ep-ponrst           ) out hi ACTIVE LOW
gpio-382 (M2.E_BT_REG         )
gpio-383 (M2.E_SDIO_RST       )
gpio-384 (M2.E_BT_DEVICE_WAKE )
gpio-385 (RTL8211_PHY3_PHYRSTB|reset               ) out hi ACTIVE LOW
gpio-386 (RTL8211_PHY2_PHYRSTB|reset               ) out hi ACTIVE LOW
gpio-387 (NC_11               )
gpio-388 (NC_12               )
gpio-389 (NC_13               )
gpio-390 (NC_14               )
gpio-391 (NC_15               )
gpio-392 (NC_16               )
gpio-393 (NC_17               )

gpiochip5: GPIOs 394-401, parent: i2c/9-0020, tpt29554a, can sleep:
gpio-394 (ASM3042_PORSTN0     |ep-ponrst           ) out hi ACTIVE LOW
gpio-395 (SL6243A_RESET       )
gpio-396 (M.2M_PCIE_CLKREQ    )
gpio-397 (M.2M_PCIE_RST       |ep-perst            ) out hi ACTIVE LOW
gpio-398 (ASM3042_PCIE_RSTN2  |ep-perst            ) out hi ACTIVE LOW
gpio-399 (ASM3042_PCIE_RSTN1  |ep-perst            ) out hi ACTIVE LOW
gpio-400 (M2.M_ALERT          )
gpio-401 (ASM3042_PORSTN1     |ep-ponrst           ) out hi ACTIVE LOW

gpiochip4: GPIOs 402-428, parent: platform/390b0000.gpio, 390b0000.gpio:

gpiochip3: GPIOs 429-444, parent: platform/37130000.gpio, 37130000.gpio:

gpiochip2: GPIOs 445-447, parent: platform/33818000.gpio, 33818000.gpio:

gpiochip1: GPIOs 448-479, parent: platform/33814000.gpio, 33814000.gpio:
gpio-448 (                    |scl                 ) out lo
gpio-449 (                    |sda                 ) in  lo
gpio-450 (                    |scl                 ) out lo
gpio-451 (                    |sda                 ) in  lo
gpio-479 (                    |reset               ) out hi

gpiochip0: GPIOs 480-511, parent: platform/33810000.gpio, 33810000.gpio:
gpio-496 (                    |scl                 ) out lo
gpio-497 (                    |sda                 ) in  lo
gpio-498 (                    |scl                 ) out lo
gpio-499 (                    |sda                 ) in  lo
gpio-500 (                    |scl                 ) out lo
gpio-501 (                    |sda                 ) in  lo
gpio-502 (                    |scl                 ) out lo
gpio-503 (                    |sda                 ) in  lo
gpio-504 (                    |scl                 ) out lo
gpio-505 (                    |sda                 ) in  lo
gpio-506 (                    |scl                 ) out lo
gpio-507 (                    |sda                 ) in  lo
gpio-510 (                    |scl                 ) out lo
gpio-511 (                    |sda                 ) in  lo
root@drobot:~#
```

</DocScope>

### Calculating gpio-index

kernel_index = base + offset; offset is obtained from the device tree, and base is obtained from `/sys/kernel/debug/gpio`.

<DocScope products="RDK S100">

Taking pin `sensor8_err` as an example. Checking `drobot-s100-pinctrl.dtsi` shows that its corresponding controller is `video_port0: gpio@360b0000` with offset 13. Checking `/sys/kernel/debug/gpio` again, the base corresponding to this controller is 439. Therefore the gpio-index of this pin is: 439 + 13 = 452.

</DocScope>
<DocScope products="RDK S600">

Taking pin `cam_sensor0_err` as an example. Checking `drobot-s600-pinctrl.dtsi` shows that its corresponding controller is `cam_port0: gpio@37130000` with offset 8. Checking `/sys/kernel/debug/gpio` again, the base corresponding to this controller is 429. Therefore the gpio-index of this pin is: 429 + 8 = 437.

</DocScope>

### Obtaining offset from the Device Tree

In the controller's GPIO function pin list, the pin's sequence number is its position in the list (counting from 0).

<DocScope products="RDK S100">

`video_sensor8_err` corresponds to the `video_port0: gpio@360b0000` controller. In the pins list of `video_gpio`, counting from 0 it is the 13th (the 14th item in the list), so the offset is 13. The first item in the list, `video_gnss_int`, has an offset of 0, and subsequent items increase in order.

```bash
pinctrl_video: pinctrl@36090000 {
   compatible = "drobot,s100-pinctrl";
   reg = <0x0 0x36090000 0x0 0x1000>,
         <0x0 0x360a0000 0x0 0x1000>;
   pctldev-name = "video";
   status = "okay";

   video_gpio: video_gpio_func {
      pinmux {
         function = "video_gpio";
         pins = "video_gnss_int", "video_peri_rsto",
                  "video_cam_pint", "video_sd_1v8", "video_sd_bus_pow",
                  "video_sensor0_err", "video_sensor1_err",
                  "video_sensor2_err", "video_sensor3_err", "video_sensor4_err",
                  "video_sensor5_err", "video_sensor6_err",
                  "video_sensor7_err", "video_sensor8_err",
                  "video_sensor9_err", "video_sensor10_err", "video_sensor11_err";
      };
      pinconf {
         pins = "video_gnss_int", "video_peri_rsto",
                  "video_cam_pint", "video_sd_1v8", "video_sd_bus_pow",
                  "video_sensor0_err", "video_sensor1_err",
                  "video_sensor2_err", "video_sensor3_err", "video_sensor4_err",
                  "video_sensor5_err", "video_sensor6_err",
                  "video_sensor7_err", "video_sensor8_err",
                  "video_sensor9_err", "video_sensor10_err", "video_sensor11_err";
         drive-strength = <1>;
      };
   };
}
```

</DocScope>

<DocScope products="RDK S600">

`cam_sensor0_err` uses the `cam_lpwm2_dout0` pin and corresponds to the `cam_port0: gpio@37130000` controller. In the pins list of `cam_gpio`, counting from 0 it is the 8th (the 9th item in the list), so the offset is 8.

```bash
pinctrl_cam: pinctrl@37121000 {
   compatible = "drobot,s600-pinctrl";
   reg = <0x0 0x37121000 0x0 0x1000>,
         <0x0 0x37125000 0x0 0x1000>;
   pctldev-name = "cam";
   status = "okay";

   cam_gpio: cam_gpio_func {
      pinmux {
         function = "cam_gpio";
         pins = "cam_lpwm0_dout0", "cam_lpwm0_dout1",
                "cam_lpwm0_dout2", "cam_lpwm0_dout3", "cam_lpwm1_dout0",
                "cam_lpwm1_dout1", "cam_lpwm1_dout2",
                "cam_lpwm1_dout3", "cam_lpwm2_dout0", "cam_lpwm2_dout1",
                "cam_lpwm2_dout2", "cam_lpwm2_dout3", "cam_lpwm3_dout0",
                "cam_lpwm3_dout1", "cam_lpwm3_dout2",
                "cam_lpwm3_dout3";
      };
      pinconf {
         pins = "cam_lpwm0_dout0", "cam_lpwm0_dout1",
                "cam_lpwm0_dout2", "cam_lpwm0_dout3", "cam_lpwm1_dout0",
                "cam_lpwm1_dout1", "cam_lpwm1_dout2",
                "cam_lpwm1_dout3", "cam_lpwm2_dout0", "cam_lpwm2_dout1",
                "cam_lpwm2_dout2", "cam_lpwm2_dout3", "cam_lpwm3_dout0",
                "cam_lpwm3_dout1", "cam_lpwm3_dout2",
                "cam_lpwm3_dout3";
         drive-strength = <1>;
      };
   };

   cam_sensor0_err: cam_sensor0_err_func {
      pinmux {
         function = "cam_sensor0_err";
         pins = "cam_lpwm2_dout0";
      };
      pinconf {
         pins = "cam_lpwm2_dout0";
         drive-strength = <1>;
      };
   };
}
```

</DocScope>

## FAQ

### GPIO output level does not match expectations

**Cause**: The direction is not set to `out`, the pin multiplexing is not switched to the GPIO function, or the calculated `gpio-index` is incorrect.

**Solution**: Use `cat /sys/kernel/debug/gpio` to view the current usage status, and `echo out > direction` to set the direction. Then recheck the index using `kernel_index = base + offset` as described in "Calculating gpio-index".

### Reading GPIO value never changes

**Cause**: The direction is still `out` (reading in output state reads the output level), or the actual pin level is indeed fixed.

**Solution**: Use `echo in > direction` to switch to input, then read `value`; if it still does not change, use a multimeter to measure the actual pin level.
