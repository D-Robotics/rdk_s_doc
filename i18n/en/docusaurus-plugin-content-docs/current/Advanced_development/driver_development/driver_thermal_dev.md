---
sidebar_position: 8
title: "Thermal System"
description: "Temperature sensor chain, thermal zone and trip point configuration, including cooling policies and frequency linkage"
---

# Thermal System

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

The Thermal system is based on the kernel Thermal framework. It reads temperature sensor data and, according to temperature policies, links CPU frequency, BPU frequency, and fan speed to prevent overheating throttling or shutdown.

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams). Suitable for BSP/driver engineers who adjust thermal policies and trip points, or troubleshoot heat dissipation and frequency throttling issues.

**Prerequisites**: RDK OS is flashed and you can log in to the board; you understand the basics of the Linux Thermal framework and CPU/BPU frequency management.

**Relationships with Other Modules**: This system is the low-level implementation of the "Thermal and CPU Frequency Management" configuration, and is linked with CPU frequency scaling (cpufreq).

### Temperature Chain

The hardware temperature source is the PVT (Process-Voltage-Temperature) monitor inside the SoC.

<DocScope products="RDK S100">

PVT monitors are exclusively accessed by the MCU (Safety Rcore). The MCU collects temperatures and reports them via SCMI (System Control and Management Interface):

```mermaid
flowchart LR
    PVT["PVT Monitor"] -->|"MCU only"| MCU["MCU (Safety Rcore)<br/>SCMI server"]
    MCU -->|"SCMI over IPC"| LINUX["Acore Linux<br/>scmi_sensors"]
    LINUX --> THERMAL["thermal framework"]
    THERMAL --> SYSFS["/sys/class/thermal"]
```

The kernel-side temperature sensor device is `scmi_sensors`. CPU frequency scaling also requests the MCU to perform adjustments via SCMI.

</DocScope>

<DocScope products="RDK S600">

Temperatures are read directly by the `hb_pvt` kernel driver:

```mermaid
flowchart LR
    PVT["PVT Monitor"] -->|"hb_pvt driver"| DRV["hb_pvt<br/>9 pvtc nodes"]
    DRV --> THERMAL["thermal framework"]
    THERMAL --> SYSFS["/sys/class/thermal"]
```

</DocScope>

### Hardware Resources

<DocScope products="RDK S100">

The S100 registers a total of 5 thermal zones (`thermal_zone0`~`thermal_zone4`):

| Monitored Domain | zone Type | Description |
|---|---|---|
| Common domain | `pvt_cmn_pvtc1_t1`, `pvt_cmn_pvtc1_t2` | Main domain temperature |
| MCU domain | `pvt_mcu_pvtc1_t1`, `pvt_mcu_pvtc1_t2` | MCU domain temperature |
| BPU domain | `pvt_bpu_pvtc1_t1` | BPU domain temperature |

</DocScope>
<DocScope products="RDK S600">

The S600 registers a total of 19 thermal zones (`thermal_zone0`~`thermal_zone18`):

| Monitored Domain | Count | zone Type | Corresponding PVT Node |
|---|---|---|---|
| Common domain | 7 | `pvt_cmn_pvtc1_t1` ~ `pvt_cmn_pvtc1_t7` | CMN0 |
| DDR domain | 4 | `pvt_ddr_pvtc1_t1` ~ `pvt_ddr_pvtc4_t1` | DDR0~DDR3 |
| BPU domain | 8 | `pvt_bpu_pvtc1_t1` ~ `pvt_bpu_pvtc4_t2` | BPU0~BPU3 |

</DocScope>

## Driver Code

<DocScope products="RDK S100">

On the S100, the PVT monitor is accessed by the MCU, and there is no corresponding PVT driver on the Linux kernel side. Temperatures are reported via SCMI and handled in the kernel by the SCMI sensor driver:

```bash
source/kernel/drivers/hwmon/scmi-hwmon.c    # SCMI sensor driver; implements both hwmon and thermal interfaces
```

The `scmi_sensors` node in the device tree (`source/hobot-drivers/kernel-dts/drobot-s100-scmi.dtsi`) is declared as a temperature sensor, and each thermal zone references it through `thermal-sensors = <&scmi_sensors ...>`.

The driver calls `devm_thermal_of_zone_register()` one by one for each temperature sensor reported by SCMI. If a sensor's ID is not referenced by any thermal zone, registration returns `-ENODEV`, and that sensor is skipped.

</DocScope>
<DocScope products="RDK S600">

The PVT temperature/voltage monitoring driver is located in the `hobot-drivers/pvt/` directory:

```bash
source/hobot-drivers/pvt/hb_pvt.c    # PVT temperature/voltage monitoring driver (module hb_pvt)
```

The driver implements both the hwmon interface and the thermal zone interface, registering temperature sensors with the kernel Thermal framework. In the device tree, the `pvt` node (`source/hobot-drivers/kernel-dts/drobot-s600-soc.dtsi`) declares `compatible = "snps,hb_pvt"`, with multiple `pvtc@` child nodes divided by domain. Each thermal zone references it through `thermal-sensors = <&pvt N>`.

</DocScope>

### Kernel Configuration

<DocScope products="RDK S100">

Configuration file path: `source/hobot-drivers/configs/drobot_s100_defconfig`

```bash
CONFIG_SENSORS_ARM_SCMI=y      # SCMI sensor driver (temperature source)
CONFIG_THERMAL=y               # Thermal framework
CONFIG_CPU_THERMAL=y           # CPU frequency scaling as cooling device
CONFIG_SENSORS_EMC2305=y       # Fan speed control
```

</DocScope>
<DocScope products="RDK S600">

Configuration file path: `source/hobot-drivers/configs/drobot_s600_defconfig`

```bash
CONFIG_HOBOT_PVT=m             # PVT driver (module)
CONFIG_HOBOT_PVT_DEBUG=y       # PVT debug information
CONFIG_THERMAL=y               # Thermal framework
CONFIG_CPU_THERMAL=y           # CPU frequency scaling as cooling device
CONFIG_SENSORS_EMC2305=y       # Fan speed control
```

</DocScope>

## Device Tree Configuration

### Temperature Sensor Nodes

<DocScope products="RDK S100">

Temperature sensors are provided by SCMI, and the node is defined in `source/hobot-drivers/kernel-dts/drobot-s100-scmi.dtsi`:

```dts
scmi_sensors: scmi_sensors@15 {
    reg = <0x15>;
    #thermal-sensor-cells = <1>;
};
```

Each thermal zone references it through `thermal-sensors = <&scmi_sensors <sensor_idx>>`, where `sensor_idx` is defined in `kernel-dts/include/drobot_s100_sensor.h`.

</DocScope>
<DocScope products="RDK S600">

PVT controller nodes are defined in `source/hobot-drivers/kernel-dts/drobot-s600-soc.dtsi`, with `pvtc@` child nodes divided by domain:

```dts
pvt: pvt {
    status = "okay";
    compatible = "snps,hb_pvt";
    #thermal-sensor-cells = <1>;
    sram = <0x0 0x0CDF0400 0x0 0x200>;

    pvtccmn0: pvtc@30490000 {
        status = "okay";
        pvtc_name = "CMN0";
        reg = <0x0 0x30490000 0x0 0x10000>;
        ts_num = <7>;         /* 7 temperature sensors */
        vm_num = <2>;         /* 2 voltage monitors */
    };

    pvtcddr0: pvtc@42C40000 {
        status = "okay";
        pvtc_name = "DDR0";
        ts_num = <1>;
    };
    /* DDR1~DDR3, BPU0~BPU3 likewise */
};
```

The sum of `ts_num` of all child nodes is the total number of thermal zones: `7 + 1×4 + 2×4 = 19`.

</DocScope>

### Thermal Zone and Trip Points

:::note
The meaning of the trip point `type` field: `active` triggers active cooling devices (such as fans), `passive` triggers passive cooling (such as frequency throttling), `hot` only reports to user space, and `critical` triggers system protection shutdown.
:::

<DocScope products="RDK S100">

Thermal zones are defined in `source/hobot-drivers/kernel-dts/drobot-s100-thermal.dtsi`. Taking `pvt_cmn_pvtc1_t1` as an example:

```dts
pvt_cmn_pvtc1_t1 {
    thermal-sensors = <&scmi_sensors SENSOR_IDX_PVT_CMN_PVTC1_T1_SENSOR>;
    polling-delay-passive = <5000>;
    polling-delay = <5000>;

    trips {
        trip-point0 {
            temperature = <120000>;
            hysteresis = <2000>;
            type = "critical";
        };
        fan_start: fan-start {
            temperature = <43000>;
            hysteresis = <2000>;
            type = "passive";
        };
        /* fan-alert, cpu-alert1 likewise */
    };
};
```

The board-level device tree `rdk-s100-v1-2.dts` attaches cooling devices to these trips under `&thermal_zones`:

```dts
&thermal_zones {
    pvt_cmn_pvtc1_t1 {
        cooling-maps {
            fan_map0: fan-map0 {
                trip = <&fan_start>;
                cooling-device = <&emc2301 2 5>;
            };
            cpu_map0: cpu-map0 {
                trip = <&cpu_alert1>;
                cooling-device = <&cpu0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>,
                                 /* cpu1~cpu5 likewise */;
            };
        };
    };
};
```

:::note
`drobot-s100-thermal.dtsi` defines 54 zones, but **only 5 of them define a `trips` child node**. In `thermal_of_zone_register()`, the kernel requires a zone to have `trips`; otherwise it returns `-EINVAL` and does not register it. Therefore, exactly these 5 are actually registered.
:::

</DocScope>
<DocScope products="RDK S600">

Thermal zones are defined in `source/hobot-drivers/kernel-dts/drobot-s600-thermal.dtsi`. Most zones define only `critical`:

```dts
pvt_cmn_pvtc1_t1 {
    thermal-sensors = <&pvt 0>;
    polling-delay-passive = <1000>;
    polling-delay = <5000>;

    trips {
        cpu_crit {
            temperature = <115000>;
            hysteresis = <3000>;
            type = "critical";
        };
    };
};
```

Trips with fan and frequency throttling control are defined on `pvt_cmn_pvtc1_t3` (CPU) and `pvt_bpu_pvtc3_t2` (BPU). These two zones each define 5 trip levels:

| Temperature | Type | Cooling Device |
|---|---|---|
| 45000 | `active` | `emc2301` fan (level 2-5) |
| 65000 | `active` | `emc2301` fan (level 6-10) |
| 95000 | `passive` | CPU / BPU frequency throttling |
| 110000 | `hot` | Report to user space |
| 115000 | `critical` | System protection shutdown |

The board-level device tree `rdk-s600-mcb.dtsi` attaches cooling devices to these two zones:

```dts
&thermal_zones {
    pvt_cmn_pvtc1_t3 {
        cooling-maps {
            cpu_fan_map0: cpu_fan_map0 {
                trip = <&cpu_fan_start>;
                cooling-device = <&emc2301 2 5>;
            };
            cpu_map0: cpu-map0 {
                trip = <&cpu_alert1>;
                cooling-device = <&cpu0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>,
                                 /* cpu2, cpu6, cpu10, cpu14 likewise */;
            };
        };
    };
    pvt_bpu_pvtc3_t2 {
        cooling-maps {
            bpu_map0: bpu-map {
                trip = <&bpu_alert1>;
                cooling-device = <&bpu0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>,
                                 /* bpu1~bpu3 likewise */;
            };
        };
    };
};
```

</DocScope>

## Usage

### Kernel Stage

After the temperature sensor driver registers with the kernel Thermal framework, the framework reads temperatures periodically according to the zone's `polling-delay` and triggers the corresponding cooling devices when a trip point is crossed.

<DocScope products="RDK S100">

The `scmi-hwmon` driver calls `devm_thermal_of_zone_register()` one by one for each temperature sensor reported by SCMI. If a sensor's ID is not referenced by any thermal zone, registration returns `-ENODEV`, and that sensor is skipped.

</DocScope>
<DocScope products="RDK S600">

The `hb_pvt` driver registers both the hwmon and thermal zone interfaces, reading the temperature of each domain according to `pvtc@` child nodes.

</DocScope>

### User-Space Usage

#### Temperature Query

Query temperature in real time on the board:

```bash
# View the temperature of all thermal zones (unit: millidegrees Celsius)
cat /sys/class/thermal/thermal_zone*/temp

# View the thermal zone types
cat /sys/class/thermal/thermal_zone*/type
```

<DocScope products="RDK S100">

```bash
root@ubuntu:~# for z in /sys/class/thermal/thermal_zone*; do
>   echo "$z  type=$(cat $z/type)  temp=$(cat $z/temp)"
> done
/sys/class/thermal/thermal_zone0  type=pvt_cmn_pvtc1_t1  temp=42875
/sys/class/thermal/thermal_zone1  type=pvt_cmn_pvtc1_t2  temp=43245
/sys/class/thermal/thermal_zone2  type=pvt_mcu_pvtc1_t1  temp=41405
/sys/class/thermal/thermal_zone3  type=pvt_mcu_pvtc1_t2  temp=39760
/sys/class/thermal/thermal_zone4  type=pvt_bpu_pvtc1_t1  temp=41595
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# for z in /sys/class/thermal/thermal_zone*; do
>   echo "$z  type=$(cat $z/type)  temp=$(cat $z/temp)"
> done
/sys/class/thermal/thermal_zone0  type=pvt_cmn_pvtc1_t1  temp=41301
/sys/class/thermal/thermal_zone1  type=pvt_cmn_pvtc1_t2  temp=41587
/sys/class/thermal/thermal_zone7  type=pvt_ddr_pvtc1_t1  temp=41097
/sys/class/thermal/thermal_zone10 type=pvt_ddr_pvtc4_t1  temp=41672
/sys/class/thermal/thermal_zone11 type=pvt_bpu_pvtc1_t1  temp=41156
/sys/class/thermal/thermal_zone18 type=pvt_bpu_pvtc4_t2  temp=40902
...
```

</DocScope>

#### Thermal Policy

All thermal zones use the default policy `step_wise` (stepwise frequency throttling).

```bash
# View the thermal zone policy
cat /sys/class/thermal/thermal_zone0/policy
# step_wise
```

View all trip points of a zone:

```bash
for t in /sys/class/thermal/thermal_zone0/trip_point_*; do
  echo "$t = $(cat $t)"
done
```

<DocScope products="RDK S100">

`thermal_zone0` defines 1 `critical` and 3 `passive` trips:

```bash
root@ubuntu:~# for t in /sys/class/thermal/thermal_zone0/trip_point_*; do
>   echo "$t = $(cat $t)"; done
/sys/class/thermal/thermal_zone0/trip_point_0_hyst = 2000
/sys/class/thermal/thermal_zone0/trip_point_0_temp = 120000
/sys/class/thermal/thermal_zone0/trip_point_0_type = critical
/sys/class/thermal/thermal_zone0/trip_point_1_hyst = 2000
/sys/class/thermal/thermal_zone0/trip_point_1_temp = 43000
/sys/class/thermal/thermal_zone0/trip_point_1_type = passive
/sys/class/thermal/thermal_zone0/trip_point_2_hyst = 2000
/sys/class/thermal/thermal_zone0/trip_point_2_temp = 65000
/sys/class/thermal/thermal_zone0/trip_point_2_type = passive
/sys/class/thermal/thermal_zone0/trip_point_3_hyst = 2000
/sys/class/thermal/thermal_zone0/trip_point_3_temp = 95000
/sys/class/thermal/thermal_zone0/trip_point_3_type = passive
```

Cooling devices attached to the trips of `thermal_zone0`:

| Temperature | Type | Cooling Device |
|---|---|---|
| 43000 | passive | `emc2301` fan (level 2-5) |
| 65000 | passive | `emc2301` fan (level 6-10) |
| 95000 | passive | CPU frequency throttling (cpu0~cpu5) |
| 120000 | critical | System protection shutdown |

In addition, `pvt_bpu_pvtc1_t1` triggers BPU frequency throttling at 95000 (bpu0~bpu1).

</DocScope>
<DocScope products="RDK S600">

`thermal_zone0` defines only 1 `critical` trip:

```bash
root@drobot:~# for t in /sys/class/thermal/thermal_zone0/trip_point_*; do
>   echo "$t = $(cat $t)"; done
/sys/class/thermal/thermal_zone0/trip_point_0_hyst = 3000
/sys/class/thermal/thermal_zone0/trip_point_0_temp = 115000
/sys/class/thermal/thermal_zone0/trip_point_0_type = critical
```

Trips with fan and frequency throttling control are defined on the two zones `pvt_cmn_pvtc1_t3` (CPU) and `pvt_bpu_pvtc3_t2` (BPU):

| Temperature | Type | Cooling Device |
|---|---|---|
| 45000 | active | `emc2301` fan |
| 65000 | active | `emc2301` fan |
| 95000 | passive | CPU / BPU frequency throttling |
| 110000 | hot | Report to user space |
| 115000 | critical | System protection shutdown |

:::note
The `critical` threshold on the S600 is 115000, 5℃ lower than the TJ upper limit 120℃ recommended by the hardware manual, to leave a protection margin.
:::

</DocScope>

#### Cooling Devices

After the temperature exceeds a trip point, the Thermal framework cools the system through cooling devices.

<DocScope products="RDK S100">

```bash
root@ubuntu:~# for c in /sys/class/thermal/cooling_device*/type; do
>   echo "$c = $(cat $c)"; done
/sys/class/thermal/cooling_device0/type = cpufreq-cpu0
/sys/class/thermal/cooling_device1/type = cpufreq-cpu4
/sys/class/thermal/cooling_device2/type = emc2305_fan
/sys/class/thermal/cooling_device3/type = emc2305_fan
/sys/class/thermal/cooling_device4/type = devfreq-28108000.bpu
```

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# for c in /sys/class/thermal/cooling_device*/type; do
>   echo "$c = $(cat $c)"; done
/sys/class/thermal/cooling_device0/type = cpufreq-cpu0
/sys/class/thermal/cooling_device1/type = cpufreq-cpu2
/sys/class/thermal/cooling_device2/type = cpufreq-cpu6
/sys/class/thermal/cooling_device3/type = cpufreq-cpu10
/sys/class/thermal/cooling_device4/type = cpufreq-cpu14
/sys/class/thermal/cooling_device5/type = emc2305_fan
/sys/class/thermal/cooling_device6/type = emc2305_fan
/sys/class/thermal/cooling_device7/type = devfreq-28108000.bpu
/sys/class/thermal/cooling_device8/type = devfreq-29108000.bpu
/sys/class/thermal/cooling_device9/type = devfreq-2a108000.bpu
/sys/class/thermal/cooling_device10/type = devfreq-2b108000.bpu
```

</DocScope>

Cooling devices fall into three categories:

| Cooling Device | Function |
|---|---|
| `cpufreq-cpu*` | Lower the CPU frequency |
| `devfreq-*.bpu` | Lower the BPU frequency |
| `emc2305_fan` | Adjust the fan speed |

#### CPU Frequency Management

Thermal is linked with the CPU frequency policy and automatically throttles frequency at high temperature.

```bash
# View the available frequencies
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies

# View the current frequency
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq

# View the governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
# performance
```

<DocScope products="RDK S100">

```bash
root@ubuntu:~# cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies
1125000 1500000
root@ubuntu:~# cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
1500000
```

On the S100, the CPU frequency is adjusted by requesting the MCU via SCMI, and there is no CPU `operating-points` table on the kernel side.

</DocScope>
<DocScope products="RDK S600">

```bash
root@drobot:~# cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies
525000 1050000 2100000
root@drobot:~# cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
2100000
```

</DocScope>

## Debugging

### Viewing the Driver Load Status

<DocScope products="RDK S100">

```bash
dmesg | grep -iE "scmi|thermal"
```

Normally, you should see logs of the SCMI controller and sensor registration. If a sensor is not referenced by any thermal zone, its registration returns `-ENODEV` and it is skipped.

</DocScope>
<DocScope products="RDK S600">

```bash
dmesg | grep -i pvt
```

Normally, you should see logs of the `hb_pvt` driver loading and thermal zone registration.

</DocScope>

### Viewing Temperatures and Policies

```bash
# Temperature of each zone (millidegrees Celsius)
cat /sys/class/thermal/thermal_zone*/temp

# Policy of each zone
cat /sys/class/thermal/thermal_zone*/policy

# Current state of each cooling device
cat /sys/class/thermal/cooling_device*/cur_state
```

### Viewing the Temperature Chain in the Device Tree

<DocScope products="RDK S100">

```bash
# Confirm temperature-type sensor nodes (provided by SCMI)
ls /proc/device-tree/firmware/scmi/scmi_sensors@15/

# Confirm thermal zone references (thermal-sensors property of each zone)
ls /proc/device-tree/thermal-zones/
```

</DocScope>
<DocScope products="RDK S600">

```bash
# Confirm that the PVT controller node exists
ls /proc/device-tree/soc/ | grep pvt

# View pvtc child nodes
ls /proc/device-tree/soc/pvt/
```

</DocScope>

## FAQ

### CPU/BPU Frequency Is Limited (Throttled)

**Cause**: After the temperature exceeds a trip point, the Thermal policy (such as `step_wise`) triggers cooling devices to limit the CPU/BPU frequency.

**Solution**: Use "Temperature Query" to view the current temperature and trip points of each thermal zone (in millidegrees Celsius) and confirm whether the limit is exceeded; improve heat dissipation or adjust the trip points, then observe whether the frequency recovers.

### Cannot Read Thermal Zone Temperature

<DocScope products="RDK S100">

**Cause**: SCMI sensor communication is abnormal, or the sensor ID referenced by the zone in the device tree is inconsistent with the one reported by the MCU.

**Solution**: Use `dmesg | grep -iE "scmi|thermal"` to view the loading logs, confirm that `scmi-hwmon` is registered and there are no errors other than `not attached to any thermal zone`; then use `ls /sys/class/thermal/` to confirm that the thermal zones are registered.

</DocScope>
<DocScope products="RDK S600">

**Cause**: The `hb_pvt` driver module is not loaded, and has not registered thermal zones with the kernel Thermal framework.

**Solution**: Use `dmesg | grep -i pvt` to view the driver loading logs; if missing, run `modprobe hb_pvt`, then `ls /sys/class/thermal/` to confirm that the thermal zones are registered.

</DocScope>
