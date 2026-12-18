---
sidebar_position: 6
title: "SPI Stress Test"
description: "SPI Stress Test"
---

# SPI Stress Test

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Features Overview

The SPI stress test sends and receives large amounts of data under long-term high load in loopback mode to verify SPI communication stability and throughput. The test is driven by the board's pre-installed script `spistress.sh`, which calls the `spidev_tc` executable underneath. The code is located in `/app/chip_base_test/04_spi_test/`.

After running the stress test script, the terminal output and log example are as follows:

```shell
sunrise@ubuntu:/app/chip_base_test/04_spi_test# ./spistress.sh
SPI test starting...
Test configuration:
  Device: /dev/spidev0.0
  Stress Count: 100
  SPI Speed: 12000000 Hz
  Output Directory: /app/chip_base_test/log
  Log file: /app/chip_base_test/log/spi_test_log3.txt
SPI test completed successfully! Log saved to: /app/chip_base_test/log/spi_test_log1.txt
```

**Intended audience**: Test and development engineers performing hardware unit testing and full-machine stability verification.

<DocScope products="RDK S100">

The S100 Acore integrates 2 SPI controllers (SPI0, SPI1), both supporting SPI Master only. The SPI stress test uses **SPI0** by default (40-pin expansion port, 3.3 V), with device node `/dev/spidev0.0`.

</DocScope>

<DocScope products="RDK S600">

The S600 Acore integrates 4 SPI controllers (SPI0~SPI3). SPI0 pins are connected to a CAN transceiver and **cannot be used for external connections**; SPI2/SPI3 are disabled at the board level and are not brought out. The SPI stress test uses **SPI1** by default (14-pin self-locking connector, 1.8 V), with device node `/dev/spidev1.0`; you must first load the overlay and reboot.

</DocScope>

## Preparation

- The development board has been flashed with an officially released RDK OS image and booted normally.
- The test source code and scripts exist on the board under `/app/chip_base_test/04_spi_test/` (`spistress.sh`, `spidev_tc.c`, `Makefile`, `Readme.md`); the `spidev_tc` executable must be generated according to the steps in [Compile and Run the Executable](#compile-and-run-the-executable).
- Before the loopback test, use a Dupont wire to short **MISO and MOSI** of the SPI under test.

<DocScope products="RDK S100">

### S100 Hardware Connection

The S100 brings out SPI0 on the **40-pin expansion port** (Pin 19 MOSI, Pin 21 MISO, Pin 23 SCLK, Pin 24 CS0). The IO level is 3.3 V.

**1.** Check the RDK S100 schematic to find the pins and connector positions corresponding to SPI0_MOSI and SPI0_MISO, as shown:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/Spi_Schematic_diagram.png" alt="Pin and connector locations" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**2.** Connect SPI0_MOSI and SPI0_MISO with female-to-female Dupont wires, as shown:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/Spi_Connection_diagram.png" alt="Connection diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::caution Note
The RDK S100 Acore supports 2 SPI controllers, and SPI0 and SPI1 can only operate as SPI Master. Internal SPI loopback testing is supported only in SPI Master mode. Its principle is that the TX FIFO of the SPI hardware IP sends data to the RX FIFO to form a loopback.
:::

</DocScope>

<DocScope products="RDK S600">

### S600 Hardware Connection

The S600 brings out SPI1 on the **14-pin self-locking connector** (CS0 only). The IO level is **1.8 V**, so external devices must be level-compatible.

**1.** Confirm that the board-side overlay is installed:

```shell
root@ubuntu:~# ls /boot/overlays/s600_v0p2_enable_spi1.dtbo
/boot/overlays/s600_v0p2_enable_spi1.dtbo
```

**2.** Edit `/boot/config.txt` (create it if it does not exist) and add the overlay load path:

```text
dtbo_file_path=/overlays/s600_v0p2_enable_spi1.dtbo
```

The path in `config.txt` is the boot load path (relative to `/boot`); the actual file is located in `/boot/overlays/`.

**3.** Reboot the development board:

```shell
root@ubuntu:~# sudo reboot
```

**4.** After rebooting, confirm that `/dev/spidev1.0` appears:

```shell
root@ubuntu:~# ls /dev/spidev*
/dev/spidev0.0  /dev/spidev1.0
```

:::caution Note
In the list, `/dev/spidev0.0` corresponds to SPI0, whose pins are connected to the CAN transceiver and **cannot be used for external SPI devices**. Use `/dev/spidev1.0` (SPI1, 14-pin) for the stress test.
:::

**5.** Short MISO and MOSI of SPI1 on the 14-pin connector:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/03_Basic_Application/03_40pin_user_guide/image/40pin_user_guide/image-rdk_s600_spi.png" alt="RDK S600 SPI loopback test hardware connection diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

For complete wiring steps, see [SPI Application (RDK S600)](../../../03_Demos/01_peripheral/01_40pin/02_s600/04_spi.md).

</DocScope>

## Code Location

The test code is located in the `/app/chip_base_test/04_spi_test/` directory on the board:

```text
/app/chip_base_test/04_spi_test/
├── Makefile
├── Readme.md
├── spidev_tc.c        # SPI stress test source code
└── spistress.sh       # stress test script
```

## Usage

### Test Principle

The SPI stress test (SPI stress test) performs data transmission and reception through loopback testing to verify key performance metrics such as SPI bus stability, throughput, latency, and error rate. The underlying tool `spidev_tc` simulates high-load environments by configuring different parameters.

**1. Test procedure**:

- **Data transmission test**: Use the `transfer_buf` and `transfer_read_write` functions to perform pure data transmission, reading, and verification respectively. The packet length is controlled by the `transfer_size` parameter, and the test runs in multiple loops (controlled by `iterations`).
- **Throughput and rate calculation**: Record the numbers of bytes read and written through the global variables `_read_count` and `_write_count`, and periodically calculate and output the transfer rate. The `show_transfer_rate` function calculates and outputs the throughput (unit: kbps).
- **Transmission mode switching**: Test the performance of the SPI device under different conditions through different combinations of SPI mode, bits, and speed parameters. For example, you can set the data buffer size or the SPI bus speed (`speed`) to test device stability and performance under different conditions.

**2. Command parsing**:

- Test command: `"${script_dir}/spidev_tc" -D "$Device" -s "$spi_speed" -I "$StressCount" -e 3 -S 32 > "$spi_test_log_file" 2>&1`
- Parameter parsing:
  - `-D "$Device"`: Specifies the SPI device file to operate on (such as `/dev/spidev0.0`).
  - `-s "$spi_speed"`: Specifies the SPI bus communication speed (unit: Hz).
  - `-I "$StressCount"`: Specifies the number of test iterations.
  - `-e 3`: This option specifies the test mode or type. The number after `-e` usually indicates different test types; for example, `3` in the script represents the read/write loopback test.
  - `-S 32`: Specifies the transfer data size per test, in bytes.
  - `> "$spi_test_log_file" 2>&1`: This is the output redirection part of the command line.
    - `> "$spi_test_log_file"`: Redirects standard output (stdout) to the specified log file (`$spi_test_log_file`).
    - `2>&1`: Redirects standard error output to the same log file, so that all output (including error messages) is recorded in the log file.

### Stress Test Script Usage

The SPI stress test supports the `-h` suffix to view command parameter descriptions, for example:

```shell
sunrise@ubuntu:/app/chip_base_test/04_spi_test# ./spistress.sh -h
Usage: ./spistress.sh [options]

Options:
  -d <device>      Set the SPI device to test (default: /dev/spidev0.0).
  -c <count>       Set the stress test count (default: 100).
  -s <speed>       Set the SPI speed in Hz (default: 12000000).
  -o <directory>   Set the output directory for logs (default: '../log').
  -h               Show this help message and exit.
```

Parameter descriptions are as follows:

- `-d <device>`: Specifies the SPI device to test. The default device path is `/dev/spidev0.0`.
- `-c <count>`: Sets the number of stress test iterations.
- `-s <speed>`: Sets the SPI speed in Hz. The default value is 12000000 (that is, 12 MHz).
- `-o <directory>`: Sets the log output directory. The default value is `../log`.

<DocScope products="RDK S100">

The S100 default device is `/dev/spidev0.0`. You can run `./spistress.sh` directly or specify another SPI device with `-d`.

**Example**:

```shell
./spistress.sh -d /dev/spidev0.0 -c 500 -s 24000000 -o /userdata/spi_test_logs
```

The command above tests SPI device `/dev/spidev0.0`, sets the transfer speed to 24 MHz, runs 500 iterations, and outputs logs to `/userdata/spi_test_logs`.

</DocScope>

<DocScope products="RDK S600">

On the S600, you must use `-d` to specify `/dev/spidev1.0` (SPI1, 14-pin). **Do not use the default `/dev/spidev0.0`**, because that node corresponds to the SPI0/CAN pins and cannot be used for external connections.

**Example**:

```shell
./spistress.sh -d /dev/spidev1.0 -c 500 -s 12000000 -o /userdata/spi_test_logs
```

The command above tests SPI device `/dev/spidev1.0`, sets the transfer speed to 12 MHz, runs 500 iterations, and outputs logs to `/userdata/spi_test_logs`.

</DocScope>

### Executable Program Usage

The detailed parameters and options in the `spidev_tc` source code are parsed as follows:

```shell
-D --device: Specify the SPI device to use.
-s, --speed: Set the maximum speed (Hz).
-d, --delay: Set the delay (microseconds).
-b, --bpw: Set bits per word.
-i, --input: Input data from a file (for example: "test.bin").
-o, --output: Output data to a file (for example: "results.bin").
-l, --loop: Enable loopback test.
-H, --cpha: Clock phase.
-O, --cpol: Clock polarity.
-L, --lsb: Least significant bit first.
-C, --cs-high: Chip select active high.
-3, --3wire: SI/SO signals shared.
-v, --verbose: Verbose mode (display transmit buffer).
-p : Send data (for example: "1234\xde\xad").
-N, --no-cs: Disable chip select.
-R, --ready: Slave pulls low to pause.
-2, --dual: Dual-line transfer.
-4, --quad: Quad-line transfer.
-S, --size: Specify the test data size (bytes).
-I, --iter: Number of iterations; when the `-e` extended test mode is set, defaults to an infinite loop.
-e, --mode: Specify the test mode: 1: read, 2: write, 3: read and write.
-h, --help: Display help information.
```

### Compile and Run the Executable

**1.** Confirm that under the `/app/chip_base_test/04_spi_test` path the four files `spistress.sh`, `spidev_tc.c`, `Makefile`, and `Readme.md` exist. The `spidev_tc` executable is not on the board by default and must be generated by compilation as described in the next step.

```shell
root@drobot:/app/chip_base_test/04_spi_test# tree
.
├── Makefile
├── Readme.md
├── spidev_tc.c
└── spistress.sh
```

**2.** If you need to customize test modes and functions, it is recommended to regenerate the executable in the SDK build environment using the following compilation command:

```shell
gcc -o spidev_tc spidev_tc.c
```

## Expected Results

After completing the environment preparation and compilation, run the test command:

<DocScope products="RDK S100">

```shell
./spistress.sh
```

</DocScope>

<DocScope products="RDK S600">

```shell
./spistress.sh -d /dev/spidev1.0
```

</DocScope>

After running for a period of time, the log output is as follows:

```shell
sunrise@ubuntu:/app/chip_base_test/04_spi_test# ./spistress.sh
SPI test starting...
Test configuration:
  Device: /dev/spidev0.0
  Stress Count: 100
  SPI Speed: 12000000 Hz
  Output Directory: /app/chip_base_test/log
  Log file: /app/chip_base_test/log/spi_test_log3.txt
SPI test completed successfully! Log saved to: /app/chip_base_test/log/spi_test_log1.txt
```

At this point, no other information is printed in the console. Under the `/app/chip_base_test/log/` path, you can directly view the `spi_test_log1` log:

```shell
sunrise@ubuntu:/app/chip_base_test# cat log/spi_test_log1.txt
spi mode: 0x0
bits per word: 8
max speed: 12000000 Hz (12000 kHz)
Userspace spi read and write test, test_len=32 iterations=100
Test times: 0 Data verification Successful
Test times: 1 Data verification Successful
Test times: 2 Data verification Successful
Test times: 3 Data verification Successful
.....
Test times: 98 Data verification Successful
Test times: 99 Data verification Successful
```

- **Success indicator**: Each round prints `Data verification Successful`, with no abnormal messages such as `fail`, `error`, or `timeout`.
- **Failure troubleshooting**: If `Data verification Failed` or `FIFO overrun/underrun` appears in the log, check whether MISO/MOSI are shorted and whether the communication rate is too high.

### Stress Test Results and Criteria

After the test program starts, the following file is generated in the `/app/chip_base_test/log/` directory:

- `spi_test_log*.txt`: Records the print information and current status during stress testing.

The test objective is to ensure that the system can run stably for 48 hours without restarting or hanging. To ensure stability during testing, you can use the following command to check whether the log file contains abnormal information such as `fail`, `error`, or `timeout`:

```shell
cd "/app/chip_base_test/log/" && grep -iE 'error|fail|timeout' spi_test_log*.txt
```

After the test script finishes running, the log was checked and no abnormal status information appeared, indicating that the stress test passed:

```shell
Test times: 97 Data verification Successful
Test times: 98 Data verification Successful
Test times: 99 Data verification Successful
```

### Other Test Modes

#### Internal Loopback Test

For the SPI internal loopback test, simply modify `./spistress.sh` and change `-e` to another test mode parameter. For example (SPI read/write mode test):

```shell
./spidev_tc -D /dev/spidev0.0 -s 12000000 -I 1 -e 3 -S 32 -v
spi mode: 0x0
bits per word: 8
max speed: 12000000 Hz (12000 kHz)
Userspace spi read and write test, test_len=32 iterations=1
TX | 67 C6 69 73 51 FF 4A EC 29 CD BA AB F2 FB E3 46 7C C2 54 F8 1B E8 E7 8D 76 5A 2E 63 33 9F C9 9A  |g.isQ.J.)......F|.T.....vZ.c3...|
RX | 67 C6 69 73 51 FF 4A EC 29 CD BA AB F2 FB E3 46 7C C2 54 F8 1B E8 E7 8D 76 5A 2E 63 33 9F C9 9A  |g.isQ.J.)......F|.T.....vZ.c3...|
Test times: 0 Data verification Successful
```

#### External Loopback Test

The external loopback test requires an RDK development board as the SPI Master and an external SPI Slave device (such as an MCU or an external board supporting SPI Slave). Fly-wire the 4 SPI lines (MOSI, MISO, SCLK, CS).

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/SPI_wiring_diagram.png" alt="SPI external loopback test diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::caution Note
The factory kernel of RDK S100 **does not enable** `CONFIG_SPI_SLAVE`, so it can only act as an SPI Master, not an SPI Slave. The factory kernel of RDK S600 has enabled `CONFIG_SPI_SLAVE=y`, but the factory DTS is still configured as Master, and RDK does not provide a Slave-side DTS or demo. Therefore:

- **S100 / S600 in factory state can only act as the Master side**, and the Slave side must be provided by an external device.
- To configure the S600 as an SPI Slave, you must modify the DTS yourself to add the `slave` property and the `slave@0x00` child node. For the specific configuration, refer to the RDK X5 SPI debugging guide.
:::

The Master side (RDK development board) sends data using write mode (`-e 2`):

```shell
./spidev_tc -D /dev/spidev0.0 -s 12000000 -I 1 -e 2 -S 32 -v
bits per word: 8
max speed: 1000000 Hz (1000 KHz)
userspace spi write test, len=10 times=1
test, times=0
TX | 67 C6 69 73 51 FF 4A EC 29 CD __ __ __ __ __ __ __ __ __ __ __ __ __ __ __
```

The Slave side (external device) receives data, which must be handled by the external device's SPI Slave program. If the external device also runs Linux + spidev, it can use read mode (`-e 1`):

```shell
./spidev_tc -D /dev/spidev0.0 -s 12000000 -I 10 -e 1 -S 32 -v
spi mode: 0x0
bits per word: 8
max speed: 1000000 Hz (1000 KHz)
userspace spi read test, len=10 times=1
test, times=0
RX | 67 C6 69 73 51 FF 4A EC 29 CD __ __ __ __ __ __ __ __ __ __ __ __ __ __ __
```

:::caution Note
Performance note: The reference maximum SPI communication rate is 30 Mbps. The actual rate may fluctuate due to system load and other factors, so rely on actual measurements. If the test reports a FIFO overrun/underrun message, try lowering the communication rate.

Note: When performing an external loopback test, start the SPI Slave-side program before the SPI Master-side program. If the Master program is executed before the Slave program, SPI received data may be lost due to lack of synchronization between Master and Slave.
:::

<DocScope products="RDK S600">

S600 SPI0 pins are connected to a CAN transceiver and cannot be used to connect external SPI wires; external loopback must be wired on the **14-pin SPI1** (after loading the overlay) using `/dev/spidev1.0`. See [SPI Application (RDK S600)](../../../03_Demos/01_peripheral/01_40pin/02_s600/04_spi.md).

</DocScope>

## FAQ

### Data loss in SPI external loopback test reception

**Cause**: The SPI Master program was run first and the Slave program second, causing the Master and Slave to be out of sync.

**Solution**: Run the SPI Slave program first, then the SPI Master program.

### FIFO overrun/underrun warning during testing

**Cause**: The communication rate is set too high, exceeding the actual processing capability of the system.

**Solution**: Lower the communication rate and retry. The reference maximum communication rate is approximately 30 Mbps; rely on actual measurements.

<DocScope products="RDK S600">

### S600 stress test reports `no such device` or cannot find `/dev/spidev1.0`

**Cause**: The SPI1 overlay is not loaded, or the board has not been rebooted.

**Solution**: Confirm that `/boot/overlays/s600_v0p2_enable_spi1.dtbo` is installed, in `/boot/config.txt` write `dtbo_file_path=/overlays/s600_v0p2_enable_spi1.dtbo`, and reboot. For details, see [SPI Application (RDK S600)](../../../03_Demos/01_peripheral/01_40pin/02_s600/04_spi.md).

### S600 fails when mistakenly using `/dev/spidev0.0` for the stress test

**Cause**: `/dev/spidev0.0` corresponds to SPI0, whose pins are connected to the CAN transceiver and are not brought out to the 14-pin expansion port, so external loopback cannot be connected.

**Solution**: Use `/dev/spidev1.0` (SPI1, 14-pin) instead, and load the overlay and short MISO/MOSI according to [S600 Hardware Connection](#s600-hardware-connection).

</DocScope>
