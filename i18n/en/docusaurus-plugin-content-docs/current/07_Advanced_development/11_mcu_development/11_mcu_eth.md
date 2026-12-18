---
sidebar_position: 11
title: "Eth User Guide"
description: "Hardware features, code paths, transmit/receive samples, and application programming interface of the MCU-side Ethernet driver"
---

# Eth User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the use of the MCU-side Eth (Ethernet) driver, including hardware features, code paths, transmit/receive examples, and application programming interface.

- **Positioning**: Helps users develop Ethernet data transmit/receive functionality on the MCU.
- **Target audience**: Advanced customization developers who need to develop MCU Ethernet communication.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](01_basic_information.md).
- **Relationship with other modules**: Eth relies on the MAC driver to send and receive packets, and the MCU connects to the external PHY through RGMII. PIN functions must be configured first by the Port module; see [Port User Guide](12_mcu_port/01_user_manual.md).

## Hardware Support

<DocScope products="RDK S100">

- Supports full-duplex flow control (including IEEE 802.3x Pause packets and Priority flow control)
- Supports network statistics (RMON or MIB Counters)
- Supports Ethernet packet timestamps defined by the IEEE 1588-2002/1588-2008 standards
- Supports output of a PPS pulse-per-second signal
- Supports programmable Ethernet frame length, up to 16KB

</DocScope>
<DocScope products="RDK S600">

- Supports IEEE 1588 (PTP) packet timestamps, including AVB/TSN
- Supports PPS synchronization signal input and output (`PPS_IN0`, `PPS_IN1`, `PPS_IN2`, `PPS_OUT`)
- Supports RGMII/RMII modes

</DocScope>

- The length of a single received frame (including the 14-byte Ethernet header and 4-byte FCS) must be less than or equal to the configured RX buffer length
- Transmission of data larger than the available buffer size of the controller in use is not supported; larger data must be transmitted using the Internet Protocol (IP) and Transmission Control Protocol (TCP)

The default configuration is as follows:

<DocScope products="RDK S100">

- Maximum rate: 1000Mbps
- Number of TX/RX queues (FIFOs): 2 each; hardware supports up to 6 each
- Module clock: 300MHz
- PTP clock period: 20ns
- Default data transfer mode: polling

</DocScope>
<DocScope products="RDK S600">

- Maximum rate: 1000Mbps
- Number of TX/RX queues (FIFOs): 1 each; hardware supports up to 8 each
- Module clock: 300MHz
- PTP clock period: 20ns
- Default data transfer mode: polling

</DocScope>

:::info Note
For both products, the VLAN priority mapping table `aVlanPcp2FifoIdx` is all 0 by default, meaning all 8 VLAN priorities are mapped to queue 0, and **priority-based traffic differentiation is disabled by default**. To differentiate traffic by priority, adjust the `ETH_TX_FIFO_NUM` / `ETH_RX_FIFO_NUM` macros together with `u8FifoTotalNum` and `aVlanPcp2FifoIdx` in `Eth_PBcfg.c`.
:::

## Software Architecture

The Eth driver uses a layered design: the application layer calls the driver through the Eth API, the driver completes transmit/receive via the low-level MAC driver or interrupt handling, and the configuration is provided by PBCfg.

```mermaid
flowchart LR
    App[Application layer Eth API] --> Drv["Driver layer<br/>Eth.c"]
    Drv --> Int["Interrupt handling<br/>Eth_Interrupt.c"]
    Drv --> LLD["Low-level MAC driver<br/>Mac_Lld.c"]
    LLD --> Reg["Ethernet MAC registers"]
    Drv --> Cfg["Configuration layer<br/>Eth_PBcfg / Mac_Ip_PBcfg"]
```

## Code Paths

```bash
McalCdd/Ethernet/inc              # Header files
McalCdd/Ethernet/src/Eth.c        # Provides external API interfaces
McalCdd/Ethernet/src/Eth_Interrupt.c  # Interrupt handling callback interfaces
McalCdd/Ethernet/src/Mac_Lld.c    # Wraps register control interfaces for API calls
```

Board-level configuration:

<DocScope products="RDK S100">
```bash
Config/McalCdd/gen_s100_sip_B_mcu1/Ethernet/src/Eth_PBcfg.c
    # Eth pre-compiled configuration, used for initialization attribute calls by external APIs
Config/McalCdd/gen_s100_sip_B_mcu1/Ethernet/src/Mac_Ip_PBcfg.c
    # MAC driver pre-compiled configuration, forming a static configuration dependency on Eth_PBcfg.c
```
</DocScope>
<DocScope products="RDK S600">
```bash
Config/McalCdd/gen_s600_md_mcu1/Ethernet/src/Eth_PBcfg.c
    # Eth pre-compiled configuration, used for initialization attribute calls by external APIs
Config/McalCdd/gen_s600_md_mcu1/Ethernet/src/Mac_Ip_PBcfg.c
    # MAC driver pre-compiled configuration, forming a static configuration dependency on Eth_PBcfg.c
```
</DocScope>

Sample code:

```bash
samples/Eth/Eth_Test/Eth_test.c   # Eth functional test example program
```

## Application Sample

The following uses `samples/Eth/Eth_Test/Eth_test.c` sending an ARP packet as an example:

### Data Transmission

The Eth_test.c test program sends a constructed ARP packet. Use Wireshark on a PC to capture packets and check whether the data is received correctly. The IP address is fixed by default and does not support dynamic modification.

```text
0xd4, 0xfd, 0x9b, 0xae, 0x48, 0xf5, //Sender MAC address: xx:xx:xx:xx:xx:xx  //MCU
0xC0, 0xA8, 0x01, 0x32,             //Sender IP address: 192.168.1.50
0x00, 0x00, 0x00, 0x00, 0x00, 0x00, //Target MAC address: 00:00:00:00:00:00  //PC
0xC0, 0xA8, 0x01, 0xf,             //Target IP address: 192.168.1.15
```

Pseudocode call flow:

```text
Eth_ProvideTxBuffer // Allocate buffer
Eth_Transmit // Data transmission
Eth_TxConfirmation // Release buffer
```

After system startup, only eth initialization is completed by default. Data transmission steps:

```bash
# Enable periodic calls to EthTest_Mainfunc
setvar Eth_Test 1

# eth up
setvar eth_contrMode 1
setvar eth_testCase 3

# Send ARP packets
setvar eth_testCase 14
```

### Data Reception

Print received packets through the serial port in EthIf_RxIndication. Reference:

```c
if(eth_getIngressTsFlag)
{
    eth_getIngressTsFlag = FALSE;
    Eth_GetIngressTimeStamp(CtrlIdx,DataPtr,&Eth_TimeQual,&Eth_TimeStamp);
    if(Eth_TimeStamp.secondsHi!=0 || Eth_TimeStamp.nanoseconds!=0)
    {
        eth_checkIngressTsFlg=TRUE;
    }
}

if (count % 100 == 0) {
    LogSync("Eth packet is received, FrameType: %x, IsBroadcast: %s\r\n", FrameType, (IsBroadcast==TRUE)?"TRUE":"FALSE");
    LogSync("DstMac: %x-%x-%x-%x-%x-%x\r\n", *(DataPtr-14),*(DataPtr-13),*(DataPtr-12),*(DataPtr-11),*(DataPtr-10),*(DataPtr-9));
    LogSync("SrcMac: %x-%x-%x-%x-%x-%x\r\n", PhysAddrPtr[0],PhysAddrPtr[1],PhysAddrPtr[2],PhysAddrPtr[3],PhysAddrPtr[4],PhysAddrPtr[5]);
}
count++;
if(FrameType==0x800)
{
    LogSync("IP header checksum:%x,%x\r\n",DataPtr[10],DataPtr[11]);
    if(DataPtr[9]==0x11)//UDP
    {
        LogSync("UDP checksum:%x,%x\r\n",DataPtr[26],DataPtr[27]);
        eth_checkCksFlg=TRUE;
    }
    else if(DataPtr[9]==0x6)//tcp
    {
        LogSync("TCP checksum:%x,%x\r\n",DataPtr[36],DataPtr[37]);
        eth_checkCksFlg=TRUE;
    }
}
```

## Application Programming Interface

### Eth_Init

**Function Prototype**

`void Eth_Init(const Eth_ConfigType *CfgPtr)`

**Description**

Initializes the Ethernet driver.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CfgPtr | const Eth_ConfigType * | Yes | None | Pointer to the implementation-specific configuration structure |

**Return Value**

None

### Eth_SetControllerMode

**Function Prototype**

`Std_ReturnType Eth_SetControllerMode(uint8 CtrlIdx, Eth_ModeType CtrlMode)`

**Description**

Enables or disables the specified controller.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| CtrlMode | Eth_ModeType | Yes | None | `ETH_MODE_DOWN` disables the controller; `ETH_MODE_ACTIVE` enables the controller |

**Return Value**

| Return Value | Description |
|---|---|
| E_OK | Success |
| E_NOT_OK | Failed to change controller mode |

### Eth_GetControllerMode

**Function Prototype**

`Std_ReturnType Eth_GetControllerMode(uint8 CtrlIdx, Eth_ModeType *CtrlModePtr)`

**Description**

Gets the enable status of the specified controller.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| CtrlModePtr | Eth_ModeType * | Yes | None | Outputs the current mode; values are the same as `CtrlMode` of `Eth_SetControllerMode` |

**Return Value**

| Return Value | Description |
|---|---|
| E_OK | Success |
| E_NOT_OK | Failed to get controller mode |

### Eth_GetPhysAddr

**Function Prototype**

`void Eth_GetPhysAddr(uint8 CtrlIdx, uint8 *PhysAddrPtr)`

**Description**

Gets the physical source address (MAC address) used by the specified controller.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| PhysAddrPtr | uint8 * | Yes | None | Outputs the physical source address (MAC address) in network byte order |

**Return Value**

None

### Eth_SetPhysAddr

**Function Prototype**

`void Eth_SetPhysAddr(uint8 CtrlIdx, const uint8 *PhysAddrPtr)`

**Description**

Sets the physical source address (MAC address) used by the specified controller.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| PhysAddrPtr | const uint8 * | Yes | None | Physical source address (MAC address) in network byte order |

**Return Value**

None

### Eth_GetCurrentTime

**Function Prototype**

`Std_ReturnType Eth_GetCurrentTime(uint8 CtrlIdx, Eth_TimeStampQualType *TimeQualPtr, Eth_TimeStampType *TimeStampPtr)`

**Description**

Reads the current time from hardware registers. If the hardware precision is lower than that of `Eth_TimeStampType`, the remaining bits are filled with 0.

:::info Note
`Eth_GetCurrentTime` may be called within an exclusive area.
:::

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| TimeQualPtr | Eth_TimeStampQualType * | Yes | None | Outputs hardware timestamp quality (for example, based on current drift) |
| TimeStampPtr | Eth_TimeStampType * | Yes | None | Outputs the current timestamp |

**Return Value**

| Return Value | Description |
|---|---|
| E_OK | Success |
| E_NOT_OK | Failed to get |

### Eth_ProvideTxBuffer

**Function Prototype**

`BufReq_ReturnType Eth_ProvideTxBuffer(uint8 CtrlIdx, uint8 Priority, Eth_BufIdxType *BufIdxPtr, uint8 **BufPtr, uint16 *LenBytePtr)`

**Description**

Requests a transmit buffer from the FIFO corresponding to the specified priority. `Priority` is mapped to a FIFO index via `aVlanPcp2FifoIdx`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| Priority | uint8 | Yes | None | Frame priority, used to select the transmit buffer FIFO |
| BufIdxPtr | Eth_BufIdxType * | Yes | None | Outputs the index of the granted buffer resource, for subsequent requests |
| BufPtr | uint8 ** | Yes | None | Outputs the pointer to the granted buffer |
| LenBytePtr | uint16 * | Yes | None | Input: desired length; output: actually granted length (bytes) |

**Return Value**

| Return Value | Description |
|---|---|
| BUFREQ_OK | Success |
| BUFREQ_E_NOT_OK | Development error detected |
| BUFREQ_E_BUSY | All buffers are in use |
| BUFREQ_E_OVFL | Requested buffer is too large |

### Eth_Transmit

**Function Prototype**

`Std_ReturnType Eth_Transmit(uint8 CtrlIdx, Eth_BufIdxType BufIdx, Eth_FrameType FrameType, boolean TxConfirmation, uint16 LenByte, const uint8 *PhysAddrPtr)`

**Description**

Triggers transmission of a filled transmit buffer.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| BufIdx | Eth_BufIdxType | Yes | None | Buffer resource index |
| FrameType | Eth_FrameType | Yes | None | Ethernet frame type |
| TxConfirmation | boolean | Yes | None | Whether to enable transmission confirmation |
| LenByte | uint16 | Yes | None | Data length (bytes) |
| PhysAddrPtr | const uint8 * | Yes | None | Physical target address (MAC address) in network byte order |

**Return Value**

| Return Value | Description |
|---|---|
| E_OK | Success |
| E_NOT_OK | Transmission failed |

### Eth_Receive

**Function Prototype**

`void Eth_Receive(uint8 CtrlIdx, uint8 FifoIdx, Eth_RxStatusType *RxStatusPtr)`

**Description**

Receives one frame from the specified FIFO.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| FifoIdx | uint8 | Yes | None | Specified FIFO index |
| RxStatusPtr | Eth_RxStatusType * | Yes | None | Outputs whether a frame was received and whether the FIFO has more frames |

**Return Value**

None

### Eth_TxConfirmation

**Function Prototype**

`void Eth_TxConfirmation(uint8 CtrlIdx)`

**Description**

Triggers frame transmission confirmation to release a transmitted transmit buffer. In polling mode, it must be called after `Eth_Transmit`; otherwise, the buffer is not released.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |

**Return Value**

None

### Eth_EnableSnapshot

**Function Prototype**

`Std_ReturnType Eth_EnableSnapshot(uint8 CtrlIdx, MAC_PPS_SOURCE PpsSource)`

**Description**

Sets the snapshot source.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| PpsSource | MAC_PPS_SOURCE | Yes | None | PPS source index |

**Return Value**

| Return Value | Description |
|---|---|
| E_OK | Success |
| E_NOT_OK | Failed |

### Eth_GetSnapshotTime

**Function Prototype**

`Std_ReturnType Eth_GetSnapshotTime(uint8 CtrlIdx, Eth_TimeStampType *TimeStampPtr)`

**Description**

Gets the snapshot time of the PHC (PTP Hardware Clock).

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| CtrlIdx | uint8 | Yes | None | Controller index |
| TimeStampPtr | Eth_TimeStampType * | Yes | None | Outputs the PHC snapshot time |

**Return Value**

| Return Value | Description |
|---|---|
| E_OK | Success |
| E_NOT_OK | Failed |

## Debugging

- **Transmit/receive self-test**: Use `setvar Eth_Test 1` to enable periodic calls, `setvar eth_contrMode 1` to enable eth, then use `setvar eth_testCase 14` to send ARP packets and verify by capturing packets on a PC.
- **Configuration check**: Verify that the phy has been de-asserted from reset by pulling the reset pin high before `Eth_Init`.
- **Buffer check**: After transmitting in polling mode, call `Eth_TxConfirmation` to release the buffer and avoid buffer leaks.

## FAQ

### `Eth_Init` initialization fails

**Symptom**: Calling `Eth_Init` returns a failure, and Ethernet cannot work.

**Cause**: The phy was not de-asserted from reset before initialization.

**Solution**: Before Eth initialization, de-assert reset by pulling the phy reset pin high first, then call `Eth_Init`.

### Buffer not released after polling-mode transmission

**Symptom**: After sending several frames, `Eth_ProvideTxBuffer` returns `BUFREQ_E_BUSY`.

**Cause**: After sending data in polling mode, `Eth_TxConfirmation` was not called to release the buffer.

**Solution**: After the requested buffer is sent via `Eth_Transmit`, call `Eth_TxConfirmation` to release the buffer.
