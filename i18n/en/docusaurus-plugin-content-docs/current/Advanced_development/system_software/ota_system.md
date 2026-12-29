---
sidebar_position: 6
title: "System OTA Upgrade"
description: "System OTA Upgrade"
---

# System OTA Upgrade

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

**OTA** (Over-the-Air Technology) is a technology that enables remote software upgrades over wireless networks. First introduced by the Android system to mobile devices, OTA technology greatly simplifies the traditional software upgrade process. Without connecting to a computer, users can download and install updates directly on the device. This technology brings great convenience to users and improves device maintenance efficiency.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/ota_intro.png" alt="Overview diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- In the broad application of OTA, it can be divided into two main components: the cloud side and the device side. The cloud side is responsible for handling device upgrade requests, including performing upgrade verification, delivering upgrade packages, and collecting upgrade results. The device side mainly relies on upgrade packages delivered from the cloud to complete updates and upgrades of system software (FOTA, Firmware Over-the-Air) or applications (SOTA, Software Over-the-Air).
- This document is intended to provide a user manual for underlying device-side OTA, explaining in detail the mechanisms and implementation methods of OTA in upgrading underlying system software and applications, and also providing relevant development guidance. It should be particularly noted that the system software and applications upgraded via OTA mainly refer to updating data stored in external storage (such as eMMC).
- The external deliverables of OTA are mainly a set of APIs and their corresponding implementation library (such as `libupdate.so`), which implements key functions such as underlying flashing and verification. The upper-layer OTA service architecture is implemented by the customer to interface with the customer's cloud services. After successfully downloading the upgrade package from the cloud, the OTA service calls the interfaces in `libupdate.so` to perform version upgrades and verification operations, thereby ensuring that the device can complete software updates smoothly and securely.

**Abbreviations**

| Abbreviation   | Full English Name               | Description               |
|----------|---------------------------------|--------------------------|
| SoC      | System on Chip                  | System on Chip            |
| BL[x]    | Boot Loader Stage [x]           | Boot stage x              |
| SPL      | Secondary Program Loader        | Secondary program loader  |
| GPT      | GUID Partition Table            | GUID partition table      |
| FPT      | Flash Partition Table           | Flash partition table     |
| GUID     | Globally Unique IDentifier      | Globally unique identifier |
| RSA      | RSA Algorithm                   | RSA public-key cryptosystem |
| eMMC     | embedded MultiMedia Card        | Embedded non-volatile memory |

## System Partition Table

During OTA, target partitions are updated on a per-partition basis. These partitions are distinguished by type as follows:

| Partition Type   | Attributes | Upgrade Method | Example |
|-----------|------|---------|------|
| Persistent partition | Parameter partition: generally stores configuration files and parameters that need to be loaded when the system is running, such as ubootenv in the partition table <br /><br /> User partition: refers to partitions unrelated to system startup. Generally mounted only after the system starts, such as the userdata partition | A single partition generally has no image; partition data needs to be preserved for a long time; OTA upgrade is not supported. | ubootenv, veeprom, userdata |
| AB partition | Partitions with the same prefix and suffixes _a and _b are called AB partitions. | AB partitions are upgraded alternately. | boot_a, boot_b |
| BAK partition | Partitions with the same prefix and suffix `bak` are called BAK partitions, mainly consisting of one primary partition and several backup partitions. | BAK partitions only upgrade the primary partition. After the primary partition is upgraded and verified successfully, its content is synchronized to the backup partition. |SBL, SBL_bak|

## Enabling OTA

OTA is not enabled by default on RDK. To enable it, follow the process below:

:::warning
Enabling OTA also replaces the partition table (adding a `vbmeta` partition, and changing `system` from a single partition to A/B dual partitions) and the U-Boot configuration. After changing the configuration and recompiling, **you must re-flash the entire device once**; otherwise, the partition table on the device is inconsistent with the upgrade package, and OTA will be aborted directly during the partition verification phase.

Online miniboot upgrade (`rdk-miniboot-update`) only applies to non-OTA images; it neither writes `vbmeta` nor adjusts the GPT, so it cannot replace a full-device flash.
:::

1. Before enabling OTA, if the project has not been compiled and the `out` directory has not been generated, compile the project or set up the build environment first:
        ```bash
        # Compile the project and generate images
        sudo ./pack_image.sh

        # Only set up the build environment
        sudo ./pack_image.sh -p
        ```

    Note: `-p` only sets up the deb build environment and does not generate images, but it also clears the existing `out/product/img_packages` directory, so back it up in advance.
2. Configure the conf file for the corresponding platform in build_params:

    <DocScope products="RDK S100">
    In the `build_params` directory, configure `PARTITION_FILE` to the OTA version: `export PARTITION_FILE="s100-ota-gpt.json"` and `RDK_DM_VERIFY_ENABLE` to enabled: `export RDK_DM_VERIFY_ENABLE="yes"` in `ubuntu-22.04_desktop_rdk-s100_beta.conf` and `ubuntu-22.04_desktop_rdk-s100_release.conf`;
    </DocScope>
    <DocScope products="RDK S600">
    In the `build_params` directory, configure `PARTITION_FILE` to the OTA version: `export PARTITION_FILE="s600-ota-gpt.json"` and `RDK_DM_VERIFY_ENABLE` to enabled: `export RDK_DM_VERIFY_ENABLE="yes"` in `ubuntu-24.04_desktop_rdk-s600_beta.conf`, `ubuntu-24.04_server_rdk-s600_beta.conf`, `ubuntu-24.04_desktop_rdk-s600_release.conf`, and `ubuntu-24.04_server_rdk-s600_release.conf` (you may modify only the conf files you use);
    </DocScope>

    Note: When `pack_image.sh` is run without `-c`, it reads the default conf by default, while `mk_debs.sh` packaging uses the desktop release conf. It is recommended to always specify the conf explicitly with -c during compilation, to avoid the conf you modified and the conf the script actually reads being different.

3. Configure the `RDK_OTA` variable in the board mk file for the corresponding platform:

    <DocScope products="RDK S100">
    In the `source/bootloader/device/rdk/s100` directory, configure the `RDK_OTA` variable in `board_s100_debug.mk` and `board_s100_release.mk` to enabled: `export RDK_OTA="yes"`;
    </DocScope>
    <DocScope products="RDK S600">
    In the `source/bootloader/device/rdk/s600` directory, configure the `RDK_OTA` variable in `board_s600_debug.mk` and `board_s600_release.mk` to enabled: `export RDK_OTA="yes"`;
    </DocScope>

4. Compile
   - Create a new miniboot deb package
        ```bash
        ./mk_debs.sh hobot-miniboot
        ```

     This command recompiles miniboot and U-Boot (rather than only repackaging the deb), and generates a new partition table according to the OTA configuration.
   - Recompile the local image, and use `-c` to specify the conf modified in step 2
        ```bash
        # Take desktop release as an example
        sudo ./pack_image.sh -l -c build_params/ubuntu-24.04_desktop_rdk-s600_release.conf
        ```

5. Re-flash the entire device

   Flash the newly generated `out/product/img_packages/` (such as `ufs_disk.img` and miniboot-related images) to the device as a full-device flash. Only after completing this step do the GPT and U-Boot on the device match the OTA image, and subsequent OTA upgrades become possible.

## Root File System Description (OTA Mode)

### Overview

After enabling OTA, the system uses a root file system structure of system + overlayfs.
This solution separates the read-only part of the system from the user-writable part, allowing users to perform write operations in the root file system while ensuring that the system partition is mounted read-only, thereby ensuring system stability and security while supporting differential updates of the system partition during OTA upgrades.

### Brief Description of OverlayFS

OverlayFS is a union file system (UnionFS) that can merge multiple directories into a unified view.
In overlayfs:

- Lowerdir (lower layer): read-only layer, providing the system's base file content;

- Upperdir (upper layer): writable layer, saving user modifications, additions, and deletions of files;

- Merged (merged layer): mount point view providing unified access for users.

When a file is modified or deleted, the operation only takes effect in Upperdir, while Lowerdir remains unchanged. The system prioritizes reading files from Upperdir when accessing, thereby achieving incremental overlay and read-only protection.

### Root File System Structure Solution

This system uses the following partition structure to implement overlayfs:

| Partition Type             | Mount Role | Permissions | Description                                         |
| ------------------- | -------- | ----- | -------------------------------------------------- |
| `system_A` / `system_B` | Lowerdir | Read-only | Partition containing system base files; AB dual-partition structure supports seamless OTA upgrades |
| overlay             | Upperdir | Read/Write | User data and modification storage area; does not participate in OTA upgrades |
| root (`/`)          | Merged   | Merged view | Provides a unified root directory access view |

The mounting logic of the root file system is as follows:

- `system_A` / `system_B`: system content is updated through OTA upgrades;

- overlay partition: acts as the upper directory of overlayfs, saving runtime and user modifications;

- Root directory /: the merged view of the file system seen by the user.

### Enabling overlay

overlayfs is not mounted manually from user space; it is completed through cooperation between U-Boot and initramfs:

1. At boot, U-Boot determines the root device according to the partition layout:

   - If a single `system` partition exists (non-OTA layout), boot normally in read-write mode with `root=<system> rw rootfstype=ext4 rootwait`;
   - If `system_a` / `system_b` exist (OTA layout), set `root=<当前 slot 的 system 分区> ro rootfstype=ext4 rootflags=noload rootwait overlayroot=<overlay 分区>`.

2. The initramfs `10-prepare-overlay` script reads `overlayroot=` from the cmdline; when the overlay partition is not yet ext4, it automatically executes `mkfs.ext4` to format it.

3. Then the `overlayroot` script mounts `system_<slot>` as lowerdir and the `overlay` partition as upperdir together as `/`.

Therefore, only images using the OTA partition table (including the `overlay` partition) boot in `system + overlayfs` mode; ordinary images are still mounted read-write on a single `system` partition.

### Precautions

1. Initial Flashing Behavior

    During a full-device flash, the overlay partition is formatted, and the read-only system image is written to the `system_A` / `system_B` partitions; thereafter, the system automatically establishes the overlayfs merged layer at boot.

2. OTA Upgrade Behavior

    During an OTA upgrade, only the content of the system partition is updated; the overlay partition is not changed. User configurations, installed applications, or modified files are preserved.

3. File Override Priority

    If a user manually modifies a file such as /etc/xxx, the modification is written to the overlay partition. Even if an OTA upgrade updates a file with the same name in the system partition, after the upgrade the system still preferentially shows the user-modified version (overlay has higher priority).

## OTA Packaging Tool

**This document uses OTA packages in ZIP format as examples for explanation. Unless otherwise specified, the TAR (img compressed with Zstandard) format is used in exactly the same way as the ZIP format; simply replace the .zip suffix in the document with .zst.tar.**

Currently, OTA packages support the zip format and the tar format with img compressed by zstd, with suffixes .zip and .zst.tar respectively. .zst.tar compresses img into img.zst, offering a higher compression ratio and faster decompression speed, while utilizing the tar format to support indexing.

### Introduction to the ota_tools Directory

The OTA packaging tool is located under the ota_tools/ path. This directory contains the core tools and scripts required for building OTA packages. The contents of this folder are as follows:
```bash
tree
.
├── hdiffz                 # Binary diff tool for generating OTA differential images
├── hooks                  # Hook script directory for pre/post OTA partition upgrade
│   ├── README.md          # Hook script usage instructions and naming conventions
│   ├── postinst_MCU.sh    # Post-processing script after MCU partition upgrade completion
│   └── preinst_MCU.sh     # Pre-processing script before MCU partition upgrade
├── hpatchz                # Binary patch tool for applying OTA differential images
├── mk_otapackage.py       # Main script for building OTA upgrade packages
├── ota_pack_tool.sh       # Shell wrapper script for the OTA upgrade package build process
├── ota_process            # Core OTA upgrade processing logic directory
├── ota_sign.py            # OTA upgrade package signing script
├── parse_env.py           # Build environment and configuration parsing script
├── part_ota_cmd.json      # Partition OTA upgrade command and configuration description file
├── private_key.pem        # Private key used for signing OTA upgrade packages (please keep secure)
└── zstd.py                # Zstandard compression/decompression helper module
```
The hooks directory provides scripts that are automatically executed before and after partition flashing, and can be used to insert custom processing logic during the upgrade process. Before using the packaging tool, it is recommended to understand the purpose and usage of the hooks directory.

#### OTA Upgrade Hook Mechanism

- Hook Script Placement

    The hooks directory stores pre-/post-processing scripts during the OTA partition upgrade process, used to execute custom logic before or after partition flashing, including but not limited to:

    - Environment checks before upgrade

    - Data backup and migration

    **If a partition does not require any pre- or post-processing logic, the corresponding script file can be omitted.**

- Script Naming Rules (Must Be Followed)

    To ensure that scripts can be correctly packaged and executed during the OTA upgrade process, script file names must strictly follow the naming rules below; otherwise, they will not be recognized or included in the upgrade package.

    - Pre-install Hook Script (before partition flashing)

        ```text
        preinst_<partition-name>.sh
        ```

    - Post-install Hook Script (after partition flashing)

        ```bash
        postinst_<partition-name>.sh
        ```

    Script files that do not comply with the above naming rules will not be included in the OTA upgrade package and will not be executed during the upgrade process.

    The `<分区名>` in the script file name must exactly match the partition name used in the OTA system. If you are unsure of the partition name, you can confirm it through the `base_name` field in the `out/product/img_packages/ota_tools/ota_info.json` file.

- Usage Example

    Taking the MCU partition as an example

    - Open the `out/product/img_packages/ota_tools/ota_info.json` file and check the `base_name` field of the `MCU` section to confirm the partition name.

        **The following is only an example and is not tied to actual code; please refer to the source code for the actual partition table.**
        ```json

            "MCU_a_S600_V1.0": {
                "base_name": "MCU",
                "out": "/home/zxs/s600/source/bootloader/out/target/product/img_packages/MCU_S600_V1.0.img",
                "medium": "nor",
                "nose_support": null,
                "secure": true,
                "part_type": "AB",
                "multi_img": true,
                "life_img": false,
                "multi_key": false,
                "have_anti_ver": null,
                "size": 6291456,
                "ota_update_mode": "image"
            }

        ```

    - Create the following scripts in the hooks directory:

        ```text
        hooks/
        ├── preinst_MCU.sh     # Executes before partition flashing
        ├── postinst_MCU.sh    # Executes after partition flashing
        ```

    If the partition does not require any pre- or post-processing logic, no script files need to be created.

- Precautions

    - Hook scripts are optional; if they do not exist, execution is skipped automatically.

    - Only script files located in the hooks directory and named according to the conventions will be recognized and processed.

    - Ensure that the script content has correct execution logic and necessary error handling.

    - Depending on the system configuration, script execution failure may interrupt the OTA upgrade process; please write script logic carefully.

#### OTA Packaging Tool Usage

Generally, use the `ota_pack_tool.sh` script under the `ota_tools/` path to create the required OTA upgrade package. It supports unpacking OTA upgrade packages, repackaging after unpacking, creating upgrade packages, and creating differential packages.

Usage is as follows:
```bash
Usage: ./ota_pack_tool.sh [OPTIONS]...
Options:
  -x, -unpack <ota_package>        Unpack the given OTA package file. (compress inferred from suffix)
  -r, -repack [-t <tar|zip>]       Repack the files into a new OTA package. (default: tar)
  -c, -create <pack_type> -d <source_dir> [-t <tar|zip>]
       Generate OTA package by source dir or img_packages. (default: tar)
       <pack_type>: sys, sys_signed, miniboot_signed ... etc.
       <source_dir>: sys or sys_signed require img dir.
       (e.g.)run "./ota_pack_tool.sh -c sys -d ../out/product/img_packages/ -t tar"
  -i, -inc <pack_type> -old <old_pkg> -new <new_pkg>
       Create an incremental OTA package. (compress inferred from suffix of -old)
       <pack_type>: sys, sys_signed.
       <old_pkg>, <new_pkg>: ota pack, xxx.zip or xxx.zst.tar.
       (e.g.)run "./ota_pack_tool.sh -i sys -old all_in_one_old.zip -new all_in_one_new.zip".
  -h, -help                                 Display this help message.
```

#### Creating a Standard OTA Upgrade Package

A system upgrade package can be created with the following command:

```bash
# tar format upgrade package (-t parameter omitted), sys_signed means packaging a secure version upgrade package
 ./ota_pack_tool.sh -c sys_signed -d ~/s600/out/product/img_packages/

# zip format upgrade package
./ota_pack_tool.sh -c sys_signed -d ~/s600/out/product/img_packages -t zip
```
The generated OTA upgrade package will be output to the `out/product/ota_packages` directory. In this directory, you will see upgrade packages ending with `zip` or `.zst.tar` and signature files for upgrade packages ending with `signature`:
```bash
all_in_one_signed.signature     #secure upgrade package signature file
all_in_one_signed.zst.tar       #secure upgrade package file
```

#### Creating a Differential OTA Upgrade Package

:::warning
Differential upgrade depends on the old image package already flashed to the device. When planning to use differential upgrade, **be sure to keep the corresponding old image package for a long time** to avoid loss or damage.
:::

The ota_pack_tool can be used to create an all_in_one_signed_inc.zip system differential package. The OTA configuration file and `ota_process` used during creation are both obtained by unpacking the new package.

1. Purpose of Differential Upgrade

    Saves data traffic, but does not save upgrade time.

2. Principle of Differential Upgrade

    A differential algorithm is used to obtain a differential image between the old and new images; during upgrade, the differential is restored to the opposite partition. (Images on flash media are not differentiated; their size is only a few MB, and flash reads are slow.) Differential library: `hpatchz`. Supported images: all images in the OTA image package that are not on flash media.

3. Limitations of Differential Upgrade
   - Partitions on flash do not support differential upgrade;
   - The boot partition has write behavior and does not support differential upgrade;
   - Differential upgrade is only supported when the image package size is greater than 10M;
   - If a partition requiring differential upgrade needs to be mounted, it must be mounted read-only, and the noload option must be added when mounting; otherwise, md5 verification will fail;
4. Creating a Differential Upgrade Package

    - Differential image upgrade depends on the old image package already flashed. Therefore, when planning to use differential upgrade, **be sure to properly save the old image package to avoid loss or damage**.
   ```bash
    # Create differential package all_in_one_signed_inc.zip based on all_in_one_signed_old.zip and all_in_one_signed_new.zip
    ./ota_pack_tool.sh -i sys_signed -old all_in_one_signed_old.zip -new all_in_one_signed_new.zip
   ```

#### Unpacking and Repackaging OTA Upgrade Packages

The command to unpack an upgrade package is:
```bash
./ota_pack_tool.sh -x all_in_one_signed.zip
```
- After the upgrade package is unpacked, you can update the images under `out/deploy/ota_deploy/unpack` and recreate the OTA package. The OTA configuration file and `ota_process` used are located in the `out/deploy/ota_deploy/unpack` directory. This method cannot modify the OTA configuration file `gpt.conf`.

The command to repackage an upgrade package is:
```bash
./ota_pack_tool.sh -r -t zip
```
- Source folder path for packaging: out/deploy/ota_deploy/unpack
- Target file path after packaging: out/product/ota_packages

### Signature Keys

The private key `private_key.pem` used for signing is placed in the project's `ota_tools` directory. The public key `public_key.pem` used for signing is placed in the project's `source/bootloader/miniboot/ota_flash_tools/` directory. On the device side, the path of this public key is /usr/hobot/share/ota/public_key.pem.

If you need to replace them with your own keys, follow these steps:

- Generate private key:

  ```bash
  openssl genrsa -out private_key.pem 4096
  ```

- Generate public key:

  ```bash
  openssl rsa -RSAPublicKey_out -in private_key.pem  -out public_key.pem
  ```

- Replace `public_key.pem` in the `source/bootloader/miniboot/ota_flash_tools/` path and replace `private_key.pem` in the `ota_tools/` path.
- Execute the following commands to recompile

    ```bash
    # Return to the top-level directory of the project and create the miniboot deb package
    ./mk_debs.sh hobot-miniboot

    # Compile the local project
    sudo ./pack_image.sh -l
    ```

**Note**:
- The generated OTA package is named all_in_one_xxx by default. The upgrade program validates the package name; the package name must contain the "all_in_one" keyword. In addition, the package name must not contain the following keywords: "app", "APP", "middleware", "param".

### Introduction to OTA Upgrade Package

#### Upgrade Package Structure

<DocScope products="RDK S100">
```bash
Archive:  all_in_one_signed.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
     1047  2025-05-14 12:11   gpt.conf
     5326  2025-05-14 12:11   data.json
   526336  2025-05-13 20:37   HSM_FW_signed.img
   264192  2025-05-13 20:37   HSM_RCA_signed.img
   264192  2025-05-13 20:37   keyimage_signed.img
   264192  2025-05-13 20:37   keyimage_ohp_signed.img
   526336  2025-05-13 20:37   scp_signed.img
   526336  2025-05-13 20:37   spl_signed.img
  1312768  2025-05-13 20:37   MCU_S100_V1.0_signed.img
   256288  2025-05-13 20:37   acore_cfg.img
   348928  2025-05-13 20:37   bl31.img
   986080  2025-05-13 20:37   optee.img
  1076928  2025-05-13 20:37   uboot.img
 36388864  2025-05-13 20:37   boot.img
8589934592  2025-05-13 20:37   system.img
   310144  2025-05-13 19:47   ota_process
---------                     -------
8632992549                     16 files
```

</DocScope>
<DocScope products="RDK S600">
```bash
Archive:  all_in_one_signed.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
     1069  2025-12-01 18:15   gpt.conf
     5619  2025-12-01 18:15   data.json
   526336  2025-12-01 18:03   HSM_FW_L0_signed.img
   264192  2025-12-01 18:03   HSM_RCA_L0_signed.img
   264192  2025-12-01 18:03   keyimage_signed.img
   264192  2025-12-01 18:03   SBL_signed.img
   788480  2025-12-01 18:03   spl_signed.img
  1312768  2025-12-01 18:03   MCU_S600_V1.0_signed.img
   342592  2025-12-01 18:03   acore_cfg.img
   601088  2025-12-01 18:03   bl31.img
   891840  2025-12-01 18:03   optee.img
  1080064  2025-12-01 18:03   uboot.img
     2752  2025-12-01 18:06   vbmeta.img
125829120  2025-12-01 18:05   boot.img
9828880384  2025-12-01 18:05   system.img
   337560  2025-11-27 20:23   ota_process
---------                     -------
9961392248                     16 files
```

</DocScope>

The above shows the file structure in the current OTA upgrade package, mainly including the following four types of files. The number of image files may vary according to the actual configuration.

| File         | Description          |
|--------------|----------------------|
| `gpt.conf`   | Partition table file |
| `data.json`  | OTA configuration file |
| *.img        | Images for each partition |
| `ota_process` | OTA flashing program |

#### OTA Configuration File

The OTA upgrade package contains a configuration file named `data.json`. This file is generated during compilation and contains partition information and image information of the upgrade package.

General configuration

| Configuration           | Type     | Function                     |
|-------------------------|----------|--------------------------|
| backup_dir              | arr[obj] | HSM backup directory      |
| ab_sync                 | str      | reserved field, default fixed false |
| nor_sign                | bool     | NOR Flash image signature verification switch |
| update_partition        | arr[str] | Upgrade partitions        |
| partition_info          | arr[str] | Configuration for each partition |

Per-partition configuration (partition_info)

| Configuration           | Type     | Function                                          |
|----------------|----------|--------------------------------------------------|
| md5sum         | arr[obj] | MD5 value of each image                           |
| md5_scope      | arr[obj] | MD5 verification length of each image             |
| medium         | str      | External storage medium (NOR/eMMC/NAND)           |
| part_type      | str      | Partition type (AB/BAK/GOLDEN)                    |
| upgrade_method | str      | Upgrade method (image)                            |
| imgname        | str      | Image name; only files suffixed with `.img/.bin/.ubifs` are supported |

Below is an example of a `data.json` file:

<DocScope products="RDK S100">

```json
{
    "antirollbackUpdate_host": false,
    "antirollbackUpdate_hsm": false,
    "backup_dir": "/tmp/ota/backup",
    "ab_sync": false,
    "update_partition": [
        "HSM_FW",
        "HSM_RCA",
        "keyimage",
        "scp",
        "spl",
        "MCU",
        "acore_cfg",
        "bl31",
        "optee",
        "uboot",
        "boot",
        "system"
    ],
    "nor_sign": true,
    "partition_info": {
        "HSM_FW": {
            "md5sum": {
                "HSM_FW_signed.img": "3e19e04f97e0cb4e37899958e3aec34f"
            },
            "md5_scope": {
                "HSM_FW_signed.img": 524288
            },
            "medium": "nor",
            "part_type": "BAK",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "HSM_FW_signed.img"
        },
        "HSM_RCA": {
            "md5sum": {
                "HSM_RCA_signed.img": "9b2f9cb4d00586dd49112f50fdb90952"
            },
            "md5_scope": {
                "HSM_RCA_signed.img": 262144
            },
            "medium": "nor",
            "part_type": "BAK",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "HSM_RCA_signed.img"
        },
        "keyimage": {
            "md5sum": {
                "keyimage_signed.img": "df28a9900fa504a90a4c85368cb7879d",
                "keyimage_ohp_signed.img": "af81665e36a9a274084e2dc02b7a3830"
            },
            "md5_scope": {
                "keyimage_signed.img": 262144,
                "keyimage_ohp_signed.img": 262144
            },
            "medium": "nor",
            "part_type": "BAK",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "keyimage%s_signed.img"
        },
        "scp": {
            "md5sum": {
                "scp_signed.img": "6ea63e573ae3bb50dc8cb0052c29fddb"
            },
            "md5_scope": {
                "scp_signed.img": 524288
            },
            "medium": "nor",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "scp_signed.img"
        },
        "spl": {
            "md5sum": {
                "spl_signed.img": "ba48f24f989de1ddbc6eb3aedd139b4f"
            },
            "md5_scope": {
                "spl_signed.img": 524288
            },
            "medium": "nor",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "spl_signed.img"
        },
        "MCU": {
            "md5sum": {
                "MCU_S100_V1.0_signed.img": "d44784323de5f5d57fa606ea178fd854"
            },
            "md5_scope": {
                "MCU_S100_V1.0_signed.img": 1310720
            },
            "medium": "nor",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "MCU_S100_V1.0_signed.img"
        },
        "acore_cfg": {
            "md5sum": {
                "acore_cfg.img": "fe36a8ad522a2ca5ee811da8208828ef"
            },
            "md5_scope": {
                "acore_cfg.img": 256288
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "acore_cfg.img"
        },
        "bl31": {
            "md5sum": {
                "bl31.img": "5be617cd08128e89318f61964696509a"
            },
            "md5_scope": {
                "bl31.img": 348928
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "bl31.img"
        },
        "optee": {
            "md5sum": {
                "optee.img": "f0f663462f523f9e8722e0c26d29209e"
            },
            "md5_scope": {
                "optee.img": 986080
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "optee.img"
        },
        "uboot": {
            "md5sum": {
                "uboot.img": "78b07c6a4264bd757c4d992e2dc0ee0b"
            },
            "md5_scope": {
                "uboot.img": 1076928
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "uboot.img"
        },
        "boot": {
            "md5sum": {
                "boot.img": "aca98db8136ad4f1d55cd3e7bdb4c856"
            },
            "md5_scope": {
                "boot.img": 36388864
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "boot.img"
        },
        "system": {
            "md5sum": {
                "system.img": "a6f61c86ae0045ad3167b3daf7c33b3a"
            },
            "md5_scope": {
                "system.img": 8589934592
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "system.img"
        }
    }
}
```

</DocScope>
<DocScope products="RDK S600">
```json
{
    "antirollbackUpdate_host": true,
    "antirollbackUpdate_hsm": false,
    "backup_dir": "/tmp/ota/backup",
    "sys_version": "None",
    "ab_sync": false,
    "update_partition": [
        "HSM_FW",
        "HSM_RCA",
        "keyimage",
        "SBL",
        "spl",
        "MCU",
        "acore_cfg",
        "bl31",
        "optee",
        "uboot",
        "vbmeta",
        "boot",
        "system"
    ],
    "nor_sign": true,
    "partition_info": {
        "HSM_FW": {
            "md5sum": {
                "HSM_FW_L0_signed.img": "a3f9c37c0d7e52cb083952442bdf7d6a"
            },
            "md5_scope": {
                "HSM_FW_L0_signed.img": 524288
            },
            "medium": "nor",
            "part_type": "BAK",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "HSM_FW_L0_signed.img"
        },
        "HSM_RCA": {
            "md5sum": {
                "HSM_RCA_L0_signed.img": "1dd1d254fd5e0e20c2713fdcc843682a"
            },
            "md5_scope": {
                "HSM_RCA_L0_signed.img": 262144
            },
            "medium": "nor",
            "part_type": "BAK",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "HSM_RCA_L0_signed.img"
        },
        "keyimage": {
            "md5sum": {
                "keyimage_signed.img": "4e2c05cee532d05eb4c9cff0d142d0b2"
            },
            "md5_scope": {
                "keyimage_signed.img": 262144
            },
            "medium": "nor",
            "part_type": "BAK",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "keyimage_signed.img"
        },
        "SBL": {
            "md5sum": {
                "SBL_signed.img": "850841d2aa725381dc775c17e1deece5"
            },
            "md5_scope": {
                "SBL_signed.img": 262144
            },
            "medium": "nor",
            "part_type": "BAK",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "SBL_signed.img"
        },
        "spl": {
            "md5sum": {
                "spl_signed.img": "f53f121bb10c4e506ec8225728e26623"
            },
            "md5_scope": {
                "spl_signed.img": 786432
            },
            "medium": "nor",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "spl_signed.img"
        },
        "MCU": {
            "md5sum": {
                "MCU_S600_V1.0_signed.img": "43543ddbda842e44684eb14134d29571"
            },
            "md5_scope": {
                "MCU_S600_V1.0_signed.img": 1310720
            },
            "medium": "nor",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "MCU_S600_V1.0_signed.img"
        },
        "acore_cfg": {
            "md5sum": {
                "acore_cfg.img": "2eeecd965de917d734d4f947de5c4388"
            },
            "md5_scope": {
                "acore_cfg.img": 342592
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "acore_cfg.img"
        },
        "bl31": {
            "md5sum": {
                "bl31.img": "26f405587f38c0cf90c89f89f498079e"
            },
            "md5_scope": {
                "bl31.img": 601088
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "bl31.img"
        },
        "optee": {
            "md5sum": {
                "optee.img": "50a1d2c6bd4e90028a100094ff6151bd"
            },
            "md5_scope": {
                "optee.img": 891840
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "optee.img"
        },
        "uboot": {
            "md5sum": {
                "uboot.img": "11a04d4a5e7cbef696c5ed1f245232f7"
            },
            "md5_scope": {
                "uboot.img": 1080064
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "uboot.img"
        },
        "vbmeta": {
            "md5sum": {
                "vbmeta.img": "2651efe9e881f540b19957ad8fdb7413"
            },
            "md5_scope": {
                "vbmeta.img": 2752
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": true,
            "upgrade_method": "image",
            "imgname": "vbmeta.img"
        },
        "boot": {
            "md5sum": {
                "boot.img": "b0f94362d2e0a29cd15b3d226395b27b"
            },
            "md5_scope": {
                "boot.img": 125829120
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "boot.img"
        },
        "system": {
            "md5sum": {
                "system.img": "bd4f5a4210d6ea641a00f9fa0abc69ac"
            },
            "md5_scope": {
                "system.img": 9828880384
            },
            "medium": "emmc",
            "part_type": "AB",
            "have_anti_ver": null,
            "upgrade_method": "image",
            "imgname": "system.img"
        }
    }
}
```

</DocScope>

With the above configuration, the OTA upgrade package can ensure that the image of each partition is correctly verified and updated during the upgrade process.

## Detailed OTA Implementation

### OTA Process

The following process takes the implementation in `ota_tool` as an example (developers can refer to this tool for their own implementation).

- Preparation phase:

    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/ota_tool_sequence_step1-en.jpg" alt="OTA process diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- Upgrade phase:

    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/ota_tool_sequence_step2-en.jpg" alt="OTA process diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- Verification phase:

    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/ota_tool_sequence_step3-en.jpg" alt="OTA process diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### OTA State Machine

#### Upgrade Package State

The state is stored in the OTA process space. The flow is described below:
```c
/**
 * @enum otahl_update_result
 * @brief ota upgrade result
 * @NO{S21E03C02}
 */
typedef enum otahl_update_result {
    OTA_UPGRADE_NOT_START = 0, /**< OTA upgrade not start */
    OTA_UPGRADE_IN_PROGRESS, /**< OTA upgrading */
    OTA_UPGRADE_SUCCESS, /**< OTA upgrade success*/
    OTA_UPGRADE_FAILED, /**< OTA upgrade failed*/
} otahl_update_result_e;
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/ota_package_state-en.jpg" alt="Upgrade package state diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

#### OTA Upgrade Process State

The state is stored in veeprom. The flow is described below:
```c
typedef enum ota_update_flag {
    OTA_FLAG_NORMAL = 0,     // normal state
    OTA_FLAG_BURN,           // burning state
    OTA_FLAG_VERIFY,         // pending verification state
    OTA_FLAG_VERIFIED,       // verified state
} ota_update_flag_e;
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/ota_upgrade_state-en.jpg" alt="OTA upgrade process state diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

#### misc (AB State Machine)

1. Area Allocation

    This platform uses the Android AB mechanism to implement the AB system. The following information is a partial introduction to the principles of this mechanism; for detailed principles, please refer to: https://source.android.google.cn/docs/core/ota?hl=en

    bootloader_message_ab occupies 4K in total: the bootloader_control used by AB is located at struct bootloader_message_ab->slot_suffix and occupies 32 bytes.
    ```c
    struct bootloader_message_ab {
        struct bootloader_message message;
        char              slot_suffix[32];
        char              update_channel[128];

        // Round up the entire struct to 4096-byte.
        char reserved[1888];
    };

    /**
    * Be cautious about the struct size change, in case we put anything post
    * bootloader_message_ab struct (b/29159185).
    */
    #if (__STDC_VERSION__ >= 201112L) || defined(__cplusplus)
    static_assert(sizeof(struct bootloader_message_ab) == 4096,
            "struct bootloader_message_ab size changes");
    #endif
    ```

2. AB Structure Data
    ```c
    #define ARRAY_32    (32U)

    struct slot_metadata {
        // Slot priority with 15 meaning highest priority, 1 lowest
        // priority and 0 the slot is unbootable.
        uint8_t priority : 4;
        // Number of times left attempting to boot this slot.
        uint8_t tries_remaining : 3;
        // 1 if this slot has booted successfully, 0 otherwise.
        uint8_t successful_boot : 1;
        // 1 if this slot is corrupted from a dm-verity corruption, 0 otherwise.
        uint8_t verity_corrupted : 1;
        // Reserved for further use.
        uint8_t reserved : 7;
    } __attribute__((packed));

    struct bootloader_control {
        // NUL terminated active slot suffix.
        char slot_suffix[4];
        // Bootloader Control AB magic number (see BOOT_CTRL_MAGIC).
        uint32_t magic;
        // Version of struct being used (see BOOT_CTRL_VERSION).
        uint8_t version;
        // Number of slots being managed.
        uint8_t nb_slot : 3;
        // Number of times left attempting to boot recovery.
        uint8_t recovery_tries_remaining : 3;
        // Ensure 4-bytes alignment for slot_info field.
        uint8_t reserved0[2];
        // Per-slot information.  Up to 4 slots.
        struct slot_metadata slot_info[4];
        // Reserved for further use.
        uint8_t reserved1[8];
        // CRC32 of all 28 bytes preceding this field (little endian
        // format).
        uint32_t crc32_le;
    } __attribute__((packed));
    ```

3. State Machine Description

    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/ab_state.png" alt="misc (AB state machine) diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
- State 1: Default state. Both AB slots are bootable and have the same priority (both 15, tries_remaining 7); when priorities are equal, boot from slot a.

- State 2: Upgrade state (burning state); slot a is not bootable and boot success is 0.

- State 3: Burning succeeded, not yet rebooted. At this point, set the slot to be upgraded to the active state and the current slot to the non-active state (priority adjustment).

- State 4: Reboot verification succeeded; set a to the success boot state.

#### veeprom Area

The OTA upgrade state machine is stored in this area. The following describes the use of this area in OTA:

```c
#define VEEPROM_OTA_STAT_OFFSET \
    (1024) /**< offset 0f OTA status in the veeprom partition */
#define VEEPROM_OTA_STAT_SIZE \
    (2048) /**< size of OTA status in the veeprom partition */

#define VEEPROM_RECOVERY_STAT_OFFSET \
    (VEEPROM_OTA_STAT_OFFSET +   \
     VEEPROM_OTA_STAT_SIZE) /**< offset 0f recovery information in the veeprom partition */
#define VEEPROM_RECOVERY_STAT_SIZE \
    (128) /**< size 0f recovery information in the veeprom partition */
```

1.  OTA Area

    Start offset: 1024

    Size: 2048

    Purpose: OTA status storage

    The stored data is as follows:

    ```c
    /**
    * @ota_status_t
    * @brief ota status
    * @NO{S21E03C04U}
    */
    typedef struct ota_status_s {
        uint32_t           magic;               /**< magic number */
        ota_update_flag_e  up;
        ota_update_flag_e  up_system;           /**< system partition update flag */
        ota_update_flag_e  up_backup;           /**< backup partition update flag */
        ota_update_flag_e  up_app;              /**< app partition update flag */
        ota_update_flag_e  up_middleware;       /**< middleware partition update flag */
        ota_update_flag_e  up_param;            /**< param partition update flag */
        ota_update_owner_e owner;
        uint32_t           next_slot;           /**< expect slot for next boot */
        update_part_t      update_part;
        uint8_t            reserved[ARRAY_32];
        uint32_t           crc32_le;            /**< crc verify value */
    } ota_status_t;
    ```

### Boot State Switching

The following figure illustrates how A/B slots switch during normal boot (this process is the same with or without OTA)
    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/boot_slot_select-en.jpg" alt="Boot state switching diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- At boot, the ROM boot count automatically increments (this flag is in the aon domain and resets on power-off)

- During an OTA upgrade, the priority of the slot to be updated is set to 15, and the other slot is set to 14. Set the retry count of the slot to be upgraded to 1, and set the corrupted slot to 0

- When OTA boot verification succeeds, the slot is marked as successboot; when boot fails, the slot is marked as corrupted

- Booting from a slot that has never been marked successboot consumes one retry; if the retry count is 0 or the slot is marked corrupted, this slot is skipped

### Reboot Verification and Rollback

<DocScope products="RDK S100">
In the S100 reference implementation, after the OTA upgrade completes and the device reboots, booting into the kernel triggers the systemd OTA service to perform the reboot check, thereby completing the full OTA process (essentially executing `ota_tool -b`).
</DocScope>
<DocScope products="RDK S600">
In the S600 reference implementation, after the OTA upgrade completes and the device reboots, booting into the kernel triggers the systemd OTA service to perform the reboot check, thereby completing the full OTA process (essentially executing `ota_tool -b`).
</DocScope>
    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/ota_boot_check_state-en.jpg" alt="Reboot verification and rollback diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::warning
After image flashing completes but before `otaMarkOTASuccessful` is called to mark success, if any reboot occurs, the AB state machine will not mark the new slot as boot_successful, and the next boot will still start from the old-version slot; this upgrade is judged as failed. Avoid rebooting midway through the verification phase.
:::

### Partition Flashing Method

:::warning
During the upgrade process, powering off, rebooting, or performing other write operations on the target partition is prohibited; otherwise, partitions may be damaged or the device may fail to boot.
:::

    OTA upgrades on a per-partition basis. Each partition to be upgraded has its own image; during the upgrade, this image is mainly written to the corresponding partition in the external storage. Image types are further divided into full images and differential images.

#### Full Image Upgrade

  - A full image refers to the complete image of the target partition provided; during upgrade, the image is written directly to the corresponding partition in the external storage.

#### Differential Image Upgrade

  - A differential image is obtained by applying a differential algorithm to the original image and the target image. Differential analysis generally extracts the difference information between the target image and the original image and streamlines redundant information. The size of the differential image is generally much smaller than the target image (the specific size depends on the degree of difference between the original and the target; the smaller the difference, the smaller the image), and it can be used to save data traffic.
<DocScope products="RDK S100">
  - During a differential upgrade, S100 OTA reconstructs the target image from the differential image and the original partition data on the board through reverse differential processing, and writes it to the corresponding external storage partition to complete the final upgrade.
  - S100 uses the open-source differential algorithm tool `hdiffz/hpatchz`. For details, please refer to: [github | HDiffPatch](https://github.com/sisong/HDiffPatch).
</DocScope>
<DocScope products="RDK S600">
  - During a differential upgrade, S600 OTA reconstructs the target image from the differential image and the original partition data on the board through reverse differential processing, and writes it to the corresponding external storage partition to complete the final upgrade.
  - S600 uses the open-source differential algorithm tool `hdiffz/hpatchz`. For details, please refer to: [github | HDiffPatch](https://github.com/sisong/HDiffPatch).
</DocScope>

### OTA Security Protection Measures

#### Partition Verification

    OTA supports verification of the fpt/GPT partition files in the image. By comparing them with the fpt/GPT partitions of the current system, it verifies whether the fpt/GPT partition table has been adjusted; if the fpt/GPT partitions have been adjusted, the upgrade is stopped.
    - The OTA upgrade package contains the partition file `gpt.conf` generated by the build system. The specific content format is as follows:
        ```bash
        fpt:0:262143:0
        recovery:262144:6291455:0
        misc:6291456:6553599:0
        HB_APDP:6553600:6815743:0
        keystorage:6815744:7340031:0
        HSM_FW:7340032:7864319:0
        HSM_FW_bak:7864320:8388607:0
        HSM_RCA:8388608:8650751:0
        ···
        ```
    <DocScope products="RDK S100">
    - Because the S100 partition layout supports automatic expansion of the last partition and its end address changes dynamically, GPT verification only checks up to the userdata partition, and the last partition generally contains no image, so normal use is not affected.
    </DocScope>
    <DocScope products="RDK S600">
    - Because the S600 partition layout supports automatic expansion of the last partition and its end address changes dynamically, GPT verification only checks up to the userdata partition, and the last partition generally contains no image, so normal use is not affected.
    </DocScope>

#### dm-verity and AVB

When OTA is enabled, `RDK_DM_VERIFY_ENABLE` must be configured as `yes`. It has a **binding relationship** with the OTA partition table: only the OTA partition table contains the `vbmeta` partition, and non-OTA partition tables do not have this partition. If only the switch is set to `yes` while the partition table is not the OTA version, the compilation phase will fail because the `vbmeta` partition cannot be found.

This switch brings the following changes:

- `boot` partition: append an AVB hash footer and add `bootverify` to the kernel cmdline;

- `system` partition: generate a dm-verity hash tree and append a hashtree footer;

- Generate a `vbmeta` partition that aggregates the verification descriptors of `boot` / `system`;

- U-Boot verifies `boot` / `vbmeta` at boot, and the root file system is mounted in read-only mode as `system_<slot>` + `overlay`.

Related build artifacts:

| Artifact | Description |
|------|------|
| `vbmeta.img` | vbmeta partition image |
| `out/deploy/vbmeta/vbmeta_boot.img` | AVB descriptor of the boot partition |
| `out/deploy/vbmeta/vbmeta_system.img` | AVB descriptor of the system partition |
| `out/deploy/vbmeta/hash_system.txt` | dm-verity hash table information of the system partition |
| `out/deploy/vbmeta/dm_verity.conf` | dm-verity mapping configuration |

### Typical Upgrade Process

1. The OTA Service downloads and verifies the upgrade package from the cloud, and calls `otaInitLib` to initialize the dynamic library.

2. Calls `otaRequestStart` to initiate the upgrade. This API extracts the `ota_process` program from the upgrade package, forks a process, and executes the `ota_process` program for actual flashing. At the same time, this API creates a file lock (to prevent multiple upgrades from occurring simultaneously) and a pipe file (for communication with `ota_process`). In addition, this API creates a thread to periodically read the pipe and obtain real-time upgrade progress, upgrade results, upgrade partitions, and other information.

3. During the child process upgrade phase, the OTA Service can call `otaGetResult` to obtain the upgrade result, `otaGetProgress` to obtain the upgrade progress, and `otaGetUpdatingImageName` to obtain the image being upgraded.

4. When `otaGetResult` returns `OTA_UPGRADE_SUCCESS`, it indicates successful image flashing, and the verification phase must begin.

5. Calls `otaSetPartition` to set the next boot partition to the opposite partition, and executes the reboot process.

6. After reboot, the OTA Service calls `otaGetOwnerFlag` to obtain the upgrade owner. If the owner is the OTA Service, the OTA Service is responsible for verifying this upgrade and enters the verification process.

7. Calls `otaCheckUpdate` to obtain the upgrade result. This API mainly checks whether the image was written completely and whether the system booted from the expected AB slot or Backup slot.

8. Calls `otaMarkOTASuccessful` to mark the current partition as successfully booted. This API operates the AB state machine, marks this slot as boot_successful, and ensures subsequent boots from this slot. If any reboot occurs before this step, the next boot will start from the slot containing the old-version image, and the upgrade fails.

9. Calls `otaPartitionSync` to synchronize the primary and backup of BAK partitions.

10. Calls `otaClearFlags` to clear the upgrade flags and end the upgrade.

    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/otaservice-en.jpg" alt="Typical upgrade process diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## OTA Client-Side Tool Introduction

### `ota_tool` Usage

**This section uses OTA packages in ZIP format as examples for explanation. Unless otherwise specified, the TAR (img compressed with Zstandard) format is used in exactly the same way as the ZIP format; simply replace the .zip suffix in the document with .zst.tar.**

On the device side, OTA upgrades can be initiated manually via `ota_tool`; enter the `ota_tool -h` command to query detailed parameter descriptions.

```bash
ota_tool Usage:
   -v, --version                      get this library's version.
   -b, --boot                         check ota update status when boot.
   -s, --setpartition [partition]     set A/B slot partition, 0--A; 1--B.
   -g, --getpartition                 get A/B slot partition, 0--A; 1--B.
   -p, --package [package_path]       specify the path of package, the package paths can be relative or absolute, it's length must be smaller than 64 bytes.
   -n, --noreboot                     request ota without reboot.
   -c, --checksign                    signature check.
   -i, --signature                    signature information file.
   -k, --skip_set_partition           skipping setting partition to the opposite.
   -h, --help                         Display this help screen.
```

Before upgrading with `ota_tool`, you need to upload the OTA upgrade package to the device.

Parameter description:

- `-h` Used to obtain help information.
- `-v` Used to obtain the version number of `libupdate.so`.
- `-b` Checks the upgrade result after boot (the system performs this check automatically at boot; no user intervention is required).
- `-s` Sets the A/B slot for the next boot; 0 indicates A, 1 indicates B.
- `-g` Gets the current A/B slot.
- `-p` Specifies the upgrade package; a relative or absolute path can be passed; **the path length must be less than 64 bytes**.
- `-n` Does not automatically reboot after a successful upgrade.
- `-c` Enables package integrity verification.
- `-i` Specifies the signature file (must follow the `-p` parameter).
- `-k` Skips the action of "switching the next boot partition to the opposite partition", which is convenient for debugging or for external processes to take over partition switching.

Example:

```bash
# Full upgrade, without package integrity verification
ota_tool -p all_in_one_signed.zip

# Full upgrade, with package integrity verification
ota_tool -c -p all_in_one_signed.zip -i all_in_one_signed.signature

# Delta upgrade, without package integrity verification
ota_tool -p all_in_one_signed_inc.zip

# Delta upgrade, with package integrity verification
ota_tool -c -p all_in_one_signed_inc.zip -i all_in_one_signed_inc.signature
```

### `ota_tool` Implementation

`ota_tool` is implemented in C language, and the source code is only one file, otainterface.c. It implements functions such as obtaining the system software version, checking the upgrade result, setting/getting the AB slot, performing OTA upgrades, forced upgrades, and verifying OTA package signatures.

If the -c parameter is passed, the passed signature file is used to verify the signature of the upgrade package.

Finally, ota_update_all_img is called to start the upgrade.

#### ota_update_all_img

```c
static int32_t ota_update_all_img(const char *zip_path)
{
     int32_t progress = 0;

     uint8_t             slot = 0;
     uint8_t             next_slot = 0;
     int32_t             ret = 0;
     ota_update_result_e result = 0;
     char                part_name[ARRAY_32] = { 0 };

     ret = otaGetPartition(&slot);
     if (ret < 0) {
             return ret;
     }

     if (slot == 2) {
             next_slot = 0;
             printf("The slot [%d] to be burned\n", next_slot);
     } else {
             next_slot = 1 - slot;
             printf("The slot [%d] to be burned\n", next_slot);
     }

     ret = otaInitLib();
     if (ret < 0) {
             printf("error:init failed!\n");
             return ret;
     }

     ret = otaRequestStart(zip_path, OTA_TOOL);
     if (ret < 0) {
             printf("error: start ota update failed!\n");
             ret = -1;
             goto err;
     }
     while (otaGetResult() != OTA_UPGRADE_SUCCESS && otaGetResult() != OTA_UPGRADE_FAILED) {
             progress = otaGetProgress();
             result = otaGetResult();
             otaGetUpdatingImageName(part_name, sizeof(part_name));

             if (result == UPGRADE_FAILED) {
                     printf("error: ota update failed!\n");
                     ret = -1;
                     break;
             }
             OTA_show_Process_Bar(part_name, progress,
                                  "OTA is upgrading ...");
             usleep(100 * 1000);
     }

err:
     if (otaGetResult() == OTA_UPGRADE_SUCCESS) {
             ret = otaSetPartition(next_slot);
             if (ret < 0) {
                     printf("error: set partition failed!\n");
                     return ret;
             }
             if (g_is_reboot == true) {
                     printf("reboot system!\n");
                     ota_system_exe("reboot");
             } else {
                     printf("ota update success and waiting for reboot!\n");
             }
     }
     otaDeinitLib();

     return ret;
}
```

1. Calls `otaGetPartition` to obtain the current AB slot

2. Calls `otaInitLib` to initialize `libupdate.so`

3. Calls `otaRequestStart` and passes the upgrade package and owner (OTA_TOOL) to start the upgrade

4. Waits for the result of `otaGetResult` to be `OTA_UPGRADE_SUCCESS` or `OTA_UPGRADE_FAILED`. During the wait, calls `otaGetProgress`, `otaGetResult`, and `otaGetUpdatingImageName` to obtain the upgrade progress, upgrade result, and image being upgraded, and calls OTA_show_Process_Bar to print to the console

5. If the upgrade result `otaGetResult` is `OTA_UPGRADE_SUCCESS`, the upgrade is considered successful; calls `otaSetPartition` to set the AB slot to the opposite slot, and then reboots the SoC

    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/otatool-ota_update_all_img-en.jpg" alt="ota_update_all_img diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

After the upgrade process ends and the system reboots, `ota_tool` -b should be started to check and verify the upgrade result and perform subsequent operations.

#### ota_boot_check

<DocScope products="RDK S100">
After S100 boots, it starts a `hobot-otatool.service` service. This service calls `ota_tool -b`. This option checks whether the `/ota/ota_tool_force_upgrade` file exists. If it exists, it enters the upgrade process (the process re-invokes the upgrade command). If the file does not exist, it enters the upgrade verification process `ota_boot_check`.
</DocScope>
<DocScope products="RDK S600">
After S600 boots, it starts a `hobot-otatool.service` service. This service calls `ota_tool -b`. This option checks whether the `/ota/ota_tool_force_upgrade` file exists. If it exists, it enters the upgrade process (the process re-invokes the upgrade command). If the file does not exist, it enters the upgrade verification process `ota_boot_check`.
</DocScope>
```c
int32_t ota_boot_check(void)
{
     int32_t               ret = 0;
     enum ota_update_owner owner = 0;

     if ((ret = otaInitLib()) != 0) {
             printf("error: init failed!\n");
             goto exit;
     }

     if ((ret = otaGetOwnerFlag(&owner)) != 0) {
             printf("error: Get owner flag failed!\n");
             goto exit;
     }

     if (owner == NORMAL_BOOT) {
             printf("Normal boot\n");
             if ((ret = otaMarkOTASuccessful()) != 0) {
                     printf("error: mark boot success failed\n");
             }
             return ret;
     }

     if (owner != OTA_TOOL) {
             printf("ota_tool is not owner, owner is [%d]\n", owner);
             return 0;
     }

     if ((ret = otaCheckUpdate()) != 0) {
             printf("error: boot check failed\n");
             goto exit;
     }

     if ((ret = otaMarkOTASuccessful()) != 0) {
             printf("error: mark boot success failed\n");
             goto exit;
     }

     if ((ret = otaPartitionSync()) != 0) {
             printf("error: partition sync failed\n");
             goto exit;
     }

     ret = otaDeinitLib();

exit:
     otaClearFlags();
     return ret;
}
```
1. Calls `otaInitLib`

2. Calls `otaGetOwnerFlag` to obtain the upgrade owner

3. If the owner is NORMAL_BOOT, calls `otaMarkOTASuccessful` to mark the boot as successful, and then exits

4. If the owner is not OTA_TOOL, exits normally

5. Calls `otaCheckUpdate` to obtain the upgrade result. If the upgrade result is abnormal, calls `otaClearFlags` to clear the OTA flags and terminate the OTA process

6. Calls `otaMarkOTASuccessful` to mark the boot as successful

7. Calls `otaPartitionSync` to synchronize AB partitions and BAK partitions

    <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/ota/otatool-ota_boot_check-en.jpg" alt="ota_boot_check diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Forced Upgrade

In addition to specifying the upgrade package via `-p` on the command line, `ota_tool` also supports a "forced upgrade" file:

- Default path: `/ota/ota_tool_force_upgrade`;
- File content: the path of the OTA package to be upgraded this time.

When this file exists, `ota_tool -b` (automatically executed by `hobot-otatool.service` at boot) reads its content and enters the upgrade process; when the file does not exist, it follows the normal upgrade verification process `ota_boot_check`.

Typical usage:

```bash
# 1. Upload the upgrade package to the board
# 2. Write the upgrade package path into the forced upgrade file
echo "/ota/all_in_one_signed.zip" > /ota/ota_tool_force_upgrade

# 3. Trigger the check (automatically executed by hobot-otatool.service during normal boot)
ota_tool -b
```

:::warning
After the forced upgrade completes, delete `/ota/ota_tool_force_upgrade`; otherwise, the upgrade will be triggered repeatedly on every boot.

An error is reported if the upgrade package path in the file exceeds the length limit.
:::

### AB State Troubleshooting Tool

In addition to `ota_tool`, the system also provides `hrut_boot_control`, which directly reads and writes the AB slot state in the misc partition and can be used to manually confirm or reset the state when OTA verification is abnormal:

```bash
hrut_boot_control -g          # Get the current slot
hrut_boot_control -s 0        # Set the current slot to A (1 for B)
hrut_boot_control -d          # Reset the AB slot state to the default
```

## OTA API Introduction

<DocScope products="RDK S100">
S100 provides the underlying flashing library `libupdate.so`, which implements a set of cross-platform APIs for flashing OTA packages.
</DocScope>
<DocScope products="RDK S600">
S600 provides the underlying flashing library `libupdate.so`, which implements a set of cross-platform APIs for flashing OTA packages.
</DocScope>

The underlying software team developed the `ota_tool` tool based on the OTA HighLevel API.

Header file: hobot_ota_hl.h

Link library: `libupdate.so`

### Dynamic Library Interface Error Code List

```c
enum ota_err_e {
    OTA_SUCCESS = 0,
    OTAERR_IO,
    OTAERR_PLAT_UNSUPPORT,
    OTAERR_REPEAT,
    OTAERR_MUTEX_INIT_LOCK_ERR,
    OTAERR_NOTINIT,
    OTAERR_NULLPOINTER,
    OTAERR_SHORTBUF,
    OTAERR_THREAD_CREATE,
    OTAERR_RANGE,
    OTAERR_STAGE,
    OTAERR_IMAGE_WRITE,
    OTAERR_BOOT_FAILED,
    OTAERR_VEEPROM,
    OTAERR_FILE_TYPE,
    OTAERR_UNZIP,
    OTAERR_NO_EXISTS,
    OTAERR_MALLOC,
    OTAERR_VERIFY,
    OTAERR_IMG_SIZE,
    OTAERR_UPDATE_STATUS,
};
```

### Interface List

| Interface Prototype | Description |
|----------|------|
| `int32_t otaInitLib(void);` | Dynamic library initialization |
| `int32_t otaDeinitLib(void);` | Dynamic library de-initialization |
| `int32_t otaGetLibVersion(char *version, int32_t len);` | Get dynamic library version |
| `int32_t otaRequestStart(const char *image_name, enum ota_update_owner owner);` | Start the upgrade thread |
| `int32_t otaGetResult(void);` | Get upgrade status and result |
| `int32_t otaGetProgress(void);` | Get upgrade progress |
| `int32_t otaGetUpdatingImageName(char *image_name, int32_t len);` | Get the package currently being upgraded |
| `int32_t otaGetPartition(uint8_t *partition);` | Get the currently booted AB partition |
| `int32_t otaSetPartition(uint8_t partition);` | Set the AB partition for the next boot |
| `int32_t otaGetOwnerFlag(enum ota_update_owner *owner);` | Get OTA owner (after reboot) |
| `int32_t otaMarkOTASuccessful();` | Mark OTA upgrade as successful (after reboot) |
| `int32_t otaCheckUpdate();` | Check whether the upgrade was successful (after reboot) |
| `int32_t otaPartitionSync(void);` | Synchronize AB partitions and BAK partitions |
| `int32_t otaInitSecImg(const char *zip_path, ota_sec_info_t *sec_info);` | Initialize HSM secure image information |
| `int32_t otaVerifySecImg(ota_sec_info_t *sec_info);` | Authenticate HSM secure image upgrade |
| `void otaClearFlags(void);` | End the upgrade and clear OTA flags |
| `int otaNotifyMCU(hl_ota_msg msg);` | Notify MCU to perform OTA-related actions |

### Interface: `otaInitLib`

| Interface Name     | int32_t otaInitLib(void); |
|:---------|:-------------|
| Interface Type   | C function interface |
| Input Parameters   | N/A |
| Output Parameters   | N/A |
| Return Value     | 0: Success;<br/> -OTAERR_REPEAT:Repeated initialization |
| Description   | Dynamic library initialization for device-side flashing interfaces, mainly initializing the global structure g_upgrade_info |

**Example Code**
```c
#include <stdio.h>
#include <hobot_ota_hl.h>
int main(void) {
    int32_t ret;
    ret = otaInitLib();
    if (ret != 0) {
        printf("otaInitLib return: %d\n", ret);
        return ret;
    }
    ret = otaDeinitLib();
    if (ret != 0) {
        printf("otaDeinitLib return: %d\n", ret);
        return ret;
    }
    return 0;
}
```

### Interface: `otaDeinitLib`

| Interface Name   | int32_t otaDeinitLib(void); |
|:---------|:--------------------------|
| Interface Type | C function interface |
| Input Parameters | N/A |
| Output Parameters | N/A |
| Return Value   | 0: Success;<br/>-OTAERR_NOTINIT: Currently not initialized; de-initialization cannot be called |
| Description | De-initialization |

**Example Code**

Refer to `otaInitLib`

### Interface: `otaGetLibVersion`

| Interface Name   | int32_t otaGetLibVersion(char *version, int32_t len); |
|:---------|:----------------------------------------------|
| Interface Type | C function interface |
| Input Parameters | len: Length of the passed buffer |
| Output Parameters | version: Used to store version information. version is returned as a three-part string (e.g., 1.0.0) |
| Return Value   | 0: Success;<br/> -OTAERR_NULLPOINTER: version is a null pointer;<br/> -OTAERR_SHORTBUF: The passed buffer is too small |
| Description | Get the version of this dynamic library |

**Example Code**
```c
#include <stdio.h>
#include <hobot_ota_hl.h>
int main(void) {
    int32_t ret;
    char version[128];
    ret = otaGetLibVersion(version, sizeof(version));
    if (ret != 0) {
        return ret;
    }
    printf("version: %s\n", version);
}
```

### Interface: `otaRequestStart`

| Interface Name   | int32_t otaRequestStart(const char *image_name, enum ota_update_owner owner); |
|:---------|:---------------------------------------------------------------------|
| Interface Type | C function interface |
| Input Parameters | image_name: Absolute path of the upgrade package. Supports passing multiple packages of different types at the same time, separated by semicolons.<br/>owner: The process that initiates this upgrade; owner is defined by enum ota_update_owner|
| Output Parameters | N/A |
| Return Value   | 0: Success;<br/>-OTAERR_NULLPOINTER: image_name is a null pointer;<br/>-OTAERR_RANGE: owner is set incorrectly, exceeding the currently defined range;<br/>-OTAERR_NOTINIT: This dynamic library is not initialized;<br/>-OTAERR_REPEAT: Another process is currently upgrading;<br/>-OTAERR_IO: IO failure;<br/>-OTAERR_THREAD_CREATE: Thread creation failed |
| Description | Start the upgrade process, upgrade the passed image_name, and set the current upgrade owner |

**Example Code**
```c
#include <stdio.h>
#include <hobot_ota_hl.h>
int main(void) {
    int32_t ret;
    int32_t result;
    int32_t progress;
    char imgname[256];
    uint8_t cur_part;
    ret = otaInitLib();
    if (ret != 0) {
        printf("otaInitLib return: %d\n", ret);
        return ret;
    }
    ret = otaRequestStart("/ota/all_in_one-secure_signed.zip", OTA_TOOL);
    if (ret != 0) {
        printf("otaRequestStart return: %d\n", ret);
        return ret;
    }
    do {
        result = otaGetResult();
        ret = otaGetUpdatingImageName(imgname, sizeof(imgname));
        if (ret != 0) {
            printf("otaGetUpdatingImageName return: %d\n", ret);
        }
        progress = otaGetProgress();
        printf("current image: %s, progress: %d\n", imgname, progress);
        sleep(1);
    } while(result != OTA_UPGRADE_SUCCESS && result != OTA_UPGRADE_FAILED);

    ret = otaGetPartition(&cur_part);
    if (ret != 0) {
        printf("otaGetPartition returned with %d\n", ret);
    }
    ret = otaSetPartition(1 - cur_part);
    if (ret != 0) {
        printf("otaSetPartition returned with %d\n", ret);
    }
    /* Then reboot system */
    return 0;
}
```

### Interface: `otaGetResult`

| Interface Name   | int32_t otaGetResult(void); |
|:---------|:-------------------------------------------------------------------|
| Interface Type | C function interface |
| Input Parameters | N/A |
| Output Parameters | N/A |
| Return Value   | -OTAERR_NOTINIT: This dynamic library is not initialized<br/>`OTA_UPGRADE_NOT_START`: Upgrade not started;<br/>`OTA_UPGRADE_IN_PROGRESS`: Upgrading;<br/>`OTA_UPGRADE_SUCCESS`: Upgrade finished, succeeded;<br/>`OTA_UPGRADE_FAILED`: Upgrade finished, failed |
| Description | Get the upgrade result |

**Example Code**

Refer to `otaRequestStart`

### Interface: `otaGetProgress`

| Interface Name       | int32_t otaGetProgress(void); |
|:---------|:-------------|
| Interface Type     | C function interface |
| Input Parameters     | N/A |
| Output Parameters     | N/A |
| Return Value       | 0-100: Current upgrade progress (%)<br/>-OTAERR_NOTINIT: This dynamic library is not initialized |
| Description         | Get the current upgrade progress |

**Example Code**

Refer to `otaRequestStart`

### Interface: `otaGetUpdatingImageName`

| Interface Name       | int32_t otaGetUpdatingImageName(char *image_name, int32_t len); |
|:---------|:-------------|
| Interface Type     | C function interface |
| Input Parameters     | len: buffer length |
| Output Parameters     | image_name: Buffer used to store the result.<br/>Possible contents of image_name: idle_state–upgrade not started,<br/>all_img_finish–upgrade completed, app_param–application parameters, and other package names ending with ".img". |
| Return Value       | 0: Success<br/>-OTAERR_NULLPOINTER: image_name is a null pointer<br/>-OTAERR_NOTINIT: This dynamic library is not initialized<br/>-OTAERR_SHORTBUF: buffer length is too short |
| Description         | Get the image currently being upgraded |

**Example Code**

Refer to `otaRequestStart`

### Interface: `otaGetPartition`

| Interface Name       | int32_t otaGetPartition(uint8_t *partition); |
| :------------ | :------------------------------------------- |
| Interface Type     | C function interface |
| Input Parameters     | N/A |
| Output Parameters     | partition: Address of the variable used to receive the current partition.<br/>*partition=0: Currently partition A, *partition=1: Currently partition B |
| Return Value       | 0: Success<br/>-OTAERR_NULLPOINTER: partition is a null pointer<br/>-OTAERR_IO: io error, please retry |
| Description         | Get the currently booted AB partition |

**Example Code**

Refer to `otaRequestStart`

### Interface: `otaSetPartition`

| Interface Name       | int32_t otaSetPartition(uint8_t partition); |
| :------------ | :------------------------------------------- |
| Interface Type     | C function interface |
| Input Parameters     | partition: Partition for the next boot. 0: A partition, 1: B partition |
| Output Parameters     | N/A |
| Return Value       | 0: Success<br/>-OTAERR_NOTINIT: This dynamic library is not initialized<br/>-OTAERR_RANGE: partition range error; partition range is 0 and 1<br/>-OTAERR_IO: io error, please retry<br/>-OTAERR_STAGE: Not supported in the current upgrade stage. Not supported during upgrade or after upgrade failure |
| Description         | Set the AB partition for the next boot |

**Example Code**

Refer to `otaRequestStart`

### Interface: `otaGetOwnerFlag`

| Interface Name       | int32_t otaGetOwnerFlag(enum ota_update_owner *owner); |
| :------------ | :------------------------------------------ |
| Interface Type     | C function interface |
| Input Parameters     | N/A |
| Output Parameters     | owner: Variable receiving the current upgrade owner. Refer to enum ota_update_owner |
| Return Value       | OTA_SUCCESS: Success<br/> -OTAERR_NOTINIT: Not initialized<br/> -OTAERR_NULLPOINTER: partition is a null pointer<br/> -OTAERR_IO: io error, please retry |
| Description         | Get the current upgrade owner |

**Example Code**

```c
static int check_and_mark(void) {
    enum ota_update_owner owner;
    int32_t ret;
    ret = otaGetOwnerFlag(&owner);
    if (ret != 0) {
            printf("otaGetOwnerFlag returned with %d\n", ret);
            return -1;
    }
    if (owner != OTA_TOOL) {
            printf("The OTA update is not launched by ota_tool, owner: %d\n", owner);
            return -1;
    }
    ret = otaCheckUpdate();
    if (ret == -OTAERR_IMAGE_WRITE) {
            printf("ota_tool: OTA image write failed, is there a reboot during update?\n");
            goto clearFlags;
    }
    if (ret == -OTAERR_BOOT_FAILED) {
            printf("ota_tool: The new package boot failed. Please check the packages\n");
            goto clearFlags;
    }
    if (ret != 0) {
            printf("otaCheckUpdate returned with %d\n", ret);
            goto clearFlags;
    }
    ret = otaMarkOTASuccessful();
    if (ret != 0) {
            printf("otaMarkOTASuccessful returned with %d\n", ret);
            goto clearFlags;
    }
    ret = otaPartitionSync();
    if (ret != 0) {
            printf("otaPartitionSync returned with %d\n", ret);
            goto clearFlags;
    }
clearFlags:
    otaClearFlags();
    return ret;
}
```

### Interface: `otaMarkOTASuccessful`

| Interface Name       | int32_t otaMarkOTASuccessful(); |
| :------------ | :---------------------------------------- |
| Interface Type     | C function interface |
| Input Parameters     | N/A |
| Output Parameters     | N/A |
| Return Value       | 0: Success<br/>-OTAERR_NOTINIT: Not initialized<br/>-OTAERR_IO: io error, please retry |
| Description         | Mark this upgrade as successful |

**Example Code**

Refer to `otaGetOwnerFlag`

### Interface: `otaCheckUpdate`

| Interface Name       | int32_t otaCheckUpdate(); |
| :------------ | :---------------------------------------- |
| Interface Type     | C function interface |
| Input Parameters     | N/A |
| Output Parameters     | N/A |
| Return Value       | 0: Success<br/>-OTAERR_IO: io error, please retry<br/>-OTAERR_STAGE: No upgrade performed<br/>-OTAERR_IMAGE_WRITE: Image write failed<br/>-OTAERR_BOOT_FAILED: New image boot failed or partition was not switched |
| Description         | Check whether this upgrade was successful |

**Example Code**

Refer to `otaGetOwnerFlag`

### Interface: `otaClearFlags`

| Interface Name       | void otaClearFlags(void); |
| :------------ | :---------------------------------------- |
| Interface Type     | C function interface |
| Input Parameters     | N/A |
| Output Parameters     | N/A |
| Return Value       | N/A |
| Description         | Clear OTA flags |

**Example Code**

Refer to `otaGetOwnerFlag`

### Interface: `otaPartitionSync`

| Interface Name       | int32_t otaPartitionSync(void); |
| :------------ | :---------------------------------------- |
| Interface Type     | C function interface |
| Input Parameters     | N/A |
| Output Parameters     | N/A |
| Return Value       | 0: Success<br/> -OTAERR_NOTINIT: Not initialized<br/> -OTAERR_IO: IO error <br/>-OTAERR_REPEAT: Conflict with another upgrade process |
| Description         | Synchronize AB partitions and BAK partitions |

**Example Code**

Refer to `otaGetOwnerFlag`

### Secure Image and MCU Integration

In addition to the general interfaces above, `hobot_ota_hl.h` also provides a set of interfaces for HSM secure image verification and MCU integration. The related type definitions are as follows:

```c
typedef enum sec_update_type {
    SEC_FW = 0xD2,   /**< SEC firmware */
    SEC_RCA,         /**< SEC RCA */
} ota_sec_update_type_e;

typedef struct ota_sec_img_s {
    ota_sec_update_type_e sec_type;       /**< secure image type */
    char    cert_path[ARRAY_128];         /**< OTA cert path, reserved */
    char    img_path[ARRAY_128];          /**< secure image path, filled by lib */
    uint8_t nouce[ARRAY_32];              /**< nouce, filled by lib */
    uint8_t signature[ARRAY_64];          /**< signature, filled by service */
} ota_sec_img_t;

typedef struct ota_sec_info_s {
    uint8_t       num;                    /**< secure number */
    ota_sec_img_t img_info[ARRAY_2];      /**< secure image struct */
} ota_sec_info_t;

typedef enum hl_ota_msg {
    HL_MCU_START_OTA = 0,   /**< notify MCU to start OTA */
    HL_MCU_POST_OTA,        /**< notify MCU OTA finished */
    HL_MCU_ABORT_OTA,       /**< notify MCU to abort OTA */
    HL_MCU_PRE_REBOOT,      /**< notify MCU before reboot */
    HL_MCU_CMD_CNT,
} hl_ota_msg;
```

### Interface: `otaInitSecImg`

| Interface Name   | int32_t otaInitSecImg(const char *zip_path, ota_sec_info_t *sec_info); |
|:---------|:----------------------------------------------------------------------|
| Interface Type | C function interface |
| Input Parameters | zip_path: Upgrade package path;<br/>sec_info: Pointer to the secure image information structure |
| Output Parameters | sec_info: The dynamic library fills in the secure image path and random number (nouce) |
| Return Value   | 0: Success;<br/>-OTAERR_NOTINIT: Not initialized;<br/>-OTAERR_NULLPOINTER: Null pointer;<br/>-OTAERR_IO: IO error |
| Description | Initialize HSM secure image information and request a random number from the HSM for upper layers to fill in the signature |

**Example Code**

The OTA Service calls `otaInitSecImg`, fills the signature into the returned `signature` field, and then calls `otaVerifySecImg`.

### Interface: `otaVerifySecImg`

| Interface Name   | int32_t otaVerifySecImg(ota_sec_info_t *sec_info); |
|:---------|:--------------------------------------------------|
| Interface Type | C function interface |
| Input Parameters | sec_info: Pointer to the secure image structure with signature information filled in |
| Output Parameters | N/A |
| Return Value   | 0: Success;<br/>-OTAERR_NOTINIT: Not initialized;<br/>-OTAERR_NULLPOINTER: Null pointer;<br/>-OTAERR_IO: IO error |
| Description | Authenticate HSM secure image upgrade |

**Example Code**

Refer to `otaInitSecImg`.

### Interface: `otaNotifyMCU`

| Interface Name   | int otaNotifyMCU(hl_ota_msg msg); |
|:---------|:---------------------------------|
| Interface Type | C function interface |
| Input Parameters | msg: Event to notify the MCU of; values are defined in `hl_ota_msg` |
| Output Parameters | N/A |
| Return Value   | 0: Success;<br/>Negative number: Failure |
| Description | Notify MCU to perform OTA-related actions (start upgrade, upgrade complete, abort upgrade, pre-reboot processing) |

**Example Code**

```c
#include <stdio.h>
#include <hobot_ota_hl.h>

int notify_mcu(hl_ota_msg msg) {
    int ret = otaNotifyMCU(msg);
    if (ret != 0) {
        printf("otaNotifyMCU(%d) returned with %d\n", msg, ret);
    }
    return ret;
}
```

## FAQ

### md5 Verification Failure During Differential Upgrade

**Cause**: If the partition requiring differential upgrade is mounted, it was not mounted read-only or the `noload` option was not added.

**Solution**: Mount the relevant partition read-only, add the `noload` option, and then retry the upgrade.

### Upgrade Stops Due to Partition Verification Failure

**Cause**: The `gpt.conf` in the upgrade package is inconsistent with the current system partition table; the partition table has been adjusted.

**Solution**: Check and restore the partition table (or re-flash the entire device) so that the partition table is consistent with the upgrade package.

### Upgrade Package Not Recognized by the Upgrade Program

**Cause**: The upgrade program performs a case-sensitive substring match on the **full path** of the upgrade package. The path must contain `all_in_one` (`all_in_one_full` is also recognized), and must not contain `app`, `APP`, `middleware`, or `param`.

Because the full path is matched, not only the package name but also the **directory name** must not contain the prohibited keywords above. For example, placing the package under `/data/app/`, or having `wrapper` in the path (which contains the substring `app`), will both be misjudged.

**Solution**: Place the upgrade package in a directory that does not contain prohibited keywords (such as `/ota/`), rename it according to the naming convention, and then re-initiate the upgrade.

### Rolls Back to the Old Version After Upgrade

**Cause**: A reboot occurred after the image was flashed but before success was marked (`otaMarkOTASuccessful`), so the AB state machine did not mark the new slot as boot_successful.

**Solution**: Follow the complete verification process, ensure the new image passes boot verification before completing the upgrade, and avoid rebooting midway through the verification phase.
