---
sidebar_position: 1
title: "SerDes Module Overview"
description: "Sensor/Deserial/ configuration design: extra_mode, config_index, and debug configuration"
---

# SerDes Module Overview

## Module Classification

Classified by the number of sensors connected to a single link:
1. Mono module: one sensor corresponds to one serializer
2. Stereo module: two sensors share the same serializer
### Mono
A mono sensor module contains only one sensor. Take the KK mono module as an example:
![Mono module diagram](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/single_module.png)
### Stereo
A sensor module contains two sensors. Take the KK stereo module as an example:
![Stereo module diagram](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/stereo_module.png)
## Configuration

The GMSL camera sensor driver needs to implement content similar to the MIPI driver. Here, ar0820std is used as an example to explain the differences. The std driver is a sensor driver refactored and maintained long-term in later versions of HBN. It is recommended to refer to the std driver when adding new module configurations.

For the standardized SerDes sensor library, the first specification is the usage rules for the SerDes sensor custom configuration fields `extra_mode` and `config_index`, which are used to define module information and function configurations, respectively.

### emode_data Configuration

![emode_data naming rules](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/serdes_config/extra_mode_naming.png)


The following is an example definition for ar0820std:

```c
static emode_data_t emode_data[MODE_TYPE_MAX] = {
    // ...
    [SENSING_M25F120D4G3_S0R0T7] = {
        .serial_addr = 0x40,       // serial i2c addr
        .sensor_addr = 0x10,       // sensor i2c addr
        .eeprom_addr = 0x50,       // eeprom i2c addr
        .serial_rclk_out = 0,      // 0: serial rclk disable, 1: serial_rclk enable
        .rclk_mfp = 0,             // if serial_rclk_out = 1, rclk output on rclk_mfp
    },
};
```

Usually, one deserializer connects to multiple serializers and sensors. These serializers and sensors may be identical hardware with the same I2C addresses. To distinguish each serializer and sensor, their I2C addresses need to be remapped. The `*_addr` fields in `emode_data` provide the default I2C address of the device during the I2C address remapping process. The new mapped address is customized by the application program through `*_addr`.

```c
void vp_update_camera_config(const camera_config_t *camera_config_in, camera_config_t *camera_config_out, int link_port){
	camera_config_out->addr = (uint8_t)(camera_config_in->addr + 1 + link_port);
	camera_config_out->serial_addr = (uint8_t)(camera_config_in->serial_addr + 1  + link_port);
	camera_config_out->eeprom_addr = (uint8_t)(camera_config_in->eeprom_addr + 1  + link_port);
}
```

The code above is from app src/vp_sensors/vp_sensors.c.
Different sensors and serializers must be remapped to different addresses; otherwise, the deserializer cannot communicate with them if they have the same address. Therefore, eeprom_addr, serial_addr, and addr are dynamically set based on link_port.


In a SerDes module, the mclk required by the sensor can be provided by the serializer or by an external crystal oscillator:

- Provided by the serializer: set `serial_rclk_out` to 1 and configure `rclk_mfp` to the corresponding mfp index. Currently, the software only supports configuring MFP4 (Maxim serializers also usually provide MFP4 as the mclk output).
- Provided by an external crystal oscillator: configure both `serial_rclk_out` and `rclk_mfp` to 0.

### emode (extra_mode) Configuration

```c
static const sensor_emode_type_t sensor_emode[MODE_TYPE_NUM] = {
    SENSOR_EMADD(SUNNY_M25F120D12G3_S1R8T2, "0.0.1", "lib_CA82GB_pwl12_WS_Fov120.so", "0.22.10.20", &emode_data[SUNNY_M25F120D12G3_S1R8T2]),
    SENSOR_EMADD(SENSING_M27F120D12G3_S0R0T7, "0.0.1", "lib_ar0820RGGB_pwl12_Sens_Fov30.so", "0.22.9.13", &emode_data[SENSING_M27F120D12G3_S0R0T7]),
    SENSOR_EMADD(SUNNY_M25F120D12G3_S0R8T7E0, "0.0.1", "lib_CA82GB_pwl12_WS_Fov120.so", "0.22.10.20", &emode_data[SUNNY_M25F120D12G3_S0R8T7E0]),
    SENSOR_EMADD(GALAXY_M25F120D12G2_S1R5T3E0, "0.0.1", "lib_CW_A82GB_A120_065_L_W20.so", "0.24.4.24", &emode_data[GALAXY_M25F120D12G2_S1R5T3E0]),
    SENSOR_EMADD(GALAXY_M25F30D12G2_S1R5T3E0, "0.0.1", "lib_CW_A82GB_A30_017_L_W20.so", "0.24.4.28", &emode_data[GALAXY_M25F30D12G2_S1R5T3E0]),
    // D4: YUV422, S0: MAX9295A, R0: sensor module isp reset MFP0, T7: sensor frame sync MFP7
    SENSOR_EMADD(SENSING_M25F120D4G3_S0R0T7, "0.0.1", "lib_ar0820RGGB_pwl12_Sens_Fov30.so", "0.22.9.13", &emode_data[SENSING_M25F120D4G3_S0R0T7]),
    SENSOR_EMEND(),
};
```

:::note
The implementation above indicates that the ar0820std driver library supports 5 ar0820 modules. For its `extra_mode=0` configuration (`SUNNY_M25F120D12G3_S1R8T2`):

- Vendor: SUNNY; MCLK=25M, Fov=120, Datetype=RAW12, TrigGPIO=GPIO3
- Serializer: MAX96717; ResetPIN=MFP8, TrigPIN=MFP2
- Driver library implementation version for this module: 0.0.1
- Tuning library adapted for this module: `lib_CA82GB_pwl12_WS_Fov120.so`, with minimum version requirement 0.22.10.20
- Extended information is a structure located at: `&emode_data[SUNNY_M25F120D12G3_S1R8T2]`
:::


In the HBN code, an emode field such as `SENSING_M25F120D4G3_S0R0T7` is used to parse the basic module information. This field must be filled in according to the actual module. The basic parsing rules are as follows:

The text before the first `*` is the module vendor name, which can be customized. The text after the first `*` is parsed based on key characters:

| Field | Meaning                                                                                                                         | Example        |
| ---- | ---------------------------------------------------------------------------------------------------------------------------- | ----------- |
| M    | Frequency (MHz) at which the serializer outputs mclk to the sensor. When serial_rclk_out and rclk_mfp are enabled and correctly configured, the serializer outputs the corresponding mclk | M25 = 25MHz |
| F    | FOV size of the module lens, allowing logic in the driver to differ by lens                                                                    | F30         |
| S    | Serializer type: S0 = MAX9295A, S1 = MAX96717, S2 = MAX96717F                                                                 | S0          |
| D    | Sensor output datatype: D4 = YUV422 (0x1e), D8 = RAW8 (0x2a), D10 = RAW10 (0x2b), D12 = RAW12 (0x2c)                      | D12         |
| N    | Number of serializer MIPI lanes; default is 4 lanes                                                                                       | N4          |
| R    | Configures which serializer GPIO resets the sensor or the module's internal ISP. For example, R0 means the serializer uses MFP0 GPIO for reset                                     | R0          |
| T    | Configures which serializer GPIO triggers synchronized sensor exposure. For example, T7 means the serializer uses MFP7 to trigger synchronized sensor exposure                                         | T7          |
| L    | Configures the serializer link rate. 3Gbps or 6Gbps can be selected based on actual hardware. For example, L3 = 3Gbps. If not configured, the software automatically configures the maximum rate based on the serializer model | L3          |
| I    | Indicates whether the sensor interface is DVP. I1 = DVP interface, I0 or not configured = MIPI interface                                                      | I0          |

:::note
"0.0.1" and "0.22.9.13" are the sensor driver version and the ISP tuning library .so version, respectively, which can be ignored during the initial bring-up phase.

"lib_ar0820RGGB_pwl12_Sens_Fov30.so" is the default ISP tuning library .so selected by the emode. The user program can also specify the tuning library name through calib_lname, which takes precedence over the configuration in emode.
:::

### config_index Configuration

The HBN framework uses the config_index field to configure functions such as writing emb data, configuring mirror/flip, and setting sensor exposure.

```c
static SENSOR_CONFIG_FUNC sensor_config_index_funcs[B_CONFIG_INDEX_MAX] = {
    [B_EMBEDDED_MODE] = sensor_config_index_embed_setting,
    [B_TEST_PATTERN] = sensor_config_index_test_pattern,
    [B_FLIP] = sensor_config_index_filp_setting,
    [B_MIRROR] = sensor_config_index_mirror_setting,
    [B_TRIG_STANDARD] = sensor_config_index_trig_mode,
    [B_TRIG_SHUTTER_SYNC] = sensor_config_index_trig_shutter_mode,
};
```

```c
typedef enum CONFIG_INDEX_B {
    B_AE_DISABLE,
    B_AWB_DISABLE,
    B_TEST_PATTERN,
    B_DPHY_PORTB,
    B_DPHY_COPY,
    B_EMBEDDED_MODE,
    B_EMBEDDED_DATA,
    B_TRIG_SOURCE,
    B_TRIG_STANDARD,
    B_TRIG_SHUTTER_SYNC,
    B_TRIG_EXTERNAL,
    B_DUAL_ROI,
    B_MIRROR,
    B_FLIP,
    B_PWL_24BIT,
    B_CONFIG_INDEX_MAX,
} camera_sensor_config_index_t;
```

In the user program, the config_index field indicates which functions the module selects. The corresponding value is configured according to `1 << CONFIG_INDEX_B`. For example, if `B_TRIG_STANDARD` is selected, config_index is set to 256.


`config_index` is configured by bit after standardization to enable optional general functions that are not commonly used. Its main characteristics are:

- The function applies to most modules.
- It is an optional function; its main impact is adding the related configuration operations.

| BIT   | HEX    | NUM   | NAME              | MACRO             | Description                                 | FUNCTION                                                                  |
| ----- | ------ | ----- | ----------------- | ----------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| 0     | 0x1    | 1     | ae_disable        | AE_DISABLE        | Disable AE control in user space           | 0: enable AE control<br/>1: disable AE control                            |
| 1     | 0x2    | 2     | awb_disable       | AWB_DISABLE       | Disable AWB control in user space          | 0: enable AWB control<br/>1: disable AWB control                          |
| 2     | 0x4    | 4     | test_pattern      | TEST_PATTERN      | Enable the sensor's testpattern output      | 0: disable test pattern<br/>1: enable test pattern                        |
| 3     | 0x8    | 8     | dphy_portb        | DPHY_PORTB        | Enable DES DPHY copy to PORTB        | 0: disable csi PORTB (default PORTA)<br/>1: enable csi PORTB (only PORTB) |
| 4     | 0x10   | 16    | dphy_copy         | DPHY_COPY         | Enable DES DPHY copy            | 0: disable csi copy (only one csi)<br/>1: enable csi copy (PORTA+PORTB)   |
| 5     | 0x20   | 32    | embedded_mode     | EMBEDDED_MODE     | Enable the sensor's embedded data mode | 0: embedded mode disable<br/>1: embedded mode enable (EEMB)               |
| 6     | 0x40   | 64    | embedded_data     | EMBEDDED_DATA     | Enable the sensor's embedded data         | 0: disable embedded data output<br/>1: enable embedded data output        |
| 7     | 0x80   | 128   | trig_source       | TRIG_SOURCE       | Trigger source selection                           | 0: trigger source from SoC<br/>1: trigger source from MCU                 |
| 8     | 0x100  | 256   | trig_standard     | TRIG_STANDARD     | Enable standard sync mode                     | 0: disable standard sync<br/>1: enable standard sync                      |
| 9     | 0x200  | 512   | trig_shutter_sync | TRIG_SHUTTER_SYNC | Enable shutter sync mode                 | 0: disable shutter sync<br/>1: enable shutter sync                        |
| 10    | 0x400  | 1024  | trig_external     | TRIG_EXTERNAL     | Enable external sync mode                     | 0: disable external sync<br/>1: enable external sync                      |
| 11    | 0x800  | 2048  | dual_roi          | DUAL_ROI          | Enable ROI dual-VC output              | 0: disable sensor dual roi output<br/>1: enable sensor dual roi output    |
| 12    | 0x1000 | 4096  | mirror            | MIRROR            | Enable sensor horizontal mirror              | 0: disable mirror<br/>1: enable mirror                                    |
| 13    | 0x2000 | 8192  | flip              | FLIP              | Enable sensor vertical flip              | 0: disable flip<br/>1: enable flip                                        |
| 14    | 0x4000 | 16384 | pwl_24bit         | PWL_24BIT         | Enable sensor special 24-bit width           | 0: disable 24bit PWL<br/>1: enable 24bit PWL                              |
| 15    | 0x8000 | 32768 | pdaf              | PDAF              | Enable PDAF function                        | 0: disable PDAF<br/>1: enable PDAF                                        |
| 16-31 | ...    |       |                   |                   |                                      |                                                                           |

:::note
The above configurations are defined in code at: `inc/develop/camera_mod_sensor_data.h`, `inc/develop/camera_mod_sensor_cfbit.h`

For details on how EMBEDDED_MODE / EMBEDDED_DATA control the two EMB modes, see [EMB DATA Reception and Parsing](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/features/emb_data).

| EMBEDDED_MODE | EMBEDDED_DATA | Description                                  |
| ------------- | ------------- | ------------------------------------- |
| 1             | 0             | EEMB mode                         |
| 0             | 1             | IEMB mode                             |
:::


:::note
- Module hardware usually corresponds one-to-one with `extra_mode`.
- Same type of module but different hardware connections (for example, different PINs) → treated as different hardware; add a new extra_mode.
- Same module but different Datatype configuration → treated as different hardware; add a new extra_mode.
- Same module but different configuration requirements/code paths:
  - Use `config_index` to distinguish configurations.
:::


### deserial Configuration

| Field                                                   | Description                                                                                                                                                                                                                      |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name[CAMERA_MODULE_NAME_LEN]                           | Deserial name, such as max96712                                                                                                                                                                                                |
| addr                                                   | Deserial device address                                                                                                                                                                                                         |
| gpio_mfp[CAMERA_DES_GPIO_MAX]                          | MFP GPIO function selection. Common values: CAMERA_DES_GPIO_TRIG0=0, TRIG1=1, TRIG2=2, TRIG3=3. For example, .gpio_mfp[CAMERA_DES_GPIO_TRIG0] = 5 means the LPWM trigger signal output by the SoC is connected to deserializer MFP5 pin                                         |
| link_desp[CAMERA_DES_LINKMAX][CAMERA_DES_PORTDESP_LEN] | Configuration description of the module connected to each Link. Needed for multi-process use and optional for single-process use. Format: name:extra_mode@config_index. For example, strcpy(g_deserial_config[0].link_desp[0], "ar0820std:5@256") means port0 selects the ar0820 module with emode 5 and config_index 256 |
| poc_cfg_t                                              | See POC configuration                                                                                                                                                                                                             |
| mipi_config_t                                          | See the corresponding MIPI camera configuration. Pay attention to extra_mode and config_index                                                                                                                                                         |
| end_flag                                               | Fixed to DESERIAL_CONFIG_END_FLAG                                                                                                                                                                                           |

#### **gpio_mfp**

gpio_mfp is commonly used for synchronized exposure of multiple sensors

It tells the deserial library which MFP pin of MAX96712 the board-side LPWM trigger signal is physically connected to, so that the exposure trigger waveform output by the SoC can be forwarded through the SerDes reverse channel to the sensor-side FSYNC, achieving synchronized exposure of multiple cameras.

#### **link_desp**

link_desp describes the connection relationships of multiple links. It is an array of strings, and the user program needs to describe the corresponding extra_mode and config_index for each link to run the corresponding module configuration.
The following are several common cases showing the mapping between links and VCs.

##### **Scenario 1**: Four mono cameras

Four serial cameras are connected to PortA, PortB, PortC, and PortD of max96712.

| Port  | Module        | extra_mode | config_index |
| ------- | ----------- | ---------- | ------------ |
| PortA   | ar0820std   | 5          | 512          |
| PortB   | ovx3cstd    | 4          | 16896        |
| PortC   | ar0820std   | 5          | 512          |
| PortD   | sc1336_gmsl | 0          | 256          |


link_desp configuration:

```c
static deserial_config_t deserial_config = {
    .name = "max96712",
    .link_desp[0] = "ar0820std:5@512",
    .link_desp[1] = "ovx3cstd:4@16896",
    .link_desp[2] = "ar0820std:5@512",
    .link_desp[3] = "sc1336_gmsl:0@256",
    ...
};
```

VC allocation:

| Port  | Module        | VC |
| ------ | ----------- | -- |
| PortA  | ar0820std   | 0  |
| PortB  | ovx3cstd    | 1  |
| PortC  | ar0820std   | 2  |
| PortD  | sc1336_gmsl | 3  |


##### **Scenario 2**: Two mono cameras on PortB + PortD
Two serial cameras are connected to PortB and PortD of max96712.

| Port  | Module        | extra_mode | config_index |
| ------ | ----------- | ---------- | ------------ |
| PortB  | ovx3cstd    | 4          | 16896        |
| PortD  | sc1336_gmsl | 0          | 256          |


link_desp configuration:

```c
static deserial_config_t deserial_config = {
    .name = "max96712",
    .link_desp[1] = "ovx3cstd:4@16896",
    .link_desp[3] = "sc1336_gmsl:0@256",
    ...
};
```

VC allocation:

| Port  | Module        | VC |
| ------ | ----------- | -- |
| PortB  | ovx3cstd    | 0  |
| PortD  | sc1336_gmsl | 1  |


##### **Scenario 3**: Two mono cameras on PortA + PortC
Two serial cameras are connected to PortA and PortC of max96712.


| Port  | Module      | extra_mode | config_index |
| ------ | --------- | ---------- | ------------ |
| PortA  | ar0820std | 5          | 512          |
| PortC  | ar0820std | 5          | 512          |

```c
static deserial_config_t deserial_config = {
    .name = "max96712",
    .link_desp[0] = "ar0820std:5@512",
    .link_desp[2] = "ar0820std:5@512",
    ...
};
```

VC allocation:

| Port  | Module      | VC |
| ------ | --------- | -- |
| PortA  | ar0820std | 0  |
| PortC  | ar0820std | 1  |

##### **Scenario 4**: One mono camera + one stereo camera
Two serial cameras are connected to PortA and PortC of max96712, where PortA is mono and PortC is stereo.

Note that one stereo camera occupies two VCs.


| Port  | Module      | extra_mode | config_index |
| ------ | --------- | ---------- | ------------ |
| PortA  | ar0820std | 5          | 512          |
| PortC  | og05d1sstd stereo| 0 and 1       | 512          |

```c
static deserial_config_t deserial_config = {
    .name = "max96712",
    .link_desp[0] = "ar0820std:5@512",
    .link_desp[2] = "og05d1sstd:0@512+og05d1sstd:1@512",
    ...
};
```

VC allocation:

| Port  | Module      | VC |
| ------ | --------- | -- |
| PortA  | ar0820std | 0  |
| PortC  | og05d1sstd stereo | 1 and 2  |

##### **Scenario 5**: Two stereo cameras
Two serial cameras are connected to PortA and PortB of max96712, where PortA is stereo and PortB is stereo.

Note that one stereo camera occupies two VCs.


| Port  | Module      | extra_mode | config_index |
| ------ | --------- | ---------- | ------------ |
| PortA  | og05d1sstd stereo| 0 and 1       | 512          |
| PortB  | og05d1sstd stereo| 0 and 1       | 512          |

```c
static deserial_config_t deserial_config = {
    .name = "max96712",
    .link_desp[0] = "og05d1sstd:0@512+og05d1sstd:1@512",
    .link_desp[1] = "og05d1sstd:0@512+og05d1sstd:1@512",
    ...
};
```

VC allocation:

| Port  | Module      | VC |
| ------ | --------- | -- |
| PortA  | og05d1sstd stereo | 0 and 1  |
| PortB  | og05d1sstd stereo | 2 and 3  |

### lpwm Configuration

#### lpwm_attr_t
| Field | Type | Description | Typical value | Default value | Range |
| --- | --- | --- | --- | --- | --- |
| `lpwm_chn_attr` | `lpwm_chn_attr_t[LPWM_CHN_NUM]` | Per-channel configuration | — | — | — |

This indicates which LPWM channel is used, i.e., the board-side LPWM output channel. Confirm from the schematic which MFP pin of the deserializer it is connected to. The gpio_mfp below configures which MFP pin of MAX96712 the board-side LPWM trigger signal from the library is physically connected to.
lpwm_chn_attr_t contains the configuration parameters for each LPWM channel.


#### lpwm_chn_attr_t
| Field | Type | Description | Typical value | Default value | Range |
| --- | --- | --- | --- | --- | --- |
| `enable` | `uint32_t` | Enable this channel | 0 | 0 | `0` / `1` |
| `trigger_source` | `uint32_t` | Trigger source selection | 0 | 0 | `0` / `1` |
| `trigger_mode` | `uint32_t` | Trigger mode | 0 | 0 | `0` / `1` |
| `period` | `uint32_t` | Period | — | — | — |
| `offset` | `uint32_t` | Phase offset | — | — | — |
| `duty_time` | `uint32_t` | Pulse width | — | — | — |
| `threshold` | `uint32_t` | Phase error threshold (microseconds) for slow sync, range 0-65535. `0` disables slow sync; when non-zero, the trigger phase is gradually pulled toward the sync source by `adjust_step`, **and `offset` is required to be less than `period`** | 0 | 0 | `0`~`65535`, unit µs; `0` disables slow sync |
| `adjust_step` | `uint32_t` | Adjustment step per slow-sync iteration, range 0-15. Takes effect only when `threshold` is non-zero | 0 | 0 | `0`~`15` |

### poc Configuration

| Field                         | Description                                                             |
| ---------------------------- | ---------------------------------------------------------------- |
| name[CAMERA_MODULE_NAME_LEN] | POC name, such as max20087                                            |
| addr                         | POC device I2C address                                                |
| poc_map                      | Mapping between POC and link, to be configured according to the hardware schematic. On RDK hardware it is 0x1320 |
| end_flag                     | Fixed to POC_CONFIG_END_FLAG                                       |

For running programs on the board and ISP image preview, refer to [MIPI camera bring-up](../00_overview.md).

**What are link and POC channels in hardware?**

- link: the physical port (A/B/C/D) of MAX96712, also called link (0/1/2/3), corresponds to the four GMSL coaxial connectors J0~J3 on the board. The coaxial cable transmits high-speed serial data to the remote serializer and sensor. Data transmission on the link port requires power from the POC.
- POC channel: the four power outputs (OUT1~OUT4) of MAX20087. Each supplies power to one coaxial cable, corresponding to CONFIG register bit0~bit3 (EN1~EN4).
  - poc_map tells the software which OUT of the 20087 supplies power to link N of the 96712.

#### poc_map

poc_map itself is not a register of MAX20087; it is a 16-bit encoding defined on the camera driver side with only two rules:

1. The 16 bits are divided into 4 segments of 4 bits each, corresponding to link0, link1, link2, and link3 from low to high.
2. The value of each segment = the EN bit position in the CONFIG register (0x01) of the MAX20087 output channel connected to that link — OUT1 is 0, OUT2 is 1, OUT3 is 2, OUT4 is 3. That is, OUT number − 1.


![MAX20087 CONFIG register bit definitions (1)](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/serdes_config/poc_register0.png)
![MAX20087 CONFIG register bit definitions (2)](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/serdes_config/poc_register1.png)

According to the MAX20087 register manual, the POC enable register 0x01 is as follows:

| Register Bit | Field Name | Corresponding Output Channel | Description                          |
| ---------- | ------ | ------------ | ----------------------------- |
| BIT 0      | EN1    | OUT1         | 1 = enable OUT1 (when EN pin is high) |
| BIT 1      | EN2    | OUT2         | 1 = enable OUT2 (when EN pin is high) |
| BIT 2      | EN3    | OUT3         | 1 = enable OUT3 (when EN pin is high) |
| BIT 3      | EN4    | OUT4         | 1 = enable OUT4 (when EN pin is high) |


![Mapping between MAX20087 POC output channels and EN bits](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/serdes_config/poc.png)

From the schematic, the mapping between the bits of the current POC enable register 0x01 and the 96712 links is as follows:


| link (96712 port)  | link D = link3 | link C = link2 | link B = link1 | link A = link0 |
| ------------------ | -------------- | -------------- | -------------- | -------------- |
| Connected POC output     | OUT2           | OUT4           | OUT3           | OUT1           |
| EN bit          | 1              | 3              | 2              | 0              |
 
Expanding the last row into 16 bits gives the poc_map for the current hardware:

`poc_map = (1 << 12) | (3 << 8) | (2 << 4) | (0 << 0) = 0x1320`

:::note
1. The decoding side uses the same scheme: port = (poc_map >> (link × 4)) & 0xf. After obtaining the port, the software sets the corresponding EN bit in CONFIG.
2. If the app configures poc_map, the app's poc_map value is used preferentially; only when poc_map is 0 does it fall back to reading vcon poc_map from dts.
:::

## Initialization Process

Because the two sensors in a stereo module share one serializer and the serializer can only be initialized once, the serializer initialization is called by the framework.
The initialization process for the two cases is described in detail below.
### Mono Module
The `hbn_deserial_attach_to_vin` function triggers the following process:
1. Deserializer initialization: called automatically by the framework
2. Sensor driver initialization: called automatically by the framework
    - Serializer initialization: called in the user-implemented driver
    - Sensor initialization: implemented in the user-implemented driver

### Stereo Module
The following process is triggered only after both sensors have called `hbn_deserial_attach_to_vin`:
1. Deserializer initialization: called automatically by the framework
2. Serializer initialization: called automatically by the framework
3. Sensor driver initialization: called automatically by the framework (initializes both sensors in sequence)
    - Sensor initialization: implemented in the user-implemented driver
