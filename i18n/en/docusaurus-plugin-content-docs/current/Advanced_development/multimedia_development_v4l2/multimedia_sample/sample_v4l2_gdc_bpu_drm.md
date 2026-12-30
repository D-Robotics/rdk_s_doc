---
sidebar_position: 7
title: "sample_capture_gdc_display User Guide"
description: "GDC display sample: the camera is captured and displayed after correction by the GDC entity against a mesh; the mesh is selected automatically by sensor, and the CPU scales when the sizes do not match"
---

# sample_capture_gdc_display User Guide

## Overview

`sample_capture_gdc_display` adds GDC (Geometric Distortion Correction) on top of [sample_capture_display User Guide](./sample_v4l2_drm.md): when the capture node is opened, the mesh file is passed down to the GDC entity in the link through `V4L2_CID_DR_GDC_ATTR`; camera frames enter the capture node after GDC correction and are then sent to the DRM plane either zero copy or scaled on the CPU, following the rules of the display sample. The mesh is 1:1: both the GDC input and output sizes equal the frame size of the capture node, and the correction only changes pixel positions, with no cropping or scaling.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[ISP]
    B --> C[GDC entity<br/>corrected against the mesh]
    C --> D[v4l2 capture node]
    D -->|size equals display mode| F[DRM video plane]
    D -->|size differs from display mode| E[CPU scaling]
    E --> F
    F --> G[Monitor]
```

The mesh file does not need to be given on the command line: the program follows the enabled links of the media controller upstream to find the entity of type sensor, and the first field of the entity name `"<driver> <bus>-<address>"` is the sensor driver name. The program then builds the file name `../res/gdc/<driver>_<width>x<height>.bin` from the discrete frame size of the node; the path is resolved relative to the directory of the executable, so the sample can run from any working directory. The only mesh shipped with the repository is `sc233hgs_1920x1080.bin`; other sensors require a self-generated mesh passed with `--gdc-file`.

## Source code and directory layout

The sample sources are at `/app/multimedia_samples_v4l2/sample_capture_gdc_display`, laid out as follows:

```shell
── sample_capture_gdc_display
   ├── sample_capture_gdc_display.c   # sample main program: sensor lookup, mesh delivery, display
   ├── Makefile                       # same as sample_capture_display; links libhbmem and libdrm
   ├── *.o                            # object files left by make
   └── sample_capture_gdc_display     # executable produced by make
── res
   └── gdc
       └── sc233hgs_1920x1080.bin     # bundled mesh: <sensor driver>_<width>x<height>.bin
```

## Build

Run `make` in the source directory to build the sample:

```shell
cd /app/multimedia_samples_v4l2/sample_capture_gdc_display
make
```

## Running

### Preparations before running

#### Verified environment

The node numbers and run output on this page come from the environment below; the overall description of the hardware connection, scenes and node numbers is in [Sample running environment](./overview.md#sample-running-environment).

Before the verification run, the following scripts were executed in turn as root under `/app/multimedia_samples_v4l2`. When using a KANKAN camera module for the first time, first run `sh script/install_dtb_overlay.sh` so that U-Boot loads the camera dtbo of this board (no change is made if it is already configured; the board reboots automatically after a change). For what each script does, see [Board-side configuration scripts](./overview.md#board-side-configuration-scripts); for the manual steps, see [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).

```shell
cd /app/multimedia_samples_v4l2
sh script/switch_hbn_to_v4l2.sh                         # Unload the HBN drivers, load the V4L2 drivers and start isp_service
sh script/install_sensor_sc233hgs_isx031_og05d1s.sh     # Load the deserializer, serializers and sensor drivers of the KANKAN modules
sh script/scene_preset.sh gdc_enable                    # Load scene table T2, which includes GDC
sh script/desktop.sh stop                               # Release the DRM master; run sh script/desktop.sh start after the run to restore the desktop
```

#### Changing the environment

- Wire the cameras according to your own setup: the mapping between the GMSL deserializer ports and the MIPI interfaces, and how the sensor modules are connected, are described in [Hardware usage guide](./overview.md#hardware-usage-guide).
- Switch to V4L2 mode: the steps to unload the HBN drivers, load the V4L2 drivers and start `isp_service` are in [Switching to V4L2 Mode](../multimedia_api/mode_switch.md).
### Scene table must include a GDC entity

A video node forwards extended controls only to the subdevice directly connected upstream, so the scene table must end the camera link with a GDC entity: `cim -> isp -> gdc -> video` for a RAW sensor and `cim -> gdc -> video` for a YUV sensor. Use the script to switch to the built-in scene table with GDC (the T2 table of `scene_preset.sh` on RDK S100):

```shell
sh /app/multimedia_samples_v4l2/script/scene_preset.sh gdc_enable
```

When the scene table has no GDC entity, the program fails while opening the capture node with the message `the scene must route the camera through a GDC entity`; `scene_preset.sh gdc` in the message corresponds to the script argument `gdc_enable`.

### Preparing the mesh file

| Sensor | Node frame size | Mesh file |
| --- | --- | --- |
| sc233hgs | 1920 x 1080 | Bundled `res/gdc/sc233hgs_1920x1080.bin` |
| Other sensors | Determined by the node | Specify with `--gdc-file`; the file contents must match the node frame size |

The mesh is generated from a JSON configuration by the tool in `/app/multimedia_samples/sample_gdc/2-generate_bin/` shipped with the image: run `make` in that directory to build `generate_bin`, then run `./generate_bin -c <config>.json -o <output>.bin`; set both `inputRes` and `outputRes` in the JSON to the node frame size. `gdc_bin_custom_config.json` in the same directory is a configuration example. This verification covered only the bundled sc233hgs mesh.

### Other requirements

A monitor connected to HDMI, the DRM master released and the camera link ready, the same as the prerequisites in [sample_capture_display User Guide](./sample_v4l2_drm.md). `--no-display` mode neither claims the DRM master nor needs a monitor.

### Running the sample

```shell
cd /app/multimedia_samples_v4l2/sample_capture_gdc_display
./sample_capture_gdc_display -d 0                              # mesh selected automatically, with display
./sample_capture_gdc_display -d 0 -m 1280x720                  # specify the display mode, CPU scaling
./sample_capture_gdc_display -d 6 --gdc-file /path/to/mesh.bin # specify the mesh
./sample_capture_gdc_display -d 0 --no-display --save /tmp/frame.nv12   # capture only, save one frame every 30 seconds as frame_<n>.nv12
./sample_capture_gdc_display -l                                # list the display modes
```

### Options

| Option | Meaning |
| --- | --- |
| `-d N` | Number of the capture node `/dev/videoN`; the first capture node is used when omitted |
| `-m WxH` | Display mode; must be among the resolutions listed by `-l`. Defaults to the preferred mode of the monitor's EDID (Extended Display Identification Data) |
| `--gdc-file BIN` | Mesh used instead of the automatically selected one; its size must match the node frame size |
| `--no-display` | Capture without display; does not claim the DRM master |
| `--save FILE` | Every 30 seconds, save the current frame as raw NV12 with the sequence number inserted before the extension (FILE_1, FILE_2, ...; Y plane followed by the UV plane, stride padding preserved) |
| `-l` | List the display modes and exit |

Exit code: 1 when the mesh is not found or fails to be delivered, the DRM master cannot be acquired, the mode is not in the EDID list or no frame is captured; otherwise 0.

### Expected output

RDK S100 connected to a 1080p monitor, sc233hgs module (1920 x 1080 @ 30 fps). In the `gdc_enable` scene the link is `cim4-0 -> isp1-5 -> gdc0-1 -> /dev/video0`; stopped with Ctrl-C after 10 s (run recorded on 2026-12-16, when the directory was named `/app/multimedia_v4l2`; it is now `/app/multimedia_samples_v4l2`, so the mesh path is now `/app/multimedia_samples_v4l2/sample_capture_gdc_display/../res/gdc/sc233hgs_1920x1080.bin`):

```shell
/dev/video0: GDC mesh /app/multimedia_v4l2/res/gdc/sc233hgs_1920x1080.bin (1920x1080 in, 1920x1080 out)
/dev/video0: NV12 1920x1080 stride=1920 size=3110400 bufs=4 phys=0x406980000 sensor=sc233hgs
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
fps=30.0, 222 frames captured, 222 presented, 0 failures
```

- The `GDC mesh` line gives the selected mesh and its input and output sizes, both equal to the node frame size; `sensor=` is the sensor driver name identified from the media topology.
- The camera size matches the display mode, there is no `scaling` line, and the zero-copy path is taken.
- The last line gives the frame rate of the most recent second, the cumulative number of captured frames, the number of frames presented successfully and the number of failures.

With `-m 1280x720` the CPU scaling path is taken:

```shell
DRM display initialized ok: connector 161, crtc 31, plane 35, 1280x720
scaling 1920x1080 -> 1280x720 on the CPU, 3 output buffers
fps=30.0, 130 frames captured, 130 presented, 0 failures
```

`--no-display --save /tmp/frame.nv12` only captures; every 30 seconds it writes the current frame to `/tmp/frame_1.nv12`, `/tmp/frame_2.nv12`, ...; the first image appears about 30 seconds after the first frame and the second about 60 seconds after, and no presentation statistics are printed on exit. Output after about 65 seconds (observed on 2026-12-25; a 70-second test produces the same first two images):

```shell
saved /tmp/frame_1.nv12: NV12 1920x1080 stride 1920, 3110400 bytes
saved /tmp/frame_2.nv12: NV12 1920x1080 stride 1920, 3110400 bytes
fps=30.0, 1921 frames captured
```

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `cannot read GDC mesh .../<driver>_<width>x<height>.bin: No such file or directory` | `res/gdc/` has no mesh for this sensor and resolution (the repository ships only the sc233hgs 1080p one) | Generate the mesh as described in the prerequisites and pass it with `--gdc-file`, or place the file in `res/gdc/` following the naming rule |
| `no sensor found in the media graph; pass --gdc-file` | No sensor entity found in the media topology | Pass the mesh with `--gdc-file` |
| `the scene must route the camera through a GDC entity` | The current scene table has no GDC entity, so the mesh cannot be delivered | Run `sh script/scene_preset.sh gdc_enable` and retry |
| Display-related errors and picture problems | Same as the display sample | See Troubleshooting in [sample_capture_display User Guide](./sample_v4l2_drm.md) |
