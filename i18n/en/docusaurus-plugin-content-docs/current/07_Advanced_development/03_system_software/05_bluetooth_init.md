---
sidebar_position: 5
title: "Bluetooth Initialization Instructions"
description: "Bluetooth Initialization Instructions"
---

# Bluetooth Initialization Instructions

```mdx-code-block
import DocScope from '@site/src/components/DocScope'
```

This chapter describes the initialization process and usage of the Bluetooth feature on the development board.

## Overview

The development board supports connecting Bluetooth modules through USB or UART interfaces. At system startup, the `hobot-bluetooth` service automatically detects and initializes Bluetooth devices.

### Supported Bluetooth Types

| Type | Interface | Description |
|------|------|------|
| USB Bluetooth | USB interface | Bluetooth adapter connected through a USB interface |
| UART Bluetooth | UART serial port | Bluetooth module connected through a UART serial port (such as CYW55560) |


<DocScope products="RDK S100">
### Bluetooth Module Installation Diagram

S100 installation diagram

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/bluetooth/s100_bt_wifi_connect.png" alt="S100 external Wi-Fi/Bluetooth combo module installation diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

## Mechanism

Bluetooth initialization is performed collaboratively by the following components, which ultimately enumerate the Bluetooth device as `hci0` for upper layers to use:

| Component | Role |
|------|------|
| `hobot-bluetooth.service` | A oneshot system service that starts at boot and triggers the initialization process |
| `startbt.sh` | Initialization script that detects USB/UART Bluetooth in turn and chains the loading sequence |
| `btusb` driver | Kernel driver module for USB Bluetooth adapters |
| `mbt` / `hciattach` | UART Bluetooth firmware download and HCI attachment |
| `hciconfig hci0` | Enables the Bluetooth device and turns on discoverable/scannable mode (piscan) |

The initialization script first detects USB Bluetooth (`lsusb`); if found, it loads the `btusb` driver. If not found, it detects UART Bluetooth (`/dev/ttyS1`) and, via GPIO, controls enable and reset, downloads the firmware with `mbt`, and attaches with `hciattach`. Both paths ultimately run `hciconfig hci0 up` to complete initialization; see "Initialization Flow" below for the detailed process.

## System Services

### hobot-bluetooth Service

Bluetooth initialization is managed by the `hobot-bluetooth.service` system service, which runs automatically at system startup.

**Service configuration file location**: `/usr/lib/systemd/system/hobot-bluetooth.service`

```ini
[Unit]
Description=Hobot init Bluetooth
Before=getty.target system-getty.slice
After=hobot-loadko.service
StartLimitIntervalSec=60
StartLimitBurst=5

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/etc/init.d/hobot-bluetooth start
ExecStop=/usr/bin/hciconfig hci0 down > /dev/null 2>&1
TimeoutStartSec=1min
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Service Management Commands

```bash
# Check service status
systemctl status hobot-bluetooth

# Start service manually
sudo systemctl start hobot-bluetooth

# Stop service manually
sudo systemctl stop hobot-bluetooth

# Enable auto-start at boot
sudo systemctl enable hobot-bluetooth

# Disable auto-start at boot
sudo systemctl disable hobot-bluetooth
```

## Initialization Script Description

### Initialization Flow

The Bluetooth initialization script `/usr/bin/startbt.sh` detects and initializes Bluetooth devices in the following order:

```mermaid
flowchart TD
    A["Bluetooth initialization starts"] --> B["Detect USB Bluetooth device<br/>lsusb -t | grep btusb"]
    B --> C{"Detected?"}
    C -->|Yes| D["Load btusb driver module"]
    C -->|No| E["Detect UART Bluetooth<br/>/dev/ttyS1"]
    D --> F["hciconfig hci0 up<br/>hciconfig hci0 piscan"]
    E --> G{"Detected?"}
    G -->|Yes| H["GPIO control<br/>Firmware download<br/>hciattach"]
    G -->|No| I["Exit with error"]
    H --> F
    F --> J["Initialization complete"]
```

### USB Bluetooth Initialization

When a USB Bluetooth device is detected, the initialization flow is as follows:

```bash
# 1. Load the btusb driver module
modprobe btusb

# 2. Wait for firmware loading to complete
sleep 3

# 3. Enable the Bluetooth device
hciconfig hci0 up
sleep 2
hciconfig hci0 piscan
```

### UART Bluetooth Initialization

When a UART Bluetooth device is detected, the initialization flow is as follows (using XM612 as an example; if you use a different Bluetooth module, contact the module vendor for details):

```bash
# Configuration parameters
BT_REG_GPIO=427              # Bluetooth enable GPIO
UART_PORT="/dev/ttyS1"       # UART port
UART_BAUD=921600             # Baud rate
FW="/lib/firmware/cypress/CYW55560A1.hcd"  # Firmware path

# 1. Export and configure GPIO
echo 427 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio427/direction

# 2. Reset the Bluetooth module
echo 0 > /sys/class/gpio/gpio427/value
sleep 1
echo 1 > /sys/class/gpio/gpio427/value
sleep 2

# 3. Export the environment variables required by mbt (mandatory; otherwise mbt reports "environtment set MBT_TRANSPORT not found")
export MBT_TRANSPORT=${UART_PORT}
export MBT_REG_ON_GPIO=${BT_REG_GPIO}

# 4. Download firmware
mbt download /lib/firmware/cypress/CYW55560A1.hcd --autobaud3M
mbt update_baudrate 921600

# 5. Start HCI attach
hciattach -s 921600 /dev/ttyS1 any 921600 &

# 6. Enable the Bluetooth device
hciconfig hci0 up
hciconfig hci0 piscan
```

## Bluetooth Firmware

### Firmware Storage Paths

Bluetooth firmware is stored in the following directories:

| Chip Model | Firmware Path |
|---------|---------|
| Realtek RTL8852BTU | `/lib/firmware/rtl_bt/rtl8852btu_fw.bin` |
| Realtek RTL8723BS | `/lib/firmware/rtl_bt/rtl8723bs_fw.bin` |
| Cypress CYW55560 | `/lib/firmware/cypress/CYW55560A1.hcd` |

### View Loaded Firmware

```bash
# View rtl_bt firmware
ls -la /lib/firmware/rtl_bt/

# View cypress firmware
ls -la /lib/firmware/cypress/
```

## Bluetooth Status Query

### View Bluetooth Devices

```bash
# List Bluetooth devices
hciconfig

# View detailed Bluetooth device information
hciconfig hci0
```

Example output:

USB Bluetooth:
```text
hci0:   Type: Primary  Bus: USB
        BD Address: 00:11:22:33:44:55  ACL MTU: 1021:8  SCO MTU: 64:1
        UP RUNNING PSCAN ISCAN
        RX bytes:1234 acl:0 sco:0 events:456 bytes:789
        TX bytes:987 acl:0 sco:0 commands:123 errors:0
```

UART Bluetooth (CYW55560):
```text
hci0:   Type: Primary  Bus: UART
        BD Address: 28:D0:43:83:5A:D2  ACL MTU: 1021:8  SCO MTU: 64:10
        UP RUNNING PSCAN ISCAN
        RX bytes:1243 acl:0 sco:0 events:84 errors:0
        TX bytes:5571 acl:0 sco:0 commands:84 errors:0
        Manufacturer: Infineon Technologies AG (9)
```

### View Bluetooth Device Properties

```bash
# View Bluetooth device status
hciconfig hci0 status

# View Bluetooth device address
hciconfig hci0 | grep "BD Address"
```

## Bluetooth Operation Commands

### Enable/Disable Bluetooth

```bash
# Enable Bluetooth device
sudo hciconfig hci0 up

# Disable Bluetooth device
sudo hciconfig hci0 down

# Enable scan mode
sudo hciconfig hci0 piscan

# Disable scan mode
sudo hciconfig hci0 noscan
```

### Bluetooth Scanning

```bash
# Scan nearby Bluetooth devices
hcitool scan

# Scan BLE devices
hcitool lescan
```

### Bluetooth Pairing

```bash
# Pair using bluetoothctl
bluetoothctl

# In the bluetoothctl interactive interface:
[bluetooth]# power on
[bluetooth]# agent on
[bluetooth]# default-agent
[bluetooth]# scan on
[bluetooth]# pair XX:XX:XX:XX:XX:XX
[bluetooth]# trust XX:XX:XX:XX:XX:XX
[bluetooth]# connect XX:XX:XX:XX:XX:XX
```

## Notes

- This document uses XM612 as the example for UART Bluetooth initialization; the GPIO enable pin, UART port, baud rate and firmware path are all subject to the actual hardware. When selecting a different Bluetooth module, contact the module vendor for the firmware and initialization process.
- After plugging in a USB Bluetooth adapter, the initialization script waits for the firmware to load (about 3 seconds); do not plug/unplug the device during this period.
- This page describes the initialization of on-board Bluetooth (driver loading and `hci0` enumeration); user-space pairing, power on/off and other capabilities belong to [Bluetooth Configuration](../../02_System_configuration/02_bluetooth_config.md). The two have different positions; do not confuse them.

## FAQ

### Bluetooth Device Not Recognized

If the Bluetooth device is not recognized, check the following:

1. **Check service status**
   ```bash
   systemctl status hobot-bluetooth
   ```

2. **Check device connection**
   ```bash
   # USB Bluetooth
   lsusb

   # UART devices
   ls -la /dev/ttyS*
   ```

3. **Check driver modules**
   ```bash
   lsmod | grep bt
   ```

### Firmware Loading Failed

If firmware loading fails:

1. **Check whether firmware files exist**
   ```bash
   ls -la /lib/firmware/rtl_bt/
   ls -la /lib/firmware/cypress/
   ```

2. **Check kernel logs**
   ```bash
   dmesg | grep -i bluetooth
   dmesg | grep -i firmware
   ```

### UART Bluetooth Initialization Failed

If UART Bluetooth initialization fails:

1. **Check GPIO status**
   ```bash
   cat /sys/class/gpio/gpio427/value
   ```

2. **Check UART port permissions**
   ```bash
   ls -la /dev/ttyS1
   ```

3. **Manually test UART**
   ```bash
   stty -F /dev/ttyS1 921600
   cat /dev/ttyS1 &
   echo "test" > /dev/ttyS1
   ```

### Manually Reinitialize Bluetooth

If you need to manually reinitialize Bluetooth:

```bash
# Stop the Bluetooth service
sudo systemctl stop hobot-bluetooth

# Disable the Bluetooth device
sudo hciconfig hci0 down

# Unload the driver module
sudo rmmod btusb

# Reload the driver
sudo modprobe btusb

# Start the Bluetooth service
sudo systemctl start hobot-bluetooth
```
