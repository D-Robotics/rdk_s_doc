---
sidebar_position: 5
title: "I2C Application (RDK S100)"
sidebar_products: RDK S100
sidebar_label: "I2C Application"
description: "Usage and test routines of I2C on the RDK S100 40-pin header"
---

# I2C Application

## Overview

This example uses the on-board script `/app/40pin_samples/test_i2c.py` to perform address scanning and 1-byte read verification on external I2C devices over the 40-pin **I2C5** bus.

**Why an external device is required**: On the 40-pin header, **I2C4** is already used by on-board devices such as the mainboard RTC and fan; it scans as `UU` and is occupied by kernel drivers, so this script cannot read it directly. **I2C5** is only brought out on the 40-pin header; when no expansion device is connected, the bus is empty (the scan shows all `--`). Therefore, you must connect a peripheral through the 40-pin header. This example uses the **Audio Driver HAT REV2** audio daughter board (simply stack it on the 40-pin header; no separate flying wires are needed). Its Codec exposes addresses `0x08`, `0x40`, and `0x42` via I2C5. For wiring and DIP switches, see [Environment Preparation](#environment-preparation).

After connecting the audio daughter board on the board, execute `python3 test_i2c.py`, enter bus `5` to scan, and read addresses `08`/`40`/`42` to complete the verification. For the complete interactive log, see [Expected Result](#expected-result).

:::tip
The pins mentioned below are for illustration only; port values differ across platforms, and the actual situation prevails. You can also directly use the code under the `/app/40pin_samples/` directory, which has been verified on the board.
:::

## Environment Preparation

### Hardware Checklist

| Item | Description |
|------|-------------|
| RDK S100 development board | RDK OS is already flashed |
| Audio Driver HAT REV2 | Waveshare audio daughter board, stacked with the development board via the 40-pin header; for I2C devices and addresses, see the table below |
| — | This example only verifies I2C scanning/reading and **does not require** loading the audio driver or playing/recording audio |

Devices of the audio daughter board on I2C5 (consistent with the [Audio Debugging Guide](../../../../Advanced_development/driver_development/driver_audio.md#hardware-resources)):

| I2C Address | Chip | Function |
|-------------|------|----------|
| `0x08` | ES8156 | Playback Codec (recommended for the read demonstration in this example) |
| `0x40` | ES7210 | Recording Codec (MicArray_0) |
| `0x42` | ES7210 | Recording Codec (MicArray_2) |

### Peripheral Connection

Align and press the Audio Driver HAT REV2 onto the development board's 40-pin header, ensuring that all pins are connected one-to-one and not skewed:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_funcreuse_40pin_i2c_demo_connect.png" alt="Stacking the Audio Driver HAT with the 40-pin I2C5 header" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


### DIP Switches

You must complete the following two DIP switch settings; otherwise, I2C5 or the daughter board will not work properly:

**1. 40-pin I2C5 and UART2 multiplexing** — switch to the **I2C** side (pins 3 and 5 output I2C5_SCL / I2C5_SDA):

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_funcreuse_40pin.png" alt="40-pin UART2/I2C5 DIP switch" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**2. PCM and Wi-Fi multiplexing (when the audio daughter board uses PCM/I2S)** — if you perform audio functions later, you must set the **40 PIN DIP switch to the left and the PCM DIP switch to the right** (see [Audio Daughter Board Usage Instructions](../../../../Advanced_development/driver_development/driver_audio.md#connecting-the-audio-daughter-board-to-the-development-board)). **When only performing this I2C scanning example, it is sufficient that the I2C5 DIP switch is correct and the daughter board is properly seated.**

### Pre-Power-On Checks

1. The daughter board is fully seated on the 40-pin header with no floating pins.
2. The I2C5 DIP switch is set to I2C mode (not UART2).
3. The development board is powered on and has booted to a shell.

### System and Software

- **System**: RDK OS is already flashed, and you can log in as `root@ubuntu`
- **Dependencies**: Python3, `i2cdev`, and `i2c-tools` (`i2cdetect`) are pre-installed in the system

After power-on, you can use the following command to confirm that I2C5 has recognized the daughter board (**measured on this board**):

```shell
root@ubuntu:~# i2cdetect -y -r 5
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         08 -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: 40 -- 42 -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

If the matrix is all `--`, return to this section to check the seating and DIP switches; do not confuse it with I2C4 (bus `4`, pins 27/28, mainboard RTC/fan).

## Code Location

- On-board path: `/app/40pin_samples/test_i2c.py`
- SDK path: `hobot-io-samples/debian/app/40pin_samples/test_i2c.py`
- Directory structure:

```text
/app/40pin_samples/
└── test_i2c.py    # I2C bus scan and read/write example
```

## How to Use

### Import the i2cdev Library

On the board, the Python `i2cdev` library is used to access `/dev/i2c-*` character devices. This document uses the on-board script `/app/40pin_samples/test_i2c.py`:

Note: `i2cdev` interacts with the kernel I2C subsystem through character devices and does not directly operate registers.

```python
from i2cdev import I2C
```

### Run the I2C Scan Test

```shell
root@ubuntu:/app/40pin_samples# python3 test_i2c.py
```

Note: You must have completed the daughter board seating and I2C5 DIP switch settings in [Environment Preparation](#environment-preparation); if the daughter board is not seated, scanning bus `5` shows all `--`.

### Scan Peripheral Addresses on I2C5

After `/dev/i2c-*` is listed, at the prompt `Please input I2C BUS num (default 0):`, enter bus number **`5`** (press Enter directly for the default bus `0`). The script executes `i2cdetect -y -r 5`.

After connecting the Audio Driver HAT REV2, you should see the three addresses **`08`, `40`, and `42`** (see the measured matrix in [Environment Preparation](#system-and-software)). For the read demonstration, it is recommended to try **`08`** (ES8156) first.

Note: Do not use bus `4` (the on-board I2C4 devices are `UU`); a `UU` cell means the driver has occupied the device and it cannot be read directly.

```python
os.system('i2cdetect -y -r ' + bus)
```

### Read Peripheral Data

At the prompt `Please input I2C device num(Hex, e.g. 51):`, enter a hexadecimal address (such as `08` or `42`; `0x08` and `0x42` are also supported). The script reads 1 byte and prints it. On this board, `42` can read back `b'2'`, and `08` can read back `b'\x1c'` (the readback value changes with the chip's internal state; refer to actual measurements).

Note: The address is entered interactively, not as a command-line argument; an invalid bus number or address format prompts an error and waits for input again; press `Ctrl+C` to exit. The script runs in a loop, allowing you to enter a bus number and address multiple times; no register offset is used, and the readback value is only for connectivity verification.

```python
i2c = I2C(device_addr, int(bus))
value = i2c.read(1)
print("read value=", value)
```

### Test Code

The complete on-board script is as follows:

```python
#!/usr/bin/env python3

import sys
import signal
import os

# Import i2cdev
from i2cdev import I2C

def signal_handler(signal, frame):
    sys.exit(0)

def i2cdevTest():
    bus = input("Please input I2C BUS num (default 0):").strip() or "0"
    if not bus.isdigit():
        print("Invalid I2C BUS num: %s" % bus)
        return

    os.system('i2cdetect -y -r ' + bus)
    prompt = "Please input I2C device num(Hex, e.g. 51):"
    device = input(prompt).strip().lower()
    if device.startswith("0x"):
        device = device[2:]
    try:
        device_addr = int(device, 16)
    except ValueError:
        print("Invalid I2C device hex: %s" % device)
        return

    print("Read data from device 0x%x on I2C bus %s" % (device_addr, bus))
    i2c = I2C(device_addr, int(bus))
    value = i2c.read(1)
    i2c.write(value)
    print("read value=", value)
    i2c.close()

if __name__ == '__main__':
    signal.signal(signal.SIGINT, signal_handler)
    print("Starting demo now! Press CTRL+C to exit")
    print("List of enabled I2C controllers:")
    os.system('ls /dev/i2c*')
    while True:
        i2cdevTest()
```

## Expected Result

- **Run command**: `python3 /app/40pin_samples/test_i2c.py`
- **Success indicators**: `/dev/i2c-0` to `/dev/i2c-5` are listed; the scan matrix for bus `5` shows `08`, `40`, and `42`; after entering an address, it prints `read value= b'...'` without `OSError`; the program loops and waits for the next input; press `Ctrl+C` to exit
- **Troubleshooting**: If the matrix is all `--`, the daughter board is not seated or the I2C5 DIP switch is wrong; if bus `4` or a `UU` address is used by mistake, it fails; `Remote I/O error` indicates an incorrect address or an abnormal bus
- **Result preview**: After stacking the Audio Driver HAT REV2, the complete measured session on this board is as follows (including two scan rounds and reads of `42` and `08`); for wiring, see [Environment Preparation](#environment-preparation)

```text
root@ubuntu:/app/40pin_samples# python3 test_i2c.py
Starting demo now! Press CTRL+C to exit
List of enabled I2C controllers:
/dev/i2c-0  /dev/i2c-1  /dev/i2c-2  /dev/i2c-3  /dev/i2c-4  /dev/i2c-5
Please input I2C BUS num (default 0):5
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         08 -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: 40 -- 42 -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
Please input I2C device num(Hex, e.g. 51):42
Read data from device 0x42 on I2C bus 5
read value= b'2'
Please input I2C BUS num (default 0):5
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         08 -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: 40 -- 42 -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
Please input I2C device num(Hex, e.g. 51):08
Read data from device 0x8 on I2C bus 5
read value= b'\x1c'
Please input I2C BUS num (default 0):
```

When the daughter board is not seated, the typical scan output for bus `5` is (all `--`, omitted).

## Software Architecture Description

At runtime, `test_i2c.py` receives a **bus number entered interactively** by the user `N`, scans the bus through `i2cdetect`, reads and writes slave devices through `i2cdev`, and accesses the character device `/dev/i2c-N`; the Linux I2C subsystem then drives the corresponding I2C controller and communicates with the I2C slave devices on the bus through SDA/SCL. The script is **not bound** to a fixed bus; this document selects bus `5` (40-pin I2C5 + Audio Driver HAT) only as an example for the current hardware.

```mermaid
flowchart TD
    A["test_i2c.py"] --> B["User enters bus num N"]
    B --> C["i2cdetect / i2cdev"]
    C --> D["/dev/i2c-N"]
    D --> E["Linux I2C subsystem"]
    E --> F["I2C controller"]
    F --> G["SDA / SCL"]
    G --> H["I2C slave device"]
```

## FAQ

### Scan results are all `--`

**Cause**: The Audio Driver HAT is not seated, has poor contact, or the I2C5 DIP switch is still in UART2 mode; or bus `4` is scanned by mistake.

**Solution**: Check the seating and DIP switches as described in [Environment Preparation](#environment-preparation); run `i2cdetect -y -r 5`; on success, you should see `08`, `40`, and `42`.

### `UU` is scanned or I2C4 is used by mistake

**Cause**: Bus `4` (I2C4, pins 27/28) is used by the mainboard RTC (`0x32`), fan (`0x2f`), etc., and devices occupied by drivers show `UU`.

**Solution**: This example always uses bus `5`; for debugging on-board I2C4 devices, see the [I2C Debugging Guide](../../../../Advanced_development/driver_development/driver_i2c_dev.md).

### `OSError: Remote I/O error` is reported

**Cause**: The address is entered incorrectly or the bus is not ready; some registers require offset access, whereas `test_i2c.py` only reads 1 byte directly.

**Solution**: Use the scanned `08`/`40`/`42` as the reference; try `08` first; confirm the daughter board seating and I2C5 DIP switch.

### Relationship with audio functions

**Explanation**: This example only verifies I2C bus scanning and user-space reading, and **does not require** `modprobe` of the sound card or `aplay`/`arecord`. For recording and playback, see [Audio Application](../../audio.md) and the [Audio Debugging Guide](../../../../Advanced_development/driver_development/driver_audio.md).
