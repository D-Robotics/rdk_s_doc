---
sidebar_position: 2
title: "1.2 Software Configuration Example"
description: "Software configuration for RDK S100/S600 time synchronization: PTP time synchronization entry, the four time-source connection schemes of sample_timesync, parameters for synchronizing timesync_sample with the MCU, IPC channel, TimeKeeper configuration, TimeSyncCtrl commands, and debugging methods"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 1.2 Software Configuration Example

## PTP Time Synchronization

For the ptp4l and phc2sys commands and the srpi-config configuration method, see [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync); they are not repeated on this page. The following describes only one variant for connecting to a lidar.

### Configuration When the Lidar Acts as PTP Master

When the lidar acts as gPTP master and S100 acts as slave, the command chain is the same as Scheme 1: `ptp4l` follows the lidar using `automotive-slave.cfg`, `phc2sys` is optional, and `timesync_sample -p 0 -P 4 -r` synchronizes the eth0 PHC time to the MCU RTC. The prerequisite is that the lidar acts as gPTP master and the PTP profile parameters on both sides match. The P2P delay measurement mechanism is supported by default.

When the lidar outputs PPS and the lidar PPS is needed as the snapshot trigger source, it can be connected to the PPS1 pad, and the Acore side switches to `-P 2`. Whether this is available depends on whether the lidar outputs PPS and on the board pin definitions.

## sample_timesync Time Synchronization{#quick_start}

This chapter gives the operation steps for the four connection scenarios. After reading it, you can complete the hardware connection, MCU-side and Acore-side configuration, and confirm successful synchronization according to the selected scenario. For the full description of each command parameter, see [Usage of timesync_sample and MCU Synchronization](#timesync_sample).

### Supported Four Scenarios

Time synchronization supports four scenarios, distinguished by where the time source is connected. The hardware connection, MCU-side changes, and example commands differ for each scenario; operate according to the selected scenario.

| Scenario | Time Source | Connection Location | Time Flow | MCU-Side Changes |
|---|---|---|---|---|
| Scheme 1: Time source connected to Acore | gPTP master (or lidar as master) | Network cable to the Acore NIC | Time from the gPTP master is synchronized in sequence to the NIC PHC, system time, and MCU RTC | Default configuration suffices. If the MCU firmware does not include the time synchronization service, [modify the configuration](#quick_start_scheme1) |
| Scheme 2: GPS connected to MCU | GPS module | UART and PPS connected to MCU | GPS time is synchronized to the MCU RTC, optionally then to the Acore PHC | [Change the time source to GPS, modify the PPS trigger source, and enable the PPS interrupt](#quick_start_scheme2) |
| Scheme 3: GPS connected to Acore | GPS module | UART and PPS connected to Acore | GPS time is synchronized to the NIC PHC and system time, optionally then to the MCU RTC | [Modify the PPS trigger source and enable the PPS interrupt](#quick_start_scheme3) |
| Scheme 4: S100/S600 as PTP master | NIC PHC | Network cable to the lidar | NIC PHC time is synchronized to the lidar | None |

#### Scheme 1: Time Source Connected to Acore{#quick_start_scheme1}

An external gPTP master device serves as the time source for the entire system. The time flow is as follows:

1. `ptp4l` synchronizes the time of the gPTP master to the Acore-side NIC PHC.
2. `phc2sys` synchronizes the NIC PHC time to the Linux system time.
3. `timesync_sample` captures snapshots of each clock (the NIC and RTC) on the pulse-per-second edge, calculates the offset, and synchronizes the NIC time to the MCU-side RTC over IPC.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_system_software/scheme1_acore_time_source.png" alt="Scheme 1 synchronization chain: gPTP/PTP master, NIC PHC, system time, LPWM, CIM, and MCU RTC" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Features of this scheme:

- `hb_systime` (global time source) determines which clock each module uses for log timestamps, [configuration method](./01_hardware.md#globaltime).
- The RTC supports providing hardware timestamps to CIM (Camera Interface Module) and CAN.
- The Acore NIC can output PPS to trigger LPWM for exposure synchronization.

<DocScope products="RDK S600">

The MCU side of S600 additionally has `TimeKeeperXgmacShadow`, which provides read-only access to the PHC time of the Acore xgmac (10G NIC); see [Clock Domains](./01_hardware.md#principle).

</DocScope>

**Step 1: Hardware connection**

Connect the gPTP master (or PC) to the board's Acore NIC `eth0` with a network cable.

**Step 2: Stop the Linux built-in time synchronization service**
```bash
systemctl stop systemd-timesyncd
```
Expected result: the command completes without errors, and the `NTP service` field of `timedatectl` shows `inactive`.

**Step 3: Configure the MCU side**

1. If the MCU firmware already includes the time synchronization service, the RTC time source is already set to IPC, the RTC and IPC TimeKeepers are enabled, and this step requires no modification.
2. If the firmware does not include this service, configure the following in the MCU code `Service/TimeSync/src/Hobot_TimeSync.c`, then recompile and update the firmware; for the build method, see [MCU Build](#mcu_build).
```c
/* Timesync Config Begin */
uint8_t ConfigSource[] = {
    TIMEKEEPER_IPC_INDEX,   // TimeKeeperRTC Source
    TIMEKEEPER_NONE,        // TimeKeeperGPS Source
    TIMEKEEPER_IPC_INDEX,   // TimeKeeperStbmPhc Source
    TIMEKEEPER_NONE,        // TimeKeeperSpi Source
    TIMEKEEPER_NONE,        // TimeKeeperIPC Source
    TIMEKEEPER_NONE,        // TimeKeeperPHC Source
    TIMEKEEPER_NONE         // TimeKeeperGpt Source
};

_Bool EnableTimeKeeper[] = {
    TRUE,
    FALSE,
    FALSE,
    FALSE,
    TRUE,
    FALSE,
    FALSE
};

_Bool Enable_TimeSync_RTC_Once = FALSE;

_Bool Enable_HobotTimesync_Debug = TRUE;
```
Expected result: after flashing and booting, the MCU-side time synchronization service runs automatically, with the PPS trigger source set to MCU ETH PPS (MCU index 10).

To view the synchronization log, run:
```bash
TimeSyncCtrl 1
```
Expected result: the MCU log prints one `TimeKeeperRTC and TimeKeeperIPC Offset` line per synchronization cycle.

Notes:

- Do not run `TimeSyncCtrl 6`. This command disables debug logs and forces the RTC time source to IPC; after running it, you must run `TimeSyncCtrl 1` again to see logs.
- `TimeSyncCtrl 4 10` sets the PPS trigger source to MCU ETH PPS and reinitializes. The default value is already 10, so it is not necessary.
- For command details, see [TimeSyncCtrl Commands](#timesyncctrl).

**Step 4: Start Acore-side time synchronization**
```bash
export LOGLEVEL=15
ptp4l -i eth0 -f /usr/hobot/lib/pkgconfig/automotive-slave.cfg -m -l 7 > ptp4l.log &
phc2sys -s eth0 -c CLOCK_REALTIME --transportSpecific=1 -m --step_threshold=1000 -w > phc2sys.log &
cd /app/timesync_demo/sample_timesync
./timesync_sample -p 0 -P 4 -r
```
Expected result: `timesync_sample` keeps running, and `timesync ipc send data succeed` appears in the log.

Here `-p 0` means synchronizing NIC 0 (the default value), `-P 4` means the Acore side listens to MCU ETH PPS (`mcu_eth_sync`, consistent with the default PPS trigger source on the MCU side), and `-r` means synchronizing the Acore NIC time to the MCU RTC.

`ptp4l` and `phc2sys` can also be configured as system services through the Time Sync menu of srpi-config: set eth0 to slave, and check CLOCK_REALTIME as the phc2sys target. For the method, see [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync). The manual commands above are suitable for debugging.

**Step 5: Confirm successful synchronization**

1. The Acore-side log shows `timesync ipc send data succeed`.
2. On the MCU side, first run `TimeSyncCtrl 1` to enable logs, then observe `Get Time From Acore success`, indicating that the MCU successfully obtained time from Acore.

For the meaning of each field, see [Debugging](#debug). If the Acore side shows `timesync ipc send data failed`, see [FAQ](#faq).

#### Scheme 2: GPS Time Source Connected to MCU{#quick_start_scheme2}

An external GPS module serves as the time source, with time connected directly to the MCU side. The time flow is as follows:

1. The GPS module outputs NMEA sentences over UART (the `GNRMC` sentence, containing UTC time and date), and the MCU's `TimeKeeperGPS` parses the time value.
2. The GPS module outputs a PPS pulse, which enters the MCU through the external PPS0, PPS1, or PPS2 pad as the snapshot trigger source, providing an accurate second boundary.
3. The MCU-side time synchronization service aligns the MCU RTC with GPS time on the PPS edge.
4. When needed, reverse-synchronize the MCU RTC time to the Acore PHC via `timesync_sample -p 0 -P 0 -s 0`.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_system_software/scheme2_gps_to_mcu.png" alt="Scheme 2 synchronization chain: GPS PPS and NMEA time connected to MCU RTC, then timesync_sample aligns the NIC PHC" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**Step 1: Hardware connection**

- Connect the GPS module's UART (NMEA sentences containing UTC time) to the MCU-side UART on the board: UART6 on S100, UART10 on S600. The serial parameters are 921600, 8N1; the serial port number is a fixed configuration in the MCU firmware (`NMEA_UART_CH = 2`).
- Connect the GPS module's PPS to the MCU-side PPS1 pad on the board. On S100, PPS1 is by default already multiplexed as PPS_IN1.
- When connecting to PPS0, first change pin 21 to PPS_IN0.
- On S100, PPS2 shares pin 2 with PPS_OUT, defaulting to GPIO output high; before using it as an input, it must first be changed to PPS_IN2.
- When using another pad, modify `TimeSync_PPS_Index` accordingly. For how to modify pin multiplexing, see [PPS PAD Configuration](./01_hardware.md#pps_pad_config).

**Step 2: Configure the MCU side**

In the MCU code `Service/TimeSync/src/Hobot_TimeSync.c`, set the RTC time source to GPS, enable the RTC and GPS TimeKeepers, and set the PPS trigger source to the pad to which GPS PPS is connected. Taking PPS1 as an example:
```c
uint8_t ConfigSource[] = {
    TIMEKEEPER_GPS_INDEX,   // TimeKeeperRTC Source
    TIMEKEEPER_NONE,        // TimeKeeperGPS Source
    TIMEKEEPER_NONE,        // TimeKeeperStbmPhc Source
    TIMEKEEPER_NONE,        // TimeKeeperSpi Source
    TIMEKEEPER_NONE,        // TimeKeeperIPC Source
    TIMEKEEPER_NONE,        // TimeKeeperPHC Source
    TIMEKEEPER_NONE         // TimeKeeperGpt Source
};

_Bool EnableTimeKeeper[] = {
    TRUE,                   // TimeKeeperRTC
    TRUE,                   // TimeKeeperGPS
    FALSE,
    FALSE,
    FALSE,
    FALSE,
    FALSE
};

uint8_t TimeSync_PPS_Index = TIMESYNC_PPS1;
```
Expected result: after compiling and updating the MCU firmware, the RTC is corrected according to GPS time.

<DocScope products="RDK S600">

The `ConfigSource[]` and `EnableTimeKeeper[]` of S600 must be extended with one additional XgmacShadow entry (keeping `TIMEKEEPER_NONE` and `FALSE`) on the basis above, see [MCU-side TimeKeeper Configuration](#mcu_timekeeper).

</DocScope>

When using external GPS PPS (PPS0, PPS1, PPS2), you also need to enable the interrupt of the corresponding PPS in the MCU interrupt table; for the method, see [TimeSyncCtrl Commands](#timesyncctrl).

**Step 3: Start the time synchronization service**

After flashing and booting, the MCU-side time synchronization service runs automatically; no manual command is needed. You can also run the following command at runtime to specify PPS1 as the PPS trigger source again and reinitialize time synchronization.
```bash
TimeSyncCtrl 4 3
```
Expected result: the MCU time synchronization service reinitializes with PPS1 as the trigger source.

The GPS scheme does not use `TimeSyncCtrl 6`. That command forces the RTC time source back to IPC and applies only to Scheme 1.

**Step 4: Confirm successful synchronization**

1. On the MCU side, run `TimeSyncCtrl 1` to enable logs. The appearance of `GPS time:` in the log (the GPS time value parsed by `TimeKeeperGPS`) indicates that GPS time was read successfully.
2. The appearance of `TimeKeeperRTC and TimeKeeperGPS Success.` in the MCU-side log indicates that the MCU RTC has been aligned to GPS time.
3. When time needs to be synchronized to Acore, run the following command on the Acore side.
```bash
./timesync_sample -p 0 -P 0 -s 0
```
Expected result: the eth0 PHC is corrected according to the MCU RTC time.

`-P 0` uses MCU RTC PPS as the snapshot source, `-p 0` adjusts the eth0 PHC, and `-s 0` means correcting only the PHC without changing system time.

Known limitations: the GPS module must output the `GNRMC` sentence. The MCU-side parsing code only recognizes sentences starting with `$GNRMC`, not `GPRMC`, and does not verify the checksum. The MCU-side UART receive call requests 1000 bytes with a timeout parameter of about 4.1 ms. At 921600 baud, transmitting 1000 bytes takes about 10.9 ms; based on the parameters, the call will time out and return an error. This path has not been verified on the board; adjust the receive length or timeout parameter before using this scenario.

#### Scheme 3: GPS Time Source Connected to Acore{#quick_start_scheme3}

The GPS module's UART and PPS are connected to the Acore side, and `timesync_sample -G` directly parses NMEA and corrects the NIC PHC and system time. The MCU does not participate in parsing.

**Step 1: Hardware connection**

- Connect the GPS module's UART TX to Acore's UART1, that is, the device `/dev/ttyS1`. The serial parameters are 921600, 8N1, which is a fixed configuration of `timesync_sample`. The GPS module must output RMC sentences.
- Connect the GPS module's PPS to the PPS0 pad (pin 21). On S100 it defaults to GPIO input with pull-up and is not multiplexed as PPS_IN0; first change pin 21 to PPS_IN0 in `Port_PBcfg.c`.
- For the physical pin number of the pad, refer to the board hardware manual.

<DocScope products="RDK S600">

On S600, the UART and PPS pad used for connecting GPS to Acore are subject to the board hardware manual.

</DocScope>

**Step 2: Configure the MCU side**

No modification is needed when synchronizing only Acore. When time needs to be synchronized to the MCU RTC over IPC, make the following changes: keep the RTC time source as IPC, change the PPS source to `TIMESYNC_PPS0`, and add and enable a PPS0 entry in the `Isr_Hal.c` interrupt table.

**Step 3: Start time synchronization**

Choose one command as needed:
```bash
cd /app/timesync_demo/sample_timesync
./timesync_sample -G -P 1 -s 0     # Correct eth0 PHC only
./timesync_sample -G -P 1          # Correct eth0 PHC and system time
./timesync_sample -G -P 1 -r       # Also sync GPS time to the MCU RTC over IPC
```
Expected result: `GPS monitor: UTC time`, `ptp0 offset`, and `phc0 sync lock` appear in the Acore log.

`-P 1` selects the pulse of the PPS0 pad, which also serves as the snapshot trigger source for the eth0 PHC. In `-r` mode, Acore only collects and sends, and does not modify its own clocks; the reference time field in the message sent to the MCU is GPS time. For the remaining parameters, see [Parameter Description](#timesync_params).

**Step 4: Confirm successful synchronization (`-r` mode)**

The MCU boot log shows `Rtc_SetSnapshotSource: 2`, and the Acore log shows `timesync ipc send data succeed`. After running `TimeSyncCtrl 1`, the MCU log shows `Get Time From Acore success`.

#### Scheme 4: S100/S600 as PTP Master{#quick_start_scheme4}

When the lidar acts as PTP slave and the eth0 PHC of S100 acts as the master clock, the eth0 PHC itself needs a time source. There are three cases by time source:

| Time Source of eth0 PHC | Prerequisite | Corresponding Scenario |
|---|---|---|
| GPS connected to Acore | Run `timesync_sample -G -P 1` | [Scheme 3](#quick_start_scheme3) |
| MCU RTC | The MCU has completed GPS synchronization according to Scheme 2, and Acore runs `timesync_sample -p 0 -P 0 -s 0` | [Scheme 2](#quick_start_scheme2) |
| No external time source | The eth0 PHC runs freely; the lidar and S100 remain relatively consistent, but this is not absolute time | None |

**Step 1: Start the ptp4l master**
```bash
ptp4l -i eth0 -f /usr/hobot/lib/pkgconfig/automotive-master.cfg -m -l 7
```
Expected result: `port 1: INITIALIZING to LISTENING` appears in the ptp4l log.

Configure the lidar side as slave; the specific commands are subject to the lidar vendor's documentation. The lidar-side status is subject to the lidar log. You can also set eth0 to master using srpi-config; for how to select the role and protocol, see [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync).

## Usage of timesync_sample and MCU Synchronization{#timesync_sample}

This chapter describes how `timesync_sample` works, its parameters, the IPC channel configuration, and the MCU-side TimeKeeper configuration and `TimeSyncCtrl` commands. After reading it, you can choose the correct startup parameters for your scenario and modify the MCU-side configuration as needed.

### Working Mode

`ptp4l` and `phc2sys` are open-source time synchronization tools from the linuxptp project. In the time synchronization solution, they perform the first two steps of the synchronization chain: `ptp4l` synchronizes the gPTP master time to the NIC PHC, and `phc2sys` synchronizes the NIC PHC time to the system time. After that, `timesync_sample` pushes the time down to the MCU RTC.

:::note
The Time Sync menu of srpi-config can configure the role and protocol by NIC port, automatically completing the configuration equivalent to the manual commands, and supports multiple NICs, PHC alignment, and system clock source management. For the method, see [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync). Manual commands are suitable for debugging or earlier versions.
:::

The main loop of `timesync_sample` executes once per PPS period:

1. `pps_fetch` blocks waiting for the PPS interrupt and records the system timestamp after waking up.
2. Read the RTC snapshot and PHC snapshot through HAL. With `-G`, obtain the time from the GPS monitor thread instead.
3. With `-r`: package the RTC snapshot and the reference time (the PHC snapshot, or GPS time when `-G` is set) into a 40-byte IPC message and send it to the MCU, then proceed directly to the next cycle. In this mode, Acore only collects and sends, and does not modify its own clocks.
4. Without `-r`: take the RTC snapshot (or GPS time) as reference and adjust the PHC with the PI servo. When `sync_sys = 1`, adjust the system time according to the PPS system timestamp as well.

For the validation and correction process after the MCU side receives the message, see [PPS Snapshot Alignment](./01_hardware.md#pps_snapshot).

### Parameter Description{#timesync_params}

The parameters of `timesync_sample [options]` are as follows. Run `./timesync_sample -h` to print help.

| Parameter | Meaning | Default | Effective Conditions and Description |
|---|---|---|---|
| `-p <id>` | Select the NIC PHC: `0` is ptp0, `1` is ptp1 | 0 | Without `-r`, determines which PHC is adjusted |
| `-P <n>` | PPS snapshot source index, values 0 to 6 | 4 | Must point to the same pulse as MCU-side `TimeSync_PPS_Index`; for index mapping, see [PPS Index Mapping Table](./01_hardware.md#pps_index) |
| `-r` | Synchronize NIC time to the MCU RTC over IPC | Off | Proceeds to the next cycle immediately after sending the IPC message; `-s`, `-d`, and `-D` do not take effect, and Acore does not modify its own clocks. With `-G`, the reference time sent is GPS time |
| `-s <0/1>` | `1` synchronizes system time, `0` does not synchronize | 1 | Use `-s 0` to correct only the PHC. Effective without `-r` |
| `-G` | Use GPS as the time source | Off | Starts the GPS monitor thread and parses RMC sentences from `/dev/ttyS1`. The serial port and baud rate 921600 are fixed values in the program. After each PPS, takes the first RMC, waiting at most about 400 ms, and requires the positioning status to be A. Cycles without a valid time are skipped |
| `-d` | Do not lock (do not adjust) PHC time | Off | Effective without `-r` |
| `-D` | Do not lock (do not adjust) system time | Off | Effective without `-r` |
| `-S <s>` | Step threshold, in seconds | 20 µs for the first time, then 2 s | If the offset exceeds the threshold, step directly; otherwise adjust gradually with the PI servo |
| `-e <0/1>` | `1` adjusts frequency with the PI servo, `0` adjusts directly by offset | 1 | Effective without `-r` |
| `-m <ppb>` | Maximum frequency adjustment | 100000000 | Effective without `-r` |
| `-w <ns>` | System time offset warning threshold | 1000000 (1 ms) | Prints a warning when exceeded |
| `-n <ns>` | PHC offset warning threshold | 100000 (100 µs) | Prints a warning when exceeded |
| `-l <lv>` | Log level | 11 | 0 to 5 is alog, 10 to 15 is stdout |
| `-b` | Synchronize MCU STBM time to Linux system time | Off | Depends on the MCU-side STBM TimeKeeper; not used on S100 |
| `-a` | Synchronize time to the AP side over network UDP | Off | Reserved feature, not covered on this page |

Without `-r`, the program synchronizes system time by default. On the first run, if the offset exceeds 20 µs, the system time is stepped directly.

### IPC Channel and Configuration File{#ipc_channel}

`timesync_sample -r` sends snapshot messages to the MCU through IPCF. The configuration file `timesync_ipcf_config.json` is in the same directory as the program. The channel whose `name` is `timesync` uses instance 10 and channel 0, with device node `/dev/ipcdrv`:

```json
{
  "config_0": {
    "name": "timesync",
    "instance": 10,
    "channel": 0,
    "pkg_size_max": 4096,
    "fifo_size": 64000
  }
}
```

This instance and channel are occupied by time synchronization; do not reuse them for user services. For the allocation scheme of Acore-side IPC instance numbers, see [IPC Module Introduction](/Advanced_development/system_software/driver_ipc).

### MCU-side TimeKeeper Configuration{#mcu_timekeeper}

The MCU-side time synchronization code is located in `mcu/Service/TimeSync/src/`. Modify the following configurations in `Hobot_TimeSync.c` to determine which time synchronization method is used:

| Configuration Item | Meaning |
|---|---|
| `ConfigSource[]` | The time source of each TimeKeeper. When a clock does not need to synchronize with other clocks, set its time source to `TIMEKEEPER_NONE` |
| `EnableTimeKeeper[]` | Whether to enable the clock |
| `Enable_HobotTimesync_Debug` | Whether to enable debug printing |
| `TimeSync_PPS_Index` | The PPS used by time synchronization. The value is the MCU index in the [PPS Index Mapping Table](./01_hardware.md#pps_index); for the corresponding `TIMESYNC_*` macros, see the developer reference in that table |

Available TimeKeeper enumerations:

```c
  typedef enum TimeKeeperIndexEnum {
    TIMEKEEPER_RTC_INDEX,
    TIMEKEEPER_GPS_INDEX,
    TIMEKEEPER_STBMPHC_INDEX, //Not Used in S100
    TIMEKEEPER_SPI_INDEX,
    TIMEKEEPER_IPC_INDEX,
    TIMEKEEPER_PHC_INDEX,
    TIMEKEEPER_STBMGPT_INDEX, //Not Used in S100
    TIMEKEEPER_NONE,
    TIMEKEEPER_NUM_MAX,
  } TimeKeeperIndex;
```

<DocScope products="RDK S600">

S600 has one additional `TIMEKEEPER_XGMACSHADOW_INDEX` in this enumeration, corresponding to `TimeKeeperXgmacShadow` (read-only shadow register access to the Acore xgmac PHC, see [Clock Domains](./01_hardware.md#principle)). Therefore the `ConfigSource[]` and `EnableTimeKeeper[]` of S600 have one more entry than S100.

</DocScope>

### TimeSyncCtrl Commands{#timesyncctrl}

The MCU side provides the `TimeSyncCtrl` command to configure time synchronization at runtime. The command format is `TimeSyncCtrl <cmd> [param]`.

| Command | Description |
|---|---|
| `TimeSyncCtrl 0` | Disable MCU-side time synchronization log printing |
| `TimeSyncCtrl 1` | Enable MCU-side time synchronization log printing. Logs are disabled by default; run this before viewing synchronization logs |
| `TimeSyncCtrl 2 <目标> <源>` | Configure the time source of a TimeKeeper and enable both TimeKeepers |
| `TimeSyncCtrl 3 <目标>` | Disable a TimeKeeper |
| `TimeSyncCtrl 4 <PPS号>` | Set the PPS trigger source, then re-run `Timesync_Init()`. `<PPS号>` is the MCU index in the [PPS Index Mapping Table](./01_hardware.md#pps_index), for example `TimeSyncCtrl 4 10` means MCU ETH PPS |
| `TimeSyncCtrl 5 <0/1>` | Set `EthTsync_Master_Use_Phc` |
| `TimeSyncCtrl 6` | Start the time synchronization service: disable debug logs, force the RTC time source to IPC, enable the RTC and IPC TimeKeepers, and reinitialize. Applies only to schemes where the time source is connected to Acore |

When the PPS trigger source selects an external source other than MCU ETH or MCU RTC (such as PPS0, PPS1, and PPS2, corresponding to external GPS PPS input), you also need to enable the interrupt of the corresponding PPS on the MCU side: modify `*/target/FreeRtosOsHal/Isr_Hal.c` and change the corresponding PPS interrupt service routine (ISR) entry to `ENABLE`.

```c
  {Os_IntChannel_Pps_Icu0Isr, Os_Isr_Pps_Icu0Isr, OS_IMASK_FOR_Pps_Icu0Isr/8, ENABLE}, //PPS_IN0
  {Os_IntChannel_Pps_Icu1Isr, Os_Isr_Pps_Icu1Isr, OS_IMASK_FOR_Pps_Icu1Isr/8, ENABLE}, //PPS_IN1
  {Os_IntChannel_Pps_Icu2Isr, Os_Isr_Pps_Icu2Isr, OS_IMASK_FOR_Pps_Icu2Isr/8, ENABLE}, //PPS_IN2
```

Whether to enable it on mcu0 or mcu1 depends on which core the time synchronization service actually runs on.

### PRODUCT_IMAGE Macro and Auto-Start at Power-On{#product_image}

The MCU-side time synchronization service is started by `Timesync_Init()`. Firmware containing this call automatically runs the time synchronization service at power-on, without manually running `TimeSyncCtrl` commands.

The MCU firmware `Hobot_TimeSync.c` has two configuration blocks, distinguished by the `PRODUCT_IMAGE` macro:

| `PRODUCT_IMAGE` Macro | ptp to RTC Synchronization Method | `Enable_TimeSync_RTC_Once` |
|---|---|---|
| Defined | Synchronize once only | `TRUE` |
| Undefined | Continuous synchronization. The S100 lite target (`Target-hobot-lite-freertos-mcu1`) belongs to this category | `FALSE` |

If the `PRODUCT_IMAGE` macro is defined and continuous ptp to RTC synchronization is required, add `undef PRODUCT_IMAGE` at the beginning of the `Hobot_TimeSync.c` file.

The S100 lite target calls `Timesync_Init()` after `Rtc_Init()` in the `OsTask_SysCore_Startup` task of `Target_S100/Target-hobot-lite-freertos-mcu1/target/HorizonTask.c`:

```c
TASK(OsTask_SysCore_Startup)
{
  ......
  Timesync_Init();
  ......
}
```

To add auto-start at power-on yourself, call `Timesync_Init()` in the MCU initialization task in the form shown above.

**Determining Whether the Firmware Includes the Time Synchronization Service and How to Handle It**

- Check: view the MCU boot log. The appearance of `Rtc_SetSnapshotSource: N` (N is the PPS trigger source index; the default MCU ETH PPS corresponds to `Rtc_SetSnapshotSource: 10`) indicates that the service has started.
- Handling: whether the factory RDK OS image includes this service is subject to the actual image. If the firmware does not include it, modify the source according to the MCU-side configuration in [Scheme 1](#quick_start_scheme1) and recompile, or flash the firmware provided with the sample.

### Development Reference and Debugging{#dev}

This chapter describes how to recompile `timesync_sample` and the MCU firmware, and how to obtain PHC, RTC, and system time in kernel modules. Readers not involved in build development may skip this section.

#### Build{#build}

##### Acore Build

After installing the `hobot-sp-samples_*.deb` package on the board, the `timesync_demo` source is included. The sample depends on API headers provided by `ipcfhal` and `timesync`:

```c
#include "hb_ipcf_hal.h"
#include "hobot_clock_hal.h"
```

Libraries required for compiling:

```text
  LIBS := -lhbipcfhal -lhbtimesynchal -lpthread -lalog
```

**Step: Build timesync_sample**
```bash
cd /app/timesync_demo/sample_timesync
make
```
Expected result: compilation completes and the executable `timesync_sample` is generated in the directory.

The Makefile of `timesync_sample` determines the chip model from `/sys/class/boardinfo/soc_name`. S600 defines `CONFIG_ARCH_HOBOT_SOC_SIGIP`; under that branch, when `-P` is greater than 4, the PPS device is looked up by the name `ptp<ptp_id>`, and `timesyncClockGeneratePPS` is called after opening the PHC to generate the ETH PPS signal source. S100 looks up nodes by the names in the [PPS Index Mapping Table](./01_hardware.md#pps_index).

##### MCU Build{#mcu_build}

The MCU-side build environment uses the build tools in the MCU code; for details, see [MCU Build](/Advanced_development/mcu_development/basic_information#开发环境). To build the FreeRTOS image:

```bash
  # Enter the Build/FreeRtos directory
  python build_freertos.py lite matrix B s100 gcc debug # Hardware board or project name
  python build_freertos.py lite matrix B s600 gcc debug # Hardware board or project name
```

#### Kernel Time Interfaces

The interfaces through which other kernel modules obtain PHC, RTC, and system time are as follows (taking S100 as an example):

| Time Type | Interface | Description |
|---|---|---|
| PHC time | `s32 hobot_eth_get_phc_time(osal_time_t *ts);` | |
| RTC time | `void hobot_get_rtc_bintime(struct timespec64 *rtc_bin_time);` | |
| System time | `void ktime_get_real_ts64(struct timespec64 *tv);` | Affected by time synchronization |
| MONOTONIC RAW time | `void ktime_get_raw_ts64(struct timespec64 *ts);` | Monotonically increasing, not affected by time synchronization |

The RTC supports providing hardware timestamps to CIM and CAN. When the CIM module obtains RTC time, it is recommended to read the register directly.

### Debugging{#debug}

This chapter provides the check commands and criteria for whether synchronization is effective, the meaning of log fields, and the achievable accuracy. After reading it, you can confirm whether PPS, IPC, and MCU-side synchronization are effective.

#### Check Commands and Criteria

| Check Item | Operation | Criterion |
|---|---|---|
| Global time reference (timeline) | `cat /sys/devices/platform/soc/soc:globaltime/globaltime` | Outputs 0, 1, or 2, representing systime, phc, and rtc respectively |
| Whether PPS is effective | Run `cat /sys/class/pps/pps[*]/assert`, then run it again after an interval. Use `cat /sys/class/pps/pps[*]/name` to confirm which pps corresponds to the target pulse | The value of assert changes with the pulse |
| MCU synchronization succeeds | View the MCU log | `Get Time From Acore success` appears |
| MCU-side synchronization process | Run `TimeSyncCtrl 1` on the MCU side to enable synchronization logs | One synchronization cycle per second; you can observe changes in `TimeKeeperRTC and TimeKeeperIPC Offset` |
| MCU-side logs and firmware version | `tail -f /log/mcu1/message` or `watch -n 1 cat /proc/remoteproc_mcu1` | |

#### Log Fields and Examples

Key fields in the Acore-side log:

- `snapshot`: the hardware timestamps of each clock when the MCU NIC sends the PPS pulse.
- `PPS fetch infobuf time`: the system timestamp obtained by `pps_fetch` in the PPS interrupt on the Acore side.
- `timesync ipc send data succeed`: the NIC timestamp has been successfully sent to the MCU; check time synchronization quality on the MCU side.

MCU-side log example:

```text
[0162.799758 0]*
[0162.802970 0]RTC snapshot time:1745925071.455114934
[0163.000408 0]Timesync_RecvCallback.
[0163.000661 0]Get Time From Acore success 1745925071 455188935
[0163.001958 0]TimeKeeperRTC and TimeKeeperIPC Offset : - 0s.74001ns
[0163.789774 0]*
```

Here `TimeKeeperRTC and TimeKeeperIPC Offset` indicates the offset when the RTC uses IPC time synchronization.

#### Achievable Accuracy

- In the board test records of S100 lite firmware, the residual offset is between 28 µs and 71 µs, corresponding to 1 to 2 RTC ticks. For the board verification record, see the multi-sensor time synchronization sample.

### FAQ{#faq}

The FAQ is listed as "Problem, Cause, Solution".

| Problem | Cause | Solution |
|---|---|---|
| Running ethtool to configure PPS output reports `bad command line argument(s)` | The system's built-in ethtool version is too old and does not support the `--set-flex-pps` parameter of the `hobot_gmac` NIC | Upgrade ethtool to a newer version and run again: `sudo apt update && sudo apt install ethtool` |
| ptp4l synchronization reports `received DELAY_REQ without timestamp` or `send sync failed` | When running with the E2E delay measurement mechanism, earlier NIC drivers forcibly set `PTP_TCR_TSEVNTENA`, causing Delay_Req messages to lose their hardware receive timestamp, so the master cannot reply with delay_resp | Upgrade to S600 5.1.0 or S100 4.1.0 and later (fixed). For earlier versions, you can modify the kernel driver yourself and recompile, see [PTP / gPTP Time Synchronization](/System_configuration/ptp_timesync#e2e_delay). As a temporary workaround, switch to the P2P delay measurement mechanism or use software timestamps (add `-S` to ptp4l) |
| After stopping the Acore time synchronization program, the MCU RTC time stops incrementing | This matches the current design. "Time stops incrementing" refers to the snapshot time (the PHC snapshot sent from Acore to the MCU over IPC). The MCU RTC uses that snapshot as its clock source to update its own time. After the Acore synchronization program exits, IPC stops and the snapshot freezes at its last value | Expected behavior. Keep `timesync_sample` running on the Acore side for the MCU RTC to keep updating |
| After connecting to the external network, the RTC time is automatically synchronized with the system time | The kernel has enabled `CONFIG_RTC_SYSTOHC=y`. After the system time is updated by NTP synchronization, the kernel automatically writes the system time back to the RTC, about once every 11 minutes | Expected kernel behavior. To disable it, remove `CONFIG_RTC_SYSTOHC` from the kernel configuration and recompile the kernel |
| The system time read at power-on is a corrected time | When the systemd init process starts, it checks whether the system time is earlier than the image build time (`/usr/lib/clock-epoch`). If earlier, it corrects the system time to that time | Expected system behavior; no action needed |
| Time synchronization error is large after selecting an external PPS trigger source | The `-P` of `timesync_sample` is inconsistent with the PPS trigger source configured by MCU-side `TimeSyncCtrl 4`. Or an external source other than MCU ETH and MCU RTC was selected, but the corresponding PPS interrupt was not enabled on the MCU side | Confirm that the PPS trigger sources on both sides match; for index conversion, see [PPS Index Mapping Table](./01_hardware.md#pps_index). When using external sources such as PPS0, PPS1, and PPS2, enable the corresponding interrupt in `*/target/FreeRtosOsHal/Isr_Hal.c`; for the method, see [TimeSyncCtrl Commands](#timesyncctrl). Which core to enable it on depends on which core the time synchronization service runs on |
| ptp4l reports `timed out while polling for tx timestamp` | When CPU load is high, the `poll` wait for the transmit message timestamp increases and exceeds the default timeout (1 ms), causing acquisition of the transmit timestamp to time out | Increase the `tx_timestamp_timeout` parameter appropriately, in ms, default 1 |
| ts2phc reports `PTP_PIN_SETFUNC2 failed: Invalid argument` | The internal pin number of the PHC is hardcoded to 0 in the driver; userspace does not need to specify it | This error is only a warning and does not affect operation; ignore it |
| `timesync_sample` reports `timesync ipc send data failed` | The MCU firmware does not include the TimeSync service (IPC TimeKeeper not enabled), or IPC instance 10, channel 0 is occupied by other services | Flash MCU firmware containing the time synchronization service, see [PRODUCT_IMAGE Macro and Auto-Start at Power-On](#product_image). Check that the instance and channel in `timesync_ipcf_config.json` are not reused, see [IPC Channel and Configuration File](#ipc_channel) |
