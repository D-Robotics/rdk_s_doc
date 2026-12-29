---
sidebar_position: 2
title: "hbplayer and tuning_tool User Guide"
description: "RDK S100/S600 hbplayer and tuning_tool User Guide"
---

# hbplayer and tuning_tool User Guide

## hbplayer

hbplayer is a Windows application that sends requests to the host via HTTP and retrieves image data transmitted from the board. Its main features include:

- Real-time display of image data
- Offline display and analysis of image data

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/hbplayer_main.png" alt="hbplayer main interface" style={{ width: '100%', maxWidth: '800px', height: 'auto', display: 'block', margin: '0 auto' }} />

### hbplayer installation and configuration

**Installation**:

The current software version is `v3.4.4`. The installation steps are as follows:

1. Obtain the `x5_hbplayer_v3.4.4.zip` archive from the `software_tools/hobotplayer` directory in the SDK delivery package. The extracted directory is shown in the figure below.
2. Enter the extraction path and double-click `hbplayer.exe` in the `out` directory to open the main page, as shown below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/dir_list.png" alt="hbplayer extracted directory" style={{ width: '100%', maxWidth: '800px', height: 'auto', display: 'block', margin: '0 auto' }} />

**Network configuration**:

Click the icon in the upper-left corner and enter the board IP address in the `dynamic_init_config` dialog box. The board IP address can be viewed by running `ifconfig` on the board. Enter it in the `dynamic_init_config` input field and click Apply to complete the client IP configuration.

### hbplayer main interface

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/hbplayer_main2.png" alt="hbplayer main interface" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

| No. | Description | Remarks |
| --- | --- | --- |
| 1 | Device IP and port number | The port number is generally not changed |
| 2 | Set the pack method for raw in online mode | NA |
| 3 | Configure the msb/lsb type of raw images | msb is MSB-aligned, lsb is LSB-aligned |
| 4 | Open the configuration page | NA |
| 5 | Connect/disconnect the network transmission link | In dynamic-displayer mode, connects to the board-side server |
| 6 | View raw images, supporting up to dol4 | Available when transmitting RAW |
| 7 | Save raw/yuv image information | Set the number to save first, then click enable |
| 8 | Save yuv image information as bmp/jpg | Supports saving a single image; format conversion uses opencv |
| 9 | Save configuration information | Configuration takes effect only after it is saved |
| 10 | raw_type | Supports rggb formats with different patterns |

### hbplayer static image viewing

The hbplayer tool supports viewing static images in multiple formats (raw/yuv/bmp/jpg) and provides convenient parameter configuration and operation functions.

Steps:

1. **Select the function module**: Click the `static-display` icon to enter the static image viewing interface.
2. **Configure image parameters**: Click the `fileconfig` icon to configure parameters. Fill in the specific image parameters as needed (for example, resolution and format), then click Apply to save the configuration.
3. **Select and display an image**: Click the icon to select the image file to view, and the image will be displayed in the interface.
4. **Zoom the image**: While viewing an image, press Ctrl + mouse wheel to zoom in or out.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/hbplayer_static_config.png" alt="hbplayer static image viewing interface" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

| No. | Description | Remarks |
| --- | --- | --- |
| 1 | Switch between static image display and dynamic stream display | static-display mode supports static images; dynamic-display mode supports displaying data streams |
| 2 | Configure the information for opening an image | Only items selectable in the box are supported; a mismatch between image information and the actual image causes abnormal display |
| 3 | Display image size information | Open the file to be displayed |

Image parameter configuration description:

| Parameter | Description |
| --- | --- |
| pic_type | Set the image type to open |
| raw_type | Set whether the raw image is packed or unpacked (unpack stores one pixel as uint16_t) |
| yuv_type | yuv_nv12 |
| width | Image width |
| height | Image height |
| stride | Used with pic_raw; specifies the number of nop characters padded after each row of pic_raw |

> When viewing raw/yuv images, image parameters (width, height, pixel format, etc.) must be configured correctly; incorrect parameters will prevent the image from opening correctly or cause abnormal display. When using the raw preview or save_raw function, ensure that tuning_tool is sending raw data and that raw_en is enabled on the hbplayer side.

### hbplayer image display adjustment

When viewing static images, hbplayer supports simple image display adjustments. Click the icon to open the calculation display and enter the corresponding parameters, then click enable to adjust the image.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/hbplayer_cal.png" alt="hbplayer image display adjustment" style={{ width: '100%', maxWidth: '800px', height: 'auto', display: 'block', margin: '0 auto' }} />

> You can zoom the image using the mouse wheel or the zoom window. It is recommended that the magnification not exceed 10x; otherwise image scaling will slow down.

### hbplayer FV curve function

This function obtains FV values within the motor position range and plots an FV-pos curve; it must be used with tuning_tool.

- `min focal` and `max focal` correspond to the minimum and maximum motor values, respectively; `step` is the movement interval for each sampling between min/max focal. After configuration, click Run to display the FV curve in the corresponding range.
- `Fit` is the button that fits the curve to the window; each click fits the curve to the window.
- `grid_h`/`grid_v` correspond to the number of grid lines in the horizontal and vertical directions, respectively. After configuration, click grid_on to display the grid on the main interface; this can be used with the AFMV3 function.
- `AFMWin ON` corresponds to the AFMV1 window; clicking it displays the corresponding window position in the image on the main interface.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/hbplayer_fv.png" alt="hbplayer FV curve function" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

### dump file naming

Taking raw data as an example, a dumped file name is like `2026291611170_1_wxh_1920x1080_s_3840_f_445_p_0_c_031.raw`:

- `2026291611170`: time information
- `1`: format information; 1 corresponds to raw format
- `1920x1080`: dimensions
- `s_3840`: stride
- `f_445`: frameid
- `p_0`: pipe id
- `c_0`: channel id
- `31`: cumulative count of dump files

In addition, in dol mode tuning_tool uses the channel id to distinguish long and short frames, which can be identified by the `c_x` marker.

## tuning_tool

This program was developed mainly for image quality tuning, so the data stream only runs up to the ISP and defaults to CIM passthrough ISP mode. The board-side script is located at `/app/tuning_tool/scripts/run_tuning.sh` (used together with the `tuning_menu.sh` menu in the same directory), the executable is `/app/tuning_tool/bin/tuning_bin`, and the source code is in `source/hobot-camera/tuning_tool/`. It is recommended to run it in an ssh window; otherwise too much output makes the tuning_tool output hard to distinguish.

### How to run

tuning_tool has two entry points: the menu-style script `run_tuning.sh` (for daily use) and the low-level program `tuning_bin` (the script ultimately calls it; it has more complete parameters).

#### Menu-style script run_tuning.sh

Run `run_tuning.sh -h` directly to get help information:

```text
run_tuning.sh [.sh] [#] [r#] [g#] [G#] [D#] [E] [a] [x#] [n] [-h]
  .sh      -- case menu files, default as tuning_menu.sh
  #        -- menu select index list
  r#       -- runtime seconds
  g#       -- userspace loglevel
  G#       -- kernel loglevel
  D#       -- isp dump(-M 8 -D 1): cnt default
  a        -- run with yuv+raw16(A for yuv+raw12, a# for oth fmt) for hbplayer
  E        -- enable ae_info for isp feedback
  x#       -- show all support items as depth
  n        -- not run, only show info
  -h       -- show this help tips
```

> Note: in the help text, `D#` is actually parsed as lowercase `d#`, and `a` is actually parsed as `a#`; `E` is described as ae_info in the help, but in practice `E#` corresponds to hobotplayer streaming, while `b#`/`B#` correspond to ae_info.

Running the script enters the interactive menu: it lists each sensor and its module / res cases level by level; enter a number to select, press Enter for the default item (marked with `@`), `b` to go back one level, and `q` to exit.

Common script parameters:

- `#`: menu selection index; comma-separated multiple selections are allowed, or indices can be passed directly to skip interaction (for example, `./run_tuning.sh 4 1 r8`).
- `r#`: run duration (seconds); use with `timeout` to run for a fixed duration.
- `g#` / `G#`: userspace / kernel log level; increase output when troubleshooting.
- `a#`: output yuv+raw16 to hbplayer (`A` for yuv+raw12), used with hbplayer to preview and capture raw.
- `E#` / `e#`: enable yuv / raw hbplayer streaming.
- `n`: do not run; only display information.

The remaining script parameters (`d#`, `b#`/`B#`, `z#`/`Z#`, `y#`/`Y#`, `x#`) are passed through to the underlying `tuning_bin`; see below for their meanings.

Typical usage:

```sh
# Run interactively via menu
cd /app/tuning_tool/scripts && ./run_tuning.sh

# Pass menu indices directly (item 4 selects sensor, item 1 selects module/res, run for 8 seconds)
timeout 20 ./run_tuning.sh 4 1 r8
```

When it runs successfully, the kernel log shows sensor detection and stream statistics, for example:

- Sensor detection: `[SENSOR0]: imx219 release i2c5@0x10` (the sensor is correctly detected and streaming on bus5)
- Stream statistics: `cim_subdev_stop statistics: fs 245 fe 245 of 0 se 0` (245 frames in 8 seconds, about 30 fps, no overflow and no errors)
- hbplayer streaming: `start_hbplayer_thread start success`, `create a listener, port is 10086`, `start_dump_server_thread start success`

#### Low-level program tuning_bin

Call `tuning_bin` directly, bypassing the menu; for example, disable hbplayer streaming to perform a pure streaming verification:

```sh
timeout 20 /app/tuning_tool/bin/tuning_bin -m 1 \
  -v /app/tuning_tool/cfg/matrix/tuning_imx219_cim_isp_1080p/vpm_config.json -p 0 \
  -c /app/tuning_tool/cfg/matrix/tuning_imx219_cim_isp_1080p/hb_superdev.json \
  -i 0 -r 8 -E 0 -e 0 -y 0
```

`tuning_bin` parameters:

| Parameter | Description |
| --- | --- |
| `-m` | work mode: `1` = sensor (capture live stream from the sensor, default); `2` = feedback (replay a raw file for offline tuning; no sensor is required) |
| `-v <path>` | Path to the vpm pipeline configuration (`vpm_config.json`) |
| `-p <id>` | Pipeline id, corresponding to `pipelineN` in `vpm_config.json` |
| `-c <path>` | Path to the sensor configuration (`hb_superdev.json`) |
| `-i <id>` | Logical camera number, corresponding to `port_N` in `hb_superdev.json` |
| `-r <s>` | Run duration (seconds) |
| `-E <0/1>` | Enable hobotplayer streaming; works with the PC-side hbplayer to preview yuv in real time |
| `-e <0/1>` | Enable raw hobotplayer streaming; works with hbplayer to view raw |
| `-y <0/1>` | Get YUV after YNR to view the effect after noise reduction |
| `-b` / `-B` | Get / set ae_info |
| `-z` / `-Z` | Get / set context |
| `-n <path>` | raw / context file path |
| `-F <1/2/3>` | feedback raw format: 1 = raw8, 2 = raw12, 3 = raw16 |
| `-l <count>` | Number of loops in feedback mode |
| `-d <count>` | dump count (before scanf) |

### Menu items

`tuning_menu.sh` defines menu items (`ITEM_*`) by sensor; under each sensor are several modules (processing modes) and res (resolution) cases. For example:

- `ITEM_SC230AI_BGGR`: `Raw10_SC230AI_RDK-S100`, `Raw10_SC230AI_DUAL_RDK-S100`
- `ITEM_OVX3C_RGGB`: `Pwl12_LCE_Fov60`, `Pwl12_LCE_Fov60_YNR`, `Pwl12_GA_Fov100`, etc.
- `ITEM_AR0820_RGGB`: `Pwl12_WS_Fov120`, etc.; the res cases include `4K`, `1080P_BINNING_DIG`, `1080P_BINNING_ANA`, `1080P_SCALING`
- `ITEM_OV9782_RGGB`: `1280X720_120FPS`, `1280X720_30FPS`, `640X360_200FPS`, and the corresponding DUAL multi-channel cases

For the complete sensor and case list, refer to `/app/tuning_tool/scripts/tuning_menu.sh` on the board.

### Configuration description

Each tuning_tool case consists of two configuration files:

- `vpm_config.json`: pipeline configuration (input/output of the CIM / ISP / YNR paths). Here `rx_index` is the physical VCON / MIPI rx number; when directly connected to a sensor, it equals the i2c bus number.
- `hb_superdev.json`: sensor configuration (`sensor_name`, `width` / `height`, `format`, `calib_lname`). Here `port_N` is the logical camera number (corresponding to the `-i` parameter) and uses a separate numbering scheme from `rx_index`.

Direct-connected MIPI sensor VCON topology on S600/S100: VCON4 (bus 4, directly connected to sensor 0), VCON5 (bus 5, directly connected to sensor 1); VCON0–3 are deserializer (GMSL) ports. When the sensor is plugged into VCON5, set `rx_index` to `5`; when plugged into VCON4, set it to `4`.

In addition, hw_id 0/1/2 of YNR only support 2DNR; only hw_id 3 supports 3DNR. Configuring 3DNR requires hw_id 3; otherwise `hb_vio_init` reports `-325` (VNODE_INIT_FAIL).

### feedback replay

feedback replay feeds captured raw data back into the ISP for offline tuning, avoiding repeated power-on capture. `ITEM_Feedback` defines the options for replay cases:

- `format`: `3840x2160_12bit_msb`, `3840x2160_16bit_msb`, `1920x1080_12bit_msb`, `2048x1280_16bit_msb`, etc.
- `bayer`: `RGGB`, `GRBG`, `RBRG`, `BGGR`
- `bits`: `12`, `16`, `20`, `24`
- `ynr`: `disable`, `enable`

Replay case configurations are located in the `cfg/` directory (for example, `tuning_feedback_ddr_isp1_common`); each case contains two configuration files.

Key fields of `hb_superdev.json` (sensor configuration):

| Field | Type | Description |
| --- | --- | --- |
| sensor_name | string | Sensor name; use `dummy` for replay |
| width / height | number | Image width and height |
| format | number | Image format |
| fps | number | Frame rate |
| calib_lname | string | ISP calibration file name |

Key fields of `vpm_config.json` (pipeline configuration):

| Field | Type | Description |
| --- | --- | --- |
| rx_index | number | Physical VCON / MIPI rx number (equals i2c bus number when directly connected to a sensor) |
| cim_isp_flyby | number | Whether to enable CIM-ISP hardware direct connection (0/1) |
| ddr_enable | number | Whether to enable DDR output (0/1) |
| buf_num | number | Number of buffers |

### hbplayer streaming

After hbplayer streaming is enabled with the `-E` / `-e` parameters, tuning_tool starts a dump server on the board (port 10086) and sends yuv to hbplayer by default. After streaming starts, click connect in the PC-side hbplayer to preview images in real time; to finish, press `q` and Enter on the board.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/isp/hbplayer_connect.png" alt="hbplayer connection preview interface" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

If `get cim/isp raw data failed -310` (HB_VIO_INVALID_OPERATION) is printed repeatedly, it is usually a data-fetch issue with the hbplayer streaming / raw playback path (for example, no client connected or a raw format mismatch), rather than a camera link failure—at this point the fs/fe statistics of the camera link are still normal. Disable hbplayer streaming (`-E 0 -e 0 -y 0`) to confirm.
