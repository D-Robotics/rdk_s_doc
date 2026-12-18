---
sidebar_position: 1
title: "MCU Port Expansion Board (RDK S100)"
description: "Product overview, main features, interface layout, and usage instructions for the RDK S100 MCU Port Expansion Board"
sidebar_label: "MCU Port Expansion Board"
sidebar_products: RDK S100
---

```mdx-code-block
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
```

# MCU Port Expansion Board

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_mcu_port_expansion_board.png" alt="RDK S100 MCU Port Expansion Board" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::warning Warning

1. Electrical safety: All peripheral device cables and connectors connected to this expansion board must have sufficient insulation to ensure electrical safety requirements are met.
2. Thermal requirements: During operation, do not touch water, moisture, or conductive surfaces, and keep away from heat sources (such as heaters and direct sunlight); ensure that the operating ambient temperature meets the product specification requirements.
3. Mechanical safety: When in use, place this expansion board on a stable, flat, and non-conductive surface to prevent the device from falling or short-circuiting due to unstable support.
4. Assembly handling: Handle the board gently during assembly, and avoid applying mechanical pressure or electrical interference (such as electrostatic contact) to the printed circuit board (PCB) and connectors.
5. Compatibility limitation: This product is only compatible with RDK S100 series main boards and must not be used with devices of other models; if non-compatible devices are connected to this expansion board and cause equipment damage, this product does not provide repair service.
6. Device compliance: All peripheral devices used in conjunction with this product (including but not limited to network devices and CAN devices) must comply with the safety and performance standards of the country/region of use and carry compliance certification markings.
7. Anti-static: When powered on, do not directly touch the PCB surface or the metal interfaces at the edges of the device, to reduce the risk of electrostatic discharge (ESD) damage.
8. Power-on sequence: For peripherals with independent external power supplies, power on the development board first and then the peripheral, to avoid the peripheral back-feeding power to this expansion board.

:::

## Product Introduction

The RDK S100 MCU Port Expansion Board (including the accompanying FPC) is an expansion module for the D-Robotics RDK S100 series developer kits, used to expand MCU-domain interfaces. This board connects to the main board through the J1 100-Pin connector, providing peripheral access capabilities such as CAN FD, Ethernet, and ADC, and is suitable for developers who need to connect multiple bus peripherals in the MCU domain.

## Main Features

| Category | Parameter |
| --- | --- |
| Interconnect interfaces | 5 x CAN FD (up to 8Mbps)<br />1 x 30-Pin, supporting up to 7x ADC, 2x I2C, 2x SPI<br />1 x RJ45 Gigabit Ethernet (MCU domain) |
| Onboard module | IMU: Bosch Sensortec BMI088 (SPI-5) |
| Power supply | 5V supplied by the RDK S100 main board through the J1 100-Pin connector |
| Operating temperature | 0℃ ~ 45℃ |

### Topology Diagram

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_s100_mcu_port_expansion_board_architecture_diagram.png" alt="RDK S100 MCU Port Expansion Board architecture topology diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Interface and Layout

<Tabs groupId="interface-diagram">
<TabItem value="new" label="New interface diagram (numbered callouts)" default>

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/hardware_interface/image-rdk_100_mcu_port_expansion_board_interface_model1.png" alt="RDK S100 MCU Port Expansion Board interface diagram with numbered callouts" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

| No. | Interface | Function | Status indicator | Test method |
| --- | --- | --- | --- | --- |
| ① | 30-Pin expansion interface (J12) | Leads out up to 7x ADC, 2x I2C, 2x SPI | None | Connect peripherals according to the pin definition file; for I2C, use `i2cdetect` to scan slave device addresses |
| ② | 120Ω termination resistor jumper for CAN7 (J7) | Shorting connects a 120Ω termination resistor to CAN7 | None | Verify together with the CAN7 channel |
| ③ | 120Ω termination resistor jumper for CAN8 (J9) | Shorting connects a 120Ω termination resistor to CAN8 | None | Verify together with the CAN8 channel |
| ④ | 120Ω termination resistor jumper for CAN9 (J11) | Shorting connects a 120Ω termination resistor to CAN9 | None | Verify together with the CAN9 channel |
| ⑤ | CAN9 interface (J10) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| ⑥ | CAN8 interface (J8) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| ⑦ | CAN7 interface (J6) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| ⑧ | CAN6 interface (J4) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| ⑨ | 120Ω termination resistor jumper for CAN6 (J5) | Shorting connects a 120Ω termination resistor to CAN6 | None | Verify together with the CAN6 channel |
| ⑩ | RJ45 Gigabit Ethernet port (MCU domain) (U4) | MCU-domain Gigabit Ethernet | None | Connect a network cable and `ping` the peer address to confirm the link is up |
| ⑪ | CAN5 interface (J2) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame; you can also observe received packets with `candump can0` |
| ⑫ | 120Ω termination resistor jumper for CAN5 (J3) | Shorting connects a 120Ω termination resistor to CAN5 | None | Verify together with the CAN5 channel |
| ⑬ | 100-Pin connector (J1) | Connects to the J23 interface of the RDK S100 main board (via the accompanying FPC), supplying power to the expansion board and leading out MCU-domain signals | Green LED "CONNECT" (below J1): steady on indicates normal connection and normal 5V power supply; off indicates abnormal connection or no 5V power supply | Check whether the "CONNECT" indicator LED is steady on |

</TabItem>
<TabItem value="old" label="Old interface diagram (reference designators)">

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_mcu_port_expansion_board_interface.png" alt="RDK S100 MCU Port Expansion Board interface diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

| No. | Interface | Function | Status indicator | Test method |
| --- | --- | --- | --- | --- |
| J1 | 100-Pin connector | Connects to the J23 interface of the RDK S100 main board (via the accompanying FPC), supplying power to the expansion board and leading out MCU-domain signals | Green LED "CONNECT" (below J1): steady on indicates normal connection and normal 5V power supply; off indicates abnormal connection or no 5V power supply | Check whether the "CONNECT" indicator LED is steady on |
| J12 | 30-Pin expansion interface | Leads out up to 7x ADC, 2x I2C, 2x SPI | None | Connect peripherals according to the pin definition file; for I2C, use `i2cdetect` to scan slave device addresses |
| U4 | RJ45 Gigabit Ethernet port (MCU domain) | MCU-domain Gigabit Ethernet | None | Connect a network cable and `ping` the peer address to confirm the link is up |
| J2 | CAN5 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame; you can also observe received packets with `candump can0` |
| J3 | 120Ω termination resistor jumper for CAN5 | Shorting connects a 120Ω termination resistor to CAN5 | None | Verify together with the CAN5 channel |
| J4 | CAN6 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| J5 | 120Ω termination resistor jumper for CAN6 | Shorting connects a 120Ω termination resistor to CAN6 | None | Verify together with the CAN6 channel |
| J6 | CAN7 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| J7 | 120Ω termination resistor jumper for CAN7 | Shorting connects a 120Ω termination resistor to CAN7 | None | Verify together with the CAN7 channel |
| J8 | CAN8 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| J9 | 120Ω termination resistor jumper for CAN8 | Shorting connects a 120Ω termination resistor to CAN8 | None | Verify together with the CAN8 channel |
| J10 | CAN9 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| J11 | 120Ω termination resistor jumper for CAN9 | Shorting connects a 120Ω termination resistor to CAN9 | None | Verify together with the CAN9 channel |
| U8 | IMU (BMI088) | Onboard inertial measurement unit, communicating via SPI-5 | None | Supports communication and reading through the SPI-5 interface |

</TabItem>
</Tabs>

:::info Note

The callout positions of the new interface diagram correspond one-to-one with those of the old interface diagram below; only the naming differs (①–⑬ ↔ J1–J12/U4). Neither diagram marks the onboard IMU (U8); see "IMU (U8)" below for the IMU description.

:::

### CAN FD Interfaces (J2/J4/J6/J8/J10)

:::info Note

The back of the expansion board labels the `CAN_H`, `CAN_L`, and `GND` of each interface.

:::

The expansion board provides 5 CAN FD interfaces (J2/J4/J6/J8/J10). Each interface is equipped with a 120Ω termination resistor, which can be enabled by connecting the corresponding pins (J3/J5/J7/J9/J11) with a jumper cap. The correspondence is as follows:

| CAN FD channel | Connector reference designator | 120Ω resistor jumper reference designator |
| --- | --- | --- |
| CAN5 | J2 | J3 |
| CAN6 | J4 | J5 |
| CAN7 | J6 | J7 |
| CAN8 | J8 | J9 |
| CAN9 | J10 | J11 |

### Gigabit Ethernet Port (U4)

The MCU expansion board provides 1 Gigabit Ethernet interface.

### 30-Pin Expansion Interface (J12)

Pin definitions: <a href="https://archive.d-robotics.cc/downloads/hardware/rdk_s100/rdk_s100_mcu_port_expansion_board/drobotics_rdk_s100_mcu_port_expansion_board_pinlist_v1p0_0924.xlsx">drobotics_rdk_s100_mcu_port_expansion_board_pinlist_v1p0.xlsx</a>

:::note Note

1. When the system is in light sleep and deep sleep modes, the VDD_5V, VDD_3V3, and VDD_1V8 power rails remain powered, with maximum output currents of 300mA, 600mA, and 300mA respectively.
2. When the I2C9_SDA_3V3 and I2C9_SCL_3V3 signals are used as GPIOs, connecting external pull-down resistors is not allowed.

:::

### IMU (U8)

Integrates an inertial measurement unit (IMU, model Bosch Sensortec BMI088), which supports communication control over the SPI-5 serial bus.

## Assembly Instructions

:::danger Danger

1. Perform installation only when the development board is powered off and the DC plug is disconnected.
2. During installation, make sure that **the connectors remain parallel** and **the interfaces are evenly pressed until they lock together**, and that the connection is tight, so as not to damage the connectors.

:::

:::tip Tip

The side of the FPC with the "MAIN" silkscreen label corresponds to the J23 interface of the RDK S100 main board, and the side with the "SUB" label corresponds to the J1 interface of this expansion board.

:::

<video controls width="100%" preload="metadata">
  <source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/video/mcu_port_expansion_board_assembly_guide.mp4" type="video/mp4" />
  Your browser does not support the video tag.
</video>

## Mechanical Dimensions

- Board dimensions: 70x70x17mm
