---
sidebar_position: 1
title: "3.1 Acore（lidar 和 camera）时间同步方案"
description: "sample_timesync_camera_lidar 使用说明：ISX031STD 相机 LPWM 同步曝光与 Mid-360 点云、IMU 三路时间戳对齐验证在 RDK S100 与 RDK S600 上的前置条件、编译、运行、输出判读与常见问题"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 3.1 Acore（lidar 和 camera）时间同步方案

sample_timesync_camera_lidar 验证 ISX031STD 相机、Mid-360 激光雷达点云与雷达内置 IMU 三路数据的时间戳是否处于同一时间基准，给出量化的对齐偏差和自动判定结论。读完本页可以完成样例的前置条件配置、编译与运行，并按输出判断三路数据是否对齐。

:::info 适用范围
- 以 RDK S100、RDK S600 开头的段落、表格与步骤只适用于该平台。没有标明平台的内容两个平台通用。
- 时间同步原理（PTP、PPS、timesync_sample 与 MCU TimeKeeper 机制）见 [时间同步](../01_hardware.md)，本页不展开。
:::

## 功能概述

1. 雷达两路数据的包头 PTP 时间戳（time_type 为 1）来自雷达锁定的板端网卡硬件时钟 PHC（PTP Hardware Clock）。
2. 相机帧的触发时刻 trig_tv 由 CIM（相机输入模块）在 LPWM 触发边沿硬件锁存。trig_tv 所在的时间轴随平台不同，两个平台的同步链路分列如下。

<DocScope products="RDK S100">

RDK S100 上，相机时间戳走 RTC 轴，由 `timesync_sample -r` 把 RTC（Real-Time Clock，实时时钟）对齐到 PHC0。

| 数据路 | 时间戳来源 | 时间轴 |
|---|---|---|
| ISX031STD 相机，LPWM 30 Hz 逐帧触发曝光 | CIM 硬件在触发边沿锁存的 trig_tv（globaltime 为 2） | RTC（/dev/hrtc0），由 `timesync_sample -r` 对齐到 PHC0 |
| Mid-360 点云 | 包头 PTP 时间戳（time_type 为 1） | PHC0（/dev/ptp0） |
| Mid-360 内置 IMU | 包头 PTP 时间戳 | PHC0（/dev/ptp0） |

```mermaid
flowchart LR
    PTP["ptp4l master<br/>eth0"] --> PHC[("PHC0<br/>/dev/ptp0")]
    LIDAR["Mid-360<br/>gPTP slave"] -->|"包头时间戳"| PHC
    PHC -->|"timesync_sample -p 0 -P 4 -r<br/>经 IPC"| RTC[("RTC<br/>/dev/hrtc0")]
    PPS["eth0 秒脉冲 PPS"] --> LPWM["LPWM 30 Hz"]
    LPWM -->|"SerDes 反向通道 FSYNC"| CAM["ISX031STD 相机"]
    LPWM -->|"触发边沿锁存"| CIM["CIM 记录 trig_tv"]
    CIM --> RTC
```

同步链路分五步：

1. Mid-360 作为 gPTP slave 同步到板端网卡时钟 PHC0，点云与 IMU 包头时间戳用的就是这个时钟。
2. LPWM 由 eth0 秒脉冲（PPS）触发，30 Hz 逐帧触发 ISX031 曝光。
3. 触发脉冲到达时，CIM 硬件记录当时的 RTC 时间（globaltime 为 2），即帧信息里的 trig_tv。
4. timesync_sample 持续把 PHC0 时间同步到 RTC，使 trig_tv 与雷达时间戳在同一时间基准上。
5. sensor 收到 FSYNC 后开始曝光。像素读出经片内 ISP 流水线后再从 MIPI 输出。

</DocScope>

<DocScope products="RDK S600">

RDK S600 上，相机时间戳直接取 eth1（xgmac0）网卡的 PHC，与雷达同在 PTP 轴，不经 MCU（Microcontroller Unit，微控制器）同步 RTC。

| 数据路 | 时间戳来源 | 时间轴 |
|---|---|---|
| ISX031STD 相机，LPWM 30 Hz 逐帧触发曝光 | CIM 硬件在触发边沿锁存的 trig_tv（globaltime 为 1，ts_if 为 eth1） | eth1（xgmac0）网卡的 PHC |
| Mid-360 点云 | 包头 PTP 时间戳（time_type 为 1） | 雷达所在网卡 eth0（gmac）的 PHC，即 /dev/ptp1 |
| Mid-360 内置 IMU | 包头 PTP 时间戳 | 同上 |

```mermaid
flowchart LR
    PTP["ptp4l master<br/>eth0"] --> PHCE[("eth0 PHC<br/>/dev/ptp1")]
    LIDAR["Mid-360<br/>gPTP slave"] -->|"包头时间戳"| PHCE
    PHCE -->|"hobot-timesync 服务 phc2sys<br/>eth0 对齐到 eth1"| PHCX[("eth1 PHC<br/>xgmac0")]
    PHCX -->|"globaltime 为 1，ts_if 为 eth1"| CIM["CIM 记录 trig_tv"]
    PPS["gmac 秒脉冲 PPS"] --> LPWM["LPWM 30 Hz"]
    LPWM -->|"SerDes 反向通道 FSYNC"| CAM["ISX031STD 相机"]
    LPWM -->|"触发边沿锁存"| CIM
    TSS["timesync_sample<br/>打开 gmac 秒脉冲"] --> PPS
```

同步链路分五步：

1. Mid-360 作为 gPTP slave 同步到雷达所在网卡 eth0 的 PHC，点云与 IMU 包头时间戳用的就是这个时钟。
2. 系统 hobot-timesync 服务用 phc2sys 把 eth1（xgmac0）的 PHC 对齐到 eth0。雷达口 eth0 是 gmac，CIM 不能从 gmac 取时间戳，所以相机时间戳取 eth1 的 PHC。
3. LPWM 由 gmac 秒脉冲（PPS）触发，30 Hz 逐帧触发 ISX031 曝光。秒脉冲由 timesync_sample 打开。
4. 触发脉冲到达时，CIM 硬件记录 eth1 PHC 的时间（globaltime 为 1，ts_if 为 eth1），即帧信息里的 trig_tv，与雷达时间戳同在 PTP 轴。
5. sensor 收到 FSYNC 后开始曝光。像素读出经片内 ISP 流水线后再从 MIPI 输出。

</DocScope>

### 硬件数据流说明

两个平台的接线原则相同：相机经 GMSL 接相机接口，雷达接 eth0。相机所接的解串器口、秒脉冲的来源和相机时间戳的时钟来源不同，下文分开说明。

<DocScope products="RDK S100">

硬件连接分四条：

1. ISX031STD iemb 模组经 GMSL 同轴线接开发板相机接口，中间经 SerDes 拓展板。图像数据走 mipi rx 4。模组工作在 30 fps 同步曝光模式。
2. LPWM 由 eth0 的秒脉冲（PPS）触发。触发信号接解串器的 GPIO（MFP5），经 SerDes 反向通道送到模组的 FSYNC，逐帧启动曝光。
3. Mid-360 用网线接 eth0。板端 eth0 地址为 192.168.1.5/24，雷达地址为 192.168.1.15。
4. Mid-360 的推流目标设为板端 192.168.1.5。点云发往 UDP 端口 56301，内置 IMU 数据发往 UDP 端口 56401。

相机时间戳使用 MCU 侧 RTC，由 timesync_sample 经 IPC 对齐到 eth0 的网卡时钟，不涉及额外接线。

相机触发、图像数据和雷达数据在开发板内部的数据流见下图。

![sample_timesync_camera_lidar 硬件连接与数据流示意图（RDK S100）](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sample_timesync_camera_lidar_s100.png)

</DocScope>

<DocScope products="RDK S600">

硬件连接分四条：

1. ISX031STD iemb 模组经 GMSL 同轴线接开发板相机接口，中间经 SerDes 拓展板。解串器口为 0～3，按相机实际所接的口配置，实测取 mipi_rx 3。模组工作在 30 fps 同步曝光模式。
2. LPWM 由 gmac 的秒脉冲（PPS）触发，秒脉冲由 timesync_sample 打开。触发信号接解串器的 GPIO（MFP5），经 SerDes 反向通道送到模组的 FSYNC，逐帧启动曝光。
3. Mid-360 用网线接 eth0。板端 eth0 地址为 192.168.1.5/24，雷达地址为 192.168.1.15。
4. Mid-360 的推流目标设为板端 192.168.1.5。点云发往 UDP 端口 56301，内置 IMU 数据发往 UDP 端口 56401。

相机时间戳直接取 eth1（xgmac0）网卡的时钟。eth1 与 eth0 两块网卡时钟由 hobot-timesync 服务用 phc2sys 对齐，不涉及额外接线。

相机触发、图像数据和雷达数据在开发板内部的数据流见下图。

![sample_timesync_camera_lidar 硬件连接与数据流示意图（RDK S600）](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sample_timesync_camera_lidar_s600.png)

</DocScope>

### 架构说明

sample_timesync_camera_lidar 只有一个可执行程序 camera_lidar_sync，源码按数据源拆成子目录，位于 /app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar。

| 目录 / 文件 | 描述 |
|---|---|
| [camera_lidar_sync](#sync_verify) | 入口程序：启动三路流，按配置采集，输出统计报告与 RESULT 判定 |
| camera_flow/ | VIN 取流，读取 trig_tv，解析 EMB 嵌入数据中的曝光时长 |
| mid-360/ | Mid-360 点云与 IMU 的 UDP 接收与解析 |
| timesync_align/ | 整百毫秒网格偏差统计、报告输出与 PASS 判定 |
| sync_cfg_s100.json、sync_cfg_s600.json | 运行配置，分别对应 RDK S100 与 RDK S600 |
| run_common.sh | 两个入口脚本共用的函数库：环境检查、设置时间源、启动 ptp4l 与 timesync_sample、运行 camera_lidar_sync |
| run_s100.sh、run_s600.sh | 一键运行入口，分别对应 RDK S100 与 RDK S600；只写本平台的步骤顺序，平台差异一目了然 |
| firmware/S100/ | 开启 TimeSync 服务的 MCU 固件 S100_MCU_DEBUG.elf 与源码 patch；RDK S100 使用 |

## camera_lidar_sync {#sync_verify}

### 功能概述

camera_lidar_sync 按配置文件同时启动相机、Mid-360 点云、Mid-360 IMU 三路数据流，采集指定时长后输出统计报告与 RESULT 判定。明细写入 sync_result.csv，含每帧曝光时长。

#### 代码位置及目录结构

代码位置：`/app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar/`

目录结构：

```shell
/app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar/
├── Makefile
├── run_common.sh
├── run_s100.sh
├── run_s600.sh
├── sync_cfg_s100.json
├── sync_cfg_s600.json
├── camera_lidar_sync.c
├── sync_cfg.c
├── sync_cfg.h
├── camera_flow/
│   ├── camera_flow.c
│   └── camera_flow.h
├── mid-360/
│   ├── mid360_lidar.c
│   └── mid360_lidar.h
├── timesync_align/
│   ├── timesync_align.c
│   └── timesync_align.h
└── firmware/
    └── S100/
        ├── S100_MCU_DEBUG.elf
        └── patch/
```

曝光中心时刻的计算方法见 [2.1 Camera](../03_sensor_principle.md#exposure-center)。


### 前置条件 {#sync-verify-prereq}

运行 camera_lidar_sync 前需满足以下条件。入口脚本（run_s100.sh 或 run_s600.sh）会检查工具、网口地址与依赖，并自动启动 ptp4l、phc2sys 与 timesync_sample，公共步骤都在 run_common.sh。下面四项两个平台通用。

| 条件 | 操作 | 检查 |
|---|---|---|
| 依赖包已安装 | linuxptp、ethtool、hobot-sp-samples、hobot-multimedia-samples、hobot-spdev | `command -v ptp4l phc2sys phc_ctl ethtool`，以及 `ls /app/timesync_demo/sample_timesync/Makefile` |
| 板端 eth0 地址为 192.168.1.5/24 | 配置方法见 [网络配置](/System_configuration/network_config) | `ip addr show eth0` |
| Mid-360 已配置推流目标 | 雷达 host 指向 192.168.1.5，点云与 IMU 发往 56301 与 56401 端口 | 入口脚本检查 arp 表中有 192.168.1.x 的条目 |
| 板端 gPTP master 在运行 | 运行入口脚本由脚本启动，或手工启动，见 [gPTP master](#gptp-master) | `pidof ptp4l` 只有一个实例，雷达同步状态为已锁定 |

<DocScope products="RDK S100">

RDK S100 另需以下三项。相机时间戳走 RTC 轴，依赖 MCU 固件与 timesync_sample 把 RTC 对齐到 PHC0。

| 条件 | 操作 | 检查 |
|---|---|---|
| MCU 固件开启 TimeSync 服务 | 刷入 firmware/S100/ 下的固件，见 [MCU 固件](#mcu-firmware) | `cat /sys/class/remoteproc/remoteproc_mcu1/mcu_version` 查看构建时间。timesync_sample 日志无 `ipc send data failed` |
| PHC0 与 RTC 已同步 | `timesync_sample -p 0 -P 4 -r` 持续运行，见 [timesync_sample](#timesync-sample) | MCU 日志出现 `Get Time From Acore success` |
| sensor 配置 | isx031std-30fps-iemb，LPWM trigger_source 8，30 fps，见 [sensor 配置](#sensor-config) | 相机起流后有帧 |

</DocScope>

<DocScope products="RDK S600">

RDK S600 另需以下四项。相机时间戳走 PTP 轴，不需要刷 MCU 固件，也不需要把 RTC 对齐到 PHC。

| 条件 | 操作 | 检查 |
|---|---|---|
| hobot-timesync 服务已配置 phc2sys | 用 srpi-config 把 eth0 设为 master-gptp，phc2sys 源选 eth0，目标勾选 eth1 与 CLOCK_REALTIME，见 [phc2sys 行](/System_configuration/ptp_timesync#phc2sys-行) | `systemctl status hobot-timesync` 输出中的 phc2sys 行为源 eth0、目标 eth1 与 CLOCK_REALTIME，见 [状态查看](/System_configuration/ptp_timesync#状态查看) |
| hobot_cim 驱动含 trig_tv 换算修复 | 使用 RDK OS V5.1.0 镜像，已实测满足要求（自带驱动含修复）；更早版本按 [常见问题](#sync-verify-faq) 处理 | 起流后 dmesg 无 `diff time abnormal` |
| libisx031std.so 支持 iemb 配置 | 使用 RDK OS V5.1.0 镜像，已实测满足要求（自带库已支持）；更早版本按 [常见问题](#sync-verify-faq) 处理 | `hbn_camera_create` 不报 -65546 |
| 使用 sync_cfg_s600.json 运行 | globaltime 为 1、ts_if 为 eth1、mipi_rx 为 3、lpwm_offset_us 为 11，见 [配置说明](#sync-verify-config) | run_s600.sh 的 `Set global time source` 步骤打印 `ts_if: eth1 (xgmac0 -> phcindex 3)` 与 `globaltime source: 1` |

</DocScope>

#### gPTP master {#gptp-master}

雷达作为 gPTP slave 锁到板端网卡时钟 PHC，板端必须有一个 gPTP master。入口脚本的 `Start ptp4l master` 步骤会自动启动，长期运行可用 srpi-config 把 eth0 配成 master gPTP，见 [PTP / gPTP 时间同步](/System_configuration/ptp_timesync)。两种方式只选一种。手工启动的步骤如下，与入口脚本内置命令一致。

1. 查出雷达网卡的 PHC 编号。

```bash
ethtool -T eth0
```

预期结果：输出中的 `PTP Hardware Clock` 值即 PHC 编号，RDK S100 为 0，RDK S600 为 1，对应设备节点 /dev/ptpN。

2. 启动 ptp4l 与 phc2sys，N 替换为上一步查出的编号。

```bash
ptp4l -i eth0 -H -m -l 6 -2
phc2sys -s /dev/ptp<N> -S 1.0 -O 0 -q -l 6
```

预期结果：`pidof ptp4l` 只有一个实例。ptp4l 日志出现 grand master，雷达同步状态为已锁定。

:::caution eth0 上只能有一个 ptp4l
- 入口脚本发现 eth0 上已有 ptp4l 在运行时直接复用，不再启动第二套，也不再启动 phc2sys。
- 用 srpi-config 配过 eth0 的，不要再手工启动第二个 ptp4l，先用 `pidof ptp4l` 确认只有一个实例。
- 日志在 /tmp/ptp4l_camera_lidar_sync.log 与 /tmp/phc2sys_camera_lidar_sync.log。
:::

入口脚本自己起的 phc2sys 只把系统时钟对齐到雷达网卡的 PHC，不影响样例判定。NTP 与 phc2sys 同时调整系统时钟的处理见 [时钟与 RTC 同步](/System_configuration/rtc_ntp)。

#### MCU 固件 {#mcu-firmware}

<DocScope products="RDK S100">

相机触发时刻 trig_tv 走 RTC 轴，需要 MCU 固件开启 TimeSync 服务：RTC 时间源为 IPC（Inter-Process Communication，进程间通信），并在上电任务里调用 `Timesync_Init()` 自动启动。官方镜像默认关闭该服务，表现为 timesync_sample 报 `timesync ipc send data failed`，相机时间戳停留在未同步的 RTC 上。

样例目录 firmware/S100/ 提供以下文件：

| 文件 | 内容 |
|---|---|
| S100_MCU_DEBUG.elf | GccDebugLite 构建，已 strip（1.2 MB），构建时间 Dec 8 2026 11:22:12 |
| patch/0001-feat-timesync-cr_id_skip-Enable-IPC-to-RTC-time-sync.patch | MCU Service 仓库 Hobot_TimeSync.c，RTC 时间源设为 IPC，打开 RTC 与 IPC 两个 TimeKeeper |
| patch/0002-feat-timesync-cr_id_skip-Auto-start-time-sync-service.patch | MCU Target 仓库 HorizonTask.c，在 OsTask_SysCore_Startup 的 Rtc_Init 之后调用 `Timesync_Init()` |

板端默认固件路径为 /lib/firmware/S100_MCU_DEBUG.elf，由 /sys/class/remoteproc/remoteproc_mcu0 加载。刷写步骤如下。刷写会重启 MCU，先停掉正在运行的 timesync_sample 和本样例。MCU 重启期间 LPWM 触发、CAN（Controller Area Network，控制器局域网）透传等由 MCU 提供的功能会中断。

1. 把固件复制到板端 /lib/firmware，已存在时跳过。

```bash
cp firmware/S100/S100_MCU_DEBUG.elf /lib/firmware/S100_MCU_DEBUG.elf
```

预期结果：/lib/firmware/S100_MCU_DEBUG.elf 存在。

2. 查看 MCU 状态，running 时先停止。

```bash
cat /sys/class/remoteproc/remoteproc_mcu0/state
echo stop > /sys/class/remoteproc/remoteproc_mcu0/state
```

预期结果：串口日志出现 MCU1 进入 wfi。未等到 wfi 就执行 start 会覆盖 sram 中的代码，导致系统挂死。状态为 offline 时执行 stop 报 Invalid argument 属正常。

3. 选中固件并启动。firmware 节点默认是设备树里的名字，不改则 start 报 No such file or directory。

```bash
echo S100_MCU_DEBUG.elf > /sys/class/remoteproc/remoteproc_mcu0/firmware
echo start > /sys/class/remoteproc/remoteproc_mcu0/state
```

预期结果：state 变为 running。

4. 确认已切到新固件，构建时间应与上表列出的构建时间一致。

```bash
cat /sys/class/remoteproc/remoteproc_mcu1/mcu_version
```

预期结果：输出的构建时间为 Dec 8 2026 11:22:12。

重启板子后 remoteproc 不会自动加载固件（state 为 offline），RTC 没人同步会从开机起自由运行，相机时间戳与雷达时间戳相差约 30 年。run_s100.sh 在 RTC 轴上发现 remoteproc 为 offline 时会自动执行上面的加载步骤。手动起流时按上面步骤拉起 MCU。MCU1 启动与关闭的完整说明见 [MCU 快速入门指南](/Advanced_development/mcu_development/basic_information#start_mcu1)。

MCU 侧时间同步服务是否启动，看 MCU 启动日志有无 `Rtc_SetSnapshotSource: 10`（10 为 MCU ETH PPS，与 Acore 侧 `-P 4` 对应）。在 MCU 侧执行 `TimeSyncCtrl 1` 可打开每秒同步 offset 的打印，命令说明见 [TimeSyncCtrl 命令](../02_software_config.md#timesyncctrl)。

</DocScope>

<DocScope products="RDK S600">

RDK S600 的相机时间戳不经 RTC 轴，不需要开启 MCU 侧 TimeSync 服务，不需要刷写 firmware/S100/ 下的固件，也不涉及 remoteproc 加载。

</DocScope>

#### timesync_sample {#timesync-sample}

<DocScope products="RDK S100">

timesync_sample 把 PHC0 时间经 IPC 同步给 MCU RTC。源码随 hobot-sp-samples 安装在板端 /app/timesync_demo/sample_timesync。run_s100.sh 每次用 `make -B` 重编并启动它。手工运行的步骤如下。

1. 编译。

```bash
cd /app/timesync_demo/sample_timesync
make -B
```

预期结果：当前目录生成 timesync_sample。板端时钟回拨时增量 make 不生效，`make -B` 强制重编约 0.6 s。

2. 运行。

```bash
./timesync_sample -p 0 -P 4 -r
```

预期结果：Acore 日志出现 `timesync ipc send data succeed`，MCU 日志出现 `Get Time From Acore success`。

命令参数说明：

| 参数 | 含义 |
|---|---|
| `-p 0` | 选择网卡 0（eth0）的 PHC。run_s100.sh 用 `ethtool -T` 查出雷达网卡的 PTP 时钟号后传入，RDK S100 的 eth0 为 0 |
| `-P 4` | Acore 侧监听的 PPS 源为 4，即 MCU ETH PPS（/dev/pps4）。MCU 侧 `TimeSync_PPS_Index` 配置的源必须与它一致 |
| `-r` | 把 Acore 网卡时间经 IPC 同步给 MCU RTC |

参数全集与 `-P` 编号表见 [timesync_sample 与 MCU 联合同步](../02_software_config.md#timesync_sample)。

</DocScope>

<DocScope products="RDK S600">

RDK S600 上 timesync_sample 由 run_s600.sh 启动，只负责打开 gmac 秒脉冲给 LPWM 触发，不同步 RTC。源码随 hobot-sp-samples 安装在板端 /app/timesync_demo/sample_timesync，run_s600.sh 每次用 `make -B` 重编。`-p` 的取值为 `ethtool -T eth0` 查出的 PTP 时钟号，RDK S600 的 eth0 为 1。`-P 4` 与 RDK S100 相同。参数全集见 [timesync_sample 与 MCU 联合同步](../02_software_config.md#timesync_sample)。

</DocScope>

#### sensor 配置 {#sensor-config}

相机样例依赖 hobot-spdev 里的 `isx031std-30fps-iemb` 配置，两个平台通用的项如下。

| 项 | 值 | 说明 |
|---|---|---|
| 配置文件 | `hobot-spdev/src/vp_sensors/isx031std/linear_1920x1536_yuv422_30fps_4lane_iemb.c` | sensor_name 为 `isx031std-30fps-iemb`，按名称匹配 hobot-spdev 的配置列表，对应 sync_cfg 的 runtime.sensor_name |
| 输出格式 | 1920×1536 YUV422，30 fps，4 lane | 片内带 ISP 的 YUV sensor |
| config_index | 576 | bit9 触发同步模式（B_TRIG_SHUTTER_SYNC）加 bit6 使能 F-EBD 嵌入数据行输出（B_EMBEDDED_DATA） |
| LPWM | trigger_source 8、trigger_mode 1、period 33334 µs、duty_time 100 µs | 由 Acore 网卡 PPS 触发，每帧一次 |

随平台不同的项：

<DocScope products="RDK S100">

| 项 | 值 | 说明 |
|---|---|---|
| mipi rx | 4 | GMSL 接入 |
| LPWM offset | 29800 µs（sensor 配置原值） | 按 Acore eth0 PPS fixed mode（上升沿在 536.871 ms）计算，sync_cfg_s100.json 不覆盖 |

</DocScope>

<DocScope products="RDK S600">

| 项 | 值 | 说明 |
|---|---|---|
| mipi rx | 3 | GMSL 接入。RDK S600 的 GMSL 解串器口为 0～3，按相机实际所接的口配置 runtime.mipi_rx |
| LPWM offset | 11 µs（runtime.lpwm_offset_us 覆盖） | sensor 配置里的 offset 是按 RDK S100 的秒脉冲相位计算的。RDK S600 的 fixed mode 秒脉冲上升沿即整秒，取 11 µs 让 PPS 落在 LPWM 波形的低电平区 |

</DocScope>

LPWM 各字段含义见 [多路 Camera 及与 Lidar 同步](./index.md)。PPS 两种模式与 offset 计算见 [Acore Eth PPS 介绍](../01_hardware.md#Acore_Eth_PPS)。EMB 数据解析见 [EMB DATA 接收解析](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/features/emb_data)。

### 编译 {#sync-verify-build}

1. 在源码路径下执行 make。

```shell
cd /app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar
make
```

预期结果：当前目录生成可执行程序 camera_lidar_sync。编译依赖 /usr/hobot/include，链接 libvpf、libvio、libcam、libhbmem、libcjson。板端时钟回拨导致增量 make 不生效时，执行 `make -B`。

### 运行

#### 程序运行方法 {#sync-verify-run}

一键运行需 root，默认采集 60 s。两个平台各用自己的入口脚本，默认读取本平台的配置文件，第二个参数可指定其他配置文件。

<DocScope products="RDK S100">

1. 一键运行，默认读取 sync_cfg_s100.json。

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar
./run_s100.sh
./run_s100.sh 300
```

预期结果：终端每个 100 ms 网格打印一行实时行，结束时输出统计报告与 `RESULT: PASS`，明细写入 sync_result.csv。各字段含义见 [运行效果说明](#sync-verify-output)。

2. 同步链已由自己启动时，可直接运行采集程序。

```bash
./camera_lidar_sync -c sync_cfg_s100.json -d 60
```

预期结果：同上。

</DocScope>

<DocScope products="RDK S600">

1. 一键运行，默认读取 sync_cfg_s600.json。

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar
./run_s600.sh
./run_s600.sh 300
```

预期结果：终端每个 100 ms 网格打印一行实时行，结束时输出统计报告与 `RESULT: PASS`，明细写入 sync_result.csv。各字段含义见 [运行效果说明](#sync-verify-output)。

2. 同步链已由自己启动时，可直接运行采集程序。

```bash
./camera_lidar_sync -c sync_cfg_s600.json -d 60
```

预期结果：同上。

</DocScope>

两个入口脚本的步骤如下，任一检查不满足时直接退出并打印原因；每步开始时打印 `== 步骤名 ==`，RDK S100 多一步 `Start MCU firmware if offline`（remoteproc 为 offline 时才动作）。

<DocScope products="RDK S100">

| 步骤 | 动作 | 说明 |
|---|---|---|
| 1 环境检查 | 检查 root、ptp4l、phc2sys、phc_ctl、ethtool、timesync_sample 源码、make、配置文件。用 `ethtool -T` 查雷达网卡的 PTP 时钟号并确认 /dev/ptpN 存在。检查 eth0 为 192.168.1.5、arp 表有 192.168.1.x | 发现 remoteproc 为 offline 时，自动加载 /lib/firmware/S100_MCU_DEBUG.elf 并启动 MCU |
| 2 全局时间源 | `echo 2 > /sys/devices/platform/soc/soc:globaltime/globaltime` | 必须在相机起流前设置，否则早期帧停在未同步的 RTC 轴 |
| 3 启动同步 | 雷达网口 PHC 与系统时间相差超过 1 s 时，先 `phc_ctl /dev/ptp0 set`。`ptp4l -i eth0 -H -m -l 6 -2`。`phc2sys -s /dev/ptp0 -S 1.0 -O 0 -q -l 6`。`make -B -C /app/timesync_demo/sample_timesync`。`timesync_sample -p 0 -P 4 -r` | 开机后 PHC 从 0 计时，与 RTC 可差数十年，timesync_sample -r 只能微调，所以先一步对齐。执行时打印 `ptp0 differs from system time by Ns, stepping it to system time`。eth0 上已有 ptp4l 时复用。日志分别写入 /tmp/ptp4l_camera_lidar_sync.log、/tmp/phc2sys_camera_lidar_sync.log、/tmp/timesync_camera_lidar_sync.log。run_s100.sh 退出时清理自己启动的进程 |
| 4 等待对齐 | 等 10 s。run_s100.sh 自己启动 ptp4l 时，检查 ptp4l 日志出现 grand master。timesync_sample 日志出现 ipc send data failed 只告警。用 hwclock 读 /dev/rtc0 与 date 比到分钟级，最多等 60 s | 分钟级比较只是粗略检查。精确轴差看 MCU 日志 `TimeKeeperRTC and TimeKeeperIPC Offset` |
| 5 采集 | `./camera_lidar_sync -c sync_cfg_s100.json -d <秒数>` | camera_lidar_sync 未编译时先 make。程序先等雷达两路流稳定 3 s（最多等 60 s，超时告警后继续）再起相机 |

</DocScope>

<DocScope products="RDK S600">

| 步骤 | 动作 | 说明 |
|---|---|---|
| 1 环境检查 | 检查 root、ptp4l、phc2sys、phc_ctl、ethtool、timesync_sample 源码、make、配置文件。用 `ethtool -T eth0` 查出 PTP 时钟号（RDK S600 为 1）并确认 /dev/ptp1 存在。检查 eth0 为 192.168.1.5、arp 表有 192.168.1.x | 不加载 MCU 固件 |
| 2 全局时间源 | 自动探测 globaltime sysfs 节点（RDK S600 为 `soc/<addr>.globaltime/globaltime` 形式，脚本取第一个普通文件）。按 ts_if 的值 eth1 读设备树节点名 xgmac0，换算 phcindex = 3 + 0 = 3 并写入同目录的 phcindex。`echo 1 > …/globaltime` | ts_if 填了非 xgmac 网卡时直接报错退出：`ts_if ethX is 'gmacN', CIM hardware timestamp source must be an xgmac port`。必须在相机起流前设置 |
| 3 启动同步 | `ptp4l -i eth0 -H -m -l 6 -2`。`phc2sys -s /dev/ptp1 -S 1.0 -O 0 -q -l 6`。`make -B -C /app/timesync_demo/sample_timesync`。`timesync_sample -p 1 -P 4`（不带 RTC 同步参数） | eth0 上已有 ptp4l 时复用。日志分别写入 /tmp/ptp4l_camera_lidar_sync.log、/tmp/phc2sys_camera_lidar_sync.log、/tmp/timesync_camera_lidar_sync.log。run_s600.sh 退出时清理自己启动的进程 |
| 4 等待对齐 | 等 10 s。run_s600.sh 自己启动 ptp4l 时，检查 ptp4l 日志出现 grand master | 打印 `globaltime=1: trig_tv is not on the RTC axis, skip RTC alignment`，跳过 RTC 对齐检查 |
| 5 采集 | `./camera_lidar_sync -c sync_cfg_s600.json -d <秒数>` | camera_lidar_sync 未编译时先 make。程序先等雷达两路流稳定 3 s（最多等 60 s，超时告警后继续）再起相机 |

</DocScope>

#### 程序参数选项说明

传入未知或残缺参数时，camera_lidar_sync 打印帮助信息并退出：

```shell
usage: camera_lidar_sync [-c sync_cfg_s100.json] [-d duration_s]
```

| 参数 | 含义 |
|---|---|
| `-c <配置文件>` | 配置文件路径，默认 sync_cfg_s100.json。字段见 [配置说明](#sync-verify-config) |
| `-d <秒数>` | 采集时长，覆盖配置文件中的 runtime.duration_s |

入口脚本的参数形式为 `./run_s100.sh [duration_s] [配置文件]` 与 `./run_s600.sh [duration_s] [配置文件]`：第一个参数为采集时长（默认 60），第二个参数为配置文件（默认各自平台的 sync_cfg_s100.json / sync_cfg_s600.json，相对路径相对脚本所在目录）。

#### 运行效果

以 ISX031STD 相机 + Mid-360、默认配置（align_mode 为 trigger）为例，采集期间的实时行每个雷达帧一行，格式如下：

```text
grid#<序号>  t=<雷达帧起始时刻，单位秒> | camera delta=<±N.NNN>ms | imu delta=<±N.NNN>ms
```

结束输出统计报告与 RESULT。RESULT 的五条判据两个平台相同，任一条为 no 即 FAIL，判据定义见 [PASS 条件](./index.md#verify)。

<DocScope products="RDK S100">

RDK S100 上执行 `./run_s100.sh` 的实时行示例：

```text
grid#43  t=1781128975.300 | camera delta=-0.039ms | imu delta=+0.216ms
```

结束时的统计报告（节选）与 RESULT：

```text
Camera-to-Lidar (ref)   : n=847 mean=+0.002ms min=-0.240ms max=+0.240ms (range 0.480ms)
Camera-to-IMU (ref)     : n=847 mean=-0.388ms min=-2.509ms max=+1.460ms (range 3.969ms)
Trigger-vs-grid         : n=283 mean=-0.033ms sigma=0.017ms

RESULT: PASS
  - Lidar PTP sync locked on all packets: yes
  - Trigger on 100ms grid for >=1/4 frames (283/892): yes
  - Trigger-vs-grid |mean| 0.033ms < 0.5ms: yes
  - Trigger-vs-grid range 0.084ms < 0.5ms: yes
  - All camera frames matched nearby lidar/IMU samples (data present): yes
```

</DocScope>

<DocScope products="RDK S600">

RDK S600 上执行 `./run_s600.sh` 的实时行示例：

```text
grid#100        t=92738.300 | camera delta=  -0.042ms | imu delta=  +0.103ms
```

结束时的统计报告与 RESULT，实测条件见 [运行效果说明](#sync-verify-output)：

```text
  Lidar pointcloud packets : 133377, PTP-unsynced: 0
  Lidar IMU samples        : 12805, PTP-unsynced: 0
  Camera frames            : 1733
  Detail csv                : sync_result.csv
  Camera-to-Lidar (ref)   : n=1688 mean=-0.000ms min=-0.239ms max=+0.240ms (range 0.479ms)
  Camera-to-IMU (ref)     : n=1688 mean=+0.133ms min=-1.548ms max=+2.179ms (range 3.727ms)
  Trigger-vs-grid         : n=563 mean=-0.059ms sigma=0.040ms

  RESULT: PASS
    - Lidar PTP sync locked on all packets: yes
    - Trigger on 100ms grid for >=1/4 frames (563/1733): yes
    - Trigger-vs-grid |mean| 0.059ms < 0.5ms: yes
    - Trigger-vs-grid range 0.123ms < 0.5ms: yes
    - All camera frames matched nearby lidar/IMU samples (data present): yes
```

</DocScope>

#### 运行效果说明 {#sync-verify-output}

核心判据为 Trigger-vs-grid 网格偏差，定义与判读见 [验证方法与判据](./index.md#verify)。本节说明实时行与报告各字段的含义，并给出实测记录。

实时行由配置文件 runtime.align_mode 选择对齐方式，两个平台相同：

| align_mode | camera delta 的含义 | 判读 |
|---|---|---|
| trigger（默认） | 离雷达帧起始最近的相机触发时刻与它的差 | 30 fps 每 3 帧有一次触发正好落在整百毫秒上，该值接近 0 且稳定即为对齐 |
| exposure_center | 离雷达帧中心（起始 + 50 ms）最近的相机曝光中心与它的差 | 曝光中心 = 触发时刻 + 触发延迟 + 行曝光时间，该值随曝光时长略变，稳定即为对齐 |

| 字段 | 含义 | 判读 |
|---|---|---|
| t / center | 雷达帧起始时刻（整百毫秒）/ 帧中心时刻（起始 + 50 ms） | 点云按整百毫秒切成逻辑帧，切分只由时间戳决定，与包何时到达无关 |
| camera delta | 见上表 | 见上表 |
| imu delta | 离参考时刻最近的 IMU 样本与它的差 | 在 ±3 ms 内变化正常 |

报告各行的含义与判读，Trigger-vs-grid 一行的构成随平台不同。

<DocScope products="RDK S100">

| 输出 | 含义 | 判读 |
|---|---|---|
| Trigger-vs-grid | 对每个相机帧，触发时刻 trig_tv 到最近整百毫秒网格边界的偏差，只统计落在网格 ±2 ms 内的帧。相机起流后前 2 秒（LPWM 锁相收敛期）的帧已丢弃 | 判据。该偏差由 RTC 与 PHC0 两轴偏差、LPWM 触发链路固定延迟与抖动组成，不受 trig_delay 和 align_mode 影响 |
| Camera-to-Lidar (ref)、Camera-to-IMU (ref) | 最近点云包 / 最近 IMU 样本到曝光中心的偏差 | 只用于确认数据在传输，不做判据。n 等于相机帧数即无丢包 |
| RESULT 五条 | 定义见 [PASS 条件](./index.md#verify) | 任一条 no 即 FAIL |

看结果只看 Trigger-vs-grid 的 mean 和 range，两行 (ref) 只用于确认数据在传输。

实测记录的条件：ptp4l master、phc2sys 与 `timesync_sample -p 0 -P 4 -r` 由 run_s100.sh 启动，MCU 固件为 firmware/S100/ 下开启 TimeSync 服务的版本。

| 指标 | 数值 |
|---|---|
| Trigger-vs-grid mean / sigma | −0.033 ms / 0.017 ms（n = 283） |
| Trigger-vs-grid range | 0.084 ms |
| 落在网格上的帧 | 283 / 892 |
| Camera-to-Lidar (ref) | n = 847，mean +0.002 ms，range 0.480 ms |
| Camera-to-IMU (ref) | n = 847，mean −0.388 ms，range 3.969 ms |
| 实时行 camera delta | −0.039 ms（grid#43），逐秒行在 −0.03～−0.05 ms 内变化 |
| PHC0 与 RTC 轴差 | 约 40 µs（timesync_sample 收敛态） |
| RESULT | PASS |

</DocScope>

<DocScope products="RDK S600">

| 输出 | 含义 | 判读 |
|---|---|---|
| Trigger-vs-grid | 对每个相机帧，触发时刻 trig_tv 到最近整百毫秒网格边界的偏差，只统计落在网格 ±2 ms 内的帧。相机起流后前 2 秒（LPWM 锁相收敛期）的帧已丢弃 | 判据。该偏差由 eth1 与 eth0 两个 PHC 的轴差（hobot-timesync 服务的 phc2sys 维持）、LPWM 触发链路固定延迟与抖动组成，不受 trig_delay 和 align_mode 影响 |
| Camera-to-Lidar (ref)、Camera-to-IMU (ref) | 最近点云包 / 最近 IMU 样本到曝光中心的偏差 | 只用于确认数据在传输，不做判据。n 等于相机帧数即无丢包 |
| RESULT 五条 | 定义见 [PASS 条件](./index.md#verify) | 任一条 no 即 FAIL |

看结果只看 Trigger-vs-grid 的 mean 和 range，两行 (ref) 只用于确认数据在传输。

实测记录的条件：

| 项 | 条件 |
|---|---|
| 硬件 | S600_rdk_V0P2 |
| 系统版本 | RDK OS V5.1.0，内核 6.1.158-rt58-DR-5.3.0-2611251907 |
| 软件包 | hobot-multimedia-samples 5.1.1-20261125191103、hobot-sp-samples 5.3.0-20261125191103、hobot-camera 5.1.1-20261125191103。libisx031std.so.1 为 2026-11-22 版本 |
| 接线 | eth0 接 Mid-360（板端 192.168.1.5/24，雷达 192.168.1.15）。ISX031STD iemb 模组接 mipi_rx 3 |
| hobot-timesync（srpi-config 配置） | eth0 为 master-gptp，phc2sys 源为 eth0，目标为 eth1 与 CLOCK_REALTIME。run_s600.sh 复用了该服务的 ptp4l，未自行启动 |
| 时间源与场景 | globaltime 为 1，phcindex 为 3。相机静止场景，采集 60 s |

| 指标 | 数值 |
|---|---|
| 雷达点云包 / IMU 样本 | 133377 / 12805，PTP-unsynced 均为 0 |
| 相机帧 | 1733 |
| Trigger-vs-grid mean / sigma | −0.059 ms / 0.040 ms（n = 563） |
| Trigger-vs-grid range | 0.123 ms |
| 落在网格上的帧 | 563 / 1733 |
| Camera-to-Lidar (ref) | n = 1688，mean −0.000 ms，range 0.479 ms |
| Camera-to-IMU (ref) | n = 1688，mean +0.133 ms，range 3.727 ms |
| 实时行 camera delta | −0.042 ms（grid#100） |
| 20 s 短跑 | 同样 PASS：n = 160 / 525，mean −0.058 ms，range 0.123 ms |
| RESULT | PASS |

</DocScope>

### 配置说明 {#sync-verify-config}

两个平台各有一份配置文件，字段名相同，取值不同的字段见各自表格。

<DocScope products="RDK S100">

RDK S100 使用 sync_cfg_s100.json：

| 字段 | 默认 | 说明 |
|---|---|---|
| globaltime.source | 2 | 相机时间戳的时间基准，RDK S100 有效值为 2（RTC） |
| globaltime.ts_if | 空 | RDK S100 不使用，保持为空（空为不改） |
| sensor.trig_delay_us | 15 | LPWM 到 sensor FSYNC 的链路延迟，示波器实测。不含片内 ISP 的 3.8 ms 流水线延迟 |
| sensor.trow_us | 19.04 | 相邻两行曝光开始的时间间隔 |
| runtime.duration_s | 60 | 采集时长，run_s100.sh 参数或 `-d` 可覆盖 |
| runtime.pcl_port / imu_port | 56301 / 56401 | 点云 / IMU 的 UDP 端口 |
| runtime.sensor_name | isx031std-30fps-iemb | vp sensor 配置名，按 sensor_name 匹配 hobot-spdev 的配置列表，不依赖列表顺序。找不到时打印可用列表并退出 |
| runtime.link_port | 0 | GMSL link 编号 |
| runtime.mipi_rx | 4 | 相机所在 GMSL 解串器口，isx031std 在 RDK S100 为 4。不是本平台合法口时起流前报错退出 |
| runtime.lpwm_offset_us | 0 | 大于 0 时覆盖 sensor 配置里 LPWM 的 offset，为 0 时用 sensor 配置原值 |
| runtime.align_mode | trigger | 实时行对齐方式：trigger / exposure_center |
| runtime.lidar_multicast_ip | 224.1.1.5 | 雷达组播地址，空则只收单播。Mid-360 默认往该组播地址发包，样例在雷达网卡上加入组播组 |
| runtime.lidar_if | eth0 | 雷达所在网卡：加入组播组用。秒脉冲也由它的 PTP 时钟产生，run_s100.sh 用 `ethtool -T` 查出 PTP 时钟号传给 timesync_sample 的 `-p` |
| runtime.csv_path | sync_result.csv | 明细输出路径 |

</DocScope>

<DocScope products="RDK S600">

RDK S600 使用 sync_cfg_s600.json：

| 字段 | 默认 | 说明 |
|---|---|---|
| globaltime.source | 1 | 相机时间戳的时间基准，RDK S600 取 1（PHC） |
| globaltime.ts_if | eth1 | CIM 硬件时间戳取该 xgmac 网卡的 PHC。RDK S600 上 eth1 即 xgmac0，run_s600.sh 从设备树节点名解析出 xgmac 号并写入 phcindex。填了非 xgmac 网卡直接报错 |
| sensor.trig_delay_us | 15 | LPWM 到 sensor FSYNC 的链路延迟，示波器实测。不含片内 ISP 的 3.8 ms 流水线延迟 |
| sensor.trow_us | 19.04 | 相邻两行曝光开始的时间间隔 |
| runtime.duration_s | 60 | 采集时长，run_s600.sh 参数或 `-d` 可覆盖 |
| runtime.pcl_port / imu_port | 56301 / 56401 | 点云 / IMU 的 UDP 端口 |
| runtime.sensor_name | `isx031std-30fps-iemb` | vp sensor 配置名，按 sensor_name 匹配 hobot-spdev 的配置列表，不依赖列表顺序。找不到时打印可用列表并退出 |
| runtime.link_port | 0 | GMSL link 编号 |
| runtime.mipi_rx | 3 | 相机所在 GMSL 解串器口，RDK S600 的 GMSL 口为 0～3，按相机实际所接的口改。不是本平台合法口时起流前报错退出 |
| runtime.lpwm_offset_us | 11 | 覆盖 sensor 配置里 LPWM 的 offset。RDK S600 的 fixed mode 秒脉冲上升沿即整秒，取 11 让 PPS 落在 LPWM 波形的低电平区 |
| runtime.align_mode | trigger | 实时行对齐方式：trigger / exposure_center |
| runtime.lidar_multicast_ip | 224.1.1.5 | 雷达组播地址，空则只收单播。Mid-360 默认往该组播地址发包，样例在雷达网卡上加入组播组 |
| runtime.lidar_if | eth0 | 雷达所在网卡：加入组播组用。秒脉冲也由它的 PTP 时钟产生，run_s600.sh 用 `ethtool -T` 查出 PTP 时钟号传给 timesync_sample 的 `-p` |
| runtime.csv_path | sync_result.csv | 明细输出路径 |

</DocScope>

trig_delay_us 与 trow_us 影响曝光中心的绝对时刻，不影响 Trigger-vs-grid 判定，可按 datasheet 或实测重新标定后修改。曝光行数取自 sensor 配置的有效高度，不可配置。

## 常见问题 {#sync-verify-faq}

### ptp4l 未成为 master 或 PTP-unsynced 计数增长

eth0 上已有另一个 ptp4l（例如 hobot-timesync 服务）在运行，或雷达与板端不在同一网段。先用 `pidof ptp4l` 确认只有一个实例。日志在 /tmp/ptp4l_camera_lidar_sync.log。

### camera 无帧

触发信号没有到 sensor。检查 sensor 配置是否为 `isx031std-30fps-iemb`、LPWM trigger_source 是否为 8、帧率是否为 30 fps，见 [sensor 配置](#sensor-config)。

### 提示 sensor "xxx" not found

runtime.sensor_name 写错，或该 sensor 配置未编入 hobot-spdev。按打印的可用列表修改 runtime.sensor_name。

### eth0 地址不是 192.168.1.5

雷达要求板端 eth0 为 192.168.1.5/24。修改方法见 [网络配置](/System_configuration/network_config)。

<DocScope products="RDK S100">

RDK S100 专属问题：

**timesync ipc send data failed**

MCU 固件未开启 TimeSync 服务，或 IPC 实例 10 / 通道 0 被其他业务占用。刷入 firmware/S100/ 下的固件，见 [MCU 固件](#mcu-firmware)。IPC 通道的检查见 [IPC 通道与配置文件](../02_software_config.md#ipc_channel)。不刷固件时相机时间戳停留在未同步的 RTC 上，判定不会通过。

**camera delta 约 −9.4e11 ms（相差 30 年）、RTC not aligned**

原因一：MCU 固件没加载（重启后 remoteproc 为 offline），RTC 自由运行。执行 `cat /sys/class/remoteproc/remoteproc_mcu0/state` 查看状态。按 [MCU 固件](#mcu-firmware) 的步骤启动，或直接用 run_s100.sh（会自动拉起）。

原因二：雷达网口的 PHC 与 RTC 轴没有粗对齐。开机后 PHC 从 0 计时，与系统时间可差数十年，timesync_sample -r 每秒只能修正约 30 µs，无法收敛。用 `phc_ctl /dev/ptp0 get` 与 `date +%s` 对比；run_s100.sh 会自动把相差超过 1 s 的 PHC 设到系统时间，手动运行 timesync_sample 前先执行 `phc_ctl /dev/ptp0 set`。

**timesync_sample 日志出现 Failed to timesyncFetchPPS**

首次取快照发生在第一个 PPS 边沿之前，只出现一次、随后 RTC aligned 且判定通过，属于正常现象。持续出现时，检查 -P 对应的 /dev/ppsN 是否有脉冲：间隔 2 s 读两次 `/sys/class/pps/ppsN/assert`，序列号不变表示无脉冲。

**触发落不到 100 ms 网格**

RESULT 第二条为 no，落在网格上的帧比例掉到百分之几。可能的原因与处理：

| 原因 | 处理 |
|---|---|
| LPWM 失锁 | 按 [gPTP master](#gptp-master) 确认 ptp4l 与雷达锁定 |
| 相机起流前没设 globaltime 2 | 用 run_s100.sh 运行，它在相机起流前设置 globaltime |
| eth0 PPS 的模式变了 | isx031std-30fps-iemb 的 offset 29800 µs 按 Acore eth0 PPS fixed mode（上升沿在 536.871 ms）计算。用 ethtool 切成 flex mode 后上升沿在整秒，offset 要按 [多路 Camera 及与 Lidar 同步](./index.md) 的公式重算 |

按本页步骤用 run_s100.sh 运行时，重点排查第三个原因（S600 不涉及，其 offset 由配置覆盖）。

**偏差随时间漂移**

timesync_sample 没有运行，PHC0 与 RTC 自由漂移。确认 `timesync_sample -p 0 -P 4 -r` 在运行，且 MCU 日志有 `Get Time From Acore success`。

</DocScope>

<DocScope products="RDK S600">

| 现象 | 原因 | 处理 |
|---|---|---|
| 相机起流成功但 0 帧 | gmac 秒脉冲没打开：lidar_if 不是雷达所在网卡，查出的 PTP 时钟号不对 | runtime.lidar_if 填雷达网卡。run_s600.sh 打印的 `lidar_if ... (ptpN)` 与 `ethtool -T eth0` 对照 |
| ts_if ethX is 'gmacN', CIM hardware timestamp source must be an xgmac port | ts_if 填了 gmac 网卡 | 改填 xgmac 网卡（RDK S600 上为 eth1），见 [配置说明](#sync-verify-config) |
| create_camera_node failed, ret -65546 | sensor 库不支持 iemb 配置 | 处理方法见前置条件中的 libisx031std.so 说明，[前置条件](#sync-verify-prereq) |
| Trigger-vs-grid mean 偏十几 ms | LPWM offset 还是 sensor 配置里按 RDK S100 相位计算的值，或驱动未修复 | runtime.lpwm_offset_us 设为 11。确认 hobot_cim 已含修复（起流后 dmesg 无 diff time abnormal），见 [前置条件](#sync-verify-prereq) |
| 遮挡 sensor 时 camera delta 跟着变 | hobot_cim 驱动在 PHC 轴上把 trig_tv 报成了帧时间 | 使用含修复的 hobot_cim 驱动，见 [前置条件](#sync-verify-prereq) |

</DocScope>
