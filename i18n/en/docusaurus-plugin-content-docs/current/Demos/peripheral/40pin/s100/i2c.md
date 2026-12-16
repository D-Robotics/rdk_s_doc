---
slug: /Demos/peripheral/01_40pin/s100/i2c
sidebar_position: 5
title: "I2C Application (RDK S100)"
sidebar_products: RDK S100
sidebar_label: "I2C Application"
description: "Usage and test routines of I2C on the RDK S100 40-pin header"
---

# I2C Application

By default, the RDK S100 enables I2C5 (physical pins 3 and 5) and I2C4 (physical pins 27 and 28) on the 40-pin, with 3.3V IO levels.

:::info

- On the 40-pin header, you need to toggle the DIP switch to select between I2C5 and UART2. See the figure below for the details:

<!-- TODO(F1): uart/i2c diagram reuses audio3.png; likely the wrong schematic, replace with the correct one -->
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/audio3.png" alt="I2C application diagram" style={{ width: '40%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

For pin definitions, refer to [Pin Configuration and Definitions](/Demos/peripheral/01_40pin/s100/01_40pin_define#40pin_define)

:::

See `/app/40pin_samples/test_i2c.py` for detailed information on how to use I2C.

:::tip
The pins mentioned below are for illustration only; port values differ across platforms, and the actual situation prevails. You can also directly use the code under the `/app/40pin_samples/` directory, which has been verified on the board.
:::

## Code Location

The I2C test code is located at `/app/40pin_samples/test_i2c.py` on the board.

## Test Method

- Run the test program `python3 /app/40pin_samples/test_i2c.py`

- It first lists the I2C buses enabled in the current system
- Enter a bus number to scan which peripherals are connected on the current bus
- Enter a peripheral address (hexadecimal number), and the test program reads one byte of data from that peripheral

## Runtime Result

```bash
root@ubuntu:/app/40pin_samples# ./test_i2c.py
Starting demo now! Press CTRL+C to exit
List of enabled I2C controllers:
/dev/i2c-0
/dev/i2c-1
/dev/i2c-2
/dev/i2c-3
/dev/i2c-4
/dev/i2c-5
Please input I2C BUS num (default 0):0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: UU -- -- -- UU -- -- UU -- -- -- UU -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- 44 -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
Please input I2C device num(Hex, e.g. 51):44
Read data from device 0x44 on I2C bus 0
read value= b'\x00'
```

## Test Code

```python
#!/usr/bin/env python3

import sys
import signal
import os
import time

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
    device = input("Please input I2C device num(Hex, e.g. 51):").strip().lower()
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

## FAQ

### Scan results are all `--`

**Cause**: No device is attached to the current I2C bus, or the bus number is selected incorrectly.

**Solution**: Confirm that the peripheral is connected correctly and its address is correct; use `i2cdetect -y -r <bus>` to confirm the bus number.

### `OSError: Remote I/O error` is reported

**Cause**: The specified device address gets no response on this bus.

**Solution**: First use `i2cdetect` to scan and confirm the actual address of the device, then enter the correct address.

## Related Documentation

- [Pin Definitions](/Demos/peripheral/01_40pin/s100/01_40pin_define)
- [I2C Debugging Guide](../../../../Advanced_development/driver_development/driver_i2c_dev.md)
- [C/C++ Demo Programming Guide](../../../demo_support/c_cpp_build.md)
