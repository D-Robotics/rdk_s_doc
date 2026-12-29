---
sidebar_position: 11
title: "Wi-Fi Driver Debugging Guide"
description: "Wi-Fi module driver, kernel configuration, and device tree, including interface confirmation and PCIe debugging"
---

# Wi-Fi Driver Debugging Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

The Wi-Fi module is connected to the M.2 interface expanded from PCIe. This document describes the module driver, kernel configuration, and device tree, as well as interface confirmation and PCIe debugging methods on the driver side.

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams). Suitable for BSP/driver engineers who debug the Wi-Fi module driver, kernel device tree configuration, or troubleshoot module recognition anomalies.

**Prerequisites**: RDK OS is flashed and you can log in to the board; you understand the basics of PCIe and Linux wireless drivers.

**Relationships with Other Modules**: This document only covers the module driver and device tree configuration. For networking (Station/Soft AP) usage, see [Network Configuration](/System_configuration/network_config); for the PCIe side, see [PCIe Usage Guide](/Advanced_development/driver_development/driver_pcie).

### Hardware Resources

<DocScope products="RDK S100">

| Item | Content |
|---|---|
| Module Model | AW-XM612-plus |
| Chip | Broadcom BCM55560/2 |
| Driver | `brcmfmac` (module) |
| Firmware | `/lib/firmware/cypress/cyfmac55572-pcie` (`.trxse` main firmware, `.txt` NVRAM, `.clm_blob` regulatory matrix) |
| Interface | `wlan0` + P2P-device |

</DocScope>
<DocScope products="RDK S600">

| Item | Content |
|---|---|
| Module Model | AW-XB560NF |
| Chip | Realtek RTL8852CE |
| Driver | `rtl8852ce` (built-in) |
| Firmware | Embedded and compiled into the driver |
| Interface | `wlan0` + `wlan1` (dual-interface concurrency) |

</DocScope>

:::note
The module model is the configuration of the current batch and may vary by shipping batch. When changing the module, adjust the driver and firmware accordingly.
:::

## Driver Code

<DocScope products="RDK S100">

The S100 Wi-Fi driver is the mainline kernel `brcmfmac`, used together with firmware provided by the module vendor:

```bash
source/kernel/drivers/net/wireless/broadcom/brcm80211/brcmfmac/    # brcmfmac driver source code
```

The on-board firmware is located in `/lib/firmware/cypress/`, which is the `brcmfmac` firmware library containing firmware files for multiple Broadcom chip families. The driver matches files with the corresponding prefix by device ID; this module uses the three files with the `cyfmac55572-pcie` prefix:

```bash
root@ubuntu:~# ls /lib/firmware/cypress/cyfmac55572-pcie.*
/lib/firmware/cypress/cyfmac55572-pcie.clm_blob
/lib/firmware/cypress/cyfmac55572-pcie.trxse
/lib/firmware/cypress/cyfmac55572-pcie.txt
```

Functions of the three files:

| File | Function |
|---|---|
| `cyfmac55572-pcie.trxse` | Main firmware, the program downloaded by the driver to the chip for execution |
| `cyfmac55572-pcie.txt` | NVRAM board-level parameters, containing `key=value` configurations such as MAC address, board type, antenna, and transmit power |
| `cyfmac55572-pcie.clm_blob` | Regional regulatory matrix (CLM): legal channels and power limits for each country/region |

When loading firmware, the driver first tries files with a board-level suffix (such as `cyfmac55572-pcie.drobot,s100-rdk.trxse`), and falls back to the generic filename if missing. Therefore, seeing `Direct firmware load for cyfmac55572-pcie.drobot,s100-rdk.trxse failed` in the log is a normal fallback process.

:::note
A missing `clm_blob` does not affect basic networking, but available channels are limited. The `devid=0xbd31` in the NVRAM file `cyfmac55572-pcie.txt` matches the device ID shown by `lspci`, which is the basis for matching the firmware to the board type.
:::

</DocScope>
<DocScope products="RDK S600">

The S600 Wi-Fi driver is the `rtl8852ce` provided by the Realtek vendor, located in the kernel staging directory:

```bash
source/kernel/drivers/staging/rtl8852ce/    # RTL8852CE driver source code (vendor driver)
```

This driver is compiled into the kernel (`CONFIG_RTL8852CE=y`) and loaded at system boot. **The firmware is embedded and compiled into the driver** (`CONFIG_FILE_FWIMG=n`), so no external firmware files under `/lib/firmware/` are required.

:::note
The SDK also contains the upstream kernel driver `rtw89_8852ce` (`drivers/net/wireless/realtek/rtw89`, compiled as module `CONFIG_RTW89_8852CE=m`). Although this module is loaded (visible in `lsmod`), because the built-in `rtl8852ce` driver has already bound the PCI device first, `rtw89_8852ce` is not bound to any device (its reference count in `lsmod` is 0).

To determine which driver is actually in use, rely on the binding relationship rather than whether it appears in `lsmod`:

```bash
root@drobot:~# readlink /sys/class/net/wlan0/device/driver
../../../../../../../../../bus/pci/drivers/rtl8852ce
root@drobot:~# lspci -v -s 04:00.0 | grep "driver in use"
        Kernel driver in use: rtl8852ce
```

The `Kernel modules:` field of `lspci` lists all available modules matching that PCI ID (including `rtw89_8852ce`) and does not indicate what is actually in use.
:::

</DocScope>

### Kernel Configuration

<DocScope products="RDK S100">

Configuration file path: `source/hobot-drivers/configs/drobot_s100_defconfig`

```bash
CONFIG_CFG80211=m            # Wireless configuration subsystem
CONFIG_MAC80211=m            # Wireless MAC subsystem
CONFIG_BRCMFMAC=m            # Broadcom FullMAC driver
CONFIG_BRCMFMAC_PCIE=y       # PCIe bus support for brcmfmac
CONFIG_BRCMFMAC_USB=y        # USB bus support for brcmfmac
```

</DocScope>
<DocScope products="RDK S600">

Configuration file path: `source/hobot-drivers/configs/drobot_s600_defconfig`

```bash
CONFIG_CFG80211=m            # Wireless configuration subsystem
CONFIG_MAC80211=m            # Wireless MAC subsystem
CONFIG_RTL8852CE=y           # Realtek RTL8852CE vendor driver (built-in)
```

</DocScope>

## Device Tree Configuration

PCIe-expanded Wi-Fi modules require the host side to control module signals such as reset and reg_on, which are configured in the device tree. During initialization, the PCIe driver requests these GPIOs and performs operations such as de-asserting reset.

<DocScope products="RDK S100">

Defined in `source/hobot-drivers/kernel-dts/rdk-v0p5.dtsi`:

```dts
&hobot_pcie_rc0 {
	refclk-mode = <2>; /* 0:internal; 1:CC; 2:SRNS; 3:SRIS; */
	num-lanes = <2>;

	switch-perst-gpios = <&gpio_exp_27 14 GPIO_ACTIVE_LOW>;	/* SWITCH_PERSTB */

	ep-ponrst-gpios = <&gpio_exp_24 3 GPIO_ACTIVE_LOW>,	/* WIFI_REG_ON */
			<&gpio_exp_20 0 GPIO_ACTIVE_LOW>,	/* USBHUB1_PWRON */
			<&gpio_exp_20 7 GPIO_ACTIVE_LOW>;	/* USBHUB2_PWRON */

	ep-perst-gpios = <&gpio_exp_20 3 GPIO_ACTIVE_LOW>,	/* NVME_PERSTB */
			<&gpio_exp_24 2 GPIO_ACTIVE_LOW>,	/* WIFI_PERSTB */
			<&gpio_exp_27 15 GPIO_ACTIVE_LOW>,	/* USBHUB1_PERSTB */
			<&gpio_exp_20 5 GPIO_ACTIVE_LOW>;	/* USBHUB2_PERSTB */
};
```

The Wi-Fi related signals are `WIFI_REG_ON` (the first item of `ep-ponrst`) and `WIFI_PERSTB` (the second item of `ep-perst`).

</DocScope>
<DocScope products="RDK S600">

Defined in `source/hobot-drivers/kernel-dts/rdk-s600-mcb.dtsi`:

```dts
&hobot_pcie_rc0 {
        status = "okay";
        refclk-mode = <2>;      /* 1:CC; 2:SRNS; 3:SRIS; */

        max-link-speed = <4>;   /* pcie gen4 */
        num-lanes = <2>;        /* 2 lane */

        switch-perst-gpios = <&gpio_exp_27 14 GPIO_ACTIVE_LOW>;         /* asm2806 switch perst */

        ep-ponrst-gpios = <&gpio_exp_20 0 GPIO_ACTIVE_LOW>,             /* asm3042 hub 0 power on reset */
                        <&gpio_exp_20 7 GPIO_ACTIVE_LOW>,               /* asm3042 hub 1 power on reset */
                        <&gpio_exp_27 6 GPIO_ACTIVE_LOW>,               /* asm3042 hub 2 power on reset */
                        <&gpio_exp_24 3 GPIO_ACTIVE_LOW>;               /* m2.e wifi reg on reset */

        ep-perst-gpios = <&gpio_exp_27 15 GPIO_ACTIVE_LOW>,             /* asm3042 hub 0 perst */
                        <&gpio_exp_20 5 GPIO_ACTIVE_LOW>,               /* asm3042 hub 1 perst */
                        <&gpio_exp_20 4 GPIO_ACTIVE_LOW>,               /* asm3042 hub 2 perst */
                        <&gpio_exp_24 2 GPIO_ACTIVE_LOW>;               /* m2.e perst(wifi perst) */
};
```

The Wi-Fi related signals are `m2.e wifi reg on reset` (the last item of `ep-ponrst`) and `m2.e perst` (the last item of `ep-perst`).

</DocScope>

## Usage

### Kernel Stage

After the driver is loaded, it registers wireless interfaces with the kernel, requests firmware, and initializes the chip.

<DocScope products="RDK S100">

`brcmfmac` is compiled as a module, and the loading log unfolds in the order "driver registration → firmware request → firmware fallback → initialization complete":

```bash
root@ubuntu:~# dmesg | grep brcmfmac
[    3.706964] usbcore: registered new interface driver brcmfmac
[    3.707196] brcmfmac 0000:04:00.0: enabling bus mastering
[    5.288738] brcmfmac: brcmf_fw_alloc_request: using cypress/cyfmac55572-pcie for chip BCM55560/2
[    5.288875] brcmfmac 0000:04:00.0: Direct firmware load for cypress/cyfmac55572-pcie.drobot,s100-rdk.trxse failed with error -2
[    5.291742] brcmfmac: brcmf_fw_request_firmware: no board-specific nvram available (ret=-2), device will use cypress/cyfmac55572-pcie.txt
[    5.292242] brcmfmac: brcmf_fw_request_firmware: no board-specific nvram available (ret=-2), device will use cypress/cyfmac55572-pcie.clm_blob
[    6.239669] brcmfmac: brcmf_c_preinit_dcmds: Firmware: BCM55560/2 wl0: Nov 15 2024 02:48:37 version 18.53.421.21 (5f285ce) FWID 01-94c1563b
[    9.408673] brcmfmac: brcmf_generic_offload_config: successfully set generic offload profile:1 feat:0x3ff
```

Log markers for each stage:

| Stage | Log Marker | Description |
|---|---|---|
| Driver registration | `usbcore: registered new interface driver brcmfmac` | The brcmfmac module is registered |
| PCIe enablement | `enabling bus mastering` | PCIe device enabled |
| Firmware request | `using cypress/cyfmac55572-pcie for chip BCM55560/2` | Firmware prefix matched by device ID |
| Board-level fallback | `Direct firmware load for ...drobot,s100-rdk.trxse failed`, `no board-specific nvram available` | Board-level firmware is missing, falling back to generic files; this is normal |
| Initialization complete | `Firmware: BCM55560/2 ... FWID 01-94c1563b` | Firmware loaded successfully, chip ready |

</DocScope>
<DocScope products="RDK S600">

`rtl8852ce` is compiled into the kernel with embedded firmware and loaded automatically at boot. The loading log unfolds in the order "driver initialization → PCIe enablement → hardware abstraction layer initialization → firmware enablement":

```bash
root@drobot:~# dmesg | grep -iE "8852|RTW:|PHL:"
[    0.394674] RTW: rtl8852ce v1.19.16.1-209-g42a776f89.20250731_Certified_Module_beta
[    3.698539] rtl8852ce 0000:04:00.0: enabling device (0000 -> 0002)
[    3.698560] rtl8852ce 0000:04:00.0: enabling bus mastering
[    3.699227] PHL: [BTC], hal_btc_init(): Init 8852C!!
[    3.712321] PHL: hal_cfg_fw_8852c : fw_en 1.
[    4.002669] RTW: retriveFromFile openFile path:/lib/firmware/rtl8852ce/efuse.map Fail, ret:-2
[    4.002677] PHL: rtw_hal_efuse_shadow_file_load:: /lib/firmware/rtl8852ce/efuse.map FAIL
[   11.164399] PHL: hal_cfg_fw_8852c : fw_en 1.
```

Log markers for each stage:

| Stage | Log Marker | Description |
|---|---|---|
| Driver initialization | `RTW: rtl8852ce v1.19.16.1-...` | Vendor driver and version |
| PCIe enablement | `enabling device`, `enabling bus mastering` | PCIe device enabled |
| PHL initialization | `PHL: [BTC], hal_btc_init(): Init 8852C!!` | Hardware abstraction layer initialization |
| Firmware enablement | `PHL: hal_cfg_fw_8852c : fw_en 1.` | Embedded firmware enabled |
| Optional shadow | `efuse.map ... Fail, ret:-2` | Optional shadow efuse missing; can be ignored |

`efuse.map` is an optional shadow efuse override file used to override the chip efuse configuration during debugging. The main firmware is embedded in the driver and does not depend on this file.

:::note
The `grep` keywords `8852|RTW:|PHL:` above are used to keep only vendor driver logs. Filtering with `rtl` also brings out logs from other subsystems such as Bluetooth (`Bluetooth: hci0: RTL`) and the Ethernet PHY (`RTL8211F`). Because the firmware is embedded, there is no separate success marker line during loading; for the criterion of initialization completion, see interface confirmation in "User-Space Usage" below.
:::

</DocScope>

### User-Space Usage

#### Confirming the Wireless Interfaces

After the driver registers successfully, a `wlan` interface appears, which can be viewed with `ip link` or `iw dev`.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# ip link show wlan0
4: wlan0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc pfifo_fast state DOWN mode DORMANT group default qlen 1000
    link/ether 28:d0:43:83:5a:d3 brd ff:ff:ff:ff:ff:ff
    altname wlp4s0
```

`iw dev` shows the interface type and channel. In addition to `wlan0`, the S100 also has a P2P-device interface:

```bash
root@ubuntu:~# iw dev
phy#0
	Unnamed/non-netdev interface
		wdev 0x2
		addr 2a:d0:43:83:5a:d3
		type P2P-device
	Interface wlan0
		ifindex 4
		wdev 0x1
		addr 28:d0:43:83:5a:d3
		type managed
		channel 1 (2412 MHz), width: 20 MHz, center1: 2412 MHz
```

</DocScope>
<DocScope products="RDK S600">

The S600 registers two interfaces, `wlan0` and `wlan1`, supporting dual-interface concurrency:

```bash
root@drobot:~# iw dev
phy#0
	Interface wlan1
		ifindex 6
		wdev 0x2
		addr ee:3a:56:69:cb:9c
		type managed
		channel 36 (5180 MHz), width: 20 MHz, center1: 5180 MHz
	Interface wlan0
		ifindex 5
		wdev 0x1
		addr ec:3a:56:69:cb:9c
		type managed
		channel 36 (5180 MHz), width: 20 MHz, center1: 5180 MHz
```

</DocScope>

#### Viewing Driver and Bus Information

`ethtool -i` can confirm the driver name, firmware version, and PCIe bus location at the same time:

<DocScope products="RDK S100">

```bash
root@ubuntu:~# ethtool -i wlan0
driver: brcmfmac
firmware-version: 01-94c1563b
bus-info: 0000:04:00.0
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# ethtool -i wlan0
driver: rtl8852ce
version: v1.19.16.1-209-g42a776f89.20250
firmware-version: N/A
bus-info: 0000:04:00.0
```

</DocScope>

#### Confirming Module Loading (Modular Drivers Only)

<DocScope products="RDK S100">

`brcmfmac` is a module and can be confirmed with `lsmod`:

```bash
root@ubuntu:~# lsmod | grep -iE "brcmfmac|brcmutil|cfg80211"
brcmfmac              589824  0
brcmutil              262144  1 brcmfmac
cfg80211             1179648  1 brcmfmac
```

</DocScope>
<DocScope products="RDK S600">

`rtl8852ce` is compiled into the kernel and is not listed in `lsmod`. For confirmation, see `ethtool -i` above.

</DocScope>

## Debugging

### Confirming PCIe Devices

Use `lspci` to confirm whether the module is enumerated by PCIe. When the module is offline, the entire node does not appear.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# lspci -vt
-+-[0000:01]---00.0-[02-07]----00.0-[03-07]--+-00.0-[04]----00.0  Anchor Chips Inc. Device bd31
 |                                           +-02.0-[05]--
 |                                           +-06.0-[06]----00.0  ASMedia Technology Inc. Device 3042
 |                                           \-0e.0-[07]----00.0  ASMedia Technology Inc. Device 3042
 \-[0000:00]-
```

`04:00.0`'s `Anchor Chips Inc. Device bd31` is the Wi-Fi module (`bd31` corresponds to the Broadcom CY55572 device ID). `05:00.0` is the NVMe slot, which is empty when no device is installed. `06:00.0` and `07:00.0` are two USB hubs.

View the specific node to confirm driver binding:

```bash
root@ubuntu:~# lspci -v -s 04:00.0
04:00.0 Network controller: Anchor Chips Inc. Device bd31 (rev 02)
	Subsystem: Anchor Chips Inc. Device 0000
	Kernel driver in use: brcmfmac
	Kernel modules: brcmfmac
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# lspci -vt
-[0000:01]---00.0-[02-07]----00.0-[03-07]--+-00.0-[04]----00.0  Realtek Semiconductor Co., Ltd. RTL8852CE PCIe 802.11ax Wireless Network Controller
                                           +-02.0-[05]----00.0  ASMedia Technology Inc. ASM3042 USB 3.2 Gen 1 xHCI Controller
                                           +-06.0-[06]----00.0  ASMedia Technology Inc. ASM3042 USB 3.2 Gen 1 xHCI Controller
                                           \-0e.0-[07]----00.0  ASMedia Technology Inc. ASM3042 USB 3.2 Gen 1 xHCI Controller
-[0001:40]---00.0-[41]--
```

`04:00.0`'s `Realtek ... RTL8852CE` is the Wi-Fi module. `05:00.0`, `06:00.0`, and `07:00.0` are three USB hubs. `[0001:40]` is another PCIe port with no device currently.

View the specific node to confirm driver binding:

```bash
root@drobot:~# lspci -v -s 04:00.0
0000:04:00.0 Network controller: Realtek Semiconductor Co., Ltd. RTL8852CE PCIe 802.11ax Wireless Network Controller (rev 01)
	Subsystem: AzureWave Device 5600
	Kernel driver in use: rtl8852ce
	Kernel modules: rtw89_8852ce
```

`Subsystem: AzureWave Device 5600` corresponds to the module model `AW-XB560NF`. `Kernel driver in use` is the vendor driver actually in use, `rtl8852ce`; `Kernel modules` lists the candidate module matching this PCI ID, `rtw89_8852ce` (upstream driver, not actually bound; see "Driver Code").

</DocScope>

## FAQ

### lspci Does Not Show the Wi-Fi Module Node

**Cause**: The M.2 module is not seated firmly, or the PCIe endpoint is not enumerated properly.

**Solution**: Reinsert the module and confirm with `lspci -vt` that the endpoint node appears; if it still does not appear, check the module power supply and GPIO configurations such as reset and reg_on in the device tree.

### Wi-Fi Module Is Recognized but Has No `wlan` Interface

**Cause**: Successful PCIe enumeration does not mean the interface is registered. The driver may not be bound, firmware loading may have failed, or the interface name may not be `wlan0`.

<DocScope products="RDK S100">

**Solution**: Troubleshoot layer by layer along the chain:

1. **Enumeration**: Use `lspci -vt` to confirm that the `04:00.0` node exists (for this module, `Anchor Chips bd31`).
2. **Binding**: Use `lspci -v -s 04:00.0 | grep "driver in use"` to confirm that the driver is bound (for this module, `brcmfmac`); if empty, the driver is not loaded.
3. **Firmware**: Use `dmesg | grep -i brcm` to view the firmware loading log and confirm that the firmware request succeeded.
4. **Interface**: Use `ip link show` to view all interfaces, not just `wlan0`. The interface may appear under a name such as `wlp4s0`.

</DocScope>
<DocScope products="RDK S600">

**Solution**: Troubleshoot layer by layer along the chain:

1. **Enumeration**: Use `lspci -vt` to confirm that the `04:00.0` node exists (for this module, `Realtek RTL8852CE`).
2. **Binding**: Use `lspci -v -s 04:00.0 | grep "driver in use"` to confirm that the driver is bound (for this module, `rtl8852ce`); if empty, the driver is not loaded.
3. **Firmware**: Use `dmesg | grep -iE "8852|RTW:|PHL:"` to view logs and confirm that firmware loading succeeded.
4. **Interface**: Use `ip link show` to view all interfaces, not just `wlan0`. The interface may appear under a name such as `wlp4s0`.

</DocScope>

Handling for anomalies at each layer: if layer 2 fails, confirm the driver configuration according to "Kernel Configuration"; if layer 3 fails, confirm the firmware files according to "Driver Code"; if layer 4 has the interface present but with a different name, directly use the actual name.

### Interface Recognized but Cannot Connect to the Network

**Cause**: Network configuration is incomplete, or the configuration does not match the current module.

**Solution**: After confirming the interface is correct, complete Station mode networking according to [Network Configuration](/System_configuration/network_config).
