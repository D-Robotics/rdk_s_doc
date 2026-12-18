---
sidebar_position: 10
title: "I2C User Guide"
description: "I2C User Guide"
---

# I2C User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the use of the MCU-side I2C driver, including hardware support, software architecture, configuration instructions, and usage examples.

- **Positioning**: Helps users communicate with peripheral devices over the I2C bus on the MCU.
- **Target audience**: Advanced customization developers who need to develop I2C master/slave communication.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](01_basic_information.md). The PORT driver must complete IO initialization first.
- **Relationship with other modules**: The SDA/SCL pins used by I2C have their functions multiplexed via the PORT driver.

<DocScope products="RDK S100">
The S100 SIP MCU domain integrates 4 I2C controllers (I2C6~I2C9). The MCU-side I2C driver manages the 4 controllers in the MCU domain and provides standard I2C bus communication: the I2C bus controller transfers information between devices connected to the bus through the serial data line (SDA) and serial clock line (SCL), and each device has a unique address. The main function of the I2C subsystem is to implement serial communication between the microcontroller and peripherals, and it can drive MIPI daughter cards, PMIC chips, and other common peripherals.

| Configuration Item | Default Value |
|---|---|
| Number of I2C controllers | 4 |
| Controller numbers | I2C6~I2C9 |
| Default speed mode | Fast Mode Plus |
</DocScope>
<DocScope products="RDK S600">
The S600 module MCU domain integrates 3 I2C controllers (I2C11, I2C13, I2C14, non-consecutive numbering). The MCU-side I2C driver manages the 3 controllers in the MCU domain and provides standard I2C bus communication: the I2C bus controller transfers information between devices connected to the bus through the serial data line (SDA) and serial clock line (SCL), and each device has a unique address. The main function of the I2C subsystem is to implement serial communication between the microcontroller and peripherals, and it can drive MIPI daughter cards, PMIC chips, and other common peripherals.

| Configuration Item | Default Value |
|---|---|
| Number of I2C controllers | 3 |
| Controller numbers | I2C11, I2C13, I2C14 |
| Default speed mode | Fast Mode / Fast Mode Plus |
</DocScope>

## Hardware Support

The I2C controller supports the following features:
- Three speed mode options (the driver currently does not support HIGH SPEED mode)
  - **Standard Mode**: 0-100 Kb/s
  - **Fast Mode & Fast Mode Plus**:
    - Fast Mode: 0-400 Kb/s
    - Fast Mode Plus: 0-1000 Kb/s
  - **High-Speed Mode**: 0-3.4 Mb/s
- Supports master/slave mode configuration
- Supports 7-bit and 10-bit addressing modes

## Software Architecture

The I2C driver uses a layered design: the application layer calls the driver through the I2C API, the driver then calls the low-level LLD to operate hardware registers directly, and the configuration is provided by PBCfg and board-level configuration.

```mermaid
flowchart LR
    App[Application layer I2c API] --> Drv["Driver layer<br/>I2c.c"]
    Drv --> LLD["Low-level driver<br/>I2c_Lld.c"]
    LLD --> Reg["Registers<br/>I2c_Register.h"]
    Drv --> PB["Configuration layer<br/>I2c_PBcfg / I2c_Board"]
```

## Code Paths

- `McalCdd/Common/Register/inc/I2c_Register.h`: Register-related content
- `McalCdd/I2c/src/I2c.c`: Driver source code
- `McalCdd/I2c/src/I2c_Lld.c`: Low-level driver source code
- `McalCdd/I2c/inc/I2c.h`: Driver header file
- `McalCdd/I2c/inc/I2c_Lld.h`: Low-level driver header file
- `Config/McalCdd/gen_s100_sip_B_mcu1/I2c/src/I2c_PBcfg.c`: PB configuration file
- `Config/McalCdd/gen_s100_sip_B_mcu1/I2c/inc/I2c_PBcfg.h`: PB configuration header file
- `Config/McalCdd/gen_s100_sip_B_mcu1/I2c/inc/I2c_Board.h`: I2C board-level configuration file
- `samples/I2c/src/I2c_Cmd.c`: I2C sample

## Development and Usage

### Initialization and Scheduling

General-purpose I/O pin initialization is outside the scope of the I2C driver. The PORT driver should complete IO initialization (Port_Init(NULL);) first, and then the I2C driver can be used. The I2C driver initialization function is I2c_Init(NULL).

### Usage Examples

<DocScope products="RDK S100">
S100 provides a set of MCU-side commands similar to the open-source i2c-tools for user debugging.
</DocScope>
<DocScope products="RDK S600">
S600 provides a set of MCU-side commands similar to the open-source i2c-tools for user debugging.
</DocScope>

<DocScope products="RDK S100">
The S100 MCU domain supports I2C6~I2C9.
</DocScope>
<DocScope products="RDK S600">
The S600 MCU domain supports I2C11, I2C13, I2C14 (non-consecutive numbering).
</DocScope>


Code path
```sh
samples/I2c/src/I2c_Cmd.c
```

Currently supported commands: i2cdetect, i2cget, i2cset.
- i2cdetect — Lists I2C buses and all devices on each bus
- i2cget — Reads the value of a register on an I2C device
- i2cset — Writes a value to a register on an I2C device

<DocScope products="RDK S100">
Test example:
```sh
D-Robotics:/$ i2cdetect 7
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:    -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- 12 -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```
</DocScope>
<DocScope products="RDK S600">
```c
D-Robotics:/$ i2cdetect 13
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:    -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- 18 -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```
</DocScope>



### Application Programming Interface

#### I2c_Init

**Function Prototype**

```c
void I2c_Init(const I2c_InitConfigType *Config);
```

**Description**

Initializes the I2C driver. Initializes the I2C channels according to the configuration structure pointed to by `Config`. When `NULL` is passed, the default configuration in `I2c_PBcfg.c` is used. The application layer must call this function before calling other I2C APIs. General IO pin initialization is outside the scope of the I2C driver and must be completed first by the PORT driver via `Port_Init(NULL)`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Config | `const I2c_InitConfigType *` | No | NULL | Pointer to the I2C configuration structure; NULL uses the default configuration |

**Return Value**

None.

#### I2c_DeInit

**Function Prototype**

```c
void I2c_DeInit(void);
```

**Description**

De-initializes the I2C driver, restoring all I2C channels to the reset state.

**Parameters**

None.

**Return Value**

None.

#### I2c_SyncDataTrans

**Function Prototype**

```c
Std_ReturnType I2c_SyncDataTrans(uint8 I2cChannel, const I2c_RequestType *RequestPtr);
```

**Description**

Synchronously sends or receives a single I2C message. The function blocks until the transfer completes and then returns.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| I2cChannel | `uint8` | Yes | — | I2C channel number |
| RequestPtr | `const I2c_RequestType *` | Yes | — | Pointer to the I2C transfer request structure |

**Return Value**

- `E_OK`: Command accepted
- `E_NOT_OK`: Command not accepted

#### I2c_SyncMultiDataTrans

**Function Prototype**

```c
Std_ReturnType I2c_SyncMultiDataTrans(uint8 I2cChannel, const I2c_RequestType *RequestPtr, uint8 I2cRequestCnt);
```

**Description**

Synchronously sends or receives multiple I2C messages. The function blocks until all messages have been transferred and then returns. It is suitable for scenarios that require multiple consecutive I2C transactions.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| I2cChannel | `uint8` | Yes | — | I2C channel number |
| RequestPtr | `const I2c_RequestType *` | Yes | — | Pointer to the array of I2C transfer requests |
| I2cRequestCnt | `uint8` | Yes | — | Number of I2C requests to be transferred |

**Return Value**

- `E_OK`: Command accepted
- `E_NOT_OK`: Command not accepted

#### I2c_AsyncDataTrans

**Function Prototype**

```c
Std_ReturnType I2c_AsyncDataTrans(uint8 I2cChannel, const I2c_RequestType *RequestPtr);
```

**Description**

Asynchronously sends or receives a single I2C message. The function returns immediately, and the application layer is notified through an asynchronous callback when the transfer completes. The asynchronous mode must first be set via `I2c_AsyncModeSet`, and a callback must be registered via `I2c_AsyncCallbackSet`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| I2cChannel | `uint8` | Yes | — | I2C channel number |
| RequestPtr | `const I2c_RequestType *` | Yes | — | Pointer to the I2C transfer request structure |

**Return Value**

- `E_OK`: Command accepted
- `E_NOT_OK`: Command not accepted

#### I2c_StatusGet

**Function Prototype**

```c
I2c_StatusType I2c_StatusGet(uint8 I2cChannel);
```

**Description**

Gets the current status of the specified I2C channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| I2cChannel | `uint8` | Yes | — | I2C channel number |

**Return Value**

Returns an `I2c_StatusType` enumeration value indicating the current status of the channel (such as `I2C_IDLE`).

#### I2c_GetVersionInfo

**Function Prototype**

```c
void I2c_GetVersionInfo(Std_VersionInfoType *versioninfo);
```

**Description**

Gets the version information of the I2C driver module.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| versioninfo | `Std_VersionInfoType *` | Yes | — | Output parameter; pointer to the variable that stores the version information |

**Return Value**

None (the version information is returned through the `versioninfo` output parameter).

#### I2c_AsyncModeSet

**Function Prototype**

```c
void I2c_AsyncModeSet(uint8 I2cChannel, uint8 I2cAsyncMode);
```

**Description**

Sets the asynchronous transfer mode for the specified I2C channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| I2cChannel | `uint8` | Yes | — | I2C channel number |
| I2cAsyncMode | `uint8` | Yes | — | Asynchronous mode value |

**Return Value**

None.

#### I2c_AsyncCallbackSet

**Function Prototype**

```c
void I2c_AsyncCallbackSet(uint8 I2cChannel, I2c_CallbackType I2cCallback);
```

**Description**

Registers the asynchronous transfer completion callback function for the specified I2C channel. The driver calls this callback when the asynchronous transfer completes.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| I2cChannel | `uint8` | Yes | — | I2C channel number |
| I2cCallback | `I2c_CallbackType` | Yes | — | Callback function pointer; the prototype is `void (*)(uint8 I2cChannel, I2c_StatusType I2cStatus)` |

**Return Value**

None.

## Debugging

- **Mount detection**: Use `i2cdetect <bus>` to list the device addresses mounted on the specified I2C bus.
- **Read/write verification**: Use `i2cget` / `i2cset` to read or write device registers and verify that the return values match expectations.
- **Configuration check**: Verify that the speed mode, master/slave mode, and addressing mode match the target device.

## FAQ

<!-- TODO(Sx): to be collected -->
