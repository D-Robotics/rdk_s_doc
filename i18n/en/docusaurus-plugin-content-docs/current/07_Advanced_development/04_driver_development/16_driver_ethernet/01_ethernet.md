---
sidebar_position: 1
title: "Ethernet"
description: "RDK S100/S600 Ethernet controller: device tree configuration, common commands, PPS/PHC/gPTP time synchronization, and TSN features"
---
# Ethernet

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Preface
<DocScope products="RDK S100">
The S100 chip provides multiple standard Gigabit Ethernet controllers, supporting traditional Ethernet packet transmission and reception, PTP/TSN time-sensitive networking, and EtherCAT master features.
</DocScope>
<DocScope products="RDK S600">
The S600 chip provides multiple standard Gigabit/10-Gigabit Ethernet controllers, supporting traditional Ethernet packet transmission and reception, PTP/TSN time-sensitive networking, and EtherCAT master features.
</DocScope>
The controllers integrate hardware multi-queue, MTL layer 2 transport layer, DMA engine, etc., to implement packet transmission and reception in the above scenarios.
This document mainly includes the NIC usage guide, board bring-up, key feature descriptions, and so on.

- **Scope**: Describes the hardware connections, device tree configuration, common commands, time synchronization (PPS/PHC/gPTP), and TSN features of the Ethernet controllers (GMAC/XGMAC), as well as debugging and troubleshooting methods.
- **Intended audience**: Mode 3 deeply customized developers (commercial customers/deep teams) — BSP/driver engineers who need to debug NIC drivers, TSN/PTP/EtherCAT, or board bring-up.
- **Prerequisites**: RDK OS has been flashed and you can log in to the board (SSH or debug serial); you understand the basics of the Linux network subsystem and time synchronization.
- **Relationship with other modules**: This driver is the underlying implementation of network configuration, EtherCAT (Linux side), and time synchronization (PTP/gPTP). For network configuration, see [Network Configuration](../../../02_System_configuration/01_network_config.md); for EtherCAT, see [EtherCAT (Linux side)](./02_ethercat.md).

## Terminology
| Abbreviation | Full English Name | Description |
| ------ | --------------------------------- | -------------------- |
| PTP    | Precision Time Protocol           | Precision Time Protocol |
| PHC    | PTP Hardware Clock                | PTP Hardware Clock |
| TSN    | Time-Sensitive Networking         | Time-Sensitive Networking |
| CBS    | Credit-Based Shaper               | Credit-Based Shaper |
| EST    | Enhancements to Scheduled Traffic | Enhancements to Scheduled Traffic |
| FPE    | Frame Preemption                  | Frame Preemption |
| tc     | traffic control                   | Traffic Control |

## NIC Feature Introduction
<DocScope products="RDK S100">

| Feature    | Description               | S100                             |
| ------  | -----------------  | -------------------------------- |
| Configuration    | Number of network ports | Dual network ports |
| Interface    | mac--phy interface | Supports SGMII |
| PPS     | Pulse per second, pps out/in | &#x2705;                         |
| TSO     | TCP Segmentation Offload | &#x2705;                         |
| Multi-queue  | NIC multi-queue feature | &#x2705;                         |
| AVB/TSN | Time-Sensitive Networking | &#x2705;                         |
| C22/C45 | MDIO PHY data protocol | &#x2705;                         |

</DocScope>
<DocScope products="RDK S600">

| Feature    | Description               | S600                                          |
| ------  | -----------------  |  --------------------                          |
| Configuration    | Number of network ports | 3x gmac + 3x xgmac<br/>The first 2 gmacs share phy with pcie |
| Interface    | mac--phy interface |  Supports SGMII/USXGMII                             |
| PPS     | Pulse per second, pps out/in |  &#x2705;                                      |
| TSO     | TCP Segmentation Offload |  &#x2705;                                      |
| Multi-queue  | NIC multi-queue feature |  &#x2705;                                      |
| AVB/TSN | Time-Sensitive Networking |  &#x2705;                                      |
| C22/C45 | MDIO PHY data protocol |  &#x2705;                                      |
</DocScope>


## Software Introduction<a id="chap_code_position"></a>
### Driver Code

S100 and S600 share the same source tree, and each selects which drivers participate in compilation through its own build configuration. The following paths are all relative to the SDK source root `source/`.

- U-Boot Ethernet driver: `bootloader/uboot/drivers/net/`

```text
hobot_super_gmac.c        # GMAC driver
hobot_super_xgmac.c       # XGMAC driver
hobot_super_xpcs.c        # XPCS driver (S100)
hobot_super_xpcs.h
hobot_s600_xpcs.c         # XPCS driver (S600)
```

| Build Configuration | Corresponding Driver | Applicable Product |
|----------|----------|----------|
| `CONFIG_HOBOT_SUPER_GMAC` | `hobot_super_gmac.c` | S100 / S600 |
| `CONFIG_HOBOT_SUPER_XGMAC` | `hobot_super_xgmac.c` | S600 |
| `CONFIG_HOBOT_SUPER_XPCS` | `hobot_super_xpcs.c` | S100 |
| `CONFIG_HOBOT_S600_XPCS` | `hobot_s600_xpcs.c` | S600 |

For build configurations, see `bootloader/uboot/configs/hobot_s600_defconfig` and `hobot_s100_defconfig`.

- Linux Ethernet driver: `hobot-drivers/ethernet/hobot/`

```text
hobot_eth_super_main.c    # Driver main body: probe, netdev ops, ethtool, TSN private ioctl
hobot_eth_super_mdio.c    # MDIO bus registration and C22/C45 PHY read/write
hobot_eth_super_ptp.c     # PTP/PHC timestamp and PPS (including flex PPS)
hobot_eth_super_tc.c      # TSN traffic shaping: CBS, EST (taprio)
hobot_eth_selftests.c     # ethtool -t self-test (MAC/PHY loopback)
hobot_veth_super_main.c   # Virtual Ethernet (vethernet)
core/hobot_gmac_core.c    # GMAC controller ops
core/hobot_xgmac_core.c   # XGMAC controller ops
core/hobot_xpcs.c         # XPCS/PCS and hsis (hsi-mode, xpcs-speed, txeq/vboost)
core/hobot_gmac_mmc.c     # GMAC MMC statistics
core/hobot_xgmac_mmc.c    # XGMAC MMC statistics
dma/hobot_gmac_dma.c      # GMAC DMA and descriptors
dma/hobot_xgmac_dma.c     # XGMAC DMA and descriptors
```

| Kernel Module | Configuration Item | Description |
|----------|--------|------|
| `hobot_eth_super.ko` | `CONFIG_HOBOT_ETH` | Ethernet driver main body |
| `hobot_xpcs_super.ko` | `CONFIG_HOBOT_ETH_XPCS` | XPCS driver |
| `hobot_veth_super.ko` | `CONFIG_HOBOT_VETH` | Virtual Ethernet |

For build configurations, see `hobot-drivers/configs/drobot_s600_defconfig` and `drobot_s100_defconfig`: S600 enables `CONFIG_HOBOT_ETH` and `CONFIG_HOBOT_ETH_XPCS` by default, and does not enable `CONFIG_HOBOT_VETH`.

On the board, use `lsmod` to view loaded modules. Module files are located in `/lib/modules/$(uname -r)/hobot-drivers/ethernet/hobot/`.

### U-Boot ETH Driver Development
#### Hardware Connection
<DocScope products="RDK S100">
- Refer to the S100 design schematic
</DocScope>
<DocScope products="RDK S600">
- Refer to the S600 design schematic
</DocScope>

#### Device Tree Configuration
<DocScope products="RDK S100">
```dts
    // Configure hsis mode and reference clock selection, such as combo phy multiplexing and the reference clock source.
    hsis0: hsis0 {
		status = "disabled";
		compatible = "hobot,super-hsis";
		hsi-mode = <4>;
		#address-cells = <2>;
		#size-cells = <2>;
		ranges;
		/*hsis reg, XPCS0, XPCS1, ETH PHY, PCIE PHY*/
		reg = <0x0 0x33000000 0x0 0x10000>,
			<0x0 0x33200000 0x0 0x80000>,
			<0x0 0x33280000 0x0 0x80000>,
			<0x0 0x330e0000 0x0 0x10000>,
			<0x0 0x330d0000 0x0 0x10000>;
	};
```

</DocScope>
<DocScope products="RDK S600">
```dts
    // Configure hsis mode and reference clock selection, such as combo phy multiplexing, the reference clock source, and phy eye diagram signal-related parameters.
    hsis0: hsis0 {
        status = "okay";
        compatible = "drobot,super-hsis";
        hsi-mode = <4>;
        refclk-mode = <0>;/* 0:internal; 1:external; */
        xpcs-speed = <0 0 0 5000 10000 10000>; /*gmac0, gmac1, gmac2, xgmac0, xgmac1, xgmac2*/
        hobot-txeq = <0 0 0 1 2 4>; /* gmac0/1/2 xgmac0/1/2 tx equalization control*/
        hobot-vboost = <5 5 5 5 5 5>; /*gmac0/1/2 xgmac0/1/2*/
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        /*hsis reg, XPCS0, XPCS1, ETH phy, PCIE phy, XPCS2, XPCS3,XPCS4, XPCS5*/
        reg = <0x0 0x33000000 0x0 0x10000>,
            <0x0 0x33200000 0x0 0x80000>,
            <0x0 0x33280000 0x0 0x80000>,
            <0x0 0x330e0000 0x0 0x10000>,
            <0x0 0x330d0000 0x0 0x10000>,
            <0x0 0x33300000 0x0 0x80000>,
            <0x0 0x33380000 0x0 0x80000>,
            <0x0 0x33400000 0x0 0x80000>,
            <0x0 0x33480000 0x0 0x80000>;
    };
```
- xpcs-speed:       Sets xpcs according to different speeds.
- hobot-txeq:       Sets eye diagram parameters for different levels, range [0, 10]; the default is level 4, and SGMII does not need adjustment.
- hobot-vboost:     Eye diagram amplitude coefficient; 0 disables it.

</DocScope>

#### mdio phy Configuration
- For PHY connections, refer to the schematic and hardware documentation
- In software, mainly pay attention to the reset pin and the phy addr address

<DocScope products="RDK S100">

```dts
    // drobot-s100-soc.dtsi, default chip eth configuration; can be overridden by the specific board dts
    eth0: eth0 {
            status = "disabled";
            compatible = "hobot,hobot_gmac";
            /*MAC, XPCS, ETH PHY, PCIE PHY, hsis reg*/
            reg = <0x0 0x330f0000 0x0 0x10000>,
                    <0x0 0x33200000 0x0 0x80000>;
            phy-handle = <&phy1>;
            phy-mode = "sgmii";
            managed = "in-band-status";
            pinctrl-names = "default";
            pinctrl-0 = <&peri_emac>;
            #address-cells = <1>;
            #size-cells = <0>;
    };

    // drobot-s100-rdk.dts, configure properties according to the actual board, mainly the phy node, reset pin, phy addr, etc.
    // Also mdio pinmux, function configuration, etc.
    &eth0 {
        status = "okay";
        hobot,managed = "sgmii-autoneg";
        phy-handle = <&phy0>;
        phy-reset-gpios = <&hsi_port0 10 0>;
        #address-cells = <1>;
        #size-cells = <0>;
        phy0: phy@0 {
                compatible = "ethernet-phy-ieee802.3-c22";
                reg = <0xe>;
        };
    };
```
</DocScope>

<DocScope products="RDK S600">
```dts
    // hobot-s600-soc.dtsi, default chip eth configuration. Can be overridden by the specific board dts
    eth2: gmac2 {
        status = "disabled";
        compatible = "hobot,hobot_gmac";
        /*MAC, XPCS*/
        reg = <0x0 0x33110000 0x0 0x10000>,
                <0x0 0x33380000 0x0 0x80000>;
        phy-mode = "sgmii";
        #address-cells = <1>;
        #size-cells = <0>;
        fixed-link {
                speed = <1000>;
                full-duplex;
        };
    };
    // drobot-s600-rdk.dts, configure properties according to the actual board, mainly the phy node, reset pin, phy addr, etc.
    // Also mdio pinmux, function configuration, etc.
    &eth2 {
        status = "okay";
        hobot,managed = "sgmii-autoneg";

        phy-handle = <&phy2>;
        pinctrl-names = "default";
        pinctrl-0 = <&hsi_emac_mdc_hsi2_emac_mdc_hsi2 &hsi_emac_mdio_hsi2_emac_mdio_hsi2>;
        phy2: phy@2 {
                #address-cells = <1>;
                #size-cells = <0>;
                reset-gpios = <&gpio_exp_24 8 GPIO_ACTIVE_LOW>;
                reset-delay-us = <10000>;
                reset-post-delay-us = <150000>;
                compatible = "ethernet-phy-ieee802.3-c22";
                reg = <0x2>;
        };
    };
```

</DocScope>

#### MAC2MAC

MAC2MAC refers to the scenario where two MACs are directly connected without a PHY in between: for example, an on-board SoC connected directly to another SoC, an FPGA, or a switch chip, or two boards' network ports connected back-to-back. In this case there is no MDIO to read and no auto-negotiation process, so software must fix the link parameters, that is, configure `fixed-link` (fixed speed and duplex mode) in the device tree.

- For example:

<DocScope products="RDK S100">
```dts
    // For the default eth0 node configuration, refer to drobot-s100-soc.dts
    // Actual board-level configuration can be described in the corresponding dts, for example refer to drobot-s100-rdk.dts.
    // For MAC2MAC scenarios, mainly configure fixed-link mode, that is, fix the speed, duplex mode, etc.
    &eth0 {
        status = "okay";
        fixed-link {
            speed = <1000>;
            full-duplex;
        };
    };
```
</DocScope>
<DocScope products="RDK S600">
```dts
    // The S600 development board is similar; just rewrite it to fixed-link mode in the board-level dts.
    &eth3 {
        status = "okay";
        fixed-link {
            speed = <10000>;
            full-duplex;
        };
    };
```
</DocScope>

:::warning
In `fixed-link`, `speed` and `full-duplex` must match the actual working parameters of the peer MAC; otherwise packet loss or link failure will occur.
:::

#### U-Boot Commands

Common Ethernet debugging commands under U-Boot are as follows, used to read and write PHY registers, view packet statistics counters, and so on.

- `mii`: Read and write PHY registers (C22 protocol, accessed through the current MII device)

```bash
mii device                            # List available MII devices
mii device <devname>                  # Switch the current MII device
mii info   <addr>                     # Display PHY information (scan 0~31 when <addr> is not specified)
mii read   <addr> <reg>               # Read register <reg> of PHY <addr>
mii write  <addr> <reg> <data>        # Write register <reg> of PHY <addr>
mii modify <addr> <reg> <data> <mask> # Modify bits in register <reg> according to <mask>
mii dump   <addr> <reg>               # Parse and print <addr> <reg> (only supports reg 0~5)
```

`<addr>` and `<reg>` support range notation, for example `mii read 2-7 0`.

:::tip
`mii` accesses the PHY through the "current MII device". If it reports that no device is found, first use `mii device` to view and switch; you can also execute a network command (such as `ping`) once to trigger NIC initialization. The `mdio` command automatically probes the MDIO bus internally and does not require executing a network command first.
:::

- `mdio`: Read and write PHY registers (C45 protocol)

```bash
mdio list                             # List MDIO buses
mdio read  <phydev> [<devad>.]<reg>   # Read PHY register
mdio write <phydev> [<devad>.]<reg> <data>   # Write PHY register
mdio rx    <phydev> [<devad>.]<reg>   # Read PHY extended register
mdio wx    <phydev> [<devad>.]<reg> <data>   # Write PHY extended register
```

`<phydev>` can be `<总线名> <地址>`, `<地址>`, or `<网口名>` (such as `eth0`); `<devad>` and `<reg>` support range notation, for example `1-5.4-0x1f`.

- `md`: Read memory/register contents; can be used to view packet statistics counters

```bash
md[.b, .w, .l, .q] address [# of objects]
```

### Linux ETH Driver Development
- The driver code is in the hobot-drivers/ethernet directory; refer to the description in [Software Introduction](#software-introduction).
- Most of the controller driver part does not need to be modified; the main task is to configure the related device tree according to the development board hardware.

#### hsis Mode Configuration
<DocScope products="RDK S100">
:::warning
- Because the S100 Ethernet and pcie phy parts are multiplexed, special attention must be paid to the hsis module configuration.
- This includes the Lane usage configuration and reference clock configuration, etc. In particular, note that it is also configured once during U-Boot startup,
- so ensure that the U-Boot hsis configuration is consistent with the Kernel; otherwise the actual Lane configuration may be incorrect.
:::
</DocScope>
<DocScope products="RDK S600">
:::warning
- Because the S600 Ethernet and pcie phy parts are multiplexed, special attention must be paid to the hsis module configuration.
- This includes the Lane usage configuration and reference clock configuration, etc. In particular, note that it is also configured once during U-Boot startup,
- so ensure that the U-Boot hsis configuration is consistent with the Kernel; otherwise the actual Lane configuration may be incorrect.
:::
</DocScope>
<DocScope products="RDK S100">
```dts
    &hsis0 {
            hsi-mode = <0x4>;  /* 0x1: pcie x4, 0x4: pcie x2 + gmac0 + gmac1, 0x8: pcie0 x1 + pcie1 x1 + gmac0 + gmac1 >
            refclk-mode = <0>; /* 0:internal; 1:external; */
    };
```
</DocScope>

<DocScope products="RDK S600">
```dts
    &hsis0 {
            hsi-mode = <2>;  /* 0x1: pcie x4, 0x2: pcie x2x2, 0x4: pciex2 + ethx2 */
            refclk-mode = <0>; /* 0:internal; 1:external; */

            xpcs-speed = <0 0 0 1000 10000 10000>;  /*gmac0, gmac1, gmac2, xgmac0, xgmac1, xgmac2*/
            hobot-txeq = <0 0 0 1 2 4>; /* gmac0/1/2 xgmac0/1/2 tx equalization control*/
            hobot-vboost = <5 5 5 5 5 5>; /*gmac0/1/2 xgmac0/1/2*/
    };
```
</DocScope>

#### NIC and PHY Configuration
<DocScope products="RDK S100">
```dts
    // For the default chip NIC node, refer to drobot-s100-soc.dtsi
    // Board-level configuration depends on the actual hardware connection. For example, for the traditional sgmii phy mode, refer to the node in rdk-v0p5.dtsi.
    &ethernet0 {
            status = "okay";
            phy-handle = <&phy0>;
            hobot,managed = "sgmii-autoneg";
            pinctrl-names = "default";
            pinctrl-0 = <&peri_emac>;
            mdio {
                    #address-cells = <0x1>;
                    #size-cells = <0x0>;
                    phy0: phy@0 {
                            compatible = "ethernet-phy-ieee802.3-c22";
                            reg = <0x2>;
                    };
            };
    };
```

</DocScope>
<DocScope products="RDK S600">
```dts
    // For the default chip NIC node, refer to drobot-s600-soc.dtsi
    // Board-level configuration depends on the actual hardware connection. For example, for the traditional sgmii phy mode, refer to the node in rdk-s600-mcb.dtsi.
    /* gmac2 */
    &ethernet2 {
            status = "okay";
            phy-handle = <&phy2>;
            hobot,managed = "sgmii-autoneg";
            pinctrl-names = "default";
            phy-mode = "sgmii";
            pinctrl-0 = <&hsi_emac_mdc_hsi2_emac_mdc_hsi2 &hsi_emac_mdio_hsi2_emac_mdio_hsi2>;
            mdio {
                    #address-cells = <0x1>;
                    #size-cells = <0x0>;
                    reset-gpios = <&gpio_exp_24 8 GPIO_ACTIVE_LOW>;
                    reset-delay-us = <10000>;
                    reset-post-delay-us = <150000>;
                    phy2: phy@2 {
                            compatible = "ethernet-phy-ieee802.3-c22";
                            reg = <0x2>;
                    };
            };
    };
```
</DocScope>

#### Common MAC and PHY Configurations
- Refer to the device tree content above and the more complete information in the dts files
- Describes common phy configuration parameters
    - reset-delay-us: Indicates the reset time.
    - reset-post-delay-us: Indicates the delay after reset release (the time from phy reset release to completion of initialization).
    - ethernet-phy-ieee802.3-c22: mdio compatible name, indicating that phy mdio uses the C22 protocol.
    Common RTL Gigabit phys all support this protocol.
    - ethernet-phy-ieee802.3-c45: mdio compatible name, indicating that phy mdio uses the C45 protocol.
    Refer to the manual; 10-Gigabit PHYs and some high-end PHYs use the C45 protocol.
- Common MAC-related configurations
    - sgmii-autoneg: Configure SGMII auto-negotiation.
    - phy-mode: Connection mode with phy, such as sgmii, usxgmii, etc.
    - xpcs-speed: xpcs working speed, for example configured as 1000 to force xpcs 1G sgmii mode
    - hobot,xgmac_gmii: xgmac works in gmii mode
- For more advanced feature configurations, refer to subsequent chapters

#### MAC2MAC

Similar to U-Boot, the main point of the MAC2MAC scenario is to configure the corresponding NIC port in `fixed-link` mode. The prerequisite is that the NIC port is not connected to a PHY, that is, do not configure `phy-handle` or the `mdio` child node in the device tree.

- For example:

<DocScope products="RDK S100">
```dts
    // For the default eth0 node configuration, refer to drobot-s100-soc.dts
    // Actual board-level configuration can be described in the corresponding dts, for example refer to drobot-s100-rdk.dts.
    // For MAC2MAC scenarios, mainly configure fixed-link mode, that is, fix the speed, duplex mode, etc.
    &ethernet0 {
        status = "okay";
        fixed-link {
            speed = <1000>;
            full-duplex;
        };
    };
```
</DocScope>
<DocScope products="RDK S600">
```dts
    // The S600 development board is similar; just rewrite it to fixed-link mode in the board-level dts.
    &ethernet2 {
        status = "okay";
        fixed-link {
            speed = <10000>;
            full-duplex;
        };
    };
```
</DocScope>

Actual board-level example: the S600 matrix board's `&ethernet2` (1000M full duplex) and `&ethernet5` (10000M full duplex) use `fixed-link`; S100's `rdk-s100-v1-2.dts` likewise, for `&ethernet0`, configures `fixed-link`. If the peer can convey link speed and duplex via in-band status, you can also omit `fixed-link` and use `managed = "in-band-status"` instead (the S600 matrix board's `&ethernet3` and `&ethernet4` use this configuration).

- Description of common fixed-link node meanings
   - speed (integer, required): Indicates the link speed; can be set to 10, 100, 1000.
   - full-duplex (boolean, optional): Indicates the duplex mode; the default is half duplex.
   - pause (boolean, optional): Indicates whether to enable pause; pause is disabled by default.
   - asym-pause (boolean, optional): Indicates whether to enable asym-pause; asym-pause is disabled by default.
   - link-gpios (gpio-list, optional): Indicates that the link status can be read through gpio.

#### TSO

TSO (TCP Segmentation Offload) offloads TCP packet segmentation to the NIC hardware: the kernel issues a larger packet once, and the hardware divides it into multiple Ethernet frames according to MSS for transmission, thereby reducing CPU usage. After it is enabled, such packets are segmented by hardware, and the kernel's software segmentation path (GSO, Generic Segmentation Offload) no longer participates.

- Enable it through the device tree property `hobot,tso`. This property is a **boolean flag**; its presence means it is enabled. The NIC hardware must also support this capability (the driver checks the NIC `TSOEN` capability bit; when supported, the startup log prints `TSO supported`):

```dts
    ethernet3: xgmac0@0x33130000 {
        compatible = "hobot,hobot_xgmac";
        hobot,tso;                 // Enable TSO
    };
```

- To disable TSO, **delete this property**; writing `hobot,tso = <0>` does not disable it (the driver uses `of_property_read_bool` to determine whether the property exists).
- After enabling, the NIC port has `NETIF_F_TSO`, `NETIF_F_TSO6`, and `NETIF_F_GSO_UDP_L4` capabilities. At runtime, use `ethtool -K <interface> tso on/off` to temporarily enable or disable it, and `ethtool -k <interface>` to view the current status.

Taking S600's eth0 as an example:

```console
root@hobot:~# ethtool -k eth0 | grep -E "tcp-segmentation|generic-segmentation"
tcp-segmentation-offload: on
        tx-tcp-segmentation: on
generic-segmentation-offload: on
```

<DocScope products="RDK S600">

#### Configure XGMAC to 1G Mode
- Mainly configure through the device tree hsis and the corresponding NIC node, for example
```dts
    hsis0: hsis0 {
        status = "okay";
        compatible = "drobot,super-hsis";
        xpcs-speed = <0 0 0 1000 10000 10000>; /*gmac0, gmac1, gmac2, xgmac0, xgmac1, xgmac2*/
    };
    ethernet3: xgmac0@0x33130000 {
        compatible = "hobot,hobot_xgmac";
        hobot,xgmac_gmii;
    };
```
- xpcs-speed:           Configuring 1000 makes xpcs work in 1G sgmii mode
- hobot,xgmac_gmii:     Force xgmac to work in gmii mode

</DocScope>

#### Interrupt Coalescing

Interrupt coalescing lets the NIC accumulate multiple packets (or wait for a period of time) before generating an interrupt, and merge the cleanup of multiple transmit completion events, to reduce the number of interrupts and CPU usage; the cost is additional latency. For latency-sensitive services (such as TSN), coalescing can be disabled in exchange for lower forwarding latency.

- The NIC enables interrupt coalescing by default, with default parameters `tx-frames = 15` and `rx-usecs = 50`.
- Disable it through the device tree property `hobot,disable_coal` (boolean flag; present means disabled):

```dts
    ethernet3: xgmac0@0x33130000 {
        compatible = "hobot,hobot_xgmac";
        hobot,disable_coal;        // Disable interrupt coalescing
    };
```

- You can also adjust coalescing parameters at runtime. Note that they must be set while the NIC is DOWN; otherwise `Device or resource busy` is returned:

```bash
ip link set eth0 down
ethtool -C eth0 tx-frames 15 rx-usecs 50   # tx-frames ≤ 256; rx-usecs range 30~160
ethtool -c eth0                            # View current coalescing parameters
ip link set eth0 up
```

:::tip
`hobot,disable_coal` is an optional tuning item. It is currently not used in the RDK S100/S600 board-level device trees (that is, coalescing remains enabled by default).
:::

#### RSS

RSS (Receive Side Scaling) is receive load balancing implemented in NIC hardware: the hardware computes a hash based on the packet five-tuple (source/destination IP, source/destination port, protocol) and distributes packets to different receive queues. Each queue is processed by an independent interrupt and NAPI thread, thereby spreading receive load across multiple CPU cores.

- Enable conditions: the number of receive queues is greater than 1, the device tree configures `hobot,rss_en`, and the controller implements RSS capability.
- Enable method:

```dts
    ethernet4: xgmac1@0x33140000 {
        compatible = "hobot,hobot_xgmac";
        hobot,multi_irq;           // Multiple interrupts: register an independent ISR for each queue
        hobot,rss_en;              // Enable RSS
    };
```

- Verification:
    - `/proc/interrupts` shows interrupts for each queue, named like `ethN`, `ethN_tx_chnX`, `ethN_rx_chnX`;
    - `/sys/class/net/<interface>/queues/` shows the actual queue count.


#### HSIS, XPCS

HSIS (High-Speed Interface Subsystem) is the SoC's high-speed interface subsystem, responsible for allocating SerDes/PHY lanes between PCIe and Ethernet and selecting the reference clock; XPCS is the PCS (Physical Coding Sublayer) IP between the MAC and SerDes, determining the actual operating rate of each controller. **Because Ethernet and PCIe share PHYs, modifying this node affects both at the same time.**

<DocScope products="RDK S600">

- `hsi-mode`: Channel allocation mode; the meanings of the values are as follows; RDK S600 board-level uses `2`.

| Value | Meaning |
|------|------|
| `0x1` | PCIe x4 |
| `0x2` | PCIe x2 + PCIe x2 |
| `0x4` | PCIe x2 + Ethernet x2 |
| `0x8` | PCIe x1 + PCIe x1 + Ethernet x2 |

- `refclk-mode`: Reference clock source; `0` is internal clock, `1` is external clock.
- `xpcs-speed`: The 6 elements correspond in order to the XPCS speeds of gmac0, gmac1, gmac2, xgmac0, xgmac1, xgmac2; fill `0` for unused controllers.
- `hobot-txeq`: Transmit equalization level, value `0~10`; SGMII does not need adjustment.
- `hobot-vboost`: Eye diagram amplitude coefficient, value `0~7`; `0` means disabled, and values above `7` are ignored.

Configuration example:

```dts
    hsis0: hsis0 {
        status = "okay";
        compatible = "drobot,super-hsis";
        hsi-mode = <2>;
        refclk-mode = <0>;/* 0:internal; 1:external; */
        xpcs-speed = <0 0 0 1000 10000 10000>; /*gmac0, gmac1, gmac2, xgmac0, xgmac1, xgmac2*/
        hobot-txeq = <0 0 0 1 2 4>; /* gmac0/1/2 xgmac0/1/2 tx equalization control*/
        hobot-vboost = <5 5 5 5 5 5>; /*gmac0/1/2 xgmac0/1/2*/
    };
```

:::warning
- The hsis/xpcs configuration during boot is actually performed by the **U-Boot** hsis node; the hsis configuration in Linux is only used to restore hsi-mode and xpcs mode during suspend/resume.
- Therefore, when modifying the hsis configuration, you must also modify the U-Boot hsis node; otherwise the actual channel configuration will not match expectations.
- The order of `reg` is XPCS4, XPCS5, XPCS3, XPCS0, XPCS1, XPCS2 (the driver maps them internally to gmac/xgmac); copy the board dtsi as-is and do not change the order arbitrarily.
:::

</DocScope>

#### Queues

Modern NICs are all multi-queue NICs: the hardware provides multiple transmit (TX)/receive (RX) queues, each with an independent descriptor ring and interrupt. The MTL layer then distributes traffic of different priorities to different queues according to scheduling algorithms and queue modes, thereby satisfying both QoS (TSN shaping/scheduling) and multi-core load-sharing requirements. The number of queues, scheduling algorithms, and the mode of each queue are all configured through the device tree.

- `hobot,mtl-rx-config` and `hobot,mtl-tx-config` are **required** child nodes; missing them causes driver probe to fail.
- The number of queues is determined by `hobot,rx-queues-to-use` and `hobot,tx-queues-to-use` (default `1`); child nodes `queue0`, `queue1`... correspond in order to queues 0, 1... .
- Configuration example:

```dts
    ethernet4: xgmac1@0x33140000 {
        compatible = "hobot,hobot_xgmac";
        hobot,mtl-rx-config {
            hobot,rx-queues-to-use = <8>;
            hobot,rx-sched-sp;
            queue0 {
                hobot,dcb-algorithm;
                hobot,priority = <0x1>;
            };
            queue1 {
                hobot,avb-algorithm;
                hobot,route-ptp;
            };
            ...
        };
        hobot,mtl-tx-config {
            hobot,tx-queues-to-use = <8>;
            hobot,tx-sched-wrr;
            queue0 {
                hobot,dcb-algorithm;
            };
            queue1 {
                hobot,avb-algorithm;
                hobot,priority = <0x2>;
            };
            ...
        };
    };
```

- hobot,mtl-tx-config configuration:

| Attribute | Description |
| ---- | ---- |
| hobot,tx-queues-to-use | Number of transmit queues used, default 1 |
| hobot,tx-sched-wrr | Transmit scheduling is WRR (weighted round robin), optional when there are no TSN or service priority requirements |
| hobot,tx-sched-sp | Transmit scheduling is strict priority (default) |
| hobot,weigh | Queue weight, used in WRR scheduling, default 1 |
| hobot,dcb-algorithm | The queue uses DCB mode (must be configured as DCB mode for queue 0 and rr scheduling) |
| hobot,avb-algorithm | The queue uses AVB mode, usable for TSN shaping; combine with `hobot,idle_slope`, `hobot,send_slope`, `hobot,high_credit`, `hobot,low_credit` to configure CBS parameters |
| hobot,priority | Mark this queue as a high-priority queue |

- hobot,mtl-rx-config configuration:

| Attribute | Description |
| ---- | ---- |
| hobot,rx-queues-to-use | Number of receive queues used, default 1 |
| hobot,rx-sched-sp | Receive strict priority scheduling (default) |
| hobot,rx-sched-wsp | Receive weighted strict priority scheduling |
| hobot,dcb-algorithm | Select the receive queue according to VLAN priority, so different NAPI threads handle tasks of different priorities |
| hobot,avb-algorithm | The receive queue uses AVB mode, usable for receiving gPTP packets |
| hobot,map-to-dma-channel | Specify the DMA channel corresponding to the queue; defaults to the same as the queue number |
| hobot,priority | Mark this queue as a high-priority queue |
| hobot,route-ptp / hobot,route-avcp / hobot,route-dcbcp | Route PTP, AV control, and DCB control packets to this queue |

:::tip
- Configure the queue scheduling mechanism and queue mode according to service requirements.
- When configured for multi-queue, queues evenly share the hardware buf; when multi-queue is not required, you can keep only one queue to exclusively use all hardware buf.
:::


## Network Configuration

RDK OS manages networking through NetworkManager by default. The netplan configuration is located in `/etc/netplan/` (`renderer: NetworkManager`; refer to the actual file on the board). It is recommended to configure the NIC using Ubuntu desktop network settings or `nmcli`/`nmtui`; the configuration can be persisted. The `ip` and `ifconfig` commands below are temporary configurations and become invalid after a reboot or network service reload.

Taking the RDK S600 board as an example, the default NICs are eth0~eth3; on the RDK S100 board they are eth0~eth1. The actual NIC names can be viewed with `ip -br link`.

### U-Boot

U-Boot environment variables are viewed with `printenv` and saved with `saveenv`; if `saveenv` is not executed, they take effect only for the current session.

- Configure IP and server address:

```bash
setenv ipaddr 192.168.1.10          # Local IP
setenv netmask 255.255.255.0        # Subnet mask
setenv gatewayip 192.168.1.1        # Gateway
setenv serverip 192.168.1.100       # tftp/nfs server address
saveenv
```

- Configure MAC address:

```bash
setenv ethaddr 00:11:22:33:44:55    # MAC of eth0
setenv eth1addr 00:11:22:33:44:56   # MAC of eth1
env delete -f ethaddr               # Delete MAC address (-f means force delete)
saveenv
```

For multiple NICs, environment variables are named `eth<序号>addr`, that is, `ethaddr`, `eth1addr`, `eth2addr`, ... .

- Switch the currently used NIC:

```bash
printenv ethact            # View current NIC
setenv ethact eth1         # Switch current NIC
setenv ethrotate no        # Fix to ethact, no longer automatically poll other NICs
saveenv
```

**Note**: U-Boot polls among multiple NICs by default. Switching takes effect only when the board has multiple available NICs.

:::note
U-Boot Ethernet does not provide a VLAN configuration option. The `vlan` variable is only written automatically by U-Boot when CDP is enabled; manually running `setenv vlan` has no effect.
:::

### Linux/Ubuntu

:::warning
- It is recommended to configure the NIC using Ubuntu desktop network settings or `nmcli`/`nmtui`; the configuration can be persisted.
- The `ip` and `ifconfig` commands below are temporary configurations and become invalid after a reboot or network service reload.
:::

- View NICs and addresses:

```bash
ip -br link                 # View NIC list and link status
ip -br addr                 # View NIC IP addresses
```

- Enable/disable NICs:

```bash
ip link set eth0 up
ip link set eth0 down
```

- Configure IP (temporary):

```bash
ip addr add 192.168.1.10/24 dev eth0
# Or
ifconfig eth0 192.168.1.10 netmask 255.255.255.0
```

- Configure routes and DNS (temporary):

```bash
ip route replace default via 192.168.1.1 dev eth0
# /etc/resolv.conf is generated by NetworkManager and will be overwritten after the network service reloads
echo "nameserver 8.8.8.8" >> /etc/resolv.conf
```

- Configure VLAN:

```bash
# First create a VLAN subinterface
ip link add link eth0 name eth0.10 type vlan id 10

# Configure VLAN priority mapping (egress-qos-map, outbound PCP is 5)
ip link set dev eth0.10 type vlan egress-qos-map 0:5 1:5 2:5 3:5 4:5 5:5 6:5 7:5

# Enable the subinterface and configure IP
ip link set eth0.10 up
ip addr add 192.168.1.10/24 dev eth0.10
```

- Delete configuration:

```bash
ip addr del 192.168.1.10/24 dev eth0.10
ip link del eth0.10
```

- Persistent configuration (NetworkManager):

```bash
nmcli connection show                                   # View connection names, such as eth0_cfg
nmcli device status                                     # View NIC and connection status
nmcli connection modify <connection-name> ipv4.method manual \
    ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8
nmcli connection up <connection-name>
```

You can also use the `nmtui` graphical interface, or modify configuration files under `/etc/netplan/` and then run `netplan apply`.


## Common NIC Commands

RDK OS has pre-installed the tools covered in this section: `ethtool`, `phytool`, and `tperf` are in `/usr/hobot/bin`, and `iperf3`, `tcpdump`, `tc`, and `vconfig` are in `/usr/bin` or `/usr/sbin`.

### ethtool

`ethtool` is used to view NIC status and statistics, adjust offload and interrupt coalescing, and so on.

- View commands:

```bash
ethtool -i eth0            # Driver name and version
ethtool -S eth0            # Statistics counters (mmc/tx/rx/mtl/ptp/mac/irq groups, etc.)
ethtool -T eth0            # Hardware timestamp capabilities and PHC index
ethtool -k eth0            # Offload switch status (TSO/GSO/checksum, etc.)
ethtool -a eth0            # pause frame negotiation status
ethtool -c eth0            # Interrupt coalescing parameters
ip -d link show eth0       # NIC and queue information (controller, queue count)
```

- Set commands:

```bash
ethtool -K eth0 tso on|off          # TSO switch
ethtool -K eth0 rx-checksum on|off  # Checksum switch
ethtool -s eth0 speed 100 duplex full autoneg on   # Speed/duplex (when autoneg is on, auto-negotiation result prevails)
ethtool -C eth0 tx-frames 15 rx-usecs 50           # Interrupt coalescing parameters (NIC must be DOWN)
ethtool -t eth0 offline             # Loopback self-test (MAC/PHY loopback)
ip link set eth0 mtu 9000           # MTU, maximum 9000
```

- Private commands (provided by the D-Robotics customized `ethtool`):

```bash
ethtool hobot_gmac --set-fp eth0 fp on      # Enable frame preemption
ethtool hobot_gmac --show-fp eth0           # View frame preemption status
ethtool hobot_gmac --set-flex-pps eth0 index 0 fpps on interval 1000000000   # Configure flex PPS
```

:::tip
- For ring-related debugging, use `/sys/class/net/<interface>/descriptors/` and `ethtool -S`.
:::

### VLAN Configuration

VLAN is configured using the `ip` command. The original `vconfig` is deprecated (executing it prompts `vconfig is deprecated ...`) and is retained only for compatibility:

```bash
ip link add link eth0 name eth0.10 type vlan id 10   # Create VLAN subinterface
ip link set eth0.10 up
ip addr add 192.168.1.10/24 dev eth0.10
```

### iperf3

`iperf3` is used for bandwidth and packet loss testing; one end acts as the server and the other as the client.

```bash
# Server
iperf3 -s

# Client TCP (default)
iperf3 -c 192.168.1.100 -t 60

# Client UDP (-b specifies bandwidth, -l specifies packet length)
iperf3 -c 192.168.1.100 -u -b 1G -l 8K -t 60

# Reverse test (server sends, client receives)
iperf3 -c 192.168.1.100 -R -t 60
```

It is recommended to test with a direct connection or an independent link to avoid other services competing for bandwidth and affecting the results.

### tcpdump

`tcpdump` is used for packet capture analysis.

```bash
tcpdump -i eth1 -e             # Capture and output to terminal (-e shows MAC-layer information)
tcpdump -i eth1 -nn -c 100     # Capture 100 packets without resolving domain/service names
tcpdump -i eth1 -w eth1.pcap   # Save as a pcap file for analysis with Wireshark
tcpdump -i eth1 -nn vlan       # Capture only packets with VLAN tags
```

### phytool

`phytool` is used to read and write C22/C45 PHY registers. The address format is as follows:

- C22: `IFACE/PHYADDR/REG`
- C45: `IFACE/PORT:DEV/REG`

```bash
phytool read  eth0/0x2/2          # Read register 2 of PHY address 0x2
phytool write eth0/0x2/0 0x1140   # Write register (confirm the meaning before executing)
phytool print eth0/0x2            # Print PHY information and parse standard registers
```

The PHY address is based on the `phy@N` `reg` in the device tree; for example, eth0 on both RDK S600/S100 is `0x2`:

```console
root@hobot:~# phytool read eth0/0x2/2
0x001c

root@hobot:~# phytool print eth0/0x2
ieee-phy: id:0x001cc916
```

## NIC Time Synchronization
- Includes PTP, PPS, PHC, and other technologies.

### PPS
- Pulse Per Second. A pulse-per-second time synchronization mechanism at the NIC hardware level. It is usually used together with PTP (IEEE 1588)/gPTP to achieve time synchronization between automotive and robotic systems.
- Divided into pps in and pps out: it can act as a slave device receiving external high-precision pulse-per-second signals, or as a master device outputting pulse-per-second signals.

#### pps in
- pps in is used as the trigger source for snapshotting the Ethernet PHC time.

#### pps out
- eth pps supports only a single pps out.
- You can configure and test it with the following command
```bash
    ethtool hobot_gmac --set-flex-pps eth0 index 0 fpps on interval 1000000000
```

### PHC snapshot
- That is, Ethernet PTP Hardware Clock, the NIC's time synchronization hardware timestamp.
- Obtain the phc snapshot time for calculating time differences.
- Example usage
```c
    // Open PHC device
    phcfd = open("/dev/ptp0", O_RDWR);

    // Set the PHC snapshot source via ioctl
    struct ptp_extts_request extts_request;
    extts_request.index = phc_snapshot_source;
    extts_request.flags = PTP_ENABLE_FEATURE;
    ioctl(phcfd, PTP_EXTTS_REQUEST, &extts_request);

    // Obtain PHC time via the read interface
    struct ptp_extts_event event;
    read(phcfd, &event, sizeof(event));
    phctime->tv_sec = event.t.sec;
    phctime->tv_nsec = event.t.nsec;

    // Set PHC time; after this completes, offset is added to the PHC time
    clockadj_step(FD_TO_CLOCKID(phcfd), offset);

    // Close PHC device
    close(phcfd);
```

### Time Synchronization gptp

#### Application Layer Interface
- POSIX network and PTP hardware clock API comparison table

| Function Category | Core POSIX API Code |
| :------- | :----------------- |
| L2 packet send/receive | `socket(PF_PACKET, SOCK_RAW, htons(ETH_P_ALL));`<br/>`bind(fd, (struct sockaddr *) &addr, sizeof(addr));`<br/>`setsockopt(fd, SOL_SOCKET, SO_BINDTODEVICE, name, strlen(name)); /* 绑定到指定网卡 */`<br/>`setsockopt(fd, SOL_SOCKET, SO_ATTACH_FILTER, &prg, sizeof(prg)); /* 挂载报文过滤器 */`<br/>`ioctl(sock, SIOCGIFHWADDR, &ifr); /* 获取网卡 MAC 地址 */` |
| Packet hardware timestamp | `ioctl(fd, SIOCSHWTSTAMP, &ifreq); /* 开启硬件时间戳 */`<br/>`setsockopt(fd, SOL_SOCKET, SO_TIMESTAMPING, &flags, sizeof(flags)); /* 启用时间戳传递 */`<br/>`recvmsg(fd, &msg, MSG_ERRQUEUE); /* 获取发送报文硬件时间戳 */`<br/>`recvmsg(fd, &msg, 0); /* 获取接收报文硬件时间戳 */` |
| Get NIC PHC index | `socket(AF_INET, SOCK_DGRAM, 0);`<br/>`ioctl(fd, SIOCETHTOOL, &ifr);` |
| PHC time read/write | `open("/dev/ptp0", O_RDWR);`<br/>`FD_TO_CLOCKID(fd);`<br/>`clock_gettime(clkid, &ts);`<br/>`clock_settime(clkid, &ts);` |
| PHC frequency adjustment | `clock_adjtime(clkid, &tx); /* 调整频率、时间偏移 */` |

#### Time Synchronization Steps
- Master
```bash
    ptp4l -P -H -2 -i eth0 -p /dev/ptp0 -m
```

- Slave
```bash
    ptp4l -P -H -2 -i eth0 -p /dev/ptp0 -m -s -l 7
```

- Others
    - For more detailed configurations, refer to automotive-master.cfg and automotive-slave.cfg in the linuxptp third-party tool source code, for example to reduce the ptp synchronization completion time.

### TSN
#### TSN Introduction
- Time-Sensitive Networking.
- TSN consists of a series of technical standards, mainly divided into three parts: clock synchronization, data scheduling (that is, shapers), and system configuration.

#### TSN-VLAN
- In IEEE 802.1Q, TSN refers only to the standard of the data link layer (layer 2) of the ISO/OSI reference model.
- For VLAN in the 802.1Q standard, this standard inserts 4 bytes into a standard Ethernet frame to define its characteristics. The TSN tag bit definitions are shown in the figure below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/ethernet/media/image15.png" alt="TSN-VLAN diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- For TSN networks, services of different priorities or classes of service (CoS) correspond to the PCP code in the figure above. The priority code point (PCP) consists of 3 bits; the 3-bit PCP code defines 8 priorities from 0 (lowest) to 7 (highest), with transmission types corresponding to background, best effort, excellent effort, critical applications, video with latency and jitter less than 100ms, audio with latency and jitter less than 10ms, internetwork control, and network control.

#### Multi-Queue
- VLAN priorities and multiple protocols require multiple queues to handle; multi-queue is the foundation for implementing TSN.
- The mapping between packets and queues is implemented by the ndo_select_queue method in the NIC driver.

#### Data Scheduling (Shaper)
#### Credit-Based Shaper (CBS) (IEEE 802.1-Qav)
- Each queue is assigned a certain credit value; according to the bandwidth corresponding to the credit value, CBS divides queues into Class A (Tight delay bound) and Class B (Loose delay bound).

#### Enhancements to Scheduled Traffic (EST) (IEEE 802.1Qbv-2015)
- EST is defined by IEEE 802.1Qbv and is also called TAS (Time Awareness Shaper). It is a mechanism that dynamically provides open/close control for egress queues based on a preconfigured periodic gate control list.
Qbv defines a time window as a time-triggered network (Time-trigged). In this mechanism the window is predetermined, and the gate control list is periodically scanned, opening transmission ports for different queues in a predefined order.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/ethernet/media/image16.jpg" alt="Data scheduling (shaper) diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- The IEEE 802.1Qbv specification block diagram illustrates how the gate control list manages gate close (C-close) and open (O-open) events according to the schedule provided for each event.
- GCL has the following two parts:
    - Time interval: defines the time in nanoseconds for which the gate control entry is valid before reading the next gate control entry from the list.
    - Gate control: defines the logical 1 open (O-open) or logical 0 close (C-close) state of the gate for each TC.

#### Frame Preemption (FPE) (IEEE 802.1Qbu-2016)
- To solve the waste of guard bandwidth in EST and the priority inversion problem, preemption was introduced. Therefore, TSN's 802.1Qbu and the IEEE 802.3 working group jointly developed IEEE 802.3br, the preemptable MAC mechanism, which consists of a preemptable MAC (pMAC-Preemptable MAC) and an express MAC (eMAC-express MAC). pMAC can be preempted by eMAC.
Through preemption, guard bandwidth can be reduced to the shortest low-priority frame fragment.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/ethernet/media/image17.png" alt="Data scheduling (shaper) diagram" style={{ width: '40%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::tip
- Because preemption changes the frame format, the peer switch must also support FPE when interconnecting.
:::

#### Configuration Verification
#### tc
- For various TSN features, the Linux-native tc command (Traffic Control) is usually used for configuration and verification
- The following methods are supported:
:::tip
   SHAPING (limiting), SCHEDULING, POLICING, DROPPING
:::

#### CBS
- Command format:
```bash
    tc qdisc ... dev dev parent classid [ handle major: ] cbs idleslope <idleslope> sendslope <sendslope> hicredit <hicredit> locredit <locredit> [ offload 0|1 ]
```
- Verification:
```bash
    ## Configure CBS qdisc, set the bandwidth of queue 1 to 40Mbps, and test the bandwidth
    root@hobot:~# tc qdisc add dev eth0 parent root handle 6666 mqprio num_tc 2 map 0 1 0 0 0 0 1 0 0 0 0 0 0 0 0 0 queues 1@0 1@1 hw 0

    root@hobot:~# tc qdisc replace dev eth0 parent 6666:2 cbs idleslope 40000 sendslope -960000 hicredit 60 locredit -1440 offload 1

    root@hobot:~# tperf eth0 10000 1
    sending 10000 packets: prio=0x1 (class B)
    10000 packets: 9.708405 MB in 2044712 us
    39.829567 Mbps
```

#### EST
- Command format:
```bash
    tc qdisc ... dev dev parent classid [ handle major: ] taprio num_tc tsc  map P0 P1 P2 ...  queues count1@offset1 count2@offset2 ...  base-time base-time clockid clockid
    sched-entry <command 1> <gate mask 1> <interval 1>
    sched-entry <command 2> <gate mask 2> <interval 2>
    sched-entry <command 3> <gate mask 3> <interval 3>
    sched-entry <command N> <gate mask N> <interval N>
    ...
    flags  number
```

- Verification:
```bash
    ## Queue 3 transmits cyclically once every 100ms, sending for 10ms each time
    root@hobot:~# ptp4l -P -H -2 -i eth0 -p /dev/ptp0 -m &

    root@hobot:~# tc qdisc replace dev eth0 parent root handle 100 taprio num_tc 4 map 0 1 2 3 queues 1@0 1@1 1@2 1@3 base-time 1000 sched-entry S 8 10000000 sched-entry S 0 10000000 sched-entry S 0 10000000 sched-entry S 0  10000000 sched-entry S 0  10000000 sched-entry S 0  10000000 sched-entry S 0  10000000 sched-entry S 0  10000000 sched-entry S 0  10000000 sched-entry S 0  10000000 flags 2

    root@hobot:~# tc qdisc show dev eth0
    qdisc taprio 100: root refcnt 9 tc 4 map 0 1 2 3 0 0 0 0 0 0 0 0 0 0 0 0
    queues offset 0 count 1 offset 1 count 1 offset 2 count 1 offset 3 count 1
    clockid invalid flags 0x2       base-time 1000 cycle-time 100000000 cycle-time-extension 0
        index 0 cmd S gatemask 0x8 interval 10000000
        index 1 cmd S gatemask 0 interval 10000000
        index 2 cmd S gatemask 0 interval 10000000
        index 3 cmd S gatemask 0 interval 10000000
        index 4 cmd S gatemask 0 interval 10000000
        index 5 cmd S gatemask 0 interval 10000000
        index 6 cmd S gatemask 0 interval 10000000
        index 7 cmd S gatemask 0 interval 10000000
        index 8 cmd S gatemask 0 interval 10000000
        index 9 cmd S gatemask 0 interval 10000000

    root@hobot:~# tperf eth0 10000 3
    sending 10000 packets: prio=0x3 (class A)
    10000 packets: 9.708405 MB in 896210 us
    90.871559 Mbps
```

- Wireshark capture is shown in the figure below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/ethernet/media/image27.png" alt="Queue 3 transmits cyclically every 100ms for 10ms each time" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Testing
#### Functional Testing
- ping test
    - Test steps: ping xx.xx.xx.xx

- ssh
    - Test steps: ssh root@xx.xx.xx.xx

#### Stability Testing
- reboot test
    - Perform loop reboot tests and check whether the network can be pinged.

- Power cycle test
    <DocScope products="RDK S100">
    - Use a relay to cycle power on and off, and check whether the S100 network starts normally.
    </DocScope>
    <DocScope products="RDK S600">
    - Use a relay to cycle power on and off, and check whether the S600 network starts normally.
    </DocScope>

- iperf3 24-hour test
    - tcp test
    ```bash
        Server:iperf3 -s
        Client:iperf3 -c x.x.x.x -t 86400
    ```
    - udp test
    ```bash
        Server:iperf3 -s
        Client:iperf3 -c x.x.x.x -t 86400 -u -b 1G -l 8K
    ```

- up/down loop test
```bash
    #!/bin/sh
    echo 14 4 1 7 > /proc/sys/kernel/printk
    i=0
    times=10000000000000
    ifconfig eth0 down
    dmesg -c
    while [ $i -le $times ];do
       echo "test times : $i"
       i=$(($i+1))
       echo "~~~~~new begin~~~~~"
       ifconfig eth0 up
       sleep 2
       note=$(dmesg -c | grep "Link is Up" | wc -l)
       echo $note
       if [ 1 -ne $note ]
       then
           echo "!!!error!!, while break!!!!"
           break
       fi
       ifconfig eth0 down
    done
```

#### Performance Test Analysis
#### Topology

<DocScope products="RDK S100">
- Direct connection to S100 is sufficient
</DocScope>
<DocScope products="RDK S600">
- Direct connection to S600 is sufficient
</DocScope>

#### NAPI Independent Threading
- Linux network tasks are handled by ksoftirqd/n, whose default task priority is relatively low. After making them independent, CPU utilization and TSN-related control can be improved.
The packet loss rate can reach 0 packet loss under no load; under heavy load, performance can be balanced by planning the overall priority of project tasks.
```console
    root@hobot:~# echo 1 > /sys/class/net/eth0/threaded
    root@hobot:~# ps -ef | grep napi
    1705 root 19 0 0 SW [napi/eth0-260]
    1706 root 19 0 0 SW [napi/eth0-259]
    1707 root 19 0 0 SW [napi/eth0-258]
    1708 root 19 0 0 SW [napi/eth0-257]
    1710 root 19 0 3584 S grep napi
    root@hobot:~# iperf3 -s
    -----------------------------------------------------------
    Server listening on 5201
    -----------------------------------------------------------
    Accepted connection from 192.168.1.249, port 58418
    [ 5] local 192.168.1.249 port 5201 connected to 192.168.1.249 port 55021
    [ ID] Interval Transfer Bitrate Jitter Lost/Total Datagrams
    [ 5] 0.00-1.00 sec 98.0 MBytes 822 Mbits/sec 0.022 ms 0/12544 (0%)
    [ 5] 1.00-2.00 sec 108 MBytes 907 Mbits/sec 0.015 ms 0/13841 (0%)
    [ 5] 2.00-3.00 sec 103 MBytes 865 Mbits/sec 0.019 ms 0/13200 (0%)
    [ 5] 3.00-4.00 sec 113 MBytes 947 Mbits/sec 0.019 ms 0/14452 (0%)
    [ 5] 4.00-5.00 sec 114 MBytes 956 Mbits/sec 0.023 ms 0/14586 (0%)
    [ 5] 5.00-6.00 sec 111 MBytes 931 Mbits/sec 0.028 ms 0/14211 (0%)
    [ 5] 6.00-7.00 sec 114 MBytes 953 Mbits/sec 0.020 ms 0/14539 (0%)
    [ 5] 7.00-8.00 sec 105 MBytes 879 Mbits/sec 0.018 ms 0/13410 (0%)
    [ 5] 8.00-9.00 sec 112 MBytes 939 Mbits/sec 0.016 ms 0/14331 (0%)
    [ 5] 9.00-10.00 sec 113 MBytes 946 Mbits/sec 0.024 ms 0/14429 (0%)
    [ 5] 10.00-10.00 sec 112 KBytes 947 Mbits/sec 0.033 ms 0/14 (0%)
    - - - - - - - - - - - - - - - - - - - - - - - - -
    [ ID] Interval Transfer Bitrate Jitter Lost/Total Datagrams
    [ 5] 0.00-10.00 sec 1.06 GBytes 915 Mbits/sec 0.033 ms 0/139557 (0%) receiver
```

### Debugging
#### Log
- System logs
    - dmesg and pstore log analysis
- Memory check
    - Check whether memory leaks prevent network packet memory from being allocated.

#### Ringbuf
- Tx ringbuf
    - View /sys/class/net/`<interface>`/descriptors/dump_tx_desc.
    - Example:
    ```bash
        cat /sys/class/net/eth0/descriptors/dump_tx_desc
        cat /sys/class/net/eth1/descriptors/dump_tx_desc
    ```

- Rx ringbuf
    - View /sys/class/net/`<interface>`/descriptors/dump_rx_desc.
    ```bash
        cat /sys/class/net/eth0/descriptors/dump_rx_desc
        cat /sys/class/net/eth1/descriptors/dump_rx_desc
    ```

#### Statistics Counters
- ethtool -S `<interface>` to view packet mmc statistics and other statistics.
- Use netstat to view protocol-stack-related information, such as protocol stack packet counters and tcp/udp status information.

#### Common Development Troubleshooting
#### EQOS_DMA_MODE_SWR stuck
- Description: emac soft reset failed.
    1. U-Boot log is as follows: EQOS_DMA_MODE_SWR stuck.
    2. Linux log: device or resource busy. The dmesg log is as follows:
    ```text
        [ 21.720702] hobot_gmac 330f0000.ethernet eth0: init_dma_engine: Failed to reset dma
        [ 21.720717] hobot_gmac 330f0000.ethernet eth0: hw_setup, DMA engine initilization failed
        [ 21.720723] hobot_gmac 330f0000.ethernet eth0: eth_netdev_open, Hw setup failed
    ```
- Troubleshooting.
    1. Check whether the SGMII reference clock is provided; if using the internal clock, check whether the clock is enabled.

#### phy link fails
- Troubleshooting.
    - Check whether phy registers can be read and written normally using mdio/mii/phytool commands.
    - Check the phy clock, phy reset, phy power supply, etc.
    - Check the transformer, etc.

#### Transmit Exceptions
- Troubleshooting.
    - Check whether the phy link is UP.
    - Check the working mode (rate, duplex, etc.).
    - Confirm whether the transmit interface is called.
    - Confirm the transmit statistics counters.
    - Check the peer for packet errors, etc.
    - Use loopback to locate the fault point.

#### Receive Exceptions
- Troubleshooting
    - Measure the phy tx clock.
    - Perform mac loopback; if packets are received normally, it can be determined to be a matching issue between the phy tx clock and MAC rx reception.
    - Check for error packets; if there are ECC error packets, it can be inferred to be a signal quality issue.

#### Massive Packet Errors
- Troubleshooting.
    - Check whether clk meets requirements.
    - If conditions permit, measure the signal eye diagram.
    - Test at reduced speed.

### FAQ
#### TSN
<DocScope products="RDK S100">
- Q: Which TSN standards does S100 support?
</DocScope>
<DocScope products="RDK S600">
- Q: Which TSN standards does S600 support?
</DocScope>
- A: Credit-Based Shaper (CBS) (IEEE 802.1-Qav), Enhancements to Scheduled Traffic (EST) (IEEE 802.1Qbv-2015), Frame Preemption (FPE) (IEEE 802.1Qbu-2016).


#### phy
<DocScope products="RDK S100">
- Q: Which phys has S100 been adapted to?
</DocScope>
<DocScope products="RDK S600">
- Q: Which phys has S600 been adapted to?
</DocScope>
- A: Realtek 8211, Marvell 88E1512, Marvell 88Q2121, Marvell 88Q2220, TI dp83867, Marvell CUX3520.

#### Network Environment
<DocScope products="RDK S100">
- Q: S100 cannot ping Windows, while Windows can ping S100?
- A: Check whether the Windows firewall is disabled. The built-in Windows firewall is shown in the figure below:
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/ethernet/media/image24.png" alt="Network environment diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
</DocScope>

#### U-Boot Debugging and Upgrade
- Q: U-Boot network auto-negotiation fails or cannot ping after negotiating to Gigabit?
- A: Check whether the network cable is a Category 6 cable. The phy and the peer may switch between 100M and 1000M, causing a rate mismatch between mac and phy.

- Q: U-Boot cannot read or write phy?
- A: Check whether the phy is released from reset, and whether the mdio address used by software matches the hardware configuration.

- Q: U-Boot upgrade fails (cannot ping)?
- A: Check the IP configuration, serverip, and use a small LAN or connect directly to a PC.
Check the MAC configuration, and check whether the NIC used is the expected NIC. Check whether the network cable is a Category 6 cable.
