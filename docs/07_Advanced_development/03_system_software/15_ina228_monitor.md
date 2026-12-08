---
sidebar_position: 15
title: "INA228 电流/电压监测"
sidebar_versions: ">= 5.3.0"
description: "采集板卡 main、mcu 两路电源的电压与电流：Acore 侧一键采集并导出 xlsx，light sleep 下用 MCU 串口采集"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# INA228 电流/电压监测

## 概述

开发板板载两颗 INA228 电流/电压监测器。它们分别采集 main、mcu 两路电源的电压和电流。MCU1 负责采样，并把结果写入共享内存。Acore 侧的内核驱动读取共享内存，对外提供 sysfs 节点和 `/proc/ina228` 数据流。预装工具 `hobot-ina228` 在此之上完成一键采集、实时显示和 xlsx 导出。

Acore 进入 light sleep 后停止工作。这时可以在 MCU 调试串口执行 `ina228` 命令。MCU1 会继续采样并打印结果，用于测量休眠电流。

- **定位**：板级电压、电流采集工具，用于功耗评估和休眠电流测量。
- **适用读者**：需要测量板卡电压、电流或功耗的用户。Acore 侧采集使用预装工具，属于模式 1 直接使用。light sleep 采集需要操作 MCU 调试串口，适合模式 3 深度定制开发者。
- **前置条件**：
  - 已烧录 RDK OS V5.3.0 或更新版本，并以 root 用户登录板端。
  - 内核已启用 INA228 驱动，MCU1 固件包含 INA228 采样服务。驱动需要手动开启，方法见 [内核驱动配置](#内核驱动配置)。检查方法见 [检查运行环境](#检查运行环境)。
  - light sleep 采集需要能登录 MCU 调试串口。
- **与其他模块关系**：休眠模式的配置、进入和唤醒见 [低功耗模式调试指南](13_driver_lowpower.md)。MCU 调试串口见 [UART 使用指南](../11_mcu_development/04_mcu_uart.md)。MCU1 固件的编译与加载见 [MCU 快速入门指南](../11_mcu_development/01_basic_information.md#start_mcu1)。

## 工作原理

### 采集链路

```mermaid
flowchart LR
    S1["INA228<br/>main 通道"] -->|I2C| M["MCU1 采样任务"]
    S2["INA228<br/>mcu 通道"] -->|I2C| M
    M -->|写入| R[("共享内存<br/>环形缓冲")]
    R -->|读取| D["内核驱动<br/>hobot_ina228"]
    D --> F["/proc/ina228<br/>数据流"]
    D --> Y["sysfs 节点<br/>控制与实时值"]
    F --> T["hobot-ina228<br/>采集工具"]
    Y --> T
    T --> X[xlsx 文件]
    M -->|"light sleep 时"| P["MCU 调试串口<br/>ina228 命令打印"]
```

INA228 挂在 MCU1 的 I2C 总线上。MCU1 按设定的采样周期读取监测器，并把结果写入共享内存的环形缓冲。内核驱动 `hobot_ina228` 只访问共享内存，不直接访问器件。Acore 侧的启动、停止和采样率设置，也通过共享内存传给 MCU1。

环形缓冲可保存 72 条样本。采样期间需要持续读取，否则旧样本会被新样本覆盖。按标称周期计算，2ms 档写满缓冲需要 144ms。10ms 档需要 720ms，100ms 档需要 7.2s。`hobot-ina228` 在采集期间会自动读取数据流。

### 监测通道

| 通道 | 监测的电源 | 采集量 | 单位 |
|---|---|---|---|
| `main` | main 路电源 | 电压、电流 | mV、mA |
| `mcu` | mcu 路电源 | 电压、电流 | mV、mA |

<DocScope products="RDK S100">

S100 上有两颗 INA228，分别监测 DC 输入和 MCU 5V 电源。对应的采样电阻依次是 10mΩ 和 10mΩ。板上另有一颗 INA228，监测 Main 5V 电源，采样电阻 2mΩ。三颗器件挂在同一条 I2C 总线上。

</DocScope>

<DocScope products="RDK S600">

S600 的两颗 INA228 挂在 MCU1 的 I2C11 总线上。

</DocScope>

电流由采样电阻上的压降换算得到，换算结果与采样电阻的阻值绑定。板上采样电阻的实际阻值与固件标定不一致时，电流读数会成比例偏离。

<DocScope products="RDK S600">

S600 开发板的 main 路采样电阻是 2mΩ，mcu 路采样电阻是 100mΩ。固件标定时假定的阻值和对应的量程如下表。

| 采集入口 | main 路量程 | main 路采样电阻 | mcu 路采样电阻 |
|---|---|---|---|
| Acore 侧（`hobot-ina228`、sysfs） | ±25A | 2mΩ | 100mΩ |
| MCU 调试串口 `ina228 start` | ±409.6mA | 100mΩ（需硬件改装） | 100mΩ |

:::warning 注意
MCU 调试串口的 `ina228 start` 按 100mΩ 换算 main 路电流。main 路采样电阻为 2mΩ 的板卡执行该命令，电流读数会偏小约 50 倍。使用该入口前，必须先把 main 路采样电阻改为 100mΩ。
:::

</DocScope>

### 采样率档位

| 档位 | 采样周期 | ADC 单次转换时间 | 适用场景 |
|---|---|---|---|
| fast | 2ms | 50µs | 观察瞬态和纹波 |
| norm（默认） | 10ms | 280µs | 测量平均功耗 |
| slow | 100ms | 1052µs | 测量平均功耗，数据最平稳 |

三档的平均次数都是 1，区别只在转换时间。转换时间越长，等效的低通截止频率越低，读数越平稳。表中的采样周期是标称值。实际周期还要加上 I2C 读取耗时，略大于标称值。

### Acore 侧接口

内核驱动加载后，在 `/sys/bus/platform/devices/soc:ina228_shm/` 下提供以下节点。

| 节点 | 权限 | 说明 |
|---|---|---|
| `start` | 只写 | 写入档位名（`fast`、`norm`、`slow`），启动采样 |
| `stop` | 只写 | 写入任意值，停止采样 |
| `enable` | 读写 | 写 `1` 以默认档位启动采样，写 `0` 停止采样。读出 `1` 表示正在采样 |
| `rate` | 读写 | 采样运行中写入档位名，切换采样档位 |
| `status` | 只读 | 显示共享内存状态 |
| `main_voltage`、`main_current` | 只读 | main 路最新电压（mV）和电流（mA） |
| `mcu_voltage`、`mcu_current` | 只读 | mcu 路最新电压（mV）和电流（mA） |

采样未启动时，四个实时值节点读出 `N/A`。`status` 节点在 MCU1 固件未就绪时读出 `shm not ready (MCU not inited)`，就绪后每行格式如下。

```text
magic=0x31414e49 ver=1 cap=72 w=<n> r=<n> seq=<n> status=0x<n> drop=<n> cmd=<n>
```

`status` 字段的 bit0 为 1 表示正在采样，bit8 为 1 表示缓冲区发生过覆盖。`cmd` 字段非 0 表示有控制命令正在等待 MCU1 处理。写入控制命令后该字段一直非 0，说明 MCU1 没有处理该命令。

`/proc/ina228` 是采样数据流。每读一次，返回缓冲区中全部未读样本，每行一条，没有表头。每行有五列，含义如下表。

| 列 | 含义 | 单位 |
|---|---|---|
| 1 | 采样时间戳，MCU1 启动以来的毫秒数 | ms |
| 2 | main 路电压 | mV |
| 3 | main 路电流 | mA |
| 4 | mcu 路电压 | mV |
| 5 | mcu 路电流 | mA |

读取 `/proc/ina228` 会消费样本，同一时刻只能有一个读取者。`hobot-ina228` 采集期间会自动读取该数据流，这时不要再手工读取。

## Acore 侧采集

Acore 运行时，直接使用预装工具 `hobot-ina228` 采集。以下命令都在板端以 root 用户执行。

### 检查运行环境

采集前先确认驱动和 MCU1 固件已就绪。

```bash
lsmod | grep hobot_ina228
cat /sys/bus/platform/devices/soc:ina228_shm/status
```

第一条命令输出一行以 `hobot_ina228` 开头的信息，表示驱动已加载。第二条命令输出以 `magic=0x31414e49` 开头的状态行，表示 MCU1 固件已就绪。任何一项不符合时，参考 [常见问题](#常见问题) 排查。

### 一键采集并导出 xlsx

执行下面的命令，采集 10 秒后自动停止，并生成 xlsx 文件。

```bash
hobot-ina228 10
```

采集结束时输出 `OK: <样本数> samples` 和 `XLSX: <文件路径>`，表示采集成功。第二个参数指定采样周期，单位 ms，可取 `2`、`10` 或 `100`，默认 `10`。下面的命令以 2ms 周期采集 10 秒。

```bash
hobot-ina228 10 2
```

### 分步采集

需要边采集边查看数据时，用 `start` 启动采样，用 `stop` 结束并导出。采样期间，数据实时保存到 `/userdata/logs/` 目录。

```text
root@drobot:~# hobot-ina228 start
MCU: start via sysfs rate=10ms
live save: /userdata/logs/ina228_20260606_062103.csv

root@drobot:~# hobot-ina228 stop
MCU: stop via sysfs
OK: 194 samples
XLSX: /userdata/logs/ina228_20260606_062103.xlsx
```

### 实时查看采集数据

`watch` 只读取实时值节点，不会启动采样。需要先执行 `hobot-ina228 start`，再在另一个终端执行 `hobot-ina228 watch`。

```text
root@drobot:~# hobot-ina228 start
MCU: start via sysfs rate=10ms
live save: /userdata/logs/ina228_20260606_062242.csv

root@drobot:~# hobot-ina228 watch
INA228 live values (Ctrl+C to stop), poll interval 0.1s
time                    main_V(mV)   main_I(mA)   mcu_V(mV)    mcu_I(mA)
2026-06-06 06:22:47.637 23921        1257         23933        164
2026-06-06 06:22:47.743 23920        1203         23936        160
2026-06-06 06:22:47.850 23919        1188         23926        163
```

`watch` 的参数是刷新间隔，单位秒，默认 0.1。按 Ctrl+C 只结束 `watch` 的显示，采样仍在进行。测量结束后执行 `hobot-ina228 stop`，停止采样并生成 xlsx 文件。

### 通过 sysfs 采集

需要把采集集成到脚本里时，可以直接操作 sysfs 节点和 `/proc/ina228`。

```bash
cd /sys/bus/platform/devices/soc:ina228_shm
echo norm > start
cat main_voltage main_current mcu_voltage mcu_current
cat /proc/ina228
echo 1 > stop
```

四个实时值节点依次输出 main 路电压、main 路电流、mcu 路电压和 mcu 路电流。`cat /proc/ina228` 每执行一次，输出上次读取以来的全部样本。

## light sleep 下采集

Acore 进入 light sleep 后，`hobot-ina228` 和 sysfs 接口都不再可用。这时由 MCU1 独立采样，并把结果打印到 MCU 调试串口。数据只打印不保存，需要用串口终端记录日志。

:::note 注意
休眠采集只支持 light sleep。系统默认的休眠模式是 deep sleep，该模式下无法采集。
:::

### 切换休眠模式

在板端把休眠模式切换为 light sleep，并确认切换成功。

```bash
echo light > /sys/devices/platform/suspend-mode/suspend_mode/suspend_mode
cat /sys/devices/platform/suspend-mode/suspend_mode/current_suspend_mode
```

```text
light
```

### 进入休眠并启动采集

休眠前需要关闭占用的上层服务，否则可能无法正常休眠或唤醒。方法见 [低功耗模式调试指南](13_driver_lowpower.md#休眠唤醒回调)。

先让 Acore 进入休眠，再登录 MCU1 的串口 shell，执行下面的命令。

```bash
systemctl suspend
```

```text
ina228 start 10
```

`ina228 start` 的参数是采样周期，单位 ms，可取 `2`、`10` 或 `100`，默认 `10`。其他取值按 `10` 处理。

启动后，串口周期输出数据行。每行带 `[秒.微秒 核号]` 格式的日志前缀，下面只列出前缀之后的内容。

```text
t_ms=<时间戳> main_mV=<电压> main_mA=<电流> mcu_mV=<电压> mcu_mA=<电流>
```

`t_ms` 是采样时间戳，表示 MCU1 启动以来的毫秒数。`main_mV`、`main_mA` 是 main 路的电压和电流。`mcu_mV`、`mcu_mA` 是 mcu 路的电压和电流。电压单位 mV，电流单位 mA。串口上其他主要输出如下表。

| 串口输出 | 含义 |
|---|---|
| `ina228: start rate=<n>ms` | 采样已启动 |
| `ina228: sample fail, keep running` | 本次读取失败，采样继续 |
| `ina228: sample_end samples=<n> ...` | 采样已停止，并给出本次样本数 |

<DocScope products="RDK S600">

| 串口输出 | 含义 |
|---|---|
| `ina228: main range -> sleep/ADCRANGE1 (...)` | main 路已切换到 sleep 量程 |
| `ina228: already running in <sleep\|normal> range, stop first to switch` | 采样已在另一量程运行，需要先执行 `ina228 stop` |

</DocScope>

### 停止采集并唤醒

测量结束后，先停止采集，再唤醒 Acore。`ina228 stop` 在 MCU1 的串口 shell 中执行。

```text
ina228 stop
```

唤醒命令 `wakefromll` 由 MCU0 提供，执行方法见 [低功耗模式调试指南](13_driver_lowpower.md#执行唤醒)。

## 配置与工具

### hobot-ina228 命令

| 命令 | 说明 |
|---|---|
| `hobot-ina228 <秒> [2\|10\|100ms]` | 采集指定秒数后自动停止，并生成 xlsx 文件 |
| `hobot-ina228 start [2\|10\|100ms]` | 启动采样，并在后台实时保存数据 |
| `hobot-ina228 stop` | 停止采样，并生成 xlsx 文件 |
| `hobot-ina228 watch [间隔秒]` | 循环显示四个实时值，默认间隔 0.1 秒 |

采样周期参数的单位是 ms，只能取 `2`、`10` 或 `100`，默认 `10`。不带参数执行 `hobot-ina228` 时，只打印用法，不启动采集。

### 输出文件

采集结果保存在 `/userdata/logs/` 目录，文件名为 `ina228_<日期>_<时间>.xlsx`。可以通过环境变量 `INA228_CSV_DIR` 修改保存目录。xlsx 文件只有一个名为 `ina228` 的 sheet，各列如下表。

| 列名 | 含义 | 单位 |
|---|---|---|
| `timestamp_ms` | 采样时间戳，MCU1 启动以来的毫秒数 | ms |
| `main_V_mV` | main 路电压 | mV |
| `main_I_mA` | main 路电流 | mA |
| `mcu_V_mV` | mcu 路电压 | mV |
| `mcu_I_mA` | mcu 路电流 | mA |

工具先把数据实时写入 CSV 文件，结束时再转换成 xlsx 文件，并删除 CSV 文件。已有 CSV 文件时，可以用 `hobot-ina228-csv-to-xlsx.py` 转换。该脚本只依赖 Python 标准库。省略输出文件名时，输出文件与输入文件同目录、同主名，扩展名为 `.xlsx`。

```bash
hobot-ina228-csv-to-xlsx.py input.csv output.xlsx
```

### 内核驱动配置

INA228 驱动以内核模块 `hobot_ina228` 的形式发布，需要内核配置项 `CONFIG_HOBOT_INA228=m`。该配置项默认没有启用，使用前要手动打开。

在 SDK 的内核默认配置 `source/hobot-drivers/configs/drobot_<soc>_defconfig` 中加入下面一行，再重新编译内核并烧录。

```text
CONFIG_HOBOT_INA228=m
```

内核配置的修改方法见 [配置 U-Boot 和 Kernel 选项参数](../04_driver_development/01_uboot_kernel_config.md)。模块随镜像安装后，系统启动时通过 `/etc/modules` 自动加载。

### 代码路径

| 模块 | 源码路径 |
|---|---|
| 内核驱动 | `source/hobot-drivers/pwr_monitor/` |
| 采集工具 | `source/hobot-utils/debian/usr/bin/hobot-ina228` |
| MCU1 采样服务 | `Service/Board/Ina228/` |
| MCU1 串口命令 | `Service/Cmd_Utility/ina228_cmd/` |

## 注意事项

- **测量平均功耗用 10ms 或 100ms 档。** 2ms 档的转换时间只有 50µs，能捕捉到 DC-DC 的 burst 纹波。读数会出现负值和大幅波动，属于正常现象。
- **休眠采集只支持 light sleep。** deep sleep 下无法采集，测量前先确认休眠模式。
- **休眠数据不落盘。** MCU 调试串口打印的数据需要用串口终端记录，再离线处理。
- **Ctrl+C 不会停止 MCU1 采样。** 一键采集过程中按 Ctrl+C，只中断工具，MCU1 仍在采样。之后执行 `hobot-ina228 stop` 停止采样。已采集的数据保留在 CSV 文件中，不会自动生成 xlsx 文件。

<DocScope products="RDK S600">

- **两个采集入口不要同时使用。** MCU 调试串口采集使用 sleep 量程，Acore 侧采集使用 normal 量程。切换入口前，先停止当前采集。否则 MCU1 保持原来的量程，main 路电流读数会出错。

</DocScope>

## 常见问题

### 采集启动失败，提示 MCU firmware not ready

**现象**：执行 `hobot-ina228` 时输出 `ERR: start failed — MCU firmware not ready? (SHM not initialized)`。或者 `status` 节点读出 `shm not ready (MCU not inited)`。

**原因**：MCU1 固件没有初始化共享内存。常见情况是 MCU1 没有启动，或者 MCU1 固件不包含 INA228 采样服务。

**解决**：确认 MCU1 已启动。同时确认 MCU1 固件由包含 INA228 采样服务的代码包编译。MCU1 固件的编译与加载方法见 [MCU 快速入门指南](../11_mcu_development/01_basic_information.md#start_mcu1)。

### 找不到 sysfs 节点，提示 driver not loaded

**现象**：执行 `hobot-ina228 watch` 时输出 `ERR: no ina228 value sysfs (driver not loaded?)`。`lsmod | grep hobot_ina228` 没有输出，`/proc/ina228` 不存在。

**原因**：内核驱动 `hobot_ina228` 没有加载。内核配置项 `CONFIG_HOBOT_INA228` 默认不启用，编译内核时没有打开该项，镜像中就不会包含该模块。

**解决**：按 [内核驱动配置](#内核驱动配置) 启用 `CONFIG_HOBOT_INA228=m`，重新编译内核并安装。

### watch 显示 N/A

**现象**：`hobot-ina228 watch` 的四列数值都显示 `N/A`。

**原因**：采样没有启动。`watch` 只读取实时值节点，不会启动采样。

**解决**：先执行 `hobot-ina228 start`，再执行 `hobot-ina228 watch`。

### 休眠期间串口持续打印 sample fail

**现象**：light sleep 采集时，MCU 调试串口持续打印 `ina228: sample fail, keep running`。

**原因**：MCU1 读不到 INA228 器件。常见原因是 INA228 在休眠期间没有供电。

**解决**：唤醒后执行 `cat /sys/devices/platform/suspend-mode/suspend_mode/current_suspend_mode` 确认休眠模式。输出为 `deep` 时，按 [切换休眠模式](#切换休眠模式) 重新设置。输出为 `light` 时仍然出现，说明 INA228 的供电在休眠期间被关断。这时需要检查 MCU0 固件的休眠电源时序。

### 2ms 档偶发 sample fail

**现象**：2ms 档采集时，偶发少量 `ina228: sample fail, keep running`，之后自动恢复。

**原因**：2ms 档的 I2C 事务最密集，偶发读取失败。采样任务遇到失败后会继续运行。

**解决**：实测丢点率约为 0.017%，对统计结果影响很小。测量功耗时改用 10ms 或 100ms 档，可以避免这种情况。

<DocScope products="RDK S600">

### main 路电流读数偏小约 50 倍

**现象**：在 MCU 调试串口执行 `ina228 start` 后，main 路电流明显小于预期。

**原因**：`ina228 start` 按 main 路采样电阻为 100mΩ 换算电流。main 路采样电阻为 2mΩ 的板卡，读数会偏小约 50 倍。

**解决**：休眠电流测量需要先把 main 路采样电阻改为 100mΩ。main 路采样电阻为 2mΩ 的板卡，使用 Acore 侧采集。

</DocScope>

## 相关文档

- 前置：[低功耗模式调试指南](13_driver_lowpower.md)
- 关联：[UART 使用指南](../11_mcu_development/04_mcu_uart.md)
- 关联：[MCU 快速入门指南](../11_mcu_development/01_basic_information.md)
- 关联：[配置 U-Boot 和 Kernel 选项参数](../04_driver_development/01_uboot_kernel_config.md)
- 板端工具：`/usr/bin/hobot-ina228`、`/usr/bin/hobot-ina228-csv-to-xlsx.py`
