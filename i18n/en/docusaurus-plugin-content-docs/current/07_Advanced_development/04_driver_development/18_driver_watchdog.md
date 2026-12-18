---
sidebar_position: 15
title: "Watchdog"
description: "Watchdog"
---

# Watchdog

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```


<DocScope products="RDK S100">

## Watchdog Overview

  Watchdog supports window mode and normal mode. In normal mode, the watchdog must be fed before the timer counts down to 0. In window mode, feeding is required within the window period. The window period is between the first timeout and the second timeout. An interrupt signal can be configured to be generated at the first timeout. If the watchdog is not fed within the window period or is fed outside the window period, a watchdog reset signal is sent to the MCU, which controls the reset.
  The SoC includes 13 watchdogs, distributed as follows: Acore has 6, MCU has 3, VDSP has 1, BPU has 2, and HSM has 1. The specific usage of the Acore Watchdogs is shown in the table below:

<table>
  <tbody>
    <tr>
      <td>Watchdog0</td>
      <td>Reserved for customers</td>
    </tr>
    <tr>
    <td>Watchdog1</td>
      <td>Monitors Acore IRQ response timeout, with a timeout of 161ms</td>
    </tr>
    <tr>
      <td>Watchdog2</td>
      <td>Monitors Acore Kthread response timeout, with a timeout of 5162ms</td>
    </tr>
    <tr>
      <td>Watchdog3</td>
      <td>Reserved for customers</td>
    </tr>
    <tr>
      <td>Watchdog4</td>
      <td>Reserved for customers</td>
    </tr>
    <tr>
      <td>Watchdog5</td>
      <td>Reserved for customers</td>
    </tr>
  </tbody>
</table>
</DocScope>
<DocScope products="RDK S600">

## Watchdog Overview

  Watchdog supports window mode and normal mode. In normal mode, the watchdog must be fed before the timer counts down to 0. In window mode, feeding is required within the window period. The window period is between the first timeout and the second timeout. An interrupt signal can be configured to be generated at the first timeout. If the watchdog is not fed within the window period or is fed outside the window period, a watchdog reset signal is sent to the MCU, which controls the reset.
  The SoC includes 18 watchdogs, distributed as follows: Acore has 2, MCU has 5, VDSP has 2, BPU has 8, and HSM has 1. The specific usage of the Acore Watchdogs is shown in the table below:
<table>
  <tbody>
    <tr>
      <td>Watchdog0</td>
      <td>Monitors Acore IRQ response timeout, with a timeout of 161ms</td>
    </tr>
    <tr>
      <td>Watchdog1</td>
      <td>Monitors Acore Kthread response timeout, with a timeout of 5162ms</td>
    </tr>
  </tbody>
</table>
</DocScope>

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — BSP/driver engineers who need to configure watchdog timeouts/window mode, monitoring solutions, or troubleshoot abnormal resets.

**Prerequisites**: RDK OS is flashed and you can log in to the board; basic knowledge of the Linux watchdog subsystem.

**Relationships with Other Modules**: This driver is the low-level implementation of system reliability monitoring (HardLockup/SoftLockup) and the abnormal reset mechanism. For related configuration, see [Configure U-Boot and Kernel](./01_uboot_kernel_config.md).

## Features

The window watchdog is a special type of watchdog commonly used in functional safety products.

  - A window means that, if window mode is enabled, the original mechanism of reporting a reset signal after a single timeout changes.

  - Before the first timeout is the forbidden zone, where feeding the watchdog is not allowed; otherwise, a reset signal is reported.

  - Between the first and second timeouts is the allowed zone, where feeding the watchdog is permitted; if the watchdog is not fed before the timeout, a reset signal is reported.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/image-rdk_s100_wdt_window.png" alt="Features diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Driver Code

The driver code for the Watchdog module is located in `source/hobot-drivers/watchdog/`:

```bash
source/hobot-drivers/watchdog/hb_wdt.c                      # Main watchdog driver file
source/hobot-drivers/watchdog/hb_wdt.h                      # Driver data structures and state macros
source/hobot-drivers/watchdog/hb_dw_wdt_hw.h                # DesignWare watchdog hardware registers and mode definitions
source/hobot-drivers/watchdog/Kconfig                       # Watchdog driver Kconfig
source/hobot-drivers/watchdog/Makefile                      # Watchdog driver Makefile
source/hobot-drivers/include/uapi/linux/hobot_watchdog.h   # User-space ioctl interface header file
```

### Kernel Configuration

The watchdog driver-related Kconfig options and their default values are shown in the table below:

| CONFIG Macro | Description | Default Value |
| --- | --- | --- |
| `CONFIG_HB_WATCHDOG` | Hobot watchdog main driver | `y` |
| `CONFIG_HB_WATCHDOG_MODULE` | Whether loading as a module is supported | `m` |
| `CONFIG_HB_DW_WATCHDOG` | Synopsys DesignWare watchdog hardware layer | `y` |
| `CONFIG_HB_WATCHDOG_MON` | Watchdog health monitoring (HardLockup/SoftLockup) | `y` |
| `CONFIG_HB_WATCHDOG_IRQ_MON` | IRQ response monitoring | `y` |
| `CONFIG_HB_WATCHDOG_KTHREAD_MON` | Kthread response monitoring | `y` |
| `CONFIG_HB_WDT_PANIC` | Watchdog triggers panic (resets by default) | `n` |
| `CONFIG_HB_WDT_SUPPORT_HOT_PLUG` | Supports monitoring in CPU hot-plug scenarios | `n` |

The module build artifact is `hobot_watchdog.ko` (`obj-$(CONFIG_HB_WATCHDOG_MODULE) += hobot_watchdog.o` and `hobot_watchdog-objs += hb_wdt.o` in the Makefile).

<DocScope products="RDK S100">

## Device Tree Configuration

Add the hardware information description of the watchdog to the device tree (location: source/hobot-drivers/kernel-dts/drobot-s100-soc.dtsi)
```dts
  watchdog1: wdt@30110000 {
          status = "okay";
          ranges;
          #address-cells = <2>;
          #size-cells = <2>;
          compatible = "snps,hb_wdt";
          reg = <0x0 0x30110000 0x0 0x1000>;  //the register address of the hardware
          interrupt-parent = <&gic>;
          interrupts = <GIC_SPI CPUSYS_CLUSTER_MP4_WWDT_WDT_INTR_1 IRQ_TYPE_LEVEL_HIGH>,
          <GIC_SPI CPUSYS_CLUSTER_MP4_WWDT_SYS_RST_INTR_1 IRQ_TYPE_EDGE_RISING>;
          clocks = <&scmi_smc_clk CLK_IDX_TOP_CPU0_TIMER_WDT>;
          resets = <&smc_reset RST_IDX_IP_CPU0_WWDT_PAUSE1>,
                          <&smc_reset RST_IDX_IP_CPU0_WWDT_1>;
          snps,mode = "sw";
          usage = "irq_mon";
          timeout = <161>;         //  timeout 161ms
          moduleid-ofst = <5>;
          wdt_tee_regmap {
                  compatible = "syscon";
                  services = <&tee_regmap>;
                  reg = <0x0 0x300A0000 0x0 0x10000>;
          };
  };
```
</DocScope>
<DocScope products="RDK S600">

## Device Tree Configuration

Add the hardware information description of the watchdog to the device tree (location: source/hobot-drivers/kernel-dts/drobot-s600-soc.dtsi)
```dts
  watchdog0: wdt@32260000 {
          status = "okay";
          ranges;
          #address-cells = <2>;
          #size-cells = <2>;
          compatible = "snps,hb_wdt";
          reg = <0x0 0x32260000 0x0 0x1000>;
          interrupt-parent = <&gic>;
          interrupts = <GIC_SPI CPUSYS_MP2_CLUSTER_MP2_WWDT_WDT_INTR_0 IRQ_TYPE_LEVEL_HIGH>,
          <GIC_SPI CPUSYS_MP2_CLUSTER_MP2_WWDT_SYS_RST_INTR_0 IRQ_TYPE_EDGE_RISING>;
          clocks = <&clk_26m>;
          resets = <&smc_reset RST_IDX_WWDT_PAUSE_MP2_0>,
              <&smc_reset RST_IDX_WWDT_SOFT_RESET_MP2_0>;
          snps,mode = "sw";
          usage = "irq_mon";
          timeout = <161>;
          moduleid-ofst = <5>;
          wdt_tee_regmap {
            compatible = "syscon";
            services = <&tee_regmap>;
            reg = <0x0 0x32220000 0x0 0x10000>;
          };
		};
```
</DocScope>

## Usage

### Watchdog Timeout

When a Watchdog timeout monitoring the Acore occurs, an interrupt is triggered and sent to the MCU0 side. A task on the MCU triggers an Acore restart, and the task waits for 5s to allow the Acore side to complete stack dumping.
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/image-rdk_s100_wdt_timeout.png" alt="Watchdog Timeout diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

<DocScope products="RDK S100">

Currently, WDT1 is used to monitor kernel interrupt-disabled timeouts, and WDT2 is used to monitor kernel threads. The remaining WDT0, WDT3, WDT4, and WDT5 all support operating the Watchdog from user space through the ioctl interface, as described below.
</DocScope>
<DocScope products="RDK S600">
Currently, WDT0 is used to monitor kernel interrupt-disabled timeouts, and WDT1 is used to monitor kernel threads.
</DocScope>

### User-Space Usage

#### hb_wdt_ioctl.h Description

Before using the `ioctl` interface described in this document in a user-space program, you need to prepare the header file `hb_wdt_ioctl.h` yourself. In the header file:

- **`WDT_MAGIC_NUM`**: Takes the character **`'W'`** as its value, used to mark that "the following group of `ioctl` commands is for the watchdog". Different peripherals/drivers use different markers, so the kernel does not confuse commands for other devices with those for the watchdog (you do not need to change this value; just keep it consistent with the driver).
- **`HB_WDT_START`, `HB_WDT_RESTART`, etc.**: Specific command numbers distinguished under the `'W'` marker, corresponding to the subsections below.

The above definitions must remain consistent with the kernel watchdog character device driver.

:::tip

The SDK already provides a canonical header file `hobot-drivers/include/uapi/linux/hobot_watchdog.h`, which defines macros such as `WDT_MAGIC_NUM` and `HB_WDT_START` through `HB_WDT_PROCEED`, consistent with the content below. You can directly use `#include <linux/hobot_watchdog.h>`, or save its content as `hb_wdt_ioctl.h`.

:::

**File Content**

You can save the following content as `hb_wdt_ioctl.h`:

```c
#ifndef DRIVERS_WATCHDOG_HB_WDT_IOCTL_H_
#define DRIVERS_WATCHDOG_HB_WDT_IOCTL_H_

#define WDT_MAGIC_NUM 'W'  /**< ioctl magic num*/
#define HB_WDT_START					_IO(WDT_MAGIC_NUM, 1)  /**< ioctl cmd to start*/
#define HB_WDT_STOP						_IO(WDT_MAGIC_NUM, 2)  /**< ioctl cmd to stop*/
#define HB_WDT_RESTART					_IO(WDT_MAGIC_NUM, 3)  /**< ioctl cmd to restart*/
#define HB_WDT_GETSTATUS			    _IO(WDT_MAGIC_NUM, 4)  /**< ioctl cmd to get status*/
#define HB_WDT_SETTIMEOUT				_IO(WDT_MAGIC_NUM, 5)  /**< ioctl cmd to set timeout*/
#define HB_WDT_GETTIMEOUT				_IO(WDT_MAGIC_NUM, 6)  /**< ioctl cmd to get timeout*/
#define HB_WDT_GETTIMELEFT				_IO(WDT_MAGIC_NUM, 7)  /**< ioctl cmd to get timeleft*/
#define HB_WDT_SETMODE			        _IO(WDT_MAGIC_NUM, 8)  /**< ioctl cmd to set mode*/
#define HB_WDT_GETMODE			        _IO(WDT_MAGIC_NUM, 9)  /**< ioctl cmd to get mode*/
#define HB_WDT_PAUSE        			_IO(WDT_MAGIC_NUM, 10)  /**< ioctl cmd to pause*/
#define HB_WDT_PROCEED          		_IO(WDT_MAGIC_NUM, 11)  /**< ioctl cmd to proceed*/

#endif
```

**Usage**

- In Linux user space, `_IO` is defined in `<sys/ioctl.h>`. If the compiler indicates that `_IO` is undefined, add `#include <sys/ioctl.h>` before including `hb_wdt_ioctl.h`, or place this include inside `hb_wdt_ioctl.h` before `#define WDT_MAGIC_NUM`.
- After successfully calling `open` on the watchdog character device and obtaining a valid file descriptor `fd`, include `hb_wdt_ioctl.h` and call `ioctl(fd, HB_WDT_xxx, &flags)` as described in each subsection below.
- If the `ioctl` command numbers change on the driver side, you must synchronously update the macro definitions in this header file.

```c
#include <sys/ioctl.h>
#include "hb_wdt_ioctl.h"

/* fd is the opened file descriptor of the watchdog character device */
int flags = 0;
ret = ioctl(fd, HB_WDT_START, &flags);
```

#### HB_WDT_START
```c
int flags = 0;
ret = ioctl(fd, HB_WDT_START, &flags);
```

  Function Description:
  - Start the watchdog

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_START: ioctl macro for WDT START
  - [IN/OUT] flags: Reserved parameter; pass 0

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_STOP
```c
int flags = 0;
ret = ioctl(fd, HB_WDT_STOP, &flags);
```

  Function Description:
  - Stop the watchdog

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_STOP: ioctl macro for WDT STOP
  - [IN/OUT] flags: Reserved parameter; pass 0

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_RESTART
```c
int flags = 0;
ret = ioctl(fd, HB_WDT_RESTART, &flags);
```
  Function Description:
  - Feed the watchdog

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_RESTART: ioctl macro for WDT RESTART
  - [IN/OUT] flags: Reserved parameter; pass 0

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_PAUSE
```c
int flags = 0;
ret = ioctl(fd, HB_WDT_PAUSE, &flags);
```
  Function Description:
  - Pause the watchdog

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_PAUSE: ioctl macro for WDT PAUSE
  - [IN/OUT] flags: Reserved parameter; pass 0

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_PROCEED
```c
int flags = 0;
ret = ioctl(fd, HB_WDT_PROCEED, &flags);
```
  Function Description:
  - Resume the watchdog after it has been paused

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_PROCEED: ioctl macro for WDT PROCEED
  - [IN/OUT] flags: Reserved parameter; pass 0

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_SETTIMEOUT
```c
int flags = 50;// Input: timeout value in milliseconds (e.g., 50)
ret = ioctl(fd, HB_WDT_SETTIMEOUT, &flags);
```
  Function Description:
  - Set the watchdog timeout in milliseconds

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_SETTIMEOUT: ioctl macro for WDT SETTIMEOUT
  - [IN] flags: Timeout value to set, in milliseconds

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_GETTIMEOUT
```c
int flags = 0;
ret = ioctl(fd, HB_WDT_GETTIMEOUT, &flags);
```
  Function Description:
  - Get the watchdog timeout in milliseconds

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_GETTIMEOUT: ioctl macro for WDT GETTIMEOUT
  - [OUT] flags: Retrieved watchdog timeout value, in milliseconds

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_GETTIMELEFT
```c
int flags = 0;
ret = ioctl(fd, HB_WDT_GETTIMELEFT, &flags);
```
  Function Description:
  - Get the remaining timeout of the current watchdog feeding cycle in milliseconds

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_GETTIMELEFT: ioctl macro for WDT GETTIMELEFT
  - [OUT] flags: Retrieved remaining timeout of the current watchdog feeding cycle, in milliseconds

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_SETMODE
```c
int flags = 34;
ret = ioctl(fd, HB_WDT_SETMODE, &flags);
```
  Function Description:
  - Set the watchdog mode

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_SETMODE: ioctl macro for WDT SETMODE
  - [IN] flags: Watchdog mode to set. 34 indicates window watchdog mode with a first timeout interrupt, 2 indicates window watchdog mode without a first timeout interrupt, and 0 indicates normal watchdog mode

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_GETMODE
```c
int flags = 0;
ret = ioctl(fd, HB_WDT_GETMODE, &flags);
```
  Function Description:
  - Get the watchdog mode

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_GETMODE: ioctl macro for WDT GETMODE
  - [OUT] flags: Retrieved watchdog mode. 34 indicates window watchdog mode with a first timeout interrupt, 2 indicates window watchdog mode without a first timeout interrupt, and 0 indicates normal watchdog mode

  Return Value:
  - 0: Success
  - Less than 0: Failure

#### HB_WDT_GETSTATUS
```c
int flags = 0;
ret = ioctl(fd, HB_WDT_GETSTATUS, &flags);
```
  Function Description:
  - Get the watchdog status

  Parameter Description:
  - [IN] fd: WDT file descriptor
  - [IN] HB_WDT_GETSTATUS: ioctl macro for WDT GETSTATUS
  - [OUT] flags: Retrieved watchdog status, where bit0 = 1 indicates the Watchdog is enabled and bit0 = 0 indicates it is disabled; bit1 = 1 indicates the Watchdog is paused and bit1 = 0 indicates it is not paused; bit2 = 1 indicates nowayout is set for the Watchdog and bit2 = 0 indicates nowayout is not set

  Return Value:
  - 0: Success
  - Less than 0: Failure

### Monitoring Solutions
<DocScope products="RDK S100">

#### HardLockup Monitoring
  HardLockup monitoring is implemented based on the Watchdog module, using Watchdog1 configured in window mode, with the monitoring logic implemented in the driver. When the system is running normally, the monitoring logic is as shown in the figure below:
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/image-rdk_s100_wdt_hardlockup.png" alt="HardLockup monitoring diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

  1. Initialize the Watchdog hardware.

  2. Start the Watchdog timer.

  3. When the first timeout arrives, an interrupt is generated and the Watchdog restarts counting. After a core responds to the interrupt, it sends IPIs to the other cores and records a bitmap of the CPUs currently online. Whenever a core receives the IPI interrupt or goes offline, the corresponding bit in the bitmap is cleared. When the entire bitmap is empty, the monitoring task for this cycle is complete and feeding the watchdog is allowed.

  4. After feeding, the Watchdog restarts counting for the next cycle.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/image-rdk_s100_wdt_irq.png" alt="HardLockup monitoring diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

  1. Initialize the Watchdog hardware.

  2. Start the Watchdog timer.

  3. When the first timeout arrives, an interrupt is generated and the Watchdog restarts counting. After a core responds to the interrupt, it sends IPIs to the other cores. If the CPU bitmap is not empty, some cores cannot respond to IRQ interrupts normally, and feeding the watchdog is not allowed.

  4. The Watchdog counter continues to decrement. When the second timeout arrives, two interrupts are generated: one is sent to the Acore GIC interrupt, where a stack dump is performed, and the other is a watchdog reset interrupt sent to the MCU, which controls the reset. After receiving the watchdog reset interrupt corresponding to a bark for the first time, the MCU refreshes the watchdog timeout to 2581ms to reserve time for the Acore to dump the stack. When the watchdog reset interrupt corresponding to a bark is triggered again, a reset is performed.

#### SoftLockup Monitoring

  SoftLockup monitoring is implemented based on the Watchdog module, using Watchdog2 configured in window mode, with the monitoring logic implemented in the driver. The overall monitoring concept is consistent with HardLockup monitoring.

  1. Initialize the Watchdog hardware.

  2. Initialize the per-CPU Watchdog monitoring Kthread threads, that is, each CPU runs a Watchdog monitoring Kthread thread.

  3. Start the Watchdog timer.

  4. When the first timeout arrives, an interrupt is generated and the Watchdog restarts counting. After a core responds to the interrupt, it sets a flag. When the Watchdog monitoring Kthread running on that core detects that the flag is set, it clears its own bit in the CPU bitmap and sends IPIs to the other cores to make them execute the same logic, recording a bitmap of the CPUs currently online. Whenever a core receives the IPI and executes this logic or goes offline, the corresponding bit in the bitmap is cleared. When the entire bitmap is empty, the monitoring task for this cycle is complete and feeding the watchdog is allowed.

  5. If the CPU bitmap is still not empty before the second timeout, when the second timeout arrives, two interrupts are generated: one is sent to the Acore GIC interrupt, where a stack dump is performed, and the other is a watchdog reset interrupt sent to the MCU, which controls the reset. After receiving the watchdog reset interrupt corresponding to a bark for the first time, the MCU refreshes the watchdog timeout to 2581ms to reserve time for the Acore to dump the stack. When the watchdog reset interrupt corresponding to a bark is triggered again, a reset is performed.
</DocScope>
<DocScope products="RDK S600">

#### HardLockup Monitoring
  HardLockup monitoring is implemented based on the Watchdog module, using Watchdog0 configured in window mode, with the monitoring logic implemented in the driver. When the system is running normally, the monitoring logic is as shown in the figure below:
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/image-rdk_s100_wdt_hardlockup.png" alt="HardLockup monitoring diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

  1. Initialize the Watchdog hardware.

  2. Start the Watchdog timer.

  3. When the first timeout arrives, an interrupt is generated and the Watchdog restarts counting. After a core responds to the interrupt, it sends IPIs to the other cores and records a bitmap of the CPUs currently online. Whenever a core receives the IPI interrupt or goes offline, the corresponding bit in the bitmap is cleared. When the entire bitmap is empty, the monitoring task for this cycle is complete and feeding the watchdog is allowed.

  4. After feeding, the Watchdog restarts counting for the next cycle.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/image-rdk_s100_wdt_irq.png" alt="HardLockup monitoring diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

  1. Initialize the Watchdog hardware.

  2. Start the Watchdog timer.

  3. When the first timeout arrives, an interrupt is generated and the Watchdog restarts counting. After a core responds to the interrupt, it sends IPIs to the other cores. If the CPU bitmap is not empty, some cores cannot respond to IRQ interrupts normally, and feeding the watchdog is not allowed.

  4. The Watchdog counter continues to decrement. When the second timeout arrives, two interrupts are generated: one is sent to the Acore GIC interrupt, where a stack dump is performed, and the other is a watchdog reset interrupt sent to the MCU, which controls the reset. After receiving the watchdog reset interrupt corresponding to a bark for the first time, the MCU refreshes the watchdog timeout to 2581ms to reserve time for the Acore to dump the stack. When the watchdog reset interrupt corresponding to a bark is triggered again, a reset is performed.

#### SoftLockup Monitoring

  SoftLockup monitoring is implemented based on the Watchdog module, using Watchdog1 configured in window mode, with the monitoring logic implemented in the driver. The overall monitoring concept is consistent with HardLockup monitoring.

  1. Initialize the Watchdog hardware.

  2. Initialize the per-CPU Watchdog monitoring Kthread threads, that is, each CPU runs a Watchdog monitoring Kthread thread.

  3. Start the Watchdog timer.

  4. When the first timeout arrives, an interrupt is generated and the Watchdog restarts counting. After a core responds to the interrupt, it sets a flag. When the Watchdog monitoring Kthread running on that core detects that the flag is set, it clears its own bit in the CPU bitmap and sends IPIs to the other cores to make them execute the same logic, recording a bitmap of the CPUs currently online. Whenever a core receives the IPI and executes this logic or goes offline, the corresponding bit in the bitmap is cleared. When the entire bitmap is empty, the monitoring task for this cycle is complete and feeding the watchdog is allowed.

  5. If the CPU bitmap is still not empty before the second timeout, when the second timeout arrives, two interrupts are generated: one is sent to the Acore GIC interrupt, where a stack dump is performed, and the other is a watchdog reset interrupt sent to the MCU, which controls the reset. After receiving the watchdog reset interrupt corresponding to a bark for the first time, the MCU refreshes the watchdog timeout to 2581ms to reserve time for the Acore to dump the stack. When the watchdog reset interrupt corresponding to a bark is triggered again, a reset is performed.
</DocScope>

<DocScope products="RDK S100">

## Debugging

### Viewing Character Devices and sysfs

After the driver is loaded, each watchdog node creates a character device `/dev/watchdogX` (X is 0-5). sysfs attributes are located under the **platform device** directory (not in `/sys/class/watchdog/`), with a path like `/sys/devices/platform/soc/<addr>.wdt/`:

```text
$ ls /dev/watchdog*
/dev/watchdog0  /dev/watchdog1  /dev/watchdog2  /dev/watchdog3  /dev/watchdog4  /dev/watchdog5

$ ls /sys/devices/platform/soc/30100000.wdt/
clk_rate  mode  nowayout  pause_count  status  timeleft  timeout  tops  usage
```

Meanings of the sysfs attributes:

| Attribute | Description | Example value measured on watchdog0 |
| --- | --- | --- |
| `status` | Watchdog enabled/paused status | `watchdog disabled` / `watchdog paused` |
| `usage` | Usage marker | `no used watchdog` (default) / `irq monitor watchdog` / `kthread monitor watchdog` |
| `mode` | Current mode | `SW_RESET_INT` (0x22) |
| `timeout` | Currently effective timeout (ms, discrete level value) | `20648` |
| `timeleft` | Remaining time in the current cycle (ms) | `165191` |
| `nowayout` | nowayout flag | `0` |
| `pause_count` | Number of pauses | `1` |
| `clk_rate` | Watchdog clock frequency (Hz) | `26000000` |
| `tops` | Hardware-supported discrete timeout level table (ms) | `5 10 20 40 80 161 322 645 1290 2581 5162 10324 20648 41297 82595 165191` |

Monitoring watchdog status comparison (measured on the board):

| Device | usage | timeout | status |
| --- | --- | --- | --- |
| watchdog0 | no used watchdog | 20648 | watchdog disabled / paused |
| watchdog1 | irq monitor watchdog | 161 | watchdog enabled / running |
| watchdog2 | kthread monitor watchdog | 5162 | watchdog enabled / running |
| watchdog3-5 | no used watchdog | 20648 | watchdog disabled / paused |

### Viewing proc Debug Nodes

Each watchdog provides monitoring statistics at `/proc/driver/watchdog/watchdogX/stat`:

```text
$ cat /proc/driver/watchdog/watchdog1/stat
internal irq: 115422
watchdog touched: 115422
```

- `internal irq`: Cumulative number of times the watchdog first timeout interrupt has been triggered;
- `watchdog touched`: Cumulative number of watchdog feed (kick) operations.

:::note
In the example above, the specific values of `internal irq` and `watchdog touched` increase as system uptime grows and are only examples measured on the board.
:::

### Viewing dmesg Boot Logs

```text
$ dmesg | grep watchdog
[    3.092344] hb_wdt watchdog0: wdt mode sw 34
[    3.092432] hb_wdt watchdog0: probe init ok, timeout 20648 mode 0x22
[    3.092643] hb_wdt watchdog1: wdt mode sw 34
[    3.092793] hb_wdt watchdog1: probe init ok, timeout 161 mode 0x22
[    3.092981] hb_wdt watchdog2: wdt mode sw 34
[    3.093481] hb_wdt watchdog2: probe init ok, timeout 5162 mode 0x22
[    3.093725] hb_wdt watchdog3: wdt mode sw 34
[    3.093815] hb_wdt watchdog3: probe init ok, timeout 20648 mode 0x22
[    3.094287] hb_wdt watchdog4: wdt mode sw 34
[    3.094395] hb_wdt watchdog4: probe init ok, timeout 20648 mode 0x22
[    3.094788] hb_wdt watchdog5: wdt mode sw 34
[    3.095118] hb_wdt watchdog5: probe init ok, timeout 20648 mode 0x22
```

In the log, `wdt mode sw 34` indicates that the device tree property `snps,mode = "sw"` is parsed as decimal 34 (that is, `SW_RESET_INT`, 0x22), and `mode 0x22` is the value actually written to the hardware.

</DocScope>

<DocScope products="RDK S600">

## Debugging

### Viewing Character Devices and sysfs

After the driver is loaded, each watchdog node creates a character device `/dev/watchdogX` (X is 0-1). sysfs attributes are located under the **platform device** directory (not in `/sys/class/watchdog/`), with a path like `/sys/devices/platform/soc/<addr>.wdt/`:

```text
$ ls /dev/watchdog*
/dev/watchdog0  /dev/watchdog1

$ ls /sys/devices/platform/soc/32260000.wdt/
clk_rate  mode  nowayout  pause_count  status  timeleft  timeout  tops  usage
```

Meanings of the sysfs attributes:

| Attribute | Description | Example value measured on watchdog0 |
| --- | --- | --- |
| `status` | Watchdog enabled/paused status | `watchdog enabled` / `watchdog running` |
| `usage` | Usage marker | `irq monitor watchdog` / `kthread monitor watchdog` |
| `mode` | Current mode | `SW_RESET_INT` (0x22) |
| `timeout` | Currently effective timeout (ms, discrete level value) | `161` |
| `timeleft` | Remaining time in the current cycle (ms) | `59` |
| `nowayout` | nowayout flag | `0` |
| `pause_count` | Number of pauses | `0` |
| `clk_rate` | Watchdog clock frequency (Hz) | `26000000` |
| `tops` | Hardware-supported discrete timeout level table (ms) | `5 10 20 40 80 161 322 645 1290 2581 5162 10324 20648 41297 82595 165191` |

Monitoring watchdog status comparison (measured on the board):

| Device | usage | timeout | status |
| --- | --- | --- | --- |
| watchdog0 | irq monitor watchdog | 161 | watchdog enabled / running |
| watchdog1 | kthread monitor watchdog | 5162 | watchdog enabled / running |

### Viewing proc Debug Nodes

Each watchdog provides monitoring statistics at `/proc/driver/watchdog/watchdogX/stat`:

```text
$ cat /proc/driver/watchdog/watchdog0/stat
internal irq: 707
watchdog touched: 707

$ cat /proc/driver/watchdog/watchdog1/stat
internal irq: 22
watchdog touched: 22
```

- `internal irq`: Cumulative number of times the watchdog first timeout interrupt has been triggered;
- `watchdog touched`: Cumulative number of watchdog feed (kick) operations.

:::note
In the example above, the specific values of `internal irq` and `watchdog touched` increase as system uptime grows and are only examples measured on the board.
:::

### Viewing dmesg Boot Logs

```text
$ dmesg | grep 'hb_wdt watchdog'
[    2.377447] hb_wdt watchdog0: wdt mode sw 34
[    2.377571] hb_wdt watchdog0: probe init ok, timeout 161 mode 0x22
[    2.378064] hb_wdt watchdog1: wdt mode sw 34
[    2.378742] hb_wdt watchdog1: probe init ok, timeout 5162 mode 0x22
```

In the log, `wdt mode sw 34` indicates that the device tree property `snps,mode = "sw"` is parsed as decimal 34 (that is, `SW_RESET_INT`, 0x22), and `mode 0x22` is the value actually written to the hardware.

</DocScope>

## Important Notes

  1. The reset method for watchdog feed timeout is determined by the watchdog reset register configuration. Currently, the reset is reported by the watchdog reset interrupt to the MCU driver software for handling.
  2. Feeding the watchdog outside the window period directly causes a bark.

## FAQ

### System Restarts Abnormally, Suspected Watchdog Reset

**Cause**: In normal mode, the watchdog is not fed within the timeout, or in window mode, the watchdog is fed outside the window period (feeding outside the window period directly causes a bark and reset).

**Solution**: Check the feeding program timing and confirm that feeding occurs within the window period; the reset method is determined by the watchdog reset register configuration.

### HardLockup/SoftLockup Monitoring Triggers a Reset

**Cause**: The CPU does not respond to interrupts for a long time (HardLockup) or a soft lockup (SoftLockup) occurs.

**Solution**: Check the kernel log to locate the non-responsive location and the long interrupt-disabled location, and adjust the monitoring policy with reference to "Watchdog Monitoring Solutions".
