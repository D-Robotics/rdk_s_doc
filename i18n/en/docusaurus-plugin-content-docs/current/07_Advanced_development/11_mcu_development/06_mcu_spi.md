---
sidebar_position: 6
title: "SPI User Guide"
description: "SPI User Guide"
---

# SPI User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the use of the MCU-side SPI driver, including hardware support, software architecture, configuration instructions, and usage examples.

- **Positioning**: Helps users communicate with peripheral devices over the SPI bus on the MCU.
- **Target audience**: Advanced customization developers who need to develop SPI master/slave communication.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](01_basic_information.md).
- **Relationship with other modules**: The pins used by SPI have their functions multiplexed via the PORT driver.

<DocScope products="RDK S100">
The S100 SIP MCU domain provides a total of 6 SPI controllers (SPI2~SPI7). The MCU-side SPI driver manages the 6 controllers in the MCU domain. Among them, SPI2/SPI3/SPI4/SPI7 support master/slave mode, and the rest (SPI5/SPI6) support master mode only. The factory default parameters are based on `Spi_PBcfg.c`, and the default configuration is as follows:

| Configuration Item | Default Value |
|---|---|
| MCU domain SPI controllers | SPI2~SPI7 |
| Default baud rate | 1000000 / 2000000 |
| Default chip select | CS0 (some sequences use CS1) |
| Default data width | 8 bit / 16 bit |
</DocScope>
<DocScope products="RDK S600">
The S600 module MCU domain integrates 8 SPI controllers (SPI4, SPI5, SPI6, SPI8, SPI10, SPI11, SPI12, SPI13). The MCU-side SPI driver manages the 8 controllers in the MCU domain. Among them, SPI5/SPI8/SPI10/SPI12 support master/slave mode, and the rest support master mode only. The factory default parameters are based on `Spi_PBcfg.c`. The default configuration is as follows; for the complete mapping of sequences to hardware resources, see [Configuration File Description](#spi_config):

| Configuration Item | Default Value |
|---|---|
| MCU domain SPI controllers | 8 (SPI4, SPI5, SPI6, SPI8, SPI10, SPI11, SPI12, SPI13) |
| Default baud rate | 1000000 / 2000000 |
| Default chip select | CS0 (some sequences use CS1) |
| Default data width | 8 bit / 16 bit |
</DocScope>

## Hardware Support

- If SPI uses DMA transfer, the following restrictions must be met:
    - The transfer length must be 8-byte aligned; otherwise, out-of-bounds data access will occur;
    - The buffer addresses for sending and receiving data must be 64-byte aligned;
    - The amount of data transferred in a single Channel transfer must not exceed 4096 bytes;
- Supports SPI Slave functionality;
- When the Mcu-side SPI works as a Slave at a rate greater than 9M, only DMA mode can be used;
- When the MCU acts as an SPI slave device, its communication clock is provided by the master device. Therefore, the slave device must respond immediately to every data transfer request from the master device. If interrupt handling mode is used, ensure that the execution time of the SPI interrupt service routine is sufficiently short. If interrupts are blocked for too long and the data register is not processed in time, the receive buffer will overflow. For this reason, DMA transfer mode is strongly recommended to automatically complete data movement in hardware, thereby ensuring communication real-time performance and reliability.
- When the Mcu-side SPI works in 8-bit mode, the following restrictions apply:
    - Maximum speed for 1 SPI transmitting/receiving in parallel: 50M;
    - Maximum speed for 2 SPIs transmitting/receiving in parallel: 33.3M;
    - Maximum speed for 3 SPIs transmitting/receiving in parallel: 25M;
    - Maximum speed for 4 SPIs transmitting/receiving in parallel: 20M;
    - Maximum speed for 5 SPIs transmitting/receiving in parallel: 15.6M;
    - Maximum speed for 6 SPIs transmitting/receiving in parallel: 12.5M;
- The SPI peripheral supports only MSB;
- Neither SPI SpiCsPolarity nor spitimeclk2c supports configuration; SpiCsPolarity is active-low by default.
- When SPI SpiCsToggleEnable is enabled, the SPI pulls the CS pin high after transmitting a frame. Only TRAILING mode is supported; LEADING mode is not supported.
- SPI DMA mode consumes less CPU load than non-DMA mode.
- When SPI sends data in non-DMA mode under relatively high system load, delayed SPI interrupt response may prevent the SPI FIFO from being written in time, briefly pulling the CS pin high. In this case, DMA mode is recommended.
- If multiple Sequences use the same SPI IP for asynchronous transfer and there is no completion ordering between the Sequences, Sequence transfers may queue up. In this case, implement critical-section protection with interrupts disabled in the SchM_Spi.c file.


## Software Architecture

The SPI driver uses a layered design: the application layer calls the driver through the SPI API, the driver then calls the low-level LLD to operate hardware registers directly, and the configuration is provided by PBCfg and board-level configuration.

```mermaid
flowchart LR
    App[Application layer Spi API] --> Drv["Driver layer<br/>Spi.c"]
    Drv --> LLD["Low-level driver<br/>Spi_Lld.c"]
    LLD --> Reg["Registers<br/>Spi_Register.h"]
    Drv --> PB["Configuration layer<br/>Spi_PBcfg / Spi_Board"]
```

## Code Paths

- `McalCdd/Spi/inc/Spi.h`: Header file of the SPI driver
- `McalCdd/Spi/inc/Spi_Lld.h`: Header file of the SPI low-level driver
- `McalCdd/Spi/src/Spi.c`: Source file of the SPI driver
- `McalCdd/Spi/src/Spi_Lld.c`: Source file of the SPI low-level driver
- `McalCdd/Common/Register/inc/Spi_Register.h`: SPI register definition file
- `Platform/Schm/SchM_Spi.h`: Schedule management header file of the SPI module
- `Config/McalCdd/gen_xxx/Spi/inc/Spi_Board.h`: SPI board-level configuration header file
- `Config/McalCdd/gen_xxx/Spi/inc/Spi_Cfg.h`: SPI configuration header file
- `Config/McalCdd/gen_xxx/Spi/inc/Spi_PBcfg.h`: SPI PB configuration header file
- `Config/McalCdd/gen_xxx/Spi/src/Spi_board.c`: SPI board-level configuration source file
- `Config/McalCdd/gen_xxx/Spi/src/Spi_PBcfg.c`: SPI PB configuration source file
- `samples/Spi/SPI_sample/Spi_sample.c`: SPI sample code
- `samples/Spi/SPI_sample/Spi_common.c`: SPI sample code

## Development and Usage

### Software Operation Flow

The general software operation flow is as follows:

1. Initialization
    - Modify configuration structures such as `ChannelCfgArrayPtr`, `JobCfgArrayPtr`, `SeqCfgArrayPtr`, `HwCfgPtr`, and `PhyCfgPtr` to configure the SPI instance with the required baud rate and transfer mode. For details, see [SPI Configuration Description](./06_mcu_spi.md#spi_config)
    - Call `Spi_Init(&Spi_Config)` or `Spi_Init(NULL)`. When NULL is passed, the default configuration in `Spi_PBcfg.c` is used
    - The driver traverses the configuration and initializes internal data structures (such as `Spi_ChannelState`, `Spi_JobState`, and `Spi_HwQueueArray`) and physical SPI hardware units (setting registers according to `Spi_PhyCfgType` and `Spi_IpCfg`) based on the configuration information

2. Set the transfer mode:
    - The application selects interrupt mode or polling mode through `Spi_SetAsyncMode()`.

3. Data preparation:
    - The application places the data to be sent into the buffer associated with the channel through `Spi_WriteIB()` or `Spi_SetupEB()`.

4. Transfer request:
    - The application calls `Spi_AsyncTransmit(sequence)` or `Spi_SyncTransmit(sequence)` to start a sequence transfer.

5. Driver processing:
    - The driver finds the corresponding `Spi_SeqCfg` according to the `sequence ID`
    - Obtains the job list according to `Spi_SeqCfg.JobIndexList`.
    - For each job in the sequence:
    - Determines the physical SPI hardware unit to use according to `Spi_JobCfg.HWUnit`.
    - Obtains the external device communication parameters for the job according to `Spi_JobCfg.HwCfgPtr`.
    - Obtains the channel list according to `Spi_JobCfg.ChannelIndexList`.
    - Traverses the channel list and obtains send data from the buffer pointed to by `Spi_ChannelCfg.BufferDescriptor`.
    - Configures the physical SPI hardware unit.
    - Starts the hardware transfer.

6. Transfer completion:
    - For asynchronous transfer, after the hardware completes the transfer (detected via interrupt or polling), the driver calls the corresponding notification function
    - For synchronous transfer, the function waits for the transfer to complete.

7. Status query:
    - The application can query the transfer status through functions such as `Spi_GetJobResult()` and `Spi_GetSequenceResult()`.


:::tip
- SPI only needs `set_AsyncMode()` to be configured once after INIT; it does not need to be called repeatedly, as repeated calls will cause transfer exceptions.
- When a transfer exception occurs, the SPI state machine does not reset automatically; you need to manually call `Spi_Cancel()` to reset the transfer state machine.
- The Sample uses DMA without initializing it, because initialization has already been completed in the `Target/Target-hobot-lite-freertos-mcu1/target/HorizonTask.c` file.
:::

<DocScope products="RDK S100">

#### Single Chip Select Usage Example

The spi_test command is used to test SPI (Serial Peripheral Interface) functionality. The command supports initialization and parameter setting, displaying current parameters, and executing SPI data transfer tests.

**Command Syntax**
```bash
spi_test <operation> [bus_id] [sync_mode] [trans_mode]
```

**Parameter Description**
- operation: Specifies the operation to execute.
    - 0: Initialize and set parameters.
    - 1: Display the currently set parameters.
    - 2: Execute the SPI test (asynchronous or synchronous).
- bus_id (required only when operation is 0): Specifies the SPI bus to use.
    - Value range: 2 to 6, corresponding to SPI2 to SPI6.
- sync_mode (required only when operation is 0): Specifies the synchronization mode of SPI communication.
    - 0: Asynchronous mode (async)
    - 1: Synchronous mode (sync)
- trans_mode (required only when operation is 0): Specifies the underlying mechanism of SPI data transfer.
    - 0: Polling mode (polling)
    - 1: Interrupt mode (interrupt)

:::tip
The application-layer configuration should be consistent with the low-level configuration; otherwise, errors will occur.
:::

Using SPI3 as an example, short MISO and MOSI of SPI3 and run the following command to set the transfer parameters
```shell
D-Robotics:/$ spi_test 0 3 0 0
[055.578172 0]Init&&Parameter setting
[055.578428 0]Show Spi parameter
[055.578792 0]spi_bus = 3
[055.579085 0]sync_mode = async
[055.579443 0]trans_mode = polling
```
Run the following command to test
```shell
D-Robotics:/$ spi_test 2
[059.643996 0]Sequence: 1, transfer_length = 128 spi_framesize = 16
[059.673978 0]
RxChBuf0 (256 bytes):
0CBD2A80: 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F  | ................
0CBD2A90: 10 11 12 13 14 15 16 17 18 19 1A 1B 1C 1D 1E 1F  | ................
0CBD2AA0: 20 21 22 23 24 25 26 27 28 29 2A 2B 2C 2D 2E 2F  |  !"#$%&'()*+,-./
0CBD2AB0: 30 31 32 33 34 35 36 37 38 39 3A 3B 3C 3D 3E 3F  | 0123456789:;<=>?
0CBD2AC0: 40 41 42 43 44 45 46 47 48 49 4A 4B 4C 4D 4E 4F  | @ABCDEFGHIJKLMNO
0CBD2AD0: 50 51 52 53 54 55 56 57 58 59 5A 5B 5C 5D 5E 5F  | PQRSTUVWXYZ[\]^_
0CBD2AE0: 60 61 62 63 64 65 66 67 68 69 6A 6B 6C 6D 6E 6F  | `abcdefghijklmno
0CBD2AF0: 70 71 72 73 74 75 76 77 78 79 7A 7B 7C 7D 7E 7F  | pqrstuvwxyz{|}~.
0CBD2B00: 80 81 82 83 84 85 86 87 88 89 8A 8B 8C 8D 8E 8F  | ................
0CBD2B10: 90 91 92 93 94 95 96 97 98 99 9A 9B 9C 9D 9E 9F  | ................
0CBD2B20: A0 A1 A2 A3 A4 A5 A6 A7 A8 A9 AA AB AC AD AE AF  | ................
0CBD2B30: B0 B1 B2 B3 B4 B5 B6 B7 B8 B9 BA BB BC BD BE BF  | ................
0CBD2B40: C0 C1 C2 C3 C4 C5 C6 C7 C8 C9 CA CB CC CD CE CF  | ................
0CBD2B50: D0 D1 D2 D3 D4 D5 D6 D7 D8 D9 DA DB DC DD DE DF  | ................
0CBD2B60: E0 E1 E2 E3 E4 E5 E6 E7 E8 E9 EA EB EC ED EE EF  | ................
0CBD2B70: F0 F1 F2 F3 F4 F5 F6 F7 F8 F9 FA FB FC FD FE FF  | ................
[059.687954 0]
TxChBuf0 (256 bytes):
0CBD2B80: 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F  | ................
0CBD2B90: 10 11 12 13 14 15 16 17 18 19 1A 1B 1C 1D 1E 1F  | ................
0CBD2BA0: 20 21 22 23 24 25 26 27 28 29 2A 2B 2C 2D 2E 2F  |  !"#$%&'()*+,-./
0CBD2BB0: 30 31 32 33 34 35 36 37 38 39 3A 3B 3C 3D 3E 3F  | 0123456789:;<=>?
0CBD2BC0: 40 41 42 43 44 45 46 47 48 49 4A 4B 4C 4D 4E 4F  | @ABCDEFGHIJKLMNO
0CBD2BD0: 50 51 52 53 54 55 56 57 58 59 5A 5B 5C 5D 5E 5F  | PQRSTUVWXYZ[\]^_
0CBD2BE0: 60 61 62 63 64 65 66 67 68 69 6A 6B 6C 6D 6E 6F  | `abcdefghijklmno
0CBD2BF0: 70 71 72 73 74 75 76 77 78 79 7A 7B 7C 7D 7E 7F  | pqrstuvwxyz{|}~.
0CBD2C00: 80 81 82 83 84 85 86 87 88 89 8A 8B 8C 8D 8E 8F  | ................
0CBD2C10: 90 91 92 93 94 95 96 97 98 99 9A 9B 9C 9D 9E 9F  | ................
0CBD2C20: A0 A1 A2 A3 A4 A5 A6 A7 A8 A9 AA AB AC AD AE AF  | ................
0CBD2C30: B0 B1 B2 B3 B4 B5 B6 B7 B8 B9 BA BB BC BD BE BF  | ................
0CBD2C40: C0 C1 C2 C3 C4 C5 C6 C7 C8 C9 CA CB CC CD CE CF  | ................
0CBD2C50: D0 D1 D2 D3 D4 D5 D6 D7 D8 D9 DA DB DC DD DE DF  | ................
0CBD2C60: E0 E1 E2 E3 E4 E5 E6 E7 E8 E9 EA EB EC ED EE EF  | ................
0CBD2C70: F0 F1 F2 F3 F4 F5 F6 F7 F8 F9 FA FB FC FD FE FF  | ................
[059.702104 0]=====SPI ASYNC TEST SUCCESS=====
```
#### Dual Chip Select Usage Example

The SpiTest_Mul_cs command is used to test SPI (Serial Peripheral Interface) functionality.

The usage and parameter parsing are as follows:
```shell
########################## support test case: ##########################
usag: SpiTest_Mul_cs Case_num Sequences Cs DataWidth DataLen Loop_times
[1]: SpiTest_Mul_cs 1 1 0 8 1 1 -- get versioninfo
[2]: SpiTest_Mul_cs 2 5 0 8 10 1 -- InterruptMode Sync Transfer
[3]: SpiTest_Mul_cs 3 5 0 8 10 1 -- PollingMode Sync Transfer
[4]: SpiTest_Mul_cs 4 5 0 8 10 1 -- InterruptMode Async Transfer
[5]: SpiTest_Mul_cs 5 5 0 8 10 1 -- PollingMode Async Transfer
other: SpiTest 110  -- help
```
- Parameter parsing:
    - Case_num (argv[1]): Specifies the operation to execute. 5 modes are supported; for example, to use interrupt asynchronous transfer, set Case_num to 4
    - Sequences (argv[2]): Specifies which SPI to use; for example, to use SPI4, set the Sequences parameter to 4
    - Cs (argv[3]): Indicates which cs to use; for example, to use cs0, set the Cs parameter to 0
    - DataWidth (argv[4]): Indicates the transfer data width; for example, for an 8-bit width, set DataWidth to 8
    - Datalen (argv[5]): Indicates the amount of data to transfer; for example, to transfer 10 groups of data, set Datalen to 10
    - Loop_times (argv[6]): Indicates how many times to test; for example, to test 5 times, set Loop_times to 5
- Example:
    - SPI4, async interrupt transfer, cs1, 8-bit data width, 10 groups of data, test once: SpiTest_Mul_cs 4 4 1 8 10 1

Short MISO and MOSI of SPI4 and run the following command
```shell
Robotics:/$ SpiTest_Mul_cs 4 4 1 8 10 1
[get_spi_status 98] [INFO]: SPI status: SPI_IDLE
[SpiTest_Mul_cs 450] [INFO]: ####################### test_case_num: 4 #######################
############################# Loop Times: 1 #############################
[Spi_Trans_Test 231] [INFO]: data_tx: 0xcbccc40, data_rx: 0xcbcca40
[Spi_Trans_Test 238] [INFO]: len = 10, check_data_len = 10
[get_spi_sequence_result 122] [INFO]: SPI result: SPI_SEQ_PENDING
TX | 00 01 02 03 04 05 06 07 08 09 __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __
RX | 00 01 02 03 04 05 06 07 08 09 __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __
[check_data 81] [INFO]: check data success.
[Spi_Interrupt_Async_Transfer_Test 353] [INFO]: Transfer success.
[SpiTest_Mul_cs 474] [INFO]: Test case pass.
[SpiTest_Mul_cs 479] [INFO]: #####################################################################

```

</DocScope>
<DocScope products="RDK S600">

#### Single Chip Select Usage Example

The spi_test command is used to test SPI (Serial Peripheral Interface) functionality. The command supports initialization and parameter setting, displaying current parameters, and executing SPI data transfer tests.

**Command Syntax**

```bash
spi_test <operation> [args...]
```

:::tip
The application-layer configuration should be consistent with the low-level configuration; otherwise, errors will occur.
:::

**Operation 0: Configure parameters of group 1**

```bash
spi_test 0 <spi_bus> <sync_mode> <trans_mode> <ch_cfg> <cs_seq0> <cs_seq1> <cs_seq2> <cs_seq3>
```

- bus_id: SPI bus ID (optional, default 4)
- sync_mode: 0=asynchronous (async) 1=synchronous (sync)
- trans_mode: 0=polling (polling) 1=interrupt (interrupt)
- ch_cfg: SPI channel configuration
- cs_seq0: SPI sequence ID used by cs0; 255=invalid
- cs_seq1: SPI sequence ID used by cs1; 255=invalid
- cs_seq2: SPI sequence ID used by cs2; 255=invalid
- cs_seq3: SPI sequence ID used by cs3; 255=invalid

Configures the basic parameters of SPI. After the parameters are configured, they are saved in group 1.

```shell
D-Robotics:/$ spi_test 0 13 0 1 10 2 3 255 255
[046.803972 0]Init&&Parameter setting
[046.804397 0]Test parameters configured successfully:
[046.804991 0]Test Parameter at index 0:
[046.805447 0]  spi_bus: 13
[046.805762 0]  sync_mode: ASYNC
[046.806132 0]  trans_mode: INTERRUPT
[046.806555 0]  ch_cfg: 10
[046.806859 0]  cs_seq: [2, 3, 255, 255]
```

**Operation 1: Display parameter information**

Displays all current test parameter configurations; the first group stores the custom configuration from operation 0

```bash
spi_test 1
```

```shell
D-Robotics:/$ spi_test 1
[06649.837117 0]Test Parameter at index 0:
[06649.837581 0]  spi_bus: 255
[06649.837928 0]  sync_mode: ASYNC
[06649.838327 0]  trans_mode: INTERRUPT
[06649.838772 0]  ch_cfg: 255
[06649.839123 0]  cs_seq: [255, 255, 255, 255]
[06649.839644 0]Test Parameter at index 1:
[06649.840121 0]  spi_bus: 6
[06649.840447 0]  sync_mode: ASYNC
[06649.840837 0]  trans_mode: INTERRUPT
[06649.841282 0]  ch_cfg: 0
[06649.841597 0]  cs_seq: [0, 255, 255, 255]
[06649.842096 0]Test Parameter at index 2:
[06649.842573 0]  spi_bus: 4
[06649.842899 0]  sync_mode: SYNC
[06649.843295 0]  trans_mode: POLLING
[06649.843718 0]  ch_cfg: 4
[06649.844032 0]  cs_seq: [4, 255, 255, 255]
```

**Operation 2: Execute SPI test**

```shell
spi_test 2 [bus_id] [cs_id]
```
- bus_id: SPI bus ID (optional, default 4). The busid here must exist in the parameter configuration groups (that is, the parameter configuration groups displayed by the spi_test 1 command); otherwise, the test will fail
- cs_id: Chip select ID, range 0-3 (optional, default 0; currently only cs0 testing is supported; testing cs1-3 requires code modification)

```shell
D-Robotics:/$ spi_test 2 4 0
[0323.134926 0]Using SPI Bus ID: 4, CS ID: 0
[0323.135502 0]spi channel: 4, transfer_length = 256 spi_framesize = 8
[0323.138358 0]
RxChBuf0 (256 bytes):
 | ................
 | ................
 |  !"#$%&'()*+,-./
 | 0123456789:;<=>?
 | @ABCDEFGHIJKLMNO
 | PQRSTUVWXYZ[\]^_
 | `abcdefghijklmno
 | pqrstuvwxyz{|}~.
 | ................
 | ................
 | ................
 | ................
 | ................
 | ................
 | ................
 | ................
[0323.145129 0]
TxChBuf0 (256 bytes):
 | ................
 | ................
 |  !"#$%&'()*+,-./
 | 0123456789:;<=>?
 | @ABCDEFGHIJKLMNO
 | PQRSTUVWXYZ[\]^_
 | `abcdefghijklmno
 | pqrstuvwxyz{|}~.
 | ................
 | ................
 | ................
 | ................
 | ................
 | ................
 | ................
 | ................
[0323.151786 0]=====SPI SYNC TEST SUCCESS=====

```

#### Dual Chip Select Usage Example (BMI088 Test)

The S600 MCU daughter board is equipped with a BMI088 sensor, which communicates with the MCU over the SPI13 bus, where cs0 is connected to the accelerometer (acc) and cs1 is connected to the gyroscope (gyr).

The usage and parameter parsing are as follows:

1. Initialize the BMI088 sensor
```shell
D-Robotics:/$ Bmi088_ShellInit
[Bmi088_Init] ACC+GYR initialized.
```
2. BMI088 sensor self-test

```shell
D-Robotics:/$ Bmi088_SelfTestGyr
[Bmi088_SelfTestGyr] SELF_TEST=0x12 (rdy=1 fail=0)
[Bmi088_SelfTestGyr] PASS

D-Robotics:/$ Bmi088_SelfTestAcc
ACC_RANGE=0x03 (expect 0x03)
ACC_CONF=0xAC (expect 0xA7)
[Bmi088_SelfTestAcc] self_test(+)=0x0D
[Bmi088_SelfTestAcc] x_pos=12386 mg, y_pos=12346 mg, z_pos=12851 mg
[Bmi088_SelfTestAcc] self_test(-)=0x09
[Bmi088_SelfTestAcc] x_neg=-13513 mg, y_neg=-13787 mg, z_neg=-9556 mg
[Bmi088_SelfTestAcc] dx=25899 mg, dy=26133 mg, dz=22407 mg
[Bmi088_SelfTestAcc] PASS
```

3. Read acc data multiple times
```shell
D-Robotics:/$ Bmi088_TestAcc 50
[Bmi088_TestAcc] acc_id(raw)=0x1E
[Bmi088_TestAcc] ACC RANGE readback=0x03 (expect 0x01)
ACC ax:     3 ay:    -3 az:  1378
ACC ax:0.000 ay:0.000 az:0.252
ACC ax:    -7 ay:    -7 az:  1368
ACC ax:0.001 ay:0.001 az:0.250
ACC ax:     9 ay:   -15 az:  1379
ACC ax:0.001 ay:0.002 az:0.252
ACC ax:    -1 ay:    -8 az:  1383
ACC ax:0.000 ay:0.001 az:0.253
ACC ax:   -65 ay:    16 az:  1356
ACC ax:0.011 ay:0.002 az:0.248
ACC ax:   113 ay:   -88 az:  2027
....
```

4. Read gyr data multiple times
```shell
D-Robotics:/$ Bmi088_TestGyr 50
[Bmi088_TestGyr] gyr_id(raw)=0x0F
[Bmi088_TestGyr] GYR RANGE readback=0x03 (expect 0x03)
GYR gx:    22 gy:    13 gz:   -14
GYR gx:0.167 gy:0.099 gz:0.106
GYR gx:    78 gy:    61 gz:  1114
GYR gx:0.595 gy:0.465 gz:8.499
GYR gx:    89 gy:   120 gz:  1197
GYR gx:0.679 gy:0.915 gz:9.132
GYR gx:    69 gy:   102 gz:   853
GYR gx:0.526 gy:0.778 gz:6.507
GYR gx:  -321 gy:  -538 gz:  1482
GYR gx:-2.449 gy:-4.104 gz:11.306
```
</DocScope>

### Configuration File Description{#spi_config}

The configuration file `Spi_PBcfg.c` stores the SPI driver configuration. `Spi_ConfigType` is the top-level container that organizes all configuration information (channels, jobs, sequences, hardware units, etc.) into a complete configuration set used to initialize the SPI driver.

```c
/**
 * @struct Spi_ConfigType
 * @NO{S01E17C01}
 * @brief This is the top level structure containing all the
 *         needed parameters for the SPI Handler Driver.
 */
typedef struct
{
    uint32 SpiCoreUse;                                  /**< CoreID used*/
    const Spi_ChannelCfgArray *ChannelCfgArrayPtr;      /**< Pointer to Array of channels defined in the configuration.*/
    const Spi_JobCfgArray *JobCfgArrayPtr;              /**< Pointer to Array of jobs defined in the configuration.*/
    const Spi_SeqCfgArray *SeqCfgArrayPtr;              /**< Pointer to Array of sequences defined in the configuration.*/
    const Spi_HwCfgArray *HwCfgPtr;                     /**< External device unit attributes.*/
    const Spi_PhyCfgArray *PhyCfgPtr;                   /**< Pointer to Array of device instances.*/
    Spi_ChannelType SpiMaxChannel;                      /**< Number of channels defined in the configuration.*/
    Spi_JobType SpiMaxJob;                              /**< Number of jobs defined in the configuration.*/
    Spi_SequenceType SpiMaxSequence;                    /**< Number of sequences defined in the configuration.*/
    Spi_HwNumType SpiMaxHwNum;                          /**< Number of Spi HW defined in the configuration.*/
#if (SPI_DISABLE_DEM_REPORT_ERROR_STATUS == STD_OFF)
    const Mcal_DemErrorType SpiErrorHwCfg;        /**< SPI Driver DEM Error: SPI_E_HARDWARE_ERROR.*/
#endif
} Spi_ConfigType;
```
**Member Descriptions**

1. **SpiCoreUse**: Specifies which CPU core can use this SPI configuration; single-core systems can leave it unchanged
2. **ChannelCfgArrayPtr**: Points to an array containing all Spi_ChannelCfg configurations. This array defines the attributes of all available SPI channels (Channel) in the system, such as buffer type (IB/EB), frame size, default value, buffer pointer, etc.
3. **JobCfgArrayPtr**: Points to an array containing all Spi_JobCfg configurations. This array defines the attributes of all available SPI jobs (Job) in the system, such as the included channel list, notification function, priority, associated physical unit (HWUnit), etc.
4. **SeqCfgArrayPtr**: Points to an array containing all Spi_SeqCfg configurations. This array defines the attributes of all available SPI sequences (Sequence) in the system, such as the included job list, notification function, whether interrupts are allowed, etc.
5. **HwCfgPtr**: Points to an array containing all Spi_HwCfg configurations. This array defines the hardware attributes of all external devices (External Device) in the system, mainly communication-related parameters (such as baud rate, clock polarity, chip select, etc.)
6. **PhyCfgPtr**: Points to an array containing all Spi_PhyCfgType configurations. This array defines the basic operating modes and characteristics of all physical SPI hardware units (Physical SPI Unit, PhyUnit) in the system (such as master/slave mode, DMA usage, transfer mode, etc.).
7. **SpiMaxChannel**: Total number of channels defined in the configuration. Used for internal array size allocation and boundary checks in the driver
8. **SpiMaxJob**: Total number of jobs defined in the configuration. Used for internal array size allocation and boundary checks in the driver
9. **SpiMaxSequence**: Total number of sequences defined in the configuration. Used for internal array size allocation and boundary checks in the driver
10. **SpiMaxHwNum**: Number of physical SPI hardware units (PhyUnit) involved in the configuration. Used for internal array size allocation and boundary checks in the driver
11. **SpiErrorHwCfg**: Report parameters for configuring SPI hardware errors

**Association Relationships Between Members**

Applications usually start a transfer by calling `Spi_AsyncTransmit()` or `Spi_SyncTransmit()` with a sequence ID. Therefore, the sequence is the entry point for direct user interaction. Its simplified entity relationship with channels, jobs, hardware configuration, and physical unit configuration is as follows:

 ```mermaid
erDiagram
    SPI_SEQUENCE ||--o{ SPI_JOB : contains
    SPI_JOB ||--|| SPI_HWUNIT : uses
    SPI_JOB ||--|| SPI_EXTERNAL_DEVICE : configures
    SPI_JOB ||--o{ SPI_CHANNEL : includes

    SPI_SEQUENCE {
        uint8 NumJobs
        array JobIndexList
    }
    SPI_JOB {
        uint8 NumChannels
        array ChannelIndexList
        enum HWUnit
        ptr HwCfgPtr
    }
    SPI_CHANNEL {
        uint16 FrameSize
        uint16 Length
        ptr BufferDescriptor
    }
    SPI_HWUNIT {
        uint8 Instance "0~5"
        bool SlaveMode
        string TransferMode
    }
    SPI_EXTERNAL_DEVICE {
        uint8 Instance
        ptr IpCfg
    }
```


`SPI_HWUNIT` and `SPI_EXTERNAL_DEVICE` both need to be associated with a hardware instance (Instance), which determines which SPI interface is used for communication. The bold **SPI BusId**, **HWUnit**, and **Instance** columns in the table below show the mapping between SPI sequence configuration (SPI SeqCfg) and the corresponding hardware resources.

<DocScope products="RDK S100">

The S100 platform MCU domain provides a total of 6 SPI controllers (SPI2~SPI7); SPI numbering in the MCU domain starts from SPI2.

| **SPI SeqCfg** | **SPI BusId**  | **HWUnit**  | **Instance**  | **SPI Baudrate** | **SPI Cs** | **Frame size**|
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SpiSequence_0 | SPI2 | CSIB0 | 0 | 2000000 | CS0 | 16 bit |
| SpiSequence_1 | SPI3 | CSIB1 | 1 | 2000000 | CS0 | 16 bit |
| SpiSequence_2 | SPI4 | CSIB2 | 2 | 1000000 | CS0 | 8 bit |
| SpiSequence_3 | SPI5 | CSIB3 | 3 | 1000000 | CS0 | 8 bit |
| SpiSequence_4 | SPI5 | CSIB3 | 3 | 1000000 | CS0 | 16 bit |
| SpiSequence_5 | SPI6 | CSIB4 | 4 | 1000000 | CS0 | 8 bit |
| SpiSequence_6 | SPI7 | CSIB5 | 5 | 1000000 | CS0 | 8 bit |
| SpiSequence_7 | SPI2 | CSIB0 | 0 | 2000000 | CS1 | 16 bit |
| SpiSequence_8 | SPI3 | CSIB1 | 1 | 2000000 | CS1 | 16 bit |
| SpiSequence_9 | SPI4 | CSIB2 | 2 | 1000000 | CS1 | 8 bit |
| SpiSequence_10 | SPI5 | CSIB3 | 3 | 1000000 | CS1 | 8 bit |
| SpiSequence_11 | SPI5 | CSIB3 | 3 | 1000000 | CS1 | 16 bit |
| SpiSequence_12 | SPI6 | CSIB4 | 4 | 1000000 | CS1 | 8 bit |
| SpiSequence_13 | SPI7 | CSIB5 | 5 | 1000000 | CS1 | 8 bit |

</DocScope>
<DocScope products="RDK S600">

The S600 platform MCU domain provides a total of 8 SPI controllers (SPI4, SPI5, SPI6, SPI8, SPI10, SPI11, SPI12, SPI13). The MCU domain factory configuration involves controllers such as SPI4, SPI6, and SPI13, where SPI13 is used to connect the BMI088 sensor on the MCU daughter board.

| **SPI SeqCfg** | **SPI BusId**  | **HWUnit**  | **Instance**  | **SPI Baudrate** | **SPI Cs** | **Frame size**|
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SpiSequence_0 | SPI6 | CSIB2 | 2 | 2000000 | CS0 | 16 bit |
| SpiSequence_1 | SPI6 | CSIB2 | 2 | 2000000 | CS1 | 16 bit |
| SpiSequence_2 | SPI13 | CSIB9 | 9 | 1000000 | CS0 | 8 bit |
| SpiSequence_3 | SPI13 | CSIB9 | 9 | 1000000 | CS1 | 8 bit |
| SpiSequence_4 | SPI4 | CSIB0 | 0 | 1000000 | CS0 | 8 bit |
| SpiSequence_5 | SPI4 | CSIB0 | 0 | 1000000 | CS1 | 8 bit |

</DocScope>

:::tip
The MCU1 SPI factory default parameters are based on the Spi_PBcfg.c configuration file and are subject to a certain timeliness, but they usually do not change.
:::



### Application Programming Interface

#### Spi_Init

**Function Prototype**

```c
void Spi_Init(const Spi_ConfigType *ConfigPtr);
```

**Description**

Initializes the SPI driver. According to the top-level configuration structure pointed to by `ConfigPtr`, initializes all internal variables and SPI hardware units. When `NULL` is passed, the default configuration in `Spi_PBcfg.c` is used. The application layer must call this function to complete initialization before calling other SPI APIs.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ConfigPtr | `const Spi_ConfigType *` | No | NULL | Pointer to the SPI top-level configuration structure; NULL uses the default configuration |

**Return Value**

None.

#### Spi_DeInit

**Function Prototype**

```c
Std_ReturnType Spi_DeInit(void);
```

**Description**

De-initializes the SPI driver. Restores all SPI hardware units to the reset state and disables interrupts. After calling, `Spi_Init` must be called again before use.

**Parameters**

None.

**Return Value**

- `E_OK`: De-initialization succeeded
- `E_NOT_OK`: De-initialization failed

#### Spi_WriteIB

**Function Prototype**

```c
Std_ReturnType Spi_WriteIB(Spi_ChannelType Channel, const Spi_DataBufferType *DataBufferPtr);
```

**Description**

Writes send data into the buffer of the specified IB (Internal Buffer) channel in preparation for subsequent transfers.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Spi_ChannelType` (uint8) | Yes | — | SPI channel ID |
| DataBufferPtr | `const Spi_DataBufferType *` | Yes | — | Pointer to the buffer containing the data to be sent |

**Return Value**

- `E_OK`: Writing to the IB buffer succeeded
- `E_NOT_OK`: Writing to the IB buffer failed


#### Spi_AsyncTransmit

**Function Prototype**

```c
Std_ReturnType Spi_AsyncTransmit(Spi_SequenceType Sequence);
```

**Description**

Asynchronously starts data transfer of the specified sequence. The function returns immediately, and the application layer is notified through a notification callback when the transfer completes.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Sequence | `Spi_SequenceType` (uint8) | Yes | — | SPI sequence ID |

**Return Value**

- `E_OK`: Transfer command accepted
- `E_NOT_OK`: Transfer command not accepted

#### Spi_ReadIB

**Function Prototype**

```c
Std_ReturnType Spi_ReadIB(Spi_ChannelType Channel, Spi_DataBufferType *DataBufferPtr);
```

**Description**

Synchronously reads received data of the specified IB channel into the target buffer.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Spi_ChannelType` (uint8) | Yes | — | SPI channel ID |
| DataBufferPtr | `Spi_DataBufferType *` | Yes | — | Output parameter; pointer to the buffer that stores received data |

**Return Value**

- `E_OK`: Read succeeded
- `E_NOT_OK`: Read failed

#### Spi_SetupEB

**Function Prototype**

```c
Std_ReturnType Spi_SetupEB(Spi_ChannelType Channel, const Spi_DataBufferType *SrcDataBufferPtr,
                            Spi_DataBufferType *DesDataBufferPtr, Spi_NumberOfDataType Length);
```

**Description**

Sets the send/receive buffers and data length for the specified EB (External Buffer) channel, for transfer scenarios using external buffers.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Channel | `Spi_ChannelType` (uint8) | Yes | — | SPI channel ID |
| SrcDataBufferPtr | `const Spi_DataBufferType *` | Yes | — | Pointer to the send data buffer |
| DesDataBufferPtr | `Spi_DataBufferType *` | Yes | — | Output parameter; pointer to the receive data buffer |
| Length | `Spi_NumberOfDataType` | Yes | — | Number of data elements to be transferred |

**Return Value**

- `E_OK`: EB buffer setup succeeded
- `E_NOT_OK`: EB buffer setup failed

#### Spi_GetStatus

**Function Prototype**

```c
Spi_StatusType Spi_GetStatus(void);
```

**Description**

Returns the current status of the SPI driver software module.

**Parameters**

None.

**Return Value**

Returns a `Spi_StatusType` enumeration value:
- `SPI_UNINIT`(0): Driver not initialized
- `SPI_IDLE`(1): Driver idle, with no transfer in progress
- `SPI_BUSY`(2): Driver is executing a transfer

#### Spi_GetJobResult

**Function Prototype**

```c
Spi_JobResultType Spi_GetJobResult(Spi_JobType Job);
```

**Description**

Returns the latest transfer result of the specified Job.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Job | `Spi_JobType` (uint16) | Yes | — | SPI job ID; an invalid ID returns an undefined result |

**Return Value**

Returns a `Spi_JobResultType` enumeration value indicating the transfer result of the Job.

#### Spi_GetSequenceResult

**Function Prototype**

```c
Spi_SeqResultType Spi_GetSequenceResult(Spi_SequenceType Sequence);
```

**Description**

Returns the latest transfer result of the specified Sequence.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Sequence | `Spi_SequenceType` (uint8) | Yes | — | SPI sequence ID; an invalid ID returns an undefined result |

**Return Value**

Returns a `Spi_SeqResultType` enumeration value indicating the transfer result of the Sequence.

#### Spi_GetVersionInfo

**Function Prototype**

```c
void Spi_GetVersionInfo(Std_VersionInfoType *versioninfo);
```

**Description**

Returns the version information of the SPI driver module, including module ID, vendor ID, and version number.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| versioninfo | `Std_VersionInfoType *` | Yes | — | Output parameter; pointer to the variable that stores version information |

**Return Value**

None (the version information is returned through the `versioninfo` output parameter).

#### Spi_SyncTransmit

**Function Prototype**

```c
Std_ReturnType Spi_SyncTransmit(Spi_SequenceType Sequence);
```

**Description**

Synchronously starts data transfer of the specified sequence. The function blocks until the transfer completes before returning.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Sequence | `Spi_SequenceType` (uint8) | Yes | — | SPI sequence ID |

**Return Value**

- `E_OK`: Transfer command accepted
- `E_NOT_OK`: Transfer command not accepted

#### Spi_GetHWUnitStatus

**Function Prototype**

```c
Spi_StatusType Spi_GetHWUnitStatus(Spi_HWUnitType HWUnit);
```

**Description**

Returns the status of the specified SPI hardware unit (peripheral).

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| HWUnit | `Spi_HWUnitType` (uint8) | Yes | — | SPI hardware unit ID |

**Return Value**

Returns a `Spi_StatusType` enumeration value:
- `SPI_UNINIT`(0): The hardware unit is not initialized
- `SPI_IDLE`(1): The hardware unit is idle
- `SPI_BUSY`(2): The hardware unit is transferring

#### Spi_Cancel

**Function Prototype**

```c
void Spi_Cancel(Spi_SequenceType Sequence);
```

**Description**

Cancels the ongoing transfer of the specified sequence. When a transfer exception occurs, the SPI state machine does not reset automatically; this function must be called to reset the transfer state machine.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Sequence | `Spi_SequenceType` (uint8) | Yes | — | SPI sequence ID |

**Return Value**

None.

#### Spi_SetAsyncMode

**Function Prototype**

```c
Std_ReturnType Spi_SetAsyncMode(Spi_AsyncModeType Mode);
```

**Description**

Sets the mechanism mode of SPI asynchronous transfer (interrupt mode or polling mode). It only needs to be configured once after INIT; repeated calls will cause transfer exceptions.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Mode | `Spi_AsyncModeType` | Yes | — | Asynchronous mode: `SPI_INTERRUPT` interrupt mode / `SPI_POLLING` polling mode |

**Return Value**

- `E_OK`: Setting command accepted
- `E_NOT_OK`: Setting command not accepted

#### Spi_MainFunction_Handling

**Function Prototype**

```c
void Spi_MainFunction_Handling(void);
```

**Description**

Polls interrupts associated with SPI hardware units to advance the transfer state machine. It needs to be called periodically in polling asynchronous mode.

**Parameters**

None.

**Return Value**

None.

## Debugging

- **Transmit/receive self-test**: Before running the `SpiTest_Mul_cs` / `spi_test` loopback test, short MISO and MOSI of the corresponding channel and compare whether the sent and received data match (`check data success` in the log indicates a pass).
- **Configuration check**: The application-layer configuration and the low-level `Spi_PBcfg.c` configuration should be consistent; otherwise, transfer errors will occur.
- **Register check**: Use the sequence configuration table to verify that SPI BusId, HWUnit, Instance, baud rate, and chip select are consistent with the target configuration.

## FAQ

### SPI transfer error — application-layer configuration inconsistent with low-level configuration

**Cause**: The application-layer configuration (baud rate, data width, chip select, etc.) is inconsistent with the low-level `Spi_PBcfg.c` configuration.

**Solution**: Verify the application-layer configuration and low-level configuration and keep them consistent, then retry.

### CS pin briefly pulled high during non-DMA transmission

**Cause**: When system load is high, the SPI interrupt response is delayed, preventing the SPI FIFO from being written in time.

**Solution**: It is recommended to switch to DMA transfer mode, which uses hardware to handle data movement automatically.
