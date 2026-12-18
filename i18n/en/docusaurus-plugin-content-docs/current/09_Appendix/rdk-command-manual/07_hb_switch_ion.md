---
sidebar_position: 7
title: "hb_switch_ion.sh"
description: "RDK command hb_switch_ion.sh usage"
---

# hb_switch_ion.sh

**The hb_switch_ion.sh command** modifies the size of the ION reserved memory regions on the board by rewriting the reserved ranges of `ion_reserved`, `ion_carveout`, and `ion_cma` (and `ion_uncache` on S600) in the device tree (DTB). When running large models or multi-channel encoding/decoding and ION memory is insufficient, use it to adjust the allocation.

## Syntax

```bash
sudo hb_switch_ion.sh <bpu_first | cpu_first | balanced | default>
```

## Options

The script automatically identifies the board model and selects the corresponding DTB by boardid; you do not need to specify the memory size manually.

- `bpu_first`: BPU/algorithm first. Reserves more ION memory for algorithms and multimedia, suitable for running large models or multi-channel encoding/decoding.
- `cpu_first`: CPU first. Reserves more memory for the CPU and system, with a smaller ION memory allocation, suitable for CPU-compute-dominant scenarios.
- `balanced`: Balanced allocation. Balances memory allocation between the CPU and algorithms.
- `default`: Restore defaults. Restores the original DTB from the `.bak` file automatically backed up on the first execution.

## Common Commands

### Switch to BPU First

```bash
sudo hb_switch_ion.sh bpu_first
```

Key output is as follows (the exact reg values vary by board model):

```text
[INFO] Backup created:/boot/hobot/rdk-s600-mcb-v1p0.dtb.bak
[INFO] ion_reserved reg = <...>
[INFO] ion_carveout reg = <...>
[INFO] ion_cma reg = <...>
[INFO] ion_uncache reg = <...>
[INFO] Update /boot/hobot/rdk-s600-mcb-v1p0.dtb for bpu_first Done!
[INFO] The change will take effect AFTER reboot!
```

Seeing `Done!` and `AFTER reboot!` means the modification succeeded; it takes effect after rebooting.

### Restore Default Allocation

```bash
sudo hb_switch_ion.sh default
```

## Cautions

- The command modifies DTB files under `/boot/hobot/` and must be executed with `sudo` (root privileges).
- On first execution, the original DTB is automatically backed up as a `.bak` file, and `default` restores from that backup; if the backup already exists, the backup step is skipped.
- It depends on `fdtput` (the `device-tree-compiler` package); if missing, the script automatically runs `apt install` to install it.
- The modification takes effect after rebooting.
- Execution is refused when the `/boot` partition usage is ≥95%; first expand it with `sudo resize2fs /dev/block/platform/by-name/boot_cur`.
- When setting `bpu_first` on RDK S100, the script warns that memory is limited, which may introduce random performance issues.
