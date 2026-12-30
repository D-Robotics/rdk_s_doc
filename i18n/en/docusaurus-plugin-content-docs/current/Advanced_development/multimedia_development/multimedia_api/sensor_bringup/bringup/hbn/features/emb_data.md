---
sidebar_position: 1
title: "EMB DATA Reception and Parsing"
description: "Hardware support, reception, and parsing solutions for EMB DATA (MIPI CSI-2 Embedded Data, 0x12) and image-embedded EMB, plus usage of hb_cam_get_data / hb_cam_parse_embed_data"
---

# EMB DATA Reception and Parsing

## Overview

For some sensors, in addition to video stream data output, an EMB DATA output function is generally supported, which can send AE/AWB and diagnostic information of the current frame to the SoC for processing.

The concept of EMB DATA here actually refers to the Embedded Data data format in the MIPI CSI protocol: 0x12.

![MIPI CSI-2 common 8-bit long packet data type table, 0x12 is Embedded Data](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_mipi_dt_table.png)

Its original meaning is the 0x12-type data of N(>=0) rows embedded at the header or footer of data rows in the MIPI protocol, as follows:

![Frame structure with Embedded Data at frame start and frame end (MIPI CSI-2 specification Figure 58)](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_frame_structure.png)

In addition to the EMB DATA in the above original sense, there is also EMB DATA embedded in image data. The difference is that the data format of those rows is not 0x12, but the same format as image data (for example, RAW12-0x2C, YUV422-0x1E). This type of data can be received as image data (the resolution will have a few extra rows) and then parsed for use.

For convenience of description and distinction, the native EMB DATA (separate from the image format, 0x12) is called **EEMB** (Extra Embedded data) below, and the embedded EMB DATA (same format as image data) is called **IEMB** (Internal Embedded data).

For scenarios that need to receive EMB DATA, CIM can support direct reception of native 0x12-type EEMB, while image-embedded IEMB requires certain cropping configuration.

## Hardware Support

### EEMB Reception

IEMB of the same type as image data must be received as image data and is **not applicable to this case**. Only 0x12-type EEMB reception is listed below.

The CIM module supports IEMB data reception, and also supports true EEMB (0x12 type).

Each RAW channel uses 1 channel, and each YUV channel uses 2 channels (Y+UV).

#### EMB Support in MIPI IPI

The MIPI RX module itself supports data embedded in IPI and EMB DATA. It has a dedicated pin ipi_embedded to indicate whether the currently transmitted data contains EEMB (0x12)-like data, as follows:

![Signal timing and ipi_embedded pin when the IPI interface outputs embedded data](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_ipi_embedded_timing.png)

For the RX IPI configuration, it is enabled through bit8 of the datatype register, as follows:

![IPI_DATA_TYPE register definition, bit8 embedded_data enable bit](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_ipi_data_type_reg.png)

For MIPI RX, only after enabling the above configuration (datatype.bit8=1) will the 0x12 data type be parsed and output from the specified IPI channel to the downstream CIM module for reception.

For different data types, the reception processing in the downstream CIM module differs, and there are also differences when receiving EEMB.

#### RAW+EMB

RAW data uses only 1 channel. CIM has an independent EMB channel that can receive EMB data, so for RAW+EMB, CIM can receive both simultaneously.

- Limitation:
  - EMB format supports only 0x12.

#### YUV+EMB

When YUV and EMB are received simultaneously, the situation is basically the same as RAW+EMB above, with EMB using an independent channel.

- Limitation:
  - Same as RAW+EMB above.

### IEMB Reception

For IEMB data of the same type as image data, when received as image data (the resolution has a few extra rows), in theory, as long as the image data can be saved losslessly to DDR, it can then be split and parsed for use.

The CIM module itself has an ROI cropping module that can specify cropping and output of header or footer row data for use as EMB data reception.

## Software Solution

### Reception Solution

EMB DATA reception is classified by data type as follows:

| Type | Scenario | Data Format | EMB Format | EMB Location | Reception | Remarks |
|---|---|---|---|---|---|---|
| RAW | EEMB: RAW+EMB | 0x2C: RAW12 | 0x12: EMB | n rows at header/footer | CIM supported | Currently supported: hb_cam_get_data(HB_CAM_EMB_DATA) |
|  | IEMB: RAW&EMB | 0x2C: RAW12 | 0x2C: RAW12 | n rows at header/footer | CIM supported (extracted from RAW) | Currently supports extracting EMB in CIM: within RAW data |
| YUV | EEMB: YUV+EMB | 0x1E: YUV422 | 0x12: EMB | n rows at header/footer | CIM supported | Currently supports hb_cam_get_data(HB_CAM_EMB_DATA) |
|  | IEMB: YUV&EMB | 0x1E: YUV422 | 0x1E: YUV422 | n rows at header/footer | CIM/PYM supported (extracted from YUV) **UV is preserved only when EMB is in odd rows** | Currently supports extracting EMB in CIM: within YUV data |

#### EEMB Reception

For native 0x12 data type EEMB reception, it is received directly by configuring MIPI RX to enable embedded_data, after which EMB data needs to be obtained from CIM for use.

For RAW+EMB, it is as follows:

![EEMB RAW+EMB data path: Sensor, MIPI, CIM to DDR](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_eemb_raw_pipeline.png)

For YUV+EMB, it is as follows:

![EEMB YUV+EMB data path: Sensor, MIPI, CIMDMA to DDR](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_eemb_yuv_pipeline.jpg)

The data path for the EEMB (0x12) part is as follows: finally, EMB data frames are obtained from CIM via ioctl for use.

![EEMB data flow: RX, CIM, DDR, parse, EMB mrg, and IOC interface](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_eemb_parse_flow.png)

:::note

For the EEMB method, it can be implemented by connecting RX to CIM's EMB channel, and can be used through each RX connection.

:::

#### IEMB Reception

For IEMB data embedded in image data, the path is as follows:

![IEMB image-embedded EMB data path: Sensor, MIPI, CIM to DDR](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_iemb_pipeline.jpg)

Here it is received as valid data, so the module driver that writes to DDR (here CIM) needs to split the data, copy the specified rows separately as EMB data, and then manage the buffer to provide the interface upward for use.

![IEMB data flow: CIM cuts specified rows from DATA to form EMB, provided via parse and IOC](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_iemb_parse_flow.png)

##### EMB Data DT: 0x2C

For RAW-type DATA with embedded EMB information, its RAW data can be obtained directly after being written to DDR via CIM, so theoretically cropping and forming EMB data can be completed for use through the unified interface.

However, there is currently no actual project requirement, so it is not implemented yet.

##### IEMB Data DT: 0x1E

This IEMB data type is 0x1E and is received as image data.

When connected through **RX**, it can only be processed by **CIM**. For YUV data, the processing in CIM is as follows:

![CIM DMA_CH_PACK taking UV every other row from YUV422 and packing into YUV420](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_cim_yuv420_pack.png)

- Surround-view YUV422 enters RX/CIM and becomes YUV420SP in DDR, **the original UV is lost**.
- IEMB is sent in UYVU layout, with some information stored in UV, **so information may be lost**.
- CIM's YUV422->YUV420SP is implemented by taking UV every other row:
- UV of rows 0 - 2 - 4 - … is used -> **the UV information of the first IEMB row above is preserved**.
- UV of rows 1 - 3 - 5 - … is discarded.

Therefore, for YUV-embedded IEMB located in the first row, CIM parsing and reception are supported.

### Parsing Solution

Because the layout and format of EMB data are sensor-specific, an API must be added to the sensor library to parse EMB.

The definitions of this API and the EMB data structure are as follows: located at `source/hobot-multimedia-dev/usr/hobot/include/hb_camera_data_info.h`.

```c

#define MAX_COMBINE_FRAME		(4)
#define MAX_TEMPERATURE_NUM		(2)

/**
 * @struct embed_data_cust_info_s
 * custom embedded data info struct
 */
typedef struct embed_data_cust_info_s {
	const char *name;
	uint32_t size;
	void *info;
} embed_data_cust_info_t;
/**
 * @struct embed_data_info_s
 * embedded data info struct
 */
typedef struct embed_data_info_s {
	uint32_t port;
	uint32_t dev_port;
	uint32_t frame_count;
	uint32_t line[MAX_COMBINE_FRAME];

	uint32_t again[MAX_COMBINE_FRAME];
	uint32_t dgain[MAX_COMBINE_FRAME];
	uint32_t rgain[MAX_COMBINE_FRAME];
	uint32_t bgain[MAX_COMBINE_FRAME];
	uint32_t grgain[MAX_COMBINE_FRAME];
	uint32_t gbgain[MAX_COMBINE_FRAME];
	uint32_t vts;
	uint32_t hts;

	uint32_t height;
	uint32_t width;
	uint32_t exposure;
	int32_t  temperature;
	uint32_t check_state;

	uint32_t num_exp;
	uint32_t exposures[MAX_COMBINE_FRAME];
	uint32_t num_temp;
	int32_t  temperatures[MAX_TEMPERATURE_NUM];

	uint32_t frame_id;
	uint64_t time_stamp;//HW time stamp
	struct cam_timeval_s tv;//system time of hal get buf

	int32_t  reserved[16];
	struct embed_data_cust_info_s cust;
} embed_data_info_t;
```

The callback function in the sensor library that actually parses EMB data
`source/hobot-camera/drivers/inc/develop/camera_mod_sensor.h`

```c
typedef struct {
    ...
    int (*parse_embed_data)(sensor_info_t *sensor_info, char* raw_data, embed_data_info_t* embed_data);
} sensor_module_t;
```

:::note

Here, the EMB information structure differs for different sensors, so each sensor must have its own implementation to parse the EMB information structure. Its main functions:

- Decode the EMB source data according to the sensor manual layout to extract sensor-related information: frame count, exposure, temperature, etc.
- Convert the sensor's custom information into the general embed_data_info_t structure and output it for user use.

:::

### Usage

Here, EMB data reception and parsing are actually two parts:

Reception part: from the sensor (after SerDes) to MIPI, and finally written to DDR via CIM; the EMB frame is obtained through the `hbn_vnode_getframe` interface.

Parsing part: obtain the EMB-type source data from CIM buffer management, call the sensor's custom parsing function, and obtain structured data through the `hbn_camera_parse_emb` interface.

#### API Description

Header file: `source/hobot-multimedia-dev/usr/hobot/include/hb_camera_interface.h`

```c
/**
 * @NO{S10E02C01I}
 * @ASIL{B}
 * @brief parse the embedded raw data to embed_info struct
 * @detail only valid if sensor lib support corresponding function.
 *
 * @param[in] cam_fd: camera handle which create returned
 *         range: [!NULL, !NULL], default: NA
 * @param[in] embed_raw: raw data buffer to parse
 *         range: [!NULL, !NULL], default: NA
 * @param[out] embed_info: embedded info struct to store
 *         range: [!NULL, !NULL], default: NA
 *
 * @return 0:Success, <0:Failure
 *
 * @data_read None
 * @data_updated None
 * @compatibility HW: Super
 * @compatibility SW: 1.0.0
 *
 * @callgraph
 * @callergraph
 * @design
 */
extern int32_t hbn_camera_parse_emb(camera_handle_t cam_fd, char* embed_raw, struct embed_data_info_s *embed_info);
```

#### Example
File `source/hobot-multimedia-samples/debian/app/multimedia_samples/sample_vin/get_vin_data/get_vin_data.c`

```c
static int create_vin_node(pipe_contex_t *pipe_contex) {
    
    [...]

    if (sensor_config->vin_emb_ochn_attr != NULL) {
        vin_ochn_attr_t *emb_ochn_attr = sensor_config->vin_emb_ochn_attr;
        uint32_t emb_chn_id = 3;    /* VIN_EMB, see vin_ochn_type_e in hbn_vin_cfg.h */
        
        ret = hbn_vnode_set_ochn_attr(*vin_node_handle, emb_chn_id, emb_ochn_attr);
        ERR_CON_EQ(ret, 0);
        
        if (emb_ochn_attr->ddr_en) {
            memset(&alloc_attr, 0, sizeof(hbn_buf_alloc_attr_t));
            alloc_attr.buffers_num = 4; /* emb data is only a few lines per frame */
            alloc_attr.is_contig = 1;
            alloc_attr.flags =
                HB_MEM_USAGE_CPU_READ_OFTEN | HB_MEM_USAGE_CPU_WRITE_OFTEN | HB_MEM_USAGE_CACHED;
            ret = hbn_vnode_set_ochn_buf_attr(*vin_node_handle, emb_chn_id, &alloc_attr);
        }
    }
}
static void vin_dump_func(pipe_contex_t *pipe_contex) {
    [...]

    if (pipe_contex->sensor_config->vin_emb_ochn_attr != NULL) {
        uint32_t emb_chn_id = VIN_EMB;    /* VIN_EMB */
        hbn_vnode_image_t emb_img = {0};

        ret = hbn_vnode_getframe(vin_node_handle, emb_chn_id, timeout, &emb_img);
        {
            embed_data_info_t emb_info = {0};
            ret = hbn_camera_parse_emb(pipe_contex->cam_fd,
                    (char *)emb_img.buffer.virt_addr[0], &emb_info);
        }
        
        dump_image_to_file(dst_file, emb_img.buffer.virt_addr[0], emb_img.buffer.size[0]);
        hbn_vnode_releaseframe(vin_node_handle, emb_chn_id, &emb_img);
    }    
   }
   
```

## Adaptation Examples

This section uses the two GMSL sensors ar0145 and ovx8b as examples to explain what code is required on the vp_sensors configuration side and the sensor driver side for the two reception methods, EEMB and IEMB.

The sensor driver file is shared between the two reception methods and distinguished at runtime by bits in `config_index`. Files for the four combinations:

| Reception Method | Data Format | sensor | vp_sensors Configuration (`source/hobot-spdev/src/vp_sensors/`) | Sensor Driver (`source/hobot-camera/drivers/sensor/`) |
| --- | --- | --- | --- | --- |
| EEMB | YUV422 | ar0145 | `ar0145/linear_2560x800_yuv_45fps_4lane_eemb.c` | `ar0145std/ar0145std_utility.c` |
| EEMB | RAW12 | ovx8b | `ovx8bstd/linear_3840x2160_raw12_30fps_4lane_eemb.c` | `ovx8bstd/ovx8bstd_utility.c` |
| IEMB | YUV422 | ar0145 | `ar0145/linear_2560x801_yuv_30fps_4lane_iemb.c` | `ar0145std/ar0145std_utility.c` |
| IEMB | RAW12 | ovx8b | `ovx8bstd/linear_3840x2160_raw12_30fps_4lane_iemb.c` | `ovx8bstd/ovx8bstd_utility.c` |


Adapting EMB data requires modifying both the vp_sensors configuration and the sensor driver. The differences between the two reception methods are concentrated in how EMB data is separated from image data.

**vp_sensors configuration** requires three things:

1. Select a sensor working mode with EMB output: set the `EMBEDDED_MODE` and `EMBEDDED_DATA` bits in `camera_config_t.config_index`. For definitions, see [config_index Configuration](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/serdes/debug_config#config_index-configuration)
2. Fill in `vp_sensor_config_t.vin_emb_ochn_attr`
3. Note that IEMB requires counting the EMB rows in the input channel: add the number of EMB rows to `vin_ichn_attr_t.height`, otherwise CIM reports a size error.

The CIM driver processes the EMB channel along three paths according to `embeded_dependence`, data format, and `roi_en`:

- `embeded_dependence = 0` (EEMB): hardware EMB channel, `cim_set_emb_src(0)`, EMB size set by `embeded_width` / `embeded_height`, and EMB data is written separately into the EMB channel buffer.
- `embeded_dependence = 1`, YUV422, `roi_en = 0`: software separation, sets `soft_embeded_en`, and in the main frame completion interrupt copies `embeded_width` bytes from the YUV frame into the EMB channel buffer.
- `embeded_dependence = 1`, non-YUV422: `roi_en = 1` is required, using ROI to crop EMB rows from image data; with `roi_en = 0`, `-EFAULT` is returned.

**Sensor driver** requires two things:

1. Register two mode-handling functions in `sensor_config_index_funcs[]` with `B_EMBEDDED_MODE` / `B_EMBEDDED_DATA` as indices. During sensor initialization, they are called according to the set bits in `config_index` (both bits are included in the `CONFIG_INDEX_INIT` mask). The handling functions are responsible for switching the sensor's EMB output registers; if the sensor settings are pre-programmed in the sensor module firmware and the driver cannot update the registers (such as ar0145), the functions are empty and the EMB mode is determined by the module firmware.
2. `sensor_module_t.parse_embed_data` decodes the raw EMB bytes into the general `embed_data_info_t` according to the sensor manual (definition in `hb_camera_data_info.h`), called by `hbn_camera_parse_emb()`. The two reception methods can share the same parsing function, distinguished by the `config_index` bit or data layout.

Key differences among the 4 combinations:

| Reception Method | Format / sensor | EMB Channel `format` | `embeded_dependence` | EMB Channel `roi_en` | Input Height | Separation Method |
| --- | --- | --- | --- | --- | --- | --- |
| EEMB | YUV422 / ar0145 | RAW8 (0x2a) | 0 | 0 | Unchanged | Hardware EMB channel |
| EEMB | RAW12 / ovx8b | 0x12 | 0 | 0 | Unchanged | Hardware EMB channel |
| IEMB | YUV422 / ar0145 | YUV422 (0x1e) | 1 | 0 | +1 row | Software separation |
| IEMB | RAW12 / ovx8b | RAW12 (0x2c) | 1 | 1 | +2 rows | ROI cropping |

### EEMB Reception (YUV422, ar0145)

#### vp_sensors Configuration

File `ar0145/linear_2560x800_yuv_45fps_4lane_eemb.c`. `config_index = 512 | (1 << 5)` (544), `link_desp[]` is `ar0145std:1@544`, selecting the sensor's EEMB output mode. EMB rows are not counted in the image; `vin_ichn_attr_t.height` is still 800.

EMB output channel configuration:

```c
static vin_ochn_attr_t ar0145std_vin_emb_ochn_attr = {
	.ddr_en = 1,
	.vin_basic_attr = {
		.format = 0x12, 
		.wstride = 0,
		.pack_mode = 0,
	},
	.pingpong_ring = 1,
	.roi_en = 0,
	.emb_en = 1,
	.emb_attr = {
		.embeded_dependence = 0,
		.embeded_width = 2560,
		.embeded_height = 1,
	},
};
```

- `format` is directly set to 0x12: MIPI embedded data type
- `embeded_dependence = 0`: EMB data is separated from the image through the hardware EMB channel.
- `embeded_height = 1`: ar0145 outputs 1 row of EMB per frame.
- `wstride = 0`: automatically calculated by the driver based on the format.

Then hook it up in `vp_sensor_config_t`: `.vin_emb_ochn_attr = &ar0145std_vin_emb_ochn_attr`.

#### Sensor Driver

File `ar0145std/ar0145std_utility.c`.

The mode-handling function is empty. The ar0145 sensor settings are programmed into the sensor module firmware at the factory, and the driver cannot update the sensor registers. EEMB and IEMB modes correspond to two firmware versions of the module, respectively, so the driver side does not switch EMB-related registers:

```c
static int32_t sensor_config_index_eembedded_data(sensor_info_t *sensor_info)
{
	vin_info("eemb mode: do nothing.\n");
	return 0;
}
```

The parsing function is `sensor_parse_embed_data()`. The ar0145 module's EMB data is the GW5 SerDes ancillary data block `gw5_ancillary_data_t` (header + payload + checksum). Parsing process:

1. `memcpy(&anc, raw_data, sizeof(anc))` reads the whole structure at once; if the payload version or byte count does not match expectations, prints a warning without aborting parsing.
2. Sums the payload byte by byte and compares with `payload_checksum` to obtain `check_state` (0 normal, 1 corrupted).
3. Fills `embed_data_info_t`; main field sources:

| `embed_data_info_t` Field | Source |
| --- | --- |
| `port` / `dev_port` | Same-named fields of `sensor_info_t` |
| `frame_count` | `anc.pload.output_frame_count` |
| `width` / `height` | `width` / `height` of `sensor_info_t` |
| `temperature` / `temperatures[0]` / `num_temp` | `gw5_temperature × 100`, `num_temp = 1` |
| `vts` / `hts` | `isp_live_params.vts`; `hts` is fixed at 0 because GW5 ancillary data does not provide it |
| `line[i]` / `exposures[i]`, i = 0..3 | `isp_live_params.integration_lines[i]` (L/M/S/VS four channels) |
| `again[i]` / `dgain[i]` | `sensor_gain[i]` / `isp_gain[i]` multiplied by `GAIN_FIXED_POINT` |
| `exposure` | Long-channel exposure time (µs): `integration_lines[0] × 1000000 / (frame_rate × vts)` |
| `num_exp` | 4 |
| `check_state` | Set to 1 if the checksum does not match |

Registration method:

```c
SENSOR_MODULE_ECF(ar0145std, sensor_emode, sensor_config_index_funcs, CAM_MODULE_FLAG_A16D8);
sensor_module_t ar0145std = {
	...
	.parse_embed_data = sensor_parse_embed_data,
};
```

### EEMB Reception (RAW12, ovx8b)

#### vp_sensors Configuration

File `ovx8bstd/linear_3840x2160_raw12_30fps_4lane_eemb.c`. Compared with `linear_3840x2160_raw12_30fps_4lane.c` without EMB, the EMB-related changes are as follows.

Select EEMB mode; `EMB_LINE_NUM` defines the number of leading EMB rows:

```c
#define EMB_LINE_NUM 2		/* front(top) embedded rows */
...
	.config_index = 256 | (1 << B_EMBEDDED_MODE),     /* 288 */
...
	.link_desp[0] = "ovx8bstd:12@288",			// 256 | (1 << B_EMBEDDED_MODE)
```

EMB output channel configuration:

```c
static vin_ochn_attr_t ovx8bstd_vin_emb_ochn_attr = {
	.ddr_en = 1,
	.vin_basic_attr = {
		.format = 0x12,
		.wstride = 5760,
		.vstride = 0,
		.pack_mode = 1,
	},
	.pingpong_ring = 1,
	.roi_en = 0,
	.emb_en = 1,
	.emb_attr = {
		.embeded_dependence = 0,
		.embeded_width = 5760,
		.embeded_height = 2,
	},
};
```

- `format` is directly set to 0x12: MIPI embedded data type
- `wstride = 5760`, i.e., 3840 pixels × 12 bit / 8.
- `embeded_height = 2`: 2 leading EMB rows.
- EMB rows are not counted in the image; `vin_ichn_attr_t.height` is still 2160.

The hook-up method is the same as ar0145: `.vin_emb_ochn_attr = &ovx8bstd_vin_emb_ochn_attr`.

#### Sensor Driver

File `ovx8bstd/ovx8bstd_utility.c`.

The mode-handling function rewrites the sensor's EMB row register table `emb_data_rows_setting` (defined in `inc/ov_common_setting.h`) and issues it using `vin_write_array()`:

```c
uint32_t emb_data_rows_setting[] = {
	0x4317, 0x28,  // bit5: en 2 front emb rows, bit4: en 2 end emb rows
	0x430D, 0x93,  // bit7: front emb set raw12 data type, bit5~0: data type
	0x430E, 0x94,  // bit5~0: end emb data type
	0x430F, 0x17,  // bit6: en 2 statistics rows, bit5~0: statistics data type
	...
};

static int32_t sensor_config_index_eembedded_data(sensor_info_t *sensor_info)
{
	emb_data_rows_setting[1] = 0x28;  // only 2 front emb rows
	emb_data_rows_setting[3] = 0x12;  // 0x430D:(EEMB only support data type: 0x12)
	... vin_write_array(sensor_info->bus_num, sensor_info->sensor_addr, 2,
			      setting_size, emb_data_rows_setting);
}
```

Register 0x4317 is written with 0x28, enabling only 2 leading EMB rows. Register 0x430D is written with 0x12, setting the leading EMB data type to 0x12.

The parsing function `sensor_parse_embed_data()` parses byte by byte according to the sensor manual. The `B_EMBEDDED_MODE` bit of `config_index` determines from which byte of the RAW12 packed data to read (`#define BYTE(n, i) (3*n + i)`, taking the i-th byte of each 3-byte group):

```c
emb_flag = (sensor_info->config_index & BIT(B_EMBEDDED_MODE)) ? 1 : 0;
i = (emb_flag == 1) ? 1 : 2;      /* EEMB uses i = 1, IEMB uses i = 2 */
embed_data->frame_count = (raw_data[BYTE(0,i)] << 24) | (raw_data[BYTE(1,i)] << 16) | ...;
```

Main field sources (EEMB, i = 1):

| `embed_data_info_t` Field | Source (`raw_data[BYTE(n, i)]`) |
| --- | --- |
| `frame_count` | Bytes 0..3 combined into 32 bits |
| `temperature` / `num_temp` | Bytes 4..5; when greater than 0xC000, negated as `-(值 - 0xC000)`, then `× 100 / 256`; `num_temp = 1` |
| `width` / `height` | Bytes 6..7 / 8..9 |
| `vts` / `hts` | Bytes 10..11 / 12..15 |
| `exposures[0..3]` | Bytes 18..25, corresponding to the exposure line counts of the HCG / LCG / SPD / VS channels in order |
| `again[0..3]` / `dgain[0..3]` | Bytes 26..33 / 34..45, assembled as 4 bit + 4 bit, 4 bit + 8 bit + 2 bit |
| `bgain` / `gbgain` / `grgain` / `rgain[0..3]` | Bytes 46..77 |
| `num_exp` | 4 |
| `check_state` | Set to 1 if any of bytes 81..83 is non-zero |
| `exposure` | Not filled (the line is commented out in the source code) |

### IEMB Reception (YUV422, ar0145)

#### vp_sensors Configuration

File `ar0145/linear_2560x801_yuv_30fps_4lane_iemb.c`. IEMB rows have the same format as the image; the sensor outputs 801 rows (800 image rows + 1 first-row IEMB):

```c
#define SENSOR_HEIGHT 801
#define SENSOR_IMAGE_HEIGHT 800
#define EMB_LINE_NUM 1
...
	.config_index = 512,          /* EMB bit not set; line 801 is the sensor default output */
...
	.link_desp[0] = "ar0145std:0@512",
...
static vin_ichn_attr_t ar0145std_vin_ichn_attr = {
	.width = SENSOR_WIDTH,
	/* must cover the first-line EMB, otherwise CIM reports size error */
	.height = SENSOR_IMAGE_HEIGHT + EMB_LINE_NUM,
	.format = EMODE_YUV422,
};
```

In the EMB output channel configuration, the source code comment gives the four conditions for entering the software separation path:

```c
/*
 * EMB output channel (ochn VIN_EMB), enables the software EMB separation:
 * emb_en=1 + embeded_dependence=1 + roi_en=0 + format=HW_FORMAT_YUV422_8BIT(0x1E)
 * hits the soft_embeded_en path in cim_config_embeded_data(),
 * see hobot-drivers/camsys/cim_super/hbn/hobot_cim_ops.c
 */
static vin_ochn_attr_t ar0145std_vin_emb_ochn_attr = {
	.ddr_en = 1, /* DDR buffer as the copy destination of soft separation */
	.roi_en = 0, /* must be 0 for the soft separation path */
	.emb_en = 1,
	.rawds_en = 0,
	.pingpong_ring = 1,
	.vin_basic_attr = {
		.format = 0x1e, /* must be HW_FORMAT_YUV422 */
		.wstride = 0,	/* auto calc */
		.pack_mode = 1,
	},
	.emb_attr = {
		.embeded_dependence = 1, /* IEMB: emb in the same stream, first line */
		.embeded_width = SENSOR_WIDTH,
		.embeded_height = EMB_LINE_NUM,
	},
};
```

- `embeded_dependence = 1` + `roi_en = 0` + YUV422: enters the kernel `soft_embeded_en` path, copying `embeded_width` bytes from the first row of the YUV frame into the EMB channel buffer in the main frame completion interrupt.
- `format` must be `HW_FORMAT_YUV422_8BIT` (0x1e); otherwise, the kernel treats it as non-YUV422 and returns an error due to `roi_en = 0`.
- `embeded_height = 1`: IEMB occupies the first row of the image.

#### Sensor Driver

Same as EEMB, the ar0145 sensor settings are pre-programmed in the sensor module firmware, so the driver cannot update registers, and IEMB mode corresponds to another module firmware version. `config_index = 512` does not contain the `B_EMBEDDED_MODE` / `B_EMBEDDED_DATA` bits, so `sensor_config_index_eembedded_data()` / `sensor_config_index_iembedded_data()` is not called during initialization.

Parsing reuses `sensor_parse_embed_data()` from the EEMB section: after software separation, `raw_data` points to the GW5 ancillary data block copied from the first row of the YUV frame, and the parsing process and field mapping are the same.

### IEMB Reception (RAW12, ovx8b)

#### vp_sensors Configuration

File `ovx8bstd/linear_3840x2160_raw12_30fps_4lane_iemb.c`. Compared with the EEMB file, the EMB-related changes are as follows.

The input channel counts the 2 leading IEMB rows:

```c
#define B_EMBEDDED_DATA 6
#define EMB_LINE_NUM 2
...
	.config_index = 256 | (1 << B_EMBEDDED_DATA),
...
	.link_desp[0] = "ovx8bstd:12@384",			// 256 | (1 << B_EMBEDDED_DATA)
...
static vin_ichn_attr_t ovx8bstd_vin_ichn_attr = {
	.height = SENSOR_HEIGHT + EMB_LINE_NUM,     /* 2162 */
};
```

In the image output channel `ovx8bstd_vin_ochn_attr`, `roi_attr.roi_y` is changed to 2, but `roi_en` remains 0, so the ROI attribute is not enabled.

EMB output channel configuration:

```c
static vin_ochn_attr_t ovx8bstd_vin_emb_ochn_attr = {
	.ddr_en = 1,
	.vin_basic_attr = {
		.format = RAW12,
		.wstride = 5760,
		.pack_mode = 1,
	},
	.pingpong_ring = 1,
	.roi_en = 1,
	.roi_attr = {
		.roi_x = 0,
		.roi_y = 0,
		.roi_width = 3840,
		.roi_height = 2,
	},
	.emb_en = 1,
	.emb_attr = {
		.embeded_dependence = 1,
		.embeded_width = 3840,
		.embeded_height = 2,
	},
};
```

- `embeded_dependence = 1` + non-YUV422: the kernel requires `roi_en = 1` and uses ROI to crop the first 2 rows from the image data as EMB; with `roi_en = 0`, `cim_config_embeded_data()` returns `-EFAULT`.
- `format = RAW12`: IEMB has the same data type as the image.
- `embeded_width = 3840`: measured in pixels, different from the 5760 bytes in the EEMB configuration.

#### Sensor Driver

The mode-handling function differs from EEMB only in the value of register 0x430D:

```c
static int32_t sensor_config_index_iembedded_data(sensor_info_t *sensor_info)
{
	emb_data_rows_setting[1] = 0x28;  // only 2 front emb rows
	emb_data_rows_setting[3] = 0x93;  // 0x430D
	... vin_write_array(...);
}
```

Register 0x430D is written with 0x93: according to the comment in `inc/ov_common_setting.h`, setting bit7 indicates that leading EMB uses the RAW12 data type.

Parsing reuses `sensor_parse_embed_data()` from the EEMB section: `config_index` does not contain the `B_EMBEDDED_MODE` bit, so `emb_flag = 0`, `i = 2`, and the data is read from another byte of the RAW12 packed data; the field mapping is the same as the table in the EEMB section.
