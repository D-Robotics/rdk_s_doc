---
sidebar_position: 1
title: "Pin Definitions and Applications (RDK S100)"
sidebar_products: RDK S100
sidebar_label: "Pin Definitions and Applications"
description: "RDK S100 40-pin expansion pin definitions and GPIO read/write examples"
---

# Pin Definitions and Applications

## Overview

The development board has a 40-pin expansion header for convenient peripheral expansion. This chapter introduces its interface definitions and how to use the GPIO read/write examples.

The board's `/app/40pin_samples/` directory provides predefined test code for multiple pin functions, including GPIO input/output tests, PWM, I2C, SPI, UART, and more. All examples are written in Python. For details, see the other modules in this chapter.

:::tip
The pins mentioned below are for illustration only. Port values vary by platform, and the actual situation on your board prevails. You can also directly use the code in the `/app/40pin_samples/` directory, which has been verified on the board.
:::

## Expansion Pin Header Definition{#40pin_define}

The RDK S100 has a 40-pin header for convenient peripheral expansion. Its digital IOs are designed for 3.3V logic levels. The interface definitions are as follows:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_mainboard_40pin.png" alt="Expansion pin header definition diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::info
In the interface definitions, pins named `40PIN_GPIO[x]_3V3` are GPIOs provided by an I2C IO expander device. They are not managed by the Pinctrl controller, have no other functions to multiplex, do not require Pinmux configuration in the dts, and can only be used as **GPIO**.
:::

:::warning
When the `I2C4_SDA_3V3`, `I2C4_SCL_3V3`, `I2C5_SDA_3V3`, `I2C5_SCL_3V3`, `UART2_TX_3V3`, and `UART2_RX_3V3` signals are used as **GPIO**, do not connect external pull-down resistors.
:::

## Environment Preparation

Use dupont wires to connect two pins on the 40-pin header:

- `SPI0_CS0_3V3` (pin 24): input pin, connected to a button or level source;
- `SPI0_CLK_3V3` (pin 23): output pin, connected to an LED or multimeter.

## Code Location

All example code in this chapter is located in the on-board `/app/40pin_samples/` directory and includes 10 Python scripts:

```text
/app/40pin_samples/
├── button_event.py      # Edge event detection example
├── button_interrupt.py  # Handle edge events via interrupts example
├── button_led.py        # Control LED output from button input example
├── gpio_rw_demo.py      # GPIO read/write demo (used in this article)
├── simple_input.py      # GPIO input example
├── simple_out.py        # GPIO output example
├── simple_pwm.py        # PWM output example
├── test_i2c.py          # I2C bus scan and read/write example
├── test_serial.py       # UART loopback test example
└── test_spi.py          # SPI loopback test example
```

## How to Use

This document uses `/app/40pin_samples/gpio_rw_demo.py` to demonstrate GPIO read/write in output mode and input mode respectively.

```bash
root@ubuntu:~# cd /app/40pin_samples/
```

**Output mode**: cyclically toggles and prints the level of the `SPI0_CLK_3V3` (pin 23) output pin. The default interval is 3 seconds:

```bash
root@ubuntu:/app/40pin_samples# python3 gpio_rw_demo.py output
```

You can append an interval in seconds to the command, for example, to change it to 5 seconds:

```bash
root@ubuntu:/app/40pin_samples# python3 gpio_rw_demo.py output 5
```

**Input mode**: reads the level of the `SPI0_CS0_3V3` (pin 24) input pin and **prints only when the level changes**:

```bash
root@ubuntu:/app/40pin_samples# python3 gpio_rw_demo.py input
```

Press `Ctrl+C` to exit either mode.

## Expected Result

**Output mode**: the serial port prints the current output level every 3 seconds. You can also use a multimeter to measure the voltage of `SPI0_CLK_3V3` relative to GND; it should toggle synchronously between 0V and 3.3V.

```bash
root@ubuntu:/app/40pin_samples# python3 gpio_rw_demo.py output
Output mode: pin 23 (SPI_SCLK), interval 3s. Press CTRL+C to exit
Output pin 23 (SPI_SCLK): LOW
Output pin 23 (SPI_SCLK): HIGH
Output pin 23 (SPI_SCLK): LOW
```

**Input mode**: the text in brackets is the board silkscreen name. Connect `SPI0_CS0_3V3` to 3.3V to read a high level, then switch it to GND to read a low level. Each switch prints one line:

```bash
root@ubuntu:/app/40pin_samples# python3 gpio_rw_demo.py input
Input mode: pin 24 (SPI_CSN). Press CTRL+C to exit
Input pin 24 (SPI_CSN): HIGH
Input pin 24 (SPI_CSN): LOW
```

:::info
In the output, `pin 23` and `pin 24` are BOARD-coded numbers. The text in parentheses is the pin's board silkscreen name (without the `_3V3` suffix), which is consistent with the Pin Name displayed by `hb_gpioinfo`.
:::

:::note
`SPI0_CS0_3V3` is routed through an onboard level shifter and **has a weak pull-up**: when left floating or disconnected from any level, it still reads a high level. To read a low level, you must actively connect it to GND.
:::

## FAQ

### No serial output when toggling the level in input mode

**Cause**: The input mode of `gpio_rw_demo.py` prints only when the level changes; the input pin remains at the same level continuously (floating or fixed to 3.3V/GND).

**Solution**: Confirm that the wire is indeed switched between GND and 3.3V. On the 40-pin header, you can directly use 3.3V; **never connect 5V, as it will damage the 3.3V IO**.

### Input level always reads high

**Cause**: `SPI0_CS0_3V3` is routed through an onboard level shifter and has a weak pull-up. After the external level is disconnected, the pin is pulled up to a high level and will not automatically fall back to a low level.

**Solution**: To read a low level, actively connect `SPI0_CS0_3V3` to GND.

### No level change measured on the output pin

**Cause**: No external measurement point is connected to the output pin, or the multimeter is not properly grounded.

**Solution**: Confirm that the dupont wire connection is correct. `SPI0_CLK_3V3` is an output; connect one lead of the multimeter to the pin and the other to GND to observe the 0V/3.3V toggle, or connect an LED to observe it turning on and off.
