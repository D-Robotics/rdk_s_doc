---
sidebar_position: 1
title: "Hardware, System, and Environment Configuration"
description: "Common questions and troubleshooting for RDK board hardware interfaces, system boot and flashing, system configuration, peripherals, and build environment"
---

# Hardware, System, and Environment Configuration

This section answers common questions about RDK boards in terms of hardware, system, and environment, grouped into products and system versions, hardware usage and interfaces, system boot and flashing, system configuration and environment, peripherals, storage and display, compilation and development environment, and other general questions.

:::info Note

Before troubleshooting, consider updating to the latest system: many issues can be resolved through system updates. For related download resources, see [Download Resources](../RDK.md#resource-index).

:::

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

<DocScope products="RDK S100">

For certified accessories and purchase links, see the [RDK S100 Certified Accessories List](https://horizonrobotics.feishu.cn/wiki/PFpHw4NFSin1ULk2VOic437rnBb).

</DocScope>

<DocScope products="RDK S600">

For certified accessories and purchase links, see the [RDK S600 Certified Accessories List](https://horizonrobotics.feishu.cn/wiki/NMBEwLysUiDHFYk547BcgA9QnIf).

</DocScope>

## Products and System Versions

### What Is the D-Robotics RDK Kit

D-Robotics Developer Kits, abbreviated as [D-Robotics RDK Kit](../RDK.md), is a robot developer kit built on the D-Robotics computing platform.

### How to Check the System Version of an RDK Board

After logging in to the RDK board system, you can use the following commands:

1. **Check the major system version**:

    ```bash
    cat /etc/version
    ```

   RDK OS 4.x/5.x outputs values such as `4.0.5` and `5.1.0`.

2. **Check the versions of installed D-Robotics core packages**:

    ```bash
    sudo rdkos_info
    ```

   Example output:

    ```text
    root@ubuntu:~# sudo rdkos_info
    ================ RDK System Information Collection ================

    [Hardware Model]:
            D-Robotics RDK S100 V0P6 (Board Id = 0x6A85)
    ...

    [RDK OS Version]:
            4.0.5-Beta

    [RDK Kernel Version]:
            Linux ubuntu 6.1.158-rt58-DR-4.0.6-2603301938-ga9839d-gfb172a #20 SMP PREEMPT_RT Mon Mar 30 19:40:19 CST 2026 aarch64 aarch64 aarch64 GNU/Linux

    [RDK Miniboot Version]:
            4.0.6-20260331113043

    [RDK Packages List]:
            hobot-audio-config/now 4.0.1-20250514184314 arm64 [installed,local]
            hobot-camera/now 4.0.6-20260330194630 arm64 [installed,local]
            hobot-configs/now 4.0.5-20260922205131 arm64 [installed,local]
            hobot-dnn/now 4.0.5-20260922175655 arm64 [installed,local]

    ....
    ```

### RDK OS 4.x/5.x System Releases

RDK OS 4.x/5.x are the current mainline releases: RDK OS 4.x targets RDK S100, and RDK OS 5.x targets RDK S600.

**Version upgrade**: Updating by flashing a new system image is recommended; see [System Flashing](../01_Quick_start/03_install_os_and_setup/02_burn.md).

**TROS compatibility**: For the correspondence between TROS versions and RDK OS major versions, see the [Release Notes](https://developer.d-robotics.cc/tros_doc/quick_start/changelog?v=4.0.5&p=RDK+S100) in the TROS manual.

## Hardware Usage and Interfaces

### Camera Connection and Disconnection Precautions

**Cause**: **Never connect or disconnect a camera while the development board is not powered off; otherwise it is very easy to burn out the camera module or the board connector.**

**Solution**: Be sure to disconnect all power from the development board before connecting or removing the camera.

### Board Temperature Too High Under High Load

**Cause**: Excessive board temperature affects performance stability and may even damage hardware.

**Solution**: Use the following handling methods.

1. **Check and improve cooling**:
    * **Passive cooling vs. active cooling**: Confirm the current cooling solution of the board. For scenarios requiring long-time high-load operation (such as continuous AI inference or video processing), a small passive heatsink alone may be insufficient. An **active cooling** solution is strongly recommended, such as a heatsink with a fan, or installing the board in a chassis with good airflow.
    * **Heatsink installation**: Ensure good contact between the heatsink and the chip (CPU/SoC), and that thermal paste or thermal pads are applied and placed correctly.
2. **Ensure airflow**: Avoid placing the board in an enclosed or poorly ventilated environment.
3. **Monitor temperature**:
    * Use system commands (such as `hrut_somstatus`) to monitor chip temperature in real time.
    * Understand the safe operating temperature range of the board chip and avoid exceeding the upper limit for a long time.
4. **Optimize application load**:
    * If possible, optimize your application to reduce unnecessary computation and lower sustained CPU/BPU load.
    * Consider reducing power consumption and heat through algorithm optimization, model lightweighting, and so on.
5. **Check power supply**: Although it does not directly cause heat, an unstable power supply may cause abnormal chip operation and indirectly affect temperature.

**Important note**:

"Low heat generation does not mean the temperature will be low". Even if the chip itself has low design power consumption, poor cooling allows heat to accumulate, and the surface temperature will still rise rapidly. Good thermal design is the key to ensuring stable operation of an embedded system.

### Connecting and Verifying MIPI Cameras Such as IMX219

**Solution**: MIPI camera modules such as IMX219 connect to the MIPI camera interface on the RDK S100 camera expansion board or the RDK S600 mainboard through a 22-Pin FPC (flexible flat cable) (see [Using MIPI Cameras](../03_Demos/01_peripheral/02_camera/01_mipi_camera.md)).

**Connection notes**: Connect the FPC cable with the development board completely powered off. Pay attention to the pin 1 orientation of the connector and the DIP switch level setting, and lock the latch after inserting it into the connector.

**Post-connection verification**:

1. **Ensure the camera is connected correctly and the development board is powered on.**
2. **Check I2C communication with the `i2cdetect` command**:

    MIPI cameras usually communicate with the main SoC over an I2C bus for configuration. You can use the `i2cdetect` command to scan devices connected to a specific I2C bus. The I2C bus commonly used by MIPI cameras on RDK S100 may be `i2c-1` or `i2c-2` (refer to the hardware interface definition for details).

    ```bash
    sudo i2cdetect -y -r 1  # Scan the i2c-1 bus
    # Or: sudo i2cdetect -y -r 2  # Scan the i2c-2 bus
    ```

    **Expected output example**:

    * **IMX219 (usually at address 0x10)**:

    ```text
        0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
    00:                         -- -- -- -- -- -- -- --
    10: 10 -- -- -- -- -- -- -- -- -- -- -- -- -- -- --  (0x10 is the IMX219 address)
    20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
    30: -- -- -- -- -- -- -- -- -- -- -- UU -- -- -- --  (UU may indicate the address is in use by a kernel driver)
    ...
    ```

    If `i2cdetect` can scan the camera's I2C address, the camera is recognized at least at the I2C communication level.

## System Boot and Flashing

### Development Board Fails to Boot, Has No Display After Power-On, or Reboots Repeatedly

**Cause**: These issues are usually related to power supply, the onboard boot storage medium (eMMC/UFS), or hardware connections.

**Solution**: Troubleshoot item by item in the following aspects.

* **Insufficient or unstable power supply**:
    * **Symptoms**: The system restarts directly without obvious error logs when U-Boot loads the kernel or early in kernel boot; abnormal status LEDs or a completely black HDMI screen.

    * **Troubleshooting and solutions**:
        * Refer to the basic accessories list in the current documentation site and choose a power adapter with officially recommended specifications.

* **Boot medium and image issues (eMMC/UFS)**:
    * **Symptoms**: Serial logs indicate failure to mount the filesystem, missing partitions, storage medium initialization errors, or timeouts.

    * **Troubleshooting and solutions**:
        * Confirm whether the system image has been flashed correctly and completely via XBurn.
        * Try re-flashing the latest official system image; for the detailed process, see [System Flashing](../01_Quick_start/03_install_os_and_setup/02_burn.md).
        * Check whether the boot DIP switch on the development board is in the default boot position (SW3 eMMC boot position on S100; SW8 UFS boot position on S600).

* **Serial port accidentally enters U-Boot**:
    * **Symptoms**: After boot, the system stays at the U-Boot command-line interface (such as `hobot>`).
    * **Troubleshooting and solutions**: Unexpected input on the debug serial port during power-on may interrupt boot. Try unplugging the serial cable and powering the device on again. If at the U-Boot command line, try entering the `boot` command and pressing Enter.

* **Other hardware issues or peripheral conflicts**:
    * If all the above are ruled out, remove all non-essential peripherals (USB devices, expansion boards, etc.) and try booting again.
    * In extreme cases, there may be a hardware failure on the board itself.

### System Boot Stuck at the `hobot>` U-Boot Command Line

**Cause**: When the system stays at the `hobot>` prompt during boot, it means the board has entered U-Boot (Universal Boot Loader) command-line mode and has not continued to boot the Linux kernel. Possible causes include:

1. **Serial port interference**: Within the first few seconds after the board powers on, if the debug serial port receives unexpected characters or level signals (for example, accidental keyboard input or control characters automatically sent by serial terminal software), the U-Boot auto-boot process may be interrupted and stop at the command line.
2. **Boot configuration or storage abnormality**: The preferred onboard boot medium does not contain a complete and valid system image, or the boot DIP switch position is set incorrectly.
3. **Boot script issue**: The boot script executed by U-Boot has an error or was interrupted.
4. **Key press interruption**: In some board designs, pressing a specific key during boot may also enter the U-Boot command line.

**Solution**:

* **Simple attempt**: At the `hobot>` prompt, directly enter the `boot` command and press Enter. This attempts to execute the default boot commands and usually continues booting into Linux.
* **Check serial connection**: Ensure the debug serial connection is stable and free of unnecessary signal interference. Try disconnecting the serial cable and powering the board on again to see whether it boots normally.
* **Check boot medium and DIP switch**: Confirm that the boot DIP switch is in the correct boot position and that a complete bootable image is flashed in the onboard storage.
* **Reset U-Boot environment variables (use with caution)**: If you suspect U-Boot environment variables were modified incorrectly, you can try restoring the default settings (for the specific command, refer to the documentation for the corresponding U-Boot version, such as `env default -a; saveenv; reset`). **This operation clears all custom environment variables; proceed with caution.**

### Flashing and Boot Issue Index

Issues such as serial port, driver, and boot abnormalities during flashing and boot are collected in the troubleshooting chapter of the XBurn manual:

- [Serial Port and Driver Issues](https://developer.d-robotics.cc/xburn_doc/troubleshooting/serial-driver): Ubuntu serial garbled text, Ubuntu 24.04 driver, macOS CH340N driver, etc.
- [Boot Issues](https://developer.d-robotics.cc/xburn_doc/troubleshooting/boot-issues): no display output after flashing, boot disk selection, backup image flashing failure, etc.

:::tip Tip

For more questions, visit the [D-Robotics Official Developer Forum](https://developer.d-robotics.cc/forum) for help.

:::

## System Configuration and Environment

### `apt update` Fails or Reports Errors

Common error types of `apt update` include:

- GPG key verification failure or expiration
- Repository domain cannot be resolved
- Lock file occupied
- Network connection issues

#### 1. Repository Domain Change or GPG Key Issues

**Typical error messages**:

- `Clearsigned file isn't valid, got 'NOSPLIT'`
- `The repository '...' is no longer signed.`
- `Could not resolve 'archive.sunrisepi.tech'` (or other old domains)
- `The following signatures couldn't be verified because the public key is not available: NO_PUBKEY ...`

**Cause**: The D-Robotics official repository domain or GPG signing key has changed, leaving the local configuration outdated.

**Solution**:

1. **Check the current source configuration**:

   ```bash
   cat /etc/apt/sources.list.d/sunrise.list
   ```

   A correct configuration consists of "source type + signing option + repository address + Ubuntu codename + component + optional comment", with fields in the following order (`<...>` are placeholders that only illustrate the format; **do not copy directly**; the actual configuration is subject to the output of the command on the board):

   `deb [signed-by=/usr/share/keyrings/sunrise.gpg] <软件源地址> <Ubuntu 版本代号> <组件> # <产品注释>`

   - Repository address: The domain is `archive.d-robotics.cc`; the repository path varies with the board model and release stage (RDK S100, RDK X5, and RDK X3 differ); use the actual configuration on the board.
   - Ubuntu codename: Such as `jammy`, `noble`, or `focal`; it must match the board OS version and can be viewed with `lsb_release -cs`.
   - Component: `main` or `universe`; use the actual configuration on the board.
   - Comment: Optional, for example `# RDK S100`.

2. **Update the domain configuration**:

   If old domains (such as `archive.sunrisepi.tech` or `sunrise.horizon.cc`) are found, update them:

   ```bash
   # Replace the old domain with the new domain
   sudo sed -i 's/archive.sunrisepi.tech/archive.d-robotics.cc/g' /etc/apt/sources.list.d/sunrise.list
   sudo sed -i 's/<old-domain>/archive.d-robotics.cc/g' /etc/apt/sources.list.d/sunrise.list
   ```

3. **Update the GPG key**:

   ```bash
   sudo wget -O /usr/share/keyrings/sunrise.gpg http://archive.d-robotics.cc/keys/sunrise.gpg
   ```

4. **Update the package list again**:

   ```bash
   sudo apt update
   ```

#### 2. APT Lock File Occupied

* **Error example**:

    ```text
    E: Could not get lock /var/lib/apt/lists/lock. It is held by process XXXX (apt-get)
    N: Be aware that removing the lock file is not a solution and may break your system.
    E: Unable to lock directory /var/lib/apt/lists/
    ```

* **Cause**: The system may be running automatic update checks or installation tasks in the background, or the previous apt operation did not end normally, leaving the lock file unreleased.
* **Solution**:
    1. **Wait**: Sometimes background processes complete automatically; wait a moment and retry.
    2. **Kill the occupying process**: If it stays occupied for a long time, try killing the process holding the lock (the error message usually indicates the process ID, such as `XXXX` in the example):

        ```bash
        sudo kill XXXX
        ```

    3. **Clean up lock files (use with caution)**: After confirming that no apt or dpkg process is running, you can try removing the related lock files. **This operation carries some risk and may damage your package management system; proceed with caution.**

        ```bash
        sudo rm /var/lib/apt/lists/lock
        sudo rm /var/cache/apt/archives/lock
        sudo rm /var/lib/dpkg/lock
        sudo rm /var/lib/dpkg/lock-frontend
        sudo dpkg --configure -a  # Try to fix any unfinished package configuration
        ```

    4. Try `sudo apt update` again.

#### 3. ROS2 GPG Key Issues

**Typical error messages**:

```text
W: GPG error: http://packages.ros.org/ros2/ubuntu jammy InReleaase: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY F42ED6FBAB17C654
E: The repository 'http://packages.ros.org/ros2/ubuntu jammy InRelease' is not signed.
N: Updating from such a repository can't be done securely, and is therefore disabled by default.
N: See apt-secure(8) manpage for repository creation and user configuration details.
```

**Cause**: The ROS2 official repository GPG signing key was updated, leaving the local configuration outdated.

**Solution**:

1. **Update the GPG key**:

   ```bash
   curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key | sudo tee /usr/share/keyrings/ros-archive-keyring.gpg > /dev/null
   ```

2. **Update the package list again**:

   ```bash
   sudo apt update
   ```

### Configure an Application to Start on Boot

For the method to configure an application to start on boot, see [Autostart Configuration](../02_System_configuration/06_self_start.md).

### Default Login Accounts and Passwords of the Development Board

The development board usually supports the following two accounts by default:

* **Regular user**: username `sunrise`, password `sunrise`
* **Superuser (root)**: username `root`, password `root`

Note that the specific default accounts and passwords may differ slightly depending on the version and source of the system image you flashed. Refer to the release notes of that image.

### Enable and Use ADB Debugging

**Cause**: The Ubuntu system on RDK usually has the `adbd` (ADB daemon) service compiled in and possibly started by default, but its default configuration and the functional mode of the USB interface may need adjustment before it can be used for ADB connections.

**Solution**:

1. **Confirm the `adbd` service**: Check whether the service is running or whether there is a startup script.
2. **USB interface mode**: The USB Type-C interfaces onboard RDK S100 (`J16`) and RDK S600 (`J4`) work in USB Device mode by default and can be recognized directly by a PC as ADB devices.
3. **PC-side preparation**: Install the ADB toolkit on your computer (usually provided as part of Android SDK Platform Tools).
4. **Connect**: Use a USB Type-C data cable that supports data transfer to connect the PC to the USB Type-C interface on the development board.
5. **Verify**: Run `adb devices` in the PC command line/terminal. If configured correctly, the listed RDK device should be visible.
6. **Use**: After connecting successfully, use `adb shell` to access the board terminal, `adb push <本地文件> <板卡路径>` to upload files, `adb pull <板卡文件> <本地路径>` to download files, and so on.

### Desktop Environment Goes Black When Running `apt upgrade`

**Cause**: Updating directly in a terminal on the graphical desktop may sometimes interrupt the display or restart the X Server when upgrading packages related to the desktop itself, causing a black screen.

**Solution**: After logging in through a serial terminal or SSH, run system update commands (such as `sudo apt update && sudo apt upgrade`) in a pure text terminal.

### Can the Server Edition Be Upgraded Directly to the Desktop Edition?

The Server and Desktop editions of RDK OS differ significantly in preinstalled packages. The main difference is that the Desktop edition includes a graphical user interface (such as the GNOME desktop environment) and related components, while the Server edition usually does not include them to save resources.

* **In theory**: You can "upgrade" the Server edition to a system with a graphical interface by manually installing all packages required by the Desktop edition (such as `xserver-xorg`, `gnome-shell`, `gdm3`, etc. and their dependencies).
* **Official support and stability**: Officially, this manual upgrade path is usually **not provided or recommended**, and the stability and completeness of Desktop systems built this way are not guaranteed or tested. The manual installation process is complex and easily misses dependencies or causes configuration conflicts.
* **Recommended approach**: If you need the full functionality and best experience of the Desktop edition, it is strongly recommended to download and flash the officially released **Desktop system image** directly. This is the best way to ensure system stability and complete functionality.

### Docker Service Fails to Start After Installation

**Cause**: Docker requires the legacy mode of iptables.

**Solution**: Users can use the following commands to fix Docker operation:

```bash
sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy
sudo systemctl restart docker
```

### RDK S100 Time Zone Setting

The RDK S100 system uses the Shanghai time zone (UTC+8) by default. This configuration is implemented through the following parameter in the `/etc/systemd/system.conf` file:

```text
DefaultEnvironment="TZ=CST-08:00"
```

**Solution**: To configure manually, comment out `DefaultEnvironment="TZ=CST-08:00"`, then run `reboot` to restart the device and make the configuration take effect.

## Peripherals, Storage, and Display

### Mount a USB Drive or Hard Disk with an NTFS Filesystem and Support Read/Write

**Cause**: Ubuntu's default write support for NTFS filesystems may be incomplete or read-only.

**Solution**: To obtain full NTFS read/write support, install the `ntfs-3g` package.

1. **Install `ntfs-3g`**:

    ```bash
    sudo apt update
    sudo apt -y install ntfs-3g
    ```

2. **Mount the NTFS partition**:

    After installation, use the `mount` command to mount the NTFS partition. Usually the system automatically uses the `ntfs-3g` driver for mounting, thereby supporting read/write.

    * First, create a mount point directory (if it has not been created):

        ```bash
        sudo mkdir /mnt/my_ntfs_disk
        ```

    * Then mount the device (assuming the NTFS partition is `/dev/sda1`; replace it according to the actual situation):

        ```bash
        sudo mount /dev/sda1 /mnt/my_ntfs_disk
        # Or explicitly specify the type (usually unnecessary; the system detects it automatically)
        # sudo mount -t ntfs-3g /dev/sda1 /mnt/my_ntfs_disk
        ```

    You should now be able to read and write the NTFS partition under the `/mnt/my_ntfs_disk` directory.

### Common File Transfer Methods Between the Development Board and a PC

**Solution**: There are several ways to transfer files between the RDK development board and a PC.

1. **SCP (Secure Copy Protocol) - based on SSH**:
    * **Copy files from the PC to the development board**:

        ```bash
        # Copy a single file
        scp /path/to/local_file sunrise@<board-IP-address>:/path/on/rdk/
        # Copy an entire folder (use the -r option)
        scp -r /path/to/local_folder sunrise@<board-IP-address>:/path/on/rdk/
        ```

    * **Copy files from the development board to the PC**:

        ```bash
        scp sunrise@<board-IP-address>:/path/on/rdk/remote_file /path/to/local_destination/
        scp -r sunrise@<board-IP-address>:/path/on/rdk/remote_folder /path/to/local_destination/
        ```

    The PC needs an SCP client (built in on Linux/macOS; on Windows you can use WinSCP, MobaXterm, or scp in Git Bash).

2. **SFTP (SSH File Transfer Protocol) - based on SSH**:

    Many FTP client programs (such as FileZilla and WinSCP) support the SFTP protocol and provide a graphical file transfer interface. Select the SFTP protocol when connecting, and use the SSH username, password, and IP address.

3. **USB storage device (USB drive/external hard drive)**:
    * Format the USB drive (etc.) with a filesystem supported by the development board (such as FAT32, exFAT, or NTFS after installing `ntfs-3g`).
    * Copy files on the PC, then connect the USB drive to the USB Host port on the development board.
    * Mount the USB drive on the development board (`sudo mount /dev/sda1 /mnt/usb_disk` - the device node may vary), then perform file operations.

4. **ADB (Android Debug Bridge) - if configured and connected**:
    * **Push files from the PC to the development board**:

        ```bash
        adb push C:\local\path\file.txt /remote/path/on/rdk/
        ```

    * **Pull files from the development board to the PC**:

        ```bash
        adb pull /remote/path/on/rdk/file.txt C:\local\path\
        ```

5. **Network sharing services (such as Samba and NFS)**:

    You can configure Samba or NFS services on the development board to share specific directories on the LAN, and then access these files on the PC as if they were network drives. Configuration is relatively complex.

6. **Python HTTP server (temporary small-file sharing)**:

    If there are files in a directory on the development board that you want to download to a PC, you can quickly start an HTTP server in that directory:

    ```bash
    # On the board, go to the directory to share
    cd /path/to/share
    python3 -m http.server 8000
    ```

    Then access `http://<开发板IP地址>:8000` in a PC browser to see the file list and download files.

Choose the method based on file size, transfer frequency, network environment, and personal preference. For synchronizing code and configuration files during development, SCP/SFTP or the built-in file synchronization of VS Code Remote-SSH is usually the most convenient.

### No Picture or Abnormal Display After Connecting an HDMI Monitor

**Cause**: HDMI display issues may be caused by monitor compatibility, cables, system configuration, power supply, or hardware failure.

**Solution**: Troubleshoot item by item in the following aspects.

1. **Monitor compatibility**:
    * Some monitors may not be fully compatible with the specific resolution or refresh rate output by the RDK board.
    * RDK OS 4.x/5.x introduces more HDMI resolution support, but may also cause compatibility issues with some older monitors.
    * Usually, a standard 1080p (1920x1080) monitor connected directly at board boot has better compatibility.
2. **Cable issues**: Ensure the HDMI cable used is good quality and firmly connected. Try replacing it with another HDMI cable.
3. **RDK system configuration**:
    * For Desktop edition systems, ensure graphical interface services (such as GDM) start normally.
    * For Server edition systems, by default HDMI may only output the boot LOGO or console information, without a graphical desktop.
    * In RDK OS 4.x/5.x, if display incompatibility occurs, try first connecting to the board via VNC (Virtual Network Computing) (if enabled), then manually adjusting the HDMI output resolution in the system. Reference: [HDMI Display Issues and Resolution Adjustment](https://developer.d-robotics.cc/forumDetail/204825652464181769)
4. **Power supply issues**: Although not direct, severe insufficient power may prevent the system from initializing the display subsystem properly.
5. **Hardware issues**: In rare cases, it may be a hardware failure of the board's HDMI interface or the monitor itself.

### Capture EDID Information When an HDMI Monitor Is Not Supported

**Cause**: If your HDMI monitor cannot display normally or displays abnormally, technical support may need the monitor's EDID (Extended Display Identification Data) information to help diagnose the issue or add compatibility support. EDID contains information such as monitor characteristics, supported resolutions, and timings.

**Solution**: Common methods for obtaining EDID information include:

1. **Through Linux command-line tools (if the board can partially boot or is accessible in another way)**:
    * You can use tools such as `get-edid` and `parse-edid` in the `read-edid` package. First install these tools: `sudo apt install read-edid`.
    * Then try reading the EDID of the connected monitor.
2. **Use dedicated EDID reading hardware/software**: Some monitor testing tools or dedicated EDID programmers can directly read and save EDID information.
3. **Read on a PC**: If the monitor works normally when connected to a PC running Linux or Windows, you can also try reading its EDID information on the PC.
    * On Linux, you can use `xrandr --props` to view the properties of the connected monitor, which may include EDID information, or use `get-edid | parse-edid`.
    * On Windows, you can use tools such as MonitorInfoView (NirSoft) or Phoenix EDID Designer.

After obtaining the EDID data (usually a binary file or hexadecimal text), you can provide it to technical support. For the method to capture EDID on the D-Robotics RDK platform, refer to the official forum guide post: [How to Provide EDID Information for an Unsupported Monitor](https://developer.d-robotics.cc/forumDetail/235046352323895808)

### RDK S100 Desktop Power Statistics Application Does Not Display All Device Nodes

**Cause**: RDK S100 does not support this by default and does not provide the corresponding driver.

**Solution**: If you need support for displaying adapter information and battery information, contact the power management chip vendor to provide a driver.

## Compilation and Development Environment

### Install VS Code Locally on the Development Board and Connect Remotely

**Solution**:

* **Local VS Code installation**: As an embedded ARM architecture device, the RDK development board usually **does not directly support** locally installing and running the full VS Code desktop application on it. VS Code officially mainly provides desktop versions for the x86_64 architecture.
* **Remote development (recommended)**: It is strongly recommended to install VS Code on your PC (Windows, macOS, or Linux) and use its powerful **Remote - SSH** extension to connect remotely to the RDK development board. In this way, you get the full VS Code experience on the PC (including code editing, IntelliSense, debugger frontend, etc.), while actual code compilation, execution, and debugging are performed on the RDK board.

    **Step overview**:
    1. Install the "Remote - SSH" extension in VS Code on the PC.
    2. Ensure your PC and the RDK board are on the same LAN, and that the SSH service on the RDK board is started and reachable on the network.
    3. Configure the SSH connection to the RDK board in VS Code (usually `ssh 用户名@板卡IP地址`).
    4. After connecting, you can open folders on the RDK board directly in VS Code for development.

### Use RDK-Specific Python Packages in a Conda Virtual Environment

**Cause**: Python packages provided by D-Robotics, such as `Hobot.GPIO` (GPIO control) and `hbm_runtime` (intelligent computing architecture inference runtime, called `hobot_dnn` in historical versions), are usually precompiled and optimized for the RDK system Python environment and may depend on specific system-level libraries and drivers. Using these packages in Python virtual environments such as Conda may encounter challenges because virtual environments are designed to isolate dependencies.

**Solution**: The following are some possible methods and precautions.

1. **Whether the official provides Conda support or `.whl` files**:
    * First, check the latest D-Robotics official documentation, developer community, or GitHub repositories to see whether official installation instructions for the Conda environment are provided, or whether packages in `.whl` format that can be installed via `pip` in a Conda environment are directly released. This is the most ideal case.
2. **Try installing packages from system paths via `pip` in a Conda environment (if no `.whl` is available)**:
    * If these packages are already installed in the RDK system Python environment (for example, `/usr/lib/python3/dist-packages/` or a similar path), and the Python version of the Conda environment is compatible with the version used to compile these packages, you can try pointing `pip` to these package paths after activating the Conda environment. **However, this approach is generally not recommended** and has a low success rate, because `pip` is mainly used to install from PyPI or local `.whl`/source packages.
3. **Modify `PYTHONPATH` or `sys.path` (not recommended, error-prone)**:
    * An irregular method is to manually add the paths of these specific packages in the system Python environment to the `PYTHONPATH` environment variable of the Conda environment after activating it, or dynamically modify `sys.path` in a Python script.
    * **Risk**: This method very easily causes dependency conflicts, version mismatches, and runtime errors that are hard to track, because the isolation of the Conda environment is broken. It is strongly not recommended for production or complex projects.
4. **Use the system Python environment**:
    * If your project does not have very strict requirements for Python environment isolation, or mainly focuses on developing around these RDK-specific packages, the simplest and most direct method may be to **use the Python environment built into RDK directly** instead of Conda. These packages are usually already configured in the system environment.
5. **Containerized solution (Docker)**:
    * If D-Robotics officially provides Docker images containing these packages and complete dependencies, using these features in Docker containers is a more reliable isolation and deployment solution.
6. **Build from source (if officially provided and permitted)**:
    * If the source code of these specific packages is open and build guides for the ARM architecture are available, in theory you can try building and installing these packages from source in your Conda environment. However, this usually requires high technical capability and time investment.

**Summary**: First look for official support for the Conda environment. If not officially supported, using the system Python environment directly may be the most reliable solution. Avoid forcibly mixing packages from different environments by modifying `PYTHONPATH` and similar methods, unless you clearly understand the potential risks and how to resolve conflicts.

### Driver Signature Error When Loading a Self-Compiled Kernel Module

**Cause**: Newer Linux kernels, especially on systems with Secure Boot enabled or with default security policies of some distributions, require modules loaded into the kernel (`.ko` files) to have valid digital signatures. If you compile a kernel module yourself without signing it, you may encounter this error when trying to load it with `insmod` or `modprobe`.

**Solution**: The solution usually involves the following steps.

1. **Generate a signing key pair**:

    You need a pair of public and private keys for signing. You can use the `openssl` tool to generate them.

    ```bash
    openssl req -new -x509 -newkey rsa:2048 -keyout MOK.priv -outform DER -out MOK.der -nodes -days 36500 -subj "/CN=My Module Signing Key/"
    ```

    This generates the private key `MOK.priv` and the public key `MOK.der`.

2. **Sign the kernel module**:

    The Linux kernel source tree usually includes a signing script `scripts/sign-file`. You need to use this script, your private key, and the newly generated public key (or a public key trusted by the kernel) to sign the compiled `.ko` file.

    ```bash
    # Assume you are in the kernel source directory and MOK.priv and MOK.der are in the current directory
    # The KBUILD_SIGN_PIN environment variable may be needed for password prompts during automatic signing (if the key has a password)
    sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 ./MOK.priv ./MOK.der /path/to/your/module.ko
    ```

    Paths and specific parameters may need to be adjusted according to your kernel version and environment.

3. **Register the signing public key in the system MOK (Machine Owner Key) list**:

    To make the kernel trust your signature, import the public key used for signing (`MOK.der`) into the system MOK list. This is usually done with the `mokutil` tool.

    ```bash
    sudo mokutil --import MOK.der
    ```

    After running this command, the system will prompt you to set a temporary password. **Remember this password.**

4. **Reboot the system and confirm the import in MOK Manager**:

    Restart the computer. During boot (usually after UEFI/BIOS and before the operating system loads), the system enters a blue MOK Manager interface (Shim). Select "Enroll MOK" or a similar option, then enter the temporary password set earlier to confirm importing the new public key.

5. **Load the signed module**:

    After completing the above steps, your kernel module should be effectively signed and the kernel will trust the signature. Trying to load the `.ko` file again should no longer report a signature error.

**Important notes**:

* The above steps are a general process; specific commands and details may vary depending on your Linux distribution, kernel version, and Secure Boot configuration state.
* **Be sure to refer to the detailed guide on "Kernel Module Signing" in the official documentation for your Linux distribution and kernel version.**
* The "Linux Development" or "Driver Development" chapters in the D-Robotics official RDK documentation may also contain specific module signing guidance for the RDK platform:

    <DocScope products="RDK S100">

    [Kernel Headers and Module Compilation](../07_Advanced_development/03_system_software/09_kernel_headers.md) (see the specific section on module signing in this document).

    </DocScope>

### Out of Memory When Compiling Large Projects or Running Memory-Intensive Tools

**Cause**: Out of Memory (OOM) is a common issue when compiling large projects or running memory-intensive applications on embedded devices or resource-constrained development machines.

**Solution**: The following are some solutions.

1. **Increase Swap space**:

    When physical memory (RAM) is insufficient, the system can use part of the disk as virtual memory (Swap). This can alleviate OOM issues, but performance is much slower than physical memory.

    * **Create and enable a Swap file (the example creates a 4GB Swap; adjust the size as needed)**:

        ```bash
        # 1. Create an empty file of the specified size
        sudo fallocate -l 4G /swapfile
        # 2. Set file permissions
        sudo chmod 600 /swapfile
        # 3. Set up the file as swap space
        sudo mkswap /swapfile
        # 4. Enable the swap file
        sudo swapon /swapfile
        # 5. (Optional) Verify that swap is active
        swapon --show
        free -h
        ```

    * **Make it mount automatically at boot**: Edit the `/etc/fstab` file and add the following line at the end:

        ```text
        /swapfile none swap sw 0 0
        ```

    * **Disable Swap (if needed)**:

        ```bash
        sudo swapoff /swapfile
        sudo rm /swapfile # Delete the file if it is no longer needed
        # Also remember to remove the corresponding line from /etc/fstab
        ```

2. **Reduce build parallelism/number of threads**:

    The build process (especially for C++ projects) usually starts multiple parallel build tasks to speed up, but this also consumes a lot of memory.

    * **`make` command**: Use the `-j` parameter to specify the number of parallel tasks. For example, single-threaded build:

        ```bash
        make -j1
        ```

        You can try `-j2`, `-jN` (N is half the number of CPU cores or less).

    * **`colcon build` (ROS2)**:
        * Limit the number of packages compiled in parallel:

            ```bash
            colcon build --parallel-workers 1
            ```

        * Disable parallel package compilation and use sequential compilation (slower but lower memory usage):

            ```bash
            colcon build --executor sequential
            ```

        * Use together:

            ```bash
            colcon build --executor sequential --parallel-workers 1
            ```

    * **`cmake`**: CMake itself does not directly control make's parallelism, but it ultimately executes through make. You can pass the `-j` parameter when invoking make.
    * **Set the `MAKEFLAGS` environment variable (temporary)**:

        ```bash
        export MAKEFLAGS="-j1"
        # Then run colcon build or another build command
        ```

3. **For model conversion tools**:
    * In the model conversion `yaml` configuration file, look for an option similar to `compiler_parameters` -> `jobs: 1` to limit the number of parallel processes for model compilation (for example, certain stages in the ONNX to BIN model process). For specific parameter names, refer to the latest algorithm toolchain documentation.
4. **Close unnecessary background services and applications**:

    Before compiling or running memory-intensive tasks, close other memory-consuming programs (such as the graphical interface, browser, other services, etc.) to free more physical memory.

5. **Use a development machine/server with higher specifications for compilation**:

    If cross-compiling for RDK on an x86 development machine whose memory is also limited, consider using a machine with a higher memory configuration. For on-board compilation, if resources are really insufficient, cross-compilation is a better choice.

6. **Step-by-step/modular compilation**:

    For very large projects, if the build system supports it, try compiling only part of the project, or split the project into smaller modules and compile them independently.

The choice of method or combination depends on the specific error message, available resources, and compilation time requirements. Increasing Swap is usually a relatively general mitigation method.

### Configure a Cross-Compilation Environment for RDK

**Solution**: Cross-compiling applications for RDK boards (usually ARM architecture) generally requires an x86 Linux development host. Ubuntu LTS versions (such as Ubuntu 20.04 or 22.04) are recommended, with a cross-compilation toolchain and the corresponding target system SDK (Sysroot) configured on it. Specific configuration steps vary depending on the program type (such as ordinary Linux C/C++ programs or ROS/TROS packages) and the target RDK model and system version.

1. **Compile ordinary Linux C/C++ applications**:
    * **Obtain the cross-compilation toolchain**: D-Robotics officially provides corresponding cross-compilation toolchains for the RDK series platforms (for example, containing tools such as `aarch64-linux-gnu-gcc` and `aarch64-linux-gnu-g++`). This toolchain may be provided as part of the SDK or downloaded separately from the developer community.
    * **Install and configure the toolchain**: Following the official documentation, extract the downloaded toolchain archive to a suitable path on your development host (for example, `/opt/toolchains/`). Then add the toolchain's `bin` directory (containing compilers and other executables) to your development host's `PATH` environment variable so the system can find these cross-compilation commands.
    * **Prepare Sysroot**: Cross-compilation requires not only a compiler, but also library files (such as glibc, libstdc++, and other dependent libraries) and header files from the target board system environment. This collection is called Sysroot. Sysroot can be extracted from the official RDK SDK or copied from the root filesystem of an RDK board that has been flashed with the system. During compilation, specify the Sysroot path with the compiler's `--sysroot=<path_to_sysroot>` parameter.
    * **Use CMake for cross-compilation**: If your project uses CMake as its build system, it is recommended to create a CMake toolchain file (for example, `aarch64-rdk.cmake`). In this file, specify:
        * Target system name (`CMAKE_SYSTEM_NAME` is usually set to `Linux`).
        * Target processor architecture (`CMAKE_SYSTEM_PROCESSOR` is usually set to `aarch64`).
        * Full paths to the C cross-compiler (`CMAKE_C_COMPILER`) and C++ cross-compiler (`CMAKE_CXX_COMPILER`).
        * Sysroot path (`CMAKE_SYSROOT`).
        * Path settings for finding libraries and header files (`CMAKE_FIND_ROOT_PATH`).

        Then, when running CMake to configure the project, specify this toolchain file with the `-DCMAKE_TOOLCHAIN_FILE=/path/to/your/aarch64-rdk.cmake` parameter.
    * **Refer to official manuals**: For detailed cross-compilation environment setup steps, toolchain file examples, and compilation parameters, be sure to refer to the "Linux Application Development" or "Cross-Compilation Environment Setup" chapters in the official User Manual or SDK Development Guide for your RDK model and version.

2. **Compile ROS/TROS packages**:
    * **Use the official Docker cross-compilation environment (strongly recommended)**: This is the **most recommended and convenient** way to cross-compile TROS packages. D-Robotics officially usually provides preconfigured Docker images that already integrate:
        * The cross-compilation toolchain required for a specific TROS version (such as Foxy or Humble).
        * ROS build tools such as Ament/Colcon.
        * Cross-compiled versions of all basic ROS libraries and dependencies corresponding to the target board TROS environment.
        * **Procedure**:
            1. Pull the cross-compilation Docker image for the corresponding TROS version from official channels (such as Docker Hub or D-Robotics official servers).
            2. Start the Docker container according to the official documentation and mount your ROS workspace source directory into the container.
            3. In the Docker container terminal, use `colcon build` with appropriate cross-compilation parameters (usually preset in the Docker environment) to build your workspace.
        * **Refer to official manuals**: The sections on "Source Installation", "Developer Guide", or "Cross-Compilation" in the TROS User Manual usually provide detailed Docker usage and command examples. See [TROS Manual](https://developer.d-robotics.cc/tros_doc/tros).
    * **Manually configure the ROS/TROS cross-compilation environment (strongly not recommended; very complex and error-prone)**: If you do not use the official Docker environment, manually setting up a complete ROS/TROS cross-compilation environment from scratch is a very complex and time-consuming task. You need to cross-compile all core ROS components, message types, and dependency libraries yourself, and configure a large number of cross-compilation parameters and environment variables for build tools such as Colcon. This is usually only suitable for developers with extensive cross-compilation and ROS build system experience.

**General cross-compilation recommendations**:

* **Read official documentation carefully**: For the RDK model and target system version you use, always refer to the latest official development documentation, SDK documentation, and porting guides.
* **Keep environment consistency**: The versions of libraries used in the cross-compilation environment (especially system libraries and core dependencies) should be kept as consistent as possible with, or compatible with, the library versions actually running on the target RDK board, to avoid link errors or inconsistent behavior at runtime.
* **Correct Sysroot configuration is critical**: Whether compiling ordinary Linux programs or ROS packages, correctly configuring and using Sysroot is key to successful cross-compilation.

## Other General Questions

### General Recommendations for Preliminary RDK Troubleshooting

**Solution**: Before seeking help with RDK-related issues, perform the following preliminary checks.

1. **Consult the latest official manuals**: Ensure you reference the latest official User Manual, development documentation, and release notes. Official documentation usually contains the latest information and solutions for known issues. You can get the latest documentation from the RDK Documentation Center: [RDK Documentation Center](https://developer.d-robotics.cc/rdk_doc_center/)
2. **Update the system and related packages**: Many issues may be fixed in newer software versions. Ensure that the operating system on your RDK board and all key packages such as `hobot-*` and `tros-*` are updated to the latest stable version. You can usually update with the following command:

    ```bash
    sudo apt update && sudo apt upgrade
    ```

    When asking questions, also provide the current system and package version information obtained with commands such as `sudo rdkos_info` and `apt list --installed | grep hobot`.

3. **Carefully check hardware connections**: Ensure all hardware connections are firm and reliable, including the power cable, debug serial cable, camera cable, network cable, and other peripheral connections. Poor contact is the root cause of many issues.
4. **Provide complete issue reproduction information**: When asking the community or technical support for help, provide the following information as much as possible:
    * **Clear problem description**: What problem was encountered? What is the expected result? What phenomenon was actually observed?
    * **RDK hardware model and system version**: For example, RDK S100, RDK OS 4.x.
    * **Related package versions.**
    * **Detailed reproduction steps**: Explain step by step how to operate to trigger the issue.
    * **Complete error logs or screenshots**: Including serial output, dmesg information, application error output, etc.
    * **Solutions you have tried and their results.**

    Providing sufficient information helps others understand and locate your problem faster.

### Docker Images, OE Packages, or Samples Packages Fail to Download or Download Slowly

**Solution**:

1. **Docker images (for example, for algorithm toolchains and cross-compilation environments)**:
    * **Official sources**: Docker images are usually first released on Docker Hub. D-Robotics may also provide download links or pull methods for some key images on its own servers or in specific developer community resource posts.
    * **Network issues**: If pulling from Docker Hub is slow or fails, it may be due to network restrictions or international bandwidth. Try configuring Docker to use domestic registry mirror services (such as Alibaba Cloud, DaoCloud, NetEase Honeycomb, etc., which provide such services).
    * **Community resources**: Pay attention to announcements or resource download areas in the D-Robotics developer community; sometimes image acquisition solutions for domestic users are provided. For example, this post once provided related resources: [D-Robotics Developer Community Forum Related Post](https://developer.d-robotics.cc/forumDetail/136488103547258769) (verify the latest validity of the link and content).
2. **OE (OpenEmbedded) packages / BSP (Board Support Package)**:
    * Packages related to the OE build environment or complete BSPs (including kernel source, drivers, filesystem build scripts, etc.) are usually large. If officially available for direct download, ensure your network connection is stable and has sufficient bandwidth.
    * These resources are generally provided as download links in the "Resource Center" section of the developer community or on the product documentation page for the corresponding RDK model.
3. **Embedded development Samples packages (example code)**:
    * Example code packages may be provided as part of the BSP (for example, under `bsp/samples/` or a similar directory after extracting the BSP).
    * They may also be provided as a standalone SDK, code repository (such as the `D-Robotics` organization on GitHub), or compressed archive.
    * Carefully check the official documentation or quick start guide for the corresponding RDK model and version to find the correct way to obtain official example code.
4. **General download recommendations**:
    * **Use download tools**: For larger files, use download tools that support resumable downloads.
    * **Check the network environment**: If you are on a company or organization network, check whether a firewall, proxy server, or network policy restricts large file downloads or access to specific domains.
    * **Download off-peak**: Try downloading during periods of lower network load.
    * **Prefer official channels**: Always prefer to obtain development resources from the D-Robotics official developer community, links provided in official documentation, or official GitHub repositories to ensure file correctness, completeness, and security.
