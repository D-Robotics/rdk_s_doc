---
sidebar_position: 6
title: "SPI Application (RDK S100)"
sidebar_products: RDK S100
sidebar_label: "SPI Application"
description: "Usage and loopback test of SPI0 on the RDK S100 40-pin header"
---

# SPI Application

## Overview

This example demonstrates the RDK S100 40-pin **SPI0** loopback test: after shorting MISO and MOSI, use the on-board script `/app/40pin_samples/test_spi.py`; `spidev` sends `[0x55, 0xAA]` and verifies whether the read-back data matches the sent value.

Physical pins `19、21、23、24、26` correspond to MOSI, MISO, SCLK, CS0, and CS1 respectively, supporting 2 chip selects with 3.3V IO levels.

Run the test program example on the board:

```shell
root@ubuntu:/app/40pin_samples# python3 test_spi.py
List of enabled spi controllers:
/dev/spidev0.0
/dev/spidev0.1
Please input SPI bus num (default 0):0
Please input SPI cs num (default 0):0
Starting demo now! Press CTRL+C to exit
0x55 0xAA
0x55 0xAA
```

:::tip
The pins mentioned below are for illustration only; port values differ across platforms, and the actual situation prevails. You can also directly use the code under the `/app/40pin_samples/` directory, which has been verified on the board.
:::

## Environment Preparation

- **Hardware**: RDK S100 development board; 40-pin dupont wire or jumper cap for shorting MISO (Pin 21) and MOSI (Pin 19)

  <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/03_Basic_Application/03_40pin_user_guide/image/40pin_user_guide/image-rdk_s100_spi.png" alt="SPI loopback test: MISO and MOSI shorted with a jumper cap" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **System**: RDK OS is already flashed and booted
- **Dependencies**: Python3 and the `spidev` library are pre-installed in the system; no additional installation is required

## Code Location

- On-board path: `/app/40pin_samples/test_spi.py`
- SDK path: `hobot-io-samples/debian/app/40pin_samples/test_spi.py`
- Directory structure:

```text
/app/40pin_samples/
└── test_spi.py    # SPI loopback test script
```

## How to Use

### Import the spidev Library

The on-board SPI loopback test uses the Python `spidev` library to access `/dev/spidev*` character devices. The script must first import the library and create an `SpiDev` object.

This document recommends using the pre-installed on-board script `/app/40pin_samples/test_spi.py` directly; the import method is as follows:

Note: `spidev` interacts with the kernel SPI subsystem through character device nodes and does not directly operate registers.

```python
import spidev

spi = spidev.SpiDev()
```

### Run the Loopback Test

Execute the test script in the pre-installed directory on the board:

```shell
root@ubuntu:/app/40pin_samples# python3 test_spi.py
```

Note: Before running, you must complete the MISO/MOSI shorting described in [Environment Preparation](#environment-preparation); if not shorted, the program can still run, but the read-back data cannot be used as evidence of successful loopback.

### Select the SPI Device Node

After startup, the program lists the currently available SPI controllers and interactively asks for the bus number and chip select number. SPI0 provides two chip selects, with the following correspondence:

- `spidev0.0`: `bus num = 0`, `cs num = 0`
- `spidev0.1`: `bus num = 0`, `cs num = 1`

According to the hardware layout, we test `spidev0.0`, that is, press Enter directly for both `bus num` and `cs num` to use the default value `0`.

Note: The above parameters are entered interactively at runtime, not as command-line options; press `Ctrl+C` to exit the test. The script sets the SPI rate to 12 MHz and uses `xfer2` to send `[0x55, 0xAA]`, then reads back the data.

```python
spi.open(int(spi_bus), int(spi_device))
spi.max_speed_hz = 12000000
resp = spi.xfer2([0x55, 0xAA])
```

## Expected Result

- **Run command**: `python3 /app/40pin_samples/test_spi.py`
- **Success indicators**: The terminal continuously displays `0x55 0xAA`, and the read-back data matches the sent `[0x55, 0xAA]`
- **Troubleshooting**: If `0xFF 0xFF` appears, check whether MISO/MOSI are shorted; if `open spi failed` appears, check whether SPI is enabled and whether `bus num` / `cs num` match the device node
- **Result preview**: The terminal output on successful loopback is as follows; for the hardware shorting method, see the connection diagram in [Environment Preparation](#environment-preparation)

```text
List of enabled spi controllers:
/dev/spidev0.0
/dev/spidev0.1
Please input SPI bus num (default 0):0
Please input SPI cs num (default 0):0
Starting demo now! Press CTRL+C to exit
0x55 0xAA
0x55 0xAA
```

When MISO/MOSI are not shorted, the typical output is (measured on this board):

```text
Starting demo now! Press CTRL+C to exit
0xFF 0xFF
0xFF 0xFF
```

## Software Architecture Description

The SPI loopback test data flow is as follows: `test_spi.py` uses `spidev` to access `/dev/spidev0.x`; the kernel SPI subsystem drives the SPI0 controller, and the MOSI → MISO hardware loopback is completed through the 40-pin header.

```mermaid
flowchart TD
    A["test_spi.py"] --> B["spidev"]
    B --> C["/dev/spidev0.x"]
    C --> D["Linux SPI subsystem"]
    D --> E["SPI0 controller"]
    E --> F["40-pin MOSI/MISO"]
    F --> G["MISO ↔ MOSI hardware short"]
```

## FAQ

### `open spi failed` is reported

**Cause**: The SPI controller is not enabled, or the bus number/chip select number is entered incorrectly.

**Solution**: Confirm that SPI0 is enabled; the two chip selects of SPI0 correspond to `bus num = 0`, `cs num = 0` or `1`.

### The read-back data does not match the written value

**Cause**: MISO and MOSI are not shorted, so MISO is at its default level.

**Solution**: Short MISO and MOSI as described in [Environment Preparation](#environment-preparation) and try again. When successful, `0x55 0xAA` should be printed.
