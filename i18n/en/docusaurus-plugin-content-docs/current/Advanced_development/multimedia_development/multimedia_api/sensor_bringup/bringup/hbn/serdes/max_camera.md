---
sidebar_position: 2
title: "MAXIM GMSL Mono Camera Bring-Up"
description: "MAXIM sensor bring-up process (using AR0820[max9295a] + MAX96712 as an example)"
---


#  MAXIM GMSL Mono Camera Bring-Up

## Scope

- This document uses the **AR0820(max9295a) + MAX96712** YUV sensor as an example to explain the complete process for adapting MAXIM series GMSL sensors.
- The process covers driver implementation, App configuration, and program verification. For general concepts and dts configuration, please read [Camera Debugging Guide](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview) first.

:::note
This section uses the RDK S100 development board + AR0820 (SG8S-AR0820C-5300-G2A) module as an example. RDK S600 is basically the same; for other hardware platforms or camera modules, refer to the actual situation.
:::

**Source Code Locations**

- Sensor driver directory: `source/hobot-camera/drivers/sensor`
- ar0820 driver directory: `source/hobot-camera/drivers/sensor/ar0820std`
- serial driver directory: `source/hobot-camera/drivers/sensor/serial`
- deserial driver directory: `source/hobot-camera/drivers/deserial`

The GMSL camera sensor driver needs to implement content similar to the MIPI driver. Here, ar0820std is used as an example to explain the differences. The std driver is a sensor driver refactored and maintained long-term in later versions of HBN. It is recommended to refer to the std driver when adding new module configurations.

## dts Configuration

- GMSL dts involves vcon GMSL RX, poc_map, deserial nodes, etc. For the configuration method, refer to [Modify Platform Device Tree](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview#modifying-the-platform-device-tree-dts).

## Driver

### sensor_module_t and File Naming

- File name: `ar0820std_utility.c`; struct/module name: `ar0820std`; library name: `libar0820std.so.1.2.0`, deployed to `/usr/hobot/lib/sensor/` on the board.
- Interfaces to implement: `init`, `deinit`, `start`, `stop`, `power_on`, `power_off`.
- `CAM_MODULE_FLAG_A16D16` indicates 16-bit register address / 16-bit value (`REG16_VAL16`).

```c
SENSOR_MODULE_ECF(ar0820std, sensor_emode, sensor_config_index_funcs, CAM_MODULE_FLAG_A16D16);
sensor_module_t ar0820std = {
	.module = SENSOR_MNAME(ar0820std),
	.init = sensor_init,
	.start = sensor_start,
	.stop = sensor_stop,
	.deinit = sensor_deinit,
	.power_on = sensor_poweron,
	.power_off = sensor_poweroff,
	.get_sns_params = get_sns_info,
#ifdef CAM_DIAG
	.diag_nodes_init = sensor_diag_nodes_init,
#endif
};
```

Note that the `ar0820std` module **does not register** `aexp_gain_control` / `aexp_line_control` / `userspace_control`; see the three aexp sections below for the reason.

### sensor_emode

GMSL supports multiple modules with one driver, using the `sensor_emode` table to distinguish module differences (serial/sensor/eeprom I2C addresses, tuning lib, mclk, etc.). `extra_mode & 0xff` is used as the index.

`emode_data[]` has one entry per module. In this example, `extra_mode=5` corresponds to `SENSING_M25F120D4G3_S0R0T7`:

```c
static emode_data_t emode_data[MODE_TYPE_MAX] = {
	// ... other modules omitted
	[SENSING_M25F120D4G3_S0R0T7] = {
		.serial_addr = 0x40,		// serial i2c addr
		.sensor_addr = 0x10,		// sensor i2c addr
		.eeprom_addr = 0x50,		// eeprom i2c addr
		.serial_rclk_out = 0,		// 0: serial rclk disabl, 1: serial_rclk enable
		.rclk_mfp = 0,			// if serial_rclk_out = 1, the rclk output on rclk_mfp
	},
};
```

`sensor_emode[]` is registered with the `SENSOR_EMADD` macro, containing the version / tuning lib / lib version / emode_data pointer:

```c
static const sensor_emode_type_t sensor_emode[MODE_TYPE_NUM] = {
	// ... other modules omitted
	//D4: YUV422, S0: MAX9295A, R0: sensor module isp reset MFP0 T7: sensor frame sync MFP7
	SENSOR_EMADD(SENSING_M25F120D4G3_S0R0T7, "0.0.1", "lib_ar0820RGGB_pwl12_Sens_Fov30.so", "0.22.9.13", &emode_data[SENSING_M25F120D4G3_S0R0T7]),
	SENSOR_EMEND(),
};
```

For naming rules (for example, the meanings of `D4`/`S0`/`R0`/`T7`), see the emode_data section in [SerDes Module Overview](./debug_config.md).

![emode_data naming rules example](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/serdes_config/extra_mode_naming.png)

#### sensor_config_index_funcs

`config_index` uses bit operations to issue multiple optional configurations at once (embedded data / test pattern / flip / trigger mode). Each bit maps to a configuration function, and `sensor_config_do` calls them one by one according to the bits in the mask.

```c
#define CONFIG_INDEX_INIT ( \
		EMBEDDED_MODE | \
		TEST_PATTERN | \
		FLIP | \
		TRIG_STANDARD | \
		TRIG_SHUTTER_SYNC \
		)

static SENSOR_CONFIG_FUNC sensor_config_index_funcs[B_CONFIG_INDEX_MAX] = {
	[B_EMBEDDED_MODE] = sensor_config_index_embed_setting,
	[B_TEST_PATTERN] = sensor_config_index_test_pattern,
	[B_FLIP] = sensor_config_index_filp_setting,
	[B_MIRROR] = sensor_config_index_mirror_setting,
	[B_TRIG_STANDARD] = sensor_config_index_trig_mode,
	[B_TRIG_SHUTTER_SYNC] = sensor_config_index_trig_shutter_mode,
};
```

At the end of `ar0820_init`, `sensor_config_do(sensor_info, CONFIG_INDEX_INIT, sensor_config_index_funcs)` is called to issue the configurations. `sensor_config_do` iterates over each bit and calls the corresponding function when a bit is set in both the mask and config_index.

In this example, the app sets `config_index=512 (0x200)` = **bit9 = B_TRIG_SHUTTER_SYNC**, which corresponds to `sensor_config_index_trig_shutter_mode` and takes the shutter-sync trigger path (see the next section). For the meaning of each bit, see [config_index Configuration](./debug_config.md#config_index-configuration).

#### sensor_config_index_trig_shutter_mode

`sensor_config_index_trig_shutter_mode` is the implementation of `sensor_config_index_funcs[B_TRIG_SHUTTER_SYNC]`. It is called by `sensor_config_do` when bit9 of `config_index` is set. Purpose: configure the deserial and serial mfp to establish shutter-sync.

In this example, the YUV module (`SENSING_M25F120D4G3_S0R0T7`) only performs mfp configuration without writing sensor trigger registers, and returns immediately after configuration:

```c
static int32_t sensor_config_index_trig_shutter_mode(sensor_info_t *sensor_info)
{
	deserial_info_t *deserial_if = sensor_info->deserial_info;
	uint32_t trig_pin_num = 0;
	int32_t ser_trig_mfp;
	uint8_t gpio_id;
	maxdes_ops_t *maxops;
	uint8_t serial_addr = sensor_info->serial_addr & SHIFT_8BIT;

	// 1. Get maxim deserializer ops set
	maxops = DESERIAL_MAXOPS(deserial_if);
	// 2. Parse serializer trigger mfp number from emode (e.g., T7 -> 7)
	ser_trig_mfp = vin_sensor_emode_parse(sensor_info, 'T');
	// 3. Count configured trigger pins to determine gpio_id
	for (int32_t i = 0; i < DES_LINK_NUM_MAX; i++)
		if (TRIG_PIN(deserial_if, i) >= 0)
			trig_pin_num++;
	gpio_id = (trig_pin_num == 1) ? 1 : sensor_info->deserial_port;
	// 4. Configure deserializer TX mfp (send trigger)
	maxops->mfp_cfg(deserial_if, GPIO_TX_GMSL, gpio_id, sensor_info->deserial_port);
	// 5. Configure serializer RX mfp (receive trigger)
	max_serial_mfp_config(sensor_info->bus_num, serial_addr,
			ser_trig_mfp, GPIO_RX_GMSL, gpio_id);

	return RET_OK;
}
```

The general-layer interfaces used in the process are described below one by one.

**vin_sensor_emode_parse**

- Function: parse runtime parameters character by character from the emode string.
- Meaning: provided by the general layer (not by ar0820); the driver calls it to obtain trigger mfp / gpio / serial type / mclk values. Signature: `vin_sensor_emode_parse(sensor_info_t *, char)`.

| Character | Meaning |
| --- | --- |
| `T` | serial trigger mfp (for example, T7 → 7) |
| `G` | sensor trigger gpio |
| `S` | serial type (MAX9295A, etc.) |
| `M` | mclk (25 or 27) |

- Example (in this example, `T` is used to obtain the serial trigger mfp):

```c
ser_trig_mfp = vin_sensor_emode_parse(sensor_info, 'T');
if (ser_trig_mfp < 0) {
	vin_err("sensor_mode_parse trig pin fail\n");
	return ser_trig_mfp;
}
```

**DESERIAL_MAXOPS**

- Function: get the Maxim deserial operation set pointer (`maxdes_ops_t *`) from `deserial_info_t`.
- Meaning: macro `#define DESERIAL_MAXOPS(di) (&(DESERIAL_OPS(di)->max))`. `maxdes_ops_t` contains Maxim-specific operations such as `mfp_cfg` / `link_enable` / `remote_control` / `get_pipe_info`. Calling it on a non-Maxim deserial returns NULL, so a NULL check is required.
- Example:

```c
maxdes_ops_t *maxops = DESERIAL_MAXOPS(deserial_if);
if (maxops == NULL) {
	vin_err("maxops is NULL\n");
	return -1;
}
maxops->mfp_cfg(deserial_if, GPIO_TX_GMSL, gpio_id, sensor_info->deserial_port);
```

**TRIG_PIN**

- Function: get the trigger GPIO pin of the i-th link on the deserial.
- Meaning: macro `#define TRIG_PIN(d, i) (d->deserial_gpio[TRIG_GPIOARR_INDEX+(i)])`, where `i` ranges over `0..DES_LINK_NUM_MAX-1` (`DES_LINK_NUM_MAX = 4`). Returns the GPIO number, or `< 0` if not configured. The driver uses it to count how many links have triggers configured, which determines `gpio_id`.
- Example:

```c
uint32_t trig_pin_num = 0;
for (int32_t i = 0; i < DES_LINK_NUM_MAX; i++)
	if (TRIG_PIN(deserial_if, i) >= 0)
		trig_pin_num++;
```

**mfp_cfg**

- Function: configure the deserial's mfp (TX side of the trigger link).
- Meaning: function pointer in `maxdes_ops_t`, signature `int32_t (*mfp_cfg)(deserial_info_t *deserial_if, uint8_t mfp_mode, uint8_t gpio_id, uint8_t deserial_link)`. `mfp_mode` selects the direction: `GPIO_TX_GMSL = BIT(1)` means TX sends triggers toward GMSL, and `GPIO_RX_GMSL = BIT(2)` means RX. The max96712 implementation is `max96712_mfp_cfg`.
- Example:

```c
// deserializer TX: send trigger signal to serializer
maxops->mfp_cfg(deserial_if, GPIO_TX_GMSL, gpio_id, sensor_info->deserial_port);
```

**max_serial_mfp_config**

- Function: configure the gpio/mfp of the serial (such as MAX9295A) (RX side of the trigger link).
- Meaning: `int32_t max_serial_mfp_config(uint32_t bus, uint8_t slave_addr, uint8_t gpio_num, uint8_t gpio_mode, uint8_t gpio_id)`.
  - `gpio_num`: the serial mfp number to configure (that is, the return value of `vin_sensor_emode_parse('T')`).
  - `gpio_mode`: bit[0] output en, bit[1] tx-to-gmsl en, bit[2] rx-from-gmsl en, bit[4] output value. This example uses `GPIO_RX_GMSL = BIT(2)` (receive trigger from the serial).
  - `gpio_id`: the gpio_id to set when bit[1]/bit[2] is set, corresponding to `gpio_id` on the deserial side.
- Example (enabled at start, disabled at stop):

```c
// serializer RX: receive trigger from gmsl
max_serial_mfp_config(sensor_info->bus_num, serial_addr,
		ser_trig_mfp, GPIO_RX_GMSL, gpio_id);
// On stop, disable serializer trigger mfp (mode=0, gpio_id=0)
max_serial_mfp_config(sensor_info->bus_num, serial_addr,
		ser_trig_mfp, 0x00u, 0u);
```

### power_on

1. power_on controls sensor power-on through GPIO, following the power-on sequence in the spec.
2. `power_mode` controls whether to execute it; `power_delay` (unit: ms) controls the delay. sensor_poweron is generally called in sensor_init.

```c
static int32_t sensor_poweron(sensor_info_t *sensor_info)
{
	uint32_t gpio;
	int32_t ret = RET_OK;

	if(sensor_info->power_mode) {
		for(gpio = 0; gpio < sensor_info->gpio_num; gpio++) {
			if(sensor_info->gpio_pin[gpio] != -1) {
				ret = vin_power_ctrl((uint32_t)sensor_info->gpio_pin[gpio],
							sensor_info->gpio_level[gpio]);
				usleep(sensor_info->power_delay *1000);
				ret =  (int32_t)((uint32_t)ret | (uint32_t)vin_power_ctrl((uint32_t)sensor_info->gpio_pin[gpio],
							1-sensor_info->gpio_level[gpio]));
				if(ret < 0) {
					vin_err("vin_power_ctrl fail\n");
					return -HB_CAM_SENSOR_POWERON_FAIL;
				}
				usleep(100*1000);
			}
		}
	}
	return ret;
}
```

### power_off

power_off calls sensor_deinit to perform GPIO power-off:

```c
static int32_t sensor_poweroff(sensor_info_t *sensor_info)
{
	int32_t gpio, ret = RET_OK;

	ret = sensor_deinit(sensor_info);
	if (ret < 0) {
		vin_err("%s %s deinit failed\n", sensor_info->sensor_name, __func__);
	}

	return ret;
}
```

Inside sensor_deinit, power-off is performed via vin_power_ctrl according to power_mode:

```c
static int32_t sensor_deinit(sensor_info_t *sensor_info)
{
	int32_t ret = RET_OK;
	uint32_t gpio;

	if(sensor_info->power_mode) {
		for(gpio = 0; gpio < sensor_info->gpio_num; gpio++) {
			if(sensor_info->gpio_pin[gpio] != -1) {
				ret = vin_power_ctrl((uint32_t)sensor_info->gpio_pin[gpio],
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

1. init process: sensor_poweron → max_serial_init → YUV module check.
2. In this example, `extra_mode=5 (SENSING_M25F120D4G3_S0R0T7)` is a YUV module. It returns directly after `max_serial_init`, **without calling** sensor_mode_config_init, meaning it does not write sensor init settings or fill tuning data. Reason: the YUV sensor has its own ISP on the sensor side, so the board side does not need to initialize registers or perform tuning.
3. sensor_init is called at hbn_camera_attach_to_vin.

```c
static int32_t sensor_init(sensor_info_t *sensor_info)
{
	int32_t ret = RET_OK;
	int32_t setting_size = 0, i;
	pthread_t t1;

	ret = sensor_poweron(sensor_info);
	if (ret < 0) {
		vin_err("%d : sensor_poweron %s fail\n", __LINE__, sensor_info->sensor_name);
		return ret;
	}

	// serial init setting,i2cmap,
	ret = max_serial_init(sensor_info);
	if (ret < 0) {
		vin_err("serial init fail!\n");
		return ret;
	}

	/* RDK-S100 SENSING_M25F120D4G3_S0R0T7 no errb mfp link.
	 * And not need vlotage setting. */
	if ((sensor_info->extra_mode & 0xff) == SENSING_M25F120D4G3_S0R0T7) {
		return ret;
	}
	return ret;
}
```

This is the core difference between a YUV GMSL driver and a RAW MIPI driver: RAW sensors usually need to write the init setting array from settings + fill linear_data tuning, while YUV sensors usually contain firmware and a built-in ISP chip, so both are skipped.

### deinit

1. deinit performs deinitialization and GPIO power-off. sensor_deinit is called at hbn_camera_destroy or hbn_camera_detach_from_vin.

For the code, see the sensor_deinit implementation in the [power_off](#power_off) section.

### start

1. start makes the sensor output streams. In this example, `config_index=512 = B_TRIG_SHUTTER_SYNC`, so it takes the TRIG branch, where `sensor_config_do` calls `sensor_config_index_trig_shutter_mode` to configure the deserial/serial mfp (see [sensor_config_index_trig_shutter_mode](#sensor_config_index_trig_shutter_mode)).
2. The YUV module returns directly after mfp configuration, **without writing stream_on registers** — stream output is driven by hardware shutter-sync trigger rather than software writing 0x0100.
3. sensor_start is called at hbn_vflow_start.

```c
static int32_t sensor_start(sensor_info_t *sensor_info)
{
	deserial_info_t *deserial_if = sensor_info->deserial_info;
	int32_t bus;

	if (deserial_if == NULL) {
		vin_err("no deserial here\n");
		return -1;
	}
	bus = deserial_if->bus_num;

	if (sensor_info->config_index & TRIG_STANDARD ||
	    sensor_info->config_index & TRIG_SHUTTER_SYNC) {
		// In this example config_index=512 matches TRIG_SHUTTER_SYNC, entering this branch
		ret = sensor_config_do(sensor_info, TRIG_STANDARD | TRIG_SHUTTER_SYNC,
				sensor_config_index_funcs);
		// -> Only calls sensor_config_index_trig_shutter_mode (bit9)
		// -> YUV module: return after configuring mfp, without writing stream_on register
	}
	return ret;
}
```

### stop

1. stop stops the sensor stream. In this example, `config_index=512 = B_TRIG_SHUTTER_SYNC`, so it takes the TRIG branch.
2. The YUV module takes a special path in the TRIG branch: it **does not write stream_off registers** (code comment "no stream off setting") and only calls `max_serial_mfp_config` to disable the serial trigger mfp.
3. sensor_stop is called at hbn_vflow_stop.

```c
static int32_t sensor_stop(sensor_info_t *sensor_info)
{
	deserial_info_t *deserial_if = sensor_info->deserial_info;
	int32_t serial_addr = sensor_info->serial_addr;
	int32_t ser_trig_mfp;

	if (deserial_if == NULL) {
		vin_err("no deserial here\n");
		return -1;
	}

	if ((sensor_info->config_index & TRIG_SHUTTER_SYNC) ||
	    (sensor_info->config_index & TRIG_STANDARD)) {
		/* RDK-S100 SENSING_M25F120D4G3_S0R0T7 yuv sensor, no stream off setting. */
		if ((sensor_info->extra_mode & 0xff) == SENSING_M25F120D4G3_S0R0T7) {
			// Disable serializer trigger mfp (mode=0, gpio_id=0), without writing stream_off register
			ser_trig_mfp = vin_sensor_emode_parse(sensor_info, 'T');
			if (ser_trig_mfp < 0) {
				vin_err("sensor_mode_parse trig pin fail\n");
				return ser_trig_mfp;
			}
			ret = max_serial_mfp_config(sensor_info->bus_num, serial_addr,
					ser_trig_mfp, 0x00u, 0u);
			return ret;
		}
	}
	return ret;
}
```


### aexp_gain_control

The YUV sensor app configures `isp_attr=NULL`; images are processed by the sensor-side ISP, and the board side does not perform gain control. Therefore, the `ar0820std` module **does not register** the `aexp_gain_control` interface.


### aexp_line_control

Same as aexp_gain_control: the board side does not control exposure line count for YUV sensors, so the module does not register `aexp_line_control`.

### userspace_control

Same as above: YUV sensors have no gain/line switch requirements, so the module does not register `userspace_control`.

### Driver Deployment

1. Enter the `source/hobot-camera/drivers` directory and run `make` to compile.
2. Copy `source/hobot-camera/debian/usr/hobot/lib/sensor/libar0820std.so.1.2.0` to `/usr/hobot/lib/sensor/` on the board.

## App Configuration

- Add the configuration for ar0820std in the path `source/hobot-spdev/src/vp_sensors/ar0820c/`.
- Differences between YUV and RAW configurations:
  - `sensor_type = SENSOR_TYPE_GMSL_YUV`.
  - `isp_attr` / `isp_ichn_attr` / `isp_ochn_attr` / `ynr_attr = NULL` (using the sensor's built-in ISP).
  - Additional `deserial_config` (max96712 + link_desp + poc_cfg) and `poc_config` (addr + poc_map).
  - `calib_lname = "disable"` (no ISP tuning for YUV).
- For general configurations, refer to [Data Structures](/Advanced_development/multimedia_development/multimedia_api/hbn_api).

### vp_sensor Configuration File: linear_1920x1080_yuv_30fps_1lane.c

- Configuration file path: `source/hobot-spdev/src/vp_sensors/ar0820c/linear_1920x1080_yuv_30fps_1lane.c`.
- Configuration struct name: `ar0820std_linear_1920x1080_yuv_30fps_1lane` (must be registered in vp_sensor_config_list). Main parameters are as follows:

| Configuration Item    | Parameter Name                      | Value Description                                      |
| --------- | --------------------------- | --------------------------------------------- |
| Top level      | `config_file`               | `linear_1920x1080_yuv_30fps_1lane.c`          |
|           | `sensor_name`               | `ar0820std-1080p30`                           |
|           | `chip_id_reg` / `chip_id`   | 0 / 0x0820                                    |
|           | `sensor_i2c_addr_list`      | `{0x10}`                                      |
|           | `sensor_type`               | SENSOR_TYPE_GMSL_YUV                          |
| Camera    | `name` / `addr`             | `ar0820std` / 0x13                            |
|           | `eeprom_addr`               | 0x53                                          |
|           | `serial_addr`               | 0x43                                          |
|           | `sensor_mode`               | 0x5                                           |
|           | `extra_mode`                | 5 (SENSING_M25F120D4G3_S0R0T7, YUV module)     |
|           | `config_index`              | 512                                          |
|           | `fps`                       | 30                                            |
|           | `width` / `height`          | 1920 / 1080                                   |
|           | `calib_lname`               | `disable`                                      |
| POC       | `addr` / `poc_map`          | 0x28 / 0x1320                                 |
| Deserial  | `name` / `addr`             | `max96712` / 0x29                             |
|           | `link_desp[0..3]`           | `ar0820std:5@512`                             |
| VIN node  | `bus_main` / `bus_second`   | 3 / 3                                         |
|           | `mipi_rx`                   | 4                                             |
|           | `vc_index`                  | 3                                             |
|           | `cim_isp_flyby`             | 0 (offline)                                  |
|           | `ipi_channels`              | 1                                             |
| VIN output  | `ddr_en`                    | 1                                             |
|           | `wstride` / `vstride`       | 0 / 0                                         |
|           | `pack_mode`                 | 1                                             |
|           | `pingpong_ring`             | 1                                             |
| ISP       | `isp_attr` etc.               | NULL                                          |

## Program Verification

1. **get_vin_data**: confirm that the YUV image is displayed normally and the frame rate matches the 30 fps configuration.

For common questions, see [Camera Sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq).
