---
sidebar_position: 1
title: "Flashing Preparation"
description: "Preparation before flashing RDK S100/S600: image download, tools, data cable, and environment"
---

# Flashing Preparation

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

This page covers the preparation work before flashing the system: obtaining the system image, installing the XBurn flashing tool, connecting the data cable, and checking the hardware and environment.

The firmware preinstalled at the factory is a test version. You must flash the latest image before the device can be used normally. After completing the preparation on this page, you can start flashing by following the [Flashing Steps](./burn.md).

## Prerequisites

Before you start flashing, make sure you have prepared:

- [ ] A PC, Windows 10 or later or Ubuntu 22.04 recommended, for running the XBurn flashing tool.
- [ ] A shielded Type-C data cable that supports data transfer, not a charge-only cable.
- [ ] The power adapter bundled with the development board; a reputable brand adapter with specifications matching the board is recommended.
- [ ] The system image for the corresponding platform, obtained (see [Step 1](#step-1-get-the-system-image)).
- [ ] Basic peripheral connections completed, see [Getting Started with RDK](../getting_started.md).
<DocScope products="RDK S100">

- [ ] Understand the interface layout of your board: [RDK S100 Hardware Introduction](/Quick_start/hardware_introduction/rdk_s100).

</DocScope>

<DocScope products="RDK S600">

- [ ] Understand the interface layout of your board: [RDK S600 Hardware Introduction](/Quick_start/hardware_introduction/rdk_s600).

</DocScope>

:::warning Warning
Flashing erases the system on the board, so confirm that the data on the board has been backed up first. To avoid flashing interruption or eMMC damage caused by power loss, do not disconnect power from the development board during the entire flashing process.
:::

## Procedure

### Step 1: Get the System Image

<DocScope products="RDK S100">

RDK S100 provides an Ubuntu 22.04 desktop system image with a graphical desktop environment included.

1. Go to the [image download page](https://archive.d-robotics.cc/downloads/os_images/rdk_s100/) and select the latest RDK S100 image > **RDK LNX SDK** > **firmwares** > **product.zip**.

2. After extraction, you get a **product** folder. Make sure it contains the **img_packages** folder and the **xmodem_tools** folder.

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/acore-product.png" alt="product folder contents after unzipping (RDK S100)" style={{ width: '100%' }} />

</DocScope>

<DocScope products="RDK S600">

RDK S600 provides an Ubuntu 24.04 desktop system image with a graphical desktop environment included.

1. Go to the [image download page](https://archive.d-robotics.cc/downloads/os_images/rdk_s600/) and select the latest RDK S600 image > **RDK LNX SDK** > **firmwares** > **product.zip**.

2. After extraction, you get a **product** folder. Make sure it contains the **img_packages** folder and the **xmodem_tools** folder.

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/product-folder.png" alt="product folder contents after unzipping (RDK S600)" style={{ width: '100%' }} />

</DocScope>

Expected output: the `product` folder structure is as follows.

```text
product/
├── img_packages/
└── xmodem_tools/
```

:::warning Warning
The device ships with a test firmware preinstalled. Flash the latest image before using the device.
:::

### Step 2: Install XBurn and Prepare the Environment

Download and install the XBurn tool, see [Install XBurn](https://developer.d-robotics.cc/xburn_doc/en/install).

Drivers and dependencies vary by operating system and **must be set up before flashing**; otherwise XBurn cannot detect the device:

- [ ] [Windows environment](https://developer.d-robotics.cc/xburn_doc/en/environment/windows-setup): USB Driver (ADB, Fastboot, DFU) and CH340 serial driver
- [ ] [Linux environment](https://developer.d-robotics.cc/xburn_doc/en/environment/linux-setup): adb/fastboot/dfu-util dependencies and udev rules
- [ ] [macOS environment](https://developer.d-robotics.cc/xburn_doc/en/environment/mac-setup): brew dependencies (android-platform-tools, dfu-util)

Expected result: XBurn starts normally and the drivers and dependencies for the corresponding operating system are present.

Failure troubleshooting: If XBurn fails to start or reports missing drivers and dependencies, reinstall the drivers and dependencies for the corresponding environment according to the list above (see [FAQ](#faq)).

### Step 3: Connect the Data Cable and Check the Hardware

Flashing transfers the image through the Type-C data cable. A substandard cable causes transmission bit errors or flashing failure. The data cable must meet the following conditions:

- **Shielded**: The cable has a metal braid or aluminum foil shield to reduce transmission bit errors.
- **1 meter or shorter**: A long cable increases signal attenuation.
- **Data-capable**: Some cables only supply power and do not transfer data. Use a cable that supports USB data transfer, not a charge-only cable.

<DocScope products="RDK S100">

Use a Type-C data cable to connect a USB port on your PC to the Type-C port (**J16**) of the RDK S100; connect the power adapter to the board's DC Jack (**J1**).

**Development board Type-C port location**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j16-typec.png" alt="RDK S100 Type-C port location (J16)" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

**Development board power connector location**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s100-power-j1.png" alt="RDK S100 power connector (J1)" style={{ width: '80%', maxWidth: '720px', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

Use a Type-C data cable to connect a USB port on your PC to the Type-C port (**J4**) of the RDK S600; connect the power adapter to the board's 4-pin power connector (**J1**).

**Development board Type-C port location**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s600-typec-port.png" alt="RDK S600 Type-C port location" style={{ width: '80%', maxWidth: '720px', display: 'block', margin: '0 auto' }} />

**Development board power connector location**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s600-power-j1.png" alt="RDK S600 power connector (J1)" style={{ width: '80%', maxWidth: '720px', display: 'block', margin: '0 auto' }} />

</DocScope>

**Safety notes**:

- Do not plug or unplug any device other than USB, HDMI, and Ethernet cables while powered on.
- Use a power adapter from a reputable brand; otherwise, abnormal power supply may cause unexpected system shutdowns.
- It is recommended to use the onboard **Power switch** to power the main board on and off, and to plug or unplug the power connector only when the adapter is disconnected from power.

Expected result: The PC can recognize the USB device corresponding to the development board, and XBurn can detect the development board after startup.

Failure troubleshooting: If XBurn does not detect the device, first confirm that the data cable supports data transfer and that the development board is powered on, then return to [Step 2](#step-2-install-xburn-and-prepare-the-environment) to check the drivers and dependencies.

## Verify the Result

| Check item | Command | Success criteria |
| --- | --- | --- |
| System image ready | Manually check the `product` folder | Both `img_packages` and `xmodem_tools` entries exist in the folder |
| Flashing environment ready | Manually check XBurn and system drivers | XBurn starts normally, and the drivers and dependencies for the corresponding operating system are installed |
| Hardware connected | Manually check the XBurn device list | XBurn detects the development board device after startup |

## FAQ

### XBurn Does Not Detect the Device

**Cause**: The Type-C data cable does not support data transfer, or the drivers and dependencies for the corresponding operating system have not been installed.

**Solution**: Replace the Type-C data cable with a shielded one that supports data transfer; complete the driver and dependency installation according to [Step 2](#step-2-install-xburn-and-prepare-the-environment). If the device is still not detected, refer to the [XBurn official documentation](https://developer.d-robotics.cc/xburn_doc/en/install) for troubleshooting.

### Incorrect `product` Folder Structure

**Cause**: The image archive was not downloaded completely, or it was extracted at the wrong level, resulting in a missing `img_packages` or `xmodem_tools` folder.

**Solution**: Download and extract the image again according to [Step 1](#step-1-get-the-system-image), and confirm that both subfolders exist in the `product` folder.

### Flashing Interrupted or Failed

**Cause**: The power was lost during flashing, the data cable connection is poor, or the cable is substandard.

**Solution**: Keep the development board power supply stable and do not power off during the entire flashing process; replace the cable with one that meets the requirements and try again, and confirm that the environment preparation in [Step 2](#step-2-install-xburn-and-prepare-the-environment) was completed before flashing.
