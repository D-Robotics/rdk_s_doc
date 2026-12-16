---
sidebar_position: 3
title: "Selecting a Scene and Locating Nodes"
description: "Select a built-in scene or define a custom scene_table in V4L2 mode, and identify the device nodes used for capture"
---

import DocScope from '@site/src/components/DocScope';

# Selecting a Scene and Locating Nodes

## Overview

Each time `vid_v4l2` is loaded it builds one set of links specified by its parameters, and the links stay fixed after loading. The links determine which device nodes are created and which hardware the data passes through. Selecting a scene is the first step of the V4L2 workflow, and locating nodes is the prerequisite for capture.


Each time `vid_v4l2` is loaded it builds one set of links specified by its parameters, and the links stay fixed after loading. The links determine which device nodes are created and which hardware the data passes through. Selecting a scene is the first step of the V4L2 workflow, and locating nodes is the prerequisite for capture.

## Two ways to specify links

| Method | Parameter | Use when |
| --- | --- | --- |
| Built-in scene | `scene=N`, N from 0 to 21 | The pipeline matches a built-in scene |
| Custom links | `scene_table="{...}"` | No built-in scene fits |

The two are mutually exclusive. When both are passed, `scene` takes precedence. When neither is passed on the command line and the image does not preset `vid_table.conf`, only the automatic MIPI-to-CIM links are created and no capture nodes appear.

## Using built-in scenes

### Load and switch

```bash
# first load
modprobe vid_v4l2 scene=0

# switch scene when already loaded
rmmod vid_v4l2
modprobe vid_v4l2 scene=5
```

No process may hold `/dev/video*` during the switch. The default scene in `/etc/modprobe.d/vid_table.conf` applies only when neither `scene` nor `scene_table` is passed at load time.

### Select by requirement

<DocScope versions=">=5.3.0" products="RDK S100">

| Requirement | Scenes |
| --- | --- |
| Raw sensor data without ISP | 0, 21 |
| ISP-processed image | 1, 4, 5 |
| Temporal noise reduction | 9 |
| Multi-channel scaling | 2, 3, 19, 20 |
| Distortion correction | 6, 10, 11, 16 |
| Offline processing (M2M) | 7, 10, 12, 13, 14 |

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

| Requirement | Scenes |
| --- | --- |
| Raw sensor data without ISP | 0, 21 |
| ISP-processed image | 1, 4, 5 |
| Temporal noise reduction | 2, 3, 5, 9 |
| Multi-channel scaling | 2, 3, 19, 20 |
| Distortion correction | 6, 10, 11, 16 |
| Offline processing (M2M) | 7, 10, 12, 13, 14 |

</DocScope>

### Built-in scene table

<DocScope versions=">=5.3.0" products="RDK S100">

| Scene | Main links | Capture nodes |
| --- | --- | --- |
| 0 | Each CIM writes to DDR, bypassing ISP | 6 |
| 1 | CIM online into ISP, output to DDR | 2 |
| 2 | 2x CIM to ISP to PYM, 1 channel each | 2 |
| 3 | 2x CIM to ISP to PYM, 6 channels each | 12 |
| 4 | 2x CIM into offline ISP instances, output to DDR | 2 |
| 5 | 1x CIM to ISP to PYM, 1 channel | 1 |
| 6 | 1x CIM to ISP to GDC | 1 |
| 7 | Offline playback channels of PYM and GDC (M2M) | 10 capture + 4 M2M |
| 8 | 2x CIM to ISP to PYM | 2 |
| 9 | 2x CIM to ISP to YNR to PYM | 2 |
| 10 | 2x CIM to ISP output to DDR, plus offline PYM and GDC M2M channels | 2 capture + 4 M2M |
| 11 | 4x CIM to ISP to PYM to GDC, PYM offline | 4 |
| 12 | CIM and ISP as capture front ends plus PYM M2M node | 7 capture + 1 M2M |
| 13 | Standalone GDC M2M | 1 M2M |
| 14 | CIM and ISP as capture front ends plus GDC M2M node | 2 capture + 1 M2M |
| 15 | CIM offline into ISP (CIM DDR output to ISP) | 2 |
| 16 | 1x CIM to ISP to GDC | 1 |
| 17 | 2x CIM into the same ISP | 1 |
| 18 | ISP output only, no upstream input | 1 |
| 19 | 1x CIM to ISP to PYM, 2 channels | 2 |
| 20 | 2x CIM to ISP to PYM, 6 channels each | 12 |
| 21 | Multi-channel direct output from each CIM | 12 |

Scene 21 defines 13 direct links, of which the `cim1-4` instance does not exist, leaving 12 capture nodes.

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

| Scene | Main links | Capture nodes |
| --- | --- | --- |
| 0 | Each CIM writes to DDR, bypassing ISP | 18 |
| 1 | CIM through DDR into ISP, output to DDR | 2 |
| 2 | 2x CIM to ISP to YNR to PYM, 1 channel each | 2 |
| 3 | 2x CIM to ISP to YNR to PYM, 6 channels each | 12 |
| 4 | 2x CIM into offline ISP instances, output to DDR | 2 |
| 5 | 1x CIM to ISP to YNR to PYM, 1 channel | 1 |
| 6 | 1x CIM to ISP to GDC | 1 |
| 7 | Offline playback channels of PYM and GDC (M2M) | 10 capture + 4 M2M |
| 8 | 2x CIM to ISP to PYM | 2 |
| 9 | 18x CIM to ISP to YNR to PYM | 18 |
| 10 | 2x CIM to ISP output to DDR, plus offline PYM and GDC M2M channels | 2 capture + 4 M2M |
| 11 | 4x CIM to ISP to PYM to GDC, PYM offline | 4 |
| 12 | CIM and ISP as capture front ends plus PYM M2M node | 7 capture + 1 M2M |
| 13 | Standalone GDC M2M | 1 M2M |
| 14 | CIM and ISP as capture front ends plus GDC M2M node | 2 capture + 1 M2M |
| 15 | CIM offline into ISP (CIM DDR output to ISP) | 2 |
| 16 | 1x CIM to ISP to GDC | 1 |
| 17 | 2x CIM into the same ISP | 1 |
| 18 | ISP output only, no upstream input | 1 |
| 19 | 1x CIM to ISP to PYM, 2 channels | 2 |
| 20 | 2x CIM to ISP to PYM, 6 channels each | 12 |
| 21 | Multi-channel direct output from each CIM | 12 |

Scene 21 defines 13 direct links, of which the `cim1-4` instance does not exist, leaving 12 capture nodes.

</DocScope>

The counts exclude `-meta` nodes; the actual `/dev/video*` count is twice the table value. Instance numbers in the links are fixed by the scene definition; use the `media-ctl -p` output as the reference.

## Locating device nodes

Node numbers are assigned by the system in load order and may change between scenes and boots. Always identify nodes by name.

```bash
# list all nodes
ls /dev/video*

# read the name of a single node
cat /sys/class/video4linux/video0/name

# list capture nodes grouped by driver
v4l2-ctl --list-devices
```

Naming:

| Name | Type | Use |
| --- | --- | --- |
| `vs-videoN` | capture node | Dequeue frames with `VIDIOC_DQBUF` |
| `vs-videoN-meta` | metadata node | Per-frame timestamps; stream together with the capture node to read metadata |
| `video-m2m` node | processing node | Feed via the OUTPUT queue, read results from the CAPTURE queue |

The N in `vs-videoN` is the creation index within the scene and has no fixed relation to the X in `/dev/videoX`.

Inspect the current links:

```bash
media-ctl -p
```

For each capture node, the upstream entity in the output is the data source. For example:

```text
- entity 1180: vs-video0 (1 pad, 1 link)
               type Node subtype V4L flags 0
               device node name /dev/video0
	pad0: Sink
		<- "pym0-8":1 [ENABLED]
```

means `/dev/video0` receives data from the first output pad of `pym0-8`. Pad numbers in `scene_table` are counted per direction from 0, while `media-ctl` prints the raw pad index inside the entity; the two may differ by 1 to 2.

## Custom scenes

When no built-in scene fits, describe the links with `scene_table`.

### Syntax

```text
scene_table="{src_name,src_pad,sink_name,sink_pad,1}{...}{...}"
```

- Each `{}` describes one link: source entity name, source pad, sink entity name, sink pad, flags (always `1`)
- Fields are separated by ASCII commas; spaces are not allowed
- At least one link must end at `video` or `video-m2m`; links without an endpoint do not create capture nodes
- Order the links in data-flow direction, upstream first
- A misspelled or nonexistent entity name causes that link to be skipped without an error

### Platform hardware resources

<DocScope versions=">=5.3.0" products="RDK S100">

Entity numbers in `scene_table` are limited by the hardware. Available instances:

| Module | Instances |
| --- | --- |
| CIM | `cim0`, `cim1` (online output), `cim4` (offline output only) |
| MIPI RX | 3 ports: RX0, RX1, RX4 |
| ISP | `isp0`, `isp1` (max resolution 4096 x 2160) |
| YNR | `ynr1` |
| PYM | `pym0`, `pym1`, `pym4` |
| GDC | `gdc0` |

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

Entity numbers in `scene_table` are limited by the hardware. Available instances:

| Module | Instances |
| --- | --- |
| CIM | `cim0` - `cim3` (online output), `cim4`, `cim5` (offline output only) |
| MIPI RX | 6 ports: RX0 - RX5 |
| ISP | `isp0` - `isp3` (max resolution 5696 x 3328) |
| YNR | `ynr0` - `ynr3` |
| PYM | `pym0` - `pym4` |
| GDC | `gdc0`, `gdc1` |

</DocScope>

A link that references a nonexistent instance is skipped. Before writing a `scene_table`, check the table above for the entities present, then confirm against the `media-ctl -p` output.

### Entity names and pads

Entity names use the form `<module><hw_id>-<instance>`. Valid modules are `cim`, `isp`, `ynr`, `pym` and `gdc`; endpoints are `video` and `video-m2m`. The MIPI-to-CIM links are created automatically and do not belong in `scene_table`.

Pad values:

| Module | Sink pads | Source pads |
| --- | --- | --- |
| `cim` | 0 | 0 for online output, 1 for DDR output |
| `isp` | 0, 1 | 0; 1 on online instances |
| `ynr` | 0, 1 | 0; 1 on online instances |
| `pym` | 0 | 0 to 5, one per output channel |
| `gdc` | 0 | 0 |
| `video`, `video-m2m` | 0 | — |

Instance ranges follow the entities present on the board; list them with `media-ctl -p | grep entity` first.

### Examples

<DocScope versions=">=5.3.0" products="RDK S100">

Direct CIM capture:

```bash
modprobe vid_v4l2 scene_table="{cim0-0,1,video,0,1}"
```

CIM direct output followed by GDC correction (`cim4` and `gdc0` are S100 entities):

```bash
modprobe vid_v4l2 scene_table="{cim4-1,1,gdc0-0,0,1}{gdc0-0,0,video,0,1}"
```

CIM to GDC to PYM scaling:

```bash
modprobe vid_v4l2 scene_table="{cim0-0,0,gdc0-0,0,1}{gdc0-0,0,pym0-8,0,1}{pym0-8,0,video,0,1}"
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

Direct CIM capture (`cim4` is an offline-output CIM on S600):

```bash
modprobe vid_v4l2 scene_table="{cim4-0,1,video,0,1}"
```

CIM direct output followed by GDC correction (S600 has two GDC units, `gdc0` and `gdc1`):

```bash
modprobe vid_v4l2 scene_table="{cim4-0,1,gdc0-0,0,1}{gdc0-0,0,video,0,1}"
```

CIM to GDC to PYM scaling:

```bash
modprobe vid_v4l2 scene_table="{cim0-0,0,gdc0-0,0,1}{gdc0-0,0,pym0-8,0,1}{pym0-8,0,video,0,1}"
```

</DocScope>

### Validation

```bash
# parsed entries and link creation
dmesg | grep -E "scene_table|link :"

# confirm the links are enabled
media-ctl -p | grep -cE "^[[:space:]]+-> .*\[ENABLED\]"
```

In `dmesg`, `scene_table: num_link N` gives the number of parsed links. `link :` is printed before the entity lookup and appears even for missing entities, so it does not indicate success. Compare `N` with the `[ENABLED]` count from `media-ctl -p`; a smaller count means a misspelled name or a nonexistent instance.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| Load succeeds but no new `/dev/video*` | No link ends at `video` or `video-m2m`, or all entity names are wrong | Check for an endpoint and compare names with `media-ctl -p` |
| Load fails with a scene parse error in `dmesg` | A link does not have five fields, or a Chinese comma or space was used | Write each link as `name,number,name,number,1` |
| Parsed count differs from actual links | An entity name is misspelled or the instance does not exist | Check names and instance numbers in the `media-ctl -p` output |
| Node count differs from expectation | Scene data from the other platform was used as reference | Check the scene table in this chapter and confirm with `--list-devices` |
| Nodes unchanged after changing the scene parameter | Reloaded without new parameters, or a typo in the parameter | `rmmod vid_v4l2` and `modprobe` with the new parameters; confirm parsing in `dmesg` |
