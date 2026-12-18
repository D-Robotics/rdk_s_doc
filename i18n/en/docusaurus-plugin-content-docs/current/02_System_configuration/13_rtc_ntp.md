---
title: "Clock and RTC Synchronization"
sidebar_position: 13
description: "System time, RTC hardware clock, and NTP time synchronization"
---

# Clock and RTC Synchronization

Board time involves three configurable clocks and one network time service: the system clock, the RTC (Real-Time Clock), NTP (Network Time Protocol), and optionally PTP (Precision Time Protocol) / gPTP (generalized Precision Time Protocol) time synchronization. This page explains their default relationships and how to view and set them. After reading, you can view and manually set the system time and timezone, enable or disable NTP, write the system time to a battery-backed RTC so time is preserved after power loss, and configure automatic writing.

The default relationships are as follows:

| Time source | Role | Default behavior |
|---|---|---|
| System clock | Maintained by the kernel; the time actually used by the system | Restored from the RTC at boot; synchronized by NTP during operation |
| NTP | Network time synchronization | Enabled by default (`systemd-timesyncd`); automatically synchronizes the system clock. [How to enable/disable](#ntp-time-synchronization) |
| RTC | Hardware clock | Not automatically written by default; [manual and automatic writing methods](#rtc-hardware-clock). No battery at factory; time is not retained after power loss |
| PHC (PTP Hardware Clock, NIC hardware clock) | PTP / gPTP time synchronization | Disabled by default; see [PTP / gPTP Time Synchronization](./17_ptp_timesync.md) for how to enable. After enabling, you can optionally have a port's PHC synchronize the system clock via phc2sys; in that case NTP is stopped |

Key points: NTP only synchronizes the system clock, and the system clock is not automatically written back to the RTC. To avoid losing time after power loss, prepare your own RTC battery and write the system clock to the external RTC. For the alignment between the NIC PHC and the MCU-side RTC (`timesync_sample`), and the timeline model for multi-sensor data, see [Time Synchronization Technical Solution](/Advanced_development/solutions/technical_solutions/time_synchronization/software_config) and [Time Synchronization Solution](/Advanced_development/solutions/technical_solutions/time_synchronization/hardware).

## System Time

The system time is maintained by the kernel and is the time actually used by the system. This section explains how to view the system time, set the timezone, and manually set the system time.

### View System Time

**Step 1: View the system time, RTC time, timezone, and NTP status**
```bash
timedatectl
date
```
Expected result: the output shows the system time, RTC time, timezone, and NTP status. Example output:

```text
               Local time: Tue 2026-09-29 10:47:42 CST
           Universal time: Tue 2026-09-29 02:47:42 UTC
                 RTC time: Tue 2026-09-29 02:47:35
                Time zone: Asia/Shanghai (CST, +0800)
System clock synchronized: no
              NTP service: active
          RTC in local TZ: no
```

Meaning of each field:

| Field | Meaning |
|---|---|
| `Local time` | System clock (maintained by the kernel; the time used in daily use) |
| `Universal time` | UTC (Coordinated Universal Time) time |
| `RTC time` | RTC hardware clock. Displayed in UTC when `RTC in local TZ` is `no` |
| `Time zone` | Current timezone |
| `System clock synchronized` | Whether the system clock has been synchronized by NTP. `yes` means synchronized; it is `yes` when the network is reachable |
| `NTP service` | Whether the NTP service is enabled |
| `RTC in local TZ` | Whether the RTC stores time in local timezone. `no` means stored in UTC |

### Set Timezone

**Step 1: List available timezones**
```bash
timedatectl list-timezones | grep Asia
```
Expected result: a list of timezones whose names contain `Asia`.

**Step 2: Set the timezone**
```bash
sudo timedatectl set-timezone Asia/Shanghai
```
Expected result: the `Time zone` line of `timedatectl` shows `Asia/Shanghai (CST, +0800)`.

### Manually Set System Time

When there is no external time source and only an approximately correct time is needed, you can set the system clock directly.

**Step 1: Set the system clock**
```bash
sudo date -s "2026-12-02 10:00:00"
```
Expected result: `date` outputs the time that was set.

**Step 2 (optional): Write the system clock to the external RTC, that is, the RTC with the battery**
```bash
sudo hwclock --rtc /dev/rtc1 --systohc
```
Expected result: the command completes without errors.

When NTP is enabled, the next time synchronization will overwrite the manually set value. To keep the manual setting, disable NTP first: `sudo timedatectl set-ntp false`.

## NTP Time Synchronization

NTP is enabled by default and managed by the `systemd-timesyncd` service, automatically synchronizing the system clock from network time servers. This section explains how to view the status, enable or disable NTP, and actively trigger time synchronization.

### View Status

**Step 1: View the NTP status**
```bash
timedatectl
systemctl status systemd-timesyncd
```
Expected result: `NTP service` in `timedatectl` is `active`, and `System clock synchronized` is `yes` when the network is reachable. `systemctl status` shows `systemd-timesyncd` is running.

### Disable / Enable

**Step 1: Disable NTP**
```bash
sudo timedatectl set-ntp false
```
Expected result: `NTP service` in `timedatectl` shows `inactive`.

**Step 2: Enable NTP**
```bash
sudo timedatectl set-ntp true
```
Expected result: `NTP service` in `timedatectl` shows `active`.

### Trigger Time Synchronization Manually

**Step 1: Restart the synchronization service to resynchronize immediately**
```bash
sudo systemctl restart systemd-timesyncd
```
Expected result: the service restarts, and then immediately resynchronizes with the time server.

:::note
NTP only synchronizes the system clock and does not write back to the RTC.

If PTP / gPTP time synchronization is configured via srpi-config and the CLOCK_REALTIME target is checked in the phc2sys line, the hobot-timesync service stops `systemd-timesyncd`, and NTP service in `timedatectl` shows inactive. NTP automatically recovers after the service stops. For details, see [PTP / gPTP Time Synchronization](./17_ptp_timesync.md).
:::

## RTC Hardware Clock

The RTC is a hardware clock that keeps time using a battery after power loss. This section explains the two RTCs on the board, the default synchronization behavior, and how to manually and automatically write the system clock to the RTC.

There are two RTCs on the board:

| RTC | Type | Device node | Battery |
|---|---|---|---|
| rtc0 | Built-in super-rtc | `/dev/rtc0` | None |
| rtc1 | External YSN8130E | `/dev/rtc1` | Backup battery (not included at factory) |

`hwclock` operates on `rtc0` by default; to operate the external RTC (the battery-backed `rtc1`), add `--rtc /dev/rtc1`.

### Default Synchronization Behavior

Not synchronized automatically by default: `hwclock.service` on the board is masked and disabled.

### Manual Synchronization

**Step 1: Read the built-in RTC (default rtc0)**
```bash
sudo hwclock --show
```
Expected result: outputs the time currently stored in rtc0.

**Step 2: Read the external RTC (rtc1, YSN8130E, with battery)**
```bash
sudo hwclock --rtc /dev/rtc1 --show
```
Expected result: outputs the time currently stored in rtc1.

**Step 3: Write the system clock to the external RTC, that is, the RTC with the battery**
```bash
sudo hwclock --rtc /dev/rtc1 --systohc
```
Expected result: the command completes without errors. Run Step 2 again, and the time read is updated to the system clock time.

### Configure Automatic Synchronization

By default, the board has no automatic synchronization mechanism. If automatic synchronization is needed, create a systemd service and timer yourself: a oneshot service writes the system clock to the external RTC, and the timer triggers it periodically. The example below runs for the first time 1 minute after boot, and then once every 1 hour.

**Step 1: Create the service to perform "write system clock to external RTC" once**
```bash
sudo tee /etc/systemd/system/rtc-sync.service <<'EOF'
[Unit]
Description=Sync system clock to external RTC

[Service]
Type=oneshot
ExecStart=/sbin/hwclock --rtc /dev/rtc1 --systohc
EOF
```
Expected result: the command outputs the written content, and the file `/etc/systemd/system/rtc-sync.service` is generated.

**Step 2: Create the timer to trigger once 1 minute after boot and then once every 1 hour**
```bash
sudo tee /etc/systemd/system/rtc-sync.timer <<'EOF'
[Unit]
Description=Sync system clock to external RTC periodically

[Timer]
OnBootSec=1min
OnUnitActiveSec=1h

[Install]
WantedBy=timers.target
EOF
```
Expected result: the command outputs the written content, and the file `/etc/systemd/system/rtc-sync.timer` is generated.

**Step 3: Reload and enable the timer**
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rtc-sync.timer
```
Expected result: the command completes without errors, and `systemctl list-timers rtc-sync.timer` lists the timer and its next trigger time.

The execution frequency is determined by two timer parameters:

- `OnBootSec=1min`: first trigger 1 minute after boot.
- `OnUnitActiveSec=1h`: after each trigger, trigger again after 1 hour.

To change the frequency, modify `OnUnitActiveSec`, for example `30min` (half an hour) or `1d` (daily).

**Step 4: View the next trigger time, or disable the timer (run either of the two commands as needed)**
```bash
systemctl list-timers rtc-sync.timer        # View the next trigger time
sudo systemctl disable --now rtc-sync.timer # Disable
```
Expected result: the first command lists the next trigger time. After running the second command, the timer stops and is no longer enabled at boot.

## FAQ

### System Time Is Incorrect After Power Loss

- Cause: The RTC is not written by default, and no battery is included at factory, so the RTC time is lost after power loss and the time restored at boot is wrong (possibly the default value).
- Solution: NTP corrects it once the network is connected. To keep time across power loss, prepare a battery and run `sudo hwclock --rtc /dev/rtc1 --systohc` to write the real time.

### NTP Does Not Take Effect

- Troubleshooting: Confirm the network is reachable and that `NTP service` in `timedatectl` is `active`. Check the synchronization status in `systemctl status systemd-timesyncd`.

### `NTP service` Shows inactive Without Disabling NTP

- Cause: When the phc2sys target includes CLOCK_REALTIME, the hobot-timesync service stops NTP by design.
- Solution: This is expected behavior. After removing that target or stopping the hobot-timesync service, NTP automatically recovers; see [PTP / gPTP Time Synchronization](./17_ptp_timesync.md).

### `hwclock` Reports an adjtime Warning

- Cause: The format of `/etc/adjtime` is abnormal.
- Solution: Rebuild it as prompted, or ignore it. The warning does not affect main functionality.
