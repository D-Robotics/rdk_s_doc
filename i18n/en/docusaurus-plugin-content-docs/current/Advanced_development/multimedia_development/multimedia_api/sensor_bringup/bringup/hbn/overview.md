---
sidebar_position: 0
title: "HBN Camera Debugging Overview"
description: "HBN camera bring-up process: dts, sensor_module_t, vp_sensor, tuning library, examples"
---

# HBN Camera Debugging Overview

## Scope

- This chapter outlines the camera bring-up process to help readers quickly understand the camera framework.
- It explains how to add a camera configuration and successfully bring up a camera.
- For vendor-specific implementations (driver, App, sample program verification) and common issues, see the corresponding sections under "Document Composition" below.

## Document Composition

| Section                                                                                                                               | Description                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [HBN Camera Debugging Overview](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview)                 | Process overview, preparation, general notes on device tree and driver/App, verification summary |
| [SmartSens Sensor Bring-Up](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/mipi/smartsens) | SmartSens series sensor sc132gs driver, App configuration, and program verification |
| [Camera Sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq)                 | Common issues and troubleshooting methods for I2C/MIPI/Sensor, etc.             |


It is recommended to read this document first to understand the overall steps and general configuration, then read the corresponding section for your sensor vendor.

---

## Preparation

- **Software resources**: System BSP, sensor datasheet, and the sensor initialization sequence.
- **Hardware resources**: RDK development board and the camera module to be adapted, schematic, and PCB. See [Module Hardware Information](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/module_check#module-hardware-information) for notes.

The number of MIPI RX channels and the I2C/LPWM/GPIO resources differ by platform:

:::doc_scope{products="RDK S100"}
S100: 3 MIPI RX channels (RX0/RX1/RX4), 4 VC per channel, up to 12 cameras; I2C1/2/3, LPWM0/1/2.
:::

:::doc_scope{products="RDK S600"}
S600: 6 MIPI RX channels (RX0-RX5), 4 VC per channel, up to 24 cameras; I2C0-5, LPWM0/1/2/3.
:::

---

## New Sensor Bring-Up Steps

To adapt a new camera, complete the following steps (for detailed operations and examples, see each vendor's bring-up document):

1. **Modify the platform device tree (dts)**: Configure the sensor power GPIO, I2C, MCLK, and LPWM according to the hardware design.
2. **Add sensor driver code**: Implement the `sensor_module_t` interfaces for init/deinit, stream on/off, power on/off, gain/exposure control, etc.
3. **Add camera App code**: Configure MIPI, CIM, camera sensor, LPWM, ISP, and other parameters.
4. **Run sample programs**: Use get_vin_data / get_isp_data to check whether the raw image, frame rate, and ISP image meet expectations.
5. **ISP image debugging and preview**: Connect hbplayer, verify driver gain and exposure control, and set up the ISP debugging environment.

---

## Modifying the Platform Device Tree (dts)

The dts code is located in the BSP at `source/hobot-drivers/kernel-dts/`

Select the dts according to the actual hardware. The camsys dts files, vcon/host counts, and I2C/LPWM numbers of S100 and S600 differ; choose by platform:

:::doc_scope{products="RDK S100"}
S100 has 3 MIPI RX channels corresponding to 3 vcon nodes `vin_vcon0/1/4`, I2C1/2/3, and LPWM0/1/2. Example vcon0 configuration:

```dts
&i2c1 { 
        status = "okay";         
};
&lpwm0 { 
        
        status = "okay"; 
};

&vin_vcon0 {
        status = "okay";
        bus = <1>;          // i2c1
        gpio_oth = <502>;   // reset gpio (SPI1_CSN0 -> sensor0_gpio_en)
        lpwm_chn = <0>;     // lpwm0 channel0
        rx_phy = <1 0>;     // 1=dphy, 2=cphy
};
```
:::

:::doc_scope{products="RDK S600"}
S600 has 6 MIPI RX channels (`mipi_host0-5`), 6 vcon nodes (`vin_vcon0-5`), I2C0-5, and LPWM0/1/2/3. Example vcon0 configuration:

```dts
&i2c4 { 
        status = "okay"; 
};
&lpwm0 { 
        status = "okay"; 
};          // lpwm0

&vin_vcon0 {
        status = "okay";
        bus = <0>;                   // i2c0
        lpwm_chn = <0 1>;            // dual channel
        gpio_poc = <0 362 374>;      // POC power/readback
        gpio_des = <0 406>;          // deserial
        poc_map = <0x0213>;          // POC-link mapping
        rx_phy = <1 0>;
};
```
:::

### Sensor GPIO Configuration

- The GPIO number needs to be bound to the MIPI RX port in the dts vcon node.
- For GPIO number configuration, see [GPIO Driver Debugging Guide](/Advanced_development/driver_development/driver_gpio_dev) and [GPIO Application hb_gpioinfo Tool Introduction](/Advanced_development/driver_development/driver_gpio_dev#viewing-gpio-usage-status).

### Sensor I2C Configuration

- The I2C bus number needs to be bound to the MIPI RX port in the dts vcon node.
- For I2C configuration, see [I2C Driver Debugging Guide](/Advanced_development/driver_development/driver_i2c_dev) [Device Tree Configuration](/Advanced_development/driver_development/driver_i2c_dev#device-tree-configuration).


### Sensor LPWM Configuration

- The lpwm channel number needs to be bound to the MIPI RX port in the dts vcon node.
- For lpwm configuration, see [PWM Driver Debugging Guide](/Advanced_development/driver_development/driver_pwm) [Device Tree Configuration](/Advanced_development/driver_development/driver_pwm#device-tree-configuration).

Once the dts is correctly configured and the hardware sensor is properly connected, you can manually power it on and use i2cdetect to detect the module's I2C address.

For detailed steps, see [Hardware Status Confirmation](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/module_check#hardware-status-confirmation).

## Adding Sensor Driver Code

Different vendors use different sensor driver styles, so they must be uniformly adapted to the camera driver framework.

### Driver Location and Naming

- **Source path**: `source/hobot-camera/drivers/sensor/`
- **Deployment path**: Copy the compiled `lib<sensor_name>.so` to `/usr/hobot/lib/sensor/` on the device.
- **File naming**: `<sensor_name>_utility.c`; **struct/module name**: consistent with `<sensor_name>` (e.g., sc132gs, os08c10, imx586), see each vendor's bring-up documentation.

### sensor_module_t Interface

- `sensor_module_t` only carries the sensor's own ops (init/start/stop/3A/register access, etc.).
- Differences between GMSL and MIPI drivers: GMSL drivers use the `SENSOR_MODULE_ECF` macro (which brings in two GMSL-specific mechanisms: the `sensor_emode` table and the `sensor_config_index_funcs` table), while MIPI drivers use `SENSOR_MODULE_F` (flag only).

**1. sensor_module_t Naming Rules**

| Item        | Naming Requirement        | Example             |
| ----------- | ------------------------- | ------------------- |
| File name   | `<sensor_name>_utility.c` | `sc132gs_utility.c` |
| Struct name | `<sensor_name>`           | `sc132gs`           |
| module field | `<sensor_name>`           | `"sc132gs"`         |

**2. sensor_module_t Interface Implementation**

The driver must implement `sensor_module_t` and provide the following interfaces:

| Function Interface  | Description                      | Call Timing                                     |
| ------------------- | -------------------------------- | ----------------------------------------------- |
| `init`              | Sensor initialization, setting download | hbn_camera_attach_to_vin                        |
| `deinit`            | Sensor deinitialization          | hbn_camera_destroy / hbn_camera_detach_from_vin |
| `start`             | Sensor stream on                 | hbn_vflow_start                                 |
| `stop`              | Sensor stream off                | hbn_vflow_stop                                  |
| `power_on`          | Sensor power on                  | hbn_camera_attach_to_vin                        |
| `power_off`         | Sensor power off                 | hbn_camera_destroy / hbn_camera_detach_from_vin |
| `aexp_gain_control` | Gain control                     | Called by ISP algorithm                         |
| `aexp_line_control` | Exposure control                 | Called by ISP algorithm                         |
| `userspace_control` | User callback control switches (AE/AWB/AF, etc.) | User control                                    |

**3. 3A Control**

For 3A control, namely userspace_control, this platform supports both driver registration and application-layer callbacks. The application-layer callback is used by default. Interface definitions are as follows:

| Function            | Description              | Input Parameters                                                                                                                                                                                        |
| ------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `aexp_gain_control` | sensor gain control      | info: sensor bus information<br />mode: sensor operating mode; linear/hdr/pwl<br />again: sensor again parameters, up to 4<br />dgain: sensor dgain parameters, up to 4<br />gain_num: number of sensor gain parameters |
| `aexp_line_control` | sensor exposure control  | info: sensor bus information<br />mode: sensor operating mode; linear/hdr/pwl<br />line: sensor line parameters, up to 4<br />line_num: number of sensor line parameters                                   |
| `awb_control`       | sensor-side awb control  | info: sensor bus information<br />mode: sensor operating mode; linear/hdr/pwl<br />rgain: sensor rgain<br />bgain: sensor bgain<br />grgain: sensor rrgain<br />gbgain: sensor gbgain                    |
| `userspace_control` | HAL-layer control switches | port: sensor port number<br />enable: enable user callback control switches, all disabled by default<br />Bit definitions:<br />- `HAL_LINE_CONTROL` 0x00000001<br />- `HAL_GAIN_CONTROL` 0x00000002<br />- `HAL_AWB_CONTROL` 0x00000004 |

### Key Concepts

1. **vts/framelength**: Total number of lines per frame (active lines + blanking lines). Different sensors may use different names; it is the core parameter for calculating exposure / line time.
2. **lines_per_second**: Total exposure lines per second, which can be calculated as 1/line time or fps×vts.
3. **gain lut table**: A mapping table from the gain index values output by the ISP 3A algorithm to the sensor hardware register values. It is divided into analog gain and digital gain, with 256 control points in total (index 0-255). You must generate this mapping table yourself; examples of generation methods for different vendors are provided later.
4. **gain multiplier conversion**: The actual multiplier for all gain index values (X) is calculated as 2^(X/32), and the control curve is logarithmic.
5. **gain quantization base 8192**: Gain values issued by the ISP AE algorithm are fixed-point values with a minimum step of **8192 (2^13)**; actual multiplier = gain value / 8192. After receiving the value, the sensor driver uses `gain value / 8192` rounded down as the LUT index for table lookup. Therefore `analog_gain_max` / `digital_gain_max` must be written as `index value × 8192` (e.g., `128 * 8192`), indicating that the maximum usable index is 128; 0 means this gain path is unused.
6. **analog_gain_max / digital_gain_max**: Maximum multiplier for a_gain / d_gain, in the format `index value × 8192`. Corresponds to the maximum index of gain_lut; the ISP allocates gain within this range.
7. **exposure_time_min / exposure_time_max**: Minimum/maximum exposure lines per frame for short exposure, respectively.
8. **exposure_time_long_max**: Maximum exposure lines per frame for long exposure, used by HDR sensors.
9. **sensor initial gain and exposure values**, used by the ISP AE algorithm, affect the brightness of the first few frames. Configure these if the brightness of the first few frames matters; the values are the index value and exposure line count of the initial register values in the sensor setting.

    - **analog_gain_init**: Initial sensor analog gain. Optional.
    - **digital_gain_init**: Initial sensor digital gain. Optional.
    - **exposure_time_init**: Initial sensor exposure. Optional.

10. **bayer format**: The raw image pixel arrangement pattern output by the sensor. Core parameters include `bayer_pattern` (pixel arrangement type, such as RGGB/RCCC/RIrGB/RGIrB) and `bayer_start` (the starting pixel in RGGB mode, such as R/Gr/Gb/B), which are generally described in the sensor spec.
    - In a Bayer pattern, each pixel of the image sensor has a color filter that only allows light of a specific color to pass through, and the filters are arranged in a specific pattern. Take the `bayer_start` of B(0,0) described in sc230ai as an example.

 ![sc230ai Bayer starting pixel example](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/hbn_overview/image_20260105-143431.png)


### Gain LUT Table Generation

- To quickly generate a gain_lut table, the BSP provides the gain_table.xlsx spreadsheet. Simply fill in the formula in C4 that derives register values from gain multipliers to quickly generate the gain_lut table.
- The gain_lut table is generally suitable for OmniVision sensors (gain control is generally a linear combination of integer + decimal) and Sony sensors (gain control is generally a linear formula).
- SmartSens sensor gain control generally uses discrete levels + fine adjustment; table lookup is usually the fastest approach, and there is no need to generate the table with gain_table.xlsx.
- The gain_table.xlsx spreadsheet is located under `source/hobot-camera/drivers/sensor` in the system BSP source package.

### Driver Deployment Process

1. Go to the `source/hobot-camera/drivers` directory and run `make` to compile the sensor library.
2. Copy the generated `lib<sensor_name>.so.*` from `source/hobot-camera/debian/usr/hobot/lib/sensor` to `/usr/hobot/lib/sensor/` on the board.

**For vendor-specific implementations (init/start/stop/power, linear_data_init, gain_lut generation, aexp_gain/line/userspace_control), see:**

- [SmartSens Sensor Bring-Up](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/mipi/smartsens)

---

## Adding Camera App Code

Refer to `source/hobot-spdev/src/vp_sensors` in the BSP to configure MIPI, CIM, camera sensor, LPWM, ISP, etc. Fill in `vp_sensor_config_t` according to the sensor resolution, frame rate, and data format.

- **Source path**: `source/hobot-spdev/src/vp_sensors`
- **Deployment**: Copy the compiled get_vin_data, get_isp_data, etc. to the device for testing. For compilation instructions, see the example overview for the corresponding platform:

- [Sample Overview](/Advanced_development/multimedia_development/multimedia_sample/overview)

### vp_sensor_config_t Configuration Items

vp_sensor_config_t parameter configuration mainly includes: mipi configuration, camera sensor configuration, CIM configuration, LPWM configuration, and ISP configuration. For details, see [Data Structures](/Advanced_development/multimedia_development/multimedia_api/hbn_api).

---

## Running Sample Programs on the Board

- **get_vin_data**: Check the raw image quality and frame rate, and confirm there is no severe color cast and that colors match the real object. For usage, see sample_vin for the corresponding platform:

- [sample_vin Usage Instructions](/Advanced_development/multimedia_development/multimedia_sample/sample_vin)
- **get_isp_data**: View the YUV image and confirm there is no severe color cast or color inversion; fine-tuning is done during ISP debugging. For usage, see sample_isp for the corresponding platform:

- [sample_isp Usage Instructions](/Advanced_development/multimedia_development/multimedia_sample/sample_isp)

---

## ISP Image Debugging Preview and 2A Verification

- After get_vin_data / get_isp_data work normally, you can connect **hbplayer** to preview YUV and use **tuning_tool** for ISP debugging. For details, see [hbplayer and tuning_tool Usage Guide](/Advanced_development/multimedia_development/multimedia_api/isp_tuning_guide/hbplayer_tuning_tool).
- **2A verification (AE/AWB)**: Confirm that the exposure and gain registers written to the sensor match the spec; after switching AE to Manual, set aGain, dGain, and integrationTime, and verify by checking driver prints or reading registers via i2ctransfer.

---

## Summary

- This document is an **overview** of camera debugging: prepare hardware and software resources → configure dts → implement and deploy the sensor driver → configure and run the App → capture raw/ISP images on the board → ISP preview and 2A verification.
- Read the corresponding section for your sensor vendor to get coherent, actionable driver/App/verification instructions. For I2C, MIPI, sensor, and other issues, see [Camera Sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq).
