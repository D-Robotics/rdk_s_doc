---
sidebar_position: 16
title: "UFS Driver Debugging Guide"
description: "UFS Driver Debugging Guide"
---

# UFS Driver Debugging Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

<DocScope products="RDK S100">
The S100 chip has a built-in UFS Host controller. The hardware supports up to the UFS 3.1 protocol, the software interface supports up to 3.0, and it supports HS-G4 rate mode and 2 data lanes.
</DocScope>

<DocScope products="RDK S600">
The S600 chip has a built-in UFS Host controller. The hardware supports up to the UFS 3.1 protocol, the software interface supports up to 3.0, and it supports HS-G4 rate mode and 2 data lanes.
</DocScope>

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — BSP/driver engineers who need to debug the UFS driver, firmware adaptation, performance, or reliability issues.

**Prerequisites**: RDK OS is flashed and you can log in to the board; understand the Linux UFS/SCSI subsystem and device tree basics.

**Relationships with Other Modules**: This driver is the low-level implementation of onboard storage (`/dev/sda`) partition mounting, and the boot/root file system depends on it; for the kernel configuration entry, see [Configure U-Boot and Kernel](./01_uboot_kernel_config.md). This document describes the development, configuration, and debugging methods for the UFS driver.

## UFS Hardware Architecture

### S100/S600 UFS Controller Features

The S100/S600 chip has a built-in UFS Host controller that supports the following features:

| Feature | Description |
|------|------|
| UFS Protocol Version | Supports UFS 2.0 / 2.1 / 3.0 / 3.1 |
| UniPro Version | Supports UniPro 1.61 / 1.8 |
| M-PHY Version | Supports M-PHY 3.0 |
| Rate Mode | HS-G4 (11.6Gbps/lane) |
| Data Lanes | 2 data lanes |
| Functional Support | High-speed data read/write, secure storage |

### Hardware Module Composition

The UFS subsystem consists of the following parts:

1. **UFS Host Controller (UFSHC)** - Host Controller
   - Supports UFS 3.0 protocol
   - Supports HS-G4 rate (11.6Gbps/lane)
   - Supports 2 data lanes
   - Built-in SCSI command queue management

2. **MPHY** - Physical Layer Interface
   - Supports Rate A and Rate B rate modes
   - Supports Transmitter Equalization (Tx Equalization) configuration
   - Supports auto-calibration

3. **System Register Control**
   - Clock gating control
   - Reset control
   - AXI cache configuration

### Software Architecture

```mermaid
flowchart TB
    APP[Application Layer] --> FS[File System Layer]
    FS --> BLK[Block Device Layer<br/>/dev/sda]
    BLK --> SCSISUB[SCSI Subsystem]
    SCSISUB --> UFSCORE
    subgraph UFSCORE["UFS Core Layer (ufshcd)"]
        direction LR
        UTP[UTP Transport Layer] --- UIC[UIC Control Layer]
        UIC --- DME[DME Management Layer]
        DME --- PM[Power Management Layer]
    end
    UFSCORE --> HSI["Hobot UFS HSI Layer<br/>(ufs-hobot.c / ufs-hobot-hsi.c)"]
    HSI --> MPHY["MPHY Physical Layer<br/>HS-G4 · 2 data lanes"]
```

## Code Paths

### Hobot UFS Driver Files
```shell
hobot-drivers/ufs/ufs-hobot.c          # Main driver file
hobot-drivers/ufs/ufs-hobot.h          # Header file
hobot-drivers/ufs/ufs-hobot-hsi.c      # HSI layer implementation
hobot-drivers/ufs/ufs-hobot-hsi.h      # HSI layer header file
hobot-drivers/ufs/Kconfig              # Kernel configuration options
hobot-drivers/ufs/Makefile             # Build configuration
```
### Linux Kernel UFS Core Code
```shell
drivers/ufs/core/ufshcd.c              # UFS core layer
include/ufs/ufshcd.h                   # UFS core header file
drivers/ufs/host/ufshcd-pltfrm.c       # Platform driver layer
```
### Device Tree Files
<DocScope products="RDK S100">
```shell
kernel-dts/drobot-s100-soc.dtsi        # S100 SoC configuration
```
</DocScope>

<DocScope products="RDK S600">
```shell
kernel-dts/drobot-s600-soc.dtsi        # S600 SoC configuration
```
</DocScope>

## Kernel Configuration

### Configuration Options

Kernel configuration files:
<DocScope products="RDK S100">
`hobot-drivers/configs/drobot_ufs.config`
</DocScope>
<DocScope products="RDK S600">
`hobot-drivers/configs/drobot_s600_defconfig` (base defconfig), and `mk_kernel.sh` merges `hobot-drivers/configs/drobot_ufs.config` (UFS medium configuration) according to the `RDK_DISK_MEDIUM` variable
</DocScope>

```text
# UFS core support
CONFIG_SCSI_UFSHCD=y                   # Enable UFS Host Controller driver
CONFIG_SCSI_UFSHCD_PLATFORM=y          # Platform driver support

# Hobot UFS driver
CONFIG_SCSI_UFS_HOBOT=y                # Hobot UFS Host controller driver
CONFIG_SCSI_UFS_HOBOT_OCS_POLL=y       # OCS polling mode (for debugging)

# SCSI and block device support
CONFIG_SCSI=y                          # SCSI subsystem
CONFIG_BLK_DEV_SD=y                    # SCSI disk support

# Power management
CONFIG_PM=y                            # Power management support
```

### Configuring with mk_kernel

```shell
# Open the menuconfig configuration interface
./mk_kernel.sh menuconfig

# Search for UFS-related configurations
# In the menuconfig interface, press / to search and enter "UFS"
```

## DTS Device Node Configuration

<DocScope products="RDK S100">
### S100 SoC Configuration (drobot-s100-soc.dtsi)

```dts
ufs: ufs@0x39410000 {
    power-domains = <&scmi_smc_pd PD_IDX_LSPERI_TOP>;
    status = "okay";
    compatible = "drobot,s100-ufshc";
    reg = <0 0x39410000 0 0x10000>,           /* UFS controller registers */
          <0x0 0x39010000 0x0 0x1000>,        /* UFS system registers */
          <0x0 0x39000000 0x0 0x1000>;        /* UFS clock registers */
    interrupt-parent = <&gic>;
    interrupts = <0 PERISYS_UFSHC_S_INTR PERISYS_UFSHC_S_INTR_TRIG_TYPE>;
    ref-clk-freq = <26000000>;                 /* Reference clock frequency 26MHz */
    lanes-per-direction = <2>;                 /* 2 data lanes */
    pinctrl-names = "default";
    pinctrl-0 = <&peri_ufs>;                   /* Pin configuration */

    /* Get MPHY calibration values from eFuse */
    ufstrim_flag_reg_pa = <0xCDF704C>;         /* Calibration flag register address */
    ufstrim_reg_pa = <0xCDF7014>;              /* Calibration value register address */

    /* Transmitter equalizer configuration */
    tx_eq_main_pre_post = <35 0 0>;           /* main=35, pre=0, post=0 */
};
```
</DocScope>

<DocScope products="RDK S600">
### S600 SoC Configuration (drobot-s600-soc.dtsi)

```dts
ufs: ufs@0x33700000 {
	// power-domains = <&scmi_smc_pd PD_IDX_LSPERI_TOP>;
	status = "okay";
	compatible = "drobot-s600-ufshc";
	reg = <0 0x33700000 0 0x10000>,
			<0x0 0x33000000 0x0 0x1000>,    // ufs sys reg
			<0x0 0x34830000 0x0 0x1000>,    // ufs clk reg
			<0x0 0x33710000 0x0 0x1000>;    // ufs wrap reg
	interrupt-parent = <&gic>;
	interrupts = <0 HSISYS_UFSHC_S_INTR IRQ_TYPE_LEVEL_HIGH>;
	ref-clk-freq = <26000000>;
	lanes-per-direction = <2>;
	pinctrl-names = "default";
	pinctrl-0 = <&hsi_ufs>;
	ufstrim_reg_pa = <0xCDF701C>;
	tx_eq_main_pre_post = <29 0 6>;
};
```
</DocScope>

### DTS Parameter Description

<DocScope products="RDK S100">
| Parameter | Description | Example Value |
|------|------|--------|
| `compatible` | Driver match string | "drobot,s100-ufshc" |
| `reg` | Register address range | Controller/system/clock registers |
| `interrupts` | Interrupt configuration | GIC SPI interrupt |
| `ref-clk-freq` | Reference clock frequency | 26000000 (26MHz) |
| `lanes-per-direction` | Number of data lanes per direction | 2 |
| `ufstrim_flag_reg_pa` | Calibration flag register physical address | 0xCDF704C |
| `ufstrim_reg_pa` | Calibration value register physical address | 0xCDF7014 |
| `tx_eq_main_pre_post` | Transmitter equalizer parameters | \<main pre post\> |
</DocScope>
<DocScope products="RDK S600">
| Parameter | Description | Example Value |
|------|------|--------|
| `compatible` | Driver match string | "drobot,s600-ufshc" |
| `reg` | Register address range | Controller/system/clock registers |
| `interrupts` | Interrupt configuration | GIC SPI interrupt |
| `ref-clk-freq` | Reference clock frequency | 26000000 (26MHz) |
| `lanes-per-direction` | Number of data lanes per direction | 2 |
| `ufstrim_reg_pa` | Calibration value register physical address | 0xCDF701C |
| `tx_eq_main_pre_post` | Transmitter equalizer parameters | \<main pre post\> |
</DocScope>

## Onboard Usage and Checks

### Checking UFS Device Recognition

```shell
# Check whether the UFS device is correctly recognized
ls /dev/sda*
# Should display /dev/sda and partitions (such as /dev/sda1, /dev/sda2)

# View block device information
lsblk
# Shows the UFS disk and its partitions

# View SCSI devices
cat /proc/scsi/scsi
# Should display UFS device information
```

### Checking UFS Driver Loading Status

```shell
# Check whether the driver is loaded (the UFS driver is built into the kernel, not a module)
ls /sys/module/ufshcd_core
# Should display the ufshcd_core-related directory

# View UFS-related information in the kernel log
dmesg | grep -i ufs

# View UFS controller status
cat /sys/class/scsi_host/host*/proc_name
# Should display "ufshcd"
```

### File System Operations

Partitions can preferentially be accessed through `/dev/block/platform/by-name/<分区名>` (such as `userdata`, `system`). The symbolic links in this directory are automatically created by the boot script based on the GPT partition PARTLABEL (such as `userdata` → `/dev/sda16`). Using the by-name path avoids changes in partition numbers caused by partition table adjustments.

#### Formatting a UFS Partition

```shell
# Format the UFS partition as ext4 (for example, the userdata partition, that is, /dev/sda16). Note: all data will be erased:
mkfs.ext4 /dev/block/platform/by-name/userdata
```

#### Mounting a UFS Partition

```shell
# Mount the UFS partition to the specified directory
mkdir -p /userdata
mount -t ext4 /dev/block/platform/by-name/userdata /userdata

# Check the mount status
mount | grep sda
```

#### File System Exception Handling

When the file system is corrupted and cannot be mounted, handle it as follows:

```shell
# Use the fsck tool to check and repair the ext4 file system
fsck.ext4 -f /dev/block/platform/by-name/userdata

# If fsck cannot repair it, consider formatting (Note: all data will be erased)
mkfs.ext4 /dev/block/platform/by-name/userdata
```

### Using UFS in U-Boot

UFS runs in HS-GEAR4 mode under U-Boot and supports accessing UFS devices with standard SCSI commands in the U-Boot console.

#### Common SCSI Commands

| Command | Description | Example |
|------|------|------|
| `scsi info` | View information about all available UFS devices | `scsi info` |
| `scsi device [dev]` | Switch the selected UFS device | `scsi device 0` |
| `scsi part [dev]` | View partition information of the UFS device | `scsi part 0` |
| `scsi read addr blk# cnt` | Read data from UFS to memory | `scsi read 0x80000000 0x1000 0x100` |
| `scsi write addr blk# cnt` | Write data from memory to UFS | `scsi write 0x80000000 0x1000 0x100` |

#### ext4 File System Operations in U-Boot

```shell
# View ext4 partition contents
ext4ls scsi 0:17

# Load a file from the ext4 partition to memory
ext4load scsi 0:12 0x80000000 /boot/Image

# Write data from memory to the ext4 partition
ext4write scsi 0:17 0x80000000 /newfile 0x10000
```

## Debugging Methods

### Using the ufs-utils Tool

```shell
# ufs-utils is provided by the hobot-utils package and is installed by default
# The tool accesses UFS through a BSG character device; first confirm the node name
ufs-utils list_bsg
# Output: /dev/bsg/ufs-bsg0

# View UFS device descriptors (protocol version, vendor ID, and other device information)
ufs-utils desc -t 0 -r -p /dev/bsg/ufs-bsg0

# View UFS configuration descriptors
ufs-utils desc -t 1 -r -p /dev/bsg/ufs-bsg0

# View UFS health status (Device Health Descriptor)
ufs-utils desc -t 9 -r -p /dev/bsg/ufs-bsg0
# Pay attention to the bPreEOLInfo / bDeviceLifeTimeEstA / bDeviceLifeTimeEstB fields
```

### Kernel Debug Logs

```shell
# Enable UFS debug logs
echo 'module ufs_hobot +p' > /sys/kernel/debug/dynamic_debug/control
echo 'module ufshcd_core +p' > /sys/kernel/debug/dynamic_debug/control

# View real-time logs
dmesg -w | grep -i ufs

# Or use journalctl
journalctl -kf | grep -i ufs
```

### Enabling Detailed Debug Information

Define debug macros in the driver code:

```c
// Add to ufs-hobot-hsi.h
#define DEBUG

// Or enable in the kernel configuration
CONFIG_DYNAMIC_DEBUG=y
```

## Performance Testing

**Note**: UFS performance testing should be performed on a mounted file system partition. **Writing directly to the block device (/dev/sda) is prohibited**, as it will corrupt the file system.

<DocScope products="RDK S100">
The RDK S100 series development board has the following partitions by default. The actual partitions are subject to the board output:
</DocScope>
<DocScope products="RDK S600">
The RDK S600 series development board has the following partitions by default. The actual partitions are subject to the board output:
</DocScope>

| Partition Number | Device Name | Partition Name | Size | File System | Mount Point | Purpose |
|--------|--------|--------|------|----------|--------|------|
| 16 | /dev/sda16 | userdata | 2GiB | ext4 | /userdata | User data |
| 17 | /dev/sda17 | system | Remaining disk space | ext4 | / | Root file system |

**Recommended Test Partitions**:
- **userdata partition** (`/dev/sda16` → `/userdata`): Preferred, designed specifically for user data
- **system partition** (`/dev/sda17` → `/`): Alternative, be careful with system file protection

### Preparing the Test Environment

```shell
# Check UFS partition mount status
lsblk
# Example output (RDK S600):
# NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
# sda       8:0    0 59.6G  0 disk
# ├─sda12   8:12   0  120M  0 part /boot
# ├─sda14   8:14   0    8G  0 part /ota
# ├─sda15   8:15   0    4G  0 part /log
# ├─sda16   8:16   0    2G  0 part /userdata
# └─sda17   8:17   0 45.3G  0 part /

# Check whether the userdata partition (/dev/sda16) is mounted
mount | grep userdata
# If not mounted, mount it manually:
# mkdir -p /userdata
# mount /dev/block/platform/by-name/userdata /userdata

# Ensure the test directory exists and has write permissions
mkdir -p /userdata/ufs_test
chmod 777 /userdata/ufs_test
```

### FIO Performance Testing (Recommended on the userdata partition)

```shell
# Enter the userdata test directory
cd /userdata/ufs_test

# 1. Sequential write test (4K block size, tests small file write performance)
fio --name=seq_write_4k \
    --directory=/userdata/ufs_test \
    --filename=test_file \
    --rw=write \
    --bs=4k \
    --size=512M \
    --numjobs=1 \
    --ioengine=libaio \
    --direct=1 \
    --runtime=60 \
    --group_reporting

# 2. Sequential read test (4K block size)
fio --name=seq_read_4k \
    --directory=/userdata/ufs_test \
    --filename=test_file \
    --rw=read \
    --bs=4k \
    --size=512M \
    --numjobs=1 \
    --ioengine=libaio \
    --direct=1 \
    --runtime=60 \
    --group_reporting

# 3. Random write test (4K block size, 4 concurrent jobs, simulates multi-threaded writing)
fio --name=rand_write_4k \
    --directory=/userdata/ufs_test \
    --filename=test_file \
    --rw=randwrite \
    --bs=4k \
    --size=512M \
    --numjobs=4 \
    --ioengine=libaio \
    --direct=1 \
    --runtime=60 \
    --group_reporting

# 4. Random read test (4K block size, 4 concurrent jobs)
fio --name=rand_read_4k \
    --directory=/userdata/ufs_test \
    --filename=test_file \
    --rw=randread \
    --bs=4k \
    --size=512M \
    --numjobs=4 \
    --ioengine=libaio \
    --direct=1 \
    --runtime=60 \
    --group_reporting

# 5. Mixed read/write test (70% read, 30% write, simulates real application scenarios)
fio --name=mix_rw \
    --directory=/userdata/ufs_test \
    --filename=test_file \
    --rw=randrw \
    --rwmixread=70 \
    --bs=4k \
    --size=512M \
    --numjobs=4 \
    --ioengine=libaio \
    --direct=1 \
    --runtime=60 \
    --group_reporting

# 6. Large file sequential write test (1M block size, tests peak bandwidth)
# Note: size should not exceed the available partition space
fio --name=seq_write_1m \
    --directory=/userdata/ufs_test \
    --filename=test_file_big \
    --rw=write \
    --bs=1m \
    --size=1G \
    --numjobs=1 \
    --ioengine=libaio \
    --direct=1 \
    --runtime=60 \
    --group_reporting

# 7. Large file sequential read test (1M block size)
fio --name=seq_read_1m \
    --directory=/userdata/ufs_test \
    --filename=test_file_big \
    --rw=read \
    --bs=1m \
    --size=1G \
    --numjobs=1 \
    --ioengine=libaio \
    --direct=1 \
    --runtime=60 \
    --group_reporting

# Clean up test files
rm -f /userdata/ufs_test/test_file /userdata/ufs_test/test_file_big
```

### Testing on the system Partition (Alternative)

If the userdata partition (/dev/sda16) is unavailable, you can test in the /tmp directory of the system partition (/dev/sda17):

```shell
# Use the /tmp directory (located on the system partition /dev/sda17)
mkdir -p /tmp/ufs_test

# Run the fio test (example: 4K random write)
fio --name=rand_write_4k \
    --directory=/tmp/ufs_test \
    --filename=test_file \
    --rw=randwrite \
    --bs=4k \
    --size=128M \
    --numjobs=4 \
    --ioengine=libaio \
    --direct=1 \
    --runtime=60 \
    --group_reporting

# Clean up
rm -rf /tmp/ufs_test
```

**Note**: The system partition (/dev/sda17) is the root file system. When testing:
- Control the test file size to avoid filling the root partition
- Prefer using the /tmp directory, which is automatically cleaned up after system reboot
- Do not test in critical system directories (/bin, /sbin, /etc, etc.)

### FIO Parameter Description

| Parameter | Description | Common Values |
|------|------|--------|
| `--name` | Test job name | Custom |
| `--directory` | Test directory | /userdata/ufs_test or /tmp/ufs_test |
| `--filename` | Test file name | test_file |
| `--rw` | Read/write mode | read/write/randread/randwrite/randrw |
| `--bs` | Block size | 4k, 128k, 1m |
| `--size` | Test file size | 512M, 1G |
| `--numjobs` | Number of concurrent jobs | 1, 4, 8 |
| `--ioengine` | IO engine | libaio, sync |
| `--direct=1` | Direct IO (bypass cache) | 1 |
| `--runtime` | Test runtime (seconds) | 60 |
| `--group_reporting` | Aggregate report | Enabled |
| `--rwmixread` | Read percentage in mixed read/write | 70 (means 70% read, 30% write) |

### Result Interpretation

Key FIO output metrics:

- **BW (Bandwidth)**: Bandwidth, in KB/s or MB/s
- **IOPS**: I/O operations per second
- **lat (latency)**: Latency, in usec (microseconds) or msec (milliseconds)
- **clat (completion latency)**: Completion latency, the most important metric

Example output:
```text
seq_write_4k: (groupid=0, jobs=1): err= 0: pid=1234: Mon Jan  1 00:00:00 2024
  write: IOPS=50.5k, BW=197MiB/s (207MB/s)(11.5GiB/60001msec)
    slat (usec): min=3, max=100, avg= 5.23, stdev= 2.15
    clat (usec): min=50, max=5000, avg=180.50, stdev=85.20
     lat (usec): min=55, max=5010, avg=185.73, stdev=85.80
```

## UFS Reliability Assessment (Lifetime Analysis)

Because UFS wear leveling algorithms differ among manufacturers, UFS lifetime is related to the specific model, and the lifetime must be determined based on the specific UFS device datasheet.

### Checking UFS Health Status

The Linux system automatically updates the health status nodes under the UFS device after each boot:

```shell
# Check UFS reserved block status
cat /sys/devices/platform/soc/*ufs/health_descriptor/eol_info
# Return value: 0x1 indicates reserved block status is normal

# Check UFS lifetime estimation A
cat /sys/devices/platform/soc/*ufs/health_descriptor/life_time_estimation_a

# Check UFS lifetime estimation B
cat /sys/devices/platform/soc/*ufs/health_descriptor/life_time_estimation_b
```

### Health Status Parameter Description

| Node | Description | Normal Range | Notes |
|------|------|----------|------|
| `eol_info` | Reserved block status | 0x01 | 0x01=normal (less than 90% of reserved blocks consumed); 0x02=warning (90% or more of reserved blocks consumed); 0x03=critical (reserved blocks exhausted, device end of life) |
| `life_time_estimation_a` | Lifetime estimation A | 0x01-0x09 | 0x01=within 10% consumed, each increment of 1 consumes another 10%; 0x0A=90-100% consumed (approaching end of life, need to plan material replacement); 0x0B and above=exceeded expected lifetime |
| `life_time_estimation_b` | Lifetime estimation B | 0x01-0x09 | 0x01=within 10% consumed, each increment of 1 consumes another 10%; 0x0A=90-100% consumed (approaching end of life, need to plan material replacement); 0x0B and above=exceeded expected lifetime |

For the meaning of specific values, refer to the Device Health Descriptor definition in the UFS device datasheet.

## Advanced Usage

### UFS Hardware Partition (LUN) Configuration

The hardware partition (LUN) layout of a UFS chip is stored in the chip's Configuration Descriptor and is retained after power loss. Some manufacturers' chips (such as Samsung and Phison) are configured with hardware partitions at the factory, while other chips need to be configured in production or manually.

The purpose of configuring LUNs: divide UFS into regions for different purposes (boot LUN, user LUN, etc.). Some bootroms only recognize boot LUNs. If no boot LUN is configured, U-Boot logically cannot find a writable LUN, causing flashing to fail; SPL also cannot find a readable LUN, causing boot to fail.

The standard partitioning scheme for the RDK platform consists of three hardware partitions:

| LUN | Purpose | Size | Medium |
|-----|------|------|------|
| LUN0 | Main data partition | All remaining disk space | Calculated based on chip capacity |
| LUN1 | boot partition A | 32MB (0x18 logical areas) | SLC |
| LUN2 | boot partition B | 32MB (0x18 logical areas) | SLC |

To ensure data stability in the boot partitions, LUN1/LUN2 are generally configured to use SLC medium (Note: BIWIN chips do not support SLC; configuration will fail and the Normal mode must be kept).

#### LUN Configuration Parameters (Configuration Descriptor)

Reference configuration items (for details, refer to D-Robotics internal document "S100 BIWIN Chip UFS LUN Configuration Debugging Record"):

| Category | Descriptor Offset | Field Name | Value | Description |
|------|-----------|--------|-----|------|
| Header | 0x03 | bBootEnable | 0x01 | Enable Boot LUN |
| LUN0 | 0x16+0x00 | bLUEnable | 0x01 | LUN0 enabled |
| LUN0 | 0x16+0x04 | dNumAllocUnits | Max - 0x30 | Main space of the enhanced area (mathematical formula; needs to be calculated based on the chip's actual maximum logical block count, see the description below) |
| LUN1 | 0x30+0x00 | bLUEnable | 0x01 | LUN1 enabled |
| LUN1 | 0x30+0x01 | bBootLunID | 0x01 | Boot LUN A |
| LUN1 | 0x30+0x04 | dNumAllocUnits | 0x18 | 24 allocation units (0x18 is hexadecimal) |
| LUN2 | 0x4A+0x00 | bLUEnable | 0x01 | LUN2 enabled |
| LUN2 | 0x4A+0x01 | bBootLunID | 0x02 | Boot LUN B |
| LUN2 | 0x4A+0x04 | dNumAllocUnits | 0x18 | 24 allocation units |
| LUN1/LUN2 | 0x30+0x03 / 0x4A+0x03 | bMemoryType | 0x00 or 0x03 | 0x00=Normal (use this value for BIWIN chips); 0x03=SLC mode (recommended) |
| LUN1/LUN2 | 0x30+0x08 / 0x4A+0x08 | bDataReliability | 0x00 or 0x01 | 0x01=enable Reliable Write (BIWIN chips do not support it; keep 0x00) |
| LUN0/LUN1/LUN2 | each +0x0A | bProvisioningType | 0x00 | Thin (BIWIN chips only support Thin) |

**LUN0 Capacity Calculation**: The maximum logical block count can be obtained by searching for `dEnhanced1MaxNAllocU` in the UFS chip spec. Take a 256GB chip (0xEE5E) as an example; LUN1/LUN2 each use 0x18: LUN0 = `0xEE5E - 0x18 - 0x18 = 0xEE2E`.

Meanings of key field values:

| Field | Value | Meaning |
|------|-----|------|
| bProvisioningType | 0x00 | Thin Provisioning: physical resources allocated on demand, high space utilization, suitable for user data partitions |
| | 0x01 | Full Provisioning: 1:1 mapping of logical/physical space, predictable performance, suitable for latency-sensitive scenarios |
| | 0x02 | RAW Provisioning: the host directly manages physical addresses; generally not supported by UFS devices |
| bDataReliability | 0x00 | Reliability protection disabled; writes may lose data due to internal device errors |
| | 0x01 | Reliable Write: guarantees write atomicity, no partial write state |
| bMemoryType | 0x00 | Normal: standard NAND mode, highest capacity density |
| | 0x01/0x02/0x04 | Enhanced Type 1/2/4: enhanced reliability mode, lower capacity density |
| | 0x03 | Enhanced Type 3: SLC mode, each cell of TLC NAND stores only 1 bit |
| | 0x0F | RPMB Type: used only for RPMB LUN |

#### Onboard Configuration Method: ufs-config.sh

The UFS configuration tool is `ufs-config.sh`. Its source path in this SDK is `hobot-utils/debian/usr/bin/ufs-config.sh`, and on the board it is located at `/usr/bin/ufs-config.sh` (provided by the hobot-utils package). The script reads and writes the Configuration Descriptor through `ufs-utils` (see the "Debugging Methods" section) to complete the configuration.

```shell
# Run on the board (after configuration, the image needs to be re-flashed)
ufs-config.sh lun
```

The script automatically: reads the chip's `dEnhanced1MaxNAllocU` to calculate the LUN0 capacity, enables LUN0 (Thin Provisioning) and LUN1/LUN2 (0x18 allocation units each, SLC, bDataReliability=0x01), and enables bBootEnable.

**Notes**:

- After LUN configuration is complete, you need to boot via DFU and then re-flash the image on UFS through fastboot in U-Boot (for the flashing method, refer to the flashing documentation)
- This script is intended for debugging operations; production lines are recommended to use a chip programmer for configuration (see the next section)
- Some chips (such as BIWIN) have limited support for SLC, bDataReliability, and bProvisioningType, so the script's default parameters may fail to configure them; adjust them according to the table above

#### Production Line Configuration Method: Chip Programmer

During production line flashing, a chip programmer (programming mode) writes the Configuration Descriptor to the chip to complete LUN configuration. The field names in the interface vary by chip programmer vendor; configure according to the field values in the table above. This configuration is retained after power loss and only needs to be configured once.

#### Verifying LUN Configuration Results

```shell
# Read the Configuration Descriptor (type 1) and check each LUN field
ufs-utils desc -t 1 -r -p /dev/bsg/ufs-bsg0
```

Verification points: `bBootEnable = 0x01`; the `bLUEnable = 0x01` of Config 0/1/2 Unit Descriptor and `bBootLunID` are 0/1/2 respectively; the `dNumAllocUnits` of LUN0 matches the calculated value; the `dNumAllocUnits = 0x18` and `bMemoryType = 0x03` (SLC) of LUN1/LUN2; the `bLUEnable = 0x00` (unused) of LUN3-7.

## Adapting New UFS Devices

When adapting a new model of UFS device, follow these requirements:

### Hardware Compatibility Requirements

| Item | Requirement |
|------|------|
| UFS Protocol Version | Compliant with V2.1, V3.0, or V3.1 standards |
| Electrical Characteristics | Level compatible with the UFS controller |
| Package Dimensions | Meet PCB layout requirements |

### Software Adaptation Steps

1. **Confirm that the UFS device complies with standard protocols**
   - Verify that the device supports UFS 2.1/3.0/3.1 standards
   - Confirm UniPro and M-PHY version compatibility

2. **Adjust PHY parameters**
   - MPHY parameters may need to be adjusted according to the electrical characteristics of different UFS devices
   - Configure appropriate `tx_eq_main_pre_post` parameters in DTS
   - Adjust the reference clock frequency `ref-clk-freq` if necessary

3. **Verify signal integrity**
   - Use an oscilloscope to check signal quality
   - Ensure signal integrity in HS-G4 mode

4. **Perform compatibility testing**
   - Execute read/write stress tests
   - Verify power management functionality
   - Check hot-swap protection (although UFS does not support hot-swap)

## FAQ

When troubleshooting specific issues, first confirm the following general items:

1. **Power Management**: UFS supports multiple low-power modes; ensure the power domain configuration is correct
2. **Clock Configuration**: UFS requires a stable reference clock; 26MHz is used by default
3. **Signal Integrity**: Pay attention to PCB trace design and impedance matching in high-speed mode
4. **Temperature Effects**: MPHY calibration values vary with temperature; ensure operation within the valid temperature range
5. **Hot-Swap**: UFS does not support hot-swap; ensure the device is properly connected before power-on

### Block Device Node /dev/sda Does Not Appear (UFS Not Recognized)

**Cause**: The UFS device is not correctly connected (UFS does not support hot-swap), or the driver is not correctly initialized.

**Solution**: Use `lsblk` to check block devices and `dmesg | grep -i ufs` to check the kernel log to confirm `ufshcd`-related output; confirm that the device is properly connected before power-on.

### UFS Read/Write Performance Is Lower Than Expected

**Cause**: Unstable reference clock, high-speed signal integrity issues, or incorrect testing methods.

**Solution**: Confirm that the 26MHz reference clock is stable and that the PCB traces meet the high-speed impedance requirements; for performance testing, re-test using the `fio` cases in the "Performance Testing" section on the correct partition.

## Reference Documents

- UFS Specification Version 2.1/3.0/3.1
- JEDEC Standard JESD220C
- UniPro Specification Version 1.61/1.8
- M-PHY Specification Version 3.1/4.1
- Linux Kernel Documentation: Documentation/admin-guide/ufs.rst, Documentation/scsi/ufs.rst
