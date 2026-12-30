---
sidebar_position: 3
title: "MAXIM GMSL Stereo Camera Bring-Up"
description: "MAXIM GMSL stereo sensor bring-up process (using the OG05D1S ×2 + MAX9295D + MAX96712 stereo module as an example)"
---


#  MAXIM GMSL Stereo Camera Bring-Up

## Scope

- This document uses the **OG05D1S ×2 (KK stereo module KKC5M01) + MAX9295D + MAX96712** RAW sensor as an example to explain the adaptation process for a stereo module with "two sensors on one GMSL link".
- Compared with the mono process (see [MAXIM GMSL Mono Camera Bring-Up](./max_camera.md)), the stereo differences are concentrated in three areas:
  1. **Sensor driver**:
    - Two mode_types (emode) distinguish the left and right eyes; the two sensors share one serializer
    - Serializer initialization is moved down into the serial module and is not called in the sensor driver
  2. **App configuration: vp_sensors**:
    - One vp_sensor configuration each for left and right, with staggered `addr`, and `extra_mode` corresponding one-to-one to the driver's left/right emodes
    - `sensor_group_count = 2`: used by the SDK multimedia sample programs for parameter validation; formal user programs can ignore it
  3. **Application**:
    - SDK sample program: calls functions implemented in `vp_sensors.c` to concatenate `link_desp` at runtime per link (`+` separates multiple sensors on the same link) and allocate VCs.
    - User's own program: configures fixed `link_desp` and VCs according to the actual connected sensors (refer to **Scenario 4** and **Scenario 5** in [SerDes Module Overview](./debug_config.md#link_desp))
- For general concepts and dts configuration, please read [Camera Debugging Guide](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview) first.

:::note
This section uses the RDK S100 / S600 development board + KK stereo OG05D1S (KKC5M01) module as an example. For other hardware platforms or camera modules, refer to the actual situation.
:::

**Source Code Locations**

- og05d1s driver directory: `source/hobot-camera/drivers/sensor/og05d1sstd`
- serial driver directory: `source/hobot-camera/drivers/sensor/serial/max9295d`
- deserial driver directory: `source/hobot-camera/drivers/deserial/max96712`
- App configuration vp_sensors directory: `source/hobot-spdev/src/vp_sensors/og05d1sstd`
- Sample program directory: `source/hobot-multimedia-samples/debian/app/multimedia_samples/sample_vin`
src/deserial/
## Stereo Module Information
You must obtain the stereo module information before configuring the driver and vp_sensors.

### Hardware Block Diagram
![KKC5M01 hardware block diagram](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/KKC5M01.png)
### Serializer Pin Assignment

The pin assignment of the MAX9295D serializer on the KK stereo module is as follows (source: serializer hardware interface configuration table provided by KK; the remarks column is reproduced verbatim):

| Pin | Net | Remarks |
| --- | --- | --- |
| MFP0 | IMU_FSIN | IMU sync input/output |
| MFP1 | IMU_FSOUT | IMU sync output (reserved) |
| MFP2 | EEPROM_WP | EEPROM write protect |
| MFP3 | CAMR1_RESET | SENSOR1 reset |
| MFP4 | CFG0 | Serializer I2C address selection 0X80 |
| MFP5 | CFG1 | Serializer COAX, GMSL2, 6Gbps mode selection |
| MFP6 | CAMR1_INTR | SENSOR1 error interrupt output (INTR, ERRB) |
| MFP7 | FSYNC | SENSOR1, SENSOR2 PWM sync |
| MFP8 | CAMR2_RESET | SENSOR2 reset |
| MFP9 | CAMR2_INTR | SENSOR2 error interrupt output (INTR, ERRB) |
| MFP10 | IMU_RST | IMU reset pin |
| MFP11 | IMU_I2C_SDA | IMU I2C/UART_RX (reserved) |
| MFP12 | IMU_I2C_SCL | IMU I2C/UART_TX (reserved) |
| MFP13 | IMU_ACCEL_INT1 | IMU ACCEL interrupt |
| MFP14 | IMU_GYRO_INT3 | IMU GYRO interrupt |
| MFP15 | I2C_SDA | Sensor_L, Sensor_R, EEPROM, IMU |
| MFP16 | I2C_SCL | Sensor_L, Sensor_R, EEPROM, IMU |

Pins in the table directly related to driver configuration:

- MFP3 (CAMR1_RESET) / MFP8 (CAMR2_RESET) are the reset pins of SENSOR1 / SENSOR2, corresponding to `R3` / `R8` in emode, i.e., SENSOR1 is the left eye (slot A) and SENSOR2 is the right eye (slot B);
- MFP7 (FSYNC) is the sync signal for SENSOR1 and SENSOR2, corresponding to `T7` in emode;
- MFP4 (CFG0) selects the serializer I2C address. 0X80 in the table is the 8-bit write address for 7-bit address 0x40, consistent with `serial_addr = 0x40` in `emode_data`;
- MFP15 / MFP16 form the I2C bus shared by the two sensors, EEPROM, and IMU. These devices are forwarded through the serializer to the same bus on the SoC side, so the `addr` configured in the left/right App configurations must be staggered (see the [emode_data](#emode_data) section).

### Module I2C Address Allocation

The I2C device addresses in the KK stereo module are as follows (the I2C addresses are 8-bit write addresses from the original KK document; the 7-bit addresses are converted values):

| Module | Model | I2C Address (8-bit) |  I2C Address (7-bit) |
| --- | --- | --- | --- |
| Sensor_1 | OG05D10 | 0X6C | 0x36 |
| Sensor_2 | OG05D10 | 0X20 | 0x10 |
| Serializer | MAX9295D | 0x80(8bit) | 0x40 |
| EEPROM | FM24C64DA1 | 0XA0(8bit) | 0x50 |
| IMU | IMU611E | 0X30(8bit) | 0x18 |

`emode_data` depends on this table:
1. Sensor_1 / Sensor_2 correspond to the left/right `sensor_addr` (0x36 / 0x10)
2. EEPROM corresponds to `eeprom_addr = 0x50`
3. MAX9295D corresponds to `serial_addr = 0x40`

## dts Configuration

- GMSL dts involves vcon GMSL RX, poc_map, deserial nodes, etc., the same as for mono. For the configuration method, refer to [Modify Platform Device Tree](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview#modifying-the-platform-device-tree-dts).

## Sensor Driver
### Enumerations and Variables
#### sensor_module_t


- Interfaces to implement: `init`, `deinit`, `start`, `stop`, `power_on`, `power_off`.
- OG05D1S is a RAW12 sensor and uses the board-side ISP, so it **additionally registers** `aexp_line_gain_control` / `awb_cct_control` / `userspace_control` (the mono YUV module ar0820std does not register these three interfaces; see [MAXIM GMSL Mono Camera Bring-Up](./max_camera.md) for the differences).
- `CAM_MODULE_FLAG_A16D8` indicates 16-bit register address / 8-bit value (REG16_VAL8).
- File name: `og05d1sstd_utility.c` (emode enumeration and settings are in `og05d1sstd_setting.h`); struct/module name: `og05d1sstd`; library name: `libog05d1sstd.so.1.0.0`, deployed to `/usr/hobot/lib/sensor/` on the board.

```c
SENSOR_MODULE_ECF(og05d1sstd, sensor_emode, sensor_config_index_funcs, CAM_MODULE_FLAG_A16D8);
sensor_module_t og05d1sstd = {
    .module     = SENSOR_MNAME(og05d1sstd),
    .init       = sensor_init,
    .start      = sensor_start,
    .stop       = sensor_stop,
    .deinit     = sensor_deinit,
    .power_on   = sensor_poweron,
    .power_off  = sensor_poweroff,
    .aexp_line_gain_control = sensor_aexp_line_gain_control,
    .awb_cct_control = sensor_awb_cct_control,
    .userspace_control = sensor_userspace_control,
};
```

#### mode_type

On the driver side, a stereo module is modeled as **one driver library + two emodes**: slot A (left eye) / slot B (right eye). The enumeration is defined in `og05d1sstd_setting.h`, and the enumeration value is the `extra_mode` in the vp_sensors configuration:

```c
enum OG05D1S_MODE_TYPE {
    KKC5M01_A_M24F190D12P0A2_S5N4R3T7E5 = 0,  /* sensor A raw12 DCG */
    KKC5M01_B_M24F190D12P0A2_S5N4R8T7E5 = 1,  /* sensor B raw12 DCG */
    OG05D1S_MODE_MAX,
    OG05D1S_MODE_NUM = OG05D1S_MODE_MAX + 1,
};
```

The enumeration names are decoded according to the actual module (for general field rules, see [SerDes Module Overview](./debug_config.md#emode_data-configuration)):

| Field | Meaning |
| --- | --- |
| `KKC5M01` | Module vendor and module model (KK stereo OG05D1S module) |
| `A` / `B` | **Stereo slot**: A = left eye, B = right eye (the two OG05D1S sensors on the same GMSL link) |
| `M24` | Sensor mclk 24MHz (the module has its own crystal oscillator, so `serial_rclk_out = 0`) |
| `F190` / `D12` | Lens FOV 190°; output RAW12 |
| `P0A2` / `E5` | Vendor-defined extended fields, not parsed by the general framework |
| `S5` | Serializer type MAX9295D (the two sensors share this serializer in a stereo setup) |
| `N4` | Serializer-side MIPI 4 lanes |
| `R3` / `R8` | **The reset pins of the two sensors differ**: left eye reset connects to serializer MFP3, right eye reset connects to MFP8 (see [Serializer Pin Assignment](#serializer-pin-assignment) for the complete pin assignment) |
| `T7` | Serializer MFP7 (FSYNC) triggers synchronized exposure; left and right eyes share the same trigger link (see [Serializer Pin Assignment](#serializer-pin-assignment)) |

Note that the two emodes differ only in the `A/B` and `R3/R8` segments — the hardware connections of the two sensors are completely identical except for the reset pins, so they share the same init settings, stream on/off settings, and tuning library, with only the I2C address and reset information distinguished by emode.

Mapping between `extra_mode` and left/right eyes:

| extra_mode | Enum | Meaning | Default sensor I2C address | Corresponding App configuration |
| --- | --- | --- | --- | --- |
| 0 | `KKC5M01_A_M24F190D12P0A2_S5N4R3T7E5` | Left eye (slot A) | 0x36 | `linear_2592x1944_raw12_30fps_left.c` (addr 0x36) |
| 1 | `KKC5M01_B_M24F190D12P0A2_S5N4R8T7E5` | Right eye (slot B) | 0x10 | `linear_2592x1944_raw12_30fps_right.c` (addr 0x37) |

#### emode_data

```c
/* KK dual og05d1s stereo module: two OG05D1S sensors behind one MAX9295D
 * serializer on a single GMSL link; slot A / slot B are two emodes of this
 * driver and the serializer is initialized once per link group by
 * libmax9295d.so (serial module), NOT by this driver. */
static emode_data_t emode_data[OG05D1S_MODE_MAX] = {
    [KKC5M01_A_M24F190D12P0A2_S5N4R3T7E5] = {
        .serial_addr  = 0x40,   /* MAX9295D at 7-bit 0x40 on i2c-0 */
        .sensor_addr  = 0x36,   /* Sensor A, 7-bit 0x36 on i2c-0 */
        .eeprom_addr  = 0x50,   /* EEPROM at 7-bit 0x50 (remote side) */
        .serial_rclk_out = 0,   /* rclk disabled (sensor has dedicated 24MHz XTAL) */
        .rclk_mfp     = 0,
    },
    [KKC5M01_B_M24F190D12P0A2_S5N4R8T7E5] = {
        .serial_addr  = 0x40,
        .sensor_addr  = 0x10,   /* Sensor B, 7-bit 0x10 on i2c-0 */
        .eeprom_addr  = 0x50,
        .serial_rclk_out = 0,
        .rclk_mfp     = 0,
    },
};

static const sensor_emode_type_t sensor_emode[OG05D1S_MODE_NUM] = {
	SENSOR_EMADD(KKC5M01_A_M24F190D12P0A2_S5N4R3T7E5, "0.0.1", "lib_KK_dual_og05d1s_PWL.so", "0.26.9.1", &emode_data[KKC5M01_A_M24F190D12P0A2_S5N4R3T7E5]),
	SENSOR_EMADD(KKC5M01_B_M24F190D12P0A2_S5N4R8T7E5, "0.0.1", "lib_KK_dual_og05d1s_PWL.so", "0.26.9.1", &emode_data[KKC5M01_B_M24F190D12P0A2_S5N4R8T7E5]),
    SENSOR_EMEND(),
};
```

- Left and right eyes share the same MAX9295D (`serial_addr` is the same), the same EEPROM, and the same tuning library `lib_KK_dual_og05d1s_PWL.so`; the only difference is `sensor_addr`.
- `sensor_addr` in `emode_data` (A: 0x36 / B: 0x10) is the device's **default** I2C address, used during address remapping. The final address accessed on the SoC side is specified by `addr` in the App configuration (for the remapping mechanism, see [SerDes Module Overview](./debug_config.md#emode_data-configuration)). **The `addr` configured in the left/right App configurations must be staggered** (0x36 / 0x37 in this example); otherwise, the two sensors will have address conflicts on the same I2C bus.

### Callback Functions

#### init

Compared with the mono GMSL driver, the init of the stereo og05d1sstd has two key differences:

1. **Does not call max_serial_init**: The two sensors share one MAX9295D, and the serializer is **initialized only once** per link by the serial module (`serial/max9295d/`, deployed as `libmax9295d.so`). If the sensor driver initialized the serializer in each init, the right-eye init would overwrite the serializer configuration already done by the left eye. Therefore, `sensor_init` only operates on its own sensor.
2. **RAW sensors must issue init settings and fill tuning data** (YUV modules such as ar0820std skip both):

```c
static int32_t sensor_init(sensor_info_t *sensor_info)
{
	int ret = RET_OK;
	// The index within the group is filled in by the framework after parsing the '+' token of link_desp (left: 0/2, right: 1/2)
	vin_info("%s init [%d/%d]: bus %d port %d sensor 0x%02x serial 0x%02x extra_mode %d\n",
			sensor_info->sensor_name, sensor_info->group_sensor_index,
			sensor_info->group_sensor_count, ...);

	// 1. Init setting for this sensor (left and right share the same array; only sensor_addr differs)
	int setting_size = sizeof(og05d1s_raw12_DCG_init_setting) / sizeof(uint32_t) / 2;
	ret = vin_write_array(sensor_info->bus_num, sensor_info->sensor_addr,
			SENSOR_REG_WIDTH, setting_size, (uint32_t *)og05d1s_raw12_DCG_init_setting);
	if (ret < 0) { ... return ret; }

	// 2. Fill ISP tuning data: PWL mode, VMAX/HMAX, exposure/gain range, bayer RGGB, stream on/off registers
	{
		sensor_tuning_data_t tuning_data;
		// ... filling omitted
		tuning_data.mode = PWL_M;
		tuning_data.sensor_data.VMAX = OG05D1S_DCG_RAW12_30FPS_VTS;
		tuning_data.sensor_data.HMAX = OG05D1S_DCG_RAW12_30FPS_HTS;
		sensor_data_bayer_fill(&tuning_data.sensor_data, 12, (uint32_t)BAYER_START_B, (uint32_t)BAYER_PATTERN_RGGB);
		memcpy(stream_on, og05d1s_stream_on_setting, sizeof(og05d1s_stream_on_setting));
		memcpy(stream_off, og05d1s_stream_off_setting, sizeof(og05d1s_stream_off_setting));
		ret = vin_sensor_tuning_init(sensor_info, &tuning_data);
		if (ret < 0) { ... return -RET_ERROR; }
	}

	// 3. Send optional config in config_index (in this example, the trigger sync chain, see previous section)
	ret = sensor_config_do(sensor_info, CONFIG_INDEX_INIT, sensor_config_index_funcs);
	return ret;
}
```

- GPIO power-on is performed by the `power_on`/`power_off` interfaces registered by the module (together with the dts `gpio_pin` / `gpio_level` / `power_mode` configuration); `sensor_init` does not call poweron internally (different from ar0820std, which calls sensor_poweron in init).
- sensor_init is called at the camera attach stage (hbn_camera_attach_to_deserial in the sample program get_multi_vin_data), once for each of the left and right eyes, with `extra_mode` selecting the A/B emodes respectively.

#### start / stop

- For RAW sensors, software writes stream registers to start/stop the stream (in contrast, YUV shutter-sync modules do not write stream registers).
- Key point for stereo: **each slot only operates on its own sensor** — start/stop writes stream on/off settings only to its own `sensor_addr`, and left and right eyes do not affect each other:

```c
static int32_t sensor_start(sensor_info_t *sensor_info)
{
	int32_t setting_size = sizeof(og05d1s_stream_on_setting) / sizeof(uint32_t) / 2;

	/* Start this slot's own sensor only */
	ret = vin_write_array(sensor_info->bus_num, sensor_info->sensor_addr,
			SENSOR_REG_WIDTH, setting_size, og05d1s_stream_on_setting);
	if (ret < 0) { ... return -HB_CAM_I2C_WRITE_FAIL; }
	usleep(1000);
	return ret;
}
```

Similarly, `sensor_stop` writes `og05d1s_stream_off_setting`. sensor_start / sensor_stop are called at hbn_vflow_start / hbn_vflow_stop.

#### power_on / power_off / deinit

- `power_on` / `power_off` power the sensor on/off via `vin_power_ctrl` following the GPIO sequence, in the same way as mono (see [MAXIM GMSL Mono Camera Bring-Up](./max_camera.md#power_on)).
- `deinit` is an **empty implementation**: in a stereo module, power is managed per whole link by POC, and reset is handled by the serial module through serializer MFP (R3/R8), so the sensor driver does not need to power down separately in deinit.

```c
int sensor_deinit(sensor_info_t *sensor_info)
{
    (void)sensor_info;
    return 0;
}
```

#### sensor_config_index_funcs

`CONFIG_INDEX_INIT` is the same as in the mono RAW driver; in this example only the trigger sync path is present:

```c
#define CONFIG_INDEX_INIT ( \
			TRIG_STANDARD | \
			TRIG_SHUTTER_SYNC \
			)

static SENSOR_CONFIG_FUNC sensor_config_index_funcs[B_CONFIG_INDEX_MAX] = {
    [B_TRIG_SHUTTER_SYNC]  = sensor_config_index_trig_mode,
    [B_TRIG_EXTERNAL]      = sensor_config_index_trig_mode,
};
```

In this example, the App sets `config_index=512 (0x200)` = **bit9 = B_TRIG_SHUTTER_SYNC**, so `sensor_config_do` calls `sensor_config_index_trig_mode` to configure the deserial TX / serial RX mfp, forwarding the SoC LPWM trigger waveform through the GMSL reverse channel to the sensor-side FSYNC — left and right eyes share the T7 trigger link, ensuring synchronized exposure of the two sensors (a prerequisite for stereo matching). For the meaning of each bit, see [config_index Configuration](./debug_config.md#config_index-configuration).

```c
static int32_t sensor_config_index_trig_mode(sensor_info_t *sensor_info)
{
    // ... variable declarations and null checks omitted
    // 1. Get maxim deserial operation set
    maxops = DESERIAL_MAXOPS(deserial_if);
    // 2. Parse serial trigger mfp number from emode (T7 → 7)
    ser_trig_mfp = vin_sensor_emode_parse(sensor_info, 'T');
    // 3. Count configured trigger pins to determine gpio_id
    for (int32_t i = 0; i < DES_LINK_NUM_MAX; i++)
        if (TRIG_PIN(deserial_if, i) >= 0)
            trig_pin_num++;
    if (trig_pin_num == 1)
        gpio_id = 1;
    else
        gpio_id = sensor_info->deserial_port;
    // 4. deserial TX mfp configuration (send trigger)
    ret = maxops->mfp_cfg(deserial_if, GPIO_TX_GMSL, gpio_id, sensor_info->deserial_port);
    // 5. serial RX mfp configuration (receive trigger)
    ret = max_serial_mfp_config(sensor_info, ser_trig_mfp, GPIO_RX_GMSL, gpio_id);
    return 0;
}
```

For descriptions of the general-layer interfaces in the process (`vin_sensor_emode_parse` / `DESERIAL_MAXOPS` / `TRIG_PIN` / `mfp_cfg` / `max_serial_mfp_config`), see [MAXIM GMSL Mono Camera Bring-Up](./max_camera.md#sensor_config_index_trig_shutter_mode).

#### 2A Related Callbacks

RAW sensors use the board-side ISP, so all three interfaces **must be registered** (the opposite of the YUV mono ar0820std):

- `aexp_line_gain_control`: writes exposure/gain registers in PWL mode, using group hold + manual launch to ensure a set of registers takes effect atomically in the same frame;
- `awb_cct_control`: writes sensor-side WB gain registers (three groups 0x55e0~0x5de7);
- `userspace_control`: reports user-space controllable items `HAL_AWB_CCT_CONTROL + HAL_AE_LINE_GAIN_CONTROL`.

### Driver Deployment
1. Enter the RDK root directory and run `./mk_debs.sh hobot-camera` to compile and package
2. Transfer the generated deb package `out/product/deb_packages/hobot-camera_*_arm64.deb` to the RDK development board
3. On the development board, run `dpkg -i hobot-camera_*_arm64.deb` to install the deb package

## App Configuration: vp_sensors

- Configuration directory: `source/hobot-multimedia-samples/debian/app/multimedia_samples/vp_sensors/og05d1sstd/`. Stereo requires **two** configurations:
  - `linear_2592x1944_raw12_30fps_left.c` → `og05d1sstd_linear_2592x1944_raw12_30fps_left` (left eye)
  - `linear_2592x1944_raw12_30fps_right.c` → `og05d1sstd_linear_2592x1944_raw12_30fps_right` (right eye)
- Both configurations must be registered **simultaneously** in vp_sensor_config_list, and both must be selected together at runtime (see the whole-group check).
- For general configurations, refer to [Data Structures](/Advanced_development/multimedia_development/multimedia_api/hbn_api).

### Left/Right Eye Differences

The two configurations are completely identical except for the following three fields (each holds its own static struct):

| Configuration Item | left (left eye) | right (right eye) | Description |
| --- | --- | --- | --- |
| `camera_config.addr` | 0x36 | 0x37 | Access address on the SoC side, **must be staggered** (default addresses 0x36 / 0x10 are provided by emode; the right eye is remapped to 0x37 through the serializer) |
| `camera_config.extra_mode` | 0 | 1 | Correspond to the driver's `KKC5M01_A` (left eye) / `KKC5M01_B` (right eye) mode_types |
| `deserial_config.link_desp[i]` | `"og05d1sstd:0@512"` | `"og05d1sstd:1@512"` | Static default value; the actual link is overwritten by the sample program at runtime (see the next section) |

### Main Parameters

Taking the left configuration as an example (the right configuration has the same values except for the differing items):

| Configuration Item    | Parameter Name                      | Value Description                                        |
| --------- | --------------------------- | ----------------------------------------------- |
| Top level      | `config_file`               | `linear_2592x1944_raw12_30fps_left.c` / `_right.c` |
|           | `sensor_name`               | `og05d1sstd-30fps`                              |
|           | `chip_id_reg` / `chip_id`   | 0 / 0xA55A (GMSL does not probe chip-id, bypass)    |
|           | `sensor_type`               | SENSOR_TYPE_GMSL_RAW                            |
|           | `sensor_group_count`        | 2 (whole stereo group, used by the sample program for condition checks)             |
| Camera    | `name` / `addr`             | `og05d1sstd` / 0x36 (left), 0x37 (right)           |
|           | `eeprom_addr`               | 0x50                                            |
|           | `serial_addr`               | 0x40 (MAX9295D shared by left and right eyes)                   |
|           | `sensor_mode`               | 0x5 (GMSL mode)                                |
|           | `extra_mode`                | 0 (left) / 1 (right), corresponding to the driver's left/right emodes          |
|           | `config_index`              | 512 (B_TRIG_SHUTTER_SYNC, stereo synchronized exposure)        |
|           | `fps`                       | 30                                              |
|           | `width` / `height`          | 2592 / 1944                                     |
|           | `calib_lname`               | `lib_KK_dual_og05d1s_PWL.so` (shared by left and right eyes)      |
| Deserial  | `name` / `addr`             | `max96712` / 0x29                               |
| VIN node  | `bus_main` / `bus_second`   | 3 / 3                                           |
|           | `mipi_rx`                   | 4 (same mipi_rx for left and right eyes, differentiated by VC)             |
|           | `vc_index`                  | Both statically 0; allocated at runtime by link_desp token (left 0 / right 1) |
|           | `cim_isp_flyby`             | 0 (offline)                                    |
|           | `ipi_channels`              | 1                                               |
|           | `lpwm_attr`                 | 30 fps period 33333µs trigger waveform (fsync trigger source)     |
| VIN output  | `ddr_en`                    | 1                                               |
|           | `wstride`                   | 3904 (align32(2592×12/8)=3888→3904, aligned with ISP) |
|           | `pack_mode`                 | 1                                               |
|           | `pingpong_ring`             | 1                                               |
| ISP       | `isp_attr` etc.               | Non-NULL (hw_id 3 / slot_id 4); RAW uses the board-side ISP  |

### Parameters Required by SDK Sample Programs
Because the SDK supports multiple SerDes modules and modules are hot-pluggable, the following three steps are added to adapt to this dynamic plugging (not required in customers' formal programs).

#### sensor_group_count Check

`sensor_group_count = 2` tells the sample program that this module has 2 sensors on **the same link**. `get_multi_vin_data` counts the number of sensors actually running on each link; if it differs from `sensor_group_count`, it reports an error and exits, avoiding a "mono-only" half-configured state:

```c
// check: the multi-camera module of the serdes interface(single link) needs
// to be configured on both sides, refuse to run only part of its sensors
if((sensor_cfg->sensor_group_count >= 2) &&
	(g_des_perlink_sensor_count[des_idx][link_port] != sensor_cfg->sensor_group_count)){
	printf("[sensor %s] The module includes %d sensors, but only %d is running\n",
		sensor_cfg->camera_config->name, sensor_cfg->sensor_group_count,
		g_des_perlink_sensor_count[des_idx][link_port]);
	return -1;
}
```

Therefore, when running the sample program, the left and right configurations must be selected together; selecting only one results in `The module includes 2 sensors, but only 1 is running` and exits.

#### link_desp Concatenation

The sample program processes multiple sensors on the same (mipi_rx, link_port) in pipeline order: the 1st sensor **writes** link_desp, and from the 2nd sensor onward it **appends** a `+` token:

```c
g_des_perlink_sensor_count[mipi_rx][g_pipeline_info[i].link_port]++;
if(g_des_perlink_sensor_count[mipi_rx][g_pipeline_info[i].link_port] == 1){
	vp_deserial_config_update_idx(mipi_rx, camera_config, lpwm_chn_attr, link_port);
}else{
	/* 2nd+ sensor of a multi-sensor serdes module: append as a '+' token */
	vp_deserial_config_desp_append_idx(mipi_rx, camera_config, link_port);
	has_serdes_stereo = 1;
}
```

The two update/append operations generate `"%.32s:%d@%d"` and `"+%.32s:%d@%d"` (name:extra_mode@config_index), respectively. In this example, the final link_desp is:

```text
og05d1sstd:0@512+og05d1sstd:1@512
```
The `+` token indicates multiple sensors on the same link, and each token carries its own `extra_mode` and `config_index`.

#### VC Allocation
VC allocation is performed after link_desp concatenation in the previous section and before creating the deserial and vin nodes, in two steps:
1. The sample program calls `vp_deserial_vc_alloc_idx` once for each deserial in use, allocating uniformly in link_desp token order;
2. Before creating the vin node for each pipeline, it calls `vp_deserial_vc_get_idx` to look up the VC allocated to this sensor by `extra_mode`, and fills it into `cim_attr.vc_index`.

Interface implementation: `source/hobot-spdev/src/vp_sensors/vp_sensors.c`
Sample program call: `sample_vin/get_multi_vin_data/get_multi_vin_data.c`.

## Program Verification

### Simultaneously Capturing Stereo Images
 **get_multi_vin_data**: When link_desp is configured as `og05d1sstd:0@512+og05d1sstd:1@512` (the two sides of the `+` correspond to the left and right eyes, respectively), it indicates that the current link is connected to one stereo module.
    ```sh
     ./get_multi_vin_data -c "sensor=22 link=0" -c "sensor=23 link=0"
        Using index:22  sensor_name:og05d1sstd-30fps  config_file:linear_2592x1944_raw12_30fps_left.c
        Using index:23  sensor_name:og05d1sstd-30fps  config_file:linear_2592x1944_raw12_30fps_right.c
        Pipeline index 0:
                Sensor index: 0
                Sensor name: og05d1sstd-30fps
                Active mipi host: 0
        Pipeline index 1:
                Sensor index: 0
                Sensor name: og05d1sstd-30fps
                Active mipi host: 0
        Verbose: 1
        Deserial[0] link vc alloc info:
                [link_port:0] [slot0 extra_mode 0 -> vc start 0 count 1] [slot1 extra_mode 1 -> vc start 1 count 1]
                [link_port:1] no sensor
                [link_port:2] no sensor
                [link_port:3] no sensor
        [vin node init] sensor(og05d1sstd-30fps) fix vin ipi info: vc_index:0 ipi_channels:1
        [vin node init] sensor(og05d1sstd-30fps) fix vin ipi info: vc_index:1 ipi_channels:1
        Deserial[0] link info:
                [link_port:0] og05d1sstd:0@512+og05d1sstd:1@512
                [link_port:1] no sensor
                [link_port:2] no sensor
                [link_port:3] no sensor
        deserial_config:29_max96712, des_handle:148274
        Created deserial for mipi_rx=0, des_fd=148274
        Dumping RAW data: handle 34661, resolution: 2592x1944 (stride: 3904), size: 7589376, frame id: 1, timestamp: 444916626088275, sys_timestamp: 1781118698640969225
        Dumping RAW data: handle 100197, resolution: 2592x1944 (stride: 3904), size: 7589376, frame id: 1, timestamp: 444916626109350, sys_timestamp: 1781118698640989825
        Dump image to file(handle_34661_chn0_2592x1944_stride_3904_frameid_1_ts_444916626088275.raw), size(7589376) succeeded
        Dump image to file(handle_100197_chn0_2592x1944_stride_3904_frameid_1_ts_444916626109350.raw), size(7589376) succeeded
    ```
### Capturing Only One Camera
 **get_vin_data**: When link_desp is configured as `og05d1sstd:0@512+og05d1sstd:0@512` (the configurations on both sides of the `+` are completely identical), it indicates that only one camera of the stereo module is running.
    ```sh
    ./get_vin_data -s 22 -l 0
        Using index:22  sensor_name:og05d1sstd-30fps  config_file:linear_2592x1944_raw12_30fps_left.c
        Deserial[0] link info:
                [link_port:0] og05d1sstd:0@512+og05d1sstd:0@512
                [link_port:1] no sensor
                [link_port:2] no sensor
                [link_port:3] no sensor
        vc_index:0
        deserial_config:,29,max96712, des_handle:82738

        ***************  Command Lists  ***************
        g      -- get single frame
        l      -- get a set frames
        q      -- quit
        h      -- print help message

        Command: g
        Dumping RAW data: handle 34661, resolution: 2592x1944 (stride: 3904), size: 7589376, frame id: 25, timestamp: 444703303660200, sys_timestamp: 1781118485318540650
        Dump image to file(handle_34661_chn0_2592x1944_stride_3904_frameid_25_ts_444703303660200.raw), size(7589376) succeeded

        Command:
    ```
For common questions, see [Camera Sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq).
