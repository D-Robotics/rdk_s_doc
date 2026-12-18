---
title: "BSP Source Code Layout"
sidebar_position: 2
description: "RDK S100/S600 BSP source directory structure and key script descriptions"
---

# BSP Source Code Layout

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

This section describes the top-level directory structure and key build scripts of the RDK BSP source code, helping developers quickly locate the components they need to modify.

**Target audience**: Mode 3 deep-customization developers — R&D engineers who need to locate components or scripts in the BSP source code.

**Prerequisites**: have obtained the BSP source package (root directory `rdk-gen`); can be used together with the build process in [Set Up the Development Environment](./01_environment_build.md).

**Relationship with other modules**: this page is an index of the entire BSP structure; for deb package development, see [deb package development](../03_system_software/01_deb/01_deb.md); for build system details, see [Build System Development Guide](./03_rdk_gen.md); for image customization, see [System Customization](../03_system_software/02_system_customization/01_system_customization.md).

<DocScope products="RDK S100, RDK S600" versions=">= 5.3.0">

RDK S100 and RDK S600 are merged into the same source tree. The component directories under `source/` are platform-independent; platform differences are distinguished by the build configurations under `build_params/` and the runtime configurations inside each component.

</DocScope>

## Top-Level Directories

The BSP source root is `rdk-gen` (the source directory after download and extraction), which is responsible for packaging, building the samplefs, and compiling:

```text
rdk-gen/
├── mk_debs.sh              # Builds all deb packages
├── mk_kernel.sh            # Builds the kernel
├── mk_rootfs.sh            # rootfs operation library (deb download/install, initramfs), orchestrated by pack_image.sh
├── pack_image.sh           # Main entry for building the system image
├── download_deb_packages.sh # Downloads prebuilt deb packages
├── download_samplefs.sh    # Downloads the samplefs
├── lunch.sh                # Selects the build version and writes the build_params/current.conf symlink
├── hobot_customize_rootfs.sh # rootfs customization (create users, enable/disable startup items, etc.)
├── config/
│   └── hobot_config.sh     # Placeholder script, no-op by default
├── source/                  # deb package sources
│   ├── bootloader/          # U-Boot
│   ├── kernel/              # Linux kernel
│   ├── hobot-io/            # Simple I/O API (sp_vio/sp_codec, etc.)
│   ├── hobot-io-samples/    # I/O example code
│   ├── hobot-spdev/         # Python Simple API
│   ├── hobot-sp-samples/    # Python example code
│   ├── hobot-dnn/           # BPU inference library
│   ├── hobot-camera/        # Camera driver
│   ├── hobot-drivers/       # Other drivers
│   ├── hobot-multimedia/    # Multimedia library (cdev)
│   ├── hobot-multimedia-dev/ # Multimedia development library
│   ├── hobot-multimedia-samples/ # Multimedia examples
│   ├── hobot-configs/       # System configuration files
│   ├── hobot-utils/         # System utilities
│   ├── hobot-audio-config/  # Audio configuration
│   ├── hobot-firmware/      # Firmware
│   ├── hobot-miniboot/      # miniboot
│   ├── hobot-wifi/          # Wi-Fi driver
│   └── hobot-ethercat/      # EtherCAT
├── ota_tools/               # OTA tools
├── build_params/            # Build configurations; the current.conf symlink points to the selected *.conf
└── LICENSE
```

## Key Scripts

| Script | Purpose |
| --- | --- |
| `lunch.sh` | Selects the build version and points `build_params/current.conf` to the selected conf |
| `pack_image.sh` | Main entry for building the system image (downloads samplefs/deb, customizes rootfs, packages the image) |
| `mk_debs.sh` | Builds all RDK-customized deb packages under `source/` |
| `mk_kernel.sh` | Builds the Linux kernel |
| `mk_rootfs.sh` | rootfs operation library (deb download/install, initramfs), orchestrated by pack_image.sh |
| `download_samplefs.sh` | Downloads the prebuilt base Ubuntu root filesystem (samplefs) |
| `download_deb_packages.sh` | Downloads prebuilt RDK-customized deb packages |
| `hobot_customize_rootfs.sh` | rootfs customization (create users, enable/disable startup items, etc.) |
| `config/hobot_config.sh` | Placeholder script, no-op by default; board-level configuration is actually provided by `build_params/*.conf` |

## Typical Build Workflow

<DocScope products="RDK S100, RDK S600" versions=">= 5.3.0">

```bash
cd rdk-gen
./lunch.sh                    # First select the build version (SoC, image type, release/beta)
sudo ./pack_image.sh          # One-click system image build
./mk_kernel.sh                # Build the kernel only
./mk_debs.sh                  # Build all deb packages
```

</DocScope>

<DocScope products="RDK S100, RDK S600" versions="< 5.3.0">

```bash
cd rdk-gen
sudo ./pack_image.sh  # One-click system image build
./mk_kernel.sh        # Build the kernel only
./mk_debs.sh          # Build all deb packages
```

</DocScope>

See [Set up the development environment](./01_environment_build.md) for details.
