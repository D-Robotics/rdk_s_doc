---
sidebar_position: 2
title: "1.2 软件配置示例"
description: "RDK S100/S600 时间同步的软件配置：PTP 时间同步入口、sample_timesync 的四种时间源接入方案、timesync_sample 与 MCU 同步的参数、IPC 通道、TimeKeeper 配置、TimeSyncCtrl 命令与调试方法"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 1.2 软件配置示例

## PTP 时间同步

ptp4l、phc2sys 的命令与 srpi-config 的配置方法见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync)，本页不重复。下面只写与雷达对接时的一种变体。

### 雷达作为 PTP master 时的配置

雷达作为 gPTP master、S100 作为 slave 时，命令链与方案一相同：`ptp4l` 用 `automotive-slave.cfg` 跟随雷达，`phc2sys` 可选，`timesync_sample -p 0 -P 4 -r` 把 eth0 PHC 时间同步到 MCU RTC。前提是雷达作为 gPTP master，且两侧 PTP profile 参数一致。默认支持 P2P 延迟测量机制。

雷达输出 PPS 且需要以雷达 PPS 作为快照触发源时，可接入 PPS1 pad，Acore 侧改为 `-P 2`。是否可用取决于雷达是否输出 PPS 以及单板引脚定义。

## sample_timesync 时间同步{#quick_start}

本章给出四种接入场景的操作步骤。读完可以按所选场景完成硬件连接、MCU 侧与 Acore 侧配置，并确认同步成功。各命令参数的完整说明见 [timesync_sample 与 MCU 同步使用方法](#timesync_sample)。

### 支持四种场景

时间同步支持四种场景，按时间源接入位置区分。各场景的硬件连接、MCU 侧改动与示例命令均不同，按所选场景操作。

| 场景 | 时间源 | 接入位置 | 时间流向 | MCU 侧改动 |
|---|---|---|---|---|
| 方案一：时间源接入 Acore | gPTP master（或雷达作为 master） | 网线接 Acore 网卡 | gPTP master 的时间依次同步到网卡 PHC、系统时间和 MCU RTC | 默认配置即可。MCU 固件未含时间同步服务时 [修改配置](#quick_start_scheme1) |
| 方案二：GPS 接入 MCU | GPS 模块 | UART 与 PPS 接 MCU | GPS 时间同步到 MCU RTC，可选再同步到 Acore PHC | [时间源改为 GPS，修改 PPS 触发源并使能 PPS 中断](#quick_start_scheme2) |
| 方案三：GPS 接入 Acore | GPS 模块 | UART 与 PPS 接 Acore | GPS 时间同步到网卡 PHC 与系统时间，可选再同步到 MCU RTC | [修改 PPS 触发源并使能 PPS 中断](#quick_start_scheme3) |
| 方案四：S100/S600 作为 PTP master | 网卡 PHC | 网线接雷达 | 网卡 PHC 的时间同步到雷达 | 无 |

#### 方案一：时间源接入 Acore{#quick_start_scheme1}

外部 gPTP master 设备作为整个系统的时间源。时间流如下：

1. `ptp4l` 把 gPTP master 的时间同步到 Acore 侧网卡 PHC。
2. `phc2sys` 把网卡 PHC 时间同步到 Linux 系统时间。
3. `timesync_sample` 在秒脉冲边沿抓取网卡与 RTC 各时钟的快照，计算偏差后，把网卡时间经 IPC 同步给 MCU 侧 RTC。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_system_software/scheme1_acore_time_source.png" alt="方案一同步链路：gPTP/PTP master、网卡 PHC、系统时间、LPWM、CIM 与 MCU RTC" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

本方案的特性：

- `hb_systime`（全局时间源）决定各模块日志时间戳使用哪个时钟，[配置方法](./01_hardware.md#globaltime)。
- RTC 支持为 CIM（相机接口模块）和 CAN 提供硬件时间戳。
- Acore 网卡可以发出 PPS，触发 LPWM 进行曝光同步。

<DocScope products="RDK S600">

S600 的 MCU 侧另有 `TimeKeeperXgmacShadow`，只读访问 Acore xgmac（万兆网卡）的 PHC 时间，见 [时钟域](./01_hardware.md#principle)。

</DocScope>

**步骤 1：硬件连接**

gPTP master（或 PC）通过网线连接开发板的 Acore 网卡 `eth0`。

**步骤 2：停止 Linux 自带的时间同步服务**
```bash
systemctl stop systemd-timesyncd
```
预期结果：命令执行后无报错，`timedatectl` 的 `NTP service` 显示 `inactive`。

**步骤 3：配置 MCU 侧**

1. MCU 固件已包含时间同步服务时，RTC 的时间源已设为 IPC，RTC 与 IPC 两个 TimeKeeper 已打开，本步不需要修改。
2. 固件未包含该服务时，在 MCU 代码 `Service/TimeSync/src/Hobot_TimeSync.c` 中按下面的内容配置，然后重新编译并更新固件，编译方法见 [MCU 编译](#mcu_build)。
```c
/* Timesync Config Begin */
uint8_t ConfigSource[] = {
    TIMEKEEPER_IPC_INDEX,   // TimeKeeperRTC Source
    TIMEKEEPER_NONE,        // TimeKeeperGPS Source
    TIMEKEEPER_IPC_INDEX,   // TimeKeeperStbmPhc Source
    TIMEKEEPER_NONE,        // TimeKeeperSpi Source
    TIMEKEEPER_NONE,        // TimeKeeperIPC Source
    TIMEKEEPER_NONE,        // TimeKeeperPHC Source
    TIMEKEEPER_NONE         // TimeKeeperGpt Source
};

_Bool EnableTimeKeeper[] = {
    TRUE,
    FALSE,
    FALSE,
    FALSE,
    TRUE,
    FALSE,
    FALSE
};

_Bool Enable_TimeSync_RTC_Once = FALSE;

_Bool Enable_HobotTimesync_Debug = TRUE;
```
预期结果：刷写启动后，MCU 侧时间同步服务自动运行，PPS 触发源为 MCU ETH PPS（MCU 编号 10）。

需要查看同步日志时执行：
```bash
TimeSyncCtrl 1
```
预期结果：MCU 日志每个同步周期打印一行 `TimeKeeperRTC and TimeKeeperIPC Offset`。

注意事项：

- 不要执行 `TimeSyncCtrl 6`。该命令会关闭调试日志并强制 RTC 时间源为 IPC，执行后要再执行 `TimeSyncCtrl 1` 才能看到日志。
- `TimeSyncCtrl 4 10` 会把 PPS 触发源设为 MCU ETH PPS 并重新初始化。默认值已是 10，不需要执行。
- 命令详解见 [TimeSyncCtrl 命令](#timesyncctrl)。

**步骤 4：启动 Acore 侧时间同步**
```bash
export LOGLEVEL=15
ptp4l -i eth0 -f /usr/hobot/lib/pkgconfig/automotive-slave.cfg -m -l 7 > ptp4l.log &
phc2sys -s eth0 -c CLOCK_REALTIME --transportSpecific=1 -m --step_threshold=1000 -w > phc2sys.log &
cd /app/timesync_demo/sample_timesync
./timesync_sample -p 0 -P 4 -r
```
预期结果：`timesync_sample` 持续运行，日志出现 `timesync ipc send data succeed`。

其中 `-p 0` 表示同步网卡 0 的时间（默认值），`-P 4` 表示 Acore 侧监听 MCU ETH PPS（`mcu_eth_sync`，与 MCU 侧默认的 PPS 触发源一致），`-r` 表示把 Acore 网卡时间同步给 MCU RTC。

`ptp4l` 与 `phc2sys` 也可以用 srpi-config 的 Time Sync 菜单配置成系统服务：eth0 设为 slave，phc2sys 目标勾选 CLOCK_REALTIME。方法见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync)。上面的手工命令适合调试。

**步骤 5：确认同步成功**

1. Acore 侧日志出现 `timesync ipc send data succeed`。
2. MCU 侧先执行 `TimeSyncCtrl 1` 打开日志，再看到 `Get Time From Acore success`，表示 MCU 从 Acore 获取时间成功。

各字段含义见 [调试](#debug)。Acore 侧出现 `timesync ipc send data failed` 时，见 [常见问题](#faq)。

#### 方案二：GPS 时间源接入 MCU{#quick_start_scheme2}

外部 GPS 模块作为时间源，时间直接接入 MCU 侧。时间流如下：

1. GPS 模块通过 UART 输出 NMEA 报文（`GNRMC` 语句，含 UTC 时间与日期），由 MCU 的 `TimeKeeperGPS` 解析出时间值。
2. GPS 模块输出 PPS 秒脉冲，经 PPS0、PPS1、PPS2 外部 pad 接入 MCU，作为快照触发源，提供精确的秒边界。
3. MCU 侧时间同步服务在 PPS 边沿把 MCU RTC 与 GPS 时间对齐。
4. 需要时，再通过 `timesync_sample -p 0 -P 0 -s 0` 把 MCU RTC 时间反同步给 Acore PHC。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_system_software/scheme2_gps_to_mcu.png" alt="方案二同步链路：GPS 的 PPS 与 NMEA 时间接入 MCU RTC，再由 timesync_sample 对齐网卡 PHC" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**步骤 1：硬件连接**

- GPS 模块的 UART（NMEA 报文，含 UTC 时间）接开发板 MCU 侧 UART：S100 为 UART6，S600 为 UART10。串口参数为 921600、8N1，串口号是 MCU 固件的固定配置（`NMEA_UART_CH = 2`）。
- GPS 模块的 PPS 接开发板 MCU 侧 PPS1 pad。S100 的 PPS1 默认已复用为 PPS_IN1。
- 接 PPS0 时，先把 pin 21 改为 PPS_IN0。
- S100 上 PPS2 与 PPS_OUT 共用 pin 2，默认是 GPIO 输出高电平，用作输入前必须先改为 PPS_IN2。
- 改用其他 pad 时，同步修改 `TimeSync_PPS_Index`。引脚复用的修改方法见 [PPS 的 PAD 配置](./01_hardware.md#pps_pad_config)。

**步骤 2：配置 MCU 侧**

在 MCU 代码 `Service/TimeSync/src/Hobot_TimeSync.c` 中，把 RTC 的时间源设为 GPS，打开 RTC 与 GPS 两个 TimeKeeper，并把 PPS 触发源设为 GPS PPS 接入的 pad。以 PPS1 为例：
```c
uint8_t ConfigSource[] = {
    TIMEKEEPER_GPS_INDEX,   // TimeKeeperRTC Source
    TIMEKEEPER_NONE,        // TimeKeeperGPS Source
    TIMEKEEPER_NONE,        // TimeKeeperStbmPhc Source
    TIMEKEEPER_NONE,        // TimeKeeperSpi Source
    TIMEKEEPER_NONE,        // TimeKeeperIPC Source
    TIMEKEEPER_NONE,        // TimeKeeperPHC Source
    TIMEKEEPER_NONE         // TimeKeeperGpt Source
};

_Bool EnableTimeKeeper[] = {
    TRUE,                   // TimeKeeperRTC
    TRUE,                   // TimeKeeperGPS
    FALSE,
    FALSE,
    FALSE,
    FALSE,
    FALSE
};

uint8_t TimeSync_PPS_Index = TIMESYNC_PPS1;
```
预期结果：编译并更新 MCU 固件后，RTC 按 GPS 时间修正。

<DocScope products="RDK S600">

S600 的 `ConfigSource[]` 与 `EnableTimeKeeper[]` 需在上述基础上多加一项 XgmacShadow（保持 `TIMEKEEPER_NONE` 与 `FALSE`）补齐，见 [MCU 侧 TimeKeeper 配置](#mcu_timekeeper)。

</DocScope>

使用外部 GPS PPS（PPS0、PPS1、PPS2）时，还需在 MCU 中断表中使能对应 PPS 的中断，方法见 [TimeSyncCtrl 命令](#timesyncctrl)。

**步骤 3：启动时间同步服务**

刷写启动后，MCU 侧时间同步服务自动运行，不需要手动命令。也可以在运行时执行下面的命令，重新指定 PPS 触发源为 PPS1 并重新初始化时间同步。
```bash
TimeSyncCtrl 4 3
```
预期结果：MCU 时间同步服务以 PPS1 为触发源重新初始化。

GPS 方案不使用 `TimeSyncCtrl 6`。该命令强制把 RTC 时间源切回 IPC，只适用于方案一。

**步骤 4：确认同步成功**

1. MCU 侧执行 `TimeSyncCtrl 1` 打开日志。日志出现 `GPS time:`（`TimeKeeperGPS` 解析出的 GPS 时间值），表示 GPS 时间读取成功。
2. MCU 侧日志出现 `TimeKeeperRTC and TimeKeeperGPS Success.`，表示 MCU RTC 已对齐到 GPS 时间。
3. 需要把时间同步给 Acore 时，在 Acore 侧执行下面的命令。
```bash
./timesync_sample -p 0 -P 0 -s 0
```
预期结果：eth0 PHC 按 MCU RTC 时间校正。

`-P 0` 以 MCU RTC PPS 作为快照源，`-p 0` 调整 eth0 PHC，`-s 0` 表示只校正 PHC、不改系统时间。

已知限制：GPS 模块需输出 `GNRMC` 语句。MCU 侧解析代码只识别语句头为 `$GNRMC` 的语句，不识别 `GPRMC`，也不校验 checksum。MCU 侧串口接收调用请求 1000 字节、超时参数约 4.1 ms。921600 波特率下传输 1000 字节约需 10.9 ms，按参数推算该调用会超时并返回错误。该路径未经板端验证，使用本场景前需调整接收长度或超时参数。

#### 方案三：GPS 时间源接入 Acore{#quick_start_scheme3}

GPS 模块的 UART 与 PPS 接到 Acore 侧，由 `timesync_sample -G` 直接解析 NMEA，并校正网卡 PHC 与系统时间。MCU 不参与解析。

**步骤 1：硬件连接**

- GPS 模块的 UART TX 接 Acore 的 UART1，即设备 `/dev/ttyS1`。串口参数为 921600、8N1，是 `timesync_sample` 的固定配置。GPS 模块需输出 RMC 语句。
- GPS 模块的 PPS 接 PPS0 pad（pin 21）。S100 默认为 GPIO 输入上拉，未复用为 PPS_IN0，需先在 `Port_PBcfg.c` 中把 pin 21 改为 PPS_IN0。
- pad 对应的物理引脚序号以单板硬件手册为准。

<DocScope products="RDK S600">

S600 上 GPS 接 Acore 所用的 UART 与 PPS pad 以单板硬件手册为准。

</DocScope>

**步骤 2：配置 MCU 侧**

只同步 Acore 时不需要修改。需要把时间经 IPC 同步到 MCU RTC 时，按下述修改：RTC 的时间源保持 IPC，把 PPS 源改为 `TIMESYNC_PPS0`，并在 `Isr_Hal.c` 中断表中增加 PPS0 一项并使能。

**步骤 3：启动时间同步**

按需要选择一种命令：
```bash
cd /app/timesync_demo/sample_timesync
./timesync_sample -G -P 1 -s 0     # 只校正 eth0 PHC
./timesync_sample -G -P 1          # 校正 eth0 PHC 和系统时间
./timesync_sample -G -P 1 -r       # 同时把 GPS 时间经 IPC 同步到 MCU RTC
```
预期结果：Acore 日志出现 `GPS monitor: UTC time`、`ptp0 offset` 和 `phc0 sync lock`。

`-P 1` 选择 PPS0 pad 的脉冲，同时作为 eth0 PHC 的快照触发源。`-r` 模式下 Acore 只采集和发送，不修改自身时钟，发给 MCU 的报文中参考时间字段为 GPS 时间。其余参数见 [参数说明](#timesync_params)。

**步骤 4：确认同步成功（`-r` 模式）**

MCU 启动日志出现 `Rtc_SetSnapshotSource: 2`，Acore 日志出现 `timesync ipc send data succeed`。执行 `TimeSyncCtrl 1` 后，MCU 日志出现 `Get Time From Acore success`。

#### 方案四：S100/S600 作为 PTP master{#quick_start_scheme4}

雷达作为 PTP slave、S100 的 eth0 PHC 作为主时钟时，eth0 PHC 自身需要有时间来源。按时间来源分为三种情况：

| eth0 PHC 的时间来源 | 前置条件 | 对应场景 |
|---|---|---|
| GPS 接入 Acore | 执行 `timesync_sample -G -P 1` | [方案三](#quick_start_scheme3) |
| MCU RTC | MCU 已按方案二完成 GPS 同步，Acore 执行 `timesync_sample -p 0 -P 0 -s 0` | [方案二](#quick_start_scheme2) |
| 无外部时间源 | eth0 PHC 自由运行，雷达与 S100 保持相对一致，不是绝对时间 | 无 |

**步骤 1：启动 ptp4l master**
```bash
ptp4l -i eth0 -f /usr/hobot/lib/pkgconfig/automotive-master.cfg -m -l 7
```
预期结果：ptp4l 日志出现 `port 1: INITIALIZING to LISTENING`。

雷达侧配置为 slave，具体命令以雷达厂商说明为准。雷达侧状态以雷达日志为准。也可以用 srpi-config 把 eth0 设为 master，角色与协议的选择方法见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync)。

## timesync_sample 与 MCU 同步使用方法{#timesync_sample}

本章给出 `timesync_sample` 的工作方式、参数、IPC 通道配置，以及 MCU 侧的 TimeKeeper 配置与 `TimeSyncCtrl` 命令。读完可以按场景选择正确的启动参数，并按需修改 MCU 侧配置。

### 工作方式

`ptp4l` 与 `phc2sys` 是 linuxptp 项目的开源时间同步工具。在时间同步方案中，它们承担同步链的前两步：`ptp4l` 把 gPTP master 的时间同步到网卡 PHC，`phc2sys` 把网卡 PHC 时间同步到系统时间。之后由 `timesync_sample` 把时间下推到 MCU RTC。

:::note
srpi-config 的 Time Sync 菜单可以按网口配置角色与协议，自动完成与手工命令等价的配置，并支持多网口、PHC 对齐与系统时钟来源管理。方法见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync)。手工命令适合调试或更早版本。
:::

`timesync_sample` 的主循环每个 PPS 周期执行一次：

1. `pps_fetch` 阻塞等待 PPS 中断，被唤醒后记录系统时间戳。
2. 通过 HAL 读取 RTC 快照与 PHC 快照。带 `-G` 时改为向 GPS 监视线程获取时间。
3. 带 `-r` 时：把 RTC 快照与参考时间（PHC 快照，或 `-G` 时的 GPS 时间）打包成 40 字节的 IPC 报文发给 MCU，然后直接进入下一周期。此模式下 Acore 只采集和发送，不修改自身时钟。
4. 不带 `-r` 时：以 RTC 快照（或 GPS 时间）为参考，用 PI servo 调整 PHC。`sync_sys = 1` 时再按 PPS 系统时间戳调整系统时间。

MCU 侧收到报文后的校验与修正过程见 [PPS 快照对齐](./01_hardware.md#pps_snapshot)。

### 参数说明{#timesync_params}

`timesync_sample [options]` 的参数如下。执行 `./timesync_sample -h` 可打印帮助。

| 参数 | 含义 | 默认 | 生效条件与说明 |
|---|---|---|---|
| `-p <id>` | 选择网卡 PHC：`0` 为 ptp0，`1` 为 ptp1 | 0 | 不带 `-r` 时决定调整哪个 PHC |
| `-P <n>` | PPS 快照源编号，取值 0～6 | 4 | 必须与 MCU 侧 `TimeSync_PPS_Index` 指向同一路脉冲，编号对照见 [PPS 编号对照表](./01_hardware.md#pps_index) |
| `-r` | 把网卡时间经 IPC 同步给 MCU RTC | 关 | 发完 IPC 报文即进入下一周期，`-s`、`-d`、`-D` 不生效，Acore 不修改自身时钟。带 `-G` 时发送的参考时间是 GPS 时间 |
| `-s <0/1>` | `1` 同步系统时间，`0` 不同步 | 1 | 只校正 PHC 时用 `-s 0`。不带 `-r` 时生效 |
| `-G` | 以 GPS 为时间源 | 关 | 启动 GPS 监视线程，解析 `/dev/ttyS1` 的 RMC 语句。串口与波特率 921600 为程序固定值。每个 PPS 后取第一条 RMC，最多等待约 400 ms，要求定位状态为 A。取不到有效时间的周期跳过 |
| `-d` | 不锁定（不调整）PHC 时间 | 关 | 不带 `-r` 时生效 |
| `-D` | 不锁定（不调整）系统时间 | 关 | 不带 `-r` 时生效 |
| `-S <s>` | 步进阈值，单位秒 | 首次 20 µs，之后 2 s | 偏差超过阈值直接步进，否则用 PI servo 渐进调整 |
| `-e <0/1>` | `1` 用 PI servo 调频，`0` 直接按偏差调整 | 1 | 不带 `-r` 时生效 |
| `-m <ppb>` | 最大频率调整量 | 100000000 | 不带 `-r` 时生效 |
| `-w <ns>` | 系统时间偏差告警阈值 | 1000000（1 ms） | 超过时打印告警 |
| `-n <ns>` | PHC 偏差告警阈值 | 100000（100 µs） | 超过时打印告警 |
| `-l <lv>` | 日志级别 | 11 | 0～5 为 alog，10～15 为 stdout |
| `-b` | 把 MCU STBM 时间同步到 Linux 系统时间 | 关 | 依赖 MCU 侧 STBM TimeKeeper，S100 未使用 |
| `-a` | 经网络 UDP 把时间同步给 AP 侧 | 关 | 备用功能，本页不涉及 |

不带 `-r` 时，程序默认同步系统时间。首次运行时偏差超过 20 µs 会直接步进系统时间。

### IPC 通道与配置文件{#ipc_channel}

`timesync_sample -r` 通过 IPCF 向 MCU 发送快照报文。配置文件 `timesync_ipcf_config.json` 与程序在同一目录。`name` 为 `timesync` 的通道使用实例 10、通道 0，设备节点 `/dev/ipcdrv`：

```json
{
  "config_0": {
    "name": "timesync",
    "instance": 10,
    "channel": 0,
    "pkg_size_max": 4096,
    "fifo_size": 64000
  }
}
```

该实例与通道由时间同步占用，用户业务不要复用。Acore 侧 IPC 实例编号的分配方案见 [IPC 模块介绍](/Advanced_development/system_software/driver_ipc)。

### MCU 侧 TimeKeeper 配置{#mcu_timekeeper}

MCU 侧时间同步代码位于 `mcu/Service/TimeSync/src/`。修改 `Hobot_TimeSync.c` 中的下列配置，决定使用哪种时间同步方式：

| 配置项 | 含义 |
|---|---|
| `ConfigSource[]` | 每个 TimeKeeper 的时间源。一个时钟不需要与其他时钟同步时，其时间源配成 `TIMEKEEPER_NONE` |
| `EnableTimeKeeper[]` | 是否打开该时钟 |
| `Enable_HobotTimesync_Debug` | 是否开启调试打印 |
| `TimeSync_PPS_Index` | 时间同步使用的 PPS。取值为 [PPS 编号对照表](./01_hardware.md#pps_index) 的 MCU 编号，对应的 `TIMESYNC_*` 宏见该表的开发者参考 |

可用的 TimeKeeper 枚举：

```c
  typedef enum TimeKeeperIndexEnum {
    TIMEKEEPER_RTC_INDEX,
    TIMEKEEPER_GPS_INDEX,
    TIMEKEEPER_STBMPHC_INDEX, //Not Used in S100
    TIMEKEEPER_SPI_INDEX,
    TIMEKEEPER_IPC_INDEX,
    TIMEKEEPER_PHC_INDEX,
    TIMEKEEPER_STBMGPT_INDEX, //Not Used in S100
    TIMEKEEPER_NONE,
    TIMEKEEPER_NUM_MAX,
  } TimeKeeperIndex;
```

<DocScope products="RDK S600">

S600 在此枚举基础上多一个 `TIMEKEEPER_XGMACSHADOW_INDEX`，对应 `TimeKeeperXgmacShadow`（只读影子寄存器访问 Acore xgmac PHC，见 [时钟域](./01_hardware.md#principle)）。S600 的 `ConfigSource[]` 与 `EnableTimeKeeper[]` 因此比 S100 多一项。

</DocScope>

### TimeSyncCtrl 命令{#timesyncctrl}

MCU 侧提供 `TimeSyncCtrl` 命令，在运行时配置时间同步。命令格式为 `TimeSyncCtrl <cmd> [param]`。

| 命令 | 说明 |
|---|---|
| `TimeSyncCtrl 0` | 关闭 MCU 侧时间同步日志打印 |
| `TimeSyncCtrl 1` | 打开 MCU 侧时间同步日志打印。日志默认关闭，查看同步日志前先执行 |
| `TimeSyncCtrl 2 <目标> <源>` | 配置某个 TimeKeeper 的时间源，并打开这两个 TimeKeeper |
| `TimeSyncCtrl 3 <目标>` | 关闭某个 TimeKeeper |
| `TimeSyncCtrl 4 <PPS号>` | 设置 PPS 触发源，然后重新执行 `Timesync_Init()`。`<PPS号>` 取值为 [PPS 编号对照表](./01_hardware.md#pps_index) 的 MCU 编号，例如 `TimeSyncCtrl 4 10` 表示 MCU ETH PPS |
| `TimeSyncCtrl 5 <0/1>` | 设置 `EthTsync_Master_Use_Phc` |
| `TimeSyncCtrl 6` | 启动时间同步服务：关闭调试日志，强制 RTC 时间源为 IPC，打开 RTC 与 IPC 两个 TimeKeeper，重新初始化。只适用于时间源接入 Acore 的方案 |

PPS 触发源选择 MCU ETH、MCU RTC 之外的外部源（如 PPS0、PPS1、PPS2，对应外部 GPS PPS 输入）时，还需在 MCU 侧使能对应 PPS 的中断：修改 `*/target/FreeRtosOsHal/Isr_Hal.c`，把对应 PPS 的中断服务函数（ISR）项改为 `ENABLE`。

```c
  {Os_IntChannel_Pps_Icu0Isr, Os_Isr_Pps_Icu0Isr, OS_IMASK_FOR_Pps_Icu0Isr/8, ENABLE}, //PPS_IN0
  {Os_IntChannel_Pps_Icu1Isr, Os_Isr_Pps_Icu1Isr, OS_IMASK_FOR_Pps_Icu1Isr/8, ENABLE}, //PPS_IN1
  {Os_IntChannel_Pps_Icu2Isr, Os_Isr_Pps_Icu2Isr, OS_IMASK_FOR_Pps_Icu2Isr/8, ENABLE}, //PPS_IN2
```

在 mcu0 还是 mcu1 使能，取决于时间同步服务实际运行在哪个核上。

### PRODUCT_IMAGE 宏与上电自启动{#product_image}

MCU 侧时间同步服务由 `Timesync_Init()` 启动。包含该调用的固件上电后自动运行时间同步服务，不需要手动执行 `TimeSyncCtrl` 命令。

MCU 固件 `Hobot_TimeSync.c` 有两套配置块，由 `PRODUCT_IMAGE` 宏区分：

| `PRODUCT_IMAGE` 宏 | ptp 到 RTC 的同步方式 | `Enable_TimeSync_RTC_Once` |
|---|---|---|
| 已定义 | 只同步一次 | `TRUE` |
| 未定义 | 连续同步。S100 lite 目标（`Target-hobot-lite-freertos-mcu1`）属于这一种 | `FALSE` |

定义了 `PRODUCT_IMAGE` 宏且需要 ptp 到 RTC 连续同步时，在 `Hobot_TimeSync.c` 文件开头 `undef PRODUCT_IMAGE`。

S100 lite 目标在 `Target_S100/Target-hobot-lite-freertos-mcu1/target/HorizonTask.c` 的 `OsTask_SysCore_Startup` 任务中、`Rtc_Init()` 之后调用 `Timesync_Init()`：

```c
TASK(OsTask_SysCore_Startup)
{
  ......
  Timesync_Init();
  ......
}
```

需要自行添加上电自启动时，在 MCU 初始化任务中按上面的形式调用 `Timesync_Init()`。

**固件是否包含时间同步服务的判断与处理**

- 判断：查看 MCU 启动日志。日志出现 `Rtc_SetSnapshotSource: N`（N 为 PPS 触发源编号，默认的 MCU ETH PPS 对应 `Rtc_SetSnapshotSource: 10`）表示服务已启动。
- 处理：出厂 RDK OS 镜像是否已包含该服务，以实际镜像为准。固件未包含时，按 [方案一](#quick_start_scheme1) 的 MCU 侧配置修改源码并重新编译，或刷写样例提供的固件。

### 开发参考与调试{#dev}

本章说明如何重新编译 `timesync_sample` 与 MCU 固件，以及在内核模块中获取 PHC、RTC 与系统时间。不涉及编译开发的读者可以跳过。

#### 编译{#build}

##### Acore 编译

板端安装 `hobot-sp-samples_*.deb` 包后包含 `timesync_demo` 源码。sample 依赖 `ipcfhal` 和 `timesync` 提供的 API 头文件：

```c
#include "hb_ipcf_hal.h"
#include "hobot_clock_hal.h"
```

编译依赖的库：

```text
  LIBS := -lhbipcfhal -lhbtimesynchal -lpthread -lalog
```

**步骤：编译 timesync_sample**
```bash
cd /app/timesync_demo/sample_timesync
make
```
预期结果：编译完成，目录下生成可执行文件 `timesync_sample`。

`timesync_sample` 的 Makefile 按 `/sys/class/boardinfo/soc_name` 判断芯片型号。S600 定义 `CONFIG_ARCH_HOBOT_SOC_SIGIP`，该分支下 `-P` 取值大于 4 时按 `ptp<ptp_id>` 名查找 PPS 设备，并在打开 PHC 后调用 `timesyncClockGeneratePPS` 产生 ETH PPS 信号源。S100 按 [PPS 编号对照表](./01_hardware.md#pps_index) 的节点名查找。

##### MCU 编译{#mcu_build}

MCU 侧编译环境使用 MCU 代码中的 build 工具，详见 [MCU 编译](/Advanced_development/mcu_development/basic_information#开发环境)。编译 FreeRTOS 镜像：

```bash
  # 进入 Build/FreeRtos 目录
  python build_freertos.py lite matrix B s100 gcc debug # 硬件板或者项目名
  python build_freertos.py lite matrix B s600 gcc debug # 硬件板或者项目名
```

#### 内核获取时间接口

内核其他模块获取 PHC、RTC、系统时间的接口如下（以 S100 为例）：

| 时间类型 | 接口 | 说明 |
|---|---|---|
| PHC 时间 | `s32 hobot_eth_get_phc_time(osal_time_t *ts);` | |
| RTC 时间 | `void hobot_get_rtc_bintime(struct timespec64 *rtc_bin_time);` | |
| 系统时间 | `void ktime_get_real_ts64(struct timespec64 *tv);` | 受时间同步影响 |
| MONOTONIC RAW 时间 | `void ktime_get_raw_ts64(struct timespec64 *ts);` | 单调递增，不受时间同步影响 |

RTC 支持为 CIM 和 CAN 提供硬件时间戳。CIM 模块获取 RTC 时间时，建议直接读寄存器。

### 调试{#debug}

本章给出同步是否生效的检查命令与判据、日志字段含义和可达精度。读完可以确认 PPS、IPC 与 MCU 侧同步是否生效。

#### 检查命令与判据

| 检查项 | 操作 | 判据 |
|---|---|---|
| 全局时间基准（timeline） | `cat /sys/devices/platform/soc/soc:globaltime/globaltime` | 输出 0、1、2，分别表示 systime、phc、rtc |
| PPS 是否生效 | 执行 `cat /sys/class/pps/pps[*]/assert`，间隔一段时间后再次执行。用 `cat /sys/class/pps/pps[*]/name` 确认哪个 pps 对应目标脉冲 | assert 的值随脉冲变化 |
| MCU 同步成功 | 查看 MCU 日志 | 出现 `Get Time From Acore success` |
| MCU 侧同步过程 | MCU 侧执行 `TimeSyncCtrl 1` 打开同步日志 | 每秒一个同步周期，可观察 `TimeKeeperRTC and TimeKeeperIPC Offset` 的变化 |
| MCU 侧日志与固件版本 | `tail -f /log/mcu1/message` 或 `watch -n 1 cat /proc/remoteproc_mcu1` | |

#### 日志字段与示例

Acore 侧日志的关键字段：

- `snapshot`：MCU 网卡发出 PPS 秒脉冲时各 clock 对应的硬件时间戳。
- `PPS fetch infobuf time`：Acore 侧 `pps_fetch` 在 PPS 中断里获取的系统时间戳。
- `timesync ipc send data succeed`：网卡时间戳已成功发给 MCU，时间同步质量在 MCU 侧查看。

MCU 侧日志示例：

```text
[0162.799758 0]*
[0162.802970 0]RTC snapshot time:1745925071.455114934
[0163.000408 0]Timesync_RecvCallback.
[0163.000661 0]Get Time From Acore success 1745925071 455188935
[0163.001958 0]TimeKeeperRTC and TimeKeeperIPC Offset : - 0s.74001ns
[0163.789774 0]*
```

其中 `TimeKeeperRTC and TimeKeeperIPC Offset` 表示 RTC 使用 IPC 时间同步时的偏差。

#### 可达精度

- S100 lite 固件的板测记录中，残余偏差在 28 µs 至 71 µs 之间，对应 1 至 2 个 RTC 节拍。板端验证记录见多传感器时间同步样例。

### 常见问题{#faq}

常见问题按“问题、原因、解决”列出。

| 问题 | 原因 | 解决 |
|---|---|---|
| 执行 ethtool 配置 PPS 输出时报 `bad command line argument(s)` | 系统自带的 ethtool 版本过旧，不支持 `hobot_gmac` 网卡的 `--set-flex-pps` 参数 | 升级 ethtool 到新版本后再执行：`sudo apt update && sudo apt install ethtool` |
| ptp4l 同步时报 `received DELAY_REQ without timestamp` 或 `send sync failed` | 以 E2E 延迟测量机制运行时，较早版本网卡驱动强制置位 `PTP_TCR_TSEVNTENA`，导致 Delay_Req 报文丢失硬件接收时间戳，master 无法回复 delay_resp | 升级到 S600 5.1.0、S100 4.1.0 及以后版本（已修复）。更早版本可自行修改内核驱动后重新编译，见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync#e2e_delay)。临时规避可改用 P2P 延迟测量机制，或使用软件时间戳（ptp4l 加 `-S`） |
| 停止 Acore 时间同步程序后 MCU RTC 时间不再递增 | 符合当前设计。“时间不再递增”指快照时间（Acore 经 IPC 传给 MCU 的 PHC 快照）。MCU RTC 以该快照为时钟源更新自身时间。Acore 同步程序退出后 IPC 停止，快照冻结在最后一次值 | 属预期行为。保持 Acore 侧 `timesync_sample` 持续运行，MCU RTC 才会持续更新 |
| 连接外网后 RTC 时间自动与系统时间同步 | 内核使能了 `CONFIG_RTC_SYSTOHC=y`。系统时间被 NTP 同步更新后，内核会自动把系统时间写回 RTC，约每 11 分钟一次 | 属内核预期行为。需要关闭时，去掉内核配置里的 `CONFIG_RTC_SYSTOHC` 后重新编译内核 |
| 上电启动读到的系统时间是被纠正过的时间 | systemd 的 init 进程启动时会检查系统时间是否早于镜像构建时间（`/usr/lib/clock-epoch`）。若早于，则用该时间纠正系统时间 | 属系统预期行为，无需处理 |
| 选择外部 PPS 触发源后时间同步误差偏大 | `timesync_sample` 的 `-P` 与 MCU 侧 `TimeSyncCtrl 4` 配置的 PPS 触发源不一致。或者选了 MCU ETH、MCU RTC 之外的外部源，但未在 MCU 侧使能对应 PPS 中断 | 确认两侧 PPS 触发源一致，编号换算见 [PPS 编号对照表](./01_hardware.md#pps_index)。使用 PPS0、PPS1、PPS2 等外部源时，在 `*/target/FreeRtosOsHal/Isr_Hal.c` 中使能对应中断，方法见 [TimeSyncCtrl 命令](#timesyncctrl)。在哪个核使能，取决于时间同步服务运行在哪个核 |
| ptp4l 报 `timed out while polling for tx timestamp` | CPU 负载较高时，`poll` 等待发送报文时间戳的耗时增大，超过默认超时（1 ms），导致获取发送时间戳超时 | 适当增大 `tx_timestamp_timeout` 参数，单位 ms，默认 1 |
| ts2phc 报 `PTP_PIN_SETFUNC2 failed: Invalid argument` | PHC 内部引脚编号在驱动里写死为 0，不需要用户空间指定 | 该报错只是告警，不影响运行，忽略即可 |
| `timesync_sample` 报 `timesync ipc send data failed` | MCU 固件未包含 TimeSync 服务（未打开 IPC TimeKeeper），或 IPC 实例 10、通道 0 被其他业务占用 | 刷写包含时间同步服务的 MCU 固件，见 [PRODUCT_IMAGE 宏与上电自启动](#product_image)。检查 `timesync_ipcf_config.json` 的实例与通道未被复用，见 [IPC 通道与配置文件](#ipc_channel) |
