---
sidebar_position: 10
title: "Introduction to Linux Debugging Features"
description: "Capturing ramdump after a kernel panic and analyzing it offline with crash"
---

# Introduction to Linux Debugging Features

## Overview

ramdump is a method of preserving a complete memory image at the moment of a kernel panic for offline analysis. Together with the crash tool, it lets you inspect the stack, registers, dmesg, and kernel data structures at panic time, making it suitable for locating issues that cannot be reproduced from logs alone, such as memory corruption and occasional hangs.

- **Purpose**: Explain how to enable and capture ramdump after a kernel panic, and how to perform offline analysis of the dump with crash on an x86_64 host.
- **Target audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — driver or kernel engineers who need to analyze kernel crashes and panics.
- **Prerequisites**: RDK OS is flashed and you can enter the U-Boot console; prepare an x86_64 server for compiling and running the crash tool.
- **Relationship with other modules**: This feature is used to troubleshoot kernel crashes and, together with [Applying the Real-Time Kernel](./08_realtime_kernel.md) and [Kernel Headers](./09_kernel_headers.md), is part of kernel-layer development support; for MCU-side exception context capture, see [MCU ramdump](../11_mcu_development/13_mcu_ramdump.md).

**Scope**: This page covers capturing ramdump after a kernel panic and offline crash analysis, and does not cover other kernel debugging methods such as ftrace, kgdb, kdump, or pstore.

## Mechanism

| Stage | Tool/Artifact | Description |
|------|----------|------|
| Enable capture | `hrut_ddr_misc` / `enable_ramdump` | Turn on the RAMDUMP capability |
| Save image | `memdump` (U-Boot) | Export `DDRCSx.bin` and `cpu-contexts.bin` to the specified partition |
| Offline analysis | `crash` + `vmlinux` | View the stack, registers, and logs on an x86_64 platform |

## Analyzing ramdump with crash

### Capturing ramdump

The ramdump feature is currently disabled by default. Under Linux, you can enable it manually with the `hrut_ddr_misc` tool:

```console
root@ubuntu:/userdata# hrut_ddr_misc s bit 0 1
update misc para begin
------------------------------------
print new misc para:
Bit idx  Function name   Status
0        RAMDUMP         on
------------------------------------
```

Check whether the ramdump feature is currently enabled:

```console
root@ubuntu:/userdata# hrut_ddr_misc g
Bit idx  Function name   Status
0        RAMDUMP         on
```

After capturing the ramdump, you can disable the DDR ramdump feature:

```console
root@ubuntu:~# hrut_ddr_misc s bit 0 0
update misc para begin
------------------------------------
print new misc para:
Bit idx  Function name   Status
0        RAMDUMP         off
------------------------------------
```

:::warning
- The ramdump feature currently supports only scenarios triggered by **Kernel panic**.
- ramdump may corrupt the partition storing the dump files. Be sure to save dump files to a **non-root filesystem partition** whose capacity is larger than the DDR capacity.
- It is recommended to create a partition dedicated to ramdump (for example, named `ramdump`). See [Custom Partition Instructions](../06_environment_build/03_rdk_gen.md#custom-partition-configuration).
:::

**After capture completes:** Dump files remain in the target partition and occupy space comparable to the DDR capacity, so it is recommended to export them to a server and clean them up promptly. If the RAMDUMP switch is not disabled, every Kernel panic triggers another capture, and files with the same name are overwritten (`file found, deleting` in the `memdump` output means the old file is deleted). Therefore, after analysis is complete, it is recommended to disable the switch with `hrut_ddr_misc s bit 0 0`.

#### Automatic Capture

- Set environment variables under U-Boot:

```bash
setenv enable_ramdump 1
setenv ramdump_part_name ramdump # Here "ramdump" indicates the actual partition where dump files will be saved; replace it with your board's actual partition
setenv ramdump_in map # Here "map" instructs ramdump to save files to UFS or eMMC (depending on the boot mode); be sure to set it to "map"
saveenv
```

- For secure boot devices, automatic ramdump capture requires flashing the HB_APDP partition image and enabling secure debug. Refer to the HB_APDP generation section in the "RDK S100 Commercial Customer Documentation Addendum" (this document is an external supplement and is not included in this manual); please contact your FAE to obtain it.

- In this way, once a panic occurs, ramdump is automatically captured after reboot.

#### Manual Capture

After triggering a Kernel panic and rebooting into U-Boot, run the following commands under U-Boot. The data is stored in the /ramdump/ directory on eMMC or UFS.

```console
Hobot$ setenv enable_ramdump 1
Hobot$ setenv ramdump_part_name ramdump # Here "ramdump" indicates the actual partition where dump files will be saved; replace it with your board's actual partition
Hobot$ setenv ramdump_in map # Here "map" instructs ramdump to save files to UFS or eMMC (depending on the boot mode); be sure to set it to "map"
Hobot$ memdump userdata # Export memory as ext4 files and write them to the root directory of the partition specified by ramdump_part_name
intf mmc,dev 0,part 17 directory /Recovery required
file found, deleting
update journal finished
File System is consistent
update journal finished
cpu core context dumped to //cpu-contexts.bin
DRAM bank= 0x0
-> start   = 0x0000000080000000
-> size    = 0x0000000080000000
-> dumpfile = //DDRCS0-0.bin, from memory 0x80000000, length=536870912
File System is consistent
file found, deleting
update journal finished
File System is consistent
update journal finished
536870912 bytes written in 10723 ms
skip secure wolrd memory region
-> dumpfile = //DDRCS0-2.bin, from memory 0xaa000000, length=1442840576
File System is consistent
file found, deleting
update journal finished
File System is consistent
update journal finished
1442840576 bytes written in 23719 ms
DRAM bank= 0x1
-> start   = 0x0000000400000000
-> size    = 0x00000000FFFFF000
-> dumpfile = //DDRCS1-0.bin, from memory 0x400000000, length=2147483648
File System is consistent
file found, deleting
update journal finished
File System is consistent
update journal finished
2147483648 bytes written in 33548 ms
-> dumpfile = //DDRCS1-1.bin, from memory 0x480000000, length=2147479552
File System is consistent
file found, deleting
update journal finished
File System is consistent
update journal finished
2147479552 bytes written in 33429 ms
DRAM bank= 0x2
-> start   = 0x0000000800000000
-> size    = 0x00000000FFFFF000
-> dumpfile = //DDRCS2-0.bin, from memory 0x800000000, length=2147483648
File System is consistent
file found, deleting
update journal finished
File System is consistent
update journal finished
2147483648 bytes written in 33528 ms
-> dumpfile = //DDRCS2-1.bin, from memory 0x880000000, length=2147479552
File System is consistent
file found, deleting
update journal finished
File System is consistent
update journal finished
2147479552 bytes written in 33656 ms
DRAM bank= 0x3
-> start   = 0x0000000C80000000
-> size    = 0x000000007FFFF000
-> dumpfile = //DDRCS3-0.bin, from memory 0xc80000000, length=2147479552
File System is consistent
file found, deleting
update journal finished
File System is consistent
update journal finished
2147479552 bytes written in 33372 ms
```

Common U-Boot `memdump` subcommands:

| Subcommand | Purpose |
|--------|------|
| `memdump init <intf> <dev[:part]> <partition>` | Initialize the export target (interface, device/partition, directory) |
| `memdump dumpall` | Dump all memory to a raw partition |
| `memdump userdata` | Export memory as ext4 files (`DDRCS*.bin`, `cpu-contexts.bin`) |
| `memdump mini` | Export key content (minidump) to ext4 |

### Introduction to crash

crash is mainly used for offline analysis of Linux kernel memory dump files. It integrates the gdb tool and has powerful capabilities, including viewing stack traces, dmesg logs, kernel data structures, disassembly, and more. It supports memory dump file formats generated by a variety of tools, including:

- Live Linux systems.

- Normal and compressed memory dump files produced by kdump.

- Compressed memory dump files generated by the makedumpfile command.

- Memory dump files generated by netdump.

- Memory dump files generated by diskdump.

- Xen memory dump files generated by kdump.

- Memory dump files generated by LKCD.

- Memory dump files generated by Mcore.

- Raw memory dump files in ramdump format.

### Using crash

This document mainly uses crash to analyze ramdump files. A ramdump file is almost an image of the entire memory; except for some security-related memory that cannot be captured, almost all DRAM can be captured. Some issues have a low reproduction probability, and some issues are caused by memory corruption, which often cannot be analyzed using logs alone. Therefore, if the memory image can be saved when the issue occurs, it can be analyzed.

#### Obtaining and Compiling the crash Tool:

```bash
sudo apt install -y make gcc g++ libncurses-dev zlib1g-dev liblzo2-dev \
    libsnappy-dev bison wget patch texinfo libzstd-dev
git clone --depth=1 https://github.com/crash-utility/crash.git
cd crash
make target=ARM64
```

Note: `make target=ARM64` means compiling crash on an x86_64 host for analyzing arm64 dumps (the official README uses uppercase `ARM64`; lowercase `arm64` is also recognized). **crash currently supports use only on the x86_64 platform**.

#### Obtaining vmlinux

crash requires a `vmlinux` that **has debug symbols and matches the version of the image that produced the dump**:

- Run `./mk_kernel.sh` in the SDK to compile the kernel; the output is `out/build/kernel/vmlinux` (the kernel has `CONFIG_DEBUG_INFO` enabled);
- Note that the version must match the board image; otherwise crash cannot correctly parse kernel data structures.

#### Copying ramdump Files to the Server

Copy the DDR*.bin and cpu-contexts.bin files saved in the ramdump partition on the board to the directory containing the crash binary. Since DDR*.bin is the data of the entire DDR and is close to the DDR capacity, it is recommended to use the scp command for transfer:

```bash
# After mounting the dump partition to /mnt on the board, pull the files from the server
scp -C root@<board IP>:/mnt/DDRCS*.bin .
scp root@<board IP>:/mnt/cpu-contexts.bin .
```

#### Obtaining crash Extension Files and the CPU Context Parsing Script

The files are located on a public server, at the path [https://archive.d-robotics.cc/ubuntu-rdk-s100-beta/host-tools/crash-tools/](https://archive.d-robotics.cc/ubuntu-rdk-s100-beta/host-tools/crash-tools/)

Download parse-cpu-contexts.py and arm64-regs.so from there and save them to the directory containing the crash binary. Although the page path contains `s100-beta`, both files are x86_64 host-side tools and are independent of the SoC model; they also apply to S600.

`arm64-regs.so` is a crash extension module for x86_64 and is paired with the crash/gdb version (the example environment in this document is crash 9.0.0 + gdb 16.2); if your self-compiled crash version differs significantly, `extend` may fail.

#### Parsing CPU Register Information

```bash
python3 parse-cpu-contexts.py cpu-contexts.bin >./coreregs.txt
```

#### Entering the Crash Scene with the crash Tool

```console
./crash ./vmlinux DDRCS0-0.bin@0x80000000,/dev/zero@0xa0000000,DDRCS0-2.bin@0xaa000000,DDRCS1-0.bin@0x400000000,DDRCS1-1.bin@0x480000000,DDRCS2-0.bin@0x800000000,DDRCS2-1.bin@0x880000000,DDRCS3-0.bin@0xc80000000 --machdep vabits_actual=48

crash 9.0.0
Copyright (C) 2002-2025  Red Hat, Inc.
Copyright (C) 2004, 2005, 2006, 2010  IBM Corporation
Copyright (C) 1999-2006  Hewlett-Packard Co
Copyright (C) 2005, 2006, 2011, 2012  Fujitsu Limited
Copyright (C) 2006, 2007  VA Linux Systems Japan K.K.
Copyright (C) 2005, 2011, 2020-2024  NEC Corporation
Copyright (C) 1999, 2002, 2007  Silicon Graphics, Inc.
Copyright (C) 1999, 2000, 2001, 2002  Mission Critical Linux, Inc.
Copyright (C) 2015, 2021  VMware, Inc.
This program is free software, covered by the GNU General Public License,
and you are welcome to change it and/or distribute copies of it under
certain conditions.  Enter "help copying" to see the conditions.
This program has absolutely no warranty.  Enter "help warranty" for details.

NOTE: setting vabits_actual to: 48

GNU gdb (GDB) 16.2
Copyright (C) 2024 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "--host=x86_64-pc-linux-gnu --target=aarch64-elf-linux".
Type "show configuration" for configuration details.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word"...

WARNING: cpu 0: cannot find NT_PRSTATUS note
WARNING: cpu 1: cannot find NT_PRSTATUS note
WARNING: cpu 2: cannot find NT_PRSTATUS note
WARNING: cpu 3: cannot find NT_PRSTATUS note
WARNING: cpu 4: cannot find NT_PRSTATUS note
WARNING: cpu 5: cannot find NT_PRSTATUS note
      KERNEL: ./vmlinux
   DUMPFILES: /var/tmp/ramdump_elf_LKd4AH [temporary ELF header]
              DDRCS0-0.bin
              /dev/zero
              DDRCS0-2.bin
              DDRCS1-0.bin
              DDRCS1-1.bin
              DDRCS2-0.bin
              DDRCS2-1.bin
              DDRCS3-0.bin
        CPUS: 6 [OFFLINE: 5]
        DATE: Thu Jun  5 00:01:41 CST 2025
      UPTIME: 01:44:00
LOAD AVERAGE: 3.95, 4.11, 4.05
       TASKS: 672
    NODENAME: ubuntu
     RELEASE: 6.1.112-rt43-DR-4.0.2-2507251105-g2eb711-g0e5746
     VERSION: #6 SMP PREEMPT_RT Fri Jul 25 11:14:37 CST 2025
     MACHINE: aarch64  (unknown Mhz)
      MEMORY: 12 GB
       PANIC: "Kernel panic - not syncing: sysrq triggered crash"
         PID: 4240
     COMMAND: "bash"
        TASK: ffff00040f10f000  [THREAD_INFO: ffff00040f10f000]
         CPU: 0
       STATE: TASK_RUNNING (PANIC)

crash>
```

Note: `--machdep vabits_actual=48` means the kernel virtual address width is 48 bits (S600/S100 kernels both use `CONFIG_ARM64_VA_BITS_48=y`); if the kernel configuration differs, adjust accordingly according to `CONFIG_ARM64_VA_BITS`.

#### Adding an Extension File

```console
crash> extend arm64-regs.so
./arm64-regs.so: shared object loaded
```

#### Adding CPU Register Information

```console
crash> arm64_core_set -l coreregs.txt
loading cpu core regs from coreregs.txt
loading cpu core regs from coreregs.txt done
```

#### Viewing the Stack Trace at the Time of Panic

```console
crash> bt
PID: 4240     TASK: ffff00040f10f000  CPU: 0    COMMAND: "bash"
 #0 [ffff8000279cfab0] __arm_smccc_smc at ffff800008029cd0
 #1 [ffff8000279cfad0] __invoke_psci_fn_smc at ffff8000089a3394
 #2 [ffff8000279cfb10] psci_sys_reset at ffff8000089a3854
 #3 [ffff8000279cfb20] atomic_notifier_call_chain at ffff8000080cc094
 #4 [ffff8000279cfb60] do_kernel_restart at ffff8000080ce818
 #5 [ffff8000279cfb70] machine_restart at ffff800008019b9c
 #6 [ffff8000279cfb90] emergency_restart at ffff8000080cdaec
 #7 [ffff8000279cfba0] panic at ffff800008c0ad68
 #8 [ffff8000279cfc80] sysrq_handle_crash at ffff800008719354
 #9 [ffff8000279cfc90] __handle_sysrq at ffff800008719c84
#10 [ffff8000279cfce0] write_sysrq_trigger at ffff80000871a318
#11 [ffff8000279cfd00] proc_reg_write at ffff8000083a9478
#12 [ffff8000279cfd20] vfs_write at ffff80000831b9f4
#13 [ffff8000279cfdc0] ksys_write at ffff80000831be6c
#14 [ffff8000279cfe00] __arm64_sys_write at ffff80000831bf20
#15 [ffff8000279cfe10] invoke_syscall at ffff800008029e5c
#16 [ffff8000279cfe40] el0_svc_common.constprop.0 at ffff800008029f80
#17 [ffff8000279cfe70] do_el0_svc at ffff80000802a0f4
#18 [ffff8000279cfe80] el0_svc at ffff800008c22554
#19 [ffff8000279cfea0] el0t_64_sync_handler at ffff800008c239ac
#20 [ffff8000279cffe0] el0t_64_sync at ffff8000080115e4
     PC: 0000ffffa9a67e10   LR: 0000ffffa9a0506c   SP: 0000ffffebb5a030
    X29: 0000ffffebb5a030  X28: 0000000000000000  X27: 0000aaaaab07b000
    X26: 0000aaaaab041468  X25: 0000aaaaab085810  X24: 0000000000000002
    X23: 0000aaaabe0f0cd0  X22: 0000ffffa99707e0  X21: 0000ffffa9b2c5d8
    X20: 0000aaaabe0f0cd0  X19: 0000000000000001  X18: 0000000000000001
    X17: 0000ffffa9a01d40  X16: 0000ffffa9a06450  X15: 0000aaaaab08f2e8
    X14: 0000000000000000  X13: 0000000000000001  X12: 0000ffffa9ad7720
    X11: 0000ffffa9ad7440  X10: 0000000000000063   X9: 0000aaaabe092110
     X8: 0000000000000040   X7: 00000000ffffffff   X6: 0000000000000063
     X5: 0000aaaabe0f0cd1   X4: 0000aaaabe092111   X3: 0000ffffa9970020
     X2: 0000000000000002   X1: 0000aaaabe0f0cd0   X0: 0000000000000001
    ORIG_X0: 0000000000000001  SYSCALLNO: 40  PSTATE: 20001000
crash>
```

## Notes

- ramdump supports only scenarios triggered by **Kernel panic**; other reset causes are not captured.
- For requirements and how to create the dump target partition, see [Capturing ramdump](#capturing-ramdump).
- crash can run only on the x86_64 platform; for compiling and using it, see [Using crash](#using-crash).
- Automatic ramdump capture on secure boot devices requires additionally flashing the HB_APDP partition image and enabling secure debug; please contact your FAE for the corresponding instructions.

## FAQ

### enable_ramdump Is Set but No Automatic Capture Occurs After a Panic

**Cause**: Automatic capture in U-Boot requires all of the following conditions to be met; if any one is not met, capture is skipped:

- `enable_ramdump` is not set to `1`;
- The current reset cause is not a Kernel panic (for example, power loss or watchdog reset);
- The secure boot device is in the locked state (it prints `Device is locked,skip ramdump` in this case);
- `ramdump_in` is not set to `map` or `mmc`;
- The target partition does not exist, or there is no writable directory in the partition.

**Solution**: First use `hrut_ddr_misc g` under Linux to confirm RAMDUMP is `on`; then enter U-Boot and use `printenv enable_ramdump ramdump_in ramdump_part_name` to confirm each item. Secure boot devices must be in the unlocked state.

### search part failed When Running memdump userdata

**Cause**: `memdump userdata` looks up the partition by the **partition name** specified by `ramdump_part_name` (whose default value is `map`), while the default RDK partition table has no `map` partition.

**Solution**: Follow [Custom Partition Instructions](../06_environment_build/03_rdk_gen.md#custom-partition-configuration) to create a partition dedicated to ramdump (for example, named `ramdump`), and in U-Boot run `setenv ramdump_part_name ramdump` followed by `saveenv`. You can also set the variable to the name prefix of an existing partition (such as `userdata`, matched by prefix), but the partition capacity must be larger than the DDR capacity.

### Saved Partition Is Corrupted or Runs Out of Space After Capturing ramdump

**Cause**: Dump files were written to the root filesystem partition, or the target partition capacity is smaller than the DDR capacity — dump files are comparable in size to the DDR capacity, so a single write may fill the available space of the partition.

**Solution**: As warned in [Capturing ramdump](#capturing-ramdump), save the dump to a separate non-root filesystem partition and ensure the partition capacity is larger than the DDR capacity; after analysis is complete, promptly export the dump to a server and clean it up.

### crash Tool Cannot Run

**Cause**: crash can run only on the x86_64 platform and cannot be executed directly on the board (aarch64); in addition, crash requires a `vmlinux` that has debug symbols and matches the version of the image that produced the dump.

**Solution**: Copy `DDRCSx.bin` and `cpu-contexts.bin` to an x86_64 server, compile and run `crash` as described in [Using crash](#using-crash), and obtain a `vmlinux` of the same version as the board image from the SDK.

### cannot find NT_PRSTATUS note Is Prompted When crash Starts

**Cause**: Each CPU's exception context is saved in `cpu-contexts.bin` and is not loaded automatically by crash, so at startup it prints `WARNING: cpu N: cannot find NT_PRSTATUS note`, and register information for CPUs other than the current CPU is empty.

**Solution**: Follow the steps in [Using crash](#using-crash) to generate `coreregs.txt` with `parse-cpu-contexts.py`, then after entering crash run `extend arm64-regs.so` and `arm64_core_set -l coreregs.txt` in sequence to import register information.

### Failed to Load extend arm64-regs.so

**Cause**: `arm64-regs.so` is an extension module paired with the crash/gdb version (the example environment in this document is crash 9.0.0 + gdb 16.2); if your self-compiled crash version differs significantly, loading may fail.

**Solution**: Prefer the crash version consistent with the example in this document; if loading still fails, contact your FAE to confirm the extension file that matches the crash version you are using.
