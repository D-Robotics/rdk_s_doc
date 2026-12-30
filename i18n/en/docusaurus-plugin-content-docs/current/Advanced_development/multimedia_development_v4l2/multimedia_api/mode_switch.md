---
sidebar_position: 2
title: "Switching to V4L2 Mode"
description: "Switch from HBN mode to V4L2 mode: stop running programs, unload and load drivers, set buffer allocation, start isp_service and check readiness"
---

import DocScope from '@site/src/components/DocScope';

# Switching to V4L2 Mode

## Overview

The system runs in HBN mode by default. Switching to V4L2 mode takes five steps: stop programs that use the camera, unload the HBN drivers, load the V4L2 drivers in order, start `isp_service`, and check readiness. The two driver stacks are mutually exclusive; only one can be bound to the camera hardware at a time.



:::warning The switch interrupts the camera
The camera pipeline restarts during the switch. Running capture or streaming programs fail. Stop them before starting.
:::

## Before you start

### Check that the image contains the V4L2 drivers

```bash
ls /lib/modules/$(uname -r)/hobot-drivers/camsys/*/*.ko | grep -E "vid_v4l2|v4l2_cim|v4l_mipicsi|hobot_isp_v4l2|pym_v4l_drv|gdc_v4l_drv|hobot_ynr_v4l2"
```

All seven modules — `vid_v4l2`, `v4l2_cim`, `v4l_mipicsi`, `hobot_isp_v4l2`, `pym_v4l_drv`, `gdc_v4l_drv`, `hobot_ynr_v4l2` — must be present. A missing module means the image does not support V4L2.

### Check the current driver mode

```bash
lsmod | grep -E "^hobot_(isp|cim|mipicsi)"
```

Output indicates HBN mode. If `vid_v4l2` is already loaded, the system is in V4L2 mode; skip the HBN unload and reload `vid_v4l2` with a different scene.

## Step 1: Stop programs using the camera

```bash
pgrep -a isp_service
fuser -v /dev/video* 2>&1
```

Stop capture and streaming programs and `isp_service`. A process holding a device makes the later `rmmod` fail because the module is in use.

## Step 2: Unload the HBN drivers

```bash
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipidbg \
         hobot_mipicsi hobot_pym_jplus hobot_gdc hobot_ynr \
         hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    rmmod $m 2>/dev/null
done
```

Do not change the order.

Check:

```bash
lsmod | grep -E "^hobot_(isp|cim|mipicsi|pym_jplus|gdc|ynr|vin_vnode|vin_vcon|stitch)"
```

No output means the unload is complete. Common modules such as `hobot_camsys_adapter` and `hobot_camsys` remain loaded; this is expected.

## Step 3: Select the buffer allocation mode (optional)

The default is `ion`. Change to `dma` when `userptr` or self-managed DMA memory is required.

| Value | Supported capture methods |
| --- | --- |
| `ion` (default) | mmap, dmabuf |
| `dma` | mmap, dmabuf, userptr |

```bash
# must be set before vid_v4l2 is loaded, otherwise -EBUSY
echo dma > /sys/module/hobot_camsys_adapter/parameters/mops
cat /sys/module/hobot_camsys_adapter/parameters/mops
```

Skip this step when keeping the default `ion`.

## Step 4: Load the V4L2 drivers

The load order is fixed: sensor and serdes first, V4L2 front-end modules next, `vid_v4l2` last. Loading `vid_v4l2` earlier prevents the device nodes from being created.

### GMSL camera

<DocScope versions=">=5.3.0" products="RDK S100">

```bash
modprobe hobot_sensor
modprobe hobot_deserial
modprobe max96712
modprobe max9295a
modprobe ar0820          # replace with the actual module: ar0820 / d457 / g300
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

For KANKAN camera modules (sc233hgs, isx031 and og05d1s), the deserializer and serializers are `max96712`, `max96717f` (sc233hgs, isx031) and `max9295d` (og05d1s), the sensor drivers are `sc233hgs`, `isx031` and `og05d1s`, and the load order is the same as above. In the sample directory, `script/switch_hbn_to_v4l2.sh` and `script/install_sensor_sc233hgs_isx031_og05d1s.sh` wrap step 2 and this step, and `script/scene_preset.sh` wraps scene loading; see [Example Code Introduction](../multimedia_sample/overview.md#board-side-configuration-scripts).

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

```bash
modprobe hobot_sensor
modprobe hobot_deserial
modprobe max96712
modprobe max9295a
modprobe ar0820          # replace with the actual module: ar0820 / d457 / og05d1s; og05d1s pairs with max9295d
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

### MIPI camera

<DocScope versions=">=5.3.0" products="RDK S100">

```bash
modprobe hobot_sensor
modprobe imx219
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

```bash
modprobe hobot_sensor
modprobe imx219
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

`scene` determines which device nodes are created; valid values are 0 to 21. When neither `scene` nor `scene_table` is passed on the command line and the image does not preset `vid_table.conf`, no capture nodes are created. See [Selecting a scene and locating nodes](./scene_and_nodes.md) for scene selection and custom tables.

:::note Check the default scene configuration
Some images preset a `scene_table` in `/etc/modprobe.d/vid_table.conf`, which is applied automatically when `vid_v4l2` is loaded. Check whether the file exists:

```bash
cat /etc/modprobe.d/vid_table.conf 2>/dev/null
```

When `scene=N` is passed on the command line, the built-in scene takes precedence and the file has no effect.
:::

Check:

```bash
lsmod | grep vid_v4l2
ls /dev/video*
```

## Step 5: Start isp_service (required for RAW sensors)

RAW sensors output through the ISP and depend on `isp_service` for auto exposure and white balance.

```bash
which isp_service
nohup isp_service > /var/log/isp_service.log 2>&1 &
pgrep -a isp_service
```

YUV sensors such as ar0820 bypass the ISP and do not need `isp_service`.

## Step 6: Verify readiness

1. Device nodes

```bash
v4l2-ctl --list-devices
```

`vs-video` and its nodes must be listed. The node count depends on the scene. Each capture node has a paired `-meta` metadata node, so the total is about twice the number of capture channels.

<DocScope versions=">=5.3.0" products="RDK S100">

For example, `scene=0` creates 12 nodes (6 capture channels).

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

For example, `scene=0` creates 36 nodes (18 capture channels), and the default `scene_table` creates 4 nodes (2 capture channels).

</DocScope>

2. Node identity

```bash
cat /sys/class/video4linux/video0/name
```

Node numbers vary with the scene and other video devices in the system. Identify nodes by `name`.

3. Links

```bash
media-ctl -p | grep -cE "^[[:space:]]+-> .*\[ENABLED\]"
media-ctl -p | grep -A5 "entity.*vs-video0"
```

A count greater than 0 with a link into a capture node means the pipeline is built. A count of 0 means the scene did not take effect; check that `scene` or `scene_table` was passed correctly. Modules not used by the current scene (for example an idle YNR) show `0 link` and this is expected.

4. Format (after the module is connected)

```bash
v4l2-ctl -d /dev/video0 --list-formats
v4l2-ctl -d /dev/video0 --get-fmt-video
```

The format is determined by the upstream sensor. Without a connected module or a loaded sensor driver, `--list-formats` may be empty and `--get-fmt-video` returns `VIDIOC_G_FMT: failed: Invalid argument`; in that case use node creation and link count as the readiness criteria. With the module connected, the reported width and height must match the sensor output.

## Changing scenes

A reboot is not required; reload `vid_v4l2`:

```bash
rmmod vid_v4l2
modprobe vid_v4l2 scene=5          # or scene_table="{...}"
```

No process may hold `/dev/video*`. Running `modprobe vid_v4l2` without arguments applies the default scene from `/etc/modprobe.d/vid_table.conf`. In the sample directory, `script/switch_scene.sh -s <number> | -t <link table>` wraps the unload and load above and starts `isp_service` when it is not running; see [Example Code Introduction](../multimedia_sample/overview.md#board-side-configuration-scripts).

## Switching back to HBN mode

<DocScope versions=">=5.3.0" products="RDK S100">

```bash
for m in vid_v4l2 v4l2_cim v4l_mipicsi hobot_ynr_v4l2 gdc_v4l_drv \
         pym_v4l_drv hobot_isp_v4l2 v4l2-mem2mem videobuf2-dma-contig \
         isx031 sc233hgs og05d1s ar0820 d457 g300 imx219 \
         max96717f max9295d max9295a max96712; do
    rmmod $m 2>/dev/null
done
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipicsi \
         hobot_pym_jplus hobot_gdc hobot_ynr hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    modprobe $m 2>/dev/null
done
echo ion > /sys/module/hobot_camsys_adapter/parameters/mops
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

```bash
for m in vid_v4l2 v4l2_cim v4l_mipicsi hobot_ynr_v4l2 gdc_v4l_drv \
         pym_v4l_drv hobot_isp_v4l2 v4l2-mem2mem videobuf2-dma-contig \
         ar0820 d457 g300 imx219 og05d1s s36 sdt2bco1 \
         max9295a max9295d max96712; do
    rmmod $m 2>/dev/null
done
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipicsi \
         hobot_pym_jplus hobot_gdc hobot_ynr hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    modprobe $m 2>/dev/null
done
echo ion > /sys/module/hobot_camsys_adapter/parameters/mops
```

</DocScope>
Modules that are not loaded, or that are still referenced by common modules such as `videobuf2-dma-contig`, are skipped without affecting the remaining steps.

Verify capture with `get_vin_data` from sample_vin after switching back.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `modprobe vid_v4l2` succeeds but no `/dev/video*` appears | Front-end modules not loaded or loaded in the wrong order | Reload in the step 4 order; `vid_v4l2` must be last |
| Setting `mops` returns `-EBUSY` | `vid_v4l2` is already loaded | `rmmod vid_v4l2`, change the value, load again |
| `rmmod` reports the module is in use | A process holds the device | Find it with `fuser -v /dev/video*` and stop it |
| The system reboots while unloading `vid_v4l2` | A capture instance is still open | Stop all capture programs before unloading; after reboot, repeat the steps in order |
| Nodes exist but the `[ENABLED]` link count is 0 | `scene` or `scene_table` not passed, or a name is misspelled | Reload `vid_v4l2` with a scene as in step 4 |
| `--get-fmt-video` returns `Invalid argument` and `--list-formats` is empty | No module connected or sensor driver not loaded; no format established | Load the sensor driver and check the hardware connection |
| `rmmod max96712` does not return | The deserializer driver blocks during unload | Reboot the board and repeat the steps in order |
| `isp_service` fails to start | Sensor library or AE library mismatch | Check `/var/log/isp_service.log` |
