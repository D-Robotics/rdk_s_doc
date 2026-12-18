---
sidebar_position: 3
title: "PCIe Module Function Configuration in Kernel"
description: "PCIe defconfig options, DTS controller nodes, and link mode settings"
---
# PCIe Module Function Configuration in Kernel

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

In the Kernel, PCIe configuration is divided into two parts: defconfig and DTS. This document describes the configuration options and product differences for these two parts.

- **Positioning**: Provides the kernel configuration and device tree configuration required to enable PCIe (RC or EP mode).
- **Target audience**: Mode 3 commercial customers/deep teams that need to build the kernel themselves or adjust the PCIe link mode.
- **Prerequisites**: Understanding of PCIe hardware specifications and software module partitioning; see [PCIe Hardware Specifications](./01_s100x_pcie_hw_guide.md) and [PCIe Software Architecture](./02_s100x_pcie_sw_arch.md).
- **Relationships with other modules**: PCIe and GMAC share HSI ports, and `hsi-mode` determines how the lanes are allocated between them.

## defconfig

The PCIe basic configurations that ultimately take effect in the kernel are as follows. To check them: view `out/build/kernel/.config` on the build host, or run `zcat /proc/config.gz` on the board.

```shell
CONFIG_PCI=y
CONFIG_PCI_DOMAINS=y
CONFIG_PCI_DOMAINS_GENERIC=y
CONFIG_PCI_SYSCALL=y
CONFIG_PCIEAER=y
CONFIG_PCIE_PTM=y
CONFIG_PCI_MSI=y
CONFIG_PCI_MSI_IRQ_DOMAIN=y
CONFIG_PCI_QUIRKS=y
CONFIG_PCI_DEBUG=y
CONFIG_PCI_REALLOC_ENABLE_AUTO=y
CONFIG_PCI_IOV=y
CONFIG_PCIE_BUS_SAFE=y
CONFIG_PCIEPORTBUS=y
```

:::info Note
Except for `CONFIG_PCI` and `CONFIG_PCIE_BUS_SAFE`, the items in the table above **are not explicitly written in `drobot_s{100,600}_defconfig`**; instead, they are forcibly selected by `config PCIE_HOBOT` through `select`. Symbols selected by `select` cannot be disabled in `menuconfig`; to adjust them, modify `source/hobot-drivers/pcie/Kconfig`.
:::

The configurations required to enable RC mode are as follows (`CONFIG_PCIE_HOBOT` is selected by `CONFIG_PCIE_HOBOT_RC` through `select` and does not need to be written into defconfig separately):

```shell
CONFIG_PCIE_HOBOT=m
CONFIG_PCIE_HOBOT_RC=m
CONFIG_PCIE_HOBOT_EP_DEV=m
CONFIG_PCIE_HOBOT_EP_DEV_MAN=m
```

The configurations required for NVMe support in RC mode are as follows:

```shell
CONFIG_BLK_DEV_NVME=m
```

The configurations required to enable EP mode are as follows (`CONFIG_PCIE_HOBOT` is selected by `CONFIG_PCIE_HOBOT_EP` through `select`):

```shell
CONFIG_PCIE_HOBOT=m
CONFIG_PCIE_HOBOT_EP=m
CONFIG_PCIE_HOBOT_EP_FUN=m
```

Among these, hybrid is a mandatory feature and is already included in the configurations above. Optional switches can be configured as needed and are related to VNET:

```shell
CONFIG_PCIE_HOBOT_EP_FUN_VNET=y
CONFIG_PCIE_HOBOT_EP_DEV_VNET=y
```

Debug-related configuration:

```shell
CONFIG_PCIE_HOBOT_DEBUG=y
```

<DocScope products="RDK S600">
The S600 defconfig also includes the following configuration option, used for link compensation of the on-board redriver:

```shell
CONFIG_PCIE_HOBOT_REDRIVER=y
```
</DocScope>

## DTS
Note that the same controller can only be configured as RC or EP mode.

### RC Mode

The controller configuration nodes are: `hobot_pcie_rc0` and `hobot_pcie_rc1`.

To enable or disable RC mode for a controller, modify its `status` field: write `okay` to enable it, or `disabled` to disable it.

The power-on and PERST release timing of downstream devices is determined by whether `switch-perst-gpios` is present: when this item is configured, the driver releases the Switch PERST first and establishes the primary link, then releases the ponrst and PERST of each downstream device; when it is not configured, the driver directly releases the ponrst and PERST of downstream devices and then establishes the link. The `hobot_pcie_rc0` of both products configures this item.

<DocScope products="RDK S100">
In the chip-level device tree `drobot-s100-soc.dtsi`, `hobot_pcie_rc0` is `okay` by default and `hobot_pcie_rc1` is `disabled` by default. The actual status is subject to the override in the board-level dts.

The RC/EP role of the controller is jointly determined by the SIP model and the `ADC_IO[1]` strap: `0x4` is S100P + RC, `0x5` is S100P + EP, `0xA` is S100E + RC, and `0xB` is S100E + EP (SIP Hardware Design Guide p. 58). This strap is determined by hardware and is not a device tree configuration item.
</DocScope>

<DocScope products="RDK S600">
In the chip-level device tree `drobot-s600-soc.dtsi`, both `hobot_pcie_rc0` and `hobot_pcie_rc1` are `disabled` by default and are overridden to `okay` by the board-level `rdk-s600-mcb.dtsi`.

The RC/EP role of the controller is determined by software and requires no hardware configuration (Module Hardware Design Guide p. 25).
</DocScope>

### EP Mode

The controller configuration nodes are: `hobot_pcie_ep0` and `hobot_pcie_ep1`.

In addition to configuring the controller itself, its child nodes `funX` also need to be configured.
`fun0` must be configured as enabled.

### PCIe Link Configuration

PCIe and the Ethernet MAC share the lanes of the HSI port. The allocation differs between the two products; see the available modes of each below.

<DocScope products="RDK S100">
S100 PCIe links support 3 modes:
- 0x1: PCIe0 x4 Lane;
- 0x4: PCIe0 x2 Lane + GMAC0 + GMAC1;
- 0x8: PCIe0 x1 Lane + PCIe1 x1 Lane + GMAC0 + GMAC1;

The link configuration in dts is as follows:
```dts
/* rdk-v0p5.dtsi */
...

    &hsis0 {
        hsi-mode = <0x4>;  /* 0x1: pcie x4, 0x4: pcie x2 + gmac0 + gmac1, 0x8: pcie0 x1 + pcie1 x1 + gmac0 + gmac1 */
    };

...
```

Lane capabilities of the two controllers (4 nodes for the RC/EP roles; see `drobot-s100-soc.dtsi`):

| Controller | max-link-speed | num-lanes | Description |
|---|---|---|---|
| `hobot_pcie_rc0` / `ep0` | 4 (Gen4) | 2 | Supports Gen4 x2 |
| `hobot_pcie_rc1` | 1 (Gen1) | 2 | Limited to Gen1 x2 |
| `hobot_pcie_ep1` | 1 (Gen1) | 1 | Limited to Gen1 x1 |
</DocScope>
<DocScope products="RDK S600">
S600 PCIe links support 3 modes:
- 0x1: PCIe0 x4 Lane;
- 0x2: PCIe0 x2 Lane + PCIe1 x2 Lane;
- 0x4: PCIe0 x2 Lane + GMAC0 + GMAC1;

```dts
/* rdk-s600-mcb.dtsi */
...
    &hsis0 {
        hsi-mode = <2>;  /* 0x1: pcie x4, 0x2: pcie x2x2, 0x4: pciex2 + ethx2 */
    };
...
```

Lane capabilities of the two controllers (4 nodes for the RC/EP roles; see `drobot-s600-soc.dtsi`):

| Controller | max-link-speed | num-lanes | Description |
|---|---|---|---|
| `hobot_pcie_rc0` / `ep0` | 4 (Gen4) | 2 | Supports Gen4 x2 |
| `hobot_pcie_rc1` / `ep1` | 4 (Gen4) | 2 | Supports Gen4 x2 |
</DocScope>

:::info Note
The definition of `hsi-mode` values can be found in the driver at `hobot-drivers/ethernet/hobot/core/hobot_xpcs.c`: `CFG_MODE_PCIEX4 = 0x1`, `CFG_MODE_PCIEX2X2 = 0x2`, `CFG_MODE_ETHX2_PCIEX2 = 0x4`, `CFG_MODE_ETHX2_PCIEX1X1 = 0x8`.
:::

## Debugging

### Confirm the Link and Devices

```bash
lspci                          # Recognized PCIe devices; no output means no link training succeeded
ls /sys/bus/pci/devices/       # sysfs nodes of recognized devices
lspci -vv | grep -i lnksta     # Negotiated speed and width of each link hop
```

When the link fails to come up, the kernel log contains failure messages printed by the driver:

```bash
dmesg | grep -iE "link up|failed link"
# <controller device name>: not link up             ← establish_all_link failed
# <controller device name>: all failed link.        ← link establishment failed during resume
```

### View LTSSM Status

When link training stalls, you can have the driver export the state dwell trace of the LTSSM state machine to see where it stopped. Each controller has a character device node under `/dev/` (`hobot_pcie0` corresponds to `hobot_pcie_rc0`, and `hobot_pcie1` corresponds to `hobot_pcie_rc1`, i.e., the `ctrl-index` in the device tree):

| Write Command | Effect |
|---|---|
| `echo 5 > /dev/hobot_pcie0` | Reset LTSSM and print a state trace once |
| `echo 6 <间隔> > /dev/hobot_pcie0` | Start the LTSSM state polling thread, printing when the state changes; `<间隔>` is the polling period |
| `echo 7 > /dev/hobot_pcie0` | Stop the polling thread |

:::warning Note
Command 6 must include the polling period parameter; writing `echo 6` alone does not start the thread (the driver returns directly when the period is 0). The parameter is parsed as **hexadecimal**, in milliseconds, and is clamped to a maximum of 1000. For example, `echo 6 64` means 0x64 = 100 ms.
:::

The trace is output to the kernel log. Each line gives the dwell count and state name of the state machine in each state, and the last line indicates where training stalled:

```bash
echo 5 > /dev/hobot_pcie0
dmesg | tail -20
# <controller device name>: LTSSM0: <dwell count> <register value> <state value> <state name>
# <controller device name>: LTSSM1: <dwell count> <register value> <state value> <state name>
```

:::info Note
This interface is controlled by `CONFIG_PCIE_HOBOT_DEBUG`, which is `=y` by default in the defconfig of both S100 and S600 and does not need to be enabled separately. For command values and branch implementation, see `hobot-drivers/pcie/hobot-debug.c` and `hobot.h`.
:::

## FAQ

### `lspci` Does Not Show PCIe Devices

**Symptom**: After power-on, `lspci` produces no output or is missing expected devices, and `not link up` appears in the kernel log.

**Cause**: Link training has not completed, so downstream devices are not recognized. Common causes are that the downstream device is not powered or PERST is not released.

**Solution**:

1. Confirm that the controller is enabled: `status` of `hobot_pcie_rcX` in the device tree is `okay`.
2. Confirm that `hsi-mode` assigns lanes to this controller (see [PCIe Link Configuration](#pcie-link-configuration)). No link will exist on the controller if lanes are not assigned.
3. Check whether `ep-ponrst-gpios` (power-on reset) and `ep-perst-gpios` (PERST) cover **all** downstream devices under this controller. When establishing the link, the driver applies the power-on and deassert-reset sequence uniformly to array elements; the order of elements in the array does not affect the result. Devices omitted from the array will not have the reset sequence executed by the driver, and their power-on and reset status must be confirmed against the schematic.
4. If the issue is still not identified, use [View LTSSM Status](#view-ltssm-status) to confirm where training is stuck.

### Link Speed or Lane Count Lower Than Expected

**Symptom**: The speed or width negotiated in `LnkSta` of `lspci -vv` is lower than the device capability.

**Cause**: `hsi-mode` assigns fewer lanes to the controller than the device capability, or the controller is limited by `max-link-speed` / `num-lanes`.

**Solution**: Check whether `hsi-mode` and the controller's `num-lanes` and `max-link-speed` in the device tree match expectations; see [PCIe Link Configuration](#pcie-link-configuration).
