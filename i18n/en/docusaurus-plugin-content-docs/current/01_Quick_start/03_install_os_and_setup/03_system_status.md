---
title: "System Status"
sidebar_position: 3
description: "First step after flashing: confirm the system version and board model"
---

# System Status

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

This page explains how to confirm the system version, board model, and working status of the BPU, MCU, and VDSP cores after flashing is complete.

After logging in to the development board (in the Desktop graphical environment, press `Ctrl + Alt + T` or open Terminal from the application menu at the lower left, or go to **Settings** > **About** to view basic system information; in the Server environment, log in to a terminal via serial port or SSH), run the commands to confirm the system version, Ubuntu baseline, board model and Board Id, SoC unique ID, and the working status of the BPU, MCU, and VDSP cores. This rules out wrong images and hardware anomalies before you proceed to subsequent development. Once confirmed, you can complete the initial setup according to [Initial Configuration](./04_configuration_wizard.md).

## Prerequisites

- [ ] The development board has been flashed with RDK OS; see [Flashing Preparation](./01_instruction.md) for the flashing method.
- [ ] Peripherals are connected to the development board (via a monitor and keyboard terminal, or via serial port/SSH; see [Getting Started with RDK](../02_getting_started.md) or [Remote Login](./05_remote_login.md) for connection methods); logging in with the default account is recommended.

## Procedure

### Step 1: Confirm the System Version and Baseline

Run the following command to view the RDK OS version number:

```bash
cat /etc/version
```

<DocScope products="RDK S600">

Expected output (RDK S600, RDK OS 5.1.0):

```text
5.1.0
```

</DocScope>

<DocScope products="RDK S100">

Expected output: the version number of the flashed image. The latest S100 image version is currently `4.0.5`.

</DocScope>

This value is the RDK OS version number. If it does not match the expected image version, the flashed image is wrong and you need to flash again according to [Flashing Preparation](./01_instruction.md).

Then run the following command to view the distribution baseline information:

```bash
cat /etc/os-release
```

<DocScope products="RDK S600">

Expected output (RDK S600, RDK OS V5.1.0):

```text
PRETTY_NAME="RDK OS"
NAME="RDK OS"
VERSION_ID="V5.1.0"
VERSION="V5.1.0"
VERSION_CODENAME="rdk os noble"
ID="rdk os"
ID_LIKE="ubuntu"
HOME_URL="https://d-robotics.cc/"
SUPPORT_URL="https://developer.d-robotics.cc/"
BUG_REPORT_URL="https://forum.d-robotics.cc/"
PRIVACY_POLICY_URL="https://developer.d-robotics.cc/privacypolicy"
LOGO="rdk-os-logo"
```

From the output you can confirm the RDK S600 baseline: Ubuntu 24.04 (noble); version number `5.1.0` (consistent with `cat /etc/version`). You can view the hostname with `cat /etc/hostname`; for S600 it is `drobot`.

</DocScope>

<DocScope products="RDK S100">

Expected output: the RDK S100 baseline is Ubuntu 22.04; fields such as the version number and hostname are subject to the actual board output.

</DocScope>

Failure troubleshooting: If the command reports `No such file or directory`, the current image is incomplete or is not an RDK OS image, and must be flashed again.

### Step 2: Confirm the Board Model and Hardware ID

Run the following command to collect key system information:

```bash
sudo rdkos_info
```

The beginning of `rdkos_info` output gives the hardware model and Board Id:

<DocScope products="RDK S600">

Expected output (RDK S600):

```text
================ RDK System Information Collection ================

[Hardware Model]:
	D-Robotics RDK S600 MCB V1p0 (Board Id = 0x5131310)
```

</DocScope>

<DocScope products="RDK S100">

Expected output: the output starts with `[Hardware Model]`, giving the RDK S100 board model and Board Id.

</DocScope>

From this you can confirm: whether the board is an RDK S100 or an RDK S600, the carrier board version (such as `MCB V1p0`), and the Board Id. Later output also includes runtime status such as CPU/BPU temperatures and frequencies, which can be used for troubleshooting.

If you only need the Board Id, run separately:

<DocScope products="RDK S600">

```bash
hrut_boardid
# Expected output: 0x5131310
```

</DocScope>

<DocScope products="RDK S100">

```bash
hrut_boardid
```

</DocScope>

Failure troubleshooting: If `rdkos_info` or `hrut_boardid` does not exist, confirm that a complete RDK OS image was flashed; if the model does not match the board in your hands, flash the image for the corresponding platform again according to [Flashing Preparation](./01_instruction.md).

### Step 3: Confirm the SoC Unique ID

Each SoC has a unique ID, used for licensing or device registration:

```bash
hrut_socuid
# Example expected output: 0123456789abcdef0123456789abcdef (32 hexadecimal digits, example value; the actual value differs for each SoC)
```

Failure troubleshooting: If the output is empty or the command does not exist, confirm that a complete RDK OS image was flashed, and check whether the command was entered incorrectly.

### Step 4: Check the Working Status of Each Core

After confirming the version and board model are correct, check the working status of the three co-processing cores BPU, MCU, and VDSP to ensure the whole board hardware is ready.

#### BPU Working Status

Run the BPU self-test; if the kernel log prints `BPU Test Case Pass`, the BPU is working normally:

```bash
dmesg -c
echo 1 > /sys/devices/system/bpu/bpu0/power_enable
echo 1 > /sys/devices/system/bpu/bpu0/test
dmesg | grep -i bpu
```

:::note Note
`dmesg -c` clears the kernel log. It is only used to avoid interference from old logs and can be omitted as needed.
:::

Expected output:

```text
bpu-core 28108000.bpu: BPU Test Case(1) Pass, Use time(89us)!
```

Failure troubleshooting: If `BPU Test Case Pass` is not visible, use `dmesg | grep -i bpu` to check for BPU-related errors.

View the BPU firmware version:

```bash
cat /sys/devices/system/bpu/bpu0/fw_version
# Example expected output: 1.1.26
```

:::note Note
When the BPU firmware is not loaded, this node returns `0.0.0`. After running the self-test commands above to load the firmware, it returns the actual version number.
:::

#### MCU Working Status

Run the following command to view the MCU's `alive` node:

```bash
cat /sys/class/remoteproc/remoteproc_mcu0/alive
# Expected output: alive
```

Returning `alive` means the MCU is running normally; otherwise the MCU is abnormal, so reboot the board and test again.

View the MCU firmware version:

```bash
cat /sys/class/remoteproc/remoteproc_mcu0/mcu_version
# Example expected output:
# MCU0 Board type = GccDebugLiteMatrix_V2.0
# MCU0 Build time = May 26 2026 23:08:30
```

#### VDSP Working Status

Run the following command to view the VDSP's `state` node:

```bash
cat /sys/class/remoteproc/remoteproc_vdsp0/state
# Example expected output: offline
```

If `state` is `running`, the VDSP is running; if it is `offline`, the VDSP firmware is not loaded. RDK OS does not load the VDSP firmware by default, so the default output `offline` is normal.

View the VDSP firmware version:

```bash
cat /sys/class/remoteproc/remoteproc_vdsp0/version
# Output is empty when the firmware is not loaded
```

The VDSP firmware is loaded by upper-layer applications when required by the workload. After loading, `state` becomes `running` and `version` returns version information.

## Verify the Result

| Check item | Command | Success criteria |
| --- | --- | --- |
| System version confirmed | `cat /etc/version` | Outputs a version number (non-empty) that matches the expected image version |
| Distribution baseline confirmed | `cat /etc/os-release` | Outputs `PRETTY_NAME="RDK OS"`, and the Ubuntu baseline matches the expected image |
| Board model confirmed | `sudo rdkos_info` | `[Hardware Model]` matches the board in your hands (RDK S100 or RDK S600) |
| SoC unique ID confirmed | `hrut_socuid` | Outputs a 32-digit hexadecimal unique ID (non-empty) |
| BPU working normally | `dmesg -c` followed by `dmesg` filtered for `bpu` | The kernel log outputs `BPU Test Case Pass` |
| MCU working normally | `cat /sys/class/remoteproc/remoteproc_mcu0/alive` | Outputs `alive` |
| VDSP status confirmed | `cat /sys/class/remoteproc/remoteproc_vdsp0/state` | Outputs `offline` by default (normal when the firmware is not loaded) |

If all the checks above pass, the flashed image is the expected one, it is running on the expected hardware, and all cores on the board are in normal status.

## FAQ

### The output of `cat /etc/version` does not match the expected image version

**Cause**: The flashed image does not match the expected one, for example, an image of another version or platform was flashed.

**Solution**: Confirm the downloaded image version and platform, and flash again according to [Flashing Preparation](./01_instruction.md).

### The BPU self-test does not show `BPU Test Case Pass`

**Cause**: Interference from old kernel logs, or the BPU firmware is not loaded or the BPU is working abnormally.

**Solution**: First run `dmesg -c` to clear the kernel log, then rerun the self-test; if there is still no output, use `dmesg | grep -i bpu` to check BPU-related errors.

### The MCU `alive` node returns something other than `alive`

**Cause**: The MCU is not running normally, or the MCU firmware is not loaded correctly.

**Solution**: Reboot the board and test again; if it is still abnormal, confirm that a complete RDK OS image was flashed, and re-flash if necessary.

### The VDSP `state` outputs `offline` by default

**Cause**: RDK OS does not load the VDSP firmware by default.

**Solution**: No action is required; the VDSP firmware is loaded by upper-layer applications when required by the workload, and after loading `state` becomes `running`.

### The command reports `No such file or directory`

**Cause**: The corresponding kernel node or command does not exist in the current image.

**Solution**: Confirm that a complete RDK OS image was flashed, and flash again according to [Flashing Preparation](./01_instruction.md).
