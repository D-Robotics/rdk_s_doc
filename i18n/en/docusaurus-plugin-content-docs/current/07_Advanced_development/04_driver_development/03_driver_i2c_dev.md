---
sidebar_position: 3
title: "I2C Debugging Guide"
description: "I2C Debugging Guide"
---

# I2C Debugging Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

I2C (Inter-Integrated Circuit) is a commonly used two-wire serial bus on RDK development boards. The I2C bus controller transmits information between devices connected to the bus via the serial data line (SDA) and the serial clock line (SCL); each device has a unique address and can act as a transmitter or receiver (determined by the device function). The Acore side is implemented based on the Synopsys DesignWare I2C controller and the Linux I2C subsystem: the kernel provides `i2c_adapter`, bus drivers, and peripheral `i2c_driver`; user space can directly access the bus via `/dev/i2c-*` character devices and `i2c-tools`.

**Module Scope**: This document describes the driver code paths, kernel configuration, device tree nodes, Kernel and user-space bus access methods, and debugfs capture methods of the I2C controller on the RDK platform, for troubleshooting bus scan anomalies, speed configuration, and peripheral communication failures. For register-level driver development of specific peripherals (Codec, sensors, etc.), refer to the device datasheet and the corresponding topic documentation.

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — BSP/driver engineers who need to debug I2C peripheral drivers, device trees, or board-level I2C devices.

**Prerequisites**: RDK OS has been flashed and the board can be logged in; familiarity with the Linux I2C subsystem and device trees (DTS) basics; if you need to verify the 40-pin expansion bus, prepare an external I2C device or Audio Driver HAT.

**Relationships with Other Modules**: This driver is the underlying implementation of the user-space I2C application (Expansion Pin Usage) and `i2c-tools`; for pin multiplexing, see "[Pinctrl Debugging Guide](./05_driver_pinctrl_dev.md)"; for GPIO-related interrupts/expansion, see "[GPIO Usage](./04_driver_gpio_dev.md)"; for MCU-side I2C, see "[MCU I2C Usage Guide](../11_mcu_development/10_mcu_i2c.md)".

<DocScope products="RDK S100">

For a user-space 40-pin example, see [I2C Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/05_i2c.md).

</DocScope>

### Hardware Resources

The DesignWare I2C controller supports the following capabilities:

- **Four speed modes**:
    - standard mode (0-100 kHz)
    - fast mode (100-400 kHz)
    - fast mode plus (400-1000 kHz)
    - high-speed mode (1000 kHz-3.4 MHz)
- **Master/slave mode** configuration (RDK board buses are usually configured in master mode)
- **7-bit and 10-bit** addressing modes

The actual board rate is specified by `clock-frequency` in the DTS. The driver accepts only four rates: 100 kHz / 400 kHz / 1 MHz / 3.4 MHz. For details, see "Functional Usage → I2C Speed Configuration".

<DocScope products="RDK S100">

The S100 Acore integrates 6 DesignWare I2C controllers (`i2c0`~`i2c5`), corresponding to `/dev/i2c-0`~`/dev/i2c-5` on the board. Among them, **I2C4 / I2C5** are exposed via the 40-pin header; note the pin multiplexing with UART2 and the DIP switch configuration.

| User-space Bus | DTS Node | Base Address | pinctrl | Typical Usage |
|---|---|---|---|---|
| `i2c-0` | `i2c@39420000` | `0x39420000` | `cam_i2c0` | Onboard devices such as cameras and HDMI Bridge |
| `i2c-1` | `i2c@39430000` | `0x39430000` | `cam_i2c1` | Camera domain peripherals |
| `i2c-2` | `i2c@39440000` | `0x39440000` | `cam_i2c2` | Camera domain peripherals |
| `i2c-3` | `i2c@39450000` | `0x39450000` | `cam_i2c3` | Camera domain peripherals |
| `i2c-4` | `i2c@39460000` | `0x39460000` | `cam_i2c4` | 40-pin **I2C4** (Pin 27/28), RTC/fan, etc.; `UU` commonly seen in scans |
| `i2c-5` | `i2c@39470000` | `0x39470000` | `peri_i2c5` | 40-pin **I2C5** (Pin 3/5), expansion HAT / peripherals |

**I2C5 and UART2 multiplexing DIP switch** — When using the 40-pin I2C5, the switch must be set to the **I2C** side (Pin 3 and 5 output I2C5_SCL / I2C5_SDA):

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/Actual_device_diagram.png" alt="S100 40-pin I2C5 and UART2 DIP switch physical diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

When stacking expansion daughter boards such as the Audio Driver HAT, see [I2C Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/05_i2c.md#外设连接) or [Audio Usage](../../03_Demos/01_peripheral/03_audio.md#外设连接与拨码) for the stacking diagram.

</DocScope>

<DocScope products="RDK S600">

The S600 Acore (Main domain) integrates 10 DesignWare I2C controllers (`i2c0`~`i2c9`), located in the HSI domain; another 3 (I2C11/13/14) belong to the MCU domain and do not occupy Acore bus numbers. The actually available `/dev/i2c-N` on the board varies with the carrier board configuration; use `ls /sys/class/i2c-dev/` as the reference (for example, MCB V1p0 enables `i2c-0`~`i2c-5`, `i2c-7`~`i2c-9`, and `i2c-6` is disabled by default).

| User-space Bus | DTS Node | Base Address | pinctrl | Description |
|---|---|---|---|---|
| `i2c-0` | `i2c@34840000` | `0x34840000` | `hsi_i2c0` | HSI I2C0 |
| `i2c-1` | `i2c@34841000` | `0x34841000` | `hsi_i2c1` | HSI I2C1 |
| `i2c-2` | `i2c@34842000` | `0x34842000` | `hsi_i2c2` | HSI I2C2 |
| `i2c-3` | `i2c@34843000` | `0x34843000` | `hsi_i2c3` | HSI I2C3 |
| `i2c-4` | `i2c@34844000` | `0x34844000` | `hsi_i2c4` | HSI I2C4 |
| `i2c-5` | `i2c@34845000` | `0x34845000` | `hsi_i2c5` | HSI I2C5 |
| `i2c-6` | `i2c@34846000` | `0x34846000` | `hsi_i2c6` | HSI I2C6 (disabled by default on the carrier board) |
| `i2c-7` | `i2c@34847000` | `0x34847000` | `hsi_i2c7` | Bus for the audio Codec (ES7210 / ES8156) |
| `i2c-8` | `i2c@34848000` | `0x34848000` | `hsi_i2c8` | Carrier board peripherals (fan controller EMC2301, RTC YSN8130, etc.; enabled depending on the carrier board) |
| `i2c-9` | `i2c@34849000` | `0x34849000` | `hsi_i2c9` | Carrier board peripherals (GPIO expansion, HDMI Bridge, EEPROM, etc.; enabled depending on the carrier board) |

</DocScope>

## Driver Code

```bash
kernel/drivers/i2c/i2c-dev.c                          # I2C character device interface
kernel/drivers/i2c/i2c-core-base.c                    # I2C framework core
kernel/drivers/i2c/busses/i2c-designware-platdrv.c    # DesignWare platform driver
kernel/drivers/i2c/busses/i2c-designware-common.c     # Rate and timing parsing
kernel/Documentation/i2c/dev-interface.rst            # User-space interface documentation
```

### Kernel Configuration

<DocScope products="RDK S100">
Configuration file path: `hobot-drivers/configs/drobot_s100_defconfig`
</DocScope>
<DocScope products="RDK S600">
Configuration file path: `hobot-drivers/configs/drobot_s600_defconfig`
</DocScope>

```bash
CONFIG_I2C_CHARDEV=y                 # Enable /dev/i2c-* character devices
CONFIG_I2C_DESIGNWARE_PLATFORM=y     # DesignWare I2C platform driver
```

## Device Tree Configuration

I2C controller nodes are defined in the SoC DTS. The board-level DTS mounts specific peripheral child nodes via `&i2cN { ... }`. The bus rate is specified by `clock-frequency`, and only four rates are supported: 100 kHz / 400 kHz / 1 MHz / 3.4 MHz (see "I2C Speed Configuration" below for details).

<DocScope products="RDK S100">

SoC node file: `hobot-drivers/kernel-dts/drobot-s100-soc.dtsi`
Board-level configuration for the 40-pin / audio daughter board: `hobot-drivers/kernel-dts/rdk-v0p5.dtsi` (and other `rdk-s100-*.dts`)

**I2C0 controller example (onboard domain):**

```dts
i2c0: i2c@39420000 {
    power-domains = <&scmi_smc_pd PD_IDX_LSPERI_TOP>;
    #address-cells = <1>;
    #size-cells = <0>;
    compatible = "snps,designware-i2c";
    reg = <0x0 0x39420000 0x0 0x10000>;
    clocks = <&scmi_smc_clk CLK_IDX_TOP_PERI_I2C0>;
    clock-names = "apb_pclk";
    interrupts = <GIC_SPI PERISYS_I2C0_INTR PERISYS_I2C0_INTR_TRIG_TYPE>;
    clock-frequency = <400000>;          /* 400 kHz */
    i2c-sda-hold-time-ns = <50>;
    pinctrl-names = "default", "gpio";
    pinctrl-0 = <&cam_i2c0>;
    pinctrl-1 = <&cam_i2c0_gpio>;
    scl-gpios = <&cam_port0 8 GPIO_ACTIVE_HIGH>;
    sda-gpios = <&cam_port0 9 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

**I2C5 controller example (40-pin I2C5, common child nodes when stacking the Audio Driver HAT):**

```dts
i2c5: i2c@39470000 {
    compatible = "snps,designware-i2c";
    reg = <0x0 0x39470000 0x0 0x10000>;
    clock-frequency = <400000>;
    pinctrl-0 = <&peri_i2c5>;
    status = "okay";

    es8156: es8156@8 {
        compatible = "everest,es8156";
        reg = <0x08>;
        status = "okay";
    };

    es7210_0: es7210_0@40 {
        compatible = "MicArray_0";
        reg = <0x40>;
        status = "okay";
    };

    es7210_1@42 {
        compatible = "MicArray_2";
        reg = <0x42>;
        status = "okay";
    };
};
```

</DocScope>

<DocScope products="RDK S600">

SoC node file: `hobot-drivers/kernel-dts/drobot-s600-soc.dtsi`

**I2C0 controller example:**

```dts
i2c0: i2c@34840000 {
    #address-cells = <1>;
    #size-cells = <0>;
    compatible = "snps,designware-i2c";
    reg = <0x0 0x34840000 0x0 0x1000>;
    clocks = <&clk_500m>;
    clock-names = "apb_pclk";
    interrupts = <GIC_SPI HSISYS_I2C0_INTR IRQ_TYPE_LEVEL_HIGH>;
    clock-frequency = <400000>;
    i2c-sda-hold-time-ns = <50>;
    pinctrl-names = "default", "gpio";
    pinctrl-0 = <&hsi_i2c0>;
    pinctrl-1 = <&hsi_i2c0_gpio>;
    scl-gpios = <&hsi_port0 16 GPIO_ACTIVE_HIGH>;
    sda-gpios = <&hsi_port0 17 GPIO_ACTIVE_HIGH>;
    resets = <&smc_reset RST_IDX_I2C0>;
    reset-names = "i2c_rst";
    status = "okay";
};
```

</DocScope>

Key property description:

| Property | Description |
|---|---|
| `clock-frequency` | Bus rate (Hz); supports only 100k / 400k / 1M / 3.4M |
| `i2c-sda-hold-time-ns` | SDA hold time, which affects high-speed mode stability |
| `pinctrl-0` | Pin multiplexing to the I2C function |
| `reg` (child node) | 7-bit I2C slave address |

## Functional Usage

For general I2C usage instructions, refer to the `kernel/Documentation/i2c/` directory; this document mainly lists the special parts of the RDK DesignWare I2C driver interface.

### Kernel Stage

After the kernel loads the DesignWare I2C driver, it registers adapters under `/sys/class/i2c-dev/` and loads the corresponding `i2c_driver` for peripheral child nodes.

**Check whether the adapter is ready:**

<DocScope products="RDK S100">

```bash
root@ubuntu:~# ls /sys/class/i2c-dev/
i2c-0  i2c-1  i2c-2  i2c-3  i2c-4  i2c-5

root@ubuntu:~# cat /sys/class/i2c-dev/i2c-0/name
Synopsys DesignWare I2C adapter
```

</DocScope>

<DocScope products="RDK S600">

```bash
root@drobot:~# ls /sys/class/i2c-dev/
i2c-0  i2c-1  i2c-2  i2c-3  i2c-4  i2c-5  i2c-7  i2c-8  i2c-9

root@drobot:~# cat /sys/class/i2c-dev/i2c-0/name
Synopsys DesignWare I2C adapter
```

</DocScope>

#### I2C Speed Configuration

The default I2C rate is 400 kHz, and four rates are supported: 100 kHz / 400 kHz / 1 MHz / 3.4 MHz. The rate can be modified by changing the `i2c` node's `clock-frequency` in the DTS. The corresponding rate selection and validation logic in the driver code is as follows:

```text
kernel/drivers/i2c/busses/i2c-designware-common.c
Supported I2C rate configurations are as follows:
static const u32 supported_speeds[] = {
	I2C_MAX_HIGH_SPEED_MODE_FREQ,
	I2C_MAX_FAST_MODE_PLUS_FREQ,
	I2C_MAX_FAST_MODE_FREQ,
	I2C_MAX_STANDARD_MODE_FREQ,
};
```

```text
kernel/drivers/i2c/busses/i2c-designware-platdrv.c
The function interface for obtaining clock-frequency from the device tree is as follows:
i2c_parse_fw_timings(&pdev->dev, t, false);
Expanded to:
void i2c_parse_fw_timings(struct device *dev, struct i2c_timings *t, bool use_defaults)
{
	bool u = use_defaults;
	u32 d;

	i2c_parse_timing(dev, "clock-frequency", &t->bus_freq_hz,
			 I2C_MAX_STANDARD_MODE_FREQ, u);

	d = t->bus_freq_hz <= I2C_MAX_STANDARD_MODE_FREQ ? 1000 :
	    t->bus_freq_hz <= I2C_MAX_FAST_MODE_FREQ ? 300 : 120;
	i2c_parse_timing(dev, "i2c-scl-rising-time-ns", &t->scl_rise_ns, d, u);

	d = t->bus_freq_hz <= I2C_MAX_FAST_MODE_FREQ ? 300 : 120;
	i2c_parse_timing(dev, "i2c-scl-falling-time-ns", &t->scl_fall_ns, d, u);

	i2c_parse_timing(dev, "i2c-scl-internal-delay-ns",
			 &t->scl_int_delay_ns, 0, u);
	i2c_parse_timing(dev, "i2c-sda-falling-time-ns", &t->sda_fall_ns,
			 t->scl_fall_ns, u);
	i2c_parse_timing(dev, "i2c-sda-hold-time-ns", &t->sda_hold_ns, 0, u);
	i2c_parse_timing(dev, "i2c-digital-filter-width-ns",
			 &t->digital_filter_width_ns, 0, u);
	i2c_parse_timing(dev, "i2c-analog-filter-cutoff-frequency",
			 &t->analog_filter_cutoff_freq_hz, 0, u);
}
```

```text
The function interface for validating whether the I2C rate is valid is as follows:
i2c_dw_validate_speed(dev);
Expanded to:
int i2c_dw_validate_speed(struct dw_i2c_dev *dev)
{
	struct i2c_timings *t = &dev->timings;
	unsigned int i;

	/*
	 * Only standard mode at 100kHz, fast mode at 400kHz,
	 * fast mode plus at 1MHz and high speed mode at 3.4MHz are supported.
	 */
	for (i = 0; i < ARRAY_SIZE(supported_speeds); i++) {
		if (t->bus_freq_hz == supported_speeds[i])
			return 0;
	}

	dev_err(dev->dev,
		"%d Hz is unsupported, only 100kHz, 400kHz, 1MHz and 3.4MHz are supported\n",
		t->bus_freq_hz);

	return -EINVAL;
}
```

Example of modifying the rate: change the `i2cN` node's `clock-frequency` to `<100000>` or `<1000000>`, recompile the kernel/device tree, and flash. If a value other than the four supported rates is entered, the `unsupported` error above will be printed during the probe stage.

### User-space Usage

Usually I2C devices are controlled by kernel drivers, but devices on the bus can also be accessed from user space via the `/dev/i2c-%d` interface. For kernel documentation, see `Documentation/i2c/dev-interface.rst`.

#### Checking Character Device Nodes

```bash
ls /dev/i2c-*
# /dev/i2c-0  /dev/i2c-1  /dev/i2c-2  /dev/i2c-3  /dev/i2c-4  /dev/i2c-5
```

If nodes are missing, you can run `modprobe i2c-dev` and confirm that the corresponding controller in the DTS has `status = "okay"`.

#### Scanning and Reading/Writing with i2c-tools

`i2c-tools` has been cross-compiled and included in the RDK OS rootfs. Common commands:

| Command | Function |
|---|---|
| `i2cdetect` | Lists buses and device addresses on the bus |
| `i2cdump` | Displays slave device registers |
| `i2cget` | Reads the specified register |
| `i2cset` | Writes to the specified register |

<DocScope products="RDK S100">

Onboard bus `0` scan (addresses occupied by drivers are shown as `UU`):

```bash
root@ubuntu:~# i2cdetect -y -r 0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: UU -- -- -- UU -- -- UU -- -- -- UU -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- 44 -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

After stacking Audio Driver HAT REV2, the 40-pin **I2C5** (bus `5`) should show `08`, `40`, and `42`:

```bash
root@ubuntu:~# i2cdetect -y -r 5
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         08 -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: 40 -- 42 -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

Reading example (based on the addresses found in the scan):

```bash
i2cget -y 5 0x08 0x00    # Read ES8156 register 0x00
i2cget -y 5 0x42 0x00    # Read ES7210 register 0x00
```

#### Example Usage

Board-side example script: `/app/40pin_samples/test_i2c.py` (SDK: `hobot-io-samples/debian/app/40pin_samples/test_i2c.py`).

```bash
cd /app/40pin_samples
python3 test_i2c.py
```

Interactive flow: enter the bus number (default `0`) → `i2cdetect` scan → enter a hexadecimal address (`08` or `0x08` is supported) → read 1 byte and print `read value=`.

After stacking the Audio Driver HAT, typical output for bus `5` + address `08`:

```text
Please input I2C BUS num (default 0):5
...
Please input I2C device num(Hex, e.g. 51):08
Read data from device 0x8 on I2C bus 5
read value= b'\x1c'
```

For the full interactive log and wiring instructions, see [I2C Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/05_i2c.md).

</DocScope>

## Debugging

The DesignWare I2C driver provides register and FIFO capture interfaces under debugfs. On the board, `dw_i2c0`~`dw_i2c5` debug directories are visible (taking S100 as an example):

```bash
ls /sys/kernel/debug/ | grep dw_i2c
# dw_i2c0  dw_i2c1  dw_i2c2  dw_i2c3  dw_i2c4  dw_i2c5
```

### Register dump

View I2C register information, taking `i2c-0` as an example:

<DocScope products="RDK S100">

```text
root@ubuntu:/# cat /sys/kernel/debug/dw_i2c0/registers
39420000.i2c registers:
=================================
CON:            0x00000065
SAR:            0x00000055
DATA_CMD:       0x00000800
INTR_STAT:      0x00000000
INTR_MASK:      0x00000000
RX_TL:          0x00000000
TX_TL:          0x00000002
STATUS:         0x00000006
TXFLR:          0x00000000
RXFLR:          0x00000000
SDA_HOLD:       0x0001000c
TX_ABRT:        0x00000000
EN_STATUS:      0x00000000
CLR_RESTA:      0x00000000
PARAM:          0x000303ee
VERSION:        0x3230322a
TYPE:           0x44570140
=================================
```

</DocScope>

<DocScope products="RDK S600">

```text
root@ubuntu:/# cat /sys/kernel/debug/dw_i2c0/registers
34840000.i2c registers:
=================================
CON:            0x00000075
SAR:            0x00000055
DATA_CMD:       0x00000000
INTR_STAT:      0x00000000
INTR_MASK:      0x00000000
RX_TL:          0x00000000
TX_TL:          0x00000010
STATUS:         0x00000006
TXFLR:          0x00000000
RXFLR:          0x00000000
SDA_HOLD:       0x00010019
TX_ABRT:        0x00000000
EN_STATUS:      0x00000000
CLR_RESTA:      0x00000000
PARAM:          0x001f1fee
VERSION:        0x3230342a
TYPE:           0x44570140
=================================
```

</DocScope>

### Real-time transfer dump (reldump_en)

Real-time dump enable interface. You can view real-time I2C transfer data via `dmesg`.

```bash
# Enable
echo 1 > /sys/kernel/debug/dw_i2c0/reldump_en
# Disable
echo 0 > /sys/kernel/debug/dw_i2c0/reldump_en
```

### FIFO history dump (fifodump_en / fifodump)

`fifodump` can dump the recent multiple I2C read/write data. Each channel is configured separately; only master 7-bit address mode is supported.

```bash
# Enable
echo 1 > /sys/kernel/debug/dw_i2c0/fifodump_en
# Disable
echo 0 > /sys/kernel/debug/dw_i2c0/fifodump_en
```

When `fifodump_en` is enabled, after executing an I2C access, print the FIFO history via `cat`:

```bash
i2cdump -f -y 0 0x28          # Trigger an access
cat /sys/kernel/debug/dw_i2c0/fifodump
```

Normal transfer example:

```text
=b[0]-t[1229.799811]-n[2]-me[0]-ce[1]-ae[0x800008]=
m[0]-a[0x28]-f[0x0]:0x84
m[1]-a[0x28]-f[0x1]:0x00
=b[0]-t[1229.799881]-n[2]-me[0]-ce[1]-ae[0x800008]=
m[0]-a[0x28]-f[0x0]:0x85
m[1]-a[0x28]-f[0x1]:0x00
...
```

Field meanings:

| Field | Description |
|---|---|
| `b` | bus number |
| `t` | timestamp |
| `n` | msg numbers |
| `m` | msg label |
| `a` | slave addr |
| `f` | flags; `0` for write, `1` for read |
| `me` | msg_err; `0` for normal transfer, `-EINVAL` for address/length mismatch |
| `ce` | cmd_err; `0` for normal transfer, `DW_IC_ERR_TX_ABRT (0x1)` for transmit abort error |
| `ae` | abort_source |

Abnormal transfer example:

```text
=b[1]-t[32991.050148]-n[2]-me[0]-ce[1]-ae[0x800001]=
m[0]-a[0x10]-f[0x0]:0xfa
m[1]-a[0x10]-f[0x1]:0x13
```

### Address whitelist (whitelist)

```bash
echo 08 40 42 > /sys/kernel/debug/dw_i2c5/whitelist
cat /sys/kernel/debug/dw_i2c5/whitelist
# whitelist: 08 40 42
```

1. Use the `echo` command to set the whitelist, and the `cat` command to print the whitelist.
2. The whitelist supports address filtering for `reldump` and `fifodump`.
3. The default is hexadecimal; entering abnormal data or addresses greater than 128 reports an error; writing `0` disables the whitelist.

## FAQ

### i2cdetect scan results are all --

**Cause**: The peripheral is not powered on, SDA/SCL have no pull-up, pin multiplexing is not switched to I2C, or a bus with no connected devices was scanned.

**Solution**: Confirm the peripheral power supply and the 40-pin DIP switch (I2C5 must be switched to I2C, not UART2); use an oscilloscope/multimeter to confirm that SCL/SDA are high when idle; for expansion scenarios, rescan with `i2cdetect -y -r 5`.

### Scanning finds UU or access reports Remote I/O error

**Cause**: `UU` indicates that the address is already occupied by a kernel driver and cannot be read directly from user space; `Remote I/O error` is commonly caused by an incorrect address, the bus not being ready, or the device not responding.

**Solution**: Addresses shown as `UU` should be debugged through the corresponding kernel driver or debug interface, and must not be force-read with `i2cdev`; for user-space verification, preferentially choose a peripheral bus not occupied by a driver (such as 40-pin I2C5 + HAT); confirm that the entered address matches the scan matrix.

### Cannot find the /dev/i2c-N device node

**Cause**: `i2c-dev` is not loaded, or the controller `status` in the DTS is not `okay`.

**Solution**: Use `ls /sys/class/i2c-dev/` to confirm the adapter; if missing, run `modprobe i2c-dev` and check the device tree.

### Unsupported clock-frequency configured

**Cause**: `clock-frequency` in the DTS is not one of the four rates: 100k / 400k / 1M / 3.4M.

**Solution**: Modify `clock-frequency` as described in the "I2C Speed Configuration" section; check whether `dmesg` shows the `only 100kHz, 400kHz, 1MHz and 3.4MHz are supported` error.

<DocScope products="RDK S100">

### Misuse of I2C4 and I2C5

**Cause**: On the S100 40-pin header, I2C4 (Pin 27/28) connects to onboard RTC/fan, etc., and I2C5 (Pin 3/5) connects to expansion daughter boards; the two have different bus numbers.

**Solution**: Use bus `5` for expansion peripheral examples; onboard devices use bus `4` and are managed by kernel drivers. For details, see [I2C Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/05_i2c.md).

</DocScope>
