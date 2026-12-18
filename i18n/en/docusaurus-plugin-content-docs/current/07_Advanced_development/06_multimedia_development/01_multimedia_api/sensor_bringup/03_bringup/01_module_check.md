---
sidebar_position: 1
title: "Module Check and Basic Function Confirmation"
description: "Hardware information acquisition before module bring-up, board/module hardware information and status confirmation"
---

# Module Check and Basic Function Confirmation

## Hardware Information Acquisition

Before bringing up a module, first confirm the bring-up environment and hardware-related information such as the module. Each adapter board has a different hardware design and must be configured according to the hardware design.

:::doc_scope{products="RDK S100"}

S100 has two camera adapter boards:

1. [Camera Expansion Board (RDK S100)](../../../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/01_rdk_camera_expansion_board.md): Provides 2 MIPI camera interfaces and 4 GMSL camera interfaces
2. [Camera Expansion Board 12-Channel (RDK S100)](../../../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/02_rdk_camera_expansion_board_12l.md): Provides 12 GMSL camera interfaces
:::

Because the `Camera Expansion Board (RDK S100)` board-level hardware is compatible with both MIPI sensors and Sedes sensors, the following bring-up uses the Camera Expansion Board (RDK S100) as an example.

:::doc_scope{products="RDK S600"}

S600 has one camera adapter board:

- [Camera Expansion Board (RDK S600)](../../../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/03_rdk_s600_camera_expansion_board.md): Provides 8 GMSL camera interfaces
:::

### Board-Level Hardware Information

**Hardware information matched to RX**

First, the environment hardware information. The RX/I2C/DES matching relationships on each platform RDK are as follows:

:::doc_scope{products="RDK S100"}

The following is the configuration for the Camera Expansion Board (RDK S100):


| MIPIRX | Lane   | PhyType | I2C  | LPWM                                        | gpio_oth        |
| ------ | ------ | ------- | ---- | ------------------------------------------- | --------------- |
| RX0    | 4 lane | DPHY    | I2C1 | LPWM0_DOUT0 - LPWM0_0                       | SPI1_CSN0 - 502 |
| RX1    | 4 lane | DPHY    | I2C2 | LPWM0_DOUT1 - LPWM0_1                       | SD_WPROT - 494  |
| RX4    | 4 lane | DPHY    | I2C3 | LPWM0_DOUT2 - LPWM0_2/LPWM0_DOUT3 - LPWM0_3 | -               |


| MIPIRX | DES            | DES CSI | DES Connecter | gpio_des          | sensor_er | POC            | gpio_poc                          | poc_map |
| ------ | -------------- | ------- | ------------- | ----------------- | --------- | -------------- | --------------------------------- | ------- |
| RX0    | -              | -       | -             | -                 | -         | -              | -                                 | -       |
| RX1    | -              | -       | -             | -                 | -         | -              | -                                 | -       |
| RX4    | MAX96712(0x29) | A       | 4 channels          | SENSOR8_ERR - 452 | 0         | MAX20087(0x28) | DES1_POC_EN - 433/SPI1_SCLK - 506 | 0x1320  |

:::

:::doc_scope{products="RDK S100"}

:::note
- Switching between LPWM and MCLK (24MHz): see [MIPI Interface Function Switch (Interface 5)](../../../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/01_rdk_camera_expansion_board.md#mipi-接口功能切换开关接口-5)
- Control signals support 1V8 and 3V3 level switching: see [MIPI Interface Level Switch (Interface 6)](../../../../../01_Quick_start/01_hardware_introduction/03_expansion_board/01_camera/01_rdk_camera_expansion_board.md#mipi-接口电平切换开关接口-6)
:::


:::doc_scope{products="RDK S100"}

The device tree configuration is as follows:

```dts
// vcon0: MIPI direct-connected sensor
&vin_vcon0 {
    bus = <1>;              // I2C bus number, corresponding to i2c1
    gpio_poc = <0>;         // POC power supply GPIO (no POC for MIPI direct connection, set to 0)
    gpio_des = <0>;         // Deserializer GPIO (no DES for MIPI direct connection, set to 0)
    sensor_err = <0>;       // sensor error interrupt line (0 = not used)
    gpio_oth = <502>;       // other sensor GPIO (e.g., reset/XSHUTDN), 502 = SPI1_CSN0
    lpwm_chn = <0>;         // LPWM channel number 0, used to trigger exposure synchronization
    rx_phy = <1 0>;         // PHY configuration: 1=DPHY, 0=RX0
};

// vcon1: MIPI direct-connected sensor
&vin_vcon1 {
    bus = <2>;              // i2c2
    gpio_poc = <0>;
    gpio_des = <0>;
    sensor_err = <0>;
    gpio_oth = <494>;       // 494 = SD_WPROT
    lpwm_chn = <1>;         // LPWM channel number 1, used to trigger exposure synchronization
    rx_phy = <1 1>;         // 1=DPHY, 1=RX1
};

// vcon4: GMSL/SerDes sensor
&vin_vcon4 {
    bus = <3>;              // i2c3
    gpio_poc = <0 433 506>;  // POC power supply GPIO: 0=disable, 433=DES1_POC_EN, 506=SPI1_SCLK
    gpio_des = <0 452 0 0 0 0 0 0 0 0>;  // deserializer 452=SENSOR8_ERR(PWDNB), rest reserved
    sensor_err = <0>;
    lpwm_chn = <2 3>;        // 2 LPWM channels (channel2 + channel3)
    rx_phy = <1 4>;          // 1=DPHY, 4=RX4
    poc_map = <0x1320>;     // mapping between POC and Link
};
```

:::

:::doc_scope{products="RDK S100"}


#### Parameter Meaning {#param-meaning-s100}

| Parameter       | Type        | Meaning                                                                                          | MIPI Direct Connection                        | GMSL/SerDes                                                       |
| ---------- | ----------- | --------------------------------------------------------------------------------------------- | -------------------------------- | ----------------------------------------------------------------- |
| `bus`      | uint32      | I2C bus number; vcon communicates with the sensor/deserializer through this bus                                               | Fill in the corresponding i2c number                    | Fill in the corresponding i2c number                                                     |
| `gpio_poc` | array       | POC (Power Over Coax) power supply control GPIO. Non-0=enabled; subsequent values are GPIO numbers                            | `<0>` (no POC)                  | `<0 433 506>` (enable POC, GPIO 433=EN, 506=INT)                   |
| `gpio_des` | array       | Deserializer (DES) control GPIO. 1st value 0=not used, non-0=enabled; 2nd value is the DES PWDNB GPIO number      | `<0>` (no DES)                  | `<0 452 0 ...>` (enable DES, GPIO 452=PWDNB)                       |
| `sensor_err` | uint32    | sensor error interrupt line number, 0 = not used                                                              | Usually `<0>`                       | Usually `<0>`                                                        |
| `gpio_oth` | uint32      | Other sensor control GPIO (e.g., reset/XSHUTDN). Value is the GPIO number, 0 = not used                           | `<502>`, etc.                       | Usually not configured (GMSL sensor reset is controlled by the serializer MFP)                 |
| `lpwm_chn` | uint32/array | LPWM channel number, used to trigger exposure synchronization. MIPI direct connection usually has 1 channel, GMSL can have multiple channels                                | `<0>` or `<1>`                   | `<2 3>` (2 channels)                                                   |
| `rx_phy`   | array       | PHY configuration: 1st value 1=DPHY / 2=CPHY; 2nd value is the RX port number                                    | `<1 0>` (DPHY, RX0)             | `<1 4>` (DPHY, RX4)                                              |
| `poc_map`  | uint32      | Mapping between POC chip and deserializer Link, 16bit, each 4bit corresponds to the POC channel number of one Link                   | Not configured                           | `<0x1320>`                                                        |

:::

:::doc_scope{products="RDK S600"}

S600 has 6 MIPI RX channels in total (vcon0-5): vcon0-3 connect to the SerDes expansion board, and vcon4/5 are mainboard direct-connected MIPI sensors:

| MIPIRX | Lane/Trio | PhyType | I2C  | LPWM                 | gpio_oth             |
| ------ | --------- | ------- | ---- | -------------------- | -------------------- |
| RX0    | 4 lane    | DPHY    | I2C0 | LPWM0_DOUT0/DOUT1    | -                    |
| RX1    | 3 trio    | CPHY    | I2C1 | LPWM0_DOUT2/DOUT3    | -                    |
| RX2    | 4 lane    | DPHY    | I2C2 | LPWM3_DOUT0/DOUT1    | -                    |
| RX3    | 3 trio    | CPHY    | I2C3 | LPWM3_DOUT2/DOUT3    | -                    |
| RX4    | 4 lane    | DPHY    | I2C4 | LPWM2_DOUT2          | EMMC_DATA7 - 411     |
| RX5    | 4 lane    | DPHY    | I2C5 | LPWM2_DOUT3          | EMMC_DATA_STRB - 412 |

| MIPIRX | DES            | DES CSI | DES Connecter | gpio_des          | sensor_er | POC            | gpio_poc                                  | poc_map |
| ------ | -------------- | ------- | ------------- | ----------------- | --------- | -------------- | ----------------------------------------- | ------- |
| RX0    | MAX96712(0x29) | A       | 4 channels          | EMMC_DATA2 - 406  | 0         | MAX20087(0x28) | DES0_POC_EN - 362/DES0_POC_INT - 374      | -       |
| RX1    | MAX96712(0x29) | A       | 4 channels          | EMMC_DATA3 - 407  | 0         | MAX20087(0x28) | DES1_POC_EN - 363/DES1_POC_INT - 373      | -       |
| RX2    | MAX96712(0x29) | A       | 4 channels          | EMMC_DATA4 - 408  | 0         | MAX20087(0x28) | DES2_POC_EN - 364/DES2_POC_INT - 371      | -       |
| RX3    | MAX96712(0x29) | A       | 4 channels          | EMMC_DATA5 - 409  | 0         | MAX20087(0x28) | DES3_POC_EN - 365/DES3_POC_INT - 370      | -       |
| RX4    | -              | -       | -             | -                 | 0         | -              | -                                         | -       |
| RX5    | -              | -       | -             | -                 | 0         | -              | -                                         | -       |

:::

:::doc_scope{products="RDK S600"}

The device tree configuration is as follows:

```dts
// vcon0: SerDes sensor
&vin_vcon0 {
	bus = <0>;               // I2C bus number, corresponding to i2c0
	gpio_poc = <0 362 374>;  // 0=disable, 362=DES0_POC_EN, 374=DES0_POC_INT
	gpio_des = <0 406>;      // 0=enabled, 406=DES0 PWDNB (EMMC_DATA2)
	sensor_err = <0 0 0>;    // sensor error interrupt, 0=not used
	lpwm_chn = <0 1>;         // LPWM0_DOUT0/DOUT1
	rx_phy = <1 0>;          // 1=DPHY, 0=RX0
};

// vcon1: SerDes sensor
&vin_vcon1 {
	bus = <1>;
	gpio_poc = <0 363 373>;  // 363=DES1_POC_EN, 373=DES1_POC_INT
	gpio_des = <0 407>;      // 407=DES1 PWDNB (EMMC_DATA3)
	sensor_err = <0 0 0>;
	lpwm_chn = <2 3>;         // LPWM0_DOUT2/DOUT3
	rx_phy = <2 1>;          // 2=CPHY, 1=RX1
};

// vcon2: SerDes sensor
&vin_vcon2 {
	bus = <2>;
	gpio_poc = <0 364 371>;  // 364=DES2_POC_EN, 371=DES2_POC_INT
	gpio_des = <0 408>;      // 408=DES2 PWDNB (EMMC_DATA4)
	sensor_err = <0 0 0>;
	lpwm_chn = <12 13>;      // LPWM3_DOUT0/DOUT1
	rx_phy = <1 2>;          // 1=DPHY, 2=RX2
};

// vcon3: SerDes sensor
&vin_vcon3 {
	bus = <3>;
	gpio_poc = <0 365 370>;  // 365=DES3_POC_EN, 370=DES3_POC_INT
	gpio_des = <0 409>;      // 409=DES3 PWDNB (EMMC_DATA5)
	sensor_err = <0 0 0>;
	lpwm_chn = <14 15>;      // LPWM3_DOUT2/DOUT3
	rx_phy = <2 3>;          // 2=CPHY, 3=RX3
};

// vcon4: MIPI direct-connected sensor
&vin_vcon4 {
	bus = <4>;
	gpio_poc = <0 0 0>;      // no POC for MIPI direct connection
	gpio_des = <0 0>;        // no DES for MIPI direct connection
	sensor_err = <0 0 0>;
	gpio_oth = <411>;        // sensor reset/XSHUTDN (EMMC_DATA7)
	lpwm_chn = <6>;           // LPWM2_DOUT2
	rx_phy = <1 4>;          // 1=DPHY, 4=RX4
};

// vcon5: MIPI direct-connected sensor
&vin_vcon5 {
	bus = <5>;
	gpio_poc = <0 0 0>;
	gpio_des = <0 0>;
	sensor_err = <0 0 0>;
	gpio_oth = <412>;        // EMMC_DATA_STRB
	lpwm_chn = <7>;           // LPWM2_DOUT3
	rx_phy = <1 5>;          // 1=DPHY, 5=RX5
};
```
:::

:::doc_scope{products="RDK S600"}

#### Parameter Meaning {#param-meaning-s600}

| Parameter         | Type         | Meaning                                                                                  | MIPI Direct Connection (vcon4/5) | GMSL/SerDes (vcon0-3) |
| ------------ | ------------ | ------------------------------------------------------------------------------------- | -------------------- | ---------------------- |
| `bus`        | uint32       | I2C bus number; vcon communicates with the sensor/deserializer through this bus                                       | `<4>` / `<5>`        | `<0>`~`<3>`            |
| `gpio_poc`   | array        | POC power supply control GPIO. Non-0=enabled; subsequent values are GPIO numbers                                       | `<0 0 0>` (no POC)  | `<0 362 374>`          |
| `gpio_des`   | array        | Deserializer PWDNB GPIO. 1st value 0=not used, non-0=enabled; 2nd value is the PWDNB GPIO               | `<0 0>` (no DES)    | `<0 406>`              |
| `sensor_err` | array        | sensor error interrupt line, 0 = not used                                                          | `<0 0 0>`            | `<0 0 0>`              |
| `gpio_oth`   | uint32       | Other sensor GPIO (reset/XSHUTDN), 0 = not used                                          | `<411>` / `<412>`    | Not configured                 |
| `lpwm_chn`   | uint32/array | LPWM channel number, used to trigger exposure synchronization                                                          | `<6>` / `<7>`        | Multiple groups, see remarks             |
| `rx_phy`     | array        | PHY configuration: 1st value 1=DPHY / 2=CPHY; 2nd value is the RX port number                            | `<1 4>` / `<1 5>`    | Multiple groups, see remarks             |
| `poc_map`    | uint32       | Mapping between POC and Link, 16bit                                                              | Not configured               | Not configured                 |

:::

#### How to Configure

Configuring a vcon node requires the following information (obtained from the hardware schematic and pin list):

1. **Determine the vcon port number**: Which MIPI RX the sensor is connected to; the vcon number matches the RX number.
2. **Determine the I2C bus number**: Which I2C bus the sensor/deserializer is connected to; read the i2c number from the schematic.
3. **Determine the GPIO number**: Use hb_gpioinfo and the schematic PinName to obtain the GPIO number.
   - MIPI direct connection: Only configure `gpio_oth` (sensor reset/power GPIO).
   - GMSL/SerDes: Configure `gpio_poc` (POC power supply), `gpio_des` (deserializer PWDNB), and `poc_map` (POC-Link mapping).
4. **Determine the LPWM channel**: If exposure synchronization is needed, confirm from the schematic which MFP of the deserializer the LPWM output is connected to.
5. **Determine the PHY type**: Confirm from the schematic whether it is DPHY or CPHY.

:::note
For the detailed meaning and configuration of `poc_map`, see [What is poc_map? How to configure it?](./02_hbn/02_serdes/01_debug_config.md#poc_map-是什么如何配置).
:::



**GPIO Connection and Status**

There are GPIO connections between the DES and the SoC; some GPIO states must be confirmed before debugging:

- DES's `PWDNB`: Must output 1 for it to work.
- POC's `EN` (if present): Must output 1 so the sensor is powered.

For the index of each GPIO on the SoC, refer to the GPIO documentation. GPIO can be operated with commands:

```bash
#i2cdetect -y -r 3
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- 28 -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

```bash
# DES PWDNB: control pin SENSOR8_ERR to output GPIO452=1
echo 452 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio452/direction
echo 0 > /sys/class/gpio/gpio452/value
sleep 0.1
echo 1 > /sys/class/gpio/gpio452/value
i2cdetect -y -r 3
```

```bash
# POC POC_EN: control pin DES1_POC_EN to output GPIO433=1
echo 433 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio433/direction
echo 0 > /sys/class/gpio/gpio433/value
sleep 0.1
echo 1 > /sys/class/gpio/gpio433/value
i2cdetect -y -r 3
```

```bash
# Use I2C commands to power on and off the serializer connected to the POC:
i2ctransfer -y -f 3 w1@0x28 0x01 r1
#Power off: 
i2cset -y 3 0x28 0x01 0x10
#Power on:
i2cset -y 3 0x28 0x01 0x1F
```

At this point, the serializer and sensor addresses can generally be read.

1. For a yuv sensor, the sensor's internal ISP is generally connected; the sensor address may not be readable.
2. For a raw sensor, the serializer and sensor addresses can usually be read.

```bash
# i2cdetect -y -r 3
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- 28 29 -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: 40 -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- 51 -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

### Module Hardware Information

Before bringing up the module, obtain the module's datasheet from the module vendor (or supplier) to get the following key information of interest for bring-up:

| Type          | Information                       | Example                                                                                                  | Description                         | Remarks                                |
| ------------- | -------------------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------- | ----------------------------------- |
| key component | Camera module vendor         | SUNNY                                                                                                 | Module vendor                     | Used for internal code identification                      |
|               | sensor model vendor         | Onsemi AR0820                                                                                         | Sensor vendor and model            | Library naming generally follows the sensor name            |
|               | SER serializer model             | MAX96717                                                                                              | Serializer chip model               | Confirm the deserializer used and related configuration              |
|               | Other                       | xxx.pdf                                                                                               | Camera datasheet document          | Provide the document directly if possible                  |
| sensor        | Resolution                     | 3840×2160                                                                                             | Resolution to be used for bring-up         | Must correspond to configuration                        |
|               | Frame rate                       | 30 fps                                                                                                 | Frame rate to be used for bring-up           | Must correspond to configuration                        |
|               | Data type                   | RAW12                                                                                                 | Data type to be used for bring-up       | Required for SerDes and MIPI configuration             |
|               | CFA                        | RGGB                                                                                                  | Actual pattern output by the sensor    | Required for ISP adaptation                        |
|               | HDR mode                   | HDR3 PWL12                                                                                            | Whether HDR is supported and in what way       | Required for bring-up and tuning configuration              |
|               | Other                       | 1/2 inch, etc.                                                                                           | Other information                     | Not a bring-up concern                          |
| lens          | FOV                        | HFOV: 120 / VFOV: 43.9 / DFOV: 127                                                                    | Actual module FOV               | Tuning menu adaptation                     |
|               | Other                       | 5.07, %3mm, etc.                                                                                         | Other information                     | Not a bring-up concern                          |
| PCB           | Power supply range                   | 7-16V                                                                                                 | Power supply supported by the module               | Determine whether board-level hardware is compatible                |
|               | Typical power supply                   | 12V                                                                                                   | Typical operating power supply                 | POC adaptation                            |
|               | Crystal oscillator clock (sensor)         | 25MHz                                                                                                 | Clock input of the sensor            | Needed for sensor internal PLL configuration calculation          |
|               | Crystal oscillator clock (SER)          | 25MHz                                                                                                 | Clock input of the SER               | Used inside the SER; not a major concern                |
|               | MIPI connection between sensor and SER | D0~D3 - D0~D3, CLK - CLK                                                                              | MIPI connection between sensor and SER | Mainly check whether remapping is needed              |
|               | LINK PHY                   | GMSL2 6Gbps                                                                                           | Default rate of the SER               | Link adaptation between SER and DES           |
|               | I2C address information               | sensor: 0x20, SER: 0x80, EEPROM: 0xA0                                                                 | Addresses of devices accessed via I2C           | Required for debugging configuration                        |
|               | GPIO connection                  | SER MFP0 - sensor SYS_CHECK, MFP1 - TEMP, MFP2 - FSYNC, MFP8 - RESET, MFP9 - I2C-SDA, MFP10 - I2C-SCL | GPIO between SER and Sensor    | Required for some operations: sensor reset, exposure synchronization |
|               | Schematic                       | xxx.pdf                                                                                               | Camera schematic              | Provide the document directly if possible                  |
| Mech          | Camera dimensions                | 30×67×42 mm                                                                                           | Mechanical dimensions             | Needed for vehicle installation, not a bring-up concern                |
|               | Other                       | xxx.pdf                                                                                               | Mechanical design document                 | Provide the document directly if possible                  |
| Docs          | sensor user manual            | xxx_user_guide.pdf                                                                                    | User manual describing how to use       | Preferred to have                            |
|               | sensor register manual          | xxx_datasheet.pdf                                                                                     | Register manual with detailed function descriptions     | Must have                            |
|               | SerDes manual                | xxx.pdf                                                                                               | SerDes register manual, etc.        | Must have for new SerDes; preferred to have for existing ones  |
| Demo          | sensor configuration                | ar0820_hdr3_30fps.txt                                                                                 | Configuration for the bring-up target mode and frame rate       | Must have                            |
|               | SerDes configuration                | max96717_max9296_cfg.txt                                                                              | Reference configuration for the actual SerDes used   | Preferred to have                            |

:::tip
The above information is the first preparation step for bring-up work; accurate, matching information must be obtained from the supplier. Before actual bring-up, the project can send the above requirements to the supplier to prepare in advance.
:::

### Hardware Status Confirmation

After learning the above hardware information, set up the environment and prepare for debugging:

**Connect Hardware**

:::doc_scope{products="RDK S100"}
The following uses RX4 (MAX96712-LinkA) on the S100 RDK connected to an AR0820 module as an example:
:::

:::doc_scope{products="RDK S600"}
The following uses RX0 (MAX96712-LinkA) on the S600 RDK connected to an AR0820 module as an example:
:::

For actual connection requirements, follow the specific hardware and module requirements and refer to the method above.

**Confirm Status**

After connection is complete, scan the I2C bus to check whether devices are normal.

:::doc_scope{products="RDK S100"}
S100 uses **RX4 / I2C3** as an example (POC @0x28, MAX96712 @0x29); in the commands below, `bus=3`.
:::

:::doc_scope{products="RDK S600"}
S600 uses **RX0 / I2C0** as an example (POC @0x28, MAX96712 @0x29); in the commands below, `bus=0`.
:::

The commands below uniformly use the `bus` variable, taking the value for the above platform (S100=3, S600=0):

```bash
bus=3   # S100=3 (RX4/I2C3), S600=0 (RX0/I2C0)
# Scan devices on the bus:
i2cdetect -y -r $bus
# Here there are: 0x28-MAX20087(POC), 0x29-MAX96712
```

If the DES is not recognized, check whether its `PWDNB` state has been set to 1; see the GPIO section above.

If the SER and sensor cannot be recognized, first check whether the POC power supply is normal. If not, check the hardware:

```bash
# Check the POC(MAX20087) camera voltage:
i2cset -y -f $bus 0x28 0x01 0x9f; i2cget -y -f $bus 0x28 0x06 >/dev/null
echo "POC Camera = $((`i2cget -y -f $bus 0x28 0x06` * 70))mV"
# Normally about 12V (refer to board-level hardware design), output is as follows:
# POC Camera = 11830mV
```

If the camera voltage is normal, check whether the POC `EN` state has been set to 1; see the GPIO section above.

If the power supply is normal and the SER and sensor are still not recognized, confirm whether the SerDes (Maxim) **Link rate matches**: a mismatch prevents normal Link Lock and thus I2C access. The DES rate can be modified via registers to adapt:

```bash
# For example, the Link configuration of MAX96712(0x29) as 3Gbps:
i2ctransfer -y -f $bus w4@0x29 0x00 0x10 0x11 0x11
# For example, the Link configuration of MAX9296(0x48) on other hardware as 3Gbps:
i2ctransfer -y -f $bus w3@0x48 0x00 0x01 0x01
```

Afterwards, the SER should normally be recognized. If the sensor still cannot be recognized, check whether **RESET needs to be pulled high**:

```bash
# For example, if MFP8(0x2D6) of MAX9295A is connected to the sensor's RESET, manually pull it high:
i2ctransfer -y -f $bus w3@0x40 0x02 0xd6 0x10
# You can also manually pull it low to verify (it should then be invisible at 0x18):
i2ctransfer -y -f $bus w3@0x40 0x02 0xd6 0x00
```

If everything is normal, you can now manually read and write sensor registers (refer to the specific sensor manual):

```bash
# For example, write 0x0002 to register 0x3002 of AR0820(0x18):
i2ctransfer -y -f $bus w4@0x18 0x30 0x02 0x00 0x02
# Then read:
i2ctransfer -y -f $bus w2@0x18 0x30 0x02 r2
# The value should be the value just written:
# 0x00 0x02
```

At this point the hardware status is basically OK, and coding and debugging can proceed.

:::note
The above are general confirmation steps before sensor debugging; the confirmation steps may differ slightly depending on the board. However, these confirmation actions are strongly recommended to be done in advance to avoid returning to check the hardware after debugging anomalies occur later.
GMSL sensor mclk is generally output by the serializer; HBN needs to be configured in the sensor driver code (`serial_rclk_out` / `rclk_mfp`). See [Sensor Configuration Debugging Instructions - emode_data Configuration](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/serdes/debug_config#emode_data-配置).
:::
