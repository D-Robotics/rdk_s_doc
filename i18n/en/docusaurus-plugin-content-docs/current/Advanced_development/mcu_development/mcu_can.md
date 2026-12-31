---
sidebar_position: 9
title: "CAN User Guide"
description: "MCU CAN/CAN FD controller configuration, filters, baud rates, and CANHAL passthrough usage guide"
---

# CAN User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the use of MCU CAN/CAN FD, including hardware resources and limitations, the software architecture for CAN data passthrough to Acore via IPC, configuration methods for CAN Filter and baud rate, and Acore transmit/receive samples and MCU-side debugging methods.

- **Positioning**: Explains MCU-side CAN controller resources and limitations, the CAN2IPC/CANHAL passthrough mechanism, configuration methods for CAN Filter and baud rate, and how to use Acore samples and MCU debug commands.
- **Target audience**: Developers who need to send and receive CAN/CAN FD data on MCU1/Acore, or who need to adjust filters, baud rate, and packet merge parameters.
- **Prerequisites**: MCU firmware compilation and loading are complete, and MCU1 is running normally (see [MCU Quick Start Guide](./basic_information.md#mcu1-startupshutdown-process)); understand basic CAN/CAN FD concepts and the Can driver.
- **Relationship with other modules**: CAN data is sent and received by the MCU-domain controller and forwarded to Acore CANHAL through CAN2IPC via IPC. For IPC channels and usage, see [MCU IPC User Guide](./mcu_ipc.md); passthrough timeout detection depends on time synchronization, see [Time Synchronization Documentation](/Advanced_development/solutions/technical_solutions/time_synchronization/hardware); for MCU-side logs, see [Log User Guide](/Advanced_development/system_software/log_introduction).


## Hardware Support

<DocScope products="RDK S100">
- Maximum number of usable CAN controllers: 10.
- Maximum CAN transfer rate: 8M. (Limited by the transceiver baud rate, the lab has currently verified only up to 5M baud rate.)
- Number of Blocks partitioned in the RAM of one controller:
    - CAN0-CAN3: 4 Block (variable payload);
    - CAN4-CAN9: 4 Block (variable payload)+ 4 Block(fixed payload).
- Maximum number of Mailboxes supported by one controller: 128.
- One controller supports one RxFIFO, with the following FIFO depth:
    - CAN0-CAN3: 8 * 64 bytes;
    - CAN4-CAN9: 32 * 64 bytes.
- TTController is not supported, that is, TTCAN (a high-level protocol based on the CAN bus) is not supported.
- CAN supports multi-packet merge transmission, and the merge count and timeout can be configured. The default merge count is 1, and the default timeout is 1000us.
</DocScope>
<DocScope products="RDK S600">
- Maximum number of usable CAN controllers: 16.
- Maximum CAN transfer rate: 8M. (Limited by the transceiver baud rate, the lab has currently verified only up to 5M baud rate.)
- Number of Blocks partitioned in the RAM of one controller:
    - CAN0-CAN3: 4 Block (variable payload);
    - CAN4-CAN11: 4 Block (variable payload)+ 4 Block(fixed payload).
    - CAN12-CAN15: 4 Block (variable payload);
- Maximum number of Mailboxes supported by one controller: 128.
- One controller supports one RxFIFO, with the following FIFO depth:
    - CAN0-CAN3: 8 * 64 bytes;
    - CAN4-CAN11: 32 * 64 bytes;
    - CAN12-CAN15: 8 * 64 bytes;
- Considering system-level wake-up functionality, the software driver does not support the controller's PretendedNetwork function.
- TTController is not supported, that is, TTCAN (a high-level protocol based on the CAN bus) is not supported.
- CAN supports multi-core usage: different CAN controllers can be bound to different cores, but multiple cores cannot use the same CAN controller at the same time.
</DocScope>

## Software Architecture{#Software_architecture}

<DocScope products="RDK S100">
The CAN controllers of the S100 chip are located in the MCU domain and are responsible for CAN data transmission and reception. Because applications such as perception run on Acore, some CAN data needs to be forwarded to Acore through the IPC inter-core communication mechanism. The architecture ensures transfer reliability, and the forwarding mechanism implements data correctness detection, packet loss detection, and transfer timeout detection. In addition, it needs to avoid performance problems such as excessive CPU usage caused by high-frequency forwarding of small data blocks on the MCU side, which reduces MCU real-time performance.

The core flow of the S100 CAN forwarding scheme is as follows:
- First, the MCU-side CAN2IPC module maps CAN channels to corresponding IPC channels, and then the Acore-side CANHAL module maps IPC channels back to virtual CAN device channels. Finally, users obtain data from virtual CAN devices through the API interfaces provided by CANHAL. Among them, CAN2IPC is an MCU-side service, and CANHAL is a dynamic library provided by Acore to applications.
- CAN receives data in interrupt mode. After data is received, the CAN2IPC module is called. CAN2IPC packages the MCU-side CAN data according to the specified transfer protocol and then forwards it to Acore through IPC inter-core communication. Ipc instance 0 and Ipc instance 4 are allocated for can use, with can5-can9 enabled by default. The correspondence between can5-can9 and IPC is shown in the table below:

|             | Ipc_ShmCfgInstances | channel |
|-------------|---------------------|---------|
| can0        | 0                   | -       |
| can1        | 0                   | -       |
| can2        | 0                   | -       |
| can3        | 0                   | -       |
| can4        | 0                   | -       |
| can5        | 0                   | 4       |
| can6        | 0                   | 6       |
| can7        | 4                   | 7       |
| can8        | 4                   | 2       |
| can9        | 0                   | 3       |
- The CANHAL module obtains IPC data from the MCU side, parses the data according to the specified transfer protocol, and supports business software obtaining raw CAN frames through APIs.
</DocScope>
<DocScope products="RDK S600">
The CAN controllers of the S600 chip are located in the MCU domain and are responsible for CAN data transmission and reception. Because applications such as perception run on Acore, some CAN data needs to be forwarded to Acore through the IPC inter-core communication mechanism. The architecture ensures transfer reliability, and the forwarding mechanism implements data correctness detection, packet loss detection, and transfer timeout detection. In addition, it needs to avoid performance problems such as excessive CPU usage caused by high-frequency forwarding of small data blocks on the MCU side, which reduces MCU real-time performance.

The core flow of the S600 CAN forwarding scheme is as follows:
- First, the MCU-side CAN2IPC module maps CAN channels to corresponding IPC channels, and then the Acore-side CANHAL module maps IPC channels back to virtual CAN device channels. Finally, users obtain data from virtual CAN devices through the API interfaces provided by CANHAL. Among them, CAN2IPC is an MCU-side service, and CANHAL is a dynamic library provided by Acore to applications.
- CAN receives data in interrupt mode. After data is received, the CAN2IPC module is called. CAN2IPC packages the MCU-side CAN data according to the specified transfer protocol and then forwards it to Acore through IPC inter-core communication. Ipc instance 0 and Ipc instance 4 are allocated for can use, with can1-can10 enabled by default. The correspondence between can1-can10 and IPC is shown in the table below:

|             | Ipc_ShmCfgInstances | channel |
|-------------|---------------------|---------|
| can0        | 0                   | -       |
| can1        | 0                   | 1       |
| can2        | 0                   | 2       |
| can3        | 0                   | 3       |
| can4        | 4                   | 4       |
| can5        | 0                   | 4       |
| can6        | 4                   | 0       |
| can7        | 4                   | 1       |
| can8        | 4                   | 2       |
| can9        | 4                   | 3       |
| can10       | 4                   | 5       |
- The CANHAL module obtains IPC data from the MCU side, parses the data according to the specified transfer protocol, and supports business software obtaining raw CAN frames through APIs.
</DocScope>

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu_can.png" alt="Architecture diagram of CAN data passthrough between Acore and MCU" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The data flow is shown in the figure above:
- After peripheral data is received by the MCU-domain CAN driver through the CAN PHY and controller device, the CAN driver reports and buffers the data in the hobot CANIF module.
- When the merge count or timeout is satisfied, the CAN2IPC module is called to package the data according to the reliable transfer protocol, and then forward it to Acore through the IPC inter-core communication mechanism.
- The CANHAL module obtains IPC data from the MCU side, parses the data according to the specified transfer protocol, and Acore applications obtain CAN frames through the APIs provided by the CANHAL Lib library.

Scheme feature description:
- Supports data passthrough correctness verification.
- Supports data passthrough packet loss detection.
- Supports transfer timeout detection. When the MCU-side CAN2IPC forwards data, it stamps the data packet with the MCU-side timestamp. After Acore CANHAL receives the data, it reads the Acore timestamp and alarms if the transfer times out. Note that time synchronization must be started in advance to synchronize the MCU RTC time with the Acore NIC phc0 time.
- Supports parallel transfer of multiple CAN channels. Data from multiple CAN controllers on the MCU side can be forwarded to Acore at the same time, and Acore applications read CAN data from different channel numbers through CANHAL.
- Because CANHAL uses ipc inter-core communication at the bottom layer, and ipc currently does not support multiple processes or threads reading and writing the same channel, CANHAL does not support this feature either.

## Code Paths

- `Config/McalCdd/<gen_soc>/Can/src/Can_PBcfg.c`: MCU-side CAN configuration (channel mapping, baud rate, filters, etc.), where
  - RDK S100: `Config/McalCdd/gen_s100_sip_B_mcu1/Can/src/Can_PBcfg.c`
  - RDK S600: `Config/McalCdd/gen_s600_md_mcu1/Can/src/Can_PBcfg.c`
- `source/hobot-io-samples/debian/app/Can`: Acore-side canhal sample source code; on the board it is located at `/app/Can`

## Hardware Connection Description

<DocScope products="RDK S100">
- The CAN physical layer is mainly divided into closed-loop bus and open-loop bus networks, one suitable for high-speed communication and the other for long-distance communication; **the S100 sample uses a closed-loop bus network architecture by default**.

- The CAN bus pins are located on the S100 MCU expansion board, which leads out 5 CAN interfaces. The connectors correspond to 5 green screw-type 3-PIN connectors. Pin 1 (triangle mark) is GND, the middle pin is CAN_L, and the remaining pin is CAN_H.
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu_can_phy.png" alt="MCU CAN physical diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
- The MCU daughter board uses a 2-pin jumper to select whether to connect a 120-ohm resistor between CAN_H and CAN_L. When the jumper is inserted, the resistor is connected, suitable for the terminal matching impedance required by a closed-loop network; removing the jumper disconnects the terminal resistor, suitable for open-loop networks or relay node scenarios.
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu_can_sche.png" alt="MCU CAN simplified diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Using two 120-ohm resistors in a CAN closed-loop network is the standard CAN bus configuration. The following uses S100 as an example to show how to properly connect the resistors:
:::info Tip
Overall, an open-loop network configuration does not need 120-ohm resistors, while a closed-loop network configuration requires inserting **two** 120-ohm resistors in total;
:::
- When using an open-loop network, ensure that CAN_H and CAN_L lines are properly connected, and do not insert jumpers for the CANs used (do not connect 120-ohm resistors in the network);
- To connect S100 CAN5 and CAN6 to form a two-node internal closed-loop network, ensure CAN_H and CAN_L lines are properly connected, and also insert jumpers on the pins behind the CAN5 and CAN6 terminals (insert two 120-ohm resistors in the network);
- To connect S100 CAN5-CAN9 to form a multi-node internal closed-loop network, ensure CAN_H and CAN_L lines are properly connected, and insert two jumpers in total. Arbitrarily choose two, and strictly do not insert more than 2 jumpers to avoid unpredictable problems;
- To form an external closed-loop network with any one controller among S100 CAN5-CAN9 and other CAN devices, in addition to properly connecting CAN_H and CAN_L lines, insert a jumper on the pin behind the RDK CAN controller terminal, and connect a 120Ω resistor at the other device end in the network;
</DocScope>
<DocScope products="RDK S600">
- The CAN physical layer is mainly divided into closed-loop bus and open-loop bus networks, one suitable for high-speed communication and the other for long-distance communication; **the S600 sample uses a closed-loop bus network architecture by default**.

- The S600 CAN bus pins lead out 10 CANs in total. Among them, the MCU expansion board leads out 5 CAN interfaces, and the connectors correspond to 5 green screw-type 3-PIN connectors. The function of each pin can be found on the back of the mcu daughter board. On the baseboard, 5 CAN interfaces are also led out using BP connectors.
- The MCU daughter board uses a DIP switch to select whether to connect a 120-ohm resistor between CAN_H and CAN_L. When the DIP switch is set to ON, the resistor is connected, suitable for the terminal matching impedance required by a closed-loop network; when the DIP switch is set to the numerical position, the resistor is disconnected, suitable for open-loop networks or relay node scenarios.
- CAN and DIP switches on the MCU expansion board:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/02_S600/09_MCU_CAN/mcu.png" alt="MCU CAN physical diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- Correspondence between CAN and DIP switches:

|             | DPI num |             | DPI num |
|-------------|---------|-------------|---------|
| can1        | 1       | can4        | 4       |
| can2        | 2       | can10       | 5       |
| can3        | 3       |

- CAN and DIP switches on the S600 baseboard:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/02_S600/09_MCU_CAN/Baseboard.png" alt="MCU CAN physical diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- On the baseboard, J16 is the can location. The signal names of J16 from top to bottom are as follows:

| Signal name |
|-------------|
| GND         |
| CAN5_H      |
| CAN5_L      |
| CAN6_H      |
| CAN6_L      |
| GND         |
| CAN7_H      |
| CAN7_L      |
| CAN8_H      |
| CAN8_L      |
| CAN9_H      |
| CAN9_L      |

- The baseboard DIP switches are on the back of the baseboard
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/02_S600/09_MCU_CAN/baseboard_dpi_switch.png" alt="MCU CAN physical diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
- Correspondence between CAN and DIP switches:

|             | DPI num |             | DPI num |
|-------------|---------|-------------|---------|
| can5        | 1       | can8        | 4       |
| can6        | 2       | can9        | 5       |
| can7        | 3       |

Using two 120-ohm resistors in a CAN closed-loop network is the standard CAN bus configuration. The following uses S600 as an example to show how to properly connect the resistors:
- When using an open-loop network, ensure that CAN_H and CAN_L lines are properly connected, for the CANs used (do not connect 120-ohm resistors in the network);
- To connect S600 CAN1 and CAN2 to form a two-node internal closed-loop network, ensure CAN_H and CAN_L lines are properly connected, and also set the DIP switches corresponding to CAN1 and CAN2 to ON (insert two 120-ohm resistors in the network);
- To form an external closed-loop network with any one controller among S600 CAN1-CAN10 and other CAN devices, in addition to properly connecting CAN_H and CAN_L lines, set the DIP switch corresponding to the RDK CAN controller to ON, and connect a 120Ω resistor at the other device end in the network;
</DocScope>

## CAN Filter Configuration

Standard frames and extended frames each maintain an independent filter table. A single table can be configured with up to 128 filter elements (`FEATURE_MAX_FILTER_INDEX = 128` on the driver side; FlexCAN supports 64/128 options, subject to the actual configuration). The selectable filter types are as follows:
- ONE_ID_FILTER: specifies an ID and can configure a MASK to ignore which bits in the ID when filtering,
- RANGE_ID_FILTER: filters by ID range,
- TWO_ID_FILTER: specifies two IDs for filtering.

### Filter Identification

The filter type is determined by checking the highest 2 bits of u32HwFilterCode:
- 0b00: ONE_ID_FILTER
- 0b01: RANGE_ID_FILTER
- 0b10: TWO_ID_FILTER

The meaning of the lower 30 bits of `u32HwFilterMask` and `u32HwFilterCode` varies by type (in the source code `McalCdd/Can/src/Can.c`, they are parsed as `id1 = u32HwFilterMask` and `id2 = u32HwFilterCode & 0x3FFFFFFF`):

| Type | `u32HwFilterMask` (id1) | Lower 30 bits of `u32HwFilterCode` (id2) |
|------|--------------------------|-----------------------------------|
| ONE_ID_FILTER | Filter mask `Filter_Mask` | Filter code `Filter_Code` |
| RANGE_ID_FILTER | Range lower bound | Range upper bound |
| TWO_ID_FILTER | First ID | Second ID |

```c
/**
 * @struct Can_HwFilterType
 * @brief Can Hardware Filter
 * @NO{S01E03C01}
 */
typedef struct Can_HwFilterType
{
    const uint32 u32HwFilterCode;   /**< @brief Specifies (together with the filter mask) the identifiers range that passes the hardware filter. */
    const uint32 u32HwFilterMask;   /**< @brief Describes a mask for hardware-based filtering of CAN identifiers. */
}Can_HwFilterType;

```

- Configuration example:
    - This is the filter configuration for CAN 7, with two filters
    - The highest 2 bits of the first element of filter 0 are 01, which belongs to range filtering mode
    - Extended frame and standard frame filtering are independent and do not affect each other
    - All filters of standard frames—as in the example below, filter 0 and filter 1—have an "OR" relationship, that is, if at least one filter element meets the matching criteria, the CAN message content is transferred to the enhanced RX FIFO memory
    - Similarly, all filters of extended frames—as in the example below, filter 2 and filter 3—have an "OR" relationship, that is, if at least one filter element meets the matching criteria, the CAN message content is transferred to the enhanced RX FIFO memory

```c
// Can_PBcfg.c (see "Code Path")
static const Can_HwFilterType Can_aHwFilter_Object7[4U]=
{
    { /* Standard frame configuration */
        (uint32)0x400007ffU,    // Standard frame config: receive messages with ID 0x0~0x7ff
        (uint32)0x00000000U
    },
    { /* Standard frame configuration */
        (uint32)0x400007ffU,   // Standard frame config: receive messages with ID 0x600~0x7ff
        (uint32)0x00000600U
    },
    { /* Extended frame configuration */
        (uint32)0x5fffffffU,   // Extended frame config: receive messages with ID 0x0~0x1fffffff
        (uint32)0x00000000U
    },
    { /* Extended frame configuration */
        (uint32)0x5fffffffU,   // Extended frame config: receive messages with ID 0x600~0x1fffffff
        (uint32)0x00000600U
    }
};
```

### ONE_ID_FILTER (Single ID Filter)

This is the most common filter type, which uses a filter code and mask for filtering. The pseudocode is as follows:
```c
if ((Received_ID & Filter_Mask) == (Filter_Code & Filter_Mask))
    // Accept this message
else
    // Discard this message
```

Taking standard frame filter 0 as an example (`最高2位=0b00`, receiving messages satisfying `(Received_ID & mask) == (code & mask)`; different filter elements of the same controller can mix types), the code is as follows:

```c
// Can_PBcfg.c (see "Code Path")
static const Can_HwFilterType Can_aHwFilter_Object7[4U]=
{
    { /* Standard frame configuration */
        (uint32)0x00000400U,  // ONE_ID: only receive messages where id & 0x7ff == 0x400
        (uint32)0x000007ffU
    },
    { /* Standard frame configuration */
        (uint32)0x400007ffU,  // Range filtering mode: receive IDs 0x600~0x7ff (can be mixed with ONE_ID)
        (uint32)0x00000600U
    },
    { /* Extended frame configuration */
        (uint32)0x5fffffffU,   // Extended frame config: receive messages with ID 0x0~0x1fffffff
        (uint32)0x00000000U
    },
    { /* Extended frame configuration */
        (uint32)0x5fffffffU,   // Extended frame config: receive messages with ID 0x600~0x1fffffff
        (uint32)0x00000600U
    }
};
```

### RANGE_ID_FILTER (Range Filter)

In this mode, range filtering logic is used:

```c
if (id1 <= Received_ID <= id2)
    // Accept this message
else
    // Discard this message
```
This is the most commonly used filtering method. Taking standard frame filters 0 and 1 as an example (`最高2位=0b01`, the range lower bound is placed in mask, and the upper bound is placed in the lower 30 bits of code), the code is as follows:

```c
// Can_PBcfg.c (see "Code Path")
static const Can_HwFilterType Can_aHwFilter_Object7[4U]=
{
    { /* Standard frame configuration */
        (uint32)0x400007ffU,  // Only receive messages where id = 0x400&0x7ff = 0x400
        (uint32)0x00000000U
    },
    { /* Standard frame configuration */
        (uint32)0x400007ffU,  // Range filtering mode, mixing supported
        (uint32)0x00000600U
    },
    { /* Extended frame configuration */
        (uint32)0x5fffffffU,   // Extended frame config: receive messages with ID 0x0~0x1fffffff
        (uint32)0x00000000U
    },
    { /* Extended frame configuration */
        (uint32)0x5fffffffU,   // Extended frame config: receive messages with ID 0x600~0x1fffffff
        (uint32)0x00000600U
    }
};
```

### TWO_ID_FILTER (Dual ID Filter)

This type allows specifying two independent IDs for matching:
- id1: First matching ID
- id2: Second matching ID

```c
if (Received_ID == id1 || Received_ID == id2)
    // Accept this message
else
    // Discard this message
```

Taking the configuration of standard frame filter 0 as an example, the code is as follows:
```c
// Can_PBcfg.c (see "Code Path")
static const Can_HwFilterType Can_aHwFilter_Object7[4U]=
{
    { /* Standard frame configuration */
        (uint32)0x80000404U,// Only receive messages with ID 404
        (uint32)0x00000303U // Only receive messages with ID 303
    },
    { /* Standard frame configuration */
        (uint32)0x400007ffU,  // Range filtering mode, mixing supported
        (uint32)0x00000600U
    },
    { /* Extended frame configuration */
        (uint32)0x5fffffffU,   // Extended frame config: receive messages with ID 0x0~0x1fffffff
        (uint32)0x00000000U
    },
    { /* Extended frame configuration */
        (uint32)0x5fffffffU,   // Extended frame config: receive messages with ID 0x600~0x1fffffff
        (uint32)0x00000600U
    }
};
```

:::tip
Pay attention to the id length configuration. Exceeding the specified length will cause truncation. The maximum id length of an extended frame is 29 bits, that is, a maximum of 0x1FFFFFFF, and the maximum id length of a standard frame is 11 bits, that is, a maximum of 0x7FF
:::

## Baud Rate Configuration

The CAN nominal bit timing can be divided into four segments:
1. Synchronization segment (sync_seg): Used for clock synchronization between nodes; all nodes detect signal edges within this segment. Its length is fixed at 1 time unit (TQ)
2. Propagation segment (prop_seg): Compensates for signal propagation delay on physical lines. Its length is adjustable and is used to ensure the signal transmission time on the physical medium
3. Phase buffer segment 1 (phase_seg1): Used to adjust phase error, ensure sampling point accuracy, and can be extended for resynchronization
4. Phase buffer segment 2 (phase_seg2): Also used to adjust phase error, but can be shortened
The sum of these segments determines the total CAN bit time. By adjusting the lengths of these segments, different baud rates can be configured.
There are also the following important concepts:
1. Synchronization Jump Width (SJW, synchronization jump width): The maximum amount of time by which the phase buffer segments can be adjusted in the CAN bus synchronization mechanism. It compensates for clock deviations between nodes during hard synchronization and resynchronization to ensure sampling point alignment.
2. Transceiver Delay Compensation Offset: Supported only by CAN FD, used to solve physical-layer timing offset during high-speed data segment transmission; it is a fixed correction value that compensates for transceiver loop delay and signal propagation time in CAN FD mode
3. Sampling point: The exact moment when the CAN controller samples the bus level within a bit time, used to determine the logical value of the bit (dominant 0 or recessive 1)

### Value Range and Formula Calculation

1. Sampling point calculation: (sync_seg + prop_seg + phase_seg1) / (sync_seg + prop_seg + phase_seg1 + phase_seg2) × 100%
2. The synchronization segment is fixed at one tq
3. prop_seg + phase_seg1 > phase_seg2
4. SJW ≤ min(Phase_Seg1, Phase_Seg2)
5. When configuring a baud rate of 5M or above, a compensation parameter must be configured. The compensation parameter calculation formula is as follows:
  - TDC offset = (PropSeg + Seg1 + 1) * Fd Prescaler

### Example: Configure 1M Arbitration Segment and 5M Data Segment

#### 1. Basic Parameter Confirmation

- CAN clock frequency (CAN_CLK): 40 MHz
- Target bit rate (Bit Rate): 5 Mbps
- Prescaler value (Prescaler): 1 (no division)
- Total TQ per bit time: TQ = CAN_CLK/(Bit Rate×Prescaler)=40MHz/5Mbps×1=8TQ
- Time quantum: Tq time = 1 / (40M / prescaler) = 1/40M = 25ns

#### 2. Time Quantum (TQ) Allocation

Sync_Seg (fixed segment): 1 TQ (the synchronization segment cannot be modified)

Remaining TQ allocation: Prop_Seg+Phase_Seg1+Phase_Seg2=8−1=7TQ

Here, take Prop_Seg=1, Phase_Seg1=4, Phase_Seg2=2; then sampling point = (Sync_Seg+Prop_Seg+Phase_Seg1)/Total TQ x 100% = (1+4+1)/8 x 100%= 75%

#### 3. Transceiver Delay Compensation Offset

Offset=(Prop_Seg+Phase_Seg1+1)×Prescaler = (1+4+1)×1=6TQ

**SJW (Synchronization Jump Width) Setting**:

SJW must satisfy: SJW≤min⁡(Phase_Seg1,Phase_Seg2)=min⁡(4,2)=2

Therefore, configure SJW = 2 TQ.

#### 4. Final Configuration Parameters

In the same way as above, parameters for the 1M case can be calculated. Because the values obtained from some registers are automatically incremented by one, the values actually written must be decremented by one. See the table below for details

- 5M 75% data segment configuration

| Parameter Name               | Value (TQ or time) | Value to Write to Register |
|----------------------|----------------|------------------|
| Sync_Seg             | 1 TQ           | No need to write; fixed at 1 |
| Prop_Seg             | 1 TQ           | 1                |
| Phase_Seg1           | 4 TQ           | 3                |
| Phase_Seg2           | 2 TQ           | 1                |
| Prescaler            | 1              | 0                |
| SJW                  | 2 TQ           | 1                |
| Delay compensation offset       | 6 TQ            | 6                |

- 1M 80% arbitration segment configuration

| Parameter Name        | Value (TQ or time) | Value to Write to Register |
|---------------|----------------|------------------|
| Sync_Seg      | 1 TQ           | No need to write; fixed at 1  |
| Prop_Seg      | 7 TQ           | 6                |
| Phase_Seg1    | 8 TQ           | 7                |
| Phase_Seg2    | 4 TQ           | 3                |
| Prescaler     | 2              | 1                |
| SJW           | 2 TQ           | 1                |

#### 5. 8M configuration is special compared to 5M and uses 60% sampling

| Parameter Name          | Value (TQ or time) | Value to Write to Register |
|-----------------|----------------|------------------|
| Sync_Seg        | 1 TQ           | No need to write; fixed at 1  |
| Prop_Seg        | 1 TQ           | 1                |
| Phase_Seg1      | 1 TQ           | 0                |
| Phase_Seg2      | 2 TQ           | 1                |
| Prescaler       | 1              | 0                |
| SJW             | 1 TQ           | 0                |
| Delay compensation offset  | 3 TQ           | 3                |

#### 6. Update results in the configuration file

Configuration file path:
<DocScope products="RDK S100">

```text
${mcu_sdk}/Config/McalCdd/gen_s100_sip_B_mcu1/Can/src/Can_PBcfg.c
```

</DocScope>
<DocScope products="RDK S600">

```text
${mcu_sdk}/Config/McalCdd/gen_s600_md_mcu1/Can/src/Can_PBcfg.c
```

</DocScope>

There are two important baud-rate-related structures in the configuration file. The following uses CAN5 as an example to explain them separately (the array lengths and default indices differ between S100 and S600; the S100 example is given first below):

<DocScope products="RDK S100">

- Can_aControllerConfig: Used to configure the CAN controller. Each controller has a corresponding configuration entry
```c
static const Can_ControllerConfigType Can_aControllerConfig[CAN_CONTROLLER_CONFIG_COUNT]=
{
    ...
 {
        /* Controller ID configured */
        (uint8)5U,
        /* Hw controller Offset */
        (uint8)5U,
        /* Base Address */
        FLEXCAN_5_BASE,
        /* Activation or not */
        (boolean)TRUE,
        /* Bus Off uses polling or not */
        (boolean)TRUE,
        /* Global mask of Legacy FIFO (not used) */
        (uint32)0xFFFFFFFFU,
        /* Acceptance Mode of Legacy FIFO (not used)*/
        CAN_LEGACY_FIFO_FORMAT_A,
        /* Legacy FIFO Warning Notification */
        NULL_PTR,
        /* Legacy FIFO Overflow Notification */
        NULL_PTR,
        /* Enhanced FIFO Overflow Notification */
        NULL_PTR,
        /* Error interrupt enable or not */
        (boolean)TRUE,
        /* Can Error Notification */
        Can_ErrorNotif,
        /* CanFd Error Notification */
        CanFd_ErrorNotif,
        /* Default Baudrate ID, 4--1M+5M 5--1M+8M */
        (uint16)4U,
         /* Baudrate config Count*/
        (uint16)6U,
        /* Pointer to baudrate config Structure */
        Can_aBaudrateConfig_Ctrl5,
        /* Pointer to LLD structure to IP config */
        &Flexcan_aCtrlConfigPB[5U],
        /* HwObject count */
        (uint8)9U,
        /* Point to group of HwObject that referenced to the current Controller */
        Can_apHwObject_Ctrl5
    },
    ...
}
```
- Can_aBaudrateConfig_Ctrl5: Used to define the baud rate configuration of a specific controller. This is a large array, and the parameters generated in the above steps are all written into this array
```c
static const Can_BaudrateConfigType Can_aBaudrateConfig_Ctrl5[6U]=
{
    {
        /*Enhance CBT support */
        (boolean)TRUE,
        /* Tx Bit Rate Switch or not */
        (boolean)TRUE,
        /* CanFd support */
        (boolean)TRUE,
        /* Nominal bit rate */ // Arbitration phase config
        {
            (uint8)6U, // Propagation segment (prop_seg)
            (uint8)7U, // Phase buffer segment 1 (phase_seg1)
            (uint8)3U, // Phase buffer segment 2 (phase_seg2)
            (uint16)3U, // Prescaler value (Prescaler)
            (uint8)1U // Synchronization jump width (SJW)
        },
        /* Data bit rate */ // Data phase config
        {
            (uint8)3U,
            (uint8)3U,
            (uint8)1U,
            (uint16)3U,
            (uint8)1U
        },

        /* Tx Arbitration Start delay */
        (uint8)12U, // Transceiver Delay Compensation Offset
        /* Tranceiver Delay Disable */
        (boolean)FALSE,
        (uint8)0U
    },
    ...
```

RDK S100 is configured with 6 sets of parameters by default. Users can select the baud rate by modifying the u16DefaultBaudrateID member value in Can_aControllerConfig. The table below shows the baud rate parameters corresponding to each index:
| u16DefaultBaudrateID | Arbitration Segment Frequency | Data Segment Frequency |
|----------------------|------------|------------|
| 0                    | 500K       | 1M         |
| 1                    | 500K       | 2M         |
| 2                    | 1M         | 2M         |
| 3                    | 1M         | 5M (short distance: less than 50m) |
| 4                    | 1M         | 5M (long distance: greater than 50m) |
| 5                    | 1M         | 8M         |

</DocScope>
<DocScope products="RDK S600">

The S600 baud rate configuration differs from S100; note the following points:

- **Array length**: The S600 `Can_aBaudrateConfig_CtrlX` is **4 sets** (`[4U]`), not 6 sets.
- **Default index**: `u16DefaultBaudrateID` for all S600 controllers is **1**, and `Baudrate config Count` is **4**; index 1 is the default rate (arbitration segment 1M + data segment 5M; the source code comments are `/* Nominal bit rate 1M */` and `/* Data bit rate 5M */`).
- **Other indices**: For register values of other levels in the array, see `Can_aBaudrateConfig_CtrlX` in `Can_PBcfg.c` directly; they can be derived from the TQ / sampling point formulas in the previous section, or confirmed by actual measurement.

Taking CAN5 as an example, the corresponding S600 snippet is as follows (note the values of `Default Baudrate ID` and `Baudrate config Count`):

```c
/* Default Baudrate ID */
(uint16)1U,
/* Baudrate config Count*/
(uint16)4U,
/* Pointer to baudrate config Structure */
Can_aBaudrateConfig_Ctrl5,
```

To add a new level, modify the array length and synchronize `Baudrate config Count` and `u16DefaultBaudrateID`.

</DocScope>

## Multi-Packet Merge Configuration

The CAN driver supports multi-packet merge data reception. When the CAN driver receives a certain threshold number of data packets, it merges them and transfers them from the MCU to Acore via IPC. The purpose is to reduce the IPC transfer frequency and improve transfer efficiency. On this basis, two configurable parameters are provided: merge count and timeout.
1. Merge count: Sets how many packets the CAN driver receives before performing one IPC transfer; default is 1.
2. Timeout: When the data packets reaching the configured threshold have not been received within a certain period, a forced transfer is performed; default is 1000us.

### Configuration Method

Enter the MCU serial port configuration method as follows:
```c
D-Robotics:/$ Can
Can_Set_Merge_Time    CMD   --------  Set the CAN packet merge timeout in ...
Can_Set_Merge_Num     CMD   --------  Set the number of CAN packages to me...

D-Robotics:/$ Can_Set_Merge_Num 8   // Set merge packet count to 8

D-Robotics:/$ Can_Set_Merge_Time 100  // Set timeout to 100us
```
The acore side also supports multi-packet merge transmission. The following briefly introduces the related data structures; for details, you can modify and verify using the test cases provided in [Application Samples](#application-samples).
```c
#define CAN_FRAME_NUM (1)   // On the Acore side, number of packets to merge for transmission
struct pack_info pack = { 0 };
pack.data_num = CAN_FRAME_NUM;
```

## Application Samples

### Usage Guide

:::info Tip

Before running the sample, MCU1 must be started. For the MCU1 startup process, see [Start MCU](./basic_information.md#mcu1-startupshutdown-process).

:::

For Acore canhal usage, refer to the sample source code directory: source/hobot-io-samples/debian/app/Can. It can be compiled and used directly with make in the /app/Can directory on S100.

Taking multi-channel passthrough as an example, the directory structure is as follows:
```bash
$ tree /app/Can/can_multi_ch
.
├── Makefile                // Main build script
├── config                  // Configuration file directory
│   ├── channels.json       // Channel mapping configuration file
│   ├── ipcf_channel.json   // IPCF channel mapping configuration file
│   └── nodes.json          // CAN virtual device mapping configuration file
├── main.cpp                // Main program
├── readme.md               // Documentation file
├── can_multich_log.h       // Log header file
└── run.sh                  // Run script

```
The json file configuration mainly includes 3 json configuration files: node.json, ipcf_channel.json, and channels.json. Currently, to support multiple processes, each process looks for these 3 configuration files in the config directory under the current path.

node.json is responsible for creating virtual CAN device nodes for CANHAL APIs to access. Key configuration options include:
- The channel_id field specifies from which node in the ipc configuration file ipcf_channel.json this virtual CAN device obtains data.
- The target field indicates the name of the virtual CAN device node; CANHAL APIs access the specified node through this name.
- The enable field indicates whether the node is enabled.

```json
{
  "nodes" : [
    {
      "id" : 0,
      "enable" : true,
      "mode_comment" : "value_table: R, W, RW",
      "mode" : "RW",
      "target" : "can6_ins0ch6",
      "clk_source" : "/dev/hrtc0",
      "io_channel" : {
        "device_type_comment" : "value_table: can, eth, ipcf, spi",
        "device_type" : "ipcf",
        "channel_id" : 0
      },
      "raw_protocol" : "built_1.0"
    },
    .....
    {
      "id" : 4,
      "enable" : true,
      "mode_comment" : "value_table: R, W, RW",
      "mode" : "RW",
      "target" : "can5_ins0ch4",
      "clk_source" : "/dev/hrtc0",
      "io_channel" : {
        "device_type_comment" : "value_table: can, eth, ipcf, spi",
        "device_type" : "ipcf",
        "channel_id" : 4
      },
      "raw_protocol" : "built_1.0"
    }
  ]
}
```
ipcf_channel.json maps the ipc nodes used in node.json to specific instances and channels.
```json
{
  "enable" : true,
  "libipcf_path" : "/usr/hobot/lib/libhbipcfhal.so.1",
  "channels" : [
    {
      "id" : 0,
      "channel" : {
        "name" : "can6_ins0ch6",
        "instance": 0,
        "channel": 6,
        "fifo_size": 64000,
        "fifo_type": 0,
        "pkg_size_max": 4096,
        "dev_path":"/dev/ipcdrv",
        "dev_name":"ipcdrv",
        "recv_timeout" : 4000
      }
    },
    ......
    {
      "id" : 4,
      "channel" : {
        "name" : "can5_ins0ch4",
        "instance": 0,
        "channel": 4,
        "fifo_size": 64000,
        "fifo_type": 0,
        "pkg_size_max": 4096,
        "dev_path":"/dev/ipcdrv",
        "dev_name":"ipcdrv",
        "recv_timeout" : 4000
      }
    }
  ]
}
```
channels.json specifies the ipc configuration file; users generally do not need to change it.
```json
{
  "io_channels" : {
   "ipcf" : "./config/ipcf_channel.json"
 }
}
```

Acore cannot directly operate CAN peripherals and needs to relay data through the Ipc module. The mapping between peripheral channels can be found in the IPC Usage chapter of the [MCU IPC User Guide](./mcu_ipc.md).

The pseudocode for the Acore application obtaining MCU-side CAN frames through CANHAL is as follows:

```c
void send_frame_data(void *arg)
{
    ... do
    {
        ret = canSendMsgFrame(test_params->target, &frame[0], &pack);
        if (ret > 0) { /* Send succeeded */
            send_count++;
            PRINT_DEBUG("Send length %d\n", ret);
            break;
        } else if (ret == -CAN_TRY_AGAIN && /* Retry due to insufficient IPC or other resources */
                   retry++ < MAX_RETRY) {
            usleep(2);
            continue;
        } else { /* Send failed */
            PRINT_ERR("Send failed after retries, exiting...\n");
            break;
        }
    }
    while (1)
        ;
}

void *recv_frame_data(void *arg)
{
    while (!exit_flag) {
        ret = canRecvMsgFrame(target, frame, &pack); // non blocking
        if (ret < 0) {
            if (ret == -CAN_TRY_AGAIN) { /* Retry due to insufficient IPC or other resources */
                PRINT_DEBUG("canRecvMsgFrame try again\n");
                continue;
            } else {
                PRINT_ERR("canRecvMsgFrame failed ret: %d\n", ret);
                gettimeofday(&current_time, NULL);
                double elapsed =
                        difftime(current_time.tv_sec, last_recv_time.tv_sec);
                if (elapsed > RECV_TIMEOUT) { /* Exit on timeout */
                    PRINT_INFO(
                            "No data received for %d seconds. Exiting thread.\n",
                            RECV_TIMEOUT);
                    goto can_recv_exit;
                }
                continue;
            }
        }
    }
}

int main(int argc, char *argv[])
{
    ret = canInit();
    pthread_create(&send_thread, NULL, send_frame_data, &tx_params);
    pthread_create(&rx_threads[i], NULL, recv_frame_data, &rx_params[i])

            pthread_join(send_thread, NULL);
    pthread_join(rx_threads[i], NULL);
    canDeInit();
}
```

- First execute canInit() to complete initialization, then create a send thread and a receive thread
- The send thread calls canSendMsgFrame() to send data packets, and the receive thread calls canRecvMsgFrame() to receive data packets. The target parameter is the channel configured in the json file.
- The pack information contains information about this packet of data, including the number of can frames, the timestamp on the mcu side, and the monotic timestamp on the acore side, etc.
- canhal parses CAN frames from this packet of ipc data, and users read all CAN frames through the frame pointer.
- Finally, execute canDeInit() to release resources.

:::tip
The can receive and send functions depend on IPC resources. When the transfer rate is too high, resources may be exhausted; in this case, reduce the rate and retransmit.
:::

### ACORE Side Instance Description

#### Simple CAN Send/Receive Sample

**Directory Introduction**
```text
// /app/Can/can_send
.
├── Makefile                // Main build script
├── canhal_send.c           // Send a single standard frame
└── config                  // Configuration file directory
    ├── channels.json       // Channel mapping configuration file
    ├── ipcf_channel.json   // Channel mapping configuration file
    └── nodes.json          // Channel mapping configuration file

// /app/Can/can_get
.
├── Makefile                // Main build script
├── canhal_get.c            // Loop (while 1) receiving data
└── config                  // Configuration file directory
    ├── channels.json       // Channel mapping configuration file
    ├── ipcf_channel.json   // Channel mapping configuration file
    └── nodes.json          // Channel mapping configuration file
```

**Prerequisites**

Only a simple sample is given here; in actual applications, it needs to be modified according to actual requirements.

Prerequisites:
- MCU1 is running normally
- Hardware connection: Use a CAN closed-loop bus network, with CAN5 connected to CAN6. On RDK S100, the 2 PIN pins behind the terminals of CAN5 and CAN6 need to be shorted with jumpers or DuPont wires to ensure a 120-ohm resistor is connected between CAN_H and CAN_L. On RDK S600, set the DIP switches corresponding to can5 and can6 to ON to ensure a 120-ohm resistor is connected between CAN_H and CAN_L.
- Because can_send and can_get both use instance channel4 (which maps CAN5 data by default), and **because a single Ipc channel can only be used by one thread**, during interconnection testing you need to set the configuration file according to the correspondence between can and instance channels in [Software Architecture](./mcu_can.md#Software_architecture). For example, for can6, on S100 the intance is 0 and the channel is 6; on S600 the instance is 4 and the channel is 0. The corresponding configuration file is as follows:

```json
{
  "enable" : true,
  "libipcf_path" : "/usr/hobot/lib/libhbipcfhal.so.1",
  "channels" : [
    {
      "id" : 0,
      "channel" : {
        "name" : "bypass",
        "instance": 0, // 0 for S100, 4 for S600
        "channel": 6, // 6 for S100, 0 for S600
        "fifo_size": 64000,
        "fifo_type": 0,
        "pkg_size_max": 4096,
        "dev_path":"/dev/ipcdrv",
        "dev_name":"ipcdrv",
        "recv_timeout" : 4000
      }
    }
  ]
}
```

**Usage**
1. Compile the two samples can_send and can_get separately
2. Enter the can_get directory and execute the following command
```bash
./canhal_get bypass &
```
3. Enter the can_send directory and execute the following command
```bash
root@ubuntu:/app/Can/can_send# ./canhal_send bypass 6
[CANHAL][INFO][ipcf_dev.cpp:32][2025-2-20 21:43:47.522]:the path of ipcf plugin is /usr/hobot/lib/libhbipcfhal.so.1.
group name is bypass
[CANHAL][INFO][comps_mgr.cpp:158][2025-2-20 21:43:47.523]:channel constructor Register dev: ipcf success.
[CANHAL][INFO][node.cpp:17][2025-2-20 21:43:47.523]:channel id is 0
[INFO][hb_ipcf_hal.cpp:282] [channel] bypass [ins] 0 [id] 6 init success.
[INFO][hb_ipcf_hal.cpp:333] [channel] bypass [ins] 0 [id] 6 config success.
[CANHAL][INFO][node.cpp:39][2025-2-20 21:43:47.523]:io_channel init successful
[CANHAL][INFO][node.cpp:44][2025-2-20 21:43:47.523]:protocol is built_1.0
Send end, send package total: 1 frame total: 1
[CANHAL][INFO][can_hal_impl.cpp:120][2025-2-20 21:43:47.524]:Deinit node: bypass
[INFO][hb_ipcf_hal.cpp:553] [channel] bypass [ins] 0 [id] 6 deinit success.
[CANHAL][INFO][can_hal_impl.cpp:128][2025-2-20 21:43:47.524]:Deinit node: bypass
[CANHAL][INFO][channel_ctor.cpp:47][2025-2-20 21:43:47.524]:Deinit device: ipcf
*********************************************
[bypass] [pack]length: 1 soc_ts: 1186831 mcu_ts: 1191955
[canhal_get] [bypass] [canframe] canid is 0x00000131 timestamp is 0x123013 data is:
 0x0  0xaa  0xaa  0xaa  0xaa  0xaa  0xaa  0xfc
```
4. If the following output appears, the test succeeded:
```text
[canhal_get] [bypass] [canframe] canid is 0x00000131 timestamp is 0x10b221 data is:
 0x0  0xaa  0xaa  0xaa  0xaa  0xaa  0xaa  0xfc
```

#### Multi-Channel Transmission

**Directory Introduction**
```bash
// /app/Can/can_multi_ch
.
├── Makefile                // Main build script
├── config                  // Configuration file directory
│   ├── channels.json       // Channel mapping configuration file
│   ├── ipcf_channel.json   // IPCF channel mapping configuration file
│   └── nodes.json          // CAN virtual device mapping configuration file
├── main.cpp                // Main program
├── readme.md               // Documentation file
├── can_multich_log.h       // Log header file
└── run.sh                  // Run script
```

This program implements multi-channel CAN bus data transmission and reception:
<DocScope products="RDK S100">

- **Hardware connection**: Use a CAN closed-loop bus network, with Can6 connected to Can7 and Can8 connected to Can9; Can5 is a separate channel with nothing connected. Connect a 120-ohm resistor between CAN_H and CAN_L (short the 2 PIN pins behind the terminals of the used CAN buses with jumpers or DuPont wires).
- **Send thread**: Creates an independent thread for each channel to send data. When using CANFD, the data contains a counter and timestamp; when using classic CAN, the data is all 0x55.
- **Receive thread**: Creates an independent thread for each channel to receive data and verify data correctness.

</DocScope>
<DocScope products="RDK S600">

- **Hardware connection**: Use a CAN closed-loop bus network. It is recommended to interconnect in pairs for loopback testing (for example, Can1 to Can2, Can3 to Can4, Can5 to Can6, Can7 to Can8, Can9 to Can10), and set the corresponding DIP switches of the CAN channels participating in the network to ON so that a 120-ohm resistor is connected between CAN_H and CAN_L.
- **Send thread**: Creates an independent thread for each channel to send data. When using CANFD, the data contains a counter and timestamp; when using classic CAN, the data is all 0x55.
- **Receive thread**: Creates an independent thread for each channel to receive data and verify data correctness.

</DocScope>

<DocScope products="RDK S100">
Sending strategy:
- Sends data via Can at fixed intervals; the sending frequency can be adjusted by modifying the delay. Packet loss may occur if the frequency is too high.
- Target channels: Broadcasts data according to the CAN channels enabled in the configuration file (S100 defaults to CAN5-CAN9)
</DocScope>
<DocScope products="RDK S600">
Sending strategy:
- Sends data via Can at fixed intervals; the sending frequency can be adjusted by modifying the delay. Packet loss may occur if the frequency is too high.
- Target channels: Broadcasts data according to the CAN channels enabled in the configuration file (S600 defaults to CAN1-CAN10)
</DocScope>

Receiving strategy:
- Passively receives data, verifies the received data counter, and calculates the transfer delay
- Exits the program if no data is received for more than 100 seconds (the timeout defined in the code)

**Dependencies**
- `pthread`: Thread library
- `hobot_can_hal `: CAN interface library
- `hb_ipcf_hal`: IPCF interface library
- `alog`: Android logging library

**Channel Mapping**

<DocScope products="RDK S100">

| Channel   | Corresponding Thread Name | Device Name           |
|--------|--------------|------------------|
| CAN5   | CAN5RX       | "can5_ins0ch4"   |
| CAN6   | CAN6RX       | "can6_ins0ch6"   |
| CAN7   | CAN7RX       | "can7_ins4ch7"   |
| CAN8   | CAN8RX       | "can8_ins4ch2"   |
| CAN9   | CAN9RX       | "can9_ins0ch3"   |
</DocScope>
<DocScope products="RDK S600">

| Channel   | Corresponding Thread Name | Device Name |
|--------|--------------|--------|
| CAN1   | CAN1RX       | "can1" |
| CAN2   | CAN2RX       | "can2" |
| CAN3   | CAN3RX       | "can3" |
| CAN4   | CAN4RX       | "can4" |
| CAN5   | CAN5RX       | "can5" |
| CAN6   | CAN6RX       | "can6" |
| CAN7   | CAN7RX       | "can7" |
| CAN8   | CAN8RX       | "can8" |
| CAN9   | CAN9RX       | "can9" |
| CAN10  | CAN10RX      | "can10"|

> Note: The default IPC mapping in `can_multi_ch/config/ipcf_channel.json` is
> CAN1→'ins0/ch1', CAN2→'ins0/ch2', CAN3→'ins0/ch3', CAN4→'ins4/ch4', CAN5→'ins0/ch4',
> CAN6→'ins4/ch0', CAN7→'ins4/ch1', CAN8→'ins4/ch2', CAN9→'ins4/ch3', CAN10→'ins4/ch5'.
</DocScope>

**DEBUG Switch**

```c
// can_multich_log.h
#define VERBOSE 0 // Set to 1 to print debug information
```

You can also use logcat to view more logs

**Sender**

<DocScope products="RDK S100">

Sending strategy:
- Sends data via Can at fixed intervals; the sending frequency can be adjusted by modifying the delay. Packet loss may occur if the frequency is too high.
- Data content: Sends extended frame (64bytes) data via CANFD.
- Target channels: Sends data according to the CAN channels enabled in the configuration file (S100 defaults to CAN5-CAN9)

</DocScope>
<DocScope products="RDK S600">
Sending strategy:
- Sends data via Can at fixed intervals; the sending frequency can be adjusted by modifying the delay. Packet loss may occur if the frequency is too high.
- Data content: Sends extended frame (64bytes) data via CANFD.
- Target channels: Sends data according to the CAN channels enabled in the configuration file (S600 defaults to CAN1-CAN10)
</DocScope>

**Receiver**

Receiving strategy:
- Passively receives data, verifies the received data counter, and calculates the transfer delay
- Exits the program if no data is received for more than 100 seconds (the timeout defined in the code)

**Notes**
- CAN device resources are automatically released when the program exits
- Press Ctrl+C to interrupt program execution
- Supports command-line parameters to configure the number of frames to send, CAN frame type, and data length

**Build Command**
```bash
make # Build
make clean # Clean build files
```
**Command-Line Parameters**
The program supports the following command-line parameters to customize runtime parameters:
```bash
-n <can_tran_num>                  Specify number of frames to send (default: 1)
-t <can_type>                      Specify CAN frame type (0: standard frame, 1: extended frame, 2: FD standard frame, 3: FD extended frame) (default: 2)
-l <can_length>                    Specify CAN frame length (8: 8 bytes, 64: 64 bytes) (default: 64)
-h, --help                        Show help information
```

**Run Command**
```bash
export CAN_HAL_DEBUG_LEVEL=6      # Set CAN interface library debug level; no logs are printed; excessive output can affect send rate
./can_multi_ch
```
Or run with parameters:
```bash
./can_multi_ch -t 2 -l 64 -n 5
```

**Log Analysis**

The S600 platform can follow the same `can_multi_ch` test procedure to view log information. The log field meanings are the same as S100; only the channel and IPC mapping are parsed according to the S600 configuration.

Taking `./can_multi_ch -t 2 -l 64 -n 5 ` as an example:

- Current default parameter configuration:
    ```bash
    [param_config_display 389] [INFO]: Current parameter configuration:
    [param_config_display 390] [INFO]:   CAN Transmit Number: 1
    [param_config_display 391] [INFO]:   CAN Type: CAN_FD_STANDARD
    [param_config_display 392] [INFO]:   CAN Length: 64
    ```

- Hardware configuration used, CAN controllers, IPC instances and channels
    ```text
    group name is can6_ins0ch6
    group name is can7_ins4ch7
    group name is can8_ins4ch2
    group name is can9_ins0ch3
    group name is can5_ins0ch4
    ```

- Channel initialization information
    ```bash
    [INFO][hb_ipcf_hal.cpp:282] [channel] can6_ins0ch6 [ins] 0 [id] 6 init success.
    [INFO][hb_ipcf_hal.cpp:333] [channel] can6_ins0ch6 [ins] 0 [id] 6 config success.
    [INFO][hb_ipcf_hal.cpp:282] [channel] can7_ins4ch7 [ins] 0 [id] 7 init success.
    [INFO][hb_ipcf_hal.cpp:333] [channel] can7_ins4ch7 [ins] 0 [id] 7 config success.
    [INFO][hb_ipcf_hal.cpp:282] [channel] can8_ins4ch2 [ins] 0 [id] 2 init success.
    [INFO][hb_ipcf_hal.cpp:333] [channel] can8_ins4ch2 [ins] 0 [id] 2 config success.
    [INFO][hb_ipcf_hal.cpp:282] [channel] can9_ins0ch3 [ins] 0 [id] 3 init success.
    [INFO][hb_ipcf_hal.cpp:333] [channel] can9_ins0ch3 [ins] 0 [id] 3 config success.
    [INFO][hb_ipcf_hal.cpp:282] [channel] can5_ins0ch4 [ins] 0 [id] 4 init success.
    [INFO][hb_ipcf_hal.cpp:333] [channel] can5_ins0ch4 [ins] 0 [id] 4 config success.
    ```

- Printout of data sent by the send thread; you can see how many frames have been successfully forwarded to the MCU and the rate
    ```text
    [send_frame_data 266] [INFO]: Target can5_ins0ch4 Time: 0.005230s
    [send_frame_data 268] [INFO]: Send success count: 5 Total:5
    [send_frame_data 271] [INFO]: 61185.468750 byte/s -> 59.751434kb/s
    [send_frame_data 274] [INFO]: Sending FPS: 956.02 frames/s
    [send_frame_data 276] [INFO]: Send end, send package total: 5 frame total: 5
    [send_frame_data 278] [INFO]: Send thread exiting...
    [send_frame_data 266] [INFO]: Target can6_ins0ch6 Time: 0.005074s
    [send_frame_data 268] [INFO]: Send success count: 5 Total:5
    [send_frame_data 271] [INFO]: 63066.613281 byte/s -> 61.588490kb/s
    [send_frame_data 274] [INFO]: Sending FPS: 985.42 frames/s
    [send_frame_data 276] [INFO]: Send end, send package total: 5 frame total: 5
    [send_frame_data 278] [INFO]: Send thread exiting...
    [send_frame_data 266] [INFO]: Target can7_ins4ch7 Time: 0.004979s
    .....
    ```

- Receive timeout: after the receive thread starts, it waits for received data. If no data is received for a long time, it reports a -303 error. You can judge whether there is an abnormality according to the actual situation; when it exceeds 100s, the thread exits
    ```text
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 307] [ERR]: canRecvMsgFrame failed ret: -303
    [recv_frame_data 314] [INFO]: No data received for 100 seconds. Exiting thread.

    ```

- After pressing ctrl+c to exit, you can see the number of packets received in each receive thread and the maximum receive delay (supported only by CAN FD). Because CAN5 is not connected to a device, the number of received packets is 0
    ```text
    Target :can7_ins4ch7 recv frame num: 5 Total recv frame num: 5 Maximum transmission time:32209 us
    Target :can6_ins0ch6 recv frame num: 5 Total recv frame num: 5 Maximum transmission time:41182 us
    Target :can8_ins4ch2 recv frame num: 5 Total recv frame num: 5 Maximum transmission time:22676 us
    Target :can9_ins0ch3 recv frame num: 5 Total recv frame num: 5 Maximum transmission time:11395 us
    Target :can5_ins0ch4 recv frame num: 0 Total recv frame num: 5 Maximum transmission time:0 us
    ```
- Resource release
    ```text
    [INFO][hb_ipcf_hal.cpp:553] [channel] can5_ins0ch4 [ins] 0 [id] 4 deinit success.
    [INFO][hb_ipcf_hal.cpp:553] [channel] can8_ins4ch2 [ins] 0 [id] 2 deinit success.
    [INFO][hb_ipcf_hal.cpp:553] [channel] can9_ins0ch3 [ins] 0 [id] 3 deinit success.
    [INFO][hb_ipcf_hal.cpp:553] [channel] can7_ins4ch7 [ins] 0 [id] 7 deinit success.
    [INFO][hb_ipcf_hal.cpp:553] [channel] can6_ins0ch6 [ins] 0 [id] 6 deinit success.
    ```

### Library Log Switch

CAN_HAL_DEBUG_LEVEL is an environment variable used to control the log output level of the library file libhbcanhal.so. Different values represent different log levels, which determine which log information is recorded
```text
0 (log_trace): Trace level.
1 (log_debug): Debug level.
2 (log_info): Info level.
3 (log_warn): Warning level.
4 (log_err): Error level.
5 (log_critical): Critical level.
6 (log_never): Print no logs.
```
By setting the value of CAN_HAL_DEBUG_LEVEL, you can control the verbosity of log output. For example, if set to 2, only logs of level log_info, log_warn, log_err, and log_critical are printed

### MCU-Side DEBUG Application

1. Enter the MCU1 console
2. Enter the command:

```text
# Print CAN forwarding statistics at each layer
can_tran_debug

# Clear statistics and restart counting
can_tran_debug clean
```

3. View the result using the `cat log` command under the `/sys/class/remoteproc/remoteproc_mcu1` path (`can_tran_debug` output is written to the MCU1 log)

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/s100_debug.jpg" alt="Debug log" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Application Programming Interface

The interfaces in this section are Can driver interfaces that run on MCU1 for MCU-side business code to call. The Acore side uses CAN through CANHAL and does not directly call these interfaces. Interface declarations are in `McalCdd/Can/inc/Can.h`, and the S600 MCU1 driver configuration is in `Config/McalCdd/gen_s600_md_mcu1/Can/inc/Can_Cfg.h`.

#### Can_Init

**Function Prototype**

`void Can_Init(const Can_ConfigType * Config)`

**Description**

Initializes the Can driver: resets the driver state, and initializes each controller's pins, clock, Mailbox, RxFIFO, filters, and interrupts according to the Post-Build configuration. This interface must be called before using the Can driver, typically once during MCU1 startup.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `Config` | `const Can_ConfigType *` | Yes | — | Pointer to the Post-Build configuration, that is, `Can_Config` in `Can_PBcfg.c` in [Code Paths](#code-paths). S600 MCU1 does not enable precompiled configuration (`CAN_PRECOMPILE_SUPPORT = STD_OFF`), so a non-null pointer must be passed |

**Return Value**

No return value (`void`). If the driver is already initialized, any controller is in `CAN_CS_STARTED`, or `Config` is `NULL`, this interface does not perform initialization and reports a development error through Det.

#### Can_GetVersionInfo

**Function Prototype**

`void Can_GetVersionInfo(Std_VersionInfoType * versioninfo)`

**Description**

Reads the vendor ID, module ID, and software version number of the Can module, for version checking and problem locating.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `versioninfo` | `Std_VersionInfoType *` | Yes | — | Output buffer; returns `vendorID`, `moduleID`, `sw_major_version`, `sw_minor_version`, `sw_patch_version` |

**Return Value**

No return value (`void`); the result is written to `versioninfo`. When `versioninfo` is `NULL`, it reports the `CAN_E_PARAM_POINTER` development error. This interface is controlled by `CAN_VERSION_INFO_API`, which is enabled on S600 MCU1.

#### Can_DeInit

**Function Prototype**

`void Can_DeInit(void)`

**Description**

De-initializes the Can driver: shuts down controllers and resets hardware, releasing configuration and state occupied by the driver. Used in MCU1 low-power or function-offload scenarios; all controllers must be stopped before calling.

**Parameters**

None.

**Return Value**

No return value (`void`). If any controller is still in `CAN_CS_STARTED`, this interface skips de-initialization and reports the `CAN_E_TRANSITION` development error.

#### Can_SetControllerMode

**Function Prototype**

`Std_ReturnType Can_SetControllerMode(uint8 Controller, Can_ControllerStateType Transition)`

**Description**

Triggers controller state machine transition; it is the only entry point for a controller to start or stop participating in bus communication: `CAN_CS_STOPPED` → `CAN_CS_STARTED` starts the controller, `CAN_CS_STARTED` → `CAN_CS_STOPPED` stops the controller, and `CAN_CS_STOPPED` or `CAN_CS_SLEEP` → `CAN_CS_SLEEP` enters logical sleep. After a successful transition, the upper layer is notified through `CanIf_ControllerModeIndication`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `Controller` | `uint8` | Yes | — | Controller ID, starting from 0, corresponding to CAN0, CAN1, etc. in configuration order |
| `Transition` | `Can_ControllerStateType` | Yes | — | Target state; can be `CAN_CS_STARTED`, `CAN_CS_STOPPED`, or `CAN_CS_SLEEP` |

**Return Value**

`E_OK`: The request is accepted and the controller completes the state transition; `E_NOT_OK`: The transition is invalid (such as `CAN_CS_STARTED` → `CAN_CS_STARTED`, `CAN_CS_STARTED` → `CAN_CS_SLEEP`), the controller ID is invalid, or hardware start/stop fails.

#### Can_DisableControllerInterrupts

**Function Prototype**

`void Can_DisableControllerInterrupts(uint8 Controller)`

**Description**

Disables all interrupts of the specified controller (including error interrupts and bus-off interrupts), for critical-section protection. Supports nested calls: the driver maintains a disable nesting level per controller, and it must be used in pairs with `Can_EnableControllerInterrupts`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `Controller` | `uint8` | Yes | — | Controller ID whose interrupts are to be disabled |

**Return Value**

No return value (`void`).

#### Can_EnableControllerInterrupts

**Function Prototype**

`void Can_EnableControllerInterrupts(uint8 Controller)`

**Description**

Restores interrupts disabled by `Can_DisableControllerInterrupts`. Hardware interrupts are actually enabled only when the disable nesting level reaches 0; if the disable interface was not called first, no operation is performed.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `Controller` | `uint8` | Yes | — | Controller ID whose interrupts are to be restored |

**Return Value**

No return value (`void`).

#### Can_GetControllerErrorState

**Function Prototype**

`Std_ReturnType Can_GetControllerErrorState(uint8 ControllerId, Can_ErrorStateType * ErrorStatePtr)`

**Description**

Reads the `FLTCONF` field of the FlexCAN `ESR1` register to obtain the controller bus error state, used to determine whether the bus is normal and whether it has entered passive error or bus-off.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `ControllerId` | `uint8` | Yes | — | Controller ID |
| `ErrorStatePtr` | `Can_ErrorStateType *` | Yes | — | Output buffer; returns `CAN_ERRORSTATE_ACTIVE`, `CAN_ERRORSTATE_PASSIVE`, or `CAN_ERRORSTATE_BUSOFF` |

**Return Value**

`E_OK`: Error state read succeeded; `E_NOT_OK`: The controller ID is invalid, `ErrorStatePtr` is `NULL`, or the driver is not initialized.

#### Can_GetControllerMode

**Function Prototype**

`Std_ReturnType Can_GetControllerMode(uint8 Controller, Can_ControllerStateType * ControllerModePtr)`

**Description**

Reads the current controller state maintained inside the driver, used to confirm whether the controller is started and troubleshoot CAN unable to send or receive data.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `Controller` | `uint8` | Yes | — | Controller ID |
| `ControllerModePtr` | `Can_ControllerStateType *` | Yes | — | Output buffer; returns `CAN_CS_UNINIT`, `CAN_CS_STARTED`, `CAN_CS_STOPPED`, or `CAN_CS_SLEEP` |

**Return Value**

`E_OK`: State read succeeded; `E_NOT_OK`: The controller ID is invalid, `ControllerModePtr` is `NULL`, or the driver is not initialized.

#### Can_GetControllerRxErrorCounter

**Function Prototype**

`Std_ReturnType Can_GetControllerRxErrorCounter(uint8 ControllerId, uint8 * RxErrorCounterPtr)`

**Description**

Reads the controller's receive error counter (REC) to evaluate bus communication quality. The counter is updated asynchronously by hardware, so the return value is not guaranteed to be fully consistent with the moment of reading and cannot be used as the sole basis for judging bus state.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `ControllerId` | `uint8` | Yes | — | Controller ID |
| `RxErrorCounterPtr` | `uint8 *` | Yes | — | Output buffer; returns the receive error counter |

**Return Value**

`E_OK`: Receive error counter available; `E_NOT_OK`: The controller ID is invalid, `RxErrorCounterPtr` is `NULL`, or the controller does not support reading the counter.

#### Can_GetControllerTxErrorCounter

**Function Prototype**

`Std_ReturnType Can_GetControllerTxErrorCounter(uint8 ControllerId, uint8 * TxErrorCounterPtr)`

**Description**

Reads the controller's transmit error counter (TEC) to evaluate bus communication quality. The counter is updated asynchronously by hardware, so the return value is not guaranteed to be fully consistent with the moment of reading and cannot be used as the sole basis for judging bus state.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `ControllerId` | `uint8` | Yes | — | Controller ID |
| `TxErrorCounterPtr` | `uint8 *` | Yes | — | Output buffer; returns the transmit error counter |

**Return Value**

`E_OK`: Transmit error counter available; `E_NOT_OK`: The controller ID is invalid, `TxErrorCounterPtr` is `NULL`, or the controller does not support reading the counter.

#### Can_Write

**Function Prototype**

`Std_ReturnType Can_Write(Can_HwHandleType Hth, const Can_PduType * PduInfo)`

**Description**

Hands a frame to the driver for transmission through an HTH; this is the interface for sending CAN/CAN FD frames on the MCU side. The driver locates the corresponding controller and transmit Mailbox according to the HTH and writes to the transmit buffer; the controller must be in `CAN_CS_STARTED`, otherwise the frame is not sent.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `Hth` | `Can_HwHandleType`（`uint16`） | Yes | — | Hardware transmit handle; must fall within the configured HTH range and implicitly specifies the controller used |
| `PduInfo` | `const Can_PduType *` | Yes | — | Frame to be sent, containing `sdu` (data buffer pointer), `length` (data length), `id` (CAN frame ID), and `swPduHandle` (software PDU handle) |

**Return Value**

`E_OK`: Send command accepted; `E_NOT_OK`: Development errors such as controller not started, invalid `Hth`, `PduInfo` is `NULL`, or driver not initialized; `CAN_BUSY`: No transmit hardware buffer available.

#### Can_MainFunction_Write

**Function Prototype**

`void Can_MainFunction_Write(void)`

**Description**

Processes transmit confirmation by polling; must be called in a periodic task. Takes effect only when the transmit processing mode is configured as POLLING; S600 MCU1 is configured with `CAN_TX_POLLING_SUPPORT = STD_OFF`, so this interface is a no-op and transmit confirmation is handled by interrupts.

**Parameters**

None.

**Return Value**

No return value (`void`).

#### Can_MainFunction_Read

**Function Prototype**

`void Can_MainFunction_Read(void)`

**Description**

Reads and reports received frames by polling; must be called in a periodic task. Takes effect only when the receive processing mode is configured as POLLING; S600 MCU1 is configured with `CAN_RX_POLLING_SUPPORT = STD_OFF`, so this interface is a no-op and reception is handled by interrupts.

**Parameters**

None.

**Return Value**

No return value (`void`).

#### Can_MainFunction_BusOff

**Function Prototype**

`void Can_MainFunction_BusOff(void)`

**Description**

Processes bus-off events by polling, iterating over controllers configured for polling and reporting events. S600 MCU1 has `CAN_BUSOFF_POLLING_SUPPORT` enabled, so this interface must be called periodically; otherwise, bus-off events cannot be processed in time.

**Parameters**

None.

**Return Value**

No return value (`void`).

#### Can_MainFunction_Mode

**Function Prototype**

`void Can_MainFunction_Mode(void)`

**Description**

Polls controller state transitions: reads the hardware state confirmation result, updates the driver internal state to the target state, and notifies the upper layer; used for asynchronous confirmation of controller start and stop.

**Parameters**

None.

**Return Value**

No return value (`void`).

## FAQ

### CAN data transmission timeout alarm

**Cause**: When the MCU-side CAN2IPC forwards data, it stamps the MCU-side timestamp. Acore CANHAL reads the Acore timestamp after receiving and compares them. If the MCU RTC time and the Acore NIC phc0 time are not synchronized, a timeout alarm is triggered.

**Solution**: Start time synchronization in advance to synchronize the MCU RTC time with the Acore NIC phc0 time.

### Receive thread reports -303 error

**Cause**: After the receive thread starts, no data is received for a long time, triggering a receive timeout.

**Solution**: Judge whether there is an abnormality according to the actual situation; when no data is received for more than 100s, the thread exits. Confirm whether the data source is sending normally.

### CAN cannot send or receive data

**Cause**: Common causes include missing closed-loop network terminal resistors (2 × 120Ω required), reversed CAN_H/CAN_L, inconsistent baud rate/sampling point between both sides, controller not enabled, or incorrect IPC channel mapping configuration.

**Solution**: Check wiring and terminal resistors according to [Hardware Connection Description](#hardware-connection-description); confirm that both communication sides use the same baud rate; use `Can_GetControllerMode`, `Can_GetControllerErrorState`, and `Can_GetControllerRxErrorCounter`/`Can_GetControllerTxErrorCounter` to confirm controller state and error counters; verify the CAN and IPC channel mapping in [Software Architecture](#Software_architecture).

### Controller enters bus-off

**Cause**: The bus error counter exceeds the threshold, for example due to loose wiring, missing terminal resistors, inconsistent baud rate, or only one node on the bus continuously sending.

**Solution**: First eliminate physical-layer problems; then use `Can_SetControllerMode` to make the controller exit bus-off (switch to stopped state first and then back to started state), and if necessary use `Can_SetBaudrate` to switch the baud rate level and then restart the controller.
