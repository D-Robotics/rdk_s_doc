---
sidebar_position: 4
title: "UART User Guide"
description: "UART User Guide"
---

# UART User Guide

## Overview

This document describes the use of the MCU-side UART driver, including hardware capabilities, software architecture, code paths, usage examples, and application interfaces.

- **Positioning**: Helps users develop UART transmission and reception on the MCU.
- **Target audience**: Advanced customization developers who need to develop UART communication functions.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](01_basic_information.md).
- **Relationship with other modules**: UART channels may be occupied by IPC pass-through; see [FAQ](#faq). For the Acore-side UART driver, see [UART Driver Debugging Guide](../04_driver_development/02_driver_uart_dev.md).

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Hardware Support

The UART count described in this document is the number of UARTs in the MCU domain, corresponding to the "MCU domain" row in the datasheet overview (3x UART for S100 and 4x UART for S600). Main-domain UARTs available on the Acore/Linux side (4 channels for S100 and 8 channels for S600) are out of scope of this guide; see [UART Driver Debugging Guide](../04_driver_development/02_driver_uart_dev.md).

:::info Note
The channel count is the total number of SoC MCU-domain UARTs; actual board availability is subject to the schematic.

<DocScope products="RDK S100">
S100: UART4 is fixed as the debug console and cannot be remultiplexed; UART5 is the channel exposed for users (J22); UART6 is multiplexed on LIN2 pins and is not exposed on the development board in the current hardware version; it is for reference only when porting to custom hardware.
</DocScope>
<DocScope products="RDK S600">
S600: UART8 is fixed as the debug console and cannot be remultiplexed; UART10 and UART11 are the channels exposed for users (J18); UART9 is not exposed on the development board in the current hardware version; it is for reference only when porting to custom hardware.
</DocScope>
:::

### Resources and Default Configuration

<DocScope products="RDK S100">

The MCU domain has 3 UARTs in total, namely UART4~UART6. Among them, UART4 is used as the debug console (shared by MCU0 and MCU1). The default configuration is as follows:

| **Configuration Item**         | **uart4** | **uart5** | **uart6** |
|--------------------|-----------|-----------|-----------|
| Channel Identifier         | Uart_Channel0 | Uart_Channel1 | Uart_Channel2 |
| Baud Rate             | 921600    | 921600    | 921600    |
| Parity Bit             | None        | None        | None        |
| Stop Bit             | 1 bit      | 1 bit       | 1 bit       |
| Data Bit             | 8 bits      | 8 bits      | 8 bits      |
| Asynchronous interface TX/RX mode   | Interrupt      | Interrupt       | Interrupt      |

</DocScope>
<DocScope products="RDK S600">

The MCU domain has 4 UARTs in total, namely UART8~UART11. Among them, UART8 is used as the debug console (shared by MCU0 and MCU1). The default configuration is as follows:

| **Configuration Item**     | **uart8**     | **uart9**     | **uart10**    | **uart11**    |
|----------------|---------------|---------------|---------------|---------------|
| Channel Identifier     | Uart_Channel0 | Uart_Channel1 | Uart_Channel2 | Uart_Channel3 |
| Baud Rate         | 921600        | 921600        | 921600        | 921600        |
| Parity Bit         | None            | None            | None            | None            |
| Stop Bit         | 1 bit          | 1 bit           | 1 bit          | 1 bit           |
| Data Bit         | 8 bits          | 8 bits          | 8 bits          | 8 bits          |
| Asynchronous interface TX/RX mode | Interrupt          | Interrupt           | **DMA**           | **DMA**           |

:::note Note
The asynchronous interfaces of UART10 and UART11 use DMA for TX/RX by default. When using DMA, the start addresses of the transmit and receive buffers provided by the application layer must be 64-byte aligned. If the addresses are not aligned, the DMA configuration fails, but the interface still returns `E_OK`, manifesting as data not being sent. When troubleshooting, check buffer alignment first.

The synchronous interface always uses polling for TX/RX and is not affected by this configuration.
:::

</DocScope>

### Hardware Capabilities

- Supports common baud rates such as 4800, 9600, 38400, 115200, and 921600
- Supports 5-8 data bit configuration
- Supports parity configuration
- Supports 1, 1.5, and 2 stop bit configuration
- Supports DMA mode


## Software Architecture

- UART APP: Application layer code for UART.
- UART Interface: Interface layer code for UART, providing standardized UART operation interfaces.
- UART LLD: Low-level driver code for UART, directly operating hardware registers, implementing core functions such as asynchronous/synchronous transmission, interrupt handling, and FIFO management.
- UART PBcfg: PB configuration file for UART, used for peripheral configuration parameters.
- Hardware: UART hardware.


<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu_uart.png" alt="MCU Software Architecture Diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />



## Code Path

```bash
# Driver source code:
McalCdd/Uart/inc/Uart.h                    # Public API interfaces
McalCdd/Uart/inc/Uart_Lld.h                # Low-level hardware operation function declarations
McalCdd/Uart/inc/Uart_Private.h            # Private interfaces (Uart_Putc, Uart_Getc, etc.)
McalCdd/Uart/src/Uart.c                    # Public API implementation
McalCdd/Uart/src/Uart_Lld.c                # Low-level hardware operation implementation, configures registers directly
Platform/Schm/SchM_Uart.h                  # Access permissions and resource protection
McalCdd/Common/Register/inc/Uart_Register.h # Register address and bit field definitions

# Board configuration source code (gen_xxxx, see explanation below):
Config/McalCdd/gen_xxxx/Uart/inc/Uart_Cfg.h
Config/McalCdd/gen_xxxx/Uart/inc/Uart_PBcfg.h
Config/McalCdd/gen_xxxx/Uart/inc/Uart_Board.h
Config/McalCdd/gen_xxxx/Uart/src/Uart_PBcfg.c

# Sample source code:
samples/Uart/src/Uart_Test.c
```

<DocScope products="RDK S100">
The `gen_xxxx` above is `gen_s100_sip_B_mcu1` (MCU1 side) or `gen_s100_sip_B` (MCU0 side).
</DocScope>
<DocScope products="RDK S600">
The `gen_xxxx` above is `gen_s600_md_mcu1` (MCU1 side) or `gen_s600_md` (MCU0 side).
</DocScope>

## Application Sample

<DocScope products="RDK S100">

The S100 development board exposes UART5 for user development and learning. The PIN is located at the `MCU Expansion Header (J22)` on the `Main Board`.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_mainboard_interface.png" alt="Usage Example Photo" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::tip
UART5 shares the same channel with IPC pass-through, and the two cannot be enabled at the same time. This channel is not occupied by default at factory and can be tested directly; if IPC pass-through was previously enabled, release it before testing.

Use `ipcbox_set_mode debug` to check the occupancy status. If the row containing `uart` shows `Enable`, it is occupied:

```bash
D-Robotics:/$ ipcbox_set_mode debug
[012813.038216 0]IpcBox_set_mode:217 Module: runcmd, Enable
[012813.038708 0]IpcBox_set_mode:217 Module: uart, Disable
[012813.039359 0]IpcBox_set_mode:217 Module: spi, Disable
[012813.039999 0]IpcBox_set_mode:217 Module: i2c, Disable
```

Execute the following command on the MCU control terminal to release it; if it was not occupied, the command reports that it is already released:

```bash
D-Robotics:/$ ipcbox_set_mode uart 0
[012865.816457 0]IpcBox_set_mode:249 uart processing disabled
[012865.816972 0]IpcBox_UartDeinit:247 uart is already deinitialized
```
:::


- Syntax format
    - `test_id`: Test case ID (required)
    - `bus`: UART bus number (optional, used by some test cases)
    - `baudrate`: Baud rate setting (optional, used by some test cases)
    - `parity`: Parity setting (optional, used by some test cases)
    - `stopbit`: Stop bit setting (optional, used by some test cases)
    - `databits`: Data bit setting (optional, used by some test cases)
```text
uarttest <test_id> [bus] [baudrate] [parity] [stopbit] [databits]
```

- `uarttest 0 5 921600 0 1 8` Configure and initialize the specified UART channel

```bash
D-Robotics:/$ uarttest 0 5 921600 0 1 8
[057.876445 0]g_UartTest updated:
[057.876655 0]  HwChannel: 1
[057.876980 0]  BaudRate: 921600
[057.877349 0]  Parity: 0
[057.877642 0]  StopBit: 1
[057.877946 0]  DataBits: 8
[057.878267 0]Init Uart 1
[057.878557 0]set data bit success!
[057.878969 0]set stop bit success!
[057.879379 0]UART configuration test passed!
```

- `uarttest 1` Initialize the default UART configuration (default channel is UART5)

- `uarttest 2` Receive data, test UART receive function
Here, a serial assistant (configuration: 921600 baud rate 8-N-1) is used to send data to the MCU
```bash
D-Robotics:/$ uarttest 2
Rx: 0 1 2 3 4 5 6 7 8 9 a b c d e f 10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e 2f 30 31 32 33 34 35 36 37 38 39 3a 3b 3c 3d 3e 3f 41 42 43 44 45
[0359.598869 0]AsyncSend & ASyncReceive test pass!
```

- `uarttest 3` Send data, test UART transmit function
```bash

D-Robotics:/$ uarttest 3
Tx: 0 1 2 3 4 5 6 7 8 9 a b c d e f 10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e 2f 30 31 32 33 34 35 36 37 38 39 3a 3b 3c 3d 3e 3f 41 42 43 44 45
```

- `uarttest 4` Loopback test, testing both transmit and receive functions simultaneously. Note to connect the RX pin to the TX pin

```bash
D-Robotics:/$ uarttest 4
Tx: 0 1 2 3 4 5 6 7 8 9 a b c d e f 10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e 2f 30 31 32 33 34 35 36 37 38 39 3a 3b 3c 3d 3e 3f 41 42 43 44 45
Rx: 0 1 2 3 4 5 6 7 8 9 a b c d e f 10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e 2f 30 31 32 33 34 35 36 37 38 39 3a 3b 3c 3d 3e 3f 41 42 43 44 45
[012993.519564 0]SyncSend & AsyncReceive test pass!
```

When the RX and TX pins are not shorted, the loopback test fails:

```bash
D-Robotics:/$ uarttest 4
Tx: 0 1 2 3 4 5 6 7 8 9 a b c d e f 10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e 2f 30 31 32 33 34 35 36 37 38 39 3a 3b 3c 3d 3e 3f 41 42 43 44 45
[094.534092 0]SyncSend & AsyncReceive test fail!
```
</DocScope>
<DocScope products="RDK S600">

The S600 development board exposes UART10 and UART11 for user development and learning. The PINs are located at the `UART 接口（MAIN&MCU）(J18)` on the `Main Board`. This connector also exposes 2 Main-domain UARTs.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_s600_v0p1_mainboard_interface.png" alt="RDK S600 Mainboard Interface Diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

:::tip
UART11 shares the same channel with IPC pass-through, and the two cannot be enabled at the same time. This channel is not occupied by default at factory and can be tested directly; if IPC pass-through was previously enabled, release it before testing. UART10 has no such restriction.

Use `ipcbox_set_mode debug` to check the occupancy status. If the row containing `uart` shows `Enable`, it is occupied. After confirming it is occupied, execute `ipcbox_set_mode uart 0` on the MCU control terminal to release it, then retry. The command output format is the same as on S100; see the S100 section example above.
:::


- Syntax format
    - `test_id`: Test case ID (required)
    - `bus`: UART bus number (optional, used by some test cases)
    - `baudrate`: Baud rate setting (optional, used by some test cases)
    - `parity`: Parity setting (optional, used by some test cases)
    - `stopbit`: Stop bit setting (optional, used by some test cases)
    - `databits`: Data bit setting (optional, used by some test cases)
```text
uarttest <test_id> [bus] [baudrate] [parity] [stopbit] [databits]
```



- `uarttest 0 11 921600 0 1 8` Configure and initialize the specified UART channel

```bash
D-Robotics:/$ uarttest 0 11 921600 0 1 8
[016552.712366 0]g_UartTest updated:
[016552.712385 0]  HwChannel: 3
[016552.712443 0]  BaudRate: 921600
[016552.712845 0]  Parity: 0
[016552.713170 0]  StopBit: 1
[016552.713506 0]  DataBits: 8
[016552.713859 0]Init Uart 3
[016552.714181 0]set data bit success!
[016552.714625 0]set stop bit success!
[016552.715069 0]UART configuration test passed!
```

- `uarttest 1` Initialize the default UART configuration

```bash
D-Robotics:/$ uarttest 1
[016634.087968 0]Init Uart 3
[016634.087987 0]set data bit success!
[016634.088047 0]set stop bit success!
[016634.088491 0]UART configuration test passed!

```


- `uarttest 2` Receive data, test UART receive function
Here, a serial assistant (configuration: 921600 baud rate 8-N-1) is used to send data to the MCU
```bash
D-Robotics:/$ uarttest 2
Rx: 12 32 34 53 46 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
[0268.494060 0]AsyncSend & ASyncReceive test pass!

```

- `uarttest 3` Send data, test UART transmit function
```bash

D-Robotics:/$ uarttest 3
Tx: 0 1 2 3 4 5 6 7 8 9 a b c d e f 10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e 2f 30 31 32 33 34 35 36 37 38 39 3a 3b 3c 3d 3e 3f 41 42 43 44 45
```

- `uarttest 4` Loopback test, testing both transmit and receive functions simultaneously. Note to connect the RX pin to the TX pin


```bash
D-Robotics:/$ uarttest 4
Tx: 0 1 2 3 4 5 6 7 8 9 a b c d e f 10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e 2f 30 31 32 33 34 35 36 37 38 39 3a 3b 3c 3d 3e 3f 41 42 43 44 45
Rx: 0 1 2 3 4 5 6 7 8 9 a b c d e f 10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e 2f 30 31 32 33 34 35 36 37 38 39 3a 3b 3c 3d 3e 3f 41 42 43 44 45
[016668.173248 0]SyncSend & AsyncReceive test pass!
```
</DocScope>


## Application Interface

### Uart_Init

**【Function Prototype】**

`void Uart_Init(void)`

**【Function Description】**

Initializes the UART subsystem driver and configures all configured UART channels. Must be called before other interfaces.

**【Parameters】**

None

**【Return Value】**

None

---

### Uart_Deinit

**【Function Prototype】**

`void Uart_Deinit(void)`

**【Function Description】**

De-initializes the UART subsystem driver and releases the occupied channel resources.

**【Parameters】**

None

**【Return Value】**

None

---

### Uart_BaudSet

**【Function Prototype】**

`Std_ReturnType Uart_BaudSet(uint8 Channel, Uart_BaudrateType Baudrate)`

**【Function Description】**

Configures the baud rate of the specified UART channel.

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `Baudrate` | `Uart_BaudrateType` | Yes | Target baud rate; supports 4800, 9600, 19200, 38400, 57600, 115200, 230400, 460800, 921600, 4000000 |

**【Return Value】**

| Return Value | Description |
|---|---|
| `E_OK` | Set succeeded |
| `E_NOT_OK` | Set failed: module not initialized, channel number out of range, or channel not configured |

---

### Uart_BaudGet

**【Function Prototype】**

`Std_ReturnType Uart_BaudGet(uint8 Channel, uint32 *Baudrate)`

**【Function Description】**

Gets the current baud rate of the specified UART channel.

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `Baudrate` | `uint32 *` | Yes | Output parameter, used to return the current baud rate |

**【Return Value】**

| Return Value | Description |
|---|---|
| `E_OK` | Get succeeded |
| `E_NOT_OK` | Get failed: module not initialized, channel number out of range, or channel not configured |

---

### Uart_SetDatabits

**【Function Prototype】**

`Std_ReturnType Uart_SetDatabits(uint8 Channel, uint8 Databits)`

**【Function Description】**

Configures the data bits of the specified UART channel.

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `Databits` | `uint8` | Yes | Data bits; supports 5, 6, 7, 8 |

**【Return Value】**

| Return Value | Description |
|---|---|
| `E_OK` | Set succeeded |
| `E_NOT_OK` | Set failed: module not initialized, channel number out of range, or channel not configured |

---

### Uart_SetStopbit

**【Function Prototype】**

`Std_ReturnType Uart_SetStopbit(uint8 Channel, uint8 Stopbit)`

**【Function Description】**

Configures the stop bit of the specified UART channel.

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `Stopbit` | `uint8` | Yes | Stop bit: 1 means 1 bit; 2 means 2 bits. When the data bits are 5, setting 2 means 1.5 bits |

**【Return Value】**

| Return Value | Description |
|---|---|
| `E_OK` | Set succeeded |
| `E_NOT_OK` | Set failed: module not initialized, channel number out of range, or channel not configured |

---

### Uart_SetParity

**【Function Prototype】**

`Std_ReturnType Uart_SetParity(uint8 Channel, Uart_ParityType CurParity)`

**【Function Description】**

Configures the parity mode of the specified UART channel.

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `CurParity` | `Uart_ParityType` | Yes | Parity mode: `UART_PARITY_NONE` (no parity), `UART_PARITY_ODD` (odd parity), `UART_PARITY_EVEN` (even parity) |

**【Return Value】**

| Return Value | Description |
|---|---|
| `E_OK` | Set succeeded |
| `E_NOT_OK` | Set failed: module not initialized, channel number out of range, or channel not configured |

---

### Uart_StatusGet

**【Function Prototype】**

`Uart_StatusType Uart_StatusGet(uint8 Channel, uint32 *BytesTransfered, Uart_DataDirectionType TransferType)`

**【Function Description】**

Gets the TX/RX status and number of transferred bytes of the specified UART channel, used for querying the status of asynchronous transfers.

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `BytesTransfered` | `uint32 *` | Yes | Output parameter, used to return the number of transferred bytes |
| `TransferType` | `Uart_DataDirectionType` | Yes | Query direction: `UART_SEND` (send), `UART_RECEIVE` (receive) |

**【Return Value】**

Returns the channel status `Uart_StatusType`, with the following values:

| Return Value | Description |
|---|---|
| `UART_SEND_COMPLETE` | Transmission complete |
| `UART_RECEIVE_COMPLETE` | Reception complete |
| `UART_SENDING` | Sending |
| `UART_RECEIVING` | Receiving |
| `UART_SEND_TIMEOUT` | Send timeout |
| `UART_RX_TIMEOUT` | Receive timeout |
| `UART_SEND_ABORT` | Send aborted |
| `UART_RECEIVE_ABORT` | Receive aborted |
| `UART_IDLE` | Idle |
| `UART_CHANNEL_ERR` | Channel error |

---

### Uart_SyncDataTrans

**【Function Prototype】**

`Std_ReturnType Uart_SyncDataTrans(uint8 Channel, const uint8 *Buffer, uint32 BufferSize, uint32 Timeout)`

**【Function Description】**

Sends the specified length of data in synchronous (blocking) mode. The transfer is complete or has timed out when the function returns.

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `Buffer` | `const uint8 *` | Yes | Buffer of data to be sent |
| `BufferSize` | `uint32` | Yes | Length of data to be sent, in bytes |
| `Timeout` | `uint32` | Yes | Timeout, in microseconds |

**【Return Value】**

| Return Value | Description |
|---|---|
| `E_OK` | Send succeeded |
| `E_NOT_OK` | Send failed or timed out |

---

### Uart_SyncDataReceive

**【Function Prototype】**

`Std_ReturnType Uart_SyncDataReceive(uint8 Channel, uint8 *Buffer, uint32 BufferSize, uint32 Timeout)`

**【Function Description】**

Receives the specified length of data in synchronous (blocking) mode. Reception is complete or has timed out when the function returns.

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `Buffer` | `uint8 *` | Yes | Address of the receive data buffer |
| `BufferSize` | `uint32` | Yes | Length of data to be received, in bytes |
| `Timeout` | `uint32` | Yes | Timeout, in microseconds |

**【Return Value】**

| Return Value | Description |
|---|---|
| `E_OK` | Receive succeeded |
| `E_NOT_OK` | Receive failed or timed out |

---

### Uart_AsyncDataTrans

**【Function Prototype】**

`Std_ReturnType Uart_AsyncDataTrans(uint8 Channel, const uint8 *Buffer, uint32 BufferSize)`

**【Function Description】**

Starts data transmission in asynchronous (non-blocking) mode. The function returns immediately; query the transfer status through [Uart_StatusGet](#uart_statusget).

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `Buffer` | `const uint8 *` | Yes | Buffer of data to be sent |
| `BufferSize` | `uint32` | Yes | Length of data to be sent, in bytes |

**【Return Value】**

| Return Value | Description |
|---|---|
| `E_OK` | Request accepted |
| `E_NOT_OK` | Request not accepted |

---

### Uart_AsyncDataReceive

**【Function Prototype】**

`Std_ReturnType Uart_AsyncDataReceive(uint8 Channel, uint8 *Buffer, uint32 BufferSize)`

**【Function Description】**

Starts data reception in asynchronous (non-blocking) mode. The function returns immediately; query the transfer status through [Uart_StatusGet](#uart_statusget).

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `Channel` | `uint8` | Yes | UART channel identifier; see [Channel Identifiers](#channel-identifiers) for values |
| `Buffer` | `uint8 *` | Yes | Address of the receive data buffer |
| `BufferSize` | `uint32` | Yes | Length of data to be received, in bytes |

**【Return Value】**

| Return Value | Description |
|---|---|
| `E_OK` | Request accepted |
| `E_NOT_OK` | Request not accepted |

---

### Uart_GetVersionInfo

**【Function Prototype】**

`void Uart_GetVersionInfo(Std_VersionInfoType *versioninfo)`

**【Function Description】**

Gets the version information of the UART module.

**【Parameters】**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `versioninfo` | `Std_VersionInfoType *` | Yes | Output parameter, used to return the module version information |

**【Return Value】**

None

---

### Channel Identifiers

<DocScope products="RDK S100">
| Channel Identifier | Corresponding UART |
|---|---|
| `Uart_Channel0` | UART4 |
| `Uart_Channel1` | UART5 |
| `Uart_Channel2` | UART6 |
</DocScope>
<DocScope products="RDK S600">
| Channel Identifier | Corresponding UART |
|---|---|
| `Uart_Channel0` | UART8 |
| `Uart_Channel1` | UART9 |
| `Uart_Channel2` | UART10 |
| `Uart_Channel3` | UART11 |
</DocScope>


## Debugging

1. **Confirm serial port parameters**: Verify with the peer that the baud rate, data bits, stop bits, and parity match (default 921600, 8-N-1).
2. **Confirm the channel is not occupied by IPC pass-through**: The channel is not occupied by default at factory; if IPC pass-through was previously enabled, check the occupancy status with `ipcbox_set_mode debug`. When the row containing `uart` shows `Enable`, execute `ipcbox_set_mode uart 0` to release it, then retry.
3. **TX/RX self-test**: Run the TX/RX example in [Application Sample](#application-sample), and compare whether the sent and received data are consistent.
4. **Loopback test**: Short the RX pin and TX pin of the test channel, then run the loopback test to verify controller and pin connectivity.
5. **Configuration check**: Check whether the channel configuration in `Uart_PBcfg.c` and `Uart_Board.h` matches the target.
6. **Waveform verification**: Measure the TX pin waveform with an oscilloscope or logic analyzer, and verify that the measured baud rate matches the configuration.

<DocScope products="RDK S100">

S100 debugging notes:

- The debug serial port is UART4 (net name DBG_MCU_UART, connected to the board-edge debug connector).
- The channel available to users is UART5 (exposed on J22).
- The channel shared with IPC pass-through is UART5; if IPC pass-through is enabled, release it first according to step 2.
- The UART6 pins are not exposed, so the `uarttest 4` loopback test fails because the pins cannot be shorted; this is expected.

</DocScope>
<DocScope products="RDK S600">

S600 debugging notes:

- The debug serial port is UART8 (connected to the board-edge debug connector).
- The channels available to users are UART10 and UART11 (exposed on J18).
- The channel shared with IPC pass-through is UART11; if IPC pass-through is enabled, release it first according to step 2. UART10 has no such restriction.

</DocScope>

## FAQ

### UART test fails with a channel-occupied error

**Cause**: IPC pass-through occupies the UART channel, causing a conflict with the test case.

<DocScope products="RDK S100">
On S100, the occupied channel is UART5.
</DocScope>
<DocScope products="RDK S600">
On S600, the occupied channel is UART11.
</DocScope>

**Solution**: Use `ipcbox_set_mode debug` to check the occupancy status. If the row containing `uart` shows `Enable`, execute `ipcbox_set_mode uart 0` on the MCU control terminal to release the channel, then retry.

```bash
D-Robotics:/$ ipcbox_set_mode debug
[0427.611637 0]Module: uart, Enable

D-Robotics:/$ ipcbox_set_mode uart 0
[0774.571200 0]uart processing disabled
```

### Loopback test fails

**Cause**: The loopback test requires the RX pin and TX pin of the UART channel to be externally shorted; if they are not shorted, the transmitted data cannot be looped back and received.

<DocScope products="RDK S100">
On S100, the UART6 pins are not exposed and cannot be shorted, so the loopback test inevitably fails; this is expected.
</DocScope>

**Solution**: Connect the RX pin of the test channel to the TX pin, then execute `uarttest 4` again.
