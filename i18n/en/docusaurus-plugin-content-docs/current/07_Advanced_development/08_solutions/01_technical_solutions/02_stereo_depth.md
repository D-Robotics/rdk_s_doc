---
sidebar_position: 2
title: "Stereo Depth"
description: "Uses the RDK S100 three-process sample to explain stereo ranging, camera connection and calibration, BPU model selection, and how to view real-time depth and point clouds in a browser, and describes the adaptation boundary for S600."
toc_max_heading_level: 4
---

# Stereo Depth

## Overview

A stereo camera captures the same scene from two positions. The distance between the two lenses is called the **baseline**; the horizontal position difference of the same object in the left and right images is called **disparity**, calculated as the left image x-coordinate minus the right image x-coordinate (`d = xL − xR`); the closer the object is to the camera, the larger the positive disparity usually is. The stereo depth sample uses disparity to estimate object depth, requiring neither inertial measurement unit (IMU) data nor actively projected ranging beams. The browser can display the left and right camera images, a depth map colored by distance, and a 3D point cloud viewed from different angles.

The verified baseline is RDK S100, 5.3.0 image, the [KK 5MP stereo module](../../06_multimedia_development/01_multimedia_api/sensor_bringup/03_bringup/02_hbn/02_serdes/03_max_stereo_camera.md), and the S100 version of the StereoNet V2.4 model; the commands, performance data, and acceptance conclusions in this document all come from this combination. S600 uses different models and camera configurations, requiring the 416×640 model and 640×416 remap tables; these results cannot be applied directly to S600.

## Solution Details

What the stereo module delivers to the board is not distance, but two image paths of the same scene. Hardware determines from which two positions and at what cadence images are captured; software pairs the left and right images, compares the position of the same object in the two images, and converts the position difference into depth.

### 2.1 Hardware Solution

#### 2.1.1 Connecting the SerDes Stereo Camera Module to the Development Board

This solution uses the KK 5MP SerDes stereo camera module. The left and right OG05D1S sensors share one MAX9295D serializer inside the module. When connecting to RDK S100 or RDK S600, connect the module via one matching coaxial cable to the **GMSL interface** of the corresponding camera expansion board; no separate wiring is required for the left and right cameras.

![SerDes stereo connection: the two sensors in the module are serialized by MAX9295D, connected via one GMSL2 coaxial cable to the expansion board's MAX96712, then enter the board video input via MIPI CSI-2](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-serdes-connection.svg)

SerDes refers to the paired serializer and deserializer: the MAX9295D on the module side sends the two image paths onto the same GMSL2 link, the MAX96712 deserializer on the expansion board receives the images, and sends them through MIPI CSI-2 to the board's video input module (VIN). The left and right images use different virtual channels, so the board can distinguish left and right on the same link.

Before wiring, check the interface diagram for the actual expansion board: [S100 camera expansion board](../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/01_rdk_camera_expansion_board.md), [S100 12-channel camera expansion board](../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/02_rdk_camera_expansion_board_12l.md), or [S600 camera expansion board](../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/03_rdk_s600_camera_expansion_board.md). The schematic only describes signal connections and does not represent the actual port layout; the GMSL interface locations differ among the three expansion boards, so refer to the corresponding manual.

#### 2.1.2 LPWM-Based Stereo Frame Synchronization

When capturing moving objects, if one camera captures later, the object's own motion also appears as a position difference. To make the two sensors capture at the same cadence, in addition to sending images from the module to the board, it is also necessary to **send a trigger signal from the board to the module**. The figure below uses the same layout as the connection diagram in 2.1.1 and shows only the trigger path in the opposite direction: the S100 LPWM channel outputs pulses, which enter the expansion board's MAX96712 through board-level wiring, then travel along the same coaxial cable to the module's MAX9295D, and the serializer distributes them to the frame synchronization inputs (FSIN) of the two sensors.

![Trigger path: same layout as the figure above; LPWM reaches the FSIN of the two sensors via board-level wiring, the deserializer, coaxial cable, and serializer](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-trigger-sync.svg)

Triggering and images share one coaxial cable: images go from the module to the board, and trigger pulses go in the opposite direction to the module, where the serializer distributes them to the two sensors. For the sample's trigger parameters and verification method, see [Dual-Channel Image Capture and Preprocessing](#222-acquisition-process-dual-channel-image-capture-and-preprocessing).

### 2.2 Software Solution

After the camera is connected to the S100, the software first captures the left and right images, applies epipolar rectification and frame pairing, and obtains a pair of images that can be fed to the model. The on-board neural network accelerator (BPU) runs StereoNet; the software recovers disparity from the model output and then converts it into depth using camera calibration parameters. Users can view depth pseudo-color maps and 3D point clouds in a browser, and can also query the depth of a specific pixel.

#### 2.2.1 Overall Software Architecture and Data Flow

This sample consists of three independent processes: acquisition, inference, and rendering. The acquisition process provides data to the other two processes simultaneously: inference needs the left and right images to estimate disparity, while rendering needs not only disparity but also camera parameters to convert depth and the left image to color the point cloud.

![Three-process architecture: acquisition provides image pairs to inference and images plus parameters to rendering; inference provides floating-point disparity to rendering](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-process-arch.svg)

| Handoff | Content Transmitted | Downstream Use |
|---|---|---|
| Acquisition → Inference | Rectified, paired left and right images | Compare the same point's position in the two images to estimate disparity |
| Inference → Rendering | Floating-point disparity map, in pixels | Combine with focal length and baseline to convert to depth |
| Acquisition → Rendering | Left and right camera images, rectified intrinsics and baseline | Display camera images, compute 3D coordinates, color the point cloud |

Images and disparity are stored in the hbmem shared memory pool. For each published frame, the writer sends a frame reference via ZeroMQ (ZMQ) to tell downstream which pool and slot to read from, rather than putting pixels into the message. Shared memory avoids repeatedly transmitting whole frames through messages, but it is not zero-copy throughout: copies still occur when acquisition writes to the shared pool, inference fills the BPU input tensors, and rendering reads into local buffers.

<details>
<summary>Interface quick reference: shared memory pools, message channels, and reader/writer processes</summary>

| Data | Writer | Reader | Transfer Method |
|---|---|---|---|
| Left and right NV12 images | Acquisition | Inference, Rendering | Pixels are stored in pools 0 and 1; `left` and `right` channels send frame references |
| Floating-point disparity map | Inference | Rendering | Disparity is stored in pool 2; `disp` channel sends frame references |
| Pool descriptions, rectified intrinsics, and baseline | Acquisition, Inference | Subscribing processes | `cam_meta` publishes camera pool descriptions and parameters, `stn_meta` publishes disparity pool descriptions; period is about 1 second |

</details>

#### 2.2.2 Acquisition Process: Dual-Channel Image Capture and Preprocessing

**Dual-channel capture.** `cam_app` is the acquisition program; the S100 build artifact is used here. It configures video input (VIN), image signal processor (ISP), denoising module (YNR), and pyramid module (PYM) for the left and right eyes respectively, and takes one full-resolution NV12 frame (luma Y and interleaved chroma UV) from each of the two PYM outputs.

**Epipolar rectification.** Due to lens distortion and mounting angle, the same point may not fall on the same row in the raw left and right images. The acquisition process resamples on the CPU according to each eye's calibration remap table, generating images 640 pixels wide and 352 pixels high at the same time as rectification. After rectification, the model can search for corresponding points along the same row. This sample does not use the on-board GDC (geometric distortion correction) hardware module.

**Frame pairing.** Hardware triggering determines when images are captured, but left and right frames enter their respective buffer queues separately. The acquisition process selects a pair of frames whose timestamp difference is within tolerance based on `info.timestamps` in the PYM frame info; it does not use the trigger time field `trig_tv`, nor does it require the raw frame numbers of the two sensors to be equal. It writes the selected left and right frames to their respective shared memory pools and publishes frame references with the same sequence number; downstream reads a pair of rectified, paired 640×352 NV12 images accordingly. This timestamp is when the frame enters the software pipeline, not the sensor's physical exposure time; when fusing with other sensors, a common clock should be established separately.

<details>
<summary>Trigger configuration and synchronization verification</summary>

Trigger parameters are provided by the module's sensor configuration: `config_index` sets `B_TRIG_SHUTTER_SYNC`, and `period=33333` microseconds corresponds to about 30 Hz. **The packaged configuration currently uses `trigger_mode=0` (LPWM uses a software timer), and long-term operation causes one side to stop streaming**; for continuous capture, under `cam/sensor/og05d1sstd/`, change `trigger_mode` in both the left and right configurations to `1` (hardware trigger) and rebuild `cam_app`. When changing modules, follow the vendor's configuration.

Whether triggering is aligned can be checked separately. The camera interface manager (CIM) records each frame's `trig_tv`, i.e., the trigger time. A 25-second sampling run under the `trigger_mode=1` configuration, matched by nearest trigger time, gave 0 ms for both the median and 95th percentile of the left-right difference. This result compares **trigger records**, not an oscilloscope measurement of the actual exposure start, and does not indicate that the two exposure durations or gains are the same.

</details>

#### 2.2.3 Inference Process: BPU Inference and Disparity Recovery

After `stereonet_app` receives the left and right frame references, it first checks the sequence numbers, then reads the corresponding image pair from shared memory. It fills the Y and UV planes of each image into the model's input tensors respectively, and runs the S100 version of StereoNet V2.4 on the BPU.

The BPU outputs candidate disparities and their weights. The inference process fuses them on the CPU into a 640×352 floating-point disparity map, writes it to the disparity pool, and publishes a frame reference. **The output unit of the inference process is pixels, not millimeters.** For example, a valid point with disparity 20 means the same point differs by 20 pixels in horizontal coordinate between the rectified left and right images.

<details>
<summary>Input/output tensors and disparity recovery formula of the S100 version of StereoNet V2.4</summary>

In this sample, each input image is 640 pixels wide and 352 pixels high. The table below lists the tensor dimensions in the model's actual order.

| Tensor | Shape | Content |
|---|---|---|
| One Y input for each of left and right | `1×352×640×1`, U8 | Luma plane |
| One UV input for each of left and right | `1×176×320×2`, U8 | Interleaved chroma plane; filled into tensors separately from Y |
| `disp`, `spx` | `1×9×352×640` each, S32 and S16 respectively | Nine candidate disparities and corresponding fusion weights |
| `initdisp`, `initspx` | `1×9×352×640` each, S32 and S16 respectively | Optional uncertainty filtering; disabled by default in the sample |

For this version of the model, the inference process restores values according to each tensor's quantization parameters, then performs multiply-add over the nine disparity and weight groups of the same pixel. Both have the same spatial size, so no interpolation is required. For other versions, check the tensor count, dimensions, and types first; do not reuse the post-processing based only on the model filename.

```text
D(u,v) = Σ(i=0..8) disp[i](u,v) × spx[i](u,v)
```

</details>

#### 2.2.4 Rendering Process: Depth Conversion, Display, and Usage

`render_app` reads the floating-point disparity map according to the frame reference published by the inference process. It also obtains rectified camera parameters and left and right images from the acquisition process: the parameters are used to convert disparity into depth, and the camera images are used for web display and point cloud coloring. In the figure below, the two processes hand off the disparity map, and calibration parameters participate in the conversion on the rendering side.

![Handoff between inference and rendering processes: stereonet_app publishes the floating-point disparity map (pixels), and render_app combines the rectified focal length and baseline to generate the depth map (millimeters)](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-depth-pipeline.svg)

**Depth conversion.** For each valid pixel, the rendering process uses the rectified focal length `fx` (pixels), baseline `B_m` (meters), and disparity offset `doffs` (pixels) to convert disparity `D` (pixels) into depth `Z_mm` (millimeters) along the camera optical axis:

```text
Z_mm = 1000 × fx × B_m / (D + doffs)
```

Continuing the example from the previous section: when `fx=212.26`, `B_m=0.05999`, `doffs=0`, a disparity of 20 pixels corresponds to about **637 millimeters** of depth. Non-positive disparity corresponds to depth 0, indicating that the pixel has no valid depth. After obtaining the depth map, the rendering process provides the following three uses:

- **Observe near/far distribution.** The rendering process maps near and far to pseudo-color, encodes the pseudo-color map and left and right camera images as JPEG, and sends them to the browser over WebSocket. Users can compare them with the camera images to identify foreground, background, and object edges in the depth map.
- **Query pixel depth.** When the mouse hovers over the depth map, the browser queries the rendering process for the depth at that position in the most recent frame, displayed in meters. The reading comes from the millimeter depth cache, not inferred from the pseudo-color map colors.
- **Use the 3D point cloud.** For a valid pixel `(u,v)`, the rendering process first converts depth to meters (`Z = Z_mm / 1000`), then computes `X=(u−cx)×Z/fx` and `Y=(v−cy)×Z/fy` using the rectified focal length and principal point. Combined with the color at the corresponding position in the left image, colored 3D points can be generated and sent to the browser.

If a downstream application needs a **full millimeter depth map**, it should distinguish internal data from external interfaces: this version generates and caches the depth map inside the rendering process and has no standalone full depth map publishing endpoint. Downstream can read the published floating-point disparity and camera parameters and convert them itself, or add a publishing interface for the depth map.

## Using the Sample Program

The stereo depth sample is located at **`/app/stereonet_depth/` on the S100 board**, and the startup entry is **`run_all.sh`** in that directory. The following uses the 5.3.0 verified image and the KK 5MP stereo module as an example. When using the deployed matching programs, models, and remap tables, no build or recalibration is required; S600 has not been verified end to end following the procedure in this section.

### 1. Program Location and Directory Structure

```text
/app/stereonet_depth/              # Example working directory (models and calibration tables are shipped in model/)
├── Makefile                      # Build entry point (PLATFORM is passed on the command line)
├── run_all.sh                    # Start the entire example
├── stop_all.sh                   # Stop the example
├── cam/  stereonet/  render/     # Source code for the three processes
│   └── render/web_viewer/web/index.html  # Web resources paired with render_app
├── ipc/  proto/  third_party/    # Common communication code and third-party dependencies
├── tools/                        # Scripts for offline inference, subscription debugging, and calibration table generation
├── model/                        # Models and calibration tables read at runtime
│   ├── dstereo_s100_320_640_352_v2.4.hbm    # S100 model
│   ├── remap_left_640x352.f32               # Left-eye calibration table
│   ├── remap_right_640x352.f32              # Right-eye calibration table
│   └── stereo_model.json                    # Intrinsics and baseline paired with the calibration tables
├── cam_app                       # Build artifact: dual-channel capture (S100 build)
├── stereonet_app                 # Build artifact: BPU inference
└── render_app                    # Build artifact: depth, point cloud, and web service
```

This is the deployment location of the bundled sample, not a pre-installed list of the standard image. If the sample directory is not on the board, first obtain the programs or complete source code, web resources, and matching model and calibration files from the sample provider; downloading only the model cannot run the sample. If you have source code, first build the executables according to [Build](#2-build), then run the startup commands below.

### 2. Build

If you have source code or need to modify the programs yourself, build before running; skip this section when the three executables are already on the board. The source directory is organized by process: `cam/`, `stereonet/`, and `render/` are the source code of the three processes, `ipc/` and `proto/` are communication code shared by all three, and `run_all.sh` and `stop_all.sh` are located in the project root directory.

The board requires a C/C++ toolchain, make, pkg-config, hobot multimedia/camera/BPU development libraries, cJSON, OpenCV 4, ZeroMQ, Eigen3, and Boost.System. The project bundles the nanopb runtime and generated message code, so building does not require installing `protoc`.

**Artifact names do not include platform information.** The three executables are always named `cam_app`, `stereonet_app`, and `render_app`; the same names can appear on both S100 and S600. Platform differences are determined by `PLATFORM`: at build time it controls the default model path, BPU core count and alignment mode, and the acquisition-side default resolution and remap table path, so S100 must be built with `PLATFORM=S100`. The Makefile builds for S600 by default; omitting `PLATFORM` does not report an error, so keep this parameter when building.

```bash
cd /app/stereonet_depth || exit 1
make clean && make PLATFORM=S100 cam_app stereonet_app render_app
```

The `build/` directory is not separated by platform; when switching platforms for building or reusing `build/` copied from another board, you must run `make clean` first, otherwise object files from the other platform will be reused. Running `make` without a target additionally builds the targets under `tools/` (`stereo_offline` and `dump_sub`), which are needed only for debugging.

After a successful build, the three executables are in the current directory. The first line of the build log prints `PLATFORM=S100` or `PLATFORM=S600`; **this is the basis for determining which platform the artifacts belong to**; the filenames are the same and cannot be mixed. The S100 build loads `dstereo_s100_320_640_352_v2.4.hbm` and uses 640×352 remap tables by default, while the S600 build loads the S600 model and uses 640×416 remap tables by default; mixing them causes model incompatibility or incorrect depth results.

Next, confirm that `render/web_viewer/web/index.html` and the model and remap tables under the project's `model/` are in place, then proceed to the startup step. The programs look for these files by default relative to the **project directory** (current working directory), so you must `cd` to the project directory before starting.

### 3. Run the Sample

Confirm that the stereo module is connected to the **GMSLA** interface (`MIPI_RX4`, `link=0`) of the S100 camera expansion board; if it is not wired yet, connect it while powered off before powering on. The startup script first stops sample processes with the same name. If an instance is already running, open `http://板卡IP:8080/` in a host browser to view the images directly; do not start it again. If it is not running, run the following in a **board terminal**:

```bash
export LD_LIBRARY_PATH="/usr/hobot/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
cd /app/stereonet_depth && bash ./run_all.sh
```

The script first identifies the platform from the board device tree; if it cannot identify it, it prints the device tree's `model` content and exits, without defaulting to any platform. After identification, the script waits about 15 seconds and starts the acquisition, inference, and rendering processes in turn. On normal startup, the terminal lists:

```text
  [ok] cam_app
  [ok] stereonet_app
  [ok] render_app
```

`[ok]` indicates that the process exists. Now open `http://板卡IP:8080/` in a host browser and compare with the real machine display according to [Run Results](#4-run-results). If `[FAIL]` appears or there is no image, first check the corresponding process's error in `/tmp/cam_app.log`, `/tmp/stereonet_app.log`, and `/tmp/render_app.log`. Some verification boards are also equipped with `/app/run_pipeline.sh`, which can be started on the board with `bash /app/run_pipeline.sh`; **choose either one** of the two entry points, do not run them in sequence.

<details>
<summary>First deployment, missing files, or changing modules: camera, model, and calibration parameters</summary>

**Camera configuration.** This S100 sample uses GMSL host `mipi=4` and `link=0`. In the sample configuration table, `sensor=0` is the left eye and `sensor=1` is the right eye; both must be passed at startup, not just one. S600 test wiring once used `mipi=0`, which must not be copied here.

**Model selection.** For the first run, choose `dstereo_s100_320_640_352_v2.4.hbm`; the target architecture is `nash-e`, and the output rectified images must be 640 wide and 352 high. When changing models, check the target board, input size, and tensor layout supported by post-processing at the same time. Accuracy, range, and speed of different versions need to be measured; do not infer them from version numbers. `nash-p` is the S600 target architecture; HBM models of the two platforms cannot be exchanged.

**Calibration selection.** Calibration describes how the pair of lenses images and their relative positions. What users need are **two remap tables matching the actual module, left/right order, and output size, plus the intrinsics and baseline obtained from the same calibration**. Choose a path according to the materials at hand:

| Material at Hand | Next Step |
|---|---|
| The 640×352 remap tables and parameters bundled with this module | Use directly and **skip calibration**. The values in the startup commands in this document apply only to this verified module |
| The module is calibrated and its EEPROM contains valid intrinsics, distortion, and left/right extrinsics | Read the parameters according to the module vendor's instructions, check the distortion model, translation units, and left/right order, and generate the remap tables and rectified intrinsics for the target size. No need to photograph a calibration board again; this sample does not automatically perform this step just by connecting the camera |
| Not calibrated, parameters invalid, or the relative positions of the left and right lenses have changed | First follow [Optional Offline Calibration Flow](#optional-offline-calibration-flow), then return here. **Running from files does not require flashing the results back to EEPROM** |

Each output pixel in a remap file occupies two interleaved little-endian `float32` values (source image `x,y` coordinates); at 640×352 each file is **1,802,240 bytes**. This describes the file format of this sample, not an implication that epipolar rectification algorithms cannot use other remap formats.

Check on the board whether the programs and data are complete. If it reports "missing" or the byte count does not match, fix the deployment first; do not start:

```bash
(
  set -e
  cd /app/stereonet_depth
  for exe in cam_app stereonet_app render_app; do
    test -x "./$exe" || { echo "Missing executable: $exe"; exit 1; }
  done
  test -r render/web_viewer/web/index.html || { echo 'Missing web resources'; exit 1; }
  cd model
  test -s dstereo_s100_320_640_352_v2.4.hbm || { echo 'Missing S100 model'; exit 1; }
  for map in remap_left_640x352.f32 remap_right_640x352.f32; do
    test -r "$map" && test "$(wc -c < "$map")" -eq 1802240 || { echo "Calibration table missing or size mismatch: $map"; exit 1; }
  done
  echo 'Check of program, web resources, model, and calibration table sizes passed'
)
```

The size check cannot detect swapped left/right tables, nor can it determine whether the tables belong to this module. The verification module's calibration parameters are `fx=fy=212.26` pixels, `cx=320.58`, `cy=175.24` pixels, and baseline `0.05999` meters. If you use your own calibration, these values must also be replaced in the next step; do not replace only the remap files.

</details>

<details>
<summary>Without the startup script or when changing parameters: manual startup</summary>

When no other sample instance is running, execute the following commands from the project directory. The commands use the verification board's model, calibration values, and library path; if using another module, replace them with that module's remap tables, rectified intrinsics, and baseline. The three seconds between adjacent commands is for staggering initialization, not a criterion for successful startup.

When `VP_REMAP_L/R` is not set, the acquisition program selects the default remap table path according to the **build platform** and prints the actual files used: the S100 build uses `model/remap_*_640x352.f32`, and the S600 build uses `model/remap_*_640x416.f32`; the default resolution and principal point also vary with the build platform (S100 is 640×352, `cy=175.24`). If you are unsure which platform built the programs on the board, set these variables explicitly, or check `PLATFORM=` in the build log and the paths printed at acquisition startup.

```bash
cd /app/stereonet_depth || exit 1
export LD_LIBRARY_PATH="/usr/hobot/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export VP_ISP=1 VP_SPLIT_HW=0 VP_W=640 VP_H=352
export VP_FX=212.26 VP_FY=212.26 VP_CX=320.58 VP_CY=175.24 VP_B=0.05999
export VP_REMAP_L=./model/remap_left_640x352.f32
export VP_REMAP_R=./model/remap_right_640x352.f32
mkdir -p /tmp/stereo
./cam_app -c "sensor=0 link=0 mipi=4" -c "sensor=1 link=0 mipi=4" > /tmp/cam_app.log 2>&1 &
sleep 3
./stereonet_app --model ./model/dstereo_s100_320_640_352_v2.4.hbm > /tmp/stereonet_app.log 2>&1 &
sleep 3
./render_app > /tmp/render_app.log 2>&1 &
```

Keep this terminal open and view [Run Results](#4-run-results) in a host browser.

</details>

### 4. Run Results

Open `http://板卡IP:8080/` in a host browser that can reach the board. For example, when the board address is `192.168.127.10`, visit `http://192.168.127.10:8080/`.

![Real machine display of the S100 stereo depth sample in a browser: upper left is the depth pseudo-color map, upper right is the point cloud, and the bottom row shows the left and right camera images](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-depth-s100-web-result.png)

In the figure, the left side shows the connection status `Connected`; the upper left is the depth pseudo-color map, the upper right is the point cloud, and the bottom row from left to right shows the left and right camera images.

The point cloud image supports interaction: hold and drag the left mouse button to rotate the view, and use the wheel to zoom in and out.

1. Confirm that the page displays the left and right camera images, depth pseudo-color map, and point cloud. Move an object with clear texture and check that **both the camera images and depth results update accordingly**. HTTP 200 or a single static frame only shows that the page has loaded.
2. Move the mouse over a valid object in the depth map to view the depth reading (meters) of that pixel. Move the object closer to the camera; the depth there should decrease. Invalid pixels are not used for ranging; this check only verifies functionality, not absolute accuracy.
3. To judge whether it is running normally, check the measured readings: the three processes run at about 30 fps, and rendering handles about 56,000 points/frame; `lat` is about 59 ms (from acquisition timestamp to inference process publishing disparity, not BPU single-run time), and `lat_e2e` is about 67–68 ms (before board-side rendering completes, excluding network and browser display). The point count varies with scene and sampling configuration.

The "Camera Control Menu" on the left only adjusts display, does not change acquisition or inference results, and can be reset at any time. After expanding "Depth Image" and "Point Cloud Image", the following controls are available:

![Left-side camera control menu: controls after expanding Depth Image and Point Cloud Image](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/02_stereo_depth/stereo-web-sidebar.png)

Functions of each control:

| Group | Option | Function |
|---|---|---|
| Depth Image | Mapping Mode | `按深度均匀` makes near and far linearly distributed; `按视差均匀` gives finer color distinction at close range |
| Depth Image | Max Depth | Upper limit of the pseudo-color range, default 3.0 m; pixels exceeding this value are displayed in the farthest color |
| Point Cloud Image | Coloring Mode | Color points with left image color (true camera color), forward distance, height, or pure white |
| Point Cloud Image | Point Size, Max Depth | Display size of points, and the range within which points are retained |
| Point Cloud Image | Sampling Step, Max Points | Take one point every few pixels: 2x gives about 56,000 points, 1x gives about 225,000 points; a smaller step is finer but uses more bandwidth |
| Point Cloud Image | Coordinate System, Show Ground Grid | Switch the point cloud coordinate axis direction (X right, Y down, Z forward, or X forward, Y left, Z up) and overlay a ground reference grid |
| Left/Right Camera Image | Toggle | Hide or show the corresponding camera image separately |

`Reset` at the end of each group restores that group's default values; turning off a group's toggle only affects display and does not stop the corresponding process.

<details>
<summary>Optional: reading output data (disparity, depth, images, and point cloud)</summary>

| Data to Use | Format and Unit | Where to Obtain |
|---|---|---|
| Left and right camera images | Rectified 640×352 NV12 | Shared pools 0 and 1 on the board; the web page receives encoded JPEG, not raw NV12 |
| Disparity map | 640×352 `float32`, pixels | Subscribe on the board to frame references on `ipc:///tmp/stereo/disp`, and read pool 2 according to the pool description in `stn_meta` |
| Single-pixel depth | Web page reading in meters | Hover over the depth map; the frontend sends `queryDepth`, and the rendering process returns `hover_depth` from the most recent frame's millimeter depth cache |
| Full depth map | Internal to the rendering process: 640×352 `uint16`, millimeters, 0 means invalid | This version has no standalone full depth map publishing endpoint; custom downstream can compute from disparity and intrinsics, or implement publishing separately |
| Pseudo-color map, colored point cloud | JPEG, point cloud packets containing XYZ (meters) and RGB | The browser receives them over WebSocket; the image channel is `/ws/image`, and the point cloud and control channel is `/ws` |

</details>

### 5. Stopping the Sample

Run the stop script in a **board terminal**. The script stops the sample by process name; if other tasks with the same name exist on the same machine, use the PIDs from this startup instead.

```bash
cd /app/stereonet_depth && bash ./stop_all.sh
```

Wait until all three have exited before starting again. When camera frame capture times out, first save the logs and check whether any process still occupies the device; if necessary, stop the business according to the board's operating procedures and power-cycle. A single stream stop cannot determine the root cause solely from `trigger_mode` or the web page status.

### Optional Offline Calibration Flow

**Perform only when the current module has no usable calibration data.** First stop the depth sample. Open a new terminal on the board and run the acquisition program bundled with this module in interactive mode, outputting to a new directory. Confirm in advance that the save location has sufficient space (25 poses, 3 images per eye per pose, about 0.76 GB):

```bash
cd /app/stereonet_depth || exit 1
export LD_LIBRARY_PATH="/usr/hobot/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
unset VP_REMAP_L VP_REMAP_R VP_YUV_DUMP
export VP_ISP=1 VP_SPLIT_HW=0 VP_PROMPT=1 VP_BURST=3
VP_PGM_DIR=$(mktemp -d /tmp/stereo-calib.XXXXXX) || exit 1
export VP_PGM_DIR
printf 'Capture directory: %s\n' "$VP_PGM_DIR"
./cam_app -c "sensor=0 link=0 mipi=4" -c "sensor=1 link=0 mipi=4"
```

Each time, position the calibration board as prompted, press Enter, and keep it still until acquisition completes. Cover frontal, tilted, rolled, four corners, and different distances. Copy the output to the host: `p0` and `p1` in filenames represent the left and right eyes respectively; select a sharp pair for the same pose with close frame timestamps. Combine each pair of images as **upper-left, lower-right** into one PNG, save them into a new directory containing only paired images, with filenames `combine_000.png`, `combine_001.png`, etc. in order. Use an independent dataset for each calibration to avoid overwriting previous results.

Install the dependencies of [stereo_calib](https://github.com/D-Robotics/stereo_calib) on the host, and run from the directory containing `calib.py`. The following assumes the combined images are placed in `./data/kk5m/raw`; 6×6, 55 mm edge length, and 16.5 mm clear spacing correspond only to the AprilGrid calibration board in this sample:

```bash
python3 calib.py --raw_dir=./data/kk5m/raw --board_type=aprilgrid \
  --row=6 --col=6 --tag_size=55 --tag_space=16.5 --model=fish
```

The calibration tool outputs the intrinsics, distortion, relative rotation, and translation of the two eyes. **The remap tables are the output of the next step**, not the calibration JSON itself. First check the calibration results and rectified images: the same marker should be near the same row in both images; check both the center and edges of the frame. The fisheye-calibrated stereo reprojection error of the verified module was 0.979 pixels, which did not meet the calibration tool's 0.5-pixel threshold; this set of parameters is used for demonstration, and measured ranging accuracy cannot be inferred from it.

<details>
<summary>Generating the two remap tables for this sample from the fisheye calibration JSON (host)</summary>

Run the following Python code in the directory containing `calib_fish.json`; NumPy and OpenCV with the `fisheye` interface are required. It applies only to this sample's horizontal stereo, same-size input, four-coefficient fisheye model, and `Trans` in millimeters. Other EEPROM layouts or distortion models cannot be applied directly. The code scales by width and crops vertically centered, generating a new `maps_640x352` directory; if the directory already exists it stops and does not overwrite the original tables.

```python
import json
from pathlib import Path

import cv2
import numpy as np

cal = json.loads(Path("calib_fish.json").read_text())
left, right = cal["Left"], cal["Right"]
def camera(c):
    k = np.array([[c["Fx"], 0, c["Cx"]], [0, c["Fy"], c["Cy"]], [0, 0, 1]], dtype=float)
    return k, np.asarray(c["D"], dtype=float).reshape(4, 1)

k1, d1 = camera(left)
k2, d2 = camera(right)
src = (left["Width"], left["Height"])
assert src == (right["Width"], right["Height"]) == (2592, 1944)
r, t = np.asarray(cal["Rotate"], dtype=float), np.asarray(cal["Trans"], dtype=float).reshape(3, 1)
r1, r2, p1, p2, _ = cv2.fisheye.stereoRectify(
    k1, d1, k2, d2, src, r, t, flags=cv2.CALIB_ZERO_DISPARITY,
    newImageSize=src, balance=0.0, fov_scale=1.0)
w, h = 640, 352
s = w / src[0]
crop = np.array([[s, 0, 0], [0, s, -(src[1] * s - h) / 2], [0, 0, 1]])
out = Path("maps_640x352")
out.mkdir(exist_ok=False)
for eye, k, d, rect, proj in [("left", k1, d1, r1, p1), ("right", k2, d2, r2, p2)]:
    x, y = cv2.fisheye.initUndistortRectifyMap(k, d, rect, crop @ proj, (w, h), cv2.CV_32FC1)
    np.stack((x, y), axis=-1).astype("<f4").tofile(out / f"remap_{eye}_{w}x{h}.f32")
p = crop @ p1
print("VP_FX=%g VP_FY=%g VP_CX=%g VP_CY=%g VP_B=%g" %
      (p[0, 0], p[1, 1], p[0, 2], p[1, 2], np.linalg.norm(t) / 1000))
```

Deploy the two `.f32` tables to the board, and replace `VP_FX` through `VP_B` in the manual startup commands in [Run the Sample](#3-run-the-sample) with the values printed on the last line (baseline in meters). Confirm that the left and right tables are not swapped before starting.

</details>
