---
sidebar_position: 3
title: "Log User Guide"
description: "RDK S100/S600 system log partition planning, log collection methods and kernel log configuration"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# Log User Guide

## Overview

The Log system is responsible for collecting, storing, and archiving the runtime logs of the various modules on the development board (kernel, MCU, DSP, BL31, OP-TEE, U-Boot, ALOG, systemd, etc.), and provides query and capacity management capabilities by time and by module. Logs are managed by two separate mechanisms: D-Robotics `hobot-log` handles the rotation, archiving, and capacity management of module logs, while Ubuntu's built-in `rsyslog` and `systemd journal` handle kernel and system logs.

### Log Storage Locations

| Location | Partition | Primary Manager | Content |
|------|----------|------------|------|
| `/log` | Dedicated `log` partition (about 4 GiB) | `hobot-log` + `hobot-log-rename.py` | Module logs, `archive` archives, pstore, coredump, stackdump, reset records |
| `/var/log` | rootfs | Ubuntu `rsyslog` + `logrotate` | Kernel and system logs such as `kern.log` and `syslog` |
| `/var/log/journal` | rootfs | `systemd-journald` (default configuration) | systemd journal; leftover `*.journal~` files from abnormal power loss are also in this directory |
| `/log/journal` | Dedicated `log` partition (about 4 GiB) | `hobot-log` | Intended for storing the journal; always empty in current images |

The `/log/journal` directory is created by `hobot-log` to hold journal logs, but in the current image `/var/log/journal` already exists, so the symbolic link is not created. Therefore, the journal is actually written to `/var/log/journal` on rootfs, and `/log/journal` is always empty. For details, see [systemd journal log](#systemd-journal-log).

For the directories, single-file size, and file-count limits of each module, see [Log Partitions](#log-partitions).

### Reading Guide

| I want to... | See this section |
|--------|----------|
| Understand which logs exist, where they are stored, and how long they are kept | [Log System Partition Planning](#log-system-partition-planning) |
| View/start/stop log processes and customize capacity and naming | [Log Management](#log-management) |
| Add logging in code (kernel / application / MCU / DSP) | [Recommended Log Interface Usage](#recommended-log-interface-usage) |
| Troubleshoot log loss, excessive log writes, and other issues | [Log Usage Notes](#log-usage-notes), [FAQ](#faq) |
| View kernel and systemd logs with commands | [System Log Viewing](../../02_System_configuration/15_system_log.md) |

**Target audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — R&D and test engineers who need to locate driver, firmware, or application issues.

**Prerequisites**

- RDK OS is flashed and you can log in to the board (SSH or debug serial port);
- You understand Linux logging basics (`dmesg`, `logcat`, `systemd journal`);
- When you need to customize log capacity or naming, you can modify and rebuild `hobot-utils` (`hobot-log`, `hobot-log-rename.py`).

**Relationship with Other Modules**

- For the on-board log viewing entry, see [System Log Viewing](../../02_System_configuration/15_system_log.md);
- For kernel command details, see [Linux Command dmesg](../../09_Appendix/linux-command-manual/02_dmesg.md);
- For MCU-side log interfaces, see "Introduction to MCU Log" in [MCU Basic Information](../11_mcu_development/01_basic_information.md#introduction-to-mcu-log);
- This guide does not cover cloud log reporting or log platform integration.

## Log System Partition Planning

### Log Partitions

| Category | Log Type | Storage Location | Max Single Log Size | Number of Log Files | Compressed | Service / Configuration Constant | Content |
|---|---|---|---|---|---|---|---|
| Basic system log | kernel | `/var/log/` | NA | 4 | Yes | `rsyslog` + `logrotate` (`rotate 4` / `weekly`) | Log information from the kernel, drivers, and syslog |
| Basic system log | pstore | `/log/pstore` | 4M | 100 | No | `hobot-log` (`PSTORE_LOGMAX`) | Log information from kernel crashes |
| Basic system log | coredump | `/log/coredump` | NA | NA | No | `hobot-log` (`CORE_DUMP_LOG_DIR_SIZE`) | Coredump files from application crashes; directory size limited to 2G |
| Basic system log | coredump | `/log/stackdump` | NA | 20 | No | `hobot-stackdump.service` (debug build) | Log information from application crashes |
| Basic system log | remoteproc | `/log/dsp0` | 1M | 200 | No | `hobot-log-dsp0.service` (`ROTATESIZE_REMOTE` / `ROTATEGENS_REMOTE`) | Log output from DSP0 firmware |
| Basic system log | remoteproc | `/log/bl31` | 1M | 200 | No | `hobot-log-bl31.service` (`ROTATESIZE_REMOTE` / `ROTATEGENS_REMOTE`) | Log output from BL31 firmware |
| Basic system log | remoteproc | `/log/optee` | 1M | 200 | No | `hobot-log-optee.service` (`ROTATESIZE_REMOTE` / `ROTATEGENS_REMOTE`) | Log output from OP-TEE firmware |
| Basic system log | remoteproc | `/log/mcu*` | 2M | 200 | No | `hobot-log-mcu.service` (`ROTATESIZE` / `ROTATEGENS_REMOTE`) | Log output from mcu firmware |
| Basic system log | remoteproc | `/log/bpu0` | 1M | 200 | No | `hobot-log-bpu0.service` (`ROTATESIZE_REMOTE` / `ROTATEGENS_REMOTE`) | Log output from bpu0 firmware |
| Basic system log | remoteproc | `/log/hsm` | 1M | 200 | No | `hobot-log-hsm.service` (`ROTATESIZE_REMOTE` / `ROTATEGENS_REMOTE`) | Log output from hsm firmware |
| Basic system log | remoteproc | `/log/uboot` | 8KB | 100 | No | `hobot-log` (`UBOOT_LOGMAX`) | Log output from U-Boot |
| Basic system log | reset | `/log/reset_reason.txt` | 1M | 1 | No | `hobot-log` (`RESET_REASON_MAX`) | Records the reason for each system boot |
| Basic system log | reset | `/log/reset_count.txt` | 4KB | 1 | No | `hobot-log` (`RESET_COUNT_MAX`) | Records the current system reboot count |
| ALOG system | ALOG | `/log/usr` | 2M | 200 | No | `hobot-log-logcat.service` (`ROTATESIZE` / `ROTATEGENS_USR`) | Log information from ALOG interfaces |
| systemd | journal | `/var/log/journal` (rootfs) | 128M | 100 | Yes (zstd) | `systemd-journald` (`/etc/systemd/journald.conf` defaults) | systemd journal; default upper limit 4G (10% of filesystem capacity, capped at 4G) |

### Log Content

#### Kernel Log

- Kernel log: forwarded by rsyslog to the `/var/log/` directory
- pstore log: when the kernel crashes and reboots, logs in the `/sys/fs/pstore` directory are moved to the `/log/pstore` directory, recording kernel logs before and after a system panic
    - In addition to directly copying the raw ramoops files, the following parsed files are also generated:
        - `sched-ramoops-0`: scheduling log parsed by `hrut_sched_log_parse`
        - `optee-ramoops-0`: OP-TEE log exported by `optee_log -p`
        - `lantinhv-ramoops-0`: LantinHV previous boot log (from `/proc/lantin_log/prev_boot_log`, generated only when this node exists)

#### Boot Reason Log

`reset_reason.txt`: appends one record on each boot in the format `<时间>: <重启原因> <版本号> <重启次数>`:

```text
2026-06-05-23-36-32: poweroff 		5.1.1 	0000
```

The reboot reason values are as follows (subject to the actual firmware output):

| Category | Value | Description |
|------|------|------|
| Power/Hardware | `poweroff` | Power-on again after power loss (below -10°C a longer power-off time is required) |
| Power/Hardware | `hwreset` | Reboot by pulling the reset pin |
| Power/Hardware | `pmicwdt` | PMIC watchdog reboot |
| Power/Hardware | `lmbistfail` | Reboot due to hardware BIST failure |
| Power/Hardware | `invalidtemp` | Reboot due to abnormal temperature |
| DDR | `ddrtrainfail` | Reboot due to DDR training failure |
| Sleep | `deepsleep` | Deep sleep reboot |
| Sleep | `lightsleep` | Light sleep wake-up |
| Sleep | `offsleep` | main off + MCU sleep reboot |
| MCU | `mreboot` | Normal MCU reboot |
| MCU | `mpanic` | MCU panic reboot |
| MCU | `mwdt` | Watchdog reset caused by system hang for various reasons |
| MCU | `mhlost` | Reboot due to Acore heartbeat loss |
| MCU | `mbdiso` | Reboot due to bdiso error |
| SCP | `scpreboot` | Normal SCP reboot |
| SPL/SBL | `splreboot` | Normal SPL reboot |
| SPL/SBL | `splpanic` | SPL panic reboot |
| SPL/SBL | `sblpanic` | SBL panic reboot |
| BL31 | `freboot` | Normal BL31 reboot |
| BL31 | `fpanic` | BL31 panic reboot |
| OP-TEE | `oreboot` | Normal OP-TEE reboot |
| OP-TEE | `opanic` | OP-TEE panic reboot |
| U-Boot | `ureboot` | Normal U-Boot reboot |
| U-Boot | `upanic` | U-Boot panic reboot |
| Kernel | `kreboot` | Normal kernel reboot |
| Kernel | `kpanic` | Kernel panic reboot |
| Other | `mainreboot` | main reboot |

`reset_count.txt`: current system reboot count, cycling from 0 to 9999.

#### remoteproc log

Covers logs output by firmware such as dsp*, bl31, optee, mcu, bpu*, hsm, and U-Boot. For the directory and capacity of each module, see [Log Partitions](#log-partitions); hsm logs are stored encrypted.

#### ALOG System

- Log information printed through the pr_* interfaces of the libalog library
- Application software is recommended to use the pr_* interfaces of the libalog library

#### systemd journal log

- Logs generated during systemd operation are managed by `systemd-journald`. The image does not customize capacity: in `/etc/systemd/journald.conf`, everything except `[Journal]` is commented out, directly using the systemd compile-time defaults (see the table below)
- `JOURNAL_SIZE=102400` (100MB) in `hobot-log` is only used to estimate log partition usage; it is not passed to `systemd-journald` and is not the actual capacity limit
- The journal is actually stored in `/var/log/journal` on rootfs, not in the `/log` partition: `hobot-log` creates a symbolic link to `/log/journal` only when `/var/log/journal` does not exist, and that directory already exists in the image, so `/log/journal` is always empty
- The actual upper limit is derived from the filesystem capacity and printed by `systemd-journald` at startup, for example on S600: `System Journal (/var/log/journal/...) is 1.0G, max 4.0G`. The default rules are as follows:

| Configuration Item | Default Value | Description |
|--------|--------|------|
| `SystemMaxUse` | 10% of filesystem capacity, capped at 4G (4G on both S600 and S100) | Total size limit of the persistent journal |
| `SystemKeepFree` | 15% of filesystem capacity, capped at 4G | Free space reserved for other purposes |
| `SystemMaxFileSize` | 1/8 of `SystemMaxUse`, capped at 128M | Maximum size of a single journal file |
| `SystemMaxFiles` | 100 | Maximum number of journal files |
| `RuntimeMaxUse` | 10% of `/run` capacity (about 241M on S600) | In-memory log limit |
| `MaxFileSec` | 1month | Rotation period |
| `Compress` | yes (zstd) | Log compression |

- When handling abnormal power loss, abnormal system time, and similar situations, the systemd journal may lose logs or make logs from the current boot difficult to query. Specific symptoms:

  - The `system.journal` being written at power loss is judged corrupted; `systemd-journald` renames it to `*.journal~` and creates a new file. Such files still occupy disk space (measured on an S600 board: 20 accumulated, about 400MB) and are not returned by default queries; use `journalctl --file=/var/log/journal/<machine-id>/<文件名>.journal~` to read them
  - Logs are flushed to disk by default only every 5 minutes (`SyncIntervalSec=5m`), so abnormal power loss loses the last segment of logs
  - When the RTC is not synchronized, the timestamps of the current boot's logs stay at the image build time (for example `2026-06-05`), so logs written before time synchronization are difficult to locate by time; a clock jump causes `systemd-journald` to trigger rotation
  - On a normal reboot, `/usr/bin/reboot-action.sh` executes `journalctl --relinquish-var`, redirecting shutdown-phase logs to `/run/log/journal` (memory), which is not preserved after reboot

:::warning
systemd journal is not protected by the `/log` partition capacity and directly occupies rootfs space; `*.journal~` files left by abnormal power loss are not reclaimed automatically. For power-loss-sensitive scenarios, do not rely on journal alone; it is recommended to also retain `hobot-log` archived logs and periodically clean `/var/log/journal`.
:::

#### Application crash log

- coredump: stores a memory snapshot of a process at the moment of a sudden crash, dumping the process memory, register state, runtime stack, and other information into files in this directory; recommended to disable in mass production
- stackdump: enabled in debug builds; stores state information of systemd service processes at the moment of a sudden crash, with small space usage

:::warning
`coredump` saves a full memory snapshot when a process crashes, occupying a large amount of space and possibly containing sensitive data; recommended to disable in production builds. `stackdump` is enabled only in debug builds.
:::

## Log Management

### Log Processes

1.  Process information
    -   The on-board log process information is shown below. Log processes differ across devices; refer to the actual command output:

    ```bash
    root@ubuntu:/userdata# ps -ef | grep log | grep -v -e grep -e login -e dbus-daemon
    root        1083       1  0 11:16 ?        00:00:00 /bin/bash /usr/bin/hobot-log
    root        1514       1  0 11:16 ?        00:00:00 /bin/sh /usr/bin/hobot-log-start bl31
    root        1518    1514  0 11:16 ?        00:00:00 hrut_remoteproc_log -b /dev/bl31_log_dev -f /log/bl31/message -r 1024 -n 200
    root        1520       1  0 11:16 ?        00:00:00 /bin/sh /usr/bin/hobot-log-start bpu0
    root        1521       1  0 11:16 ?        00:00:00 /bin/sh /usr/bin/hobot-log-start dsp0
    root        1523    1520  0 11:16 ?        00:00:00 hrut_remoteproc_log -b /proc/bpu0_msg -f /log/bpu0/message -r 1024 -n 200
    root        1525       1  0 11:16 ?        00:00:00 /bin/sh /usr/bin/hobot-init-hb_hsm_log_server.sh
    root        1526    1521  0 11:16 ?        00:00:00 hrut_remoteproc_log -b /sys/class/remoteproc/remoteproc_vdsp0/log -f /log/dsp0/message -r 1024 -n 200
    root        1527       1  0 11:16 ?        00:00:00 /bin/sh /usr/bin/hobot-log-start logcat
    root        1529       1  0 11:16 ?        00:00:00 /bin/sh /usr/bin/hobot-log-start mcu
    root        1530    1527  0 11:16 ?        00:00:00 logcat -v time -f /log/usr/message -r2048 -n 200
    root        1531       1  0 11:16 ?        00:00:00 /bin/sh /usr/bin/hobot-log-start optee
    root        1536    1529  0 11:16 ?        00:00:00 hrut_remoteproc_log -b /proc/remoteproc_mcu0 -f /log/mcu0/message -r 2048 -n 200
    root        1538    1525  0 11:16 ?        00:00:00 /bin/sh /usr/bin/hobot-log-start hsm
    root        1539       1  0 11:16 ?        00:00:00 python3 /usr/bin/hobot-log-rename.py /log -m auto
    root        1541    1529  0 11:16 ?        00:00:00 hrut_remoteproc_log -b /proc/remoteproc_mcu1 -f /log/mcu1/message -r 2048 -n 200
    root        1542       1  0 11:16 ?        00:00:00 /usr/hobot/bin/syslogd -n -O /log/kernel/message -s 2048 -b 200
    root        1545       1  0 11:16 ?        00:00:00 /bin/sh /usr/bin/hobot-log-start klogd
    root        1546    1538  0 11:16 ?        00:00:00 hsm_log -f /log/hsm/message -r 1024 -n 200
    root        1547    1531  0 11:16 ?        00:00:00 optee_log -f /log/optee/message -r 1024 -n 200
    ```

    -   kernel: rsyslog

        -   Retrieves messages recorded by the kernel and transfers the message data to files

    -   usr: ALOG (libalog.so) and logcat

        -   Writes log information to the log buffer through the ALOG pr_* interfaces; logcat retrieves log information from the log buffer and writes it to files

    -   remoteproc_log: hrut_remoteproc_log, hsm_log, and optee_log processes

        -   Retrieves log information from MCU, DSP, BL31, BPU, HSM, and OPTEE through remoteproc nodes and writes it to files

    -   Log management: hobot-log and hobot-log-rename.py

        -   Log recording: records reset, pstore, and U-Boot log information

        -   Log management: every 10 minutes, transfers raw log files into fixed-format files, manages the storage space of each partition directory, and deletes older files when the fixed capacity is exceeded

2.  Startup sequence
    -   The hobot-log-daemon.service starts automatically at boot, launches the hobot-log daemon process, which in turn starts the related log services and manages logs. The main flow is as follows:

        ```text
        |- /usr/bin/hobot-log
              |- calculate_rotate_num(shell function)                # Generate rotate parameters and /tmp/hb_log.conf
              |- make_log_dir(shell function)                        # Create log and stackdump directories
              |- record_reset_count(shell function)                  # Record/increment the reboot count
              |- system_config(shell function)                       # Configure core_pattern for coredump
              |- create_log_rename_config(shell function)            # Generate /log/hb_log_rename.conf
              |- record_reset_reason(shell function)                 # Record the reboot reason of this boot (only on first boot)
              |- message_rotate_and_add_resetcount(shell function)   # Rotate message and write resetcount
              |- wait_for_timesync(shell function)                   # Wait for time sync to ensure accurate log timestamps
              |- update_time_resetreason(shell function)             # Backfill the current time in reset_reason.txt
              |- set_pstore(shell function)                          # Archive pstore logs from abnormal reboots
              |- set_mrdump(shell function)                          # Archive MCU ramdump on mpanic
              |- set_uboot(shell function)                           # Archive U-Boot logs
              |- systemd_journal_config(shell function)              # Configure the journal directory and flush
              |- systemd-notify --ready                              # Notify the systemd daemon that it is ready
              |- Start log recording processes for each module (handled by hobot-log-*.service)
              |- hobot-log-rename.py script handles log renaming, archiving, and space management
              (The daemon enters a maintenance loop, cleaning up coredump/stackdump every 600s)
        ```

### Log Management Methods

Log file generation and directory space management are mainly handled by hobot-log and hobot-log-rename.py.

1.  Log management
    -   Capacity control:
        -   The hobot-log script configures log file size and count limits for each module. These limits are passed as arguments to each module log process. For the log file limits of each module, see: [Log Partitions](#log-partitions)
        -   Each module process manages its own log file size and count limits. When the limits are exceeded, the oldest files are deleted
    -   Log file renaming and archiving:
        -   At startup, U-Boot and pstore logs are transferred with the following naming formats:
            -   `SuperSoC_Uboot-<count>-<time>.Log`: at system startup, transfers the U-Boot log to the archive directory of U-Boot
            -   `SuperSoC_Pstore-<count>-<time>` (folder): at system startup, if it detects that the previous boot was abnormal, creates a folder in this format and records the corresponding abnormal log information in it
        -   At runtime, log files are renamed and archived by the hobot-log-rename.py process. Every 10 minutes, `message.*` files in each module directory are renamed and archived to the archive directory of that module, and old files in the archive directory are deleted according to capacity control
            -   This process is started by the hobot-log-rename.service service and manages each module according to the configuration file `/log/hb_log_rename.conf` generated by hobot-log
            -   If you do not want log files to be renamed during runtime, disable auto-start of this service by modifying `source/hobot-configs/debian/DEBIAN/postinst`
            -   After disabling it, if you still want to rename and archive the current log files, you can manually run: `python3 /usr/bin/hobot-log-rename.py /log -m manual`
            -   The log file renaming format is as follows:
                -   Example: SuperSoC_Usr-0003-2025_05_06_08_01_00.Log
                -   Naming description: [board]_[module]-[count]-[time].Log
                    -   board: SuperSoC
                    -   module: Usr, U-Boot, Pstore, etc., with the first letter capitalized
                    -   count: 4-digit number from 0000 to 9999; in the example, it represents the 3rd reboot
                    -   time: such as 2025_05_06_08_01_00
                    -   inode: normally absent; only when multiple files are transferred within the same second and their target file names collide after archiving, `-<inode>` is appended to the earlier file for distinction, for example SuperSoC_Usr-0003-2025_05_06_08_01_00-131599.Log

    -   Kernel logs are managed by the Ubuntu built-in rsyslog service, so kernel log management is described separately here.
        -   Capacity control:
            -   The size of an individual kern.log is not limited
            -   Logs are rotated once a week
            -   The system retains at most 4 historical log files
        -   Log archiving:
            -   When log rotation occurs, the current log file is renamed and archived by number. Archiving principle: when kern.log reaches the rotation period, logrotate renames kern.log to kern.log.1, creates a new kern.log, and rsyslog continues writing logs. When the maximum count is exceeded, the oldest log file is deleted
            -   To reduce disk usage, the system compresses historical logs. Compression strategy: the most recently rotated log is compressed one rotation later
        -   Parameter configuration:
            -   If you do not want to use Ubuntu's default configuration parameters for the log management policy, you can modify the configuration in the `/etc/logrotate.d/rsyslog` file.
            ```text
            {
                rotate 4  //Maximum number of historical log files to retain
                weekly      //Rotation period
                missingok   //If a log is missing, do not error; continue with the next log
                notifempty  //Do not rotate if the current log is empty
                compress    //Compress with gzip
                delaycompress   //When used with compress, rotated log files are compressed on the next rotation
                sharedscripts
                postrotate
                        /usr/lib/rsyslog/rsyslog-rotate
                endscript
            }
            ```

2.  Customizing the log system
    -   Modifying log size and count
        -   Log size is modified in hobot-log by changing the definitions of the `ROTATESIZE` and `ROTATESIZE_REMOTE` variables; the unit is KB
        -   Log count is modified in hobot-log by changing the definitions of the `ROTATEGENS_USR、ROTATEGENS_REMOTE、UBOOT_LOGMAX、PSTORE_LOGMAX` variables, which correspond to the log count limits of usr, remoteproc_log, U-Boot, and pstore respectively. The current values are 200, 200, 100, and 100
        -   The systemd journal log size is configured through `SystemMaxUse` in `/etc/systemd/journald.conf` (commented out by default, using the systemd default: 10% of filesystem capacity, capped at 4G; 4G on both S600 and S100). Also note that the file size `SystemMaxFileSize` multiplied by the file count `SystemMaxFiles` must be greater than `SystemMaxUse`. After modification, run `systemctl restart systemd-journald` to take effect, then use `journalctl --vacuum-size=<大小>` to reclaim old logs
        -   By default, the journal is stored in `/var/log/journal` on rootfs, not in the `/log` partition. `*.journal~` files left by abnormal power loss will not be reclaimed automatically by journald and must be deleted manually
    -   Modifying log naming
        -   The current naming convention is `[board]_[module]-[count]-[time].Log` (when names collide, `-<inode>` is appended). Modify the prefix and suffix, that is `[board]_[module]` and `.Log`, in the hobot-log script. Modify `[count]` and `[time]` in the hobot-log-rename.py script, involving the `get_reset_count` and `get_file_time` functions
    -   Trimming log processes
        -   You can add or remove log processes by adding or removing systemd log services, implemented by modifying the `source/hobot-configs/debian/DEBIAN/postinst` file. Some log-related services are listed below:

            ```bash
            /etc/systemd/system/basic.target.wants/hobot-log-bl31.service
            /etc/systemd/system/basic.target.wants/hobot-log-bl31-timesync.service
            /etc/systemd/system/basic.target.wants/hobot-log-bpu0.service
            /etc/systemd/system/basic.target.wants/hobot-log-daemon.service
            /etc/systemd/system/basic.target.wants/hobot-log-dsp0.service
            /etc/systemd/system/basic.target.wants/hobot-log-hsm.service
            /etc/systemd/system/basic.target.wants/hobot-log-logcat.service
            /etc/systemd/system/basic.target.wants/hobot-log-mcu.service
            /etc/systemd/system/basic.target.wants/hobot-log-optee.service
            ```

        -   Using hobot-log-logcat.service as an example, this describes how to control log service start/stop on the device:

            ```bash
            # Enable service auto-start at boot
            systemctl enable hobot-log-logcat.service
            # Disable service auto-start at boot
            systemctl disable hobot-log-logcat.service
            # View service status
            systemctl status hobot-log-logcat.service
            # Start service
            systemctl start hobot-log-logcat.service
            # Stop service
            systemctl stop hobot-log-logcat.service
            ```
3.  Log time
    -   hobot-log provides the ability to wait for time synchronization to complete, ensuring accurate timestamps in logs. This feature can be configured through the two variables `YEAR_LIMIT` and `WAIT_FOR_TIMESYNC_TIMEOUT`, which set the threshold for successful time synchronization and the timeout respectively. Note that the default time of a Debian system is the release time of its Debian version. Therefore, whenever the Debian version is updated, the value of `YEAR_LIMIT` should be modified accordingly so that it is greater than that version's release time. Normally, configuring it to the latest date is sufficient.

### hrut_log_utils Tool

`hrut_log_utils` is the underlying tool for log rotation and space cleanup. The capacity control of `hobot-log` and `hobot-log-rename.py` is ultimately executed through it. Common subcommands:

| Subcommand | Usage | Description |
|--------|------|------|
| `rotate` | `hrut_log_utils rotate <log_dir> <num_files>` | Rotates message files in the directory by file count |
| `add_resetcount` | `hrut_log_utils add_resetcount <log_dir> <reset_count>` | Writes a `resetcount:` marker at the end of the log file for parsing the reboot count during archiving |
| `del_by_cnt` | `hrut_log_utils del_by_cnt <log_dir> <max_files>` | Deletes the oldest files when the number of files in the directory exceeds the limit |
| `del_by_cnt_keyword` | `hrut_log_utils del_by_cnt_keyword <log_dir> <keyword> <max_files>` | Limits the number of files grouped by keyword, for example `vdsp0`/`vdsp1` in coredump are each limited to 20 |
| `del_by_size` | `hrut_log_utils del_by_size <log_dir> <max_size(KB)>` | Deletes the oldest files when the total directory size exceeds the limit, for example the coredump directory is limited to 2G |

Example:

```bash
# Run without arguments to view usage
hrut_log_utils

# Limit the /log/coredump directory to 2G (2097152 KB)
hrut_log_utils del_by_size /log/coredump 2097152
```

## Recommended Log Interface Usage

Recommended interfaces differ by module; see the quick reference below:

| Module | Recommended Interface | Output Destination | See Also |
|------|----------|----------|------|
| Kernel (with device structure) | `dev_err` / `dev_warn` / `dev_info` / `dev_dbg` | `/var/log/kern.log`, `dmesg` | [Kernel](#kernel) |
| Kernel (without device structure) | `pr_err` / `pr_warn` / `pr_info` / `pr_debug` | Same as above | [Kernel](#kernel) |
| Application | libalog `pr_*` interfaces | `log_main` → `/log/usr` | [Applications](#applications) |
| MCU | `LogSync` / `LogNotice` / `LogAsync` | Serial port, `/proc/remoteproc_mcu*` → `/log/mcu*` | [MCU](#mcu) |
| DSP | `DSP_ERR` / `DSP_WARN` / `DSP_INFO` / `DSP_DBG` | `/log/dsp*` | [DSP](#dsp) |

### Kernel

1. Use `dev_*` when a device structure (`struct device`) is available, and `pr_*` when there is no device structure. Kernel log levels (smaller values are more severe) and corresponding interfaces are as follows:

| Level | Without device | With device | Description |
|------|-----------|-----------|------|
| 0 | `pr_emerg` | `dev_emerg` | System unusable |
| 1 | `pr_alert` | `dev_alert` | Action must be taken immediately |
| 2 | `pr_crit` | `dev_crit` | Critical error |
| 3 | `pr_err` | `dev_err` | Error |
| 4 | `pr_warn` | `dev_warn` | Warning |
| 5 | `pr_notice` | `dev_notice` | Normal but significant |
| 6 | `pr_info` | `dev_info` | Informational message |
| 7 | `pr_debug` | `dev_dbg` | Debug message, not output by default |

    Note: the kernel has no `pr_error`; use `pr_err` for the error level.

2. `pr_debug` and `dev_dbg` are not output by default and can be enabled dynamically through dynamic debug (example: enable all files under `drivers/mmc/host`, the `mmc_core` module, and the `mmc_detect_change` function):

    ```bash
    echo "file drivers/mmc/host/* +p" > /sys/kernel/debug/dynamic_debug/control
    echo "module mmc_core +p" > /sys/kernel/debug/dynamic_debug/control
    echo "func mmc_detect_change +p" > /sys/kernel/debug/dynamic_debug/control
    ```

3. For prints that may repeat very many times after an error, use rate-limiting interfaces:

    - `printk_once`: prints only once;
    - `printk_ratelimited`: limits by rate, by default at most 10 prints every 5 seconds.

4. Printing sensitive kernel addresses:

    - Use `%pK` instead of `%p`;
    - After configuring `/proc/sys/kernel/kptr_restrict` to 2, `%pK` prints all zeros;
    - Note that since kernel 4.15, `%p` outputs a hashed value by default; use `%pK` when a real address is needed with restrictions.

### Applications

Applications use libalog's `pr_*` interfaces for logging; `logcat` reads from the log buffer and writes to `/log/usr`.

1. The available interfaces from low to high level are `pr_verbose`, `pr_debug`, `pr_info`, `pr_warn`, `pr_err`, `pr_fatal`, as well as the corresponding `*_with_tag` versions `pr_verbose_with_tag`, `pr_debug_with_tag`, `pr_info_with_tag`, `pr_warn_with_tag`, `pr_err_with_tag`, `pr_fatal_with_tag`.

2. The module name (tag) can be specified in two ways. `logcat` supports filtering by tag (`logcat -s <tag>:<level>`):

    - Define the `LOG_TAG` macro: it can be passed through the Makefile (for example `DLOG_TAG=camera`), or defined at the beginning of the code with `#define LOG_TAG "..."`;
    - Use the `*_with_tag` interfaces: pass the tag as the first argument.

3. The log buffers are registered by the kernel ALOG driver; there are 4 in total:

| Buffer | Device Node | Size | Purpose |
|--------|----------|------|------|
| `log_main` | `/dev/log_main` | 2MB | Default buffer; recommended for unified use by business logs |
| `log_system` | `/dev/log_system` | 256KB | system |
| `log_radio` | `/dev/log_radio` | 256KB | Communication-related tags |
| `log_events` | `/dev/log_events` | 256KB | events |

    When `LOG_TAG` is `HTC_RIL`, `RIL`, `IMS`, `AT`, `GSM`, `STK`, `CDMA`, `PHONE`, or `SMS`, logs are written to `log_radio`; other tags are written to `log_main`.

    Without `-b`, `logcat` reads only `log_main`; reading other buffers requires passing the full node name (for example `logcat -b log_radio -g`). For details, see [logcat Usage](#logcat-usage).

4. Code example:

    ```c
    //gcc logtest.c -o logtest -L . -lalog -I /usr/hobot/include/
    #define LOG_TAG "alog_test"
    #include <stdio.h>
    #include <logging.h>

    int main(int argc, char **argv)
    {
        pr_verbose("*ALOG test start*\n");
        pr_debug("********1********\n");
        pr_info("********2********\n");
        pr_warn("********3********\n");
        pr_err("********4********\n");
        pr_verbose("*ALOG test end***\n");
        return 0;
    }
    ```

    Test results (levels are displayed as `V/D/I/W/E/F` in `logcat`):

    ```bash
    root@ubuntu:/# ./logtest

    # No filter
    root@ubuntu:/# logcat
    logcat test start !!!
    --------- beginning of /dev/log_main
    V/alog_test(21590): *ALOG test start*
    D/alog_test(21590): ********1********
    I/alog_test(21590): ********2********
    W/alog_test(21590): ********3********
    E/alog_test(21590): ********4********
    V/tag     (21590): ********1********
    D/tag     (21590): ********1********
    I/tag     (21590): ********2********
    W/tag     (21590): ********3********
    E/tag     (21590): ********4********
    F/tag     (21590): ********1********
    V/alog_test(21590): *ALOG test end***

    # Filter -s *:F
    root@ubuntu:/# logcat -s *:F
    logcat test start !!!
    --------- beginning of /dev/log_main
    F/tag     (21590): ********1********

    # Filter -s *:E
    root@ubuntu:/# logcat -s *:E
    logcat test start !!!
    --------- beginning of /dev/log_main
    E/alog_test(21590): ********4********
    E/tag     (21590): ********4********
    F/tag     (21590): ********1********

    # Filter -s tag:E
    root@ubuntu:/# logcat -s tag:E
    logcat test start !!!
    --------- beginning of /dev/log_main
    E/tag     (21590): ********4********
    F/tag     (21590): ********1********
    ```

### MCU

`LogSync` / `LogNotice` / `LogAsync` are provided by `Service/Log`. They can output logs to the serial port or transfer them to Acore. The transfer nodes are `/proc/remoteproc_mcu0` and `/proc/remoteproc_mcu1`; Acore starts the `hrut_remoteproc_log` process to periodically read them and write to `/log/mcu*` message files. For file renaming, archiving, and capacity control, see [Log Management](#log-management).

| Interface | Printing Mode | Serial Output | Transfer to Acore |
|------|----------|----------|------------|
| `LogSync` | Synchronous | Enabled in debug builds; disabled in release builds | Yes |
| `LogNotice` | Synchronous | Enabled in both debug and release builds | Yes |
| `LogAsync` | Asynchronous | Same as `LogSync` | Yes |

**Interface Usage**

Add `Service/Log` to the build path and include the header file `Log.h` under `Service/Log/Common/inc/` in your code to call `LogSync`, `LogNotice`, and `LogAsync`.

The serial port and Acore paths are controlled by `LOG_SEND_TO_UART` and `LOG_SEND_TO_ACORE` in `Service/Log/Config/inc/Log_Cfg.h`:

```c
/* STD_ON for S100/S100P/S600/S300/S20 */
#define LOG_SEND_TO_ACORE  (STD_ON)

#if (defined MCU_RELEASE) && (!defined MCU1_ELF)
    /* MCU0 disables the serial path in release images; use LogNotice to temporarily enable serial printing for essential information */
    #define LOG_SEND_TO_UART   (STD_OFF)
#else
    /* In other cases (including the MCU1 release ELF), the serial path is always enabled */
    #define LOG_SEND_TO_UART   (STD_ON)
#endif
```

Note: the condition for disabling the serial port is `MCU_RELEASE && !MCU1_ELF`, meaning **MCU1 still outputs to the serial port in release builds**.

For MCU Log usage precautions, see: [Introduction to MCU Log](../11_mcu_development/01_basic_information.md#introduction-to-mcu-log).

### DSP

The `DSP_ERR`, `DSP_WARN`, `DSP_INFO`, and `DSP_DBG` interfaces are recommended (provided by the DSP-side SDK; see the corresponding header file for interface definitions).

## Log Usage Notes

### Log Debugging Notes

1.  During debugging, large volumes of logs can be saved separately to prevent loss and facilitate viewing
    -   Kernel logs: `dmesg -w > /userdata/dmesg.log &`
    -   ALOG logs: `logcat -v time -f /userdata/logcat.log &`
2.  Producing more logs than the rotation count within each transfer cycle (10min) causes log loss
    -   First, output only necessary logs
    -   If a large volume of logs is output, consider the required size when setting the rotation count
3.  Do not view logs in real time in the serial port window. Logs may be lost because slow output causes overwriting. If necessary, it is recommended to view logs in real time in an SSH window.
    -   For example, if you use logcat to view output in real time on the serial port and the kernel outputs "logcat lost message", logs have been lost.

<DocScope products="RDK S100">
4.  S100 logs are written to the storage device for storage. Considering the limited lifespan of storage devices and the impact of large log volumes on IO/CPU performance, only necessary logs should be output; official releases should not output large volumes of debug logs.
    -   For example, when the S100 storage device is eMMC (64GB, MLC, 3000 erase cycles), writing 10MB of logs per minute consumes 27% of its lifespan over ten years of continuous operation; considering write amplification, it consumes more.
</DocScope>
<DocScope products="RDK S600">
4.  S600 logs are written to the storage device for storage. Considering the limited lifespan of storage devices and the impact of large log volumes on IO/CPU performance, only necessary logs should be output; official releases should not output large volumes of debug logs.
    -   For example, when the S600 storage device is UFS 3.1 (64GB or 256GB), writing 10MB of logs per minute also consumes a certain amount of storage lifespan over ten years of continuous operation; considering write amplification, it consumes more.
</DocScope>

:::warning
Logs are continuously written to the storage device. Large volumes of debug logs over a long time consume storage lifespan and affect IO/CPU performance; official releases should output only necessary logs. When troubleshooting, it is recommended to copy out the on-site logs first and then clean them, to avoid deletion by the rotation policy.
:::

### logcat Usage

1.  logcat command format

| # | Parameter | Description |
|---|---|---|
| 1 | `-b <buffer>` | Load the specified log buffer. On this platform, pass the full node name `log_main`, `log_system`, `log_radio`, or `log_events`; without this parameter, `log_main` is read by default |
| 2 | `-c` | Clear all logs in the buffer and exit (after clearing, you can use `-g` to view the buffer) |
| 3 | `-d` | Dump the buffer's logs to the screen and exit |
| 4 | `-f <filename>` | Output logs to the specified file `<filename>`; default is standard output (stdout) |
| 5 | `-g` | Print the size of the log buffer and exit |
| 6 | `-n <count>` | Set the maximum number of logs `<count>`; default is 4; must be used with the `-r` option |
| 7 | `-r <kbytes>` | Rotate the log file every `<kbytes>` output; default is 16; must be used with the `-f` option |
| 8 | `-s` | Set filter |
| 9 | `-v <format>` | Set the output format of log messages; default is brief format |

:::info
The help text of `logcat -h` lists `main`/`system`/`radio`/`events`, but this platform's implementation concatenates it into a `/dev/<buffer>` path, so short names report `Unable to open log device`; use the full node names `log_main`, `log_system`, `log_radio`, `log_events`. `log_main` is 2MB, and the other 3 are 256KB each; without `-b`, `log_main` is read by default.
:::

```bash
# View main buffer size
logcat -g

# View radio/system/events buffers (note: full node names are required)
logcat -b log_radio -g
logcat -b log_system -g
logcat -b log_events -g
```

## Log debug

### How to Preserve Valid Logs During a System Crash

1.  When a system panic crash occurs, the pstore mechanism can store the kernel log information from the panic in the pstore directory, but BL31 and MCU panic information cannot be saved; please note this.

### How to Effectively Retrieve Logs at the Time of an Issue

1.  The naming fields of files in the Log partition include the last modification time of the corresponding log file; you can search the files for logs at the time of the issue.

## FAQ

### Serial Real-Time Log Viewing Drops Logs

**Cause**: serial output is slow, and when the real-time log volume is too large, printed logs are overwritten; the kernel reports `logcat lost message`.

**Solution**: view logs in an SSH window instead; or output only necessary logs and appropriately increase the rotation count.

### Logs Consume Excessive Storage Life

**Cause**: large volumes of debug logs are continuously written to the storage device (such as eMMC / UFS), and write amplification consumes storage lifespan.

**Solution**: official releases should output only necessary logs, not large volumes of debug logs; trim log services and log levels as needed.

### Journal Log Size Does Not Match Expectations

**Cause**: `JOURNAL_SIZE=102400` (100MB) in `hobot-log` is only used to estimate log partition usage and is not passed to `systemd-journald`; the journal actually uses systemd's default upper limit (10% of filesystem capacity, capped at 4G) and is stored in `/var/log/journal` on rootfs, occupying rootfs rather than the `/log` partition.

**Solution**: set `SystemMaxUse` in `/etc/systemd/journald.conf` or a drop-in under `/etc/systemd/journald.conf.d/`, run `systemctl restart systemd-journald`, then reclaim with `journalctl --vacuum-size=<大小>`; after confirming they are no longer needed, manually delete `/var/log/journal/<machine-id>/*.journal~`.

### Partial Module Logs Missing During a Crash

**Cause**: the pstore mechanism can only save kernel logs from a panic; BL31 and MCU panic information cannot be saved.

**Solution**: when troubleshooting a crash, rely on the pstore kernel logs; retain MCU/BL31-side information at runtime via the serial port or by transferring to Acore.
