---
sidebar_position: 2
title: "UART Driver Debugging Guide"
description: "UART Driver Debugging Guide"
---

# UART Driver Debugging Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

UART (Universal Asynchronous Receiver/Transmitter) is the basic serial communication peripheral on RDK development boards. This driver is implemented based on the DesignWare 8250 framework and supports DMA transfer and hardware flow control.

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — BSP/driver engineers who need to modify kernel drivers or device trees, or debug board-level serial ports.

**Prerequisites**: RDK OS has been flashed and the board can be logged in; familiarity with Linux device trees (DTS) and pinctrl basics; if you need to perform serial loopback or transmit/receive self-testing, prepare jumper wires or a USB-to-TTL module.

**Relationships with Other Modules**: This driver is the underlying implementation of the user-space serial read/write application [3.1.1 Expansion Pin Usage](../../03_Demos/01_peripheral/01_40pin/01_s100/01_40pin_define.md); the board-level entry for the debug console uart0 is in [2.16 Debug Serial](../../02_System_configuration/16_debug_serial.md); for kernel and U-Boot option configuration, see [5.4.1 Configuring U-Boot and Kernel Option Parameters](./01_uboot_kernel_config.md).

### Hardware Resources

<DocScope products="RDK S100">

The RDK S100 development board has 4 UARTs (uart0~uart3). uart0 serves as the debug console and does not enable DMA; its baud rate (115200/921600) is controlled by the Bootstrap pin. The other 3 UARTs are used for data transmission and support software-configured baud rates (commonly 921600).

By default, the device tree configures DMA channels only for `uart1`; the remaining channels use interrupt mode. You can add the `dmas` property in the device tree to enable DMA when needed. For hardware flow control, only `uart0` defines RTS/CTS pins.

</DocScope>

<DocScope products="RDK S600">

The RDK S600 development board has 8 UARTs (uart0~uart7). uart0 serves as the debug console and does not enable DMA; the other 7 UARTs are used for data transmission and support software-configured baud rates (commonly 921600).

By default, the device tree configures DMA channels only for `uart4`; the remaining channels use interrupt mode. You can add the `dmas` property in the device tree to enable DMA when needed. For hardware flow control, `uart0` and `uart1` define RTS/CTS pins.

</DocScope>


## Driver Code

```bash
source/kernel/drivers/tty/serial/8250/8250_dw.c     # Designware UART driver
source/kernel/drivers/tty/serial/8250/8250_port.c   # 8250 port operations
source/kernel/drivers/tty/serial/8250/8250_core.c   # 8250 driver core
source/hobot-drivers/serial/8250_pdma.c             # PDMA transfer implementation
```

### Kernel Configuration

<DocScope products="RDK S100">
Configuration file path: `source/hobot-drivers/configs/drobot_s100_defconfig`
</DocScope>
<DocScope products="RDK S600">
Configuration file path: `source/hobot-drivers/configs/drobot_s600_defconfig`
</DocScope>

```bash
CONFIG_SERIAL_8250=y            # 8250 driver configuration
CONFIG_SERIAL_8250_CONSOLE=y    # 8250 console driver configuration
CONFIG_SERIAL_8250_DW=y         # Enable Designware-specific features
```

## Device Tree Configuration

UART controllers are defined in the SoC-level device tree (`drobot-*-soc.dtsi`), which describes hardware resources such as register base addresses, interrupt numbers, and clocks, and binds pin multiplexing and DMA channels. The board-level device tree enables or disables a serial port by overriding the `status` property.

<DocScope products="RDK S100">

```dts
/* source/hobot-drivers/kernel-dts/drobot-s100-soc.dtsi */
uart1: uart@394A0000 {
    power-domains = <&scmi_smc_pd PD_IDX_LSPERI_TOP>;
    compatible = "snps,dw-apb-uart";
    reg = <0x0 0x394A0000 0x0 0x10000>;
    reg-shift = <2>;
    reg-io-width = <4>;
    interrupts = <GIC_SPI PERISYS_UART0_INTR PERISYS_UART0_INTR_TRIG_TYPE>;
    clock-frequency = <200000000>;
    pinctrl-names = "default";
    pinctrl-0 = <&peri_uart0>;
    dmas = <&pdma0 0>, <&pdma0 1>;
    dma-names = "rx", "tx";
    status = "okay";
    period_num = <64>;
    buf_len = <65536>;
    time_out = <4000>;
};
```

</DocScope>
<DocScope products="RDK S600">

```dts
/* source/hobot-drivers/kernel-dts/drobot-s600-soc.dtsi */
uart4: uart@3484E000 {
    // power-domains = <&scmi_smc_pd PD_IDX_LSPERI_TOP>;
    compatible = "snps,dw-apb-uart";
    reg-shift = <2>;
    reg-io-width = <4>;
    reg = <0x0 0x3484E000 0x0 0x1000>;
    interrupts = <GIC_SPI HSISYS_UART4_INTR IRQ_TYPE_LEVEL_HIGH>;
    clock-frequency = <500000000>;
    pinctrl-names = "default";
    pinctrl-0 = <&hsi_uart4_txd_pcm2_bclk &hsi_uart4_rxd_pcm2_fsync>;
    dmas = <&pdma0 8>, <&pdma0 9>;
    dma-names = "rx", "tx";
    status = "disabled";
};
```

</DocScope>

The meaning of each property is as follows:

| Property                      | Description                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| `compatible`                  | Driver match identifier; `snps,dw-apb-uart` corresponds to the DesignWare 8250 driver |
| `reg`                         | Register base address and length                             |
| `reg-shift` / `reg-io-width`  | Register addressing mode: addresses are shifted left by 2 bits (4-byte alignment), access width is 4 bytes |
| `interrupts`                  | Interrupt number                                             |
| `clock-frequency`             | Input clock frequency                                        |
| `power-domains`               | Power domain to which it belongs; powers down with that domain during system sleep |
| `pinctrl-names` / `pinctrl-0` | Pin multiplexing configuration; `pinctrl-0` specifies the pins used by the serial port |
| `dmas` / `dma-names`          | DMA transmit/receive channel binding; falls back to interrupt mode if not configured |
| `status`                      | `okay` enables, `disabled` disables; can be overridden by the board-level device tree |

<DocScope products="RDK S100">

The `uart1` node on S100 additionally configures the following PDMA transmit/receive parameters:

| Property | Description |
|---|---|
| `period_num` | Number of DMA buffer segments, which determines the interrupt frequency |
| `buf_len` | DMA receive buffer size (bytes) |
| `time_out` | DMA FIFO timeout (microseconds) |

:::note
These three are custom properties defined by the BSP for UART PDMA transfer, not standard Linux 8250 properties (defined in `source/hobot-drivers/serial/8250_pdma.c`).
:::

</DocScope>

:::tip
Generally, you only need to modify `status` in the **board-level device tree** to enable or disable a serial port, and add `dmas` as needed to enable DMA. The other properties are provided by the SoC-level device tree and usually do not need to be changed.
:::

### Enabling DMA for a Serial Port

By default, serial ports use interrupt-mode transfer. When the data volume is large, DMA can reduce CPU usage. By default, the device tree configures DMA channels only for `uart1` (S100) / `uart4` (S600). To enable DMA for other serial ports, add the `dmas` and `dma-names` properties to the corresponding node.

In `&pdma0 N`, `N` is the PDMA **channel number** (handshake) and cannot be specified arbitrarily. The binding relationship between peripherals and channel numbers is defined in the channel table of `drobot-*-pdma.dtsi`, where each channel declares its peripheral via `dev_name`.

PDMA allocates channels in pairs according to peripheral order (even for rx, odd for tx). The channel numbers used by UART are:

```text
rx channel number = physical UART number × 2
tx channel number = physical UART number × 2 + 1
```

<DocScope products="RDK S100">

The channel numbers corresponding to each serial port node on S100 are as follows:

| Device Tree Node | Physical UART | rx Channel Number | tx Channel Number |
|---|---|---|---|
| `uart0` | UART1 | 2 | 3 |
| `uart1` | UART0 | 0 | 1 |
| `uart2` | UART2 | 4 | 5 |
| `uart3` | UART3 | 6 | 7 |

For example, to enable DMA for `uart2`:

```dts
&uart2 {
    dmas = <&pdma0 4>, <&pdma0 5>;
    dma-names = "rx", "tx";
};
```

:::warning
The numbering of the `uart0` and `uart1` nodes is offset from the physical UART numbering (see the explanation in "Kernel Stage"), so their channel numbers are swapped accordingly. Confirm against the table above before configuring.
:::

</DocScope>

<DocScope products="RDK S600">

The channel numbers corresponding to each serial port node on S600 are as follows:

| Device Tree Node | Physical UART | rx Channel Number | tx Channel Number |
|---|---|---|---|
| `uart0` | UART2 | 4 | 5 |
| `uart1` | UART0 | 0 | 1 |
| `uart2` | UART1 | 2 | 3 |
| `uart3` | UART3 | 6 | 7 |
| `uart4` | UART4 | 8 | 9 |
| `uart5` | UART5 | 10 | 11 |
| `uart6` | UART6 | 12 | 13 |
| `uart7` | UART7 | 14 | 15 |

For example, to enable DMA for `uart6`:

```dts
&uart6 {
    dmas = <&pdma0 12>, <&pdma0 13>;
    dma-names = "rx", "tx";
};
```

:::warning
The numbering of the three nodes `uart0`~`uart2` is offset from the physical UART numbering (see the explanation in "Kernel Stage"), so their channel numbers are swapped accordingly. Confirm against the table above before configuring.
:::

</DocScope>

## Functional Usage

### U-Boot Stage

During the U-Boot stage, serial ports are used for early debug output. The following parameters can be adjusted via environment variables.

#### Baud Rate

**Default**: `CONFIG_BAUDRATE = 921600` (same on S100/S600). This value also serves as the default value of the `baudrate` environment variable.

**Runtime modification** (`setenv` modifies the environment variable in memory, and the change is lost after reboot):

```text
Hobot$ setenv baudrate 115200
## Switch baudrate to 115200 bps and press ENTER ...
```

:::warning
After execution, the hardware baud rate switches immediately. At this point, you need to **switch the terminal to the same baud rate and press Enter**; otherwise, subsequent input will become garbled due to the baud rate mismatch.
:::

**Permanent**: after setting, execute `saveenv` to save the environment variable to the storage medium:

```text
Hobot$ setenv baudrate 115200
Hobot$ saveenv
Saving Environment to SCSI... Writing to SCSI(0)...done
OK
```

If `saveenv` is not executed, the baud rate reverts to 921600 after reboot.

#### Kernel Log Level

`loglevel` is an independent U-Boot environment variable (default `1`); at boot, `board_bootargs_setup()` appends it to the kernel `bootargs`. Therefore, set this variable instead of directly changing `bootargs` (the latter will be overwritten):

```text
Hobot$ setenv loglevel 7
```

The values are consistent with the kernel `console_loglevel`: `0` outputs only emergency messages; larger values output more detailed information; `7` outputs all debug information.

#### earlycon

U-Boot passes it to the kernel via `CONFIG_BOOTARGS`, for serial log output during early kernel boot.

<DocScope products="RDK S100">

```bash
CONFIG_BOOTARGS="earlycon=uart8250,mmio32,0x394B0000 no_console_suspend ..."
```

Here, `0x394B0000` is the register base address of uart0.

</DocScope>

<DocScope products="RDK S600">

```bash
CONFIG_BOOTARGS="earlycon=uart8250,mmio32,0x3484C000 no_console_suspend ..."
```

Here, `0x3484C000` is the register base address of uart0.

</DocScope>

### Kernel Stage

During kernel boot, U-Boot specifies the console serial port via the `console` environment variable and appends it to the kernel command line. If `console` is not set, it defaults to `ttyS0,<波特率>n8`.

The kernel pre-creates device nodes according to `CONFIG_SERIAL_8250_NR_UARTS` (`/dev/ttySx`, 4 on S100, 8 on S600), but only controllers with `status = "okay"` are actually registered and usable. Therefore, the number of device nodes is not equal to the number of available serial ports:

```bash
dmesg | grep tty
```

<DocScope products="RDK S600">

```text
[    0.357801] 3484c000.uart0: ttyS0 at MMIO 0x3484c000 (irq = 74, base_baud = 31250000) is a 16550A
[    0.358768] 34850000.uart:  ttyS6 at MMIO 0x34850000 (irq = 75, base_baud = 31250000) is a 16550A
[    0.359106] 34851000.uart:  ttyS7 at MMIO 0x34851000 (irq = 76, base_baud = 31250000) is a 16550A
```

S600 has 8 nodes in `/dev/`, `ttyS0`~`ttyS7`, but the log above shows that only 3 controllers are registered successfully:

| Device Node | Device Tree Node | Physical UART | Description |
|---|---|---|---|
| `/dev/ttyS0` | `uart0` | UART2 | Debug console |
| `/dev/ttyS6` | `uart6` | UART6 | MAIN-domain serial port exposed on J18 |
| `/dev/ttyS7` | `uart7` | UART7 | MAIN-domain serial port exposed on J18 |

The controllers corresponding to the remaining nodes (`ttyS1`~`ttyS5`) are `disabled` in the device tree and are not registered.

:::note
For the three nodes `uart0`~`uart2` on S600, the numbering is offset from the physical UART numbering: `uart0` corresponds to physical UART2, `uart1` corresponds to physical UART0, and `uart2` corresponds to physical UART1. `uart3` and above match the physical UART numbering.
:::

</DocScope>

<DocScope products="RDK S100">

```text
[    0.599162] 394b0000.uart0: ttyS0 at MMIO 0x394b0000 (irq = 71, base_baud = 12500000) is a 16550A
[    0.599684] 394a0000.uart:  ttyS1 at MMIO 0x394a0000 (irq = 72, base_baud = 12500000) is a 16550A
[    0.600105] 394c0000.uart:  ttyS2 at MMIO 0x394c0000 (irq = 73, base_baud = 12500000) is a 16550A
```

S100 has 4 nodes in `/dev/`, `ttyS0`~`ttyS3`, but the log above shows that only 3 controllers are registered successfully:

| Device Node | Device Tree Node | Physical UART | Description |
|---|---|---|---|
| `/dev/ttyS0` | `uart0` | UART1 | Debug console |
| `/dev/ttyS1` | `uart1` | UART0 | Enabled, with DMA configured |
| `/dev/ttyS2` | `uart2` | UART2 | Enabled, corresponding to UART2 exposed on the 40-pin header |

The controller corresponding to the remaining node (`ttyS3`) is `disabled` in the device tree and is not registered.

:::note
For the two nodes `uart0` and `uart1` on S100, the numbering is offset from the physical UART numbering: the `uart0` node corresponds to physical UART1, and the `uart1` node corresponds to physical UART0. The interrupt numbers and pinctrl pins of these two nodes are also swapped accordingly. `uart2` and `uart3` match the physical UART numbering.
:::

</DocScope>

:::tip
The `MMIO` in the log is the register base address of the serial port, corresponding to the `reg` property in the device tree; `base_baud` is the base baud rate, equal to `clock-frequency / 16`.

To determine whether a `/dev/ttySx` is actually usable, check `/proc/tty/driver/serial`: `uart:16550A` indicates that the controller is registered, and `uart:unknown` indicates that it is not enabled.

To view the complete boot parameters in the kernel command line, execute:

```bash
cat /proc/cmdline
```
:::

### User-space Usage

User space operates serial ports through `/dev/ttySx` device nodes. Common transmit/receive methods include `stty` (configuration), `echo` (transmit), and `cat` (receive).

<DocScope products="RDK S100">

The 40-pin header exposes `uart2`, which corresponds to `/dev/ttyS2`. The following uses this node as an example.

:::warning
`/dev/ttyS1` is occupied by the Bluetooth module (Cypress CYW55560A1, with the firmware download tool `mbt` resident), so it cannot be used for general serial port testing. Use `/dev/ttyS2` for testing.
:::

#### Viewing and Configuring the Serial Port

```bash
# View current configuration (baud rate, data bits, parity, flow control, etc.)
stty -F /dev/ttyS2 -a

# Configure to 921600 8N1 (8 data bits, no parity, 1 stop bit)
stty -F /dev/ttyS2 speed 921600 cs8 -cstopb -parenb
```

#### Loopback Test

Short-circuit TXD and RXD of UART2 on the 40-pin header. Data written will be sent out via TXD and received back via RXD, which can be used to verify whether serial transmit/receive works properly.

:::warning
The kernel TTY layer enables local echo by default (termios `ECHO`). After writing to the same serial port, reading will return an echo copy, so **you cannot determine from this whether serial transmit/receive is working properly**. Disable local echo before performing a loopback test:
:::

```bash
# Disable local echo
stty -F /dev/ttyS2 -echo

# Send data
echo "test" > /dev/ttyS2

# Receive data (press Ctrl+C to exit)
cat /dev/ttyS2
```

If TXD and RXD are properly short-circuited, `cat` will output `test`; if there is no output, the short circuit is not effective or the serial port configuration is incorrect.

</DocScope>

<DocScope products="RDK S600">

J18 exposes `uart6`/`uart7`, which correspond to `/dev/ttyS6` and `/dev/ttyS7`. The following uses `/dev/ttyS6` as an example.

#### Viewing and Configuring the Serial Port

```bash
# View current configuration (baud rate, data bits, parity, flow control, etc.)
stty -F /dev/ttyS6 -a

# Configure to 921600 8N1 (8 data bits, no parity, 1 stop bit)
stty -F /dev/ttyS6 speed 921600 cs8 -cstopb -parenb
```

#### Loopback Test

Short-circuit TXD and RXD of the corresponding serial port on J18. Data written will be sent out via TXD and received back via RXD, which can be used to verify whether serial transmit/receive works properly.

:::warning
The kernel TTY layer enables local echo by default (termios `ECHO`). After writing to the same serial port, reading will return an echo copy, so **you cannot determine from this whether serial transmit/receive is working properly**. Disable local echo before performing a loopback test:
:::

```bash
# Disable local echo
stty -F /dev/ttyS6 -echo

# Send data
echo "test" > /dev/ttyS6

# Receive data (press Ctrl+C to exit)
cat /dev/ttyS6
```

If TXD and RXD are properly short-circuited, `cat` will output `test`; if there is no output, the short circuit is not effective or the serial port configuration is incorrect.

</DocScope>

## Debugging

### Viewing Serial Port Status

```bash
cat /proc/tty/driver/serial
```

This file is provided by the kernel `serial_core` and is used to view the register base addresses, interrupt numbers, and transmit/receive statistics of each serial port.

<DocScope products="RDK S100">

```text
0: uart:16550A mmio:0x394B0000 irq:71 tx:841 rx:0 RTS|CTS|DTR|DSR|CD
1: uart:16550A mmio:0x394A0000 irq:72 tx:32 rx:0 RTS|DTR|DSR|CD
2: uart:16550A mmio:0x394C0000 irq:73 tx:0 rx:0 CTS|DSR|CD
3: uart:unknown port:00000000 irq:0
```

On S100, `ttyS0`~`ttyS2` are registered (`uart:16550A`), and `ttyS3` is not enabled (`uart:unknown`).

</DocScope>

<DocScope products="RDK S600">

```text
0: uart:16550A mmio:0x3484C000 irq:74 tx:852 rx:63 RTS|CTS|DTR|DSR|CD
1: uart:unknown port:00000000 irq:0
2: uart:unknown port:00000000 irq:0
3: uart:unknown port:00000000 irq:0
4: uart:unknown port:00000000 irq:0
5: uart:unknown port:00000000 irq:0
6: uart:16550A mmio:0x34850000 irq:75 tx:0 rx:0 CTS|DSR|CD
7: uart:16550A mmio:0x34851000 irq:76 tx:0 rx:0 CTS|DSR|CD
```

On S600, `ttyS0`, `ttyS6`, and `ttyS7` are registered (`uart:16550A`), and the rest are `uart:unknown`.

</DocScope>

The meaning of each field is as follows:

| Field | Description |
|---|---|
| `mmio` | Register base address, corresponding to `reg` in the device tree |
| `irq` | Interrupt number |
| `tx` / `rx` | Cumulative number of bytes transmitted/received |
| `fe` / `pe` / `oe` | Frame error / parity error / overrun error counts (not displayed when there are no errors) |
| `brk` | Count of break signals received |
| `bo` | Receive buffer overrun count; a value greater than 0 indicates that the application is not reading in time |
| `RTS` / `DTR` | Current state of **output** signals |
| `CTS` / `DSR` / `CD` / `RI` | Current state of **input** signals |

:::note
Statistical fields such as `tx`/`rx` are displayed only with root permission; `uart:unknown` indicates that no controller is registered for that channel, and `port:00000000` is a placeholder value when uninitialized.
:::

### Checking Whether a Serial Port Is Occupied

A serial port can be opened by only one process at a time. Before reading or writing, it is recommended to confirm first whether it is occupied.

<DocScope products="RDK S100">

```bash
lsof /dev/ttyS1
```

`lsof` first outputs several WARNINGs about `fuse.gvfsd-fuse` and `fuse.portal`. These are caused by mount point permissions in the desktop environment and do not affect the result. Sample output:

```text
lsof: WARNING: can't stat() fuse.gvfsd-fuse file system /run/user/1000/gvfs
      Output information may be incomplete.
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
mbt     5868 root    3u   CHR   4,65      0t0  150 /dev/ttyS1
```

In the example above, `mbt` is the Bluetooth firmware download process, which permanently occupies `/dev/ttyS1` (see the explanation in the "User-space Usage" section).

</DocScope>

<DocScope products="RDK S600">

```bash
lsof /dev/ttyS6
```

`lsof` first outputs several WARNINGs about `fuse.gvfsd-fuse` and `fuse.portal`. These are caused by mount point permissions in the desktop environment and do not affect the result. Sample output:

```text
lsof: WARNING: can't stat() fuse.gvfsd-fuse file system /run/user/1000/gvfs
      Output information may be incomplete.
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
cat     6744 root    3r   CHR   4,70      0t0  111 /dev/ttyS6
```

</DocScope>

In the output, the `COMMAND` column is the name of the process occupying the serial port, and `PID` is the process ID. After confirming that it is no longer needed, you can terminate the process and continue.

### Viewing Kernel Logs

Driver loading, baud rate settings, and DMA channel request results are all output to the kernel log:

```bash
dmesg | grep -i tty
```

If the DMA request fails, `failed to request DMA` is printed, and the channel falls back to interrupt mode.

### Enabling Driver Dynamic Debugging

The kernel has enabled `CONFIG_DYNAMIC_DEBUG` and `CONFIG_DEBUG_FS`. You can use debugfs to enable the debug logs inside `8250_pdma.c` on demand.

First, view the existing debug points in the file and their current status:

```bash
grep 8250_pdma /sys/kernel/debug/dynamic_debug/control
```

```text
../hobot-drivers/serial/8250_pdma.c:470 [8250_pdma]serial8250_release_dma =_ "dma channels released\n"
../hobot-drivers/serial/8250_pdma.c:398 [8250_pdma]serial8250_request_dma =_ "got both dma channels\n"
../hobot-drivers/serial/8250_pdma.c:108 [8250_pdma]__dma_rx_complete =_ "index:%d byte:%d max:%d\n"
../hobot-drivers/serial/8250_pdma.c:98 [8250_pdma]__dma_rx_complete =_ "Get new lli index:%d!\n"
```

The `=_` on each line indicates that the debug point is currently disabled; after being enabled, it becomes `=p`.

```bash
# Enable all debug logs in 8250_pdma.c
echo 'file 8250_pdma.c +p' > /sys/kernel/debug/dynamic_debug/control

# Disable
echo 'file 8250_pdma.c -p' > /sys/kernel/debug/dynamic_debug/control
```

After enabling, perform serial transmit/receive on `/dev/ttyS2` (for example, run `echo`), and the kernel log will print DMA channel request and descriptor usage information.

## Precautions

<DocScope products="RDK S100">

- In the RDK S100 hardware design, the 40PIN GPIO uses TI TXS series level shift chips to convert 1.8V IO to 3.3V IO.
- To ensure signal quality and reliability, the communication peer should avoid using another level shift chip. If multi-stage conversion is required, pay attention to the actual hardware signal quality.

</DocScope>
<DocScope products="RDK S600">

- In the RDK S600 hardware design, only UART6 and UART7 are exposed via expansion pin headers, and TI TXB series level shift chips are used to convert 1.8V IO to 3.3V IO. **Due to hardware limitations on the RDK S600 V0P1 development board, UART6 and UART7 cannot be used**.

</DocScope>

## FAQ

### Abnormal serial communication data or poor signal quality

**Cause**: The 40PIN GPIO on both RDK S100/S600 passes through TI TXS/TXB series level shift chips to convert 1.8V IO to 3.3V IO. If the communication peer performs another level of level conversion, it will introduce signal distortion and affect communication quality and reliability.

**Solution**: Avoid adding another level shift chip on the communication peer; if multi-stage conversion is required, pay attention to line signal quality (edges, amplitude) in actual testing.

<DocScope products="RDK S600">

### Unable to perform serial read/write testing on nodes such as /dev/ttyS1

**Cause**: The controllers corresponding to `/dev/ttyS1`~`/dev/ttyS5` on S600 are `disabled` in the device tree and are not registered, so data cannot be transmitted or received.

**Solution**: First use `cat /proc/tty/driver/serial` to confirm which channels are registered (`uart:16550A`), then use registered nodes for testing (S600 can use `ttyS0`, `ttyS6`, `ttyS7`).

</DocScope>
