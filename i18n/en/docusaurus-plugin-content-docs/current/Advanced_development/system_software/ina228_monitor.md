---
sidebar_position: 15
title: "INA228 Current/Voltage Monitoring"
sidebar_versions: ">= 5.3.0"
description: "Collect voltage and current of the board's main and mcu power rails: one-click collection on the Acore side with xlsx export, and collection through the MCU serial port in light sleep"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# INA228 Current/Voltage Monitoring

## Overview

The development board has two onboard INA228 current/voltage monitors. They respectively collect the voltage and current of the main and mcu power rails. MCU1 handles sampling and writes the results to shared memory. The kernel driver on the Acore side reads the shared memory and exposes sysfs nodes and a `/proc/ina228` data stream. The preinstalled tool `hobot-ina228` builds on this to provide one-click collection, real-time display, and xlsx export.

After the Acore enters light sleep, it stops working. At this time, you can run the `ina228` command on the MCU debug serial port. MCU1 continues sampling and printing results, which is used to measure sleep current.

- **Purpose**: Board-level voltage and current collection tool, for power assessment and sleep current measurement.
- **Intended audience**: Users who need to measure board voltage, current, or power consumption. Acore-side collection uses the preinstalled tool and is Mode 1 direct use. Light sleep collection requires operating the MCU debug serial port and is suitable for Mode 3 deep customization developers.
- **Prerequisites**:
  - RDK OS V5.3.0 or later flashed, and logged in to the board as root.
  - The kernel has the INA228 driver enabled, and the MCU1 firmware contains the INA228 sampling service. The driver must be enabled manually; see [Kernel Driver Configuration](#kernel-driver-configuration). For how to check, see [Check the Runtime Environment](#check-the-runtime-environment).
  - Light sleep collection requires the ability to log in to the MCU debug serial port.
- **Relationship with other modules**: For configuring, entering, and waking from sleep modes, see [Low Power Mode Debugging Guide](./driver_lowpower.md). For the MCU debug serial port, see [UART Usage Guide](../mcu_development/mcu_uart.md). For compiling and loading MCU1 firmware, see [MCU Quick Start Guide](../mcu_development/basic_information.md#start_mcu1).

## How It Works

### Collection Chain

```mermaid
flowchart LR
    S1["INA228<br/>main channel"] -->|I2C| M["MCU1 sampling task"]
    S2["INA228<br/>mcu channel"] -->|I2C| M
    M -->|write| R[("Shared memory<br/>ring buffer")]
    R -->|read| D["Kernel driver<br/>hobot_ina228"]
    D --> F["/proc/ina228<br/>data stream"]
    D --> Y["sysfs node<br/>control and real-time values"]
    F --> T["hobot-ina228<br/>collection tool"]
    Y --> T
    T --> X[xlsx file]
    M -->|"during light sleep"| P["MCU debug UART<br/>ina228 command output"]
```

INA228 is on the I2C bus of MCU1. MCU1 reads the monitors at the configured sampling period and writes the results to a ring buffer in shared memory. The kernel driver `hobot_ina228` only accesses shared memory and does not access the devices directly. Start, stop, and sample rate settings on the Acore side are also passed to MCU1 through shared memory.

The ring buffer can hold 72 samples. During sampling, it must be read continuously; otherwise old samples are overwritten by new ones. Based on the nominal period, filling the buffer takes 144 ms in 2 ms mode, 720 ms in 10 ms mode, and 7.2 s in 100 ms mode. `hobot-ina228` automatically reads the data stream during collection.

### Monitoring Channels

| Channel | Monitored Power Rail | Measurements | Unit |
|---|---|---|---|
| `main` | main power rail | Voltage, current | mV, mA |
| `mcu` | mcu power rail | Voltage, current | mV, mA |

<DocScope products="RDK S100">

S100 has two INA228 devices, monitoring the DC input and the MCU 5V power rail respectively. The corresponding shunt resistors are 10mΩ and 10mΩ. There is another INA228 on the board that monitors the Main 5V power rail, with a 2mΩ shunt resistor. The three devices are on the same I2C bus.

</DocScope>

<DocScope products="RDK S600">

The two INA228 devices on S600 are on the MCU1 I2C11 bus.

</DocScope>

Current is derived from the voltage drop across the shunt resistor, and the conversion result is tied to the shunt resistor value. If the actual shunt resistor value on the board does not match the firmware calibration, the current reading deviates proportionally.

<DocScope products="RDK S600">

On the S600 development board, the main rail shunt resistor is 2mΩ and the mcu rail shunt resistor is 100mΩ. The resistance values assumed during firmware calibration and the corresponding ranges are shown in the following table.

| Collection Entry | main Rail Range | main Rail Shunt Resistor | mcu Rail Shunt Resistor |
|---|---|---|---|
| Acore side (`hobot-ina228`, sysfs) | ±25A | 2mΩ | 100mΩ |
| MCU debug serial port `ina228 start` | ±409.6mA | 100mΩ (hardware modification required) | 100mΩ |

:::warning Caution
`ina228 start` on the MCU debug serial port converts main rail current based on 100mΩ. On boards whose main rail shunt resistor is 2mΩ, running this command makes the current reading about 50 times too small. Before using this entry, you must change the main rail shunt resistor to 100mΩ.
:::

</DocScope>

### Sample Rate Levels

| Level | Sampling Period | ADC Single Conversion Time | Applicable Scenario |
|---|---|---|---|
| fast | 2ms | 50µs | Observe transients and ripple |
| norm (default) | 10ms | 280µs | Measure average power consumption |
| slow | 100ms | 1052µs | Measure average power consumption; most stable data |

The average count is 1 for all three levels; the only difference is the conversion time. The longer the conversion time, the lower the equivalent low-pass cutoff frequency and the more stable the reading. The sampling periods in the table are nominal values. The actual period also includes the I2C read time and is slightly greater than the nominal value.

### Acore-Side Interface

After the kernel driver is loaded, it provides the following nodes under `/sys/bus/platform/devices/soc:ina228_shm/`.

| Node | Permission | Description |
|---|---|---|
| `start` | Write-only | Write a level name (`fast`, `norm`, `slow`) to start sampling |
| `stop` | Write-only | Write any value to stop sampling |
| `enable` | Read/write | Write `1` to start sampling at the default level, or `0` to stop sampling. Reading `1` means sampling is in progress |
| `rate` | Read/write | Write a level name while sampling is running to switch the sampling level |
| `status` | Read-only | Displays the shared memory status |
| `main_voltage`, `main_current` | Read-only | Latest main rail voltage (mV) and current (mA) |
| `mcu_voltage`, `mcu_current` | Read-only | Latest mcu rail voltage (mV) and current (mA) |

When sampling has not started, the four real-time value nodes read `N/A`. The `status` node reads `shm not ready (MCU not inited)` when the MCU1 firmware is not ready; once ready, each line has the following format.

```text
magic=0x31414e49 ver=1 cap=72 w=<n> r=<n> seq=<n> status=0x<n> drop=<n> cmd=<n>
```

Bit 0 of the `status` field being 1 indicates that sampling is in progress; bit 8 being 1 indicates that the buffer has been overwritten. A non-zero `cmd` field indicates that a control command is waiting for MCU1 to process. If the field stays non-zero after writing a control command, MCU1 has not processed that command.

`/proc/ina228` is the sampling data stream. Each read returns all unread samples in the buffer, one per line, with no header. Each line has five columns, as described in the following table.

| Column | Meaning | Unit |
|---|---|---|
| 1 | Sampling timestamp, milliseconds since MCU1 started | ms |
| 2 | main rail voltage | mV |
| 3 | main rail current | mA |
| 4 | mcu rail voltage | mV |
| 5 | mcu rail current | mA |

Reading `/proc/ina228` consumes samples, and only one reader is allowed at a time. `hobot-ina228` automatically reads this data stream during collection; do not read it manually at that time.

## Collection on the Acore Side

When the Acore is running, use the preinstalled tool `hobot-ina228` directly for collection. Run the following commands on the board as root.

### Check the Runtime Environment

Before collecting, confirm that the driver and MCU1 firmware are ready.

```bash
lsmod | grep hobot_ina228
cat /sys/bus/platform/devices/soc:ina228_shm/status
```

If the first command outputs a line starting with `hobot_ina228`, the driver is loaded. If the second command outputs a status line starting with `magic=0x31414e49`, the MCU1 firmware is ready. If either condition is not met, refer to [FAQ](#faq) for troubleshooting.

### One-Click Collection and xlsx Export

Run the following command; collection stops automatically after 10 seconds and an xlsx file is generated.

```bash
hobot-ina228 10
```

When collection ends, it outputs `OK: <样本数> samples` and `XLSX: <文件路径>`, indicating success. The second parameter specifies the sampling period in ms; valid values are `2`, `10`, or `100`, with a default of `10`. The following command collects for 10 seconds at a 2 ms period.

```bash
hobot-ina228 10 2
```

### Step-by-Step Collection

When you need to view data while collecting, use `start` to start sampling and `stop` to finish and export. During sampling, data is saved in real time to the `/userdata/logs/` directory.

```text
root@drobot:~# hobot-ina228 start
MCU: start via sysfs rate=10ms
live save: /userdata/logs/ina228_20260606_062103.csv

root@drobot:~# hobot-ina228 stop
MCU: stop via sysfs
OK: 194 samples
XLSX: /userdata/logs/ina228_20260606_062103.xlsx
```

### View Collected Data in Real Time

`watch` only reads the real-time value nodes and does not start sampling. Run `hobot-ina228 start` first, then run `hobot-ina228 watch` in another terminal.

```text
root@drobot:~# hobot-ina228 start
MCU: start via sysfs rate=10ms
live save: /userdata/logs/ina228_20260606_062242.csv

root@drobot:~# hobot-ina228 watch
INA228 live values (Ctrl+C to stop), poll interval 0.1s
time                    main_V(mV)   main_I(mA)   mcu_V(mV)    mcu_I(mA)
2026-06-06 06:22:47.637 23921        1257         23933        164
2026-06-06 06:22:47.743 23920        1203         23936        160
2026-06-06 06:22:47.850 23919        1188         23926        163
```

The `watch` parameter is the refresh interval in seconds, default 0.1. Pressing Ctrl+C only ends the `watch` display; sampling continues. After measurement, run `hobot-ina228 stop` to stop sampling and generate the xlsx file.

### Collecting Through sysfs

When collection needs to be integrated into a script, you can operate the sysfs nodes and `/proc/ina228` directly.

```bash
cd /sys/bus/platform/devices/soc:ina228_shm
echo norm > start
cat main_voltage main_current mcu_voltage mcu_current
cat /proc/ina228
echo 1 > stop
```

The four real-time value nodes output main rail voltage, main rail current, mcu rail voltage, and mcu rail current in that order. Each execution of `cat /proc/ina228` outputs all samples since the previous read.

## Collection in light sleep

After the Acore enters light sleep, `hobot-ina228` and the sysfs interfaces are no longer available. MCU1 samples independently and prints the results to the MCU debug serial port. The data is only printed, not saved; record the log with a serial terminal.

:::note Caution
Sleep collection only supports light sleep. The system default sleep mode is deep sleep, in which collection is not possible.
:::

### Switch Sleep Mode

On the board, switch the sleep mode to light sleep and confirm that the switch succeeded.

```bash
echo light > /sys/devices/platform/suspend-mode/suspend_mode/suspend_mode
cat /sys/devices/platform/suspend-mode/suspend_mode/current_suspend_mode
```

```text
light
```

### Enter Sleep and Start Collection

Before sleeping, stop upper-layer services that occupy resources; otherwise, the system may fail to sleep or wake normally. For methods, see [Low Power Mode Debugging Guide](./driver_lowpower.md#sleepwakeup-callback).

First let the Acore enter sleep, then log in to the MCU1 serial shell and run the following command.

```bash
systemctl suspend
```

```text
ina228 start 10
```

The parameter of `ina228 start` is the sampling period in ms; valid values are `2`, `10`, or `100`, with a default of `10`. Other values are treated as `10`.

After startup, the serial port periodically outputs data lines. Each line has a log prefix in the format `[秒.微秒 核号]`; only the content after the prefix is listed below.

```text
t_ms=<timestamp> main_mV=<voltage> main_mA=<current> mcu_mV=<voltage> mcu_mA=<current>
```

`t_ms` is the sampling timestamp, indicating milliseconds since MCU1 started. `main_mV` and `main_mA` are the main rail voltage and current. `mcu_mV` and `mcu_mA` are the mcu rail voltage and current. Voltage is in mV and current is in mA. Other main serial output is shown in the following table.

| Serial Output | Meaning |
|---|---|
| `ina228: start rate=<n>ms` | Sampling has started |
| `ina228: sample fail, keep running` | This read failed; sampling continues |
| `ina228: sample_end samples=<n> ...` | Sampling has stopped, with the number of samples from this run |

<DocScope products="RDK S600">

| Serial Output | Meaning |
|---|---|
| `ina228: main range -> sleep/ADCRANGE1 (...)` | main rail has switched to the sleep range |
| `ina228: already running in <sleep\|normal> range, stop first to switch` | Sampling is already running in another range; run `ina228 stop` first |

</DocScope>

### Stop Collection and Wake Up

After measurement, stop collection first, then wake the Acore. Run `ina228 stop` in the MCU1 serial shell.

```text
ina228 stop
```

The wake-up command `wakefromll` is provided by MCU0; for how to run it, see [Low Power Mode Debugging Guide](./driver_lowpower.md#wake-up).

## Configuration and Tools

### hobot-ina228 Commands

| Command | Description |
|---|---|
| `hobot-ina228 <秒> [2\|10\|100ms]` | Collect for the specified number of seconds, then stop automatically and generate an xlsx file |
| `hobot-ina228 start [2\|10\|100ms]` | Start sampling and save data in real time in the background |
| `hobot-ina228 stop` | Stop sampling and generate an xlsx file |
| `hobot-ina228 watch [间隔秒]` | Repeatedly display the four real-time values; default interval 0.1 seconds |

The sampling period parameter is in ms and accepts only `2`, `10`, or `100`, default `10`. Running `hobot-ina228` without parameters only prints usage and does not start collection.

### Output Files

Collection results are saved in the `/userdata/logs/` directory with the file name `ina228_<日期>_<时间>.xlsx`. The save directory can be changed with the environment variable `INA228_CSV_DIR`. The xlsx file has only one sheet named `ina228`; the columns are as follows.

| Column Name | Meaning | Unit |
|---|---|---|
| `timestamp_ms` | Sampling timestamp, milliseconds since MCU1 started | ms |
| `main_V_mV` | main rail voltage | mV |
| `main_I_mA` | main rail current | mA |
| `mcu_V_mV` | mcu rail voltage | mV |
| `mcu_I_mA` | mcu rail current | mA |

The tool first writes data to a CSV file in real time, then converts it to an xlsx file at the end and deletes the CSV file. If a CSV file already exists, it can be converted with `hobot-ina228-csv-to-xlsx.py`. The script depends only on the Python standard library. When the output file name is omitted, the output file is in the same directory as the input file with the same base name and the `.xlsx` extension.

```bash
hobot-ina228-csv-to-xlsx.py input.csv output.xlsx
```

### Kernel Driver Configuration

The INA228 driver is released as the kernel module `hobot_ina228` and requires the kernel configuration option `CONFIG_HOBOT_INA228=m`. This option is not enabled by default and must be enabled manually before use.

Add the following line to the SDK's default kernel configuration `source/hobot-drivers/configs/drobot_<soc>_defconfig`, then rebuild the kernel and flash it.

```text
CONFIG_HOBOT_INA228=m
```

For how to modify kernel configurations, see [Configuring U-Boot and Kernel Options](../driver_development/uboot_kernel_config.md). After the module is installed with the image, it is loaded automatically at boot through `/etc/modules`.

### Code Paths

| Module | Source Path |
|---|---|
| Kernel driver | `source/hobot-drivers/pwr_monitor/` |
| Collection tool | `source/hobot-utils/debian/usr/bin/hobot-ina228` |
| MCU1 sampling service | `Service/Board/Ina228/` |
| MCU1 serial commands | `Service/Cmd_Utility/ina228_cmd/` |

## Notes

- **Use the 10 ms or 100 ms level to measure average power consumption.** The 2 ms level has a conversion time of only 50 µs and can capture DC-DC burst ripple. Negative values and large fluctuations in readings are normal.
- **Sleep collection only supports light sleep.** Collection is not possible in deep sleep; confirm the sleep mode before measuring.
- **Sleep data is not written to disk.** Data printed on the MCU debug serial port must be recorded with a serial terminal and processed offline.
- **Ctrl+C does not stop MCU1 sampling.** Pressing Ctrl+C during one-click collection interrupts only the tool; MCU1 keeps sampling. Run `hobot-ina228 stop` afterward to stop sampling. Collected data remains in the CSV file, and an xlsx file is not generated automatically.

<DocScope products="RDK S600">

- **Do not use both collection entries at the same time.** Collection on the MCU debug serial port uses the sleep range, while collection on the Acore side uses the normal range. Stop the current collection before switching entries. Otherwise, MCU1 keeps the original range and main rail current readings are incorrect.

</DocScope>

## FAQ

### Collection Fails to Start with MCU firmware not ready

**Symptom**: Running `hobot-ina228` outputs `ERR: start failed — MCU firmware not ready? (SHM not initialized)`. Or the `status` node reads `shm not ready (MCU not inited)`.

**Cause**: The MCU1 firmware has not initialized shared memory. Common cases are that MCU1 has not started, or the MCU1 firmware does not include the INA228 sampling service.

**Solution**: Confirm that MCU1 has started. Also confirm that the MCU1 firmware is built from a code package that includes the INA228 sampling service. For how to compile and load MCU1 firmware, see [MCU Quick Start Guide](../mcu_development/basic_information.md#start_mcu1).

### sysfs Nodes Not Found, Reporting driver not loaded

**Symptom**: Running `hobot-ina228 watch` outputs `ERR: no ina228 value sysfs (driver not loaded?)`. `lsmod | grep hobot_ina228` produces no output, and `/proc/ina228` does not exist.

**Cause**: The kernel driver `hobot_ina228` is not loaded. The kernel configuration option `CONFIG_HOBOT_INA228` is not enabled by default; if it was not enabled when building the kernel, the image does not include the module.

**Solution**: Enable `CONFIG_HOBOT_INA228=m` as described in [Kernel Driver Configuration](#kernel-driver-configuration), then rebuild and install the kernel.

### watch Displays N/A

**Symptom**: All four value columns of `hobot-ina228 watch` display `N/A`.

**Cause**: Sampling has not started. `watch` only reads the real-time value nodes and does not start sampling.

**Solution**: Run `hobot-ina228 start` first, then run `hobot-ina228 watch`.

### Serial Port Continuously Prints sample fail During Sleep

**Symptom**: During light sleep collection, the MCU debug serial port continuously prints `ina228: sample fail, keep running`.

**Cause**: MCU1 cannot read the INA228 device. A common cause is that the INA228 is not powered during sleep.

**Solution**: After waking up, run `cat /sys/devices/platform/suspend-mode/suspend_mode/current_suspend_mode` to confirm the sleep mode. If the output is `deep`, set it again as described in [Switch Sleep Mode](#switch-sleep-mode). If it still occurs with output `light`, the INA228 power supply is shut off during sleep. In that case, check the sleep power sequencing of the MCU0 firmware.

### Occasional sample fail in 2 ms Mode

**Symptom**: During 2 ms mode collection, a small number of `ina228: sample fail, keep running` messages appear occasionally, followed by automatic recovery.

**Cause**: The 2 ms mode has the densest I2C transactions, and occasional read failures occur. The sampling task continues running after a failure.

**Solution**: The measured sample loss rate is about 0.017%, with little impact on statistical results. To avoid this when measuring power consumption, use the 10 ms or 100 ms level.

<DocScope products="RDK S600">

### main Rail Current Reading About 50 Times Too Small

**Symptom**: After running `ina228 start` on the MCU debug serial port, the main rail current is significantly smaller than expected.

**Cause**: `ina228 start` converts current based on a main rail shunt resistor of 100mΩ. On boards whose main rail shunt resistor is 2mΩ, the reading is about 50 times too small.

**Solution**: Sleep current measurement requires changing the main rail shunt resistor to 100mΩ first. On boards whose main rail shunt resistor is 2mΩ, use Acore-side collection.

</DocScope>

## Related Documents

- Prerequisite: [Low Power Mode Debugging Guide](./driver_lowpower.md)
- Related: [UART Usage Guide](../mcu_development/mcu_uart.md)
- Related: [MCU Quick Start Guide](../mcu_development/basic_information.md)
- Related: [Configuring U-Boot and Kernel Options](../driver_development/uboot_kernel_config.md)
- Board tools: `/usr/bin/hobot-ina228`, `/usr/bin/hobot-ina228-csv-to-xlsx.py`
