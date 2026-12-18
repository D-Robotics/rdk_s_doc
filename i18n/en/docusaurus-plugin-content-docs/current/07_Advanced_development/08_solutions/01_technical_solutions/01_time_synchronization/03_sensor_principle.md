---
sidebar_position: 3
title: "2 Time Synchronization Principles (Sensors)"
description: "Sensor time synchronization principles: Camera working modes (rolling/global shutter), synchronization methods (synchronous output/synchronous exposure) and exposure center calculation; IMU synchronization methods for three interfaces: CAN, SPI/I2C with interrupt, and serial port; Lidar PTP and GPS references and comparison of Mid-360 and Helios32"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 2 Time Synchronization Principles (Sensors)

## Camera

### Working Modes

#### Rolling shutter

Rolling shutter exposes line by line: after the first line starts exposing, the second line starts after one line time, and so on until the last line. Therefore a frame has no unique exposure instant, only an exposure interval. To compare with the lidar or IMU, the midpoint of the exposure interval must be used; for the calculation method, see [Exposure Center Calculation Method](#exposure-center).

![Rolling shutter line-by-line exposure and line-by-line readout timing](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/rolling_shutter_timing.png)

#### Global shutter

Global shutter exposes the whole frame at the same time, so the frame timestamp is the exposure instant. Currently the samples on this site do not use global shutter modules; this section only explains the principle.

![Global shutter whole-frame simultaneous exposure and line-by-line readout timing](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/global_shutter_timing.png)

### Synchronization Methods

#### Synchronous Output

The sensor completes exposure before receiving the external trigger signal. When the trigger signal arrives, the image is sent to the SoC via MIPI, after which the sensor enters blanking. The trigger edge aligns with the readout instant, and the exposure start has no fixed relationship with the trigger edge. Frame timestamps (frame start) are aligned and can be compared directly; however, the actual instant each frame was captured is determined by the exposure start and cannot be derived from the frame timestamp.

#### Synchronous Exposure

After receiving the external trigger signal, the sensor first exposes (Integration), then sends the image to the SoC via MIPI after exposure ends, and afterwards enters blanking. The trigger edge is the exposure start, so the exposure starts of all cameras are aligned; the readout instant floats with the exposure duration, and frame timestamps are not aligned. In synchronous exposure mode, trig_tv is the exposure start instant, and the exposure center can be calculated by formula. The sample sample_timesync_camera_lidar on this site uses this method.

##### Exposure Center Calculation Method{#exposure-center}

The following uses ISX031 as an example to calculate the exposure center instant in synchronous exposure mode.

1. ISX031 is a Rolling Shutter sensor, and it is currently used in synchronous exposure mode.
    - Rolling shutter sensor characteristics: line-by-line exposure, line-by-line readout, integration and readout interleaved, and a different exposure instant for each line
2. ISX031 is a YUV sensor with an on-chip ISP (Image Signal Processor). The three delays measured with an oscilloscope are as follows.

The delay measurement method is shown in the figure below. Starting from the instant trig_tv when the board emits LPWM, the signal passes in sequence through the LPWM link delay, the sensor internal fixed delay, exposure, on-chip ISP readout, and the MIPI link delay, until the instant tv when the board's MIPI receives FS. tv minus trig_tv is the measured total delay.

![Delay measurement method for ISX031 in synchronous exposure mode](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/isx031_trigger_delay_timing.png)

| Measurement Point | Measured | Condition |
|---|---|---|
| Board emits LPWM to cim receiving fs short packet | 23835us(tv - trig_tv)  | - |
| Board emits LPWM to sensor receiving FSYNC | 15 µs | Oscilloscope, Keysight DSO-X 4054A |
| Sensor receives FSYNC to readout start | 23800 µs | Light-blocking cap, exposure upper limit 20 ms |
| EMB exposure duration | 20000 µs | Read by obtaining iemb data |
| readout start to board MIPI receiving FS | 18.6 µs | Oscilloscope |
| On-chip ISP pipeline | 3.8 ms（23800 − 20000） | Vendor specification |

The difference of 3.8 ms between 23800 and 20000 is the on-chip ISP pipeline time after pixel readout; it is not externally measurable and is not included in the exposure instant formula. The exposure center is calculated by the formula below. The exposure duration is parsed from the EMB embedded data for each frame (the `isx031std-30fps-iemb` configuration) and varies with ambient brightness.

```text
exposure center = trig_tv + trig_delay_us + ((active_lines − 1) × trow_us + exposure duration) / 2
trig_delay_us = 15      link delay from LPWM to sensor FSYNC, measured with an oscilloscope
trow_us        = 19.04  Time interval between the start of exposure of adjacent lines. Calculated value 1 / (30 fps × 1750 lines) ≈ 19.05 µs; datasheet says 19.05 µs; config uses 19.04, affecting the exposure center by about 12 µs
active_lines   = 1536   number of lines participating in exposure
```

Oscilloscope screenshots of the three delays are shown below; the cursor ΔX reading is the measured value in the table.

Board emits LPWM to sensor receiving FSYNC, ΔX is 15.000 µs.

![Oscilloscope screenshot of board LPWM to sensor FSYNC](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/soc_lpwm_to_sensor_lpwm.png)

Sensor receives FSYNC to readout start, ΔX is 23.800 ms.

![Oscilloscope screenshot of sensor FSYNC to readout start](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sensor_lpwm_to_sensor_readout.png)

readout start to board MIPI receiving FS, ΔX is 18.600 µs.

![Oscilloscope screenshot of readout start to MIPI FS](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sensor_readout_to_fs.png)

:::note Sensor internal delay not yet confirmed
The sensor internal delay from FSYNC to the start of first-line exposure (in units of H) has not yet been confirmed by the vendor; the current formula treats it as negligible. If the vendor reply indicates a large delay, trig_delay_us needs to be recalibrated.
:::

**Illustration of the calculation method**

The calculation method for the exposure center instant is shown in the figure below. Each line starts exposing one line time Trow after the previous one, and each line exposes for Texp. The exposure center of line N falls at (N−1) × Trow + Texp / 2 after the trigger instant.

![Calculation method for exposure center instant in synchronous exposure mode](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/exposure_center_calculation.png)

## IMU

### Synchronization Methods

The IMU itself has no clock that can be aligned; the timestamp is applied by the receiver when the data arrives. Therefore the IMU's synchronization method is determined by three things: where it is connected, who applies the timestamp, and which clock is used for the timestamp.

#### CAN to MCU

The following uses the CAN connection of the Alubi LPMS-IG2 IMU as an example.

##### Hardware Connection

| Connection | Description |
|---|---|
| Power supply | As required by the module; USB power can be used |
| IMU parameters | Configure with the host tool to 500 Hz output, synchronization mode disabled, CAN 1 Mbit/s. For steps, see [IMU Parameter Configuration](./04_scenarios/02_scenario_imu_lidar.md#alubi-prereq) |

<DocScope products="RDK S100">

Connect the IMU's CAN_H / CAN_L to the MCU-side CAN5 (measured on RDK S100); it is bypassed through to Acore.

</DocScope>

<DocScope products="RDK S600">

Connect the IMU's CAN_H / CAN_L to the CAN interface exposed on the MCU side; the interface number and IPC mapping are subject to the actual hardware. CAN IMU connection has not yet been verified on RDK S600.

</DocScope>

<!-- TODO(image): CAN IMU interface connection diagram (IMU connected to MCU FlexCAN via CAN5, then to Acore canhal via IPCF). Can be converted from the mermaid on the Lark whiteboard to site mermaid. -->

##### Output Data

| Output | Description |
|---|---|
| TPDO | Each sample is split into 4 TPDO frames (CAN IDs 0x181, 0x281, 0x381, 0x481) and reassembled into 1 sample (16 channels) |
| Sample timestamp | RTC time latched by the MCU when the CAN frame arrives (RTC axis), bypassed to Acore canhal via IPCF (Inter-Process Communication Framework) |
| Timestamp meaning | Frame arrival instant, not the IMU internal sampling instant. There is an unknown constant delay from IMU sampling to sending the CAN frame |

##### Synchronization Principle

- The timestamp is latched by the MCU RTC, which has been aligned to the PHC of the lidar NIC by `timesync_sample -r`, so IMU sample timestamps and timestamps in lidar packets are on the same axis.
- Verification takes an IMU sample as the anchor and finds the packet with the closest arrival instant in the lidar MSOP packet stream (window 0.8 ms). When both paths are on the same axis and stable, the per-second offset mean barely changes.

#### SPI/I2C to Acore with Data Ready Interrupt

After acquiring each set of data, the IMU asserts an interrupt line. The kernel driver records the current time in the interrupt as the timestamp of this set of data, with no software polling delay. The timestamp is applied on the system clock.

#### Serial or USB Serial IMU

The IMU sends data at a fixed frequency, and the host can only use the "instant it was received" as the timestamp, which carries serial or USB transmission jitter. The accuracy is the worst, and it is only suitable for scenarios with low requirements.

#### Comparison

| Interface | Who Applies the Timestamp | Clock Used for the Timestamp | Accuracy | Extra Hardware |
|---|---|---|---|---|
| CAN to MCU | MCU FlexCAN, hardware timestamp at start of frame | RTC (aligned to NIC PHC) | High | None |
| SPI/I2C to Acore | Kernel driver, data ready interrupt | System clock | High | One interrupt line |
| Serial / USB serial | Host software, receive instant | System clock | Low | None |

## Lidar

### Synchronization Methods

The timestamp in the point cloud packet header is a reading of the lidar's internal clock. This clock must be aligned to an external reference, and there are two kinds of references:

- PTP: the lidar and the host exchange messages over a network cable, measuring the offset and link delay between each other and then aligning. The profiles and delay mechanisms on both ends must match: gPTP uses Layer 2 with destination MAC 01:80:C2:00:00:0E; the E2E / P2P of PTP uses UDP/IPv4, with both ends on the same subnet.
- GPS: the PPS pulse gives the edge of each second, and the GPRMC serial message gives which second it is; both are required.

Which side is master and which is slave depends on where the time comes from:

- Without GPS: the host NIC PHC is the reference (master), and the lidar acts as slave locking to it. The camera and IMU follow the host.
- The lidar is connected to GPS: the lidar clock follows GPS directly, and the host side must also obtain the same GPS time (see Scheme 2 and Scheme 3); both sides follow GPS, and the host no longer provides time to the lidar.

#### Mid-360

Mid-360 is a solid-state lidar using non-repetitive prism scanning.

- Supports two synchronization methods: PTP (IEEE 1588-2008) and GPS.
- PTP can only act as slave and only supports UDP/IPv4; messages are Sync, Follow_up, Delay_Req, and Delay_resp.
- GPS: PPS is LVTTL level, period 1 s, high level greater than 1 µs; GPRMC goes over the serial port (9600 8N1), and time can also be sent to the lidar in network packets.
- Timestamp is a 64-bit unsigned integer in ns.

#### Helios32

Helios32 is a mechanical lidar with a 32-line rotating mirror for scanning.

- Supports three synchronization methods: GPS+PPS, PTP (IEEE 1588V2), and gPTP (IEEE 802.1AS), selected on the lidar web page.
- PTP mode can select P2P, E2E-L4, E2E-L2, or gPTP. The lidar can only act as slave and only obtains the time sent by the master.
- GPS: the interface is RS-232 level; PPS pulse width 20~200 ms, period 1 s ± 200 µs; GPRMC must finish sending within 500 ms after the PPS rising edge.
- The register TIME_SYNC_INF shows the current synchronization mode and whether synchronization succeeded.

#### Comparison

| | Mid-360 | Helios32 |
|---|---|---|
| Scanning Method | Solid-state, non-repetitive prism scanning | Mechanical, 32-line rotating mirror |
| Synchronization Method | PTP, GPS | GPS+PPS, PTP, gPTP |
| PTP Role | Slave only | Slave only |
| PTP Mode | UDP/IPv4 | P2P, E2E-L4, E2E-L2, gPTP (selected on web page) |
| GPS Interface Level | LVTTL | RS-232 |
| PPS Requirement | Period 1 s, high level > 1 µs | Pulse width 20~200 ms, period 1 s ± 200 µs |
| GPRMC | Serial 9600 8N1, or network packets | Finish sending within 500 ms after PPS rising edge |
| Timestamp | 64-bit ns | Point cloud packet header timestamp, inferred by angle within the packet |

Sources: Livox Mid-360 User Manual "Timestamp" section; RoboSense Helios32 Product Manual 2.5.5 Time Synchronization Methods; RoboSense Lidar Time Synchronization Tutorial.
