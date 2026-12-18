---
title: "3 Application Scenario Introduction"
description: "Time synchronization application scenarios: sample source directory and build, multi-camera synchronization configuration, camera and lidar time alignment synchronization, lidar and IMU synchronization"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 3 Application Scenario Introduction

## Multi-Camera Synchronization

### Multi-Camera Synchronization Configuration

#### LPWM Configuration Calculation

The LPWM trigger source is PPS, with a common period of 1s. After receiving a trigger signal, LPWM first applies an offset time shift, then outputs a continuous square wave whose period and active level time are determined by the configuration. When the next trigger signal arrives, the offset and wave output repeat.

The offset setting depends on the sensor fps. If the fps cannot divide 1s evenly, an offset must be set; otherwise the offset is set to 0.

In a common scenario with a 30 fps sensor, period should be set to 1s/fps = 33333us. After running 30 frames, the sensor has elapsed 999,990us, leaving a 10us gap to the next PPS trigger, so offset should be set to 10us (at least 10us, and at most period - duty_time us; to be safe, add 1 to the calculated offset), otherwise lpwm will emit 31 square waves within 1s.

Due to hardware or peripheral differences, PPS may fall into the high-level region. If the slow synchronization feature is disabled, or after slow synchronization succeeds and the high-level region must be traversed before entering the next trigger period (i.e., offset is recalculated), the number of LPWM waveforms within a trigger period may not reach the expected count, causing the sensor frame rate under exposure sync to be lower than expected. You can increase offset appropriately to ensure PPS always falls into the low-level region and outputs the expected waveform.

```text
Period = 1000000 / fps
Offset = 1000000 - Period * fps + 1
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/camsys/lpwm_01.png" alt="LPWM diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

##### Recommended Configurations

| Scenario | trigger_source | trigger_mode | duty_time | offset | period |
|---------|----------------|--------------|-----------|--------|--------|
| All 30 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 33333 |
| All 25 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 40000 |
| 12.5/25 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 80000/40000 |
| 30/10 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 33333/100000 |

#### Multi-Camera Synchronization Connection

For a single-S100 camera deployment, the typical connection is as follows:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_02.png" alt="Multi-camera synchronization connection diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Where:

- The S100 trigger source can come from an external GPS device or network ETH PPS.
- The MCU and S100 can also be synchronized.
- Different LPWMs within the same S100 can use the same sync source for synchronization.
- Different DES can connect to different LPWM channels.
- SerDes can transparently forward the LPWM signal to the Sensor side through the reverse channel on the Link cable, connecting it as FSYNC for synchronous triggering.

#### LPWM Trigger Source Selection

The LPWM module offers multiple trigger sources. For the hardware connection above, several sources are still available; refer to [LPWM Recommended Configurations](#recommended-configurations).

This scheme uses Acore ETH PPS0 as the LPWM trigger source:

- It uses network time synchronization just like the Lidar, so PHC time can be used as the unified time axis.
- Acore ETH PPS has the smallest error and is recommended as the first choice.

When using the Acore ETH PPS0 synchronization source in fixed mode, its rising edge has a fixed offset of 536.871ms relative to the whole PPS second, so the offset must be calculated and configured as needed during use. For more, see [Acore ETH PPS Description](../01_hardware.md#Acore_Eth_PPS).

#### Camera Sync Mode Selection

Sensor exposure output generally has Master mode (actively outputs exposure; once streaming starts, frames are output automatically according to configuration) and Slave mode (waits for trigger exposure output; outputs only after triggering). Normal operation uses Master mode by default, while synchronized output uses Slave mode.

The following uses the AR0820 module as an example to describe Slave mode:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_05.png" alt="AR0820 module Slave mode timing diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Slave mode also has multiple synchronization methods. The commonly used one is shutter sync: this mode outputs frames at a fixed time after triggering (guaranteeing FS timestamp alignment) and does not lose the trigger signal (i.e., a trigger arriving during frame output is not ignored).

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_06.png" alt="shutter sync mode timing diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The configuration is as follows:

```text
// See: source/hobot-camera/drivers/sensor/ar0820/inc/ar0820_setting.h
uint16_t ar0820_trigger_standard_setting[] = {
    //0x301A, 0x0058, // RESET_REGISTER_RESET,RESET_REGISTER_STDBY_EOF
    0x301A, 0x0958, // RESET_REGISTER_GPI_EN, FORCED_PLL_ON
    0x31C6, 0x2000, // MASK_FRAMER_STANDBY
    0x30B0, 0x8100, // PIXCLK_ON
    0x30CE, 0x0000, // TRIGGER STANDARD MODE
    0x30CE, 0x0000, // TRIGGER STANDARD MODE
};
uint16_t ar0820_trigger_shutter_sync_setting[] = {
    //0x301A, 0x0058, // RESET_REGISTER_RESET,RESET_REGISTER_STDBY_EOF
    0x301A, 0x095C, // RESET_REGISTER_GPI_EN, FORCED_PLL_ON, STREAM
    0x31C6, 0x2000, // MASK_FRAMER_STANDBY
    0x30B0, 0x8100, // PIXCLK_ON
    0x30CE, 0x0120, // TRIGGER SHUTTER SYNC MODE
    0x30CE, 0x0120, // TRIGGER SHUTTER SYNC MODE
};
uint16_t ar0820_trigger_gpio_setting[][8] = {
    {
        0x340A, 0x00EE, // GPIO0_INPUT_ENABLE
        0x340A, 0x00EE, // GPIO0_INPUT_ENABLE
        0x340C, 0x0002, // GPIO_ISEL
        0x340E, 0x2100, // GPIO_OSEL
    },
    {
        0x340A, 0x00DD, // GPIO1_INPUT_ENABLE
        0x340A, 0x00DD, // GPIO1_INPUT_ENABLE
        0x340C, 0x0008, // GPIO_ISEL
        0x340E, 0x2100, // GPIO_OSEL
    },
    {
        0x340A, 0x00BB, // GPIO2_INPUT_ENABLE
        0x340A, 0x00BB, // GPIO2_INPUT_ENABLE
        0x340C, 0x0020, // GPIO_ISEL
        0x340E, 0x2010, // GPIO_OSEL
    },
    {
        0x340A, 0x0077, // GPIO3_INPUT_ENABLE
        0x340A, 0x0077, // GPIO3_INPUT_ENABLE
        0x340C, 0x0080, // GPIO_ISEL
        0x340E, 0x0210, // GPIO_OSEL
    },
};
```

In actual use, enable the synchronization feature according to the config_index bits (the sensor library must have the corresponding implementation).

:::info Note

The above is only an example for AR0820; other cameras are similar. The main configurations for camera synchronization here are:

- Slave mode: configure the module's SYNC mode according to actual requirements.
- FSYNC selection: select a normal GPIO as FSYNC according to the module's actual hardware connection.
:::

For Camera FSYNC signal output, different modules may have different characteristics, such as:

- The FSYNC signal is only used to align exposure output and cannot control the frame rate, so the LPWM period must match the actual frame rate.
- The module may be pure Slave mode that outputs no frames without FSYNC, or FSYNC may only be used for alignment so frames are still output without FSYNC.
- Note the choice of sync mode: exposure sync or output sync.
- For exposure sync, the exposure instant is synchronized; after exposure completes, the frame is read out directly, so output time is affected by exposure time and timestamps may not be completely consistent.
- For output sync, the frame is read out at the same specified instant after exposure, guaranteeing consistent timestamps. This scheme uses output sync.
- Different modules may have different exposure times, so output timestamps may be inconsistent after synchronization completes.

#### Camera Configuration

The following is the synchronization configuration for a single AR0820:

```c
static camera_config_t ar0820std_camera_config = {
	.name = "ar0820std",
	.addr = 0x10,
	.eeprom_addr = 0x53,
	.serial_addr = 0x42,
	.sensor_mode = 0x5,
	.fps = 30,
	.width = 3840,
	.height = 2160,
	.extra_mode = 5,
	.config_index = 512,
	.end_flag = CAMERA_CONFIG_END_FLAG,
};

static poc_config_t g_poc_cfg[] = {
{
	.addr = 0x28,
	.end_flag = POC_CONFIG_END_FLAG,
},
};

static deserial_config_t ar0820std_deserial_config = {
	.name = "max96712",
	.link_desp[0] = "ar0820std:5@512",
	.addr = 0x29,
	/* MFP5 = FSIN trigger input on MAX96712 */
	.gpio_mfp[CAMERA_DES_GPIO_TRIG0] = 5,
	.poc_cfg = &g_poc_cfg[0],
	.end_flag = DESERIAL_CONFIG_END_FLAG,
};
```

Here, synchronization is mainly enabled through bit9 (+512) of config_index:

```c
static camera_config_t ar0820std_camera_config = {
	.config_index = 512,	/* bit9: enable synchronization */
};
```

The trig_pin under Deserial configures the MFP index to which LPWM is connected on the hardware. The deserial library must provide corresponding support, and it is used in sensor configuration through `gpio_mfp`:

```c
static deserial_config_t ar0820std_deserial_config = {
	.gpio_mfp[CAMERA_DES_GPIO_TRIG0] = 5,
};
```

- If one LPWM triggers multiple cameras simultaneously, only one MFP index needs to be configured; all lanes use MFP5: `gpio_mfp[CAMERA_DES_GPIO_TRIG0]`～`[CAMERA_DES_GPIO_TRIG3]` are all 5.
- If multiple LPWMs trigger different cameras separately, configure different MFP indices for each Link, for example Link A uses MFP5 and Link B uses MFP14: `gpio_mfp[CAMERA_DES_GPIO_TRIG0] = 5`, `gpio_mfp[CAMERA_DES_GPIO_TRIG1] = 14`.

#### trigger Configuration

LPWM configuration is done in `vin_node_attr_t.lpwm_attr` of the sensor configuration. An example is shown below; for more, see [LPWM Configuration Item Description](../01_hardware.md#lpwm-configuration-item-description):

```c
static vin_node_attr_t ar0820std_vin_node_attr = {
	.lpwm_attr = {
		.lpwm_chn_attr = {
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
		},
	},
};
```

If trigger_mode is 1 and trigger_source is 8, ETH PPS0 is used for synchronization.

#### Quick Example

Camera synchronization has no standalone function API; it is implemented through sensor configuration files + LPWM configuration. The minimal configuration flow is as follows (using AR0820 + ETH PPS0 trigger at 30 fps as an example):

1. **Configure the Camera to Slave/Shutter Sync mode**: In the sensor configuration, add 512 (bit9) to `config_index` to enable synchronization; in `deserial_config_t`, configure the MFP index connected to LPWM via `gpio_mfp[CAMERA_DES_GPIO_TRIGn]`.
2. **Configure LPWM output**: Configure `trigger_source=8` (ETH PPS0), `trigger_mode=1` (external trigger), `period=33333us` (1s/30 fps), and `offset` according to the formula `1000000 - period * fps + 1`.
3. **Load the configuration and start streaming**: The configuration file is loaded with the sensor library; LPWM outputs a square wave triggered by PPS, and multiple cameras synchronize exposure/output.

```c
static camera_config_t ar0820std_camera_config = {
	.name = "ar0820std",
	.fps = 30,
	.config_index = 512,
	.end_flag = CAMERA_CONFIG_END_FLAG,
};

static deserial_config_t ar0820std_deserial_config = {
	.gpio_mfp[CAMERA_DES_GPIO_TRIG0] = 5,
	.end_flag = DESERIAL_CONFIG_END_FLAG,
};

static vin_node_attr_t ar0820std_vin_node_attr = {
	.lpwm_attr = {
		.lpwm_chn_attr = {
			{	.enable = 1,
				.trigger_source = 8,
				.trigger_mode = 1,
				.period = 33334,
				.offset = 29800,
				.duty_time = 100,
				.threshold = 0,
				.adjust_step = 0,
			},
		},
	},
};
```

> On-board sample: `get_vin_data` uses `vp_deserial_config_update` to sync `lpwm_chn_attr_t` (`hbn_vin_cfg.h`) to the camera configuration for SerDes sensors. For the meaning of each LPWM field, see [LPWM Configuration Item Description](../01_hardware.md#lpwm-configuration-item-description).

#### FAQ

##### What does the frame timestamp mean in sync mode?

When the MCU RTC feature is enabled, the CIM hardware automatically latches the timestamp corresponding to the LPWM trigger signal, and the software synchronizes this time with global_time before providing it to the user. When the sensor works in exposure sync mode, this timestamp represents the time when the triggered exposure starts.

When the sensor works in output sync or unsynchronized mode, the sensor exposure start time is unrelated to the LPWM signal, i.e., there is no correlation between the CIM frame start (tv) and the LPWM trigger (trig_tv) time. In this case the value has no reference value and does not need attention.

##### What if the frame rate is not as expected under exposure sync?

Due to hardware or peripheral differences, PPS may fall into the high-level region. If slow synchronization is disabled, or after slow synchronization succeeds the high-level region must be traversed before entering the next trigger period, the number of LPWM waveforms within a trigger period may fall short of expectations, thus affecting the sensor frame rate.

In actual use, ensure that PPS stably falls in the low-level region, so you can appropriately increase offset based on actual debugging.

## Camera and Lidar Synchronization

### Camera and Lidar Time Alignment Synchronization

#### Connection with Lidar

In scenarios using Lidar, the connection scheme is as follows:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_03.png" alt="Lidar connection scheme diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Where:

- The S100 trigger source can come from an external GPS device or through network time synchronization.
- The Lidar device can align with the same source clock as the S100 through corresponding time synchronization (such as gPTP).
- Camera synchronization is achieved by the S100 LPWM output triggering the DES, which then distributes to each camera for synchronized exposure/output.
- When camera data enters the CIM module in the S100, a timestamp is stamped at Frame Start to record the frame time.

#### Camera and Lidar Time Alignment Requirements

For scenarios where Camera and Lidar are used together with synchronous alignment, the general functional requirements are as follows:

- Lidar and S100 are time-synchronized and work on the same source time axis.
- Lidar can start periodic scanning as needed based on the synchronized time; here 10Hz (100ms period) is used as an example, starting at each whole hundred ms.
- Camera uses LPWM with synchronized-time PPS as the trigger source to trigger exposure/readout of each frame, aligning with the Lidar scan time; here 30 fps is used as an example.
- Camera image timestamps must be on the same time axis as Lidar data timestamps and have a certain alignment relationship for fusion use.

The expected time alignment target is as follows:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_04.png" alt="Camera and Lidar time alignment target diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

At each whole PPS second: LPWM outputs and exposes (if offset is set to 0), and Lidar starts scanning (if start is 0).

The software scheme here adapts to the hardware scheme connected by solid lines in the connection diagram above:

- The S100 and Lidar device are both connected to a network switch and achieve time synchronization over the network.
- The Lidar scan frequency is 10Hz, starting scanning at each whole hundred ms, with aligned timestamps on the data.
- Multiple cameras connect to the S100 through SerDes and are also connected to LPWM for camera exposure synchronization triggering.
- The LPWM trigger source uses Acore ETH PPS0.

#### Typical Chain

<DocScope products="RDK S100">

1. Acore synchronizes the PHC NIC time to the lidar via ptp4l.
2. phc2sys continuously synchronizes the PHC NIC time to the Linux system time.
3. timesync_sample synchronizes the Acore PHC time to the MCU-side RTC.
4. ETH PHC0 is set to FIX MODE by default at power-on and can be confirmed with an oscilloscope.
    - fixed mode: a fixed PPS mode with a fixed period and a fixed 46.3% duty cycle. The PPS output changes with PHC time. The current software version supports a 1 s period; the whole-second moment of the waveform is the falling edge, followed by 536.871 ms of low level, then 463.129 ms of high level.
5. PPS triggers LPWM, active on the rising edge.
6. RTC can also output PPS with a high-level pulse width of 30 µs, triggering whole-second output on the rising edge.
7. LPWM outputs a PWM wave after the offset time (offset calculation differs for ETH PPS and RTC trigger modes) to trigger sensor exposure.
8. At the same time, LPWM also generates a trigger signal to CIM; CIM latches the RTC counter and later calculates trig_tv and trig_tv_usec.
9. The sensor starts exposure after receiving the trigger signal; exposure time varies with the environment.
10. When the sensor finishes integrating exposure and outputs the frame, CIM receives the frame start interrupt and latches the timer time into the tv parameter; the frame start moment is also latched.
11. In step 10, global time defaults to RTC, and tv and tv_usec are obtained from RTC; if global time is set to system or phc, the corresponding timestamp is obtained instead.
12. After receiving FS, CIM generates an interrupt and reads boot time through the ktime_get_raw() interface as the timestamp.
13. CIM packages camera data, timestamp, trig_tv, trig_tv_usec, tv, and tv_usec into the camera buffer img.

![Camera and Lidar time synchronization typical chain](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/camera_lidar_timesync_chain.png)

</DocScope>

#### Synchronization Alignment Scheme

Based on the hardware connection and software scheme above, the synchronization scheme is as follows:

- Use Acore ETH PPS0 triggering.
- Lidar starts scanning at each whole hundred ms, with aligned timestamps on the data.
- Camera (AR0820 as an example) uses SHUTTER SYNC output sync with auto exposure.
- Adjust the phase to whole hundred ms through the LPWM offset; for example, at 30 fps the adapted offset=463.129ms modulo 33.333ms = 29.8ms.
- After the offset is correctly configured, the camera can output synchronously at whole hundred ms (every 3 frames), aligning with Lidar data.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_07.png" alt="Camera and Lidar synchronization alignment scheme diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

#### Operating Steps

For prerequisites, run scripts for both platforms, configuration items, and output interpretation, see [3.1 Acore (lidar and camera) Time Synchronization Scheme](./01_scenario_camera_lidar.md).

## Lidar and IMU Synchronization

IMU sample timestamps are on the RTC axis, and lidar packet timestamps are on the NIC PHC axis. Using timesync_sample -r to align RTC to PHC puts both data paths on the same axis. The table below lists the timestamp source and axis of each data path.

### Typical Chain

The following uses synchronization between an Alubi IMU and Helios32 as an example.

![Alubi IMU and Helios32 time synchronization chain](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/imu_lidar_timesync_chain.png)

<DocScope products="RDK S100">

1. The lidar synchronizes to the board NIC PHC via PTP.
2. timesync_sample -r synchronizes the NIC PHC to the MCU-side RTC.
3. The IMU (Alubi, 500 Hz) is received through the MCU CAN interface, and the MCU latches the RTC timestamp when a frame arrives.
4. Frames on CAN5 are mapped by MCU-side CAN2IPC to IPC instance 0 / 4 and received by Acore-side CANHAL.

</DocScope>

### Viewing Multiple Sensors Together

<DocScope products="RDK S100">

| Data | Timestamp Generation | Axis | Dependent Configuration |
|---|---|---|---|
| Lidar point cloud packets, lidar IMU packets | Lidar stamps using the locked PHC | PHC0 | Board ptp4l master. Lidar-side PTP-gPTP |
| CAN IMU samples | MCU FlexCAN latches RTC when a CAN frame arrives | RTC | MCU firmware includes CAN hardware timestamping and TimeSync service |
| System logs | Select reference according to `globaltime` | Determined by `globaltime` | See [Global Time Source Configuration](../01_hardware.md#globaltime) |

```mermaid
flowchart LR
    subgraph RTCAXIS["RTC axis"]
        IMUTS["CAN IMU sample timestamp"]
    end
    subgraph PHCAXIS["PHC0 axis"]
        LIDARTS["PTP timestamp inside lidar packets"]
    end
    TSS["timesync_sample -p 0 -P 4 -r"] -->|"align"| RTCAXIS
    PHCAXIS -.->|"reference"| TSS
```

</DocScope>

<DocScope products="RDK S600">

| Data | Timestamp Generation | Axis | Dependent Configuration |
|---|---|---|---|
| Lidar point cloud packets, lidar IMU packets | Lidar stamps using the locked PHC | PTP axis (eth0 PHC) | Board ptp4l master. Lidar-side PTP-gPTP |
| CAN IMU samples | MCU FlexCAN latches RTC when a CAN frame arrives | RTC | Not yet verified on RDK S600 |
| System logs | Select reference according to `globaltime` | Determined by `globaltime` | See [Global Time Source Configuration](../01_hardware.md#globaltime) |

</DocScope>

For the prerequisites for both data paths sharing one axis, see [Necessity of Alignment](../01_hardware.md#necessity); for checking methods and operating steps, see [3.2 MCU (imu) and Acore (lidar) Time Synchronization Scheme](./02_scenario_imu_lidar.md#imu-lidar-sync).

For operating steps, individual tests of IMU and lidar, and combined verification, see [3.2 MCU (imu) and Acore (lidar) Time Synchronization Scheme](./02_scenario_imu_lidar.md).

## Notes

- Do not run PTP and NTP at the same time.
- PPS index misalignment: which node an external PPS input actually corresponds to is subject to the PPS index mapping table in this document.
- RTC and NIC output PPS both have microsecond-level error over the long term, which accumulates and affects LPWM phase. Using eth0 PPS output is more accurate than using RTC output.

## Verification Methods and Criteria{#verify}

This page defines the criteria and PASS conditions shared by both samples. Each sample page only references them and does not redefine them.

### Criterion Selection

Trigger-vs-grid criterion: for each camera frame, take the deviation from the trigger time `trig_tv` to the nearest whole-hundred-millisecond boundary.

| Item | Description |
|---|---|
| Statistics scope | Only frames falling within ±2 ms of the grid are counted. With PPS phase-locked, at 30 fps there is 1 such frame every 3 frames |
| Deviation composition | Sum of the two-axis deviation, LPWM trigger chain fixed delay, and jitter; unaffected by trigger delay configuration or alignment method. The two-axis deviation is the RTC-to-PHC axis difference on RDK S100, and the eth1-to-eth0 PHC difference on RDK S600 |
| Interpretation | A mean deviating from 0 indicates a fixed deviation between the two axes. A large range and sigma indicate jitter or drift. When the two axes are not synchronized, mean is on the millisecond-to-second scale. When LPWM loses lock, the proportion of frames on the grid drops to a few percent |

The reason nearest-neighbor matching is not used as a criterion: the range of the "deviation from camera to nearest lidar packet / nearest IMU sample" is determined by the packet interval (point cloud 0.48 ms, IMU 5 ms) and always holds regardless of timing, so it does not reflect alignment quality. Nearest-neighbor matching is used only to confirm that data is being transmitted: a match count equal to the number of camera frames means no packet loss.

### PASS Conditions

| Sample | PASS Condition |
|---|---|
| sample_timesync_camera_lidar (camera + Mid-360) | Lidar PTP remains locked throughout. Camera frames on the 100 ms grid ≥ 1/4. Trigger-vs-grid deviation \|mean\| < 0.5 ms and range < 0.5 ms. All camera frames match neighboring point cloud packets / IMU samples |
| sample_timesync_imu_lidar (Alubi IMU + Helios32) | Still locked when the lidar ends. No IMU group loss. Match rate ≥ 95%. Range of per-second offset_arrival mean < 0.1 ms |

Both programs print `RESULT: PASS/FAIL` at the end, and each criterion is reported separately as yes or no. For interpretation of each field, see [camera_lidar_sync Run Results Description](./01_scenario_camera_lidar.md#sync-verify-output) and [imu_lidar_sync Run Results Description](./02_scenario_imu_lidar.md#imu-lidar-sync-output).

### Measured Summary

<DocScope products="RDK S100">

Measured conditions: RDK S100. Board `ptp4l` master. `timesync_sample -p 0 -P 4 -r`. The sample version is the one under the /app/multimedia_samples/solution/time_sync/ directory.

| Combination | Result | Detailed Record |
|---|---|---|
| ISX031STD 30 Hz + Mid-360 | Trigger-vs-grid n=283, mean −0.033 ms, sigma 0.017 ms, range 0.084 ms. Camera-to-Lidar (ref) mean +0.002 ms | [camera_lidar_sync measured record](./01_scenario_camera_lidar.md#sync-verify-output) |
| Alubi LPMS-IG2 500 Hz + Helios32 | Per-second offset_arrival mean range 0.040 ms (30 s). PHC0 − RTC axis difference +9–+79 µs sawtooth. Match rate 97%, missed all in the first second | [imu_lidar_sync measured record](./02_scenario_imu_lidar.md#imu-lidar-sync-output) |

</DocScope>

<DocScope products="RDK S600">

Measured conditions: RDK S600, RDK OS V5.1.0, 60 s collection; other conditions are subject to the detailed record.

| Combination | Result | Detailed Record |
|---|---|---|
| ISX031STD 30 Hz + Mid-360 | Trigger-vs-grid n=563, mean −0.059 ms, sigma 0.040 ms, range 0.123 ms. Camera-to-Lidar (ref) mean −0.000 ms | [camera_lidar_sync measured record](./01_scenario_camera_lidar.md#sync-verify-output) |

</DocScope>

### Sample Entry Points{#samples}

Both samples are installed as source code with hobot-multimedia-samples and built on the board with make.

| Sample | Hardware Combination | Verification Content |
|---|---|---|
| `sample_timesync_camera_lidar` | ISX031STD camera (LPWM 30 Hz synchronous exposure) + Mid-360 point cloud and IMU | Three-path alignment verification |
| `sample_timesync_imu_lidar` | Alubi LPMS-IG2 IMU (CAN via MCU bypass) + RoboSense Helios32 lidar | Two-path alignment verification |

For the source directory, hardware wiring, and build method, see [Sample Code Introduction](./index.md). For prerequisites, run steps, output interpretation, and FAQ, see [sample_timesync_camera_lidar Usage Instructions](./01_scenario_camera_lidar.md) and [sample_timesync_imu_lidar Usage Instructions](./02_scenario_imu_lidar.md). Board notes are in each directory's README.md. Both samples occupy eth0 and require the board address 192.168.1.5/24, so they cannot run simultaneously.
