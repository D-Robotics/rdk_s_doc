---
title: "Package Management apt"
sidebar_position: 1
description: "Querying, installing, upgrading, and removing apt packages on RDK OS"
---

# Package Management apt

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

RDK OS is based on Ubuntu and uses `apt` to manage software packages. The system is preconfigured with the D-Robotics official apt source (providing RDK-specific packages such as `hobot-dnn` and `hobot-camera`), the Ubuntu official source, and the ROS2 source. Users can use `apt` to install common tools, and can also build productized integration based on `apt` and the configuration layer.

## Package Sources

RDK OS comes with three types of software sources: the D-Robotics dedicated source, the Ubuntu source, and the ROS2 source:

<DocScope products="RDK S600">

```text
http://archive.d-robotics.cc/ubuntu-rdk-s600-beta noble main
http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports noble main universe multiverse
http://mirrors4.tuna.tsinghua.edu.cn/ros2/ubuntu noble main
```

</DocScope>

<DocScope products="RDK S100">

```text
http://archive.d-robotics.cc/ubuntu-rdk-s100-beta jammy main
http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports jammy main universe multiverse
http://mirrors4.tuna.tsinghua.edu.cn/ros2/ubuntu jammy main
```

</DocScope>

- **D-Robotics dedicated source** (`archive.d-robotics.cc/ubuntu-rdk-s600-beta` / `ubuntu-rdk-s100-beta`): provides RDK-specific packages (the `hobot-*` series) and the tros.b robot middleware (the `tros-*` series, not preinstalled with the image).
- **Ubuntu source** (`mirrors.tuna.tsinghua.edu.cn/ubuntu-ports`, Tsinghua mirror): provides general Ubuntu packages.
- **ROS2 source** (`mirrors4.tuna.tsinghua.edu.cn/ros2/ubuntu`): provides ROS2 packages (`ros-*`), which are runtime dependencies of tros.b. They are not preinstalled with the image; download and install them via `apt install` when needed.

## Common Commands

### Query

```bash
# List installed packages
apt list --installed

# Search for packages
apt search <keyword>

# Show package details
apt show <package-name>
```

### Install/Remove

```bash
# Install (using htop as an example)
sudo apt install htop

# Remove
sudo apt remove htop          # Keep configuration
sudo apt purge htop           # Remove configuration as well
```

### Upgrade

:::warning
`apt upgrade` / `full-upgrade` may upgrade `hobot-*` system packages, and upgrading across major versions carries compatibility risks. Verify on a test board before upgrading in production. Major version upgrades (such as RDK OS major version changes) require reflashing the image; see [System Upgrade Methods](./01_upgrade_methods.md).
:::

Regularly updating the system provides bug fixes, security patches, and new features in a timely manner. However, directly running `apt upgrade` also upgrades RDK-specific packages (`hobot-*` / `tros-*`), which carries compatibility risks across versions. **It is strongly recommended to back up first before upgrading**, then follow the method below to update only Ubuntu packages without touching RDK-specific packages:

```bash
# 1. Back up the list of currently installed packages for rollback
dpkg --get-selections > ~/dpkg-selections-backup.txt

# 2. Hold RDK-specific packages (hobot-* / tros-*) to prevent accidental upgrades
sudo apt-mark hold $(apt list --installed 2>/dev/null | grep -E '^(hobot-|tros-)' | cut -d/ -f1)

# 3. Refresh the index and upgrade the remaining system packages
sudo apt update
sudo apt upgrade
```

Upgrade RDK-specific packages separately with `sudo update_rdkos` (only upgrades `hobot-*` / `tros-*`, without touching Ubuntu packages); do not mix them into `apt upgrade`.

## RDK-Specific Packages

A set of `hobot-*` packages is preinstalled on RDK boards (`dpkg -l | grep hobot`, excerpt):

```text
ii  hobot-audio-config   5.0.0       arm64   Configuration files of audio hat
ii  hobot-camera         5.1.0       arm64   Camera Sensor Support Package
ii  hobot-configs         5.1.0       arm64   Hobot custom system configuration
ii  hobot-dnn             5.1.0       arm64   UCP sdk build
ii  hobot-ethercat       5.1.0       arm64   Ethercat IgH Package
```

These are system-level packages for BPU runtime, camera, audio, and so on. **Do not uninstall them at will**; otherwise, board capabilities will be affected.

<DocScope products="RDK S100, RDK S600" versions=">= 5.3.0">

## Source Package Download and Recompilation

Starting from 5.3.0, the D-Robotics source provides source packages (`.dsc` and `.tar.xz`) for `hobot-camera` and `hobot-spdev`. You can download the source code on the board, recompile it, and package it into a deb. The other `hobot-*` packages do not currently provide source packages; use the following command to check whether a package provides one:

```bash
apt-cache showsrc <package-name>
```

The preinstalled `sunrise.list` already contains `deb-src` lines, with addresses the same as the binary sources. You can confirm with the following command:

```bash
grep deb-src /etc/apt/sources.list.d/sunrise.list
```

Take `hobot-spdev` as an example:

```bash
# 1. Download and unpack the source code, generating hobot-spdev-<version>/ in the current directory
apt-get source hobot-spdev

# 2. Install build dependencies: the image already includes gcc, cmake, and required libraries; only the packaging tool debhelper is missing
sudo apt-get install -y debhelper

# 3. Enter the source directory, compile and package (binary package only, without signing)
cd hobot-spdev-<version>
dpkg-buildpackage -b -us -uc

# 4. Install the new package
sudo dpkg -i ../hobot-spdev_<version>_arm64.deb
```

The name of the unpacked directory is determined by the version in `debian/changelog`; refer to the output of `apt-get source`.

If the system is not a preinstalled desktop image, other `Build-Depends` may be missing; use `sudo apt-get build-dep hobot-spdev` to install them all at once.

Compilation only covers the source code included in the package: `hobot-spdev` compiles the bundled `nanovg` static library and three libraries, `libhbspdev`, `libsrcampy`, and `libspcdev`; the package contains no precompiled libraries. Other dependencies dynamically link against versions already installed on the system, including `libcam` and `libvpf` from `hobot-multimedia`, `hobot-dnn`, ffmpeg's `libav*`, `EGL` and `GLES`, and `python3.12`; these libraries are not recompiled during the build.

Packages you compile and install yourself only apply to the local machine and do not affect versions provided by the official source.

The `hobot-camera` process is the same; just replace the package name. Compiling and packaging `hobot-spdev` on an S100 6-core board takes about 1 minute; the time on S600 depends on the core count and load.

### Verification

```bash
# Package is installed
dpkg -l hobot-spdev

# Python interface can be imported (postinst installs the hobot_vio wheel into the Python environment)
python3 -c "import hobot_vio; print(hobot_vio.__file__)"

# No missing dynamic library dependencies
ldd /usr/lib/libhbspdev.so | grep -c "not found"
```

The `Depends` of locally built packages are generated by `dpkg-shlibdeps` based on the actual dynamic libraries on the board, so the entries may be more numerous than those of the official package. The two can replace each other for installation; the version number is as shown by `dpkg -l`.

</DocScope>

## Disk Usage

Packages installed by `apt` occupy rootfs space. To check and clean up:

```bash
# Check disk usage
df -h /

# Clean up the apt cache
sudo apt clean               # Clear /var/cache/apt/archives
sudo apt autoremove          # Remove unnecessary dependencies
```

For rootfs expansion, see [Storage and Disk Management](../12_storage.md).

## Verification

- Source effective: the output of `apt policy` includes `archive.d-robotics.cc` (the D-Robotics dedicated package source), the Ubuntu source, and the ROS2 source.
- Installation successful: `apt list --installed | grep <包名>` shows the installed package, or `apt show <包名>` displays its details.
- Upgrade result: `apt list --upgradable` lists the packages pending upgrade; after upgrading, `df -h /` shows the change in rootfs usage.

## FAQ

### System Malfunctions After an Upgrade

**Cause**: Upgrading across major versions with `apt upgrade` is not supported and introduces compatibility issues.

**Solution**: Reflash the image of the correct version; within the same major version, confirm the packages pending upgrade before upgrading, and validate on a test board in production environments first.

### Missing Capabilities After Accidentally Removing hobot-* System Packages

**Cause**: `hobot-*` packages are system-level packages such as the BPU runtime, camera, and audio; after removing them, the corresponding board capabilities stop working.

**Solution**: Do not remove them casually; if already removed, reinstall with `sudo apt install <包名>` and restart the corresponding services.

### apt Cache Fills Up the Disk

**Cause**: The download cache in `/var/cache/apt/archives` and unused dependencies are not cleaned up.

**Solution**: Run `sudo apt clean` to clear the cache and `sudo apt autoremove` to remove unused dependencies; if the rootfs is still short on space, see [Storage and Disk Management](../12_storage.md).
