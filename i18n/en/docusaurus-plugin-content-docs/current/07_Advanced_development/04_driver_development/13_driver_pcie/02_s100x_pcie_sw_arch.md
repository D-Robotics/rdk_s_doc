---
sidebar_position: 2
title: "PCIe Software Architecture and Module Partitioning"
description: "PCIe kernel-space and user-space module partitioning, driver load/unload order, and suspend/resume flow"
---
# PCIe Software Architecture and Module Partitioning

## Overview

This document describes the software layering of PCIe, the partitioning of kernel-space and user-space modules, and the load and unload order of the drivers.

- **Positioning**: Explains which modules make up the PCIe software, what each module produces, and how to load and unload them.
- **Target audience**: Mode 3 commercial customers/deep teams that need to integrate or troubleshoot PCIe drivers.
- **Prerequisites**: Understanding of PCIe hardware specifications and link modes; see [PCIe Hardware Specifications](./01_s100x_pcie_hw_guide.md) and [PCIe Kernel Configuration](./03_s100x_pcie_sw_setup.md).
- **Relationships with other modules**: The drivers depend on the kernel PCIe subsystem, and the user-space libraries wrap the interfaces exposed by the kernel drivers.

## Software Framework

The PCIe software framework is divided into two parts: RC and EP:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/pcie/sw_arch.png" alt="Software framework diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Driver Code

```bash
source/hobot-drivers/pcie/hobot.c            # PCIe controller driver (hobot-pcie.ko)
source/hobot-drivers/pcie/hobot-rc.c         # RC controller driver (hobot-pcie-rc.ko)
source/hobot-drivers/pcie/hobot-ep.c         # EP controller driver (hobot-pcie-ep.ko)
source/hobot-drivers/pcie/hobot-ep-dev/      # Device management (including common/dev-manager/ep-dev)
source/hobot-drivers/pcie/hobot-ep-fun/      # EP-side function drivers (hobot-pcie-ep-fun)
```

For kernel configuration, see [PCIe Kernel Configuration](./03_s100x_pcie_sw_setup.md#defconfig).

## Driver Module Description

The driver-related source code is located in the hobot-drivers/pcie directory. Detailed information for each module is as follows (`component` is a requirement dimension; one `.ko` can contain multiple requirement components, so the `output` column has duplicates):

| side | component                          | output                    | Source file                     |
|------|------------------------------------|---------------------------|---------------------------------|
| both | S13E01C01 PCIe controller driver   | hobot-pcie.ko, hobot-pcie-common.ko | hobot.c, hobot-ep-dev/hobot-pcie-common/ |
| RC   | S13E01C02 PCIe device manager      | hobot-pcie-dev-manager.ko | hobot-ep-dev/hobot-pcie-dev-manager |
| both | S13E01C04 PCIe controller driver   | hobot-pcie-rc.ko          | hobot-rc.c (RC side; for EP side, see hobot-ep-fun/vnet/) |
| RC   | S13E01C10 PCIe hybrid device driver | hobot-pcie-ep-dev.ko      | hobot-ep-dev/hobot-pcie-ep-dev  |
| RC   | S13E01C11 PCIe device wrapper      | hobot-pcie-ep-dev.ko      | hobot-ep-dev/hobot-pcie-ep-dev  |
| RC   | S13E01C08 PCIe EP resource download | hobot-pcie-ep-dev.ko      | hobot-ep-dev/hobot-pcie-ep-dev  |
| RC   | S13E01C09 PCIe vnet device          | hobot-pcie-ep-dev.ko      | hobot-ep-dev/hobot-pcie-ep-dev/vnet |
| EP   | S13E01C05 PCIe EP controller driver | hobot-pcie-ep.ko          | hobot-ep.c                      |
| both | S13E01C06 PCIe function wrapper    | hobot-pcie-ep-fun.ko      | hobot-ep-fun/ (EP side; for RC side, see hobot-ep-dev-wrapper.c) |
| both | S13E01C07 PCIe hybrid driver       | hobot-pcie-ep-fun.ko      | hobot-ep-fun/hybrid/            |
| both | S13E01C07 PCIe hybrid driver       | hobot-pcie-ep-dev.ko      | hobot-ep-dev/hobot-pcie-ep-dev/hybrid/ |

## PCIe Driver Loading/Unloading

### RC Side Loading

```shell
modprobe hobot-pcie
modprobe hobot-pcie-rc
modprobe hobot-pcie-common
modprobe hobot-pcie-ep-dev
modprobe hobot-pcie-dev-manager
```

### EP Side Loading

```shell
modprobe hobot-pcie
modprobe hobot-pcie-common
modprobe hobot-pcie-ep
modprobe hobot-pcie-ep-fun
```

### RC Side Unloading

```shell
rmmod hobot_pcie_dev_manager
rmmod hobot_pcie_ep_dev
rmmod hobot_pcie_common
rmmod hobot_pcie_rc
rmmod hobot_pcie
```

### EP Side Unloading

```shell
rmmod hobot_pcie_ep_fun
rmmod hobot_pcie_ep
rmmod hobot_pcie_common
rmmod hobot_pcie
```

Note the following (these procedures apply to the RC and EP controller roles on the same board; when two boards are directly connected, the RC side and EP side each execute their respective parts):

1. Before unloading the drivers, ensure that all PCIe applications have been closed, and unload the RC driver first, then the EP driver.
2. Before system suspend, follow this procedure:
   - Stop the PCIe applications on both ends
   - Unload the RC driver
   - Unload the EP driver
3. After system resume, follow this procedure:
   - Load the EP driver
   - Load the RC driver
   - Start the PCIe applications
4. If an unstable link signal or a peer restart causes PCIe link down, restart RC and EP to ensure PCIe functionality and system stability.
5. Do not load the related drivers when the PCIe function is not in use: `hsi-mode` assigns the HSI port lanes to PCIe, and after loading, these lanes can no longer be used by Ethernet. For the allocation on each product, see [PCIe Link Configuration](./03_s100x_pcie_sw_setup.md#pcie-link-configuration).
6. Before system restart, follow this procedure:
   - Stop the PCIe applications on both ends
   - Unload the RC driver
   - Unload the EP driver
   - Restart the RC system
   - Restart the EP system

## User-Space Module Description

User-space modules are released with the image as precompiled dynamic libraries and are located at `/usr/hobot/lib/` on the board. The development package also provides header files and library files:

| side | component                     | output          | Header file  | On-board path |
|------|-------------------------------|-----------------|--------|----------|
| both | S13E01C15 PCIe user library   | libhbpcie.so    | `source/hobot-multimedia-dev/usr/hobot/include/hb_pcie.h` | `/usr/hobot/lib/libhbpcie.so.2` |
| both | S13E01C16 PCIe High Level API | libhbpciehl.so  | `source/hobot-multimedia-dev/usr/hobot/include/hb_pcie_hl.h` | `/usr/hobot/lib/libhbpciehl.so.1` |

:::info Note
This SDK workspace does not contain the source directories of these two libraries; it only provides header files and precompiled `.so` files (located in `source/hobot-multimedia/debian/usr/hobot/lib/`). For interface usage and data structures, refer to the header files; see [PCIe User-Space API](./04_s100x_pcie_libhbpciehal.md).
:::
