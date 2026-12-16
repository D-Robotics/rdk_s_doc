---
sidebar_position: 3
title: "Developer Kit Introduction (RDK S600)"
description: Developer Kit Introduction (RDK S600)
sidebar_label: "Developer Kit Introduction"
sidebar_products: RDK S600
slug: /01_Quick_start/01_hardware_introduction/02_rdk_s600/01_rdk_s600_kit
---

# Developer Kit Introduction

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/RDK_S600_Kit_Axonometric%20Front%20Right%2045.png" alt="RDK S600 Developer Kit main board overview" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

<div className="sales-channels-section">

## Official Sales Channels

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
          alt="Channel 1"
          className="sales-channel-card__logo"
         style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
      </div>
      <span className="sales-channel-card__name">Yahboom</span>
      <span className="sales-channel-card__action">Buy Now</span>
    </a>
    <a
      className="sales-channel-card"
      href="https://www.waveshare.net/shop/RDK-S600-32G.htm"
      target="_blank"
      rel="noopener noreferrer">
      <div className="sales-channel-card__logo-wrap">
        <img
          src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/wxdz_logo.7123005.png"
          alt="Channel 2"
          className="sales-channel-card__logo"
         style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
      </div>
      <span className="sales-channel-card__name">Waveshare</span>
      <span className="sales-channel-card__action">Buy Now</span>
    </a>
    <a
      className="sales-channel-card"
      href="https://detail.tmall.com/item.htm?id=1056055970095"
      target="_blank"
      rel="noopener noreferrer">
      <div className="sales-channel-card__logo-wrap">
        <img
          src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/jpdz_logo.6a4f872.png"
          alt="Channel 3"
          className="sales-channel-card__logo"
         style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
      </div>
      <span className="sales-channel-card__name">Junpeng Electronics</span>
      <span className="sales-channel-card__action">Buy Now</span>
    </a>
  </div>
</div>
</div>

:::warning Warning

1. The RDK S600 uses an external power supply and must comply with the regulatory standards of the relevant region.
2. This product should be used in a well-ventilated environment. When used in an enclosed space, appropriate heat dissipation measures must be taken.
3. During use, this product should be placed on a stable, flat, non-conductive surface.
4. Damage caused by connecting incompatible devices to the RDK S600 will not be eligible for repair.
5. All peripheral devices used with this product must comply with the relevant standards of the country of use and be clearly marked accordingly to ensure safety and performance requirements are met. Peripheral devices include, but are not limited to, keyboards, monitors, and mice used in conjunction with the RDK S600.
6. Cables and connectors of all peripheral devices used with this product must have adequate insulation to meet the relevant safety requirements.

:::

:::warning Safety Instructions

To avoid malfunction or damage to this product, please observe the following:

1. During operation, do not expose it to water or moisture, do not place it on conductive surfaces, and keep it away from any heat source, to ensure reliable operation within normal ambient temperatures.
2. During assembly, avoid mechanical or electrical damage to the printed circuit board and connectors.
3. When powered on, avoid touching the printed circuit board and the edges of the device with your hands to reduce the risk of electrostatic discharge damage.

:::

:::info Tip

For peripherals with an independent external power supply, the development board must be powered on first, followed by the peripherals. If a peripheral is powered on before the S600 development board and causes power backflow into the main board, the development board may enter a protection state and fail to boot.

:::

## Product Introduction

The D-Robotics RDK S600 series developer kit is equipped with the S600 intelligent computing platform. Its BPU delivers up to 560 TOPS of computing power. It is a development board designed for intelligent computing and robotics applications, featuring rich interfaces. Its unique heterogeneous design can simultaneously meet the demands of perception inference and real-time motion control, reducing the size and complexity of the control system.

### Main Features

| Category           | Specification                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CPU**        | • 18x Arm® Cortex®-A78AE CPU 2.0GHz                                                                                                                                                                                                                                                                                                                                                      |
| **MCU**        | • 6x Arm® Cortex®-R52+ MCU (1× DCLS, 2× Split-Lock)                                                                                                                                                                                                                                                                                                                                      |
| **BPU**        | • 4x BPU Nash core provides up to 560 TOPS                                                                                                                                                                                                                                                                                                                                               |
| **Memory**     | • 32/64GB LPDDR5, 256-bit, up to 6400MT/s                                                                                                                                                                                                                                                                                                                                                |
| **Storage**    | • 64/256GB UFS 3.1<br />• M.2 Key M Connector for NVMe SSD                                                                                                                                                                                                                                                                                                                               |
| **USB**        | • 6x USB 3.2 Gen 1x1 Type-A<br />• 1x USB 2.0 Type-C (for flashing and debugging)                                                                                                                                                                                                                                                                                                        |
| **Network**    | • M.2 Key E Connector for Wi-Fi&BT Module<br />• 2x 1GbE RJ45 Ports<br />• 2x 10GbE RJ45 Ports<br />• 1x 1GbE RJ45 Ports (MCU-Domain)                                                                                                                                                                                                                                                     |
| **Display**    | • 1x HDMI                                                                                                                                                                                                                                                                                                                                                                             |
| **Expansion**  | • 2x Camera Expansion Connector<br />• 1x MCU Port Expansion Connector                                                                                                                                                                                                                                                                                                                   |
| **Connectors** | • 1x 2-pin RTC Battery Connector<br />• 1x 4-pin Fan Connector<br />• 1x 12-pin Automotive Connector<br />• 1x JTAG Debug Connector (for Main and MCU)<br />• 1x 12-pin MCU-Domain CAN(5x) Connector<br />• 1x 10-pin Main-Domain CAN(4x) Connector<br />• 1x 10-pin MCU-Domain UART(2x) & Main-Domain UART(2x) Connector<br />• 1x 14-pin PCM+I2C Connector<br />• 2x 22-pin MIPI Connector |
| **Power**      | • 12~28V<br />• 4-pin Connector                                                                                                                                                                                                                                                                                                                                                          |
| **Size**       | • 140mm x 123mm x 78mm                                                                                                                                                                                                                                                                                                                                                                   |

### Model Description

| Product Name     | Model        | Memory        | Storage      | Notes     |
| ------------ | ----------- | ----------- | --------- | -------- |
| RDK S600 32G | KS6X032064C | 32GB LPDDR5 | 64GB UFS  | Official model |
| RDK S600 64G | KS6X064256C | 64GB LPDDR5 | 256GB UFS | Official model |

### Topology Diagram

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_s600_architecture_diagram.png" alt="RDK S600 system architecture topology diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Interface Diagram

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/rdk_s600_v1p0_main.png" alt="RDK S600 main board interface diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

| No.     | Function                      | No. | Function                  | No. | Function              |
| -------- | ------------------------- | ---- | --------------------- | ---- | ----------------- |
| D59      | System LED                 | J11  | MIPI camera interface         | J22  | Main board function interface      |
| D60      | Power LED                  | J12  | Camera expansion interface          | K1   | RST button          |
| D61      | Flash LED                  | J13  | MIPI camera interface         | K2   | WAKE button         |
| J1       | Main board power interface              | J14  | Camera expansion interface          | SW2  | Flashing switch          |
| J2       | 699-Pin B2B Connector     | J15  | MCU expansion interface          | SW3  | Power switch          |
| J3       | JTAG interface (MCU&MAIN)      | J16  | MCU-CAN interface          | SW6  | MCU-CAN resistor selection  |
| J4       | Flash port (flashing, Main&MCU debugging) | J17  | MAIN-CAN interface         | SW7  | MAIN-CAN resistor selection |
| J5       | M.2 Key E interface            | J18  | UART interface (MAIN&MCU) | SW8  |    BOOT        |
| J6       | M.2 Key M interface            | J19  | PCM+I2C interface          |   U44|   2x 1GbE       |
| J7/J8/J9 | USB 3.0 Type-A interfaces        | J20  | RTC battery interface          |  U45 |  2x 10GbE     |
| J10      | HDMI interface                 | J21  | Fan interface              |    U80  |         1x 1Gbe (MCU)           |

## Interface Description{#interface}

Interface definition: <a href="https://archive.d-robotics.cc/downloads/hardware/rdk_s600/rdk_s600/D-Robotics_RDK_S600_Connector_Application_Note_V1P0-20260612.xlsx">D-Robotics_RDK_S600_Connector_Application_Note_V1P0.xlsx</a>

### Main Board Power Interface (J1)

:::info Tip

- The RDK S600 developer kit supports a 12V-28V power supply with a maximum current of 16A, using a 4-pin Microfit Connector.
- The power adapter provided by D-Robotics has a rated output voltage of 24V and a maximum output current of 8A.

:::

### 699-Pin B2B Connector (J2)

The RDK S600 developer kit provides a 699-Pin connector, used to connect to the RDK S600 core board.

:::info Tip

To use the 699-Pin B2B Connector, please contact your FAE in advance for more detailed materials.

:::

### JTAG Interface MCU&MAIN (J3)

The RDK S600 developer kit provides a 10-Pin connector, used for JTAG debugging of the Main and MCU domains on the RDK S600 core board.

### Flash Port: Flashing, Main&MCU Debugging (J4){#j4}

USB Type-C (J4) is only used for flashing and debugging. It is not a standard full-featured USB Type-C port and includes the following functions:

- Debug serial port. Hardware-wise, two `CH340` chips convert the debug serial ports of the Main domain and MCU domain of the core module into a USB interface. Users can use this interface for various debugging tasks. The first time you use this interface, you need to install the CH340 driver on your computer. You can search for the keyword `CH340 serial driver` to download and install it. The parameters of the serial tool on the computer must be configured as follows:

  - Baud rate: 921600
  - Data bits: 8
  - Parity: None
  - Stop bits: 1
  - Flow Control: None

- USB download interface. The RDK S600 development board provides one download interface for firmware download. For details, refer to [System Flashing](../install_os_and_setup/instruction.md)

:::info Tip
The USB Type-C port provided by the RDK S600 developer kit only supports Device mode.
:::

### M.2 Key E Interface (J5)

By default, it is used to connect a Wi-Fi module supporting PCIe and a BT module with USB 2.0, and it also supports 4-wire UART BT modules. PCIe supports Gen3x1. It also provides an SDIO interface and a PCM audio interface. There are no LED or ALERT signals.

:::info Tip

1. To support waking up the S600 from sleep via Wi-Fi/Bluetooth, please contact D-Robotics engineers for support.
2. When the system is in light sleep and deep sleep modes, the VDD_AON_PERI_3V3 power supply remains on, with a maximum supply current of 750mA.

:::

### M.2 Key M Interface (J6)

Used to connect a PCIe solid-state drive. It supports Gen4x2, has an ALERT signal, and has no LED signal.

:::warning Note

Sleep wake-up is not supported.
:::

:::info Tip

When the system is in light sleep and deep sleep modes, the VDD_PERI_3V3 power supply is turned off, with a maximum supply current of 700mA.

:::

### USB 3.0 Type-A Interfaces (J7/J8/J9)

The RDK S600 development board provides six USB 3.0 standard interfaces expanded via PCIe, allowing up to 6 USB peripherals to be connected and used simultaneously. Each USB 3.0 interface supports a maximum output of 5V/1A.

:::info Tip

- The USB 3.0 interfaces provided by the RDK S600 development board only support Host mode.
- Note the [USB 2.0 Camera Access Limitation](../../Demos/peripheral/camera/usb_camera.md#usb-2.0-note).
  :::

### HDMI Interface (J10)

The RDK S600 developer kit provides one HDMI display interface, supporting display modes up to 2K at 60 fps. After power-on, the developer kit outputs the Ubuntu graphical interface through the HDMI interface. Together with specific sample programs, it also supports preview display of camera and video stream feeds.

### MIPI Camera Interfaces (J11/J13){#mipi-camera-interfaces-j11j13}

The RDK S600 includes 2 22-Pin MIPI camera interfaces (J11/J13), which can connect monocular or binocular MIPI cameras. Each MIPI camera interface provides 1 MIPI D-PHY, 1 I2C, and 1 3.3V power supply. See [Interface Description](#interface) for the signal definitions of the MIPI camera interfaces.

:::info Tip

- The I2C level standard is 3.3V.
- The maximum current of the 3.3V supply is 1A.  
:::

### Camera Expansion Interfaces (J12/J14)

The RDK S600 developer kit includes 2 camera expansion interfaces. The camera expansion interfaces use 80-Pin board-to-board connectors, and each camera expansion interface can provide the following functions. See [Interface Description](#interface) for the signal definitions of the camera expansion interfaces.

- 2x D-PHY, or configurable to 1x D-PHY + 1x C-PHY.
- 2x I2C interfaces.
- 4x PWM signals for camera triggering.
- 2x sensor error signals.
- 2x deserializer lock signals.
- 2x deserializer error signals.
- 2x deserializer PWRON signals.
- 2x POC EN signals.
- 2x POC INT signals.
- 12V supply, supporting up to 2A.
- 3.3V supply, supporting up to 1A.
- 1.8V supply, supporting up to 50mA, used for signal pull-up/pull-down.

:::info Tip

 The maximum supply capability of 12V is 2A. Please pay attention to the total power consumption of the sensors used.

:::

### MCU Expansion Interface (J15)

The RDK S600 developer kit includes an 80-Pin expansion interface, the MCU Expansion Connector, hereinafter referred to as the MCU 80-Pin Connector

- Power signals: VDD_MCU_PERI_5V, VDD_MCU_PERI_3V3, VDDIO_MCU_3V3, VDDIO_MCU_1V8
- Communication interfaces:
  - I2C13, configured with equivalent 2.2K pull-up resistors on the main board.
  - I2C14, configured with equivalent 2.2K pull-up resistors on the main board.
  - SPI4, SPI6, SPI8, SPI13.
- CAN interfaces: CAN1, CAN2, CAN3, CAN4, CAN10
- Other signals: GPIO, PWM, ADC, PPS signals

:::info Tip

1. The MCU 80-Pin Connector includes IOs with two logic levels: 1.8V and 3.3V. For detailed information, refer to [Interface Description](#interface).
2. When the system is in light sleep, the VDD_MCU_PERI_5V and VDD_MCU_PERI_3V3 power supplies remain on, with a maximum supply current of 1000mA each.
3. When the system is in deep sleep, the VDD_MCU_PERI_5V and VDD_MCU_PERI_3V3 power supplies are turned off.
4. The maximum supply current of VDDIO_MCU_3V3 and VDDIO_MCU_1V8 is 50mA each, and they are only suitable for low-power applications such as level shifting, pull-up/down resistors, and ADC voltage division. When the system is in light sleep mode, the VDDIO_MCU_3V3 and VDDIO_MCU_1V8 power supplies remain on; when the system is in deep sleep mode, the VDDIO_MCU_3V3 and VDDIO_MCU_1V8 power supplies are turned off.

:::

### MCU-CAN Interface (J16)

The RDK S600 developer kit includes a CAN bus interface in the MCU domain. This interface uses a 12-Pin self-locking connector and provides 5 CAN interfaces in the MCU domain. The connection of the 120Ω resistors can be controlled by the SW6 switch. See [Interface Description](#interface) for the signal definitions of the MCU-CAN interface.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image_rdk_s600-J16-pin1.jpg" alt="RDK S600 MCU-CAN interface pin diagram" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### MAIN-CAN Interface (J17)

The RDK S600 developer kit includes a CAN bus interface in the MAIN domain. This interface uses a 10-Pin self-locking connector and provides 4 CAN interfaces in the MAIN domain. The connection of the 120Ω resistors can be controlled by the SW7 switch. See [Interface Description](#interface) for the signal definitions of the MAIN-CAN interface.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image_rdk_s600-J17-pin1.jpg" alt="RDK S600 MAIN-CAN interface pin diagram" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### UART Interface MAIN&MCU (J18)

The RDK S600 developer kit includes a UART interface for the MAIN domain and the MCU. This interface uses a 10-Pin self-locking connector and provides 2 UART interfaces in the MCU domain and 2 UART interfaces in the MAIN domain. See [Interface Description](#interface) for the signal definitions of the UART interfaces.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image_rdk_s600-J18-pin1.jpg" alt="RDK S600 UART interface pin diagram" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### PCM+I2C Interface (J19)

This interface uses a 14-Pin self-locking connector and provides 2 PCM interfaces and 1 I2C interface, used to connect audio-related function daughter cards. See [Interface Description](#interface) for the signal definitions of the PCM audio interface.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image_rdk_s600-J19-pin1.jpg" alt="RDK S600 PCM+I2C interface pin diagram" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### RTC Battery Interface (J20)

The RDK S600 developer kit includes a battery interface for connecting an external RTC battery.

### Fan Interface (J21)

The FAN Connector is used to connect a cooling fan and supports fan rotation speed control.

:::info Tip

The maximum supply current of 12V is 200mA. When the system is in light sleep and deep sleep modes, the VDD_PERI_12V power supply is turned off.

:::

### Main Board Function Interface (J22)

The RDK S600 developer kit main board has an Automatic EXT CTRL Connector 12-Pin connector, mainly used for the following:

- Extending the system running LED and power indicator LED on the main board to the outside of the board, so that the operating status of the main board can be easily observed.
- Extending the flashing switch, sleep button, reset button, and power switch to the outside of the board for manual operation after the whole system is assembled.

:::info Tip

1. The green LED indicates whether the small system of the main board has completed power-on, and the orange LED indicates whether the Main domain system of the main board is running normally.
2. The power supply of the Automatic EXT CTRL Connector 12-Pin interface is only allowed to be connected to the circuits mentioned in the function description. Connecting high-power loads is prohibited.
3. When the system is in light sleep and deep sleep modes, the VDD_AON_PERI_5V and DCIN_CONN power supplies remain on while the VDD_PERI_3V3 power supply is turned off. When connecting an external daughter board, a short-circuit protection circuit should be reserved to prevent power supply abnormalities on the main board caused by a short circuit on the external daughter board.
4. The maximum output currents of the VDD_AON_PERI_5V, DCIN_CONN, and VDD_PERI_3V3 power supplies are 50mA, 5mA, and 100mA respectively.

:::

### 2x 1GbE (U44)

Two Gigabit Ethernet interfaces, compatible with the 1000BASE-T and 100BASE-T standards, supporting auto-negotiation for speed switching.

| Position | Label | Function Description                             | IP Configuration Method                  | Default IP Address   |
| ---- | ---- | ------------------------------------ | ---------------------------- | -------------- |
| Lower   | eth0 | General-purpose Ethernet interface; the user needs to configure the IP address   | External DHCP assignment or manual static configuration | None             |
| Upper   | eth1 | Management or dedicated communication interface with a built-in static IP address | Fixed static IP                  | 192.168.127.10 |

### 2x 10GbE (U45)

This interface provides 2 10-Gigabit Ethernet ports.

### 1x 1GbE MCU (U80)

This interface is the MCU domain Gigabit Ethernet port.

## Switches, Buttons, and LEDs

### Indicator LEDs (D59/D60/D61){#indicator-leds-d59d60d61}

| Reference | Name      | Color | Off         | Steady On         | Blinking         |
| ---- | --------- | ----- | ------------ | ------------ | ------------ |
| D59  | System LED | Orange | System unbooted or abnormal | System booting or abnormal | System running normally |
| D60  | Power LED  | Green | Power off     | Power on     | -            |
| D61  | Flash LED  | Red | Normal boot mode | DFU flashing mode | -            |

### Switches (SW2/SW3){#switches-sw2sw3}

| Reference | Name     | OFF          | ON           | Notes         |
| ---- | -------- | ------------ | ------------ | ------------ |
| SW2  | Flashing switch | Normal boot mode | DFU flashing mode | - |
| SW3  | Power switch | Power off     | Power on     | The △ position is ON  |

### DIP Switches (SW6/SW7)

| Reference | Name           | OFF | ON  | 
| ---- | -------------- | --- | --- | 
| SW6  | MCU-CAN1 120Ω  | OFF | ON  | 
|      | MCU-CAN2 120Ω  | OFF | ON  | 
|      | MCU-CAN3 120Ω  | OFF | ON  | 
|      | MCU-CAN4 120Ω  | OFF | ON  | 
|      | MCU-CAN5 120Ω  | OFF | ON  | 
| SW7  | MAIN-CAN1 120Ω | OFF | ON  | 
|      | MAIN-CAN2 120Ω | OFF | ON  | 
|      | MAIN-CAN3 120Ω | OFF | ON  | 
|      | MAIN-CAN4 120Ω | OFF | ON  | 

### BOOT (SW8){#boot-sw8}

:::info Tip
For the SW8 DIP switch, setting to 1 means ON and setting to 0 means OFF.
:::

| Reference | D12 | D13 | Function | Notes |
| ---- | -- | --- | --- | --- |
| SW8  |  OFF | ON  | System image boots from NVMe | Requires NVMe edition image |
|      |  ON | OFF  | -    | - |
|      |  ON | ON  | System image boots from UFS     | Factory default |
|      |  OFF| OFF  | System image boots from UFS     | - |

### Buttons (K1/K2)

| Reference | Name      | Description            | Usage         |
| ---- | --------- | ------------ | ------------ |
| K1   | RST button  | Reset the S600 system | After pressing the button, the system enters reset |
| K2   | WAKE button | Control the S600 system to enter sleep or wake up the S600 | A single-press interrupt triggers the sleep and wake-up functions |

## Connector Models

| Connector   | Connector Model            | Manufacturer                   |
| :------- | :-------------------- | :--------------------------- |
| J1       | 430450400             | Molex                        |
| J2       | 2034560003            | Molex                        |
| J3       | 356-110A0CMBB1        | Shenzhen Guangdezhong Electronics Technology Co., Ltd. |
| J4       | U262-161N-4BVC11      | XKB Connectivity                     |
| J5       | X1302WVS-67CE-LPV01   | XKB Connectivity                     |
| J6       | X1302WVS-67CM-LPV01   | XKB Connectivity                     |
| J7/J8/J9 | USB-303WSD-BRY        | XUNPU (Xunpu)               |
| J10      | A71-06H0-111N1        | XKB Connectivity                     |
| J11/J13  | AFC01-S22FCA-00       | JS (Jushuo Electronics)              |
| J12/J14  | DY01-080S-B           | KEL Corporation              |
| J15      | DY01-080S-B           | KEL Corporation              |
| J16      | X1251WRS-12HF-LPSW    | XKB Connectivity                     |
| J17/J18  | X1251WRS-10HF-LPSW    | XKB Connectivity                     |
| J19      | X1251WRS-14HF-LPSW    | XKB Connectivity                     |
| J20      | HDGC1002WV-S-2P       | HDGC (Huade Gongchuang)            |
| J21      | 470531000             | Molex                        |
| J22      | HX JN1.27-2X6 WZ H4.9 | Hanxia                 |
| U44      | LPJG17561BGNL         | LINK-PP                      |
| U45      | LPJM17012BHNL         | LINK-PP                      |
| U80      | LPJG4806FBNL          | LINK-PP                      |

## Hardware Resources

This section provides product manuals and design resources to help developers fully understand the product and to provide guidance for hardware design work.

:::tip Commercial Support
The commercial version offers more complete feature support, deeper hardware capability access, and exclusive customized content. To ensure compliant and secure delivery, we will grant access to the commercial version through the following process:

Commercial version acquisition process:
1. Complete the questionnaire: Submit basic information such as your organization information and use cases.
2. Sign a Non-Disclosure Agreement (NDA): We will contact you based on the submitted information, and both parties will sign the NDA after mutual confirmation.
3. Content release: After the agreement is signed, we will provide access to the commercial version materials through a private channel.

If you wish to obtain the commercial version content, please click the link below to complete the questionnaire. We will contact you within 3 to 5 business days:
[Fill in the questionnaire](https://horizonrobotics.feishu.cn/share/base/form/shrcnpBby71Y8LlixYF2N3ENbre)
:::

## Resource Download

For hardware resources, refer to [Resource Summary](../../RDK.md#resource-index)

## Accessory List

The certified accessory list is a list of third-party accessories officially certified by D-Robotics to be compatible with the development board. It mainly includes categories such as basic accessories (power supply, case, heatsink), cameras, and displays. The list is updated from time to time.

- [RDK S600 AVL List (Early Access)](https://horizonrobotics.feishu.cn/wiki/NMBEwLysUiDHFYk547BcgA9QnIf)

## Related Documentation

- Expansion boards: [RDK S600 Camera Expansion Board](./expansion_board/camera/rdk_s600_camera_expansion_board.md), [RDK S600 MCU Port Expansion Board](./expansion_board/mcu/rdk_s600_mcu_port_expansion_board.md)
- Flashing: [System Flashing](../install_os_and_setup/instruction.md)
- Board bringup: [RDK S600 Board Bringup](../../Advanced_development/board_bringup/rdk_s600_bringup.md)
