---
sidebar_position: 7
title: "ADC 使用指南"
description: "ADC 使用指南"
---

# ADC 使用指南

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## 概述

本文介绍 MCU 侧 ADC 驱动的使用，包括硬件能力、标准/私有两套驱动的差异、软件架构、代码路径与使用示例。

- **定位**：帮助用户在 MCU 上进行 ADC 采样开发。
- **适用读者**：需要开发 ADC 采样功能的深度定制开发者。
- **前置条件**：了解 MCU 基本框架，参见 [MCU 快速入门指南](basic_information.md)。
- **与其他模块关系**：ADC 采样值与板卡识别相关，Sample 通过 ADC 通道读取 Board ID 与 DDR 类型；采样前需完成校准，见 [常见问题](#常见问题)。

## 硬件支持

<DocScope products="RDK S100">

| 特性项 | 取值 |
|---|---|
| ADC 硬件数量 | 1 个 |
| 可用外部通道 | 13 路 |
| 引脚名 | `ADC_IO[0]`、`ADC_IO[1]`、`ADC_IO[3]`~`ADC_IO[13]`（无 `ADC_IO[2]`） |
| 分辨率 | 12 bit |
| 电压测量范围 | 100 mV – 1700 mV |

</DocScope>
<DocScope products="RDK S600">

| 特性项 | 取值 |
|---|---|
| ADC 硬件数量 | 2 个（ADC0 / ADC1） |
| 可用外部通道 | 9 路 |
| 引脚名 | `ADC0_IO7`、`ADC1_IO0`~`ADC1_IO7` |
| 分辨率 | 12 bit |
| 电压测量范围 | 100 mV – 1700 mV |

:::note 注意
除上述 9 路外部通道外，另有 3 路板卡 ID 通道（`BOARD_ID4`~`BOARD_ID6`），用于识别底板类型与版本，不作为用户采样通道。
:::

</DocScope>

## 软件驱动

ADC 驱动采用分层设计：应用层可选择标准 ADC 驱动或私有 ADC 驱动，标准驱动经底层 LLD 或板级配置访问寄存器，私有驱动直接操作硬件寄存器。

```mermaid
flowchart LR
    App[应用层] --> Std["标准 ADC 驱动<br/>Adc.c"]
    App --> Priv["私有 ADC 驱动<br/>Adc_Private.c"]
    Std --> LLD["底层驱动<br/>Adc_Lld.c"]
    LLD --> Reg["寄存器<br/>Adc_Register.h"]
    Priv --> Reg
    Std --> Cfg["板级配置<br/>Adc_PBcfg / Adc_Cfg"]
```

代码中实际上存在着两套 ADC 驱动，区别如下

- 标准 ADC 驱动（Main ADC Driver）
    - 位于 McalCdd/Adc 目录下, 包含完整的 ADC 模块实现，文件包括 Adc.h、Adc.c、Adc_Lld.h、Adc_Lld.c 等
    - 提供完整的 ADC 功能

- 私有 ADC 驱动（Private ADC Driver）
    - 位于 McalCdd/Adc 目录下，包含 Adc_Private.h 和 Adc_Private.c
    - 提供特定于内部使用的简化接口

### 使用流程

- 标准 ADC 驱动的一般使用流程：
    ```c
    // 1. 初始化 ADC 模块
    Adc_Init(NULL_PTR);
    // 2. 设置结果缓冲区
    Adc_SetupResultBuffer(AdcGroup_0, dataBuffer);
    // 3. 启动转换
    Adc_StartGroupConversion(AdcGroup_0);
    // 4. 读取结果
    Adc_ReadGroup(AdcGroup_0, dataBuffer);
    // 5. 停止转换
    Adc_StopGroupConversion(AdcGroup_0);
    // 6. 反初始化
    Adc_DeInit();
    ```

- 私有 ADC 驱动使用流程：
    ```c
    // 1. 初始化ADC硬件
    Adc_Private_Init(0);
    // 2. 读取特定通道结果
    Adc_Private_ReadChannelResult(0, channel, &result);
    // 3. 反初始化
    Adc_Private_DeInit(0);
    ```

### 主要区别

| 特性         | 标准 ADC 驱动                              | 私有 ADC 驱动                          |
|--------------|----------------------------------------|-------------------------------------|
| 复杂度       | 完整的 ADC 驱动实现，功能丰富              | 简化的接口，功能有限         |
| 配置方式     | 使用完整的配置结构体（包括 Adc_GroupsCfg） | 直接操作硬件寄存器         |
| API 丰富度    | 提供完整的 ADC 功能 API                     | 只提供最基本的初始化和读取功能   |
| 中断支持     | 完整的中断和回调机制                     | 不使用中断                 |
| 转换模式     | 单次转换和多次转换                  | 仅支持单次转换                  |
| 触发模式     | 硬件触发和软件触发                  | 仅支持软件触发                  |
| 阈值检查     | 软件阈值检查和硬件阈值检查                    |  不支持阈值检查                   |
| 是否支持注入转换      | 支持注入转换和正常转换                 |  仅支持正常转换                  |
| 错误处理     | 完整的错误检测和报告机制                  | 简单的错误处理                  |



## 代码路径

```bash
# Driver source code:
McalCdd/Adc/inc/Adc.h                        # 公共 API 接口
McalCdd/Adc/inc/Adc_Lld.h                    # 底层硬件操作函数声明
McalCdd/Adc/inc/Adc_Private.h                # 私有结构、宏和函数声明
McalCdd/Adc/src/Adc.c                        # 公共 API 实现
McalCdd/Adc/src/Adc_Lld.c                    # 底层硬件操作实现，直接配置寄存器
McalCdd/Adc/src/Adc_Private.c                # 私有函数实现
McalCdd/Common/Register/inc/Adc_Register.h   # 寄存器地址与位域定义
Platform/Schm/SchM_Adc.h                     # 访问权限与资源保护

# Board configuration source code (gen_xxxx 见下方说明):
Config/McalCdd/gen_xxxx/Adc/inc/Adc_Cfg.h
Config/McalCdd/gen_xxxx/Adc/inc/Adc_PBcfg.h
Config/McalCdd/gen_xxxx/Adc/src/Adc_PBcfg.c
```

<DocScope products="RDK S100">
上述 `gen_xxxx` 为 `gen_s100_sip_B_mcu1`（MCU1 侧）或 `gen_s100_sip_B`（MCU0 侧）。
</DocScope>
<DocScope products="RDK S600">
上述 `gen_xxxx` 为 `gen_s600_md_mcu1`（MCU1 侧）或 `gen_s600_md`（MCU0 侧）。
</DocScope>

Sample 代码（S100 与 S600 共用同一份源码，编译时按目标平台宏 `S100_SIP_B_ADAPTATION` / `MATRIX6P_*_ADAPTATION` 区分平台行为）：

```bash
samples/Adc/src/Adc_Cmd.c                    # 单次采样，基于 Adc_Private 实现
samples/Adc/src/Adc_SoftTrigerContinuous.c  # 连续采样，基于标准驱动实现
```

## 应用 sample

两个平台共用同一份 sample 源码，命令形态与输出格式一致；实例数、通道数和转换组数量由板级配置（`Adc_Cfg.h` / `Adc_PBcfg.c`）决定，不需要在命令里区分平台。

- 单次采样 `Adc_Test`：基于私有 ADC 驱动（`Adc_Private`），每次读一个通道，读前初始化、读后反初始化。
- 连续采样 `Adc_TestNormal`：基于标准 ADC 驱动（`Adc.c`），启动后按转换组循环转换，通过轮询 `Adc_ReadGroup()` 读取结果。

### 单次采样 Adc_Test

#### 命令语法

```bash
Adc_Test                    # 扫描所有实例的所有通道
Adc_Test <instance> <channel>   # 读取指定实例的指定通道
```

| 参数 | 取值范围 | 说明 |
|---|---|---|
| `instance` | `0` ～ `实例数 - 1` | ADC 硬件实例编号。S100 只有 1 个实例，必须填 `0`；S600 有 2 个实例，填 `0` 或 `1` |
| `channel` | `0` ～ `通道数 - 1`，或 `15` | ADC 通道编号。S100 可用 `0` ～ `13`，S600 可用 `0` ～ `7`；`15` 为自检通道，两个平台通用 |

两个参数必须同时提供或同时省略。只提供一个参数、或参数超出取值范围时，命令打印用法提示并返回错误，不执行采样。

`instance` 与 `channel` 的上限由配置宏给出：实例数取 `ADC_MAX_COUNT`（`McalCdd/Common/Register/inc/Adc_Register.h`），通道数取 `ADC_CFGSET_GROUP_0_CHANNELS`（`Config/McalCdd/gen_xxxx/Adc/inc/Adc_Cfg.h`）。

#### 输出格式

每采一个通道输出一行：

```text
ADC[<instance>] channel[<channel>]: raw=<raw> mv=<mv>
```

`raw` 为 12 位转换原始值，`mv = raw * 1800 / 4095`，单位 mV。

S100 的 Channel 0 ～ 2 接扩展板的板卡识别电阻，这三个通道在采样行之后额外输出一行 4 位编码：

| 通道 | 编码含义 | 输出示例 |
|---|---|---|
| Channel 0 | 板卡 ID 高位 | `BoardIdMsb code=6` |
| Channel 1 | 板卡 ID 低位 | `BoardIdLsb code=10` |
| Channel 2 | DDR 类型 | `DdrType code=8` |

采样值落在编码表的空隙时输出 `code=255`。S600 没有这部分电路，不输出编码行。

#### 使用示例

<DocScope products="RDK S100">

扫描全部通道（1 个实例 × 14 通道）：

```bash
D-Robotics:/$ Adc_Test
[0521.273588 0]--------------Adc_PrivateApiTest start-----------
[0521.274154 0]ADC0x9
[0521.289699 0]ADC[0] channel[0]: raw=1115 mv=490
[0521.290302 0]BoardIdMsb code=6
[0521.290885 0]ADC[0] channel[1]: raw=2392 mv=1051
[0521.291658 0]BoardIdLsb code=10
[0521.292252 0]ADC[0] channel[2]: raw=1752 mv=770
[0521.293014 0]DdrType code=8
[0521.293576 0]ADC[0] channel[3]: raw=1717 mv=754
[0521.294531 0]ADC[0] channel[4]: raw=1102 mv=484
[0521.295486 0]ADC[0] channel[5]: raw=2086 mv=916
[0521.296440 0]ADC[0] channel[6]: raw=2138 mv=939
[0521.297395 0]ADC[0] channel[7]: raw=2031 mv=892
[0521.298350 0]ADC[0] channel[8]: raw=2138 mv=939
[0521.299305 0]ADC[0] channel[9]: raw=2148 mv=944
[0521.300260 0]ADC[0] channel[10]: raw=2121 mv=932
[0521.301225 0]ADC[0] channel[11]: raw=2159 mv=949
[0521.302191 0]ADC[0] channel[12]: raw=2038 mv=895
[0521.303157 0]ADC[0] channel[13]: raw=2139 mv=940
[0521.304112 0]PASS.
[0521.304351 0]--------------Adc_PrivateApiTest end!-----------
```

读取自检通道：

```bash
D-Robotics:/$ Adc_Test 0 15
[0521.273588 0]--------------Adc_PrivateApiTest start-----------
[0521.274154 0]ADC[0] channel[15]: raw=0 mv=0
[0521.274351 0]PASS.
[0521.274500 0]--------------Adc_PrivateApiTest end!-----------
```

</DocScope>
<DocScope products="RDK S600">

扫描全部通道（2 个实例 × 8 通道）：

```bash
D-Robotics:/$ Adc_Test
[085232.675058 0]--------------Adc_PrivateApiTest start-----------
[085232.675300 0]ADC[0] channel[0]: raw=2478 mv=1089
[085232.675500 0]ADC[0] channel[1]: raw=590 mv=259
[085232.675700 0]ADC[0] channel[2]: raw=1046 mv=459
[085232.675900 0]ADC[0] channel[3]: raw=776 mv=341
[085232.676100 0]ADC[0] channel[4]: raw=796 mv=349
[085232.676300 0]ADC[0] channel[5]: raw=818 mv=359
[085232.676500 0]ADC[0] channel[6]: raw=796 mv=349
[085232.676700 0]ADC[0] channel[7]: raw=801 mv=352
[085232.676900 0]ADC[1] channel[0]: raw=1789 mv=786
[085232.677100 0]ADC[1] channel[1]: raw=1779 mv=781
[085232.677300 0]ADC[1] channel[2]: raw=1768 mv=777
[085232.677500 0]ADC[1] channel[3]: raw=1758 mv=772
[085232.677700 0]ADC[1] channel[4]: raw=1751 mv=769
[085232.677900 0]ADC[1] channel[5]: raw=1745 mv=767
[085232.678100 0]ADC[1] channel[6]: raw=1740 mv=764
[085232.678300 0]ADC[1] channel[7]: raw=1735 mv=762
[085232.678500 0]PASS.
[085232.678700 0]--------------Adc_PrivateApiTest end!-----------
```

读取单个通道：

```bash
D-Robotics:/$ Adc_Test 1 7
[085232.675058 0]--------------Adc_PrivateApiTest start-----------
[085232.675258 0]ADC[1] channel[7]: raw=1735 mv=762
[085232.675458 0]PASS.
[085232.675608 0]--------------Adc_PrivateApiTest end!-----------
```

</DocScope>

参数非法时的输出（两平台一致，下面以 S600 传了不存在的实例 2 为例）：

```bash
D-Robotics:/$ Adc_Test 2 0
[085232.675058 0]--------------Adc_PrivateApiTest start-----------
[085232.675158 0]ERROR: invalid instance 2 or channel 0 (instance < 2, channel < 8 or == 15)
[085232.675258 0]FAIL.
[085232.675358 0]--------------Adc_PrivateApiTest end!-----------

D-Robotics:/$ Adc_Test 1
[085232.675058 0]--------------Adc_PrivateApiTest start-----------
[085232.675158 0]Usage: Adc_Test <instance> <channel>
[085232.675258 0]       instance: 0 ~ 1
[085232.675358 0]       channel : 0 ~ 7, or 15 for self-test channel
[085232.675458 0]       Adc_Test                  scan all channels of all instances
[085232.675558 0]--------------Adc_PrivateApiTest end!-----------
```

### 连续采样 Adc_TestNormal

#### 命令语法

```bash
Adc_TestNormal             # 启动 → 读一次 → 停止，完整流程
Adc_TestNormal start       # 启动所有转换组的连续转换
Adc_TestNormal read        # 读取所有转换组的当前结果（需先 start）
Adc_TestNormal stop        # 停止转换并反初始化（需先 start）
```

`start` 之后可以反复执行 `read`，每次 `read` 等待当前轮转换结束后取走全部通道的结果。未 `start` 就执行 `read` 或 `stop`、重复 `start`、或传入未知参数时，命令打印用法提示并返回错误。

转换组和通道集合由板级配置决定，命令不接受通道参数：

| 平台 | 转换组数 | 每组通道 | 配置文件 |
|---|---|---|---|
| S100 | 1（`AdcGroup_0`，ADC0） | Channel 0 ～ 13 | `Config/McalCdd/gen_s100_sip_B_mcu1/Adc/src/Adc_PBcfg.c` |
| S600 | 2（`AdcGroup_0` 对应 ADC0，`AdcGroup_1` 对应 ADC1） | Channel 0 ～ 7 | `Config/McalCdd/gen_s600_md_mcu1/Adc/src/Adc_PBcfg.c` |

#### 关键配置

连续采样需要 `Adc_GroupsCfg[]` 中转换组的 `Mode` 配置为连续转换（S100 为 `ADC_CONV_MODE_CONTINUOUS`，S600 为 `ADC_CONV_MODE_ONESHOT`，后者在无中断模式下每读一次由驱动自动重启一轮转换，效果等同连续）。`AdcWithoutInterrupt` 保持 `STD_ON`。

:::note 注意
`read` 只通过轮询 `Adc_ReadGroup()` 取数，不依赖中断。当前 S100 与 S600 的 MCU1 固件均未接入 ADC 正常转换完成中断（`ADC_UNIT_x_NORMAL_ISR_USED` 未定义，向量表无对应条目），因此不存在中断通知式的读取路径。
:::

<DocScope products="RDK S100">
S100 的板级配置（`Config/McalCdd/gen_s100_sip_B_mcu1/Adc/src/Adc_PBcfg.c`）中 `Adc_GroupsCfg[0]` 的关键字段：

```c
static const Adc_GroupCfg Adc_GroupsCfg[] =
{
    {
        0U, /* GroupId */
        (uint8)0, /* UnitId */
        ADC_ACCESS_MODE_SINGLE, /* AccessMode */
        ADC_CONV_MODE_CONTINUOUS, /* Mode */
        ADC_NORMAL_CONV, /* Type */
        ADC_TRIGG_SRC_SW, /* TriggerSource */
        Adc_TestNormal_Notification_0, /* Notification，由 sample 提供，当前不会被调用 */
        // ...
        (uint8)(STD_ON), /* AdcWithoutInterrupt */
        { { 0x3FFFU } }, /* AssignedChannelMask */
    }
};
```
</DocScope>
<DocScope products="RDK S600">
S600 的板级配置（`Config/McalCdd/gen_s600_md_mcu1/Adc/src/Adc_PBcfg.c`）中两个转换组的 `Mode` 均为单次，由驱动在每次读取后重启：

```c
static const Adc_GroupCfg Adc_GroupsCfg[] =
{
    {
        0U, /* GroupId */
        (uint8)0, /* UnitId */
        ADC_ACCESS_MODE_SINGLE, /* AccessMode */
        ADC_CONV_MODE_ONESHOT, /* Mode */
        ADC_NORMAL_CONV, /* Type */
        ADC_TRIGG_SRC_SW, /* TriggerSource */
        // ...
        (uint8)(STD_ON), /* AdcWithoutInterrupt */
        { { 0xFFU } }, /* AssignedChannelMask */
    },
    {
        1U, /* GroupId */
        (uint8)1, /* UnitId */
        // ...
    }
};
```
</DocScope>

#### 使用示例

step1：启动连续采集

<DocScope products="RDK S100">

```bash
D-Robotics:/$ Adc_TestNormal start
[0549.078616 0]Adc test running...
```
</DocScope>
<DocScope products="RDK S600">

```bash
D-Robotics:/$ Adc_TestNormal start
[085362.080136 0]AdcBank8Value:0x4088858e, AdcBank9Value:0x81880404
[085362.080198 0]Adc0EnableFlag:0x1, Adc1EnableFlag:0x1
[085362.080816 0]Adc0 CTRL_TOP_CTRL1:0x8
[085362.097187 0]AdcBank8Value:0x4088858e, AdcBank9Value:0x81880404
[085362.097249 0]Adc0EnableFlag:0x1, Adc1EnableFlag:0x1
[085362.097867 0]Adc1 CTRL_TOP_CTRL1:0x8
[085362.120057 0]Adc test running...
```

启动时会打印两个 ADC 的 eFuse 校准信息（`AdcBank8Value`/`AdcBank9Value` 为校准源数据，`Adc0/Adc1 CTRL_TOP_CTRL1` 为写入寄存器的校准值）。
</DocScope>

step2：读取采集结果

`read` 的输出格式与 `Adc_Test` 一致，外层用 `#` 和 `=` 分隔线包住。不带参数执行 `Adc_TestNormal` 时也会走一遍相同的读取流程。

<DocScope products="RDK S100">

```bash
D-Robotics:/$ Adc_TestNormal read
[0913.626802 0]##############################
[0913.627303 0]ADC[0] channel[0]: raw=1089 mv=478
[0913.627835 0]ADC[0] channel[1]: raw=2332 mv=1025
[0913.628377 0]ADC[0] channel[2]: raw=1720 mv=756
[0913.628937 0]ADC[0] channel[3]: raw=1689 mv=742
[0913.629440 0]ADC[0] channel[4]: raw=1087 mv=477
[0913.629994 0]ADC[0] channel[5]: raw=1114 mv=489
[0913.630540 0]ADC[0] channel[6]: raw=1138 mv=500
[0913.631086 0]ADC[0] channel[7]: raw=1161 mv=510
[0913.631632 0]ADC[0] channel[8]: raw=1178 mv=517
[0913.632178 0]ADC[0] channel[9]: raw=1195 mv=525
[0913.632724 0]ADC[0] channel[10]: raw=1213 mv=533
[0913.633270 0]ADC[0] channel[11]: raw=1229 mv=540
[0913.633816 0]ADC[0] channel[12]: raw=1240 mv=545
[0913.634362 0]ADC[0] channel[13]: raw=1253 mv=550
[0913.634802 0]==============================
```
</DocScope>
<DocScope products="RDK S600">

```bash
D-Robotics:/$ Adc_TestNormal read
[085382.593168 0]##############################
[085382.593240 0]ADC[0] channel[0]: raw=1264 mv=555
[085382.593440 0]ADC[0] channel[1]: raw=788 mv=346
[085382.593640 0]ADC[0] channel[2]: raw=817 mv=359
[085382.593840 0]ADC[0] channel[3]: raw=776 mv=341
[085382.594040 0]ADC[0] channel[4]: raw=796 mv=349
[085382.594240 0]ADC[0] channel[5]: raw=818 mv=359
[085382.594440 0]ADC[0] channel[6]: raw=796 mv=349
[085382.594640 0]ADC[0] channel[7]: raw=801 mv=352
[085382.594840 0]ADC[1] channel[0]: raw=1789 mv=786
[085382.595040 0]ADC[1] channel[1]: raw=1779 mv=781
[085382.595240 0]ADC[1] channel[2]: raw=1768 mv=777
[085382.595440 0]ADC[1] channel[3]: raw=1758 mv=772
[085382.595640 0]ADC[1] channel[4]: raw=1751 mv=769
[085382.595840 0]ADC[1] channel[5]: raw=1745 mv=767
[085382.596040 0]ADC[1] channel[6]: raw=1740 mv=764
[085382.596240 0]ADC[1] channel[7]: raw=1735 mv=762
[085382.596440 0]==============================
```
</DocScope>

step3：停止连续采集

```bash
D-Robotics:/$ Adc_TestNormal stop
[085396.352902 0]Adc test exit.
```

stop 之后再执行 `read`：

```bash
D-Robotics:/$ Adc_TestNormal read
[085396.352902 0]Error: Adc is not running!
[085396.353002 0]Usage: Adc_TestNormal                 start, read once, stop
[085396.353102 0]       Adc_TestNormal start           start continuous conversion
[085396.353202 0]       Adc_TestNormal read            read all groups (polling)
[085396.353302 0]       Adc_TestNormal stop            stop and de-init
```

## 应用程序接口

### Adc_Init

**【函数原型】**

`void Adc_Init(const Adc_ConfigType * ConfigPtr)`

**【功能描述】**

初始化 ADC 硬件单元与驱动，配置转换组、通道与结果缓冲区。在其他接口调用前必须执行。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `ConfigPtr` | `const Adc_ConfigType *` | 是 | `NULL_PTR` | 配置集指针。基于预编译配置（`ADC_PRECOMPILE_SUPPORT = STD_ON`）时须传入 `NULL_PTR`，传入非空指针会返回参数错误 |

**【返回值】**

无

---

### Adc_DeInit

**【函数原型】**

`void Adc_DeInit(void)`

**【功能描述】**

将 ADC 硬件单元恢复到上电复位状态。

**【参数】**

无

**【返回值】**

无

---

### Adc_SetupResultBuffer

**【函数原型】**

`Std_ReturnType Adc_SetupResultBuffer(Adc_GroupType Group, Adc_ValueGroupType * const DataBufferPtr)`

**【功能描述】**

为指定转换组绑定结果缓冲区地址，转换结果将写入该缓冲区。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号，可用组见 [ADC 实例与通道](#adc-实例与通道) |
| `DataBufferPtr` | `Adc_ValueGroupType * const` | 是 | — | 结果缓冲区地址 |

**【返回值】**

| 返回值 | 说明 |
|---|---|
| `E_OK` | 缓冲区指针设置成功 |
| `E_NOT_OK` | 设置失败或发生开发错误 |

---

### Adc_StartGroupConversion

**【函数原型】**

`void Adc_StartGroupConversion(Adc_GroupType Group)`

**【功能描述】**

启动指定转换组中所有通道的转换。若同一 ADC 模块上已有同类型转换组正在运行，启动失败并上报 `ADC_E_BUSY`。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号，可用组见 [ADC 实例与通道](#adc-实例与通道) |

**【返回值】**

无

---

### Adc_StopGroupConversion

**【函数原型】**

`void Adc_StopGroupConversion(Adc_GroupType Group)`

**【功能描述】**

停止指定转换组中所有通道的转换。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号，可用组见 [ADC 实例与通道](#adc-实例与通道) |

**【返回值】**

无

---

### Adc_ReadGroup

**【函数原型】**

`Std_ReturnType Adc_ReadGroup(Adc_GroupType Group, Adc_ValueGroupType * DataBufferPtr)`

**【功能描述】**

读取指定转换组最近一次完成的转换结果，按通道号升序写入结果缓冲区。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号，可用组见 [ADC 实例与通道](#adc-实例与通道) |
| `DataBufferPtr` | `Adc_ValueGroupType *` | 是 | — | 结果缓冲区地址 |

**【返回值】**

| 返回值 | 说明 |
|---|---|
| `E_OK` | 结果可用并已写入缓冲区 |
| `E_NOT_OK` | 无可用结果或发生开发错误 |

---

<DocScope products="RDK S100">

### Adc_EnableHardwareTrigger

**【函数原型】**

`void Adc_EnableHardwareTrigger(Adc_GroupType Group)`

**【功能描述】**

使能指定转换组的硬件触发。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号 |

**【返回值】**

无

---

### Adc_DisableHardwareTrigger

**【函数原型】**

`void Adc_DisableHardwareTrigger(Adc_GroupType Group)`

**【功能描述】**

关闭指定转换组的硬件触发。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号 |

**【返回值】**

无

---

</DocScope>

### Adc_EnableGroupNotification

**【函数原型】**

`void Adc_EnableGroupNotification(Adc_GroupType Group)`

**【功能描述】**

使能指定转换组的转换完成通知机制。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号，可用组见 [ADC 实例与通道](#adc-实例与通道) |

**【返回值】**

无

---

### Adc_DisableGroupNotification

**【函数原型】**

`void Adc_DisableGroupNotification(Adc_GroupType Group)`

**【功能描述】**

关闭指定转换组的转换完成通知机制。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号，可用组见 [ADC 实例与通道](#adc-实例与通道) |

**【返回值】**

无

---

### Adc_GetGroupStatus

**【函数原型】**

`Adc_StatusType Adc_GetGroupStatus(Adc_GroupType Group)`

**【功能描述】**

返回指定转换组的当前转换状态。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号，可用组见 [ADC 实例与通道](#adc-实例与通道) |

**【返回值】**

| 返回值 | 说明 |
|---|---|
| `ADC_IDLE` | 转换组空闲 |
| `ADC_BUSY` | 转换进行中 |
| `ADC_COMPLETED` | 转换已完成 |
| `ADC_STREAM_COMPLETED` | 流模式转换已完成 |

---

### Adc_GetStreamLastPointer

**【函数原型】**

`Adc_StreamNumSampleType Adc_GetStreamLastPointer(Adc_GroupType Group, Adc_ValueGroupType ** PtrToSamplePtr)`

**【功能描述】**

返回结果缓冲区中每个通道的有效样本数，并通过出参给出指向缓冲区中最近一轮转换结果的指针。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Group` | `Adc_GroupType` | 是 | `AdcGroup_0` | 转换组编号，可用组见 [ADC 实例与通道](#adc-实例与通道) |
| `PtrToSamplePtr` | `Adc_ValueGroupType **` | 是 | — | 输出参数，返回结果缓冲区指针 |

**【返回值】**

每个通道的有效样本数；出错时返回 0。

---

### Adc_GetVersionInfo

**【函数原型】**

`void Adc_GetVersionInfo(Std_VersionInfoType * versioninfo)`

**【功能描述】**

获取 ADC 模块的版本信息。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `versioninfo` | `Std_VersionInfoType *` | 是 | — | 输出参数，返回模块版本信息 |

**【返回值】**

无

---

### Adc_SetPowerState

**【函数原型】**

`Std_ReturnType Adc_SetPowerState(Adc_PowerStateRequestResultType * Result)`

**【功能描述】**

使 ADC 模块进入已准备好的电源状态。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `Result` | `Adc_PowerStateRequestResultType *` | 是 | — | 输出参数，返回电源状态切换结果 |

**【返回值】**

| 返回值 | 说明 |
|---|---|
| `E_OK` | 电源状态已切换 |
| `E_NOT_OK` | 请求被拒绝 |

---

### Adc_GetCurrentPowerState

**【函数原型】**

`Std_ReturnType Adc_GetCurrentPowerState(Adc_PowerStateType * CurrentPowerState, Adc_PowerStateRequestResultType * Result)`

**【功能描述】**

获取 ADC 硬件单元当前的电源状态。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `CurrentPowerState` | `Adc_PowerStateType *` | 是 | — | 输出参数，返回当前电源状态 |
| `Result` | `Adc_PowerStateRequestResultType *` | 是 | — | 输出参数，返回查询结果 |

**【返回值】**

| 返回值 | 说明 |
|---|---|
| `E_OK` | 读取成功 |
| `E_NOT_OK` | 服务被拒绝 |

---

### Adc_GetTargetPowerState

**【函数原型】**

`Std_ReturnType Adc_GetTargetPowerState(Adc_PowerStateType * TargetPowerState, Adc_PowerStateRequestResultType * Result)`

**【功能描述】**

获取 ADC 硬件单元的目标电源状态。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `TargetPowerState` | `Adc_PowerStateType *` | 是 | — | 输出参数，返回目标电源状态 |
| `Result` | `Adc_PowerStateRequestResultType *` | 是 | — | 输出参数，返回查询结果 |

**【返回值】**

| 返回值 | 说明 |
|---|---|
| `E_OK` | 读取成功 |
| `E_NOT_OK` | 服务被拒绝 |

---

### Adc_PreparePowerState

**【函数原型】**

`Std_ReturnType Adc_PreparePowerState(Adc_PowerStateType PowerState, Adc_PowerStateRequestResultType * Result)`

**【功能描述】**

为 ADC 模块进入指定电源状态做准备。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `PowerState` | `Adc_PowerStateType` | 是 | — | 目标电源状态 |
| `Result` | `Adc_PowerStateRequestResultType *` | 是 | — | 输出参数，返回准备结果 |

**【返回值】**

| 返回值 | 说明 |
|---|---|
| `E_OK` | 准备成功 |
| `E_NOT_OK` | 服务被拒绝 |

---

### Adc_EnableWdgNotification

**【函数原型】**

`void Adc_EnableWdgNotification(Adc_ChannelType ChannelId, uint8 Instance)`

**【功能描述】**

使能已配置看门狗功能的通道通知。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `ChannelId` | `Adc_ChannelType` | 是 | — | ADC 通道编号 |
| `Instance` | `uint8` | 是 | `0` | ADC 实例编号，取值见 [ADC 实例与通道](#adc-实例与通道) |

**【返回值】**

无

---

### Adc_DisableWdgNotification

**【函数原型】**

`void Adc_DisableWdgNotification(Adc_ChannelType ChannelId, uint8 Instance)`

**【功能描述】**

关闭已配置看门狗功能的通道通知。

**【参数】**

| 参数 | 类型 | 必选 | 默认 | 说明 |
|---|---|---|---|---|
| `ChannelId` | `Adc_ChannelType` | 是 | — | ADC 通道编号 |
| `Instance` | `uint8` | 是 | `0` | ADC 实例编号，取值见 [ADC 实例与通道](#adc-实例与通道) |

**【返回值】**

无

---

### ADC 实例与通道

<DocScope products="RDK S100">
| 项 | 取值 |
|---|---|
| ADC 实例数 | 1（`Instance` 取 0） |
| 可用通道 | Channel 0-13 |
| 自检通道 | Channel 15 |
| 转换组 | 1 个（`AdcGroup_0`） |
</DocScope>
<DocScope products="RDK S600">
| 项 | 取值 |
|---|---|
| ADC 实例数 | 2（`Instance` 取 0、1） |
| 可用通道 | 每实例 Channel 0-7 |
| 自检通道 | Channel 15 |
| 转换组 | 2 个（`AdcGroup_0`、`AdcGroup_1`） |
</DocScope>


## 调试

- **采样验证**：运行 `Adc_Test` 扫描所有通道（或 `Adc_Test [instance] [ch_num]` 采样指定通道），核对输出的原始值与毫伏（mv）值是否符合预期。
- **连续采样验证**：运行 `Adc_TestNormal start` 启动连续采样，用 `Adc_TestNormal read` 读取结果，用 `Adc_TestNormal stop` 停止。
- **配置核对**：核对 `Adc_GroupsCfg` 中的 `AdcWithoutInterrupt` 字段是否按需求配置。

## 常见问题

### 启动转换组返回失败

**原因**：同一 ADC 模块上已有组正在转换，且待启动组与当前组转换类型相同时，接口返回 `E_NOT_OK` 并上报 `ADC_E_BUSY`。

**解决**：
- 等待当前组转换结束后再启动。

<DocScope products="RDK S100">
- 或将待启动组改为另一种转换类型。S100 支持正常转换与注入转换，两者可以并发。
</DocScope>
<DocScope products="RDK S600">
- S600 只启用正常转换（`ADC_SOFTWARE_INJECTED_CONVERSIONS_USED = STD_OFF`），无法通过改变转换类型规避，需等待当前组结束。
</DocScope>

### 采样值偏差较大

**原因**：ADC 上电时会从 eFuse 读取偏差值做校准；若芯片未烧录校准数据，或工作温度相对校准点变化较大，采样值会出现偏差。

**解决**：调用 `Adc_Private_Calibrate` 或 `Adc_Calibrate` 重新执行校准后再采样。

<DocScope products="RDK S100">

### `Adc_TestNormal read` 反复打印 Wait for notification

现象：执行 `Adc_TestNormal read` 后反复打印 `Wait for notification`，直至超时。

```text
D-Robotics:/$ Adc_TestNormal read
[0560.114004 0]Wait for notification
[0561.114489 0]Wait for notification
[0562.114988 0]Wait for notification
[0563.115488 0]Wait for notification
[0564.115988 0]Wait for notification
```

**原因**：`read` 不带参数时默认走中断通知方式（`AdcIrq = Adc_WithIrq`），会等待转换完成通知（notification）。而 `Adc_GroupsCfg` 中 `AdcWithoutInterrupt` 默认配置为 `STD_ON`（非中断方式），转换完成回调不会被调用，`read` 就一直等待到超时。

**解决**：使用中断通知方式读取时，需将 `AdcWithoutInterrupt` 改为 `STD_OFF`，并确认 ADC `SAMPLE_DONE` 中断已使能、已注册，重新编译烧录后再执行 `Adc_TestNormal read` 或 `Adc_TestNormal read irq`。

若不便重新编译固件，可改用非中断方式读取：`Adc_TestNormal read noirq`。

</DocScope>

<!-- TODO(Sx): 待板端复核，补充实测问题素材 -->
