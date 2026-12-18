---
title: "config.txt Configuration Guide"
sidebar_position: 0
description: "RDK config.txt boot configuration overview: file format, common options, modification methods, and typical examples"
---

# config.txt Configuration Guide

config.txt is the boot configuration file of RDK. U-Boot reads it automatically during boot to configure kernel boot parameters (`bootargs`/`loglevel`), dynamically modify DTS nodes, apply DTB Overlays, and so on, allowing you to adjust system behavior without rebuilding the firmware. This page is for developers using RDK boards and summarizes the location, format, common options, modification methods, and typical examples of config.txt. For deep customization (adding configuration options), see [config.txt Parser Development Guide](./01_parser_dev.md).

## Configuration File

- **Default path**: `/boot/config.txt`, located on the boot partition. The factory image ships with an empty file; add configuration options as needed.
- **Format**: one `<key>=<value>` per line; everything after the first `=` is the value of that key; lines starting with `#` are comments.
- **Limits**: a single line must not exceed 1024 characters; the configuration is not saved as U-Boot default settings and is read again by U-Boot on every boot.

:::warning Cautions

- **Priority**: configurations set manually with `setenv` in U-Boot take precedence over the configuration file. Full priority: `setenv > config.txt > saveenv`.
- **AVB conflict**: modifying boot partition contents conflicts with AVB (Android Verified Boot) verification, so config.txt cannot be used when AVB is enabled (AVB is disabled by default).

:::

## How to Modify

The boot partition is already mounted to `/boot` through `/dev/block/platform/by-name/boot_cur` (see `/etc/fstab`); manual mounting is usually not required:

```bash
mount /boot              # Mount first if not mounted
vi /boot/config.txt      # Edit configuration
reboot                   # Reboot to apply
```

## Common Configuration Options

| Category | Option | Description | Example |
| --- | --- | --- | --- |
| Kernel boot parameters | `bootargs` | Append kernel cmdline parameters (appended to the end of the default cmdline without overriding default parameters) | `bootargs=isolcpus=1-2` |
| Kernel boot parameters | `loglevel` | Kernel boot log level (0-8) | `loglevel=8` |
| DTS node control | `fdt-enable` | Enable DTS nodes (separate multiple nodes with semicolons) | `fdt-enable=/soc/uart@394C0000;` |
| DTS node control | `fdt-disable` | Disable DTS nodes | `fdt-disable=/soc/i2c@3932000;` |
| DTS property modification | `fdt-setprop` | Set node properties (`/节点路径 属性名 值`, separate multiple entries with semicolons) | `fdt-setprop=/soc/uart@394C0000 status "okay"` |
| DTS property modification | `fdt-remove` | Remove nodes or properties (`节点路径` or `节点路径 属性名`, separate entries with semicolons) | `fdt-remove=/soc/i2c@3932000;` |
| DTB Overlay | `dtbo_file_path` | Apply DTB Overlay files (relative to the boot partition, separate multiple files with semicolons) | `dtbo_file_path=/spi0_cs1_dev.dtbo` |
| DTB Overlay | `dtbo_dev_part` | Partition containing the Overlay files (`<设备号>:<16 进制分区号>`) | `dtbo_dev_part=0:0x10` |

> The DTS node addresses in the table are S100 examples (such as `uart@394C0000`); S600 has different node addresses (such as `uart@3484A000`). Use the actual node names under `/proc/device-tree/soc/` on the board as the reference.

## Typical Configuration Examples

### Configure Kernel bootargs

```text
# CPU isolation: isolate CPU 1-2 for real-time tasks
bootargs=isolcpus=1-2
```

### Modify Kernel Boot Log Level

```text
# Kernel log level (0-8)
loglevel=8
```

### Enable or Disable DTS Nodes

```text
# Enable UART node
fdt-enable=/soc/uart@394C0000;

# Disable I2C node
fdt-disable=/soc/i2c@3932000;
```

:::info Note

- The semicolon at the end of a configuration line cannot be omitted.
- The full path of a DTS node can be obtained on the board; add a leading `/` when writing it to the configuration file:

```bash
realpath --relative-to=/proc/device-tree/ /proc/device-tree/soc/uart@394C0000
# Output soc/uart@394C0000; write as /soc/uart@394C0000 in config
```

:::

### Apply DTB Overlay

A DTB Overlay file can add to or modify the current DTB without modifying the current dts (deletion is not supported).

Example DTB Overlay source file (`.dtso`) that adds a slave device node under `spi0`:

```dts
/*
 * Sample dtb overlay source file
 * spi0_cs1_dev.dtso
 */
/dts-v1/;
/plugin/;

&spi0 {
	slave@1 {
		compatible = "sample-compatible-str";
		spi-max-frequency = <32000000>;
		reg = <1>;
	};
};
```

> Modify `compatible` (the compatible field of the actual slave device driver) and `spi-max-frequency` (the maximum speed supported by the slave device) according to the actual slave device.

Compile and copy to the boot partition (on either the host or the board):

```bash
# Install compiler (if not installed)
sudo apt install device-tree-compiler -y

# Compile .dtso to .dtbo
dtc -I dts -O dtb -o ~/rdk_dtbo/spi0_cs1_dev.dtbo ~/rdk_dtbo/spi0_cs1_dev.dtso

# Copy to boot partition
sudo cp ~/rdk_dtbo/spi0_cs1_dev.dtbo /boot
```

> `Warning`-level output during compilation can generally be ignored.

Reference it in config.txt (path relative to the boot partition):

```text
dtbo_file_path=/spi0_cs1_dev.dtbo
```

After rebooting, a new slave device node appears under the device tree path `spi@39800000`, indicating that the Overlay has taken effect:

```bash
ls /proc/device-tree/soc/spi@39800000/slave@1/
# Output: compatible  name  reg  spi-max-frequency
```

#### Customize the Overlay Partition (dtbo_dev_part)

`dtbo_dev_part` specifies the partition containing the Overlay files, in the format `<设备号>:<16 进制分区号>`. The default device number on RDK S100 is `0`; obtain the partition number from `/dev/block/platform/by-name/`. Taking the `userdata` partition as an example:

```text
dtbo_dev_part=0:0x10
```

Obtain the partition number:

```bash
ls -l /dev/block/platform/by-name/userdata
# Output: .../userdata -> /dev/mmcblk0p16, i.e., partition number 0x10
```

## Custom Configuration File Location

By default, `/boot/config.txt` is read. To customize the configuration file name, partition, or storage medium, set environment variables in the U-Boot command line (each variable can be used independently):

| Environment Variable | Purpose | Example |
| --- | --- | --- |
| `boot_config_f` | Change the configuration file name | `setenv boot_config_f test.txt` |
| `boot_config_dev_part` | Change the configuration file partition (`<设备号>:<16 进制分区号>`) | `setenv boot_config_dev_part 0:0xd` |
| `boot_config_intf` | Change the storage medium of the configuration file | `setenv boot_config_intf scsi` |

After setting the variables, run `saveenv` to save them; they take effect on the next boot.

## Verification

- `bootargs`/`loglevel`: after rebooting, run `cat /proc/cmdline` to confirm that the appended kernel parameters have taken effect.
- `fdt-enable`/`fdt-disable`: after rebooting, run `ls /proc/device-tree/soc/` to confirm that the target node appears or disappears.
- DTB Overlay: after rebooting, run `ls /proc/device-tree/soc/spi@39800000/slave@1/`; seeing properties such as `compatible` and `reg` means the Overlay has taken effect.

## FAQ

### Configuration Changes Do Not Take Effect

**Cause**: Configurations set manually with `setenv` in U-Boot have higher priority than the configuration file, so the configuration file is overridden.

**Solution**: Check whether U-Boot overrides a variable of the same name with `setenv`; the priority is `setenv > config.txt > saveenv`.

### Default cmdline Is Lost After Appending bootargs

**Cause**: Running `setenv bootargs` in U-Boot replaces the environment variable as a whole, overriding default parameters such as `root=` and `console=`.

**Solution**: `bootargs=` in config.txt is appended to the end of the default cmdline; to append in U-Boot, use `setenv bootargs ${bootargs} <新增参数>`.

### S100 Example Nodes Not Found on S600

**Cause**: The example DTS node addresses are for S100; S600 has different node addresses.

**Solution**: Use the actual node names under `/proc/device-tree/soc/` on the board as the reference.

### Configuration Stops Working After Enabling AVB

**Cause**: Modifying boot partition contents conflicts with AVB verification, so config.txt cannot be used when AVB is enabled.

**Solution**: AVB is disabled by default; if it has been enabled, disable AVB first or use another configuration entry point.
