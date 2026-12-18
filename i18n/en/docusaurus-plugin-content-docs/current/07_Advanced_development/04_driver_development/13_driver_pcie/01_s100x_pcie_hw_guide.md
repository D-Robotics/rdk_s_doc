---
sidebar_position: 1
title: "PCIe Hardware Specifications and Reference Topologies"
description: "PCIe Gen4 controller specifications, RC/EP modes, and reference bus topologies"
---
# PCIe Hardware Specifications and Reference Topologies

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

PCI Express (PCIe) is a multi-channel I/O interconnect that provides low pin count, high reliability, and high-speed data transmission, and serves as a universal serial I/O interconnect for multiple market segments.

This document describes the hardware specifications and reference topologies of the PCIe controller, for reference in board-level design and interconnect solution selection.

- **Positioning**: Describes the hardware capabilities, RC/EP modes, and reference topologies of the PCIe controller.
- **Target audience**: Deep customization developers who need to plan a PCIe interconnect solution on RDK.
- **Prerequisites**: Understanding of RDK hardware interface distribution; see [S100 Hardware Introduction](../../../01_Quick_start/01_hardware_introduction/01_rdk_s100.md) and [S600 Hardware Introduction](../../../01_Quick_start/01_hardware_introduction/02_rdk_s600.md).
- **Relationships with other modules**: PCIe and GMAC share HSI ports, and the link mode determines the trade-off between them; see [PCIe Kernel Configuration](./03_s100x_pcie_sw_setup.md).

## PCIe Hardware Specifications

The following are controller-level hardware specifications. The actually available speed and lane count are constrained by the product link mode and device tree configuration. For differences between products, see [Link Configuration](./03_s100x_pcie_sw_setup.md#pcie-link-configuration).

- PCIe Gen 4.0 controllers: two, with a maximum single-lane rate of 16.0 Gbps
- Each controller can be configured as RC or EP mode; for how to select the role, see [PCIe Kernel Configuration](./03_s100x_pcie_sw_setup.md)
- Supports Gen1 to Gen4 speeds (2.5 / 5.0 / 8.0 / 16.0 GT/s); the actual speed is determined by link training
- EP mode supports SR-IOV: 1 PF + up to 2 VFs (maximum number of VFs supported by the driver)
- Supports MSI-X (64-entry MSI-X table)
- Supports SMMU (bound to `hsi_smmu` via `iommu-map` in the device tree)
- DMA: HDMA 8 read channels + 8 write channels (4 + 4 with `CONFIG_PCIE_ULTRA_EMULATE`)
- Address translation: 32 inbound iATUs + 48 outbound iATUs
- Supports PTM time synchronization
- Supports PCIe features such as AER, FLR, ASPM, and Resizable BAR (REBAR)

## Reference PCIe Bus Topologies

1. **Topology 1**: Two development boards directly connected, with one board acting as RC and the other as EP

2. **Topology 2**: Three development boards directly connected, with one board acting as RC connected to two EP boards simultaneously

3. **Topology 3**: One development board directly connected to a third-party standard PCIe EP device, such as an NVMe SSD device

4. **Topology 4**: One development board acts as a PCIe EP device connected to a third-party RC device; a typical scenario is the development board serving as a PCIe accelerator card

5. **Topology 5**: Multiple development boards and third-party standard PCIe EP devices connected through a PCIe Switch, with one development board acting as RC and all other devices as EP

<DocScope products="RDK S100">

<div style={{ width: '70%', margin: '0 auto' }}>

![Reference PCIe bus topology diagram](./images/topology_s100.png)

</div>

Applicability of each topology on this product:

| Topology | Basis | Availability |
|---|---|---|
| Topology 1: Dual boards RC↔EP | Controller supports both RC and EP roles | Can be set up; the link needs to be verified separately |
| Topology 2: One RC to two EPs | — | Not verified; confirm before designing |
| Topology 3: Direct connection to a third-party EP | Carrier board provides an M.2 Key M slot (J18) | NVMe SSD can be connected directly |
| Topology 4: Board as an EP card | Same as Topology 1 | Can be set up; the link needs to be verified separately |
| Topology 5: External Switch with multiple EPs | — | Not verified; confirm before designing |

</DocScope>

<DocScope products="RDK S600">

<div style={{ width: '70%', margin: '0 auto' }}>

![Reference PCIe bus topology diagram](./images/topology_s600.png)

</div>

Applicability of each topology on this product:

| Topology | Basis | Availability |
|---|---|---|
| Topology 1: Dual boards RC↔EP | Controller supports both RC and EP roles | Can be set up; the link needs to be verified separately |
| Topology 2: One RC to two EPs | — | Not verified; confirm before designing |
| Topology 3: Direct connection to a third-party EP | Carrier board provides an M.2 Key M slot (J6) | NVMe SSD can be connected directly |
| Topology 4: Board as an EP card | Same as Topology 1 | Can be set up; the link needs to be verified separately |
| Topology 5: External Switch with multiple EPs | — | Not verified; confirm before designing |

</DocScope>

:::warning Note
The topologies in this section are reference scenarios for interconnect solutions and do not indicate that end-to-end verification has been completed on the product. Confirm by yourself before using them for board-level design.
:::
