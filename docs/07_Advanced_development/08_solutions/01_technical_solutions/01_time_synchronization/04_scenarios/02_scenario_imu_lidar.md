---
sidebar_position: 2
title: "3.2 MCU（imu）和 Acore（lidar）时间同步方案"
description: "sample_timesync_imu_lidar 使用说明：Alubi LPMS-IG2 IMU（CAN 经 MCU 透传）与 RoboSense Helios32 雷达两路时间戳对齐验证的 IMU 配置、前置条件、分步编译运行、输出判读与常见问题"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 3.2 MCU（imu）和 Acore（lidar）时间同步方案

sample_timesync_imu_lidar 验证 Alubi LPMS-IG2 惯性测量单元 IMU（Inertial Measurement Unit）与 RoboSense Helios32 激光雷达两路数据的时间戳是否处于同一时间基准，并且长期稳定。读完本页可以完成 IMU 参数配置、三个程序的编译与运行，并按输出判断两路数据是否对齐。

:::warning 适用范围
本方案只在 RDK S100 上适配，RDK S600 未适配。
:::

## 功能概述

样例由两个可独立运行的取流子模块和一个顶层联合验证程序组成，各部分的职责与时间戳轴如下。

| 部分 | 目录 | 可执行程序 | 内容 | 时间戳轴 |
|---|---|---|---|---|
| alubi | alubi/ | alubi_imu_test | IMU 取流：CANopen 经 MCU 透传到 Acore，Acore 用 canhal（libhbcanhal）收帧，4 帧重组为 1 个样本 | RTC（/dev/hrtc0）：MCU FlexCAN 在帧 SOF 硬件锁存。固件未开硬戳时 ISR 读取 RTC 回退 |
| helios32 | helios32/ | helios32_lidar_test | 雷达取流：rslidar_sdk v1.5.20 的 rs_driver 在线取流部分，UDP 收 MSOP / DIFOP 包 | PHC0（/dev/ptp0，网卡硬件时钟 PHC，即 PTP Hardware Clock）：雷达经 gPTP（generalized Precision Time Protocol，IEEE 802.1AS）锁到板端 ptp4l |
| 顶层 | ./ | imu_lidar_sync | 以 IMU 样本为锚匹配雷达包，输出两路 offset 与 RESULT | 同进程交错读 PHC0 与 RTC |

两个子模块各自可独立编译运行，顶层程序链接两者。建议按下面的顺序验证，前两步任一未通过，联合验证的结果没有意义。

| 顺序 | 程序 | 验证内容 |
|---|---|---|
| 1 | alubi_imu_test | IMU 经 CAN 透传到 Acore 的取流与时间戳 |
| 2 | helios32_lidar_test | 雷达取流与 gPTP 锁定 |
| 3 | imu_lidar_sync | 两路联合对齐验证 |

```mermaid
flowchart LR
    IMU["LPMS-IG2 IMU<br/>500 Hz"] -->|"CAN 1 Mbit/s，4 帧一样本"| FLEX["MCU FlexCAN<br/>锁存 RTC 时间戳"]
    FLEX -->|"IPCF 透传，每包 1 帧"| HAL["Acore canhal"]
    HAL --> SYNC["imu_lidar_sync"]
    LID["Helios32 雷达"] -->|"UDP 6699 / 7788"| DRV["Acore rs_driver"]
    DRV --> SYNC
    PTP["ptp4l master<br/>eth0"] --> PHC[("PHC0<br/>/dev/ptp0")]
    PHC -->|"gPTP"| LID
    FLEX --> RTC[("RTC<br/>/dev/hrtc0")]
    TSS["timesync_sample<br/>-p 0 -P 4 -r"] -->|"PHC0 同步到 RTC"| RTC
```

:::info 适用范围
- 本页的接线、命令与实测数据以 RDK S100 上的实测记录为依据，平台适用范围见下方说明。
- 时间同步原理见 [时间同步](../01_hardware.md)。硬件接线见下文 [硬件数据流说明](#硬件数据流说明)。
:::

<DocScope products="RDK S100">

RDK S100 为已验证平台。本页全部接线、命令与实测数据均来自 RDK S100 上的实测记录。

</DocScope>

<DocScope products="RDK S600">

本页内容基于 RDK S100 实测。本样例未适配 RDK S600，CAN（Controller Area Network，控制器局域网）接口编号与 IPC 映射、雷达网口与 /dev/ptpN 的对应关系以实际硬件为准。验证前不要按本页参数在 RDK S600 上运行。

</DocScope>

### 硬件数据流说明

硬件连接分五条：

1. LPMS-IG2 IMU 的 CAN_H、CAN_L 接 MCU 侧 CAN5，该接口由 MCU 拓展板的 CAN 接口引出。IMU 可用 USB 供电。
2. IMU 按 CANopen 协议输出，波特率 1000 kbit/s，输出频率 500 Hz，同步模式禁用。
3. CAN5 上的帧由 MCU 侧 CAN2IPC 模块映射到 IPC instance 0 / 4，Acore 侧由 CANHAL 接收。
4. Helios32 用网线接 eth0。板端 eth0 地址为 192.168.1.5/24，雷达地址为 192.168.1.104。
5. Helios32 的点云以 UDP 发往板端，MSOP 端口为 6699，DIFOP 端口为 7788。时间同步模式设为 PTP-gPTP，在雷达 Web 端设置。

IMU 数据、雷达数据和时间同步信号在开发板内部的数据流见下图。

![sample_timesync_imu_lidar 硬件连接与数据流示意图](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sample_timesync_imu_lidar.png)

<DocScope products="RDK S600">
RDK S600 有 CAN0～CAN15。CAN IMU 接入尚未在 RDK S600 上验证，引出的 CAN 接口编号及其 IPC 映射以实际硬件为准。
</DocScope>

### 架构说明

样例源码位于 /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar，目录结构如下：

```shell
/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/
├── Makefile                      # 联合编译 imu_lidar_sync
├── imu_lidar_sync.c              # 顶层对齐程序
├── config -> alubi/config        # canhal 配置目录的符号链接，不要删除
├── alubi/
│   ├── Makefile  run.sh
│   ├── alubi_imu_test.c          # IMU 取流验证程序
│   ├── alubi_imu.c  alubi_imu.h  # IMU 取流与 4 帧重组接口
│   └── config/                   # canhal 配置（nodes.json、channels.json、ipcf_channel.json）
└── helios32/
    ├── Makefile  run.sh
    ├── helios32_lidar_test.c     # 雷达取流验证程序
    ├── helios32_lidar.cpp  .h    # 雷达取流接口
    └── rs_driver/                # rslidar_sdk v1.5.20 的 rs_driver 源码，未修改
```

## alubi_imu_test

### 功能概述

alubi_imu_test 经 CAN 接收 Alubi LPMS-IG2 IMU 的数据。IMU 的 CAN 帧由 MCU 侧 FlexCAN 接收并锁存 RTC 时间戳，经 IPCF 透传（bypass）到 Acore。Acore 侧用 canhal 收帧，按 0x181、0x281、0x381、0x481 的顺序把 4 帧重组为 1 个样本（16 通道）。程序每秒打印帧率、组内帧间隔与到达延迟，结束时输出报告。

#### 代码位置及目录结构

代码位置：`/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/alubi/`

目录结构：

```shell
/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/alubi/
├── Makefile
├── run.sh
├── alubi_imu_test.c
├── alubi_imu.c
├── alubi_imu.h
└── config/
    ├── channels.json
    ├── ipcf_channel.json
    └── nodes.json
```

### 前置条件 {#alubi-prereq}

本步不要求 MCU 固件开启 TimeSync 服务，也不要求 timesync_sample 运行，run.sh 只提示 timesync_sample 是否在运行。运行 alubi_imu_test 前需满足以下五项。

| 项 | 要求 | 配置方法 |
|---|---|---|
| IMU 参数 | 传输速率 500 Hz，同步模式禁用，CAN 波特率 1000 kbit/s | 用上位机 LpmsControl 修改，步骤见下文 |
| 硬件连接 | IMU 的 CAN_H / CAN_L 接 MCU 侧 CAN5，供电按模组要求，可用 USB 供电 | CAN5 的帧由 MCU 侧 CAN2IPC 模块映射到 IPC instance 0 / 4，再由 Acore 侧 CANHAL 映射为虚拟 CAN 设备，见 [CAN 使用指南](/Advanced_development/mcu_development/mcu_can) |
| MCU 固件 | 帧时间戳锁存在 SOF（Start of Frame，帧起始）时刻需要固件开启 FLEXCAN_IP_FEATURE_HAS_TS_ENABLE 与 FLEXCAN_IP_FEATURE_HAS_HR_TIMER，时戳源配 RTC | 未开启时 ISR 读取 RTC 作为回退，时间戳锁存在 ISR 时刻。两种都在 RTC 轴、都在 30.5 µs 的 tick 网格上，硬戳只去掉 ISR 延迟抖动，不提高分辨率。样例固件 firmware/S100/S100_MCU_DEBUG.elf 已含该改动，对应的 patch 为 firmware/S100/patch/0001-feat-can-cr_id_skip-Enable-CAN-hw-timestamp.patch |
| 依赖 | gcc、libhbcanhal（/usr/hobot/lib，镜像预装）、/usr/hobot/include/canhal、内核头文件 linux/can.h | 无 |
| 运行目录 | canhal 的 nodes.json、channels.json 与 channels.json 里的 ipcf 插件路径都按当前目录（CWD）解析，必须在含 config/ 的目录下运行，传路径参数无效 | run.sh 已处理目录切换 |

#### IMU 参数配置步骤

用上位机 LpmsControl（2.2.1-BETA，USB 连接 IMU）修改三处参数，改完保存到传感器。

<!-- TODO(图片)：(RDK S100) LpmsControl 上位机三张截图：传输速率设为 500 Hz 且同步模式为禁用、CAN 波特率选 1000、“设置”菜单中的“将参数保存到传感器”。建议文件名 lpmscontrol_rate_sync.png、lpmscontrol_can_bitrate.png、lpmscontrol_save.png，OSS 目录 doc/img/07_Advanced_development/08_solutions/01_time_synchronization/ -->

| 参数 | 值 | 说明 |
|---|---|---|
| 传输速率（数据流频率） | 500 Hz | 顶层联合验证按 500 Hz 设计匹配窗口 |
| 同步模式 | 禁用 | CAN TPDO（过程数据对象）走 IMU 自身定时器，不跟随 SYNC 信号 |
| CAN 波特率 | 1000 kbit/s | 与 MCU 侧 CAN5 配置一致。4 帧背靠背，相邻帧间隔约 120 µs |

1. 把传输速率设为 500 Hz，同步模式选禁用。

预期结果：IMU 以 500 Hz 输出，CAN TPDO 走 IMU 自身定时器，不跟随 SYNC 信号。

2. 把 CAN 波特率选为 1000。

预期结果：与 MCU 侧 CAN5 配置一致，4 帧背靠背，相邻帧间隔约 120 µs。

3. 执行“将参数保存到传感器”。

预期结果：参数写入传感器，断电重启后保持。

刚用 LpmsControl 配过参数且没有心跳，说明 IMU 停在命令模式，断电重启 IMU 或在上位机点“继续”。IMU 进入 NMT（CANopen 网络管理）Operational 状态后才会发 TPDO。

### 编译 {#alubi-build}

1. 在源码路径下执行 make。

```shell
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/alubi
make
```

预期结果：当前目录生成可执行程序 alubi_imu_test。

### 运行

#### 程序运行方法

一键运行需 root，不启动 ptp4l 和 timesync_sample，本步不需要。

1. 一键运行 30 s。

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/alubi
./run.sh 30
```

预期结果：启动时打印首样本的解码结果，之后每秒两行统计，30 s 后输出报告，各字段含义见 [运行效果说明](#alubi-output)。

2. 直接运行采集程序，运行到 Ctrl-C。

```bash
./alubi_imu_test -d 0
```

预期结果：同上，按 Ctrl-C 后输出报告。

run.sh 分两步：

| 步骤 | 动作 | 说明 |
|---|---|---|
| 1 环境检查 | 检查 root、/usr/hobot/lib/libhbcanhal.so。/dev/hrtc0 不存在时告警并关闭到达延迟统计。提示 timesync_sample 是否在运行 | 任一检查不满足直接退出并打印原因 |
| 2 运行 | 切到脚本所在目录，alubi_imu_test 未编译时先 make，执行 `./alubi_imu_test -d <秒数>` | canhal 的 alog 日志级别设为 6。需要看初始化细节时改环境变量 CAN_HAL_DEBUG_LEVEL |

#### 程序参数选项说明

执行 `./alubi_imu_test -h` 可以获得帮助信息：

```shell
Usage: alubi_imu_test [-t bypass] [-c config] [-d seconds] [-r /dev/hrtc0]
  -t  canhal target in nodes.json
  -c  canhal config dir, resolved against CWD
  -d  seconds to run, 0 = until Ctrl-C
  -r  RTC device for arrival delay, empty = skip
```

| 参数 | 含义 |
|---|---|
| `-t` | canhal 目标名（config/nodes.json 里的 target），默认 bypass |
| `-c` | canhal 配置目录，相对当前目录，默认 config |
| `-d` | 运行秒数，0 为运行到 Ctrl-C，默认 0 |
| `-r` | 到达延迟的参考钟（RTC 设备），默认 /dev/hrtc0，空串关闭到达延迟 |

#### 运行效果

以 IMU 500 Hz 自由运行、FlexCAN 硬戳固件为例，执行 `./run.sh 30`。启动时打印首样本的解码结果，之后每秒两行：

```text
first sample @1781326395.204650: acc -0.011 +0.001 -1.001 g (|a| 1.001) | gyro +0.0 +0.0 +0.0 dps | mag -43.96 -6.50 +22.92 uT (|m| 50.0)
                    euler +179.95 +0.62 +121.81 deg | q 0.0049 +0.4863 +0.8738 -0.0022 (|q| 1.00002)
[ 15s] tpdo  2000/s samples  500/s dropped_groups 0 heartbeat 1 nmt Operational unknown_id 0 errors 0
        frame_gap 119.1 sd 9.2 max 153.0 us (n=21000) | arrival_delay 164 sd 11 max 197 us (n=7000)
[ 30s] tpdo  2000/s samples  500/s dropped_groups 0 heartbeat 1 nmt Operational unknown_id 0 errors 0
        frame_gap 119.0 sd 9.2 max 153.0 us (n=43503) | arrival_delay 163 sd 10 max 197 us (n=14501)

== alubi_imu report (30 s) ==
  frames 60036  tpdo 60006  samples 15001  dropped_groups 0
  bad_length_frames 0  heartbeat_frames 30  unknown_id_frames 0  rx_errors 0
  completeness : OK (dropped_groups 0, orphan 2 = tpdo 60006 - samples*4)
  frame_gap    : mean 119.0 us  sd 9.2  max 153.0  (n=45003)
  arrival_delay: mean 163 us  sd 10  max 197  (n=15002)
  NMT state    : Operational
```

<!-- TODO(图片)：(RDK S100) alubi_imu_test 终端输出截图，含逐秒两行与 30 s 报告。建议文件名 alubi_imu_test_output.png，OSS 目录 doc/img/07_Advanced_development/08_solutions/01_time_synchronization/ -->

#### 运行效果说明 {#alubi-output}

首样本的加速度模长约 1 g、四元数模长约 1、静止时陀螺约 0，说明解码正确。逐秒行与报告各字段的含义如下。

| 字段 | 含义 | 判读 |
|---|---|---|
| tpdo / samples | 每秒 TPDO 帧数 / 完整样本数 | 正常 4:1。首秒为 0 是 canInit 与通道建立期间约 1 s 无数据 |
| dropped_groups | 因丢帧整组丢弃的组数 | 稳态应为 0 |
| heartbeat / nmt | 0x701 心跳帧数（1 Hz）与 NMT 状态 | Operational 才会发 TPDO。Pre-operational 说明 IMU 没进运行态 |
| unknown_id / errors | 其它 CAN ID 的帧数 / canRecvMsgFrame 的错误次数 | 正常都为 0 |
| frame_gap | 组内相邻帧时间戳之差，启动以来的累计统计 | 总线干净时约 119 µs |
| arrival_delay | 到达延迟：Acore 收到 TPDO1 时读 /dev/hrtc0 减去帧内 MCU 时间戳，只对每组第一帧统计，启动以来的累计统计 | SOF 硬戳固件约 164 µs（帧在线上 120 µs 加打包、IPCF、调度约 44 µs），ISR 回退固件约 32 µs。sd 约 11 µs 是 tick 量化噪声下限。变大到几十毫秒说明时间戳和 hrtc0 不在一个轴上 |

frame_gap 与 arrival_delay 的 sd 为标准差。实测记录（条件：IMU 500 Hz 自由运行，FlexCAN 硬戳固件）：

| 项 | 实测 | 判读 |
|---|---|---|
| 组完整性 | 30 s 15001 样本，dropped_groups 0，只有启动时 2 帧孤儿 | 透传链路无丢帧 |
| 组内帧间隔 frame_gap | 119.0 µs，sd 9.2 | 总线 1 Mbit/s，4 帧背靠背 |
| 到达延迟 arrival_delay | 163 µs，sd 10，max 197 | SOF 硬戳：帧在线上 120 µs 加 IPCF 路径约 44 µs |
| NMT | Operational，心跳 1 Hz | IMU 在运行态 |

## helios32_lidar_test

### 功能概述

helios32_lidar_test 接收 RoboSense Helios32 机械式激光雷达的点云数据。取流基于 rslidar_sdk v1.5.20 的 rs_driver，已预编为静态库 lib/libhelios32_lidar.a，编译时直接链接，不需要 rs_driver 源码；rs_driver 负责（UDP 收包与 MSOP / DIFOP 解码），每秒打印接收速率与时间戳统计。雷达作为 gPTP slave 锁到板端 ptp4l master，包内时间戳在 PHC0 轴。

#### 代码位置及目录结构

代码位置：`/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/helios32/`

目录结构：

```shell
/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/helios32/
├── Makefile
├── run.sh
├── helios32_lidar_test.c
├── helios32_lidar.cpp
├── helios32_lidar.h
└── lib/                    # 预编库 libhelios32_lidar.a（由 rs_driver v1.5.20 头文件编译）、校验文件与许可文本
```

### 前置条件 {#helios32-prereq}

运行 helios32_lidar_test 前需满足以下三项。

| 项 | 要求 | 配置方法 |
|---|---|---|
| 网络 | 雷达网线接 eth0，板端 eth0 配 192.168.1.5/24 | 见 [网络配置](/System_configuration/network_config)。雷达侧参数见下表 |
| gPTP master | 板端 ptp4l 作为 gPTP master 在 eth0 上运行 | run.sh 发现 ptp4l 已在运行则复用，不在 eth0 上启动第二个。未运行时由 run.sh 启动并在退出时清理。手工启动步骤见下文 |
| 依赖 | g++、pthread。取流已预编为 lib/libhelios32_lidar.a，不需要 rs_driver 源码，也不需要 yaml-cpp、boost、Eigen、PCL、pcap | 无 |

雷达侧参数：

| 项 | 值 |
|---|---|
| 雷达 Device IP | 192.168.1.104 |
| Host IP（板端 eth0） | 192.168.1.5/24 |
| MSOP / DIFOP 端口 | 6699 / 7788（单播 UDP） |
| 时间同步模式 | PTP-gPTP，在雷达 Web 端设置 |

<!-- TODO(图片)：(RDK S100) Helios32 雷达 Web 端同步模式设置截图，General Setting 页面的时间同步下拉项选 PTP-gPTP。建议文件名 helios32_ptp_gptp_setting.png，同 OSS 目录 -->

手工启动 gPTP master 的步骤：

1. 启动 ptp4l。

```bash
ptp4l -H -2 -f /usr/share/doc/linuxptp/configs/automotive-master.cfg -i eth0 -p /dev/ptp0 -m
```

预期结果：日志出现 to MASTER，run.sh 最多等待 15 s。

:::caution 不要让 ptp4l 发 Announce
- linuxptp 自带的 automotive-master.cfg 默认 inhibitannounce，保持原样。
- Announce 会带 currentUtcOffset=37，雷达据此把主时钟时间当 TAI，减 37 s 输出。
:::

Helios32 在本文的验证中只用 gPTP，不接 PPS（Pulse Per Second，秒脉冲）线。是否需要 PPS 以雷达厂商说明为准。

### 编译 {#helios32-build}

1. 在源码路径下执行 make。

```shell
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/helios32
make
```

预期结果：当前目录生成可执行程序 helios32_lidar_test。

预编库由 rslidar_sdk v1.5.20 的 rs_driver 头文件编译而成，上游地址见 [rslidar_sdk v1.5.20](https://github.com/RoboSense-LiDAR/rslidar_sdk/releases/tag/v1.5.20)，许可文本见 lib/LICENSE.rs_driver。日常使用不需要下载任何代码。需要替换库时，下载该页面的 release 附件 rslidar_sdk-v1.5.20.tar.xz 并解压，执行 `make lib RSLIDAR_SDK_DIR=<解压后的目录>`。GitHub 自动生成的 Source code 压缩包不含 rs_driver 源码，不能使用。

### 运行

#### 程序运行方法

一键运行需 root，自动启动 ptp4l master，运行指定秒数后退出并清理。

1. 一键运行 30 s。

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/helios32
./run.sh 30
```

预期结果：每秒一行接收统计，status 从 0x00 变为 0x02 后 delta 稳定在约 −8.4 ms，各字段含义见 [运行效果说明](#helios32-output)。

2. ptp4l 已在运行时，可直接运行采集程序。

```bash
./helios32_lidar_test -d 30
```

预期结果：同上。

run.sh 分三步：

| 步骤 | 动作 | 说明 |
|---|---|---|
| 1 环境检查 | 检查 root、ptp4l、/dev/ptp0、automotive-master.cfg。eth0 不是 192.168.1.5 时告警 | 任一检查不满足直接退出并打印原因 |
| 2 gPTP master | `pidof ptp4l` 无进程时启动 `ptp4l -H -2 -f /usr/share/doc/linuxptp/configs/automotive-master.cfg -i eth0 -p /dev/ptp0 -m -l 6`，最多等 15 s 出现 to MASTER | 日志在 /tmp/ptp4l_helios32.log。run.sh 退出时停止自己启动的 ptp4l |
| 3 运行 | 切到脚本所在目录，helios32_lidar_test 未编译时先 make，执行 `./helios32_lidar_test -d <秒数>` | 默认 30 s |

#### 程序参数选项说明

传入 `-h` 或未知参数时，程序打印帮助信息并退出：

```shell
usage: helios32_lidar_test [-p msop_port] [-q difop_port] [-i host_ip] [-d duration_s]
  -p  msop port, default 6699
  -q  difop port, default 7788
  -i  host ip to bind, default 0.0.0.0
  -d  duration in seconds, 0 = run until Ctrl-C
```

| 参数 | 含义 |
|---|---|
| `-p` | MSOP 端口，默认 6699 |
| `-q` | DIFOP 端口，默认 7788 |
| `-i` | 绑定本机地址，默认 0.0.0.0 |
| `-d` | 运行秒数，0 为运行到 Ctrl-C，默认 0 |

#### 运行效果

以雷达锁定后的状态为例，执行 `./run.sh 30`，每秒一行：

```text
[ 12s] msop  1501/s difop 1/s frames 10/s points/frame  57600 | sync mode 0x03 status 0x02->0x02 | delta   -8.186 mean   -8.422 min  -10.684 max   -5.332 stddev 0.681 count 16501 | exceptions 0 frame_latency 108.4ms
```

<!-- TODO(图片)：(RDK S100) helios32_lidar_test 终端输出截图，含逐秒行与 status 0x00->0x02 的锁定过程。建议文件名 helios32_lidar_test_output.png，同 OSS 目录 -->

#### 运行效果说明 {#helios32-output}

| 字段 | 含义 | 判读 |
|---|---|---|
| msop / difop | 每秒收到的 MSOP / DIFOP 包数 | 正常约 1500 / 1 |
| frames、points/frame | 每秒完成的点云帧数、每帧点数 | 600 RPM 对应 10 帧/s，单回波约 57600 点/帧 |
| sync mode / status | 最近一次 DIFOP 的同步模式与状态 | sync_mode 为 0x03（gPTP）。status 从 0x00 变为 0x02（PTP 已同步）表示锁定，`0x00->0x02` 表示本秒内完成同步 |
| delta | 雷达包内时间戳减参考钟 /dev/ptp0 读数，ms | 锁定后稳定在约 −8.4 ms |
| mean / min / max / stddev / count | 同步后 delta 的累计统计 | 首次同步时自动清零重算。stddev 约 0.4～0.6 ms 来自主机软件时间戳抖动 |
| exceptions | rs_driver 异常累计 | 启动期 1～2 条属正常 |
| frame_latency | 一帧点云从首点时间戳到解码完成回调的延迟，含整帧采集时间（约 100 ms） | 不要与 delta 混读 |

delta 的构成：雷达通过 gPTP 对齐到 PHC0，delta = 雷达内部流水线延迟 + 收包与解码回调延迟。实测 delta 稳定在 −8.4 ms，其中纯流水线 7.78 ms（tcpdump 硬件时间戳锚定），本程序回调链的软件延迟约 0.6 ms，180 s 漂移 0.03 ppm。

参考钟固定为 /dev/ptp0，不可配置，不要改用系统时钟 CLOCK_REALTIME。板上系统时钟与 PHC0 之间没有同步，开机时一致，之后以约 10 ppm 的速率相对漂移，没有运行 phc2sys 时 3.7 h 后偏差达 130 ms，delta 会被整体平移。本步的 run.sh 不启动 phc2sys，避免与 timesync_sample 同时调整时钟。

启动首秒：rs_driver 默认 wait_for_difop，收到第一条 DIFOP 前 MSOP 整包丢弃、timestamp=0，exception 回调每秒报一次 ERRCODE_NODIFOPRECV，属正常现象。

## imu_lidar_sync

### 功能概述

imu_lidar_sync 在同一进程内交错读取 PHC0 与 RTC，以每个 IMU 样本为锚，在雷达 MSOP 包流里找到达时刻最近的包，输出两路 offset、每秒 PHC0 与 RTC 的轴差，以及 RESULT 判定。匹配方法与判读见 [运行效果说明](#imu-lidar-sync-output)。

#### 代码位置及目录结构

代码位置：`/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/`，目录结构见 [架构说明](./01_scenario_camera_lidar.md#架构说明)。顶层 Makefile 联合编译 imu_lidar_sync.c、helios32/helios32_lidar.cpp 与 alubi/alubi_imu.c，对象文件放在 build/，不改动两个子目录。

### 前置条件 {#imu-lidar-sync}

以下三项需手动准备，程序不会自动启动。缺一项，结果没有意义。

| 项 | 要求 | 操作 |
|---|---|---|
| 板端 gPTP master 在运行 | Helios32 已锁定 | 手工启动见 [Helios32 前置条件](#helios32-prereq)，或先运行 helios32/run.sh 由它启动 |
| timesync_sample 同步 PHC0 与 RTC | MCU 固件已开启 TimeSync 服务 | 刷写本样例 firmware/S100/ 下的固件，步骤见 [MCU 固件](./01_scenario_camera_lidar.md#mcu-firmware)，然后运行 `timesync_sample -p 0 -P 4 -r`，编译与参数见 [timesync_sample](./01_scenario_camera_lidar.md#timesync-sample) |
| IMU 经 CAN 输出数据 | NMT 状态 Operational，alubi_imu_test 能收到样本 | 见 [alubi_imu_test 前置条件](#alubi-prereq) |

另外，必须在 sample_timesync_imu_lidar/ 目录下运行，当前目录下要有 config/。顶层 config 是指向 alubi/config 的符号链接，不要删除。

### 编译 {#imu-lidar-build}

1. 在源码路径下执行 make。

```shell
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar
make
```

预期结果：当前目录生成可执行程序 imu_lidar_sync，对象文件在 build/。编译用 g++ -std=c++14，链接 libhbcanhal。自写代码按 -Werror 编译，需要放宽时执行 `make WERROR=`。

### 运行

#### 程序运行方法

在 sample_timesync_imu_lidar/ 目录下运行。

1. 运行 30 s。

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar
./imu_lidar_sync -d 30
```

预期结果：就绪后打印 `imu_lidar_sync: lidar status 0x02, imu <样本数> samples, start matching for 30s`，之后逐秒一行，结束输出报告与 RESULT，各字段含义见 [运行效果说明](#imu-lidar-sync-output)。

2. 需要运行到 Ctrl-C，或把每个样本的 offset 写入 csv 时，用下面的命令。

```bash
./imu_lidar_sync -d 0
./imu_lidar_sync -c /tmp/imu_lidar.csv -d 60
```

预期结果：`-d 0` 运行到 Ctrl-C 后输出报告。`-c` 把每个样本的 offset 写入指定 csv。

程序先等待就绪条件（雷达 PTP 已同步且 IMU 有数据），满足后开始匹配。超时只告警并继续。Ctrl-C 可提前结束并输出报告。

#### 程序参数选项说明

传入未知或残缺参数时，程序打印帮助信息并退出：

```shell
usage: imu_lidar_sync [-d duration_s] [-c csv_path] [-i alubi_config_dir]
  -d  duration in seconds, 0 = until Ctrl-C, default 30
  -c  write per-sample offsets to csv
  -i  canhal config dir for alubi, default config (cwd/config)
```

| 参数 | 含义 |
|---|---|
| `-d` | 运行秒数，0 为运行到 Ctrl-C，默认 30 |
| `-c` | 把每个样本的 offset 写入 csv |
| `-i` | canhal 配置目录，相对当前目录，默认 config |

#### 运行效果

以 Alubi LPMS-IG2（CANopen，1 Mbit/s，500 Hz）+ RoboSense Helios32（600 RPM，单回波）为例，执行 `./imu_lidar_sync -d 30`。就绪后先打印一行 `imu_lidar_sync: lidar status 0x02, imu <样本数> samples, start matching for 30s`，之后逐秒一行，结束输出报告与 RESULT。实测记录的逐秒行与报告如下：

```text
[ 30s] imu + 502/s dropped 0 | lidar 1505/s status 0x02 | phc-rtc +33.6us |
        arrival mean +0.011 min -0.538 max +0.535 ms | data mean +8.124 ms | count 501 missed 0

IMU-to-Lidar arrival offset   : count 15067 mean=+0.000ms min=-0.709ms max=+0.646ms (range 1.355ms)
IMU-to-Lidar data offset      : count 15067 mean=+8.354ms min=+7.279ms max=+9.514ms (range 2.235ms)
Per-second arrival mean       : min -0.018ms max +0.022ms (drift 0.040ms)

RESULT: PASS
  - Lidar PTP locked at end            : yes
  - IMU no incomplete groups           : yes (0)
  - Match rate >= 95%                  : yes (97%)
  - Per-second mean drift < 0.1ms      : yes (0.040ms)
```

<!-- TODO(图片)：(RDK S100) imu_lidar_sync 终端输出截图，含逐秒行、报告与 RESULT 四条。建议文件名 imu_lidar_sync_output.png，同 OSS 目录 -->

实测记录中的报告项 incomplete groups 对应当前版本打印的 `IMU no dropped groups`（2026-11-26 改名）。当前版本报告的完整格式如下，尖括号内为运行时数值：

```text
===== IMU-Lidar Time Sync Report =====
  IMU samples matched      : <匹配数>, missed <未匹配数>
  PHC0-RTC axis offset      : <±N.N> us (last)
  IMU-to-Lidar arrival offset   : count <N> mean=<±N.NNN>ms min=<...> max=<...> (range <...>ms)
  IMU-to-Lidar data offset      : count <N> mean=<...>ms min=<...> max=<...> (range <...>ms)
  Per-second arrival mean       : min <...>ms max <...>ms (drift <...>ms)
```

#### 运行效果说明 {#imu-lidar-sync-output}

RESULT 的四条判据定义见 [PASS 条件](./index.md#verify)。本节说明匹配方法与各字段的含义，并给出实测记录。

对齐方法：以每个 IMU 样本（500 Hz）为锚，在雷达 MSOP 包流（约 1500 包/s）里找到达时刻最近的包，窗口 0.8 ms。用包而不用帧匹配，精度高两个量级。雷达包到达间隔是双峰的：三包一组突发（约 100 µs），组间约 1.0 ms（最大 1.1 ms）。窗口必须覆盖组间隔一半以上，否则组间空档里的 IMU 样本会 miss（窗口 0.5 ms 时 miss 9 %）。比最新雷达包还新的 IMU 样本留到下一秒处理，避免流边界产生错误 miss。

同一个最近邻包算出两个 offset：

| 字段 | 定义 | 期望值 | 含义 |
|---|---|---|---|
| offset_arrival | imu_ts − 最近包的到达回调时刻（PHC0） | 单样本 ±0.55 ms 内，均值 0 | 均值 = PHC0 − RTC 轴差 + 两路抖动。每秒均值的极差是核心判据 |
| offset_data | imu_ts − 同一包的数据时间戳 | 均值约 +8.4 ms | 雷达数据时间戳比到达回调恒定早 8.4 ms（内部流水线），是常量，不反映同步好坏 |

逐秒行与报告各字段的含义：

| 字段 | 含义 | 判读 |
|---|---|---|
| imu +N/s、dropped | 本秒新增 IMU 样本数（约 500）、本秒丢组数 | dropped 应为 0 |
| lidar N/s status | 本秒 MSOP 包数（约 1500）与雷达同步状态 | status 0x02 为锁定 |
| phc-rtc | 本秒 PHC0 − RTC 轴差，同进程交错读数 | 收敛后在 +9～+100 µs 锯齿内正常。恒为 +0.0us 说明 /dev/ptp0 或 /dev/hrtc0 打开失败，看启动 WARN。漂到毫秒级说明 timesync_sample 没运行 |
| arrival mean / min / max | 本秒 offset_arrival 的均值 / 最小 / 最大 | 单样本 ±0.55 ms 内是量化，均值应接近 0 |
| data mean | 本秒 offset_data 均值 | 约 +8.4 ms |
| count / missed | 本秒匹配上的样本数 / 窗口内找不到雷达包的样本数 | 首秒 missed 偏多正常（两路数据的起始边界不一致），第 2 s 起应约为 0。持续增长说明轴差超过 0.8 ms 窗口或有丢包 |
| Per-second arrival mean | 每秒 offset_arrival 均值的最小 / 最大值与极差 | 核心判据，极差 < 0.1 ms |
| RESULT 四条 | 定义见 [PASS 条件](./index.md#verify) | 任一条 no 即 FAIL |

核心判据是每秒 offset_arrival 均值的极差小于 0.1 ms：两路在同一时间轴且稳定时它几乎不动。单样本的 min / max / range 只是最近邻量化（±半个组间隔），不是误差，不要拿 range 当指标。offset 累计上限 65536 个样本（约 130 s），更长运行时报告会注明只统计前半段。

:::note 注意事项
- IMU 时间戳的绝对准确度未验证。时间戳是 MCU 在 CAN 帧到达时锁存的，不是 IMU 内部的采样时刻。IMU 从采样到发出 CAN 帧有一个未知的常数延迟。
- 不要和系统时钟比，本程序全部用 /dev/ptp0 与 /dev/hrtc0。
:::

实测记录（条件：ptp4l master 与 `timesync_sample -p 0 -P 4 -r` 运行，MCU 固件为 SOF 硬戳固件）：

| 项 | 数值 | 说明 |
|---|---|---|
| IMU 到达轴 offset 每秒均值极差 | 0.040 ms（30 s） | 核心指标，两路同轴且稳定 |
| 到达轴 offset 单样本分布 | −0.709～+0.646 ms（range 1.355 ms，count 15067） | 雷达包到达间隔双峰造成的最近邻量化，不是误差 |
| 数据时间轴 offset 均值 | +8.354 ms（range 2.235 ms） | 雷达内部流水线常量 |
| PHC0 − RTC 轴差 | +9～+79 µs 锯齿。30 s 末瞬时值 +33.6 µs | timesync_sample 收敛态，RTC tick 量化 |
| 匹配率 | 97 %，missed 全部出现在首秒 | 第 2 s 起 missed 约 0 |
| IMU | 502 样本/s，0 丢组 | 同 [alubi_imu_test 实测](#alubi-output) |
| alubi 组内帧间隔 frame_gap | 119.0 µs，sd 9.2 | 1 Mbit/s，4 帧背靠背 |
| alubi 到达延迟 arrival_delay | 163～164 µs，sd 10～11 µs，max 197 µs | SOF 硬戳固件 |
| Helios32 delta | −8.4 ms，纯流水线 7.78 ms，180 s 漂移 0.03 ppm | 参考钟 /dev/ptp0，见 [helios32_lidar_test 运行效果说明](#helios32-output) |
| RESULT | PASS | 四条判据全部 yes |

## 常见问题

### readiness check timed out

雷达未锁定（ptp4l 没起）或 IMU 无数据输出（NMT 不在 Operational、config 路径不对）。imu_lidar_sync 启动时打印 `WARN: readiness check timed out (lidar status 0x.., imu .. samples), continue anyway`，按括号内的状态定位是哪一路未就绪。

### alubi_imu_start failed，canhal 报 ./config/ipcf_channel.json 不存在

canhal 按当前目录查找 ./config。在 sample_timesync_imu_lidar/ 目录下运行，且 config 符号链接存在。alubi 部分同理，在 alubi/ 目录下运行。

### helios32_receiver_start failed 或 driver init failed

6699 / 7788 端口被占（例如 rsview 在运行），用 `ss -ulnp | grep 6699` 排查。

### 完全没数据，frames 一直 0

IMU 没上电或没进 Operational，看 heartbeat / nmt 字段。有心跳无 TPDO 即 Pre-operational，需让 IMU 进运行态。连心跳都没有且刚用 LpmsControl 配过参数，说明 IMU 停在命令模式，断电重启或在上位机点“继续”，见 [IMU 参数配置步骤](#alubi-prereq)。

### msop 正常但 status 一直是 0x00

板端没有 gPTP master 在运行，用 helios32/run.sh 或手工启动 ptp4l，见 [Helios32 前置条件](#helios32-prereq)。此时 delta 是两套时钟的差，数值无意义。

### 雷达时间比 PHC0 慢 37 s

雷达曾收到带 currentUtcOffset=37 的 Announce，重启雷达并停发 Announce。

### delta 整体平移几十到上百 ms

参考钟被改成了系统时钟。本样例固定用 /dev/ptp0，正常不会出现。若自行修改过代码请恢复。

### phc-rtc 列恒为 +0.0us

/dev/ptp0 或 /dev/hrtc0 打开失败，看启动 WARN：`WARN: cannot open ... phc-rtc axis offset not shown`。

### offset_arrival 随时间漂移

timesync_sample 没有运行，两轴自由漂移。确认 `timesync_sample -p 0 -P 4 -r` 在运行，且 MCU 日志有 `Get Time From Acore success`。

### dropped_groups 持续增长

总线丢帧或 IPCF 丢包。看 frame_gap 的 max 是否拉大（有别的节点插帧），或检查 MCU 侧合并缓冲配置。

### samples/s 不随 SYNC 变化

属正常：CAN TPDO 走 IMU 自身定时器，不跟随 SYNC 信号。要改频率用 LpmsControl 设数据流频率。要用 SYNC 锁相只能走 USB 串口。
