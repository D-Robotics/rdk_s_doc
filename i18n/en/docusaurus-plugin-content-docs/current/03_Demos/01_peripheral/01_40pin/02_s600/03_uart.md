---
sidebar_position: 3
title: "UART Application (RDK S600)"
sidebar_products: RDK S600
sidebar_label: "UART Application"
description: "Usage and loopback test of the UART on the RDK S600 latching 10-PIN interface"
---

# UART Application


The J18 (10-pin latching connector) on the RDK S600 brings out 4 UARTs: 2 in the MAIN domain (UART6, UART7) and 2 in the MCU domain (UART10, UART11), with 3.3V IO levels.

Among them, UART6/UART7 in the MAIN domain correspond to Linux devices `/dev/ttyS6` and `/dev/ttyS7` and can be operated with the loopback test script in this document; the 2 MCU-domain UARTs are used on the MCU side. For details, see the [UART Usage Guide](../../../../07_Advanced_development/11_mcu_development/04_mcu_uart.md).

See `/app/40pin_samples/test_serial.py` for detailed information on how to use the UART.

:::tip
The pins mentioned below are for illustration only; port values differ across platforms, and the actual situation prevails. You can also directly use the code under the `/app/40pin_samples/` directory, which has been verified on the board.
:::

## Code Location

The UART loopback test code is located at `/app/40pin_samples/test_serial.py` on the board.

## Loopback Test

Connect TXD and RXD together on the hardware, then run the test program to perform write and read operations. The expected result is that the data read back is exactly the same as the data written.

### Hardware Connection

Before testing, short TXD and RXD:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/03_Basic_Application/03_40pin_user_guide/image/40pin_user_guide/image-rdk_s600_uart.png" alt="Hardware connection diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Test Procedure

1. Run `python3 /app/40pin_samples/test_serial.py`
2. Select the device to test from the printed serial devices. `/dev/ttyS0` is the system debug port, so testing it is not recommended. For example, on the RDK S600 you can select `/dev/ttyS6` or `/dev/ttyS7`. Press Enter to confirm and then enter the baud rate parameter:

```text
root@ubuntu:/app/40pin_samples# ./test_serial.py
List of enabled UART:
/dev/ttyS0  /dev/ttyS1  /dev/ttyS2  /dev/ttyS3  /dev/ttyS4  /dev/ttyS5  /dev/ttyS6  /dev/ttyS7
Please input the serial device name to test (default /dev/ttyS0):/dev/ttyS6
Please enter the baud rate (default 115200):921600
Serial<id=0xfffd7801f070, open=True>(port='/dev/ttyS6', baudrate=921600, bytesize=8, parity='N', stopbits=1, timeout=1, xonxoff=False, rtscts=False, dsrdtr=False)
Starting demo now! Press CTRL+C to exit
Send:  AA55
Recv:  AA55
Send:  AA55
Recv:  AA55
```

:::note
The id in `Serial<id=...>` is the Python object address and differs on each run; refer to the actual output.
:::

:::warning Loopback failure
When TXD and RXD are not shorted, nothing appears after `Recv:` (no data can be read), indicating that the loopback failed:

```text
Starting demo now! Press CTRL+C to exit
Send:  AA55
Recv:
```
:::

## Test Code

:::caution Note
In the device tree, the correspondence between ttyS and uart nodes is: `/dev/ttyS0` ~ `/dev/ttyS7` correspond to `uart0` ~ `uart7` in order. The J18 (10-pin latching connector) on the RDK S600 brings out `uart6`/`uart7`, corresponding to `/dev/ttyS6` and `/dev/ttyS7`.
For specific pins, refer to the [Pin Definitions and Applications](./01_ext_io.md) chapter.
:::

```python
#!/usr/bin/env python3

import sys
import signal
import os
import time

# Import the Python serial library
import serial
import serial.tools.list_ports

def signal_handler(signal, frame):
    sys.exit(0)

def serialTest():
    print("List of enabled UART:")
    os.system('ls /dev/tty[a-zA-Z]*')
    uart_dev = input("Please input the serial device name to test (default /dev/ttyS0):").strip() or "/dev/ttyS0"
    if not os.path.exists(uart_dev):
        print("UART device not found: %s" % uart_dev)
        return -1

    baudrate = input("Please enter the baud rate (default 115200):").strip() or "115200"
    if not baudrate.isdigit():
        print("Invalid baudrate: %s" % baudrate)
        return -1
    try:
        ser = serial.Serial(uart_dev, int(baudrate), timeout=1) # 1s timeout
    except Exception as e:
        print("open serial failed: %s" % e)
        return -1

    print(ser)

    print("Starting demo now! Press CTRL+C to exit")

    while True:
        test_data = "AA55"
        write_num = ser.write(test_data.encode('UTF-8'))
        print("Send: ", test_data)

        received_data = ser.read(write_num).decode('UTF-8')
        print("Recv: ", received_data)

        time.sleep(1)

    ser.close()
    return 0


if __name__ == '__main__':
    signal.signal(signal.SIGINT, signal_handler)
    if serialTest() != 0:
        print("Serial test failed!")
    else:
        print("Serial test success!")
```

## FAQ

### `open serial failed` is reported

**Cause**: Opening the serial device failed; it may be occupied by another process, or the device does not exist.

**Solution**: Confirm that the selected `/dev/ttySx` exists and is not occupied; testing the system debug port `/dev/ttyS0` is not recommended.

### Nothing appears after `Recv:`

**Cause**: TXD and RXD are not shorted, or the wiring is wrong, so no loopback data can be read.

**Solution**: Short TXD and RXD as described in [Hardware Connection](#hardware-connection) and try again.
