---
sidebar_position: 14
title: "RTC Debugging Guide"
description: "Built-in and external RTC drivers, kernel configuration, and device tree, including time read/write and debugging"
---

# RTC Debugging Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

RTC (Real-Time Clock) manages hardware real-time clock devices in the kernel, enabling the system to maintain a time base after power-off. This document describes the drivers, kernel configuration, and device tree of the built-in and external RTCs, as well as time read/write and debugging methods on the driver side.

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams). Suitable for BSP/driver engineers who debug RTC drivers, alarms and interrupts, and device tree configuration, or troubleshoot time anomalies.

**Prerequisites**: RDK OS is flashed and you can log in to the board; you understand the basics of the Linux RTC subsystem and device tree.

**Relationships with Other Modules**: This document only covers RTC drivers and device tree configuration. For system-level clock synchronization (RTC/NTP) configuration, see [Clock and RTC Synchronization](/System_configuration/rtc_ntp).

### Function Description

The RTC keeps time via a 32.768 kHz crystal oscillator, providing time and date recording, alarm interrupts, timed wake-up, time read/write, and low-power operation. An external backup battery maintains timekeeping when the main power is off.

### Hardware Resources

The system has two RTC devices: `rtc0` is the built-in super-rtc, and `rtc1` is the external YSN8130E.

<DocScope products="RDK S100">

| RTC | Type | Address | Device Node | Alarm Interrupt |
|---|---|---|---|---|
| Built-in super-rtc | SoC built-in | 0x2a830000 | `/dev/rtc0` | Supported (SoC internal IRQ) |
| External YSN8130E | I2C | 0x32 (i2c bus 4) | `/dev/rtc1` | Supported (`/INT` forwarded by the MCU via IPC) |

</DocScope>
<DocScope products="RDK S600">

| RTC | Type | Address | Device Node | Alarm Interrupt |
|---|---|---|---|---|
| Built-in super-rtc | SoC built-in | 0x3b420000 | `/dev/rtc0` | Not supported (no alarm interrupt line) |
| External YSN8130E | I2C | 0x32 (i2c bus 8) | `/dev/rtc1` | Supported (`/INT` forwarded by the MCU via IPC) |

</DocScope>

:::note
**Difference between alarm setting and alarm interrupt**: Setting writes the target time into the RTC alarm register; an interrupt is when the RTC asserts an interrupt signal to notify the CPU when the time is reached.

When there is only setting and no interrupt, the alarm time can be written, but the system is not notified when the time is reached. In this case, the system can only poll actively, and cannot use it to wake a sleeping system. The "Alarm Interrupt" column in the table above refers to the latter.
:::

:::note
`/dev/rtc` on both products is a symlink to `rtc1` (external YSN8130E), and the kernel configuration `CONFIG_RTC_HCTOSYS_DEVICE="rtc1"` reads time from the external RTC at system boot. The actual system time is synchronized by NTP.
:::

## Driver Code

```bash
source/hobot-drivers/rtc/rtc-super.c      # Built-in super-rtc driver
source/hobot-drivers/rtc/rtc-ysn8130.c    # External YSN8130E driver (via MCU IPC)
```

The built-in super-rtc is compiled into the kernel via `CONFIG_RTC_HOBOT=y` and registered as `rtc0` at system boot. The external YSN8130E is compiled as a module (`rtc-ysn8130`) attached to the I2C bus.

### Interrupt Chain

The two RTCs have different interrupt mechanisms.

The **built-in super-rtc** interrupt is a SoC internal IRQ (via GIC) and does not involve external pins. Support for this interrupt varies by product:

<DocScope products="RDK S100">

The super-rtc has an alarm interrupt, configured in the device tree as `GIC_SPI 284` (`CPUSYS_SW0_TRIG_INTR_4`); an interrupt can be triggered when the alarm time is reached.

</DocScope>
<DocScope products="RDK S600">

The super-rtc **has no alarm interrupt**. Its hardware only provides a PPS interrupt (`AONSYS_RTC_TRIGGER_PPS_INTR`, used for time synchronization), and no alarm interrupt is configured in the device tree either; after failing to find the alarm IRQ, the driver prints `platform_get_irq error`. Therefore, the alarm time can be set, but no interrupt is triggered when the time is reached.

</DocScope>

The **external YSN8130E** outputs an interrupt signal through the `/INT` pin:

<DocScope products="RDK S100">

`RTC_INT_3V3_N` is connected to the **MCU A13** pin (`CAN3_RX`, AON Domain, configurable as `GPIO_AON[3]`). The MCU side registers the interrupt with GPIO instance 3 (`AON_WAKEUP_GPIO_INTR`):

```text
YSN8130E /INT ──RTC_INT_3V3_N──▶ A13 (CAN3_RX → GPIO_AON[3], AON Domain)
                                      │ AON_WAKEUP_GPIO_INTR
                                      ▼
                                  MCU firmware (GPIO instance 3, Gpio3_ExtIsr)
                                      │ IPC instance 5
                                      ▼
                                  Acore Linux
                                  hb_ipc_open_instance(ins[5])
                                  data_chan_rx_cb() → ysn8130_irq_handler()
```

</DocScope>
<DocScope products="RDK S600">

`RTC_INT_3V3_N` is connected to the **Acore `WAKEUP_IO1_3V3`** pin (S600_SYS). The MCU side registers the interrupt with GPIO instance 4 (`AON_GPIO_INTR`):

```text
YSN8130E /INT ──RTC_INT_3V3_N──▶ WAKEUP_IO1_3V3 (SYS)
                                      │ AON_GPIO_INTR
                                      ▼
                                  MCU firmware (GPIO instance 4, Gpio4_ExtIsr)
                                      │ IPC instance 5
                                      ▼
                                  Acore Linux
                                  hb_ipc_open_instance(ins[5])
                                  data_chan_rx_cb() → ysn8130_irq_handler()
```

</DocScope>

### Kernel Configuration

<DocScope products="RDK S100">
Configuration file path: `source/hobot-drivers/configs/drobot_s100_defconfig`
</DocScope>
<DocScope products="RDK S600">
Configuration file path: `source/hobot-drivers/configs/drobot_s600_defconfig`
</DocScope>

```bash
CONFIG_RTC_CLASS=y                # Linux RTC subsystem
CONFIG_RTC_HCTOSYS_DEVICE="rtc1"  # Synchronize system time from the external RTC at boot
CONFIG_HOBOT_RTC_SET=y            # ACore configures MCU RTC
CONFIG_RTC_HOBOT=y                # Built-in super-rtc driver (Kconfig default y, built-in)
CONFIG_RTC_DRV_YSN8130=m          # External YSN8130E driver (Kconfig default m, module)
```

The first three items are explicitly set in defconfig; the last two are not set in defconfig and take effect via Kconfig defaults (`CONFIG_RTC_HOBOT` is `bool default y`, `CONFIG_RTC_DRV_YSN8130` is `tristate default m`), finally taking effect in the build `.config`.

### Software Architecture

The Linux RTC framework is divided into five layers from top to bottom:

- **User space**: Tools such as `hwclock` and `date`, as well as the `/dev/rtcN` character device, sysfs (`/sys/class/rtc/rtcN`), and procfs (`/proc/driver/rtc`) interfaces.
- **Interface layer**: Manages character devices, sysfs, and procfs attributes.
- **RTC Core**: Responsible for registering and unregistering RTC devices and providing time conversion (`rtc-lib.c`).
- **Driver layer**: Implements the low-level operation functions defined by `rtc_class_ops` (read/set time, read/set alarm, etc.); `rtc-super.c` and `rtc-ysn8130.c` of this driver are located in this layer.
- **Hardware layer**: Built-in super-rtc, external YSN8130E, crystal oscillator, and backup battery.

## Device Tree Configuration

The RTC device tree contains two types of nodes: the built-in super-rtc and the external YSN8130E.

### Built-in super-rtc Node

<DocScope products="RDK S100">

Defined in `source/hobot-drivers/kernel-dts/drobot-s100-soc.dtsi`, with an interrupt line:

```dts
/* drobot-s100-soc.dtsi */
rtc: rtc@aon {
    compatible = "drobot,super-rtc";
    reg = <0x0 0x2a830000 0x0 0x10>;
    regmap-reg = <&rtc_ctrl_reg>;
    interrupt-parent = <&gic>;
    interrupts = <GIC_SPI CPUSYS_SW0_TRIG_INTR_4 CPUSYS_SW0_TRIG_INTR_4_TRIG_TYPE>;
    rtc-as-bin-timer;
    clock-frequency = <32768>;
    status = "okay";
    parity;
    lockstep;
};
```

</DocScope>
<DocScope products="RDK S600">

Defined in `source/hobot-drivers/kernel-dts/drobot-s600-soc.dtsi`, without an alarm interrupt line:

```dts
/* drobot-s600-soc.dtsi */
rtc: rtc@aon {
    compatible = "drobot,super-rtc";
    reg = <0x0 0x3b420000 0x0 0x10>;
    regmap-reg = <&rtc_ctrl_reg>;
    rtc-as-bin-timer;
    clock-frequency = <32768>;
    status = "okay";
    s600;
    parity;
    lockstep;
};
```

The S600 node has no `interrupt-parent` or `interrupts` properties. In hardware, the S600 built-in super-rtc has only a PPS interrupt (`AONSYS_RTC_TRIGGER_PPS_INTR`, used for time synchronization) and no alarm interrupt line, so alarm interrupts are not supported. When the driver loads, it fails to find the alarm IRQ and prints `platform_get_irq error`, which is normal. Alarm interrupt wake-up is implemented by the external YSN8130E via the MCU.

</DocScope>

### External YSN8130E Node

Mounted on the I2C bus at address `0x32`.

<DocScope products="RDK S100">

Defined in `source/hobot-drivers/kernel-dts/rdk-v0p5.dtsi`:

```dts
/* rdk-v0p5.dtsi */
ysn8130@32 {
    compatible = "drobot,ysn8130e";
    reg = <0x32>;
    status = "okay";
    drobot,backup-charge-enable = <0>;
    drobot,bfvsel = <2>;
};
```

</DocScope>
<DocScope products="RDK S600">

Defined in `source/hobot-drivers/kernel-dts/rdk-s600-mcb-v0p2.dts`:

```dts
/* rdk-s600-mcb-v0p2.dts */
ysn8130@32 {
    compatible = "drobot,ysn8130e";
    reg = <0x32>;
    status = "okay";
};
```

:::note
YSN8130E belongs to different buses on S600 board variants: `mcb-v0p1` is on `i2c7`, `mcb-v0p2`/`mcb-v1p0` are on `i2c8`, and `md_pt` is `disabled`. This document takes `mcb-v0p2` (`i2c8`, measured `rtc-ysn8130 8-0032`) as an example.
:::

</DocScope>

## Usage

### Kernel Stage

After the driver loads, the built-in super-rtc is registered as `rtc0` and the external YSN8130E is registered as `rtc1`, which can be confirmed in the loading log.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# dmesg | grep -i rtc
[    0.329924] rtc_super 2a830000.rtc: S100 rtc.
[    0.330183] rtc_super 2a830000.rtc: registered as rtc0
[    0.330451] hobot-pps soc:rtc_sync: Registered IRQ 60 as PPS source
[    3.062493] rtc-ysn8130 4-0032: backup charge: CHGEN=0 (disabled by drobot,backup-charge-enable)
[    3.069051] rtc-ysn8130 4-0032: registered as rtc1
[    3.070464] rtc-ysn8130 4-0032: setting system clock to 2000-01-01T14:51:23 UTC (946738283)
```

`rtc_super` is registered as `rtc0`, and `rtc-ysn8130` (i2c bus 4, address 0x32) is registered as `rtc1`. The last line indicates that the system reads time from the external RTC (rtc1) at boot.

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# dmesg | grep -i rtc
[    0.442190] rtc_super 3b420000.rtc: S600 rtc.
[    0.442195] rtc_super 3b420000.rtc: error -ENXIO: IRQ index 0 not found
[    0.442200] rtc_super 3b420000.rtc: request irq failed
[    0.442342] rtc_super 3b420000.rtc: registered as rtc0
[    0.442647] hobot-pps soc:rtc_sync: Registered IRQ 104 as PPS source
[    3.696897] rtc-ysn8130 8-0032: registered as rtc1
[    3.697327] rtc-ysn8130 8-0032: setting system clock to 2000-01-01T14:22:28 UTC (946736548)
```

`rtc_super` is registered as `rtc0`, and `rtc-ysn8130` (i2c bus 8, address 0x32) is registered as `rtc1`. The initial `IRQ index 0 not found` and `request irq failed` are caused by the driver failing to find the alarm interrupt (IRQ index 0). The S600 built-in super-rtc has only a PPS interrupt (used for time synchronization) and no alarm interrupt line, so alarm interrupts are not supported (see "Device Tree Configuration").

</DocScope>

### User-Space Usage

#### Confirming RTC Devices

After the driver registers, `/dev/rtcN` device nodes appear, and `/dev/rtc` is a symlink to `rtc1`:

```bash
root@ubuntu:~# ls -l /dev/rtc*
lrwxrwxrwx 1 root root      4 Jan  1  2000 /dev/rtc -> rtc1
crw-rw-r-- 1 root misc 252, 0 Aug 26  2025 /dev/rtc0
crw-rw-r-- 1 root misc 252, 1 Jan  1  2000 /dev/rtc1
```

The correspondence between devices and drivers can be confirmed under `/sys/class/rtc/`:

<DocScope products="RDK S100">

```bash
root@ubuntu:~# for r in /sys/class/rtc/rtc*/; do echo "$r -> $(cat $r/name)"; done
/sys/class/rtc/rtc0/ -> rtc_super 2a830000.rtc
/sys/class/rtc/rtc1/ -> rtc-ysn8130 4-0032
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# for r in /sys/class/rtc/rtc*/; do echo "$r -> $(cat $r/name)"; done
/sys/class/rtc/rtc0/ -> rtc_super 3b420000.rtc
/sys/class/rtc/rtc1/ -> rtc-ysn8130 8-0032
```

</DocScope>

#### Reading and Writing RTC Time

Use `hwclock` to read and write RTC time. `hwclock` operates on `/dev/rtc0` (built-in super-rtc) by default; to operate on the external RTC, specify it with `--rtc`.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# hwclock -r                          # Read /dev/rtc0 by default
1970-01-01 11:10:41.195193+08:00
root@ubuntu:~# hwclock --rtc /dev/rtc0 -r          # Built-in super-rtc
1970-01-01 11:10:42.001640+08:00
root@ubuntu:~# hwclock --rtc /dev/rtc1 -r          # External YSN8130E
2000-01-02 02:01:58.733918+08:00
root@ubuntu:~# date                                # System time (NTP synchronized)
Tue Jun 30 19:40:54 CST 2026
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# hwclock -r                          # Read /dev/rtc0 by default
1970-01-01 10:50:58.095597+08:00
root@drobot:~# hwclock --rtc /dev/rtc0 -r          # Built-in super-rtc
1970-01-01 10:50:59.001208+08:00
root@drobot:~# hwclock --rtc /dev/rtc1 -r          # External YSN8130E
2000-01-02 01:13:14.449040+08:00
root@drobot:~# date                                # System time (NTP synchronized)
Tue Jun 16 17:53:00 CST 2026
```

</DocScope>

:::note
`hwclock` operates on `/dev/rtc0` by default, not `rtc1`, to which the `/dev/rtc` link points. To operate on the external RTC, you must explicitly add `--rtc /dev/rtc1`. RTC time and system time are independent of each other; system time is synchronized by NTP.
:::

#### Viewing RTC Status

`/proc/driver/rtc` provides the current RTC time, alarm, and interrupt status:

```bash
root@ubuntu:~# cat /proc/driver/rtc
rtc_time        : 18:01:59
rtc_date        : 2000-01-01
alrm_time       : 00:00:00
alrm_date       : 2000-01-02
alarm_IRQ       : no
alrm_pending    : no
update IRQ enabled      : no
periodic IRQ enabled    : no
periodic IRQ frequency  : 1
max user IRQ frequency  : 1
24hr            : yes

RTC-YSN8130 registers
Extension Register: WADA=1, TE=0, USEL=0
Flag Register: VLF=0, AF=0, TF=0, UF=0
Control Register0: AIE=0, TIE=0, UIE=0, STOP=0, TEST=0
```

The trailing `RTC-YSN8130 registers` is the extended register status of the external YSN8130E, output additionally by the YSN8130 driver.

### User-Space Programming Interface

RTC is a character device; user-space programs operate on `/dev/rtcN` via `open` + `ioctl`. Common `ioctl` commands are as follows:

| `ioctl` Command | Function | Corresponding Function Example |
|---|---|---|
| `RTC_RD_TIME` | Read RTC time | `read_rtc_time` |
| `RTC_SET_TIME` | Set RTC time | `set_rtc_time` |
| `RTC_ALM_READ` | Read alarm | `alm_read_rtc` |
| `RTC_ALM_SET` | Set alarm | `alm_set_rtc` |
| `RTC_AIE_ON` | Enable alarm interrupt | `alm_rtc_enable` |
| `RTC_AIE_OFF` | Disable alarm interrupt | `alm_rtc_disable` |

Example of setting the time:

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <linux/rtc.h>

int set_rtc_time(int fd, struct rtc_time rtc_tm)
{
    int ret;
    ret = ioctl(fd, RTC_SET_TIME, &rtc_tm);
    if (ret < 0) {
        printf("set rtc time failed!\n");
        return -1;
    }
    return 0;
}
```

For the complete test case, see the source file `source/kernel/tools/testing/selftests/rtc/rtctest.c`; you can refer to its implementation framework and trim it as needed.

## Debugging

### Viewing Driver Load Status

```bash
dmesg | grep -i rtc
```

Normally, you should see `rtc_super ... registered as rtc0` and `rtc-ysn8130 ... registered as rtc1`. If the external RTC is not registered, check the I2C bus and the `status` of the `ysn8130@32` node in the device tree.

### Viewing Device-to-Driver Correspondence

```bash
for r in /sys/class/rtc/rtc*/; do echo "$r -> $(cat $r/name)"; done
```

`rtc0` corresponds to `rtc_super` (built-in), and `rtc1` corresponds to `rtc-ysn8130` (external).

### Confirming the Main RTC Device

```bash
ls -l /dev/rtc                          # View the /dev/rtc link target
cat /sys/class/rtc/rtc1/hctosys         # 1 means system time is synchronized from this RTC
```

On both products, `/dev/rtc` links to `rtc1`, and `CONFIG_RTC_HCTOSYS_DEVICE="rtc1"`; the `hctosys` property of `rtc1` is 1, and the system reads time from the external RTC at boot.

## FAQ

### Why Cannot a Second-Level Alarm Be Set

**Cause**: This is a **hardware limitation of the external YSN8130E (rtc1)**. Its alarm registers are `ALMIN` (minute, `0x17`), `ALHOUR` (hour, `0x18`), and `ALWDAY` (weekday/day, `0x19`); there is no second-level alarm register, and the minimum unit is minutes.

<DocScope products="RDK S100">

**Solution**: For a second-level alarm, use the built-in super-rtc (`rtc0`). It writes a `time64` second count, supports second-level precision, and has an interrupt line, so it can trigger an alarm interrupt.

</DocScope>
<DocScope products="RDK S600">

**Solution**: A second-level alarm can be written to the built-in super-rtc (`rtc0`, `time64` second-level precision), but it has no alarm interrupt line and cannot trigger an alarm interrupt. When alarm interrupt wake-up is needed, use the external YSN8130E (alarm precision is minute-level) via the MCU.

</DocScope>

### How to Disable RTC Interrupts

**Cause**: The alarm interrupt (`alarm_IRQ`) remains enabled after triggering and continues to generate interrupts.

**Solution**: Use `ioctl(fd, RTC_AIE_OFF, 0)` to disable the alarm interrupt, or clear the interrupt configuration of the corresponding RTC node and the MCU in the device tree.

### RTC Linked by `/dev/rtc` Differs from the One `hwclock` Reads by Default

**Cause**: `/dev/rtc` links to `rtc1` (external), but `hwclock` operates on `/dev/rtc0` (built-in) by default.

**Solution**: To operate on the external RTC, explicitly add `--rtc /dev/rtc1`; or confirm the device to operate on and choose the corresponding node.
