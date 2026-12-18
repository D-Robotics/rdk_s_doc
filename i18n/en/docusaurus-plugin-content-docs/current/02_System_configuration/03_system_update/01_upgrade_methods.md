---
title: "System Upgrade Methods"
sidebar_position: 2
description: "RDK OS upgrade methods: apt package upgrade and firmware flashing"
---

# System Upgrade Methods

RDK OS upgrades fall into two categories: **apt package upgrade** (updating software packages) and **firmware flashing** (directly flashing an image or partitions). Within the same major version, using `apt` to upgrade is relatively safe; across major versions (such as 5.0.x → 5.1.x), firmware flashing is recommended, as upgrading across major versions via `apt` from historical versions may carry compatibility risks. miniboot is special: either method triggers flashing, as described below.

## apt Package Upgrade

Use `apt` to update packages such as `hobot-*` and `tros-*`, without flashing the image or touching the bootloader and partitions. For commands and precautions, see [Package Management apt](./02_apt_usage.md).

## Firmware Flashing

Firmware flashing is used for cross-major-version upgrades or replacing firmware components. It overwrites the board system; back up board data before flashing.

### Full Image Flashing (Across Major Versions)

Across major versions (such as 5.0.x → 5.1.x), the entire system image must be reflashed:

1. Back up custom configurations on the board (private content under `/etc` and `/opt`).
2. Download the target version image (see [Image Download](../../01_Quick_start/03_install_os_and_setup/01_instruction.md)).
3. Flash the new image following the [Flashing Steps](../../01_Quick_start/03_install_os_and_setup/02_burn.md).
4. After flashing, use [System Status](../../01_Quick_start/03_install_os_and_setup/03_system_status.md) to confirm the version.

:::warning Warning
Full image flashing overwrites the system image and clears the rootfs. Back up custom configurations on the board in advance (private content under `/etc` and `/opt`). Private packages installed via apt and configurations need to be redeployed after the upgrade; in production environments, verify on a test board first.
:::

### miniboot Flashing (Component Level)

miniboot is special: whether you use `apt` or full image flashing, miniboot will be flashed.

- When installing/upgrading `hobot-miniboot` via `apt`, the deb installation stage automatically calls `rdk-miniboot-update` to complete the flashing.
- `rdk-miniboot-update` uses direct flash: it performs a full-chip `dd` overwrite of NOR, updating all miniboot-related NOR partitions at once (including the BAK partition and both A/B slots).
- The `acore_cfg`, `bl31`, `optee`, and `uboot` partitions on eMMC/UFS are `dd`-ed one by one, writing only the current slot.
- Applies only to non-OTA images; for OTA images, use [System OTA Upgrade](../../07_Advanced_development/03_system_software/06_ota_system.md).

For details, see [miniboot Upgrade](../../07_Advanced_development/03_system_software/07_ota_miniboot.md).

## Verification

- apt package upgrade: after `apt upgrade`, `apt list --upgradable` shows no packages pending upgrade, and system functions work normally.
- Full image flashing: after flashing the target image, use [System Status](../../01_Quick_start/03_install_os_and_setup/03_system_status.md) to confirm the version number has reached the target major version.
- miniboot flashing: after `rdk-miniboot-update` completes and the board reboots, successful startup means success.

## FAQ

- **Cannot boot after `apt upgrade`**: Upgrading across major versions carries compatibility risks; reflash the correct image.
- **System anomaly after flashing**: Confirm the image version matches the board model; firmware downgrading carries compatibility risks; confirm that the downgrade path is officially supported.
