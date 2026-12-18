---
sidebar_position: 1
title: "MCU Quick Start Guide"
description: "MCU Quick Start Guide"
---

# MCU Quick Start Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Scope

This chapter provides an overview of the MCU system, aiming to help readers quickly understand and master the relevant content so that they can carry out MCU1 development. Because MCU0 is responsible for booting Acore, MCU1, and power management, it is not recommended for customers to modify this part; the source code is not released by default, and D-Robotics-verified bin files are provided. This chapter only briefly explains the parts that may conflict with MCU1, aiming to help users avoid resource contention between MCU0 and MCU1 during development.

## Basic Information

The default configuration of the MCU system is as follows:

| Configuration Item | Default Value |
|---|---|
| Build toolchain | GCC (gcc-arm-none-eabi-10.3 to 2021.10) |
| MCU core | ARM R52+ (see the [ARM R52 technical reference manual](https://developer.arm.com/documentation/100026/latest)) |
| Operating system | FreeRTOS Kernel V10.0.1 |
| MCU composition | MCU0 (boots Acore/MCU1, power management, not open source) + MCU1 (business, open source, modifiable) |

## MCU Framework

<DocScope products="RDK S100">
MCU0 is the starting point for board boot and is of utmost importance, because MCU0 is responsible for booting Acore, MCU1, power management, and other functions. The Linux operating system running on Acore is an important carrier for customer function development, while the FreeRTOS operating system running on MCU1 safeguards customers' real-time tasks.
MCU1 is implemented through Linux's remoteproc framework: in Acore's sysfs, notifications are sent to MCU0 to control the startup and shutdown of MCU1. In addition, in the sleep mode of RDK S100, Acore notifies MCU0 to operate MCU1, implementing the low-power sleep function.
</DocScope>
<DocScope products="RDK S600">
MCU0 is the starting point for development board boot and is of utmost importance, because MCU0 is responsible for booting Acore, MCU1, power management, and other functions. The Linux operating system running on Acore is an important carrier for customer function development, while the FreeRTOS operating system running on MCU1 safeguards customers' real-time tasks.
MCU1 is implemented through Linux's remoteproc framework: in Acore's sysfs, notifications are sent to MCU0 to control the startup and shutdown of MCU1. In addition, in the sleep mode of RDK S600, Acore notifies MCU0 to operate MCU1, implementing the low-power sleep function.
</DocScope>
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/MCU_frame.png" alt="MCU Framework Diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Development Environment

Cross-compilation refers to developing and building software on a host, then deploying the built software to the development board to run. The host generally has higher performance and more memory than the development board, so it can build code efficiently and install more development tools.

### Host Build Environment Requirements

It is recommended to use the Ubuntu 22.04 operating system, keeping the same system version as RDK S100 to reduce dependency issues caused by version differences.

Install the following software packages on Ubuntu 22.04:

```c
sudo apt-get install -y build-essential make cmake libpcre3 libpcre3-dev bc bison \
                        flex python3-numpy mtd-utils zlib1g-dev debootstrap \
                        libdata-hexdumper-perl libncurses5-dev zip qemu-user-static \
                        curl repo git liblz4-tool apt-cacher-ng libssl-dev checkpolicy autoconf \
                        android-sdk-libsparse-utils mtools parted dosfstools udev rsync python3-pip scons

pip install "scons>=4.0.0"
pip install ecdsa
pip install tqdm
```

## MCU Repository and Full Package Build

The MCU source repository needs to be placed at the specified path in the SDK for the full package build script to use the local MCU source; otherwise, the build uses the precompiled MCU binaries in `source/bootloader`.

**Recommended path:** `source/mcu`

If the repository is placed at another path, you need to modify `SRC_MCU_DIR` in both `source/bootloader/device/rdk/<soc>/board_<soc>_debug.mk` and `board_<soc>_release.mk` (**both debug and release configurations must be modified**). Taking S600 as an example:

```c
# source/bootloader/device/rdk/s600/board_s600_debug.mk
export SRC_MCU_DIR="${HR_TOP_DIR}/../mcu"
```

The MCU firmware is built together with the miniboot package. Related deb packages include `hobot-miniboot`, `hobot-utils`, and `hobot-configs`. The build command is as follows:

```shell
./mk_debs.sh hobot-miniboot
```

Starting from RDKS600-V5.1.0, `./mk_debs.sh hobot-miniboot` includes GCC build support for MCU SBL by default.

:::info MCU0 Firmware
The MCU0 firmware source code is not released; D-Robotics-verified binary files are provided with the miniboot-related deb packages. To customize MCU0, contact [D-Robotics](mailto:developer@d-robotics.cc).
:::

## Build the MCU System

1. The build uses python3; the python3 version used for RDK S100/S600 development is 3.8.10;
2. The MCU1 image comes in two versions, debug and release. The debug version image contains debugging information, while the release version does not.

:::info Toolchain Download Instructions

The first build downloads the toolchain from the Arm official website and decompresses it (about 10 minutes). Poor network conditions may cause the toolchain download to fail or be incomplete. It is recommended to download the build toolchain in the following ways:
1. Click the [Toolchain download link](../../RDK.md#tools) to download the build toolchain.
2. Move the existing toolchain into /Build/ToolChain/Gcc/. The command to move the toolchain is as follows:

    `mv 工具链存储路径/工具链文件名 新代码/Build/ToolChain/Gcc/`

3. If a toolchain is detected during compilation, it will not be downloaded from the official website again.

:::

<DocScope products="RDK S100">
```shell
# Build MCU1 Debug version
cd mcu/Build/FreeRtos_mcu1
python build_freertos.py lite matrix B s100 mcu1 gcc debug

# Build MCU1 Release version
cd mcu/Build/FreeRtos_mcu1
python build_freertos.py lite matrix B s100 mcu1 gcc release
```
</DocScope>
<DocScope products="RDK S600">

```shell
# Build MCU1 Debug version
cd mcu/Build/FreeRtos_mcu1
python build_freertos.py lite matrix B s600 gcc mcu1 debug

# Build MCU1 Release version
cd mcu/Build/FreeRtos_mcu1
python build_freertos.py lite matrix B s600 gcc mcu1 release
```
</DocScope>

### Build Command Parameter Description

`build_freertos.py` parses parameters by position. The format is as follows:

```text
python build_freertos.py <mode> <config-section...> <soc> <compiler> [version] [optional-args]
```

| Parameter | Example | Description |
|---|---|---|
| `mode` | `lite` | Build mode; must be the first parameter; options are `lite`, `product`, `qualitytest`, `boot` |
| Configuration segment | `matrix B mcu1` | Non-reserved words; joined in order with `-` to determine which yaml file to read; `matrix B mcu1` corresponds to `lite-matrix-B-mcu1.yaml` |
| `soc` | `s100` or `s600` | Target chip; determines whether to read the configuration under `build_config/S100/` or `build_config/S600/` |
| `compiler` | `gcc` | Compiler; S600 supports only `gcc` |
| `version` | `debug` | Version type; can be omitted; `release` appends the `MCU_RELEASE` macro |

:::caution
The script does not validate the words in the "configuration segment". If a word is misspelled or ordered incorrectly, it does not report an error immediately; instead, it reads another yaml file based on the concatenated result, ultimately manifesting as failure to find the configuration file or building an unexpected configuration.
:::

## Build Success Indicators

<DocScope products="RDK S100">

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/build_success.png" alt="Build Success Indicator Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
</DocScope>
<DocScope products="RDK S600">
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/02_S600/01_basic_information/build_success.jpg" alt="Build Success Indicator Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
</DocScope>

### Build Output Directory

<DocScope products="RDK S100">

```c
output/
├── debug                               # This folder contains build outputs for the debug version
|    ├── objs                           # Generated i/s/o files
|    └── S100_MCU_SIP_V2.0              # Generated bin/map/elf and other files
|         ├── custom_compiler_flags.py
|         ├── S100_MCU_DEBUG.elf        # MCU1 boot file
|         ├── S100_MCU_DEBUG.map
|         ├── S100_MCU_SIP_V2.0.bin
├── objs                                # Generated i/s/o files; varies by build version
├── release                             # This folder contains build outputs for the release version
|    ├── objs                           # Generated i/s/o files
|    └── S100_MCU_SIP_V2.0              # Generated bin/map/elf and other files
```
</DocScope>
<DocScope products="RDK S600">

```c
output/
├── S600_MCU_DEBUG.map                  # debug link map (in the output root directory)
├── S600_MCU_RELEASE.map                # release link map (generated after release build)
├── objs -> output/debug/objs           # symbolic link to objs of the current build variant
├── inc/                                # Header files collected during build
├── debug/                              # Build outputs for the debug version
|    ├── objs/                          # Generated i/s/o files
|    └── S600_MCU_Matrix_V2.0/          # Firmware files such as elf/bin
|         ├── S600_MCU_RAW.bin
|         ├── S600_MCU_DEBUG.elf        # MCU1 boot firmware
|         ├── S600_MCU_DEBUG.bin
|         └── S600_MCU_Matrix_V2.0.bin
└── release/                            # release version, similar structure
     ├── objs/
     └── S600_MCU_Matrix_V2.0/
          ├── S600_MCU_RAW.bin
          ├── S600_MCU_RELEASE.elf      # MCU1 boot firmware (release)
          ├── S600_MCU_DEBUG.bin
          └── S600_MCU_Matrix_V2.0.bin
```

> Note: `.map` files are generated by the linker in the `output/` root directory for both debug and release builds, named `S600_MCU_DEBUG.map` / `S600_MCU_RELEASE.map` respectively; elf/bin files are moved to the `S600_MCU_Matrix_V2.0/` subdirectory under `debug/` or `release/` after post-processing.

</DocScope>

## MCU1 Startup/Shutdown Process

MCU1 startup/shutdown is implemented by Acore passing information to MCU0 through the remoteproc framework, which then starts/shuts down MCU1.

### MCU1 Startup Principle and Steps{#start_mcu1}

#### MCU1 Startup Principle

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/mcu1_start.png" alt="MCU1 Startup Principle Diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

#### MCU1 Startup Steps

The following startup process uses the debug version as an example. The release version is similar, with fewer log prints.

<DocScope products="RDK S100">
1. After the build process described above, building the debug version generates the S100_MCU_DEBUG.elf file in the S100_MCU_SIP_V2.0 folder (similar for the release version). This file is the firmware file for MCU1, so it needs to be pushed to the /lib/firmware directory on the board.
</DocScope>
<DocScope products="RDK S600">
1. After the build process described above, building the debug version generates the S600_MCU_DEBUG.elf file in the S600_MCU_Matrix_V2.0 folder (similar for the release version). This file is the firmware file for MCU1, so it needs to be pushed to the /lib/firmware directory on the board.
</DocScope>
For example: (the screenshots in this and the following steps use S100 as an example; S600 is similar)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/push_elf.png" alt="MCU1 Startup Step Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

2. Board-side startup process
<DocScope products="RDK S100">
```c
cd /sys/class/remoteproc/remoteproc_mcu0
echo S100_MCU_DEBUG.elf > firmware
echo start > state
```
</DocScope>
<DocScope products="RDK S600">
```c
cd /sys/class/remoteproc/remoteproc_mcu0
echo S600_MCU_DEBUG.elf > firmware
echo start > state
```
</DocScope>

Acore-side serial output

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/Acore_start_log.png" alt="MCU1 Startup Step Screenshot" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

MCU-side serial output

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/MCU_start_log.png" alt="MCU1 Startup Step Screenshot" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### MCU1 Shutdown Principle and Steps

#### MCU1 Shutdown Principle

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/mcu1_stop.png" alt="MCU1 Shutdown Principle Diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

#### MCU1 Shutdown Steps

The following shutdown process uses the debug version as an example. The release version is similar, with fewer log prints.
(The subsequent examples use S100 as an example; S600 is similar)
<DocScope products="RDK S100">
```c
cd /sys/class/remoteproc/remoteproc_mcu0
echo S100_MCU_DEBUG.elf > firmware
echo stop > state
```
</DocScope>
<DocScope products="RDK S600">
```c
cd /sys/class/remoteproc/remoteproc_mcu0
echo S600_MCU_DEBUG.elf > firmware
echo stop > state
```
</DocScope>
After normal shutdown, the serial logs print as shown in the figure below.
Acore-side serial output

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/Acore_stop_log.png" alt="MCU1 Shutdown Step Screenshot" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

MCU-side serial output

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/MCU_stop_log.png" alt="MCU1 Shutdown Step Screenshot" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
<br/>
:::caution
After stopping MCU1, if you need to start MCU1 again, you must wait until the system enters wfi mode before starting MCU1 again, as shown in the figure below. Explanation: This avoids reloading the firmware to the mcu sram location when starting MCU1 before the system enters wfi mode, which overwrites the previous code location and causes the system to run out of control and hang.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/mcu1_enter_wfi.png" alt="MCU1 Shutdown Step Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
:::

## MCU0/MCU1 Module Division

The entire MCU system contains modules such as ICU, RTC, IPC, Port, and CAN, but for the convenience of user development, the functions are divided as shown below.
<DocScope products="RDK S100">
|Module|Module Location|
|----|---------------|
|ppslcu|MCU0|
|port|MCU0|
|uart|MCU0/MCU1|
|log|MCU0/MCU1|
|shell_init|MCU0/MCU1|
|mDma|MCU0/MCU1|
|I2C|MCU0: i2c6, i2c7/MCU1: i2c8, i2c9|
|tca9539|MCU0|
|ICU|MCU0|
|GPT|MCU0|
|pmic|MCU0|
|fls_init|MCU0|
|otaflash|MCU0|
|ipc|MCU0: instance8/MCU1: instance0(other instances not divided, all available)|
|crypto|MCU0|
|pvt|MCU0|
|canGW|MCU1|
|Rtc|MCU0|
|RTC_pps|MCU0|
|Eth_Init|MCU1|
|Scmi|MCU0|
</DocScope>
<DocScope products="RDK S600">
|Module|Module Location|
|----|---------------|
|ppslcu|MCU0|
|port|MCU0|
|uart|MCU0/MCU1|
|log|MCU0/MCU1|
|shell_init|MCU0/MCU1|
|mDma|MCU0/MCU1|
|I2C|MCU0/MCU1|
|tca9539|MCU0|
|ICU|MCU0|
|GPT|MCU0|
|pmic|MCU0|
|fls_init|MCU0|
|otaflash|MCU0|
|ipc|MCU0: instance8/MCU1: instance0|
|crypto|MCU0|
|pvt|MCU0|
|Rtc|MCU0|
|RTC_pps|MCU0|
|Eth_Init|MCU1|
|Scmi|MCU0|
|Can|MCU1:Can1, Can2, Can3, Can4, Can10|
</DocScope>

## MCU Debug Functions on sysfs

MCU sysfs nodes are located under `/sys/class/remoteproc/remoteproc_mcu0` and `/sys/class/remoteproc/remoteproc_mcu1`. Common nodes are as follows:

| Node | Description |
|---|---|
| `alive` | Status of MCU0/MCU1, with values `alive` or `dead`; the status updates once every 1s, so reading has a 1s delay |
| `taskcounter` | Time elapsed since the MCU started, in seconds |
| `mcu_version` | MCU version information, including whether it is a debug or release version, and the build time |
| `cpuloads` | Task status, priority, remaining stack, run count (FreeRTOS tickcount), and usage of each task on MCU0/MCU1, which can be used for debugging; can only be obtained when MCU0/MCU1 is **powered on**, and reading has a 1s delay because a large amount of data is copied to the sysfs output buffer |

remoteproc-related nodes:

| Node | Description |
|---|---|
| `firmware` | Firmware name used by MCU0 to start MCU1. At startup, Linux searches for a file with the same name in the board's `/lib/firmware` directory and loads it to the corresponding location |
| `name` | Node name: mcu0 is `soc:remoteproc_mcu0`, mcu1 is `soc:remoteproc_mcu1` |
| `state` | Status of the remoteproc subsystem. After starting MCU1 via the `remoteproc_mcu0` node, it becomes `running`; when not started, it is `offline` |
| `sbl_version` | SBL version information and build time; can only be viewed under `remoteproc_mcu0` |
| `recovery` | Whether coredump register information can be obtained after the MCU crashes. This function is enabled under normal circumstances; for usage, see [MCU ramdump](./13_mcu_ramdump.md) |
| `uevent` | Device type, which is `DEVTYPE=remoteproc` |

Unsupported nodes:

- `timesync`: Needed for time synchronization between master and slave devices; the MCU does not support this function.

:::info The information in the images may vary with version updates; the examples in this document are for reference only.
:::
1. System status `alive`:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/alive_state.png" alt="MCU Debug Functions on sysfs Diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

2. System uptime `taskcounter`:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/taskcounter_state.png" alt="MCU Debug Functions on sysfs Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

3. MCU version `mcu_version`:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/mcu_version.png" alt="MCU Debug Functions on sysfs Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

4. SBL version `sbl_version`:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/sbl_version.png" alt="MCU Debug Functions on sysfs Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

5. MCU serial log:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/log2.png" alt="MCU Debug Functions on sysfs Screenshot" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

6. MCU task load `cpuloads`:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/cpuload.jpg" alt="MCU Debug Functions on sysfs Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## MCU Serial Port Usage

<DocScope products="RDK S100">
If RDK S100 uses the following connection method, the mcu serial port and the Acore serial port share one serial port. Check by yourself: Device Manager -> Ports -> MCU-COM -> baud rate 921600
</DocScope>
<DocScope products="RDK S600">
If RDK S600 uses the following connection method, the mcu serial port and the Acore serial port share one serial port. Check by yourself: Device Manager -> Ports -> MCU-COM -> baud rate 921600
</DocScope>

<DocScope products="RDK S100">
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/MCU_COM1.jpg" alt="MCU Serial Port Usage Diagram" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
</DocScope>
<DocScope products="RDK S600">
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/02_S600/01_basic_information/S600_SerialCOM.jpg" alt="MCU Serial Port Usage Diagram" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
</DocScope>

## MCU0 Flashing Process

### Manual Flashing

#### Non-Empty Board Flashing

1. Power on the development board, press and hold the `enter` key on the board-side Acore serial port to enter U-Boot (you must keep pressing it)
```c
fastboot 0
```
2. Find the corresponding MCU0 image in the output_sysmcu/ directory of the built MCU0 image (MCU0 code is provided only in the commercial version). Here, the S100 MCU0 is used as an example.
```c
fastboot oem interface:mtd
/* Compiled S100 MCU0 image: MCU_S100_SIP_V2.0.img */
/* Compiled S600 MCU0 image: MCU_S600_Matrix_V2.0.img */
fastboot flash MCU_a "xxx/MCU_S100_SIP_V2.0.img"
fastboot flash MCU_b "xxx/MCU_S100_SIP_V2.0.img"
```

#### Empty Board Flashing

**For empty board flashing, use XBurn to flash the specified area and specify `miniboot_flash`**

<DocScope products="RDK S100">

For XBurn flashing of specified areas, refer to the [Flashing Specified Areas](../../01_Quick_start/03_install_os_and_setup/02_burn.md#flash-specific-regions) section.

</DocScope>
<DocScope products="RDK S600">

For XBurn flashing of specified areas, refer to the [Flashing Specified Areas](../../01_Quick_start/03_install_os_and_setup/02_burn.md#flash-specific-regions) section.

</DocScope>

## MCU0 Custom Development Key Points

MCU0 is responsible for booting Acore, MCU1, and power management, and its source code is not released. The following content is strongly related to actual hardware design and needs to be confirmed when customers customize the baseboard; the relevant code is in the enterprise edition code package. For the directory description, see [Introduction to MCU Code Package Structure](/Advanced_development/mcu_development/code_release).

<DocScope products="RDK S600">

### Power Functional Safety (S600)

S600 adds lightweight power functional safety monitoring on the Acore peripheral power supply: when an abnormality occurs on a power indicator pin, MCU0 triggers a forced full-system shutdown.

| Monitored Signal | Pin | Description |
|---|---|---|
| `VDD_PERI_PG` | MCU GPIO 34 | PG (Power Good) indicator for the Acore peripheral power supply |
| `VDD_AON_PERI_PG` | MCU GPIO 26 | PG indicator for the AON domain peripheral power supply |

The implementation code is `mcu/Service/Power/src/PowerMon.c`. The two PG interrupt service routines call `hb_PM_RequestSt(SYSSTATE_SHUTDOWN_ACTTION_IT)` to request a full-system shutdown after detecting an abnormality.

If the customer baseboard does not include these two power monitoring signals, the corresponding implementations need to be changed to empty implementations (keep the function names and signatures, leave the function bodies empty):

```c
#include "PowerMon.h"
#ifdef __cplusplus
extern "C"{
#endif

void PwrMon_Init(void)
{
}

void PwrMon_Enable(void)
{
}

void PwrMon_Disable(void)
{
}

uint8_t PwrMon_IsAllowed(void)
{
    return 0;
}

/** MCU[26] - VDD_AON_PERI_PG */
void Icu_Gpio_Channel_0_26_ISR(void)
{
}

/** MCU[34] - VDD_PERI_PG */
void Icu_Gpio_Channel_1_2_ISR(void)
{
}

#ifdef __cplusplus
}
#endif
```

:::info
In `PowerMon.c`, there are also `Icu_Gpio_Channel_1_31_ISR()` (MCU[63]) and `Icu_Gpio_Channel_2_0_ISR()` (MCU[64]). The source code comments state that these two detection pins are hardware-unreliable and currently do not trigger power-off.
:::

</DocScope>

### Wakeup Source Control

MCU0 supports two wakeup sources: RTC and GPIO. To wake the whole system through peripherals such as USB or Wi-Fi, connect the peripheral's `WAKE_HOST` (used to wake the Host) signal to an AON_GPIO pin, and configure the corresponding AON_GPIO as a wakeup source. For specific connections, refer to the hardware reference design.

The interfaces for setting wakeup sources are located in `Include/SystemPower.h`:

| Interface | Description |
|---|---|
| `SysPower_RtcWakeupSet(uint32 WakeupTime)` | Sets the RTC wakeup time |
| `SysPower_GpioWakeupSet(uint32 GpioIdx, uint32 Type, uint32 Polarity)` | Sets a GPIO wakeup source; `GpioIdx` is the GPIO number of the AON subsystem, which can be obtained from the Pinlist |

The code package provides the `wakeupsource` command for verifying wakeup source settings.

<DocScope products="RDK S600">

### BPU Bandwidth Throttling (HQB)

MCU0 limits the DDR bandwidth available to main-domain modules such as BPU through HQB (QoS) registers. The S600 configuration code is located in `mcu/McalCdd/Common/Power/S600/driver/src/cmn_lld/src/S600_cmn.c`, with the entry point `HQB_init()`, which calls `HQB_ddr_perf_config()` and `HQB_sram_perf_config()` respectively by DDR/SRAM NID.

This register involves DDR bandwidth allocation, and the register addresses of S600 and S100 are not the same. If adjustment is needed, contact [D-Robotics](mailto:developer@d-robotics.cc) first for confirmation; do not copy S100 configuration values directly.

</DocScope>

## MCU1 Undefined/Abort Exception Handling Principle

<DocScope products="RDK S100">

Under normal circumstances, after the system enters an Undefined/Abort exception, it enters the exception handling and context saving process. RDK S100 cannot independently perform hardware power-on/off for MCU1, so the MCU1 remoteproc stop/start process and the synchronous Undefined/Abort exception handling process need to be understood separately.

</DocScope>
<DocScope products="RDK S600">
Under normal circumstances, when the system enters an undefined/abort exception, it eventually enters an infinite loop state. It can operate normally again only by re-executing the power-on/off process. Because RDK S600 cannot independently power on/off MCU1, the system flow needs to be modified to achieve the above expectation.
</DocScope>

<DocScope products="RDK S100">

### Path 1: remoteproc software stop/start (daily start/stop)

After Acore executes `echo stop > state` via sysfs, MCU0 triggers an inter-core interrupt, and MCU1 clears the running flag and enters STANDBY or deep sleep; the next time `echo start > state` is executed, MCU1 starts again in software.

In MCU1, core0 stop/deepsleep is mainly handled by Cross_Core_Ins0 / Cross_Core_Ins2, and core1 stop/deepsleep is mainly handled by Cross_Core_Ins3 / Cross_Core_Ins5. The relevant code is located in:

- `mcu/Target/Target_S100/Target-hobot-lite-freertos-mcu1/target/FreeRtosOsHal/Isr_Hal.c`
- `mcu/Target/Target_S100/Target-hobot-lite-freertos-mcu1/target/main.c`

Code example:

```c
void Os_Isr_Cross_Core_Ins0_Isr(void)
{
  LogSync("mcu1: %s!\r\n",__func__);
  power_on = 0;
  ClearCrossCoreISR0();
  if (exception_on)
  {
    exception_on = 0;
  }
}

void Os_Isr_Cross_Core_Ins3_Isr(void)
{
  LogSync("mcu1: %s!\r\n",__func__);
  power_on_core1 = 0;
  ClearCrossCoreISR3();
  if (exception_on_core1)
  {
    exception_on_core1 = 0;
  }
}
```

### Path 2: Synchronous Undefined/Abort Exceptions

In the `startup.s` of RDK S100 MCU1, the EL1 exception vector table entries are `call_EL1_Undefined_Handler` / `call_EL1_Abort_Handler`, rather than `EL1_Undefined_Handler` in `main.c`.

Undefined exceptions directly enter `Os_SaveCrashDump0` to save a crash dump; Prefetch/Data Abort first calls `User_Abort_Handler_pre` / `User_Abort_Handler` to record fault information, and then enters `Os_SaveCrashDump0`.

Abort handling also has a recoverable branch: when `User_Abort_Handler` returns 2 (debug exception), it does not enter `Os_SaveCrashDump0`, but returns to the original instruction to continue execution (`skip_fault` label in `startup.s`); therefore, this type of exception does not produce a crash dump.

Code example:

```asm
EL1_core_exceptions_table:
    b   EL1_Reset_Handler
    b   call_EL1_Undefined_Handler
    ldr pc, =vPortSVCDispatcher
    b   call_EL1_Prefetch_Handler
    b   call_EL1_Abort_Handler
    b   EL1_DefaultISR
    ldr pc, =vPortInterruptDispatcher
    b   EL1_FIQ_Handler

call_EL1_Undefined_Handler:
    push {r0}
    mov r0, #(0x100*1+18)
    b Os_SaveCrashDump0

call_EL1_Abort_Handler:
    STMFD SP! , {R0-R12,LR}
    ...
    bl User_Abort_Handler
    ...
    b Os_SaveCrashDump0
```

</DocScope>

<DocScope products="RDK S600">

Specific principle: RDK S600 MCU1 involves **two independent paths**.

**Path 1: remoteproc software stop/start (daily start/stop)**

After Acore executes `echo stop > state` via sysfs, MCU0 triggers inter-core interrupt Ins0. MCU1 clears the running flag and puts core1 into STANDBY or deep sleep; the next time `echo start > state` is executed, MCU1 starts again in software. The relevant code is located in `Target/Target_S600/Target-hobot-lite-freertos-mcu1/target/FreeRtosOsHal/Isr_Hal.c` and `main.c`:

```c
/* Isr_Hal.c */
void Os_Isr_Cross_Core_Ins0_Isr(void)
{
  LogSync("mcu1: %s!\r\n", __func__);
  power_on_core1 = 0;
  power_on = 0;
  ClearCrossCoreISR0();
  if (exception_on)
  {
    exception_on = 0;
  }
}

/* main.c — core1 branch (excerpt) */
while (1) {
    if (0 == power_on_core1) {
        Os_Disable_Can4_DataIsr();
        /* ... disable Can6~Can10 ... */
        if (1 == deep_sleep_core1) {
            LogSync("core1 enter deepsleep...\r\n");
            Mcu1_Enter_Sleep_Core1();
        } else {
            LogSync("core1 enter stop...\r\n");
            STANDBY();
        }
    }
}
```

**Path 2: Synchronous Undefined/Abort Exceptions**

In `startup.s`, the EL1 exception vector table entries are `call_EL1_Undefined_Handler` / `call_EL1_Abort_Handler`, and **not** the `EL1_Undefined_Handler` in `main.c`. Synchronous exceptions record fault information through `User_Undefined_Handler` / `User_Abort_Handler` in `HorizonHook.c`, and then enter `Os_SaveCrashDump0` to save a crash dump:

```c
/* HorizonHook.c — Undefined exception (excerpt) */
uint32 User_Undefined_Handler(void *reg)
{
    LogSync("[MCU%u Core%u] Enter Undefined Instruction Handler!!!\r\n",
            (unsigned int)cluster_id, (unsigned int)core_id);
    LogSync("Estimated undefined fault PC: 0x%x\r\n", fault_pc);
    /* ... print instruction and context ... */
    return 1u;
}
```

Abort handling also has a recoverable branch: when `User_Abort_Handler` returns 2 (debug exception), it does not enter `Os_SaveCrashDump0`, but returns to the original instruction to continue execution (see the `skip_fault` label in `startup.s`); therefore, this type of exception does not produce a crash dump.

:::info About the exception handling functions in main.c

Although `S600_Exception_Handler`, `EL1_Undefined_Handler`, and `EL1_Abort_Handler` are defined in `main.c`, the current **EL1 exception vector table does not jump to these functions**, and they are not part of the actual execution path for the synchronous exceptions above. This issue has been recorded and is planned to be fixed in the next version of the MCU code.

:::

</DocScope>

## Introduction to the MCU1 main Function

The main function is the key code after entering the system. MCU1 currently distinguishes the initialization flow of core0 and core1 according to `GetCurrentCoreID()`. core0 is responsible for initializing major peripherals, log, version information, GIC WAKER, interrupt affinity, and FreeRTOS tasks;
<DocScope products="RDK S100">
core1 is responsible for Can5~Can9 data interrupts, inter-core interrupts, and the stop/deepsleep flow.
</DocScope>
<DocScope products="RDK S600">
core1 is responsible for Can4 and Can6~Can10 data interrupts, inter-core interrupts, and the stop/deepsleep flow.
</DocScope>

<DocScope products="RDK S100">

The following code is an excerpt of the key logic in the current RDK S100 MCU1 main function. Do not delete the relevant initialization code arbitrarily; otherwise, startup, remoteproc stop/start, Can interrupts, or low-power flows may become abnormal.

```c
int main(void)
{
    unsigned long core_id = GetCurrentCoreID();

    if (core_id == 0) {
        /* core0 execution logic:
         * Ipc_MainPowerUp, Can2Atcm_Init, PpsIcu_Irq_Init, Uart_Init,
         * Initialization such as Log_Init, Shell_Init, Version_into_AonSram.
         */
        LogSync("MCU FreeRtos Lite Init Success!\r\n");

        /* Configure gicr0/gicr1 WAKER, preserving bit3 and bit0 */
        /* ... read/write GIC WAKER registers such as 0x22100014, 0x22120014 ... */

        FreeRtos_Irq_Init();
        SetCanInterruptAffinity(1);
        SetIPCInterruptAffinity(1);
        SetCrossCoreInterruptAffinity(1);
        FreeRtos_Task_Init();

        for(;;){};
    } else if (core_id == 1) {
        /* core1 execution logic:
         * Enable Can5~Can9 data interrupts and Cross_Core_Ins3/4/5.
         */
        __asm__ volatile("cpsie i");
        __asm__ volatile("cpsie f");

        while(1) {
            if(0 == power_on_core1) {
                /* Disable Can5~Can9 data interrupts before stop/deepsleep */
                /* ... Os_Disable_Can5_DataIsr() ~ Os_Disable_Can9_DataIsr() ... */

                if(1 == deep_sleep_core1) {
                    Mcu1_Enter_Sleep_Core1();
                } else {
                    InvalidateCache();
                    STANDBY();
                }
            } else {
                __asm__ volatile("wfe");
            }
        }
    }
}
```

</DocScope>
<DocScope products="RDK S600">

```c
int main(void)
{
    unsigned long core_id = GetCurrentCoreID(); /* Get the core id on which the current cluster is running */
    if (core_id == 0) {             /* core0 execution logic */
        /* ... Ipc_MainPowerUp, Disable_AonTimer, Can2Atcm_Init, Uart_Init,
              Log_Init, Version_into_AonSram, etc. ... */
        LogSync("MCU1 FreeRtos Lite Init Success!\r\n");

        uint32_t gicr0_waker_addr = 0x22100014; /* Configure gicr0 WAKER, preserving bit3 and bit0 */
        /* ... read/write gicr0 WAKER register ... */

        uint32_t gicr1_waker_addr = 0x22120014; /* Configure gicr1 WAKER, preserving bit3 and bit0 */
        /* ... read/write gicr1 WAKER register ... */

        FreeRtos_Irq_Init();
        SetCanInterruptAffinity(1);       /* Bind Can interrupts to core1; core1 does not need to enable them individually */
        SetIPCInterruptAffinity(1);
        SetCrossCoreInterruptAffinity(1); /* Bind inter-core interrupts to core1 */
        FreeRtos_Task_Init();

        for(;;){};
   } else if (core_id == 1) {         /* core1 execution logic */
        Os_Enable_Cross_Core_Ins3_DataIsr();
        __asm__ volatile("cpsie i");
        __asm__ volatile("cpsie f");

        while(1) {
            if(0 == power_on_core1)
            {
                Os_Disable_Can4_DataIsr();
                /* ... disable Can6~Can10 ... */

                if(1 == deep_sleep_core1)
                {
                    Mcu1_Enter_Sleep_Core1(); /* Enter deep sleep */
                }
                else
                {
                    STANDBY();              /* Enter WFI/STANDBY */
                }
            }
        }
        for(;;){};
   }
}
```

</DocScope>

## Introduction to MCU Log

The MCU provides basic log output functionality, mainly used for debugging and recording operating status. The current version of the Log module supports outputting information through formatted strings, making it easy for developers to quickly locate problems and view variable states during debugging. On the Acore side, MCU0 and MCU1 log information can be viewed through the `/proc/remoteproc_mcu0` and `/proc/remoteproc_mcu1` nodes.

Taking obtaining MCU1 serial log information as an example, as shown in the figure below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/basic_information/log2.png" alt="Introduction to MCU Log Screenshot" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Currently, the formatted output types supported by MCU Log include:
- %s — string
- %d — decimal signed integer
- %u — decimal unsigned integer
- %x — hexadecimal lowercase format
- %X — hexadecimal uppercase format
- %c — single character

Formatted output types other than the above are not supported at present. Future versions will gradually expand support for more data types and formats to meet richer debugging needs.

## FAQ

### First compilation: toolchain download fails or is incomplete

**Cause**: The first compilation downloads and decompresses the toolchain from the Arm official website; poor network conditions may cause the download to fail.

**Solution**: Manually download the build toolchain, move the toolchain to the `Build/ToolChain/Gcc/` directory of the code, and then rebuild. When an existing toolchain is detected during compilation, it will no longer be downloaded from the official website.

### Starting MCU1 immediately after stopping it causes the system to run out of control and hang

**Cause**: Starting MCU1 before the system enters wfi mode reloads the firmware to MCU SRAM, overwriting the previous code location.

**Solution**: After stopping MCU1, you must wait until the system enters wfi mode before executing start MCU1.
