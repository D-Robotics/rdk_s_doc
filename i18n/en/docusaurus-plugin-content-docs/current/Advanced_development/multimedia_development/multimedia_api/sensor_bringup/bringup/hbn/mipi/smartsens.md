---
sidebar_position: 1
title: "SmartSens Sensor Bring-Up"
description: "SmartSens series sensor adaptation process (using sc132gs as an example)"
---

# SmartSens Sensor Bring-Up

- This document uses **sc132gs** as an example to explain the complete process of adapting a SmartSens series camera sensor.
- The process includes driver implementation, App configuration, and program verification. For general concepts and dts configuration, first read [Camera Debugging Guide](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview).

**Source Code Locations**

- **Driver interface implementation**: `source/hobot-camera/drivers/sensor/sc132gs/sc132gs_utility.c`
- **Gain table and Setting configuration**: `source/hobot-camera/drivers/sensor/sc132gs/inc/sc132gs_setting.h` (`gain_lut`, init/stream_on/stream_off register arrays)

---

## dts Configuration

- For dts configuration and verification of power-on and sensor ID detection, see [Modifying the Platform Device Tree](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview#modifying-the-platform-device-tree-dts)

---

## Driver

### sensor_module_t and File Naming

- File name: `sc132gs_utility.c`; struct/module name: `sc132gs`; library name: `libsc132gs.so.1.0.0`, deployed to `/usr/hobot/lib/sensor/` on the board.
- Interfaces to implement: init, deinit, start, stop, power_on, power_off, aexp_gain_control, aexp_line_control, userspace_control.

```c
#ifdef CAMERA_FRAMEWORK_HBN
SENSOR_MODULE_F(sc132gs, CAM_MODULE_FLAG_A16D8);
sensor_module_t sc132gs = {
        .module = SENSOR_MNAME(sc132gs),
#else
sensor_module_t sc132gs = {
        .module = "sc132gs",
#endif
        .init = sensor_init,
        .start = sensor_start,
        .stop = sensor_stop,
        .deinit = sensor_deinit,
        .power_on = sensor_poweron,
        .power_off = sensor_poweroff,
        .aexp_gain_control = sensor_aexp_gain_control,
        .aexp_line_control = sensor_aexp_line_control,
        .userspace_control = sensor_userspace_control,
};
```

### power_on

1. power_on controls sensor power-on via GPIO and must follow the power-on timing in the spec.
2. sensor_poweron is generally called in sensor_init and only needs to control XSHUTDN. The following is the sc132gs power_on code implementation:

  ![sc132gs power_on code implementation](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/smartsens/screenshot-20260210-145501.png)

```c
int sensor_poweron(sensor_info_t *sensor_info)
{
        int gpio, ret = RET_OK;
        if(sensor_info->gpio_num > 0) {
                for(gpio = 0; gpio < sensor_info->gpio_num; gpio++) {
                        if(sensor_info->gpio_pin[gpio] != -1) {
                                ret = vin_power_ctrl(sensor_info->gpio_pin[gpio],
                                                sensor_info->gpio_level[gpio]);
                                usleep(1 * 100 * 1000);  // 100ms
                                ret |= vin_power_ctrl(sensor_info->gpio_pin[gpio],
                                                1 - sensor_info->gpio_level[gpio]);
                                if(ret < 0) {
                                        vin_err("vin_power_ctrl fail\n");
                                        return -HB_CAM_SENSOR_POWERON_FAIL;
                                }
                                usleep(100 * 1000);  // 100ms
                        }
                }
        }
        return ret;
}
```

### power_off

1. power_off controls sensor power-off via GPIO and must follow the power-on timing in the spec.
2. sensor_poweroff is generally called in sensor_deinit and only needs to control XSHUTDN. The following is the sc132gs power_off code implementation:

```c
int sensor_poweroff(sensor_info_t *sensor_info)
{
        int gpio, ret = RET_OK;
        if(sensor_info->gpio_num > 0) {
                for(gpio = 0; gpio < sensor_info->gpio_num; gpio++) {
                        if(sensor_info->gpio_pin[gpio] != -1) {
                                ret = vin_power_ctrl(sensor_info->gpio_pin[gpio],
                                                                sensor_info->gpio_level[gpio]);
                                if(ret < 0) {
                                        vin_err("vin_power_ctrl fail\n");
                                        return -1;
                                }
                        }
                }
        }
        return ret;
}
```

### init

1. Write the sensor initialization register list to the sensor via the i2c write function; different resolutions use different setting arrays.
2. sc132gs_linear_data_init is used to fill in turning_data information.
3. sensor_init is called at hbn_camera_attach_to_vin.

```c
int sensor_init(sensor_info_t *sensor_info)
{
        int ret = RET_OK;
        int setting_size = 0;

        ret = sensor_poweron(sensor_info);
        if (ret < 0) {
                vin_err("%d : sensor reset %s fail\n", __LINE__, sensor_info->sensor_name);
                return ret;
        }
        switch(sensor_info->sensor_mode) {
        case NORMAL_M:
                vin_info("sc132gs in normal mode\n");
                setting_size = sizeof(sc132gs_linear_init_1088x1280_30fps_2lane_setting_master) / sizeof(uint32_t) / 2;
                ret = sensor_configure(sensor_info, sc132gs_linear_init_1088x1280_30fps_2lane_setting_master, setting_size);
                if (ret < 0) {
                        vin_err("%d : init %s fail\n", __LINE__, sensor_info->sensor_name);
                        return ret;
                }
                ret = sc132gs_linear_data_init_1088x1280(sensor_info);
                if (ret < 0) {
                        vin_err("%d : linear data init %s fail\n", __LINE__, sensor_info->sensor_name);
                        return ret;
                }
                break;
        case SLAVE_M:
                vin_info("sc132gs in slave mode\n");
                setting_size = sizeof(sc132gs_linear_init_1088x1280_30fps_setting_slave) / sizeof(uint32_t) / 2;
                ret = sensor_configure(sensor_info, sc132gs_linear_init_1088x1280_30fps_setting_slave, setting_size);
                if (ret < 0) {
                        vin_err("%d : init %s fail\n", __LINE__, sensor_info->sensor_name);
                        return ret;
                }
                ret = sc132gs_linear_data_init_1088x1280(sensor_info);
                if (ret < 0) {
                        vin_err("%d : linear data init %s fail\n", __LINE__, sensor_info->sensor_name);
                        return ret;
                }
                break;
        default:
                vin_err("not support mode %d\n", sensor_info->sensor_mode);
                ret = -RET_ERROR;
                break;
        }
        vin_info("sc132gs config success under %d mode\n\n", sensor_info->sensor_mode);
        return ret;
}
```

Here `sensor_configure` internally calls `vin_write_array` to write registers.

### deinit

1. deinit is generally called for sensor deinitialization; simply call power_off to power down.
2. sensor_deinit is called at hbn_camera_destroy or hbn_camera_detach_from_vin.

```c
int sensor_deinit(sensor_info_t *sensor_info)
{
        int ret = RET_OK;
        ret = sensor_poweroff(sensor_info);
        if (ret < 0) {
                vin_err("%d : deinit %s fail\n", __LINE__, sensor_info->sensor_name);
                return ret;
        }
        return ret;
}
```

### start

1. start writes the stream-on register 0x0100 as 0x01 to make the sensor output data.
2. sensor_start is called when the upper layer calls hbn_vflow_start.

  ![sc132gs start code implementation](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/smartsens/screenshot-20260210-204357.png)

```c
int sensor_start(sensor_info_t *sensor_info)
{
        int ret = RET_OK;
        int setting_size = 0;

        switch(sensor_info->sensor_mode) {
        case NORMAL_M:
        case SLAVE_M:
                setting_size = sizeof(sc132gs_stream_on_setting)/sizeof(uint32_t)/2;
                vin_info(" start linear mode, sensor_name %s, setting_size = %d\n", sensor_info->sensor_name, setting_size);
                ret = vin_write_array(sensor_info->bus_num, sensor_info->sensor_addr, 2,
                                setting_size, sc132gs_stream_on_setting);
                if(ret < 0) {
                        vin_err("start %s fail\n", sensor_info->sensor_name);
                        return ret;
                }
                break;
        }
        return ret;
}
```

### stop

1. stop writes the stream-off register 0x0100 as 0x00 to stop the sensor stream.
2. sensor_stop is called when the upper layer calls hbn_vflow_stop.

```c
int sensor_stop(sensor_info_t *sensor_info)
{
        int ret = RET_OK;
        int setting_size = 0;

        setting_size = sizeof(sc132gs_stream_off_setting) / sizeof(uint32_t) / 2;
        vin_info("sensor stop sensor_name %s, setting_size = %d\n", sensor_info->sensor_name, setting_size);
        ret = vin_write_array(sensor_info->bus_num, sensor_info->sensor_addr, 2,
                        setting_size, sc132gs_stream_off_setting);
        if (ret < 0) {
                vin_err("start %s fail\n", sensor_info->sensor_name);
                return ret;
        }
        return ret;
}
```

### ISP Configuration and linear_data_init

  ![ISP configuration and linear_data_init code implementation](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/smartsens/screenshot-20260210-151023.png)

  ![linear_data_init related code implementation](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/smartsens/screenshot-20260210-145837.png)


In `sc132gs_linear_data_init`, fill in tuning parameters:
- Read VTS from the sensor (registers 0x320e/0x320f) and calculate lines_per_second;
- exposure_time_max/min, analog_gain_max, digital_gain_max;
- Fill in bayer (sensor_data_bayer_fill, sensor_data_bits_fill);
- Set stream_ctrl; copy **again_lut** from `sc132gs_gain_lut` in `sc132gs_setting.h` to `turning_data.normal.again_lut`, then send it via ioctl.


Key parameter configuration:

- `lines_per_second = vts * sensor_info->fps`
- `exposure_time_max = vts - 8`  In the document this is FRM_LENGTH_LINES - 8, i.e., VTS - 8
- `analog_gain_max = 128 * 8192`: The gain quantization base is 8192 (2^13), indicating that the maximum usable LUT index is 128. The gain value issued by ISP AE divided by 8192, rounded down, is used as the index for table lookup.
- `digital_gain_max = 0`: Indicates this configuration does not use digital gain. To enable it, fill in `index value * 8192` (e.g., `159 * 8192`).
- `exposure_time_min = 1` The default minimum configuration is 1; the spec has no limit
- `sensor_data_bayer_fill(..., 10, BAYER_START_B, BAYER_PATTERN_RGGB)`; `sensor_data_bits_fill(..., 12)`. At position 0,0, BAYER_START is BAYER_START_B and BAYER_PATTERN is RGGB, raw10 format. sensor_data_bits_fill is only used in pwl mode; configuring 12 here is sufficient.
### aexp_gain_control


- For SmartSens sensor gain control, discrete levels + fine adjustment are generally used; table lookup is usually the fastest, and you can directly fill in agin_lut and dgain_lut from the generated table (no need to use gain_table.xlsx), which is convenient and fast.
- SmartSens uses **again + dgain** two LUTs, with registers AGAIN 0x3e08/0x3e09 and DGAIN 0x3e06/0x3e07. Table lookup is performed according to the again[0]/dgain[0] index issued by the ISP.

**Reference Documentation:**

  ![SmartSens gain LUT reference document screenshot](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/smartsens/screenshot-20260116-103909.png)


```c
static int sensor_aexp_gain_control(hal_control_info_t *info, uint32_t mode, uint32_t *again, uint32_t *dgain, uint32_t gain_num)
{
        const uint16_t AGAIN_LOW = 0x3e08;
        const uint16_t AGAIN_HIGH = 0x3e09;
        const uint16_t DGAIN_LOW = 0x3e06;
        const uint16_t DGAIN_HIGH = 0x3e07;
        char ana_gain = 0, ana_fine_gain = 0;
        char dig_gain = 0, dig_fine_gain = 0;
        int again_index = 0, dgain_index = 0;

        if (mode == NORMAL_M || mode == DOL2_M || mode == SLAVE_M) {
                if (again[0] >= sizeof(sc132gs_gain_lut)/sizeof(uint32_t))
                        again_index = sizeof(sc132gs_gain_lut)/sizeof(uint32_t) - 1;
                else
                        again_index = again[0];
                if (dgain[0] >= sizeof(sc132gs_dgain_lut)/sizeof(uint32_t))
                        dgain_index = sizeof(sc132gs_dgain_lut)/sizeof(uint32_t) - 1;
                else
                        dgain_index = dgain[0];

                ana_gain = (sc132gs_gain_lut[again_index] >> 8) & 0xFF;
                ana_fine_gain = sc132gs_gain_lut[again_index] & 0xFF;
                dig_gain = (sc132gs_dgain_lut[dgain_index] >> 8) & 0xFF;
                dig_fine_gain = sc132gs_dgain_lut[dgain_index] & 0xFF;

                vin_i2c_write8(info->bus_num, 16, info->sensor_addr, AGAIN_LOW, ana_gain);
                vin_i2c_write8(info->bus_num, 16, info->sensor_addr, AGAIN_HIGH, ana_fine_gain);
                vin_i2c_write8(info->bus_num, 16, info->sensor_addr, DGAIN_LOW, dig_gain);
                vin_i2c_write8(info->bus_num, 16, info->sensor_addr, DGAIN_HIGH, dig_fine_gain);
                if (mode == DOL2_M) {
                        vin_i2c_write8(info->bus_num, 16, info->sensor_addr, 0x3e12, ana_gain);
                        vin_i2c_write8(info->bus_num, 16, info->sensor_addr, 0x3e13, ana_fine_gain);
                        vin_i2c_write8(info->bus_num, 16, info->sensor_addr, 0x3e10, dig_gain);
                        vin_i2c_write8(info->bus_num, 16, info->sensor_addr, 0x3e11, dig_fine_gain);
                }
        } else {
                vin_err(" unsupport mode %d\n", mode);
        }
        return 0;
}
```

### aexp_line_control

The `aexp_line_control` function mainly implements exposure control, responsible for:
1. Receiving the exposure line count calculated and issued by the ISP 3A algorithm
2. Converting the exposure line count into sensor register values
3. Sending the configuration to the sensor exposure registers via i2c
4. Here the exposure registers are 0x3e00, 0x3e01, 0x3e02.

```c
static int sc132gs_ae_set(uint32_t bus, uint32_t addr, uint32_t line)
{
        const uint16_t EXP_LINE0 = 0x3e00;
        const uint16_t EXP_LINE1 = 0x3e01;
        const uint16_t EXP_LINE2 = 0x3e02;
        char temp0 = 0, temp1 = 0, temp2 = 0;
        uint32_t sline = line;
        if (sline >= 2560) sline = 2560;

        temp0 = (sline & 0xF000) >> 12;
        temp1 = (sline & 0x0FF0) >> 4;
        temp2 = (sline & 0x000F) << 4;
        vin_i2c_write8(bus, 16, addr, EXP_LINE0, temp0);
        vin_i2c_write8(bus, 16, addr, EXP_LINE1, temp1);
        vin_i2c_write8(bus, 16, addr, EXP_LINE2, temp2);
        return 0;
}

static int sensor_aexp_line_control(hal_control_info_t *info, uint32_t mode, uint32_t *line, uint32_t line_num)
{
        uint32_t val;
        if (mode == NORMAL_M || mode == SLAVE_M) {
                val = line[0];
                sc132gs_ae_set(info->bus_num, info->sensor_addr, val);
        } else if (mode == DOL2_M) {
                //todo
        } else {
                vin_err(" unsupport mode %d\n", mode);
        }
        return 0;
}
```

### userspace_control

- Here sensor_userspace_control is used for the Gain Control and Exposure Control switches.
- Used to troubleshoot flicker or image anomalies during hbplayer debugging; HAL_GAIN_CONTROL / HAL_LINE_CONTROL can be toggled to confirm the issue.

```c
static int sensor_userspace_control(uint32_t port, uint32_t *enable)
{
        vin_info("enable userspace gain control and line control\n");
        *enable = HAL_GAIN_CONTROL | HAL_LINE_CONTROL;
        return 0;
}
```

### Driver Deployment

1. Go to the `source/hobot-camera/drivers` directory and run `make` to compile.
2. Copy `source/hobot-camera/debian/usr/hobot/lib/sensor/libsc132gs.so.1.0.0` to `/usr/hobot/lib/sensor/` on the board.

---

## App Configuration

- Add the configuration for sc132gs in the path `source/hobot-spdev/src/vp_sensors/sc132gs/`.
- Configure mipi (lane, datatype, mipiclk, linelenth, framelenth, settle), camera (name, addr, sensor_mode, gpio, fps, width, height, format), vin_node_attr (mipi_rx, cim_isp_flyby, etc.), vin_ichn_attr, vin_ochn_attr (wstride, etc.), isp_attr, isp_ichn_attr, isp_ochn_attr.

- HTS/VTS can be read from registers 0x342/0x343, 0x340/0x341, or obtained from the Sensor FAE, or measured with an oscilloscope. For measurement methods, see [mipi-Parameter Determination](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq)
- For mipiclk, generally just ask the Sensor FAE; for the calculation method, see [MIPI CLK](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq)
- The rest are general configurations; refer to the documentation [Data Structures](/Advanced_development/multimedia_development/multimedia_api/hbn_api) to configure them.

### vp_sensor Configuration File: linear_1088x1280_raw10_30fps_2lane.c

- Configuration file path: `source/hobot-spdev/src/vp_sensors/sc132gs/linear_1088x1280_raw10_30fps_2lane.c`.
- Configuration struct name: `sc132gs_linear_1088x1280_raw10_30fps_2lane` (must be registered in vp_sensor_config_list). Main parameters are as follows:

| Configuration Item       | Parameter Name / Location                | Value Description                                      |
| ------------ | ---------------------------- | --------------------------------------------- |
| **Top Level**     | `config_file`                | `"linear_1088x1280_raw10_30fps_2lane.c"`      |
|              | `sensor_name`                | `"sc132gs-30fps"`                             |
|              | `chip_id_reg` / `chip_id`    | 0x3107 / 0x0132                               |
|              | `sensor_i2c_addr_list`       | {0x30, 0x33}                                  |
|              | `sensor_type`                | SLAVE_M (sensor_mode=6, internally converted to NORMAL_M by the driver) |
| **MIPI**     | `lane`                       | 2                                             |
|              | `datatype`                   | RAW10 (0x2B)                                  |
|              | `fps`                        | 30                                            |
|              | `mipiclk`                    | 2400 (Mbps)                                  |
|              | `width` / `height`           | 1088 / 1280                                   |
|              | `linelenth` / `framelenth`   | 1400 / 1500 (matches sensor HTS/VTS)              |
|              | `settle`                     | 20                                            |
|              | `channel_num`                | 1                                             |
| **Camera**   | `name` / `addr`              | "sc132gs" / 0x33                              |
|              | `sensor_mode`                | 6 (SLAVE_M)                                   |
|              | `format`                     | RAW10                                         |
|              | `gpio_enable` / `gpio_level` | Not configured (commented out, no GPIO control)                |
|              | `calib_lname`                | "lib_sc132gs_linear.so"                       |
| **VIN**      | `mipi_rx`                    | 0                                             |
|              | `cim_isp_flyby`              | 0 (offline)                                  |
| **VIN Output** | `wstride`                    | 1376                                          |
| **ISP**      | `hw_id` / `slot_id`          | 1 / 4                                         |
|              | `sched_mode`                 | 1 (manual scheduling)                              |
|              | `ddr_en`                     | 1                                             |


---

## Program Verification

1. **get_vin_data**: Confirm that the raw image has no severe color cast and the frame rate matches the configuration.
2. **get_isp_data**: Prepare and confirm that the YUV output is normal, with no color cast, etc.
3. **hbplayer**: Connect to preview on the board; see [hbplayer and tuning_tool Usage Guide](/Advanced_development/multimedia_development/multimedia_api/isp_tuning_guide/hbplayer_tuning_tool).
4. **tuning_tool**: After connecting tuning_tool to hbplayer, enter the command e, configure Manual AE, set aGain and integrationTime, and check the driver prints to verify that 0x3e08/0x3e09, 0x3e06/0x3e07, and 0x3e00-0x3e02 match the spec.

For common issues, see [Camera Sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq).
