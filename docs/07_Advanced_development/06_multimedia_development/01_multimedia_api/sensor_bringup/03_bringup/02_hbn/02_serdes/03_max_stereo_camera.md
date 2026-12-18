---
sidebar_position: 3
title: "MAXIM GMSL 双目 camera Bring-Up"
description: "MAXIM GMSL 双目 sensor 点亮流程（以 OG05D1S ×2 + MAX9295D + MAX96712 双目模组为例）"
---


#  MAXIM GMSL 双目 camera Bring-Up

## 范围

- 本文以 **OG05D1S ×2（KK 双目模组 KKC5M01）+ MAX9295D + MAX96712** RAW sensor 为例，说明"一根 GMSL link 上挂两颗 sensor"的双目模组适配流程。
- 相对单目流程（见 [MAXIM GMSL 单目相机 Bring-Up](./02_max_camera.md)），双目的差异集中在三处：
  1. **sensor 驱动**：
    - 用两个 mode_type（emode）区分左右目，两颗 sensor 共享一颗加串器
    - 加串器初始化下沉到 serial 模块， 不在 sensor 驱动中调用
  2. **App 配置：vp_sensors**：
    - 左右目各一份 vp_sensor 配置，`addr` 错开、`extra_mode` 与驱动左右目 emode 一一对应
    - `sensor_group_count = 2`： SDK 中的多媒体示例程序用来做参数校验，用户正式程序可以忽略
  3. **应用程序**：
    - SDK 中的示例程序：调用 `vp_sensors.c` 中实现的函数 按 link 运行时拼接 `link_desp`（`+` 分隔同链多颗 sensor）和 vc 分配。
    - 用户自己的程序：按照实际接入的 sensor 情况，配置固定的 `link_desp` 与 vc (参考 [Serdes 模组概述](./01_debug_config.md#link_desp) 中**场景四**和**场景五**)
- 通用概念与 dts 配置请先阅读 [Camera 调试指南](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview)。

:::note
该部分内容以 RDK S100 / S600 开发板 + KK 双目 OG05D1S（KKC5M01）模组为例进行讲解，其他硬件平台或者 camera 模组以实际情况为准。
:::

**源码位置**

- og05d1s 驱动目录：`source/hobot-camera/drivers/sensor/og05d1sstd`
- serial 驱动目录：`source/hobot-camera/drivers/sensor/serial/max9295d`
- deserial 驱动目录：`source/hobot-camera/drivers/deserial/max96712`
- App 配置 vp_sensors 目录：`source/hobot-spdev/src/vp_sensors/og05d1sstd`
- 示例程序目录：`source/hobot-multimedia-samples/debian/app/multimedia_samples/sample_vin`
src/deserial/
## 双目模组信息
必须拿到双目模组的信息才能进行驱动和 vp_sensors 的配置

### 硬件框图
![KKC5M01 硬件框图](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/KKC5M01.png)
### 加串器引脚分配

瞰瞰双目双目模组的加串器 MAX9295D 引脚分配如下（来源：KK 提供的串行器硬件接口配置表，备注列照录原文）：

| 引脚 | 接线网络 | 备注 |
| --- | --- | --- |
| MFP0 | IMU_FSIN | IMU 同步输入/输出 |
| MFP1 | IMU_FSOUT | IMU 同步输出(预留) |
| MFP2 | EEPROM_WP | EEPROM 写保护 |
| MFP3 | CAMR1_RESET | SENSOR1 复位 |
| MFP4 | CFG0 | 串行器 I2C 地址选择 0X80 |
| MFP5 | CFG1 | 串行器 COAX、GMSL2、6Gbps 模式选择 |
| MFP6 | CAMR1_INTR | SENSOR1 错误中断输出(INTR,ERRB) |
| MFP7 | FSYNC | SENSOR1,SENSOR2 PWM 同步 |
| MFP8 | CAMR2_RESET | SENSOR2 复位 |
| MFP9 | CAMR2_INTR | SENSOR2 错误中断输出(INTR,ERRB) |
| MFP10 | IMU_RST | IMU 复位脚 |
| MFP11 | IMU_I2C_SDA | IMU I2C/UART_RX (预留) |
| MFP12 | IMU_I2C_SCL | IMU I2C/UART_TX (预留) |
| MFP13 | IMU_ACCEL_INT1 | IMU ACCEL 中断 |
| MFP14 | IMU_GYRO_INT3 | IMU GYRO 中断 |
| MFP15 | I2C_SDA | Sensor_L,Sensor_R,EEPROM,IMU |
| MFP16 | I2C_SCL | Sensor_L,Sensor_R,EEPROM,IMU |

表中与驱动配置直接相关的引脚：

- MFP3（CAMR1_RESET）/ MFP8（CAMR2_RESET）分别是 SENSOR1 / SENSOR2 的复位引脚，对应 emode 中的 `R3` / `R8`，即 SENSOR1 为左目（slot A）、SENSOR2 为右目（slot B）；
- MFP7（FSYNC）是 SENSOR1、SENSOR2 的同步信号，对应 emode 中的 `T7`；
- MFP4（CFG0）选择串行器 I2C 地址，表中的 0X80 是 7 位地址 0x40 的 8 位写地址，与 `emode_data` 中 `serial_addr = 0x40` 一致；
- MFP15 / MFP16 是两颗 sensor、EEPROM 与 IMU 共用的 I2C 总线，这些器件经加串器透传到 SoC 侧同一总线，因此左右目 App 配置的 `addr` 必须错开（见 [emode_data](#emode_data) 段）。

### 模组 I2C 地址分配

瞰瞰双目模组内各 I2C 器件地址如下（I2C 地址为 KK 原文的 8 位写地址，7 位地址为换算值）：

| 模块 | 型号 | I2C 地址（8bit） |  I2C 地址(7bit) |
| --- | --- | --- | --- |
| Sensor_1 | OG05D10 | 0X6C | 0x36 |
| Sensor_2 | OG05D10 | 0X20 | 0x10 |
| Serializer | MAX9295D | 0x80(8bit) | 0x40 |
| EEPROM | FM24C64DA1 | 0XA0(8bit) | 0x50 |
| IMU | IMU611E | 0X30(8bit) | 0x18 |

`emode_data` 依赖这个表格的配置：
1. Sensor_1 / Sensor_2 对应左右目 `sensor_addr`（0x36 / 0x10）
2. EEPROM 对应 `eeprom_addr = 0x50`
3. MAX9295D 对应 `serial_addr = 0x40`

## dts 配置

- GMSL dts 涉及 vcon GMSL RX、poc_map、deserial 节点等，与单目一致，配置方法参考 [修改平台设备树](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview#修改平台设备树-dts)。

## sensor 驱动
### 枚举与变量
#### sensor_module_t


- 需实现的接口：`init`、`deinit`、`start`、`stop`、`power_on`、`power_off`。
- OG05D1S 是 RAW12 sensor，板端跑 ISP，因此**额外注册** `aexp_line_gain_control` / `awb_cct_control` / `userspace_control`（单目 YUV 模组 ar0820std 不注册这三个接口，差异见 [MAXIM GMSL 单目相机 Bring-Up](./02_max_camera.md)）。
- `CAM_MODULE_FLAG_A16D8` 表示寄存器 16 位地址 / 8 位值（REG16_VAL8）。
- 文件名：`og05d1sstd_utility.c`（emode 枚举与 setting 在 `og05d1sstd_setting.h`）；结构体/模块名：`og05d1sstd`；库名：`libog05d1sstd.so.1.0.0`，部署到板端 `/usr/hobot/lib/sensor/`。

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

双目模组在驱动侧的建模就是**一个驱动库 + 两个 emode**：slot A（左目）/ slot B（右目）。枚举定义在 `og05d1sstd_setting.h`，枚举数值即 vp_sensors 配置中的 `extra_mode`：

```c
enum OG05D1S_MODE_TYPE {
    KKC5M01_A_M24F190D12P0A2_S5N4R3T7E5 = 0,  /* sensor A raw12 DCG */
    KKC5M01_B_M24F190D12P0A2_S5N4R8T7E5 = 1,  /* sensor B raw12 DCG */
    OG05D1S_MODE_MAX,
    OG05D1S_MODE_NUM = OG05D1S_MODE_MAX + 1,
};
```

枚举命名按模组实际情况解码（通用字段规则见 [Serdes Serdes 模组概述](./01_debug_config.md#emode_data-配置)）：

| 字段 | 含义 |
| --- | --- |
| `KKC5M01` | 模组厂及模组型号（KK 双目 OG05D1S 模组） |
| `A` / `B` | **双目槽位**：A = 左目，B = 右目（同一根 GMSL link 上的两颗 OG05D1S） |
| `M24` | sensor mclk 24MHz（模组带独立晶振，故 `serial_rclk_out = 0`） |
| `F190` / `D12` | lens FOV 190°；输出 RAW12 |
| `P0A2` / `E5` | 模组厂自定义扩展字段，通用框架不解析 |
| `S5` | 加串器类型 MAX9295D（双目场景两颗 sensor 共享这颗加串器） |
| `N4` | 加串器侧 MIPI 4 lane |
| `R3` / `R8` | **两颗 sensor 的复位引脚不同**：左目复位接加串器 MFP3，右目复位接 MFP8（完整引脚分配见 [加串器引脚分配](#加串器引脚分配)） |
| `T7` | 加串器 MFP7（FSYNC）触发同步曝光，左右目共用同一条触发链路（见 [加串器引脚分配](#加串器引脚分配)） |

注意两个 emode 只有 `A/B` 与 `R3/R8` 两段不同——两颗 sensor 除复位引脚外硬件连接完全一致，因此共用同一套 init setting、stream on/off setting 与效果库，仅 i2c 地址与复位信息由 emode 区分。

`extra_mode` 与左右目的对应关系：

| extra_mode | 枚举 | 含义 | sensor 默认 i2c 地址 | 对应 App 配置 |
| --- | --- | --- | --- | --- |
| 0 | `KKC5M01_A_M24F190D12P0A2_S5N4R3T7E5` | 左目（slot A） | 0x36 | `linear_2592x1944_raw12_30fps_left.c`（addr 0x36） |
| 1 | `KKC5M01_B_M24F190D12P0A2_S5N4R8T7E5` | 右目（slot B） | 0x10 | `linear_2592x1944_raw12_30fps_right.c`（addr 0x37） |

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

- 左右目共享同一颗 MAX9295D（`serial_addr` 相同）、同一颗 EEPROM 与同一份效果库 `lib_KK_dual_og05d1s_PWL.so`，差异只在 `sensor_addr`。
- `emode_data` 中的 `sensor_addr`（A: 0x36 / B: 0x10）是器件**默认** i2c 地址，用于地址重映射过程；SoC 侧最终访问地址由 App 配置中的 `addr` 指定（重映射机制见 [Serdes Serdes 模组概述](./01_debug_config.md#emode_data-配置)）。**左右目 App 配置的 `addr` 必须错开**（本例 0x36 / 0x37），否则两颗 sensor 在同一 i2c 总线上地址冲突。

### 回调函数

#### init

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

#### start / stop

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

#### power_on / power_off / deinit

- `power_on` / `power_off` 通过 `vin_power_ctrl` 按 GPIO 序列上/下电，写法与单目一致（见 [MAXIM GMSL 单目相机 Bring-Up](./02_max_camera.md#power_on)）。
- `deinit` 为**空实现**：双目模组的供电由 POC 按整条 link 管理、复位经加串器 MFP（R3/R8）由 serial 模块处理，sensor 驱动无需在 deinit 中单独下电。

```c
int sensor_deinit(sensor_info_t *sensor_info)
{
    (void)sensor_info;
    return 0;
}
```

#### sensor_config_index_funcs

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

流程中通用层接口（`vin_sensor_emode_parse` / `DESERIAL_MAXOPS` / `TRIG_PIN` / `mfp_cfg` / `max_serial_mfp_config`）的说明见 [MAXIM GMSL 单目相机 Bring-Up](./02_max_camera.md#sensor_config_index_trig_shutter_mode)。

#### 2A 相关回调函数

RAW sensor 板端跑 ISP，这三个接口**都要注册**（与 YUV 单目 ar0820std 正好相反）：

- `aexp_line_gain_control`：PWL 模式下写曝光/增益寄存器，用 group hold + manual launch 保证一组寄存器同帧原子生效；
- `awb_cct_control`：写 sensor 侧 WB gain 寄存器（0x55e0~0x5de7 三组）；
- `userspace_control`：上报用户空间可控项 `HAL_AWB_CCT_CONTROL + HAL_AE_LINE_GAIN_CONTROL`。

### 驱动部署
1. 进入 RDK 根目录， 执行 `./mk_debs.sh hobot-camera` 编译并打包
2. 把生成的 deb 包 `out/product/deb_packages/hobot-camera_*_arm64.deb`，传输到 RDK 开发板上
3. 在开发板中执行 `dpkg -i hobot-camera_*_arm64.deb` 命令安装 deb 包

## App 配置：vp_sensors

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
|           | `lpwm_attr`                 | 30 fps 周期 33333µs 触发波形（fsync 触发源）     |
| VIN 输出  | `ddr_en`                    | 1                                               |
|           | `wstride`                   | 3904（align32(2592×12/8)=3888→3904，与 ISP 对齐） |
|           | `pack_mode`                 | 1                                               |
|           | `pingpong_ring`             | 1                                               |
| ISP       | `isp_attr` 等               | 非 NULL（hw_id 3 / slot_id 4），RAW 走板端 ISP  |

### SDK 的示例程序需要的参数
由于 SDK 支持多种 serdes 模组，并且模组是可插拔的，所以增加如下 3 个环节，适配这种动态插拔的情况（客户的正式程序中不需要）

#### sensor_group_count 校验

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

#### link_desp 拼接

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
`+` token 表示同一根 link 上的多颗 sensor，每个 token 携带自己的 `extra_mode` 与 `config_index`。

#### VC 分配
VC 分配在上一节 link_desp 拼接完成之后、deserial 与 vin node 创建之前进行，分两步：
1. 示例程序对每个用到的 deserial 调一次 `vp_deserial_vc_alloc_idx`，按 link_desp 的 token 顺序统一分配；
2. 创建每条 pipeline 的 vin node 前，再用 `vp_deserial_vc_get_idx` 按 `extra_mode` 查回本颗 sensor 分到的 VC，填进 `cim_attr.vc_index`。

接口实现 ：`source/hobot-spdev/src/vp_sensors/vp_sensors.c` 
示例程序的调用： `sample_vin/get_multi_vin_data/get_multi_vin_data.c`。

## 程序验证

### 同时获取双目图像
 **get_multi_vin_data**：link_desp 配置成 `og05d1sstd:0@512+og05d1sstd:1@512`（`+` 号两端分别对应左目和右目）时表示当前 link 接入了一个双目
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
### 只获取单目图像
 **get_vin_data**：link_desp 配置成 `og05d1sstd:0@512+og05d1sstd:0@512`（`+` 号两端的配置完全一致）时表示 双目模组只跑单目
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
常见问题见 [Camera Sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq)。
