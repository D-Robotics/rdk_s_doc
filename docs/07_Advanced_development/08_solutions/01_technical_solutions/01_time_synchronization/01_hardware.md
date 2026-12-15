---
sidebar_position: 1
title: "1.1 硬件描述"
description: "RDK S100/S600 时间同步的硬件原理：时钟域、UTC 引入途径、时钟对齐关系、全局时间源、PPS 的源与目标、使用时间源和 PPS 的硬件（CIM、CAN、LPWM、RTC、PHC）"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 硬件描述

## 时间同步整体描述{#principle}

1. 时间同步主要用于从外部时间源获取时间或者使用内部的时间源为基准进行同步
2. 同步系统的 RTC 时间、ETH（PHC）时间、Linux 系统时间，同步后，其他设备共用同一时间基准进行处理

1. 系统中同时存在多个时钟，内部时间源如下：
    - Main Domain：ETH0、ETH1（基于 PHC 硬件）,系统时间
    - MCU：RTC 
2. 系统中除了支持标准的 PTP/gPTP 同步方式外，还支持 timesync_sample 进行外部和内部时间的同步
3. timesync_sample 可以支持 外部 UTC 时间同步和 PHC 和 RTC、系统时间的同步
   - timesync_sample 依赖 PPS 完成时间的同步， PPS 的作用是为各时钟提供同一时刻的参考沿
   - 系统的 RTC、ETH（PHC）时间源支持输出 PPS 信号和接收 PPS 信号
   - timesync_sample 同步的原理是在 PPS 在秒脉冲上升沿抓取各时钟源的快照（snapshot），计算时钟之间的偏差 offset ，对齐时间
4. LPWM 进行曝光同步 需要 PPS 外部触发，外部触发源可以来自 RTC、ETH、外部 PPS 的 PPS 输出


![时间同步整体架构](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_system_software/time_sync_architecture.png)

数据面时间 ：为各 sensor 数据帧提供时间,精度要求较高,需要单调递增

1. 数据面时间硬件通路：支持 CIM 和 Can 硬件锁存 RTC 时间，由硬件完成
2. 数据面时间软件通路：支持 SPI I2C 等中断中获取 RTC 时间，由软件完成

管理面时间：用于各时间源之间的对齐和提供墙上时间

1. 管理面时间软件通路：使用硬件时间戳，时间源之间由软件协议对齐，包含 PTP/gPTP 同步方式和 timesync_sample 同步方式

使用时间源的硬件：
1. CIM、CAN 使用 RTC snapshot 时间
2. IMU、USS、Rader 、Lidar 等外设
### 时钟域

系统中参与时间同步的时钟见下表。每个时钟只能由属主一侧修改，这决定了各场景中由哪一侧执行修正。

| 时钟 | 位置 | 设备节点或 HAL ID | 谁能修改 | 修正方式 |
|---|---|---|---|---|
| 系统时间 | Acore | CLOCK_REALTIME。HAL ID `CLOCK_SYS_ID` | Acore | `phc2sys`，或 `timesync_sample` 的 PI servo |
| 网卡 PHC | Acore 网卡 | `/dev/ptp0`（PHC0）、`/dev/ptp1`（PHC1）。HAL ID `CLOCK_PHC0_ID`、`CLOCK_PHC1_ID` | Acore | `ptp4l`，或 `timesync_sample` 的 PI servo |
| Linux 侧 RTC | Acore 可访问 | `/dev/rtc0`（内置 super-rtc）、`/dev/rtc1`（外置 YSN8130E） | Acore | `hwclock`。内核 `CONFIG_RTC_SYSTOHC` 周期回写 |
| MCU RTC | MCU | Acore 经 `/dev/hrtc0` 读快照。HAL ID `CLOCK_EXRTC_32768_ID` | MCU 固件 | `Rtc_HardTimeSet`，按 RTC 节拍量化，约 30.5 µs |
| MCU 网卡 PHC | MCU | TimeKeeperPHC | MCU 固件 | `EthTsync_Master_Use_Phc` 相关逻辑 |
| MCU STBM 时钟 | MCU | TimeKeeperStbmPhc、TimeKeeperStbmGpt | MCU 固件 | S100 未使用 |

Linux 侧 RTC 的查看与设置方法见 [时钟与 RTC 同步](/System_configuration/rtc_ntp)。

<DocScope products="RDK S600">

S600 的 MCU 侧另有 `TimeKeeperXgmacShadow`。MCU 通过影子寄存器只读访问 Acore 侧 xgmac（万兆网卡）的 PHC 时间，用于给 RTC 锁存快照、对齐。MCU 不能反向更新该时间（`UpdateTime` 为空操作）。

</DocScope>

#### 三条时间轴

与传感器数据相关的时间轴有三条，所有对齐都以这三条轴为参考。

1. PHC 是网卡自带的硬件时钟。
2. RTC 指 MCU 侧维护的实时时钟。Acore 指 SoC 上运行 Linux 的主核域。IPC 是 Acore 与 MCU 之间传递数据的通道。
3. LPWM 是 触发信号源，由 PPS 触发后按配置输出方波。CIM 是相机输入模块，接收 MIPI 图像并锁存触发时间戳。两个平台上相机时间戳所在的时间轴不同，下表按平台分列。

<DocScope products="RDK S100">

| 时间轴 | 设备节点 | 由谁维护 | 哪些数据用这条轴 |
|---|---|---|---|
| PHC0 轴 | /dev/ptp0，eth0 网卡的 PHC | `ptp4l`：雷达为 slave 时由 S100 授时，雷达为 master 时跟随雷达 | 雷达点云包与雷达 IMU 包内的 PTP 时间戳（`time_type=1`），以及 Acore ETH PPS 的输出相位 |
| RTC 轴 | /dev/hrtc0，MCU 侧 RTC 在 Acore 侧的快照节点 | MCU 固件，按 `timesync_sample` 经 IPC 送来的偏差修正 | 相机帧的 `trig_tv`（CIM 在 LPWM 触发到达时锁存），CAN IMU 的样本时间戳（MCU FlexCAN 在 CAN 帧到达时锁存） |
| 系统时间轴 | CLOCK_REALTIME | NTP（`systemd-timesyncd`），或 `phc2sys` 把某个网口 PHC 同步到系统时钟 | 系统日志的时间戳（`globaltime=0` 时） |

</DocScope>

<DocScope products="RDK S600">

| 时间轴 | 设备节点 | 由谁维护 | 哪些数据用这条轴 |
|---|---|---|---|
| 雷达网口 PHC 轴 | /dev/ptp1，eth0（gmac）网卡的 PHC | `ptp4l`（hobot-timesync 服务，或样例 run_s600.sh 启动），eth0 为 master-gptp | 雷达点云包与雷达 IMU 包内的 PTP 时间戳（`time_type=1`），以及 Acore ETH PPS 的输出相位 |
| 相机时间戳源 PHC 轴 | eth1（xgmac0）网卡的 PHC，phcindex 为 3 | hobot-timesync 服务的 phc2sys，把 eth1 的 PHC 对齐到 eth0 的 PHC | 相机帧的 `trig_tv`（`globaltime` 为 1，CIM 在 LPWM 触发到达时锁存） |
| RTC 轴 | /dev/hrtc0，MCU 侧 RTC 在 Acore 侧的快照节点 | MCU 固件，按 `timesync_sample` 经 IPC 送来的偏差修正 | CAN IMU 的样本时间戳（MCU FlexCAN 在 CAN 帧到达时锁存）。CAN IMU 接入尚未在 RDK S600 上验证 |
| 系统时间轴 | CLOCK_REALTIME | NTP（`systemd-timesyncd`），或 `phc2sys` 把 eth0 的 PHC 同步到系统时钟 | 系统日志的时间戳（`globaltime=0` 时） |

上表为 sample_timesync_camera_lidar 在 RDK S600 上实测的配置，链路说明见 [功能概述](./04_scenarios/01_scenario_camera_lidar.md)。

</DocScope>

PPS（Pulse Per Second，秒脉冲）是周期为 1 秒的硬件脉冲，由 Acore 侧网卡输出（Acore ETH PPS）。时间同步用它做一件事：在同一个脉冲边沿给各时钟锁存快照，以此计算时钟之间的偏差。

<DocScope products="RDK S100">

S100 上系统时间轴与 PHC0 轴默认没有同步，开机时一致，之后以约 10 ppm 的相对漂移。

</DocScope>

验证时不要以系统时钟为参考。Linux 侧另有 /dev/rtc0（内置 super-rtc）与 /dev/rtc1（外置 YSN8130E），由 NTP 或 `hwclock` 维护，见 [时钟与 RTC 同步](/System_configuration/rtc_ntp)。

#### 对齐的必要性{#necessity}

三路数据同轴需要同时满足下表的条件。

<DocScope products="RDK S100">

| 条件 | 作用 | 操作 |
|---|---|---|
| PHC0 轴与 RTC 轴由 `timesync_sample -r` 保持同步 | 两轴是独立计数器，未同步时自由漂移，所有跨轴 offset 跟着漂移。同步后相机的 `trig_tv`（RTC 轴）才能与雷达包内时间戳（PHC0 轴）直接比较 | 见 [timesync_sample](./04_scenarios/01_scenario_camera_lidar.md#timesync-sample) 与 [MCU 固件](./04_scenarios/01_scenario_camera_lidar.md#mcu-firmware) |
| 板端 `ptp4l` 作为 gPTP master 运行 | 雷达才能锁定到 PHC0 | 见 [gPTP master](./04_scenarios/01_scenario_camera_lidar.md#gptp-master) |
| MCU 固件含 CAN 硬戳与 TimeSync 服务 | IMU 时间戳才落在 RTC 轴，RTC 轴才被对齐 | 见 [MCU 固件](./04_scenarios/01_scenario_camera_lidar.md#mcu-firmware) |
| `globaltime=2` | 相机 `trig_tv` 取 RTC | 见 [sensor 配置](./04_scenarios/01_scenario_camera_lidar.md#sensor-config) |
| LPWM 触发源为 Acore eth0 PPS | 相机与雷达同用网络同步 | 见 [sensor 配置](./04_scenarios/01_scenario_camera_lidar.md#sensor-config) |
| 系统时钟只能有一个维持者 | `phc2sys` 向 CLOCK_REALTIME 同步时 hobot-timesync 会停止 NTP，不要让两者同时作用 | 见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync) |

</DocScope>

<DocScope products="RDK S600">

| 条件 | 作用 | 操作 |
|---|---|---|
| eth1 的 PHC 与 eth0 的 PHC 由 hobot-timesync 服务的 phc2sys 保持同步 | 相机的 `trig_tv`（eth1 PHC 轴）才能与雷达包内时间戳（eth0 PHC 轴）直接比较 | 见 [前置条件](./04_scenarios/01_scenario_camera_lidar.md#sync-verify-prereq) |
| 板端 `ptp4l` 作为 gPTP master 在 eth0 上运行 | 雷达才能锁定到 eth0 的 PHC | 见 [gPTP master](./04_scenarios/01_scenario_camera_lidar.md#gptp-master) |
| gmac 秒脉冲已由 `timesync_sample` 打开 | LPWM 才有触发输入 | 见 [timesync_sample](./04_scenarios/01_scenario_camera_lidar.md#timesync-sample) |
| `globaltime=1`，`ts_if` 为 eth1 | 相机 `trig_tv` 取 eth1 的 PHC | 见 [sensor 配置](./04_scenarios/01_scenario_camera_lidar.md#sensor-config) |
| LPWM 触发源为 `trigger_source=8`（gmac PPS） | 相机与雷达同用网络同步 | 见 [sensor 配置](./04_scenarios/01_scenario_camera_lidar.md#sensor-config) |
| 系统时钟只能有一个维持者 | `phc2sys` 向 CLOCK_REALTIME 同步时 hobot-timesync 会停止 NTP，不要让两者同时作用 | 见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync) |

CAN IMU 时间戳仍走 RTC 轴，需要 `timesync_sample -r` 与 MCU 侧 TimeSync 服务。该路径尚未在 RDK S600 上验证。

</DocScope>

### UTC 引入途径{#utc_input}

外部时间进入系统有四种途径，各自修改的时钟不同：

| 途径 | 修改的时钟 | 工具或模块 | 说明 |
|---|---|---|---|
| NTP | 系统时间 | `systemd-timesyncd` | 默认开启。配置了 phc2sys 向 CLOCK_REALTIME 同步时，hobot-timesync 服务会停止 systemd-timesyncd。详见 [时钟与 RTC 同步](/System_configuration/rtc_ntp) |
| PTP / gPTP | 网卡 PHC | `ptp4l`（srpi-config 的 hobot-timesync 服务，或手工命令） | 作为 slave 时跟随外部 master。作为 master 时给雷达等设备授时。详见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync) |
| GPS（NMEA + PPS） | Acore 侧：网卡 PHC 与系统时间。MCU 侧：MCU RTC | Acore 侧 `timesync_sample -G`。MCU 侧 `TimeKeeperGPS` | UART 输出 NMEA 报文（`GNRMC` 语句，含 UTC 时间与日期），给出当前是哪一秒。PPS 秒脉冲给出这一秒从哪个边沿开始。两者缺一不可 |
| 手动 | 系统时间、RTC | `date -s`、`hwclock` | 适用于没有外部时间源、只需要时间大致正确的场景。详见 [时钟与 RTC 同步](/System_configuration/rtc_ntp) |

### 内部时钟域对齐关系{#clock_alignment}

各时钟之间的对齐方向与执行者如下：

| 对齐方向 | 执行者 | 说明 |
|---|---|---|
| 网卡 PHC 同步到系统时间 | `phc2sys`，或 `timesync_sample` 的 PI servo | `phc2sys -s eth0 -c CLOCK_REALTIME`。`timesync_sample` 不带 `-s 0` 时默认同步系统时间 |
| 系统时间写回 Linux RTC | 内核 `CONFIG_RTC_SYSTOHC` | 系统时间被 NTP 同步后，内核约每 11 分钟把系统时间写回 RTC |
| 网卡 PHC 同步到 MCU RTC | `timesync_sample -r`，经 IPC | Acore 在 PPS 边沿抓取 PHC 与 RTC 快照，算出偏差后把时间经 IPC 发给 MCU，MCU 修正 RTC。过程见 [PPS 快照对齐](#pps_snapshot) |
| MCU RTC 反同步到网卡 PHC | `timesync_sample -p 0 -P 0` | 把 MCU RTC 时间反同步给 Acore PHC。只校正 PHC 时加 `-s 0` |
| 网卡 PHC 与其他网卡 PHC 对齐 | `phc2sys` | 由 hobot-timesync 的 phc2sys 配置决定，见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync) |

#### 可达精度与条件{#align}

经 RTC 轴对齐的精度受 RTC 节拍限制，达不到微秒级。该结论适用于 RDK S100 的相机 `trig_tv` 与 CAN IMU 样本时间戳。RDK S600 的相机时间戳走 PTP 轴，不受此限制。

| 项 | 数值 |
|---|---|
| MCU RTC 的修正粒度 | 一个 RTC 节拍，约 30.5 µs |
| 同步周期残余偏差 | 28 µs 至 71 µs，对应 1 至 2 个 RTC 节拍。RDK S100 lite 固件实测 |
| PHC 与 RTC 的轴差 | 收敛后在 +13 µs 到 +100 µs 之间呈锯齿状，由 RTC 节拍量化造成 |
| 选型结论 | 需要亚微秒对齐的传感器应走同一条轴，例如都走 PHC |

### 全局时间源配置{#globaltime}

1. 全局时间源配置用于统一各模块记录时间戳所用的时间轴。它只选择基准，不改变任何时钟。
2. 真正修改时钟的是 `ptp4l`、`phc2sys` 与 `timesync_sample`，见 [timesync_sample 与 MCU 同步使用方法](./02_software_config.md#timesync_sample)。
    - 例如时间轴选为 phc 时，phc 的时间本身由 `ptp4l` 同步而来，否则 phc 没有权威时间基准。

系统中存在多个时间轴（timeline）：系统时间（systime）、网卡 PHC（phc）和 RTC 时间（rtc）。各模块可以选用不同的时间轴。`hb_systime` 模块负责设置全局时间基准，并向应用层提供 sysfs 接口。

#### 时间基准的取值

`hb_systime` 模块解析 DTS 中的默认配置：

```text
  globaltime: globaltime {
    compatible = "hobot,globaltime";
    globaltime = <2>; /* 0-systime, 1-phc, 2-rtc */
    phc-index = <0>; /* phc index */
    status = "okay";
  };
```

| 属性 | 取值 | 含义 |
|---|---|---|
| `globaltime` | 0 | 系统时间（systime） |
| `globaltime` | 1 | 网卡 PHC（phc），具体网卡由 `phc-index` 指定 |
| `globaltime` | 2 | RTC 时间（rtc），默认值 |
| `phc-index` | 0 | PHC0 |
| `phc-index` | 1 | PHC1 |

#### 查看与设置方法

**步骤 1：查看当前全局时间轴**
```bash
cat /sys/devices/platform/soc/soc:globaltime/globaltime
```
预期结果：输出 0、1、2 之一，含义见上表。

**步骤 2：设置全局时间轴（三个取值任选其一）**
```bash
echo 0 >/sys/devices/platform/soc/soc:globaltime/globaltime
echo 1 >/sys/devices/platform/soc/soc:globaltime/globaltime
echo 2 >/sys/devices/platform/soc/soc:globaltime/globaltime
```
预期结果：再次执行步骤 1 的命令，输出为写入的值。

**步骤 3：查看当前 PHC 编号**
```bash
cat /sys/devices/platform/soc/soc:globaltime/phcindex
```
预期结果：输出 0 或 1，分别对应 PHC0 与 PHC1。

**步骤 4：设置 PHC 编号（两个取值任选其一）**
```bash
echo 0 >/sys/devices/platform/soc/soc:globaltime/phcindex
echo 1 >/sys/devices/platform/soc/soc:globaltime/phcindex
```
预期结果：再次执行步骤 3 的命令，输出为写入的值。

:::note
`phcindex` 的取值不要超过网卡实际数量。
:::

#### 内核接口

内核其他模块通过下面的接口获取当前系统使用的时间轴类型与 PHC 编号：

```c
  int32_t hobot_get_global_time_type(uint32_t *global_time_type);
  int32_t hobot_get_phc_index(uint32_t *phc_index);
```

## PPS 说明{#PPS}

1. PPS 为各时钟提供同一时刻的参考沿，机制见 [PPS 快照对齐](#pps_snapshot)。
2. 本节介绍 PPS 的源、目标、编号对照与配置方法，读完可以确定 `-P` 参数与 MCU 侧 PPS 触发源的取值，并按需求配置 PPS 的输入、输出引脚和输出周期。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_01.png" alt="PPS信号传输至cam-trig流程示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


### PPS 源{#pps_source}

1. PPS 源（Source）是产生脉冲的一侧。下表的“编号”是 MCU 侧 `TimeSync_PPS_Index` 的取值
2. 与 Acore 侧 `-P` 的对应关系见 [PPS 编号对照表](#pps_index)。未列出的编号为保留编号，不要使用。

<DocScope products="RDK S100">

| 编号 | 来源 | 周期 | 典型用途 |
|---|---|---|---|
| 0 | MCU RTC PPS（MCU 侧 RTC 输出） | 1 s，默认输出 | 以 MCU RTC 为参考给 Acore PHC 对齐时的快照源，见 [方案二](./02_software_config.md#quick_start_scheme2) |
| 2 | PPS0 pad（外部输入） | 由外部信号决定 | 接入 GPS 等外部 PPS。引脚复用需先 [修改](#pps_pad_config) |
| 3 | PPS1 pad（外部输入） | 由外部信号决定 | 接入 GPS 等外部 PPS |
| 4 | PPS2 pad（外部输入，或对外的 PPS 输出） | 由外部信号决定 | 接入 GPS 等外部 PPS，或把内部 PPS 输出到外部。输入与输出共用同一个 pad，由 FUN_SEL 二选一，[配置方法](#pps_pad_config) |
| 8 | Acore eth0 PPS | [周期可配](#acore_eth_pps_output)，常用 1 s、400 ms | 对外输出 PPS，可触发 LPWM 做曝光同步 |
| 9 | Acore eth1 PPS | [周期可配](#acore_eth_pps_output)，常用 1 s、400 ms | 对外输出 PPS，可触发 LPWM 做曝光同步 |
| 10 | MCU ETH PPS（MCU 侧以太网输出） | 1 s，默认输出 | [方案一](./02_software_config.md#quick_start_scheme1) 默认的 PPS 触发源。周期与脉宽的修改方法见 [MCU Eth PPS 的配置方法](#mcu_eth_pps_config) |

</DocScope>
<DocScope products="RDK S600">

| 编号 | 来源 | 周期 | 典型用途 |
|---|---|---|---|
| 0 | MCU RTC PPS（MCU 侧 RTC 输出） | 1 s，默认输出 | 以 MCU RTC 为参考给 Acore PHC 对齐时的快照源，见 [方案二](./02_software_config.md#quick_start_scheme2) |
| 2 | PPS0 pad（外部输入） | 由外部信号决定 | 接入 GPS 等外部 PPS |
| 3 | PPS1 pad（外部输入） | 由外部信号决定 | 接入 GPS 等外部 PPS |
| 4 | PPS2 pad（外部输入，或对外的 PPS 输出） | 由外部信号决定 | 接入 GPS 等外部 PPS，或把内部 PPS 输出到外部。输入与输出共用同一个 pad，由 FUN_SEL 二选一，[配置方法](#pps_pad_config) |
| 8 | Acore gmac PPS（千兆网卡） | 1 s（[修改方法](#acore_eth_pps_output)） | 对外输出 PPS。灵活源（产生 PPS 的网卡实例）可选 gmac0、gmac1 或 gmac2 |
| 9 | Acore xgmac PPS（万兆网卡） | 1 s（[修改方法](#acore_eth_pps_output)） | 对外输出 PPS。灵活源（产生 PPS 的网卡实例）可选 xgmac0、xgmac1 或 xgmac2 |

</DocScope>

### PPS 目标{#pps_target}

1. PPS 目标（Target）是被 PPS 触发的对象，用于锁存时钟快照或产生 LPWM 波形或者脉冲边沿触发 Acore 侧中断。
2. 目前使用 PPS 触发的目标如下：

| 目标 | 作用 | 说明 |
|---|---|---|
| GIC | 脉冲边沿触发 Acore 侧中断 | MCU RTC、PPS0、PPS1、PPS2、MCU ETH PPS 五路的中断默认接到 GIC。MCU 侧要在脉冲边沿锁存 RTC 快照，还需在 MCU 中断表里使能对应 PPS 的中断。默认只使能 RTC PPS、MCU ETH PPS、Acore eth0 PPS 三项，PPS0、PPS1、PPS2 默认未使能。[使能方法](./02_software_config.md#timesyncctrl) |
| Acore ETH | 在脉冲边沿给网卡自身硬件时钟锁存快照 | 可接收 PPS 源输入 |
| LPWM | 产生 LPWM 波形 | 可接收 PPS 源输入，并按 PPS 产生对应的 LPWM 波形，用于相机曝光同步。触发源选择与 [配置方法](./04_scenarios/index.md) |
| PPS OUT | 把芯片内部的 PPS 输出到外部 | 输出源由 MCU 侧 `PpsConfig.PpsSource` 选择，默认为 AON RTC PPS（MCU RTC 输出的 PPS）。PPS2 与 PPS_OUT 共用 pad，引脚复用的 [配置方法](#pps_pad_config) |

### PPS 编号对照表{#pps_index}

Acore 侧参数 `-P`、设备节点 `/dev/ppsN`、DTS（Device Tree Source，设备树）中 `hobot-pps` 的节点名、MCU 侧 `TimeSync_PPS_Index`（`TimeSyncCtrl 4` 的参数）是四套编号。下表按脉冲来源对照。`/dev/ppsN` 的编号以板端 `cat /sys/class/pps/pps*/name` 的输出为准。

<DocScope products="RDK S100">

| 脉冲来源 | Acore `-P` | 设备节点 | MCU 编号 |
|---|---|---|---|
| MCU RTC 输出的 PPS | 0 | `/dev/pps0` | 0 |
| PPS0 pad（外部输入） | 1 | `/dev/pps1` | 2 |
| PPS1 pad（外部输入） | 2 | `/dev/pps2` | 3 |
| PPS2 pad（与 PPS_OUT 共用 pad） | 3 | `/dev/pps3` | 4 |
| MCU ETH 产生的 PPS | 4 | `/dev/pps4` | 10 |
| Acore eth0 产生的 PPS | 5 | `/dev/pps5` | 8 |
| Acore eth1 产生的 PPS | 6 | `/dev/pps6` | 9 |

PCIE0、PCIE1 的 PTM（Precision Time Measurement，精确时间测量）PPS 只有 MCU 侧编号（6、7），`timesync_sample` 的 `-P` 没有对应取值。MCU 编号 11 表示关闭 PPS 触发源。

<details>
<summary>开发者参考：DTS 节点名与 MCU 宏</summary>

| 脉冲来源 | DTS 节点名 | MCU 编号 | MCU 宏 |
|---|---|---|---|
| MCU RTC 输出的 PPS | `rtc_sync` | 0 | `TIMESYNC_AON_RTC_PPS` |
| PPS0 pad（外部输入） | `pps_sync0` | 2 | `TIMESYNC_PPS0` |
| PPS1 pad（外部输入） | `pps_sync1` | 3 | `TIMESYNC_PPS1` |
| PPS2 pad（与 PPS_OUT 共用 pad） | `pps_sync2` | 4 | `TIMESYNC_PPS2` |
| PCIE0 PTM 的 PPS | 无 | 6 | `TIMESYNC_PCIE0_PTM_PPS` |
| PCIE1 PTM 的 PPS | 无 | 7 | `TIMESYNC_PCIE1_PTM_PPS` |
| Acore eth0 产生的 PPS | `ptp0` | 8 | `TIMESYNC_ACORE_ETH0_PPS` |
| Acore eth1 产生的 PPS | `ptp1` | 9 | `TIMESYNC_ACORE_ETH1_PPS` |
| MCU ETH 产生的 PPS | `mcu_eth_sync` | 10 | `TIMESYNC_MCU_ETH0_PPS` |
| 关闭 | 无 | 11 | `TIMESYNC_PPS_DISABLE` |

</details>

</DocScope>
<DocScope products="RDK S600">

S600 上 `-P` 取值 0～6 的含义与 S100 相同。MCU 编号 8、9 分别对应 Acore gmac（千兆网卡）与 xgmac（万兆网卡）产生的 PPS。

RDK S600 上 `/dev/pps5`～`/dev/pps8` 分别对应 ptp0～ptp3，即各网卡的 PHC。`-P 5`、`-P 6` 对应 ptp0、ptp1，其余两路没有 `-P` 编号。网卡与 PHC 编号以 `ethtool -T <网口>` 的输出为准。

</DocScope>

:::warning
`timesync_sample -P` 与 MCU 侧 `TimeSyncCtrl 4` 配置的 PPS 触发源必须指向同一路脉冲，否则计算出的偏差误差偏大。两侧的编号体系不同，按上表换算。
:::

### PPS 的 PAD 配置{#pps_pad_config}

三个 PPS pad 的默认复用功能由 MCU 侧 Port 模块配置，需要修改时在 Port 模块中修改并更新 MCU 固件。默认复用功能如下：

- S100：
  - PPS1（pin 26）默认复用为 PPS 的输入（PPS_IN1）。
  - PPS0（pin 21）默认为 GPIO 输入上拉，接收外部 PPS 需改为 PPS_IN0。
  - PPS2（pin 2）与 PPS_OUT 共用 pad（FUN_SEL 为 1 时为 PPS_OUT），默认为 GPIO 输出高电平。
- S600：PPS2（pin 1）默认复用为 PPS 的输出（PPS_OUT）。

下面以把芯片 ETH PPS 经 PPS2（pin 2）输出到外部为例说明修改方法。两个产品的步骤 1 相同，步骤 2 与配置文件不同。

**步骤 1：把 Port 配置中的默认 PPS 源改为 ETH PPS**
```diff
 static const Port_Lld_PpsConfigType PpsConfig =
 {
     (boolean)TRUE,
-    PPS_SOURCE_AON_RTC,
+    PPS_SOURCE_ETH0_PTP,
 };
```
预期结果：编译后的 MCU 固件中，PPS_OUT 的输出源为 ETH PPS。

<DocScope products="RDK S100">

**步骤 2：把 pin 2 的复用功能改为 PPS_OUT**
```diff
-    {(uint8)2, "PPS_INOUT", (boolean)TRUE, {(boolean)TRUE, (boolean)FALSE, (boolean)TRUE, (boolean)TRUE, (boolean)TRUE, GPIO, PORT_PIN_CONFIG_TYPE0, PORT_PULL_NONE, PORT_DRIVE_DEFAULT, PORT_PIN_DIR_OUT, PORT_PIN_LEVEL_HIGH}},
+    {(uint8)2, "PPS_OUT", (boolean)TRUE, {(boolean)TRUE, (boolean)FALSE, (boolean)TRUE, (boolean)TRUE, (boolean)TRUE, PPS_OUT, PORT_PIN_CONFIG_TYPE0, PORT_PULL_NONE, PORT_DRIVE_DEFAULT, PORT_PIN_DIR_OUT, PORT_PIN_LEVEL_HIGH}},
```
预期结果：更新 MCU 固件后，pin 2 由 GPIO 输出变为 PPS_OUT，输出 ETH PPS。

修改位于 `mcu/Config/McalCdd/gen_s100_sip_B_mcu1/Port/src/Port_PBcfg.c`（S100 lite mcu1 构建使用的配置目录）。运行时没有切换 PPS_OUT 源与引脚复用（pinmux）的接口。

</DocScope>
<DocScope products="RDK S600">

**步骤 2：确认引脚复用功能**

S600 的 PPS2 引脚默认复用为 PPS_OUT，本步不需要修改。修改位于 `mcu/Config/McalCdd/gen_s600_md_mcu1/Port/src/Port_PBcfg.c`。

</DocScope>

### Acore Eth PPS 介绍{#Acore_Eth_PPS}

1. Acore Eth PPS 有两种输出模式：fix mode（固定模式）与 flex mode（灵活模式）。
2. 上电默认为 fix mode，用 ethtool 命令可以设置为 flex mode。恢复 fix mode 需要重启网卡或重启系统。

| 模式 | 周期 | 占空比 | 波形（从整秒时刻起） | PPS 输出是否随 PHC 时间变化 |
|---|---|---|---|---|
| fix mode（上电默认） | 固定 1 s | S100：46.3129%。S600：53.6871%（S600 加入极性反转） | S100：下降沿为整秒时刻，之后先输出 536.871 ms 低电平，再输出 463.129 ms 高电平。S600：上升沿为整秒时刻，之后先输出 536.871 ms 高电平，再输出 463.129 ms 低电平 | 是 |
| flex mode | [Acore Eth PPS 的输出配置方法](#acore_eth_pps_output)，常用 1 s、400 ms | 1% | 上升沿为整秒时刻 | 否 |

flex mode 的开始时间、结束时间、周期与占空比均可配置。

<DocScope products="RDK S100">

整秒时刻输出的配置要求：

- flex mode：需要在整秒时刻输出 PPS 时，先完成 gPTP 时间同步，再配置 PPS 输出。
- fix mode：ETH 的整秒时刻出现在下降沿，而 LPWM 被 ETH 上升沿同步。因此需要按下图调整 LPWM 的 `offset`。以相机每秒 30 帧为例：PPS 上升沿在 536.871 ms，下降沿在 1 s 整秒处。要求在整秒位置出图时，`offset` 取 463.129，再对 33.333 取余，结果为 29.8 ms。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/image44.png" alt="Acore Eth PPS 介绍实物图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>
<DocScope products="RDK S600">

整秒时刻输出的配置要求：flex mode 下需要在整秒时刻输出 PPS 时，先完成 gPTP 时间同步，再配置 PPS 输出。

:::warning 选择输出 PPS 的网卡
S600 有多个网卡。底板对外引出的网卡接口为 1 路 GMAC（千兆）与 3 路 XGMAC（万兆），实际硬件支持 3 路 GMAC。系统使用的网卡是基地址 0x33110000 的 GMAC。上电默认 fix mode 输出的 PPS 信号由基地址 0x330f0000 的 GMAC 输出，该 GMAC 已复用于其他功能。

业务需要由当前使用的网卡输出 PPS 时，按下面两种方式之一配置。配置需在时间同步前完成。

**方式一：运行 timesync_sample**

示例代码在打开 PHC 后调用 `timesyncClockGeneratePPS` 接口，按所选网卡产生 ETH PPS 信号源。`-P` 取值大于 4 时启用该逻辑，见 [Acore 编译](./02_software_config.md#build)。

**方式二：不运行 timesync_sample 时手工配置**

**步骤 1：确认网卡与 PTP 设备的对应关系**
```bash
ethtool -T eth[y]
```
预期结果：输出中的 `PTP Hardware Clock:` 一行给出该网卡的 PHC 编号，即 `/dev/ptp[x]` 中的 `[x]`。`eth[y]` 是目标网卡的接口名，以 `ifconfig` 输出为准。

**步骤 2：配置目标网卡输出 PPS**
```bash
ts2phc -c /dev/ptp[x] -s eth[y] generic --ts2phc.channel 0
```
预期结果：命令正常运行。若打印 `PTP_PIN_SETFUNC2 failed: Invalid argument`，该信息只是告警，不影响运行，见 [常见问题](./02_software_config.md#faq)。
:::

</DocScope>

### Acore Eth PPS 的输出配置方法{#acore_eth_pps_output}

<DocScope products="RDK S100">

Acore Eth PPS 的输出周期用 ethtool 配置，eth0 与 eth1 各执行一条命令。

**步骤 1：配置 PPS 输出周期为 1 秒（eth0 或 eth1）**
```bash
ethtool hobot_gmac --set-flex-pps eth0 index 0 fpps on interval 1000000000
ethtool hobot_gmac --set-flex-pps eth1 index 0 fpps on interval 1000000000
```
预期结果：命令执行后无报错，网口按 1 秒周期输出 PPS。

</DocScope>
<DocScope products="RDK S600">

Acore Eth PPS 配置为 flex 输出时使用 ethtool。gmac 与 xgmac 的命令格式相同，只有网卡名和周期参数不同。

**步骤 1：确认 ethtool 命令中的网卡名**

ethtool 命令中的 `ethX` 对应硬件 IP 实例，与 `ifconfig` 看到的 `ethX` 不一定一致，对应关系由 DTS 中网卡的配置决定。
```bash
ethtool -T ethX
```
预期结果：输出中的 `PTP Hardware Clock:` 一行给出该网卡的 PHC 编号。

**步骤 2：配置 PPS 输出周期**

默认配置为 fixed mode，输出周期固定为 1 s。需要修改输出周期时，先在内核 DTS 中配置 `hobot,pps = <0>;` 切换为 flex mode，再修改周期参数。
```bash
ethtool hobot_gmac --set-flex-pps ethX index 0 fpps on interval 1000000000
```
预期结果：命令执行后无报错，网口按设定的周期输出 PPS。

</DocScope>

命令的最后一个参数是输出周期，单位为 ns。`1000000000` 即 1 s，`400000000` 即 400 ms。修改输出周期时只修改该参数，其余参数保持不变。系统自带 ethtool 版本过旧时命令报错，处理方法见 [常见问题](./02_software_config.md#faq)。

### MCU Eth PPS 的配置方法{#mcu_eth_pps_config}

MCU Eth PPS 的信号周期和脉冲宽度在 MCU 配置文件 `Mac_Ip_PBcfg.c` 中设置默认值，`PpsInterval` 默认值为 1000 ms，`PpsWidth` 默认值为 10 ms。

<DocScope products="RDK S100">

配置文件为 `Config/McalCdd/gen_s100_sip_B_mcu1/Ethernet/src/Mac_Ip_PBcfg.c`。

</DocScope>
<DocScope products="RDK S600">

配置文件为 `Config/McalCdd/gen_s600_md_mcu1/Ethernet/src/Mac_Ip_PBcfg.c`。

</DocScope>

限制条件：配置项 `EthGlobalTimeSupport` 必须使能（默认使能），`PpsWidth` 的值必须小于 `PpsInterval`。

**步骤 1：确认 MCU ETH PPS 对应的设备节点**

`/sys/class/pps` 下有多个 pps，通过 name 确认哪个对应 MCU ETH PPS。
```bash
cat /sys/class/pps/pps[*]/name
```
预期结果：name 为 `mcu_eth_sync` 的设备即 MCU ETH PPS，S100 上为 `/dev/pps4`。

**步骤 2：查看 assert 时间戳**
```bash
cat /sys/class/pps/pps[4]/assert
```
预期结果：间隔 1 秒以上重复执行，assert 的值随脉冲变化。

### PPS 快照对齐{#pps_snapshot}

PPS 的作用是为各时钟提供同一时刻的参考沿：在同一个脉冲边沿锁存各时钟的快照（snapshot），用于计算时钟之间的偏差。

PPS 参与时间同步的链路分三步：

1. PPS 源产生脉冲，经芯片内部路由（Trigger Bus）送到一个或多个 PPS 目标。
2. 脉冲边沿到达时，目标硬件锁存对应时钟的快照。送入 GIC 的脉冲同时触发中断，由 `hobot-pps` 驱动记录系统时间戳。
3. `timesync_sample` 读取快照，计算各时钟与参考时钟的偏差并修正。


:::info
- PPS 子系统对用户态提供 `/dev/pps*` 设备，对内核态提供 `pps_register_client` 接口。`timesync_sample` 经 `pps_fetch` 阻塞等待 PPS 中断唤醒。PPS 的来源、目标与编号对照见 [PPS 说明](#PPS)。
- 同一路脉冲的同一个边沿在硬件上给两侧时钟各锁存一次读数。后续比较的都是同一瞬间的值，传输延迟和调度延迟不影响结果。
:::

以“网卡 PHC 同步到 MCU RTC”（`timesync_sample -r`）为例，过程如下：

1. 脉冲边沿到达，MCU RTC 和 Acore 网卡 PHC 各自在硬件上锁存快照。
2. Acore 侧 `timesync_sample` 读取 RTC 快照和 PHC 快照。
3. Acore 把两个快照经 IPC 发送给 MCU。
4. MCU 在接收回调中用自身锁存的 RTC 快照校验报文，确认报文对应当前脉冲。
5. MCU 的 5 ms 任务计算两个快照的偏差，调用 `Rtc_HardTimeSet` 修正 RTC。修正粒度为一个 RTC 节拍，约 30.5 µs。

<!-- TODO(图片)：时钟域与对齐方向图。画出 Acore 系统时间、网卡 PHC、Linux RTC、MCU RTC 四个时钟，标注 phc2sys、timesync_sample -r、CONFIG_RTC_SYSTOHC 三条对齐路径。文件名建议 time_sync_clock_domains.png，放 OSS 目录 doc/img/07_Advanced_development/03_system_software/ -->

#### PPS 的双重角色

同一路 PPS 在系统中承担两种角色。

| 角色 | 处理过程 | 结果 |
|---|---|---|
| 相机触发链的输入 | PPS 经 Trigger Bus 送到 LPWM（Trigger Bus 的 Target 侧设备）。LPWM 按 period、offset、duty_time 输出方波，方波经 SerDes（Serializer/Deserializer，串行器/解串器）反向通道透传到 sensor 的 FSYNC（帧同步信号） | 触发曝光。LPWM 的触发源由 `trigger_source` 选择，`8` 对应 Acore 网卡 PPS |
| 时钟对齐的快照触发 | 同一路脉冲的同一边沿给 PHC 与 RTC 各锁存一次快照。Acore 侧 `timesync_sample` 用 `-P` 选择监听哪路 PPS，MCU 侧用 `TimeSync_PPS_Index` 选择快照触发源 | 两侧快照之差就是两轴的 offset |

PPS 的来源、去向与四套编号（`-P`、/dev/ppsN、DTS 节点名、MCU 编号）的对照见 [PPS 说明](./01_hardware.md#PPS) 与 [PPS 编号对照表](./01_hardware.md#pps_index)。

<DocScope products="RDK S100">

样例的默认命令用 `-P 4`（MCU ETH PPS）做快照源，LPWM 触发源用 eth0 PPS（`trigger_source=8`），两路是不同的脉冲。两路脉冲的相位会计入相机触发与整百毫秒网格的偏差。改用同一路脉冲做快照源（`-P 5`）的对齐效果尚未测试。

</DocScope>

<DocScope products="RDK S600">

样例在 RDK S600 上的 LPWM 触发源为 gmac 秒脉冲（`trigger_source=8`），秒脉冲由 `timesync_sample` 打开，见 [timesync_sample](./04_scenarios/01_scenario_camera_lidar.md#timesync-sample)。

</DocScope>

LPWM 的触发源选择与“同一源即同步”的规则见 [LPWM 同步源](./01_hardware.md#lpwm-同步源)。

#### Acore ETH PPS 模式对触发相位的影响

Acore ETH PPS 有两种输出模式，上电默认 fixed mode。模式影响 LPWM 的 offset 计算，进而影响帧是否落在整百毫秒。

| 模式 | 周期 | 整秒时刻 | 是否随 PHC 时间变化 | 配置时机 |
|---|---|---|---|---|
| fixed mode | 固定 1 s，占空比固定 | 随平台，见下 | 跟随 | 无 |
| flex mode | 可配，常用 1 s、400 ms | 上升沿即整秒时刻 | 不跟随 | 需在 gPTP 同步完成后再配置输出 |

<DocScope products="RDK S100">

S100 的 fixed mode 整秒时刻在下降沿，上升沿在整秒前 536.871 ms。用上升沿触发 LPWM 时，要让帧落在整百毫秒，需按 offset 换算。例如 30 fps 时 463.129 ms 对 33.333 ms 取余为 29.8 ms。

</DocScope>

<DocScope products="RDK S600">

S600 的 fixed mode 极性反转，整秒时刻在上升沿，占空比 53.6871%，LPWM 的 offset 计算与 S100 不同。S600 的 PPS 默认由另一个 GMAC 实例输出，需要按使用的网口额外配置。

</DocScope>

模式切换、周期配置与 S600 的网口选择见 [Acore Eth PPS 说明](./01_hardware.md#Acore_Eth_PPS)。LPWM offset 的计算方法见 [同步对齐方案](./04_scenarios/index.md#同步对齐方案)。

## 使用时间源和 PPS 的硬件

### 使用时间源的硬件

#### CIM

CIM（Camera Interface Module，相机接口模块）在两个时刻用硬件锁存时间戳：LPWM 触发脉冲到达时刻（trig_tv）和帧起始时刻（tv）。锁存值取哪个时钟由全局时间源 globaltime 决定，必须在相机起流前设置。

| 平台 | globaltime 取值 | CIM 锁存的时钟 | 说明 |
|---|---|---|---|
| RDK S100 | 2（RTC） | MCU 侧 RTC | RTC 轴要靠 timesync_sample -r 对齐到网卡 PHC，见 [方案一：时间源接入 Acore](./02_software_config.md#quick_start_scheme1) |
| RDK S600 | 1（PHC） | xgmac 网卡的 PHC | phcindex 选 xgmac0~2（对应 eth1 等万兆口）。雷达口 eth0 是 gmac，CIM 不能从 gmac 取时间戳；取 eth1 的 PHC，再由 hobot-timesync 服务的 phc2sys 对齐到 eth0 |

查看与设置 globaltime 的方法见 [全局时间源配置](#globaltime)。两个平台的完整链路分别见 [3.1 Acore 时间同步方案](./04_scenarios/01_scenario_camera_lidar.md#sync-verify-prereq)。

#### CAN

CAN 报文接到 MCU 的 FlexCAN 控制器。固件含 CAN 硬戳改动时，控制器在帧起始（SOF）时刻锁存 RTC 时间作为这帧报文的时间戳，再经 IPCF 透传到 Acore。固件与补丁见 [PRODUCT_IMAGE 宏与上电自启动](./02_software_config.md#product_image)，使用方法见 [2.2 IMU](./03_sensor_principle.md)。

#### 其他外设

- ETH 网卡：PTP 报文在网卡硬件上打时间戳，ptp4l 的 -H 参数用的就是它。网卡 PHC 既是雷达时间戳的来源，也是整个系统的对齐基准。
- MCU FlexCAN：除 CAN 硬戳外，MCU 侧的 TimeKeeper 也按 PPS 沿给 RTC 打快照，机制见 [PPS 快照对齐](#pps_snapshot)。

### 使用 PPS 的硬件

#### LPWM

##### LPWM 模块

LPWM 为类似 PWM 的信号源，一般用于 camsys 系统中触发 sensor 曝光。LPWM 本身也需要外界触发，在收到 trigger 信号后，按照所配置的 period、high-time、offset 等参数输出 1Hz-500KHz、有效高电平 0us-4095us、默认精度为 1us 的方波。

S100 总共有 3 个 LPWM chip，每个 LPWM chip 下面有 4 个 LPWM 通道，请根据实际的硬件连接使用配置。

S100 的 Camera 同步功能的主体实现依赖 LPWM 模块，其支持 S100 多种 trigger 信号源，并产生多通道的可配置 PWM 信号，输出给外部 Camera 使用（可经 SerDes 转发），从而实现 trigger 源与 Camera 的同步及所有多 Camera 之间的同步。

使用 LPWM 时主要需注意的是：

- 实际硬件连接配置使用的通道。
- LPWM 的同步触发源选择：支持 MCU RTC/PPS0/PPS1/ETH PPS0/ETH PPS1/MCU ETH PPS 等。
- LPWM 基于同步触发源的 offset 偏移配置：需根据帧率要求、PPS 周期、相位要求等适配。
- LPWM 目标信号波形：period、duty_time 等参数。
- LPWM 的扩展功能：缓慢同步 threshold、adjust_step 配置。

##### LPWM 同步源

LPWM 工作原理：LPWM 受 PPS 触发源 trigger，其作为 Trigger Bus 的 Target 侧设备，每个 LPWM 设备可独立配置选择 trigger 源。

收到 PPS 信号传输给 cam-trig 的过程如下图所示，PPS trigger 会连接到 LPWM 模块，触发 LPWM 输出，LPWM 的输出连接到 camera：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_01.png" alt="PPS信号传输至cam-trig流程示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

关于同步源 PPS 的功能说明，更多可参考：[PPS 说明](./01_hardware.md#PPS)。

:::info 注意

关于 LPWM 的 trigger 源使用，有注意如下：

- 多种外部 trigger 源为多选 1，一个 LPWM 模块只能选其中一种使用。
- 不同的 LPWM 间通过外部 trigger 源来同步，选用同一源后可同步。
- 同一 LPWM 模块的不同 channel 使用同一 trigger 源，可配不同的 offset/period/duty 参数。
:::

##### LPWM 配置项说明

1. trigger_mode [0, 1]：LPWM 触发方式，0 为内部软件触发，1 为外部触发。

2. trigger_source [0, 10]：LPWM 触发源，使用外部触发源需将 trigger_mode 设置为 1。一般场景下使用 0，触发周期默认为 1s。

| trigger_source 的值 | 对应的触发源 |
|-------------------|-------------|
| 0                 | aon_rtc_pps |
| 1                 | reserve |
| 2                 | pps0 |
| 3                 | pps1 |
| 4                 | pps2 |
| 5                 | reserve |
| 6                 | pcie0_ptm_pps |
| 7                 | pcie1_ptm_pps |
| 8                 | acore_eth0_pps |
| 9                 | acore_eth1_pps |
| 10                | mcu_eth_pps |

3. period [2, 1000000)us：LPWM 输出的方波周期。

4. offset [0, 1000000)us：LPWM 在每个 trigger 周期内第一个波形的偏移时间，需要小于 period 值。

5. duty_time [0, 4096)us：LPWM 输出波形的有效高电平时间，需要小于 period 值。

6. threshold [0, 65535]us：缓慢同步功能阈值，高阶功能，一般可忽略。

7. adjust_step [0, 15]：每次的调整时间 adjust_time = 2^adjust_step，高阶功能，一般可忽略。

##### LPWM 配置计算说明

LPWM 的 trigger 源为 PPS，常用周期为 1s，在收到 trigger 信号后，首先进行一个 offset 的时间偏移，接着会输出连续方波，方波的周期以及有效电平的时间由配置所得，当下一个 trigger 信号到来，会重复偏移以及出波。

offset 设置依赖于 sensor fps，如果 fps 不能被 1s 整除，则需要设置 offset，反之 offset 设置为 0。

常见场景如接入 30 fps sensor，period 应设置为 1s/fps = 33333us。sensor 在跑完 30 帧经过 999,990us，与下次 PPS trigger 会有 10us 的间隙，因此 offset 应设为 10us（至少 10us，至多 period - duty_time us，为了稳妥，建议在计算出的 offset 基础上再加 1），否则 lpwm 会在 1s 内发出 31 个方波。

由于硬件或者外设差异，PPS 落在了高电平区域，若关闭缓慢同步功能或者缓慢同步成功后需要走完高电平区域才能进入下一个 trigger 周期，即重新计算 offset，此时可能存在 trigger 周期内 LPWM 波形未达到预期数量，导致曝光同步下 sensor 帧率不符合预期，可将 offset 适当增加保证 PPS 每次一定落在低电平区域，输出预期的波形。

```text
Period = 1000000 / fps
Offset = 1000000 - Period * fps + 1
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/camsys/lpwm_01.png" alt="LPWM示意图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

###### 推荐使用配置

| 使用场景 | trigger_source | trigger_mode | duty_time | offset | period |
|---------|----------------|--------------|-----------|--------|--------|
| 全 30 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 33333 |
| 全 25 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 40000 |
| 12.5/25 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 80000/40000 |
| 30/10 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 33333/100000 |

#### RTC

PPS 沿到达时，RTC 在硬件上锁存自己的快照，供 timesync_sample 计算与 PHC 的偏差。MCU 侧的 TimeKeeper 按同一个沿修正 RTC，修正粒度为一个 RTC 节拍（约 30.5 µs）。配置方法见 [MCU 侧 TimeKeeper 配置](./02_software_config.md#mcu_timekeeper)。

#### PHC

Acore 网卡可以接收外部 PPS（接到 PPS 源 pad），在沿上锁存 PHC 快照；也可以按自己的 PHC 输出 PPS，见 [Acore Eth PPS 介绍](#Acore_Eth_PPS)。

## 名词与缩写

| 缩写 | 全称 | 说明 |
|---|---|---|
| RTC | Real-Time Clock，实时时钟 | |
| PHC | PTP Hardware Clock，网卡硬件时钟 | PHC0 指 eth0 的 PHC（`/dev/ptp0`），PHC1 指 `/dev/ptp1` |
| PTP | Precision Time Protocol，精确时间协议 | IEEE 1588 |
| gPTP | generalized Precision Time Protocol，通用精确时间协议 | IEEE 802.1AS |
| PPS | Pulse Per Second，秒脉冲 | 周期为 1 秒的硬件脉冲 |
| NTP | Network Time Protocol，网络时间协议 | |
| master / slave | | PTP 时钟的角色。master（主时钟）对外授时，slave（从时钟）跟随外部主时钟 |
| GPS | Global Positioning System，全球定位系统 | |
| NMEA | National Marine Electronics Association，美国国家海洋电子协会 | 这里指 GPS 模块经 UART 输出的报文格式。本页涉及 `GNRMC` 语句，其中含 UTC 时间与日期 |
| UART | Universal Asynchronous Receiver/Transmitter，通用异步收发器 | |
| 8N1 | | 串口参数：8 个数据位、无校验、1 个停止位 |
| NIC | Network Interface Card，网卡 | |
| GIC | Generic Interrupt Controller，通用中断控制器 | |
| LPWM | Light Pulse Width Modulation | 芯片内部类似 PWM 的波形发生模块，可被 PPS 触发，用于相机曝光同步 |
| HAL | Hardware Abstraction Layer，硬件抽象层 | Acore 侧读取 RTC 快照的 HAL 设备节点为 `/dev/hrtc0` |
| IPC | Inter-Processor Communication，核间通信 | Acore 与 MCU 之间的通信通道 |
| TimeKeeper | | MCU 侧时间同步服务中每个时钟对应的软件对象，负责按配置的时间源修正该时钟 |
| PI servo | Proportional-Integral Servo，比例积分伺服控制器 | `ptp4l`、`phc2sys` 与 `timesync_sample` 用它根据偏差调整时钟频率 |
| STBM | | MCU 侧的另一组时钟（TimeKeeperStbmPhc、TimeKeeperStbmGpt），S100 未使用 |
