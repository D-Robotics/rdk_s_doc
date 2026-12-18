---
sidebar_position: 2
title: "MCU Port Expansion Board (RDK S600)"
description: "Product overview, main features, interface layout, and usage instructions for the RDK S600 MCU Port Expansion Board"
sidebar_label: "MCU Port Expansion Board"
sidebar_products: RDK S600
---

```mdx-code-block
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
```

# MCU Port Expansion Board

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_s600_mcu_port_expansion_board_v0p2.png" alt="RDK S600 MCU Port Expansion Board" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::warning Warning

1. Electrical safety: All peripheral device cables and connectors connected to this expansion board must have sufficient insulation to ensure electrical safety requirements are met.
2. Thermal requirements: During operation, do not touch water, moisture, or conductive surfaces, and keep away from heat sources (such as heaters and direct sunlight); ensure that the operating ambient temperature meets the product specification requirements.
3. Mechanical safety: When in use, place this expansion board on a stable, flat, and non-conductive surface to prevent the device from falling or short-circuiting due to unstable support.
4. Assembly handling: Handle the board gently during assembly, and avoid applying mechanical pressure or electrical interference (such as electrostatic contact) to the printed circuit board (PCB) and connectors.
5. Compatibility limitation: This product is only compatible with RDK S600 series main boards and must not be used with devices of other models; if non-compatible devices are connected to this expansion board and cause equipment damage, this product does not provide repair service.
6. Device compliance: All peripheral devices used in conjunction with this product (including but not limited to CAN devices) must comply with the safety and performance standards of the country/region of use and carry compliance certification markings.
7. Anti-static: When powered on, do not directly touch the PCB surface or the metal interfaces at the edges of the device, to reduce the risk of electrostatic discharge (ESD) damage.
8. Power-on sequence: For peripherals with independent external power supplies, power on the development board first and then the peripheral, to avoid the peripheral back-feeding power to this expansion board.

:::

## Product Introduction

The RDK S600 MCU Port Expansion Board (including the accompanying FPC) is an expansion module for the D-Robotics RDK S600 series developer kits, used to expand MCU-domain interfaces. This board connects to the main board through the J301 80-Pin connector, providing peripheral access capabilities such as CAN FD and ADC, and is suitable for developers who need to connect multiple bus peripherals in the MCU domain.

## Main Features

| Category | Parameter |
| --- | --- |
| Interconnect interfaces | 5 x CAN FD (up to 8Mbps, CAN1 ~ CAN4, CAN10)<br />1 x 30-Pin, supporting up to 7x ADC, 2x I2C, 2x SPI |
| Onboard module | IMU: Bosch Sensortec BMI088 (SPI-13) |
| Power supply | 5V supplied by the RDK S600 main board through the J301 80-Pin connector |
| Operating temperature | 0℃ ~ 65℃ |

### Topology Diagram

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_s600_mcu_port_expansion_board_architecture_diagram.png" alt="RDK S600 MCU Port Expansion Board architecture topology diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Interface and Layout

<Tabs groupId="interface-diagram">
<TabItem value="new" label="New interface diagram (numbered callouts)" default>

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/rdk_s600_mcu_board_model1.png" alt="RDK S600 MCU Port Expansion Board interface diagram with numbered callouts" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

| No. | Interface | Function | Status indicator | Test method |
| --- | --- | --- | --- | --- |
| ① | 30-Pin expansion interface (J501) | Leads out up to 7x ADC, 2x I2C, 2x SPI | None | Connect peripherals according to the pin definition file; for I2C, use `i2cdetect` to scan slave device addresses |
| ② | MCU CAN 120Ω switch (SW401) | Switches the 120Ω termination resistors of the 5 CAN FD interfaces | None | After switching, verify together with the corresponding CAN channel |
| ③ | MCU-CAN10 interface (J405) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| ④ | MCU-CAN4 interface (J404) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| ⑤ | MCU-CAN3 interface (J403) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| ⑥ | MCU-CAN2 interface (J402) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| ⑦ | MCU-CAN1 interface (J401) | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame; you can also observe received packets with `candump can0` |
| ⑧ | 80-Pin connector (J301) | Connects to the J15 interface of the RDK S600 main board (via the accompanying FPC), supplying power to the expansion board and leading out MCU-domain signals | Green LED "LINK" (below SW401): steady on indicates normal connection and normal 5V power supply; off indicates abnormal connection or no 5V power supply | Check whether the "LINK" indicator LED is steady on |

</TabItem>
<TabItem value="old" label="Old interface diagram (reference designators)">

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/rdk_s600_mcu_board.png" alt="RDK S600 MCU Port Expansion Board interface diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

| No. | Interface | Function | Status indicator | Test method |
| --- | --- | --- | --- | --- |
| J301 | 80-Pin connector | Connects to the J15 interface of the RDK S600 main board (via the accompanying FPC), supplying power to the expansion board and leading out MCU-domain signals | Green LED "LINK" (below SW401): steady on indicates normal connection and normal 5V power supply; off indicates abnormal connection or no 5V power supply | Check whether the "LINK" indicator LED is steady on |
| J401 | MCU-CAN1 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame; you can also observe received packets with `candump can0` |
| J402 | MCU-CAN2 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| J403 | MCU-CAN3 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| J404 | MCU-CAN4 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| J405 | MCU-CAN10 interface | CAN FD channel, up to 8Mbps | None | Run the on-board CAN example to send and receive one data frame |
| J501 | 30-Pin expansion interface | Leads out up to 7x ADC, 2x I2C, 2x SPI | None | Connect peripherals according to the pin definition file; for I2C, use `i2cdetect` to scan slave device addresses |
| SW401 | MCU CAN 120Ω switch | Switches the 120Ω termination resistors of the 5 CAN FD interfaces | None | After switching, verify together with the corresponding CAN channel |
| U301 | IMU (BMI088) | Onboard inertial measurement unit, communicating via SPI-13 | None | Run the on-board example to read one frame of acceleration and angular velocity data |

</TabItem>
</Tabs>

:::info Note

The callout positions of the new interface diagram correspond one-to-one with those of the old interface diagram below; only the naming differs (①–⑧ ↔ J301/J401–J405/J501/SW401). Neither diagram marks the onboard IMU (U301); see "IMU (U301)" below for the IMU description.

:::

### CAN FD Interfaces (J401/J402/J403/J404/J405)

:::tip Tip

The back of the expansion board labels the `CAN_H`, `CAN_L`, and `GND` of each interface.

:::

The expansion board provides 5 CAN FD interfaces (CAN1 ~ CAN4, CAN10). Each interface is equipped with a 120Ω termination resistor, which can be switched via the switch (SW401).

### 30-Pin Expansion Interface (J501)

Pin definitions: <a href="https://archive.d-robotics.cc/downloads/hardware/rdk_s600/rdk_s600/rdk_s600_mcu_port_expansion_board/drobotics_rdk_s600_mcu_port_expansion_board_pinlist_v1p0.xlsx">drobotics_rdk_s600_mcu_port_expansion_board_pinlist_v1p0.xlsx</a>

:::note Note

When the following 6 IOs of the 30-Pin connector are used to connect external devices, you must ensure that the default high/low state of the corresponding external device pins at power-on is consistent with the Pull Up/Down state in the pin definition file, and adding/connecting extra pull-up/pull-down resistors is not allowed:

- PIN11: MCU_GPIO0_3V3
- PIN15: MCU_SPI4_CSN0_3V3
- PIN19: MCU_SPI4_MOSI_3V3
- PIN16: MCU_SPI6_CSN0_3V3
- PIN20: MCU_SPI6_MOSI_3V3
- PIN13: MCU_SPI4_CSN1_3V3

:::

### IMU (U301)

Integrates an inertial measurement unit (IMU, model Bosch Sensortec BMI088), which supports communication control over the SPI-13 serial bus.

## Assembly Instructions

:::danger Danger

1. Perform installation only when the development board is powered off and the DC plug is disconnected.
2. During installation, make sure that **the connectors remain parallel** and **the interfaces are evenly pressed until they lock together**, and that the connection is tight, so as not to damage the connectors.

:::

:::tip Tip

The side of the FPC with the "CB" silkscreen label corresponds to the J15 interface of the RDK S600 main board, and the side with the "SUB" label corresponds to the J301 interface of this expansion board.

:::

## Mechanical Dimensions

- Board dimensions: 70x70x17mm
