---
title: "3 应用场景介绍"
description: "时间同步应用场景：示例源码目录与编译，多路 Camera 同步配置方法，Camera 与 Lidar 时间对齐同步，Lidar 与 IMU 同步"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 3 应用场景介绍

## 多路 Camera 同步

### 多路 Camera 同步配置方法

#### LPWM 配置计算说明

LPWM 的 trigger 源为 PPS，常用周期为 1s，在收到 trigger 信号后，首先进行一个 offset 的时间偏移，接着会输出连续方波，方波的周期以及有效电平的时间由配置所得，当下一个 trigger 信号到来，会重复偏移以及出波。

offset 设置依赖于 sensor fps，如果 fps 不能被 1s 整除，则需要设置 offset，反之 offset 设置为 0。

常见场景如接入 30 fps sensor，period 应设置为 1s/fps = 33333us。sensor 在跑完 30 帧经过 999,990us，与下次 PPS trigger 会有 10us 的间隙，因此 offset 应设为 10us（至少 10us，至多 period - duty_time us，为了稳妥，建议在计算出的 offset 基础上再加 1），否则 lpwm 会在 1s 内发出 31 个方波。

由于硬件或者外设差异，PPS 落在了高电平区域，若关闭缓慢同步功能或者缓慢同步成功后需要走完高电平区域才能进入下一个 trigger 周期，即重新计算 offset，此时可能存在 trigger 周期内 LPWM 波形未达到预期数量，导致曝光同步下 sensor 帧率不符合预期，可将 offset 适当增加保证 PPS 每次一定落在低电平区域，输出预期的波形。

```text
Period = 1000000 / fps
Offset = 1000000 - Period * fps + 1
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/camsys/lpwm_01.png" alt="LPWM示意图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

##### 推荐使用配置

| 使用场景 | trigger_source | trigger_mode | duty_time | offset | period |
|---------|----------------|--------------|-----------|--------|--------|
| 全 30 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 33333 |
| 全 25 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 40000 |
| 12.5/25 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 80000/40000 |
| 30/10 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 33333/100000 |

#### 多路 Camera 同步连接

对于单 S100 的 Camera 接入场景，其一般连接方式如下：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_02.png" alt="多路Camera同步连接示意图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

其中：

- S100 的 trigger 源可来自外部 GPS 设备，或网络 ETH PPS。
- MCU 与 S100 之间也可同步。
- 同 S100 内的不同 LPWM 之间可选同一同步源实现。
- 不同的 DES 可以连接不同的 LPWM 通道。
- SerDes 可通过 Link 线缆上的反向通道将 LPWM 信号透传到 Sensor 侧，连接为 FSYNC，做同步触发。

#### LPWM 触发源选择

LPWM 模块有多种触发源可选，对于上述硬件连接方式，仍可有多种源可以选择，可参考：[LPWM 推荐使用配置](#推荐使用配置)。

本方案中使用 Acore ETH PPS0 作为 LPWM 的触发源：

- 其与 Lidar 都使用网络同步，可使用 PHC 时间作为统一时间轴。
- Acore ETH PPS 误差最小，建议优先使用。

对于使用 Acore ETH PPS0 同步源，使用 fixed mode 时，其上升沿基于 PPS 整秒时间有一固定偏移 536.871ms，需要在使用时按需求进行 offset 计算与配置，更多可参考：[Acore ETH PPS 说明](../01_hardware.md#Acore_Eth_PPS)。

#### Camera 同步模式选择

Sensor 曝光输出一般有 Master 模式（主动曝光输出，按配置，只要开流自动出帧）与 Slave 模式（等待触发曝光输出、需 trigger 后才输出），对于一般运行默认使用 Master 模式运行，而要同步输出则使用 Slave 模式。

以下以 AR0820 模组为例说明 Slave 模式：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_05.png" alt="AR0820模组Slave模式时序示意图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

同样的 slave 模式，还有多种同步方式，其中常用的为 shutter sync：该模式在 trigger 后固定时间出图（可保证 FS 时间戳对齐），且不会丢失 trigger 信号（即在出图过程中来了 trigger 信号，不会被忽略）。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_06.png" alt="shutter sync同步模式时序示意图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

配置如下：

```text
// 参见: source/hobot-camera/drivers/sensor/ar0820/inc/ar0820_setting.h
uint16_t ar0820_trigger_standard_setting[] = {
    //0x301A, 0x0058, // RESET_REGISTER_RESET,RESET_REGISTER_STDBY_EOF
    0x301A, 0x0958, // RESET_REGISTER_GPI_EN, FORCED_PLL_ON
    0x31C6, 0x2000, // MASK_FRAMER_STANDBY
    0x30B0, 0x8100, // PIXCLK_ON
    0x30CE, 0x0000, // TRIGGER STANDARD MODE
    0x30CE, 0x0000, // TRIGGER STANDARD MODE
};
uint16_t ar0820_trigger_shutter_sync_setting[] = {
    //0x301A, 0x0058, // RESET_REGISTER_RESET,RESET_REGISTER_STDBY_EOF
    0x301A, 0x095C, // RESET_REGISTER_GPI_EN, FORCED_PLL_ON, STREAM
    0x31C6, 0x2000, // MASK_FRAMER_STANDBY
    0x30B0, 0x8100, // PIXCLK_ON
    0x30CE, 0x0120, // TRIGGER SHUTTER SYNC MODE
    0x30CE, 0x0120, // TRIGGER SHUTTER SYNC MODE
};
uint16_t ar0820_trigger_gpio_setting[][8] = {
    {
        0x340A, 0x00EE, // GPIO0_INPUT_ENABLE
        0x340A, 0x00EE, // GPIO0_INPUT_ENABLE
        0x340C, 0x0002, // GPIO_ISEL
        0x340E, 0x2100, // GPIO_OSEL
    },
    {
        0x340A, 0x00DD, // GPIO1_INPUT_ENABLE
        0x340A, 0x00DD, // GPIO1_INPUT_ENABLE
        0x340C, 0x0008, // GPIO_ISEL
        0x340E, 0x2100, // GPIO_OSEL
    },
    {
        0x340A, 0x00BB, // GPIO2_INPUT_ENABLE
        0x340A, 0x00BB, // GPIO2_INPUT_ENABLE
        0x340C, 0x0020, // GPIO_ISEL
        0x340E, 0x2010, // GPIO_OSEL
    },
    {
        0x340A, 0x0077, // GPIO3_INPUT_ENABLE
        0x340A, 0x0077, // GPIO3_INPUT_ENABLE
        0x340C, 0x0080, // GPIO_ISEL
        0x340E, 0x0210, // GPIO_OSEL
    },
};
```

在实际使用时，根据 config_index 的使能同步功能（需要 sensor 库有相应的实现）。

:::info 注意

以上仅为 AR0820 的示例，其它 Camera 类似，此处 Camera 同步功能主要需配置：

- Slave 模式：根据实际需要配置模组的 SYNC 模式。
- FSYNC 选择：根据模组实际硬件连接，选用正常的 GPIO 作为 FSYNC 使用。
:::

对于 Camera 的 FSYNC 信号输出，不同的模组可能有不同的特性，如：

- FSYNC 信号只用于对齐曝光输出，并不能控制帧率，因此 LPWM 的周期需与实际帧率匹配设置。
- 可能是纯 Slave 模式，没有 FSYNC 信号就不出帧，也可能只是用于对齐，就算无 FSYNC 也会出帧。
- 需注意同步模式的选择，是同步曝光，还是同步出图。
- 若为同步曝光，则是曝光时刻同步，曝光完成后直接读图输出，出图时间受曝光时间影响，可能时间戳不完全一致。
- 若为出图同步，即曝光后在指定的同一时刻读图输出，可保证时间戳一致，本方案中使用出图同步方式。
- 不同的模组其曝光时间可能不同，因此在同步完成后输出的时间戳可能不一致。

#### Camera 配置

以下为单路 AR0820 的同步配置：

```c
static camera_config_t ar0820std_camera_config = {
	.name = "ar0820std",
	.addr = 0x10,
	.eeprom_addr = 0x53,
	.serial_addr = 0x42,
	.sensor_mode = 0x5,
	.fps = 30,
	.width = 3840,
	.height = 2160,
	.extra_mode = 5,
	.config_index = 512,
	.end_flag = CAMERA_CONFIG_END_FLAG,
};

static poc_config_t g_poc_cfg[] = {
{
	.addr = 0x28,
	.end_flag = POC_CONFIG_END_FLAG,
},
};

static deserial_config_t ar0820std_deserial_config = {
	.name = "max96712",
	.link_desp[0] = "ar0820std:5@512",
	.addr = 0x29,
	/* MFP5 = FSIN trigger input on MAX96712 */
	.gpio_mfp[CAMERA_DES_GPIO_TRIG0] = 5,
	.poc_cfg = &g_poc_cfg[0],
	.end_flag = DESERIAL_CONFIG_END_FLAG,
};
```

此处同步的使能，主要通过 config_index 的 bit9（+512）完成：

```c
static camera_config_t ar0820std_camera_config = {
	.config_index = 512,	/* bit9：使能同步 */
};
```

Deserial 下的 trig_pin 是对硬件连接上 LPWM 连接的 MFP 索引的配置，需 deserial 库中进行相应的支持，在 sensor 配置中通过 `gpio_mfp` 配置使用：

```c
static deserial_config_t ar0820std_deserial_config = {
	.gpio_mfp[CAMERA_DES_GPIO_TRIG0] = 5,
};
```

- 若一路 LPWM 同时触发多路 Camera，则只需配置一个 MFP 索引，各路同为 MFP5：`gpio_mfp[CAMERA_DES_GPIO_TRIG0]`～`[CAMERA_DES_GPIO_TRIG3]` 均为 5。
- 若多路 LPWM 分别触发不同路 Camera，则需按 Link 配置不同的 MFP 索引，如 Link A 为 MFP5、Link B 为 MFP14：`gpio_mfp[CAMERA_DES_GPIO_TRIG0] = 5`，`gpio_mfp[CAMERA_DES_GPIO_TRIG1] = 14`。

#### trigger 配置

LPWM 的配置在 sensor 配置的 `vin_node_attr_t.lpwm_attr` 中完成，配置示例如下，更多可参考：[LPWM 配置项说明](../01_hardware.md#lpwm-配置项说明)：

```c
static vin_node_attr_t ar0820std_vin_node_attr = {
	.lpwm_attr = {
		.lpwm_chn_attr = {
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
		},
	},
};
```

若使用 trigger_mode 为 1，trigger_source 为 8，则使用的是 ETH PPS0 进行同步。

#### 快速示例

Camera 同步无独立函数 API，通过传感器配置文件 + LPWM 配置下发实现。最小配置流程如下（以 AR0820 + ETH PPS0 触发、30 fps 为例）：

1. **配置 Camera 为 Slave/Shutter Sync 模式**：传感器配置中 `config_index` 加 512（bit9）使能同步；`deserial_config_t` 的 `gpio_mfp[CAMERA_DES_GPIO_TRIGn]` 配置 LPWM 所接 MFP 索引。
2. **配置 LPWM 输出**：按 `trigger_source=8`（ETH PPS0）、`trigger_mode=1`（外部触发）、`period=33333us`（1s/30 fps）、`offset` 按计算式 `1000000 - period * fps + 1` 配置。
3. **加载配置并出流**：配置文件随 sensor 库加载，LPWM 按 PPS 触发输出方波，多路 Camera 同步曝光/出图。

```c
static camera_config_t ar0820std_camera_config = {
	.name = "ar0820std",
	.fps = 30,
	.config_index = 512,
	.end_flag = CAMERA_CONFIG_END_FLAG,
};

static deserial_config_t ar0820std_deserial_config = {
	.gpio_mfp[CAMERA_DES_GPIO_TRIG0] = 5,
	.end_flag = DESERIAL_CONFIG_END_FLAG,
};

static vin_node_attr_t ar0820std_vin_node_attr = {
	.lpwm_attr = {
		.lpwm_chn_attr = {
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
		},
	},
};
```

> 板端样例：`get_vin_data` 对 SerDes sensor 通过 `vp_deserial_config_update` 将 `lpwm_chn_attr_t`（`hbn_vin_cfg.h`）同步到 camera 配置；LPWM 各字段含义见 [LPWM 配置项说明](../01_hardware.md#lpwm-配置项说明)。

#### 常见问题

##### 同步模式下帧时间戳的含义？

当使能 MCU 的 RTC 功能时，CIM 硬件会自动锁存 LPWM trigger 信号对应的时间戳，软件会将该时间与 global_time 同步后提供给用户。当 sensor 工作在曝光同步模式下，此时间戳代表 sensor 触发曝光开始的时间。

当 sensor 工作在同步出图或者未同步的状态下，此时 sensor 曝光起始时间与 LPWM 信号无关，即 CIM 的 frame start（tv）与 LPWM trigger（trig_tv）时间之间无关联，此时该值无参考价值，无需关注。

##### 曝光同步下帧率不符合预期怎么办？

由于硬件或者外设差异，PPS 可能落在了高电平区域，若关闭缓慢同步功能或者缓慢同步成功后需要走完高电平区域才能进入下一个 trigger 周期，导致 trigger 周期内 LPWM 波形数量未达到预期，从而影响 sensor 帧率。

实际使用需要确保 PPS 稳定落在低电平区域，因此可以根据实际调试情况适当调大 offset。

## Camera 与 Lidar 同步

### Camera 与 Lidar 时间对齐同步

#### 与 Lidar 连接配合

在有 Lidar 使用的场景中，有连接方案如下：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_03.png" alt="Lidar连接方案示意图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

其中：

- S100 的 trigger 源可来自外部 GPS 设备，或通过网络授时等方式。
- Lidar 设备可以通过相应的授时（如 gPTP）方式，实现与 S100 同源时钟对齐。
- Camera 同步是由 S100 的 LPWM 输出触发给 DES，再分发给各 Camera 实现同步曝光/出图。
- Camera 数据输入到 S100 内 CIM 模块时，会在 Frame Start 时刻打上时间戳记录该帧时间。

#### Camera 与 Lidar 时间对齐需求

对于 Camera 与 Lidar 同时使用且有同步对齐的场景，其一般的功能需求如下：

- Lidar 与 S100 间有时间同步，在同源时间轴上工作。
- Lidar 可基于同步时间按需求启动周期性扫描，此处以 10Hz（100ms 周期）为例，可在整百 ms 处开始扫描。
- Camera 通过 LPWM 基于同步时间 PPS 作为触发源，触发每帧图像的曝光/读出，实现与 Lidar 扫描时间的对齐，此处以 30 fps 为例。
- Camera 图像数据的时间戳需与 Lidar 数据的时间戳在同一时间轴，并有一定的对齐关系，以便融合使用。

其期望的时间对齐目标如下：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_04.png" alt="Camera与Lidar时间对齐目标示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

在 PPS 整秒开始：LPWM 输出并曝光（若 offset 设为 0）、Lidar 开始扫描（若 start 为 0）。

此处软件方案适配上述连接图中实线连接的硬件方案：

- S100 与 Lidar 设备都连接网络交换机，通过网络实现时间同步。
- Lidar 扫描频率为 10Hz，在整百 ms 时刻开始扫描，数据带对齐时间戳。
- 多个 Camera 通过 SerDes 连接 S100，同时接有 LPWM，用于 Camera 的曝光同步的触发。
- LPWM 的触发源使用 Acore 的 ETH PPS0。

#### 典型链路

<DocScope products="RDK S100">

1. Acore 通过 ptp4l 将 PHC 网卡时间同步给激光雷达。
2. 通过 phc2sys 将 PHC 网卡时间同步给 Linux 系统时间（持续进行）。
3. 通过 timesync_sample 将 Acore PHC 时间同步给 MCU 侧 RTC。
4. ETH PHC0 上电默认设置为 FIX MODE，可以使用示波器进行测量确认。
    - fixed mode：固定的 PPS 模式，周期固定，占空比也固定为 46.3%。PPS 输出会随着 PHC 时间的变化而变化。当前软件版本下支持 1 s 周期，波形的整秒时刻是下降沿，经过 536.871 ms 的低电平后，再输出 463.129 ms 的高电平。
5. PPS 触发 LPWM，上升沿有效。
6. RTC 也可以输出 PPS，高电平脉宽 30 µs，上升沿触发整秒输出。
7. LPWM 经过 offset 时间（ETH PPS 和 RTC 触发方式，offset 计算不同）输出 PWM 波，用于触发 sensor 曝光。
8. 同时，LPWM 也会产生触发信号给到 CIM，CIM 锁存 RTC 计数器，后续计算出 trig_tv 和 trig_tv_usec。
9. sensor 受到触发信号后开始曝光，环境不同，曝光时间不同。
10. sensor 积分曝光结束出图时，CIM 收到 frame start 中断并锁存计时器时间到 tv 参数，frame start 时刻也会锁存。
11. 第 10 点默认 global time 为 RTC，tv 和 tv_usec 才是从 RTC 获取；如果 global time 设置为 system 或者 phc，则对应获取时间戳。
12. CIM 收到 FS 后产生中断，通过 ktime_get_raw() 接口读取 boot time，作为 timestamp。
13. CIM 将 camera 数据、timestamp、trig_tv、trig_tv_usec、tv、tv_usec 都打包放在 camera buffer img 中。

![相机与 Lidar 时间同步典型链路](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/camera_lidar_timesync_chain.png)

</DocScope>

#### 同步对齐方案

基于上述硬件连接与软件方案，有同步方案如下：

- 使用 Acore ETH PPS0 触发。
- Lidar 在整百 ms 时刻开始扫描，数据带对齐时间戳。
- Camera（以 AR0820 为例）使用 SHUTTER SYNC 出图同步，自动曝光。
- 通过 LPWM 的 offset 调整相位整百 ms，如 30 fps 适配 offset=463.129ms 对 33.333ms 取余数=29.8ms。
- Camera 在经 offset 正确配置后，可在整百 ms（每 3 帧）同步输出，与 Lidar 数据对齐。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_07.png" alt="Camera与Lidar同步对齐方案示意图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

#### 操作步骤

前置条件、两平台的运行脚本、配置项与输出判读见 [3.1 Acore（lidar 和 camera）时间同步方案](./01_scenario_camera_lidar.md)。

## Lidar 与 imu 同步

IMU 样本时间戳在 RTC 轴，雷达包时间戳在网卡 PHC 轴。用 timesync_sample -r 把 RTC 对齐到 PHC，两路数据就同轴。下表是两路数据各自的时间戳来源与所在轴。

### 典型链路

下面以 Alubi IMU 与 Helios32 的同步为例。

![Alubi IMU 与 Helios32 时间同步链路](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/imu_lidar_timesync_chain.png)

<DocScope products="RDK S100">

1. 雷达用 PTP 同步到板端网卡 PHC。
2. timesync_sample -r 把网卡 PHC 同步到 MCU 侧 RTC。
3. IMU（Alubi，500 Hz）经 MCU 的 CAN 接口接收，MCU 在帧到达时锁存 RTC 时间戳。
4. CAN5 上的帧由 MCU 侧 CAN2IPC 映射到 IPC instance 0 / 4，Acore 侧由 CANHAL 接收。

</DocScope>

### 多传感器合在一起看

<DocScope products="RDK S100">

| 数据 | 时间戳产生方式 | 所在轴 | 依赖的配置 |
|---|---|---|---|
| 雷达点云包、雷达 IMU 包 | 雷达按锁定的 PHC 打时间戳 | PHC0 | 板端 ptp4l master。雷达侧 PTP-gPTP |
| CAN IMU 样本 | MCU FlexCAN 在 CAN 帧到达时锁存 RTC | RTC | MCU 固件含 CAN 硬戳与 TimeSync 服务 |
| 系统日志 | 按 `globaltime` 选择基准 | 由 `globaltime` 决定 | 见 [全局时间源配置](../01_hardware.md#globaltime) |

```mermaid
flowchart LR
    subgraph RTCAXIS["RTC 轴"]
        IMUTS["CAN IMU 样本时间戳"]
    end
    subgraph PHCAXIS["PHC0 轴"]
        LIDARTS["雷达包内 PTP 时间戳"]
    end
    TSS["timesync_sample -p 0 -P 4 -r"] -->|"对齐"| RTCAXIS
    PHCAXIS -.->|"参考"| TSS
```

</DocScope>

<DocScope products="RDK S600">

| 数据 | 时间戳产生方式 | 所在轴 | 依赖的配置 |
|---|---|---|---|
| 雷达点云包、雷达 IMU 包 | 雷达按锁定的 PHC 打时间戳 | PTP 轴（eth0 PHC） | 板端 ptp4l master。雷达侧 PTP-gPTP |
| CAN IMU 样本 | MCU FlexCAN 在 CAN 帧到达时锁存 RTC | RTC | 尚未在 RDK S600 上验证 |
| 系统日志 | 按 `globaltime` 选择基准 | 由 `globaltime` 决定 | 见 [全局时间源配置](../01_hardware.md#globaltime) |

</DocScope>

两路数据同轴的前提见 [对齐的必要性](../01_hardware.md#necessity)，检查方法与操作步骤见 [3.2 MCU（imu）和 Acore（lidar）时间同步方案](./02_scenario_imu_lidar.md#imu-lidar-sync)。

操作步骤、IMU 与雷达各自的单体测试和合并验证见 [3.2 MCU（imu）和 Acore（lidar）时间同步方案](./02_scenario_imu_lidar.md)。

## 注意事项

- PTP 与 NTP 不要同时运行。
- PPS 编号错位：外部 PPS 输入实际对应哪个节点，以本文 PPS 编号对照表为准。
- RTC 与网卡输出的 PPS 长期看都有微秒级误差，累积后会影响 LPWM 的相位。用 eth0 输出 PPS 比用 RTC 输出精度更高。

## 验证方法与判据{#verify}

本页定义两个样例共用的判据与 PASS 条件，各样例页只引用，不重复定义。

### 判据选择

Trigger-vs-grid 判据：对每个相机帧，取触发时刻 `trig_tv` 到最近整百毫秒边界的偏差。

| 项 | 说明 |
|---|---|
| 统计范围 | 只统计落在网格 ±2 ms 内的帧。PPS 锁相时 30 fps 每 3 帧有 1 帧 |
| 偏差构成 | 两轴偏差、LPWM 触发链路固定延迟与抖动之和，不受触发延迟配置和对齐方式影响。两轴偏差在 RDK S100 上是 RTC 与 PHC 的轴差，在 RDK S600 上是 eth1 与 eth0 两个 PHC 的轴差 |
| 判读 | mean 偏离 0 说明两轴有固定偏差。range 与 sigma 大说明抖动或漂移。两轴未同步时 mean 是毫秒到秒级。LPWM 失锁时落在网格上的帧比例掉到百分之几 |

最近邻匹配不做判据的原因：“相机到最近雷达包 / 最近 IMU 样本的偏差”的范围由包间隔决定（点云 0.48 ms、IMU 5 ms），对任意时刻都成立，不反映对齐质量。最近邻匹配只用于确认数据在传输：匹配数等于相机帧数即无丢包。

### PASS 条件

| 样例 | PASS 条件 |
|---|---|
| sample_timesync_camera_lidar（相机 + Mid-360） | 雷达 PTP 全程锁定。落在 100 ms 网格上的相机帧 ≥ 1/4。Trigger-vs-grid 偏差 \|mean\| < 0.5 ms 且极差 < 0.5 ms。所有相机帧都匹配到邻近点云包 / IMU 样本 |
| sample_timesync_imu_lidar（Alubi IMU + Helios32） | 雷达结束时仍锁定。IMU 无丢组。匹配率 ≥ 95%。每秒 offset_arrival 均值极差 < 0.1 ms |

两个程序结束时都打印 `RESULT: PASS/FAIL`，每条判据单独给出 yes 或 no。各字段的判读见 [camera_lidar_sync 运行效果说明](./01_scenario_camera_lidar.md#sync-verify-output) 与 [imu_lidar_sync 运行效果说明](./02_scenario_imu_lidar.md#imu-lidar-sync-output)。

### 实测摘要

<DocScope products="RDK S100">

实测条件：RDK S100。板端 `ptp4l` master。`timesync_sample -p 0 -P 4 -r`。样例版本随 /app/multimedia_samples/solution/time_sync/ 目录。

| 组合 | 结果 | 详细记录 |
|---|---|---|
| ISX031STD 30 Hz + Mid-360 | Trigger-vs-grid n=283，mean −0.033 ms，sigma 0.017 ms，range 0.084 ms。Camera-to-Lidar (ref) mean +0.002 ms | [camera_lidar_sync 实测记录](./01_scenario_camera_lidar.md#sync-verify-output) |
| Alubi LPMS-IG2 500 Hz + Helios32 | 每秒 offset_arrival 均值极差 0.040 ms（30 s）。PHC0 − RTC 轴差 +9～+79 µs 锯齿。匹配率 97%，missed 全部在首秒 | [imu_lidar_sync 实测记录](./02_scenario_imu_lidar.md#imu-lidar-sync-output) |

</DocScope>

<DocScope products="RDK S600">

实测条件：RDK S600，RDK OS V5.1.0，采集 60 s，其余条件见详细记录。

| 组合 | 结果 | 详细记录 |
|---|---|---|
| ISX031STD 30 Hz + Mid-360 | Trigger-vs-grid n=563，mean −0.059 ms，sigma 0.040 ms，range 0.123 ms。Camera-to-Lidar (ref) mean −0.000 ms | [camera_lidar_sync 实测记录](./01_scenario_camera_lidar.md#sync-verify-output) |

</DocScope>

### 样例入口{#samples}

两个样例随 hobot-multimedia-samples 以源码形式安装，在板上 make 编译。

| 样例 | 硬件组合 | 验证内容 |
|---|---|---|
| `sample_timesync_camera_lidar` | ISX031STD 相机（LPWM 30 Hz 同步曝光）+ Mid-360 点云与 IMU | 三路对齐验证 |
| `sample_timesync_imu_lidar` | Alubi LPMS-IG2 IMU（CAN 经 MCU bypass）+ RoboSense Helios32 雷达 | 两路对齐验证 |

源码目录、硬件接线与编译方法见 [示例代码介绍](./index.md)。前置条件、运行步骤、输出解读与常见问题见 [sample_timesync_camera_lidar 使用说明](./01_scenario_camera_lidar.md) 与 [sample_timesync_imu_lidar 使用说明](./02_scenario_imu_lidar.md)。板端说明见各目录下的 README.md。两个样例都占用 eth0 且要求板端地址 192.168.1.5/24，不能同时运行。
