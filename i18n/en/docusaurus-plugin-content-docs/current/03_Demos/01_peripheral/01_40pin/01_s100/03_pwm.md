---
sidebar_position: 3
title: "PWM Application (RDK S100)"
sidebar_products: RDK S100
sidebar_label: "PWM Application"
description: "Usage and test routines of LPWM on the RDK S100 40-pin header"
---

# PWM Application

## Overview

This example uses the on-board script `/app/40pin_samples/simple_pwm.py` to output a square wave on the 40-pin **hardware LPWM** pin and verifies the PWM function by automatically sweeping the duty cycle.

On the RDK S100 40-pin expansion header, only **physical pins `32` and `33`** support hardware PWM (backed by the two **LPWM1** outputs); `Hobot.GPIO` **does not provide** software-emulated PWM. By default, the script outputs on **Pin 33** (`LPWM1_DOUT0`) at **48 kHz**, with the duty cycle starting at **25%** and changing by **5%** every **0.25 s**, cycling back and forth between 0% and 100%. You can use an oscilloscope or logic analyzer to measure the waveform on Pin 33 relative to GND (the terminal does not print duty cycle values).

Run the test program example on the board:

```shell
root@ubuntu:/app/40pin_samples# python3 simple_pwm.py
PWM running. Press CTRL+C to exit.
```

:::tip
The pins mentioned below are for illustration only. Port values vary by platform, and the actual situation on your board prevails. You can also directly use the code in the `/app/40pin_samples/` directory, which has been verified on the board.
:::

## Environment Preparation

### Hardware Checklist

| Item | Description |
|------|-------------|
| RDK S100 development board (40-pin form factor) | RDK OS is already flashed; **the 30-pin hardware form factor does not support PWM**, and the script will prompt and exit |
| Oscilloscope or logic analyzer (recommended) | Connect the probe to **Pin 33** (or Pin 32) and **GND** to observe the square wave and duty cycle changes |
| Dupont wires (optional) | Connect the PWM pin to an external LED and current-limiting resistor to roughly check whether there is output (at high frequencies, the human eye may only see brightness changes) |

### PWM Pins and LPWM Channels

Only the following two pins on the 40-pin header support `Hobot.GPIO` hardware PWM (BOARD numbering):

| Physical Pin (BOARD) | Signal Name | LPWM Channel | Script Default |
|----------------------|-------------|--------------|----------------|
| **33** | `LPWM1_DOUT0` | `lpwm1` channel 0 | **Yes** (`output_pin = 33`) |
| **32** | `LPWM1_DOUT1` | `lpwm1` channel 1 | Can change `output_pin = 32` to test |

For pin locations, see the diagram in [Pin Definitions](./01_40pin_define.md#40pin_define).

### Pre-Power-On Checks

1. Confirm that the development board is in the **40-pin** form factor (not 30-pin).
2. Confirm that Pins `32` and `33` are **not occupied by other functions** (do not conflict with camera, expansion modules, etc.).
3. If using an oscilloscope, clamp the probe ground lead to **GND** and connect the signal lead to Pin `33` or `32`.

### System and Software

- **System**: RDK OS is already flashed and you can log in as `root@ubuntu`
- **Dependencies**: Python3 and `Hobot.GPIO` (pre-installed on the board; see [GPIO Application](./02_gpio.md))

## Code Location

- On-board path: `/app/40pin_samples/simple_pwm.py`
- SDK path: `hobot-io-samples/debian/app/40pin_samples/simple_pwm.py`
- Directory structure:

```text
/app/40pin_samples/
└── simple_pwm.py    # LPWM duty cycle sweep example
```

## How to Use

### Import the Hobot.GPIO Library

On-board PWM is configured through the Python `Hobot.GPIO` library to use hardware LPWM channels. This document uses the on-board script `/app/40pin_samples/simple_pwm.py`:

Note: `Hobot.GPIO` outputs waveforms through the kernel PWM/LPWM subsystem and does not implement software PWM; only Pins `32` and `33` can call `GPIO.PWM()`.

```python
import Hobot.GPIO as GPIO

GPIO.setmode(GPIO.BOARD)
p = GPIO.PWM(output_pin, 48000)
```

### Run the PWM Demo

Execute the following in the pre-installed directory on the board:

```shell
root@ubuntu:/app/40pin_samples# python3 simple_pwm.py
```

Note: A **40-pin** hardware form factor is required. After running, if the terminal prints `PWM running. Press CTRL+C to exit.`, PWM has started. The duty cycle sweeps automatically in the background. Press `Ctrl+C` to exit and release the pin.

### Configure PWM Parameters

You can modify the following key parameters in the script (save the changes before running):

| Parameter | Description | Script Default |
|-----------|-------------|----------------|
| `output_pin` | BOARD physical pin number; only `32` or `33` | `33` |
| `GPIO.PWM(..., freq)` | Output frequency (Hz); the underlying layer converts the period with 1 µs resolution. Reference frequency range: **123 Hz-2 MHz** (at 50% duty cycle) | `48000` |
| Initial duty cycle `val` | `p.start(val)` and the first `ChangeDutyCycle` | `25` (%) |
| Sweep step `incr` | Change per `0.25 s` | `5` (%) |

The core logic for cycling the duty cycle between 0% and 100% is as follows:

```python
p = GPIO.PWM(output_pin, 48000)
val = 25
incr = 5
p.ChangeDutyCycle(val)
p.start(val)

while True:
    time.sleep(0.25)
    if val >= 100:
        incr = -incr
    if val <= 0:
        incr = -incr
    val += incr
    p.ChangeDutyCycle(val)
```

### Test Code

The complete on-board script is as follows:

```python
#!/usr/bin/env python3
import sys
import signal
import Hobot.GPIO as GPIO
import time


def signal_handler(signal, frame):
    sys.exit(0)


# 40-pin PWM-capable pins: 32 and 33; when using PWM, make sure the pin is not occupied by other functions
# The 30-pin hardware specification does not support PWM

def format_get():
    board_id = GPIO.gpio_pin_data.parse_boardid()
    if GPIO.gpio_pin_data.if_s100_40pin(board_id):
        return 40
    else:
        return 30


def main():
    format = format_get()
    if format == 30:
        print("Current hardware pin does not support PWM")
        sys.exit(0)
    output_pin = 33
    # Pin Setup:
    # Board pin-numbering scheme
    GPIO.setmode(GPIO.BOARD)
    # Supported frequency range: 48KHz ~ 192MHz
    p = GPIO.PWM(output_pin, 48000)
    # Initial duty cycle 25%; increase it by 5% every 0.25s until 100%, then decrease it by 5% every 0.25s
    val = 25
    incr = 5
    p.ChangeDutyCycle(val)
    p.start(val)

    print("PWM running. Press CTRL+C to exit.")
    try:
        while True:
            time.sleep(0.25)
            if val >= 100:
                incr = -incr
            if val <= 0:
                incr = -incr
            val += incr
            p.ChangeDutyCycle(val)
    finally:
        p.stop()
        GPIO.cleanup(output_pin)  # cleanup output_pin GPIO


if __name__ == '__main__':
    signal.signal(signal.SIGINT, signal_handler)
    main()
```

## Expected Result

- **Run command**: `python3 /app/40pin_samples/simple_pwm.py`
- **Success indicators**: The terminal shows `PWM running. Press CTRL+C to exit.` and does not exit abnormally; a stable square wave is measurable on Pin `33` (default), with a frequency of about **48 kHz** (measured on this board at about **47.6 kHz**, a deviation of about 1%, which is normal); the duty cycle changes by about **5%** every **0.25 s**, rising from 25% to 100% and then falling to 0% in the first cycle, after which it cycles roughly between 5% and 100%
- **Troubleshooting**: If `Current hardware pin does not support PWM` is displayed, the board is not in the 40-pin form factor; if there is no waveform, check whether Pins `32` and `33` are occupied, whether the probe is connected to GND, and whether the correct pin is selected; if initialization fails, confirm that no other BOARD pin number that does not support PWM is used
- **Result preview**: Using a logic analyzer on Pin 33, a stable square wave is visible (see figure below). A single sample on this board is about **47.6 kHz** with a duty cycle of about **33%** (pulse width about 7 µs, period about 21 µs); the frequency is close to the configured 48 kHz, and the duty cycle in a single screenshot changes with the script's sweep, so it does not need to match the software-set value at any given moment point by point

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/03_Basic_Application/01_40pin_user_sample/image/40pin_user_sample/image-rdk_100_funcreuse_40pin_pwd_logic_analyzer.png" alt="PWM square wave on Pin 33 captured by a logic analyzer" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

```text
root@ubuntu:/app/40pin_samples# python3 simple_pwm.py
PWM running. Press CTRL+C to exit.
```

### Software Architecture Description

`simple_pwm.py` configures the LPWM frequency and duty cycle through `Hobot.GPIO.PWM`, drives the `lpwm1` controller through the kernel **LPWM/PWM subsystem**, and finally outputs the square wave on Pins `32` and `33` of the 40-pin header.

```mermaid
flowchart TD
    A["simple_pwm.py"] --> B["Hobot.GPIO.PWM"]
    B --> C["Linux PWM / LPWM subsystem"]
    C --> D["lpwm1 controller"]
    D --> E["40-pin Pin 32 / 33"]
    E --> F["Oscilloscope / peripheral"]
```

For underlying driver and sysfs debugging methods, see the [PWM Driver Debugging Guide](../../../../07_Advanced_development/04_driver_development/07_driver_pwm.md).

## FAQ

### Message `Current hardware pin does not support PWM` is displayed

**Cause**: The board is currently in the **30-pin** hardware form factor, which has no 40-pin LPWM pins.

**Solution**: Run on an RDK S100 **40-pin** development board; on the 40-pin header, only Pins `32` and `33` support this example.

### No waveform output

**Cause**: Pins `32` and `33` are occupied by other functions, the measurement point or ground lead is connected incorrectly, or an unsupported BOARD pin number is used.

**Solution**: Confirm that the pin is not occupied by another multiplexed function; connect the oscilloscope probe to Pin `33` (default) and GND; you can change `output_pin = 32` to compare the two outputs.

### PWM channel initialization failure is reported

**Cause**: The selected pin does not support hardware PWM, or the frequency parameter is outside the supported range.

**Solution**: Use only Pins `32` and `33`. The upper frequency limit is about 2 MHz; the lower limit rises as the duty cycle increases (about 123 Hz at 50% duty cycle). Exceeding the usable range reports `Numerical result out of range`; if there are no special requirements, it is recommended to use the default value `48000`.

### Duty cycle changes are not visible in the terminal

**Explanation**: The script prints only one line of prompts at startup; the duty cycle sweep runs in the background and **does not** print percentages line by line. Observe waveform changes with an oscilloscope or logic analyzer.
