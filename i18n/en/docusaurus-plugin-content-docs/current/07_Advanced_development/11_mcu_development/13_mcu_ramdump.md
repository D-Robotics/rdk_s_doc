---
sidebar_position: 13
title: "MCU Ramdump Feature"
description: "Saving mechanism, retrieval methods, and addr2line-based location of MCU0/MCU1 crash dumps"
---

# MCU Ramdump Feature

:::warning
Currently, the crash dumps of MCU0 and MCU1 share the same block of memory. If MCU0 and MCU1 encounter exceptions **at the same time**, the information saved by the MCU ramdump feature is unavailable.
:::

## Overview

This document describes the MCU ramdump feature, including the crash dump saving mechanism, retrieval methods, and how to locate exception code using `addr2line` together with an ELF file.

- **Positioning**: Explains the saving mechanism and shared memory convention for MCU0/MCU1 crash dumps, how to retrieve the dump through A-core sysfs nodes and the MCU shell (`crashdump`, `dumpmem`), how to recover MCU1 after an exception, and the meaning of exception dump fields and how to locate code with `addr2line`.
- **Target audience**: R&D and test engineers who need to locate MCU0/MCU1 firmware exceptions (data abort, undefined, prefetch, etc.), and advanced customization developers who need to customize exception dump handling.
- **Prerequisites**: MCU firmware compiled and loaded; see [MCU Quick Start Guide](01_basic_information.md) and [MCU System Description](02_MCU_build_system.md). You can log in to the A-core (SSH or debug serial port) and enter the MCU shell; analyzing the dump requires a symbolic MCU ELF and `addr2line` (binutils).
- **Relationship with other modules**: The crash dump is saved by the MCU at the exception entry. On the A-core, the `source/hobot-drivers/mcu_ramdump` driver provides a sysfs node for reading it. The dump triggered by an MCU0 panic is archived by `hobot-log` as described in [Log User Guide](../03_system_software/03_log_introduction.md) to `/log`; MCU1 exception recovery relies on the A-core remoteproc. For MCU1 development and compilation, see [MCU1 Development Guide](03_FreeRTOS_development.md) and [MCU System Description](02_MCU_build_system.md).

## Implementation Principles

The MCU ramdump consists of three parts: dump saving, MCU-side reading, and A-core-side reading. The corresponding source locations are as follows:

| Stage | Source Location | Description |
|------|----------|------|
| Dump saving | `mcu/Target/Target_<SOC>/Target-hobot-lite-freertos{,-mcu1}/target/OsAssembly/gcc/startup.s` (`Os_SaveCrashDump0`) | Exception entry. Saves R0-R12, SP/LR, PC, CPSR/SPSR, SP/LR/SPSR for each mode (USR/FIQ/IRQ/ABT/UND), IFSR/AIFSR/DFSR/ADFSR/IFAR/DFAR, as well as the 0x200-byte user stack and 0x80-byte exception stack |
| MCU-side reading | `mcu/Service/CrashDebug/src/hb_CrashDump.c` | `Exception_Shell()` prints the exception type and determines subsequent actions; `crashdump_proc()` provides the shell view command |
| A-core-side reading | `source/hobot-drivers/mcu_ramdump/mcu_ramdump.c` | Platform driver `drobotic,mcu-crash`, providing the `crash` sysfs node; `CONFIG_MCU_RAMDUMP` is enabled by default (`source/hobot-drivers/configs/drobot_s600_defconfig`) |

## Exception Handling Flow

When the MCU enters an exception, it preserves the dump information in a global variable that can be read by the A-core or through the MCU shell.

If MCU0 encounters an exception, the system restarts. During the restart flow, the system checks the reboot reason. If the reboot reason is determined to be `mpanic`, the system ensures that the memory region corresponding to the global variable that stores the MCU crash dump is not zeroed out. After the system restarts, you can read the ramdump data and use it to analyze the cause of the exception.

The exception handling flow is shown below:

```mermaid
flowchart TD
    A[Exception occurs] --> B[Enter exception handling]
    B --> C[Save registers]
    C --> D["Jump to the C implementation for exception handling<br/>Print PC/LR and other register addresses"]
    D -->|"MCU1"| E["Enter shell mode<br/>Other tasks/ISRs do not run"]
    D -->|"MCU0"| F["Restart system<br/>Dump exception log information to the /log partition"]
```

The exception handling flows for MCU0 and MCU1 are basically similar; the only difference is that MCU0 restarts the system after handling the exception.

The exception type numbers and names recorded in the dump information are as follows (from `hb_CrashDump.c` (`ExceptionName[]`)):

| Number | Name |
|------|------|
| 0 | `Reset` |
| 1 | `UnexpectedException0` |
| 2 | `Os_SVChandler0` |
| 3 | `UnexpectedMemory` |
| 4 | `UnexpectedMemory` |
| 5 | `Os_Trap0` |

## Restarting MCU1 After an Exception

MCU1 enters the shell after an exception. At this point, you can stop and restart MCU1 through the A-core remoteproc control mechanism. Example commands:

```shell
  # Stop running
  echo stop > /sys/class/remoteproc/remoteproc_mcu1/state
  # Start
  echo start > /sys/class/remoteproc/remoteproc_mcu1/state
```

## Obtaining MCU Exception Information

- On the A-core, you can read the dump information recorded when MCU1 encounters an exception through the sysfs node. The corresponding sysfs node is as follows:

  ```shell
    cat /sys/devices/platform/soc/soc:mcu_crash/crash
  ```

- You can also view the dump information in the MCU shell. Common commands are as follows:

  | Command | Description |
  |------|------|
  | `crashdump` | Prints the crash dump memory address, `R14`/`R14_USR`, `R0` before and after the exception, and `IFSR`/`AIFSR`/`DFSR`/`ADFSR`/`IFAR`/`DFAR` |
  | `dumpmem <addr> <width> <len>` | Prints the specified memory in hexadecimal: `<addr>` is the start address, `<width>` is the access width (only `1`, `2`, and `4` bytes are supported), and `<len>` is the number of elements to print. Each line outputs 16 bytes |

  Example:

  ```shell
    # Print the dump information (including the crash dump memory address)
    crashdump

    # Starting from the dump start address, print 64 elements with a 4-byte width
    dumpmem [addr] 4 64
  ```

- If MCU0 encounters an exception and the system restarts, checking the reboot reason shows `mpanic`; the dump information is dumped to the `/log` partition so that historical logs can be tracked to analyze the issue. The log dump directory naming format is `SuperSoC_Mdump-<count>-<time>`. \
  Here, `<count>` indicates the restart count of the system. `<time>` indicates the time, in the format `年_月_日_时_分_秒` (year_month_day_hour_minute_second), for example: `SuperSoC_Mdump-0010-2025_08_13_20_25_11`

- To confirm the reboot reason for this restart, run:

  ```shell
    cat /sys/kernel/debug/reboot_reason/reboot_reason
  ```

  The third field of the output is the reboot reason (such as `poweroff`, `kreboot`, or `mpanic`). If it is `mpanic`, the current dump was triggered by an MCU0 panic.

- When the MCU encounters a data abort, undefined, or prefetch exception, the dump information can be dumped to help analyze the issue.

## Exception Dump Analysis

The following describes the recorded exception information using a data abort as an example:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu_ramdump_exception.png" alt="Exception Dump Analysis Screenshot" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The meaning of each item is as follows:

- Arrow 1 indicates the access address when a data access exception occurs. As shown in the figure above, the exception occurred when attempting to access data at address 0x1.

- Arrow 2 indicates the exception status data, which generally does not need attention.

- Arrow 3 indicates the type of exception that occurred.

- Arrow 4 indicates the location of the instruction that caused the exception. Using this address together with ELF parsing, you can locate the exact code location where the exception occurred. Example:

  ```shell
    addr2line -e S100_MCU_DEBUG.elf 0xcab3fa1
  ```
  If addr2line is not installed on the system, you can install it with the following commands:

  ```shell
    sudo apt update
    sudo apt install binutils -y
  ```

  :::info
  MCU0 is a closed-source implementation. The source package does not provide MCU0 business code or a symbolic ELF, so `addr2line` may not be able to resolve MCU0 addresses. MCU1 source is open, and you can use a symbolic ELF built by yourself to resolve addresses.
  :::

- Arrow 5 indicates the value of the CPU CPSR register when the exception occurred.

- Arrow 6 indicates the address information where the crash dump was recorded when the exception occurred. You can enter `dumpmem [addr] 4 64` in the MCU shell to read the registers and stack information saved in the crash dump, or [obtain the registers and stack information from the A-core via sysfs](#obtaining-mcu-exception-information).

## FAQ

### `addr2line` command not found

**Cause**: The system does not have the binutils package installed, which contains `addr2line`.

**Solution**: Install binutils and retry.

```shell
sudo apt update
sudo apt install binutils -y
```

### MCU1 enters the shell after an exception and stops running

**Cause**: Unlike MCU0 (which restarts the system automatically after an exception), MCU1 does not reset automatically after an exception; instead, it enters the shell.

**Solution**: Stop and restart MCU1 through the A-core remoteproc control mechanism.

```shell
# Stop running
echo stop > /sys/class/remoteproc/remoteproc_mcu1/state
# Start
echo start > /sys/class/remoteproc/remoteproc_mcu1/state
```
