---
sidebar_position: 4
title: "Camera Debugging FAQ"
description: "Common Camera sensor error codes and troubleshooting directions"
---

# Camera Debugging FAQ

The following are common sensor error codes and brief troubleshooting directions:

| Error Code | Definition                  | Troubleshooting Direction                                                        |
| ------ | --------------------------- | --------------------------------------------------------------- |
| 203    | HB_CAM_INIT_FAIL            | Sensor initialization failed; possibly i2c communication failure or an unsupported sensor mode configuration |
| 205    | HB_CAM_START_FAIL           | Sensor start failed; possibly i2c communication failure or an unsupported sensor mode configuration   |
| 207    | HB_CAM_I2C_WRITE_FAIL       | Sensor i2c communication failure; see [i2c communication failure](#i2c-communication-failure)                 |
| 217    | HB_CAM_SENSOR_POWERON_FAIL  | Sensor power-on failed; possibly a sensor gpio configuration error                    |
| 218    | HB_CAM_SENSOR_POWEROFF_FAIL | Sensor power-off failed; possibly a sensor gpio configuration error                    |

## FAQ

The following are common problems and solutions during sensor bring-up:

### Table of Contents

| Category       | Issue                                     | Link                                                                                  |
| ---------- | ---------------------------------------- | ------------------------------------------------------------------------------------- |
| **I2C**    | i2c communication failure                                 | [i2c communication failure](#i2c-communication-failure)                                                                 |
| **MIPI**   | Unable to enter HS, MIPI start error            | [Unable to enter HS, MIPI start error](#unable-to-enter-hs-mipi-start-error)                         |
| **MIPI**   | MIPI error                                | [MIPI error](#mipi-errors)                                                               |
| **MIPI**   | MIPI parameter determination                            | [MIPI parameter determination](#mipi-parameter-determination)                                                       |
| **MIPI**   | How to modify the MIPI drive current                   | [How to modify the MIPI drive current](#how-to-modify-the-mipi-drive-current)                                     |
| **MIPI**   | How to view the current running status and configuration of the HOST(RX) device | [How to view the current running status and configuration of the HOST(RX) device](#how-to-view-the-current-running-status-and-configuration-of-the-hostrx-device)   |
| **MIPI**   | How to view HOST(RX) device registers             | [How to view HOST(RX) device registers](#how-to-view-hostrx-device-registers)                           |
| **MIPI**   | How to enable MIPI and CIM driver logs                 | [How to enable MIPI and CIM driver logs](#how-to-enable-logs-for-the-mipi-and-cim-drivers)                                 |
| **CIM**    | CIM debugging method (viewing cim_stat status)            | [CIM debugging method](#cim-debugging-methods)                                                                   |
| **LPWM**   | How to view the LPWM configuration                 | [How to view the LPWM configuration](#how-to-view-the-lpwm-configuration)                                 |
| **Sensor** | Sensor library check or load error            | [Sensor library check or load error](#sensor-library-check-or-load-error)                       |
| **Sensor** | Configuring the sensor as slave mode              | [Configuring the sensor as slave mode](#configuring-the-sensor-as-slave-mode)                           |
| **Image**   | Vertical stripes in dumped images                  | [Vertical stripes in dumped images](#vertical-stripes-in-dumped-images)                                   |
| **Gain**   | Gain index value and gain ratio reference table            | [Gain index value and gain ratio reference table](#gain-index-and-gain-ratio-reference-table)                       |
| **AE/AWB** | AE/AWB verification                              | [AE/AWB verification](#aeawb-verification)                                                            |


---

## I2C

### i2c communication failure

Use the i2cdetect command to probe the bus ID. If the sensor on the i2c bus can be detected, the sensor connection is normal, as shown below:

  ![i2cdetect output detecting the sensor on the i2c bus](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-1.png)

The logcat output shows logs related to sensor init error and i2c communication failure:

  ![logcat output showing sensor init error and i2c communication failure logs](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-3.png)

**Troubleshooting:**

**Hardware troubleshooting:**
1. Check whether the camera module connection is normal
2. Check the GPIO configuration:
   - reset gpio
   - pwd (sensor xshutdown) gpio
   - power_en gpio
   - mclk
   - Measure with a multimeter and an oscilloscope to rule out each item
3. Check the module power supply:
   - Check the module pin list or schematic
   - Measure the power supply conditions, which may include 3.0V/2.8V/1.8V/1.2V, etc.
4. Check the I2C signals:
   - Ensure I2C SDA and SCLK are pulled up, generally to 1.8V
   - The default SCLK is 100K; ensure it meets the sensor I2C rate requirement, otherwise modify the default I2C rate in dts
5. Check MCLK:
   - Ensure the mclk crystal pin has a waveform, generally 24M or 27M
6. Check the power-on sequence:
   - Ensure the sensor power-on sequence meets the sensor spec requirements

**Software troubleshooting:**
1. Check the I2C configuration:
   - Whether the I2C number matches the actual hardware configuration
   - Whether the I2C addr matches the actual hardware configuration
2. Check the DTS binding:
   - MIPI host and I2C number are bound in the dts
   - For example, if mipi host0 uses I2C number 4, the bus bound in dts must match the actual one

---


## MIPI

### Unable to Enter HS, MIPI start error


If MIPI fails to enter HS, the following possibilities may exist:

  ![Error log of MIPI failing to enter HS](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-4.jpg)

**Possible causes:**

**1. The sensor is not outputting a stream normally**
- **Slave mode:**
  - The sensor is in slave mode and requires an external trigger signal to output a stream normally
  - Check the trigger signal configuration and measure whether the trigger signal is generated
- **Master mode:**
  - Sensor start automatically writes registers to the sensor and actively outputs a stream
  - Measure the MIPI data lane with an oscilloscope to determine whether there is data
  - If there is no data, confirm whether the stream_on_setting stream-on registers are configured correctly

**2. The sensor outputs a stream prematurely**
- The sensor setting may contain stream-on configuration, so the sensor outputs a stream on its own after sensor init
- This case does not meet the MIPI timing requirements; comment out the stream-on configuration in the sensor setting and output the stream in sensor_start
    ```c
    static uint32_t sc230ai_linear_init_setting[] = {
        ....
        // 0x0100,0x01,  // At the end of the setting, do not include stream-on configuration
    }
    static uint32_t sc230ai_stream_on_setting[] = {
        0x0100,0x01,
    };
    ```
- If the sensor characteristics require stream-on configuration in the sensor setting, you need to manually skip the HS check

**How to skip the HS check:**

**Temporary debugging (shell command):**
```shell
# Note: replace mipi host with the corresponding port number
echo 1 > /sys/class/vps/mipi_host0/param/stop_check_instart
```

**Integrate into code:**
```c
static mipi_config_t mipi_config = {
	.rx_enable = 1,
	...
	.rx_ex_mask = 0x40,
	.rx_attr_ex = {
		.stop_check_instart = 1,
	}
};
```

### MIPI Errors


**MIPI PHY Fatal error**

  ![MIPI PHY Fatal error log](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-5.png)

A MIPI PHY fatal error is a MIPI physical-layer error, indicating a transmission problem between the sensor and the SoC MIPI PHY. Possible causes are as follows:

1. Incorrect MIPI clk configuration; see [MIPI parameter determination](#mipi-parameter-determination)
2. Incorrect MIPI settle configuration; see [MIPI parameter determination](#mipi-parameter-determination)

### MIPI Parameter Determination


#### Framelength (VTS)

**Definition:**
- Frame length: the number of lines the camera exposes in one frame
- Includes the active height and the number of lines in the blanking area (VBlank)

**How to obtain:**
1. **Register read (recommended):**
   - The sensor spec generally provides a register for reading the frame length
   - After the sensor is initialized, read this register and print it
2. **Oscilloscope measurement:**
   - If the sensor spec does not provide it, you need to actually measure the MIPI data pin; a typical oscilloscope measurement is shown below:

  ![Oscilloscope measurement of the MIPI data pin waveform](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-8.png)

   - The signal in the blue circle is the active signal: 32ms; the signal in the red circle is the blanking signal, length: 68ms; the total length is: 100ms
   - With an image height of 1080, transmitting 1080 pixels took 32ms; including the pixels transmitted during blanking, we can calculate:
   - framelength = 1080 * 100 / 32 = 3375

#### Linelength (HTS)

**Definition:**
- Line length: the number of pixels the camera exposes in one line
- Includes the active width and the width of the blanking area (HBlank)

**How to obtain:**
1. **Register read (recommended):**
   - The sensor spec generally provides a register for reading the line length
   - After the sensor is initialized, read this register and print it
2. **Oscilloscope measurement:**
   - If the sensor spec does not provide it, you need to actually measure the MIPI data pin; a typical oscilloscope measurement is shown below:

  ![Oscilloscope measurement of the MIPI data pin waveform](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-9.png)

   - The signal in the blue circle is one line of active data, length 24.2us; the signal in the red circle is the blanking signal, length: 5.4us; the total length is 24.2 + 5.4 = 29.6us
   - With an image width of 1920, transmitting 1920 pixels took 24.2us; including the pixels transmitted during blanking, we can calculate:
   - linelength = 1920 * 29.6 / 24.2 = 2348

#### MIPI CLK

**Description:**
- The sensor is the MIPI TX side and the SoC is the MIPI RX side
- MIPI clk is determined by the sensor side; the configuration can generally be obtained from the sensor vendor's FAE

**Configuration rules:**
- MIPI clk uses double-edge sampling and is 2 times the actual physical frequency (or the signal frequency measured on an oscilloscope)
- And it is the sum of the clk of multiple lanes
- Calculation formula: `mipi clk = 2 * lane 数量 * 物理 clk`
- Example: 2-lane sensor configuration, where the physical clk of each lane is 500M
- Then: `mipi clk = 2 * 2 * 500M = 2000M`; fill in 2000 in the configuration
- If hardware conditions permit, you can also measure with a differential oscilloscope

#### Settle

**Definition:**
- Settle is a concept in the MIPI protocol; first, a brief introduction to the settle signal:

  ![MIPI settle signal timing diagram](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-10.png)

- When MIPI transitions from LP to HS, there may be a pulse on the hardware signal
- The MIPI receiver needs to delay by settle time to avoid this pulse, then turn on the receiver to receive MIPI data
- The SETTLE value consists of prepare and part of the zero signal, as shown in the figure above

**How to obtain:**

**1. Use the default value:**
- You can use the default value 0; the MIPI driver automatically calculates a settle value that works

**2. Trial and error:**
- The settle value is a range [0-120]
- If set incorrectly, a MIPI phy_fatal error is reported, similar to the figure below:

  ![MIPI PHY Fatal error when settle is set incorrectly](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-5.png)

- Therefore we can find the range by trial and error
- During general debugging, try values between 0 and 120; values below some value A report this error, and values above some value B also report this error; then take the middle value of [A B] for settle

**3. Actual measurement:**
- You can use an oscilloscope to capture the MIPI data lane transition from LP to HS (the D+ and D- lanes need to be measured simultaneously), and directly measure the value corresponding to the settle duration from the waveform; a typical oscilloscope measurement is shown below:

  ![Oscilloscope measurement of the MIPI LP to HS transition waveform](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-11.png)

    - In the blue circle: hs-preapre = 14ns
    - In the red circle: hs-zero = 154ns
    - Unit time UI = 1s / (MIPI physical single-lane clk / 2) = 1s / (405M / 2) = 4.94 ns
    - min = prepare / UI = 14 / 4.94 = 3 UI
    - max = (prepare + zero) / UI = (154 + 14) / 4.94 = 34 UI
    - settle = (min+max) / 2 = 19 UI

### How to Modify the MIPI Drive Current


**Description:**
- As the MIPI RX side, the SoC cannot modify the MIPI drive current
- It needs to be modified on the MIPI TX side (sensor side); please consult the sensor FAE


### How to View the Current Running Status and Configuration of the HOST(RX) Device


**View running status:**
```shell
cat /sys/class/vps/mipi_host0/status/info
```

**View configuration (configuration delivered at init):**
```shell
cat /sys/class/vps/mipi_host0/status/cfg
```

### How to View HOST(RX) Device Registers


**Method:**
- Dump registers via sysfs for convenient debugging

```shell
cat /sys/class/vps/mipi_host0/status/regs
```
### How to Enable Logs for the MIPI and CIM Drivers


```shell
# Change to the corresponding mipi host port
# Output mipi debug info to pr_debug
echo 1 > /sys/class/vps/mipi_host0/param/dbg_value

# Enable MIPI debug prints
echo "file hobot_mipi_host.c +p" > /sys/kernel/debug/dynamic_debug/control
echo "file hobot_mipi_host_ops.c +p" > /sys/kernel/debug/dynamic_debug/control

# Enable CIM debug prints
echo "file hobot_cim_handler.c +p">/sys/kernel/debug/dynamic_debug/control

# Note: To print to the serial port, set the kernel console log level to INFO or higher, e.g.:
echo 8 > /proc/sys/kernel/printk
```

## CIM

### CIM Debugging Methods

sysfs provides CIM debugging nodes for debugging; the specific directories are:

```text
cim0:/sys/class/vps/vin0_src/
cim1:/sys/class/vps/vin1_src/
cim2:/sys/class/vps/vin2_src/
cim3:/sys/class/vps/vin3_src/
cim4:/sys/class/vps/vin4_src/
cim5:/sys/class/vps/vin5_src/
```

The main node is cim_stat, used to view the access configuration, interrupt counts, and buffer queue rotation of each flow:

```text
------------------- flow0 info -------------------
source_input:   mipi:1 test_pattern:0 ddr_in:0                        # cim input mode: mipi or tp or ddrin
                mipi_rx:1 vc_index:0 ipi_channels:1                   # connected mipirx index, ipi index, number of ipi
                input_size: 640x480 format 0x2c                       # input size, format
online_output:  isp_flyby:0 pym_flyby:0                               # whether to enable online output

main_channel:   ddr_en:0 rawds_en:0 format:0x0 pack_mode:0 bufnum:0   # whether main path enables ddr output and its parameters
                roi_en:0 x:0 y:0 width:0 height:0                     # whether main path enables roi channel and its roi configuration

roi_channel:    roi_en:0 x:0 y:0 width:0 height:0                     # whether ROI path is enabled and its roi configuration

emb_channel:    emb_en:0 emb_dep:0 emb_width:0 emb_height:0           # whether EMB path is enabled and its attributes
                roi_en:0 x:0 y:0 width:0 height:0                     # whether EMB path roi function is enabled and its roi configuration

statistics:     fs_cnt:1 fe_cnt:1 ipi_drop_cnt:0 drop_done_cnt:0        # number of fs/fe interrupts, overflow count
                w_err_cnt:0 h_err_cnt:0 emb_size_error_cnt:0            # size error interrupt status
                main:   dma_done_cnt:0 dma_drop_cnt:0 dma_disable_cnt:0 # main path dma interrupt status
                        buf queue: free0 request4 process2 done0 used0  # path buffer queue rotation status
                roi :   dma_done_cnt:0 dma_drop_cnt:0 dma_disable_cnt:0 # ROI path dma interrupt status
                        buf queue: free0 request4 process2 done0 used0  # path buffer queue rotation status
                emb :   dma_done_cnt:0 dma_drop_cnt:0 dma_disable_cnt:0 # EMB path dma interrupt status
                        buf queue: free0 request4 process2 done0 used0  # path buffer queue rotation status

------------------- flow1 info -------------------
------------------- flow2 info -------------------
------------------- flow3 info -------------------
```

If fs_cnt / fe_cnt do not increase, frames are not arriving; check MIPI and the sensor upstream. If w_err_cnt / h_err_cnt increase, the actual image width/height does not match the configuration. If used does not drop back for a long time, the application side has not returned frames.

### How to View the LPWM Configuration


```shell
# View the lpwm configuration node
root@ubuntu:~# find / -name lpwm_config_info
/sys/devices/platform/soc/370f1000.lpwm1/lpwm_config_info
/sys/devices/platform/soc/370f0000.lpwm0/lpwm_config_info
/sys/devices/platform/soc/370f2000.lpwm2/lpwm_config_info


# View the current lpwm configuration, using lpwm0 as an example
root@ubuntu:~# cat /sys/devices/platform/soc/370f0000.lpwm0/lpwm_config_info
core    source  offset  period  duty_time       threshold       adjust_step     occupied
0       0       10      33333   100     0       0       CAMSYS
1       0       0       0       0       0       0       CAMSYS
2       0       0       0       0       0       0       CAMSYS
3       0       0       0       0       0       0       CAMSYS
```


---

## Sensor

### Sensor Library check or load error


A sensor library check error indicates a problem with the sensor driver

  ![sensor library check error log](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-6.jpg)

**Possible causes:**

**1. Compilation issues:**
- The sensor failed to compile or did not compile properly, yet was pushed to the board for loading

**2. Framework issues:**
- It compiles properly but was not written according to the HBN framework
- The sensor driver must be written according to the rules for adding sensor driver files

### Configuring the Sensor as Slave Mode


**Description:**
- If the sensor works in slave mode, it requires an external trigger signal to expose normally and output image data

**Configuration key points:**

**1. Trigger signal:**
- Depending on customer requirements, the trigger signal can come from:
  - the FSYNC signal output by another sensor in master mode
  - the signal output by an SoC LPWM pin
- For trigger signal requirements (such as high/low level and minimum pulse width), please consult the sensor vendor's FAE

**2. Sensor setting:**
- When the sensor works in slave mode, the corresponding init setting needs to be modified
- The power on/power off setting, etc. may need to be modified
- Please consult the sensor vendor's FAE

**3. Handling when there is no trigger signal:**
- After configuration, if there is no trigger signal, the sensor cannot output images normally
- MIPI may report an error that it cannot enter HS
- You can configure the MIPI nocheck property as follows:

  ![MIPI nocheck property configuration example](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/5-7-3-7.png)

Or use the echo command to set the nocheck property:
```shell
# Use host0/rx0 as an example; replace with the actual mipi rx port
echo 1 > /sys/class/vps/mipi_host0/param/nocheck
```

### How to Configure a YUV Sensor?
**YUV data arrangement**
- planar: Y, U, and V data are placed separately in 3 locations, forming 3 planes.
- semi-planar: Y data is separate, and UV data is stored together, forming 2 planes.
- packed: YUV data is packed together; whether Y, U, or V data individually, the addresses are not contiguous.

**YUV naming conventions**
- YUVxxxP, YUVxxxSP: for example, YUV422P, YUV420SP. These are defined according to the planar, semi-planar, and packed types. planar is P; note that the order is always Y first, U in the middle, and V last. semi-planar is SP; note that the order is always Y first and UV last.
- Ixxx: for example, I422, I420. Another name for planar; I422 is YUV422P, and I420 is YUV420P.
- NVxx, YVxx: for example, NV12, NV21, NV16, YV12. NV indicates semi-planar, and 12 indicates the actual bits occupied by one pixel. NV12 is YUV420SP; each pixel occupies 1 Y (8Bit) + 1/4 UV (8 * 2 / 4 = 4bit) = 12bits.


To add a YUV sensor, first determine the specific output format configured on the YUV sensor. The following formats are currently supported:
- 8bit YUV422SP (semi-planar): also called NV16; Y occupies a separate area, and U and V are placed adjacent to each other in one area, with U before V, i.e., YYYYYYY.......UVUVUVUV......; in the sensor and mipi configuration, set format to 0x1E, pack_mode to 2, and stride to 1 times the width.
- 8bit YUV422P (packed): also called YUYV422, YUV 4:2:2 sampling; YUV share one area and are stored interleaved by pixel, such as YUVYUVYUVYUV; in the sensor and mipi configuration, set format to 0x1E, pack_mode to 1, and stride to 2 times the width.
- 8bit YUV420SP (semi-planar): also called NV12; Y occupies a separate area, and U and V are placed adjacent to each other in one area, with U before V, i.e., YYYYYYY.......UVUVUVUV......; in the sensor and mipi configuration, set format to 0x18, pack_mode to 2, and stride to 1 times the width.

For other YUV formats, please contact the sensor vendor's FAE for support.

Note that after a YUV sensor is connected to MIPI, data is dumped directly from CIM to DDR. If downstream modules are needed, you must bypass the isp module (because the isp only supports RAW input), bind CIM directly to vse or downstream modules, and the sensor image quality is guaranteed by the sensor module itself; the SoC side cannot perform image tuning through the isp.


---

## Image

### Vertical Stripes in Dumped Images


The output image shows regular black vertical stripes; the log and image are shown below:

  ![Screenshot of regular black vertical stripes phenomenon](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/image_20260105-132939.png)

  ![Screenshot of regular black vertical stripes phenomenon](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/image_20260105-133227.png)

**Cause:**
1. A group of DATA LANE P/N is connected in reverse
2. MIPI data is split by byte for transmission across lanes, then reassembled for parsing
3. Any problem with a DATA LANE reports a CRC issue
4. If only one LANE has the reversed connection, the output image shows the regular vertical stripes described above (1 abnormal byte value every few bytes)

**Solution:**
- Check the hardware connections and confirm whether the DATA LANE P/N is connected correctly

## Gain Index and Gain Ratio Reference Table


1. The ISP (image signal processor) 3A (auto exposure / auto white balance / auto focus) algorithm needs to control the sensor gain. However, the ISP and the sensor use different gain representations:
2. ISP gain is expressed as a **ratio** (such as 1x, 2x, 4x, 255x), and converts the ratio into a **0-255 index value** passed to the sensor driver

The conversion formula is as follows:
x = 32 * log₂(gain)

The following is the reference table of gain index values and ISP gain ratios:

| Index (x) | Gain Ratio | Index (x) | Gain Ratio | Index (x) | Gain Ratio | Index (x) | Gain Ratio |
| -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| 0        | 1.000    | 64       | 4.000    | 128      | 16.000   | 192      | 64.000   |
| 1        | 1.022    | 65       | 4.088    | 129      | 16.350   | 193      | 65.401   |
| 2        | 1.044    | 66       | 4.177    | 130      | 16.708   | 194      | 66.834   |
| 3        | 1.067    | 67       | 4.269    | 131      | 17.074   | 195      | 68.297   |
| 4        | 1.091    | 68       | 4.362    | 132      | 17.448   | 196      | 69.792   |
| 5        | 1.114    | 69       | 4.458    | 133      | 17.830   | 197      | 71.321   |
| 6        | 1.139    | 70       | 4.555    | 134      | 18.221   | 198      | 72.882   |
| 7        | 1.164    | 71       | 4.655    | 135      | 18.620   | 199      | 74.478   |
| 8        | 1.189    | 72       | 4.757    | 136      | 19.027   | 200      | 76.109   |
| 9        | 1.215    | 73       | 4.861    | 137      | 19.444   | 201      | 77.776   |
| 10       | 1.242    | 74       | 4.967    | 138      | 19.870   | 202      | 79.479   |
| 11       | 1.269    | 75       | 5.076    | 139      | 20.305   | 203      | 81.219   |
| 12       | 1.297    | 76       | 5.187    | 140      | 20.749   | 204      | 82.998   |
| 13       | 1.325    | 77       | 5.301    | 141      | 21.204   | 205      | 84.815   |
| 14       | 1.354    | 78       | 5.417    | 142      | 21.668   | 206      | 86.672   |
| 15       | 1.384    | 79       | 5.536    | 143      | 22.143   | 207      | 88.570   |
| 16       | 1.414    | 80       | 5.657    | 144      | 22.627   | 208      | 90.510   |
| 17       | 1.445    | 81       | 5.781    | 145      | 23.123   | 209      | 92.492   |
| 18       | 1.477    | 82       | 5.907    | 146      | 23.629   | 210      | 94.517   |
| 19       | 1.509    | 83       | 6.037    | 147      | 24.147   | 211      | 96.587   |
| 20       | 1.542    | 84       | 6.169    | 148      | 24.675   | 212      | 98.701   |
| 21       | 1.576    | 85       | 6.304    | 149      | 25.216   | 213      | 100.863  |
| 22       | 1.610    | 86       | 6.442    | 150      | 25.768   | 214      | 103.071  |
| 23       | 1.646    | 87       | 6.583    | 151      | 26.332   | 215      | 105.328  |
| 24       | 1.682    | 88       | 6.727    | 152      | 26.909   | 216      | 107.635  |
| 25       | 1.719    | 89       | 6.874    | 153      | 27.498   | 217      | 109.992  |
| 26       | 1.756    | 90       | 7.025    | 154      | 28.100   | 218      | 112.400  |
| 27       | 1.795    | 91       | 7.179    | 155      | 28.715   | 219      | 114.861  |
| 28       | 1.834    | 92       | 7.336    | 156      | 29.344   | 220      | 117.377  |
| 29       | 1.874    | 93       | 7.497    | 157      | 29.987   | 221      | 119.947  |
| 30       | 1.915    | 94       | 7.661    | 158      | 30.643   | 222      | 122.573  |
| 31       | 1.957    | 95       | 7.829    | 159      | 31.314   | 223      | 125.257  |
| 32       | 2.000    | 96       | 8.000    | 160      | 32.000   | 224      | 128.000  |
| 33       | 2.044    | 97       | 8.175    | 161      | 32.701   | 225      | 130.803  |
| 34       | 2.089    | 98       | 8.354    | 162      | 33.417   | 226      | 133.667  |
| 35       | 2.134    | 99       | 8.537    | 163      | 34.148   | 227      | 136.594  |
| 36       | 2.181    | 100      | 8.724    | 164      | 34.896   | 228      | 139.585  |
| 37       | 2.229    | 101      | 8.915    | 165      | 35.660   | 229      | 142.642  |
| 38       | 2.278    | 102      | 9.110    | 166      | 36.441   | 230      | 145.765  |
| 39       | 2.327    | 103      | 9.310    | 167      | 37.239   | 231      | 148.957  |
| 40       | 2.378    | 104      | 9.514    | 168      | 38.055   | 232      | 152.219  |
| 41       | 2.430    | 105      | 9.722    | 169      | 38.888   | 233      | 155.552  |
| 42       | 2.484    | 106      | 9.935    | 170      | 39.739   | 234      | 158.958  |
| 43       | 2.538    | 107      | 10.152   | 171      | 40.610   | 235      | 162.439  |
| 44       | 2.594    | 108      | 10.375   | 172      | 41.499   | 236      | 165.995  |
| 45       | 2.650    | 109      | 10.602   | 173      | 42.408   | 237      | 169.630  |
| 46       | 2.709    | 110      | 10.834   | 174      | 43.336   | 238      | 173.345  |
| 47       | 2.768    | 111      | 11.071   | 175      | 44.285   | 239      | 177.140  |
| 48       | 2.828    | 112      | 11.314   | 176      | 45.255   | 240      | 181.019  |
| 49       | 2.890    | 113      | 11.561   | 177      | 46.246   | 241      | 184.983  |
| 50       | 2.954    | 114      | 11.815   | 178      | 47.258   | 242      | 189.034  |
| 51       | 3.018    | 115      | 12.073   | 179      | 48.293   | 243      | 193.173  |
| 52       | 3.084    | 116      | 12.338   | 180      | 49.351   | 244      | 197.403  |
| 53       | 3.152    | 117      | 12.608   | 181      | 50.431   | 245      | 201.726  |
| 54       | 3.221    | 118      | 12.884   | 182      | 51.536   | 246      | 206.143  |
| 55       | 3.292    | 119      | 13.166   | 183      | 52.664   | 247      | 210.657  |
| 56       | 3.364    | 120      | 13.454   | 184      | 53.817   | 248      | 215.269  |
| 57       | 3.437    | 121      | 13.749   | 185      | 54.996   | 249      | 219.983  |
| 58       | 3.513    | 122      | 14.050   | 186      | 56.200   | 250      | 224.800  |
| 59       | 3.589    | 123      | 14.358   | 187      | 57.431   | 251      | 229.723  |
| 60       | 3.668    | 124      | 14.672   | 188      | 58.688   | 252      | 234.753  |
| 61       | 3.748    | 125      | 14.993   | 189      | 59.973   | 253      | 239.893  |
| 62       | 3.830    | 126      | 15.322   | 190      | 61.287   | 254      | 245.146  |
| 63       | 3.914    | 127      | 15.657   | 191      | 62.629   | 255      | 250.514  |


  ![Gain index value and gain ratio correspondence table](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/camera_faq/image_16431638886864.png)

## AE/AWB Verification

### Verification Steps


I. Verification Requirements
1. AE (Auto Exposure)
Confirm that the exposure and gain register values written to the sensor meet the datasheet (Spec) requirements.
2. AWB (Auto White Balance)
If the sensor supports writing AWB registers, confirm that the written values meet the datasheet requirements.

II. ISP AE Adjustment Mechanism

1. After the sensor exposes and outputs an image, the SoC ISP receives one frame of data.
2. The ISP first collects brightness statistics for the frame.
3. An AE Target (target brightness value) is preset in ISP Tuning.
4. If the statistical brightness differs from the AE Target, the ISP AE algorithm calculates a new exposure time and gain value, and writes them to the sensor through the driver.
5. Adjustment continues until the statistical brightness approaches the AE Target.
6. Changes in ambient brightness trigger this adjustment process again.

III. Practical Verification Steps
1. Refer to [hbplayer and tuning_tool User Guide](/Advanced_development/multimedia_development/multimedia_api/isp_tuning_guide/hbplayer_tuning_tool).
2. Switch the AE mode to Manual so you can observe and control the adjustment process.

3. Set aGain, dGain, and integrationTime values yourself for verification.

4. Then check the sensor register values through prints in the sensor driver (which you need to add yourself), or using the i2ctransfer tool, and confirm whether the register values written to the sensor meet the spec requirements.
