---
title: "IMU Application"
sidebar_position: 1
sidebar_products: RDK S100
description: "RDK S100 IMU sensor data reading example (BMI088/ICM42688)"
---

# IMU Application

This example demonstrates reading IMU sensor (accelerometer + gyroscope) data. The RDK S100 board supports two IMU chips: **BMI088** (6-axis) and **ICM42688** (6-axis), and provides two reading methods:

- **IIO subsystem** (`sample_imu_iio`): reads through `/sys/bus/iio/devices/`, supports BMI088 and ICM42688 uniformly, and uses `-n` to specify the chip.
- **input event subsystem** (`sample_imu_input`): reads MSC events reported by the driver through `/dev/input/eventX`.

:::tip
This example reads data through the Linux IIO/input subsystem and is provided with the RDK S100 image; the source code is located in the `multimedia_samples/sample_imu/` directory of `hobot-multimedia-samples`.
:::

## Environment Preparation

- The development board has RDK OS flashed and has booted
- The IMU sensor is connected to the development board (through an expansion board or the mainboard I2C/SPI), and the corresponding driver is loaded:
  - IIO mode: `iio:device*` nodes are visible under `/sys/bus/iio/devices/`, with `name` such as `bmi08a` / `icm42688-gyro` / `icm42688-accel`
  - input mode: the corresponding input device is visible under `/sys/class/input/`, and the corresponding `/dev/input/eventX` exists

## Code Location

Board path: `/app/multimedia_samples/sample_imu/`

```text
sample_imu/
├── sample_imu_iio/          # IIO read example
│   ├── Makefile
│   ├── sample_imu_iio.c     # Main program: parse args + interactive read
│   ├── imu_manager.c/.h     # IMU management layer: detect IIO devices + unified interface
│   ├── imu_interface.h      # IMU abstract interface
│   ├── bmi08x.c             # BMI08A/BMI08X driver implementation
│   └── icm42688.c           # ICM42688 driver implementation
└── sample_imu_input/        # input event read example
    ├── Makefile
    └── sample_imu_input.c    # Main program: read input MSC events
```

Source path: `multimedia_samples/sample_imu/` in `hobot-multimedia-samples`

## Usage

### Method 1: IIO Reading (sample_imu_iio)

`sample_imu_iio` reads data through IIO sysfs; one program supports multiple chips, and `-n` specifies the sensor name. Supported sensors: `bmi08a`, `bmi08x`, `icm42688-gyro`, `icm42688-accel`.

> On S100, the accelerometer and gyroscope of BMI088/ICM42688 are separate IIO devices, so one `iio:device*` contains only one channel type (accel or gyro); read them separately with the corresponding `-n`.

```bash
cd /app/multimedia_samples/sample_imu/sample_imu_iio
./sample_imu_iio -n icm42688-gyro
```

When `-n` is not specified, the program automatically detects the first available sensor as the default.

After starting, the program enters an interactive command line. Enter commands to read data:

- `g`: get one frame of IMU data
- `l`: get multiple frames of IMU data; you need to enter the frame count
- `q`: quit the program
- `h`: display help information

### Method 2: input Event Reading (sample_imu_input)

`sample_imu_input` reads accelerometer + gyroscope + timestamp data reported by the driver as MSC events through the Linux input subsystem.

```bash
cd /app/multimedia_samples/sample_imu/sample_imu_input
./sample_imu_input
```

The program automatically scans input devices under `/sys/class/input/` and opens the corresponding `/dev/input/eventX`; you can also pass a device path explicitly with `./sample_imu_input /dev/input/event0`. After running, it continuously outputs data frames; press `Ctrl+C` to exit.

## Example Output

### IIO Mode

Run `./sample_imu_iio -h` to view help information:

```text
Usage: sample_imu_iio [OPTIONS]
Options:
  -n <imu_name>         Specify IMU name (default: icm42688-gyro)
  -h                    Show this help message
Supported sensors: bmi08a bmi08x icm42688-gyro icm42688-accel
```

Taking ICM42688 as an example, after startup, enter `g` to read one frame of data:

```text
Using IMU: icm42688-gyro

=== Detected IIO Devices ===
  Device: iio:device1     | Name: icm42688-accel
  Device: iio:device2     | Name: icm42688-fsync
  Device: iio:device0     | Name: icm42688-gyro
============================

***************  Command Lists  ***************
 g    -- Get a single frame of imu data
 l    -- Get multiple frames of imu data
 q    -- Quit the program
 h    -- Print this help message
Enter command: Data received (Frame 1):
  Accelerometer: [4.079719, -0.272939, -7.991845] m/s²
  Gyroscope:     [0.056459, -0.211988, -0.156594] rad/s
  Timestamp:     494643:52:25.586.280
```

When no IMU sensor is connected (or the corresponding IIO driver is not loaded), the program fails detection and exits:

```text
Error: no supported IMU device was detected.
Supported sensors: bmi08a bmi08x icm42688-gyro icm42688-accel
```

> The data frame above is an example of measured output (acceleration in m/s², angular velocity in rad/s); the exact values vary with sensor orientation and range. The timestamp is formatted as `hh:mm:ss.mmm.uuu`, and its meaning depends on the sensor: the ICM42688 path records the current system time (for example, microseconds accumulated since 1970-01-01), so the hours value is very large, which is normal; the BMI088 path records the converted internal counter value since the sensor was powered on (1 tick = 39.0625 µs, wrapping about once every 46.6 hours).

### input Mode

After an IMU is connected, run `./sample_imu_input`; the program automatically detects the device and continuously outputs data frames in the following format:

```text
========================================
BMI088 input reader (unified MSC code)
Device path: /dev/input/event0
Press Ctrl+C to exit
========================================

ACC(0,0,98) | GYRO(0,0,0) | TS:0 ns | Lost: 0 | EventCount: 1 | up_count: 1 | lower_count: -
```

When no IMU is connected, the program cannot automatically detect the device, falls back to the default path, and reports an error:

```text
Warning: could not auto-detect BMI088 input device, using /dev/input/event1
/dev/input/event1: No such file or directory
```

## FAQ

### The Program Detects No IMU and Exits Immediately

**Symptom**: In IIO mode, the program outputs `Error: no supported IMU device was detected.` and exits; in input mode, it outputs `could not auto-detect BMI088 input device` and reports `No such file or directory`.

**Cause**: The corresponding IMU sensor is not connected, or the corresponding driver is not loaded.

**Solution**: Confirm that the IMU is connected and check whether the corresponding node exists under `/sys/bus/iio/devices/` (IIO mode) or `/sys/class/input/` (input mode).

### How to Read a Non-Default Sensor Model

**Symptom**: You need to read data from one axis of BMI088 or ICM42688, but are unsure how to specify it.

**Cause**: In IIO mode, when `-n` is not specified, the automatically detected default sensor is used.

**Solution**: Specify the sensor name with `-n`; supported values are `bmi08a`, `bmi08x`, `icm42688-gyro`, and `icm42688-accel`. On S100, accel and gyro are separate IIO devices; use `icm42688-gyro` to read angular velocity and `icm42688-accel` to read acceleration.

### Differences and Selection Between IIO Mode and input Mode

**Difference**: IIO mode (`sample_imu_iio`) reads through sysfs, uniformly supports BMI088 and ICM42688, and reads frame by frame interactively; input mode (`sample_imu_input`) reads MSC data reported by the driver through input events and outputs continuously.

**Selection**: Choose input mode when you need the continuous event stream reported by the driver; choose IIO mode for on-demand interactive reading.
