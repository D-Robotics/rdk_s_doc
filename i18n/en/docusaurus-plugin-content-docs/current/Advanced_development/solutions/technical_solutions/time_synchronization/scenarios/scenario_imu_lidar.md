---
sidebar_position: 2
title: "3.2 MCU (imu) and Acore (lidar) Time Synchronization Scheme"
description: "sample_timesync_imu_lidar usage instructions: IMU configuration, prerequisites, step-by-step build and run, output interpretation, and FAQ for timestamp alignment verification of Alubi LPMS-IG2 IMU (CAN passed through MCU) and RoboSense Helios32 lidar"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 3.2 MCU (imu) and Acore (lidar) Time Synchronization Scheme

sample_timesync_imu_lidar verifies whether the timestamps of the two data paths — the Alubi LPMS-IG2 inertial measurement unit IMU (Inertial Measurement Unit) and the RoboSense Helios32 lidar — are on the same time reference and remain stable over time. After reading this page, you can complete the IMU parameter configuration, build and run the three programs, and determine from the output whether the two data paths are aligned.

:::warning Scope
This scheme is adapted only on RDK S100 and is not adapted on RDK S600.
:::

## Functional Overview

The sample consists of two independently runnable data capture submodules and one top-level joint verification program; the responsibilities and timestamp axes of each part are as follows.

| Part | Directory | Executable | Content | Timestamp Axis |
|---|---|---|---|---|
| alubi | alubi/ | alubi_imu_test | IMU capture: CANopen is passed through from MCU to Acore; Acore receives frames with canhal (libhbcanhal) and reassembles 4 frames into 1 sample | RTC (/dev/hrtc0): MCU FlexCAN hardware-latches at frame SOF. When the firmware does not enable hardware timestamping, the ISR reads the RTC as a fallback |
| helios32 | helios32/ | helios32_lidar_test | Lidar capture: the online capture part of rs_driver in rslidar_sdk v1.5.20; receives MSOP / DIFOP packets over UDP | PHC0 (/dev/ptp0, NIC hardware clock PHC, i.e. PTP Hardware Clock): the lidar locks to the board-side ptp4l via gPTP (generalized Precision Time Protocol, IEEE 802.1AS) |
| Top level | ./ | imu_lidar_sync | Matches lidar packets taking IMU samples as anchors, outputs the offset of the two paths and RESULT | Reads PHC0 and RTC interleaved within the same process |

The two submodules can each be built and run independently, and the top-level program links both. It is recommended to verify in the following order; if either of the first two steps fails, the joint verification result is meaningless.

| Order | Program | Verification Content |
|---|---|---|
| 1 | alubi_imu_test | IMU capture and timestamping passed through CAN to Acore |
| 2 | helios32_lidar_test | Lidar capture and gPTP locking |
| 3 | imu_lidar_sync | Joint alignment verification of the two paths |

```mermaid
flowchart LR
    IMU["LPMS-IG2 IMU<br/>500 Hz"] -->|"CAN 1 Mbit/s, 4 frames per sample"| FLEX["MCU FlexCAN<br/>latch RTC timestamp"]
    FLEX -->|"IPCF passthrough, 1 frame per packet"| HAL["Acore canhal"]
    HAL --> SYNC["imu_lidar_sync"]
    LID["Helios32 LiDAR"] -->|"UDP 6699 / 7788"| DRV["Acore rs_driver"]
    DRV --> SYNC
    PTP["ptp4l master<br/>eth0"] --> PHC[("PHC0<br/>/dev/ptp0")]
    PHC -->|"gPTP"| LID
    FLEX --> RTC[("RTC<br/>/dev/hrtc0")]
    TSS["timesync_sample<br/>-p 0 -P 4 -r"] -->|"PHC0 synced to RTC"| RTC
```

:::info Scope
- The wiring, commands, and measured data on this page are based on measured records on RDK S100; for platform applicability, see the description below.
- For time synchronization principles, see [Time Synchronization](../hardware.md). For hardware wiring, see [Hardware Data Flow Description](#hardware-data-flow-description) below.
:::

<DocScope products="RDK S100">

RDK S100 is the verified platform. All wiring, commands, and measured data on this page come from measured records on RDK S100.

</DocScope>

<DocScope products="RDK S600">

The content on this page is based on measurements on RDK S100. This sample is not adapted for RDK S600; the CAN (Controller Area Network) interface number and IPC mapping, and the correspondence between the lidar NIC port and /dev/ptpN, are subject to the actual hardware. Do not run on RDK S600 with the parameters on this page before verification.

</DocScope>

### Hardware Data Flow Description

There are five hardware connections:

1. Connect CAN_H and CAN_L of the LPMS-IG2 IMU to the MCU-side CAN5, which is exposed through the CAN interface on the MCU expansion board. The IMU can be powered via USB.
2. The IMU outputs according to CANopen, with baud rate 1000 kbit/s, output frequency 500 Hz, and synchronization mode disabled.
3. Frames on CAN5 are mapped by the MCU-side CAN2IPC module to IPC instance 0 / 4 and received by CANHAL on the Acore side.
4. Connect Helios32 to eth0 with a network cable. The board-side eth0 address is 192.168.1.5/24, and the lidar address is 192.168.1.104.
5. Helios32 sends the point cloud to the board over UDP, with MSOP port 6699 and DIFOP port 7788. Set the time synchronization mode to PTP-gPTP on the lidar web page.

The internal data flow of IMU data, lidar data, and time synchronization signals on the board is shown in the figure below.

![sample_timesync_imu_lidar hardware connection and data flow diagram](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/08_solutions/01_time_synchronization/sample_timesync_imu_lidar.png)

<DocScope products="RDK S600">
RDK S600 has CAN0 to CAN15. CAN IMU connection has not yet been verified on RDK S600; the exposed CAN interface numbers and their IPC mapping are subject to the actual hardware.
</DocScope>

### Architecture Description

The sample source is located at /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar, with the following directory structure:

```shell
/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/
├── Makefile                      # Build imu_lidar_sync
├── imu_lidar_sync.c              # Top-level alignment program
├── config -> alubi/config        # Symlink to the canhal config directory; do not delete
├── alubi/
│   ├── Makefile  run.sh
│   ├── alubi_imu_test.c          # IMU stream capture verification program
│   ├── alubi_imu.c  alubi_imu.h  # IMU stream capture and 4-frame reassembly interface
│   └── config/                   # canhal configuration (nodes.json, channels.json, ipcf_channel.json)
└── helios32/
    ├── Makefile  run.sh
    ├── helios32_lidar_test.c     # LiDAR stream capture verification program
    ├── helios32_lidar.cpp  .h    # LiDAR stream capture interface
    └── rs_driver/                # rs_driver source code from rslidar_sdk v1.5.20, unmodified
```

## alubi_imu_test

### Functional Overview

alubi_imu_test receives data from the Alubi LPMS-IG2 IMU over CAN. The IMU's CAN frames are received by the MCU-side FlexCAN, which latches the RTC timestamp, and are passed through (bypass) to Acore via IPCF. Acore receives frames with canhal and reassembles 4 frames into 1 sample (16 channels) in the order 0x181, 0x281, 0x381, 0x481. The program prints the frame rate, intra-group frame interval, and arrival delay every second, and outputs a report at the end.

#### Code Location and Directory Structure

Code location: `/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/alubi/`

Directory structure:

```shell
/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/alubi/
├── Makefile
├── run.sh
├── alubi_imu_test.c
├── alubi_imu.c
├── alubi_imu.h
└── config/
    ├── channels.json
    ├── ipcf_channel.json
    └── nodes.json
```

### Prerequisites {#alubi-prereq}

This step does not require the MCU firmware to enable the TimeSync service, nor does it require timesync_sample to be running; run.sh only indicates whether timesync_sample is running. The following five items must be met before running alubi_imu_test.

| Item | Requirement | Configuration Method |
|---|---|---|
| IMU parameters | Transmission rate 500 Hz, synchronization mode disabled, CAN baud rate 1000 kbit/s | Modify with the host tool LpmsControl; for steps, see below |
| Hardware connection | Connect the IMU's CAN_H / CAN_L to MCU-side CAN5; power as required by the module; USB power can be used | Frames on CAN5 are mapped by the MCU-side CAN2IPC module to IPC instance 0 / 4, and then mapped by Acore-side CANHAL to a virtual CAN device, see [CAN Usage Guide](/Advanced_development/mcu_development/mcu_can) |
| MCU firmware | Latching the frame timestamp at SOF (Start of Frame) requires the firmware to enable FLEXCAN_IP_FEATURE_HAS_TS_ENABLE and FLEXCAN_IP_FEATURE_HAS_HR_TIMER, with the timestamp source set to RTC | When not enabled, the ISR reads the RTC as a fallback, and the timestamp is latched at the ISR instant. Both are on the RTC axis and on the 30.5 µs tick grid; hardware timestamping only removes ISR delay jitter and does not improve resolution. The sample firmware firmware/S100/S100_MCU_DEBUG.elf already includes this change; the corresponding patch is firmware/S100/patch/0001-feat-can-cr_id_skip-Enable-CAN-hw-timestamp.patch |
| Dependencies | gcc, libhbcanhal (/usr/hobot/lib, preinstalled in the image), /usr/hobot/include/canhal, kernel header linux/can.h | None |
| Run directory | The canhal nodes.json, channels.json, and the ipcf plugin path in channels.json are all resolved against the current working directory (CWD); you must run in the directory containing config/; passing a path argument has no effect | run.sh already handles the directory change |

#### IMU Parameter Configuration Steps

Modify three parameters with the host tool LpmsControl (2.2.1-BETA, USB connection to the IMU), then save to the sensor after modification.

<!-- TODO(image): (RDK S100) Three LpmsControl screenshots: transmission rate set to 500 Hz with synchronization mode disabled, CAN baud rate selected as 1000, and "Save parameters to sensor" in the "Settings" menu. Suggested filenames lpmscontrol_rate_sync.png, lpmscontrol_can_bitrate.png, lpmscontrol_save.png, OSS directory doc/img/07_Advanced_development/08_solutions/01_time_synchronization/ -->

| Parameter | Value | Description |
|---|---|---|
| Transmission rate (data stream frequency) | 500 Hz | The top-level joint verification designs the matching window for 500 Hz |
| Synchronization mode | Disabled | CAN TPDO (process data object) uses the IMU's own timer and does not follow the SYNC signal |
| CAN baud rate | 1000 kbit/s | Consistent with the MCU-side CAN5 configuration. 4 frames back-to-back, adjacent frame interval about 120 µs |

1. Set the transmission rate to 500 Hz and select Disabled for the synchronization mode.

Expected result: the IMU outputs at 500 Hz, and CAN TPDO uses the IMU's own timer without following the SYNC signal.

2. Select 1000 for the CAN baud rate.

Expected result: consistent with the MCU-side CAN5 configuration; 4 frames back-to-back, adjacent frame interval about 120 µs.

3. Run "Save parameters to sensor".

Expected result: parameters are written to the sensor and persist after power-off and restart.

If parameters were just configured with LpmsControl and there is no heartbeat, the IMU is in command mode; power-cycle the IMU or click "Continue" in the host tool. The IMU only sends TPDO after entering the NMT (CANopen Network Management) Operational state.

### Build {#alubi-build}

1. Run make in the source path.

```shell
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/alubi
make
```

Expected result: the executable alubi_imu_test is generated in the current directory.

### Run

#### How to Run the Program

One-click run requires root and does not start ptp4l or timesync_sample, which are not needed in this step.

1. One-click run for 30 s.

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/alubi
./run.sh 30
```

Expected result: at startup, prints the decoding result of the first sample, then two statistics lines per second, and after 30 s outputs a report; for the meaning of each field, see [Run Results Description](#alubi-output).

2. Run the collection program directly until Ctrl-C.

```bash
./alubi_imu_test -d 0
```

Expected result: same as above; the report is output after Ctrl-C.

run.sh has two steps:

| Step | Action | Description |
|---|---|---|
| 1 Environment check | Check root and /usr/hobot/lib/libhbcanhal.so. If /dev/hrtc0 does not exist, warn and disable arrival delay statistics. Indicate whether timesync_sample is running | If any check fails, exit directly and print the reason |
| 2 Run | Switch to the script directory; if alubi_imu_test is not built, run make first; execute `./alubi_imu_test -d <秒数>` | canhal alog log level is set to 6. To view initialization details, change the environment variable CAN_HAL_DEBUG_LEVEL |

#### Program Argument Options Description

Run `./alubi_imu_test -h` to get help information:

```shell
Usage: alubi_imu_test [-t bypass] [-c config] [-d seconds] [-r /dev/hrtc0]
  -t  canhal target in nodes.json
  -c  canhal config dir, resolved against CWD
  -d  seconds to run, 0 = until Ctrl-C
  -r  RTC device for arrival delay, empty = skip
```

| Parameter | Meaning |
|---|---|
| `-t` | canhal target name (the target in config/nodes.json), default bypass |
| `-c` | canhal configuration directory, relative to the current directory, default config |
| `-d` | Run duration in seconds, 0 means run until Ctrl-C, default 0 |
| `-r` | Reference clock for arrival delay (RTC device), default /dev/hrtc0, empty string disables arrival delay |

#### Run Results

Taking an IMU running freely at 500 Hz with FlexCAN hardware-timestamp firmware as an example, run `./run.sh 30`. At startup, it prints the decoding result of the first sample, then two lines per second:

```text
first sample @1781326395.204650: acc -0.011 +0.001 -1.001 g (|a| 1.001) | gyro +0.0 +0.0 +0.0 dps | mag -43.96 -6.50 +22.92 uT (|m| 50.0)
                    euler +179.95 +0.62 +121.81 deg | q 0.0049 +0.4863 +0.8738 -0.0022 (|q| 1.00002)
[ 15s] tpdo  2000/s samples  500/s dropped_groups 0 heartbeat 1 nmt Operational unknown_id 0 errors 0
        frame_gap 119.1 sd 9.2 max 153.0 us (n=21000) | arrival_delay 164 sd 11 max 197 us (n=7000)
[ 30s] tpdo  2000/s samples  500/s dropped_groups 0 heartbeat 1 nmt Operational unknown_id 0 errors 0
        frame_gap 119.0 sd 9.2 max 153.0 us (n=43503) | arrival_delay 163 sd 10 max 197 us (n=14501)

== alubi_imu report (30 s) ==
  frames 60036  tpdo 60006  samples 15001  dropped_groups 0
  bad_length_frames 0  heartbeat_frames 30  unknown_id_frames 0  rx_errors 0
  completeness : OK (dropped_groups 0, orphan 2 = tpdo 60006 - samples*4)
  frame_gap    : mean 119.0 us  sd 9.2  max 153.0  (n=45003)
  arrival_delay: mean 163 us  sd 10  max 197  (n=15002)
  NMT state    : Operational
```

<!-- TODO(image): (RDK S100) alubi_imu_test terminal output screenshot, including the two per-second lines and the 30 s report. Suggested filename alubi_imu_test_output.png, OSS directory doc/img/07_Advanced_development/08_solutions/01_time_synchronization/ -->

#### Run Results Description {#alubi-output}

The first sample's acceleration magnitude is about 1 g, quaternion magnitude is about 1, and gyroscope is about 0 at rest, indicating correct decoding. The meanings of the per-second line and report fields are as follows.

| Field | Meaning | Interpretation |
|---|---|---|
| tpdo / samples | TPDO frames per second / complete samples per second | Normally 4:1. Being 0 in the first second is due to about 1 s of no data while canInit and the channel are being established |
| dropped_groups | Number of groups dropped entirely due to lost frames | Should be 0 in steady state |
| heartbeat / nmt | Number of 0x701 heartbeat frames (1 Hz) and NMT state | TPDO is only sent in Operational. Pre-operational means the IMU has not entered the running state |
| unknown_id / errors | Number of frames with other CAN IDs / number of canRecvMsgFrame errors | Normally both 0 |
| frame_gap | Difference between timestamps of adjacent frames within a group, cumulative statistics since startup | About 119 µs when the bus is clean |
| arrival_delay | Arrival delay: when Acore receives TPDO1, reads /dev/hrtc0 and subtracts the MCU timestamp in the frame; counted only for the first frame of each group; cumulative statistics since startup | About 164 µs with SOF hardware-timestamp firmware (120 µs on the wire plus about 44 µs for packing, IPCF, and scheduling), about 32 µs with ISR fallback firmware. sd of about 11 µs is the lower limit of tick quantization noise. Growing to tens of ms indicates that the timestamp and hrtc0 are not on the same axis |

sd of frame_gap and arrival_delay is the standard deviation. Measured record (conditions: IMU running freely at 500 Hz, FlexCAN hardware-timestamp firmware):

| Item | Measured | Interpretation |
|---|---|---|
| Group completeness | 15001 samples in 30 s, dropped_groups 0, only 2 orphan frames at startup | No frame loss on the pass-through link |
| Intra-group frame interval frame_gap | 119.0 µs, sd 9.2 | Bus 1 Mbit/s, 4 frames back-to-back |
| Arrival delay arrival_delay | 163 µs, sd 10, max 197 | SOF hardware timestamping: 120 µs on the wire plus about 44 µs on the IPCF path |
| NMT | Operational, heartbeat 1 Hz | IMU in running state |

## helios32_lidar_test

### Functional Overview

helios32_lidar_test receives point cloud data from the RoboSense Helios32 mechanical lidar. Capture is based on rs_driver of rslidar_sdk v1.5.20 and is prebuilt as the static library lib/libhelios32_lidar.a, linked directly at build time; rs_driver source code is not required. rs_driver is responsible for (UDP packet reception and MSOP / DIFOP decoding) and prints receive rate and timestamp statistics every second. The lidar locks to the board-side ptp4l master as a gPTP slave, and packet timestamps are on the PHC0 axis.

#### Code Location and Directory Structure

Code location: `/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/helios32/`

Directory structure:

```shell
/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/helios32/
├── Makefile
├── run.sh
├── helios32_lidar_test.c
├── helios32_lidar.cpp
├── helios32_lidar.h
└── lib/                    # Prebuilt library libhelios32_lidar.a (compiled from rs_driver v1.5.20 headers), checksum file, and license text
```

### Prerequisites {#helios32-prereq}

The following three items must be met before running helios32_lidar_test.

| Item | Requirement | Configuration Method |
|---|---|---|
| Network | Lidar network cable connected to eth0, board eth0 configured as 192.168.1.5/24 | See [Network Configuration](/System_configuration/network_config). For lidar-side parameters, see the table below |
| gPTP master | Board-side ptp4l runs as gPTP master on eth0 | If run.sh finds ptp4l already running, it reuses it and does not start a second one on eth0. If not running, run.sh starts it and cleans it up on exit. For manual startup steps, see below |
| Dependencies | g++, pthread. Capture is prebuilt as lib/libhelios32_lidar.a; rs_driver source code and yaml-cpp, boost, Eigen, PCL, pcap are not required | None |

Lidar-side parameters:

| Item | Value |
|---|---|
| Lidar Device IP | 192.168.1.104 |
| Host IP (board eth0) | 192.168.1.5/24 |
| MSOP / DIFOP ports | 6699 / 7788 (unicast UDP) |
| Time synchronization mode | PTP-gPTP, set on the lidar web page |

<!-- TODO(image): (RDK S100) Helios32 lidar web page synchronization mode setting screenshot; select PTP-gPTP in the time synchronization dropdown on the General Setting page. Suggested filename helios32_ptp_gptp_setting.png, same OSS directory -->

Steps for manually starting the gPTP master:

1. Start ptp4l.

```bash
ptp4l -H -2 -f /usr/share/doc/linuxptp/configs/automotive-master.cfg -i eth0 -p /dev/ptp0 -m
```

Expected result: to MASTER appears in the log; run.sh waits at most 15 s.

:::caution Do not let ptp4l send Announce
- The automotive-master.cfg bundled with linuxptp enables inhibitannounce by default; keep it as is.
- Announce carries currentUtcOffset=37; based on this, the lidar treats the master clock time as TAI and outputs it minus 37 s.
:::

In the verification in this document, Helios32 uses only gPTP and is not connected to a PPS (Pulse Per Second) line. Whether PPS is needed is subject to the lidar vendor's documentation.

### Build {#helios32-build}

1. Run make in the source path.

```shell
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/helios32
make
```

Expected result: the executable helios32_lidar_test is generated in the current directory.

The prebuilt library is compiled from the rs_driver headers of rslidar_sdk v1.5.20. For the upstream address, see [rslidar_sdk v1.5.20](https://github.com/RoboSense-LiDAR/rslidar_sdk/releases/tag/v1.5.20); for the license text, see lib/LICENSE.rs_driver. Daily use does not require downloading any code. To replace the library, download and extract the release asset rslidar_sdk-v1.5.20.tar.xz from that page, and run `make lib RSLIDAR_SDK_DIR=<解压后的目录>`. The Source code archive automatically generated by GitHub does not contain rs_driver source code and cannot be used.

### Run

#### How to Run the Program

One-click run requires root; it starts the ptp4l master automatically, runs for the specified number of seconds, and then exits and cleans up.

1. One-click run for 30 s.

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/helios32
./run.sh 30
```

Expected result: one receive statistics line per second; after status changes from 0x00 to 0x02, delta stabilizes at about −8.4 ms; for the meaning of each field, see [Run Results Description](#helios32-output).

2. When ptp4l is already running, you can run the collection program directly.

```bash
./helios32_lidar_test -d 30
```

Expected result: same as above.

run.sh has three steps:

| Step | Action | Description |
|---|---|---|
| 1 Environment check | Check root, ptp4l, /dev/ptp0, and automotive-master.cfg. Warn if eth0 is not 192.168.1.5 | If any check fails, exit directly and print the reason |
| 2 gPTP master | If `pidof ptp4l` finds no process, start `ptp4l -H -2 -f /usr/share/doc/linuxptp/configs/automotive-master.cfg -i eth0 -p /dev/ptp0 -m -l 6`, and wait at most 15 s for to MASTER to appear | Log is in /tmp/ptp4l_helios32.log. run.sh stops the ptp4l it started when exiting |
| 3 Run | Switch to the script directory; if helios32_lidar_test is not built, run make first; execute `./helios32_lidar_test -d <秒数>` | Default 30 s |

#### Program Argument Options Description

When `-h` or an unknown argument is passed, the program prints help information and exits:

```shell
usage: helios32_lidar_test [-p msop_port] [-q difop_port] [-i host_ip] [-d duration_s]
  -p  msop port, default 6699
  -q  difop port, default 7788
  -i  host ip to bind, default 0.0.0.0
  -d  duration in seconds, 0 = run until Ctrl-C
```

| Parameter | Meaning |
|---|---|
| `-p` | MSOP port, default 6699 |
| `-q` | DIFOP port, default 7788 |
| `-i` | Local address to bind, default 0.0.0.0 |
| `-d` | Run duration in seconds, 0 means run until Ctrl-C, default 0 |

#### Run Results

Taking the state after the lidar locks as an example, run `./run.sh 30`; one line per second:

```text
[ 12s] msop  1501/s difop 1/s frames 10/s points/frame  57600 | sync mode 0x03 status 0x02->0x02 | delta   -8.186 mean   -8.422 min  -10.684 max   -5.332 stddev 0.681 count 16501 | exceptions 0 frame_latency 108.4ms
```

<!-- TODO(image): (RDK S100) helios32_lidar_test terminal output screenshot, including the per-second lines and the locking process from status 0x00 to 0x02. Suggested filename helios32_lidar_test_output.png, same OSS directory -->

#### Run Results Description {#helios32-output}

| Field | Meaning | Interpretation |
|---|---|---|
| msop / difop | Number of MSOP / DIFOP packets received per second | Normally about 1500 / 1 |
| frames, points/frame | Number of point cloud frames completed per second, points per frame | 600 RPM corresponds to 10 frames/s, about 57600 points/frame for single return |
| sync mode / status | Synchronization mode and status of the most recent DIFOP | sync_mode is 0x03 (gPTP). status changing from 0x00 to 0x02 (PTP synchronized) indicates locking; `0x00->0x02` indicates synchronization completed within this second |
| delta | Lidar packet timestamp minus the reference clock /dev/ptp0 reading, in ms | Stabilizes at about −8.4 ms after locking |
| mean / min / max / stddev / count | Cumulative statistics of delta after synchronization | Automatically reset and recalculated on first synchronization. stddev of about 0.4 to 0.6 ms comes from host software timestamping jitter |
| exceptions | Cumulative rs_driver exceptions | 1 to 2 entries during startup are normal |
| frame_latency | Delay of a point cloud frame from the first point timestamp to the decode completion callback, including the full-frame acquisition time (about 100 ms) | Do not confuse it with delta |

Composition of delta: the lidar aligns to PHC0 via gPTP; delta = lidar internal pipeline delay + packet receive and decode callback delay. Measured delta stabilizes at −8.4 ms, of which the pure pipeline is 7.78 ms (anchored by tcpdump hardware timestamps), the software delay of this program's callback chain is about 0.6 ms, and the drift over 180 s is 0.03 ppm.

The reference clock is fixed to /dev/ptp0 and is not configurable; do not switch to the system clock CLOCK_REALTIME. There is no synchronization between the board system clock and PHC0; they are consistent at boot and then drift relative to each other at about 10 ppm. Without phc2sys running, the offset reaches 130 ms after 3.7 h, and delta is shifted as a whole. The run.sh in this step does not start phc2sys, to avoid adjusting clocks at the same time as timesync_sample.

First second after startup: rs_driver uses wait_for_difop by default; before the first DIFOP is received, entire MSOP packets are discarded and timestamp=0, and the exception callback reports ERRCODE_NODIFOPRECV once per second, which is normal.

## imu_lidar_sync

### Functional Overview

imu_lidar_sync reads PHC0 and RTC interleaved within the same process, takes each IMU sample as an anchor, and finds the packet with the closest arrival instant in the lidar MSOP packet stream. It outputs the offset of both paths, the per-second axis offset between PHC0 and RTC, and the RESULT verdict. For the matching method and interpretation, see [Run Results Description](#imu-lidar-sync-output).

#### Code Location and Directory Structure

Code location: `/app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar/`; for the directory structure, see [Architecture Description](./scenario_camera_lidar.md#architecture-description). The top-level Makefile builds imu_lidar_sync.c, helios32/helios32_lidar.cpp, and alubi/alubi_imu.c together; object files are placed in build/, and the two subdirectories are not modified.

### Prerequisites {#imu-lidar-sync}

The following three items must be prepared manually; the program does not start them automatically. If any one is missing, the result is meaningless.

| Item | Requirement | Operation |
|---|---|---|
| Board-side gPTP master running | Helios32 locked | For manual startup, see [Helios32 Prerequisites](#helios32-prereq), or run helios32/run.sh first to have it start |
| timesync_sample synchronizes PHC0 and RTC | MCU firmware has the TimeSync service enabled | Flash the firmware under firmware/S100/ of this sample; for steps, see [MCU Firmware](./scenario_camera_lidar.md#mcu-firmware), then run `timesync_sample -p 0 -P 4 -r`; for build and parameters, see [timesync_sample](./scenario_camera_lidar.md#timesync-sample) |
| IMU outputs data over CAN | NMT state Operational, alubi_imu_test can receive samples | See [alubi_imu_test Prerequisites](#alubi-prereq) |

Additionally, you must run in the sample_timesync_imu_lidar/ directory, and config/ must exist in the current directory. The top-level config is a symbolic link to alubi/config; do not delete it.

### Build {#imu-lidar-build}

1. Run make in the source path.

```shell
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar
make
```

Expected result: the executable imu_lidar_sync is generated in the current directory, with object files in build/. Compilation uses g++ -std=c++14 and links libhbcanhal. Self-written code is compiled with -Werror; to relax it, run `make WERROR=`.

### Run

#### How to Run the Program

Run in the sample_timesync_imu_lidar/ directory.

1. Run for 30 s.

```bash
cd /app/multimedia_samples/solution/time_sync/sample_timesync_imu_lidar
./imu_lidar_sync -d 30
```

Expected result: after ready, prints `imu_lidar_sync: lidar status 0x02, imu <样本数> samples, start matching for 30s`, then one line per second, and at the end outputs the report and RESULT; for the meaning of each field, see [Run Results Description](#imu-lidar-sync-output).

2. When you need to run until Ctrl-C, or write the offset of each sample to csv, use the following commands.

```bash
./imu_lidar_sync -d 0
./imu_lidar_sync -c /tmp/imu_lidar.csv -d 60
```

Expected result: `-d 0` outputs the report after running until Ctrl-C. `-c` writes the offset of each sample to the specified csv.

The program first waits for the readiness conditions (lidar PTP synchronized and IMU has data), and starts matching after they are met. On timeout it only warns and continues. Ctrl-C can end it early and output the report.

#### Program Argument Options Description

When unknown or incomplete arguments are passed, the program prints help information and exits:

```shell
usage: imu_lidar_sync [-d duration_s] [-c csv_path] [-i alubi_config_dir]
  -d  duration in seconds, 0 = until Ctrl-C, default 30
  -c  write per-sample offsets to csv
  -i  canhal config dir for alubi, default config (cwd/config)
```

| Parameter | Meaning |
|---|---|
| `-d` | Run duration in seconds, 0 means run until Ctrl-C, default 30 |
| `-c` | Write the offset of each sample to csv |
| `-i` | canhal configuration directory, relative to the current directory, default config |

#### Run Results

Taking Alubi LPMS-IG2 (CANopen, 1 Mbit/s, 500 Hz) + RoboSense Helios32 (600 RPM, single return) as an example, run `./imu_lidar_sync -d 30`. After ready, it first prints a line `imu_lidar_sync: lidar status 0x02, imu <样本数> samples, start matching for 30s`, then one line per second, and at the end outputs the report and RESULT. The measured per-second line and report are as follows:

```text
[ 30s] imu + 502/s dropped 0 | lidar 1505/s status 0x02 | phc-rtc +33.6us |
        arrival mean +0.011 min -0.538 max +0.535 ms | data mean +8.124 ms | count 501 missed 0

IMU-to-Lidar arrival offset   : count 15067 mean=+0.000ms min=-0.709ms max=+0.646ms (range 1.355ms)
IMU-to-Lidar data offset      : count 15067 mean=+8.354ms min=+7.279ms max=+9.514ms (range 2.235ms)
Per-second arrival mean       : min -0.018ms max +0.022ms (drift 0.040ms)

RESULT: PASS
  - Lidar PTP locked at end            : yes
  - IMU no incomplete groups           : yes (0)
  - Match rate >= 95%                  : yes (97%)
  - Per-second mean drift < 0.1ms      : yes (0.040ms)
```

<!-- TODO(image): (RDK S100) imu_lidar_sync terminal output screenshot, including the per-second lines, the report, and the four RESULT lines. Suggested filename imu_lidar_sync_output.png, same OSS directory -->

The report item incomplete groups in the measured record corresponds to `IMU no dropped groups` printed by the current version (renamed on 2026-11-26). The complete format reported by the current version is as follows; values in angle brackets are runtime values:

```text
===== IMU-Lidar Time Sync Report =====
  IMU samples matched      : <matched_count>, missed <unmatched_count>
  PHC0-RTC axis offset      : <±N.N> us (last)
  IMU-to-Lidar arrival offset   : count <N> mean=<±N.NNN>ms min=<...> max=<...> (range <...>ms)
  IMU-to-Lidar data offset      : count <N> mean=<...>ms min=<...> max=<...> (range <...>ms)
  Per-second arrival mean       : min <...>ms max <...>ms (drift <...>ms)
```

#### Run Results Description {#imu-lidar-sync-output}

For the definitions of the four RESULT criteria, see [PASS Conditions](./index.md#verify). This section describes the matching method, the meaning of each field, and gives the measured records.

Alignment method: take each IMU sample (500 Hz) as an anchor and find the packet with the closest arrival instant in the lidar MSOP packet stream (about 1500 packets/s), with a window of 0.8 ms. Matching by packet rather than by frame improves accuracy by two orders of magnitude. Lidar packet arrival intervals are bimodal: a burst of three packets (about 100 µs), with about 1.0 ms between groups (maximum 1.1 ms). The window must cover more than half of the group interval; otherwise IMU samples in the gap between groups will miss (at a 0.5 ms window, 9 % miss). IMU samples newer than the latest lidar packet are left for processing in the next second, avoiding false misses at stream boundaries.

The same nearest-neighbor packet yields two offsets:

| Field | Definition | Expected Value | Meaning |
|---|---|---|---|
| offset_arrival | imu_ts − arrival callback instant of the nearest packet (PHC0) | Within ±0.55 ms for a single sample, mean 0 | Mean = PHC0 − RTC axis offset + jitter of both paths. The range of per-second means is the core criterion |
| offset_data | imu_ts − data timestamp of the same packet | Mean about +8.4 ms | The lidar data timestamp is constantly 8.4 ms earlier than the arrival callback (internal pipeline); it is a constant and does not reflect synchronization quality |

Meaning of the per-second line and report fields:

| Field | Meaning | Interpretation |
|---|---|---|
| imu +N/s, dropped | Number of new IMU samples in this second (about 500), number of groups dropped in this second | dropped should be 0 |
| lidar N/s status | Number of MSOP packets in this second (about 1500) and lidar synchronization status | status 0x02 means locked |
| phc-rtc | PHC0 − RTC axis offset in this second, read interleaved in the same process | After convergence, a sawtooth within +9 to +100 µs is normal. Always +0.0us indicates that /dev/ptp0 or /dev/hrtc0 failed to open; see the startup WARN. Drifting to the millisecond level indicates that timesync_sample is not running |
| arrival mean / min / max | Mean / min / max of offset_arrival in this second | Within ±0.55 ms for a single sample is quantization; the mean should be close to 0 |
| data mean | Mean of offset_data in this second | About +8.4 ms |
| count / missed | Number of matched samples in this second / number of samples with no lidar packet in the window | Slightly more missed in the first second is normal (the start boundaries of the two data streams are not aligned); from the 2nd second it should be about 0. Continuous growth indicates that the axis offset exceeds the 0.8 ms window or there is packet loss |
| Per-second arrival mean | Min / max and range of the per-second offset_arrival mean | Core criterion; range < 0.1 ms |
| RESULT four lines | For definitions, see [PASS Conditions](./index.md#verify) | Any one no means FAIL |

The core criterion is that the range of per-second offset_arrival means is less than 0.1 ms: when the two paths are on the same time axis and stable, it barely moves. The per-sample min / max / range is only nearest-neighbor quantization (± half a group interval), not an error; do not use range as a metric. The offset accumulation limit is 65536 samples (about 130 s); for longer runs the report notes that only the first half is counted.

:::note Notes
- The absolute accuracy of the IMU timestamp has not been verified. The timestamp is latched by the MCU when the CAN frame arrives, not the IMU internal sampling instant. There is an unknown constant delay from IMU sampling to sending the CAN frame.
- Do not compare with the system clock; this program uses only /dev/ptp0 and /dev/hrtc0.
:::

Measured record (conditions: ptp4l master and `timesync_sample -p 0 -P 4 -r` running, MCU firmware is the SOF hardware-timestamp firmware):

| Item | Value | Description |
|---|---|---|
| Range of per-second mean of IMU arrival axis offset | 0.040 ms (30 s) | Core metric; both paths are on the same axis and stable |
| Single-sample distribution of arrival axis offset | −0.709 to +0.646 ms (range 1.355 ms, count 15067) | Nearest-neighbor quantization caused by the bimodal lidar packet arrival interval, not an error |
| Mean of data time axis offset | +8.354 ms (range 2.235 ms) | Lidar internal pipeline constant |
| PHC0 − RTC axis offset | Sawtooth within +9 to +79 µs. Instantaneous value +33.6 µs at the end of 30 s | timesync_sample converged state, RTC tick quantization |
| Match rate | 97 %, missed all in the first second | From the 2nd second missed is about 0 |
| IMU | 502 samples/s, 0 dropped groups | Same as [alubi_imu_test measurements](#alubi-output) |
| alubi intra-group frame interval frame_gap | 119.0 µs, sd 9.2 | 1 Mbit/s, 4 frames back-to-back |
| alubi arrival delay arrival_delay | 163 to 164 µs, sd 10 to 11 µs, max 197 µs | SOF hardware-timestamp firmware |
| Helios32 delta | −8.4 ms, pure pipeline 7.78 ms, 180 s drift 0.03 ppm | Reference clock /dev/ptp0, see [helios32_lidar_test Run Results Description](#helios32-output) |
| RESULT | PASS | All four criteria yes |

## FAQ

### readiness check timed out

The lidar is not locked (ptp4l not started) or the IMU has no data output (NMT not Operational, wrong config path). At startup, imu_lidar_sync prints `WARN: readiness check timed out (lidar status 0x.., imu .. samples), continue anyway`; use the status in parentheses to determine which path is not ready.

### alubi_imu_start failed, canhal reports ./config/ipcf_channel.json does not exist

canhal looks up ./config relative to the current directory. Run in the sample_timesync_imu_lidar/ directory and make sure the config symbolic link exists. The same applies to the alubi part: run in the alubi/ directory.

### helios32_receiver_start failed or driver init failed

Ports 6699 / 7788 are occupied (for example, rsview is running). Use `ss -ulnp | grep 6699` to troubleshoot.

### No data at all, frames stays 0

The IMU is not powered or has not entered Operational; check the heartbeat / nmt fields. Having a heartbeat but no TPDO means Pre-operational, and the IMU needs to enter the running state. If there is no heartbeat either and parameters were just configured with LpmsControl, the IMU is in command mode; power-cycle it or click "Continue" in the host tool, see [IMU Parameter Configuration Steps](#alubi-prereq).

### msop is normal but status stays at 0x00

There is no gPTP master running on the board; start ptp4l with helios32/run.sh or manually, see [Helios32 Prerequisites](#helios32-prereq). In this case, delta is the difference between two sets of clocks and the value is meaningless.

### Lidar time is 37 s slower than PHC0

The lidar previously received an Announce with currentUtcOffset=37; reboot the lidar and stop sending Announce.

### delta is shifted by tens to hundreds of ms as a whole

The reference clock has been changed to the system clock. This sample is fixed to /dev/ptp0 and this should not occur normally. If you have modified the code yourself, restore it.

### The phc-rtc column stays at +0.0us

/dev/ptp0 or /dev/hrtc0 failed to open; see the startup WARN: `WARN: cannot open ... phc-rtc axis offset not shown`.

### offset_arrival drifts over time

timesync_sample is not running, and the two axes drift freely. Confirm that `timesync_sample -p 0 -P 4 -r` is running and that the MCU log contains `Get Time From Acore success`.

### dropped_groups keeps increasing

Bus frame loss or IPCF packet loss. Check whether the max of frame_gap has increased (other nodes inserting frames), or check the merge buffer configuration on the MCU side.

### samples/s does not change with SYNC

This is normal: CAN TPDO uses the IMU's own timer and does not follow the SYNC signal. To change the frequency, use LpmsControl to set the data stream frequency. Phase-locking to SYNC is only possible over USB serial.
