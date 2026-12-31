---
title: "Flashing Steps"
sidebar_position: 2
description: "Steps for flashing the RDK S100/S600 system image with XBurn"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# Flashing Steps

Flashing is the process of writing the RDK OS system image to the storage medium of the development board.

During the operation, select a download mode based on the device state, then use XBurn to write the image to the development board's storage medium. The firmware preinstalled at the factory is a test version; you must flash the latest image again before the device can be used normally. After flashing is complete, the development board powers on and enters the Ubuntu desktop; follow [System Status Query](./system_status.md) to confirm the version and board model.

## Prerequisites

Before you start flashing, confirm that you have completed:

- [ ] [Flashing Preparation](./instruction.md): download the image, install XBurn, connect the Type-C data cable, and complete the environment preparation.
- [ ] Selected a download mode based on the device state (see [Download Mode](#download-modes)).

<DocScope products="RDK S100">

- [ ] Set the [SW3 switch](/Quick_start/hardware_introduction/rdk_s100#boot-device-selection-sw3) to boot from the onboard eMMC; booting from an M.2 NVMe SSD is not supported yet.

</DocScope>

<DocScope products="RDK S600">

- [ ] Set the **BOOT DIP switch** according to the target storage medium (see the boot disk selection in [Flash the Full Image](#flash-the-full-image)).

</DocScope>

:::warning Warning
Flashing erases the system on the board, so confirm that the data on the board has been backed up first. To avoid flashing interruption or eMMC damage caused by power loss, do not disconnect power from the development board during the entire flashing process, and do not unplug the Type-C data cable.
:::

## Procedure

Steps 2 and 3 are two ways to enter the download mode. Choose **one of them** according to the selection in [Download Mode](#download-modes), then perform Step 4 to flash.

### Step 1: Select the Download Mode{#download-modes}

Select the download mode based on the device state, then enter the corresponding mode to perform flashing.

| Download mode | Applicable scenario | Prerequisite |
| --- | -------- | -------- |
| DFU+Fastboot | Blank board, or the device is bricked due to system corruption | The DIP switches must be set to put the device into DFU boot mode |
| Fastboot | Update the system on a non-blank board | Requires a non-blank board whose system can enter U-Boot |

Expected result: The download mode to use for this flash is determined.

Failure troubleshooting: If the indicator LED status after entering the corresponding mode does not match expectations, see [FAQ](#faq).

### Step 2: Enter DFU+Fastboot Mode

Applicable to scenarios such as a blank board or a device bricked due to system corruption, where flashing through DFU boot mode is required.

<DocScope products="RDK S100">

1. Set the [SW1](/Quick_start/hardware_introduction/rdk_s100#switches-sw1sw2) DIP switch to ↑ to power off.
2. Set the [SW2](/Quick_start/hardware_introduction/rdk_s100#switches-sw1sw2) DIP switch to ↑ to enter Download mode.
3. Set the SW1 DIP switch to ▽ to power on.
4. Check the [DOWNLOAD indicator LED](/Quick_start/hardware_introduction/rdk_s100#download-red): a lit LED means the device is in DFU mode; if it does not light up, press [K1](/Quick_start/hardware_introduction/rdk_s100#buttons-k1k2) to reset the system and retry.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-dfu-overview.png" alt="RDK S100 switches, buttons, and LEDs for entering DFU mode" style={{ width: '80%', maxWidth: '860px', height: 'auto', display: 'block', margin: '0 auto' }} />

**Power switch (SW1) and flashing mode switch (SW2)**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-sw1-sw2-switches.png" alt="RDK S100 flashing mode switch (SW2) and power switch (SW1)" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

**Indicator LEDs (POWER / DOWNLOAD / SYSTEM)**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-leds.png" alt="RDK S100 indicator LEDs (POWER / DOWNLOAD / SYSTEM)" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

Expected result: The DOWNLOAD indicator LED lights up, indicating that the device has entered DFU mode.

Failure troubleshooting: If the indicator LED does not light up, press K1 to reset the system and retry; if you still cannot enter the mode, see [FAQ](#faq).

</DocScope>

<DocScope products="RDK S600">

The currently sold version of the RDK S600 is V1P0. To enter DFU mode, follow the steps below:

**V1P0 Version (Current)**

Entering DFU mode requires operating two switches: the **Power button** on the **front** of the board (22 in the figure) and the **Flash button** on the **back** of the board (35 in the figure). Their positions are shown in the figure below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/rdk_s600_v1p0_main__20260928.png" alt="RDK S600 board front and back views: 22 Power switch, 35 Flash switch, 34 BOOT switch" style={{ width: '100%', maxWidth: '1100px', height: 'auto', display: 'block', margin: '0 auto' }} />

1. Toggle the **Power button** (22 in the figure) to **OFF (down)**.
2. Toggle the **Flash button** (35 in the figure) to **ON (up)** (for normal system boot, toggle the **Flash button** back to **OFF (down)**).
3. Toggle the **Power button** (22 in the figure) to **ON (up)**.
4. Check the **Flash LED** (20 in the figure).

**Physical view of the Power button and Flash LED**

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s600-dfu-power-switch.png" alt="RDK S600 PWR KEY switch and Flash LED" style={{ width: '70%', maxWidth: '520px', display: 'block', margin: '0 auto' }} />

**Physical view of the Flash button**

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s600-dfu-flash-switch.png" alt="RDK S600 FLASH switch" style={{ width: '70%', maxWidth: '520px', display: 'block', margin: '0 auto' }} />

Expected result: The Flash LED stays on, indicating that the device has entered DFU mode.

Failure troubleshooting: If the Flash LED does not stay on, confirm that the **Power button is ON (up)** and the **Flash button is ON (up)**, then power off and power on again; if you still cannot enter the mode, see [FAQ](#faq).

</DocScope>

### Step 3: Enter Fastboot Mode

Applicable to scenarios where the system is updated on a non-blank board; it requires the system to be able to enter U-Boot.

<DocScope products="RDK S100">

1. Set the [SW1](/Quick_start/hardware_introduction/rdk_s100#switches-sw1sw2) DIP switch to ↑ to power off.
2. Set the [SW2](/Quick_start/hardware_introduction/rdk_s100#switches-sw1sw2) DIP switch to ↓ to enter normal boot mode.
3. Set the SW1 DIP switch to ▽ to power on.

</DocScope>

<DocScope products="RDK S600">

For the button positions, see the main board figure in [Step 2](#step-2-enter-dfufastboot-mode): the **Power button** on the **front** of the board (22 in the figure) and the **Flash button** on the **back** of the board (35 in the figure).

1. Toggle the **Power button** (22 in the figure) to **OFF (down)**.
2. Toggle the **Flash button** (35 in the figure) to **OFF (down)** (normal boot mode).
3. Toggle the **Power button** (22 in the figure) to **ON (up)**.

</DocScope>

- **Automatic entry**: After the board system finishes booting, the ADB service starts automatically. XBurn detects the ADB device and sends a command to put the board into Fastboot.
- **Manual entry**: Right after power-on, press and hold the spacebar to enter the U-Boot command line, and enter `fastboot 0` to enter Fastboot.

Expected result: The device enters Fastboot mode, and XBurn can detect the device.

Failure troubleshooting: If the device cannot enter U-Boot, use the `DFU+Fastboot` mode instead (see [Download Mode](#download-modes)).

### Step 4: Flash the Full Image{#flash-the-full-image}

Applicable to the first flash or system recovery; flashes the complete system image package. The platform-specific settings are as follows. First confirm them in XBurn according to the table below, then perform the subsequent steps.

<DocScope products="RDK S100">

| Configuration item | Value |
| --- | --- |
| **Product type** | `RDK S100` |
| **Storage medium** | `eMMC` |
| **Firmware type** | `secure` |

Flashing overwrites the onboard eMMC and the `miniboot_flash` on NOR Flash.

</DocScope>

<DocScope products="RDK S600">

| Configuration item | Value |
| --- | --- |
| **Product type** | `RDK S600` |
| **Storage medium** | `UFS` (onboard) or `NVMe` (expansion) |
| **Firmware type** | `secure` |

:::warning Warning
The boot disk is determined by the [BOOT DIP switch](/Quick_start/hardware_introduction/rdk_s600#boot-sw8) (34 in the figure). **Before flashing**, set the BOOT DIP switch according to the target storage medium, and keep the switch position unchanged after flashing:

- Boot from **UFS**: set the BOOT DIP switch to the UFS boot position (`D12=ON, D13=ON` or `D12=OFF, D13=OFF`).
- Boot from **NVMe**: set the BOOT DIP switch to the NVMe boot position (`D12=OFF, D13=ON`).

Flashing NVMe requires the NVMe version of the image. The default image provided targets UFS; the NVMe image must be compiled on your own with the build configuration `RDK_DISK_MEDIUM="nvme"`. For the build method, see [Build System Development Guide · eMMC/UFS/NVMe Image Build Notes](/Advanced_development/environment_build/rdk_gen#emmcufsnvme-image-build-notes).
:::

</DocScope>

1. Select **Product type** according to the table above.
2. For **Connection type**, select `USB`; for **Download mode**, select (`DFU+Fastboot` or `Fastboot`).
3. Select **Storage medium** and **Firmware type** according to the table above.
4. To the right of **Image directory**, click **Browse** and select the product folder that contains the firmware.

   <DocScope products="RDK S100">
   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/full-image-flash.jpg" alt="XBurn flashing the full image (RDK S100)" style={{ width: '100%' }} />
   </DocScope>

   <DocScope products="RDK S600">
   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s600-full-image-flash.jpg" alt="XBurn flashing the full image (RDK S600)" style={{ width: '100%' }} />
   </DocScope>

5. (Optional) When multiple devices need to be flashed at the same time, see the XBurn manual [Batch Flashing](https://developer.d-robotics.cc/xburn_doc/en/basics/batch-burn). The software limit is 8 devices, with ≤4 recommended; the more devices, the higher the failure probability, and stability depends on hardware such as cables, hubs, and power supply, which the software does not guarantee. For batch flashing, it is recommended to turn off **Auto-reboot upon completion** below, to avoid a single device rebooting after completion affecting other devices.
6. (Optional) Expand **Advanced Configuration** and check **Auto-reboot upon completion**; after flashing completes, the device reboots automatically, saving you from manually powering off, exiting download mode (toggling back to normal boot mode), and powering on again. For details, see the XBurn manual [Auto-reboot and Boot Check After Flashing](https://developer.d-robotics.cc/xburn_doc/en/basics/auto-reboot).
7. Click **Start Upgrade** and wait for the flashing progress to complete (the device is already powered on in Step 2 or Step 3; no need to power cycle again).

   <DocScope products="RDK S100">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s100-xburn-burn-progress.png" alt="XBurn burn progress (RDK S100)" style={{ width: '100%' }} />

   </DocScope>

   <DocScope products="RDK S600">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/image-S600-xburn-burn_progress.png" alt="XBurn burn progress (RDK S600)" style={{ width: '100%' }} />

   </DocScope>

8. After the upgrade completes, exit the current download mode and power off.

   <DocScope products="RDK S100">
   In DFU mode, first toggle the **SW2 flashing switch** down (↓) to normal boot mode, then power off.
   </DocScope>

   <DocScope products="RDK S600">
   First power off (toggle the **Power switch** to OFF), then toggle the **Flash switch** (35 in the figure) back to **OFF (down)** (normal boot mode).
   </DocScope>

9. Verify boot. First keep the device powered off, connect the device to a monitor with an HDMI cable, then power on the device. On first boot, the system performs the default environment configuration for about 45 seconds, after which the Ubuntu desktop is output on the monitor.

   :::tip Tip
   <DocScope products="RDK S100">
   After power-on: **POWER** (green) steady on indicates normal power; **SYSTEM** (orange) blinking indicates normal system operation; **DOWNLOAD** (red) off indicates normal boot.
   </DocScope>
   <DocScope products="RDK S600">
   After power-on: the **Power LED (D60, green)** steady on indicates normal power; the **System LED (D59, orange)** blinking indicates normal system operation; the **Flash LED (D61, red)** off indicates normal boot.
   </DocScope>
   :::

   If the device has no display output for a long time after power-on (more than 2 minutes), the boot is abnormal and you need to debug through the serial cable. For boot failure troubleshooting, see the XBurn manual [Boot Issues](https://developer.d-robotics.cc/xburn_doc/en/troubleshooting/boot-issues).

   <DocScope products="RDK S100">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s100-boot.png" alt="System booting into the Ubuntu desktop" style={{ width: '100%' }} />

   </DocScope>

   <DocScope products="RDK S600">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s600-ubuntu-desktop.png" alt="RDK S600 Ubuntu desktop" style={{ width: '100%' }} />

   </DocScope>

Expected result: Flashing completes, and after the device automatically reboots or is powered on again according to Step 8, the monitor outputs the Ubuntu desktop.

Failure troubleshooting: If the device cannot enter download mode, fails during flashing, or has no display output after power-on, see [FAQ](#faq).

## Advanced Usage

Applicable to specific scenarios other than the first flash. In addition to flashing the full image, XBurn also supports **Flash Specified Regions**, **Back Up Specified Regions**, and **Flash Specified Partition Images**.

### Flash Specified Regions{#flash-specific-regions}

Flashing by specified region flashes only part of the image, rather than the complete full image package.

<DocScope products="RDK S100">

For **Storage medium**, select `eMMC`. The supported regions are as follows:

| Region | Actual storage medium | Firmware content | Image |
| --- | --- | -------- | ---- |
| miniboot_flash | NOR Flash | Basic boot image on NOR Flash, including images for system components such as HSM/MCU0 | img_packages/disk/miniboot_flash.img |
| miniboot_emmc | eMMC | Basic boot image on eMMC, including images for system components such as BL31/U-Boot | img_packages/disk/miniboot_emmc.img |
| eMMC | eMMC | Complete eMMC image, already includes miniboot_emmc | img_packages/disk/emmc_disk.simg |

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/specify-region-flash.jpg" alt="XBurn flashing selected regions (RDK S100)" style={{ width: '100%' }} />

</DocScope>

<DocScope products="RDK S600">

`miniboot_flash` is located on NOR Flash and is independent of the selected medium; it can be selected for both UFS and NVMe. Other regions correspond to the selected medium according to the "Actual storage medium" column.

| Region | Actual storage medium | Firmware content | Image |
| --- | --- | -------- | ---- |
| miniboot_flash | NOR Flash | Basic boot image on NOR Flash, including images for system components such as HSM/MCU0 | img_packages/disk/miniboot_flash.img |
| miniboot_ufs | UFS | Basic boot image on UFS, including images for system components such as BL31/U-Boot | img_packages/disk/miniboot_ufs.img |
| ufs | UFS | Complete UFS image, already includes miniboot_ufs | img_packages/disk/ufs_disk.simg |
| miniboot_nvme | NVMe | Basic boot image on NVMe, including images for system components such as BL31/U-Boot | img_packages/disk/miniboot_nvme.img |
| nvme | NVMe | Complete NVMe image, already includes miniboot_nvme | img_packages/disk/nvme_disk.simg |

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s600-specify-region-flash.jpg" alt="XBurn flashing selected regions (RDK S600)" style={{ width: '100%' }} />

</DocScope>

Based on the steps in [Flash the Full Image](#flash-the-full-image), expand **Advanced Configuration**, check **Flash Specified Regions**, check the target regions (for region names and corresponding media, see the tables above), complete flashing, and verify boot.

### Back Up Specified Regions

Back up the images of specified regions to the PC.

<DocScope products="RDK S100">

For **Storage medium**, select `eMMC`. The supported backup regions are as follows:

| Region | Actual storage medium | Firmware content | Backup image |
| --- | --- | -------- | ------------ |
| miniboot_flash | NOR Flash | Complete NOR Flash image | img_packages/disk/miniboot_flash_backup.img |
| eMMC | eMMC | Complete eMMC image | img_packages/disk/emmc_disk_backup.img |

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/specify-region-backup.jpg" alt="XBurn backing up selected regions (RDK S100)" style={{ width: '100%' }} />

</DocScope>

<DocScope products="RDK S600">

`miniboot_flash` is located on NOR Flash and can be backed up for both UFS and NVMe; other regions correspond to the selected medium according to the "Actual storage medium" column.

| Region | Actual storage medium | Firmware content | Backup image |
| --- | --- | -------- | ------------ |
| miniboot_flash | NOR Flash | Complete NOR Flash image | img_packages/disk/miniboot_flash_backup.img |
| ufs | UFS | Complete UFS image | img_packages/disk/ufs_disk_backup.img |
| nvme | NVMe | Complete NVMe image | img_packages/disk/nvme_disk_backup.img |

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s600-specify-region-backup.jpg" alt="XBurn backing up selected regions (RDK S600)" style={{ width: '100%' }} />

</DocScope>

Based on the steps in [Flash the Full Image](#flash-the-full-image), expand **Advanced Configuration**, check **Back Up Specified Regions**, and check the target regions (for region names and corresponding media, see the tables above). After flashing completes, open `img_packages/disk/` to view the backup image files.

:::warning Warning
- Data backup takes a long time; please wait patiently.

<DocScope products="RDK S100">

- When using a backup image for flashing again, remove `_backup` from the filename and change it to the same filename as for Flashing Specified Regions (for example, `emmc_disk_backup.img` → `emmc_disk.simg`).

</DocScope>

<DocScope products="RDK S600">

- When using a backup image for flashing again, remove `_backup` from the filename and change it to the same filename as for Flashing Specified Regions (for example, `ufs_disk_backup.img` → `ufs_disk.simg`).

</DocScope>
:::

### Flash Specified Partition Images

Flashes by **individual system component partition**, with finer granularity than [Flash Specified Regions](#flash-specific-regions); it is partition-level (a single component partition, such as `uboot`, `boot`, `system`).

Based on the steps in [Flash the Full Image](#flash-the-full-image), expand **Advanced Configuration**, check **Flash Specified Partition Images**, and check the target partitions. Complete flashing and verify boot. The partition options that appear after checking are as follows:

<DocScope products="RDK S100">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s100-specify-partition-flash.jpg" alt="XBurn flashing specified partitions (RDK S100)" style={{ width: '100%' }} />

</DocScope>

<DocScope products="RDK S600">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s600-specify-partition-flash.jpg" alt="XBurn flashing specified partitions (RDK S600)" style={{ width: '100%' }} />

</DocScope>

## Verify the Result

After flashing completes and the system boots, log in to the development board and confirm:

| Check item | Command | Success criteria |
| --- | --- | --- |
| System version updated | `cat /etc/version` | The output version number is non-empty and matches the expected image version |
| Board model correct | `sudo rdkos_info` | `[Hardware Model]` matches the board in your hands (RDK S100 or RDK S600) |
| System has booted to the desktop | Observe the HDMI display output | The monitor outputs the Ubuntu desktop after power-on |

Failure troubleshooting: If the version from `cat /etc/version` does not match expectations, the flashed image is wrong; flash again according to [Flash the Full Image](#flash-the-full-image).

Failure troubleshooting: If the device has no display output for a long time after power-on, see [FAQ](#faq).

For detailed status query commands and sample outputs, see [System Status Query](./system_status.md).

## FAQ

### Device produces no display output for a long time after power-on

**Cause**: Boot is abnormal, and the device has not entered the system normally.

**Solution**: Debug through the serial cable; for troubleshooting steps, see the XBurn manual [Boot Issues](https://developer.d-robotics.cc/xburn_doc/en/troubleshooting/boot-issues).

### Indicator LED does not light up and cannot enter DFU mode

**Cause**: The DIP switch positions do not match the requirements for DFU mode.

**Solution**: Recheck the DIP switch positions and power-on sequence according to [Step 2](#step-2-enter-dfufastboot-mode).

<DocScope products="RDK S100">

If the DOWNLOAD indicator LED still does not light up, press K1 to reset the system and retry.

</DocScope>

### `cat /etc/version` version does not match expectations

**Cause**: The flashed image is not the expected version.

**Solution**: Flash again according to [Flash the Full Image](#flash-the-full-image), and confirm that the **Image directory** selects the product folder of the target image.

### Backup image cannot be used for flashing

**Cause**: The backup image filename contains `_backup`, which is inconsistent with the filename required for Flashing Specified Regions.

**Solution**: Remove `_backup` from the filename and change it to the same filename as for Flashing Specified Regions (for example, `emmc_disk_backup.img` → `emmc_disk.simg`).

<DocScope products="RDK S600">

### RDK S600 fails to boot after flashing NVMe

**Cause**: The BOOT DIP switch position is inconsistent with the target storage medium, or an image targeting UFS was used.

**Solution**: Set the BOOT DIP switch according to the boot disk selection in [Flash the Full Image](#flash-the-full-image) and keep the position unchanged, and use an NVMe image compiled with `RDK_DISK_MEDIUM="nvme"`.

</DocScope>
