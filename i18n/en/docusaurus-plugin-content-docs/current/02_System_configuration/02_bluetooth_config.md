---
title: "Bluetooth Configuration"
sidebar_position: 2
description: "Bluetooth service status, scanning, pairing, and connection"
---

# Bluetooth Configuration

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

RDK OS comes with the BlueZ Bluetooth stack preinstalled, and `bluetooth.service` is enabled by default. This document is for users who need to connect Bluetooth peripherals to the development board, using `bluetoothctl` to scan, pair, and connect. You can connect keyboards and mice, headphones, BLE (Bluetooth Low Energy) devices, and more. The prerequisites are that RDK OS has been flashed and the board is connected to the network. For Bluetooth driver initialization, see the advanced [Bluetooth Initialization Guide](../07_Advanced_development/03_system_software/05_bluetooth_init.md).

## Checking Bluetooth Status

```bash
systemctl is-active bluetooth        # Whether the service is running
rfkill list                          # Whether it is soft/hard blocked
hciconfig                            # Controller status
```

```text
$ systemctl is-active bluetooth
active

$ rfkill list
1: hci0: Bluetooth
        Soft blocked: no
        Hard blocked: no
```

<DocScope products="RDK S100">

S100 Bluetooth (`hci0`, `Bus: UART`):

```text
$ hciconfig
hci0:   Type: Primary  Bus: UART
        BD Address: 9C:C7:D3:10:28:EE  ACL MTU: 1021:8  SCO MTU: 64:10
        UP RUNNING PSCAN ISCAN
```

</DocScope>

<DocScope products="RDK S600">

S600 Bluetooth (`hci0`, `Bus: USB`):

```text
$ hciconfig
hci0:   Type: Primary  Bus: USB
        BD Address: EC:3A:56:69:C4:E1  ACL MTU: 1021:8  SCO MTU: 255:12
        UP RUNNING PSCAN ISCAN
```

</DocScope>

`Soft/Hard blocked: no` + `UP RUNNING` indicates that Bluetooth is ready. If blocked, use `sudo rfkill unblock bluetooth` to unblock it.

## Scanning and Pairing (bluetoothctl)

`bluetoothctl` is an interactive command-line tool included with BlueZ:

```text
bluetoothctl
# After entering the interactive mode:
[bluetooth]# power on               # Power on
[bluetooth]# agent on
[bluetooth]# default-agent
[bluetooth]# scan on                 # Start scanning
# When the target device appears, note down its MAC address
[bluetooth]# pair <MAC>              # Pair
[bluetooth]# trust <MAC>             # Trust (no need to pair again)
[bluetooth]# connect <MAC>           # Connect
[bluetooth]# quit
```

During pairing, both sides need to confirm the pairing code (PIN). Once successful, the device is listed in `bluetoothctl devices`.

## Paired/Connected Devices

```bash
bluetoothctl devices                 # List of paired devices
bluetoothctl info <MAC>               # Details of a device (including Connected status)
```

Disconnect: `bluetoothctl disconnect <MAC>`; Remove: `bluetoothctl remove <MAC>`.

## Automatic Reconnection on Boot

Auto-reconnection in BlueZ is controlled by `ReconnectAttempts` and
`ReconnectIntervals` in `/etc/bluetooth/main.conf` (the number of reconnection attempts and intervals after the link is disconnected), which are commented out by default.
HID-class devices (keyboard and mouse) usually initiate reconnection from the peripheral side; if you need to adjust the reconnection behavior, uncomment and
configure the above two items, then restart `bluetooth.service`.

## Verification

- Service ready: `systemctl is-active bluetooth` returns `active`; `hciconfig` shows `hci0` as `UP RUNNING`.
- Readiness self-check: in `rfkill list`, the Bluetooth device shows `Soft blocked: no` and `Hard blocked: no`.
- Pairing and connection: `bluetoothctl devices` lists the paired devices; in `bluetoothctl info <MAC>`, the `Connected` field showing `yes` means it is connected.

## FAQ

- **`rfkill` shows blocked**: `sudo rfkill unblock bluetooth`; some boards have a hardware switch that needs to be turned on manually.
- **Device cannot be found by scanning**: Confirm that the peer device is discoverable; check whether `hciconfig` shows `UP`; check whether the Bluetooth module is recognized by the system (`dmesg | grep -i bluetooth` or `lsusb`).
- **Cannot connect after pairing**: `trust` the device; audio devices additionally require configuring a PulseAudio/PipeWire profile.
- **No automatic reconnection on boot**: Check `ReconnectAttempts` and
  `ReconnectIntervals` in `/etc/bluetooth/main.conf` (commented out by default); for HID devices, try having the peripheral initiate the connection.
