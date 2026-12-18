---
sidebar_position: 6
title: "SPI Debugging Guide"
description: "SPI Debugging Guide"
---

# SPI Debugging Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

SPI (Serial Peripheral Interface) is a commonly used synchronous serial bus on RDK development boards. It transfers data between the host and slave devices through MOSI, MISO, SCLK, and chip select (CS). The Acore side is implemented based on the Hobot DesignWare SPI controller and the Linux SPI subsystem: the kernel provides `spi_master`, bus drivers, and peripheral `spi_driver`; user space can access the bus through the `/dev/spidev*` character device, the `spidev` library, or the `spidev_test` tool.

**Module Positioning**: This document describes the driver code paths of the RDK platform SPI controller, kernel configuration, device tree nodes, and bus access and loopback verification methods in the kernel and user space, used to troubleshoot issues such as the controller not being registered, abnormal rate/timing, and peripheral communication failures. For register-level driver development of specific peripherals (sensors, Flash, etc.), refer to the device datasheet and the corresponding topic documents.

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — BSP/driver engineers who need to debug the SPI driver, device tree, or SPI peripheral communication.

**Prerequisites**: RDK OS is flashed and you can log in to the board; you understand the basics of the Linux SPI subsystem and device tree (DTS); if you verify expansion port loopback, prepare a DuPont wire or jumper cap to short MISO and MOSI.

**Relationships with Other Modules**: This driver is the low-level implementation of user-space SPI applications (expansion pin applications) and `spidev`; for pin mux, see [Pinctrl Debugging Guide](./05_driver_pinctrl_dev.md); for GPIO-emulated chip select, see [GPIO Usage](./04_driver_gpio_dev.md); for MCU-side SPI, see [MCU SPI Usage Guide](../11_mcu_development/06_mcu_spi.md).

<DocScope products="RDK S100">

For user-space 40-pin examples, see [SPI Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/06_spi.md).

</DocScope>

<DocScope products="RDK S600">

For user-space 14-pin SPI1 examples, see [SPI Application (RDK S600)](../../03_Demos/01_peripheral/01_40pin/02_s600/04_spi.md).

</DocScope>

### Hardware Resources

The Hobot DesignWare SPI controller (RDK S100/S600 Acore) has the following capabilities:

- **Chip select**: Up to **2** hardware CS per controller (`num-cs = <2>`); some CS can also be mapped to GPIO via `cs-gpios`
- **DMA**: Transmit and receive through PDMA (DTS `dmas` / `dma-names`)
- **Rate and timing**: `freq-pclk` is the controller clock; `spi-max-frequency` limits the peripheral rate; `sample-delay` adjusts the receive sampling delay (see the device tree description)
- **Reference rate**: SPI clock up to **50 MHz** (`spi-max-frequency` / driver `DW_SPI_MASTER_MAX_FREQ`); effective throughput about **30 Mbps**, affected by system load, subject to actual measurement

- **Master/Slave mode**: Factory DTS files are all configured as SPI **Master** + `spidev`; this document and the demo only describe Master usage (`/dev/spidev*`).

<DocScope products="RDK S100">

The factory kernel `drobot_s100_defconfig` **does not enable** `CONFIG_SPI_SLAVE`.

</DocScope>

<DocScope products="RDK S600">

The factory kernel `drobot_s600_defconfig` **has enabled** `CONFIG_SPI_SLAVE=y`, but the factory DTS is still Master (no `spi-slave` node), and RDK does not provide Slave-side configuration or demos.

</DocScope>

<DocScope products="RDK S100">

The S100 Acore integrates **2** SPI controllers (`spi0`, `spi1`).

| Controller | DTS Node | Base Address | pinctrl | User-Space Node (Default DTS) | Typical Use |
|---|---|---|---|---|---|
| SPI0 | `spi@39800000` | `0x39800000` | `peri_spi0` | `/dev/spidev0.0` | **40-pin** expansion port (Pin 19/21/23/24/26), 3.3 V |
| SPI1 | `spi@39810000` | `0x39810000` | `peri_spi1` | `/dev/spidev1.0` | On-board/expansion peripherals |

The SoC default DTS configures only `spidev@0` (`reg = <0>`) for each controller, so factory images usually show `/dev/spidev0.0` and `/dev/spidev1.0`. Although the hardware supports 2 CS, to access **CS1** (such as 40-pin Pin 26) from user space, you must add a `spidev@1 { reg = <1>; }` child node in the board-level DTS.

40-pin **SPI0** pin mapping: Pin **19** MOSI, **21** MISO, **23** SCLK, **24** CS0, **26** CS1. The **Pin numbers above refer to the physical pins of the 40-pin expansion port**, and are not the same numbering as "pin N" (SoC pad numbering, such as pin 21 = SPI0_MOSI) in the debugfs of [Pinctrl Debugging Guide](./05_driver_pinctrl_dev.md). Loopback verification requires shorting MISO and MOSI; see [SPI Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/06_spi.md) for details.

</DocScope>

<DocScope products="RDK S600">

The S600 Acore integrates **4** SPI controllers (`spi0`~`spi3`).

| Controller | DTS Node | Base Address | User-Space Node | Board Notes |
|---|---|---|---|---|
| SPI0 | `spi@34900000` | `0x34900000` | `/dev/spidev0.0` (**cannot connect externally**) | Shares pins with **CAN0/CAN1**; physical traces go to CAN transceivers; do not connect external SPI devices |
| SPI1 | `spi@34910000` | `0x34910000` | `/dev/spidev1.0` (after overlay) | **14-pin** latching connector routes **CS0**; overlay must be loaded and the board rebooted |
| SPI2 | `spi@34920000` | `0x34920000` | — | Board-level `status = "disabled"`, not routed out |
| SPI3 | `spi@34930000` | `0x34930000` | — | Board-level `status = "disabled"`, not routed out |

:::info Note

- The S600 SPI pin level is **1.8 V**; pay attention to level matching when connecting external devices.
- Board-level `rdk-s600-mcb.dtsi` defaults to `&spi1 { status = "disabled"; }`; in the SoC, the `pinctrl-0` of `spi1` shares the same pin group with **PCM1/I2S1**, so enabling 14-pin SPI1 requires loading an overlay to switch pinmux (after loading, I2S1 is `disabled`).
- The 14-pin connector routes only **1 chip select** (CS0), corresponding to `/dev/spidev1.0`; the controller's `num-cs = 2` is IP capability, and the second CS is not routed out on the 14-pin connector.
- **SPI1 overlay (`s600_v0p2_enable_spi1`) file locations** — the code side differs from the board side; do not confuse them:
  - **Code side (S600 BSP/SDK)**: source file `${SDK}/source/hobot-io-samples/debian/boot/overlays/s600_v0p2_enable_spi1.dtso`; when `mk_debs.sh` builds `hobot-io-samples`, `s600_v0p2_enable_spi1.dtbo` is generated from `.dtso` in the same directory and packaged into the deb. **When customizing pinmux, modify the `.dtso` in the SDK, not the board-level main DTS.**
  - **Board side (RDK OS runtime)**: after installing the `hobot-io-samples` deb, the binary is located at `/boot/overlays/s600_v0p2_enable_spi1.dtbo` (installed by the image/package manager, not in the SDK source tree).
  - **Enabling**: edit `/boot/config.txt` on the board, write `dtbo_file_path=/overlays/s600_v0p2_enable_spi1.dtbo` and reboot (`config.txt` contains a boot load path relative to `/boot`; the full path is `/boot/overlays/s600_v0p2_enable_spi1.dtbo`, which you can confirm is installed with `ls`).
- For enabling and loopback steps, see [SPI Application (RDK S600)](../../03_Demos/01_peripheral/01_40pin/02_s600/04_spi.md).

:::

</DocScope>

## Driver Code

The Hobot SPI driver is located in the `hobot-drivers/spi/` directory, implemented based on DesignWare IP, and integrated with the Linux SPI framework and the `spidev` character device.

```bash
hobot-drivers/spi/spi_drv/spi-dw.c           # SPI driver core
hobot-drivers/spi/spi_drv/spi-dw-mmio.c      # MMIO platform attachment
hobot-drivers/spi/spi_drv/spi-dw-mmio-dma.c  # PDMA transfer
kernel/drivers/spi/spi.c                     # SPI framework
kernel/drivers/spi/spidev.c                  # User-space spidev character device
kernel/tools/spi/spidev_test.c               # Open-source test tool source code
```

The controller `compatible` is `"hobot,hb-dw-spi"`.

### Software Architecture

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/image-spi_software.png" alt="SPI software architecture diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Divided from bottom to top into the hardware IP layer, kernel layer, and user space layer:

- **Hardware IP layer**: DesignWare SPI controller.
- **Kernel layer**:
  - **SPI driver layer**: Implements operations on the SPI hardware IP and implements the interfaces defined by the SPI framework.
  - **SPI framework layer**: The adaptation layer for the SPI driver; it defines the interfaces the driver must implement downward and provides generic APIs upward.
  - **SPI character device layer**: `spidev` provides `/dev/spidev*` nodes to user space.
- **User space**: Applications or `spidev_test` / Python `spidev` exchange data with the kernel through the character device.

### Kernel Configuration

<DocScope products="RDK S100">
Configuration file path: `hobot-drivers/configs/drobot_s100_defconfig`
</DocScope>
<DocScope products="RDK S600">
Configuration file path: `hobot-drivers/configs/drobot_s600_defconfig`
</DocScope>

```bash
CONFIG_SPI=y                    # Linux SPI subsystem
CONFIG_SPI_SPIDEV=m             # User-space spidev character device
CONFIG_HOBOT_SPI_DRIVER=m       # Hobot DesignWare SPI driver
CONFIG_HOBOT_SPI_MMIO=y         # MMIO platform driver
CONFIG_HOBOT_SPI_MMIO_DMA=y     # PDMA support
```

<DocScope products="RDK S600">

```bash
CONFIG_SPI_SLAVE=y              # SPI Slave framework
```

</DocScope>

## Device Tree Configuration

SPI controller nodes are defined in the SoC DTS; the board can expose user-space devices through `spidev@N` child nodes, or map chip selects to GPIO through `cs-gpios`.

<DocScope products="RDK S100">

Related DTS files:

- `hobot-drivers/kernel-dts/drobot-s100-soc.dtsi` — SPI controller nodes
- `hobot-drivers/kernel-dts/drobot-s100-pinctrl.dtsi` — pinctrl
- `hobot-drivers/kernel-dts/drobot-s100-pdma.dtsi` — PDMA channels

**spi0 controller example:**

```dts
spi0: spi@39800000 {
	compatible = "hobot,hb-dw-spi";
	reg-io-width = <4>;
	#address-cells = <1>;
	#size-cells = <0>;
	reg = <0x0 0x39800000 0x0 0x1000>;
	interrupts = <GIC_SPI PERISYS_SPI0_SSI_INTR PERISYS_SPI0_SSI_INTR_TRIG_TYPE>;
	status = "okay";
	num-cs = <2>;
	resets = <&smc_reset RST_IDX_IP_PERI_SPIM0>,
				<&smc_reset RST_IDX_IP_PERI_SPIM0_APB>;
	reset-names = "spi_reset";
	clocks = <&scmi_smc_clk CLK_IDX_TOP_PERI_SPI_M0>;
	clock-names = "spi_pclk";
	power-domains = <&scmi_smc_pd PD_IDX_LSPERI_TOP>;
	freq-pclk = <200000000>;
	sample-delay = <1>;
	pinctrl-names = "default";
	pinctrl-0 = <&peri_spi0>;
	dmas = <&pdma0 8			/* read channel */
			&pdma0 9	>;		/* write channel */
	dma-names = "rx", "tx";
	spidev@0 {
		compatible = "rohm,dh2228fv";
		spi-max-frequency = <50000000>;
		reg = <0>;
	};
};
```

**spi1 controller example:**

```dts
spi1: spi@39810000 {
	compatible = "hobot,hb-dw-spi";
	reg-io-width = <4>;
	#address-cells = <1>;
	#size-cells = <0>;
	reg = <0x0 0x39810000 0x0 0x1000>;
	interrupts = <GIC_SPI PERISYS_SPI1_SSI_INTR PERISYS_SPI1_SSI_INTR_TRIG_TYPE>;
	status = "okay";
	num-cs = <2>;
	resets = <&smc_reset RST_IDX_IP_PERI_SPIM1>,
				<&smc_reset RST_IDX_IP_PERI_SPIM1_APB>;
	reset-names = "spi_reset";
	clocks = <&scmi_smc_clk CLK_IDX_TOP_PERI_SPI_M1>;
	clock-names = "spi_pclk";
	power-domains = <&scmi_smc_pd PD_IDX_LSPERI_TOP>;
	freq-pclk = <200000000>;
	sample-delay = <1>;
	pinctrl-names = "default";
	pinctrl-0 = <&peri_spi1>;
	dmas = <&pdma0 10			/* read channel */
			&pdma0 11	>;		/* write channel */
	dma-names = "rx", "tx";
	spidev@0 {
		compatible = "rohm,dh2228fv";
		spi-max-frequency = <50000000>;
		reg = <0>;
	};
};
```

The factory SoC DTS contains only `spidev@0`. To access CS1 from user space, add the following under the corresponding controller:

```dts
spidev@1 {
	compatible = "rohm,dh2228fv";
	spi-max-frequency = <50000000>;
	reg = <1>;
};
```

</DocScope>

<DocScope products="RDK S600">

Related DTS files:

- `hobot-drivers/kernel-dts/drobot-s600-soc.dtsi`
- `hobot-drivers/kernel-dts/drobot-s600-pinctrl.dtsi`
- `hobot-drivers/kernel-dts/drobot-s600-pdma.dtsi`

**spi0 controller example:**

```dts
spi0: spi@34900000 {
	compatible = "hobot,hb-dw-spi";
	reg-io-width = <4>;
	#address-cells = <1>;
	#size-cells = <0>;
	reg = <0x0 0x34900000 0x0 0x1000>;
	interrupts = <GIC_SPI  HSISYS_SPI0_SSI_INTR  IRQ_TYPE_LEVEL_HIGH>;
	status = "okay";
	num-cs = <2>;
	//resets = <&smc_reset 0>,
	//			<&smc_reset 0>;
	//reset-names = "spi_reset";
	//clocks = <&scmi_smc_0>;
	//clock-names = "spi_pclk";
	//power-domains = <&scmi_smc_pd 0>;
	freq-pclk = <200000000>;
	sample-delay = <1>;
	pinctrl-names = "default";
	pinctrl-0 = <&hsi_spi0_csn0_spi0_csn0 &hsi_spi0_mosi_spi0_mosi\
			&hsi_spi0_miso_spi0_miso &hsi_spi0_sclk_spi0_sclk>;
	dmas = <&pdma0 16            /* read channel */
				&pdma0 17    >;      /* write channel */
	dma-names = "rx", "tx";
	spidev@0 {
		compatible = "rohm,dh2228fv";
		spi-max-frequency = <50000000>;
		reg = <0>;
	};
};

spi1: spi@34910000 {
	compatible = "hobot,hb-dw-spi";
	reg-io-width = <4>;
	#address-cells = <1>;
	#size-cells = <0>;
	reg = <0x0 0x34910000 0x0 0x1000>;
	interrupts = <GIC_SPI  HSISYS_SPI1_SSI_INTR  IRQ_TYPE_LEVEL_HIGH>;
	status = "okay";
	num-cs = <2>;
	//resets = <&smc_reset 0>,
	//			<&smc_reset 0>;
	//reset-names = "spi_reset";
	//clocks = <&scmi_smc_clk 0>;
	//clock-names = "spi_pclk";
	//power-domains = <&scmi_smc_pd 0>;
	freq-pclk = <200000000>;
	sample-delay = <1>;
	pinctrl-names = "default";
	pinctrl-0 = <&hsi_spi1_csn0_pcm1_bclk &hsi_spi1_mosi_pcm1_fsync
				 &hsi_spi1_miso_pcm1_data0 &hsi_spi1_sclk_pcm1_data1>;

	dmas = <&pdma0 18			/* read channel */
			&pdma0 19	>;		/* write channel */
	dma-names = "rx", "tx";
	spidev@0 {
		compatible = "rohm,dh2228fv";
		spi-max-frequency = <50000000>;
		reg = <0>;
	};
};

spi2: spi@34920000 {
	compatible = "hobot,hb-dw-spi";
	reg-io-width = <4>;
	#address-cells = <1>;
	#size-cells = <0>;
	reg = <0x0 0x34920000 0x0 0x1000>;
	interrupts = <GIC_SPI HSISYS_SPI2_SSI_INTR IRQ_TYPE_LEVEL_HIGH>;
	status = "okay";
	num-cs = <2>;
	//resets = <&smc_reset 0>,
	//			<&smc_reset 0>;
	//reset-names = "spi_reset";
	//clocks = <&scmi_smc_clk 0>;
	//clock-names = "spi_pclk";
	//power-domains = <&scmi_smc_pd 0>;
	freq-pclk = <200000000>;
	sample-delay = <1>;
	pinctrl-names = "default";
	pinctrl-0 = <&hsi_spi2_csn0_pcm2_bclk &hsi_spi2_mosi_pcm2_fsync
				 &hsi_spi2_miso_pcm2_data0 &hsi_spi2_sclk_pcm2_data1>;
	dmas = <&pdma0 20			/* read channel */
			&pdma0 21	>;		/* write channel */
	dma-names = "rx", "tx";
	spidev@0 {
		compatible = "rohm,dh2228fv";
		spi-max-frequency = <50000000>;
		reg = <0>;
	};
};

spi3: spi@34930000 {
	compatible = "hobot,hb-dw-spi";
	reg-io-width = <4>;
	#address-cells = <1>;
	#size-cells = <0>;
	reg = <0x0 0x34930000 0x0 0x1000>;
	interrupts = <GIC_SPI HSISYS_SPI3_SSI_INTR IRQ_TYPE_LEVEL_HIGH>;
	status = "okay";
	num-cs = <2>;
	//resets = <&smc_reset 0>,
	//			<&smc_reset 0>;
	//reset-names = "spi_reset";
	//clocks = <&scmi_smc_clk 0>;
	//clock-names = "spi_pclk";
	//power-domains = <&scmi_smc_pd 0>;
	freq-pclk = <200000000>;
	sample-delay = <1>;
	//pinctrl-names = "default";
	//pinctrl-0 = <&hsi_spi3>;
	dmas = <&pdma0 22			/* read channel */
			&pdma0 23	>;		/* write channel */
	dma-names = "rx", "tx";
	spidev@0 {
		compatible = "rohm,dh2228fv";
		spi-max-frequency = <50000000>;
		reg = <0>;
	};
};
```

In the SoC, the default `pinctrl-0` of `spi1` is bound to the **PCM1** mux group (see the example above); the RDK board level disables `spi1` and enables I2S1 by default. The 14-pin **SPI1** is not enabled directly in the main device tree and requires loading an overlay: the **source file is in the SDK** (`${SDK}/source/hobot-io-samples/debian/boot/overlays/s600_v0p2_enable_spi1.dtso`), and the **runtime binary is on the board** at `/boot/overlays/s600_v0p2_enable_spi1.dtbo` (installed by the `hobot-io-samples` package); `spi2`/`spi3` are set to `status = "disabled"` in the board-level DTS.

</DocScope>

Key property descriptions:

| Property | Description |
|---|---|
| `freq-pclk` | SPI controller working clock (Hz) |
| `spi-max-frequency` | Maximum SPI clock allowed for the peripheral child node |
| `sample-delay` | Master receive sampling delay; adjust when data bit misalignment occurs |
| `num-cs` | Number of hardware CS; up to 2 in Master mode |
| `dmas` / `dma-names` | PDMA transmit/receive channels |
| `cs-gpios` | Map specified CS to GPIO (see below) |

### Configuring GPIO Chip Select (cs-gpios)

Taking CS1 of spi0 as an example, add `cs-gpios` to the `spi0` node in the device tree to map CS1 to the specified GPIO:

```dts
spi0: spi@39800000 {
	...
	pinctrl-0 = <&peri_spi0>;
	cs-gpios = <0>,                                    /* CS0: Natively controlled by SPI controller */
			<&peri_port0 18 GPIO_ACTIVE_LOW>;       /* CS1: Simulated via GPIO */
	...
};
```

:::tip

The GPIO numbers corresponding to each SPI chip select pin are shown in the table below and can be filled directly into `cs-gpios`. If CS is controlled by GPIO instead, you must **remove** the pinmux/pinconf of that CS pin from `peri_spi0` (or the corresponding pinctrl group) in `drobot-*-pinctrl.dtsi`, to avoid conflicts with the GPIO configuration.

:::

<DocScope products="RDK S100">

| Pin | GPIO | Device Tree |
|---|---|---|
| SPI0_CSN0 | GPIO0[17] | `<&peri_port0 17>` |
| SPI0_CSN1 | GPIO0[18] | `<&peri_port0 18>` |
| SPI1_CSN0 | GPIO0[22] | `<&peri_port0 22>` |
| SPI1_CSN1 | GPIO0[23] | `<&peri_port0 23>` |

`peri_spi0_1cs` (keeping only CS0) pinctrl example (excerpted from `drobot-s100-pinctrl.dtsi`):

```dts
peri_spi0_1cs: peri_spi0_1cs_func {
	pinmux {
		function = "peri_spi0";
		pins = "peri_spi0_csn0", "peri_spi0_mosi",
		       "peri_spi0_miso", "peri_spi0_sclk";
	};
	pinconf {
		pins = "peri_spi0_csn0", "peri_spi0_mosi",
		       "peri_spi0_miso", "peri_spi0_sclk";
		drive-strength = <1>;
	};
};
```

</DocScope>

<DocScope products="RDK S600">

| Pin | GPIO | Device Tree |
|---|---|---|
| SPI0_CSN0 | GPIO1[30] | `<&hsi_port1 30>` |
| SPI0_CSN1 | GPIO1[31] | `<&hsi_port1 31>` |
| SPI1_CSN0 | GPIO1[10] | `<&hsi_port1 10>` |
| SPI1_CSN1 | GPIO1[20] | `<&hsi_port1 20>` |
| SPI2_CSN0 | GPIO1[16] | `<&hsi_port1 16>` |
| SPI2_CSN1 | GPIO0[30] | `<&hsi_port0 30>` |
| SPI3_CSN0 | GPIO1[0]  | `<&hsi_port1 0>`  |
| SPI3_CSN1 | GPIO0[31] | `<&hsi_port0 31>` |

</DocScope>

## Usage

### Kernel Stage

After the kernel loads the Hobot SPI driver, it creates character devices for the `spidev` child nodes enabled in the DTS.

**Check spidev nodes:**

<DocScope products="RDK S100">

```bash
root@ubuntu:~# ls /dev/spidev*
/dev/spidev0.0  /dev/spidev1.0
```

For the 40-pin loopback test, use **SPI0** (`bus 0`) with chip select `0` (`/dev/spidev0.0`). The default DTS registers only CS0; if `spidev@1` has been added at the board level, `/dev/spidev0.1` also appears for CS1 (40-pin Pin 26).

</DocScope>

<DocScope products="RDK S600">

When the SPI1 overlay is not loaded, you may see only `/dev/spidev0.0` — this node corresponds to SPI0, whose **pins are connected to CAN transceivers and cannot be used for external SPI**. Steps to enable 14-pin **SPI1**:

1. Confirm that the overlay file is installed on the board: `ls /boot/overlays/s600_v0p2_enable_spi1.dtbo` (from the `hobot-io-samples` package)
2. Write the following to `/boot/config.txt` and reboot:

```text
dtbo_file_path=/overlays/s600_v0p2_enable_spi1.dtbo
```

Verification:

```bash
ls /boot/overlays/s600_v0p2_enable_spi1.dtbo
ls /dev/spidev*
dmesg | grep -i spi1
```

After reboot, `/dev/spidev1.0` should appear (and `/dev/spidev0.0` may still exist). For user-space loopback, use **SPI1** / `bus 1` / `cs 0`. For complete steps, see [SPI Application (RDK S600)](../../03_Demos/01_peripheral/01_40pin/02_s600/04_spi.md).

</DocScope>

### User-Space Usage

User space accesses SPI through `/dev/spidevB.C` (B = bus number, C = chip select number), or uses the kernel's built-in `spidev_test` tool. On the Python side, the `spidev` library can be used; see "Example Usage" below for on-board examples.

#### spidev_test Tool

`spidev_test` is a tool bundled with the Linux source code, located at `kernel/tools/spi/spidev_test.c`; after cross-compilation, it can be used on the board.

```bash
root@ubuntu:/map# ./spidev_test -h
./spidev_test: invalid option -- 'h'
Usage: ./spidev_test [-DsbdlHOLC3vpNR24SI]
   -D --device   device to use (default /dev/spidev1.1)
   -s --speed    max speed (Hz)
   -d --delay    delay (usec)
   -b --bpw      bits per word
   -i --input    input data from a file (e.g. "test.bin")
   -o --output   output data to a file (e.g. "results.bin")
   -l --loop     loopback
   -H --cpha     clock phase
   -O --cpol     clock polarity
   -L --lsb      least significant bit first
   -C --cs-high  chip select active high
   -3 --3wire    SI/SO signals shared
   -v --verbose  Verbose (show tx buffer)
   -p            Send data (e.g. "1234\xde\xad")
   -N --no-cs    no chip select
   -R --ready    slave pulls low to pause
   -2 --dual     dual transfer
   -4 --quad     quad transfer
   -8 --octal    octal transfer
   -S --size     transfer size
   -I --iter     iterations
```

#### Internal Loopback Test

Supported only by SPI Master: the hardware loops TX FIFO data back to the RX FIFO (the `-l` parameter), with no external wiring required.

<DocScope products="RDK S100">

```bash
root@ubuntu:/map# ./spidev_test -D /dev/spidev0.0 -s 1000000 -S 100 -l -v -p "\x01\x02\x03\x04"
spi mode: 0x20
bits per word: 8
max speed: 1000000 Hz (1000 kHz)
TX | 01 02 03 04 __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __  |....|
RX | 01 02 03 04 __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __  |....|
```

</DocScope>

<DocScope products="RDK S600">

```bash
root@ubuntu:/map# ./spidev_test -D /dev/spidev1.0 -s 1000000 -S 100 -l -v -p "\x01\x02\x03\x04"
spi mode: 0x20
bits per word: 8
max speed: 1000000 Hz (1000 kHz)
TX | 01 02 03 04 __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __  |....|
RX | 01 02 03 04 __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __  |....|
```

Load the SPI1 overlay first; do not perform board-pin-related tests on `/dev/spidev0.0`.

</DocScope>

#### External Loopback Test

<DocScope products="RDK S100">

The SPI Master connects to an external SPI Slave, or loopback is simulated by **shorting MISO and MOSI** (the same as in `test_spi.py`).

```bash
root@ubuntu:/map# ./spidev_test -D /dev/spidev0.0 -s 1000000 -S 100  -v -p "\x01\x02\x03\x04"
spi mode: 0x0
bits per word: 8
max speed: 1000000 Hz (1000 kHz)
TX | 01 02 03 04 __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __  |....|
RX | 01 02 03 04 __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __  |....|
```

When MISO and MOSI are shorted, RX matches TX; if MISO/MOSI are not shorted, MISO floats and RX shows an indeterminate level (depending on the pin pull-up/pull-down configuration; `FF` or `00` are commonly measured), which cannot be used as evidence of successful loopback.

On the Slave device side, the data sent by the S100-side Master is received.

**Note: When debugging with a real external SPI Slave, you need to run the SPI Slave program first, then the SPI Master program. If the SPI Master program is run first and the SPI Slave program afterward, SPI received data may be lost due to master-slave desynchronization; MISO-MOSI shorted loopback does not have this ordering requirement.**

</DocScope>

<DocScope products="RDK S600">

The SPI0 pins are connected to CAN transceivers and cannot connect external SPI wires; external loopback must short MISO/MOSI on the **14-pin SPI1** (after overlay), using `spidev1.0`; see "Example Usage".

</DocScope>

<DocScope products="RDK S100">

#### Example Usage

40-pin **SPI0** loopback: after shorting MISO (Pin 21) and MOSI (Pin 19), run the on-board script:

```bash
cd /app/40pin_samples
python3 test_spi.py
```

Enter `bus 0` and `cs 0` interactively; when shorted correctly, it should continuously print `0x55 0xAA`. The default DTS registers only CS0; before using CS1, you must add `spidev@1` in the board-level DTS. For wiring and parameters, see [SPI Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/06_spi.md).

</DocScope>

<DocScope products="RDK S600">

#### Example Usage

After configuring `/boot/config.txt` on the board to load `/boot/overlays/s600_v0p2_enable_spi1.dtbo` and rebooting, short MISO/MOSI of SPI1 and run:

```bash
python3 /app/40pin_samples/test_spi.py
```

Select `bus 1`, `cs 0` (corresponding to `/dev/spidev1.0`); on success it prints `0x55 0xAA`. For details, see [SPI Application (RDK S600)](../../03_Demos/01_peripheral/01_40pin/02_s600/04_spi.md).

</DocScope>

## Debugging

### Confirming the Driver and Device Nodes

```bash
lsmod | grep -i spi
ls /dev/spidev*
dmesg | grep -i spi
```

If a node is missing, check that the controller in the DTS has `status = "okay"` and that the `spidev@N` child node exists; you can also check `ls /sys/bus/spi/devices/`. For S600 SPI1, also confirm that `/boot/overlays/s600_v0p2_enable_spi1.dtbo` is installed and that `/boot/config.txt` has `dtbo_file_path` configured, then reboot.

### Viewing Pin Muxing

If `spidev` opens successfully but there is no waveform or data is abnormal, check whether the SPI pins are muxed to `peri_spi*` / `hsi_spi*`:

```bash
cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep -i spi
```

### Adjusting sample-delay

When received data bits are misaligned, increase or decrease `sample-delay` in the corresponding SPI controller node, recompile the device tree, flash it, and test again.

## FAQ

### open spi failed or Cannot Find spidev Node

**Cause**: The controller is not enabled, the bus/chip select number is incorrect, the DTS does not register the corresponding `spidev@N`, or the SPI1 overlay is not loaded on the S600.

**Solution**: Use `ls /dev/spidev*` to confirm the nodes. For S100 40-pin loopback, use `spidev0.0` (`bus 0` / `cs 0`); to access CS1, add `spidev@1` at the board level. For S600 14-pin, use `spidev1.0` (`bus 1` / `cs 0`), configure `dtbo_file_path` and reboot; do not use `/dev/spidev0.0` as an external SPI interface.

### Received Data Loss During SPI External Loopback Test

**Cause**: The Master was executed first and the Slave afterward, so the master and slave are out of sync.

**Solution**: When debugging an external Master/Slave pair, start the Slave first, then execute the Master; MISO/MOSI shorted loopback does not have this ordering requirement.

### FIFO overrun/underrun Appears During SPI Testing

**Cause**: The communication rate is too high, exceeding the actual processing capacity of the system.

**Solution**: Lower the `-s` rate and retry; the clock limit is 50 MHz, and the effective throughput is about 30 Mbps, subject to actual measurement.

### Readback Data Does Not Match Sent Data (Short-Circuit Loopback)

**Cause**: MISO and MOSI are not shorted, and the floating MISO is usually `0xFF`.

**Solution**: Short them as described in the demo document and retry; on success, `test_spi.py` should show `0x55 0xAA`.

<DocScope products="RDK S600">

### SPI0 Cannot Connect to External Devices

**Cause**: SPI0 is multiplexed with CAN0/CAN1, and the board-level traces go to CAN transceivers; although the SoC DTS may create `/dev/spidev0.0`, the pins are not routed to the 14-pin expansion port.

**Solution**: Use the **SPI1** routed out on the 14-pin connector (`/dev/spidev1.0`). First confirm on the board that `/boot/overlays/s600_v0p2_enable_spi1.dtbo` is installed (from the `hobot-io-samples` package), and configure `dtbo_file_path` in `/boot/config.txt`, then reboot; do not connect external SPI slave devices to the SPI0 pins or `spidev0.0`.

</DocScope>
