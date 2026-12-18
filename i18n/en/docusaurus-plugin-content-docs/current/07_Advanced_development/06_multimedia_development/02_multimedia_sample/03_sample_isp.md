---
sidebar_position: 3
title: "sample_isp User Guide"
description: "sample_isp User Guide - On-board sample usage instructions"
---

import DocScope from '@site/src/components/DocScope';

# sample_isp User Guide

## Function Overview

`sample_isp` initializes the Camera Sensor, MIPI CSI, CIM, and ISP modules, enabling the retrieval of video frame data from the ISP module. It supports obtaining YUV-formatted images from the ISP module.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[MIPI CSI]
    B --> C[CIM]
    C --> D[ISP]
    D --> E[YUV Frame]
```

### sample_isp Architecture Description

`sample_isp` contains multiple examples, each located as a subdirectory under `/app/multimedia_samples/sample_isp`. Each subdirectory is described below:

| Directory      | Description |
| ----------- | ----------- |
| [get_isp_data](#get_isp_data)  | Example for single-sensor YUV video frame acquisition |
| [get_multi_isp_data](#get_multi_isp_data)  | Multi-sensor simultaneous YUV frame acquisition example |
| [isp_feedback](#isp_feedback)  | Example for ISP video frame feedback |

## get_isp_data

### Function Overview

The `get_isp_data` example acquires YUV video frames from the ISP module for a single sensor: it initializes the Camera Sensor, MIPI CSI, CIM, and ISP modules, then obtains single or multiple frames interactively and saves them to files.

### Code Location and Directory Structure

The source code for `get_isp_data` is located at `/app/multimedia_samples/sample_isp/get_isp_data`, with the following structure:

```shell
── get_isp_data
   ├── get_isp_data.c
   └── Makefile
```

- Makefile: Makefile used to compile the program.
- get_isp_data.c: Main source code file of the program.

### Compilation

Run the `make` command in the source directory to compile:

```Shell
cd /app/multimedia_samples/sample_isp/get_isp_data
make
```

### Execution
#### How to Run the Program
Execute the program directly with `./get_isp_data -h` to display help information:

#### Program Parameter Options

Running `./get_isp_data -h` displays help information and a list of supported Camera Sensors.

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_isp_data# ./get_isp_data -h
Usage: get_isp_data [OPTIONS]
Options:
  -s <sensor_index>      Specify sensor index
  -o <online>            Specify the connection method from VIN to ISP, 1: online 0: offline, online only use for serdes sensor
  -l <link_port>         Specify the port for connecting serdes sensors, 0:A 1:B 2:C 3:D
                         For HSMT sensors this is auto-derived from the config's vc_index.
  -m <mipi_rx>           Specify the mipi_rx for connecting serdes/HSMT sensors
  -h                     Show this help message
index: 0  sensor_name: imx219-30fps        config_file:linear_1920x1080_raw10_30fps_1lane.c
index: 1  sensor_name: sc1336_gmsl-30fps   config_file:linear_1280x720_raw10_10fps_2lane.c
index: 2  sensor_name: ar0820std-30fps     config_file:linear_3840x2160_30fps_1lane.c
index: 3  sensor_name: ar0820std-1080p30   config_file:linear_1920x1080_yuv_30fps_1lane.c
index: 4  sensor_name: ovx3cstd-30fps      config_file:linear_1920x1280_yuv_30fps_1lane.c
index: 5  sensor_name: dummy               config_file:dummy_sensor.c
index: 6  sensor_name: sc230ai-30fps       config_file:linear_1920x1080_raw10_30fps_1lane.c
index: 7  sensor_name: sc132gs-30fps       config_file:linear_1088x1280_raw10_30fps_2lane.c
index: 8  sensor_name: isx031_gmsl-30fps   config_file:linear_1920x1536_yuv422_30fps_4lane.c
index: 9  sensor_name: shw3hstd_gmsl-60fps config_file:linear_1920x1536_60fps_1lane.c
index: 10 sensor_name: sc233hgs-120fps     config_file:linear_1920x1200_raw10_120fps_4lane.c
index: 11 sensor_name: sc233hgs-30fps      config_file:linear_1920x1200_raw10_30fps_4lane.c
index: 12 sensor_name: sc233hgs_hsmt_vc0   config_file:linear_1920x1200_raw10_30fps_4lane_vc0.c
index: 13 sensor_name: sc233hgs_hsmt_vc1   config_file:linear_1920x1200_raw10_30fps_4lane_vc1.c
index: 14 sensor_name: sc233hgs_hsmt_vc2   config_file:linear_1920x1200_raw10_30fps_4lane_vc2.c
index: 15 sensor_name: sc233hgs_hsmt_vc3   config_file:linear_1920x1200_raw10_30fps_4lane_vc3.c
index: 16 sensor_name: sc233hgsstd-30fps   config_file:linear_1920x1080_raw12_30fps_4lane.c
index: 17 sensor_name: isx031std-30fps     config_file:linear_1920x1536_yuv422_30fps_4lane.c
index: 18 sensor_name: isx031std-30fps-iemb config_file:linear_1920x1536_yuv422_30fps_4lane_iemb.c
index: 19 sensor_name: ovx8bstd-30fps      config_file:linear_3840x2160_raw12_30fps_4lane.c
index: 20 sensor_name: ovx8bstd-30fps-eemb config_file:linear_3840x2160_raw12_30fps_4lane_eemb.c
index: 21 sensor_name: ovx8bstd-30fps-eemb config_file:linear_3840x2160_raw12_30fps_4lane_iemb.c
index: 22 sensor_name: ar0145std-45fps-eemb config_file:ar0145std_linear_2560x800_yuv_45fps_4lane_eemb.c
index: 23 sensor_name: ar0145std-45fps-iemb config_file:ar0145std_linear_2560x800_45fps_4lane_iemb.c
index: 24 sensor_name: pk9210kstd-30fps    config_file:linear_1920x1080_raw12_30fps_1lane_left.c
index: 25 sensor_name: pk9210kstd-30fps    config_file:linear_1920x1080_raw12_30fps_1lane_right.c
index: 26 sensor_name: og05d1sstd-30fps    config_file:linear_2592x1944_raw12_30fps_left.c
index: 27 sensor_name: og05d1sstd-30fps    config_file:linear_2592x1944_raw12_30fps_right.c
```

The camera list follows the image version; trust the `-h` output on the board.

**Command Parameter Descriptions:**

- `s <sensor_index>`: Specifies the sensor index to use. The user must provide a valid index value.
- `o <online>`: Specifies the connection method from VIN to ISP: 1 for online, 0 for offline. Online mode is only used for SerDes sensors. Optional; defaults to offline mode.
- `l <link_port>`: Specifies the port used to connect SerDes sensors, 0:A 1:B 2:C 3:D; required for SerDes sensors. For HSMT sensors this is auto-derived from the config's vc_index.
- `m <mipi_rx>`: Specifies the mipi_rx for connecting serdes/HSMT sensors.
- `h`: Displays help information.

#### Execution Output

Taking the imx219 sensor as an example, run `./get_isp_data -s 0`.

Taking the ovx3cstd SerDes sensor connected to mipi host 2, link port 1 as an example, run `./get_isp_data -s 4 -m 2 -l 1`.

:::caution Note
- Non-SerDes sensors do not need to set link and mipi
- The value set for `link` is determined by the port on the deserializer to which the SerDes sensor is connected. Ensure the SerDes sensor is connected to the specified port.
- The value set for `mipi` is determined by the mipi host corresponding to the port on the deserializer to which the SerDes sensor is connected. Refer to the [Hardware Usage Guide](./01_overview.md#hardware-usage-guide)
- The available mipi host numbers depend on the hardware design; refer to the actual board.
:::

<DocScope products="RDK S100">

Taking the sc233hgsstd camera (a GMSL module connected to link 1 of mipi_rx 4) as an example, run `./get_isp_data -s 16 -l 1 -m 4`.

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_isp_data# ./get_isp_data -s 16 -l 1 -m 4
Using index:16  sensor_name:sc233hgsstd-30fps  config_file:linear_1920x1080_raw12_30fps_4lane.c
Deserial[4] link info:
	[link_port:0] sc1336_gmsl:0@256
	[link_port:1] sc233hgsstd:0@512
	[link_port:2] sc1336_gmsl:0@256
	[link_port:3] sc1336_gmsl:0@256

INFO: ISP channel info:
    input info: [mipi_rx: 4] [is_online: 0]
    isp channel info: [hw_id: 0] [slot_id: 5]
deserial_config:,29,max96712, des_handle:82738

***************  Command Lists  ***************
 g      -- get single frame
 l      -- get a set frames
 q      -- quit
 h      -- print help message

Command: g
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 3, timestamp: 716391435775, sys_timestamp: 1796965552717303500

Command: q
quit
```

</DocScope>

<DocScope products="RDK S600">

Taking the sc233hgsstd camera (a GMSL module connected to link 1 of mipi host 0) as an example, run `./get_isp_data -s 16 -m 0 -l 1`.

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_isp_data# ./get_isp_data -s 16 -m 0 -l 1
Using index:16  sensor_name:sc233hgsstd-30fps  config_file:linear_1920x1080_raw12_30fps_4lane.c
Deserial[0] link info:
	[link_port:0] sc1336_gmsl:0@256
	[link_port:1] sc233hgsstd:0@512
	[link_port:2] sc1336_gmsl:0@256
	[link_port:3] sc1336_gmsl:0@256

INFO: ISP channel info:
    input info: [mipi_rx: 0] [is_online: 0]
    isp channel info: [hw_id: 0] [slot_id: 5]
deserial_config:,29,max96712, des_handle:82738

***************  Command Lists  ***************
 g      -- get single frame
 l      -- get a set frames
 q      -- quit
 h      -- print help message

Command: g
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 1, timestamp: 10923415435400, sys_timestamp: 1796969190189199176

Command: q
quit
```

</DocScope>

- **g**: Acquires a single frame. Multiple 'g' inputs can be used to continuously acquire frames (e.g., input "gggg").

```shell
Command: g
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 197145649052
```

- **l**: Continuously acquires 12 frames (equivalent to entering 12 'g' commands).

```shell
Command: l
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 1, timestamp: 197178981635
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 355, timestamp: 208978985224
... (omitted; total of 12 frames dumped) ...
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 394, timestamp: 210278982766
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 395, timestamp: 210312316183
```

- **q**: Quits the program.

```shell
Command: q
quit
```

After execution, YUV images will be saved with filenames following the format:  
`handle_100197_isp_chn0_1920x1080_stride_1920_frameid_3_ts_716391435775.yuv`.

## get_multi_isp_data

### Function Overview

The `get_multi_isp_data` example simultaneously creates multiple (up to 6) ISP pipelines to acquire YUV video frames: each pipeline independently specifies the camera index, link port, and MIPI RX, while sharing a single deserializer initialization. It is suitable for link verification of multi-camera systems.

:::note Stereo modules must be connected as a whole
Stereo modules (e.g., og05d1sstd, indexes 26/27 for the left and right eyes) share one GMSL link; both sensors must be configured with pipelines to mount successfully. Configuring only one eye reports `The module includes 2 sensors, but only 1 is running` and exits.
:::

### Code Location and Directory Structure

The source code for `get_multi_isp_data` is located at `/app/multimedia_samples/sample_isp/get_multi_isp_data`, with the following structure:

```shell
── get_multi_isp_data
   ├── get_multi_isp_data.c   # Main source code file of the program
   └── Makefile               # Makefile used to compile the program
```

### Compilation

Run the `make` command in the source directory to compile:

```shell
cd /app/multimedia_samples/sample_isp/get_multi_isp_data
make
```

### Execution
#### How to Run the Program

Run `./get_multi_isp_data -h` to display help information and the list of supported cameras.

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_multi_isp_data# ./get_multi_isp_data -h
Usage: get_multi_isp_data [Options]
Options:
-c, --config="sensor=id link=port mipi=mipi_rx online=0|1"
		Configure parameters for each isp pipeline, can be repeated up to 6 times.
		sensor   --  Sensor index,can have multiple parameters, reference sensor list.
		link     --  Sensor link port number, serdes sensor must be configured according to the hardware connection, can be set to [0-3] 0:A 1:B 2:C 3:D.
		           For HSMT sensors this is auto-derived from the config's vc_index.
		mipi     --  Specify the mipi_rx for connecting serdes/HSMT sensors
		online   --  Connection method from VIN to ISP, 1: online 0: offline(default).
		           Online is only supported on mipi_rx 0-3; a stereo module on one link only supports offline.
-h, --help	Show help message
```

**Command Parameter Descriptions:**

- `-c`: Configures one ISP pipeline; can be repeated up to 6 times
  - `sensor`: Camera index
  - `link`: Link Port of the GMSL camera, 0:A 1:B 2:C 3:D; must match the actual wiring
  - `mipi`: MIPI RX that the GMSL camera connects to
  - `online`: Connection method from VIN to ISP, 1: online 0: offline (default); online is only supported on mipi_rx 0-3, and a stereo module on one link only supports offline
- `-h`: Displays help information.

#### Execution Output

Acquiring frames simultaneously from three cameras (og05d1sstd stereo left/right + sc233hgsstd); the `mipi` value follows the mipi host the cameras are connected to (4 on S100, 0 on S600):

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_multi_isp_data# ./get_multi_isp_data -c "sensor=26 link=0 mipi=4 online=0" -c "sensor=27 link=0 mipi=4 online=0" -c "sensor=16 link=1 mipi=4 online=0"
Using index:26  sensor_name:og05d1sstd-30fps  config_file:linear_2592x1944_raw12_30fps_left.c
Using index:27  sensor_name:og05d1sstd-30fps  config_file:linear_2592x1944_raw12_30fps_right.c
Using index:16  sensor_name:sc233hgsstd-30fps  config_file:linear_1920x1080_raw12_30fps_4lane.c
Pipeline index 0:
	Sensor index: 26
	Sensor name: og05d1sstd-30fps
	Active mipi host: 4
	Online: 0
... (omitted: similar info for Pipeline index 1/2) ...
Deserial[4] link info:
	[link_port:0] og05d1sstd:0@512+og05d1sstd:1@512
	[link_port:1] sc233hgsstd:0@512
	[link_port:2] no sensor
	[link_port:3] no sensor
deserial_config:29_max96712, des_handle:213810
Created deserial for mipi_rx=4, des_fd=213810

 g	-- get single frame
 l	-- get a set frames
 q	-- quit
 h	-- print help message

Pipeline 1: handle 231269 isp dump yuv 2592x1944(stride:2592), buffer size: 5038848 + 2519424 frame id: 1, timestamp: 755118513925, sys_timestamp: 1796965591444381650
Pipeline 2: handle 362341 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 1, timestamp: 755107787750, sys_timestamp: 1796965591433655850
```

- `Deserial[4] link info` shows the camera detection results on the four links of the deserializer; a stereo module is displayed as `og05d1sstd:0@512+og05d1sstd:1@512`.
- After entering `g`, the acquired frame is printed per pipeline (`Pipeline N: handle ... dump yuv WxH ...`), and each pipeline saves one YUV image in the current directory.

### Common Issues with get_multi_isp_data

- `The module includes 2 sensors, but only 1 is running`: Only one eye of a stereo module was configured; configure both the left and right eyes (e.g., indexes 26 and 27).
- `create_and_run_vflow failed`: Check whether the `link`/`mipi` of each pipeline matches the actual wiring and whether the number of pipelines exceeds the hardware capability.

## isp_feedback

### Function Overview

The `isp_feedback` example implements ISP loopback: it feeds a RAW image back into the ISP through a dummy sensor, tunes it with the corresponding ISP tuning library, and outputs the calibrated YUV image.

### Code Location and Directory Structure

The source code for `isp_feedback` is located at `/app/multimedia_samples/sample_isp/isp_feedback`, with the following structure:

```shell
── isp_feedback
   ├── isp_feedback.c
   └── Makefile
```

- Makefile: Makefile used to compile the program.
- isp_feedback.c: Main source code file of the program.

### Compilation

Run the `make` command in the source directory to compile:

```Shell
cd /app/multimedia_samples/sample_isp/isp_feedback
make
```

### Execution
#### How to Run the Program
Execute the program directly with `./isp_feedback -h` to display help information:

#### Program Parameter Options

Running `./isp_feedback -h` displays help information.

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/isp_feedback# ./isp_feedback -h
Usage: isp_feedback [OPTIONS]
Options:
  -f <file>              Specify Raw filename
  -F <format>            Specify Raw format eg: raw8 raw10 raw12
  -W <width>             Specify Raw width
  -H <height>            Specify Raw height
  -l <loop>              Specify feedback Raw loop
  -h                     Show this help message
```

**Command Parameter Descriptions:**

- `f <file>`: Specifies the filename of the RAW image to use.
- `F <format>`: Specifies the format of the RAW image (e.g., raw8, raw10, raw12).
- `W <width>`: Specifies the width of the RAW image.
- `H <height>`: Specifies the height of the RAW image.
- `l <loop>`: Specifies the number of times to loop the RAW feedback. Default is 10.
- `h`: Displays help information.

#### Execution Output

- First, use `get_vin_data -s 0` to capture a RAW image from the imx219 sensor. For detailed usage of `get_vin_data`, refer to [sample_vin](./02_sample_vin.md).
- Next, perform ISP feedback by specifying parameters such as format, width, and height for the prepared RAW image. During ISP feedback, the corresponding dummy sensor's ISP tuning library will be applied.

<div class="note">
<strong>Note:</strong> <br />
When using a dummy sensor for feedback, no physical hardware connection is required. The program feeds the RAW image into the ISP and applies the corresponding ISP tuning library.<br />
Path to dummy sensor configuration parameters: `/app/multimedia_samples/vp_sensors/dummy_sensor/dummy_sensor.c`<br />
When debugging images or performing ISP feedback with a dummy sensor, correctly configure the `bayer_start` and `bayer_pattern` fields in `sensor_param` according to the actual captured RAW image. Incorrect configuration may cause color inversion or abnormal colors.<br />
</div>

Taking the imx219 sensor as an example, execute:  
`./isp_feedback -f handle_34661_chn0_1920x1080_stride_2400_frameid_1_ts_5752227762025.raw -F raw10 -H 1080 -W 1920`.

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/isp_feedback# ./isp_feedback  -f handle_34661_chn0_1920x1080_stride_2400_frameid_1_ts_5752227762025.raw -F raw10 -H 1080 -W 1920
Using index:5  sensor_name:dummy  config_file:dummy_sensor.c
Creating camera with config: width=1920, height=1080, format=10
[INFO] Create isp node handle: 100197
isp process one frame cost:  2187075 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
isp process one frame cost:  2128900 ns  
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
isp process one frame cost:  2115925 ns  
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
isp process one frame cost:  2112825 ns  
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
isp process one frame cost:  2112700 ns  
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
isp process one frame cost:  2115200 ns  
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
isp process one frame cost:  2116475 ns  
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
isp process one frame cost:  2112700 ns  
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
isp process one frame cost:  2112775 ns  
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
isp process one frame cost:  2114200 ns  
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0  
```

The program starts running and saves the following calibrated YUV images in the current directory by default, looping back 10 times and calculating the processing time for each loop:

- Using index / sensor_name / config_file: Indicates that the current sensor index is 5, the sensor name is "dummy", and the corresponding sensor configuration file is dummy_sensor.c.  
- For each RAW frame processed, the following ISP processing time information is output: "isp process one frame cost: 2170275 ns."

### Common Issues with isp_feedback

- If the specified image resolution or format parameters do not match the actual loopback image, it may cause image anomalies.
