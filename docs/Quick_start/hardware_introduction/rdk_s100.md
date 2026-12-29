---
sidebar_position: 1
title: "开发者套件简介（RDK S100）"
description: 开发者套件简介（RDK S100）
sidebar_label: "开发者套件简介"
sidebar_products: RDK S100
---

# 开发者套件简介

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_mainboard_overview.png" alt="RDK S100 开发者套件" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::warning 警告

1. RDK S100 使用外接电源，需满足相关地区的法规标准。
2. 本产品应在通风良好的环境中使用，在密闭空间使用时，需要做好散热措施。
3. 使用时，本产品应放置在稳固、平坦、不导电的表面上。
4. 将不兼容的设备与 RDK S100 连接时，导致设备损坏，将不支持维修。
5. 所有与本产品配套使用的外围设备均应符合使用国家的相关标准，并标明相应地确保满足安全和性能要求。 外围设备包括但不限于与 RDK S100 结合使用时的键盘、显示器和鼠标。
6. 与本产品一起使用的所有外围设备的电缆和连接器必须有足够的绝缘，以便相关的满足安全要求。

:::

:::warning 安全守则

为避免本产品发生故障或损坏，请遵守以下事项：

1. 运行时，请勿接触水或湿气，或放置在导电物体表面上，不要接触任何热源，以确保本品在正常环境温度下可靠运行。
2. 装配时，避免对印刷电路板和连接器造成机械或电气损坏。
3. 通电时，避免手触摸印刷电路板及设备边缘，减少静电放电损坏的风险。

:::

:::info 提示

对于有独立外部供电的外设，开发板需要先上电，然后外设再上电，若外设早于 S100 开发板先上电且对主板有电源倒灌的情景时，开发板可能会触发保护状态无法启动。

:::

## 产品介绍

D-Robotics RDK S100 系列开发者套件搭载 S100 智能计算平台，BPU 可提供高达 80/128 TOPS 的算力，是一款面向智能计算与机器人应用的开发板，接口丰富，独特的异构设计可以同时兼顾感知推理和实时运动控制的需求，减少控制系统的体积和复杂度。

### 主要功能

| 名称     | 参数                                                                                                                                                                                                                                 |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 核心规格 | CPU: 6x ARM® Cortex®-A78AE <br />MCU: 4x ARM® Cortex®-R52+ (1× DCLS, 1× Split-Lock)<br />BPU: 1x BPU Nash<br />GPU: ARM Mali-G78AE<br />RAM: 12/24GB 96bit LPDDR5, Up to 6400Mbps                                                    |
| 存储     | 板载 64GB eMMC<br />提供 M.2 Key M 硬盘接口                                                                                                                                                                                          |
| 互联接口 | 4 x USB 3.0 Type-A 接口<br />1 x USB 2.0 Type-C（镜像烧录、MCU/Main Domain 串口调试） <br />1 x JTAG 调试接口（Main & MCU Domain） <br />1 x 40-Pin GPIO（SPI、I2C、I2S、PWM、UART 等） <br />1 x MCU 接口扩展（供 MCU Domain 使用） |
| 显示     | 1 x HDMI Type-A 接口，最高支持 2560x1440@60Hz                                                                                                                                                                                        |
| 相机     | 1 x 相机扩展接口，提供 3x 4lane MIPI CSI-2                                                                                                                                                                                           |
| 音频     | 1 x I2S/PCM                                                                                                                                                                                                                          |
| 网络能力 | 2 x RJ45 接口（1000M 以太网）<br />M.2 Key E（接入 Wi-Fi & BT 模组）<br />                                                                                                                                                            |
| 电源     | 电源适配器：包装内包含 90W 电源适配器<br />电源输入：板卡支持 12-20V DC, Max 150W                                                                                                                                                    |
| 温度范围 | 0℃ ~ 45℃                                                                                                                                                                                                                             |

### 型号说明

| **产品名称** | **型号** | **SOC** | **CPU 主频** | **内存**    | **BPU**  |**核心板功耗**|
| ------------ | -------- | ------- | :------------: | ----------- | -------- |:--------:|
| RDK S100     | KS1E55Y  | S100E   | 1.5GHz       | 12GB LPDDR5 | 80 TOPS  | 参考<a href="https://archive.d-robotics.cc/downloads/hardware/rdk_s100/rdk_s100/S100_SIP_Typical_Scenario_Power_Consumption_V1P0_20251015.xlsx">功耗数据</a> |
| RDK S100P    | KS1P75Y  | S100P   | 2.0GHz       | 24GB LPDDR5 | 128 TOPS | 参考<a href="https://archive.d-robotics.cc/downloads/hardware/rdk_s100/rdk_s100/S100_SIP_Typical_Scenario_Power_Consumption_V1P0_20251015.xlsx">功耗数据</a> |

### 拓扑图

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_s100_architecture_diagram.png" alt="RDK S100 拓扑图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### 接口图

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_mainboard_interface__20260928.png" alt="RDK S100 接口图" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

| 序号 | 硬件编号 | 功能 |
| :--- | :------- | :--- |
| 1 | J1 | 主板供电接口 |
| 2 | J16 | Type-C 接口，用于烧录，Main 域和 MCU 域调试 |
| 3 | J21 | HDMI 接口 |
| 4 | J19 | USB 3.0 Type-A 接口 |
| 5 | J20 | USB 3.0 Type-A 接口 |
| 6 | U43 | 千兆 RJ45 网口（eth0） |
| 7 | U45 | 千兆 RJ45 网口（eth1） |
| 8 | J17 | M.2 Key E 接口 |
| 9 | J23 | MCU 扩展板 100-Pin 接口 |
| 10 | SW6 | 功能切换拨码开关 |
| 11 | SW3 | 系统启动盘选择拨码开关 |
| 12 | J22 | MCU 域的 16-Pin 接口 |
| 13 | J24 | 40-Pin 接口 |
| 14 | J8 | 风扇控制接口 |
| 15 | J3 | RTC 电池接口 |
| 16 | J15 | Main 域和 MCU 域 JTAG 接口 |
| 17 | J2 | 主板功能接插件 |
| 18 | K2 | 睡眠按钮 |
| 19 | K1 | 重置按钮 |
| 20 | SW2 | 烧录模式开关 |
| 21 | SW1 | 电源开关 |
| 22 | J18 | M.2 Key M 接口 |
| 23 | J25 | 相机扩展板 100-Pin 接口 |

### Wi-Fi 和 SSD 安装

:::danger

请在开发板电源关闭，且 DC 插头断开的情景下进行安装。

:::

<video controls width="100%" preload="metadata">
  <source src="http://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/video/wifi_ssd_assembly_guide.mp4" type="video/mp4" />
  您的浏览器不支持 video 标签。
</video>

## 接口说明

接口定义: <a href="https://archive.d-robotics.cc/downloads/hardware/rdk_s100/rdk_s100/drobotics_rdk_s100_pinlist_v1p0_0924.xlsx">drobotics_rdk_s100_pinlist_v1p0.xlsx</a>（文件按硬件编号划分）

### DC Jack (1)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j1-dc-jack.png" alt="RDK S100 主板供电接口（J1）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::info

额定电压为 20V，额定电流为 10A，S100 主板允许输入 12-20V 电源供电，可以选择内径 2.5mm，外径 6mm 适配器为 S100 系统供电。

- 典型场景建议使用 70W 的供电电源（`12V@5.5A`）。
- 极限场景建议使用 150W 的供电电源（`20V@7.5A`）。

:::

### Type-C (2){#type-c-j16}

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j16-typec.png" alt="RDK S100 Type-C 接口（J16）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

USB Type-C(J16)仅用于烧录和调试使用，不是一个标准的全功能 USB Type-C 口，包含如下功能：

- 调试串口。硬件上通过 2 颗 `CH340` 芯片将核心模组 Main 域与 MCU 域的调试串口转换为 USB 接口，用户可使用该接口进行各种调试工作。用户第一次使用该接口时需要在电脑上安装 CH340 驱动，用户可搜索 `CH340串口驱动` 关键字进行下载、安装。PC 上识别出的两个 CH340 串口依次对应 Main 域与 MCU 域，COM 号先后顺序不固定，需在设备管理器中查看并逐个打开确认；MCU 域串口默认只输出日志、没有 Shell，需要 Shell 时需烧录带 Shell 版本的 MCU 固件。电脑串口工具的参数需按如下方式配置（Main 域与 MCU 域相同）：

  - 波特率（Baud rate）：921600
  - 数据位（Data bits）：8
  - 奇偶校验（Parity）：None
  - 停止位（Stop bits）：1
  - 流控（Flow Control）：无

- USB 下载接口。RDK S100 开发板提供的一路下载接口用于固件下载，具体可以参考 [系统烧录](../install_os_and_setup/instruction.md)

:::tip
RDK S100 开发板提供的 USB Type-C 口仅支持 Device 模式。
:::

### HDMI 接口 (3)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j21-hdmi.png" alt="RDK S100 HDMI 接口（J21）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

RDK S100 开发板提供一路 HDMI 显示接口，最高支持 2k 60 帧的显示模式。开发板上电后会通过 HDMI 接口输出 Ubuntu 图形界面，配合特定的示例程序，同时还支持摄像头、视频流画面的预览显示功能。

### USB 接口 (4/5)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j19-j20-usb3.png" alt="RDK S100 USB 3.0 Type-A 接口（J19/J20）" style={{ width: '70%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

RDK S100 开发板提供了四路 PCIE 拓展出来的 USB 3.0 标准接口，可以满足 4 路 USB 外设同时接入使用，每一路 USB 3.0 接口均支持最大 5V/1A 的输出功率。

:::tip

1. RDK S100 开发板提供的 USB 3.0 接口仅支持 Host 模式。
2. 注意 [USB 2.0 Camera 接入能力限制](/Demos/peripheral/camera/usb_camera#usb-2.0-note)。
   :::

### 有线网口 (6/7)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-u43-u45-eth.png" alt="RDK S100 千兆以太网接口（U43 eth0 / U45 eth1）" style={{ width: '70%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

开发板配备两路千兆以太网接口，兼容 1000BASE-T 和 100BASE-T 标准，支持自动协商速率切换。

| 序号 | 标识 | 功能说明                             | IP 配置方式                  | 默认 IP 地址   |
| ---- | ---- | ------------------------------------ | ---------------------------- | -------------- |
| 6    | eth0 | 通用以太网接口，需用户配置 IP 地址   | 外部 DHCP 分配或手动静态配置 | 无             |
| 7    | eth1 | 管理或专用通信接口，内置静态 IP 地址 | 固定静态 IP                  | 192.168.127.10 |


### M.2 Key E Expansion Slot (8)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j17-m2-keye.png" alt="RDK S100 M.2 Key E 接口（J17）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

默认用于连接支持 PCIe 的 Wi-Fi 和四线 UART 的 BT 模组，PCIE 支持 Gen3x1，未提供 USB，SDIO 接口，无 LED 和 ALERT 信号。

:::info

1. 若需要支持 Wi-Fi/Bluetooth 休眠唤醒 S100 的功能，请联系 D-Robotics 工程师支持。
2. 当系统处于 light sleep 和 deep sleep 模式时，VDD_AON_PERI_3V3 电源保持供电，最大供电电流为 750mA。

:::

### MCU Expansion Connector (9)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j23-mcu-exp.png" alt="RDK S100 MCU 扩展板 100-Pin 接口（J23）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

RDK S100 主板包含一个 100-Pin 扩展接口 MCU Expansion Connector，以下简称 MCU 100-Pin Connector。

- 电源信号：VDD_AON_PERI_MCU_5V、VDD_AON_PERI_MCU_3V3、VDDIO_MCU_3V3、VDDIO_MCU_1V8。
- 网络接口：EMAC RGMII 接口信号。
- 通信接口：
  - I2C8，主板上配置等效 4.7K 上拉电阻。
  - I2C9，主板上配置等效 3.2K 上拉电阻。
  - SPI2、SPI4、SPI5
- CAN 接口：CAN5、CAN6、CAN7、CAN8、CAN9
- 其他信号：GPIO、PWM、ADC 信号。

:::info 提示

1. MCU 100-Pin Connector 包含了 1.8V 和 3.3V 两种逻辑电平的 IO，详细信息可参考 Pin 定义文件。
2. MCU 100-Pin Connector 中如下 14 个 IO 接外设使用时，必须保证外设对应管脚上电默认高/低状态与 Pin 定义文件中的 Pull Up/Down 状态保持一致：SPI5_CSN1_3V3，GPIO_MCU_36_3V3，GPIO_MCU_37_3V3，GPIO_MCU_35_3V3，SPI5_MOSI_3V3，GPIO_MCU_9_3V3，CAN5_TX_3V3，CAN6_TX_3V3，CAN9_TX_3V3，CAN8_TX_3V3，SPI5_CSN0_3V3，CAN7_TX_3V3，GPIO_MCU_6_3V3，GPIO_MCU_7_3V3。
3. 当系统处于 light sleep 和 deep sleep 模式时，VDD_AON_PERI_MCU_5V、VDD_AON_PERI_MCU_3V3 电源保持供电，最大供电电流均为 1000mA。
4. VDDIO_MCU_3V3，VDDIO_MCU_1V8 最大供电电流均为 50mA，仅可用于电平转换、上下拉电阻、ADC 分压等小功耗应用；当系统处于 light sleep 模式时，VDDIO_MCU_3V3 和 VDDIO_MCU_1V8 电源保持供电，当系统处于 deep sleep 模式时，VDDIO_MCU_3V3 和 VDDIO_MCU_1V8 电源关闭。

:::

### MCU Expansion Header (12)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j22-mcu-header.png" alt="RDK S100 MCU 域 16-Pin 接口（J22）" style={{ width: '70%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

RDK S100 主板包含一个 16-pin 扩展接口 MCU Expansion Header，以下简称 16-Pin Header。

- 电源信号：VDD_AON_PERI_MCU_3V3、VDD_AON_PERI_MCU_5V。
- 通信接口：
  - I2C9，主板上配置等效 3.2K 的上拉电阻
  - SPI3
  - UART5
- PWM 信号：PWM6、PWM7。
- GPIO 信号：GPIO_MCU_36_3V3、GPIO_MCU_37_3V3。

:::info 提示

1. 当系统处于 light sleep 和 deep sleep 模式时，VDD_AON_PERI_MCU_3V3、VDD_AON_PERI_MCU_5V 电源保持供电，VDD_AON_PERI_MCU_3V3、VDD_AON_PERI_MCU_5V 其最大供电电流分别为 300mA 和 200mA。
2. 16-Pin Header 中 GPIO_MCU_36_3V3、GPIO_MCU_37_3V3 接外设使用时必须保证外设对应管脚上电默认为拉低状态。
3. I2C9_SDA_3V3，I2C9_SCL_3V3 信号作为 GPIO 使用时不允许接外部下拉电阻。

:::

### Main Expansion Header (13)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j24-main-header.png" alt="RDK S100 40-Pin 扩展接口（J24）" style={{ width: '70%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

RDK S100 主板包含一个 40-pin 扩展接口 Main Expansion Header，以下简称 40-Pin Header。

- 电源信号：VDD_PERI_3V3，VDD_PERI_5V。
- 通信接口：
  - I2C5，主板上配置 4K 上拉电阻。
  - UART2，主板上配置 4K 上拉电阻。
  - SPI0，仅支持主模式。
  - LPWM（GPIO_CAM_4_3V3 和 GPIO_CAM_5_3V3）。
- 音频接口：PCM0 相关信号与 Wi-Fi 模组的 PCM 接口共用。
- GPIO 信号：40PIN_GPIO0_3V3 至 40PIN_GPIO9_3V3 共 10 个 GPIO，由 GPIO 扩展 IC 提供，IC 内部默认有 100K 上拉电阻。

:::info 提示

2. I2C5 与 UART2 接口管脚复用，40-Pin Header 与 M.2 KEY E 连接器共用 PCM0 接口，可通过 SW6 拨码进行切换使用。
3. 当系统处于 light sleep 和 deep sleep 模式时，VDD_PERI_3V3，VDD_PERI_5V 电源关闭；VDD_PERI_3V3，VDD_PERI_5V 最大供电电流均为 1000mA。
4. I2C4_SDA_3V3，I2C4_SCL_3V3，I2C5_SDA_3V3，I2C5_SCL_3V3，UART2_TX_3V3，UART2_RX_3V3 信号作为 GPIO 使用时不允许接外部下拉电阻。

:::

### FAN Connector (14)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j8-fan.png" alt="RDK S100 风扇控制接口（J8）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

FAN Connector 用于连接散热风扇，支持风扇转动速率控制。

:::info 提示

1. 12V 最大供电电流为 200mA，当系统处于 light sleep 和 deep sleep 模式时，VDD_PERI_12V 电源关闭。

:::

### RTC (15)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j3-rtc.png" alt="RDK S100 RTC 电池接口（J3）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

RDK S100 主板包含 RTC 外接电池连接器（J3），用于外接 RTC 备用电池，在主板掉电后保持实时时钟继续计时。板载 RTC 芯片为 YSN8130E，通过 I2C4 通信，I2C 地址为 `0x32`（不含读写位）。

V1P1 硬件版本中 pin 序如下：

| Pin No | Signal Name |
| ------ | ----------- |
| 1      | VRTC (3V)   |
| 2      | GND         |
| 3      | GND         |
| 4      | GND         |


:::warning 注意

1. 推荐使用 3V 电池，外接电池每次接入连接器时，电池电压建议在 2.5-3.5V，可充电电池耐压要求至少 3.3V。
2. 可充电电池可按需打开 RTC 充电功能；非充电电池禁止打开充电功能。
3. 系统正常上电时，RTC 优先由板端 VDD 供电；板端掉电后自动切换至电池（VBAT）供电。
4. 主板与 RTC（VBAT）均掉电后再次上电时，软件需做如下配置：
    - 通过 I2C 写入相关寄存器关闭 FOUT 功能，以防止电池供电时产生的额外功耗，影响电池续航能力。
    - 若使用可充电电池（如微雪 ML2032）需重新打开充电使能，非充电电池（如微雪 CR2032）禁止打开充电功能。
    - 若仅板端 VDD 掉电而 VRTC 仍保持供电，原有配置会保留，无需重新配置。

:::

### Automatic EXT CTRL Connector (17)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j2-ext-ctrl.png" alt="RDK S100 主板功能接插件（J2）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

RDK S100 主板有一个 Automatic EXT CTRL Connector 12-Pin 连接器，主要作用如下：

- 将主板上的系统运行灯、电源指示灯拓展到主板外部，以便观察主板处于何种工作状态。
- 将烧录开关、休眠按键、复位按键、电源开关拓展到主板外部，便于整机装机后人工操作。

:::info 提示

1. 绿灯用于指示主板小系统是否完成上电，橙灯用于指示主板 Main 域系统是否正常运行。
2. Automatic EXT CTRL Connector 12-Pin 接口供电仅允许连接功能描述中涉及的电路，禁止连接大功耗负载。
3. 当系统处于 light sleep 和 deep sleep 模式时，VDD_AON_PERI_5V 和 DCIN_CONN 电源保持供电，VDD_PERI_3V3 电源关闭，外接子板时需预留短路保护电路，防止主板因外接子板短路导致供电异常。
4. VDD_AON_PERI_5V, DCIN_CONN，VDD_PERI_3V3 电源对外输出最大电流分别为 50mA，5mA，100mA。

:::

### M.2 Key M Expansion Slot (22)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j18-m2-keym.png" alt="RDK S100 M.2 Key M 接口（J18，板卡背面）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

用于接 PCIe 固态硬盘，支持 Gen3x1，有 ALERT 信号，无 LED 信号。

:::info

1. 不支持休眠唤醒功能。
2. I2C4 默认已用于 M.2 KEY M 接口、RTC IC 及风扇（FAN）转速控制 IC 的通讯，RTC IC 和风扇转速控制 IC 的 I2C 地址分别为 0X32 和 0X2F（不含读写位）。
3. 当系统处于 light sleep 和 deep sleep 模式时，VDD_PERI_3V3 电源关闭，最大供电电流为 700mA。

:::

### Camera Expansion Connector (23)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-j25-cam-exp.png" alt="RDK S100 相机扩展板 100-Pin 接口（J25，板卡背面）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

RDK S100 主板包含一个 100-pin 扩展接口 Camera Expansion Connector，以下简称 CAM 100-Pin Connector。

- 电源信号：VDD_PERI_3V3、VDD_PERI_12V，VDDIO_TOP_1V8。
- 图像接口：包含 3 组 4lane MIPI RX 信号。
- 通信接口：
  - I2C1，主板上配置等效 4.7K 的上拉电阻。
  - I2C2，主板上配置等效 4.7K 的上拉电阻。
  - I2C3，主板上配置等效 2.2K 的上拉电阻。
- 其他信号：包含 LPWM 信号、ADC 检测信号、Camera Board ID 信号、GPIO 信号等。

:::info 提示

1. CAM 100-Pin Connector 中包含了 1.8V 和 3.3V 两种逻辑电平的 IO，详细信息可参考 PIN 定义文件。
2. VDDIO_TOP_1V8 电源最大供电电流为 50mA，仅可用于电平转换、上下拉电阻、ADC 分压等小功耗应用。
3. 当系统处于 light sleep 和 deep sleep 模式时，VDD_PERI_3V3、VDD_PERI_12V，VDDIO_TOP_1V8 电源关闭，其中 3.3V 电源最大供电电流为 1700mA，12V 电源最大供电电流为 800mA。

:::
## 开关、按键和灯光说明

### 拨码开关（10/11）

#### 功能切换（10）

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-sw6-function-switch.png" alt="RDK S100 功能切换拨码开关（SW6）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

40-Pin 中 I2C5 与 UART2 接口管脚复用，40-Pin（J24）与 M.2 KEY E 连接器（J17）共用 PCM0 接口，可通过 SW6 拨码开关进行切换使用。

:::info 建议

对于 PCM0，如果不需要 Wi-Fi 模组的蓝牙音频功能，可以默认向右拨码。

:::

| 拨码名称 | 1                                | 0                                  |
| -------- | -------------------------------- | ---------------------------------- |
| 40 PIN   | 40-Pin 的 3、5 引脚有效，为 I2C5 | 40-Pin 的 8、10 引脚有效，为 UART2 |
| PCM0     | PCM0 用于 M.2 E Key              | PCM0 用于 40PIN                    |

#### 系统启动盘选择（11）{#boot-device-selection-sw3}

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-sw3-boot-switch.png" alt="RDK S100 系统启动盘选择拨码开关（SW3）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

| D13 | D12 | 启动介质 | 描述                     |
| --- | --- | -------- | ------------------------ |
| 0   | 1   | eMMC     | 从板载 eMMC 启动         |
| 1   | 0   | NVMe     | 从 M.2 NVMe 固态硬盘启动 |

### 按键（18/19）{#buttons-k1k2}

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-k1-k2-buttons.png" alt="RDK S100 睡眠按键（K2）与复位按键（K1）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

| 序号 | 名称  | 描述                                | 使用方法                       |
| ---- | ----- | ----------------------------------- | ------------------------------ |
| 18   | SLEEP | 控制 S100 系统进入休眠或者唤醒 S100 | 单点按键中断触发休眠和唤醒功能 |
| 19   | RESET | 复位 S100 系统                      | 按下按键之后系统进入复位       |

### 开关（20/21）{#switches-sw1sw2}

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-sw1-sw2-switches.png" alt="RDK S100 烧录模式开关（SW2）与电源开关（SW1）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

| 序号 | 名称     | 描述             | 使用方法                         |
| ---- | -------- | ---------------- | -------------------------------- |
| 20   | DOWNLOAD | DFU 烧录模式开关 | ▽（↓）：正常启动模式，↑：DFU 烧录模式 |
| 21   | ON/OFF   | 电源开关         | ▽（↓）：开启，↑：关闭                 |

### 指示灯

RDK S100 主板 J8 连接器侧边有 POWER、DOWNLOAD 和 SYSTEM 三个指示灯，分别用于指示主板电源状态，DFU 烧录模式和系统运行状态。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-leds.png" alt="RDK S100 主板指示灯（POWER / DOWNLOAD / SYSTEM）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

#### POWER（绿色）

| 状态 | 状态描述 |
| :--- | :------- |
| 常亮 | 电源开启 |
| 熄灭 | 电源关闭 |

#### DOWNLOAD（红色）{#download-red}

| 状态 | 状态描述          |
| ---- | ----------------- |
| 常亮 | 进入 DFU 烧录模式 |
| 熄灭 | 进入正常启动模式  |

#### SYSTEM（橙色）

| 状态       | 状态描述     |
| ---------- | ------------ |
| 闪烁       | 系统运行正常 |
| 常亮、熄灭 | 系统运行异常 |

## 连接器型号

| 序号 | 连接器型号                      | 连接器厂商 |
| :--- | :------------------------------ | :--------- |
| 1    | DC-044B-D025                    | 品赞       |
| 2    | XUBF-0316-FS458                 | 连欣科技   |
| 8    | APCI0108-P001A                  | 连欣科技   |
| 9    | HC-PBB05-2-100-F-H2.2-G1-R-P-04 | 华灿天禄   |
| 12   | PZ254V-12~16P                   | 兴飞连接器 |
| 13   | 313240SK24011160A4P             | 联祥电子   |
| 14   | 470531000                       | 莫仕       |
| 15   | HDGC1002WV-S-2P                 | 华德共创   |
| 16   | 356-110A0CMBB1                  | 广德众电子 |
| 17   | HX JN1.27-2x6P ZZ H4.9          | 韩下       |
| 22   | APCI0079-P002A                  | 连欣科技   |
| 23   | HC-PBB05-2-100-F-H4.0-G1-R-P-04 | 华灿天禄   |

## 硬件资料

本节介绍商业版硬件资料（产品手册和设计资料）的获取方式，公开资料参见下方 [资料下载](#资料下载) 节。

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

## 配件清单{#accessory-list}

认证配件清单是指经过 D-Robotics 官方认证，可以适配开发板的第三方配件清单。主要包含基础配件(电源、外壳、散热器)、摄像头、显示屏等类别，清单内容会不定期更新。

- [RDK S100 AVL List](https://horizonrobotics.feishu.cn/wiki/PFpHw4NFSin1ULk2VOic437rnBb)
