---
sidebar_position: 1
title: "Example Code Introduction"
description: "V4L2 sample code overview: directory layout, running environment, build and run instructions, and troubleshooting"
---

# Example Code Introduction

This chapter introduces the multimedia sample code based on the V4L2 interface on the computing platform, covering typical pipelines such as frame capture, metadata reading, encoding, display, BPU inference, GDC correction and multi-channel stitching. The samples share one capture wrapper, `common/v4l2_video_capture.c`, and demonstrate how the two buffer allocation modes, driver allocation (mmap) and hbmem allocation, are used in zero-copy pipelines. Users can run these samples for quick functional evaluation, and the implementation code serves as a reference for getting started quickly and developing applications that fit their own needs.

Using the samples provided in this chapter, users will be able to:

- Understand the basic usage of V4L2 capture nodes, buffer allocation modes and zero-copy pipelines.
- Learn to combine capture with modules such as encoding, display, BPU inference, GDC and STITCH to solve real problems.
- Quickly master how to build and use the sample code, saving development time.

## Source directory layout

The source code of all samples is stored on the device under `/app/multimedia_samples_v4l2`.

The source directory layout is shown below; directories are named by function and scenario.

```text
.
├── Makefile                            # Top-level Makefile; make builds all samples in turn
├── Makefile.in                         # Common build parameters: common header paths and board-side dependency directories
├── common                              # Common code: v4l2_video_capture capture wrapper, v4l2_meta_capture metadata reading,
│                                       # drm_display DRM display, resize CPU scaling, bpu_mobilenetv2 inference
├── res
│   └── gdc                             # GDC mesh files, named <sensor driver name>_<width>x<height>.bin
├── sample_capture                      # Minimal capture sample: interactive frame grabbing and saving to disk
├── sample_capture_bpu                  # Capture into BPU inference (MobileNetV2 classification)
├── sample_capture_display              # Capture into DRM display, with CPU scaling when resolutions do not match
├── sample_capture_encode               # Capture into VPU encoding (H.264/H.265/JPEG, MediaCodec zero-copy)
├── sample_capture_gdc_display          # Capture corrected by GDC and then displayed through DRM
├── sample_capture_metadata             # Capture and read hardware timestamps from the paired meta node
├── sample_ffmpeg                       # ffmpeg capture into wave5 hardware encoding (v4l2m2m)
├── sample_gstreamer                    # GStreamer capture into wave5 hardware encoding (v4l2m2m)
├── sample_multi_capture_stitch_display # Multi-channel capture stitched by HBN STITCH and then displayed through DRM
└── script                              # Board-side configuration scripts, not sample programs
```

### Sample description pages

For the parameters and expected output of each sample, see the corresponding page:

| Sample directory | Description page |
| --- | --- |
| `sample_capture` | [sample_capture User Guide](./sample_v4l2_capture.md) |
| `sample_capture_bpu` | [sample_capture_bpu User Guide](./sample_v4l2_bpu.md) |
| `sample_capture_display` | [sample_capture_display User Guide](./sample_v4l2_drm.md) |
| `sample_capture_encode` | [sample_capture_encode User Guide](./sample_v4l2_encode.md) |
| `sample_capture_gdc_display` | [sample_capture_gdc_display User Guide](./sample_v4l2_gdc_bpu_drm.md) |
| `sample_capture_metadata` | [sample_capture_metadata User Guide](./sample_v4l2_meta_ts.md) |
| `sample_ffmpeg` | [sample_ffmpeg User Guide](./sample_ffmpeg.md): ffmpeg capture into wave5 hardware encoding (v4l2m2m) |
| `sample_gstreamer` | [sample_gstreamer User Guide](./sample_gstreamer.md): GStreamer capture into wave5 hardware encoding (v4l2m2m) |
| `sample_multi_capture_stitch_display` | [sample_multi_capture_stitch_display User Guide](./sample_v4l2_stitch_drm.md) |

### Board-side configuration scripts

The `script/` directory does not contain sample programs; it holds the board-side scripts that prepare the camera link and the running environment before the samples are run. For the manual steps, see [Switching to V4L2 Mode](../multimedia_api/mode_switch.md). Each script must be run as root on the board (except `desktop.sh status`):

| Script | Purpose |
| --- | --- |
| `switch_hbn_to_v4l2.sh` | Unloads the HBN camera driver, loads the V4L2 driver set and starts `isp_service`; does not load `vid_v4l2`, so `switch_scene.sh` must be run afterwards to select a scene |
| `install_dtb_overlay.sh` | Makes U-Boot load the camera dtbo of this board through `/boot/config.txt`; a reboot is required after the change; does nothing if the dtbo is already configured |
| `install_sensor_sc233hgs_isx031_og05d1s.sh` | Loads the V4L2 sensor drivers for the KANKAN camera modules (max96712 deserializer, serializers and sc233hgs / isx031 / og05d1s sensors); run after `switch_hbn_to_v4l2.sh` and before `switch_scene.sh` |
| `switch_scene.sh` | (Re)loads `vid_v4l2` according to a scene table: `-s <scene number>` selects a built-in scene table, `-t <link table>` specifies a custom link table; also starts `isp_service` if it is not running |
| `scene_preset.sh` | Applies a built-in scene table through `switch_scene.sh`; the argument is `gdc_enable` or `gdc_disable` (default), and the scene table is selected automatically by platform |
| `switch_codec_api.sh` | Switches the VPU driver mode: `mediacodec` (vendor VPU + MediaCodec) or `v4l2m2m` (wave5, for ffmpeg / gstreamer hardware encoding and decoding); modifies the device tree node status, so a reboot is required; in `v4l2m2m` mode run `modprobe wave5` once after the reboot |
| `desktop.sh` | Starts or stops the graphical desktop to release or restore the DRM master: `start`, `stop`, `status` |

## Sample running environment

- Samples are planned around scenes: the pipeline is connected differently in each scene.
- Each sample page states the environment it was verified in under "Verified environment" and how to change that environment under "Changing the environment".
- The connection topology is specified through module parameters when the `vid_v4l2` driver is loaded: `scene=<number>` selects a built-in scene table, `scene_table=<link table>` specifies a custom link table, and `script/switch_scene.sh` is a wrapper around these two parameters.
- A scene table is designed around the sensor actually attached; when the same sample is used with a different sensor or link table, both the number of capture nodes and their output formats change.
- The results of each sample are therefore verified against the hardware connection and scene settings described below. After changing the hardware or scene, re-identify the nodes with `cat /sys/class/video4linux/videoN/name` first.

### Hardware connection

Sensors are connected to the MIPI interfaces as listed below; RDK S100 uses MIPI4 by default and RDK S600 uses MIPI0 by default:

| Link | Sensor module | Lens count | Output format |
| --- | --- | --- | --- |
| link0 | kankan-sc233hgs | Mono | RAW12 |
| link1 | kankan-isx031 | Mono | YUV422 |
| link2 | kankan-og05d1s | Stereo | RAW12 |

On RDK S100, link0 to link2 correspond to `cim4-0`, `cim4-1`, `cim4-2` and `cim4-3` in turn; on RDK S600 the corresponding CIM numbers are `cim0-1` to `cim0-4`.

### Scene selection

The scenes used to verify each sample are listed below; the commands are run as root on the board under `/app/multimedia_samples_v4l2`. The verification environment is an RDK S100 development board (`S100_RDK_V1P1`, kernel `6.1.158-rt58-DR-5.3.0`), and the output of the display samples was taken from runs with a 1080p monitor connected:

| Sample | Scene description | Scene command |
| --- | --- | --- |
| `sample_capture` | Built-in scene table 0: CIM outputs directly to `video`, bypassing ISP and GDC; the node outputs the sensor's raw format | `sh script/switch_scene.sh -s 0` |
| `sample_capture_gdc_display` | Each channel goes through GDC to `video`: RAW sensors pass through ISP first and then GDC, YUV422 sensors enter GDC directly | `sh script/scene_preset.sh gdc_enable` |
| Other samples | Each channel bypasses GDC: RAW sensors output NV12 through ISP, YUV422 sensors are output directly to `video` by CIM | `sh script/scene_preset.sh gdc_disable` |

The two commands in the table are run by the following two scripts respectively:

- `switch_scene.sh`: reloads `vid_v4l2` according to `-s <number>` or `-t <link table>`. If `vid_v4l2` is already loaded, it runs `rmmod` first, because running `modprobe` on an already-loaded module has no effect and the old scene would remain; it then runs `modprobe vid_v4l2 scene=<number>` or `modprobe vid_v4l2 scene_table=<link table>`; after loading, if `isp_service` is not running, it starts it with `nohup`. `isp_service` handles the 3A (AE / AWB) of each ISP in the scene; without this service, the ISP passes RAW through with frozen sensor parameters.
- `scene_preset.sh`: selects a built-in link table according to the argument `gdc_enable` or `gdc_disable` (default `gdc_disable`), reads `/sys/class/boardinfo/soc_gen` to identify the platform — `s100` selects T1 (gdc_disable) or T2 (gdc_enable), `super` selects T3 (gdc_disable) or T4 (gdc_enable) — and then calls `switch_scene.sh -t <link table>`, which performs the unload, load and `isp_service` start described above.

Scene table 0 provides 6 `video` nodes on RDK S100: `cim0-0`, `cim1-0` and `cim4-0` to `cim4-3`; on this hardware only the four `cim4-x` channels have sensors attached. The link tables T1 to T4 are listed in the comments of `scene_preset.sh`.

## Usage guide

### Hardware usage guide

The V4L2 samples and the HBN samples use the same camera hardware: GMSL cameras are connected to the MIPI interfaces through deserializers. For the deserializer ports and MIPI host numbers of S100 and S600, see [Hardware usage guide of the HBN Example Code Introduction](../../multimedia_development/multimedia_sample/overview.md#hardware-usage-guide).

V4L2 samples select the capture node with `-d`: most samples take the node number `N` (for `/dev/videoN`), while `sample_capture_metadata` takes the device path (for example `-d /dev/video4`). The mapping from nodes to physical cameras is decided by the scene table currently loaded; confirm the node identity with `cat /sys/class/video4linux/videoN/name` before running.

### Software usage guide

All sample programs and the resource files they depend on are installed by default under `/app/multimedia_samples_v4l2` on the development board; users can log in to the board and use the samples directly. For example, to use the sample_capture sample:

```text
#1. Enter the source directory
cd /app/multimedia_samples_v4l2/sample_capture

#2. Build the program
make

#3. Run sample_capture to print its help information

./sample_capture
usage: sample_capture -d N [-s 0|1] [-m 0|1]
  -d N   video node /dev/videoN (required)
  -s     1 save the grabbed frames to files (default), 0 grab without saving
  -m     0 driver-allocated MMAP buffers (default), 1 userspace hbmem buffers
  commands: g grab one frame, l grab 12 frames, h help, q quit
```

The other samples are used in the same way; see the corresponding page for the parameters of each sample.

Complete the following preparations before running the samples:

- Camera link: confirm that the V4L2 drivers are loaded, a scene table is selected and `isp_service` is running; for the manual steps, see [Switching to V4L2 Mode](../multimedia_api/mode_switch.md). With KANKAN camera modules, you can also run `switch_hbn_to_v4l2.sh`, `install_dtb_overlay.sh` (skip if the dtbo is already configured; a reboot is required after a change), `install_sensor_sc233hgs_isx031_og05d1s.sh`, and `switch_scene.sh` or `scene_preset.sh` under `script/` in turn; for the scene command of each sample, see [Scene selection](#scene-selection).
- Buffer allocation: `sample_capture` defaults to `-m 0`, the driver allocation (mmap) mode; `-m 1` switches to hbmem allocation with dmabuf import. Both run under the default `mops=ion` setting; for the differences, see [Buffer Management and Zero-Copy](../multimedia_api/buffer.md).
- DRM display: `sample_capture_display`, `sample_capture_gdc_display` and `sample_multi_capture_stitch_display` need the DRM master held by the desktop to be released before running; run `sh /app/multimedia_samples_v4l2/script/desktop.sh stop`, and run `desktop.sh start` after the run to restore the desktop.

## Development guide

### Build method

The sample code in this module has the following dependencies:

1. The common build parameters are centralized in `/app/multimedia_samples_v4l2/Makefile.in`; the Makefile in each sample directory includes it with `include ../Makefile.in` and then appends its own source files, header paths and libraries:

```text
CFLAGS = -Wall -O2
CXXFLAGS = -Wall -O2 -std=c++17 -fopenmp

INCS += -I $(V4L2_SAMPLES_DIR)/common
INCS += -I $(CDEMO_BPU_UTILS)/inc
INCS += -I $(YOLOV5X_DIR)/inc
INCS += -I $(VENDOR_DRM)
```

2. Code already present on the board is referenced by path and not copied with the samples: the BPU utility headers `/app/cdev_demo/bpu/utils/`, the YOLOv5x header directory (the path differs between the S100 and S600 images; `Makefile.in` picks the first directory that exists) and the DRM display library `/app/multimedia_samples/sample_pipeline/common/` (still referenced by `sample_multi_capture_stitch_display`).
3. Board libraries: the hobot libraries are under `/usr/hobot/lib` (`-lhbmem`, `-ldnn`, `-lhbucp`, `-lmultimedia`, `-lalog`, `-lvpf`, `-lvio`, `-lspcdev`, linked by each sample as needed), and the system libraries libdrm, cjson, GStreamer 1.0 and FFmpeg (libavformat, libavcodec, libavdevice, libavutil, brought in through `pkg-config`).
4. `sample_capture_bpu` reads `/sys/class/boardinfo/soc_name` at build time to select the model path for the SoC; the build fails when this value is empty, so it must be built on the board.

- **Building all samples**

	Run `make` under `/app/multimedia_samples_v4l2`; the top-level Makefile builds all samples in turn, and `make clean` removes all build artifacts.

- **Building a single sample**

1. Log in to the device.
2. Enter the directory of the sample under `/app/multimedia_samples_v4l2/` to develop and build it individually. For example, to build the `sample_capture` sample alone:

	```text
	cd /app/multimedia_samples_v4l2/sample_capture
	make
	```
3. The executable produced by the build is in the current directory and can be run directly:

	```text
	ls
	Makefile  sample_capture  sample_capture.c
	```

## Troubleshooting

### Build failure

**Cause**: headers are missing on the board or library versions do not match; `sample_capture_bpu` cannot read `/sys/class/boardinfo/soc_name` when built in a non-board environment.

**Solution**: confirm that the image is 5.3.0, run `make clean` on the board and retry.

### Capture node streaming failure

**Cause**: the sample reports `STREAMON: Remote I/O error`; the camera link of that channel is not up, commonly because the sensor driver is not bound or the GMSL serializer does not respond.

**Solution**: reproduce with `v4l2-ctl -d /dev/videoN --stream-mmap --stream-count=3`, check the `s_stream` log of the sensor in `dmesg`, reload the sensor driver following [Switching to V4L2 Mode](../multimedia_api/mode_switch.md) and check the hardware connection.

### Encoder not found in sample_ffmpeg and sample_gstreamer

**Cause**: the device tree is in `mediacodec` mode, or `modprobe wave5` was not run after switching to `v4l2m2m` and rebooting, so the `wave5` node does not exist. Both programs exit with an error directly when there is no `wave5` node; they do not fall back to software encoding.

**Solution**: run `sh script/switch_codec_api.sh v4l2m2m` and reboot; after the reboot run `modprobe wave5` and confirm the node with `v4l2-ctl --list-devices | grep -A1 wave5` (in `mediacodec` mode `modprobe wave5` also loads successfully but creates no node, so do not rely on `lsmod`). For details, see [sample_ffmpeg User Guide](./sample_ffmpeg.md) and [sample_gstreamer User Guide](./sample_gstreamer.md).

### sample_capture_gdc_display reports mesh not found or installation failure

**Cause**: the current scene table does not route the camera through the GDC entity, or there is no `<driver name>_<width>x<height>.bin` file under `res/gdc/` matching the sensor driver name and resolution (the repository ships only `sc233hgs_1920x1080.bin`).

**Solution**: run `sh script/scene_preset.sh gdc_enable` to switch to a scene table that includes GDC; check the file names under `res/gdc/`, or specify the mesh file with `--gdc-file`.

### No output from the stitching sample

**Cause**: one of the capture channels produces no frames.

**Solution**: verify each node single-channel with `sample_capture` before running them in combination.

### Camera node numbers differ from the documented examples

**Cause**: node numbers change with the video devices present in the system and the driver load order. In `v4l2m2m` mode `wave5` takes two numbers: when it is loaded before `vid_v4l2` it takes the first two and all camera nodes shift accordingly; when it is loaded afterwards it is numbered after the camera nodes.

**Solution**: confirm the node identity from the output of `cat /sys/class/video4linux/videoN/name` before passing it to `-d`.

### DRM display sample initialization failure

**Cause**: the desktop environment holds the DRM master, so the sample cannot take over the display; or no monitor is connected to HDMI and the sample reports `No connected HDMI connector found`.

**Solution**: run `sh /app/multimedia_samples_v4l2/script/desktop.sh stop` to release it, and run `desktop.sh start` after the run to restore the desktop (`toggle_desktop.sh`, mentioned in the error text, is the old script name); for monitor problems, check that `cat /sys/class/drm/card0-HDMI-A-1/status` reports `connected`.
