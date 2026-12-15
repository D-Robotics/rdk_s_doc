---
title: "调试串口"
sidebar_position: 16
description: "调试串口 USB Type-C 接线、串口工具配置与串口登录"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
import useBaseUrl from '@docusaurus/useBaseUrl';
```

# 调试串口

调试串口是系统无法启动时的**硬件级入口**——不依赖网络与系统是否正常，直接从板载调试串口看启动日志、进 U-Boot/恢复系统。网络登录不通时，串口是兜底手段。

**适用读者**：需要通过串口登录板卡，或在系统无法启动时进行恢复的开发者。

**前置条件**：一台 PC 与支持数据传输的 USB Type-C 数据线；PC 端已安装 CH340 驱动与串口工具。

**与其他模块关系**：登录账户见 [用户与权限管理](./14_user_permission.md)；启动日志的查看见 [系统日志查看](./15_system_log.md)。

## 硬件接线

两款开发板的调试串口均由板载 CH340 芯片转为 USB，通过 USB Type-C 口连接 PC，无需 TTL 串口线。

<DocScope products="RDK S100">

**RDK S100**

- 调试接口：USB Type-C（J16）
- 板载 2 颗 CH340，分别对应 Main 域与 MCU 域调试串口
- 连接器位置与参数：[RDK S100 硬件介绍 - Type-C (J16)](../01_Quick_start/01_hardware_introduction/01_rdk_s100.md#type-c-j16)

</DocScope>

<DocScope products="RDK S600">

**RDK S600**

- 调试接口：USB Type-C（J4）
- 板载 2 颗 CH340，分别对应 Main 域与 MCU 域调试串口
- 连接器位置与参数：[RDK S600 硬件介绍 - 闪连 烧录，Main&MCU 调试 (J4)](../01_Quick_start/01_hardware_introduction/02_rdk_s600.md#j4)

</DocScope>

### 连接 PC

用 USB Type-C 数据线连接板卡调试口与 PC。首次使用需安装 CH340 驱动（搜索 `CH340串口驱动` 下载安装），PC 会识别出 Main 域与 MCU 域两个 CH340 串口。

- **Main 域串口**：Linux 调试串口，输出 Linux 启动日志；系统启动后回车出现登录提示，可用于登录与调试系统。
- **MCU 域串口**：默认只输出 MCU 日志，**没有 Shell**；需要 Shell 时需烧录带 Shell 版本的 MCU 固件。典型用途是查看 MCU 日志、调试 MCU 固件。
- **如何区分**：两个串口的 COM 号先后顺序不固定，无法仅凭 COM 号判断；Windows 下在设备管理器中查看两个 CH340 串口，逐个打开看输出：出现 Linux 启动日志或登录提示的是 Main 域，输出 MCU 日志的是 MCU 域。Linux 下用 `ls /dev/ttyUSB*` 查看。
- **波特率**：Main 域与 MCU 域均为 921600（8N1、无流控）。

<img src={useBaseUrl('/img/placeholder.svg')} alt="图片待补" style={{ width: '70%', maxWidth: '520px', display: 'block', margin: '0 auto' }} />

> **图片占位**：Windows 设备管理器中显示的两个 CH340 串口（待补）

## PC 串口工具

装好 CH340 驱动后，用 `Putty`/`MobaXterm`/`minicom`/`SecureCRT` 连接 Main 域串口：

| 配置项 | 参数值 |
|---|---|
| 波特率（Baud rate） | 921600 |
| 数据位（Data bits） | 8 |
| 奇偶校验（Parity） | None |
| 停止位（Stop bits） | 1 |
| 流控（Flow Control） | 无 |

波特率 921600 可由板端内核命令行确认：`cat /proc/cmdline` 中 `console=ttyS0,921600n8`。

### Windows（MobaXterm）

新建 Serial 会话，选 PC 识别的 COM 口，按上表配置，连接后回车出登录提示，输入 `root`/`root`。

### macOS/Linux（minicom）

```bash
minicom -D /dev/ttyUSB0 -b 921600 -8
# 或 screen
screen /dev/ttyUSB0 921600
```

## 串口登录

连接并上电后，串口会输出启动日志（U-Boot → kernel → systemd）。系统启动后回车出登录提示，输入账户密码（见 [用户与权限管理](./14_user_permission.md)）。

## 进 U-Boot（系统无法启动时）

上电瞬间在串口按任意键（或空格）打断自动引导，进入 U-Boot 命令行，可查/改启动参数、恢复引导。U-Boot 参数配置见 [配置 U-Boot 和 Kernel 选项参数](../07_Advanced_development/04_driver_development/01_uboot_kernel_config.md)。

## 常见问题

- **串口无输出**：选错串口（板卡识别出 Main/MCU 两个串口，选 Main 域）；波特率不对（确认 921600）；CH340 驱动未装。
- **乱码**：波特率不对（确认 921600）；macOS 驱动残留，见 [macOS 驱动残留导致仍乱码](https://developer.d-robotics.cc/xburn_doc/troubleshooting/serial-driver)。
- **进不了 U-Boot**：上电后须立即按任意键打断自动引导，错过则重新上电重试。

## 验证

- 串口就绪：USB Type-C 连接后，PC 识别出 Main 与 MCU 两个串口（Windows 设备管理器；Linux 为 `ls /dev/ttyUSB*`）。
- 波特率：板端 `cat /proc/cmdline` 中 `console=ttyS0,921600n8` 确认波特率为 921600。
- 登录成功：minicom/screen 连接后回车出现登录提示，输入 `root`/`root` 能进入系统。
