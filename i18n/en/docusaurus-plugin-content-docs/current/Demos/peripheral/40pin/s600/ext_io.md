---
sidebar_position: 1
title: "Pin Definitions and Applications (RDK S600)"
sidebar_products: RDK S600
sidebar_label: "Pin Definitions and Applications"
description: "RDK S600 expansion pin definitions and GPIO read/write examples"
---

# Pin Definitions and Applications

## Overview

The development board has multiple latching connectors for convenient peripheral expansion. The latching connectors have a latch that automatically locks after the plug is inserted, preventing loosening due to vibration or pulling. This chapter introduces the interface definitions and how to use the GPIO read/write examples.

The board's `/app/40pin_samples/` directory provides predefined test code for multiple pin functions, including GPIO input/output tests, I2C, SPI, UART, and more. All examples are written in Python. For details, see the other modules in this chapter.

:::tip
The pins mentioned below are for illustration only. Port values vary by platform, and the actual situation on your board prevails. You can also directly use the code in the `/app/40pin_samples/` directory, which has been verified on the board.
:::

## Expansion Pin Header Definition{#pin_define}

The RDK S600 has two 10-pin latching connectors, one 12-pin latching connector, and one 14-pin latching connector for convenient peripheral expansion. The interface definitions are as follows:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_s600_mainboard_pin.png" alt="Expansion pin header definition photo" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::note
The above latching connectors are 1.25mm pitch wire-to-board connectors (such as the XKB X1251WRS series). Wiring requires the matching latching plug (housing + crimp terminals); 2.54mm dupont wires cannot be inserted directly.
:::

Among them, J19 (14-pin) is a PCM+I2C interface originally used for connecting an audio daughter board. The example in this document uses its PCM pins (multiplexed as GPIO); this group of pins uses **1.8V** logic levels.

## Environment Preparation

Use the matching latching plug to crimp and bring out two pins on J19 (the 14-pin latching connector):

- `PCM1_DATA0_1V8` (J19 pin 4): input pin, connected to a button or level source;
- `PCM1_FSYNC_1V8` (J19 pin 3): output pin, connected to an LED or multimeter.

## Code Location

All example code in this chapter is located in the on-board `/app/40pin_samples/` directory and includes 9 Python scripts:

```text
/app/40pin_samples/
├── button_event.py      # Edge event detection example
├── button_interrupt.py  # Edge event handling via interrupts example
├── button_led.py        # Button input controls LED output example
├── gpio_rw_demo.py      # GPIO read/write demo (used in this document)
├── simple_input.py      # GPIO input example
├── simple_out.py        # GPIO output example
├── test_i2c.py          # I2C bus scan and read/write example
├── test_serial.py       # UART loopback test example
└── test_spi.py          # SPI loopback test example
```

## How to Use

This document uses `/app/40pin_samples/gpio_rw_demo.py` to demonstrate GPIO read/write in output mode and input mode respectively.

```bash
root@drobot:~# cd /app/40pin_samples/
```

**Output mode**: cyclically toggles and prints the level of the `PCM1_FSYNC_1V8` output pin. The default interval is 3 seconds:

```bash
root@drobot:/app/40pin_samples# python3 gpio_rw_demo.py output
```

You can append an interval in seconds to the command, for example, to change it to 5 seconds:

```bash
root@drobot:/app/40pin_samples# python3 gpio_rw_demo.py output 5
```

**Input mode**: reads the level of the `PCM1_DATA0_1V8` input pin and **prints only when the level changes**:

```bash
root@drobot:/app/40pin_samples# python3 gpio_rw_demo.py input
```

Both modes exit when you press `Ctrl+C`.

## Expected Result

**Output mode**: the serial port prints the current output level every 3 seconds. You can also use a multimeter to measure the voltage of `PCM1_FSYNC_1V8` relative to GND; it should toggle synchronously between 0V and 1.8V.

```bash
root@drobot:/app/40pin_samples# python3 gpio_rw_demo.py output
Output mode: pin 3 (PCM1_FSYNC), interval 3s. Press CTRL+C to exit
Output pin 3 (PCM1_FSYNC): LOW
Output pin 3 (PCM1_FSYNC): HIGH
Output pin 3 (PCM1_FSYNC): LOW
```

**Input mode**: the text in brackets is the board silkscreen name. Manually connect `PCM1_DATA0_1V8` to GND (low level) or 1.8V (high level); each switch prints one line:

```bash
root@drobot:/app/40pin_samples# python3 gpio_rw_demo.py input
Input mode: pin 4 (PCM1_DATA0). Press CTRL+C to exit
Input pin 4 (PCM1_DATA0): LOW
Input pin 4 (PCM1_DATA0): HIGH
Input pin 4 (PCM1_DATA0): LOW
```

:::info
In the output, `pin 3` and `pin 4` are BOARD-coded numbers. The text in parentheses is the pin's board silkscreen name (without the `_1V8` suffix), which is consistent with the Pin Name displayed by `hb_gpioinfo`.
:::

## FAQ

### No serial output when toggling the level in input mode

**Cause**: The input mode of `gpio_rw_demo.py` prints only when the level changes; the input pin `PCM1_DATA0_1V8` remains at the same level continuously (floating or fixed to 1.8V/GND).

**Solution**: Confirm that the wire is indeed switched between GND and 1.8V. Note that the S600 expansion connectors do not provide a 1.8V power supply; you need to bring it out from `VDDIO_MCU_1V8` on J15. **Never connect 5V, as it will damage the 1.8V IO**.

### Input level reading is uncertain

**Cause**: The input pin has no internal pull-up or pull-down, so the level is indeterminate when floating.

**Solution**: Connect the input pin to a defined level (GND or 1.8V); do not leave it floating.

### No level change measured on the output pin

**Cause**: No external measurement point is connected to the output pin, or the multimeter is not properly grounded.

**Solution**: Confirm that the latching plug is crimped correctly. `PCM1_FSYNC_1V8` is an output; connect one lead of the multimeter to the pin and the other to GND to observe the 0V/1.8V toggle, or connect an LED to observe it turning on and off.
