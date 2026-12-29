---
sidebar_position: 4
title: "SPI Application (RDK S600)"
sidebar_products: RDK S600
sidebar_label: "SPI Application"
description: "Usage and loopback test of SPI1 on the RDK S600 14-PIN interface"
---

# SPI Application

The RDK S600 exposes the `SPI1` bus on the 14-PIN latching connector, supporting one chip select with 1.8V IO levels.

See `/app/40pin_samples/test_spi.py` for detailed information on how to use SPI.

:::tip
The pins mentioned below are for illustration only; port values differ across platforms, and the actual situation prevails. You can also directly use the code under the `/app/40pin_samples/` directory, which has been verified on the board.
:::

## Code Location

The `s600_v0p2_enable_spi1` overlay is divided into two places with different purposes: the **code side** and the **board side**:

| Type | Location | Description |
|---|---|---|
| Loopback script (board side) | `/app/40pin_samples/test_spi.py` | Packaged to the board by `hobot-io-samples` |
| SPI1 overlay source file (code side/SDK) | `${SDK}/source/hobot-io-samples/debian/boot/overlays/s600_v0p2_enable_spi1.dtso` | Overlay source; when `mk_debs.sh` compiles `hobot-io-samples`, a `.dtbo` with the same name is generated in the same directory and included in the deb |
| SPI1 overlay binary (board side) | `/boot/overlays/s600_v0p2_enable_spi1.dtbo` | Installed to the board with the `hobot-io-samples` deb; **not used directly from the SDK source directory** |

SPI1 is disabled by default at the board level (`rdk-s600-mcb.dtsi` contains `&spi1 { status = "disabled"; }`). On the 14-pin header, after loading the above overlay in `/boot/config.txt` on the **board**, SPI1 only appears as `/dev/spidev1.0`.

## Loopback Test

Connect MISO and MOSI together on the hardware, then run the SPI test program to perform write and read operations. The expected result is that the data read back is exactly the same as the data written.

### Hardware Connection

Before testing, short MISO and MOSI:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/03_Basic_Application/03_40pin_user_guide/image/40pin_user_guide/image-rdk_s600_spi.png" alt="RDK S600 SPI loopback test hardware connection diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Test Procedure

1. Confirm that the overlay is installed on the board: `ls /boot/overlays/s600_v0p2_enable_spi1.dtbo`
2. Run `cd /boot`, and write the following into `config.txt` (if it does not exist, create it with `sudo nano config.txt`):

    ```text
    dtbo_file_path=/overlays/s600_v0p2_enable_spi1.dtbo
    ```

   In `config.txt`, this is the boot loading path; the actual file is located in `/boot/overlays/`.

3. Run `sudo reboot` to restart the system
4. After reboot, run `python3 /app/40pin_samples/test_spi.py`
5. Select a bus number and chip select number from the printed spi controllers as input options. For example, to test `spidev1.0`, select `bus num` as `1` and `cs num` as `0`, and press Enter to confirm:

```text
List of enabled spi controllers:
/dev/spidev0.0  /dev/spidev1.0
Please input SPI bus num (default 0):1
Please input SPI cs num (default 0):0
```

- After shorting MISO and MOSI, if the program runs correctly it will continuously print `0x55 0xAA`:

```text
Starting demo now! Press CTRL+C to exit
0x55 0xAA
0x55 0xAA
```

- If MISO/MOSI are not shorted (loopback failed), what is read back is the default level of MISO (measured as `0xFF 0xFF` on this board), which does not match the written value:

```text
Starting demo now! Press CTRL+C to exit
0xFF 0xFF
0xFF 0xFF
```

## Test Code

```python
#!/usr/bin/env python3

import sys
import signal
import os
import time

# Import the spidev module
import spidev

def signal_handler(signal, frame):
    sys.exit(0)

def BytesToHex(Bytes):
    return ''.join(["0x%02X " % x for x in Bytes]).strip()

def spidevTest():
    # Set the SPI bus number (0, 1, 2) and chip select (0, 1)
    spi_bus = input("Please input SPI bus num (default 0):").strip() or "0"
    spi_device = input("Please input SPI cs num (default 0):").strip() or "0"
    if not spi_bus.isdigit() or not spi_device.isdigit():
        print("Invalid SPI bus/cs: %s/%s" % (spi_bus, spi_device))
        return

    # Create a spidev object to access spidev-based Python functions.
    spi = spidev.SpiDev()
    # Open the SPI bus handle
    try:
        spi.open(int(spi_bus), int(spi_device))
    except Exception as e:
        print("open spi failed: %s" % e)
        return

    # Set the SPI frequency to 12MHz
    spi.max_speed_hz = 12000000

    print("Starting demo now! Press CTRL+C to exit")

    # Send [0x55, 0xAA]; the received data should also be [0x55, 0xAA]
    try:
        while True:
            resp = spi.xfer2([0x55, 0xAA])
            print(BytesToHex(resp))
            time.sleep(1)

    except KeyboardInterrupt:
        spi.close()

if __name__ == '__main__':
    signal.signal(signal.SIGINT, signal_handler)
    print("List of enabled spi controllers:")
    os.system('ls /dev/spidev*')

    spidevTest()

```

## FAQ

### `open spi failed` is reported

**Cause**: The SPI controller is not enabled, or the bus number/chip select number is entered incorrectly.

**Solution**: Confirm that `/boot/overlays/s600_v0p2_enable_spi1.dtbo` exists and that `config.txt` has `dtbo_file_path` written as described above and the system has been rebooted; user-space loopback uses **SPI1** (`bus num = 1`, `cs num = 0`, `/dev/spidev1.0`). If `/dev/spidev0.0` still appears in the list, it corresponds to SPI0/CAN pins and **cannot** be used for external SPI on the 14-pin connector.

### `0xFF 0xFF` is printed continuously

**Cause**: MISO and MOSI are not shorted, so MISO is at its default level.

**Solution**: Short MISO and MOSI as described in [Hardware Connection](#hardware-connection) and try again. When successful, `0x55 0xAA` should be printed.
