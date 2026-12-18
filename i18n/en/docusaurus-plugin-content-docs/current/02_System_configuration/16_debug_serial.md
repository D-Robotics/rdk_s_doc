---
title: "Debug Serial Port"
sidebar_position: 16
description: "Wiring the debug serial port USB Type-C, configuring serial tools, and logging in via the serial port"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# Debug Serial Port

The debug serial port is a **hardware-level entry point** when the system fails to boot — it does not depend on the network or on whether the system is working properly. You can directly view boot logs and enter U-Boot/the recovery system through the onboard debug serial port. When network login is unavailable, the serial port is the fallback.

**Target readers**: Developers who need to log in to the board via the serial port, or perform recovery when the system fails to boot.

**Prerequisites**: A PC and a USB Type-C data cable that supports data transfer; the CH340 driver and a serial tool are installed on the PC.

**Relation to other modules**: For login accounts, see [User and Permission Management](./14_user_permission.md); for viewing boot logs, see [System Log Viewing](./15_system_log.md).

## Hardware Wiring

The debug serial port of both development boards is converted to USB by an onboard CH340 chip and connected to the PC through a USB Type-C port, with no TTL serial cable required.

<DocScope products="RDK S100">

**RDK S100**

- Debug interface: USB Type-C (J16)
- Two onboard CH340 chips, corresponding to the Main domain and MCU domain debug serial ports respectively
- Connector location and parameters: [RDK S100 Hardware Introduction - Type-C (J16)](../01_Quick_start/01_hardware_introduction/01_rdk_s100.md#type-c-j16)

</DocScope>

<DocScope products="RDK S600">

**RDK S600**

- Debug interface: USB Type-C (J4)
- Two onboard CH340 chips, corresponding to the Main domain and MCU domain debug serial ports respectively
- Connector location and parameters: [RDK S600 Hardware Introduction - Flash Connection: Flashing, Main&MCU Debug (J4)](../01_Quick_start/01_hardware_introduction/02_rdk_s600.md#j4)

</DocScope>

### Connecting to the PC

Connect the board's debug port and the PC with a USB Type-C data cable. On first use, install the CH340 driver (search for `CH340串口驱动` to download and install it). The PC will recognize two serial ports, for the Main domain and the MCU domain, where **the Main domain is the Linux debug serial port**.

## PC Serial Tool

After installing the CH340 driver, use `Putty`/`MobaXterm`/`minicom`/`SecureCRT` to connect to the Main-domain serial port:

| Configuration | Value |
|---|---|
| Baud rate | 921600 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow Control | None |

The baud rate of 921600 can be confirmed from the kernel command line on the board: `cat /proc/cmdline` shows `console=ttyS0,921600n8`.

### Windows (MobaXterm)

Create a new Serial session, select the COM port recognized by the PC, and configure it as in the table above. After connecting, press Enter to get the login prompt, then enter `root`/`root`.

### macOS/Linux (minicom)

```bash
minicom -D /dev/ttyUSB0 -b 921600 -8
# or screen
screen /dev/ttyUSB0 921600
```

## Serial Port Login

After connecting and powering on, the serial port outputs boot logs (U-Boot → kernel → systemd). Once the system is up, press Enter to get the login prompt and enter the account credentials (see [User and Permission Management](./14_user_permission.md)).

## Entering U-Boot (When the System Fails to Boot)

At the moment of power-on, press any key (or space) in the serial terminal to interrupt auto-boot and enter the U-Boot command line, where you can check/modify boot parameters and recover the boot. For U-Boot parameter configuration, see [Configuring U-Boot and Kernel Option Parameters](../07_Advanced_development/04_driver_development/01_uboot_kernel_config.md).

## FAQ

- **No output on the serial port**: The wrong serial port is selected (the board recognizes two serial ports, Main/MCU; select the Main domain); the baud rate is wrong (confirm 921600); the CH340 driver is not installed.
- **Garbled characters**: The baud rate is wrong (confirm 921600); macOS driver residue, see [macOS driver residue causing garbled text](https://developer.d-robotics.cc/xburn_doc/troubleshooting/serial-driver).
- **Cannot enter U-Boot**: After power-on, you must immediately press any key to interrupt auto-boot; if missed, power on again and retry.

## Verification

- Serial port ready: after connecting the USB Type-C cable, the PC recognizes both the Main and MCU serial ports (Windows Device Manager; on Linux, `ls /dev/ttyUSB*`).
- Baud rate: the onboard `cat /proc/cmdline` contains `console=ttyS0,921600n8`, confirming the baud rate is 921600.
- Login successful: after connecting with minicom/screen and pressing Enter, a login prompt appears, and entering `root`/`root` enters the system.
