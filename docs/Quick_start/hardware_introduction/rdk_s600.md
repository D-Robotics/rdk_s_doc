---
sidebar_position: 3
title: "开发者套件简介（RDK S600）"
description: 开发者套件简介（RDK S600）
sidebar_label: "开发者套件简介"
sidebar_products: RDK S600
slug: /01_Quick_start/01_hardware_introduction/02_rdk_s600/01_rdk_s600_kit
---

# 开发者套件简介

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/RDK_S600_Kit_Axonometric%20Front%20Right%2045.png" alt="RDK S600 开发者套件主板概览" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

<div className="sales-channels-section">

## 官方售卖渠道

<div className="sales-channels">
  <div className="sales-channels__grid">
    <a
      className="sales-channel-card"
      href="https://detail.tmall.com/item.htm?id=1057511704745"
      target="_blank"
      rel="noopener noreferrer">
      <div className="sales-channel-card__logo-wrap">
        <img
          src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/yhm_logo.5cf99f9.png"
          alt="渠道一"
          className="sales-channel-card__logo"
         style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
      </div>
      <span className="sales-channel-card__name">亚博智能</span>
      <span className="sales-channel-card__action">立即购买</span>
    </a>
    <a
      className="sales-channel-card"
      href="https://www.waveshare.net/shop/RDK-S600-32G.htm"
      target="_blank"
      rel="noopener noreferrer">
      <div className="sales-channel-card__logo-wrap">
        <img
          src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/wxdz_logo.7123005.png"
          alt="渠道二"
          className="sales-channel-card__logo"
         style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
      </div>
      <span className="sales-channel-card__name">微雪电子</span>
      <span className="sales-channel-card__action">立即购买</span>
    </a>
    <a
      className="sales-channel-card"
      href="https://detail.tmall.com/item.htm?id=1056055970095"
      target="_blank"
      rel="noopener noreferrer">
      <div className="sales-channel-card__logo-wrap">
        <img
          src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/jpdz_logo.6a4f872.png"
          alt="渠道三"
          className="sales-channel-card__logo"
         style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
      </div>
      <span className="sales-channel-card__name">隽鹏电子</span>
      <span className="sales-channel-card__action">立即购买</span>
    </a>
  </div>
</div>
</div>

:::warning 警告

1. RDK S600 使用外接电源，需满足相关地区的法规标准。
2. 本产品应在通风良好的环境中使用，在密闭空间使用时，需要做好散热措施。
3. 使用时，本产品应放置在稳固、平坦、不导电的表面上。
4. 将不兼容的设备与 RDK S600 连接时，导致设备损坏，将不支持维修。
5. 所有与本产品配套使用的外围设备均应符合使用国家的相关标准，并标明相应地确保满足安全和性能要求。 外围设备包括但不限于与 RDK S600 结合使用时的键盘、显示器和鼠标。
6. 与本产品一起使用的所有外围设备的电缆和连接器必须有足够的绝缘，以便相关的满足安全要求。

:::

:::warning 安全守则

为避免本产品发生故障或损坏，请遵守以下事项：

1. 运行时，请勿接触水或湿气，或放置在导电物体表面上，不要接触任何热源，以确保本品在正常环境温度下可靠运行。
2. 装配时，避免对印刷电路板和连接器造成机械或电气损坏。
3. 通电时，避免手触摸印刷电路板及设备边缘，减少静电放电损坏的风险。

:::

:::info 提示

对于有独立外部供电的外设，开发板需要先上电，然后外设再上电，若外设早于 S600 开发板先上电且对主板有电源倒灌的情景时，开发板可能会触发保护状态无法启动。

:::

## 产品介绍

D-Robotics RDK S600 系列开发者套件搭载 S600 智能计算平台，BPU 可提供高达 560 TOPS 的算力，是一款面向智能计算与机器人应用的开发板，接口丰富，独特的异构设计可以同时兼顾感知推理和实时运动控制的需求，减少控制系统的体积和复杂度。

### 主要功能

| 类别           | 规格                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **核心规格**   | • CPU：18x Arm® Cortex®-A78AE，2.0GHz<br />• MCU：6x Arm® Cortex®-R52+（1× DCLS，2× Split-Lock）<br />• BPU：4x BPU Nash 核，算力最高 560 TOPS                                                                                                                                                                                                                                            |
| **内存**       | • 32/64GB LPDDR5，256-bit，最高 6400MT/s                                                                                                                                                                                                                                                                                                                                                  |
| **存储**       | • 64/256GB UFS 3.1<br />• M.2 Key M 接口，用于接 NVMe SSD                                                                                                                                                                                                                                                                                                                                |
| **USB**        | • 6x USB 3.2 Gen 1x1 Type-A<br />• 1x USB 2.0 Type-C（用于烧录和调试）                                                                                                                                                                                                                                                                                                                    |
| **网络能力**   | • M.2 Key E 接口，用于接 Wi-Fi&BT 模组<br />• 2x 千兆 RJ45 网口<br />• 2x 万兆 RJ45 网口<br />• 1x 千兆 RJ45 网口（MCU 域）                                                                                                                                                                                                                                                               |
| **显示**       | • 1x HDMI                                                                                                                                                                                                                                                                                                                                                                             |
| **扩展**       | • 2x 相机扩展接口<br />• 1x MCU 接口扩展                                                                                                                                                                                                                                                                                                                                                 |
| **连接器**     | • 1x 2-pin RTC 电池连接器<br />• 1x 4-pin 风扇连接器<br />• 1x 12-pin 车规连接器<br />• 1x JTAG 调试连接器（用于 Main 域和 MCU 域）<br />• 1x 12-pin MCU 域 CAN（5 路）连接器<br />• 1x 10-pin Main 域 CAN（4 路）连接器<br />• 1x 10-pin MCU 域 UART（2 路）和 Main 域 UART（2 路）连接器<br />• 1x 14-pin PCM+I2C 连接器<br />• 2x 22-pin MIPI 连接器 |
| **电源**       | • 12-28V<br />• 4-pin 连接器                                                                                                                                                                                                                                                                                                                                                              |
| **尺寸**       | • 140mm x 123mm x 78mm                                                                                                                                                                                                                                                                                                                                                                   |

### 型号说明

| 产品名称     | 型号        | 内存        | 存储      | 备注     |
| ------------ | ----------- | ----------- | --------- | -------- |
| RDK S600 32G | KS6X032064C | 32GB LPDDR5 | 64GB UFS  | 正式型号 |
| RDK S600 64G | KS6X064256C | 64GB LPDDR5 | 256GB UFS | 正式型号 |

### 拓扑图

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_s600_architecture_diagram.png" alt="RDK S600系统架构拓扑图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### 接口图

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/rdk_s600_v1p0_main__20260928.png" alt="RDK S600主板接口图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

| 序号 | 硬件编号 | 功能 |
| :--- | :------- | :--- |
| 1 | J10 | HDMI 接口 |
| 2 | U44 | 2x 1GbE |
| 3 | U45 | 2x 10GbE |
| 4 | U80 | 1x 1Gbe (MCU) |
| 5 | J9 | USB 3.0 Type-A 接口 |
| 6 | J8 | USB 3.0 Type-A 接口 |
| 7 | J7 | USB 3.0 Type-A 接口 |
| 8 | K1 | RST 按键 |
| 9 | K2 | WAKE 按钮 |
| 10 | J18 | UART 接口（MAIN&MCU） |
| 11 | J19 | PCM+I2C 接口 |
| 12 | J17 | MAIN-CAN 接口 |
| 13 | J16 | MCU-CAN 接口 |
| 14 | J2 | 699-Pin B2B Connector |
| 15 | J22 | 主板功能接口 |
| 16 | J4 | 闪连(烧录，Main&MCU 调试) |
| 17 | J1 | 主板供电接口 |
| 18 | D59 | System 灯 |
| 19 | D60 | Power 灯 |
| 20 | D61 | Flash 灯 |
| 21 | J21 | 风扇接口 |
| 22 | SW3 | 电源开关 |
| 23 | J14 | 相机扩展接口 |
| 24 | J6 | M.2 Key M 接口 |
| 25 | J3 | JTAG 接口 (MCU&MAIN) |
| 26 | J5 | M.2 Key E 接口 |
| 27 | J12 | 相机扩展接口 |
| 28 | J20 | RTC 电池接口 |
| 29 | J13 | MIPI 相机接口 |
| 30 | J11 | MIPI 相机接口 |
| 31 | J15 | MCU 扩展接口 |
| 32 | SW6 | MCU-CAN 电阻选择 |
| 33 | SW7 | MAIN-CAN 电阻选择 |
| 34 | SW8 | BOOT |
| 35 | SW2 | 烧录开关 |

## 接口说明{#interface}

接口定义: <a href="https://archive.d-robotics.cc/downloads/hardware/rdk_s600/rdk_s600/D-Robotics_RDK_S600_Connector_Application_Note_V1P0-20260922.xlsx">D-Robotics_RDK_S600_Connector_Application_Note_V1P0.xlsx</a>（文件按硬件编号划分）


### HDMI 接口 (1)

RDK S600 开发者套件提供一路 HDMI 显示接口，最高支持 2k 60 帧的显示模式。开发者套件上电后会通过 HDMI 接口输出 Ubuntu 图形界面，配合特定的示例程序，同时还支持摄像头、视频流画面的预览显示功能。

### 2x 1GbE (2)

两路千兆以太网接口，兼容 1000BASE-T 和 100BASE-T 标准，支持自动协商速率切换。

| 位置 | 标识 | 功能说明                             | IP 配置方式                  | 默认 IP 地址   |
| ---- | ---- | ------------------------------------ | ---------------------------- | -------------- |
| 下   | eth0 | 通用以太网接口，需用户配置 IP 地址   | 外部 DHCP 分配或手动静态配置 | 无             |
| 上   | eth1 | 管理或专用通信接口，内置静态 IP 地址 | 固定静态 IP                  | 192.168.127.10 |

### 2x 10GbE (3)

此接口是 2 路万兆以太网接口。

### 1x 1GbE MCU (4)

此接口是 MCU 域千兆网口。


### USB 3.0 Type-A 接口 (5/6/7)

RDK S600 开发板提供了六路 PCIe 拓展出来的 USB 3.0 标准接口，可以满足 6 路 USB 外设同时接入使用，每一路 USB 3.0 接口均支持最大 5V/1A 的输出功率。

:::info 提示

- RDK S600 开发板提供的 USB 3.0 接口仅支持 Host 模式。
- 注意 [USB 2.0 Camera 接入能力限制](../../Demos/peripheral/camera/usb_camera.md#usb-2.0-note)。
  :::

### UART 接口 MAIN&MCU (10)

RDK S600 开发者套件包括一个 MAIN 域和 MCU 的 UART 接口，该接口采用 10-Pin 自锁连接器，具有 2 路 MCU 域和 2 路 MAIN 域的 UART 接口。UART 接口信号定义见 [接口说明](#interface)。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image_rdk_s600-J18-pin1.jpg" alt="RDK S600 UART 接口引脚示意图" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### PCM+I2C 接口 (11)

该接口采用 14-Pin 自锁连接器，具有 2 路 PCM 和 1 路 I2C 接口，用于接入音频相关功能子卡，PCM 音频接口信号定义见 [接口说明](#interface)。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image_rdk_s600-J19-pin1.jpg" alt="RDK S600 PCM+I2C 接口引脚示意图" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### MAIN-CAN 接口 (12)

RDK S600 开发者套件包括一个 MAIN 域的 CAN 总线接口，该接口采用 10-Pin 自锁连接器，具有 4 路 MAIN 域的 CAN 接口，其中 120Ω 电阻可以通过 SW7 开关控制是否接入，MAIN-CAN 接口信号定义见 [接口说明](#interface)。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image_rdk_s600-J17-pin1.jpg" alt="RDK S600 MAIN-CAN 接口引脚示意图" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### MCU-CAN 接口 (13)

RDK S600 开发者套件包括一个 MCU 域的 CAN 总线接口，该接口采用 12-Pin 自锁连接器，具有 5 路 MCU 域的 CAN 接口，其中 120Ω 电阻可以通过 SW6 开关控制是否接入。MCU-CAN 接口信号定义见 [接口说明](#interface)。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image_rdk_s600-J16-pin1.jpg" alt="RDK S600 MCU-CAN 接口引脚示意图" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### 699-Pin B2B Connector (14)

RDK S600 开发者套件提供一个 699-Pin 连接器，用于连接 RDK S600 核心板使用。

:::info 提示

如需使用 699-Pin B2B Connector，请提前联系 FAE，获取更详细资料。

:::

### 主板功能接口 (15)

RDK S600 开发者套件主板有一个 Automatic EXT CTRL Connector 12-Pin 连接器，主要作用如下：

- 将主板上的系统运行灯、电源指示灯拓展到主板外部，以便观察主板处于何种工作状态。
- 将烧录开关、休眠按键、复位按键、电源开关拓展到主板外部，便于整机装机后人工操作。

:::info 提示

1. 绿灯用于指示主板小系统是否完成上电，橙灯用于指示主板 Main 域系统是否正常运行。
2. Automatic EXT CTRL Connector 12-Pin 接口供电仅允许连接功能描述中涉及的电路，禁止连接大功耗负载。
3. 当系统处于 light sleep 和 deep sleep 模式时，VDD_AON_PERI_5V 和 DCIN_CONN 电源保持供电，VDD_PERI_3V3 电源关闭，外接子板时需预留短路保护电路，防止主板因外接子板短路导致供电异常。
4. VDD_AON_PERI_5V, DCIN_CONN，VDD_PERI_3V3 电源对外输出最大电流分别为 50mA，5mA，100mA。

:::

### 闪连 烧录，Main&MCU 调试 (16){#j4}

USB Type-C(J4) 仅用于烧录和调试使用，不是一个标准的全功能 USB Type-C 口，包含如下功能：

- 调试串口。硬件上通过 2 颗 `CH340` 芯片将核心模组 Main 域与 MCU 域的调试串口转换为 USB 接口，用户可使用该接口进行各种调试工作。用户第一次使用该接口时需要在电脑上安装 CH340 驱动，用户可搜索 `CH340串口驱动` 关键字进行下载、安装。PC 上识别出的两个 CH340 串口依次对应 Main 域与 MCU 域，COM 号先后顺序不固定，需在设备管理器中查看并逐个打开确认；MCU 域串口默认只输出日志、没有 Shell，需要 Shell 时需烧录带 Shell 版本的 MCU 固件。电脑串口工具的参数需按如下方式配置（Main 域与 MCU 域相同）：

  - 波特率（Baud rate）：921600
  - 数据位（Data bits）：8
  - 奇偶校验（Parity）：None
  - 停止位（Stop bits）：1
  - 流控（Flow Control）：无

- USB 下载接口。RDK S600 开发板提供的一路下载接口用于固件下载，具体可以参考 [系统烧录](../install_os_and_setup/instruction.md)

:::info 提示
RDK S600 开发者套件提供的 USB Type-C 口仅支持 Device 模式。
:::
### 主板供电接口 (17)

:::info 提示

- RDK S600 开发者套件支持 12V-28V 电源供电，支持最大电流 16A， 4-pin Microfit Connector。
- D-Robotics 提供电源适配器额定输出电压 24V，输出最高电流 8A。

:::

### 风扇接口 (21)

FAN Connector 用于连接散热风扇，支持风扇转动速率控制。

:::info 提示

12V 最大供电电流为 200mA，当系统处于 light sleep 和 deep sleep 模式时，VDD_PERI_12V 电源关闭。

:::

### 相机扩展接口 (23/27)

RDK S600 开发者套件包含 2 个相机扩展接口。相机扩展接口使用 80-Pin 板对板连接器，每个相机扩展接口可提供如下功能。相机扩展接口信号定义见 [接口说明](#interface)。

- 2 路 D-PHY 或可配置成 1 路 D-PHY+1 路 C-PHY。
- 2 路 I2C 接口。
- 4 路 PWM 信号用于相机触发。
- 2 路 sensor error。
- 2 路解串器 lock 信号。
- 2 路解串器 error 信号。
- 2 路解串器 PWRON 信号。
- 2 路 POC EN 信号。
- 2 路 POC INT 信号。
- 12V 供电，最大支持 2A。
- 3.3V 供电，最大支持 1A。
- 1.8V 供电，最大支持 50mA，用于信号上下拉。

:::info 提示

 12V 最大供电能力为 2A，请注意使用的 sensor 总功耗。

:::

### M.2 Key M 接口 (24)

用于接 PCIe 固态硬盘，支持 Gen4x2，有 ALERT 信号，无 LED 信号。

:::warning 注意

不支持休眠唤醒功能。
:::

:::info 提示

当系统处于 light sleep 和 deep sleep 模式时，VDD_PERI_3V3 电源关闭，最大供电电流为 700mA。

:::

### JTAG 接口 MCU&MAIN (25)

RDK S600 开发者套件提供一个 10-Pin 连接器，用于 RDK S600 核心板 Main 域和 MCU 域的 JTAG 调试。

### M.2 Key E 接口 (26)

默认用于连接支持 PCIe 的 Wi-Fi 和 USB 2.0 的 BT 模组，同时支持 UART 4 线 BT 模组，PCIe 支持 Gen3x1。并提供 SDIO 接口、PCM 音频接口，无 LED 和 ALERT 信号。

:::info 提示

1. 若需要支持 Wi-Fi/Bluetooth 休眠唤醒 S600 的功能，请联系 D-Robotics 工程师支持。
2. 当系统处于 light sleep 和 deep sleep 模式时，VDD_AON_PERI_3V3 电源保持供电，最大供电电流为 750mA。

:::

### RTC 电池接口 (28)

RDK S600 开发者套件包含电池接口，用于外接 RTC 电池。

### MIPI 相机接口 (29/30){#mipi-camera-interfaces-j11j13}

RDK S600 包含 2 个 22-Pin MIPI 相机接口（J11/J13），可以接入单目或者双目 MIPI 相机。每个 MIPI 相机接口均提供 1 路 MIPI D-PHY、1 路 I2C 和 1 路 3.3V 供电。MIPI 相机接口信号定义见 [接口说明](#interface)。

:::info 提示

- I2C 电平标准为 3.3V。
- 3.3V 供电最大电流为 1A。  
:::

### MCU 扩展接口 (31)

RDK S600 开发者套件包含一个 80-Pin 扩展接口 MCU Expansion Connector，以下简称 MCU 80-Pin Connector

- 电源信号：VDD_MCU_PERI_5V、VDD_MCU_PERI_3V3、VDDIO_MCU_3V3、VDDIO_MCU_1V8
- 通信接口：
  - I2C13，主板上配置等效 2.2K 上拉电阻。
  - I2C14，主板上配置等效 2.2K 上拉电阻。
  - SPI4、SPI6、SPI8、SPI13。
- CAN 接口：CAN1、CAN2、CAN3、CAN4、CAN10
- 其他信号：GPIO、PWM、ADC 、PPS 信号

:::info 提示

1. MCU 80-Pin Connector 包含了 1.8V 和 3.3V 两种逻辑电平的 IO，详细信息可参考 [接口说明](#interface)。
2. 当系统处于 light sleep 时，VDD_MCU_PERI_5V、VDD_MCU_PERI_3V3 电源保持供电，最大供电电流均为 1000mA。
3. 当系统处于 deep sleep 时，VDD_MCU_PERI_5V、VDD_MCU_PERI_3V3 供电关闭。
4. VDDIO_MCU_3V3，VDDIO_MCU_1V8 最大供电电流均为 50mA，仅可用于电平转换、上下拉电阻、ADC 分压等小功耗应用；当系统处于 light sleep 模式时，VDDIO_MCU_3V3 和 VDDIO_MCU_1V8 电源保持供电，当系统处于 deep sleep 模式时，VDDIO_MCU_3V3 和 VDDIO_MCU_1V8 电源关闭。

:::
## 开关、按键和灯光说明

### 按钮（8/9）

| 序号 | 名称      | 描述            | 使用方法         |
| ---- | --------- | ------------ | ------------ |
| 8    | RST 按钮  | 复位 S600 系统 | 按下按键之后系统进入复位 |
| 9    | WAKE 按钮 | 控制 S600 系统进入休眠或者唤醒 S600 | 单点按键中断触发休眠和唤醒功能 |

### 指示灯（18/19/20）{#indicator-leds-d59d60d61}

| 序号 | 名称      | 颜色 | 熄灭         | 常亮         | 闪烁         |
| ---- | --------- | ---- | ------------ | ------------ | ------------ |
| 18   | System 灯 | 橙色 | 系统未启动或异常 | 系统启动中或异常 | 系统运行正常 |
| 19   | Power 灯  | 绿色 | 电源关闭     | 电源开启     | -            |
| 20   | Flash 灯  | 红色 | 正常启动模式 | DFU 烧录模式 | -            |

### 开关（22/35）{#switches-sw2sw3}

| 序号 | 名称     | OFF          | ON           | 备注         |
| ---- | -------- | ------------ | ------------ | ------------ |
| 22   | 电源开关 | 电源关闭     | 电源开启     | △ 位置为 ON  |
| 35   | 烧录开关 | 正常启动模式 | DFU 烧录模式 | - |

### 拨码开关（32/33）

| 序号 | 名称           | OFF | ON  | 
| ---- | -------------- | --- | --- | 
| 32   | MCU-CAN1 120Ω  | OFF | ON  | 
|      | MCU-CAN2 120Ω  | OFF | ON  | 
|      | MCU-CAN3 120Ω  | OFF | ON  | 
|      | MCU-CAN4 120Ω  | OFF | ON  | 
|      | MCU-CAN5 120Ω  | OFF | ON  | 
| 33   | MAIN-CAN1 120Ω | OFF | ON  | 
|      | MAIN-CAN2 120Ω | OFF | ON  | 
|      | MAIN-CAN3 120Ω | OFF | ON  | 
|      | MAIN-CAN4 120Ω | OFF | ON  | 

### BOOT（34）{#boot-sw8}

:::info 提示
SW8 拨码开关设置为 1 代表 ON，设置为 0 代表 OFF。
:::

| 序号 | D12 | D13 | 作用 | 备注 |
| ---- | -- | --- | --- | --- |
| 34   |  OFF | ON  | 系统镜像从 NVMe 启动 | 需使用 NVMe 版本镜像 |
|      |  ON | OFF  | -    | - |
|      |  ON | ON  | 系统镜像从 UFS 启动     | 出厂默认 |
|      |  OFF| OFF  | 系统镜像从 UFS 启动     | - |

## 连接器型号

| 序号 | 连接器型号            | 连接器厂商                   |
| :--- | :-------------------- | :--------------------------- |
| 1    | A71-06H0-111N1        | 中国星坤                     |
| 2    | LPJG17561BGNL         | LINK-PP                      |
| 3    | LPJM17012BHNL         | LINK-PP                      |
| 4    | LPJG4806FBNL          | LINK-PP                      |
| 5    | USB-303WSD-BRY        | XUNPU （讯普）               |
| 6    | USB-303WSD-BRY        | XUNPU （讯普）               |
| 7    | USB-303WSD-BRY        | XUNPU （讯普）               |
| 10   | X1251WRS-10HF-LPSW    | 中国星坤                     |
| 11   | X1251WRS-14HF-LPSW    | 中国星坤                     |
| 12   | X1251WRS-10HF-LPSW    | 中国星坤                     |
| 13   | X1251WRS-12HF-LPSW    | 中国星坤                     |
| 14   | 2034560003            | Molex                        |
| 15   | HX JN1.27-2X6 WZ H4.9 | hanxia(韩下)                 |
| 16   | U262-161N-4BVC11      | 中国星坤                     |
| 17   | 430450400             | Molex                        |
| 21   | 470531000             | Molex                        |
| 23   | DY01-080S-B           | KEL Corporation              |
| 24   | X1302WVS-67CM-LPV01   | 中国星坤                     |
| 25   | 356-110A0CMBB1        | 深圳市广德众电子科技有限公司 |
| 26   | X1302WVS-67CE-LPV01   | 中国星坤                     |
| 27   | DY01-080S-B           | KEL Corporation              |
| 28   | HDGC1002WV-S-2P       | HDGC （华德共创）            |
| 29   | AFC01-S22FCA-00       | JS （钜硕电子）              |
| 30   | AFC01-S22FCA-00       | JS （钜硕电子）              |
| 31   | DY01-080S-B           | KEL Corporation              |
## 硬件资料

本节提供产品手册和设计资料，帮助开发者全面了解产品，并为硬件设计工作提供指导。

:::tip 商业支持
商业版提供更完整的功能支持、更深入的硬件能力开放和专属的定制内容。为确保内容合规、安全交付，我们将通过以下方式开放商业版访问权限。

商业版本获取流程：
1. 填写问卷：提交您的机构信息、使用场景等基本情况
2. 签署保密协议（NDA）：我们将根据提交信息与您联系，双方确认后签署保密协议
3. 内容释放：完成协议签署后，我们将通过私有渠道为您开放商业版本资料

如您希望获取商业版内容，请单击下方链接填写问卷，我们将在 3-5 个工作日内与您联系：
[填写问卷](https://horizonrobotics.feishu.cn/share/base/form/shrcnpBby71Y8LlixYF2N3ENbre)
:::

## 资料下载

硬件资料参见 [资源汇总](../../RDK.md#资料索引)

## 配件清单

认证配件清单是指经过 D-Robotics 官方认证，可以适配开发板的第三方配件清单。主要包含基础配件(电源、外壳、散热器)、摄像头、显示屏等类别，清单内容会不定期更新。

- [RDK S600 AVL List（Early Access）](https://horizonrobotics.feishu.cn/wiki/NMBEwLysUiDHFYk547BcgA9QnIf)
