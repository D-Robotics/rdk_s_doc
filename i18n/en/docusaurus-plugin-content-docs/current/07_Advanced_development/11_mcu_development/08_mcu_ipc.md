---
sidebar_position: 8
title: "IPC User Guide"
description: "Instance and interrupt allocation, IPC instance configuration, IpcBox peripheral passthrough usage, and application programming interface on the MCU side"
---

# IPC User Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

MCU-side IPC is implemented by the MCAL `Ipc` module, which transfers data between peers based on shared memory and mailbox interrupts. An IPC instance (Instance) contains one or more Channels, and all Channels of the same instance share one interrupt; therefore, an instance can only be enabled on one of the MCUs (MCU0 or MCU1). For the communication principles of IPC and its usage on the Acore side, see [IPC Module Introduction](../03_system_software/12_driver_ipc.md).

**Target audience:** Driver and application developers who need to integrate or add IPC instances on the MCU side and debug communication between the MCU and Acore.

**Prerequisites:**

- MCU-side IPC depends on DMA. The IPC initialization interface must be called after the DMA module has been initialized.
- The application samples in this chapter all run on the Acore side and communicate with MCU1. Before running them, start the MCU1 system; see [MCU1 Startup Steps](./01_basic_information.md#start_mcu1).

**Relationship with other modules:** IpcBox implements peripheral passthrough based on the IPC framework; see [IpcBox Feature Introduction](#IPCBOX). CANHAL, time synchronization, OTA, QGA, Diag, and other modules also occupy fixed IPC instances. For the complete allocation, see [IPC Usage](#ipc-usage).

The default allocation for each platform is as follows. For the complete instance, channel, and interrupt allocation, see [IPC Usage](#ipc-usage).

<DocScope products="RDK S100">

| Configuration Item | Default Value | Description |
|---|---|---|
| Instances available to User | `Ipc_ShmCfgInstances0~8` | Public instances available for user customization; must correspond one-to-one with Acore-side instances |
| IPC send channels | 2 | Number of MDMA send channels; see [Usage Restrictions](#usage-restrictions) |

</DocScope>
<DocScope products="RDK S600">

| Configuration Item | Default Value | Description |
|---|---|---|
| Instances available to User | `Ipc_ShmCfgInstances0~10`, `Ipc_ShmCfgInstances15` | Public instances available for user customization; S600 has no instances 11-14 |
| IPC send channels | 2 | Number of MDMA send channels; see [Usage Restrictions](#usage-restrictions) |

</DocScope>

## Usage Restrictions

1. When sending data using the Ipc_MDMA_SendMsg interface, the data buffer address must be 16-byte aligned.
2. The send function checks the DMA status by polling, so DMA interrupts must be disabled before using the send function (they are disabled by default in the release code). When using the receive function, configure the DMA interrupt and IPC interrupt with the same priority to avoid mutual interruption.
3. There are only two IPC MDMA send channels. For single-core or multi-core multi-task sending, it is recommended to use spinlocks or disable interrupts to control DMA resource preemption.
4. IPC multi-core send or receive is allocated based on Instance; allocation based on Channel is not supported.
5. IPC initialization must be called after the DMA module is initialized.
6. The MCU IPC configuration must match the IPC configuration on the peer. This includes the Instance control segment and data segment addresses, the number and IDs of Channels, Buffer data, and Buffer size. Inconsistent configurations between the two ends will cause IPC communication failure.
7. The receive_coreid configuration in Instance cfg must specify whether the Instance works on MCU0 or MCU1. If it works on MCU1, configure it as Ipc_Receive_Core1. An incorrect configuration will cause IPC communication failure.
8. The IPC interrupt is enabled on the MCU where the Instance works. If enabled on multiple cores, the interrupt may be preempted by another core, causing IPC communication failure.

## IPC Configuration

When MCU1 uses IPC, two parts need to be configured.

**Step 1: Configure the callback function**

The callback function is triggered by an interrupt to process data when the IPC receives a notify signal. Customers can customize the callback function for data transmission errors. The following uses Instance0 as an example.

```c
static Ipc_ChannelConfigType Ipc_ShmInstance0CfgChannel[8] = {
{
    .ChannelId = 0,
    .ChannelData   = {
        .NumPools = 1,
        .PoolCfg        = Ipc_ShmIpcInstance_0CfgIpcChannel_0BufPool,
        .RxCallback     = IpcTp_InsCan_RxCallback,
        .RxCallbackArg  = (NULL_PTR),
        .TxErrCallback    = DefaultTxErrCallback,
        .TxErrCallbackArg = (NULL_PTR),
    },
},
/* Configurations for the remaining Channels (ChannelId 1~7) are omitted */
};
```

**Step 2: Set `receive_coreid`**

If the instance works on MCU1, configure `receive_coreid = Ipc_Receive_Core1`, and ensure that the IPC settings on MCU0 are the same. The instance configuration array is defined in `Ipc_Cfg.c`; for the file path, see [Code Paths](#code-paths).

<DocScope products="RDK S100">

The Instance0 configuration on the S100 MCU1 side is as follows. The addresses in the example are physical address values entered directly:

```c
Ipc_InstanceConfigType Ipc_ShmCfgInstances0 = {
    .Ipc_InstanceId       = 0U,
    .Ipc_ChannelNum       = 8U,
    .LocalCtlAddr         = 0xcdd9e00,
    .RemoteCtlAddr        = 0xcdd9400,
    .CtlShmSize           = 0xa00,
    .LocalDataAddr        = 0xb4080000,
    .RemoteDataAddr       = 0xb4000000,
    .DataShmSize          = 0x80000,
    .SendDmaChanIdx       = 0xffU,
    .Async                = (TRUE),
    .HwInfo               = {
        .Ipc_HwId         = CPU_IPC0,/**< the id of the Hardware */
        .RecvIrqUsed      = (TRUE),/**< Whether to use Recv interrupt */
        .SendMboxId       = 0,/**< the mailbox id */
        .RecvMboxId       = 16,/**< the mailbox id */
        .RemoteIrq        = 16,
        .LocalIrq         = 0,
        .UseMDMA          = (FALSE),
    },
    .Ipc_ChannelConfigPtr = Ipc_ShmInstance0CfgChannel,
    .receive_coreid = Ipc_Receive_Core1,
};
```

</DocScope>
<DocScope products="RDK S600">

The Instance0 configuration on the S600 MCU1 side is as follows. The addresses in the example are calculated from macros such as `IPC_CTRL_SRAM_BASE` and `IPC_DATA_SRAM_BASE`. The S600 IPC hardware enumerations are `MCU_IPC0/1/2`, `HSM_IPC3`, and `CPU_IPC0..8`:

```c
Ipc_InstanceConfigType Ipc_ShmCfgInstances0 = {
    .Ipc_InstanceId       = 0U,
    .Ipc_ChannelNum       = 8U,
    .LocalCtlAddr         = IPC_CTRL_SRAM_BASE + 0 * IPC_CTRL_SIZE * 2 + IPC_CTRL_SIZE,
    .RemoteCtlAddr        = IPC_CTRL_SRAM_BASE + 0 * IPC_CTRL_SIZE * 2,
    .CtlShmSize           = IPC_CTRL_SIZE,
    .LocalDataAddr        = IPC_DATA_SRAM_BASE + 0 * IPC_DATA_SIZE * 2 + IPC_DATA_SIZE,
    .RemoteDataAddr       = IPC_DATA_SRAM_BASE + 0 * IPC_DATA_SIZE * 2,
    .DataShmSize          = IPC_DATA_SIZE,
    .SendDmaChanIdx       = 0xffU,
    .Async                = (TRUE),
    .HwInfo               = {
        .Ipc_HwId         = MCU_IPC0,/**< the id of the HardwareId */
        .RecvIrqUsed      = (TRUE),/**< Whether to use Recv interrupt */
        .SendMboxId       = 0x0,/**< the mailbox id */
        .RecvMboxId       = 0xc,/**< the mailbox id */
        .RemoteIrq        = 0xc,
        .LocalIrq         = 0x0,
        .UseMDMA          = (FALSE),
    },
    .Ipc_ChannelConfigPtr = Ipc_ShmInstance0CfgChannel,
    .receive_coreid = Ipc_Receive_Core1,
};
```

:::note
For S600 instances 0 and 4, on the MCU0 side `UseMDMA` is `TRUE` and `receive_coreid` is `Ipc_Receive_Core0`; on the MCU1 side `UseMDMA` is `FALSE` and `receive_coreid` is `Ipc_Receive_Core1`. That is, these two instances use the non-MDMA interface family on the MCU1 side, and the examples correspond to the values on the MCU1 side.
:::

</DocScope>

## IPC Usage

The table below lists the hardware, channel, and interrupt allocation of each instance, along with the current occupier. `x` is the interrupt channel number, which equals `LocalIrq` in the instance configuration, and is not the instance number.

<DocScope products="RDK S100">

| MCU IPC Instance | Consumer | Channels | IPC Hardware | Interrupt Function | `receive_coreid` (MCU0/MCU1) | Peer |
|---|---|---|---|---|---|---|
| `Ipc_ShmCfgInstances0` | User, canhal | 8 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch0Isr): Ipc_Driver_CpuIpc0Ch0Isr()` | Core1 / Core1 | Acore instance0 |
| `Ipc_ShmCfgInstances1` | User | 8 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch1Isr): Ipc_Driver_CpuIpc0Ch1Isr()` | Core0 / Core0 | Acore instance1 |
| `Ipc_ShmCfgInstances2` | User | 2 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch2Isr): Ipc_Driver_CpuIpc0Ch2Isr()` | Core0 / Core0 | Acore instance2 |
| `Ipc_ShmCfgInstances3` | User | 8 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch3Isr): Ipc_Driver_CpuIpc0Ch3Isr()` | Core0 / Core0 | Acore instance3 |
| `Ipc_ShmCfgInstances4` | User, canhal | 8 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch4Isr): Ipc_Driver_CpuIpc0Ch4Isr()` | Core0 / Core1 | Acore instance4 |
| `Ipc_ShmCfgInstances5` | External RTC | 8 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch5Isr): Ipc_Driver_CpuIpc0Ch5Isr()` | Core0 / Core0 | Acore instance5 |
| `Ipc_ShmCfgInstances6` | User | 8 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch6Isr): Ipc_Driver_CpuIpc0Ch6Isr()` | Core0 / Core0 | Acore instance6 |
| `Ipc_ShmCfgInstances7` | ipcbox | 8 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch7Isr): Ipc_Driver_CpuIpc0Ch7Isr()` | Core0 / Core1 | Acore instance7 |
| `Ipc_ShmCfgInstances8` | mcu1 boot | 8 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch8Isr): Ipc_Driver_CpuIpc0Ch8Isr()` | Core0 / Core0 | Acore instance8 |
| `Ipc_PrivShmCfgInstance0` | Crypto | 2 | `HSM_IPC1` | `ISR(Ipc_HsmIpc1Ch4Isr): Ipc_Driver_HSMIpc1Ch4Isr()` | Core0 / Core0 | HSM |
| `Ipc_PrivShmCfgInstance1` | HSM DIAG | 2 | `HSM_IPC1` | `ISR(Ipc_HsmIpc1Ch5Isr): Ipc_Driver_HSMIpc1Ch5Isr()` | Core0 / Core0 | HSM |
| `Ipc_PrivShmCfgInstance2` | TROS Diag | 2 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch9Isr): Ipc_Driver_CpuIpc0Ch9Isr()` | Core0 / Core0 | Acore instance9 |
| `Ipc_PrivShmCfgInstance3` | TimeSync (MCU1 only) | 1 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch10Isr): Ipc_Driver_CpuIpc0Ch10Isr()` | — / Core1 | Acore instance10 |
| `Ipc_PrivShmCfgInstance4` | Ota | 1 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch11Isr): Ipc_Driver_CpuIpc0Ch11Isr()` | Core0 / Core0 | Acore instance11 |
| `Ipc_PrivShmCfgInstance5` | QGA | 1 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch12Isr): Ipc_Driver_CpuIpc0Ch12Isr()` | Core0 / Core0 | Acore instance12 |
| `Ipc_PrivShmCfgInstance6` | Diag (heartbeat and CF events) | 2 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch13Isr): Ipc_Driver_CpuIpc0Ch13Isr()` | Core0 / Core0 | Acore instance13 |
| `Ipc_PrivShmCfgInstance7` | Diag (NCF events) | 1 | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch14Isr): Ipc_Driver_CpuIpc0Ch14Isr()` | Core0 / Core0 | Acore instance14 |
| Housekeeping | Housekeeping | — | `CPU_IPC0` | `ISR(Ipc_CpuIpc0Ch15Isr): Housekeeping_IrqHandler()` | Core0 / Core0 | Acore Housekeeping |
| scmi | scmi | — | `CPU_IPC1` | `ISR(Ipc_CpuIpc1Ch0Isr): ScmiIpc_Irq0Handler()`, `ISR(Ipc_CpuIpc1Ch1Isr): ScmiIpc_Irq1Handler()`, `ISR(Ipc_CpuIpc1Ch2Isr): ScmiIpc_Irq2Handler()` | Core0 / Core0 | Acore scmi |

</DocScope>
<DocScope products="RDK S600">

| MCU IPC Instance | Consumer | Channels | IPC Hardware | Interrupt Function | `receive_coreid` (MCU0/MCU1) | Peer |
|---|---|---|---|---|---|---|
| `Ipc_ShmCfgInstances0` | User, canhal | 8 | `MCU_IPC0` | `ISR(Ipc0_Ch0Isr): Ipc_Driver_MCUIpc0Ch0Isr()` | Core0 / Core1 | Acore instance0 |
| `Ipc_ShmCfgInstances1` | User | 8 | `MCU_IPC0` | `ISR(Ipc0_Ch1Isr): Ipc_Driver_MCUIpc0Ch1Isr()` | Core0 / Core0 | Acore instance1 |
| `Ipc_ShmCfgInstances2` | User | 2 | `MCU_IPC0` | `ISR(Ipc0_Ch2Isr): Ipc_Driver_MCUIpc0Ch2Isr()` | Core0 / Core0 | Acore instance2 |
| `Ipc_ShmCfgInstances3` | User | 8 | `MCU_IPC0` | `ISR(Ipc0_Ch3Isr): Ipc_Driver_MCUIpc0Ch3Isr()` | Core0 / Core0 | Acore instance3 |
| `Ipc_ShmCfgInstances4` | User, canhal | 8 | `MCU_IPC0` | `ISR(Ipc0_Ch4Isr): Ipc_Driver_MCUIpc0Ch4Isr()` | Core0 / Core1 | Acore instance4 |
| `Ipc_ShmCfgInstances5` | External RTC | 1 | `MCU_IPC0` | `ISR(Ipc0_Ch5Isr): Ipc_Driver_MCUIpc0Ch5Isr()` | Core0 / Core0 | Acore instance5 |
| `Ipc_ShmCfgInstances6` | User | 1 | `MCU_IPC0` | `ISR(Ipc0_Ch6Isr): Ipc_Driver_MCUIpc0Ch6Isr()` | Core0 / Core0 | Acore instance6 |
| `Ipc_ShmCfgInstances7` | ipcbox | 8 | `MCU_IPC0` | `ISR(Ipc0_Ch7Isr): Ipc_Driver_MCUIpc0Ch7Isr()` | Core0 / Core1 | Acore instance7 |
| `Ipc_ShmCfgInstances8` | mcu1 boot | 8 | `MCU_IPC1` | `ISR(Ipc1_Ch0Isr): Ipc_Driver_MCUIpc1Ch0Isr()` | Core0 / Core0 | Acore instance8 |
| `Ipc_ShmCfgInstances9` | User | 2 | `MCU_IPC1` | `ISR(Ipc1_Ch1Isr): Ipc_Driver_MCUIpc1Ch1Isr()` | Core0 / Core0 | Acore instance9 |
| `Ipc_ShmCfgInstances10` | timesync | 1 | `MCU_IPC1` | `ISR(Ipc1_Ch2Isr): Ipc_Driver_MCUIpc1Ch2Isr()` | Core0 / Core1 | Acore instance10 |
| `Ipc_ShmCfgInstances15` | User | 8 | `MCU_IPC1` | `ISR(Ipc1_Ch7Isr): Ipc_Driver_MCUIpc1Ch7Isr()` | Core0 / Core0 | Acore instance15 |
| `Ipc_PrivShmCfgInstance0` | Crypto | 4 | `HSM_IPC3` | `ISR(Ipc_HsmIpc3Ch4Isr): Ipc_Driver_HSMIpc3Ch4Isr()` | Core0 / Core0 | HSM |
| `Ipc_PrivShmCfgInstance1` | HSM Diag | 2 | `HSM_IPC3` | `ISR(Ipc_HsmIpc3Ch5Isr): Ipc_Driver_HSMIpc3Ch5Isr()` | Core0 / Core0 | HSM |
| `Ipc_PrivShmCfgInstance2` | OTA&fastboot | 1 | `MCU_IPC0` | `ISR(Ipc0_Ch8Isr): Ipc_Driver_MCUIpc0Ch8Isr()` | Core0 / Core0 | Acore instance50 |
| `Ipc_PrivShmCfgInstance3` | QGA | 1 | `MCU_IPC0` | `ISR(Ipc0_Ch9Isr): Ipc_Driver_MCUIpc0Ch9Isr()` | Core0 / Core0 | Acore instance51 |
| `Ipc_PrivShmCfgInstance4` | Diag (heartbeat and CF events) | 2 | `MCU_IPC0` | `ISR(Ipc0_Ch10Isr): Ipc_Driver_MCUIpc0Ch10Isr()` | Core0 / Core0 | Acore instance52 |
| `Ipc_PrivShmCfgInstance5` | Diag (NCF events) | 1 | `MCU_IPC0` | `ISR(Ipc0_Ch11Isr): Ipc_Driver_MCUIpc0Ch11Isr()` | Core0 / Core0 | Acore instance53 |
| Housekeeping | Housekeeping | — | `MCU_IPC2` | `ISR(Ipc2_Ch3Isr): Housekeeping_IrqHandler()` | Core0 / Core0 | Acore Housekeeping |

:::note
- The S600 public instances are only `0~10` and `15`; there are no instances 11-14.
- On the S600 MCU0 side, instance 7 has `RecvIrqUsed` set to `FALSE` (`gen_s600_md/Ipc/src/Ipc_Cfg.c`), meaning MCU0 does not receive through `Ipc0_Ch7Isr` and can only use polling; on the MCU1 side this value is `TRUE`.
- The S600 MCU0 and MCU1 public instance sets are exactly the same. Only the `UseMDMA` and `receive_coreid` of instances 0/4, the `RecvIrqUsed` and `receive_coreid` of instance 7, and the `receive_coreid` of instance 10 differ.
- The S600 private instances `Priv0`, `Priv1`, `Priv2`, `Priv4`, and `Priv5` use `UseMDMA = FALSE`, while `Priv3` uses `UseMDMA = TRUE`.
:::

</DocScope>

## Code Paths

IPC instance configurations are located under `mcu/Config/McalCdd/` in the MCU SDK, separated by platform and MCU.

<DocScope products="RDK S100">

| File | Description |
|---|---|
| `mcu/Config/McalCdd/gen_s100_sip_B/Ipc/src/Ipc_Cfg.c` | Public instance configuration (S100 MCU0 side) |
| `mcu/Config/McalCdd/gen_s100_sip_B_mcu1/Ipc/src/Ipc_Cfg.c` | Public instance configuration (S100 MCU1 side) |

</DocScope>
<DocScope products="RDK S600">

| File | Description |
|---|---|
| `mcu/Config/McalCdd/gen_s600_md/Ipc/src/Ipc_Cfg.c` | Public instance configuration (S600 MCU0 side) |
| `mcu/Config/McalCdd/gen_s600_md_mcu1/Ipc/src/Ipc_Cfg.c` | Public instance configuration (S600 MCU1 side) |

</DocScope>

In addition to the public instance configuration, the following files are also used:

| File | Description |
|---|---|
| `mcu/Config/McalCdd/gen_*/Ipc/src/Ipc_PrivateCfg.c` | Private instance (Crypto, HSM Diag, OTA, QGA, Diag, etc.) configuration |
| `mcu/Config/McalCdd/gen_*/Ipc/inc/Ipc_Cfg.h`, `inc/Ipc_PrivateCfg.h` | Macro definitions and `extern` declarations related to instances and channels |
| `mcu/Include/Ipc.h` (that is, `mcu/McalCdd/Ipc/inc/Ipc.h`) | IPC public API declarations and error code definitions |
| `mcu/McalCdd/Ipc/` | IPC MCAL driver implementation |
| `mcu/Service/HouseKeeping/ipc_box/` | IpcBox application implementation |

## Application Samples

:::tip
The application samples in this chapter all run on the Acore side and communicate with MCU1. The MCU1 system must be started before use.
:::

### IpcBox Feature Introduction{#IPCBOX}

IpcBox is an application extension added on top of the MCU-side IPC communication framework to manage peripheral passthrough functionality. Its implementation block diagram is as follows:
Each peripheral is connected to and managed by IpcBox through a unified interface. Simply put, peripheral data is forwarded through IPC Box and returned to the Acore side; similarly, data from the Acore side is forwarded through IpcBox to operate the actual peripheral. Its data flow is: `Acore<->IPC<->MCU<->Peri`

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu-ipbox.jpg" alt="IPCBOX architecture diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


:::tip
For the corresponding Acore-side application, see the [IPC Module Introduction](../03_system_software/12_driver_ipc.md#IPC_APP) chapter.

<DocScope products="RDK S100">

IpcBox underwent a refactoring during the upgrade from `RDKS100的V4.0.4-Beta` -> `RDKS100的V4.0.5-Beta`. The changes cover the packet structure, IPC channels, and default configuration of passthrough peripherals. Pay attention to the version correspondence between the MCU side and the Acore side.

</DocScope>

:::

#### Passthrough Peripheral Data

**Implementation Status:**

| Item | Implementation Status | Remarks |
|---|---|---|
| RunCmd | Implemented | — |
| SPI | Implemented | — |
| I2C | Implemented | — |
| UART | Implemented | S100 uses Uart5 by default |

<DocScope products="RDK S600">

For S600, the IpcBox UART uses `UART_IPCBOX_HW_CHANNEL`, which is defined as `UART11_HW_CHANNEL` (`Config/McalCdd/gen_s600_md_mcu1/Uart/inc/Uart_Board.h`), meaning S600 uses Uart11 by default.

</DocScope>

**Protocol Packet Parsing**

In general, the packet occupies 128 bytes. The packet length can be extended using data field 2 at the end; it is recommended to keep it at 128 bytes so that when 64-byte aligned memory is allocated for the packet, the data[] array remains 64-byte aligned.

```c
typedef struct {
    uint32 magic; // Magic number
    uint32 version; // Version number
    uint32 checksum; // Checksum
    uint32 length; // Total packet length
    char cmd[MAX_CMD_LENGTH]; // Data field 1
    uint8 reserve[48]; // Reserved
    uint8 data[]; // Data field 2
} IpcBoxPacket_t;
```

#### Usage

The IpcBox runcmd command channel is enabled by default. The uart/spi/i2c peripheral passthrough is disabled by default because it occupies peripheral resources; enable it as follows when needed.
There are two ways to enable it:

1. Modify the array configuration in the MCU SDK, find the corresponding peripheral, and change `DISABLE` to `ENABLE`

    ```c
    // Service/HouseKeeping/ipc_box/src/ipc_box.c
    static Ipcbox_ComType IpcBox_InstanceMap[] = {
        { IPCBOX_COM_ID_RUNCMD, "runcmd", IpcConf_IpcInstance_IpcInstance_7,
        IpcConf_IpcInstance_7_IpcChannel_0, ENABLE, IPCBOX_PERIID_INVALID,
        IpcBox_RunCmdInit, IpcBox_RunCmdDeinit },
        { IPCBOX_COM_ID_UART, "uart", IpcConf_IpcInstance_IpcInstance_7,
        IpcConf_IpcInstance_7_IpcChannel_1, DISABLE, UART5_CHANNEL,
        IpcBox_UartInit, IpcBox_UartDeinit },
        { IPCBOX_COM_ID_SPI, "spi", IpcConf_IpcInstance_IpcInstance_7,
        IpcConf_IpcInstance_7_IpcChannel_2, DISABLE, IPCBOX_PERIID_INVALID,
        IpcBox_SpiInit, IpcBox_SpiDeinit },
        { IPCBOX_COM_ID_I2C, "i2c", IpcConf_IpcInstance_IpcInstance_7,
        IpcConf_IpcInstance_7_IpcChannel_3, DISABLE, IPCBOX_PERIID_INVALID,
        IpcBox_I2cInit, IpcBox_I2cDeinit },
    };
    ```

2. This is a temporary way to enable it through the MCU1 command line; for the commands, see "MCU1 Command-Line Operations" below.

#### MCU1 Command-Line Operations

The following commands are executed in the **MCU1 serial shell**, not on the Acore; these two commands are also only compiled into the MCU1 firmware.

**`ipcbox_set_mode`**

View the enable status of peripheral passthrough functionality, or temporarily enable/disable a passthrough peripheral. When no parameter is given, help information is printed:

```bash
Usage: ipcbox <name> [enable]
       name: debug, spi, uart, etc.
       enable: 0 (disable), 1 (enable)
```

| Parameter | Required | Description |
|---|---|---|
| `name` | Yes | Peripheral name; options are `debug`, `runcmd`, `uart`, `spi`, `i2c` |
| `enable` | No | When omitted, only queries the status; `1` enables and `0` disables. Can only be omitted when `name` is `debug` |

- View the enable status of peripheral passthrough functionality

    ```bash
    D-Robotics:/$ ipcbox_set_mode debug
    [066378.758965 0]Module: runcmd, Enable
    [066378.759240 0]Module: uart, Enable
    [066378.759663 0]Module: spi, Enable
    [066378.760075 0]Module: i2c, Enable
    ```

- Enable and disable IpcBox UART peripheral passthrough

    ```bash
    D-Robotics:/$ ipcbox_set_mode uart 1
    [066386.990200 0]uart processing enabled
    [066386.990487 0]IpcBox_FreeRtos_OsTask_IpcBox_Uart_ASW task is already initialized or running

    D-Robotics:/$ ipcbox_set_mode uart 0
    [066389.201404 0]uart processing disabled
    [066389.267399 0]IpcBox_uart task resources released and terminating
    [066389.701820 0]IpcBox_uart task exited properly
    ```

- Enable and disable IpcBox I2C peripheral passthrough

    ```bash
    D-Robotics:/$ ipcbox_set_mode i2c 1
    [066394.631826 0]i2c processing enabled
    [066394.632101 0]IpcBox_FreeRtos_OsTask_IpcBox_I2c_ASW task is already initialized or running

    D-Robotics:/$ ipcbox_set_mode i2c 0
    [066397.082288 0]i2c processing disabled
    [066397.085213 0]IpcBox_i2c task resources released and terminating
    [066397.087215 0]IpcBox_i2c task exited properly
    ```

- Enable and disable IpcBox SPI peripheral passthrough

    ```bash
    D-Robotics:/$ ipcbox_set_mode spi 1
    [066403.227424 0]spi processing enabled
    [066403.227699 0]IpcBox_Spi task is already initialized or running

    D-Robotics:/$ ipcbox_set_mode spi 0
    [066406.388582 0]spi processing disabled
    [066406.389522 0]IpcBox_spi task resources released and terminating
    [066406.393520 0]IpcBox_spi task exited properly
    ```

**`ipcbox_loglevel`**

Print information from the IpcBox module can be dynamically enabled or disabled, controlled by the `ipcbox_loglevel` command. When no parameter is given, `Usage: loglevel <0-4|show|help>` is printed:

```bash
D-Robotics:/$ ipcbox_loglevel help
Usage: loglevel <level|subcommand>
  level: 0=NO_LOG, 1=ERROR, 2=WARN, 3=INFO, 4=DEBUG
  subcommands:
    show - show current log level
    help - show this message
```

| Parameter | Description |
|---|---|
| `0~4` | Set the log level: 0=NO_LOG, 1=ERROR, 2=WARN, 3=INFO, 4=DEBUG |
| `show` | View the current log level |
| `help` | Print help information |

After entering `ipcbox_loglevel 0`, the least output is printed; after entering `ipcbox_loglevel 4`, the most output is printed

```bash
D-Robotics:/$ ipcbox_loglevel 0
[066736.123326 0]This is an ERROR message

D-Robotics:/$ ipcbox_loglevel 4
[066738.473668 0]Log level changed to 4
[066738.473942 0]This is an ERROR message
[066738.474408 0]This is a WARN message
[066738.474853 0]This is an INFO message
[066738.475309 0]This is a DEBUG message
```

:::note
The `Usage` in the help information does not have the `ipcbox_` prefix; this is the actual output from the source code.
:::

#### IpcBox RunCmd Implementation

Executes the CMD application on the MCU side based on commands sent from the Acore side, referred to as the RunCmd application.

Data forwarding for each peripheral through IPC Box is similar. The implementation principle is mainly divided into the following two processes:
1. `Acore->Ipc->MCU` process
    - When Acore sends data to the MCU, it triggers an interrupt on the MCU, and the data is stored in a queue in the interrupt callback.
2. `MCU->Ipc->Acore` process
    - The MCU has a resident thread that continuously reads the queue. If the queue is not empty, it validates and parses the data, identifies the cmd command, and runs it.
    - The FreeRTOS cmd application is similar to U-Boot cmd commands. In this way, users can easily customize their own applications. In this scenario, the executed cmd reads the ADC value and returns it to Acore via IPC.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/mcu-runcmd.jpg" alt="Architecture diagram of CAN data passthrough between Acore and MCU" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

#### IpcBox UART Implementation
Similar to the RunCmd implementation, in this scenario, when the MCU sends data to the Acore, it triggers an interrupt on the MCU, but a queue is not used for storage.

The implementation principle is mainly divided into the following two processes:
1. `Acore->Ipc->MCU` process
    - When Acore sends data to the MCU, it triggers an interrupt on the MCU. The data is parsed in the interrupt and sent out through the UART peripheral.
2. `MCU->Ipc->Acore` process
    - The MCU has a resident thread that continuously calls the UART peripheral to receive data. When data is available, it packages the data and forwards it to Acore.

#### IpcBox I2C Implementation
Similar to the RunCmd implementation, in this scenario, when the MCU sends data to the Acore, it triggers an interrupt on the MCU. In the interrupt callback, the data is stored in a queue, and then returned to Acore via IPC.
The implementation principle is mainly divided into the following two processes:
1. `Acore->Ipc->MCU` process
    - When Acore sends data to the MCU, it triggers an interrupt on the MCU, and the data is stored in a queue in the interrupt callback.
2. `MCU->Ipc->Acore` process
    - The MCU has a resident thread that continuously reads the queue. If the queue is not empty, it validates and parses the data.
    - Implements detect/get/set operations according to the command code.
    - Because slave devices vary (for example, address width and operation steps differ), the implementation of get/set operations differs. Customers need to implement `IpcBox_I2cGetValue` and `IpcBox_I2cSetValue` according to the actual scenario. These two APIs are located in `Service/HouseKeeping/ipc_box/src/ipc_i2c.c`

#### IpcBox SPI Implementation
Similar to the RunCmd implementation, in this scenario, when the MCU sends data to the Acore, it triggers an interrupt on the MCU. In the interrupt callback, the data is stored in a queue, and then returned to Acore via IPC.
The implementation principle is mainly divided into the following two processes:
1. `Acore->Ipc->MCU` process
    - When Acore sends data to the MCU, it triggers an interrupt on the MCU, and the data is stored in a queue in the interrupt callback.
2. `MCU->Ipc->Acore` process
    - The MCU has a resident thread that continuously reads the queue. If the queue is not empty, it validates and parses the data.
    - Executes read/write, read-only, and write-only functions according to the command code. Because SPI is full-duplex communication, read-only actually sends invalid data of equal length, and the same applies to write-only.



### Application Programming Interface

This section covers the IPC interfaces on the MCU side. IPC provides two parallel interface families; which one is used depends on `HwInfo.UseMDMA` in the Instance configuration:

| Interface Family | Usage Condition | Interfaces |
|---|---|---|
| `Ipc_MDMA_*` | `HwInfo.UseMDMA == TRUE` | `Ipc_MDMA_Init`, `Ipc_MDMA_DeInit`, `Ipc_MDMA_CheckRemoteCoreReady`, `Ipc_MDMA_SendMsg`, `Ipc_MDMA_PollMsg`, `Ipc_MDMA_OpenInstance`, `Ipc_MDMA_CloseInstance`, `Ipc_MDMA_TryGetHwResource` |
| `Ipc_*` | `HwInfo.UseMDMA == FALSE` | `Ipc_Init`, `Ipc_DeInit`, `Ipc_GetVersionInfo`, `Ipc_CheckRemoteCoreReady`, `Ipc_GetFreeBuffs`, `Ipc_SendMsg`, `Ipc_FreeRemoteBuffs`, `Ipc_PollMsg`, `Ipc_OpenInstance`, `Ipc_CloseInstance`, `Ipc_CheckInstanceState`, `Ipc_FreeHwResource`, `Ipc_Irq` |

The positioning difference between the two interface families is: `Ipc_*` splits the sending process into "request buffer (`Ipc_GetFreeBuffs`) -> send (`Ipc_SendMsg`) -> reclaim peer buffer (`Ipc_FreeRemoteBuffs`)", so the user manages buffers; `Ipc_MDMA_*` manages buffers internally in the driver. Calling `Ipc_MDMA_*` interfaces on an Instance with `HwInfo.UseMDMA == FALSE` has no effect, and the driver reports `IPC_E_PARAM_ERROR` through Det. For the `UseMDMA` value of each instance, see [IPC Usage](#ipc-usage).

The 8 interfaces of the MDMA interface family are listed first, followed by the 13 interfaces of the non-MDMA interface family.

#### Ipc_MDMA_Init

**Function Prototype**

`void Ipc_MDMA_Init(Ipc_InstanceConfigType* pConfigPtr, uint32 InstanceId)`

**Description**

Initializes the MDMA channel IPC driver of the specified Instance, registers the configuration, and requests the required resources. This interface must be called before using the `Ipc_MDMA_*` interface family, and must be called after the DMA module is initialized.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `pConfigPtr` | `Ipc_InstanceConfigType*` | Yes | — | Pointer to the configuration of this Instance, that is, `Ipc_ShmCfgInstances*` in `Ipc_Cfg.c` |
| `InstanceId` | `uint32` | Yes | — | Instance ID; must be consistent with `pConfigPtr->Ipc_InstanceId` |

**Return Value**

No return value (`void`).

#### Ipc_MDMA_DeInit

**Function Prototype**

`void Ipc_MDMA_DeInit(uint32 InstanceId)`

**Description**

De-initializes the specified Instance, releases resources requested by the driver, and resets the Instance state to uninitialized.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

No return value (`void`). If the Instance is still open (`Ipc_MDMA_CloseInstance` was not called first), this interface does not perform de-initialization and reports `IPC_E_CHANNEL_NOT_CLOSE` through Det; if the Instance is not initialized, it reports `IPC_E_DRIVER_NOT_INIT`.

#### Ipc_GetVersionInfo

**Function Prototype**

`void Ipc_GetVersionInfo(Std_VersionInfoType* Versioninfo)`

**Description**

Gets the IPC driver version information. This interface is controlled by the `IPC_VERSION_INFO_API` conditional compilation option and does not exist when it is not enabled.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `Versioninfo` | `Std_VersionInfoType*` | Yes | — | Output parameter; pointer to the structure that stores the version information |

**Return Value**

No return value (`void`).

#### Ipc_MDMA_CheckRemoteCoreReady

**Function Prototype**

`Std_ReturnType Ipc_MDMA_CheckRemoteCoreReady(uint32 InstanceId)`

**Description**

Checks whether the peer core of the specified Instance is ready.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | The peer core is ready |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_INSTANCE_NOT_READY_ERROR` | The peer core is not ready |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |

#### Ipc_MDMA_SendMsg

**Function Prototype**

`Std_ReturnType Ipc_MDMA_SendMsg(uint32 InstanceId, uint32 ChanId, uint32 Size, uint8* Buf, uint32 Timeout)`

**Description**

Sends data to the specified Channel of the specified Instance. The send process is synchronous and blocking until the transfer completes or times out. When sending data, ensure that the data buffer address is 16-byte aligned.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |
| `ChanId` | `uint32` | Yes | — | Channel ID |
| `Size` | `uint32` | Yes | — | Length of the data to be sent |
| `Buf` | `uint8*` | Yes | — | Pointer to the data to be sent |
| `Timeout` | `uint32` | Yes | — | Timeout, in us |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Send succeeded |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |
| `IPC_E_TIMEOUT_ERROR` | Send timed out |
| `IPC_E_NO_MEMORY_ERROR` | No memory available for sending |
| `IPC_E_CHECKRESERROR` | Failed to request resources |

:::tip
DMA hardware requires the transfer address to be 16-byte aligned. Ensure both the start address and length of the buffer are 16-byte aligned. You can refer to the following definition:

```c
static uint8 __attribute__((aligned(16))) Ipc_Send_Buf[8192];
```
:::

#### Ipc_MDMA_PollMsg

**Function Prototype**

`Std_ReturnType Ipc_MDMA_PollMsg(uint32 InstanceId)`

**Description**

Actively polls for received messages when the Instance does not use interrupts to receive data.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Success |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |
| `IPC_E_NO_DATA_TO_RECEIVE_ERROR` | No data to receive |

#### Ipc_MDMA_OpenInstance

**Function Prototype**

`Std_ReturnType Ipc_MDMA_OpenInstance(uint32 InstanceId)`

**Description**

Opens the specified Instance. Only after it is opened can data be sent and received on the Instance.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Success |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_CLOSE` | Instance is already open |
| `IPC_E_PARAM_ERROR` | Invalid parameter |

#### Ipc_MDMA_CloseInstance

**Function Prototype**

`Std_ReturnType Ipc_MDMA_CloseInstance(uint32 InstanceId)`

**Description**

Closes the specified Instance.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Success |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |

:::note
The table above is based on the current version's implementation (`McalCdd/Ipc/src/Ipc_MDMA.c`). `IPC_E_DRIVER_NOT_INIT` and `IPC_E_CHANNEL_NOT_CLOSE`, which are listed in the header comments, are not returned by this interface implementation.
:::

#### Ipc_MDMA_TryGetHwResource

**Function Prototype**

`Std_ReturnType Ipc_MDMA_TryGetHwResource(uint32 InstanceId, uint32 ChanId, uint32 BufSize)`

**Description**

Attempts to request hardware resources for the specified Channel for receiving data.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |
| `ChanId` | `uint32` | Yes | — | Channel ID |
| `BufSize` | `uint32` | Yes | — | Size of the buffer to request |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Request succeeded |
| `E_NOT_OK` | Request failed |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |
| `IPC_E_DEVICE_BUSY` | Instance busy |
| `IPC_E_MDMA_BUSY` | Send MDMA busy |
| `IPC_E_NO_BUF_ERROR` | No buffer available |
| `IPC_E_MAIN_POWER_DOWN` | Main domain powered down |
| `IPC_E_CHECKRESERROR` | Failed to request resources |
| `IPC_E_INSTANCE_NOT_READY_ERROR` | Instance not ready |

:::note
The table above is based on the current version's implementation (`McalCdd/Ipc/src/Ipc_MDMA.c` and its error code conversion functions).
:::

#### Ipc_Init

**Function Prototype**

`void Ipc_Init(Ipc_InstanceConfigType* pConfigPtr, uint32 InstanceId)`

**Description**

Initializes the non-MDMA IPC driver of the specified Instance. This interface must be called before using the `Ipc_*` interface family, and must be called after the DMA module is initialized.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `pConfigPtr` | `Ipc_InstanceConfigType*` | Yes | — | Pointer to the configuration of this Instance |
| `InstanceId` | `uint32` | Yes | — | Instance ID; must be consistent with `pConfigPtr->Ipc_InstanceId` |

**Return Value**

No return value (`void`).

#### Ipc_DeInit

**Function Prototype**

`void Ipc_DeInit(uint32 InstanceId)`

**Description**

De-initializes the specified Instance and releases resources requested by the driver.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

No return value (`void`).

#### Ipc_CheckRemoteCoreReady

**Function Prototype**

`Std_ReturnType Ipc_CheckRemoteCoreReady(uint32 InstanceId)`

**Description**

Checks whether the peer core of the specified Instance is ready.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | The peer core is ready |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_INSTANCE_NOT_READY_ERROR` | The peer core is not ready |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |

#### Ipc_GetFreeBuffs

**Function Prototype**

`Std_ReturnType Ipc_GetFreeBuffs(uint32 InstanceId, uint32 ChanId, uint32 Size, uint8** Buf)`

**Description**

Requests a free buffer before sending data; the requested address is returned through `Buf`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |
| `ChanId` | `uint32` | Yes | — | Channel ID |
| `Size` | `uint32` | Yes | — | Size of the buffer to request |
| `Buf` | `uint8**` | Yes | — | Output parameter; pointer to the pointer that stores the buffer address |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Request succeeded |
| `E_NOT_OK` | Request failed |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |

#### Ipc_SendMsg

**Function Prototype**

`Std_ReturnType Ipc_SendMsg(uint32 InstanceId, uint32 ChanId, uint32 Size, uint8* Buf, uint32 Timeout)`

**Description**

Sends data to the specified Channel of the specified Instance. The buffer used for sending must first be requested through `Ipc_GetFreeBuffs`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |
| `ChanId` | `uint32` | Yes | — | Channel ID |
| `Size` | `uint32` | Yes | — | Length of the data to be sent |
| `Buf` | `uint8*` | Yes | — | Pointer to the data to be sent |
| `Timeout` | `uint32` | Yes | — | Timeout, in us |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Send succeeded |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |
| `IPC_E_TIMEOUT_ERROR` | Send timed out |
| `IPC_E_NO_MEMORY_ERROR` | No memory available for sending |

#### Ipc_FreeRemoteBuffs

**Function Prototype**

`Std_ReturnType Ipc_FreeRemoteBuffs(uint32 InstanceId, uint32 ChanId, const void* Buf)`

**Description**

Releases the peer buffer after receiving is complete.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |
| `ChanId` | `uint32` | Yes | — | Channel ID |
| `Buf` | `const void*` | Yes | — | Pointer to the buffer to be released |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Success |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |
| `IPC_E_NO_MEMORY_ERROR` | No memory to release |

#### Ipc_PollMsg

**Function Prototype**

`Std_ReturnType Ipc_PollMsg(uint32 InstanceId)`

**Description**

Actively polls for received messages when the Instance does not use interrupts to receive data.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Success |
| `IPC_E_PARAM_ERROR` | Invalid parameter |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open |
| `IPC_E_NO_DATA_TO_RECEIVE_ERROR` | No data to receive |

#### Ipc_OpenInstance

**Function Prototype**

`Std_ReturnType Ipc_OpenInstance(uint32 InstanceId)`

**Description**

Opens the specified Instance. Only after it is opened can data be sent and received on the Instance.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Success |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_CLOSE` | Instance is already open |
| `IPC_E_PARAM_ERROR` | Invalid parameter |

#### Ipc_CloseInstance

**Function Prototype**

`Std_ReturnType Ipc_CloseInstance(uint32 InstanceId)`

**Description**

Closes the specified Instance.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Success |
| `IPC_E_DRIVER_NOT_INIT` | Driver not initialized |
| `IPC_E_CHANNEL_NOT_OPEN` | Instance not open or already closed |
| `IPC_E_PARAM_ERROR` | Invalid parameter |

#### Ipc_CheckInstanceState

**Function Prototype**

`Std_ReturnType Ipc_CheckInstanceState(uint32 InstanceId)`

**Description**

Checks the state of the specified Instance.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Success |
| `IPC_E_DEVICE_BUSY` | Instance busy |

#### Ipc_FreeHwResource

**Function Prototype**

`Std_ReturnType Ipc_FreeHwResource(uint32 InstanceId, uint32 ChanId, uint8* Buf)`

**Description**

Releases the hardware resources of the specified Channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `InstanceId` | `uint32` | Yes | — | Instance ID |
| `ChanId` | `uint32` | Yes | — | Channel ID |
| `Buf` | `uint8*` | Yes | — | Pointer to the buffer to be released |

**Return Value**

| Return Value | Description |
|---|---|
| `E_OK` | Success |
| Other | Failure |

#### Ipc_Irq

**Function Prototype**

`void Ipc_Irq(uint8 IpcHwId, uint8 IrqId)`

**Description**

The unified entry point for IPC interrupts, called by the interrupt service routine to dispatch processing by hardware and interrupt channel.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `IpcHwId` | `uint8` | Yes | — | IPC hardware ID; the values are consistent with the `MCU_IPC*`, `HSM_IPC*`, and `CPU_IPC*` macros in `Ipc_PrivateCfg.h` |
| `IrqId` | `uint8` | Yes | — | Interrupt channel number |

**Return Value**

No return value (`void`).

#### Error Code Description

The return value type of the interfaces is `Std_ReturnType`. In addition to the `IPC_E_*` values in the table below, they may also return the standard return codes `E_OK` (`0x00`, success) and `E_NOT_OK` (`0x01`, failure), or internal error codes passed through by the driver.

| Macro | Value | Meaning |
|---|---|---|
| `IPC_E_DRIVER_NOT_INIT` | `0x02` | Driver not initialized |
| `IPC_E_PARAM_ERROR` | `0x03` | Invalid parameter |
| `IPC_E_DRIVER_INITTED` | `0x04` | Driver already initialized |
| `IPC_E_CHANNEL_NOT_OPEN` | `0x05` | Channel/Instance not open |
| `IPC_E_CHANNEL_NOT_CLOSE` | `0x06` | Channel/Instance not closed |
| `IPC_E_NO_BUF_ERROR` | `0x07` | No buffer available, or no buffer to read |
| `IPC_E_NO_MEMORY_ERROR` | `0x08` | No memory when initializing, sending, or releasing a buffer |
| `IPC_E_INSTANCE_NOT_READY_ERROR` | `0x09` | Instance not ready |
| `IPC_E_NO_DATA_TO_RECEIVE_ERROR` | `0x0A` | No data to receive |
| `IPC_E_TIMEOUT_ERROR` | `0x0B` | Timeout |
| `IPC_E_DEVICE_BUSY` | `0x0C` | Device busy during sending |
| `IPC_E_MDMA_BUSY` | `0x0D` | MDMA busy when requesting resources |
| `IPC_E_MAIN_POWER_DOWN` | `0x0E` | Main domain powered down |
| `IPC_E_MAILBOX` | `0x0F` | Mailbox ID error |
| `IPC_E_CHECKRESERROR` | `0x10` | Failed to request resources |

Error code definitions are located in `mcu/Include/Ipc.h`.

## Debugging

- **Communication self-test**: Run the Acore-side sample to communicate with MCU1 and verify that data is sent and received correctly.
- **Configuration check**: Verify that the IPC configurations on both ends are consistent, including the Instance control segment and data segment addresses, the number and IDs of Channels, and the Buffer size.
- **Interrupt check**: Verify that the Instance working-core configuration (`receive_coreid`) matches the core on which the interrupt is enabled, to avoid communication failures caused by multi-core preemption.

## FAQ

### IPC communication fails — inconsistent configuration on both ends

**Cause**: The IPC configuration on the MCU side is inconsistent with that on the peer, including the Instance control segment and data segment addresses, the number and IDs of Channels, and the Buffer data and size.

**Solution**: Verify the configurations on both ends and keep them consistent, then retry. You can refer to the channel counts and hardware numbers listed in [IPC Usage](#ipc-usage).

### IPC communication fails — incorrect receive_coreid configuration

**Cause**: The `receive_coreid` of the Instance does not match the actual working core (MCU0 or MCU1).

**Solution**: Determine whether the Instance works on MCU0 or MCU1, and configure `Ipc_Receive_Core1` accordingly.

### IPC communication fails — interrupt preempted by another core

**Cause**: The IPC interrupt is enabled on multiple cores at the same time and is preempted by another core.

**Solution**: Enable the corresponding IPC interrupt only on the core that actually works.

### Send interface returns `IPC_E_MDMA_BUSY` or `IPC_E_NO_BUF_ERROR`

**Cause**: There are only two MDMA send channels (`IPC_SEND_MDMA_CHAN_0/1`); when multiple tasks send concurrently, they preempt DMA resources from each other.

**Solution**: For single-core or multi-core multi-task sending, protect the sending process with spinlocks or by disabling interrupts to avoid concurrent preemption.

### Send interface returns `IPC_E_CHANNEL_NOT_OPEN`

**Cause**: The `OpenInstance` of the corresponding interface family was not called before calling the send interface, or the Instance has been closed by `CloseInstance`.

**Solution**: Confirm that the Instance has completed `Init` and `OpenInstance`, then call the send interface.

### Abnormal sent data or transfer failure

**Cause**: The send buffer does not meet the 16-byte alignment requirement.

**Solution**: Define the send buffer as 16-byte aligned (`__attribute__((aligned(16)))`), and ensure that the send length is also 16-byte aligned.

### IpcBox passthrough peripheral does not respond

**Cause**: IpcBox `uart`, `spi`, and `i2c` are `DISABLE` by default and must be enabled manually.

**Solution**: Modify `IpcBox_InstanceMap` as described in [Usage](#usage) and recompile, or temporarily enable it with `ipcbox_set_mode <name> 1` on the MCU1 command line.

### IpcBox sample receives no data

**Cause**: The application sample runs on the Acore side and communicates with MCU1; communication is impossible when the MCU1 system is not started.

**Solution**: Start the MCU1 system first; see [MCU1 Startup Steps](./01_basic_information.md#start_mcu1).

### IpcBox packet parsing fails

**Cause**: The IpcBox versions on the MCU side and the Acore side do not match. IpcBox was refactored during the S100 `V4.0.4-Beta` -> `V4.0.5-Beta` upgrade, changing the packet structure, IPC channels, and default configuration of passthrough peripherals. When the versions on both ends are inconsistent, packets cannot be parsed correctly.

**Solution**: Confirm the version correspondence between the MCU side and the Acore side, and upgrade to mutually matching versions.
