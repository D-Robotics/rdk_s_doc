---
sidebar_position: 4
title: "USB Gadget User Guide"
description: "USB Gadget User Guide"
---

# USB Gadget User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope'
```

This chapter describes how to use the USB Gadget feature on the development board, including how to configure the USB 2.0 Type-C interface in ADB mode and RNDIS mode.

## Overview

### USB Interface Overview


<DocScope products="RDK S100">

The RDK S100 development board provides the following USB interfaces:

| Interface Type | Location | Quantity | Operating Mode | Purpose |
|---------|------|------|---------|------|
| USB Type-C | J16 | 1 | Device Only | Image flashing, debug serial port, USB Gadget |
| USB 3.0 Type-A | J19/J20 | 4 | Host Only | Connect USB peripherals (USB drives, keyboards, mice, etc.) |

:::warning Important Limitations

1. **USB Type-C (J16) supports Device mode only**; it does not support Host mode and cannot be used to read USB drives or connect other USB devices.
2. **USB 3.0 Type-A (J19/J20) supports Host mode only** and cannot be configured as Gadget mode.
3. The USB Type-C interface includes a debug serial port function, converting the debug serial ports of the Main domain and MCU domain to a USB interface through the CH340 chip.
4. Note the USB 2.0 camera connection limitations. For details, see the [USB Camera documentation](../../03_Demos/01_peripheral/02_camera/02_usb_camera.md#usb-2.0-note) in the Basic Applications chapter.

:::

</DocScope>
<DocScope products="RDK S600">

The RDK S600 development board provides the following USB interfaces:

| Interface Type | Location | Quantity | Operating Mode | Purpose |
|---------|------|------|---------|------|
| USB Type-C | J4 | 1 | Device Only | Image flashing, debug serial port, USB Gadget |
| USB 3.2 Gen 1x1 Type-A | J7/J8/J9 | 6 | Host Only | Connect USB peripherals (USB drives, keyboards, mice, etc.) |

:::warning Important Limitations

1. **USB Type-C (J4) supports Device mode only**; it does not support Host mode and cannot be used to read USB drives or connect other USB devices.
2. **USB 3.2 Type-A (J7/J8/J9) supports Host mode only** and cannot be configured as Gadget mode.
3. The USB Type-C interface includes a debug serial port function, converting the debug serial ports of the Main domain and MCU domain to a USB interface through the CH340 chip.
4. Note the USB 2.0 camera connection limitations. For details, see the [USB Camera documentation](../../03_Demos/01_peripheral/02_camera/02_usb_camera.md#usb-2.0-note) in the Basic Applications chapter.

:::

</DocScope>

### USB Gadget Feature Overview

USB Gadget is a framework provided by the Linux kernel that allows a device to connect to a host as a USB peripheral (Device). Through the USB Gadget framework, RDK development boards can emulate various USB device functions.

RDK development boards support the following Gadget functions through the `usb-gadget.sh` script:

| Function | Description |
|------|------|
| **adb** | Android Debug Bridge, used for ADB debugging |
| **rndis** | Remote NDIS, virtual network adapter function that enables USB network sharing |

### Mechanism

The USB Gadget framework works through the following modules, which virtualize the board as a USB slave device (Device):

| Module | Role |
|------|------|
| UDC driver (USB Device Controller) | The on-board USB controller, responsible for physical-layer communication with the host |
| Function driver | Implements specific functions (such as adb, rndis) |
| `usb-gadget.sh` script | Combines the UDC and Function drivers for one-command mode switching |


## Usage

### Switch to ADB Mode

ADB (Android Debug Bridge) mode allows users to debug and transfer files through the USB Type-C interface.

:::info Default Behavior
At boot, the `hobot-adbd.service` service automatically executes `usb-gadget.sh start adb`, so the development board is in ADB mode by default:

- Executing `usb-gadget.sh start adb` directly after boot reports `usb-gadget is already running`, which is normal
- `systemctl stop hobot-adbd` : executes `usb-gadget.sh stop adb`, thereby unbinding the UDC, cleaning configfs, and killing adbd
- You can check whether it is currently running with `usb-gadget.sh status`
:::

**Start ADB mode**:

```bash
usb-gadget.sh start adb
```

Example output:

```shell
Creating the USB gadget
Loading composite module
Mount ConfigFS and create Gadget
Creating gadget directory g_comp
OK
init configfs...
Setting Vendor and Product ID's
OK
...
Creating ACM gadget functionality
OK
Binding USB Device Controller
OK
usb-gadget start succeed.
```

**PC-side verification**:

Connect the PC to the development board with a USB data cable, then run the following on the PC:

```bash
adb devices        # View connected devices; normally the development board is listed
adb shell          # Log in to the development board shell
```

Install the adb tool on the PC in advance (Windows also requires the ADB driver). For troubleshooting related issues, see the "FAQ" section.

**Stop ADB mode**:

```bash
usb-gadget.sh stop adb
```

### Switch to RNDIS Mode

RNDIS (Remote Network Driver Interface Specification) mode virtualizes the USB Type-C interface as a network adapter to implement USB network sharing. After connecting to a PC, a remote network adapter device appears on the computer.

**Start RNDIS mode**:

```bash
usb-gadget.sh stop adb
usb-gadget.sh start rndis
```

Example output:

```shell
Stopping the USB gadget
Stoping & Delete usb-gadget g_comp
waiting...
...
OK
Bind functions...
Bind functions according to .usb-config file
bind gadget rndis...
Creating RNDIS gadget functionality
OK
Pre run userspace daemons(eg. adb)...
0
waiting
.
OK
Binding USB Device Controller
OK
Run some userspace daemons(eg. usb_camera)...
usb-gadget start succeed.
```

After connecting to a PC, you can see the `Remote NDIS Compatible Device` network adapter on the computer's network configuration page:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/RNIS_Device.png" alt="Switch to RNDIS Mode diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**Configure network IP**:

RNDIS mode has no DHCP service, so the IP addresses on both the PC side and the development board side must be configured manually. It is recommended to use an independent subnet that does not conflict with the wired Ethernet port subnet of the development board (such as `192.168.100.x`), to avoid routing conflicts when the PC is connected to the development board through both Ethernet and USB cables.

Configure the USB network adapter IP address on the development board side:

```bash
ifconfig usb0 192.168.100.110
```

Configure the remote network adapter IP address on the PC side (must be in the same subnet as the development board):

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/NETWORK_CONFIG.png" alt="Configure network IP diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**Verify network connectivity**:

Ping the PC IP address from the development board:

```bash
ping 192.168.100.111
```

**Stop RNDIS mode**:

```bash
usb-gadget.sh stop rndis
```

## Configuration and Tools

Gadget mode switching is uniformly performed through the `usb-gadget.sh` script:

| Command | Description |
|------|------|
| `usb-gadget.sh start adb` | Start ADB mode |
| `usb-gadget.sh stop adb` | Stop ADB mode |
| `usb-gadget.sh start rndis` | Start RNDIS mode |
| `usb-gadget.sh stop rndis` | Stop RNDIS mode |
| `usb-gadget.sh status` | View the current running status |
| `usb-gadget.sh restart <模式>` | Restart the specified mode (automatically runs `stop` then `start`) |

Internally, the script dynamically creates the `g_comp` composite device based on Linux ConfigFS, and reads the corresponding configuration file under `/etc/init.d/.usb/` according to the mode (such as `.adb-config`, `.rndis-config`) to bind specific Gadget functions; before starting again, run `stop` on the corresponding mode first to avoid conflicts.

The USB device identifiers of each mode are defined as `USB_VID`/`USB_PID` in the corresponding configuration file (on the PC side, you can check them with the `lsusb` command; the `USB_VID`/`USB_PID` in the registry path in "FAQ" correspond to the values here):

| Mode | USB_VID | USB_PID | Configuration File |
|------|---------|---------|---------|
| adb | 0x3652 | 0x0542 | `/etc/init.d/.usb/.adb-config` |
| rndis | 0x0525 | 0xa4a2 | `/etc/init.d/.usb/.rndis-config` |

## Notes

- The USB Type-C interface (S100 J16 / S600 J4) supports Device mode only and cannot connect USB drives or be used as a Host.
- The USB Type-A interface supports Host mode only and cannot be configured as Gadget.
- ADB and RNDIS modes are mutually exclusive: before switching, run `usb-gadget.sh stop` on the current mode, then `start` the new mode.
- If the PC does not recognize the new device after switching modes, first unplug and reconnect the USB cable, or run `usb-gadget.sh stop` and then start the new mode.

## FAQ

### Windows Cannot Recognize RNDIS Device

If the RNDIS device cannot be recognized correctly after connecting on Windows, the cause may be:

1. **OS descriptors not loaded on first connection**: Windows records device information in the registry. If the correct OS descriptors were not present on the first connection, subsequent connections will not request them again.

   **Solution**: delete the device record in the registry:
   ```text
   HKLM\SYSTEM\CurrentControlSet\Control\usbflags\[USB_VID+USB_PID+bcdRelease]\osvc
   ```

2. **Manual driver installation**: in Device Manager, find the unrecognized device, right-click and select "Update driver", choose "Browse my computer for drivers", then select "Let me pick from a list of available drivers on my computer", and choose "Network adapters" -> "Microsoft" -> "Remote NDIS Compatible Device".

### ADB Device Not Recognized

If the ADB device cannot be recognized on the PC:

1. Confirm that the ADB driver (Windows) or adb tool (Linux/macOS) is installed
2. Check whether the USB cable supports data transfer
3. Use the `adb devices` command to check whether the device is recognized

### Device Not Recognized After Switching Modes

If the PC does not recognize the new device after switching Gadget modes:

1. Unplug the USB cable and reconnect it
2. Run `usb-gadget.sh stop` to stop the current mode, then start the new mode
