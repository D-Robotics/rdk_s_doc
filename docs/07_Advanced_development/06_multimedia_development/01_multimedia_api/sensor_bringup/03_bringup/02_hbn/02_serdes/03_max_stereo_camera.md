---
sidebar_position: 3
title: "MAXIM 双目 camera Bring-Up"
description: "MAXIM GMSL 双目 sensor 点亮流程（以 OG05D1S ×2 + MAX9295D + MAX96712 双目模组为例）"
---


#  MAXIM GMSL 双目 camera Bring-Up

## 范围

- 本文以 **OG05D1S ×2（KK 双目模组 KKC5M01）+ MAX9295D + MAX96712** RAW sensor 为例，说明"一根 GMSL link 上挂两颗 sensor"的双目模组适配流程。
- 相对单目流程（见 [MAXIM camera Bring-Up](./02_max_camera.md)），双目的差异集中在三处：
  1. **驱动**：用两个 mode_type（emode）区分左右目，两颗 sensor 共享一颗加串器，加串器初始化下沉到 serial 模块；
  2. **App 配置**：左右目各一份 vp_sensor 配置，`addr` 错开、`extra_mode` 与驱动左右目 emode 一一对应，`sensor_group_count = 2`；
  3. **示例程序**：按 link 运行时拼接 `link_desp`（`+` token 分隔同链多颗 sensor），做整组校验与 VC 分配。
- 通用概念与 dts 配置请先阅读 [Camera 调试指南](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview)。

:::note
该部分内容以 RDK S100 / S600 开发板 + KK 双目 OG05D1S（KKC5M01）模组为例进行讲解，其他硬件平台或者 camera 模组以实际情况为准。
:::

**源码位置**

- sensor 驱动目录：`source/hobot-camera/drivers/sensor`
- og05d1s 驱动目录：`source/hobot-camera/drivers/sensor/og05d1sstd`
- serial 驱动目录：`source/hobot-camera/drivers/sensor/serial`（双目加串器模块在 `serial/max9295d/`）
- deserial 驱动目录：`source/hobot-camera/drivers/deserial`
- App 配置目录：`source/hobot-multimedia-samples/debian/app/multimedia_samples/vp_sensors/og05d1sstd`

## 双目模组形态

单目模组是"一颗 sensor + 一颗加串器 + 一根 GMSL link"。本例的双目模组在同一根 GMSL link 上串了两颗 OG05D1S：

```mermaid
flowchart LR
    A["OG05D1S 左目（slot A，i2c 0x36）"] -->|MIPI| SER["MAX9295D 加串器（i2c 0x40）"]
    B["OG05D1S 右目（slot B，i2c 0x37）"] -->|MIPI| SER
    SER -->|"GMSL 同轴（1 根 link，2 路 VC）"| DES["MAX96712 解串器（i2c 0x29）"]
    DES -->|MIPI| V0["VIN pipeline 左目（mipi_rx 4，VC0）"]
    DES -->|MIPI| V1["VIN pipeline 右目（mipi_rx 4，VC1）"]
```

这个拓扑决定了双目适配的几个前提：

- 两颗 sensor 的 i2c 都经加串器透传到同一总线，SoC 侧访问地址（App 配置的 `addr`）必须错开；
- 两路图像数据经加串器打到不同 VC，VIN 侧两个 pipeline 各取一个 VC；
- 两颗 sensor 共享一颗加串器，加串器只能初始化一次（见 [init](#init) 段）；
- 左右目硬件连接基本一致，仅复位引脚不同（R3 / R8，见 [OG05D1S_MODE_TYPE](#og05d1s_mode_type两个-mode_type-区分左右目) 段）。

## dts配置

- GMSL dts 涉及 vcon GMSL RX、poc_map、deserial 节点等，与单目一致，配置方法参考 [修改平台设备树](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview#修改平台设备树-dts)。

## 驱动

### sensor_module_t 与文件命名

- 文件名：`og05d1sstd_utility.c`（emode 枚举与 setting 在 `og05d1sstd_setting.h`）；结构体/模块名：`og05d1sstd`；库名：`libog05d1sstd.so.1.0.0`，部署到板端 `/usr/hobot/lib/sensor/`。
- 需实现的接口：`init`、`deinit`、`start`、`stop`、`power_on`、`power_off`。
- OG05D1S 是 RAW12 sensor，板端跑 ISP，因此**额外注册** `aexp_line_gain_control` / `awb_cct_control` / `userspace_control`（单目 YUV 模组 ar0820std 不注册这三个接口，差异见 [MAXIM camera Bring-Up](./02_max_camera.md)）。
- `CAM_MODULE_FLAG_A16D8` 表示寄存器 16 位地址 / 8 位值（REG16_VAL8）。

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

### OG05D1S_MODE_TYPE：两个 mode_type 区分左右目

双目模组在驱动侧的建模就是**一个驱动库 + 两个 emode**：slot A（左目）/ slot B（右目）。枚举定义在 `og05d1sstd_setting.h`，枚举数值即 vp_sensors 配置中的 `extra_mode`：

```c
enum OG05D1S_MODE_TYPE {
    KKC5M01_A_M24F190D12P0A2_S5N4R3T7E5 = 0,  /* sensor A raw12 DCG */
    KKC5M01_B_M24F190D12P0A2_S5N4R8T7E5 = 1,  /* sensor B raw12 DCG */
    OG05D1S_MODE_MAX,
    OG05D1S_MODE_NUM = OG05D1S_MODE_MAX + 1,
};
```

枚举命名按模组实际情况解码（通用字段规则见 [Serdes 配置设计说明](./01_debug_config.md#emode_data-配置)）：

| 字段 | 含义 |
| --- | --- |
| `KKC5M01` | 模组厂及模组型号（KK 双目 OG05D1S 模组） |
| `A` / `B` | **双目槽位**：A = 左目，B = 右目（同一根 GMSL link 上的两颗 OG05D1S） |
| `M24` | sensor mclk 24MHz（模组带独立晶振，故 `serial_rclk_out = 0`） |
| `F190` / `D12` | lens FOV 190°；输出 RAW12 |
| `P0A2` / `E5` | 模组厂自定义扩展字段，通用框架不解析 |
| `S5` | 加串器类型 MAX9295D（双目场景两颗 sensor 共享这颗加串器） |
| `N4` | 加串器侧 MIPI 4 lane |
| `R3` / `R8` | **两颗 sensor 的复位引脚不同**：左目复位接加串器 MFP3，右目复位接 MFP8 |
| `T7` | 加串器 MFP7 触发同步曝光，左右目共用同一条触发链路 |

注意两个 emode 只有 `A/B` 与 `R3/R8` 两段不同——两颗 sensor 除复位引脚外硬件连接完全一致，因此共用同一套 init setting、stream on/off setting 与效果库，仅 i2c 地址与复位信息由 emode 区分。

`extra_mode` 与左右目的对应关系：

| extra_mode | 枚举 | 含义 | sensor 默认 i2c 地址 | 对应 App 配置 |
| --- | --- | --- | --- | --- |
| 0 | `KKC5M01_A_M24F190D12P0A2_S5N4R3T7E5` | 左目（slot A） | 0x36 | `linear_2592x1944_raw12_30fps_left.c`（addr 0x36） |
| 1 | `KKC5M01_B_M24F190D12P0A2_S5N4R8T7E5` | 右目（slot B） | 0x10 | `linear_2592x1944_raw12_30fps_right.c`（addr 0x37） |

### emode_data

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

- 左右目共享同一颗 MAX9295D（`serial_addr` 相同）、同一颗 EEPROM 与同一份效果库 `lib_KK_dual_og05d1s_PWL.so`，差异只在 `sensor_addr`。
- `emode_data` 中的 `sensor_addr`（A: 0x36 / B: 0x10）是器件**默认** i2c 地址，用于地址重映射过程；SoC 侧最终访问地址由 App 配置中的 `addr` 指定（重映射机制见 [Serdes 配置设计说明](./01_debug_config.md#emode_data-配置)）。**左右目 App 配置的 `addr` 必须错开**（本例 0x36 / 0x37），否则两颗 sensor 在同一 i2c 总线上地址冲突。

### sensor_config_index_funcs

`CONFIG_INDEX_INIT` 与单目 RAW 驱动一致，本例只有触发同步一路：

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

本例 App `config_index=512 (0x200)` = **bit9 = B_TRIG_SHUTTER_SYNC**，由 `sensor_config_do` 调用 `sensor_config_index_trig_mode`，配置 deserial TX / serial RX 的 mfp，把 SoC LPWM 触发波形经 GMSL 反向通道透传到 sensor 侧 FSYNC——左右目共用 T7 触发链路，保证两颗 sensor 同步曝光（双目立体匹配的前提）。各 bit 位含义见 [config_index 配置](./01_debug_config.md#config_index-配置)。

```c
static int32_t sensor_config_index_trig_mode(sensor_info_t *sensor_info)
{
    // ... 变量与判空省略
    // 1. 取 maxim deserial 操作集
    maxops = DESERIAL_MAXOPS(deserial_if);
    // 2. 从 emode 解析 serial 的 trigger mfp 编号（T7 → 7）
    ser_trig_mfp = vin_sensor_emode_parse(sensor_info, 'T');
    // 3. 统计已配置触发 pin 数，决定 gpio_id
    for (int32_t i = 0; i < DES_LINK_NUM_MAX; i++)
        if (TRIG_PIN(deserial_if, i) >= 0)
            trig_pin_num++;
    if (trig_pin_num == 1)
        gpio_id = 1;
    else
        gpio_id = sensor_info->deserial_port;
    // 4. deserial TX mfp 配置（发触发）
    ret = maxops->mfp_cfg(deserial_if, GPIO_TX_GMSL, gpio_id, sensor_info->deserial_port);
    // 5. serial RX mfp 配置（收触发）
    ret = max_serial_mfp_config(sensor_info, ser_trig_mfp, GPIO_RX_GMSL, gpio_id);
    return 0;
}
```

流程中通用层接口（`vin_sensor_emode_parse` / `DESERIAL_MAXOPS` / `TRIG_PIN` / `mfp_cfg` / `max_serial_mfp_config`）的说明见 [MAXIM camera Bring-Up](./02_max_camera.md#sensor_config_index_trig_shutter_mode)。

### init

与单目 GMSL 驱动相比，双目 og05d1sstd 的 init 有两点关键差异：

1. **不调用 max_serial_init**：两颗 sensor 共享一颗 MAX9295D，加串器由 serial 模块（`serial/max9295d/`，部署为 `libmax9295d.so`）以 link 为粒度**只初始化一次**。若 sensor 驱动在各自的 init 里初始化加串器，右目 init 会覆盖左目已配置好的加串器。因此 `sensor_init` 只操作本颗 sensor。
2. **RAW sensor 要下发 init setting 并填充 tuning data**（YUV 模组如 ar0820std 两者都省）：

```c
static int32_t sensor_init(sensor_info_t *sensor_info)
{
	int ret = RET_OK;
	// 组内序号由框架解析 link_desp 的 '+' token 后填入（左目 0/2，右目 1/2）
	vin_info("%s init [%d/%d]: bus %d port %d sensor 0x%02x serial 0x%02x extra_mode %d\n",
			sensor_info->sensor_name, sensor_info->group_sensor_index,
			sensor_info->group_sensor_count, ...);

	// 1. 本颗 sensor 的 init setting（左右目共用同一份数组，仅 sensor_addr 不同）
	int setting_size = sizeof(og05d1s_raw12_DCG_init_setting) / sizeof(uint32_t) / 2;
	ret = vin_write_array(sensor_info->bus_num, sensor_info->sensor_addr,
			SENSOR_REG_WIDTH, setting_size, (uint32_t *)og05d1s_raw12_DCG_init_setting);
	if (ret < 0) { ... return ret; }

	// 2. 填充 ISP tuning data：PWL 模式、VMAX/HMAX、曝光/增益范围、bayer RGGB、stream on/off 寄存器
	{
		sensor_tuning_data_t tuning_data;
		// ... 填充省略
		tuning_data.mode = PWL_M;
		tuning_data.sensor_data.VMAX = OG05D1S_DCG_RAW12_30FPS_VTS;
		tuning_data.sensor_data.HMAX = OG05D1S_DCG_RAW12_30FPS_HTS;
		sensor_data_bayer_fill(&tuning_data.sensor_data, 12, (uint32_t)BAYER_START_B, (uint32_t)BAYER_PATTERN_RGGB);
		memcpy(stream_on, og05d1s_stream_on_setting, sizeof(og05d1s_stream_on_setting));
		memcpy(stream_off, og05d1s_stream_off_setting, sizeof(og05d1s_stream_off_setting));
		ret = vin_sensor_tuning_init(sensor_info, &tuning_data);
		if (ret < 0) { ... return -RET_ERROR; }
	}

	// 3. 下发 config_index 中的可选配置（本例为触发同步链路，见上一节）
	ret = sensor_config_do(sensor_info, CONFIG_INDEX_INIT, sensor_config_index_funcs);
	return ret;
}
```

- GPIO 上电由模块注册的 `power_on`/`power_off` 接口完成（配合 dts 的 `gpio_pin` / `gpio_level` / `power_mode` 配置），`sensor_init` 内部不调用 poweron（与 ar0820std 在 init 里调用 sensor_poweron 的写法不同）。
- sensor_init 调用时机为 camera attach 阶段（示例程序 get_multi_vin_data 中为 hbn_camera_attach_to_deserial），左右目各调用一次，`extra_mode` 分别选中 A/B 两个 emode。

### start / stop

- RAW sensor 由软件写 stream 寄存器出流/关流（对比 YUV shutter-sync 模组不写 stream 寄存器）。
- 双目关键点：**每个槽位只操作自己的 sensor**——start/stop 只向本颗 sensor 的 `sensor_addr` 写 stream on/off setting，左右目互不影响：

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

`sensor_stop` 同理写 `og05d1s_stream_off_setting`。sensor_start / sensor_stop 调用时机为 hbn_vflow_start / hbn_vflow_stop。

### power_on / power_off / deinit

- `power_on` / `power_off` 通过 `vin_power_ctrl` 按 GPIO 序列上/下电，写法与单目一致（见 [MAXIM camera Bring-Up](./02_max_camera.md#power_on)）。
- `deinit` 为**空实现**：双目模组的供电由 POC 按整条 link 管理、复位经加串器 MFP（R3/R8）由 serial 模块处理，sensor 驱动无需在 deinit 中单独下电。

```c
int sensor_deinit(sensor_info_t *sensor_info)
{
    (void)sensor_info;
    return 0;
}
```

### aexp_line_gain_control / awb_cct_control / userspace_control

RAW sensor 板端跑 ISP，这三个接口**都要注册**（与 YUV 单目 ar0820std 正好相反）：

- `aexp_line_gain_control`：PWL 模式下写曝光/增益寄存器，用 group hold + manual launch 保证一组寄存器同帧原子生效；
- `awb_cct_control`：写 sensor 侧 WB gain 寄存器（0x55e0~0x5de7 三组）；
- `userspace_control`：上报用户空间可控项 `HAL_AWB_CCT_CONTROL + HAL_AE_LINE_GAIN_CONTROL`。

### 驱动部署

1. 进入 `source/hobot-camera/drivers` 目录，执行 `make` 编译。
2. 将 `libog05d1sstd.so.1.0.0` 拷贝到板端 `/usr/hobot/lib/sensor/`。
3. 加串器模块 `libmax9295d.so` 同样部署在 `/usr/hobot/lib/sensor/`，负责 MAX9295D 的按 link 初始化与复位（R3/R8）时序。

## App 配置

- 配置目录：`source/hobot-multimedia-samples/debian/app/multimedia_samples/vp_sensors/og05d1sstd/`，双目需要**两份**配置：
  - `linear_2592x1944_raw12_30fps_left.c` → `og05d1sstd_linear_2592x1944_raw12_30fps_left`（左目）
  - `linear_2592x1944_raw12_30fps_right.c` → `og05d1sstd_linear_2592x1944_raw12_30fps_right`（右目）
- 两份配置需**同时**在 vp_sensor_config_list 中注册，且运行时必须同时选择（见整组校验）。
- 通用配置参考 [数据结构](/Advanced_development/multimedia_development/multimedia_api/hbn_api)。

### 左右目差异项

两份配置除以下三个字段外完全一致（各自持有独立的静态结构体）：

| 配置项 | left（左目） | right（右目） | 说明 |
| --- | --- | --- | --- |
| `camera_config.addr` | 0x36 | 0x37 | SoC 侧访问地址，**必须错开**（默认地址 0x36 / 0x10 由 emode 提供，右目经加串器重映射到 0x37） |
| `camera_config.extra_mode` | 0 | 1 | 分别对应驱动中 `KKC5M01_A`（左目）/ `KKC5M01_B`（右目）两个 mode_type |
| `deserial_config.link_desp[i]` | `"og05d1sstd:0@512"` | `"og05d1sstd:1@512"` | 静态默认值，实际 link 由示例程序运行时拼接覆盖（见下节） |

### 主要参数

以 left 配置为例（right 除差异项外取值相同）：

| 配置项    | 参数名                      | 取值说明                                        |
| --------- | --------------------------- | ----------------------------------------------- |
| 顶层      | `config_file`               | `linear_2592x1944_raw12_30fps_left.c` / `_right.c` |
|           | `sensor_name`               | `og05d1sstd-30fps`                              |
|           | `chip_id_reg` / `chip_id`   | 0 / 0xA55A（GMSL 不做 chip-id 探测，bypass）    |
|           | `sensor_type`               | SENSOR_TYPE_GMSL_RAW                            |
|           | `sensor_group_count`        | 2（双目整组，用于示例程序条件判断）             |
| Camera    | `name` / `addr`             | `og05d1sstd` / 0x36（左）、0x37（右）           |
|           | `eeprom_addr`               | 0x50                                            |
|           | `serial_addr`               | 0x40（左右目共享的 MAX9295D）                   |
|           | `sensor_mode`               | 0x5（GMSL mode）                                |
|           | `extra_mode`                | 0（左）/ 1（右），对应驱动左右目 emode          |
|           | `config_index`              | 512（B_TRIG_SHUTTER_SYNC，双目同步曝光）        |
|           | `fps`                       | 30                                              |
|           | `width` / `height`          | 2592 / 1944                                     |
|           | `calib_lname`               | `lib_KK_dual_og05d1s_PWL.so`（左右目共用）      |
| Deserial  | `name` / `addr`             | `max96712` / 0x29                               |
| VIN node  | `bus_main` / `bus_second`   | 3 / 3                                           |
|           | `mipi_rx`                   | 4（左右目同一 mipi_rx，靠 VC 区分）             |
|           | `vc_index`                  | 静态均为 0，运行时按 link_desp token 分配（左 0 / 右 1） |
|           | `cim_isp_flyby`             | 0（offline）                                    |
|           | `ipi_channels`              | 1                                               |
|           | `lpwm_attr`                 | 30fps 周期 33333µs 触发波形（fsync 触发源）     |
| VIN 输出  | `ddr_en`                    | 1                                               |
|           | `wstride`                   | 3904（align32(2592×12/8)=3888→3904，与 ISP 对齐） |
|           | `pack_mode`                 | 1                                               |
|           | `pingpong_ring`             | 1                                               |
| ISP       | `isp_attr` 等               | 非 NULL（hw_id 3 / slot_id 4），RAW 走板端 ISP  |

### sensor_group_count：整组校验

`sensor_group_count = 2` 告诉示例程序：该模组在**同一条 link** 上有 2 颗 sensor。`get_multi_vin_data` 统计每条 link 上实际运行的 sensor 数，与 `sensor_group_count` 不符直接报错退出，避免"只点亮单目"的半配置状态：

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

因此运行示例程序时，左右目两份配置必须一起选择，只选一份会得到 `The module includes 2 sensors, but only 1 is running` 并退出。

### link_desp 运行时拼接与 VC 分配

示例程序按 pipeline 顺序处理同一条 (mipi_rx, link_port) 上的多颗 sensor：第 1 颗**写入** link_desp，第 2 颗起**追加** `+` token：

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

两条 update/append 分别生成 `"%.32s:%d@%d"` 与 `"+%.32s:%d@%d"`（name:extra_mode@config_index），本例最终 link_desp 为：

```text
og05d1sstd:0@512+og05d1sstd:1@512
```

`+` token 表示同一根 link 上的多颗 sensor，每个 token 携带自己的 `extra_mode` 与 `config_index`。随后按 token 顺序分配 VC（左目 VC0、右目 VC1），并回填各 pipeline 的 VIN 配置；未用到的 link 会被清空：

```c
vin_node_attr->cim_attr.vc_index = vc_start_index;   // 左目回填 0，右目回填 1
```

驱动侧框架解析同一份 link_desp，把组内序号填进 `sensor_info->group_sensor_index / group_sensor_count`（左目 0/2、右目 1/2），与驱动 init 的打印对应。

## 程序验证

1. **get_multi_vin_data**：同时选择左右目两份配置运行，确认两路 RAW12 出图、分辨率 2592×1944、帧率符合 30fps 配置。
2. **双目同步**：检查两路画面的帧号/时间戳对齐，确认 fsync 触发链路（config_index=512）生效。

常见问题见 [Camera Sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq)。
