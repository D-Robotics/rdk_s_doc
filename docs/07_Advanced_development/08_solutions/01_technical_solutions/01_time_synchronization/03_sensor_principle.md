---
sidebar_position: 3
title: "2 时间同步原理（传感器）"
description: "传感器时间同步原理：Camera 的工作模式（卷帘/全局快门）、同步方式（同步出图/同步曝光）与曝光中心计算；IMU 按 CAN、SPI/I2C 加中断、串口三种接口的同步方式；Lidar 的 PTP 与 GPS 两种基准及 Mid-360、Helios32 对比"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 2 时间同步原理（传感器）

## Camera

### 工作模式

#### Rolling shutter

卷帘快门逐行曝光：第一行开始曝光后，隔一个行时间开始第二行，依次到最后一行。因此一帧没有唯一的曝光时刻，只有一个曝光区间。要和雷达、IMU 比较，需要用曝光区间的中点，计算方法见 [曝光中心点计算方法](#exposure-center)。

![Rolling shutter 逐行曝光、逐行读出的时序](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/rolling_shutter_timing.png)

#### Global shutter

全局快门整帧同时曝光，帧时间戳就是曝光时刻，目前本站的样例没有使用全局快门模组，本节只说明原理。

![Global shutter 整帧同时曝光、逐行读出的时序](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/global_shutter_timing.png)

### 同步方式

#### 同步出图

sensor 收到外部触发信号之前已经完成曝光，触发信号到来时经 MIPI 发送给 SoC，之后进入 blanking。触发沿对齐的是读出时刻，曝光起点与触发沿没有固定关系。帧时间戳（帧起始）是对齐的，可以直接比较；但各帧实际拍到的时刻由曝光起点决定，不能从帧时间戳推出来。

#### 同步曝光

sensor 收到外部触发信号后先曝光（Integration），曝光结束经 MIPI 发送给 SoC，之后进入 blanking。触发沿就是曝光起点，各相机的曝光起点对齐；读出时刻随曝光时长浮动，帧时间戳不对齐。同步曝光模式下 trig_tv 是曝光开始时刻，可以按公式算出曝光中心，本站的 sample_timesync_camera_lidar 用这种方式。

##### 曝光中心点计算方法{#exposure-center}

下面以 ISX031 为例计算同步曝光模式下的曝光中心时刻。

1. ISX031 是 Rolling Shutter sensor，当前使用的是同步曝光模式。
    - Rolling shutter sensor 特点： 逐行曝光，逐行 readout，积分和读出交织，每行曝光时刻不同
2. ISX031 是片内带 ISP（Image Signal Processor，图像信号处理器）的 YUV sensor。示波器实测的三个延迟如下。

延迟的测算方法见下图。以板端发出 LPWM 的时刻 trig_tv 为起点，依次经过 LPWM 链路延迟、sensor 内部固定延迟、曝光、片内 ISP 读出和 MIPI 链路延迟，到达板端 MIPI 收到 FS 的时刻 tv。tv 减 trig_tv 即为实测的总延迟。

![ISX031 同步曝光模式下各延迟的测算方法](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/isx031_trigger_delay_timing.png)

| 测量点 | 实测 | 条件 |
|---|---|---|
| 板端发出 LPWM 到 cim 收到 fs 短包 | 23835us(tv - trig_tv)  | - |
| 板端发出 LPWM 到 sensor 收到 FSYNC | 15 µs | 示波器，是德 DSO-X 4054A |
| sensor 收到 FSYNC 到 readout start | 23800 µs | 遮光帽遮黑，曝光上限 20 ms |
| EMB 曝光时长 | 20000 µs | 通过获取 iemb 数据读取的 |
| readout start 到板端 MIPI 收到 FS | 18.6 µs | 示波器 |
| 片内 ISP 流水线 | 3.8 ms（23800 − 20000） | 厂商说明 |

23800 与 20000 之差 3.8 ms 是像素读出后片内 ISP 的流水线耗时，外部不可测，不进曝光时刻公式。曝光中心按下面的公式计算，曝光时长每帧从 EMB 嵌入数据解析（`isx031std-30fps-iemb` 配置），随环境亮度变化。

```text
曝光中心 = trig_tv + trig_delay_us + ((active_lines − 1) × trow_us + 曝光时长) / 2
trig_delay_us = 15      LPWM 到 sensor FSYNC 的链路延迟，示波器实测
trow_us        = 19.04  相邻两行曝光开始的时间间隔。计算值 1 / (30 fps × 1750 行) ≈ 19.05 µs，datasheet 写 19.05 µs，配置取 19.04，对曝光中心的影响约 12 µs
active_lines   = 1536   参与曝光的行数
```

三处延迟的示波器截图如下，光标的 ΔX 读数即表中的实测值。

板端发出 LPWM 到 sensor 收到 FSYNC，ΔX 为 15.000 µs。

![板端 LPWM 到 sensor FSYNC 的示波器截图](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/soc_lpwm_to_sensor_lpwm.png)

sensor 收到 FSYNC 到 readout start，ΔX 为 23.800 ms。

![sensor FSYNC 到 readout start 的示波器截图](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sensor_lpwm_to_sensor_readout.png)

readout start 到板端 MIPI 收到 FS，ΔX 为 18.600 µs。

![readout start 到 MIPI FS 的示波器截图](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sensor_readout_to_fs.png)

:::note sensor 内部延迟尚未确认
FSYNC 到首行曝光开始的 sensor 内部延迟（单位 H）尚未由厂商确认，当前公式按可忽略处理。若厂商答复含较大延迟，trig_delay_us 需重新标定。
:::

**计算方法图示**

曝光中心时刻的计算方法见下图。各行相隔一个行时间 Trow 依次开始曝光，每行曝光时长为 Texp。第 N 行的曝光中心落在触发时刻之后 (N−1) × Trow + Texp / 2 处。

![同步曝光模式下曝光中心时刻的计算方法](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/exposure_center_calculation.png)

## IMU

### 同步方式

IMU 自己没有可以对齐的时钟，时间戳由接收方在数据到达时打。所以 IMU 的同步方式由三点决定：接在哪、谁打戳、打戳用哪个时钟。

#### CAN 接 MCU

下面以 Alubi LPMS-IG2 IMU 的 CAN 接入为例说明。

##### 硬件连接

| 连接 | 说明 |
|---|---|
| 供电 | 按模组要求，可用 USB 供电 |
| IMU 参数 | 用上位机配置为 500 Hz 输出、禁用同步模式、CAN 1 Mbit/s。步骤见 [IMU 参数配置](./04_scenarios/02_scenario_imu_lidar.md#alubi-prereq) |

<DocScope products="RDK S100">

IMU 的 CAN_H / CAN_L 接 MCU 侧 CAN5（RDK S100 实测），bypass 透传到 Acore。

</DocScope>

<DocScope products="RDK S600">

IMU 的 CAN_H / CAN_L 接 MCU 侧引出的 CAN 接口，接口编号与 IPC 映射以实际硬件为准。CAN IMU 接入尚未在 RDK S600 上验证。

</DocScope>

<!-- TODO(图片)：CAN IMU 接口连接图（IMU 经 CAN5 接 MCU FlexCAN，再经 IPCF 到 Acore canhal）。可由飞书画板的 mermaid 转为站点 mermaid。 -->

##### 输出数据

| 输出 | 说明 |
|---|---|
| TPDO | 每次采样拆成 4 帧 TPDO（CAN ID 0x181、0x281、0x381、0x481），重组为 1 个样本（16 通道） |
| 样本时间戳 | MCU 在 CAN 帧到达时锁存的 RTC 时间（RTC 轴），经 IPCF（Inter-Process Communication Framework，MCU 与 Acore 间的进程间通信框架）透传到 Acore canhal |
| 时间戳含义 | 帧到达时刻，不是 IMU 内部的采样时刻。IMU 从采样到发出 CAN 帧有一段未知常数延迟 |

##### 同步原理

- 时间戳由 MCU RTC 锁存，RTC 已被 `timesync_sample -r` 对齐到雷达网口的 PHC，因此 IMU 样本时间戳与雷达包内时间戳同轴。
- 验证以 IMU 样本为锚，在雷达 MSOP 包流里找到达时刻最近的包（窗口 0.8 ms）。两路同轴且稳定时，每秒 offset 均值几乎不动。

#### SPI/I2C 接 Acore 加数据就绪中断

IMU 每采完一组数据拉一根中断线，内核驱动在中断里记录当前时间作为这组数据的时间戳，没有软件轮询的延迟。戳打在系统时钟上。

#### 串口或 USB 串口 IMU

IMU 按固定频率往外发数据，主机只能用"收到的那一刻"当时间戳，里面带着串口或 USB 传输的抖动，精度最差，只适合要求不高的场景。

#### 对比

| 接口 | 谁打戳 | 打戳用的时钟 | 精度 | 额外硬件 |
|---|---|---|---|---|
| CAN 接 MCU | MCU FlexCAN，帧起始硬戳 | RTC（已对齐到网卡 PHC） | 高 | 无 |
| SPI/I2C 接 Acore | 内核驱动，数据就绪中断 | 系统时钟 | 高 | 一根中断线 |
| 串口 / USB 串口 | 主机软件，收到时刻 | 系统时钟 | 低 | 无 |

## Lidar

### 同步方式

点云包头带的时间戳是雷达内部时钟的读数。这个时钟要对齐到一个外部基准，基准有两种：

- PTP：雷达和主机通过网线交换报文，互相测偏差和链路延时后对齐。两端的 profile 与延迟机制要一致：gPTP 走二层，目的 MAC 为 01:80:C2:00:00:0E；PTP 的 E2E / P2P 走 UDP/IPv4，两端同网段。
- GPS：PPS 秒脉冲给出每一秒的沿，GPRMC 串口报文给出当前是哪一秒，两者缺一不可。

谁是主谁是从，取决于时间从哪来：

- 没有 GPS：主机网卡 PHC 是基准（master），雷达作 slave 锁到它。相机、IMU 都跟着主机走。
- 雷达接了 GPS：雷达时钟直接跟 GPS，主机侧也要拿到同一个 GPS 时间（见方案二、方案三），两边都跟 GPS 走，主机不再给雷达授时。

#### Mid-360

Mid-360 是固态雷达，棱镜非重复扫描。

- 支持 PTP（IEEE 1588-2008）和 GPS 两种同步方式。
- PTP 只能作 slave，只支持 UDP/IPv4，报文为 Sync、Follow_up、Delay_Req、Delay_resp。
- GPS：PPS 为 LVTTL 电平、周期 1 s、高电平大于 1 µs；GPRMC 走串口（9600 8N1），也可以用网络包把时间发给雷达。
- 时间戳 64 位无符号整数，单位 ns。

#### Helios32

Helios32 是机械雷达，32 线转镜旋转扫描。

- 支持 GPS+PPS、PTP（IEEE 1588V2）、gPTP（IEEE 802.1AS）三种同步方式，在雷达网页端选择。
- PTP 模式可选 P2P、E2E-L4、E2E-L2、gPTP。雷达只能作 slave，只获取 master 发出的时间。
- GPS：接口为 RS-232 电平；PPS 脉宽 20~200 ms、周期 1 s ± 200 µs；GPRMC 必须在 PPS 上升沿后 500 ms 内发完。
- 寄存器 TIME_SYNC_INF 里能读当前同步模式和是否同步成功。

#### 对比

| | Mid-360 | Helios32 |
|---|---|---|
| 扫描方式 | 固态，棱镜非重复扫描 | 机械，32 线转镜 |
| 同步方式 | PTP、GPS | GPS+PPS、PTP、gPTP |
| PTP 角色 | 只能 slave | 只能 slave |
| PTP 模式 | UDP/IPv4 | P2P、E2E-L4、E2E-L2、gPTP（网页端选） |
| GPS 接口电平 | LVTTL | RS-232 |
| PPS 要求 | 周期 1 s，高电平 > 1 µs | 脉宽 20~200 ms，周期 1 s ± 200 µs |
| GPRMC | 串口 9600 8N1，或网络包 | PPS 上升沿后 500 ms 内发完 |
| 时间戳 | 64 位 ns | 点云包头时间戳，包内按角度推算 |

资料来源：Livox Mid-360 用户手册"时间戳"一节；RoboSense Helios32 产品手册 2.5.5 时间同步方式；RoboSense 激光雷达时间同步教程。
