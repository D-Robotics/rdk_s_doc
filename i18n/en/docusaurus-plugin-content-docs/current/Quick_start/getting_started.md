---
sidebar_position: 2
title: "Getting Started with RDK"
description: "Basic peripheral connection guide for RDK S100/S600: power, boot media, keyboard and mouse, display, audio, network, USB"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# Getting Started with RDK

This section introduces the basic peripheral connections and first power-on procedure for the developer kit, covering power, boot media, keyboard and mouse, display, audio, network, and USB interfaces. Once completed, the development board can enter the Ubuntu desktop (Desktop edition) or serial console (Server edition) and is ready for network access and remote login.

> For installing accessories such as the Camera Expansion Board and MCU Port Expansion Board, see the board documents under [Expansion Boards](/Quick_start/hardware_introduction/expansion_board). For in-depth network configuration, see [Network Configuration](../System_configuration/network_config.md). For flashing the system, see [System Flashing](./install_os_and_setup/instruction.md).

**Target readers**: Mode 1 users — developers using an RDK developer kit for the first time who need to complete basic peripheral connections and the first power-on.

**Relationship to other modules**: This section is a prerequisite for [System Flashing](./install_os_and_setup/instruction.md), [Initial Configuration](./install_os_and_setup/configuration_wizard.md), and [Remote Login](./install_os_and_setup/remote_login.md); for complete configuration of each peripheral, see [Display Configuration](../System_configuration/display_config.md), [Audio Configuration](../System_configuration/audio_output.md), and [Network Configuration](../System_configuration/network_config.md).

## Prerequisites

Prepare the following before starting:

- [ ] The development board and the bundled power adapter (using the included adapter is recommended)
<DocScope products="RDK S100">

- [ ] Understand the interface layout of your board: [RDK S100 Hardware Introduction](/Quick_start/hardware_introduction/rdk_s100)

</DocScope>

<DocScope products="RDK S600">

- [ ] Understand the interface layout of your board: [RDK S600 Hardware Introduction](/Quick_start/hardware_introduction/rdk_s600)

</DocScope>
- [ ] Desktop edition: HDMI monitor, HDMI cable, USB keyboard and mouse (an HDMI cable 1 meter or shorter is recommended)
- [ ] Server edition: USB Type-C data cable (debug serial port) and a PC serial tool (for serial login, see [Remote Login](install_os_and_setup/remote_login.md))
- [ ] Wired Ethernet cable (optional; recommended for remote login)

## Procedure

### Power

The development board is powered by an external DC power adapter and does not support power supply through the USB port. Complete the connections in the following order to avoid peripheral back-feeding affecting board startup.

1. Connect the bundled power adapter to the board's power input interface and make sure the plug is inserted firmly.
2. At this point, keep the power switch at OFF; the board is not yet powered on.
3. If a peripheral has its own independent power supply, be sure to power on the development board before powering on the peripheral.

:::warning Warning
The development board must be powered on **before** peripherals with independent power supplies. If a peripheral is powered on first and back-feeds power into the main board, the development board may trigger a protection state and fail to boot.

Do not plug or unplug any device other than USB, HDMI, and Ethernet cables while powered on, to avoid damaging interfaces or peripherals.
:::

<DocScope products="RDK S100">

RDK S100 is powered through the DC round jack (J1):

- Power input: DC 12-20V, max 150W; in typical scenarios, `12V@5.5A` (70W) can be used
- Included adapter: 90W power adapter
- Power interface: DC round jack with inner diameter 2.5mm and outer diameter 6mm
- Power switch: SW1; down (↓) is `ON` (power on), up (↑) is `OFF` (power off)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j1-dc-jack.png" alt="RDK S100 mainboard power input (J1)" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-sw1-sw2-switches.png" alt="RDK S100 power switch (SW1) and flashing mode switch (SW2)" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

RDK S600 is powered through the 4-pin connector (J1):

- Power input: DC 12-28V, max current 16A
- Included adapter: rated output 24V, max current 8A
- Power interface: 4-pin Microfit Connector
- Power switch: SW3; toggle to △ for `ON` (power on), or to OFF for power off

</DocScope>

<DocScope products="RDK S100">

**Expected result**: After toggling the switch to ON, the power indicator LED stays on. On RDK S100 it is the green POWER LED.

</DocScope>

<DocScope products="RDK S600">

**Expected result**: After toggling the switch to ON, the power indicator LED stays on. On RDK S600 it is the D60 Power LED.

</DocScope>

**Failure troubleshooting**: If the indicator LED does not light up, check in sequence whether the power switch is toggled into position, whether the adapter plug is inserted firmly, and whether the power outlet works. Also confirm that you are using the included adapter, not a USB cable.

### Boot Media

The development board can boot directly from onboard storage without an additional SD card (if the factory firmware is a test version, flash the latest stable image first according to [Flashing Instructions](./install_os_and_setup/instruction.md)). The boot medium is selected by a DIP switch, which is set to the default boot position at the factory and usually does not need to be changed.

1. Before power-on, confirm that the DIP switch is at the default boot position.
2. If the DIP switch has been changed, set it back to the default boot position according to the position definitions for the corresponding board below.

<DocScope products="RDK S100">

RDK S100 boots from the onboard **eMMC**; the boot device is selected by the SW3 DIP switch. On SW3, D13=0 and D12=1 is the eMMC boot position, which is the factory setting.

S100 currently only supports eMMC boot and does not yet support NVMe boot. For the DIP switch positions, see [S100 Hardware Introduction](/Quick_start/hardware_introduction/rdk_s100#boot-device-selection-sw3).

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-sw3-boot-switch.png" alt="RDK S100 boot media selection DIP switch (SW3)" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

RDK S600 boots from the onboard **UFS**; the boot device is selected by the SW8 BOOT DIP switch. A DIP switch bit value of 1 represents ON, and 0 represents OFF.

| D12 | D13 | Boot Medium |
| --- | --- | --- |
| ON | ON | UFS (factory default) |
| OFF | OFF | UFS |
| OFF | ON | NVMe; the NVMe version image is required |

For the DIP switch positions, see [S600 Hardware Introduction](/Quick_start/hardware_introduction/rdk_s600#boot-sw8).

</DocScope>

<DocScope products="RDK S100">

**Expected result**: After power-on, the system boots from onboard storage, and the system running indicator LED blinks to indicate normal operation. On RDK S100 it is the orange SYSTEM LED.

</DocScope>

<DocScope products="RDK S600">

**Expected result**: After power-on, the system boots from onboard storage, and the system running indicator LED blinks to indicate normal operation. On RDK S600 it is the D59 System LED.

</DocScope>

**Failure troubleshooting**: If the serial console stops at the U-Boot prompt or the system reboots repeatedly, first confirm whether the DIP switch is at the default boot position, then check whether the power supply meets the specifications.

### Keyboard and Mouse

Wired keyboards and mice work plug-and-play; Bluetooth keyboards and mice require an additional module and pairing steps.

- **Wired keyboard and mouse**: Plug directly into a USB Type-A port on the development board; the interface is in Host mode, with a maximum output of 5V/1A per port.
- **Bluetooth keyboard and mouse**: First install the Wi-Fi and Bluetooth module in the M.2 Key E slot, then complete pairing; for instructions, see [Bluetooth Configuration](../System_configuration/bluetooth_config.md).

<DocScope products="RDK S100">

RDK S100 provides 4 USB 3.0 Type-A ports (J19/J20).

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j19-j20-usb3.png" alt="RDK S100 USB 3.0 Type-A ports (J19/J20)" style={{ width: '70%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

RDK S600 provides 6 USB 3.2 Type-A ports (J7/J8/J9).

</DocScope>

**Expected result**: After plugging in, the keyboard and mouse indicator LEDs light up, and in the desktop environment the cursor can be moved and characters can be entered; running `lsusb` shows the USB devices corresponding to the keyboard and mouse in the output.

```bash
lsusb
```

**Failure troubleshooting**: If the keyboard and mouse do not respond, try another USB Type-A port and confirm that you are using a wired keyboard and mouse. For a Bluetooth keyboard and mouse, first confirm that the module is installed and that `bluetoothctl` can scan for the device.

### Display

Connect the board's HDMI interface to the monitor with an HDMI cable; the monitor input source must be switched to the corresponding HDMI port.

<DocScope products="RDK S100">

RDK S100 provides 1 HDMI Type-A interface (J21), supporting up to **2560×1440@60Hz**.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j21-hdmi.png" alt="RDK S100 HDMI port (J21)" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

RDK S600 provides 1 HDMI interface (J10), supporting up to 2K at 60fps.

</DocScope>

**Expected result**: After power-on, the monitor outputs the boot screen; the Desktop edition enters the Ubuntu desktop, and the Server edition outputs console information on the monitor. You can also confirm the connection status using the kernel DRM node:

```bash
cat /sys/class/drm/card0-HDMI-A-1/status
```

The expected output is `connected`; an output of `disconnected` indicates that the monitor is not recognized. The node name varies by board and kernel version; use `ls /sys/class/drm/` to find the actual node.

**Failure troubleshooting**: If there is no output, first confirm that the monitor input source is switched to the corresponding HDMI port and that both ends of the HDMI cable are inserted firmly, then try another HDMI cable or a 1920×1080 monitor. For details, see [Display Configuration](../System_configuration/display_config.md).

### Audio

Audio can be output via HDMI (using the monitor's built-in speakers) or via the onboard audio interface connected to an audio daughter board. For output device selection and volume adjustment, see [Audio Configuration](../System_configuration/audio_output.md).

<DocScope products="RDK S100">

RDK S100 provides an onboard I2S/PCM audio interface (located on the 40-Pin expansion header J24, with PCM0 switched via SW6), to which the Audio Driver HAT REV2 audio daughter board can be connected.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j24-main-header.png" alt="RDK S100 40-Pin expansion header (J24)" style={{ width: '70%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

RDK S600 provides a PCM+I2C interface (J19, 14-Pin) for connecting an audio daughter board; a USB sound card can also be connected.

</DocScope>

**Expected result**: After connecting the audio device, `aplay -l` lists playback devices such as `hw:0,0`.

```bash
aplay -l
```

<DocScope products="RDK S600">

:::info Note
This board has no audio output device connected (no audio codec/sound card), so `aplay -l` reporting `no soundcards found` is normal.
:::

</DocScope>

**Failure troubleshooting**: If there is no sound, first run `amixer set Master unmute` to unmute and raise the volume, then confirm that the correct output device is selected; for HDMI audio, select the HDMI sink.

### Network

Network access falls into wired and wireless modes. The factory system uses NetworkManager to manage the network by default; `eth1` is the management port and `eth0` is the general-purpose port.

#### Wired Network

1. Plug the Ethernet cable into the RJ45 port of the development board and confirm that the port indicator LED lights up.
2. Distinguish their purposes by the interface labels: `eth1` is the management port with a fixed static address, and `eth0` is the general-purpose port that obtains an address automatically via DHCP.

<DocScope products="RDK S100">

RDK S100 provides 2 1000M Ethernet ports (RJ45): U43 is `eth0`, and U45 is `eth1`.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-u43-u45-eth.png" alt="RDK S100 Gigabit Ethernet ports (U43 eth0 / U45 eth1)" style={{ width: '70%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

RDK S600 provides 2 1GbE ports (U44, corresponding to `eth0`/`eth1`), 2 10GbE ports (U45, corresponding to `eth2`/`eth3`), and 1 MCU-domain 1GbE port (U80).

</DocScope>

**Expected result**: `eth1` has the fixed static address `192.168.127.10/24`, and `eth0` obtains an address via DHCP.

```bash
ip addr show eth1
```

In the expected output, the `inet` line shows `192.168.127.10/24`. After power-on, you can also view the address directly on the monitor, or log in via serial or SSH and run `ip addr`.

**Failure troubleshooting**: If no address is found, use `nmcli device show eth1` to check the connection status, and try `nmcli connection up eth1_cfg` to activate the connection; if there is still no address, replace the Ethernet cable or port. For details, see [Network Configuration](../System_configuration/network_config.md).

#### Wireless Network

Wi-Fi requires the M.2 Key E Wi-Fi and Bluetooth module to be installed first; for connection configuration, see [Network Configuration](../System_configuration/network_config.md).

**Expected result**: In the Desktop edition, click the Wi-Fi icon in the upper-right corner of the desktop, select a hotspot, and enter the password to connect; in the Server edition, you can scan for hotspots first:

```bash
sudo nmcli device wifi list
```

The output shows the list of nearby hotspots. After a successful connection, run `ip addr show wlan0` to view the IP address assigned by the router.

**Failure troubleshooting**: If no hotspots are found during scanning, confirm that the module is installed and check the status of `wlan0` in `nmcli device`; if it reports that scanning is too frequent, wait a moment and retry.

### USB Flash Connection

USB interfaces fall into two categories by purpose; confirm the purpose before connecting to avoid plugging into the wrong port.

- **Storage devices**: USB Type-A ports are used to connect storage devices such as USB flash drives and portable hard drives.
- **Flashing and debugging**: The USB Type-C port is used for system flashing and serial debugging and only supports Device mode; it is not used as a regular USB data port. For flashing instructions, see [System Flashing](./install_os_and_setup/instruction.md).

<DocScope products="RDK S100">

The USB Type-C port on RDK S100 is J16, with 2 built-in CH340 chips corresponding respectively to the debug serial ports of the Main domain and MCU domain. The two CH340 serial ports recognized by the PC have no fixed COM order and cannot be identified by COM number alone; check them in Device Manager and open each one to confirm: the one outputting Linux boot logs and a login prompt is the Main domain, and the one outputting MCU logs is the MCU domain. The MCU-domain serial port outputs logs only by default and has no Shell; if you need a Shell, flash MCU firmware with Shell support. Both serial ports use a baud rate of 921600.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j16-typec.png" alt="RDK S100 Type-C port (J16)" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

The USB Type-C port on RDK S600 is J4 (flash connection), with 2 built-in CH340 chips corresponding respectively to the debug serial ports of the Main domain and MCU domain. The two CH340 serial ports recognized by the PC have no fixed COM order and cannot be identified by COM number alone; check them in Device Manager and open each one to confirm: the one outputting Linux boot logs and a login prompt is the Main domain, and the one outputting MCU logs is the MCU domain. The MCU-domain serial port outputs logs only by default and has no Shell; if you need a Shell, flash MCU firmware with Shell support. Both serial ports use a baud rate of 921600.

</DocScope>

**Expected result**: After plugging in a USB flash drive, the system recognizes it as a storage device; the Desktop edition mounts it automatically and it can be accessed in the file manager. After connecting to a PC with a Type-C data cable, the PC can recognize two serial ports for the Main domain and MCU domain.

**Failure troubleshooting**: If the USB flash drive is not recognized, try another USB Type-A port; NTFS partitions require `ntfs-3g` to be installed before they can be read and written. If the serial ports are not recognized, confirm that you are using a shielded Type-C data cable that supports data transfer, and install the CH340 driver on the PC.

## First Boot

1. Connect the power adapter; do not toggle the power switch yet.
2. Connect the monitor (HDMI), keyboard, and mouse (Desktop edition), or connect the Type-C data cable and open the PC serial terminal (Server edition).
3. Connect the Ethernet cable (optional; recommended for remote login).
4. Toggle the power switch to `ON` to power on the development board.
5. Observe that the power indicator LED stays on and the system running indicator LED blinks.
6. On first boot, the default environment configuration is completed automatically, and the desktop or console appears after about 45 seconds.

:::tip Tip
The system includes two default accounts. Change the passwords promptly after the first login.

- Standard user: username `sunrise`, password `sunrise`
- Superuser: username `root`, password `root`
:::

## Verify Results

<DocScope products="RDK S100">

| Check item | Command or observation point | Success criteria |
| --- | --- | --- |
| Power supply normal | Observe the power indicator LED | Steady on (POWER green LED) |
| System running | Observe the system running indicator LED | Blinking (SYSTEM orange LED) |
| Display recognized | `cat /sys/class/drm/card0-HDMI-A-1/status` | Outputs `connected` |
| Desktop or console | Observe the monitor output | Desktop edition shows the Ubuntu desktop; Server edition shows the login prompt on the serial console |
| Wired network | `ip addr show eth1` | The `inet` line shows `192.168.127.10/24` |
| Keyboard and mouse usable | Move the cursor and type characters on the desktop | The cursor moves and characters can be entered |
| Audio (optional) | `aplay -l` | Lists devices such as `hw:0,0` after the audio device is connected |

</DocScope>

<DocScope products="RDK S600">

| Check item | Command or observation point | Success criteria |
| --- | --- | --- |
| Power supply normal | Observe the power indicator LED | Steady on (D60 Power LED) |
| System running | Observe the system running indicator LED | Blinking (D59 System LED) |
| Display recognized | `cat /sys/class/drm/card0-HDMI-A-1/status` | Outputs `connected` |
| Desktop or console | Observe the monitor output | Desktop edition shows the Ubuntu desktop; Server edition shows the login prompt on the serial console |
| Wired network | `ip addr show eth1` | The `inet` line shows `192.168.127.10/24` |
| Keyboard and mouse usable | Move the cursor and type characters on the desktop | The cursor moves and characters can be entered |
| Audio (optional) | `aplay -l` | Lists devices such as `hw:0,0` after the audio device is connected |

</DocScope>

## FAQ

### The power indicator LED does not light up after power-on

**Cause**: The adapter plug is not inserted firmly, the power switch is not toggled to ON, or the power outlet has no output.

**Solution**: Reinsert the adapter and DC plug firmly, confirm that the switch is toggled to ON, and retest with an outlet that supplies power normally; also confirm that you are using the included adapter.

### No display output after power-on

**Cause**: The monitor input source is not switched, the HDMI cable has poor contact, or the monitor resolution is incompatible with the board output.

**Solution**: Switch the monitor input source to the corresponding HDMI port, and reinsert the HDMI cable firmly or replace it. If there is still no output, retest with a 1920×1080 monitor and confirm that the Desktop edition graphical service has started.

### The development board fails to boot or reboots repeatedly

**Cause**: Insufficient power supply, wrong power-on sequence (an independently powered peripheral powered on before the development board causing back-feeding), or the boot media DIP switch is not at the default boot position.

**Solution**: Use the included adapter for power, power on the development board before independently powered peripherals, and set the boot media DIP switch back to the default boot position.

### The system boot stops at the U-Boot prompt

**Cause**: Unexpected input was received on the debug serial port at the moment of power-on, interrupting the U-Boot automatic boot process.

**Solution**: At the prompt, enter `boot` and press Enter to try to continue booting; or unplug the serial cable and power on the development board again.

### Keyboard and mouse are unresponsive

**Cause**: Poor USB port contact, or a Bluetooth keyboard and mouse is used without the Wi-Fi and Bluetooth module installed.

**Solution**: Try another USB Type-A port; for a Bluetooth keyboard and mouse, first install the M.2 Key E module and complete pairing, see [Bluetooth Configuration](../System_configuration/bluetooth_config.md).

### No IP address found on the Ethernet port

**Cause**: Poor contact of the Ethernet cable or port, or the NetworkManager connection is not activated.

**Solution**: Reinsert the Ethernet cable firmly or try another port, check the connection status with `nmcli device show eth1` and activate the connection. For details, see [Network Configuration](../System_configuration/network_config.md).

### No serial output or garbled output

**Cause**: Mismatched serial parameters, or the cable used is not a Type-C cable that supports data transfer.

**Solution**: Set the serial parameters to baud rate `921600`, data bits 8, no parity, stop bits 1, and no flow control; replace the Type-C data cable with one that supports data transfer, and confirm that the CH340 driver is installed on the PC.

### The USB flash drive is not recognized after plugging in

**Cause**: Abnormal USB port contact or power supply, or the partition format is not supported by the system.

**Solution**: Try another USB Type-A port; for a USB flash drive with an NTFS partition, install `ntfs-3g` and remount it.
