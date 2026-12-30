---
sidebar_position: 1
title: "1.1 Hardware Description"
description: "Hardware principles of RDK S100/S600 time synchronization: clock domains, ways UTC is introduced, clock alignment relationships, global time source, PPS sources and targets, and hardware that uses the time source and PPS (CIM, CAN, LPWM, RTC, PHC)"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# Hardware Description

## Time Synchronization Overview{#principle}

1. Time synchronization is mainly used to obtain time from an external time source or to synchronize taking an internal time source as the reference.
2. The synchronization system synchronizes RTC time, ETH (PHC) time, and Linux system time. After synchronization, other devices share the same time reference for processing.

1. Multiple clocks exist in the system at the same time. The internal time sources are as follows:
    - Main Domain: ETH0, ETH1 (based on PHC hardware), system time
    - MCU: RTC
2. In addition to standard PTP/gPTP synchronization, the system also supports timesync_sample for synchronizing external and internal time.
3. timesync_sample supports external UTC time synchronization as well as synchronization of PHC with RTC and system time.
   - timesync_sample relies on PPS to complete time synchronization. The role of PPS is to provide the same reference edge instant for each clock.
   - The system's RTC and ETH (PHC) time sources support outputting and receiving PPS signals.
   - timesync_sample synchronizes by capturing a snapshot of each clock source on the rising edge of the PPS pulse, calculating the offset between clocks, and aligning time.
4. LPWM exposure synchronization requires external PPS triggering. The external trigger source can come from the PPS output of RTC, ETH, or an external PPS.


![Time synchronization overall architecture](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_system_software/time_sync_architecture.png)

Data-plane time: provides time for each sensor data frame; it requires high accuracy and must be monotonically increasing.

1. Data-plane time hardware path: supports CIM and CAN hardware latching of RTC time, performed by hardware.
2. Data-plane time software path: supports obtaining RTC time in interrupts such as SPI and I2C, performed by software.

Management-plane time: used for alignment between time sources and for providing wall-clock time.

1. Management-plane time software path: uses hardware timestamps; time sources are aligned by software protocols, including PTP/gPTP synchronization and timesync_sample synchronization.

Hardware that uses the time source:
1. CIM and CAN use the RTC snapshot time.
2. Peripherals such as IMU, USS, Radar, and Lidar.
### Clock Domains

The clocks involved in time synchronization in the system are shown in the table below. Each clock can only be modified by its owner side, which determines which side performs the correction in each scenario.

| Clock | Location | Device Node or HAL ID | Who Can Modify | Correction Method |
|---|---|---|---|---|
| System time | Acore | CLOCK_REALTIME. HAL ID `CLOCK_SYS_ID` | Acore | `phc2sys`, or the PI servo of `timesync_sample` |
| NIC PHC | Acore NIC | `/dev/ptp0` (PHC0), `/dev/ptp1` (PHC1). HAL IDs `CLOCK_PHC0_ID`, `CLOCK_PHC1_ID` | Acore | `ptp4l`, or the PI servo of `timesync_sample` |
| Linux-side RTC | Accessible from Acore | `/dev/rtc0` (built-in super-rtc), `/dev/rtc1` (external YSN8130E) | Acore | `hwclock`. Kernel `CONFIG_RTC_SYSTOHC` writes it back periodically |
| MCU RTC | MCU | Acore reads snapshots via `/dev/hrtc0`. HAL ID `CLOCK_EXRTC_32768_ID` | MCU firmware | `Rtc_HardTimeSet`, quantized by RTC ticks, about 30.5 µs |
| MCU NIC PHC | MCU | TimeKeeperPHC | MCU firmware | Logic related to `EthTsync_Master_Use_Phc` |
| MCU STBM clock | MCU | TimeKeeperStbmPhc, TimeKeeperStbmGpt | MCU firmware | Not used on S100 |

For how to view and set the Linux-side RTC, see [Clock and RTC Synchronization](/System_configuration/rtc_ntp).

<DocScope products="RDK S600">

The MCU side of S600 additionally has `TimeKeeperXgmacShadow`. The MCU accesses the PHC time of the Acore-side xgmac (10G NIC) read-only through a shadow register, and uses it to latch RTC snapshots and perform alignment. The MCU cannot update that time in reverse (`UpdateTime` is a no-op).

</DocScope>

#### Three Time Axes

Three time axes are related to sensor data, and all alignment takes these three axes as references.

1. PHC is the hardware clock built into the NIC.
2. RTC refers to the real-time clock maintained on the MCU side. Acore refers to the main core domain running Linux on the SoC. IPC is the channel for transferring data between Acore and MCU.
3. LPWM is the trigger signal source; after being triggered by PPS, it outputs a square wave according to the configuration. CIM is the camera interface module, which receives MIPI images and latches the trigger timestamp. The time axis on which camera timestamps lie differs between the two platforms; the table below lists them by platform.

<DocScope products="RDK S100">

| Time Axis | Device Node | Maintained By | Which Data Uses This Axis |
|---|---|---|---|
| PHC0 axis | /dev/ptp0, the PHC of the eth0 NIC | `ptp4l`: when the lidar is slave, S100 provides time; when the lidar is master, it follows the lidar | PTP timestamps in lidar point cloud packets and lidar IMU packets (`time_type=1`), and the output phase of the Acore ETH PPS |
| RTC axis | /dev/hrtc0, the snapshot node of the MCU-side RTC on the Acore side | MCU firmware, corrected by the offset sent over IPC by `timesync_sample` | Camera frame `trig_tv` (latched by CIM when the LPWM trigger arrives), CAN IMU sample timestamps (latched by MCU FlexCAN when the CAN frame arrives) |
| System time axis | CLOCK_REALTIME | NTP (`systemd-timesyncd`), or `phc2sys` synchronizes a NIC PHC to the system clock | System log timestamps (when `globaltime=0`) |

</DocScope>

<DocScope products="RDK S600">

| Time Axis | Device Node | Maintained By | Which Data Uses This Axis |
|---|---|---|---|
| Lidar NIC PHC axis | /dev/ptp1, the PHC of the eth0 (gmac) NIC | `ptp4l` (hobot-timesync service, or started by the sample run_s600.sh), with eth0 as master-gptp | PTP timestamps in lidar point cloud packets and lidar IMU packets (`time_type=1`), and the output phase of the Acore ETH PPS |
| Camera timestamp source PHC axis | PHC of the eth1 (xgmac0) NIC, phcindex 3 | phc2sys of the hobot-timesync service, aligning eth1's PHC to eth0's PHC | Camera frame `trig_tv` (`globaltime` is 1, latched by CIM when the LPWM trigger arrives) |
| RTC axis | /dev/hrtc0, the snapshot node of the MCU-side RTC on the Acore side | MCU firmware, corrected by the offset sent over IPC by `timesync_sample` | CAN IMU sample timestamps (latched by MCU FlexCAN when the CAN frame arrives). CAN IMU connection has not yet been verified on RDK S600 |
| System time axis | CLOCK_REALTIME | NTP (`systemd-timesyncd`), or `phc2sys` synchronizes the PHC of eth0 to the system clock | System log timestamps (when `globaltime=0`) |

The table above shows the configuration measured on RDK S600 with sample_timesync_camera_lidar; for the signal chain description, see [Functional Overview](./scenarios/scenario_camera_lidar.md).

</DocScope>

PPS (Pulse Per Second) is a hardware pulse with a period of 1 second, output by the Acore-side NIC (Acore ETH PPS). Time synchronization uses it to do one thing: latch a snapshot of each clock on the same pulse edge, thereby calculating the offset between clocks.

<DocScope products="RDK S100">

On S100, the system time axis and the PHC0 axis are not synchronized by default. They are consistent at boot and then drift relative to each other at about 10 ppm.

</DocScope>

During verification, do not use the system clock as the reference. On the Linux side there are also /dev/rtc0 (built-in super-rtc) and /dev/rtc1 (external YSN8130E), maintained by NTP or `hwclock`, see [Clock and RTC Synchronization](/System_configuration/rtc_ntp).

#### Necessity of Alignment{#necessity}

Using all three data paths on the same axis requires the conditions in the table below to be satisfied simultaneously.

<DocScope products="RDK S100">

| Condition | Effect | Operation |
|---|---|---|
| PHC0 axis and RTC axis are kept in sync by `timesync_sample -r` | The two axes are independent counters and drift freely when unsynchronized, so all cross-axis offsets drift with them. Only after synchronization can the camera's `trig_tv` (RTC axis) be directly compared with the timestamp in the lidar packet (PHC0 axis) | See [timesync_sample](./scenarios/scenario_camera_lidar.md#timesync-sample) and [MCU Firmware](./scenarios/scenario_camera_lidar.md#mcu-firmware) |
| Board-side `ptp4l` runs as gPTP master | The lidar can lock to PHC0 | See [gPTP master](./scenarios/scenario_camera_lidar.md#gptp-master) |
| MCU firmware includes CAN hardware timestamping and the TimeSync service | Only then do IMU timestamps fall on the RTC axis, and only then is the RTC axis aligned | See [MCU Firmware](./scenarios/scenario_camera_lidar.md#mcu-firmware) |
| `globaltime=2` | Camera `trig_tv` uses RTC | See [sensor configuration](./scenarios/scenario_camera_lidar.md#sensor-config) |
| LPWM trigger source is Acore eth0 PPS | Camera and lidar use the same network synchronization | See [sensor configuration](./scenarios/scenario_camera_lidar.md#sensor-config) |
| The system clock can have only one maintainer | When `phc2sys` synchronizes to CLOCK_REALTIME, hobot-timesync stops NTP; do not let both operate at the same time | See [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync) |

</DocScope>

<DocScope products="RDK S600">

| Condition | Effect | Operation |
|---|---|---|
| The PHC of eth1 and the PHC of eth0 are kept in sync by phc2sys of the hobot-timesync service | Only then can the camera's `trig_tv` (eth1 PHC axis) be directly compared with the timestamp in the lidar packet (eth0 PHC axis) | See [Prerequisites](./scenarios/scenario_camera_lidar.md#sync-verify-prereq) |
| Board-side `ptp4l` runs as gPTP master on eth0 | The lidar can lock to the PHC of eth0 | See [gPTP master](./scenarios/scenario_camera_lidar.md#gptp-master) |
| gmac pulse-per-second output is enabled by `timesync_sample` | LPWM has a trigger input | See [timesync_sample](./scenarios/scenario_camera_lidar.md#timesync-sample) |
| `globaltime=1`, `ts_if` is eth1 | Camera `trig_tv` uses the PHC of eth1 | See [sensor configuration](./scenarios/scenario_camera_lidar.md#sensor-config) |
| LPWM trigger source is `trigger_source=8` (gmac PPS) | Camera and lidar use the same network synchronization | See [sensor configuration](./scenarios/scenario_camera_lidar.md#sensor-config) |
| The system clock can have only one maintainer | When `phc2sys` synchronizes to CLOCK_REALTIME, hobot-timesync stops NTP; do not let both operate at the same time | See [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync) |

CAN IMU timestamps still use the RTC axis and require `timesync_sample -r` and the MCU-side TimeSync service. This path has not yet been verified on RDK S600.

</DocScope>

### Ways UTC Is Introduced{#utc_input}

External time enters the system through four paths, each modifying a different clock:

| Path | Clock Modified | Tool or Module | Description |
|---|---|---|---|
| NTP | System time | `systemd-timesyncd` | Enabled by default. When phc2sys is configured to synchronize to CLOCK_REALTIME, the hobot-timesync service stops systemd-timesyncd. For details, see [Clock and RTC Synchronization](/System_configuration/rtc_ntp) |
| PTP / gPTP | NIC PHC | `ptp4l` (the hobot-timesync service in srpi-config, or manual commands) | When acting as slave, follows the external master. When acting as master, provides time to devices such as lidar. For details, see [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync) |
| GPS (NMEA + PPS) | Acore side: NIC PHC and system time. MCU side: MCU RTC | Acore side `timesync_sample -G`. MCU side `TimeKeeperGPS` | The UART outputs NMEA sentences (the `GNRMC` sentence, containing UTC time and date), which tell which second it currently is. The PPS pulse tells from which edge this second begins. Both are required |
| Manual | System time, RTC | `date -s`, `hwclock` | Suitable for scenarios with no external time source that only need approximately correct time. For details, see [Clock and RTC Synchronization](/System_configuration/rtc_ntp) |

### Internal Clock Domain Alignment Relationships{#clock_alignment}

The alignment direction and executor between clocks are as follows:

| Alignment Direction | Executor | Description |
|---|---|---|
| NIC PHC synchronized to system time | `phc2sys`, or the PI servo of `timesync_sample` | `phc2sys -s eth0 -c CLOCK_REALTIME`. `timesync_sample` synchronizes system time by default when `-s 0` is not specified |
| System time written back to Linux RTC | Kernel `CONFIG_RTC_SYSTOHC` | After the system time is synchronized by NTP, the kernel writes the system time back to the RTC about every 11 minutes |
| NIC PHC synchronized to MCU RTC | `timesync_sample -r`, via IPC | Acore captures PHC and RTC snapshots on the PPS edge, calculates the offset, sends the time to the MCU over IPC, and the MCU corrects the RTC. For the process, see [PPS Snapshot Alignment](#pps_snapshot) |
| MCU RTC reverse-synchronized to NIC PHC | `timesync_sample -p 0 -P 0` | Reverse-synchronizes MCU RTC time to the Acore PHC. Add `-s 0` to correct only the PHC |
| NIC PHC aligned to another NIC PHC | `phc2sys` | Determined by the phc2sys configuration of hobot-timesync, see [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync) |

#### Achievable Accuracy and Conditions{#align}

Accuracy aligned via the RTC axis is limited by RTC ticks and cannot reach the microsecond level. This conclusion applies to the camera `trig_tv` and CAN IMU sample timestamps on RDK S100. Camera timestamps on RDK S600 use the PTP axis and are not subject to this limitation.

| Item | Value |
|---|---|
| Correction granularity of MCU RTC | One RTC tick, about 30.5 µs |
| Residual offset per synchronization cycle | 28 µs to 71 µs, corresponding to 1 to 2 RTC ticks. Measured with RDK S100 lite firmware |
| Axis offset between PHC and RTC | After convergence, forms a sawtooth between +13 µs and +100 µs, caused by RTC tick quantization |
| Selection conclusion | Sensors requiring sub-microsecond alignment should use the same axis, for example both on PHC |

### Global Time Source Configuration{#globaltime}

1. The global time source configuration is used to unify the time axis used by each module to record timestamps. It only selects the reference and does not change any clock.
2. What actually modifies clocks are `ptp4l`, `phc2sys`, and `timesync_sample`, see [Usage of timesync_sample and MCU Synchronization](./software_config.md#timesync_sample).
    - For example, when the time axis is selected as phc, the time of phc itself is synchronized by `ptp4l`; otherwise phc has no authoritative time reference.

The system has multiple timelines: system time (systime), NIC PHC (phc), and RTC time (rtc). Each module can choose a different timeline. The `hb_systime` module is responsible for setting the global time reference and providing a sysfs interface to the application layer.

#### Values of the Time Reference

The `hb_systime` module parses the default configuration in the DTS:

```text
  globaltime: globaltime {
    compatible = "hobot,globaltime";
    globaltime = <2>; /* 0-systime, 1-phc, 2-rtc */
    phc-index = <0>; /* phc index */
    status = "okay";
  };
```

| Property | Value | Meaning |
|---|---|---|
| `globaltime` | 0 | System time (systime) |
| `globaltime` | 1 | NIC PHC (phc); the specific NIC is specified by `phc-index` |
| `globaltime` | 2 | RTC time (rtc), the default value |
| `phc-index` | 0 | PHC0 |
| `phc-index` | 1 | PHC1 |

#### Viewing and Setting Methods

**Step 1: View the current global time axis**
```bash
cat /sys/devices/platform/soc/soc:globaltime/globaltime
```
Expected result: outputs one of 0, 1, or 2; see the table above for the meanings.

**Step 2: Set the global time axis (choose one of the three values)**
```bash
echo 0 >/sys/devices/platform/soc/soc:globaltime/globaltime
echo 1 >/sys/devices/platform/soc/soc:globaltime/globaltime
echo 2 >/sys/devices/platform/soc/soc:globaltime/globaltime
```
Expected result: running the command in step 1 again outputs the written value.

**Step 3: View the current PHC index**
```bash
cat /sys/devices/platform/soc/soc:globaltime/phcindex
```
Expected result: outputs 0 or 1, corresponding to PHC0 and PHC1 respectively.

**Step 4: Set the PHC index (choose one of the two values)**
```bash
echo 0 >/sys/devices/platform/soc/soc:globaltime/phcindex
echo 1 >/sys/devices/platform/soc/soc:globaltime/phcindex
```
Expected result: running the command in step 3 again outputs the written value.

:::note
Do not set `phcindex` to a value greater than the actual number of NICs.
:::

#### Kernel Interfaces

Other kernel modules obtain the time axis type and PHC index currently used by the system through the following interfaces:

```c
  int32_t hobot_get_global_time_type(uint32_t *global_time_type);
  int32_t hobot_get_phc_index(uint32_t *phc_index);
```

## PPS Description{#PPS}

1. PPS provides the same reference edge instant for each clock; for the mechanism, see [PPS Snapshot Alignment](#pps_snapshot).
2. This section describes PPS sources, targets, index mapping, and configuration methods. After reading it, you can determine the values of the `-P` parameter and the MCU-side PPS trigger source, and configure the PPS input and output pins and output period as needed.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_01.png" alt="Flow diagram of PPS signal transmission to cam-trig" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


### PPS Source{#pps_source}

1. The PPS source is the side that generates the pulse. The "Index" in the table below is the value of `TimeSync_PPS_Index` on the MCU side.
2. For its correspondence with `-P` on the Acore side, see [PPS Index Mapping Table](#pps_index). Indices not listed are reserved; do not use them.

<DocScope products="RDK S100">

| Index | Source | Period | Typical Use |
|---|---|---|---|
| 0 | MCU RTC PPS (RTC output on the MCU side) | 1 s, output by default | Snapshot source when aligning Acore PHC against MCU RTC, see [Scheme 2](./software_config.md#quick_start_scheme2) |
| 2 | PPS0 pad (external input) | Determined by the external signal | Connect external PPS such as GPS. Pin multiplexing must first be [modified](#pps_pad_config) |
| 3 | PPS1 pad (external input) | Determined by the external signal | Connect external PPS such as GPS |
| 4 | PPS2 pad (external input, or PPS output to the outside) | Determined by the external signal | Connect external PPS such as GPS, or output the internal PPS externally. Input and output share the same pad, selected by FUN_SEL; [configuration method](#pps_pad_config) |
| 8 | Acore eth0 PPS | [Configurable period](#acore_eth_pps_output), commonly 1 s, 400 ms | Output PPS externally; can trigger LPWM for exposure synchronization |
| 9 | Acore eth1 PPS | [Configurable period](#acore_eth_pps_output), commonly 1 s, 400 ms | Output PPS externally; can trigger LPWM for exposure synchronization |
| 10 | MCU ETH PPS (Ethernet output on the MCU side) | 1 s, output by default | Default PPS trigger source of [Scheme 1](./software_config.md#quick_start_scheme1). For how to change the period and pulse width, see [Configuration Method of MCU Eth PPS](#mcu_eth_pps_config) |

</DocScope>
<DocScope products="RDK S600">

| Index | Source | Period | Typical Use |
|---|---|---|---|
| 0 | MCU RTC PPS (RTC output on the MCU side) | 1 s, output by default | Snapshot source when aligning Acore PHC against MCU RTC, see [Scheme 2](./software_config.md#quick_start_scheme2) |
| 2 | PPS0 pad (external input) | Determined by the external signal | Connect external PPS such as GPS |
| 3 | PPS1 pad (external input) | Determined by the external signal | Connect external PPS such as GPS |
| 4 | PPS2 pad (external input, or PPS output to the outside) | Determined by the external signal | Connect external PPS such as GPS, or output the internal PPS externally. Input and output share the same pad, selected by FUN_SEL; [configuration method](#pps_pad_config) |
| 8 | Acore gmac PPS (gigabit NIC) | 1 s ([how to modify](#acore_eth_pps_output)) | Output PPS externally. The flexible source (the NIC instance that generates PPS) can be gmac0, gmac1, or gmac2 |
| 9 | Acore xgmac PPS (10G NIC) | 1 s ([how to modify](#acore_eth_pps_output)) | Output PPS externally. The flexible source (the NIC instance that generates PPS) can be xgmac0, xgmac1, or xgmac2 |

</DocScope>

### PPS Target{#pps_target}

1. A PPS target is the object triggered by PPS, used to latch clock snapshots, generate LPWM waveforms, or trigger an Acore-side interrupt on the pulse edge.
2. The targets currently triggered by PPS are as follows:

| Target | Function | Description |
|---|---|---|
| GIC | Pulse edge triggers an Acore-side interrupt | The interrupts of the five sources MCU RTC, PPS0, PPS1, PPS2, and MCU ETH PPS are connected to GIC by default. For the MCU side to latch an RTC snapshot on the pulse edge, the interrupt of the corresponding PPS must also be enabled in the MCU interrupt table. By default only RTC PPS, MCU ETH PPS, and Acore eth0 PPS are enabled; PPS0, PPS1, and PPS2 are not enabled by default. [How to enable](./software_config.md#timesyncctrl) |
| Acore ETH | Latch a snapshot of the NIC's own hardware clock on the pulse edge | Can receive PPS source input |
| LPWM | Generate LPWM waveforms | Can receive PPS source input and generate the corresponding LPWM waveform according to PPS, used for camera exposure synchronization. Trigger source selection and [configuration method](./scenarios/index.md) |
| PPS OUT | Output the chip-internal PPS to the outside | The output source is selected by MCU-side `PpsConfig.PpsSource`, defaulting to AON RTC PPS (the PPS output by MCU RTC). PPS2 and PPS_OUT share a pad; for pin multiplexing [configuration method](#pps_pad_config) |

### PPS Index Mapping Table{#pps_index}

The Acore-side parameter `-P`, the device node `/dev/ppsN`, the node name of `hobot-pps` in the DTS (Device Tree Source), and the MCU-side `TimeSync_PPS_Index` (the parameter of `TimeSyncCtrl 4`) are four numbering schemes. The table below maps them by pulse source. The `/dev/ppsN` numbering is based on the output of `cat /sys/class/pps/pps*/name` on the board.

<DocScope products="RDK S100">

| Pulse Source | Acore `-P` | Device Node | MCU Index |
|---|---|---|---|
| PPS output by MCU RTC | 0 | `/dev/pps0` | 0 |
| PPS0 pad (external input) | 1 | `/dev/pps1` | 2 |
| PPS1 pad (external input) | 2 | `/dev/pps2` | 3 |
| PPS2 pad (shares pad with PPS_OUT) | 3 | `/dev/pps3` | 4 |
| PPS generated by MCU ETH | 4 | `/dev/pps4` | 10 |
| PPS generated by Acore eth0 | 5 | `/dev/pps5` | 8 |
| PPS generated by Acore eth1 | 6 | `/dev/pps6` | 9 |

The PTM (Precision Time Measurement) PPS of PCIE0 and PCIE1 only has MCU-side indices (6, 7); `-P` in `timesync_sample` has no corresponding value. MCU index 11 means disabling the PPS trigger source.

<details>
<summary>Developer Reference: DTS Node Names and MCU Macros</summary>

| Pulse Source | DTS Node Name | MCU Index | MCU Macro |
|---|---|---|---|
| PPS output by MCU RTC | `rtc_sync` | 0 | `TIMESYNC_AON_RTC_PPS` |
| PPS0 pad (external input) | `pps_sync0` | 2 | `TIMESYNC_PPS0` |
| PPS1 pad (external input) | `pps_sync1` | 3 | `TIMESYNC_PPS1` |
| PPS2 pad (shares pad with PPS_OUT) | `pps_sync2` | 4 | `TIMESYNC_PPS2` |
| PPS of PCIE0 PTM | None | 6 | `TIMESYNC_PCIE0_PTM_PPS` |
| PPS of PCIE1 PTM | None | 7 | `TIMESYNC_PCIE1_PTM_PPS` |
| PPS generated by Acore eth0 | `ptp0` | 8 | `TIMESYNC_ACORE_ETH0_PPS` |
| PPS generated by Acore eth1 | `ptp1` | 9 | `TIMESYNC_ACORE_ETH1_PPS` |
| PPS generated by MCU ETH | `mcu_eth_sync` | 10 | `TIMESYNC_MCU_ETH0_PPS` |
| Disabled | None | 11 | `TIMESYNC_PPS_DISABLE` |

</details>

</DocScope>
<DocScope products="RDK S600">

On S600, the meanings of `-P` values 0 to 6 are the same as on S100. MCU indices 8 and 9 correspond to PPS generated by Acore gmac (gigabit NIC) and xgmac (10G NIC) respectively.

On RDK S600, `/dev/pps5` to `/dev/pps8` correspond to ptp0 to ptp3, that is, the PHC of each NIC. `-P 5` and `-P 6` correspond to ptp0 and ptp1; the remaining two have no `-P` index. For the NIC and PHC indices, refer to the output of `ethtool -T <网口>`.

</DocScope>

:::warning
The PPS trigger source configured by `timesync_sample -P` and by MCU-side `TimeSyncCtrl 4` must point to the same pulse; otherwise the calculated offset error is large. The numbering systems on the two sides differ; convert according to the table above.
:::

### PPS PAD Configuration{#pps_pad_config}

The default multiplexing functions of the three PPS pads are configured by the MCU-side Port module. To change them, modify them in the Port module and update the MCU firmware. The default multiplexing functions are as follows:

- S100:
  - PPS1 (pin 26) is by default multiplexed as PPS input (PPS_IN1).
  - PPS0 (pin 21) defaults to GPIO input with pull-up; to receive external PPS it must be changed to PPS_IN0.
  - PPS2 (pin 2) shares the pad with PPS_OUT (PPS_OUT when FUN_SEL is 1), and defaults to GPIO output high.
- S600: PPS2 (pin 1) is by default multiplexed as PPS output (PPS_OUT).

The following uses outputting the chip ETH PPS externally via PPS2 (pin 2) as an example to describe the modification method. Step 1 is the same for both products; step 2 and the configuration file differ.

**Step 1: Change the default PPS source in the Port configuration to ETH PPS**
```diff
 static const Port_Lld_PpsConfigType PpsConfig =
 {
     (boolean)TRUE,
-    PPS_SOURCE_AON_RTC,
+    PPS_SOURCE_ETH0_PTP,
 };
```
Expected result: in the compiled MCU firmware, the output source of PPS_OUT is ETH PPS.

<DocScope products="RDK S100">

**Step 2: Change the multiplexing function of pin 2 to PPS_OUT**
```diff
-    {(uint8)2, "PPS_INOUT", (boolean)TRUE, {(boolean)TRUE, (boolean)FALSE, (boolean)TRUE, (boolean)TRUE, (boolean)TRUE, GPIO, PORT_PIN_CONFIG_TYPE0, PORT_PULL_NONE, PORT_DRIVE_DEFAULT, PORT_PIN_DIR_OUT, PORT_PIN_LEVEL_HIGH}},
+    {(uint8)2, "PPS_OUT", (boolean)TRUE, {(boolean)TRUE, (boolean)FALSE, (boolean)TRUE, (boolean)TRUE, (boolean)TRUE, PPS_OUT, PORT_PIN_CONFIG_TYPE0, PORT_PULL_NONE, PORT_DRIVE_DEFAULT, PORT_PIN_DIR_OUT, PORT_PIN_LEVEL_HIGH}},
```
Expected result: after updating the MCU firmware, pin 2 changes from GPIO output to PPS_OUT and outputs ETH PPS.

The modification is located in `mcu/Config/McalCdd/gen_s100_sip_B_mcu1/Port/src/Port_PBcfg.c` (the configuration directory used by the S100 lite mcu1 build). There is no runtime interface to switch the PPS_OUT source or pin multiplexing (pinmux).

</DocScope>
<DocScope products="RDK S600">

**Step 2: Confirm the pin multiplexing function**

The PPS2 pin of S600 is by default multiplexed as PPS_OUT, so this step requires no modification. The modification is located in `mcu/Config/McalCdd/gen_s600_md_mcu1/Port/src/Port_PBcfg.c`.

</DocScope>

### Acore Eth PPS Introduction{#Acore_Eth_PPS}

1. Acore Eth PPS has two output modes: fix mode and flex mode.
2. At power-on, fix mode is the default; the ethtool command can set flex mode. To restore fix mode, restart the NIC or reboot the system.

| Mode | Period | Duty Cycle | Waveform (from the whole-second instant) | Whether PPS Output Changes with PHC Time |
|---|---|---|---|---|
| fix mode (power-on default) | Fixed 1 s | S100: 46.3129%. S600: 53.6871% (S600 adds polarity inversion) | S100: the falling edge is the whole-second instant; it first outputs low for 536.871 ms, then outputs high for 463.129 ms. S600: the rising edge is the whole-second instant; it first outputs high for 536.871 ms, then outputs low for 463.129 ms | Yes |
| flex mode | [Configuration method for Acore Eth PPS output](#acore_eth_pps_output), commonly 1 s, 400 ms | 1% | Rising edge is the whole-second instant | No |

The start time, end time, period, and duty cycle of flex mode are all configurable.

<DocScope products="RDK S100">

Requirements for configuring whole-second output:

- flex mode: to output PPS at the whole-second instant, complete gPTP time synchronization first, then configure the PPS output.
- fix mode: the whole-second instant of ETH appears on the falling edge, while LPWM is synchronized by the ETH rising edge. Therefore the LPWM `offset` must be adjusted as shown in the figure below. Take a camera at 30 frames per second as an example: the PPS rising edge is at 536.871 ms, and the falling edge is at the 1 s whole-second instant. To produce frames at the whole-second position, set `offset` to 463.129, then take the remainder modulo 33.333, giving 29.8 ms.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/image44.png" alt="Acore Eth PPS introduction physical diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>
<DocScope products="RDK S600">

Requirements for configuring whole-second output: in flex mode, to output PPS at the whole-second instant, complete gPTP time synchronization first, then configure the PPS output.

:::warning Choosing the NIC that outputs PPS
S600 has multiple NICs. The NIC interfaces exposed on the baseboard are 1 GMAC (gigabit) and 3 XGMAC (10G), while the actual hardware supports 3 GMACs. The NIC used by the system is the GMAC with base address 0x33110000. The PPS signal output by default in fix mode at power-on comes from the GMAC with base address 0x330f0000, which is already multiplexed for other functions.

When the application needs the currently used NIC to output PPS, configure it in one of the two ways below. The configuration must be completed before time synchronization.

**Method 1: Run timesync_sample**

The sample code calls the `timesyncClockGeneratePPS` interface after opening the PHC to generate the ETH PPS signal source according to the selected NIC. `-P` values greater than 4 enable this logic, see [Acore Build](./software_config.md#build).

**Method 2: Manual configuration without running timesync_sample**

**Step 1: Confirm the correspondence between NICs and PTP devices**
```bash
ethtool -T eth[y]
```
Expected result: the `PTP Hardware Clock:` line in the output gives the PHC index of the NIC, that is, the `[x]` in `/dev/ptp[x]`. `eth[y]` is the interface name of the target NIC, subject to the output of `ifconfig`.

**Step 2: Configure the target NIC to output PPS**
```bash
ts2phc -c /dev/ptp[x] -s eth[y] generic --ts2phc.channel 0
```
Expected result: the command runs normally. If it prints `PTP_PIN_SETFUNC2 failed: Invalid argument`, the message is only a warning and does not affect operation; see [FAQ](./software_config.md#faq).
:::

</DocScope>

### Configuration Method for Acore Eth PPS Output{#acore_eth_pps_output}

<DocScope products="RDK S100">

Configure the Acore Eth PPS output period with ethtool; run one command each for eth0 and eth1.

**Step 1: Configure the PPS output period to 1 second (eth0 or eth1)**
```bash
ethtool hobot_gmac --set-flex-pps eth0 index 0 fpps on interval 1000000000
ethtool hobot_gmac --set-flex-pps eth1 index 0 fpps on interval 1000000000
```
Expected result: the command completes without errors, and the NIC outputs PPS with a 1-second period.

</DocScope>
<DocScope products="RDK S600">

Use ethtool when configuring Acore Eth PPS for flex output. The command format is the same for gmac and xgmac; only the NIC name and period parameter differ.

**Step 1: Confirm the NIC name in the ethtool command**

The `ethX` in the ethtool command corresponds to a hardware IP instance and does not necessarily match the `ethX` seen in `ifconfig`; the correspondence is determined by the NIC configuration in the DTS.
```bash
ethtool -T ethX
```
Expected result: the `PTP Hardware Clock:` line in the output gives the PHC index of the NIC.

**Step 2: Configure the PPS output period**

The default configuration is fixed mode with a fixed 1 s output period. To change the output period, first configure `hobot,pps = <0>;` in the kernel DTS to switch to flex mode, then modify the period parameter.
```bash
ethtool hobot_gmac --set-flex-pps ethX index 0 fpps on interval 1000000000
```
Expected result: the command completes without errors, and the NIC outputs PPS with the configured period.

</DocScope>

The last parameter of the command is the output period in ns. `1000000000` is 1 s, and `400000000` is 400 ms. To change the output period, modify only this parameter and keep the others unchanged. If the system's built-in ethtool version is too old, the command reports an error; for handling, see [FAQ](./software_config.md#faq).

### Configuration Method for MCU Eth PPS{#mcu_eth_pps_config}

Set the default signal period and pulse width of MCU Eth PPS in the MCU configuration file `Mac_Ip_PBcfg.c`. The default value of `PpsInterval` is 1000 ms, and the default value of `PpsWidth` is 10 ms.

<DocScope products="RDK S100">

The configuration file is `Config/McalCdd/gen_s100_sip_B_mcu1/Ethernet/src/Mac_Ip_PBcfg.c`.

</DocScope>
<DocScope products="RDK S600">

The configuration file is `Config/McalCdd/gen_s600_md_mcu1/Ethernet/src/Mac_Ip_PBcfg.c`.

</DocScope>

Constraints: the configuration item `EthGlobalTimeSupport` must be enabled (enabled by default), and the value of `PpsWidth` must be smaller than `PpsInterval`.

**Step 1: Confirm the device node corresponding to MCU ETH PPS**

There are multiple pps entries under `/sys/class/pps`; use the name to confirm which one corresponds to MCU ETH PPS.
```bash
cat /sys/class/pps/pps[*]/name
```
Expected result: the device whose name is `mcu_eth_sync` is MCU ETH PPS; on S100 it is `/dev/pps4`.

**Step 2: View the assert timestamp**
```bash
cat /sys/class/pps/pps[4]/assert
```
Expected result: run repeatedly at intervals of 1 second or more; the value of assert changes with the pulse.

### PPS Snapshot Alignment{#pps_snapshot}

The role of PPS is to provide the same reference edge instant for each clock: latch a snapshot of each clock on the same pulse edge, used to calculate the offset between clocks.

The signal chain in which PPS participates in time synchronization has three steps:

1. The PPS source generates a pulse, which is routed through the chip-internal Trigger Bus to one or more PPS targets.
2. When the pulse edge arrives, the target hardware latches a snapshot of the corresponding clock. A pulse sent to GIC also triggers an interrupt, and the `hobot-pps` driver records the system timestamp.
3. `timesync_sample` reads the snapshots, calculates the offset between each clock and the reference clock, and corrects it.


:::info
- The PPS subsystem provides `/dev/pps*` devices to user space and the `pps_register_client` interface to kernel space. `timesync_sample` blocks via `pps_fetch` waiting for a PPS interrupt to wake it. For PPS sources, targets, and index mapping, see [PPS Description](#PPS).
- The same edge of the same pulse latches one reading for each side's clock in hardware. All subsequent comparisons use values from the same instant, so transmission delay and scheduling delay do not affect the result.
:::

Taking "NIC PHC synchronized to MCU RTC" (`timesync_sample -r`) as an example, the process is as follows:

1. The pulse edge arrives; MCU RTC and Acore NIC PHC each latch a snapshot in hardware.
2. `timesync_sample` on the Acore side reads the RTC snapshot and the PHC snapshot.
3. Acore sends both snapshots to the MCU over IPC.
4. In the receive callback, the MCU validates the message against its own latched RTC snapshot to confirm that the message corresponds to the current pulse.
5. The 5 ms task on the MCU calculates the offset between the two snapshots and calls `Rtc_HardTimeSet` to correct the RTC. The correction granularity is one RTC tick, about 30.5 µs.

<!-- TODO(image): Diagram of clock domains and alignment directions. Draw the four clocks Acore system time, NIC PHC, Linux RTC, and MCU RTC, and label the three alignment paths phc2sys, timesync_sample -r, and CONFIG_RTC_SYSTOHC. Suggested filename time_sync_clock_domains.png, placed in the OSS directory doc/img/07_Advanced_development/03_system_software/ -->

#### Dual Role of PPS

The same PPS plays two roles in the system.

| Role | Processing | Result |
|---|---|---|
| Input to the camera trigger chain | PPS is sent through the Trigger Bus to LPWM (a Target-side device on the Trigger Bus). LPWM outputs a square wave according to period, offset, and duty_time; the square wave is passed through the SerDes (Serializer/Deserializer) reverse channel to the sensor's FSYNC (frame sync signal) | Triggers exposure. The LPWM trigger source is selected by `trigger_source`; `8` corresponds to Acore NIC PPS |
| Snapshot trigger for clock alignment | The same edge of the same pulse latches one snapshot each for PHC and RTC. On the Acore side, `timesync_sample` uses `-P` to select which PPS to listen to; on the MCU side, `TimeSync_PPS_Index` selects the snapshot trigger source | The difference between the two snapshots is the offset between the two axes |

For the sources, destinations, and mapping of the four numbering schemes (`-P`, /dev/ppsN, DTS node name, MCU index) of PPS, see [PPS Description](./hardware.md#PPS) and [PPS Index Mapping Table](./hardware.md#pps_index).

<DocScope products="RDK S100">

The default command of the sample uses `-P 4` (MCU ETH PPS) as the snapshot source, while the LPWM trigger source uses eth0 PPS (`trigger_source=8`); the two are different pulses. The phase difference between the two pulses is counted into the deviation between camera triggers and the 100 ms grid. The alignment effect of switching to the same pulse as the snapshot source (`-P 5`) has not been tested yet.

</DocScope>

<DocScope products="RDK S600">

On RDK S600, the sample's LPWM trigger source is the gmac pulse-per-second output (`trigger_source=8`), which is enabled by `timesync_sample`; see [timesync_sample](./scenarios/scenario_camera_lidar.md#timesync-sample).

</DocScope>

For LPWM trigger source selection and the "same source means synchronized" rule, see [LPWM Sync Source](./hardware.md#lpwm-同步源).

#### Impact of Acore ETH PPS Mode on Trigger Phase

Acore ETH PPS has two output modes; fixed mode is the default at power-on. The mode affects the LPWM offset calculation, and thus whether frames fall on the 100 ms grid.

| Mode | Period | Whole-Second Instant | Whether It Changes with PHC Time | Configuration Timing |
|---|---|---|---|---|
| fixed mode | Fixed 1 s, fixed duty cycle | Depends on the platform, see below | Follows | None |
| flex mode | Configurable, commonly 1 s, 400 ms | The rising edge is the whole-second instant | Does not follow | Configure the output only after gPTP synchronization completes |

<DocScope products="RDK S100">

The whole-second instant of S100 fixed mode is on the falling edge, and the rising edge is 536.871 ms before the whole second. When triggering LPWM with the rising edge, to make frames fall on the 100 ms grid, convert according to the offset. For example, at 30 fps, 463.129 ms modulo 33.333 ms is 29.8 ms.

</DocScope>

<DocScope products="RDK S600">

S600 fixed mode has polarity inversion; the whole-second instant is on the rising edge, and the duty cycle is 53.6871%. The LPWM offset calculation differs from S100. On S600, PPS is output by another GMAC instance by default, and must be additionally configured according to the NIC port in use.

</DocScope>

For mode switching, period configuration, and NIC selection on S600, see [Acore Eth PPS Introduction](./hardware.md#Acore_Eth_PPS). For how to calculate the LPWM offset, see [Synchronization Alignment Scheme](./scenarios/index.md#synchronization-alignment-scheme).

## Hardware Using the Time Source and PPS

### Hardware Using the Time Source

#### CIM

CIM (Camera Interface Module) latches timestamps in hardware at two instants: when the LPWM trigger pulse arrives (trig_tv) and at frame start (tv). Which clock the latched value comes from is determined by the global time source globaltime, and must be set before the camera starts streaming.

| Platform | globaltime Value | Clock Latched by CIM | Description |
|---|---|---|---|
| RDK S100 | 2 (RTC) | MCU-side RTC | The RTC axis must be aligned to the NIC PHC by timesync_sample -r, see [Scheme 1: Time Source Connected to Acore](./software_config.md#quick_start_scheme1) |
| RDK S600 | 1 (PHC) | PHC of the xgmac NIC | phcindex selects xgmac0~2 (corresponding to 10G ports such as eth1). The lidar port eth0 is gmac, and CIM cannot take timestamps from gmac; it takes the PHC of eth1, which is then aligned to eth0 by phc2sys of the hobot-timesync service |

For how to view and set globaltime, see [Global Time Source Configuration](#globaltime). For the complete signal chains of the two platforms, see [3.1 Acore Time Synchronization Scheme](./scenarios/scenario_camera_lidar.md#sync-verify-prereq).

#### CAN

CAN frames are received by the MCU's FlexCAN controller. When the firmware includes the CAN hardware timestamping change, the controller latches the RTC time at the start of frame (SOF) as the timestamp of that frame, and then passes it through to Acore via IPCF. For the firmware and patches, see [PRODUCT_IMAGE Macro and Auto-Start at Power-On](./software_config.md#product_image); for usage, see [2.2 IMU](./sensor_principle.md).

#### Other Peripherals

- ETH NIC: PTP messages are timestamped in the NIC hardware; this is what the -H parameter of ptp4l uses. The NIC PHC is both the source of lidar timestamps and the alignment reference for the whole system.
- MCU FlexCAN: in addition to CAN hardware timestamping, the TimeKeeper on the MCU side also snapshots the RTC on the PPS edge; for the mechanism, see [PPS Snapshot Alignment](#pps_snapshot).

### Hardware Using PPS

#### LPWM

##### LPWM Module

LPWM is a PWM-like signal source, generally used in the camsys system to trigger sensor exposure. LPWM itself also requires external triggering. After receiving a trigger signal, it outputs a square wave with a frequency of 1Hz-500KHz, an active high level of 0us-4095us, and a default precision of 1us, according to the configured period, high-time, offset, and other parameters.

S100 has a total of 3 LPWM chips, and each LPWM chip has 4 LPWM channels. Configure them according to the actual hardware connection.

The main implementation of the S100 camera synchronization feature relies on the LPWM module. It supports multiple trigger signal sources on S100 and generates multi-channel configurable PWM signals that are output to external cameras (optionally forwarded via SerDes), thereby achieving synchronization between the trigger source and the camera as well as synchronization among all cameras.

The main points to note when using LPWM are:

- The channel configured and used by the actual hardware connection.
- LPWM sync trigger source selection: supports MCU RTC/PPS0/PPS1/ETH PPS0/ETH PPS1/MCU ETH PPS, etc.
- LPWM offset configuration based on the sync trigger source: must be adapted according to frame rate requirements, PPS period, phase requirements, etc.
- LPWM target signal waveform: period, duty_time, and other parameters.
- LPWM extended features: slow synchronization threshold, adjust_step configuration.

##### LPWM Sync Source{#lpwm-同步源}

LPWM working principle: LPWM is triggered by a PPS trigger source. As a Target-side device on the Trigger Bus, each LPWM device can independently configure and select its trigger source.

The process of transmitting the received PPS signal to cam-trig is shown in the figure below. The PPS trigger is connected to the LPWM module, triggering the LPWM output, and the LPWM output is connected to the camera:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/cam_sync/05_camera_sync_01.png" alt="Flow diagram of PPS signal transmission to cam-trig" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

For more on the function of the sync source PPS, refer to: [PPS Description](./hardware.md#PPS).

:::info Note

Notes on using LPWM trigger sources:

- Multiple external trigger sources are one-of-many; one LPWM module can select only one of them.
- Different LPWMs are synchronized through the external trigger source; they are synchronized when using the same source.
- Different channels of the same LPWM module use the same trigger source and can be configured with different offset/period/duty parameters.
:::

##### LPWM Configuration Item Description

1. trigger_mode [0, 1]: LPWM trigger mode. 0 is internal software trigger, 1 is external trigger.

2. trigger_source [0, 10]: LPWM trigger source. To use an external trigger source, set trigger_mode to 1. In general scenarios use 0; the trigger period defaults to 1s.

| trigger_source Value | Corresponding Trigger Source |
|-------------------|-------------|
| 0                 | aon_rtc_pps |
| 1                 | reserve |
| 2                 | pps0 |
| 3                 | pps1 |
| 4                 | pps2 |
| 5                 | reserve |
| 6                 | pcie0_ptm_pps |
| 7                 | pcie1_ptm_pps |
| 8                 | acore_eth0_pps |
| 9                 | acore_eth1_pps |
| 10                | mcu_eth_pps |

3. period [2, 1000000)us: period of the square wave output by LPWM.

4. offset [0, 1000000)us: offset time of the first waveform in each trigger period of LPWM; must be smaller than period.

5. duty_time [0, 4096)us: active high time of the LPWM output waveform; must be smaller than period.

6. threshold [0, 65535]us: slow synchronization feature threshold, an advanced feature that can generally be ignored.

7. adjust_step [0, 15]: adjustment time per step adjust_time = 2^adjust_step, an advanced feature that can generally be ignored.

##### LPWM Configuration Calculation

The LPWM trigger source is PPS, typically with a period of 1 s. After receiving a trigger signal, LPWM first applies a time offset, then outputs a continuous square wave whose period and active level duration are determined by the configuration. When the next trigger signal arrives, the offset and waveform output repeat.

The offset setting depends on the sensor fps. If the fps cannot evenly divide 1 s, an offset must be set; otherwise set the offset to 0.

For a common case with a 30 fps sensor, period should be set to 1s/fps = 33333us. After running 30 frames, the sensor takes 999,990us, leaving a 10us gap before the next PPS trigger, so offset should be set to 10us (at least 10us and at most period - duty_time us; to be safe, add 1 to the calculated offset). Otherwise LPWM outputs 31 square waves in 1 s.

Due to hardware or peripheral differences, PPS may fall in the high-level region. If slow synchronization is disabled, or after successful slow synchronization the high-level region must finish before entering the next trigger period (i.e., offset is recalculated), the LPWM waveform may not reach the expected count within a trigger period, causing the sensor frame rate under exposure synchronization to be lower than expected. You can increase the offset appropriately to ensure PPS always falls in the low-level region and output the expected waveform.

```text
Period = 1000000 / fps
Offset = 1000000 - Period * fps + 1
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/camsys/lpwm_01.png" alt="LPWM diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

###### Recommended Configurations

| Use case | trigger_source | trigger_mode | duty_time | offset | period |
|---------|----------------|--------------|-----------|--------|--------|
| All 30 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 33333 |
| All 25 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 40000 |
| 12.5/25 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 80000/40000 |
| 30/10 fps | 8(eth0)/9(eth1) | 1 | 100 | 11 | 33333/100000 |

#### RTC

When the PPS edge arrives, the RTC latches its own snapshot in hardware for timesync_sample to calculate the offset from PHC. The TimeKeeper on the MCU side corrects the RTC on the same edge, with a correction granularity of one RTC tick (about 30.5 µs). For the configuration method, see [MCU-side TimeKeeper Configuration](./software_config.md#mcu_timekeeper).

#### PHC

The Acore NIC can receive external PPS (connected to the PPS source pad) and latch a PHC snapshot on the edge; it can also output PPS according to its own PHC, see [Acore Eth PPS Introduction](#Acore_Eth_PPS).

## Glossary and Abbreviations

| Abbreviation | Full Name | Description |
|---|---|---|
| RTC | Real-Time Clock | |
| PHC | PTP Hardware Clock | PHC0 refers to the PHC of eth0 (`/dev/ptp0`), and PHC1 refers to `/dev/ptp1` |
| PTP | Precision Time Protocol | IEEE 1588 |
| gPTP | generalized Precision Time Protocol | IEEE 802.1AS |
| PPS | Pulse Per Second | A hardware pulse with a period of 1 second |
| NTP | Network Time Protocol | |
| master / slave | | Roles of PTP clocks. The master provides time to others; the slave follows an external master clock |
| GPS | Global Positioning System | |
| NMEA | National Marine Electronics Association | Here refers to the message format output by the GPS module via UART. This page involves the `GNRMC` sentence, which contains UTC time and date |
| UART | Universal Asynchronous Receiver/Transmitter | |
| 8N1 | | Serial port parameters: 8 data bits, no parity, 1 stop bit |
| NIC | Network Interface Card | |
| GIC | Generic Interrupt Controller | |
| LPWM | Light Pulse Width Modulation | A PWM-like waveform generation module inside the chip; can be triggered by PPS and used for camera exposure synchronization |
| HAL | Hardware Abstraction Layer | The HAL device node through which Acore reads RTC snapshots is `/dev/hrtc0` |
| IPC | Inter-Processor Communication | The communication channel between Acore and MCU |
| TimeKeeper | | A software object corresponding to each clock in the MCU-side time synchronization service, responsible for correcting that clock according to the configured time source |
| PI servo | Proportional-Integral Servo | Used by `ptp4l`, `phc2sys`, and `timesync_sample` to adjust clock frequency based on the offset |
| STBM | | Another set of clocks on the MCU side (TimeKeeperStbmPhc, TimeKeeperStbmGpt), not used on S100 |
