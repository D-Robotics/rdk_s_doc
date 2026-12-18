---
sidebar_position: 1
title: "3.1 Acore (lidar and camera) Time Synchronization Scheme"
description: "sample_timesync_camera_lidar usage instructions: prerequisites, build, run, output interpretation, and FAQ for ISX031STD camera LPWM synchronous exposure and Mid-360 point cloud and IMU timestamp alignment verification on RDK S100 and RDK S600"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 3.1 Acore (lidar and camera) Time Synchronization Scheme

sample_timesync_camera_lidar verifies whether the three data paths (ISX031STD camera, Mid-360 lidar point cloud, and the lidar's built-in IMU) have timestamps on the same time reference, providing a quantified alignment offset and an automatic pass/fail conclusion. After reading this page, you can complete the prerequisite configuration, build, and run the sample, and determine from the output whether the three data paths are aligned.

:::info Scope
- Paragraphs, tables, and steps beginning with RDK S100 or RDK S600 apply only to that platform. Content not marked with a platform is common to both platforms.
- For time synchronization principles (PTP, PPS, timesync_sample, and MCU TimeKeeper mechanisms), see [Time Synchronization](../01_hardware.md); this page does not elaborate.
:::

## Functional Overview

1. The PTP timestamp in the header of the two lidar data paths (time_type is 1) comes from the board-side NIC hardware clock PHC (PTP Hardware Clock) that the lidar locks onto.
2. The trigger instant trig_tv of a camera frame is latched in hardware by CIM (Camera Interface Module) on the LPWM trigger edge. The time axis of trig_tv differs by platform; the synchronization chains of the two platforms are listed separately below.

<DocScope products="RDK S100">

On RDK S100, camera timestamps use the RTC axis, and `timesync_sample -r` aligns the RTC (Real-Time Clock) to PHC0.

| Data Path | Timestamp Source | Time Axis |
|---|---|---|
| ISX031STD camera, LPWM 30 Hz triggering exposure frame by frame | trig_tv latched by CIM hardware on the trigger edge (globaltime is 2) | RTC (/dev/hrtc0), aligned to PHC0 by `timesync_sample -r` |
| Mid-360 point cloud | Packet header PTP timestamp (time_type is 1) | PHC0 (/dev/ptp0) |
| Mid-360 built-in IMU | Packet header PTP timestamp | PHC0 (/dev/ptp0) |

```mermaid
flowchart LR
    PTP["ptp4l master<br/>eth0"] --> PHC[("PHC0<br/>/dev/ptp0")]
    LIDAR["Mid-360<br/>gPTP slave"] -->|"packet header timestamp"| PHC
    PHC -->|"timesync_sample -p 0 -P 4 -r<br/>via IPC"| RTC[("RTC<br/>/dev/hrtc0")]
    PPS["eth0 PPS second pulse"] --> LPWM["LPWM 30 Hz"]
    LPWM -->|"SerDes reverse channel FSYNC"| CAM["ISX031STD camera"]
    LPWM -->|"Trigger edge latch"| CIM["CIM records trig_tv"]
    CIM --> RTC
```

The synchronization chain has five steps:

1. Mid-360 synchronizes to the board-side NIC clock PHC0 as a gPTP slave; the point cloud and IMU packet header timestamps use this clock.
2. LPWM is triggered by the eth0 pulse-per-second output (PPS) and triggers ISX031 exposure frame by frame at 30 Hz.
3. When the trigger pulse arrives, CIM hardware records the current RTC time (globaltime is 2), which is the trig_tv in the frame information.
4. timesync_sample continuously synchronizes PHC0 time to RTC so that trig_tv and the lidar timestamps are on the same time reference.
5. The sensor starts exposing after receiving FSYNC. Pixel readout passes through the on-chip ISP pipeline and is then output via MIPI.

</DocScope>

<DocScope products="RDK S600">

On RDK S600, camera timestamps directly use the PHC of the eth1 (xgmac0) NIC and are on the same PTP axis as the lidar, without synchronizing the RTC through the MCU (Microcontroller Unit).

| Data Path | Timestamp Source | Time Axis |
|---|---|---|
| ISX031STD camera, LPWM 30 Hz triggering exposure frame by frame | trig_tv latched by CIM hardware on the trigger edge (globaltime is 1, ts_if is eth1) | PHC of the eth1 (xgmac0) NIC |
| Mid-360 point cloud | Packet header PTP timestamp (time_type is 1) | PHC of eth0 (gmac), the NIC where the lidar is connected, i.e. /dev/ptp1 |
| Mid-360 built-in IMU | Packet header PTP timestamp | Same as above |

```mermaid
flowchart LR
    PTP["ptp4l master<br/>eth0"] --> PHCE[("eth0 PHC<br/>/dev/ptp1")]
    LIDAR["Mid-360<br/>gPTP slave"] -->|"packet header timestamp"| PHCE
    PHCE -->|"hobot-timesync service phc2sys<br/>eth0 aligned to eth1"| PHCX[("eth1 PHC<br/>xgmac0")]
    PHCX -->|"globaltime is 1, ts_if is eth1"| CIM["CIM records trig_tv"]
    PPS["gmac PPS second pulse"] --> LPWM["LPWM 30 Hz"]
    LPWM -->|"SerDes reverse channel FSYNC"| CAM["ISX031STD camera"]
    LPWM -->|"Trigger edge latch"| CIM
    TSS["timesync_sample<br/>Enable gmac second pulse"] --> PPS
```

The synchronization chain has five steps:

1. Mid-360 synchronizes to the PHC of eth0, the NIC where the lidar is connected, as a gPTP slave; the point cloud and IMU packet header timestamps use this clock.
2. The system hobot-timesync service uses phc2sys to align the PHC of eth1 (xgmac0) to eth0. The lidar port eth0 is gmac, and CIM cannot take timestamps from gmac, so camera timestamps use the PHC of eth1.
3. LPWM is triggered by the gmac pulse-per-second output (PPS) and triggers ISX031 exposure frame by frame at 30 Hz. The pulse-per-second output is enabled by timesync_sample.
4. When the trigger pulse arrives, CIM hardware records the eth1 PHC time (globaltime is 1, ts_if is eth1), which is the trig_tv in the frame information, on the same PTP axis as the lidar timestamps.
5. The sensor starts exposing after receiving FSYNC. Pixel readout passes through the on-chip ISP pipeline and is then output via MIPI.

</DocScope>

### Hardware Data Flow Description

The wiring principles of the two platforms are the same: the camera is connected to the camera interface via GMSL, and the lidar is connected to eth0. The deserializer port used by the camera, the source of the pulse-per-second signal, and the clock source of the camera timestamps differ; they are described separately below.

<DocScope products="RDK S100">

There are four hardware connections:

1. The ISX031STD iemb module connects to the board camera interface via a GMSL coaxial cable, with a SerDes expansion board in between. Image data uses mipi rx 4. The module works in 30 fps synchronous exposure mode.
2. LPWM is triggered by the pulse-per-second output (PPS) of eth0. The trigger signal connects to the deserializer's GPIO (MFP5) and is sent to the module's FSYNC via the SerDes reverse channel, starting exposure frame by frame.
3. Connect Mid-360 to eth0 with a network cable. The board-side eth0 address is 192.168.1.5/24, and the lidar address is 192.168.1.15.
4. Set the Mid-360 streaming target to the board at 192.168.1.5. The point cloud is sent to UDP port 56301, and the built-in IMU data is sent to UDP port 56401.

Camera timestamps use the MCU-side RTC, which is aligned to the NIC clock of eth0 by timesync_sample via IPC, with no additional wiring involved.

The internal data flow of camera triggering, image data, and lidar data on the board is shown in the figure below.

![sample_timesync_camera_lidar hardware connection and data flow diagram (RDK S100)](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sample_timesync_camera_lidar_s100.png)

</DocScope>

<DocScope products="RDK S600">

There are four hardware connections:

1. The ISX031STD iemb module connects to the board camera interface via a GMSL coaxial cable, with a SerDes expansion board in between. Deserializer ports are 0 to 3; configure according to the port the camera is actually connected to; the measured setting is mipi_rx 3. The module works in 30 fps synchronous exposure mode.
2. LPWM is triggered by the pulse-per-second output (PPS) of gmac, and the pulse-per-second output is enabled by timesync_sample. The trigger signal connects to the deserializer's GPIO (MFP5) and is sent to the module's FSYNC via the SerDes reverse channel, starting exposure frame by frame.
3. Connect Mid-360 to eth0 with a network cable. The board-side eth0 address is 192.168.1.5/24, and the lidar address is 192.168.1.15.
4. Set the Mid-360 streaming target to the board at 192.168.1.5. The point cloud is sent to UDP port 56301, and the built-in IMU data is sent to UDP port 56401.

Camera timestamps directly use the clock of the eth1 (xgmac0) NIC. The clocks of the two NICs eth1 and eth0 are aligned by the hobot-timesync service using phc2sys, with no additional wiring involved.

The internal data flow of camera triggering, image data, and lidar data on the board is shown in the figure below.

![sample_timesync_camera_lidar hardware connection and data flow diagram (RDK S600)](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sample_timesync_camera_lidar_s600.png)

</DocScope>

### Architecture Description{#架构说明}

sample_timesync_camera_lidar has only one executable, camera_lidar_sync. Its source code is split into subdirectories by data source and is located at /app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar.

| Directory / File | Description |
|---|---|
| [camera_lidar_sync](#sync_verify) | Entry program: starts the three streams, collects according to the configuration, and outputs the statistics report and RESULT verdict |
| camera_flow/ | VIN capture, reads trig_tv, and parses the exposure duration from the EMB embedded data |
| mid-360/ | UDP receive and parsing of Mid-360 point cloud and IMU |
| timesync_align/ | 100 ms grid offset statistics, report output, and PASS verdict |
| sync_cfg_s100.json, sync_cfg_s600.json | Runtime configuration, corresponding to RDK S100 and RDK S600 respectively |
| run_common.sh | Function library shared by the two entry scripts: environment check, setting the time source, starting ptp4l and timesync_sample, running camera_lidar_sync |
| run_s100.sh, run_s600.sh | One-click run entries, corresponding to RDK S100 and RDK S600 respectively; each writes only the step order for its platform, making platform differences clear at a glance |
| firmware/S100/ | MCU firmware S100_MCU_DEBUG.elf with the TimeSync service enabled and the source patches; used by RDK S100 |

## camera_lidar_sync {#sync_verify}

### Functional Overview

camera_lidar_sync starts the camera, Mid-360 point cloud, and Mid-360 IMU data streams simultaneously according to the configuration file, collects for the specified duration, and then outputs a statistics report and RESULT verdict. Details are written to sync_result.csv, including the exposure duration of each frame.

#### Code Location and Directory Structure

Code location: `/app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar/`

Directory structure:

```shell
/app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar/
├── Makefile
├── run_common.sh
├── run_s100.sh
├── run_s600.sh
├── sync_cfg_s100.json
├── sync_cfg_s600.json
├── camera_lidar_sync.c
├── sync_cfg.c
├── sync_cfg.h
├── camera_flow/
│   ├── camera_flow.c
│   └── camera_flow.h
├── mid-360/
│   ├── mid360_lidar.c
│   └── mid360_lidar.h
├── timesync_align/
│   ├── timesync_align.c
│   └── timesync_align.h
└── firmware/
    └── S100/
        ├── S100_MCU_DEBUG.elf
        └── patch/
```

For the exposure center calculation method, see [2.1 Camera](../03_sensor_principle.md#exposure-center).


### Prerequisites {#sync-verify-prereq}

The following conditions must be met before running camera_lidar_sync. The entry script (run_s100.sh or run_s600.sh) checks the tools, NIC addresses, and dependencies, and automatically starts ptp4l, phc2sys, and timesync_sample; the common steps are in run_common.sh. The following four items are common to both platforms.

| Condition | Operation | Check |
|---|---|---|
| Dependency packages installed | linuxptp, ethtool, hobot-sp-samples, hobot-multimedia-samples, hobot-spdev | `command -v ptp4l phc2sys phc_ctl ethtool`, and `ls /app/timesync_demo/sample_timesync/Makefile` |
| Board-side eth0 address is 192.168.1.5/24 | For the configuration method, see [Network Configuration](/System_configuration/network_config) | `ip addr show eth0` |
| Mid-360 streaming target configured | Lidar host points to 192.168.1.5; point cloud and IMU are sent to ports 56301 and 56401 | The entry script checks that the arp table contains an entry for 192.168.1.x |
| Board-side gPTP master running | Started by the entry script, or started manually, see [gPTP master](#gptp-master) | `pidof ptp4l` shows only one instance, and the lidar synchronization status is locked |

<DocScope products="RDK S100">

RDK S100 additionally requires the following three items. Camera timestamps use the RTC axis and depend on the MCU firmware and timesync_sample aligning the RTC to PHC0.

| Condition | Operation | Check |
|---|---|---|
| MCU firmware has the TimeSync service enabled | Flash the firmware under firmware/S100/, see [MCU Firmware](#mcu-firmware) | Use `cat /sys/class/remoteproc/remoteproc_mcu1/mcu_version` to view the build time. The timesync_sample log has no `ipc send data failed` |
| PHC0 and RTC are synchronized | `timesync_sample -p 0 -P 4 -r` runs continuously, see [timesync_sample](#timesync-sample) | `Get Time From Acore success` appears in the MCU log |
| Sensor configuration | isx031std-30fps-iemb, LPWM trigger_source 8, 30 fps, see [sensor configuration](#sensor-config) | Frames are produced after the camera starts streaming |

</DocScope>

<DocScope products="RDK S600">

RDK S600 additionally requires the following four items. Camera timestamps use the PTP axis, and there is no need to flash the MCU firmware or align the RTC to PHC.

| Condition | Operation | Check |
|---|---|---|
| hobot-timesync service has phc2sys configured | Use srpi-config to set eth0 to master-gptp, select eth0 as the phc2sys source, and check eth1 and CLOCK_REALTIME as targets, see [phc2sys row](/System_configuration/ptp_timesync#phc2sys-行) | The phc2sys row in the `systemctl status hobot-timesync` output has source eth0 and targets eth1 and CLOCK_REALTIME, see [Status Check](/System_configuration/ptp_timesync#状态查看) |
| hobot_cim driver includes the trig_tv conversion fix | Use the RDK OS V5.1.0 image, which has been measured to meet the requirement (the bundled driver includes the fix); for earlier versions, handle according to [FAQ](#sync-verify-faq) | After streaming starts, dmesg has no `diff time abnormal` |
| libisx031std.so supports the iemb configuration | Use the RDK OS V5.1.0 image, which has been measured to meet the requirement (the bundled library already supports it); for earlier versions, handle according to [FAQ](#sync-verify-faq) | `hbn_camera_create` does not report -65546 |
| Run with sync_cfg_s600.json | globaltime is 1, ts_if is eth1, mipi_rx is 3, lpwm_offset_us is 11, see [Configuration Description](#sync-verify-config) | The `Set global time source` step of run_s600.sh prints `ts_if: eth1 (xgmac0 -> phcindex 3)` and `globaltime source: 1` |

</DocScope>

#### gPTP master {#gptp-master}

The lidar locks to the board-side NIC clock PHC as a gPTP slave, so the board must have a gPTP master. The `Start ptp4l master` step of the entry script starts it automatically; for long-term operation, use srpi-config to configure eth0 as master gPTP, see [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync). Choose only one of the two methods. The manual startup steps are as follows, consistent with the built-in commands of the entry script.

1. Find out the PHC index of the lidar NIC.

```bash
ethtool -T eth0
```

Expected result: the `PTP Hardware Clock` value in the output is the PHC index, 0 on RDK S100 and 1 on RDK S600, corresponding to device node /dev/ptpN.

2. Start ptp4l and phc2sys, replacing N with the index found in the previous step.

```bash
ptp4l -i eth0 -H -m -l 6 -2
phc2sys -s /dev/ptp<N> -S 1.0 -O 0 -q -l 6
```

Expected result: `pidof ptp4l` shows only one instance. grand master appears in the ptp4l log, and the lidar synchronization status is locked.

:::caution Only one ptp4l on eth0
- If the entry script finds that a ptp4l is already running on eth0, it reuses it directly and does not start a second one, nor does it start phc2sys.
- If you have configured eth0 with srpi-config, do not manually start a second ptp4l; first confirm with `pidof ptp4l` that there is only one instance.
- Logs are in /tmp/ptp4l_camera_lidar_sync.log and /tmp/phc2sys_camera_lidar_sync.log.
:::

The phc2sys started by the entry script itself only aligns the system clock to the PHC of the lidar NIC and does not affect the sample verdict. For handling NTP and phc2sys adjusting the system clock at the same time, see [Clock and RTC Synchronization](/System_configuration/rtc_ntp).

#### MCU Firmware {#mcu-firmware}

<DocScope products="RDK S100">

The camera trigger instant trig_tv uses the RTC axis, so the MCU firmware must have the TimeSync service enabled: the RTC time source is IPC (Inter-Process Communication), and `Timesync_Init()` is called in the power-on task to start automatically. The official image has this service disabled by default, which manifests as timesync_sample reporting `timesync ipc send data failed` and camera timestamps staying on the unsynchronized RTC.

The sample directory firmware/S100/ provides the following files:

| File | Content |
|---|---|
| S100_MCU_DEBUG.elf | GccDebugLite build, stripped (1.2 MB), build time Dec 8 2026 11:22:12 |
| patch/0001-feat-timesync-cr_id_skip-Enable-IPC-to-RTC-time-sync.patch | MCU Service repository Hobot_TimeSync.c: RTC time source set to IPC, RTC and IPC TimeKeepers enabled |
| patch/0002-feat-timesync-cr_id_skip-Auto-start-time-sync-service.patch | MCU Target repository HorizonTask.c: calls `Timesync_Init()` after Rtc_Init in OsTask_SysCore_Startup |

The default firmware path on the board is /lib/firmware/S100_MCU_DEBUG.elf, loaded by /sys/class/remoteproc/remoteproc_mcu0. The flashing steps are as follows. Flashing restarts the MCU; stop the running timesync_sample and this sample first. During the MCU restart, functions provided by the MCU such as LPWM triggering and CAN (Controller Area Network) pass-through are interrupted.

1. Copy the firmware to /lib/firmware on the board; skip if it already exists.

```bash
cp firmware/S100/S100_MCU_DEBUG.elf /lib/firmware/S100_MCU_DEBUG.elf
```

Expected result: /lib/firmware/S100_MCU_DEBUG.elf exists.

2. Check the MCU state; if running, stop it first.

```bash
cat /sys/class/remoteproc/remoteproc_mcu0/state
echo stop > /sys/class/remoteproc/remoteproc_mcu0/state
```

Expected result: the serial log shows MCU1 entering wfi. Executing start before wfi is reached overwrites the code in sram and causes the system to hang. When the state is offline, stop reporting Invalid argument is normal.

3. Select the firmware and start it. The firmware node defaults to the name in the device tree; if not changed, start reports No such file or directory.

```bash
echo S100_MCU_DEBUG.elf > /sys/class/remoteproc/remoteproc_mcu0/firmware
echo start > /sys/class/remoteproc/remoteproc_mcu0/state
```

Expected result: state changes to running.

4. Confirm that the new firmware is active; the build time should match the build time listed in the table above.

```bash
cat /sys/class/remoteproc/remoteproc_mcu1/mcu_version
```

Expected result: the output build time is Dec 8 2026 11:22:12.

After rebooting the board, remoteproc does not automatically load the firmware (state is offline), and the RTC runs freely from boot without anyone synchronizing it, so camera timestamps and lidar timestamps differ by about 30 years. run_s100.sh automatically performs the loading steps above when it detects that remoteproc is offline on the RTC axis. When starting streaming manually, bring up the MCU according to the steps above. For the complete description of starting and stopping MCU1, see [MCU Quick Start Guide](/Advanced_development/mcu_development/basic_information#start_mcu1).

To check whether the MCU-side time synchronization service has started, see whether the MCU boot log contains `Rtc_SetSnapshotSource: 10` (10 is MCU ETH PPS, corresponding to `-P 4` on the Acore side). Running `TimeSyncCtrl 1` on the MCU side enables printing of the per-second synchronization offset; for command details, see [TimeSyncCtrl Commands](../02_software_config.md#timesyncctrl).

</DocScope>

<DocScope products="RDK S600">

RDK S600 camera timestamps do not go through the RTC axis, so there is no need to enable the MCU-side TimeSync service, flash the firmware under firmware/S100/, or perform remoteproc loading.

</DocScope>

#### timesync_sample {#timesync-sample}

<DocScope products="RDK S100">

timesync_sample synchronizes PHC0 time to the MCU RTC over IPC. Its source is installed on the board at /app/timesync_demo/sample_timesync with hobot-sp-samples. run_s100.sh rebuilds it with `make -B` and starts it each time. The manual run steps are as follows.

1. Build.

```bash
cd /app/timesync_demo/sample_timesync
make -B
```

Expected result: timesync_sample is generated in the current directory. When the board clock is set back, incremental make does not take effect; `make -B` forces a rebuild, taking about 0.6 s.

2. Run.

```bash
./timesync_sample -p 0 -P 4 -r
```

Expected result: `timesync ipc send data succeed` appears in the Acore log, and `Get Time From Acore success` appears in the MCU log.

Command parameter description:

| Parameter | Meaning |
|---|---|
| `-p 0` | Select the PHC of NIC 0 (eth0). run_s100.sh finds the PTP clock number of the lidar NIC with `ethtool -T` and passes it in; eth0 of RDK S100 is 0 |
| `-P 4` | The PPS source listened to on the Acore side is 4, i.e. MCU ETH PPS (/dev/pps4). The source configured by MCU-side `TimeSync_PPS_Index` must match it |
| `-r` | Synchronize Acore NIC time to the MCU RTC over IPC |

For the full set of parameters and the `-P` index table, see [Combined Synchronization of timesync_sample and MCU](../02_software_config.md#timesync_sample).

</DocScope>

<DocScope products="RDK S600">

On RDK S600, timesync_sample is started by run_s600.sh and is only responsible for enabling the gmac pulse-per-second output for LPWM triggering; it does not synchronize the RTC. Its source is installed on the board at /app/timesync_demo/sample_timesync with hobot-sp-samples; run_s600.sh rebuilds it with `make -B` each time. The value of `-p` is the PTP clock number found with `ethtool -T eth0`; eth0 of RDK S600 is 1. `-P 4` is the same as on RDK S100. For the full set of parameters, see [Combined Synchronization of timesync_sample and MCU](../02_software_config.md#timesync_sample).

</DocScope>

#### sensor configuration {#sensor-config}

The camera sample depends on the `isx031std-30fps-iemb` configuration in hobot-spdev. The items common to both platforms are as follows.

| Item | Value | Description |
|---|---|---|
| Configuration file | `hobot-spdev/src/vp_sensors/isx031std/linear_1920x1536_yuv422_30fps_4lane_iemb.c` | sensor_name is `isx031std-30fps-iemb`, matched by name in the hobot-spdev configuration list, corresponding to runtime.sensor_name in sync_cfg |
| Output format | 1920×1536 YUV422, 30 fps, 4 lane | YUV sensor with on-chip ISP |
| config_index | 576 | bit9 trigger synchronization mode (B_TRIG_SHUTTER_SYNC) plus bit6 enable F-EBD embedded data line output (B_EMBEDDED_DATA) |
| LPWM | trigger_source 8, trigger_mode 1, period 33334 µs, duty_time 100 µs | Triggered by Acore NIC PPS, once per frame |

Platform-specific items:

<DocScope products="RDK S100">

| Item | Value | Description |
|---|---|---|
| mipi rx | 4 | GMSL connection |
| LPWM offset | 29800 µs (original value in sensor configuration) | Calculated according to Acore eth0 PPS fixed mode (rising edge at 536.871 ms); sync_cfg_s100.json does not override it |

</DocScope>

<DocScope products="RDK S600">

| Item | Value | Description |
|---|---|---|
| mipi rx | 3 | GMSL connection. The GMSL deserializer ports of RDK S600 are 0 to 3; configure runtime.mipi_rx according to the port the camera is actually connected to |
| LPWM offset | 11 µs (overridden by runtime.lpwm_offset_us) | The offset in the sensor configuration is calculated for the pulse-per-second phase of RDK S100. In RDK S600 fixed mode, the rising edge of the pulse-per-second output is the whole second; 11 µs places PPS in the low-level region of the LPWM waveform |

</DocScope>

For the meaning of each LPWM field, see [Multi-Camera and Synchronization with Lidar](./index.md). For the two PPS modes and offset calculation, see [Acore Eth PPS Introduction](../01_hardware.md#Acore_Eth_PPS). For EMB data parsing, see [EMB DATA Receive and Parse](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/features/emb_data).

### Build {#sync-verify-build}

1. Run make in the source path.

```shell
cd /app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar
make
```

Expected result: the executable camera_lidar_sync is generated in the current directory. Compilation depends on /usr/hobot/include and links libvpf, libvio, libcam, libhbmem, and libcjson. When incremental make does not take effect due to the board clock being set back, run `make -B`.

### Run

#### How to Run the Program {#sync-verify-run}

One-click run requires root and collects for 60 s by default. Each platform uses its own entry script, which reads the configuration file for that platform by default; the second parameter can specify another configuration file.

<DocScope products="RDK S100">

1. One-click run, reads sync_cfg_s100.json by default.

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar
./run_s100.sh
./run_s100.sh 300
```

Expected result: the terminal prints one real-time line per 100 ms grid, and at the end outputs the statistics report and `RESULT: PASS`; details are written to sync_result.csv. For the meaning of each field, see [Run Results Description](#sync-verify-output).

2. When the synchronization chain has already been started by yourself, you can run the collection program directly.

```bash
./camera_lidar_sync -c sync_cfg_s100.json -d 60
```

Expected result: same as above.

</DocScope>

<DocScope products="RDK S600">

1. One-click run, reads sync_cfg_s600.json by default.

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_camera_lidar
./run_s600.sh
./run_s600.sh 300
```

Expected result: the terminal prints one real-time line per 100 ms grid, and at the end outputs the statistics report and `RESULT: PASS`; details are written to sync_result.csv. For the meaning of each field, see [Run Results Description](#sync-verify-output).

2. When the synchronization chain has already been started by yourself, you can run the collection program directly.

```bash
./camera_lidar_sync -c sync_cfg_s600.json -d 60
```

Expected result: same as above.

</DocScope>

The steps of the two entry scripts are as follows. If any check fails, the script exits directly and prints the reason; at the start of each step it prints `== 步骤名 ==`. RDK S100 has one additional step, `Start MCU firmware if offline` (which acts only when remoteproc is offline).

<DocScope products="RDK S100">

| Step | Action | Description |
|---|---|---|
| 1 Environment check | Check root, ptp4l, phc2sys, phc_ctl, ethtool, timesync_sample source, make, and the configuration file. Use `ethtool -T` to find the PTP clock number of the lidar NIC and confirm /dev/ptpN exists. Check that eth0 is 192.168.1.5 and the arp table contains 192.168.1.x | When remoteproc is found to be offline, automatically load /lib/firmware/S100_MCU_DEBUG.elf and start the MCU |
| 2 Global time source | `echo 2 > /sys/devices/platform/soc/soc:globaltime/globaltime` | Must be set before the camera starts streaming; otherwise early frames stay on the unsynchronized RTC axis |
| 3 Start synchronization | When the lidar NIC PHC and system time differ by more than 1 s, first run `phc_ctl /dev/ptp0 set`. `ptp4l -i eth0 -H -m -l 6 -2`. `phc2sys -s /dev/ptp0 -S 1.0 -O 0 -q -l 6`. `make -B -C /app/timesync_demo/sample_timesync`. `timesync_sample -p 0 -P 4 -r` | After boot, PHC counts from 0 and can differ from the RTC by decades; timesync_sample -r can only fine-tune, so align it one step first. When executed, it prints `ptp0 differs from system time by Ns, stepping it to system time`. If ptp4l is already on eth0, reuse it. Logs are written to /tmp/ptp4l_camera_lidar_sync.log, /tmp/phc2sys_camera_lidar_sync.log, and /tmp/timesync_camera_lidar_sync.log respectively. run_s100.sh cleans up the processes it started when exiting |
| 4 Wait for alignment | Wait 10 s. When run_s100.sh starts ptp4l itself, check that grand master appears in the ptp4l log. If ipc send data failed appears in the timesync_sample log, only warn. Use hwclock to read /dev/rtc0 and compare with date to minute precision, waiting at most 60 s | Minute-level comparison is only a rough check. For the precise axis offset, see `TimeKeeperRTC and TimeKeeperIPC Offset` in the MCU log |
| 5 Collection | `./camera_lidar_sync -c sync_cfg_s100.json -d <秒数>` | If camera_lidar_sync is not built, run make first. The program first waits for the two lidar streams to stabilize for 3 s (at most 60 s, continuing with a warning on timeout), then starts the camera |

</DocScope>

<DocScope products="RDK S600">

| Step | Action | Description |
|---|---|---|
| 1 Environment check | Check root, ptp4l, phc2sys, phc_ctl, ethtool, timesync_sample source, make, and the configuration file. Use `ethtool -T eth0` to find the PTP clock number (1 on RDK S600) and confirm /dev/ptp1 exists. Check that eth0 is 192.168.1.5 and the arp table contains 192.168.1.x | Does not load the MCU firmware |
| 2 Global time source | Automatically detect the globaltime sysfs node (on RDK S600 in the form `soc/<addr>.globaltime/globaltime`; the script takes the first regular file). According to the value eth1 of ts_if, read the device tree node name xgmac0, calculate phcindex = 3 + 0 = 3, and write it to phcindex in the same directory. `echo 1 > …/globaltime` | If ts_if is filled with a non-xgmac NIC, it reports an error and exits directly: `ts_if ethX is 'gmacN', CIM hardware timestamp source must be an xgmac port`. Must be set before the camera starts streaming |
| 3 Start synchronization | `ptp4l -i eth0 -H -m -l 6 -2`. `phc2sys -s /dev/ptp1 -S 1.0 -O 0 -q -l 6`. `make -B -C /app/timesync_demo/sample_timesync`. `timesync_sample -p 1 -P 4` (without the RTC synchronization parameter) | If ptp4l is already on eth0, reuse it. Logs are written to /tmp/ptp4l_camera_lidar_sync.log, /tmp/phc2sys_camera_lidar_sync.log, and /tmp/timesync_camera_lidar_sync.log respectively. run_s600.sh cleans up the processes it started when exiting |
| 4 Wait for alignment | Wait 10 s. When run_s600.sh starts ptp4l itself, check that grand master appears in the ptp4l log | Prints `globaltime=1: trig_tv is not on the RTC axis, skip RTC alignment` and skips the RTC alignment check |
| 5 Collection | `./camera_lidar_sync -c sync_cfg_s600.json -d <秒数>` | If camera_lidar_sync is not built, run make first. The program first waits for the two lidar streams to stabilize for 3 s (at most 60 s, continuing with a warning on timeout), then starts the camera |

</DocScope>

#### Program Argument Options Description

When unknown or incomplete arguments are passed, camera_lidar_sync prints help information and exits:

```shell
usage: camera_lidar_sync [-c sync_cfg_s100.json] [-d duration_s]
```

| Parameter | Meaning |
|---|---|
| `-c <配置文件>` | Configuration file path, default sync_cfg_s100.json. For the fields, see [Configuration Description](#sync-verify-config) |
| `-d <秒数>` | Collection duration, overrides runtime.duration_s in the configuration file |

The argument form of the entry scripts is `./run_s100.sh [duration_s] [配置文件]` and `./run_s600.sh [duration_s] [配置文件]`: the first argument is the collection duration (default 60), and the second argument is the configuration file (default sync_cfg_s100.json / sync_cfg_s600.json for each platform; relative paths are relative to the script directory).

#### Run Results

Taking the ISX031STD camera + Mid-360 with the default configuration (align_mode is trigger) as an example, during collection the real-time line has one line per lidar frame, in the following format:

```text
grid#<index>  t=<LiDAR frame start time, in seconds> | camera delta=<±N.NNN>ms | imu delta=<±N.NNN>ms
```

At the end, the statistics report and RESULT are output. The five RESULT criteria are the same for both platforms; if any one is no, the result is FAIL. For the criteria definitions, see [PASS Conditions](./index.md#verify).

<DocScope products="RDK S100">

Example real-time line from running `./run_s100.sh` on RDK S100:

```text
grid#43  t=1781128975.300 | camera delta=-0.039ms | imu delta=+0.216ms
```

Statistics report (excerpt) and RESULT at the end:

```text
Camera-to-Lidar (ref)   : n=847 mean=+0.002ms min=-0.240ms max=+0.240ms (range 0.480ms)
Camera-to-IMU (ref)     : n=847 mean=-0.388ms min=-2.509ms max=+1.460ms (range 3.969ms)
Trigger-vs-grid         : n=283 mean=-0.033ms sigma=0.017ms

RESULT: PASS
  - Lidar PTP sync locked on all packets: yes
  - Trigger on 100ms grid for >=1/4 frames (283/892): yes
  - Trigger-vs-grid |mean| 0.033ms < 0.5ms: yes
  - Trigger-vs-grid range 0.084ms < 0.5ms: yes
  - All camera frames matched nearby lidar/IMU samples (data present): yes
```

</DocScope>

<DocScope products="RDK S600">

Example real-time line from running `./run_s600.sh` on RDK S600:

```text
grid#100        t=92738.300 | camera delta=  -0.042ms | imu delta=  +0.103ms
```

Statistics report and RESULT at the end; for measured conditions, see [Run Results Description](#sync-verify-output):

```text
  Lidar pointcloud packets : 133377, PTP-unsynced: 0
  Lidar IMU samples        : 12805, PTP-unsynced: 0
  Camera frames            : 1733
  Detail csv                : sync_result.csv
  Camera-to-Lidar (ref)   : n=1688 mean=-0.000ms min=-0.239ms max=+0.240ms (range 0.479ms)
  Camera-to-IMU (ref)     : n=1688 mean=+0.133ms min=-1.548ms max=+2.179ms (range 3.727ms)
  Trigger-vs-grid         : n=563 mean=-0.059ms sigma=0.040ms

  RESULT: PASS
    - Lidar PTP sync locked on all packets: yes
    - Trigger on 100ms grid for >=1/4 frames (563/1733): yes
    - Trigger-vs-grid |mean| 0.059ms < 0.5ms: yes
    - Trigger-vs-grid range 0.123ms < 0.5ms: yes
    - All camera frames matched nearby lidar/IMU samples (data present): yes
```

</DocScope>

#### Run Results Description {#sync-verify-output}

The core criterion is the Trigger-vs-grid grid offset; for its definition and interpretation, see [Verification Method and Criteria](./index.md#verify). This section describes the meaning of each field in the real-time line and the report, and gives the measured records.

The real-time line selects the alignment method via runtime.align_mode in the configuration file, the same for both platforms:

| align_mode | Meaning of camera delta | Interpretation |
|---|---|---|
| trigger (default) | The difference between the camera trigger instant closest to the lidar frame start and the frame start | At 30 fps, one trigger in every 3 frames falls exactly on the 100 ms grid; alignment holds when this value is close to 0 and stable |
| exposure_center | The difference between the camera exposure center closest to the lidar frame center (start + 50 ms) and the frame center | Exposure center = trigger instant + trigger delay + line exposure time; this value varies slightly with exposure duration, and alignment holds when it is stable |

| Field | Meaning | Interpretation |
|---|---|---|
| t / center | Lidar frame start instant (100 ms grid) / frame center instant (start + 50 ms) | The point cloud is split into logical frames on the 100 ms grid; the split is determined only by timestamps and is independent of when packets arrive |
| camera delta | See the table above | See the table above |
| imu delta | The difference between the IMU sample closest to the reference instant and the reference instant | Varying within ±3 ms is normal |

The meaning and interpretation of each report line; the composition of the Trigger-vs-grid line differs by platform.

<DocScope products="RDK S100">

| Output | Meaning | Interpretation |
|---|---|---|
| Trigger-vs-grid | For each camera frame, the offset from the trigger instant trig_tv to the nearest 100 ms grid boundary, counting only frames falling within ±2 ms of the grid. Frames in the first 2 seconds after the camera starts streaming (LPWM phase-lock convergence period) have been discarded | Criterion. This offset consists of the axis offset between RTC and PHC0, and the fixed delay and jitter of the LPWM trigger link; it is not affected by trig_delay or align_mode |
| Camera-to-Lidar (ref), Camera-to-IMU (ref) | The offset from the nearest point cloud packet / nearest IMU sample to the exposure center | Used only to confirm that data is being transmitted, not as a criterion. n equal to the number of camera frames means no packet loss |
| RESULT five lines | For definitions, see [PASS Conditions](./index.md#verify) | Any one no means FAIL |

When looking at results, look only at the mean and range of Trigger-vs-grid; the two (ref) lines are only used to confirm that data is being transmitted.

Conditions of the measured record: ptp4l master, phc2sys, and `timesync_sample -p 0 -P 4 -r` are started by run_s100.sh; the MCU firmware is the version under firmware/S100/ with the TimeSync service enabled.

| Metric | Value |
|---|---|
| Trigger-vs-grid mean / sigma | −0.033 ms / 0.017 ms (n = 283) |
| Trigger-vs-grid range | 0.084 ms |
| Frames on the grid | 283 / 892 |
| Camera-to-Lidar (ref) | n = 847, mean +0.002 ms, range 0.480 ms |
| Camera-to-IMU (ref) | n = 847, mean −0.388 ms, range 3.969 ms |
| Real-time line camera delta | −0.039 ms (grid#43); per-second lines vary between −0.03 and −0.05 ms |
| PHC0 and RTC axis offset | About 40 µs (timesync_sample converged state) |
| RESULT | PASS |

</DocScope>

<DocScope products="RDK S600">

| Output | Meaning | Interpretation |
|---|---|---|
| Trigger-vs-grid | For each camera frame, the offset from the trigger instant trig_tv to the nearest 100 ms grid boundary, counting only frames falling within ±2 ms of the grid. Frames in the first 2 seconds after the camera starts streaming (LPWM phase-lock convergence period) have been discarded | Criterion. This offset consists of the axis offset between the two PHCs of eth1 and eth0 (maintained by phc2sys of the hobot-timesync service), and the fixed delay and jitter of the LPWM trigger link; it is not affected by trig_delay or align_mode |
| Camera-to-Lidar (ref), Camera-to-IMU (ref) | The offset from the nearest point cloud packet / nearest IMU sample to the exposure center | Used only to confirm that data is being transmitted, not as a criterion. n equal to the number of camera frames means no packet loss |
| RESULT five lines | For definitions, see [PASS Conditions](./index.md#verify) | Any one no means FAIL |

When looking at results, look only at the mean and range of Trigger-vs-grid; the two (ref) lines are only used to confirm that data is being transmitted.

Conditions of the measured record:

| Item | Condition |
|---|---|
| Hardware | S600_rdk_V0P2 |
| System version | RDK OS V5.1.0, kernel 6.1.158-rt58-DR-5.3.0-2611251907 |
| Software packages | hobot-multimedia-samples 5.1.1-20261125191103, hobot-sp-samples 5.3.0-20261125191103, hobot-camera 5.1.1-20261125191103. libisx031std.so.1 is the 2026-11-22 version |
| Wiring | eth0 connects to Mid-360 (board 192.168.1.5/24, lidar 192.168.1.15). The ISX031STD iemb module connects to mipi_rx 3 |
| hobot-timesync (configured by srpi-config) | eth0 is master-gptp; phc2sys source is eth0, targets are eth1 and CLOCK_REALTIME. run_s600.sh reused the ptp4l of this service and did not start its own |
| Time source and scenario | globaltime is 1, phcindex is 3. Camera static scenario, collected for 60 s |

| Metric | Value |
|---|---|
| Lidar point cloud packets / IMU samples | 133377 / 12805, PTP-unsynced both 0 |
| Camera frames | 1733 |
| Trigger-vs-grid mean / sigma | −0.059 ms / 0.040 ms (n = 563) |
| Trigger-vs-grid range | 0.123 ms |
| Frames on the grid | 563 / 1733 |
| Camera-to-Lidar (ref) | n = 1688, mean −0.000 ms, range 0.479 ms |
| Camera-to-IMU (ref) | n = 1688, mean +0.133 ms, range 3.727 ms |
| Real-time line camera delta | −0.042 ms (grid#100) |
| 20 s short run | Also PASS: n = 160 / 525, mean −0.058 ms, range 0.123 ms |
| RESULT | PASS |

</DocScope>

### Configuration Description {#sync-verify-config}

Each platform has one configuration file; the field names are the same, and fields with different values are shown in the respective tables.

<DocScope products="RDK S100">

RDK S100 uses sync_cfg_s100.json:

| Field | Default | Description |
|---|---|---|
| globaltime.source | 2 | Time reference for camera timestamps; the valid value on RDK S100 is 2 (RTC) |
| globaltime.ts_if | Empty | Not used on RDK S100; keep it empty (empty means no change) |
| sensor.trig_delay_us | 15 | Link delay from LPWM to sensor FSYNC, measured with an oscilloscope. Does not include the 3.8 ms on-chip ISP pipeline delay |
| sensor.trow_us | 19.04 | Time interval between the exposure starts of two adjacent lines |
| runtime.duration_s | 60 | Collection duration; can be overridden by the run_s100.sh argument or `-d` |
| runtime.pcl_port / imu_port | 56301 / 56401 | UDP ports of the point cloud / IMU |
| runtime.sensor_name | isx031std-30fps-iemb | vp sensor configuration name; matches the hobot-spdev configuration list by sensor_name, independent of list order. If not found, prints the available list and exits |
| runtime.link_port | 0 | GMSL link number |
| runtime.mipi_rx | 4 | GMSL deserializer port where the camera is connected; isx031std is 4 on RDK S100. Reports an error and exits before streaming if it is not a valid port on this platform |
| runtime.lpwm_offset_us | 0 | When greater than 0, overrides the LPWM offset in the sensor configuration; when 0, uses the original sensor configuration value |
| runtime.align_mode | trigger | Alignment method of the real-time line: trigger / exposure_center |
| runtime.lidar_multicast_ip | 224.1.1.5 | Lidar multicast address; if empty, receives unicast only. Mid-360 sends packets to this multicast address by default; the sample joins the multicast group on the lidar NIC |
| runtime.lidar_if | eth0 | NIC where the lidar is connected: used to join the multicast group. The pulse-per-second output is also generated by its PTP clock; run_s100.sh finds the PTP clock number with `ethtool -T` and passes it to the `-p` of timesync_sample |
| runtime.csv_path | sync_result.csv | Detail output path |

</DocScope>

<DocScope products="RDK S600">

RDK S600 uses sync_cfg_s600.json:

| Field | Default | Description |
|---|---|---|
| globaltime.source | 1 | Time reference for camera timestamps; RDK S600 takes 1 (PHC) |
| globaltime.ts_if | eth1 | The CIM hardware timestamp takes the PHC of this xgmac NIC. On RDK S600, eth1 is xgmac0; run_s600.sh parses the xgmac number from the device tree node name and writes it to phcindex. Reports an error directly if a non-xgmac NIC is filled in |
| sensor.trig_delay_us | 15 | Link delay from LPWM to sensor FSYNC, measured with an oscilloscope. Does not include the 3.8 ms on-chip ISP pipeline delay |
| sensor.trow_us | 19.04 | Time interval between the exposure starts of two adjacent lines |
| runtime.duration_s | 60 | Collection duration; can be overridden by the run_s600.sh argument or `-d` |
| runtime.pcl_port / imu_port | 56301 / 56401 | UDP ports of the point cloud / IMU |
| runtime.sensor_name | `isx031std-30fps-iemb` | vp sensor configuration name; matches the hobot-spdev configuration list by sensor_name, independent of list order. If not found, prints the available list and exits |
| runtime.link_port | 0 | GMSL link number |
| runtime.mipi_rx | 3 | GMSL deserializer port where the camera is connected; the GMSL ports of RDK S600 are 0 to 3; change according to the port the camera is actually connected to. Reports an error and exits before streaming if it is not a valid port on this platform |
| runtime.lpwm_offset_us | 11 | Overrides the LPWM offset in the sensor configuration. In RDK S600 fixed mode, the rising edge of the pulse-per-second output is the whole second; 11 places PPS in the low-level region of the LPWM waveform |
| runtime.align_mode | trigger | Alignment method of the real-time line: trigger / exposure_center |
| runtime.lidar_multicast_ip | 224.1.1.5 | Lidar multicast address; if empty, receives unicast only. Mid-360 sends packets to this multicast address by default; the sample joins the multicast group on the lidar NIC |
| runtime.lidar_if | eth0 | NIC where the lidar is connected: used to join the multicast group. The pulse-per-second output is also generated by its PTP clock; run_s600.sh finds the PTP clock number with `ethtool -T` and passes it to the `-p` of timesync_sample |
| runtime.csv_path | sync_result.csv | Detail output path |

</DocScope>

trig_delay_us and trow_us affect the absolute instant of the exposure center but not the Trigger-vs-grid verdict; they can be recalibrated according to the datasheet or measurements and then modified. The number of exposure lines comes from the valid height in the sensor configuration and is not configurable.

## FAQ {#sync-verify-faq}

### ptp4l did not become master or the PTP-unsynced count increases

Another ptp4l (for example, the hobot-timesync service) is already running on eth0, or the lidar and the board are not on the same subnet. First use `pidof ptp4l` to confirm that there is only one instance. The log is in /tmp/ptp4l_camera_lidar_sync.log.

### camera has no frames

The trigger signal does not reach the sensor. Check whether the sensor configuration is `isx031std-30fps-iemb`, whether the LPWM trigger_source is 8, and whether the frame rate is 30 fps, see [sensor configuration](#sensor-config).

### Prompt sensor "xxx" not found

runtime.sensor_name is written incorrectly, or that sensor configuration is not compiled into hobot-spdev. Modify runtime.sensor_name according to the printed available list.

### eth0 address is not 192.168.1.5

The lidar requires the board-side eth0 to be 192.168.1.5/24. For the modification method, see [Network Configuration](/System_configuration/network_config).

<DocScope products="RDK S100">

RDK S100-specific problems:

**timesync ipc send data failed**

The MCU firmware does not have the TimeSync service enabled, or IPC instance 10 / channel 0 is occupied by other services. Flash the firmware under firmware/S100/, see [MCU Firmware](#mcu-firmware). For checking the IPC channel, see [IPC Channel and Configuration File](../02_software_config.md#ipc_channel). If the firmware is not flashed, camera timestamps stay on the unsynchronized RTC and the verdict will not pass.

**camera delta about −9.4e11 ms (about 30 years difference), RTC not aligned**

Cause 1: the MCU firmware is not loaded (remoteproc is offline after reboot), and the RTC runs freely. Run `cat /sys/class/remoteproc/remoteproc_mcu0/state` to view the state. Start it according to the steps in [MCU Firmware](#mcu-firmware), or use run_s100.sh directly (it starts it automatically).

Cause 2: the PHC of the lidar NIC is not roughly aligned with the RTC axis. After boot, PHC counts from 0 and can differ from system time by decades; timesync_sample -r can only correct about 30 µs per second and cannot converge. Compare `phc_ctl /dev/ptp0 get` with `date +%s`; run_s100.sh automatically sets a PHC differing by more than 1 s to system time. Before running timesync_sample manually, first run `phc_ctl /dev/ptp0 set`.

**Failed to timesyncFetchPPS appears in the timesync_sample log**

The first snapshot fetch occurs before the first PPS edge; if it appears only once, and afterward RTC aligned and the verdict passes, it is normal. If it appears continuously, check whether the /dev/ppsN corresponding to -P has pulses: read `/sys/class/pps/ppsN/assert` twice at an interval of 2 s; if the sequence number does not change, there is no pulse.

**Triggers do not fall on the 100 ms grid**

The second RESULT line is no, and the proportion of frames on the grid drops to a few percent. Possible causes and handling:

| Cause | Handling |
|---|---|
| LPWM loses lock | Confirm the lock between ptp4l and the lidar according to [gPTP master](#gptp-master) |
| globaltime 2 was not set before the camera starts streaming | Run with run_s100.sh, which sets globaltime before the camera starts streaming |
| The eth0 PPS mode has changed | The offset 29800 µs of isx031std-30fps-iemb is calculated for Acore eth0 PPS fixed mode (rising edge at 536.871 ms). After switching to flex mode with ethtool, the rising edge is at the whole second, and the offset must be recalculated using the formula in [Multi-Camera and Synchronization with Lidar](./index.md) |

When running with run_s100.sh according to the steps on this page, focus on investigating the third cause (not involved on S600, where the offset is overridden by the configuration).

**Offset drifts over time**

timesync_sample is not running, and PHC0 and RTC drift freely. Confirm that `timesync_sample -p 0 -P 4 -r` is running and that the MCU log contains `Get Time From Acore success`.

</DocScope>

<DocScope products="RDK S600">

| Symptom | Cause | Handling |
|---|---|---|
| Camera streams successfully but 0 frames | The gmac pulse-per-second output is not enabled: lidar_if is not the NIC where the lidar is connected, or the found PTP clock number is wrong | Set runtime.lidar_if to the lidar NIC. Compare the `lidar_if ... (ptpN)` printed by run_s600.sh with `ethtool -T eth0` |
| ts_if ethX is 'gmacN', CIM hardware timestamp source must be an xgmac port | ts_if is filled with a gmac NIC | Change it to an xgmac NIC (eth1 on RDK S600), see [Configuration Description](#sync-verify-config) |
| create_camera_node failed, ret -65546 | The sensor library does not support the iemb configuration | For handling, see the libisx031std.so description in Prerequisites, [Prerequisites](#sync-verify-prereq) |
| Trigger-vs-grid mean off by over ten ms | LPWM offset is still the value in the sensor configuration calculated for the RDK S100 phase, or the driver is not fixed | Set runtime.lpwm_offset_us to 11. Confirm that hobot_cim includes the fix (after streaming starts, dmesg has no diff time abnormal), see [Prerequisites](#sync-verify-prereq) |
| camera delta changes when the sensor is blocked | The hobot_cim driver reports trig_tv as the frame time on the PHC axis | Use a hobot_cim driver that includes the fix, see [Prerequisites](#sync-verify-prereq) |

</DocScope>
