---
sidebar_position: 5
title: "UART Stress Test"
description: "UART Stress Test"
---

# UART Stress Test

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This topic describes how to perform a stress test on the onboard UART interfaces of the development board, sending and receiving large amounts of data under long-term high load in loopback mode to verify UART communication stability and performance. The test is driven by the board's pre-installed script `uartstress.sh`, which calls the `uart_test` executable underneath.

**Applicable scope**: Onboard UART interfaces on RDK S100 / S600 development boards. The example in this topic uses `/dev/ttyS2` (uart2) by default.

<DocScope products="RDK S100">

The S100 has 4 onboard UARTs (uart0~uart3). uart2 is multiplexed with i2c5 and must be switched using a DIP switch.

</DocScope>

<DocScope products="RDK S600">

The S600 has 8 onboard UARTs (uart0~uart7).

</DocScope>

**Intended audience**: Test and development engineers performing hardware unit testing and full-machine stability verification.

## Preparation

- The development board has been flashed with an officially released RDK OS image and booted normally.
- The test source code and scripts exist on the board under `/app/chip_base_test/03_uart_test/` (`uartstress.sh`, `uart_test.c`, `Makefile`); the `uart_test` executable must be generated according to the steps in [Compile and Run the Executable](#compile-and-run-the-executable).
- Before the loopback test, use a Dupont wire to short `tx` and `rx` of the UART under test.

<DocScope products="RDK S100">

- Before testing uart2 on the S100, disable i2c5 and enable uart2 (modify the device tree, recompile and install the dtb), and set the DIP switch to the uart2 position. For details, see [Notes](#notes).

</DocScope>

## Code Location

The test code is located in the `/app/chip_base_test/03_uart_test/` directory on the board:

```text
/app/chip_base_test/03_uart_test/
├── Makefile
├── Readme.md
├── uart_test.c        # UART stress test source code
└── uartstress.sh      # stress test script
```

## Test Principle

UART stress testing is a method that verifies the stability and performance of UART communication through massive data exchange and high-load operations. Its principle mainly involves sending and receiving large amounts of data to simulate real UART usage scenarios. Specifically, the principle includes the following aspects:

- Data transmission and reception: The core principle of UART stress testing is to send large amounts of data to the UART device and then receive data from the UART device.
  - Sending data: Generate large data packets through a script or program and send them to the target device through the UART interface.
  - Receiving data: The target device returns the received data (for example, through a UART loopback test or an external device response), and the stress test program receives this data for comparison and verification.
- Baud rate and data frame settings: Baud rate is the transmission rate of UART communication, usually expressed in bits per second (bps). UART communication also includes other parameters, such as:
  - Data bits: The number of data bits in each data frame (commonly 8 bits, 7 bits, etc.).
  - Stop bits: Bits indicating the end of data transmission (usually 1 or 2 bits).
  - Parity bits: Used to check errors during data transmission (odd/even parity).

### Test Content

**1. Test procedure**:
The loopback test used by the `uartstress.sh` script is a common UART testing method. Its principle is to send data from the transmitter back to the receiver through a physical connection or other means, thereby verifying whether data transmission is normal. In the source code `uart_test.c`, the `perform_single_loopback_test()` function implements this test. The steps are as follows:

- Open the UART and configure the relevant parameters with `open_uart()`.
- Initialize the semaphore with `sem_init()` to ensure threads synchronize at the appropriate times.
- Create the send thread `uart_send_thread`, the receive thread `uart_recv_thread`, and the data check thread `check_recv_thread`.
  - The send thread is responsible for sending data.
  - The receive thread is responsible for receiving data and storing it in a buffer.
  - The data check thread is responsible for comparing received data with sent data for consistency.
- When all threads have finished their work, `pthread_join()` waits for all threads to exit, and then the test ends.

**2. Command parsing**:

- Test command: `uart_test -l -s 1024 -c "$StressCount" -b "$Baudrate" -d "$Device" > "$uart_test_log_file"`
- Parameter parsing:
  - `-l`: Perform the loopback test.
  - `-s 1024`: Specify the data size per test as 1024 bytes.
  - `-c "$StressCount"`: Specify the number of stress test iterations, that is, how many times the test repeats.
  - `-b "$Baudrate"`: Set the UART communication baud rate. The variable $Baudrate is set according to the actual value passed in.
  - `-d "$Device"`: Specify the UART device. The variable $Device is the UART device path.
  - `> "$uart_test_log_file"`: Output the test results to the specified log file "$uart_test_log_file".

## Usage

### Stress Test Script Usage

UART stress testing supports the -h suffix to view descriptions of command parameters, for example:

```shell
sunrise@ubuntu:/app/chip_base_test/03_uart_test$ ./uartstress.sh -h
Usage: ./uartstress.sh [options]

Options:
  -b <baudrate>    Set the UART baud rate (default: 115200).
  -d <device>      Set the UART device (default: /dev/ttyS2).
  -c <count>       Set the stress count (default: 100).
  -o <directory>   Set the output directory for logs (default: ../log).
  -h               Show this help message and exit.
```

Parameter descriptions are as follows:

- `-b <baudrate>`: Sets the baud rate. The default value is 115200.
- `-d <device>`: Specifies the UART device to test. The default value is /dev/ttyS2 (the script's `-h` help text mistakenly shows `/dev/ttyS1`, but the effective default remains `/dev/ttyS2`).
- `-c <count>`: Specifies the number of stress test iterations. The default value is 100.
- `-o <directory>`: Sets the log output directory. The default value is ../log.

**Example**:
For example, using the command `./uartstress.sh -b 115200 -d /dev/ttyS2 -c 50 -o /app/chip_base_test` sets the baud rate to 115200, the UART device to ttyS2 (corresponding to the UART actually in use), the loop count to 50, and the output directory to /app/chip_base_test.

### Executable Program Usage

`uart_test` supports multiple test modes. The supported command-line options are as follows:

```shell
Usage: uart_test [OPTIONS]
Options:
  -s, --size      : Specify test data size in KB (default: 1024KB, maximum: 20480KB / 20MB)
  -b, --baudrate  : Specify UART baud rate (default: 115200)
  -c, --count     : Specify number of test iterations (default: infinite loop)
  -d, --device    : Specify UART device path
  -l, --loopback  : Enable UART loopback test (UART loopback)
  -r, --read-only : Enable UART read-only mode test
  -w, --write-only: Enable UART write-only mode test
  -D, --dual-loopback : Enable dual UART bidirectional loopback test (requires --uart2)
  -u, --uart2     : Specify the second UART device path (mandatory for dual loopback test)
  -V, --verbose   : Set the log output mode. Output debug logs for different modules by bitwise AND: currently 1: output send module logs; 2: output receive module logs; 4: output data verification module logs. Add the numbers to output logs for multiple modules, for example setting 3 outputs logs for both the send and receive modules
  -h, --help      : Display help information
```

To change the test mode, simply modify `uartstress.sh` and change `-l` to another test mode. For example (UART write-only mode test):

```shell
"${script_dir}/uart_test" -w -s 1024 -c "$StressCount" -b "$Baudrate" -d "$Device" > "$uart_test_log_file"
```

Then connect uart2_rx and uart2_tx to the PC through a TTL UART adapter module, and open a serial tool to receive the transmitted content.

```shell
Test uart device:/dev/ttyS2
Test size: 2 KBytes, baudrate: 115200
Performing uart send...
Starting send thread
This is uart send test 1 times
This is uart send test 2 times
This is uart send test 3 times
```

<DocScope products="RDK S100">
### Notes

For good interface extensibility on the RDK S100, i2c5 and uart2 can currently be switched using a DIP switch. To run this test, you need to modify the device tree pin multiplexing configuration, recompile and install the dtb, and set the DIP switch to the correct position.

**1.** To test uart2, modify the device tree as follows:

```diff
diff --git a/kernel-dts/rdk-v0p5.dtsi b/kernel-dts/rdk-v0p5.dtsi
index 504b21b..8d72794 100644
--- a/kernel-dts/rdk-v0p5.dtsi
+++ b/kernel-dts/rdk-v0p5.dtsi
@@ -210,6 +210,10 @@
        status = "okay";

 };

+&i2c5 {
+       status = "disabled";
+};

 &i2c4 {
        status = "okay";
@@ -267,6 +271,10 @@
        };
 };

+&uart2 {
+       status="okay";
+};
+
```

**2.** Locate uart2 according to the RDK S100 physical diagram below, and toggle the DIP switch to the right to the position that connects uart2:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/Actual_device_diagram.png" alt="Notes diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**3.** Check the RDK S100 schematic and locate the pins and connector for uart2, as shown:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/Schematic_diagram.png" alt="Notes diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


Then connect uart2_tx and uart2_rx with female-to-female Dupont wires.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/Connection_diagram.png" alt="Notes diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

### Compile and Run the Executable

**1.** Confirm that the four files `uartstress.sh`, `uart_test.c`, `Makefile`, and `Readme.md` exist in the /app/chip_base_test/03_uart_test path. The `uart_test` executable is not on the board by default and must be generated by compilation as described in the next step.

```shell
sunrise@ubuntu:/app/chip_base_test/03_uart_test$ tree
.
├── Makefile
├── Readme.md
├── uart_test.c
└── uartstress.sh
```

**2.** You can regenerate the executable with the following compilation command:

```shell
gcc -o uart_test uart_test.c
```

Before the loopback test, use a Dupont wire to short `tx` and `rx` of the UART under test (for example, uart2_tx and uart2_rx corresponding to `/dev/ttyS2`).

After completing the preparations, run the test command:

```shell
./uartstress.sh
```

After running for a period of time, the log output is as follows:

```shell
sunrise@ubuntu:/app/chip_base_test/03_uart_test# ./uartstress.sh
Uart test starting...
Test configuration:
  Baudrate: 115200
  Device: /dev/ttyS2
  Stress count: 100
  Output directory: /app/chip_base_test/log
  Log file: /app/chip_base_test/log/uart_test_log2.txt
```

At this point, if no other information is printed in the console, you can view the log directly under the /app/chip_base_test/log/ path.

```shell
sunrise@ubuntu:# cat /app/chip_base_test/log/uart_test_log2.txt
Test uart device:/dev/ttyS2
Test size: 512 KBytes, baudrate: 115200
Performing uart recv...
Performing uart send...
Performing data check...
Starting send thread
Starting receive thread
This is receive test 1 times
This is uart send test 1 times
This is receive test 2 times
Data verification successful. Received data matches sent data. Test total data count: 0x80000
This is uart send test 2 times
This is receive test 3 times
Data verification successful. Received data matches sent data. Test total data count: 0x100000
This is uart send test 3 times
This is receive test 4 times
Data verification successful. Received data matches sent data. Test total data count: 0x180000
This is uart send test 4 times
```



## Test Metrics

After the test program starts, the following file is generated in the `/app/chip_base_test/log/` directory:

- uart_test_log*.txt: Records the print information and current status during stress testing.

The test objective is to ensure that the system can run stably for 48 hours without restarting or hanging. To ensure stability during testing, you can use the following command to check whether the log file contains abnormal information such as `fail`, `error`, or `timeout`:

```shell
cd "/app/chip_base_test/log/" && grep -iE 'error|fail|timeout' uart_test_log*.txt
```

### UART Stress Test Results

After the test script finished running, the log was checked and no abnormal status information appeared, indicating that the stress test passed.

```shell
This is receive test 48 times
Data verification successful. Received data matches sent data. Test total data count: 0x1780000
This is uart send test 48 times
This is receive test 49 times
Data verification successful. Received data matches sent data. Test total data count: 0x1800000
This is uart send test 49 times
This is receive test 50 times
Data verification successful. Received data matches sent data. Test total data count: 0x1880000
This is uart send test 50 times
```

## FAQ

<DocScope products="RDK S100">

### No data sent or received on uart2

**Cause**: `i2c5` and `uart2` are multiplexed. You need to modify the device tree and set the DIP switch to the `uart2` position.

**Solution**: As described in "Notes", disable `i2c5` and enable `uart2` (recompile and install the dtb), set the DIP switch to `uart2`, and connect `uart2_tx`/`uart2_rx` with Dupont wires.

</DocScope>

### UART stress test data errors or loss

**Cause**: Incorrect baud rate configuration, poor wiring, or loose Dupont wires.

**Solution**: Verify that the `-b` parameter matches the actual UART baud rate, and check and reconnect the `uart2_tx`/`uart2_rx` Dupont wires.
