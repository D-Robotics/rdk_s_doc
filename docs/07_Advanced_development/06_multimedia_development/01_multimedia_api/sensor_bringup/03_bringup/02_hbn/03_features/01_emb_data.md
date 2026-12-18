---
sidebar_position: 1
title: "EMB DATA 接收解析"
description: "EMB DATA（MIPI CSI-2 Embedded Data，0x12）与图像内嵌 EMB 的硬件支持、接入与解析方案，及 hb_cam_get_data / hb_cam_parse_embed_data 用法"
---

# EMB DATA 接收解析

## 简述

对于部分 sensor，除视频流数据输出外，一般还支持 EMB DATA 数据输出功能，可将当前帧的 AE/AWB 及诊断相关信息发送给 SoC 处理。

此处 EMB DATA 的概念实际是引用的 MIPI CSI 协议中的 Embedded Data 数据格式：0x12。

![MIPI CSI-2 通用 8-bit 长包数据类型表，0x12 为 Embedded Data](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_mipi_dt_table.png)

其本义为 MIPI 协议中嵌入在数据行头部或尾部的 N(>=0)行的 0x12 类型的数据，如下：

![帧首与帧尾带 Embedded Data 的帧结构（MIPI CSI-2 规范 Figure 58）](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_frame_structure.png)

除上述本义的 EMB DATA 外，还引申出图像数据内嵌的 EMB DATA 数据，差异是该几行数据所用的数据格式不是 0x12，而是使用与图像数据同样的格式(如：RAW12-0x2C,YUV422-0x1E)，该类数据可以被当做图像数据接入(分辨率会多几行)再解析使用。

为描述方便并做区分，以下将原生 EMB DATA(与图像格式分开，为 0x12)称为 **EEMB** (Extra Embedded data)，将内嵌 EMB DATA(与图像数据格式相同)称为 **IEMB** (Internal Embedded data)。

要接入 EMB DATA 数据的场景，对于该原生 0x12 类型的 EEMB，CIM 可支持直接接入，对于图像嵌入的 IEMB，则需一定的裁剪配置。

## 硬件支持

### 接入 EEMB

与图像数据同类型的 IEMB，需按图像数据接入，**不适用此类情况**，以下仅列出 0x12 类型 EEMB 接入。

CIM 模块支持 IEMB 数据接入，同时对于真正意义的 EEMB(0x12 类型)也可支持。

其中每路 RAW 使用 1 个通道，每路 YUV 使用 2 个通道(Y+UV)。

#### MIPI 内 IPI 的 EMB 支持

对于 MIPI RX 模块而言，其本身是支持 IPI 内嵌 DATA 与 EMB DATA 的，其内有一个专门的 pin ipi_embedded 用于指示当前传输的数据是否有 EEMB(0x12)类似数据，如下：

![IPI 接口输出 embedded data 时的信号时序与 ipi_embedded 引脚](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_ipi_embedded_timing.png)

对于 RX 的 IPI 配置，其通过 datatype 寄存器的 bit8 使能，如下：

![IPI_DATA_TYPE 寄存器定义，bit8 embedded_data 使能位](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_ipi_data_type_reg.png)

对于 MIPI RX 而言，在使能上述配置(datatype.bit8=1)之后，才会解析 0x12 数据类型，并将其从指定的 IPI 通道输出给后级 CIM 模块内接入。

对于不同的数据类型，其后级 CIM 模块内的接收处理有所不同，在接收 EEMB 时也有所差异。

#### RAW+EMB

RAW 数据只使用 1 个通道，CIM 中有一个独立的 EMB 通道可用来收取 EMB 数据，因此对于 RAW+EMB，CIM 可同时收取。

- 限制：
  - EMB 格式仅支持 0x12。

#### YUV+EMB

YUV 与 EMB 同时接入时，情况与上述 RAW+EMB 基本相同，EMB 使用独立通道。

- 限制：
  - 同上 RAW+EMB。

### 接入 IEMB

对于与图像数据同类型的 IEMB 数据，当图像数据接入(分辨率多几行)，理论上只要图像数据能无损保存到 DDR 内，之后应该就可以进行拆解并解析使用。

CIM 模块本身具有 ROI 裁剪模块，可以指定行首或行尾数据裁剪输出，作为 EMB 数据接入使用。

## 软件方案

### 接入方案

对于 EMB DATA 接入，按其数据类型划分，有以下：

| 类型 | 场景 | 数据格式 | EMB 格式 | EMB 位置 | 接入情况 | 备注 |
|---|---|---|---|---|---|---|
| RAW | EEMB: RAW+EMB | 0x2C: RAW12 | 0x12: EMB | 行首/行尾 n 行 | CIM 支持 | 目前支持: hb_cam_get_data(HB_CAM_EMB_DATA) |
|  | IEMB: RAW&EMB | 0x2C: RAW12 | 0x2C: RAW12 | 行首/行尾 n 行 | CIM 支持(RAW 中提取) | 目前已支持 CIM 中提取 EMB: 在 RAW 数据中 |
| YUV | EEMB: YUV+EMB | 0x1E: YUV422 | 0x12: EMB | 行首/行尾 n 行 | CIM 支持 | 目前支持 hb_cam_get_data(HB_CAM_EMB_DATA) |
|  | IEMB: YUV&EMB | 0x1E: YUV422 | 0x1E: YUV422 | 行首/行尾 n 行 | CIM/PYM 支持(YUV 中提取) **只有 EMB 在奇数行会保留 UV** | 目前已支持 CIM 中提取 EMB: 在 YUV 数据中 |

#### EEMB 接入

对于原生 0x12 数据类型的 EEMB 接入，其直接通过配置 MIPI RX 使能 embedded_data，之后需从 CIM 中获取 EMB 数据使用。

对于 RAW+EMB，有如下：

![EEMB 接入的 RAW+EMB 数据通路：Sensor、MIPI、CIM 到 DDR](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_eemb_raw_pipeline.png)

对于 YUV+EMB，有如下：

![EEMB 接入的 YUV+EMB 数据通路：Sensor、MIPI、CIMDMA 到 DDR](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_eemb_yuv_pipeline.jpg)

其中 EEMB(0x12)部分的数据通路接入如下：最终通过 ioctl 方式从 CIM 获取 EMB 数据帧使用。

![EEMB 数据流：RX、CIM、DDR、parse、EMB mrg 与 IOC 接口](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_eemb_parse_flow.png)

:::note

对于 EEMB 方式，可通过 RX 接入 CIM 的 EMB 通道实现，可通过各 RX 接入使用。

:::

#### IEMB 接入

对于嵌入数据内的 IEMB 数据，其通路有如下：

![IEMB 接入的图像内嵌 EMB 数据通路：Sensor、MIPI、CIM 到 DDR](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_iemb_pipeline.jpg)

此处接入时当作有效数据接入，因此需要下 DDR 的模块驱动(此处为 CIM)进行数据拆解，将指定行的数据单独拷贝出来作为 EMB 数据使用，之后管理 buffer 向上提供使用接口。

![IEMB 数据流：CIM 从 DATA 中截取指定行组成 EMB，经 parse 与 IOC 提供](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_iemb_parse_flow.png)

##### EMB 数据 DT: 0x2C

对于 RAW 类型的 DATA，内嵌 EMB 信息，其 RAW 数据可直接通过 CIM 下到 DDR 后获取，因此理论上可完成截取并组成 EMB 数据，供统一接口使用。

但目前未有实际项目需求，暂未实现。

##### IEMB 数据 DT: 0x1E

此 IEMB 数据类型为 0x1E，被当做图像数据接入。

通过 **RX** 接入，只能进 **CIM** 处理，对于 YUV 数据，CIM 内的处理有如下：

![CIM DMA_CH_PACK 将 YUV422 隔行取 UV 打包为 YUV420 的示意](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/emb_data_cim_yuv420_pack.png)

- 环视 YUV422 进 RX/CIM，到 DDR 已成 YUV420SP，**原始 UV 丢失**。
- IEMB 发送按 UYVU 排布，部分信息存储在 UV 内，**信息可能会丢失**。
- CIM 的 YUV422->YUV420SP，其实现为隔行取 UV：
- 0 - 2 - 4 - … 行的 UV 使用 -> **上述首行 IEMB 的 UV 信息会保留**。
- 1 - 3 - 5 - … 行的 UV 丢弃。

因此对于位于首行的 YUV 内嵌 IEMB，可支持 CIM 解析接入使用。

### 解析方案

由于 EMB 数据的排布与格式都为 sensor 定制，因此需在 sensor 库中增加一个 API，用于实现对 EMB 的解析。

该 API 及 EMB 数据结构的定义如下：位于 `source/hobot-multimedia-dev/usr/hobot/include/hb_camera_data_info.h`。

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

sensor 库中真正解析 EMB 数据的回调函数
`source/hobot-camera/drivers/inc/develop/camera_mod_sensor.h`

```c
typedef struct {
    ...
    int (*parse_embed_data)(sensor_info_t *sensor_info, char* raw_data, embed_data_info_t* embed_data);
} sensor_module_t;
```

:::note

此处不同的 sensor 的 EMB 信息结构有所不同，因此每个 sensor 要解析 EMB 信息结构，都需要进行自定义实现，其主要功能：

- 解码 EMB 源数据，按 sensor 手册排布，解出 sensor 的相关信息：帧计数、曝光、温度等。
- 将 sensor 的自定义信息转换为通用的 embed_data_info_t 结构，输出给用户使用。

:::

### 使用方式

此处 EMB 数据的接收与解析其实是 2 个部分：

接收部分：从 sensor(经 SerDes 后)输出到 MIPI，最终通过 CIM 将其下到 DDR，通过 `hbn_vnode_getframe` 接口获取 EMB 帧。

解析部分：从 CIM 的 buff 管理中获取 EMB 类型的源数据，调用 sensor 自定义解析函数，通过 `hbn_camera_parse_emb` 接口获取结构化数据

#### API 说明

头文件：`source/hobot-multimedia-dev/usr/hobot/include/hb_camera_interface.h`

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

#### 示例
文件 `source/hobot-multimedia-samples/debian/app/multimedia_samples/sample_vin/get_vin_data/get_vin_data.c`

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

## 适配示例

本节以 ar0145 和 ovx8b 两颗 GMSL sensor 为例，说明 EEMB 与 IEMB 两种接入方式在 vp_sensors 配置和 sensor 驱动两侧各需要哪些代码。

其中 sensor 驱动文件在两种接入方式间共用，运行时通过 `config_index` 的位区分， 4 种组合对应的文件：

| 接入方式 | 数据格式 | sensor | vp_sensors 配置（`source/hobot-spdev/src/vp_sensors/`） | sensor 驱动（`source/hobot-camera/drivers/sensor/`） |
| --- | --- | --- | --- | --- |
| EEMB | YUV422 | ar0145 | `ar0145/linear_2560x800_yuv_45fps_4lane_eemb.c` | `ar0145std/ar0145std_utility.c` |
| EEMB | RAW12 | ovx8b | `ovx8bstd/linear_3840x2160_raw12_30fps_4lane_eemb.c` | `ovx8bstd/ovx8bstd_utility.c` |
| IEMB | YUV422 | ar0145 | `ar0145/linear_2560x801_yuv_30fps_4lane_iemb.c` | `ar0145std/ar0145std_utility.c` |
| IEMB | RAW12 | ovx8b | `ovx8bstd/linear_3840x2160_raw12_30fps_4lane_iemb.c` | `ovx8bstd/ovx8bstd_utility.c` |


适配 EMB 数据需要同时修改 vp_sensors 配置和 sensor 驱动两处，两类接入方式的差异集中在 EMB 数据与图像数据的分离方式上。

**vp_sensors 配置** 需要做三件事：

1. 选择带 EMB 输出的 sensor 工作模式：`camera_config_t.config_index` 置位 `EMBEDDED_MODE` 和 `EMBEDDED_DATA`， 定义见 [config_index 配置](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/serdes/debug_config#config_index-配置)
2. 填写 `vp_sensor_config_t.vin_emb_ochn_attr`
3. 注意 IEMB 需要把 EMB 行计入输入通道：`vin_ichn_attr_t.height` 加上 EMB 行数，否则 CIM 报尺寸错误。

CIM 驱动程序中按 `embeded_dependence`、数据格式和 `roi_en` 分三条路径处理 EMB 通道：

- `embeded_dependence = 0`（EEMB）：硬件 EMB 通道，`cim_set_emb_src(0)`，按 `embeded_width` / `embeded_height` 设置 EMB 尺寸，EMB 数据单独写入 EMB 通道 buffer。
- `embeded_dependence = 1`，YUV422，`roi_en = 0`：软件分离，置 `soft_embeded_en`，主帧完成中断中从 YUV 帧拷贝 `embeded_width` 字节到 EMB 通道 buffer。
- `embeded_dependence = 1`，非 YUV422：必须 `roi_en = 1`，用 ROI 从图像数据中裁出 EMB 行；`roi_en = 0` 时返回 `-EFAULT`。

**sensor 驱动** 需要做两件事：

1. `sensor_config_index_funcs[]` 以 `B_EMBEDDED_MODE` / `B_EMBEDDED_DATA` 为下标注册两个模式处理函数。sensor 初始化时按 `config_index` 的置位调用（两个位都包含在 `CONFIG_INDEX_INIT` 掩码中），处理函数负责切换 sensor 的 EMB 输出寄存器；若 sensor setting 已预先烧录在 sensor 模组固件中、驱动无法更新寄存器（如 ar0145），函数为空，EMB 模式由模组固件决定。
2. `sensor_module_t.parse_embed_data` 按 sensor 手册把 EMB 原始字节解成通用的 `embed_data_info_t`（定义见 `hb_camera_data_info.h`），由 `hbn_camera_parse_emb()` 调用。两种接入方式可以共用同一个解析函数，靠 `config_index` 位或数据排布区分。

4 种组合的关键差异：

| 接入方式 | 格式 / sensor | EMB 通道 `format` | `embeded_dependence` | EMB 通道 `roi_en` | 输入高度 | 分离方式 |
| --- | --- | --- | --- | --- | --- | --- |
| EEMB | YUV422 / ar0145 | RAW8（0x2a） | 0 | 0 | 不变 | 硬件 EMB 通道 |
| EEMB | RAW12 / ovx8b | 0x12 | 0 | 0 | 不变 | 硬件 EMB 通道 |
| IEMB | YUV422 / ar0145 | YUV422（0x1e） | 1 | 0 | +1 行 | 软件分离 |
| IEMB | RAW12 / ovx8b | RAW12（0x2c） | 1 | 1 | +2 行 | ROI 裁剪 |

### EEMB 接入（YUV422，ar0145）

#### vp_sensors 配置

文件 `ar0145/linear_2560x800_yuv_45fps_4lane_eemb.c`。`config_index = 512 | (1 << 5)`（544），`link_desp[]` 为 `ar0145std:1@544`，选择 sensor 的 EEMB 输出模式。EMB 行不计入图像，`vin_ichn_attr_t.height` 仍为 800。

EMB 输出通道配置：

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

- `format` 直接填 0x12: MIPI 嵌入数据类型
- `embeded_dependence = 0`：EMB 数据与图像分离，走硬件 EMB 通道。
- `embeded_height = 1`：ar0145 每帧输出 1 行 EMB。
- `wstride = 0`，由驱动按格式自动计算。

随后在 `vp_sensor_config_t` 中挂接：`.vin_emb_ochn_attr = &ar0145std_vin_emb_ochn_attr`。

#### sensor 驱动

文件 `ar0145std/ar0145std_utility.c`。

模式处理函数为空。ar0145 的 sensor setting 在出厂前已烧录到 sensor 模组固件中，驱动无法更新 sensor 寄存器；EEMB 与 IEMB 两种模式分别对应模组的两种固件，因此驱动侧不切换 EMB 相关寄存器：

```c
static int32_t sensor_config_index_eembedded_data(sensor_info_t *sensor_info)
{
	vin_info("eemb mode: do nothing.\n");
	return 0;
}
```

解析函数为 `sensor_parse_embed_data()`。ar0145 模组的 EMB 数据是 GW5 SerDes 的 ancillary 数据块 `gw5_ancillary_data_t`（头部 + 负载 + 校验和），解析流程：

1. `memcpy(&anc, raw_data, sizeof(anc))` 按结构体整体读入；负载版本号或字节数与预期不一致时打印警告，不中断解析。
2. 对负载逐字节求和，与 `payload_checksum` 比较得到 `check_state`（0 正常，1 损坏）。
3. 填充 `embed_data_info_t`，主要字段来源：

| `embed_data_info_t` 字段 | 来源 |
| --- | --- |
| `port` / `dev_port` | `sensor_info_t` 的同名字段 |
| `frame_count` | `anc.pload.output_frame_count` |
| `width` / `height` | `sensor_info_t` 的 `width` / `height` |
| `temperature` / `temperatures[0]` / `num_temp` | `gw5_temperature × 100`，`num_temp = 1` |
| `vts` / `hts` | `isp_live_params.vts`；`hts` 固定 0，GW5 ancillary 数据不提供 |
| `line[i]` / `exposures[i]`，i = 0..3 | `isp_live_params.integration_lines[i]`（L/M/S/VS 四通道） |
| `again[i]` / `dgain[i]` | `sensor_gain[i]` / `isp_gain[i]` 乘 `GAIN_FIXED_POINT` |
| `exposure` | 长通道曝光时间（µs）：`integration_lines[0] × 1000000 / (frame_rate × vts)` |
| `num_exp` | 4 |
| `check_state` | 校验和不一致置 1 |

注册方式：

```c
SENSOR_MODULE_ECF(ar0145std, sensor_emode, sensor_config_index_funcs, CAM_MODULE_FLAG_A16D8);
sensor_module_t ar0145std = {
	...
	.parse_embed_data = sensor_parse_embed_data,
};
```

### EEMB 接入（RAW12，ovx8b）

#### vp_sensors 配置

文件 `ovx8bstd/linear_3840x2160_raw12_30fps_4lane_eemb.c`。与不带 EMB 的 `linear_3840x2160_raw12_30fps_4lane.c` 相比，EMB 相关改动如下。

选择 EEMB 模式，`EMB_LINE_NUM` 定义前导 EMB 行数：

```c
#define EMB_LINE_NUM 2		/* front(top) embedded rows */
...
	.config_index = 256 | (1 << B_EMBEDDED_MODE),     /* 288 */
...
	.link_desp[0] = "ovx8bstd:12@288",			// 256 | (1 << B_EMBEDDED_MODE)
```

EMB 输出通道配置：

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

- `format` 直接填 0x12: MIPI 嵌入数据类型
- `wstride = 5760`，即 3840 像素 × 12 bit / 8。
- `embeded_height = 2`：前导 2 行 EMB。
- EMB 行不计入图像，`vin_ichn_attr_t.height` 仍为 2160。

挂接方式同 ar0145：`.vin_emb_ochn_attr = &ovx8bstd_vin_emb_ochn_attr`。

#### sensor 驱动

文件 `ovx8bstd/ovx8bstd_utility.c`。

模式处理函数改写 sensor 的 EMB 行寄存器表 `emb_data_rows_setting`（定义在 `inc/ov_common_setting.h`），用 `vin_write_array()` 下发：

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

寄存器 0x4317 写 0x28，只使能 2 行前导 EMB。寄存器 0x430D 写 0x12，前导 EMB 的数据类型为 0x12。

解析函数 `sensor_parse_embed_data()` 按 sensor 手册逐字节解析。`config_index` 的 `B_EMBEDDED_MODE` 位决定从 RAW12 打包数据的哪一字节读取（`#define BYTE(n, i) (3*n + i)`，按 3 字节一组取第 i 字节）：

```c
emb_flag = (sensor_info->config_index & BIT(B_EMBEDDED_MODE)) ? 1 : 0;
i = (emb_flag == 1) ? 1 : 2;      /* EEMB 取 i = 1，IEMB 取 i = 2 */
embed_data->frame_count = (raw_data[BYTE(0,i)] << 24) | (raw_data[BYTE(1,i)] << 16) | ...;
```

主要字段来源（EEMB，i = 1）：

| `embed_data_info_t` 字段 | 来源（`raw_data[BYTE(n, i)]`） |
| --- | --- |
| `frame_count` | 字节 0..3 拼成 32 位 |
| `temperature` / `num_temp` | 字节 4..5；大于 0xC000 时按 `-(值 - 0xC000)` 取负，再 `× 100 / 256`；`num_temp = 1` |
| `width` / `height` | 字节 6..7 / 8..9 |
| `vts` / `hts` | 字节 10..11 / 12..15 |
| `exposures[0..3]` | 字节 18..25，依次为 HCG / LCG / SPD / VS 通道曝光行数 |
| `again[0..3]` / `dgain[0..3]` | 字节 26..33 / 34..45，按 4 bit + 4 bit、4 bit + 8 bit + 2 bit 拼接 |
| `bgain` / `gbgain` / `grgain` / `rgain[0..3]` | 字节 46..77 |
| `num_exp` | 4 |
| `check_state` | 字节 81..83 任一非 0 置 1 |
| `exposure` | 未填充（源码中该行被注释） |

### IEMB 接入（YUV422，ar0145）

#### vp_sensors 配置

文件 `ar0145/linear_2560x801_yuv_30fps_4lane_iemb.c`。IEMB 行与图像同格式，sensor 以 801 行输出（800 行图像 + 1 行首行 IEMB）：

```c
#define SENSOR_HEIGHT 801
#define SENSOR_IMAGE_HEIGHT 800
#define EMB_LINE_NUM 1
...
	.config_index = 512,          /* 不置 EMB 位，801 行即 sensor 默认输出 */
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

EMB 输出通道配置中，源码注释给出进入软件分离路径的四个条件：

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

- `embeded_dependence = 1` + `roi_en = 0` + YUV422：进入内核 `soft_embeded_en` 路径，主帧完成中断中从 YUV 帧首行拷贝 `embeded_width` 字节到 EMB 通道 buffer。
- `format` 必须是 `HW_FORMAT_YUV422_8BIT`（0x1e），否则内核按非 YUV422 处理并因 `roi_en = 0` 返回错误。
- `embeded_height = 1`：IEMB 占图像首行。

#### sensor 驱动

与 EEMB 相同，ar0145 的 sensor setting 预先烧录在 sensor 模组固件中，驱动无法更新寄存器，IEMB 模式对应另一种模组固件。`config_index = 512` 不含 `B_EMBEDDED_MODE` / `B_EMBEDDED_DATA` 位，初始化时不会调用 `sensor_config_index_eembedded_data()` / `sensor_config_index_iembedded_data()`。

解析复用 EEMB 小节的 `sensor_parse_embed_data()`：软件分离后 `raw_data` 指向从 YUV 帧首行拷出的 GW5 ancillary 数据块，解析流程与字段映射相同。

### IEMB 接入（RAW12，ovx8b）

#### vp_sensors 配置

文件 `ovx8bstd/linear_3840x2160_raw12_30fps_4lane_iemb.c`。与 EEMB 文件相比，EMB 相关改动如下。

输入通道计入 2 行前导 IEMB：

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

图像输出通道 `ovx8bstd_vin_ochn_attr` 的 `roi_attr.roi_y` 改为 2，但 `roi_en` 仍为 0，ROI 属性处于未启用状态。

EMB 输出通道配置：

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

- `embeded_dependence = 1` + 非 YUV422：内核要求 `roi_en = 1`，用 ROI 从图像数据中裁出前 2 行作为 EMB；`roi_en = 0` 时 `cim_config_embeded_data()` 返回 `-EFAULT`。
- `format = RAW12`：IEMB 与图像同数据类型。
- `embeded_width = 3840`：按像素计，与 EEMB 配置中的字节数 5760 不同。

#### sensor 驱动

模式处理函数与 EEMB 的区别只在寄存器 0x430D 的值：

```c
static int32_t sensor_config_index_iembedded_data(sensor_info_t *sensor_info)
{
	emb_data_rows_setting[1] = 0x28;  // only 2 front emb rows
	emb_data_rows_setting[3] = 0x93;  // 0x430D
	... vin_write_array(...);
}
```

寄存器 0x430D 写 0x93：按 `inc/ov_common_setting.h` 中的注释，bit7 置位表示前导 EMB 使用 RAW12 数据类型。

解析复用 EEMB 小节的 `sensor_parse_embed_data()`：`config_index` 不含 `B_EMBEDDED_MODE` 位，`emb_flag = 0`，`i = 2`，从 RAW12 打包数据的另一字节读取，字段映射与 EEMB 小节的表相同。
