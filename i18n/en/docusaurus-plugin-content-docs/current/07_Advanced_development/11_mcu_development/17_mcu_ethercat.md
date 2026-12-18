---
sidebar_position: 17
title: "EtherCAT User Manual"
description: "User manual for the SOEM-based EtherCAT master on the MCU side: software architecture, API reference, ec_sample/slaveinfo examples, and Shell commands"
---

# EtherCAT User Manual

```mdx-code-block

import DocScope from '@site/src/components/DocScope';

```

## Overview

<DocScope products="RDK S100">
This module is based on the open-source **SOEM** (Simple Open EtherCAT Master) library and has been ported and adapted for the embedded MCU platform (S100) running **FreeRTOS**. Main features are as follows:
</DocScope>
<DocScope products="RDK S600">
This module is based on the open-source **SOEM** (Simple Open EtherCAT Master) library and has been ported and adapted for the embedded MCU platform (S600) running **FreeRTOS**. Main features are as follows:
</DocScope>

| Feature | Description |
|------|------|
| EtherCAT master | Implements complete EtherCAT MainDevice (master) functionality |
| Real-time scheduling | Periodic process data send/receive through FreeRTOS tasks |
| Hardware adaptation | Low-level Ethernet send/receive through McalCdd/Ethernet (`Eth.h`) |
| Mailbox protocols | Supports CoE, FoE, EoE, SoE, and AoE mailbox protocols |
| Distributed clock | Supports DC synchronization and provides a PI controller for clock alignment |
| Slave diagnostics | Supports slave state detection, automatic recovery, and reconfiguration |
| Shell interface | Provides an interactive command-line test entry |

**Target audience**: BSP/application engineers who need to deploy an EtherCAT master on MCU1, or perform secondary development based on SOEM (adding slave adaptation, adjusting PDO mapping).

**Prerequisites**: MCU firmware with EtherCAT support has been flashed; you understand basic EtherCAT concepts and the FreeRTOS task model; the board serial Shell is available.

**Relationship with other modules**: The lower layer depends on McalCdd/Ethernet; see [Eth User Guide](./11_mcu_eth.md). The Acore/Linux side has a separate IgH master implementation; see [EtherCAT (Linux Side)](../04_driver_development/16_driver_ethernet/02_ethercat.md).

## Terminology

| Abbreviation | Full English Name | Description |
| ------ | -------- | -------- |
| SOEM | Simple Open EtherCAT Master | Open-source EtherCAT master **library** for embedded real-time scenarios |
| MainDevice / Master | EtherCAT Main Device | Master; the main functionality implemented by this module |
| SubDevice / Slave | EtherCAT Sub Device | Slave, such as servo, IO, and encoder devices |
| ESC | EtherCAT Slave Controller | Slave controller; hardware that reads and writes frames in real time |
| PDO | Process Data Object | Process data object; periodic real-time data |
| SDO | Service Data Object | Service data object; aperiodic parameter read/write |
| CoE | CANopen over EtherCAT | Mailbox protocol based on the CANopen object dictionary |
| FoE | File over EtherCAT | File transfer protocol over EtherCAT (firmware update) |
| EoE | Ethernet over EtherCAT | Ethernet tunneling over EtherCAT |
| SoE | Servo over EtherCAT | Parameter access protocol for servo drives |
| DC | Distributed Clocks | Distributed clocks, used for time synchronization between master and slaves |
| ESM | EtherCAT State Machine | Slave state machine: INIT / PRE_OP / SAFE_OP / OPERATIONAL |
| WKC | Working Counter | Working counter, used to determine whether the cycle's data was processed correctly by slaves |
| SM / FMMU | SyncManager / Fieldbus Memory Management Unit | Hardware units in the slave used for mailbox and process data mapping |

## SOEM and the MCU-Side Master

SOEM (Simple Open EtherCAT Master) is an open-source software **library** for developing an EtherCAT MainDevice. It is designed for embedded real-time scenarios with a lightweight architecture, so it is suitable for running in resource-constrained environments such as FreeRTOS (for the upstream description, see `McalCdd/EtherCAT/README.md`; for official documentation, see [SOEM Documentation](https://docs.rt-labs.com/soem)).

There are two independent EtherCAT master implementations on the RDK platform:

| Location | Implementation | Runtime Environment | Documentation |
| ---- | ---- | -------- | ---- |
| MCU side | SOEM | FreeRTOS tasks, directly calling McalCdd/Ethernet for send/receive | This document |
| Acore side | IgH EtherCAT Master | Linux kernel module + `ethercat` userspace tool | [EtherCAT (Linux Side)](../04_driver_development/16_driver_ethernet/02_ethercat.md) |

The network binding of the MCU-side master is currently fixed:

- It always uses Ethernet **controller 0** (`ETH_CONTROLLER_IDX`, see `oshw/src/nicdrv.c`); the `ecx_init` parameter `ifname` is not used in the current implementation (and is also marked as deprecated in the example);
- At startup, the example opens the controller through `Eth_Init` + `Eth_SetControllerMode(0, ETH_MODE_ACTIVE)`, and switches back to `ETH_MODE_DOWN` on close;
- Send/receive uses `Eth_ProvideTxBuffer` + `Eth_Transmit(..., ETH_FRAME_TYPE_ECAT, ...)` and `Eth_Receive_ethercat`, with a receive polling timeout of 10 ms.

## Software Architecture

```mermaid
flowchart TB
    App["User application layer<br/>ec_sample / slaveinfo"] --> SOEM["SOEM core layer<br/>ec_main / ec_config / ec_coe / ec_dc / ec_foe"]
    SOEM --> OSAL["OSAL abstraction layer<br/>osal.c (FreeRTOS adaptation)"]
    SOEM --> NIC["OSHW / NIC layer<br/>nicdrv.c / oshw.c"]
    NIC --> HW["Hardware layer<br/>Ethernet controller (ETH 0x88A4)"]
```

| Layer | Module / File | Description | Public Interface |
|------|------------|------|---------|
| **User application layer** | `ec_sample/src/ec_sample.c` | Complete EtherCAT running example, including the real-time task, check task, and startup flow | `EtherCAT_Sample_Start()` / Shell `Ec_Sample_Test` |
| **User application layer** | `slaveinfo/src/slaveinfo.c` | Slave information scan and SDO read/write utility | `EtherCAT_SlaveInfo_Start()` / Shell `Ec_SlaveInfo`, `Ec_SlaveOP` |
| **SOEM core layer** | `core/src/ec_main.c` | Master initialization, state machine, mailbox send/receive, EEPROM read/write | `ecx_init` / `ecx_readstate` / `ecx_writestate`, etc. |
| **SOEM core layer** | `core/src/ec_config.c` | Automatic slave enumeration and PDO mapping configuration | `ecx_config_init` / `ecx_config_map_group` |
| **SOEM core layer** | `core/src/ec_coe.c` | CoE (CANopen over EtherCAT) SDO read/write and object dictionary queries | `ecx_SDOread` / `ecx_SDOwrite` / `ecx_readODlist` |
| **SOEM core layer** | `core/src/ec_dc.c` | Distributed clock (DC) configuration and synchronization | `ecx_configdc` |
| **SOEM core layer** | `core/src/ec_foe.c` | FoE (File over EtherCAT) file transfer | `ecx_FOEread` / `ecx_FOEwrite` |
| **SOEM core layer** | `core/src/ec_eoe.c` | EoE (Ethernet over EtherCAT) Ethernet tunneling | `ecx_EOEsend` / `ecx_EOErecv` |
| **SOEM core layer** | `core/src/ec_soe.c` | SoE (Servo over EtherCAT) servo parameter access | `ecx_SoEread` / `ecx_SoEwrite` |
| **SOEM core layer** | `core/src/ec_base.c` | Low-level EtherCAT frame construction and send/receive | `ecx_send_processdata` / `ecx_receive_processdata` |
| **SOEM core layer** | `core/src/ec_print.c` | Convert error codes and status codes to readable strings | `ec_ALstatuscode2string` / `ecx_elist2string` |
| **OSAL abstraction layer** | `osal/src/osal.c` | FreeRTOS adaptation of OS time, tasks, and mutexes | `osal_usleep` / `osal_mutex_lock`, etc. |
| **OSHW/NIC layer** | `oshw/src/nicdrv.c` | Network send/receive adaptation, mapping SOEM frame operations to McalCdd/Ethernet APIs | `ecx_setupnic` / `ecx_outframe` / `ecx_inframe` |
| **OSHW/NIC layer** | `oshw/src/oshw.c` | Byte order conversion utilities (big/little endian conversion) | `oshw_htons` / `oshw_ntohs` |
| **Hardware layer** | Ethernet controller Controller 0 | Physical network port; sends/receives EtherCAT frames (ETH type `0x88A4`) | McalCdd `Eth_Transmit` / `Eth_Receive_ethercat` |

## Directory Layout

```text
McalCdd/EtherCAT/
├── SConscript                  # Top-level build script
├── README.md                   # Original documentation
├── core/                       # SOEM core source code
│   ├── SConscript
│   ├── src/
│   │   ├── ec_main.c           # Main functions: initialization, state machine, mailbox
│   │   ├── ec_config.c         # Slave auto-configuration (PDO mapping)
│   │   ├── ec_coe.c            # CoE (CANopen over EtherCAT) SDO operations
│   │   ├── ec_dc.c             # Distributed clocks (DC) configuration
│   │   ├── ec_eoe.c            # EoE (Ethernet over EtherCAT)
│   │   ├── ec_foe.c            # FoE (File over EtherCAT)
│   │   ├── ec_soe.c            # SoE (Servo over EtherCAT)
│   │   ├── ec_base.c           # Low-level frame operations
│   │   └── ec_print.c          # Debug print utilities
│   └── inc/
│       ├── nicdrv.h            # NIC driver interface
│       ├── osal.h              # OSAL interface
│       ├── osal_defs.h         # OSAL type definitions
│       ├── oshw.h              # OS/HW utility interface
│       └── soem/
│           ├── soem.h          # Main header (includes everything)
│           ├── ec_main.h       # Data structures and main API declarations
│           ├── ec_type.h       # Basic types, enums, macros
│           ├── ec_options.h    # Compile-time configuration parameters
│           ├── ec_coe.h        # CoE API declarations
│           ├── ec_config.h     # Configuration API declarations
│           ├── ec_dc.h         # DC API declarations
│           ├── ec_eoe.h        # EoE API declarations
│           ├── ec_foe.h        # FoE API declarations
│           ├── ec_soe.h        # SoE API declarations
│           └── ec_print.h      # Print utility declarations
├── osal/                       # FreeRTOS OSAL implementation
│   ├── SConscript
│   └── src/osal.c
└── oshw/                       # Hardware driver adaptation
    ├── SConscript
    └── src/
        ├── nicdrv.c            # McalCdd/Ethernet NIC driver
        └── oshw.c              # Byte order utilities

samples/EtherCAT/
├── SConscript
├── ec_sample/
│   ├── SConscript
│   └── src/ec_sample.c        # Basic run example
└── slaveinfo/
    ├── SConscript
    └── src/slaveinfo.c        # Slave info scan example
```

## Key Data Structures

### ecx_contextt — Master Context

All SOEM APIs take a pointer to this structure as their first parameter. The application layer needs to declare a static variable of this type:

```c
static ecx_contextt ctx;
```

Main members:

| Member | Type | Description |
|------|------|------|
| `port` | `ecx_portt` | Network port (including frame buffers and mutex) |
| `slavelist[]` | `ec_slavet[EC_MAXSLAVE]` | Slave list; index 0 is the broadcast virtual slave |
| `slavecount` | `int` | Number of slaves actually discovered |
| `grouplist[]` | `ec_groupt[EC_MAXGROUP]` | Slave group information |
| `ecaterror` | `boolean` | Whether an EtherCAT error exists |
| `DCtime` | `int64` | Slave DC time (ns) |
| `ENI` | `ec_enit *` | EtherCAT Network Information (optional) |
| `FOEhook` | Function pointer | FoE data callback hook |
| `EOEhook` | Function pointer | EoE data callback hook |
| `manualstatechange` | `int` | 0 = automatic state transition, 1 = manual control |
| `overlappedMode` | `boolean` | Overlapped mode (applicable to TI ESC) |
| `packedMode` | `boolean` | Compact PDO mapping mode |

### ec_slavet — Slave Information

| Member | Description |
|------|------|
| `state` | Current slave state (value of the `ec_state` enumeration) |
| `ALstatuscode` | AL status code; provides the specific reason on error |
| `configadr` | Configured address (station address) |
| `eep_man` / `eep_id` / `eep_rev` | Vendor/product/revision information in EEPROM |
| `Obytes` / `Ibytes` | Number of output/input bytes |
| `outputs` / `inputs` | Pointers to the corresponding regions in the IOmap |
| `hasdc` | Whether distributed clocks are supported |
| `CoEdetails` | CoE capability flags |
| `mbx_proto` | Bitmask of supported mailbox protocols |
| `islost` | Whether the slave has lost its connection |
| `name` | Readable slave name string |

### ec_groupt — Slave Group

| Member | Description |
|------|------|
| `Obytes` / `Ibytes` | Total output/input bytes of the group |
| `outputsWKC` / `inputsWKC` | Expected working counter values |
| `docheckstate` | Flag indicating that a state check needs to be performed |
| `hasdc` | Whether there is a DC slave in the group |

## Slave State Machine

EtherCAT slaves follow the state machine (ESM) below:

```text
  INIT (0x01)
     │
     ▼  I→P
  PRE_OP (0x02)
     │
     ▼  P→S
  SAFE_OP (0x04)
     │
     ▼  S→O
  OPERATIONAL (0x08)
```

Enum values corresponding to each state:

| Enum Value | Numeric Value | Description |
|--------|------|------|
| `EC_STATE_NONE` | 0x00 | Invalid state |
| `EC_STATE_INIT` | 0x01 | Initialization |
| `EC_STATE_PRE_OP` | 0x02 | Pre-operational |
| `EC_STATE_BOOT` | 0x03 | Bootstrap state (firmware update) |
| `EC_STATE_SAFE_OP` | 0x04 | Safe-operational (read-only PDO) |
| `EC_STATE_OPERATIONAL` | 0x08 | Operational (full-duplex PDO) |
| `EC_STATE_ERROR` | 0x10 | Error/ACK |

State writing example:

```c
/* Request all slaves to enter OPERATIONAL */
ctx.slavelist[0].state = EC_STATE_OPERATIONAL;
ecx_writestate(&ctx, 0);
/* Wait for confirmation (2s timeout) */
ecx_statecheck(&ctx, 0, EC_STATE_OPERATIONAL, EC_TIMEOUTSTATE);
```

## API Reference

The interface declarations in this section are in header files under `core/inc/soem/` and can be included all at once through `soem.h`.

### Initialization and Shutdown

#### ecx_init

**Function Prototype**

`int ecx_init(ecx_contextt *context, const char *ifname)`

**Description**

Initialize the EtherCAT master and open the underlying network interface. Internally it calls `ecx_setupnic` to complete NIC initialization. This is a prerequisite for using other interfaces and should be called once after the MCU-side Ethernet driver is ready.

```c
int rv = ecx_init(&ctx, NULL);
if (rv == 0) {
    /* Initialization failed */
}
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer, shared by all subsequent interfaces |
| `ifname` | `const char *` | No | `NULL` | Network interface name. The MCU-side implementation ignores this parameter and always uses Ethernet controller 0; pass `NULL` |

**Return Value**

`int`. Returns a non-zero value on success (the working counter of `ecx_setupnic`), and returns 0 on failure.

#### ecx_close

**Function Prototype**

`void ecx_close(ecx_contextt *context)`

**Description**

Close the EtherCAT master and release underlying network resources. Used in pairs with `ecx_init`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |

**Return Value**

No return value (`void`).

### Slave Configuration

#### ecx_config_init

**Function Prototype**

`int ecx_config_init(ecx_contextt *context)`

**Description**

Scan all slaves on the bus, configure them to the PRE_OP state, and populate `ctx.slavelist[]` and `ctx.slavecount`. Must be called after `ecx_init` and before `ecx_config_map_group`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |

**Return Value**

`int`. Returns the number of discovered slaves (internal working counter `wkc`); 0 means no slaves were found.

#### ecx_config_map_group

**Function Prototype**

`int ecx_config_map_group(ecx_contextt *context, void *pIOmap, uint8 group)`

**Description**

Configure PDO mapping for all slaves in the specified group and map the input/output regions to the `pIOmap` buffer; afterward, process data can be accessed through `ctx.slavelist[i].inputs` / `outputs`.

```c
static uint8 IOmap[4096];
int map_result = ecx_config_map_group(&ctx, IOmap, 0);

/* Desired working counter can be obtained after configuration completes */
ec_groupt *group = &ctx.grouplist[0];
int expectedWKC = (group->outputsWKC * 2) + group->inputsWKC;
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `pIOmap` | `void *` | Yes | — | IO mapping buffer provided by the application (the example uses 4096 bytes) |
| `group` | `uint8` | Yes | — | Group number; 0 indicates the default group |

**Return Value**

`int`. Returns the total number of successfully mapped IO bytes; 0 indicates mapping failure.

#### ecx_reconfig_slave

**Function Prototype**

`int ecx_reconfig_slave(ecx_contextt *context, uint16 slave, int timeout)`

**Description**

Reconfigure the specified slave, used to restore its PDO configuration after a brief disconnection.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `slave` | `uint16` | Yes | — | Slave number (starting from 1; 0 indicates all slaves) |
| `timeout` | `int` | Yes | — | Timeout (µs); `EC_TIMEOUTSTATE` can be used |

**Return Value**

`int`. Returns 0 on failure; on success returns the current state value of the slave (≥ `EC_STATE_PRE_OP`, i.e. 0x02).

#### ecx_recover_slave

**Function Prototype**

`int ecx_recover_slave(ecx_contextt *context, uint16 slave, int timeout)`

**Description**

Recover a slave whose connection was lost: first re-identify the slave using a temporary node address, verify the alias and EEPROM information, then write back the original configured address.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `slave` | `uint16` | Yes | — | Slave number (starting from 1) |
| `timeout` | `int` | Yes | — | Timeout (µs); `EC_TIMEOUTSTATE` can be used |

**Return Value**

`int`. Returns 1 if the slave is still online; returns 0 if the slave does not respond; otherwise returns the working counter for writing back the configured address (> 0 indicates success).

### State Management

#### ecx_readstate

**Function Prototype**

`int ecx_readstate(ecx_contextt *context)`

**Description**

Read the current states of all slaves and update `ctx.slavelist[i].state`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |

**Return Value**

`int`. Returns the lowest-priority state value among all slaves.

#### ecx_writestate

**Function Prototype**

`int ecx_writestate(ecx_contextt *context, uint16 slave)`

**Description**

Write the target state set in `ctx.slavelist[slave].state` to the slave's AL control register, used to drive slave state machine transitions.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `slave` | `uint16` | Yes | — | Slave number; 0 means broadcast to all slaves |

**Return Value**

`int`. Returns the working counter for writing the AL control register; 0 indicates write failure.

#### ecx_statecheck

**Function Prototype**

`uint16 ecx_statecheck(ecx_contextt *context, uint16 slave, uint16 reqstate, int timeout)`

**Description**

Poll and wait for the slave to reach the target state until it succeeds or times out; usually called immediately after `ecx_writestate`.

```c
/* Request all slaves to enter OPERATIONAL */
ctx.slavelist[0].state = EC_STATE_OPERATIONAL;
ecx_writestate(&ctx, 0);
/* Wait for confirmation (2s timeout) */
ecx_statecheck(&ctx, 0, EC_STATE_OPERATIONAL, EC_TIMEOUTSTATE);
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `slave` | `uint16` | Yes | — | Slave number; 0 indicates all slaves |
| `reqstate` | `uint16` | Yes | — | Expected target state, such as `EC_STATE_OPERATIONAL` |
| `timeout` | `int` | Yes | — | Timeout (µs); using `EC_TIMEOUTSTATE` (2 s) is recommended |

**Return Value**

`uint16`. Returns the actual state of the slave when waiting ends; returns 0 on timeout.

### Process Data (PDO)

PDO communication is the core of EtherCAT real-time data exchange and must be called periodically in a dedicated real-time task.

#### ecx_send_processdata

**Function Prototype**

`int ecx_send_processdata(ecx_contextt *context)`

**Description**

Send the process data frame of the default group (group 0), sending the contents of the `outputs` region to the slaves; equivalent to `ecx_send_processdata_group(context, 0)`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |

**Return Value**

`int`. Returns the working counter of the sent frame; 0 indicates send failure.

#### ecx_receive_processdata

**Function Prototype**

`int ecx_receive_processdata(ecx_contextt *context, int timeout)`

**Description**

Receive the process data response frame and update slave inputs into the `inputs` region; equivalent to `ecx_receive_processdata_group(context, 0, timeout)`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `timeout` | `int` | Yes | — | Receive timeout (µs); `EC_TIMEOUTRET` can be used |

**Return Value**

`int`. Returns the working counter (WKC), which should be compared with `expectedWKC` to detect communication anomalies; returns `EC_NOFRAME` (-1) if no frame is received.

#### ecx_send_processdata_group

**Function Prototype**

`int ecx_send_processdata_group(ecx_contextt *context, uint8 group)`

**Description**

Send the process data frame of the specified group, used in multi-group scenarios.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `group` | `uint8` | Yes | — | Group number; 0 indicates the default group |

**Return Value**

`int`. Returns the working counter of the sent frame; 0 indicates send failure.

#### ecx_receive_processdata_group

**Function Prototype**

`int ecx_receive_processdata_group(ecx_contextt *context, uint8 group, int timeout)`

**Description**

Receive the process data response frame of the specified group.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `group` | `uint8` | Yes | — | Group number; 0 indicates the default group |
| `timeout` | `int` | Yes | — | Receive timeout (µs); `EC_TIMEOUTRET` can be used |

**Return Value**

`int`. Returns the working counter (WKC); returns `EC_NOFRAME` (-1) if no frame is received.

#### PDO Data Access

After configuration mapping is complete, PDO data can be read and written directly through pointers in `ec_slavet`:

```c
ec_slavet *slave = &ctx.slavelist[1];

/* Write output data (master → slave) */
memcpy(slave->outputs, &my_output, slave->Obytes);

/* Read input data (slave → master) */
memcpy(&my_input, slave->inputs, slave->Ibytes);
```

### Mailbox Protocols (CoE / SDO)

#### ecx_SDOread

**Function Prototype**

`int ecx_SDOread(ecx_contextt *context, uint16 slave, uint16 index, uint8 subindex, boolean CA, int *psize, void *p, int timeout)`

**Description**

Read an SDO object from the specified slave; this is aperiodic mailbox communication.

```c
uint32_t vendor_id = 0;
int size = sizeof(vendor_id);
int wkc = ecx_SDOread(&ctx, 1, 0x1018, 0x01, FALSE, &size, &vendor_id, EC_TIMEOUTRXM);
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `slave` | `uint16` | Yes | — | Slave number (starting from 1) |
| `index` | `uint16` | Yes | — | Object dictionary index |
| `subindex` | `uint8` | Yes | — | Subindex |
| `CA` | `boolean` | Yes | — | Whether to use Complete Access; fill `FALSE` for single-object reads |
| `psize` | `int *` | Yes | — | Pass in the buffer size; returns the actual number of bytes read |
| `p` | `void *` | Yes | — | Data buffer pointer |
| `timeout` | `int` | Yes | — | Timeout (µs); `EC_TIMEOUTRXM` (700 ms) is recommended |

**Return Value**

`int`. Returns the working counter; > 0 indicates successful read.

#### ecx_SDOwrite

**Function Prototype**

`int ecx_SDOwrite(ecx_contextt *context, uint16 Slave, uint16 Index, uint8 SubIndex, boolean CA, int psize, const void *p, int Timeout)`

**Description**

Write an SDO object to the specified slave.

```c
uint16_t mode = 0x0008; /* For example: set operating mode */
ecx_SDOwrite(&ctx, 1, 0x6060, 0x00, FALSE, sizeof(mode), &mode, EC_TIMEOUTRXM);
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `Slave` | `uint16` | Yes | — | Slave number (starting from 1) |
| `Index` | `uint16` | Yes | — | Object dictionary index |
| `SubIndex` | `uint8` | Yes | — | Subindex |
| `CA` | `boolean` | Yes | — | Whether to use Complete Access; fill `FALSE` for single-object writes |
| `psize` | `int` | Yes | — | Number of bytes of data to write |
| `p` | `const void *` | Yes | — | Pointer to the buffer of data to write |
| `Timeout` | `int` | Yes | — | Timeout (µs); `EC_TIMEOUTRXM` (700 ms) is recommended |

**Return Value**

`int`. Returns the working counter; > 0 indicates successful write.

#### ecx_mbxhandler

**Function Prototype**

`int ecx_mbxhandler(ecx_contextt *context, uint8 group, int limit)`

**Description**

Process the mailbox send/receive queue of the specified group. For slaves that support CoE, it must be called periodically in a cyclic task.

```c
ecx_mbxhandler(&ctx, 0, 4);  /* Process group 0, up to 4 messages */
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `group` | `uint8` | Yes | — | Group number; 0 indicates the default group |
| `limit` | `int` | Yes | — | Maximum number of messages processed in this call |

**Return Value**

`int`. Returns the working counter of mailbox send processing.

#### ecx_slavembxcyclic

**Function Prototype**

`int ecx_slavembxcyclic(ecx_contextt *context, uint16 slave)`

**Description**

Add the specified slave to the cyclic mailbox processing flow.

```c
ecx_slavembxcyclic(&ctx, slave_index);
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `slave` | `uint16` | Yes | — | Slave number (starting from 1) |

**Return Value**

`int`. Returns 1 on success and 0 on failure.

#### ecx_readODlist

**Function Prototype**

`int ecx_readODlist(ecx_contextt *context, uint16 Slave, ec_ODlistt *pODlist)`

**Description**

Read the object dictionary list of the specified slave, used to enumerate CoE objects.

```c
ec_ODlistt ODlist;
ecx_readODlist(&ctx, slave, &ODlist);
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `Slave` | `uint16` | Yes | — | Slave number (starting from 1) |
| `pODlist` | `ec_ODlistt *` | Yes | — | Output parameter; returns the object dictionary list |

**Return Value**

`int`. Returns the working counter; > 0 indicates successful read.

#### ecx_readODdescription

**Function Prototype**

`int ecx_readODdescription(ecx_contextt *context, uint16 Item, ec_ODlistt *pODlist)`

**Description**

Read the description information of the specified entry in the object dictionary.

```c
ecx_readODdescription(&ctx, item, &ODlist);
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `Item` | `uint16` | Yes | — | Object dictionary entry index (selected from the list returned by `ecx_readODlist`) |
| `pODlist` | `ec_ODlistt *` | Yes | — | List populated by `ecx_readODlist` |

**Return Value**

`int`. Returns the working counter; > 0 indicates successful read.

#### ecx_readOE

**Function Prototype**

`int ecx_readOE(ecx_contextt *context, uint16 Item, ec_ODlistt *pODlist, ec_OElistt *pOElist)`

**Description**

Read the entry information (object entry list) of the specified object entry.

```c
ec_OElistt OElist;
ecx_readOE(&ctx, item, &ODlist, &OElist);
```

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `Item` | `uint16` | Yes | — | Object dictionary entry index |
| `pODlist` | `ec_ODlistt *` | Yes | — | List populated by `ecx_readODlist` |
| `pOElist` | `ec_OElistt *` | Yes | — | Output parameter; returns the object entry list |

**Return Value**

`int`. Returns the working counter; > 0 indicates successful read.

### Distributed Clocks (DC)

#### ecx_configdc

**Function Prototype**

`boolean ecx_configdc(ecx_contextt *context)`

**Description**

Configure the distributed clocks of all DC-capable slaves so that they synchronize with the first DC slave. Should be called after `ecx_config_map_group`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |

**Return Value**

`boolean`. Returns `TRUE` if DC slaves exist on the bus and configuration is complete, otherwise returns `FALSE`.

#### DC Time Synchronization (PI Controller)

The application layer usually uses a PI controller to align the local system clock with DC time; see `ec_sample.c` for an example:

```c
static float pgain = 0.01f;
static float igain = 0.00002f;
static int64 syncoffset = 500000; /* 500µs offset */

void ec_sync(int64 reftime, int64 cycletime, int64 *offsettime)
{
    static int64 integral = 0;
    int64 delta = (reftime - syncoffset) % cycletime;
    if (delta > (cycletime / 2)) delta -= cycletime;
    integral += -delta;
    *offsettime = (int64)((-delta * pgain) + (integral * igain));
}
```

Used in the real-time task:

```c
if (ctx.slavelist[0].hasdc && (wkc > 0))
{
    ec_sync(ctx.DCtime, cycletime, &toff);
}
```

### Error Handling

#### ecx_iserror

**Function Prototype**

`boolean ecx_iserror(ecx_contextt *context)`

**Description**

Check whether there are unread errors in the error stack.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |

**Return Value**

`boolean`. Returns `TRUE` if the error stack is non-empty, otherwise `FALSE`.

#### ecx_poperror

**Function Prototype**

`boolean ecx_poperror(ecx_contextt *context, ec_errort *Ec)`

**Description**

Pop an error from the error stack; usually called in a loop while polling until `ecx_iserror` returns `TRUE`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|------|------|------|------|------|
| `context` | `ecx_contextt *` | Yes | — | Master context pointer |
| `Ec` | `ec_errort *` | Yes | — | Output parameter; returns the popped error information |

**Return Value**

`boolean`. Returns `TRUE` if an error was popped successfully; returns `FALSE` if the error stack is empty.

#### Error Information Structure and Types

`ec_errort` structure:

| Member | Description |
|------|------|
| `Time` | Error occurrence time |
| `Slave` | Slave number that generated the error |
| `Index` / `SubIdx` | CoE object index/subindex |
| `Etype` | Error type (`ec_err_type` enumeration) |
| `AbortCode` | SDO abort code (valid for CoE errors) |

Error type enumeration:

| Enum Value | Description |
|--------|------|
| `EC_ERR_TYPE_SDO_ERROR` | SDO error |
| `EC_ERR_TYPE_EMERGENCY` | Emergency message |
| `EC_ERR_TYPE_PACKET_ERROR` | Packet error |
| `EC_ERR_TYPE_FOE_ERROR` | FoE error |
| `EC_ERR_TYPE_SOE_ERROR` | SoE error |
| `EC_ERR_TYPE_MBX_ERROR` | Mailbox error |


## Quick Start: ec_sample

`samples/EtherCAT/ec_sample/src/ec_sample.c` provides a complete EtherCAT master running example, demonstrating the full flow from initialization to running to shutdown.

### Overall Flow

```text
EtherCAT_Sample_Start(cycle_time_us)
       │
       ├─ xTaskCreate("ECAT_RT", ecatthread, ...)      ← highest priority
       ├─ xTaskCreate("ECAT_CHK", ecatcheck, ...)      ← low priority
       └─ xTaskCreate("ECAT_BRINGUP", EtherCAT_Bringup_Task, ...)
                │
                └─ ecatbringup()
                        ├─ ecx_init(&ctx, NULL)
                        ├─ ecx_config_init(&ctx)
                        ├─ ecx_config_map_group(&ctx, IOmap, 0)
                        ├─ ecx_configdc(&ctx)
                        ├─ ecx_slavembxcyclic()        ← register CoE slaves
                        ├─ ecx_writestate() → OPERATIONAL
                        ├─ [run loop 500×20ms]
                        └─ ecx_writestate() → SAFE_OP → INIT
```

### Start Function

```c
/**
 * Start EtherCAT sample
 * @param cycle_time_us  Cycle time (microseconds); pass 0 to use the default 1000µs
 * @return 0 = success
 */
int EtherCAT_Sample_Start(int cycle_time_us);
```

### Real-Time Task (ecatthread)

Runs at the highest FreeRTOS priority and executes periodically:

```c
void ecatthread(void *pvParameters)
{
    /* Wait for mapping to complete */
    while (!mappingdone) osal_usleep(100);

    /* Get initial time reference */
    osal_get_monotonic_time(&ts);

    while (1)
    {
        /* Compute and wait for the start of the next cycle */
        add_time_ns(&ts, cycletime + toff);
        osal_monotonic_sleep(&ts);

        if (dorun > 0)
        {
            wkc = ecx_receive_processdata(&ctx, EC_TIMEOUTRET);

            /* DC time synchronization */
            if (ctx.slavelist[0].hasdc && (wkc > 0))
                ec_sync(ctx.DCtime, cycletime, &toff);

            /* Mailbox handling */
            ecx_mbxhandler(&ctx, 0, 4);

            ecx_send_processdata(&ctx);
        }

        vTaskDelay(1);
    }
}
```

### Fault Detection Task (ecatcheck)

Runs at low priority (executes once every 10ms) and is responsible for monitoring and recovering abnormal slaves:

```c
void ecatcheck(void *pvParameters)
{
    while (1)
    {
        if (inOP && ((dowkccheck > 2) || ctx.grouplist[0].docheckstate))
        {
            ecx_readstate(&ctx);
            for (int i = 1; i <= ctx.slavecount; i++)
            {
                if (slave->state == (EC_STATE_SAFE_OP + EC_STATE_ERROR))
                    /* Clear error ACK */
                else if (slave->state == EC_STATE_SAFE_OP)
                    /* Push back to OPERATIONAL */
                else if (slave->state > EC_STATE_NONE)
                    ecx_reconfig_slave(...);  /* Reconfigure */
                else if (slave->islost)
                    ecx_recover_slave(...);   /* Recover */
            }
        }
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}
```

### FreeRTOS Task Parameters Summary

| Task Name | Function | Stack Size | Priority |
|--------|------|--------|--------|
| `ECAT_RT` | `ecatthread` | `configMINIMAL_STACK_SIZE × 8` | `configMAX_PRIORITIES - 1` (highest) |
| `ECAT_CHK` | `ecatcheck` | `configMINIMAL_STACK_SIZE × 8` | `tskIDLE_PRIORITY + 1` |
| `ECAT_BRINGUP` | `EtherCAT_Bringup_Task` | `configMINIMAL_STACK_SIZE × 10` | `configMAX_PRIORITIES - 2` |

:::warning
`ecx_config_map_group` consumes a relatively large amount of stack space, so the Bringup task uses a larger stack.
:::

## Slave Information Query: slaveinfo

`samples/EtherCAT/slaveinfo/src/slaveinfo.c` provides a tool that scans and prints detailed information about all slaves on the bus.

### Start Function

```c
/**
 * Start slave info scan
 * @param sdo_flag  Whether to print SDO object dictionary info
 * @param map_flag  Whether to print PDO mapping info
 */
int EtherCAT_SlaveInfo_Start(boolean sdo_flag, boolean map_flag);
```

### Output Content

After the scan completes, the following information is printed for each slave one by one:

- Slave number and name
- Vendor ID, product code, revision number, and serial number
- Number of output/input bytes
- Supported mailbox protocols (CoE / FoE / EoE / SoE / AoE)
- SM (SyncManager) configuration
- FMMU configuration
- DC support and parameters
- PDO mapping details (`-map` flag)
- Object dictionary entries (`-sdo` flag)

### SDO Operation Command

SDO read/write can be executed directly through Shell commands:

```c
/**
 * @param slave    Slave number
 * @param index    Object index (hex)
 * @param subindex Subindex
 * @param value    Value to write (ignored for read operations)
 * @param action   1=read, 2=write
 */
int Ec_SlaveOP(uint16 slave, uint16 index, uint8 subindex, uint8 value, uint16 action);
```

## Shell Command Interface

Both example programs register commands with the Shell system through the `SHELL_EXPORT_CMD` macro, which can be called directly at runtime:

### `Ec_Sample_Test`

```text
Ec_Sample_Test [ifname] [cyc_time_us]
```

Start the EtherCAT example (`ifname` parameter is deprecated; `cyc_time_us=0` uses the default 1ms cycle).

Example:

```bash
Ec_Sample_Test "" 2000    # Run with a 2ms cycle
Ec_Sample_Test "" 0       # Default 1ms cycle
```

### `Ec_SlaveInfo`

```text
Ec_SlaveInfo [-sdo] [-map]
```

Scan and print slave information. Optional parameters:
- `-sdo`: also print the SDO object dictionary
- `-map`: also print the PDO mapping

### `Ec_SlaveOP`

```text
Ec_SlaveOP <upload|download> <slave> <index> <subindex> [value]
```

Directly perform an SDO read (`upload`) or write (`download`) operation on the slave; the write operation requires an additional `value` parameter.

## Platform Adaptation Layer

### OSAL (Operating System Abstraction Layer)

**File**: `osal/src/osal.c`

Abstracts SOEM's operating system dependencies into a unified interface; the current implementation is based on **FreeRTOS**.

| OSAL Function | FreeRTOS Implementation | Description |
|-----------|--------------|------|
| `osal_usleep(usec)` | `vTaskDelay(pdMS_TO_TICKS(...))` | Microsecond-level sleep |
| `osal_get_monotonic_time(ts)` | `xTaskGetTickCount()` | Get monotonic time |
| `osal_monotonic_sleep(ts)` | `vTaskDelay(target_ticks - now)` | Absolute-time sleep |
| `osal_timer_start(t, us)` | Calculate the deadline | Start timer |
| `osal_timer_is_expired(t)` | Compare with the current time | Check timeout |
| `osal_mutex_create()` | `xSemaphoreCreateMutex()` | Create mutex |
| `osal_mutex_lock(m)` | `xSemaphoreTake(portMAX_DELAY)` | Lock |
| `osal_mutex_unlock(m)` | `xSemaphoreGive()` | Unlock |
| `osal_thread_create(...)` | `xTaskCreate(..., tskIDLE_PRIORITY+1)` | Create normal thread |
| `osal_thread_create_rt(...)` | `xTaskCreate(..., MAX_PRIORITIES-1)` | Create real-time thread |
| `osal_malloc(size)` | `pvPortMalloc(size)` | Memory allocation |
| `osal_free(ptr)` | `vPortFree(ptr)` | Memory free |

### OSHW / NIC Driver Layer

**File**: `oshw/src/nicdrv.c`

Adapts SOEM's network hardware dependencies to the McalCdd/Ethernet driver (`Eth.h`).

#### Low-Level Platform Interfaces

| Function | Description |
|------|------|
| `ec_plat_init(ifname)` | Initialize the Eth controller (call `Eth_Init` + `Eth_SetControllerMode(ACTIVE)`) |
| `ec_plat_close()` | Close the Eth controller (`Eth_SetControllerMode(DOWN)`) |
| `ec_plat_send(frame, len)` | Send a frame (`Eth_ProvideTxBuffer` + `Eth_Transmit`) |
| `ec_plat_recv(frame, maxlen)` | Receive a frame (`Eth_Receive_ethercat`, timeout 10ms) |

#### Key Configuration

```c
#define ETH_FRAME_TYPE_ECAT  0x88A4U  /* EtherCAT frame type */
#define ETH_CONTROLLER_IDX   0U       /* Use controller 0 */
#define ETH_TX_PRIORITY      0U       /* TX priority */
#define ETH_RX_BUFFER_SIZE   1536U    /* RX buffer size */
```

#### SOEM NIC Interfaces (Upper-Layer Calls)

| Function | Description |
|------|------|
| `ecx_setupnic(port, ifname, secondary)` | Initialize the port, create the mutex, and set frame buffers |
| `ecx_closenic(port)` | Close the port |
| `ecx_outframe(port, idx, stacknumber)` | Send the frame with the specified index |
| `ecx_inframe(port, idx, stacknumber)` | Receive and parse the frame with the specified index |
| `ecx_waitinframe(port, idx, timeout)` | Wait for the frame with the specified index; supports timeout |
| `ecx_srconfirm(port, idx, timeout)` | Send and confirm (with retries) |

## Configuration Macro Reference

All configuration macros are defined in `core/inc/soem/ec_options.h`:

| Macro Name | Default Value | Description |
|------|--------|------|
| `EC_MAXSLAVE` | 200 | Maximum number of slaves |
| `EC_MAXGROUP` | 2 | Maximum number of groups |
| `EC_MAXBUF` | 16 | Number of frame buffers per channel |
| `EC_MAXMBX` | 1486 | Maximum mailbox bytes |
| `EC_MBXPOOLSIZE` | 32 | Mailbox pool size |
| `EC_MAXEEPDO` | 0x200 | Maximum number of EEPROM PDO entries |
| `EC_MAXSM` | 8 | Maximum number of SMs per slave |
| `EC_MAXFMMU` | 4 | Maximum number of FMMUs per slave |
| `EC_MAXNAME` | 40 | Maximum readable name length |
| `EC_MAXODLIST` | 1024 | Maximum object dictionary list entries |
| `EC_MAXOELIST` | 256 | Maximum object entry list entries |
| `EC_MAX_MAPT` | 1 | Number of mapping concurrent threads |
| `EC_LOGGROUPOFFSET` | 16 | Group logical address offset (2^16) |
| `EC_MAXELIST` | 64 | Maximum error list entries |
| `EC_MAXIOSEGMENTS` | 64 | Maximum IO segments per group |

## Timeout Constant Reference

Defined in `core/inc/soem/ec_options.h`:

| Constant | Value (µs) | Applicable Scenario |
|------|---------|---------|
| `EC_TIMEOUTRET` | 2,000 | Normal frame send/receive timeout |
| `EC_TIMEOUTRET3` | 6,000 | Triple retry timeout |
| `EC_TIMEOUTSAFE` | 20,000 | Safe transmission (wireless, etc.) |
| `EC_TIMEOUTEEP` | 20,000 | EEPROM read/write timeout |
| `EC_TIMEOUTTXM` | 20,000 | Mailbox send timeout |
| `EC_TIMEOUTRXM` | 700,000 | Mailbox receive timeout (SDO, etc.) |
| `EC_TIMEOUTSTATE` | 2,000,000 | State transition timeout |

## FAQ and Troubleshooting

### Q1: `ecx_init` returns 0, initialization failed

**Possible Causes**:
- The `Eth_Init` or `Eth_SetControllerMode` call failed
- Controller 0 is not correctly configured or is not powered
- The MCU network port speed and the slave network port speed are inconsistent

**Troubleshooting**:
1. Confirm that the McalCdd/Ethernet module is correctly initialized (`Eth_Platform_Inited` flag)
2. Check the hardware connection and Ethernet controller configuration
3. Check whether the MCU port speed and the slave speed are consistent

### Q2: `ecx_config_init` returns 0, no slaves found

**Possible Causes**:
- Network cable not connected or slave not powered
- Ethernet frame type mismatch (should be `0x88A4`)
- Receive filter does not pass EtherCAT frames
- MCU network port speed and slave network port speed are inconsistent

**Troubleshooting**:
1. Confirm that the physical connection is normal
2. Check whether the `ETH_FRAME_TYPE_ECAT` macro is `0x88A4`
3. Check whether `Eth_Receive_ethercat` is correctly implemented and can receive EtherCAT frames
4. Check whether the MCU port speed and the slave speed are consistent

### Q3: WKC persistently does not match expectedWKC

**Possible Causes**:
- Slave communication interrupted (disconnected/reset)
- Cycle time is too short for the slave to respond in time
- IOmap mapping is inconsistent

**Troubleshooting**:
1. Check the `ecatcheck` task log to confirm whether there is a `slave lost` warning
2. Appropriately increase `cycletime` (for example, from 1ms to 2ms)
3. Call `ecx_readstate` to check each slave's `state` and `ALstatuscode`

### Q4: Slave stuck in SAFE_OP, cannot enter OPERATIONAL

**Possible Causes**:
- PDO mapping error (`map_result` is 0 or abnormal)
- Slave `ALstatuscode` reports an error

**Troubleshooting**:
1. Print `map_result` and `expectedWKC`
2. After executing `ecx_readstate`, print each slave's `ALstatuscode`
3. Common ALstatuscode values:
   - `0x001B`: SyncManager watchdog timeout; the slave did not receive periodic process data within the agreed time
   - `0x001D`: Invalid output configuration; SM2 / RxPDO related configuration, address, or mapping is invalid
   - `0x001E`: Invalid input configuration; SM3 / TxPDO related configuration, address, or mapping is invalid

### Q5: Stack Overflow

`ecx_config_map_group` recursively processes slave EEPROM data and consumes a relatively large amount of stack space.

**Solution**:
- Ensure the Bringup task uses a sufficiently large stack: `configMINIMAL_STACK_SIZE * 10` or larger
- Call `uxTaskGetStackHighWaterMark` before and after task execution to monitor stack usage

### Q6: How to read/write SDO at runtime

SDO operations can be called in any task (not real-time safe; should not be called in `ecatthread`):

```c
uint32_t value = 0;
int size = sizeof(value);
/* Read slave 1, object 0x1018 subindex 0x02 (revision number) */
int wkc = ecx_SDOread(&ctx, 1, 0x1018, 0x02, FALSE, &size, &value, EC_TIMEOUTRXM);
if (wkc > 0)
{
    LOG_INFO("Revision: 0x%08X\n", value);
}
```

### Q7: How to update slave firmware via FoE

1. Switch the slave to the BOOT state:

   ```c
   ctx.slavelist[slave].state = EC_STATE_BOOT;
   ecx_writestate(&ctx, slave);
   ecx_statecheck(&ctx, slave, EC_STATE_BOOT, EC_TIMEOUTSTATE);
   ```

2. Call the FoE write interface (see `ec_foe.h`)
3. After completion, switch the slave back: INIT → PRE_OP → SAFE_OP → OPERATIONAL

## Test Cases

This chapter only describes how to use the **3 commands** registered through Shell under the `samples/EtherCAT/` directory. All operations are performed in the serial Shell interactive interface without modifying code.

:::note[General Prerequisites]
Applies to all test cases:

- The target board is powered on and the serial Shell can interact normally
- At least one EtherCAT slave is connected to the board Ethernet port (controller 0) through a network cable
- The `USE_SHELL_CMD` macro was enabled when the project was built
:::

### Shell Command Quick Reference

| Command | Source File | Function |
|------|---------|------|
| `Ec_SlaveInfo` | `slaveinfo/src/slaveinfo.c` | Scan slave information; can append `-sdo` / `-map` options |
| `Ec_SlaveOP` | `slaveinfo/src/slaveinfo.c` | SDO read (upload) / write (download) |
| `Ec_Sample_Test` | `ec_sample/src/ec_sample.c` | Start the complete EtherCAT running example |

### Ec_SlaveInfo: Basic Slave Information Scan

**Test Purpose**: Scan the bus and print basic hardware information for all slaves.

**Command Format**:

```bash
Ec_SlaveInfo -sdo
Ec_SlaveInfo -map
Ec_SlaveInfo -sdo -map
```

:::warning
`Ec_SlaveInfo` must have at least one parameter (`-sdo` or `-map`); without parameters it prints the usage prompt and exits.
:::

**Parameter Meanings**:

| Parameter | Description |
|------|------|
| `-sdo` | Print the slave CoE object dictionary (SDO information); the slave must support CoE |
| `-map` | Print the slave PDO mapping (IO point list) |
| `-sdo -map` | Print both |

**Operation Steps**:

1. View only basic slave information and PDO mapping (relatively fast, about 2-5 seconds):

   ```bash
   Ec_SlaveInfo -map
   ```

2. View only the object dictionary (takes longer, about 10-60 seconds depending on the slave object count):

   ```bash
   Ec_SlaveInfo -sdo
   ```

3. Full query (including both PDO mapping and object dictionary):

   ```bash
   Ec_SlaveInfo -sdo -map
   ```

**Expected Log Output** (using `-map` as an example):

```console
D-Robotics:/$ [0115.275660 0]INFO: Starting EtherCAT SDO write operation
[0115.275739 0]INFO: intmbxpool mbxp: mutex:
[0115.276190 0]INFO: ec_config_init
[0115.285230 0]INFO: ec_config_init wkc == 1
[0115.298250 0]INFO: ec_config_init context->slavecount == 1
[0115.434372 0]INFO: ec_config_map_group IOmap: group:216031240
[0115.435387 0]INFO:  >Slave 1, configadr 1001, state 2
[0115.436381 0]INFO: getmbx item:0 mbx:0x0CC52480
[0115.437401 0]INFO: dropmbx item:0 mbx:
[0115.438394 0]INFO: getmbx item:1 mbx:0x0CC52A4F
[0115.439400 0]INFO: dropmbx item:1 mbx:
[0115.440385 0]INFO: getmbx item:2 mbx:0x0CC5301E
[0115.441400 0]INFO: dropmbx item:2 mbx:
[0115.442390 0]INFO: getmbx item:3 mbx:0x0CC535ED
[0115.443424 0]INFO: dropmbx item:3 mbx:
[0115.444389 0]INFO: getmbx item:4 mbx:0x0CC53BBC
[0115.445410 0]INFO: dropmbx item:4 mbx:
[0115.448400 0]INFO: getmbx item:5 mbx:0x0CC5418B
[0115.449417 0]INFO: dropmbx item:5 mbx:
[0115.450395 0]INFO: getmbx item:6 mbx:0x0CC5475A
[0115.451410 0]INFO: dropmbx item:6 mbx:
[0115.452393 0]INFO: getmbx item:7 mbx:0x0CC54D29
[0115.453435 0]INFO: dropmbx item:7 mbx:
[0115.454399 0]INFO: getmbx item:8 mbx:0x0CC552F8
[0115.455420 0]INFO: dropmbx item:8 mbx:
[0115.458410 0]INFO: getmbx item:9 mbx:0x0CC558C7
[0115.459427 0]INFO: dropmbx item:9 mbx:
[0115.460405 0]INFO: getmbx item:10 mbx:0x0CC55E96
[0115.461420 0]INFO: dropmbx item:10 mbx:
[0115.464405 0]INFO: getmbx item:11 mbx:0x0CC56465
[0115.465441 0]INFO: dropmbx item:11 mbx:
[0115.465507 0]INFO:   CoE Osize:16 Isize:528
[0115.465757 0]INFO:   SM programming
[0115.466404 0]INFO:     SM2 Type:3 StartAddr:4x Flags:8x
[0115.467421 0]INFO:     SM3 Type:4 StartAddr:4x Flags:8x
...
[0131.040524 0]INFO:  UNSIGNED32   data16X 0x2X
[0131.040990 0]INFO: End slaveinfo, close socket
[0131.041543 0]INFO: Slaveinfo task completed
```

**Criteria**:

| Check Item | Pass Condition |
|--------|---------|
| Slave discovery | Log shows `N slaves found and configured.` (N ≥ 1) |
| Basic information | Each slave prints `Name`, `Output size`, `Input size`, `State` |
| PDO mapping (`-map`) | Prints the address/index/bit width list of `SM2 outputs` or `SM3 inputs` |
| Object dictionary (`-sdo`) | Prints the CoE object list, including at least `0x1000`, `0x1018` |
| Normal exit | Log shows `End slaveinfo, close socket` |

**Usage Error Prompt** (when no parameters are given):

```console
Input error, please check the entered characters!
Usage:
  Ec_SlaveInfo <-sdo> <-map>
    -sdo: print SDO info
    -map: print mapping
  Examples:
  Ec_SlaveInfo -sdo -map - print SDO info and mapping
  Ec_SlaveInfo -sdo - print SDO info
  Ec_SlaveInfo -map - print mapping
```

### Ec_SlaveOP upload: SDO Read

**Test Purpose**: Directly read the current value of a specified SDO object of a slave through a Shell command.

**Command Format**:

```text
Ec_SlaveOP upload <slave> <index> <subindex>
```

| Parameter | Type | Description |
|------|------|------|
| `upload` | Fixed string | Perform a read operation |
| `<slave>` | Integer (starting from 0) | Slave position number, **starting from 0** (internally +1 to convert to the configured address) |
| `<index>` | Hexadecimal integer | Object dictionary index, such as `0x1018` |
| `<subindex>` | Integer | Subindex, such as `1` |

:::warning
The `Ec_SlaveOP` parameter `slave` starts from **0**; internally it is automatically +1 to correspond to the first slave.
:::

**Operation Steps**:

Read the led8 value of the first slave (`slave=0`) (`0x7010:08`):

```bash
Ec_SlaveOP upload 0 0x7010 8
```

**Expected Log Output**:

```console
D-Robotics:/$ Ec_SlaveOP upload 0 0x7010 8

D-Robotics:/$ [0238.504638 0]INFO: Starting EtherCAT SDO write operation
[0238.504717 0]INFO: intmbxpool mbxp: mutex:
[0238.505168 0]INFO: ec_config_init
[0238.514190 0]INFO: ec_config_init wkc == 1
[0238.527181 0]INFO: ec_config_init context->slavecount == 1
[0238.663320 0]INFO: ec_config_map_group IOmap: group:216031240
[0238.664339 0]INFO:  >Slave 1, configadr 1001, state 2
[0238.665328 0]INFO: getmbx item:0 mbx:0x0CC52480
[0238.666330 0]INFO: dropmbx item:0 mbx:
[0238.667326 0]INFO: getmbx item:1 mbx:0x0CC52A4F
[0238.668340 0]INFO: dropmbx item:1 mbx:
[0238.669348 0]INFO: getmbx item:2 mbx:0x0CC5301E
[0238.670335 0]INFO: dropmbx item:2 mbx:
[0238.671330 0]INFO: getmbx item:3 mbx:0x0CC535ED
[0238.672344 0]INFO: dropmbx item:3 mbx:
[0238.673333 0]INFO: getmbx item:4 mbx:0x0CC53BBC
[0238.674367 0]INFO: dropmbx item:4 mbx:
[0238.675334 0]INFO: getmbx item:5 mbx:0x0CC5418B
[0238.676349 0]INFO: dropmbx item:5 mbx:
[0238.677340 0]INFO: getmbx item:6 mbx:0x0CC5475A
[0238.678343 0]INFO: dropmbx item:6 mbx:
[0238.679361 0]INFO: getmbx item:7 mbx:0x0CC54D29
[0238.680353 0]INFO: dropmbx item:7 mbx:
...
[0238.708362 0]INFO: getmbx item:13 mbx:0x0CC57003
[0238.709399 0]INFO: dropmbx item:13 mbx:
[0238.709463 0]INFO: value == 0x0
[0238.709583 0]INFO: SDO read operation successful
[0238.710159 0]INFO: EtherCAT SDO write task completed
```

**Criteria**:

| Check Item | Pass Condition |
|--------|---------|
| Slave discovery | Log shows `N slaves found and configured.` (N ≥ 1) |
| Read success | Log shows `value == 0xXXXXXXXX` and `SDO read operation successful` |
| No error | No `SDO read operation failed` or `timeout` |

**Usage Error Prompt** (when parameters are incorrect):

```console
Input error, please check the entered characters!
Usage:
  Ec_SlaveCtl <download/upload> <slave> <index> <subindex> <value>
    download/upload: spi bus id
    slave: slave number
    index: index to write
    subindex: subindex to write or read
    value: the data written or the value obtained.
  Examples:
  Ec_SlaveCtl download 0 0x7010 0x8 1 - Set subindex 0x8 of 0x7010 to 1.
```

### Ec_SlaveOP download: SDO Write

**Test Purpose**: Write a new value to a specified SDO object of a slave through a Shell command, and confirm that the write takes effect by reading it back.

**Command Format**:

```text
Ec_SlaveOP download <slave> <index> <subindex> <value>
```

| Parameter | Type | Description |
|------|------|------|
| `download` | Fixed string | Perform a write operation |
| `<slave>` | Integer (starting from 0) | Slave position number, **starting from 0** |
| `<index>` | Hexadecimal integer | Object dictionary index |
| `<subindex>` | Integer | Subindex |
| `<value>` | Integer | Value to write (decimal or hexadecimal) |

:::warning
The write operation is executed after the slave switches to the SAFE_OP state; after the operation completes, the slave is closed (`ecx_close`).
:::

**Operation Steps**:

**Example 1**: Write the output control word (`0x7010:0x08`) of the first slave and set it to `1`:

```bash
Ec_SlaveOP download 0 0x7010 8 1
```

**Verification Step**: Immediately read back after writing to confirm:

```bash
Ec_SlaveOP upload 0 0x7010 8
```

**Expected Log Output** (write flow):

```console
D-Robotics:/$ Ec_SlaveOP download 0 0x7010 8 1

D-Robotics:/$ [0317.724882 0]INFO: Starting EtherCAT SDO write operation
[0317.724962 0]INFO: intmbxpool mbxp: mutex:
[0317.725415 0]INFO: ec_config_init
[0317.734450 0]INFO: ec_config_init wkc == 1
[0317.747428 0]INFO: ec_config_init context->slavecount == 1
[0317.883567 0]INFO: ec_config_map_group IOmap: group:216031240
[0317.884597 0]INFO:  >Slave 1, configadr 1001, state 2
[0317.885574 0]INFO: getmbx item:0 mbx:0x0CC52480
[0317.886577 0]INFO: dropmbx item:0 mbx:
[0317.887568 0]INFO: getmbx item:1 mbx:0x0CC52A4F
[0317.888587 0]INFO: dropmbx item:1 mbx:
[0317.889595 0]INFO: getmbx item:2 mbx:0x0CC5301E
[0317.890581 0]INFO: dropmbx item:2 mbx:
[0317.891578 0]INFO: getmbx item:3 mbx:0x0CC535ED
[0317.892590 0]INFO: dropmbx item:3 mbx:
[0317.893584 0]INFO: getmbx item:4 mbx:0x0CC53BBC
[0317.894613 0]INFO: dropmbx item:4 mbx:
[0317.895580 0]INFO: getmbx item:5 mbx:0x0CC5418B
[0317.896592 0]INFO: dropmbx item:5 mbx:
[0317.897587 0]INFO: getmbx item:6 mbx:0x0CC5475A
[0317.898589 0]INFO: dropmbx item:6 mbx:
[0317.899601 0]INFO: getmbx item:7 mbx:0x0CC54D29
[0317.900599 0]INFO: dropmbx item:7 mbx:
[0317.901592 0]INFO: getmbx item:8 mbx:0x0CC552F8
[0317.902593 0]INFO: dropmbx item:8 mbx:
[0317.903589 0]INFO: getmbx item:9 mbx:0x0CC558C7
[0317.904633 0]INFO: dropmbx item:9 mbx:
[0317.905590 0]INFO: getmbx item:10 mbx:0x0CC55E96
[0317.906597 0]INFO: dropmbx item:10 mbx:
[0317.907593 0]INFO: getmbx item:11 mbx:0x0CC56465
[0317.908609 0]INFO: dropmbx item:11 mbx:
[0317.908675 0]INFO:   CoE Osize:16 Isize:48
[0317.908915 0]INFO:   SM programming
[0317.909615 0]INFO:     SM2 Type:3 StartAddr:4x Flags:8x
[0317.910587 0]INFO:     SM3 Type:4 StartAddr:4x Flags:8x
[0317.910665 0]INFO:   OUTPUT MAPPING
[0317.911040 0]INFO:     FMMU 0
[0317.911398 0]INFO:       SM2
[0317.912590 0]INFO:     slave 1 Outputs  startbit 216031240
[0317.912669 0]INFO:  =Slave 1, INPUT MAPPING
[0317.913121 0]INFO:     FMMU 1
[0317.913504 0]INFO:       SM3
[0317.914616 0]INFO:     Inputs  startbit 216031242
[0317.914686 0]INFO:  =Slave 1, MBXSTATUS MAPPING
[0317.916593 0]INFO: IOmapSize 9
[0317.926610 0]INFO: getmbx item:12 mbx:0x0CC56A34
[0317.927624 0]INFO: dropmbx item:12 mbx:
[0317.928608 0]INFO: getmbx item:13 mbx:0x0CC57003
[0317.929650 0]INFO: dropmbx item:13 mbx:
[0317.929714 0]INFO: SDO write operation successful
[0317.930041 0]INFO: EtherCAT SDO write task completed
```

**Expected Log Output** (read-back verification):

```console
[0338.976953 0]INFO:     Inputs  startbit 216031242
[0338.977023 0]INFO:  =Slave 1, MBXSTATUS MAPPING
[0338.978932 0]INFO: IOmapSize 9
[0338.988949 0]INFO: getmbx item:12 mbx:0x0CC56A34
[0338.989947 0]INFO: dropmbx item:12 mbx:
[0338.990947 0]INFO: getmbx item:13 mbx:0x0CC57003
[0338.991977 0]INFO: dropmbx item:13 mbx:
[0338.992041 0]INFO: value == 0x1
[0338.992161 0]INFO: SDO read operation successful
[0338.992737 0]INFO: EtherCAT SDO write task completed
```

**Criteria**:

| Check Item | Pass Condition |
|--------|---------|
| Write success | Log shows `SDO write operation successful` |
| Read-back consistent | The `upload` read-back value is the same as the `download` written value |
| No error | No `SDO write operation failed` or `Failed to reach SAFE_OP` |

**Common Failure Causes**:

| Symptom | Cause | Handling |
|------|------|---------|
| `Failed to reach SAFE_OP state for SDO write` | Slave not connected or initialization failed | Check the network cable and slave power |
| `SDO write operation failed` | Object is read-only or value is out of range | First use `-sdo` to confirm access permissions and data type range |
| `No slaves found for SDO write` | No slaves on the bus | Check the physical connection |

### Ec_Sample_Test: Default Cycle Operation

**Test Purpose**: Verify the complete EtherCAT master running flow, including initialization, PDO data exchange, and automatic shutdown, using the default 1ms cycle.

**Command Format**:

```text
Ec_Sample_Test <ifname> <cyc_time_us>
```

| Parameter | Type | Description |
|------|------|------|
| `<ifname>` | String | Network interface name (deprecated; fill empty string `""`, the driver always uses controller 0) |
| `<cyc_time_us>` | Integer (µs) | PDO communication cycle; fill `0` to use the default value 1000µs (1ms) |

**Operation Steps**:

Start with the default 1ms cycle:

```bash
Ec_Sample_Test "" 0
```

**Operation Description**:
- After the command executes, 3 FreeRTOS tasks are created and the Shell returns immediately (tasks run in the background)
- The `ECAT_BRINGUP` task is responsible for completing initialization and advancing to the OPERATIONAL state
- The `ECAT_RT` task executes PDO send/receive once every 1ms at the highest priority
- The `ECAT_CHK` task polls slave health every 10ms at low priority
- The system runs in the OPERATIONAL state for about **10 seconds** (500 × 20ms loop), then automatically exits to INIT and cleans up tasks

**Expected Log Output (Complete Flow)**:

```console
D-Robotics:/$ Ec_Sample_Test
[065.290630 0]INFO: SOEM (Simple Open EtherCAT Master) ec_sample
[065.290708 0]INFO: Starting EtherCAT sample with cycle time: 1000000 us
[065.292044 0]INFO: Starting EtherCAT bringup task with stack size: 720
[065.292440 0]INFO: Initial stack high water mark: 836
[065.292895 0]INFO: EtherCAT Startup
[065.293313 0]INFO: intmbxpool mbxp: mutex:
[065.293834 0]INFO: ec_config_init

D-Robotics:/$ [065.302668 0]INFO: ec_config_init wkc == 1
[065.315680 0]INFO: ec_config_init context->slavecount == 1
[065.451817 0]INFO: Calling ecx_config_map_group (this may cause stack overflow)
[065.452062 0]INFO: ec_config_map_group IOmap: group:214037844
[065.453824 0]INFO:  >Slave 1, configadr 1001, state 2
[065.454827 0]INFO: getmbx item:0 mbx:0x0CC81198
[065.455835 0]INFO: dropmbx item:0 mbx:
[065.456826 0]INFO: getmbx item:1 mbx:0x0CC81767
[065.457846 0]INFO: dropmbx item:1 mbx:
[065.458837 0]INFO: getmbx item:2 mbx:0x0CC81D36
[065.459839 0]INFO: dropmbx item:2 mbx:
[065.460830 0]INFO: getmbx item:3 mbx:0x0CC82305
[065.461849 0]INFO: dropmbx item:3 mbx:
[065.462835 0]INFO: getmbx item:4 mbx:0x0CC828D4
[065.463846 0]INFO: dropmbx item:4 mbx:
[065.464834 0]INFO: getmbx item:5 mbx:0x0CC82EA3
[065.465855 0]INFO: dropmbx item:5 mbx:
...
[078.509090 0]INFO: EtherCAT operational loop completed
[078.509159 0]INFO: EtherCAT to SAFE_OP
[078.512061 0]INFO: EtherCAT to INIT
[078.514184 0]INFO: Final stack high water mark: 702
[078.514252 0]INFO: EtherCAT bringup completed
```

**Key Log Field Descriptions**:

| Field | Meaning |
|------|------|
| `cycle` | Current PDO cycle count (prints one line every 100 cycles) |
| `Wck` | Working counter (WKC) of this PDO frame; normally should equal `expectedWKC` |
| `DCtime` | Current timestamp read from the DC reference slave (ns) |
| `dt` | Error between the local system clock and the DC clock (ns); the PI controller converges it to near 0 |

**Criteria**:

| Check Item | Pass Condition |
|--------|---------|
| Slave discovery | `N slaves found and configured.` (N ≥ 1) |
| Enter running | `EtherCAT OP` appears |
| WKC normal | The `Wck` value is stably equal to the expected value and does not remain 0 |
| DC convergence | The `dt` value gradually decreases with the number of cycles (if the slave supports DC) |
| Normal exit | `EtherCAT to SAFE_OP` → `EtherCAT to INIT` → `EtherCAT bringup completed` appear in sequence |
