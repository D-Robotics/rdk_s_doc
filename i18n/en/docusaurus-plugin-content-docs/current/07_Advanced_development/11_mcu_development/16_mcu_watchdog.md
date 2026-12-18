---
sidebar_position: 16
title: "MCU Watchdog"
description: "File structure, type definitions, application programming interfaces, interrupt vectors, and timeout reset flow of the MCU watchdog driver"
---

# MCU Watchdog

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the functions, configuration parameters, and application programming interfaces of the WDG (Watchdog) driver.

- **Positioning**: Help users use the watchdog on the MCU for timeout reset and watchdog feeding.
- **Target audience**: Advanced customization developers who need to integrate watchdog functionality on the MCU.
- **Prerequisites**: Understand the basic MCU framework; see [MCU Quick Start Guide](01_basic_information.md).
- **Relationship with other modules**: WDG relies on the GPT timer to provide the watchdog feed period, and triggers a system reset through the reset link after timeout.

:::info Scope
This document describes the **MCU domain** watchdog (`MCUSYS_WWDTx`), managed by the WDG driver in the MCU firmware.

The A-core domain has a separate watchdog (device tree `compatible = "snps,hb_wdt"`, Linux driver `hb_wdt.c`), which is an independent hardware and driver pair from `Wdgx` in this document and is out of scope. Their instance counts and register base addresses differ; do not confuse them.
:::

Where `Wdgx` is mentioned in this document, `x` is the instance index.

<DocScope products="RDK S100">
The hardware supports 3 watchdog instances, with a valid range of 0, 1, and 2.
</DocScope>
<DocScope products="RDK S600">
The hardware supports 5 watchdog instances, with a valid range of 0, 1, 2, 3, and 4.
</DocScope>

The actual number of enabled instances for each product is subject to the SDK board-level configuration; see [Hardware Support](#hardware-support).

## Hardware Support

<DocScope products="RDK S100">
- Number of hardware watchdogs: 3 (`WWDT0` ~ `WWDT2`)
- Each instance has two interrupt types, Int and Rst: interrupt vectors 71-76
- Current SDK configuration: 3 instances (`Wdg0` ~ `Wdg2`)
- Independent A-core domain watchdogs: 6 (device tree `watchdog0` ~ `watchdog5`)
</DocScope>
<DocScope products="RDK S600">
- Number of hardware watchdogs: 5 (`WWDT0` ~ `WWDT4`)
- Each instance has two interrupt types, Int and Rst: interrupt vectors 93-102
- Current SDK configuration: 3 instances (`Wdg0` ~ `Wdg2`)
- Independent A-core domain watchdogs: 2 (device tree `watchdog0` ~ `watchdog1`)
</DocScope>

## Software Architecture

The WDG driver uses a layered design: users call the low-level driver through the Highlevel Wdgx API, the low-level driver provides the watchdog feed period via the GPT timer, and timeout reset is completed through the reset link.

```mermaid
flowchart LR
    App["User application"] --> Wdgx["Highlevel interface<br/>Wdgx_Init / Wdgx_SetMode / Wdgx_SetTriggerCondition"]
    Wdgx --> LLD["Lowlevel driver<br/>Wdg_Lld / Wdg_Common"]
    LLD --> GPT["GPT timer"]
    LLD --> RST["Reset link<br/>Wdg_Enable_RstConfig"]
```

## Code Location

Lowlevel interfaces (low-level driver implementation and internal common interfaces; general users do not need to pay attention to them directly):

```bash
McalCdd/Wdg/inc/Wdg_Lld.h     # Low-level driver interface
McalCdd/Wdg/src/Wdg_Lld.c     # Low-level driver implementation
McalCdd/Wdg/inc/Wdg_Prv.h     # Private types and interfaces
McalCdd/Wdg/src/Wdg_Common.c  # Common implementation
```

Highlevel interfaces (APIs called by users; one separate file per instance):

<DocScope products="RDK S100">
```bash
McalCdd/Wdg/src/Wdg0.c  McalCdd/Wdg/inc/Wdg0.h
McalCdd/Wdg/src/Wdg1.c  McalCdd/Wdg/inc/Wdg1.h
McalCdd/Wdg/src/Wdg2.c  McalCdd/Wdg/inc/Wdg2.h
```
</DocScope>
<DocScope products="RDK S600">
```bash
McalCdd/Wdg/src/Wdg0.c  McalCdd/Wdg/inc/Wdg0.h
McalCdd/Wdg/src/Wdg1.c  McalCdd/Wdg/inc/Wdg1.h
McalCdd/Wdg/src/Wdg2.c  McalCdd/Wdg/inc/Wdg2.h
McalCdd/Wdg/src/Wdg3.c  McalCdd/Wdg/inc/Wdg3.h   # Source file provided; not enabled by default in SDK
McalCdd/Wdg/src/Wdg4.c  McalCdd/Wdg/inc/Wdg4.h   # Source file provided; not enabled by default in SDK
```

:::warning Warning
The source files and interfaces of `Wdg3` / `Wdg4` are provided with the SDK, but in the board-level configuration `WDG_NUM = 3`, and both `Wdg_Config[]` and `Wdg_CoreIdConfig[]` load only 3 instances (indices 0-2). Calling `Wdg3_Init()` / `Wdg4_Init()` directly without extending the configuration accesses the above arrays out of bounds, which is undefined behavior. To enable them, you must extend `WDG_NUM`, `Wdg_Config[]`, and `Wdg_CoreIdConfig[]` at the same time.
:::
</DocScope>

## Type Definitions

### Imported Types

| Module | Header File | Imported Type |
|---|---|---|
| Std_Types | Std_Types.h | Std_ReturnType |
| Std_Types | Std_Types.h | Std_VersionInfoType |
| Rte_Type | Rte_Type.h | Dem_EventIdType |
| Rte_Type | Rte_Type.h | Dem_EventStatusType |
| WdgIf | WdgIf_Types.h | WdgIf_ModeType |

### Wdg_ApiIdType

| Name | Wdg_ApiIdType |
|---|---|
| Type | Enumeration |
| Element | `0x00` `WDG_INIT_API_ID`: Api Id of Wdg_Init |
| | `0x01` `WDG_SETMODE_API_ID`: Api Id of Wdg_SetMode |
| | `0x02` `WDG_SETTRIGGERCONDITION_API_ID`: Api Id of Wdg_SetTriggerCondition |
| | `0x03` `WDG_GETVERSION_API_ID`: Api Id of Wdg_GetVersionInfo |
| Description | WDG ApiId Enumeration |
| Available via | Wdg_Prv.h |

### Wdg_ErrIdType

| Name | Wdg_ErrIdType |
|---|---|
| Type | Enumeration |
| Element | `0x10` `WDG_E_DRIVER_STATE`: Error ID of wrong driver state |
| | `0x11` `WDG_E_PARAM_MODE`: Error ID of wrong mode |
| | `0x12` `WDG_E_PARAM_CONFIG`: Error ID of wrong config |
| | `0x13` `WDG_E_PARAM_TIMEOUT`: Error ID of wrong timeout |
| | `0x14` `WDG_E_PARAM_POINTER`: Error ID of wrong pointer |
| | `0x15` `WDG_E_INIT_FAILED`: Error ID of init failed |
| | `0x16` `WDG_E_PARAM_CORE`: Error ID of wrong core |
| Description | WDG ErrId Enumeration |
| Available via | Wdg_Prv.h |

### Wdg_StateType

| Name | Wdg_StateType |
|---|---|
| Type | Enumeration |
| Element | `0x01` `WDG_UNINIT`: The wdg's state is uninitialized |
| | `0x02` `WDG_IDLE`: The wdg's state is idle |
| | `0x03` `WDG_BUSY`: The wdg's state is busy |
| Description | WDG State Enumeration |
| Available via | Wdg_Prv.h |

### Wdg_ModeType

| Name | Wdg_ModeType |
|---|---|
| Type | Structure |
| Element | `uint32 Wdg_GptPeriod`: Timeout period of the GPT used by WDG |
| | `const Wdg_Lld_ConfigType *Wdg_Lld_ConfigPtr`: Pointer to WDG Low-Level Driver Config |
| Description | WDG Mode Structure |
| Available via | Wdg_Prv.h |

### Wdg_ConfigType

| Name | Wdg_ConfigType |
|---|---|
| Type | Structure |
| Element | `const Wdg_Lld_InstanceType Wdg_InstanceId`: WDG's instance id |
| | `const WdgIf_ModeType Wdg_DefaultModeSetting`: WDG's default mode setting |
| | `const Wdg_ModeType *const Wdg_ModeSettings[3]`: WDG specific mode settings |
| | `const Gpt_ChannelType Wdg_GptChannel`: Channel of GPT used by WDG (present only when `WDG_FLUSH_BYSELF == STD_OFF`) |
| | `const uint32 Wdg_GptFreq`: Frequency of GPT used by WDG (present only when `WDG_FLUSH_BYSELF == STD_OFF`) |
| Description | WDG Configuration Structure |
| Available via | Wdg_Prv.h |

:::info Note
In the board-level configuration, `WDG_FLUSH_BYSELF = STD_ON` (see `Wdg_Cfg_Defines.h`), so the two fields `Wdg_GptChannel` and `Wdg_GptFreq` **are not compiled in**.
:::

## Application Programming Interfaces

The following APIs use instance 0 as an example. APIs with the same names for other instances (`Wdg1_*` ~ `Wdg4_*`) have identical signatures and semantics.

### Wdg0_Init

**Function Prototype**

`void Wdg0_Init(const Wdg_ConfigType *ConfigPtr)`

**Description**

Initialize watchdog instance 0, loading the mode and GPT timeout period according to the configuration structure. Before calling, the reset link must be enabled by `Wdg_Enable_RstConfig()`.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| ConfigPtr | const Wdg_ConfigType * | Yes | None | Pointer to the watchdog configuration structure |

**Return Value**

None

### Wdg0_SetMode

**Function Prototype**

`Std_ReturnType Wdg0_SetMode(WdgIf_ModeType Mode)`

**Description**

Switch the operating mode of watchdog instance 0.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Mode | WdgIf_ModeType | Yes | None | Target mode; values are described below |

`Mode` values:

| Value | Description |
|---|---|
| `WDGIF_OFF_MODE` | Turn off the watchdog |
| `WDGIF_SLOW_MODE` | Slow mode |
| `WDGIF_FAST_MODE` | Fast mode |

**Return Value**

| Return Value | Description |
|---|---|
| E_OK | Mode set successfully |
| E_NOT_OK | Mode setting failed |

### Wdg0_SetTriggerCondition

**Function Prototype**

`void Wdg0_SetTriggerCondition(uint16 Timeout)`

**Description**

Set the timeout value of the trigger counter (watchdog feed). It must be called periodically to keep the watchdog from timing out.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| Timeout | uint16 | Yes | None | Trigger counter timeout value (milliseconds) |

**Return Value**

None

### Wdg0_GetVersionInfo

**Function Prototype**

`void Wdg0_GetVersionInfo(Std_VersionInfoType *VersionInfo)`

**Description**

Get the version information of the watchdog module.

**Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| VersionInfo | Std_VersionInfoType * | Yes | None | Output version information |

**Return Value**

None

## Interrupt Resources

Each instance corresponds to two sets of hardware interrupt vectors: the Int pair and the Rst pair.

<DocScope products="RDK S100">
| Instance | Int Interrupt Vector | Rst Interrupt Vector |
|---|---|---|
| `WWDT0` | 72 (`MCUSYS_WWDT0_INTR`) | 71 (`MCUSYS_WWDT0_SYS_RST_INTR`) |
| `WWDT1` | 74 (`MCUSYS_WWDT1_INTR`) | 73 (`MCUSYS_WWDT1_SYS_RST_INTR`) |
| `WWDT2` | 76 (`MCUSYS_WWDT2_INTR`) | 75 (`MCUSYS_WWDT2_SYS_RST_INTR`) |
</DocScope>
<DocScope products="RDK S600">
| Instance | Int Interrupt Vector | Rst Interrupt Vector |
|---|---|---|
| `WWDT0` | 94 (`MCUSYS_WWDT0_INTR`) | 93 (`MCUSYS_WWDT0_SYS_RST_INTR`) |
| `WWDT1` | 96 (`MCUSYS_WWDT1_INTR`) | 95 (`MCUSYS_WWDT1_SYS_RST_INTR`) |
| `WWDT2` | 98 (`MCUSYS_WWDT2_INTR`) | 97 (`MCUSYS_WWDT2_SYS_RST_INTR`) |
| `WWDT3` | 100 (`MCUSYS_WWDT3_INTR`) | 99 (`MCUSYS_WWDT3_SYS_RST_INTR`) |
| `WWDT4` | 102 (`MCUSYS_WWDT4_INTR`) | 101 (`MCUSYS_WWDT4_SYS_RST_INTR`) |
</DocScope>

:::warning Warning
The above are hardware interrupt vectors. In the board-level configuration, `WDG_ISR0_USED` ~ `WDG_ISR4_USED` are all `STD_OFF`, meaning the watchdog interrupt handlers are **not bound**; the corresponding vectors are weak symbols in the startup file and point to the default ISR. To use interrupt mode, you must enable the corresponding `WDG_ISRx_USED` in the board-level configuration and implement the handler.
:::

## Critical Sections

Use `SchM_Enter_Wdg_ExclusiveZone_XX` and `SchM_Exit_Wdg_ExclusiveZone_XX` to define operations for entering and exiting critical sections. The WDG driver requires users to handle critical sections according to their actual application deployment; the related calls have been completed in the driver.

| Protected Object | Critical Section |
|---|---|
| `Wdg_LastMode` | `SchM_Enter_Wdg_ExclusiveZone_00` / `SchM_Exit_Wdg_ExclusiveZone_00` |
| `Wdg_CurrMode` | `SchM_Enter_Wdg_ExclusiveZone_01` / `SchM_Exit_Wdg_ExclusiveZone_01` |
| `Wdg_State` | `SchM_Enter_Wdg_ExclusiveZone_02` / `SchM_Exit_Wdg_ExclusiveZone_02` |
| `Wdg_GptPeriod` | `SchM_Enter_Wdg_ExclusiveZone_03` / `SchM_Exit_Wdg_ExclusiveZone_03` |
| `Wdg_Timeout` | `SchM_Enter_Wdg_ExclusiveZone_04` / `SchM_Exit_Wdg_ExclusiveZone_04` |
| `Wdg_PausePtr` | `SchM_Enter_Wdg_ExclusiveZone_05` / `SchM_Exit_Wdg_ExclusiveZone_05` |
| `Wdg_Lld_Rst` | `SchM_Enter_Wdg_ExclusiveZone_06` / `SchM_Exit_Wdg_ExclusiveZone_06` |

## A-core Watchdog Timeout Handling Flow

### Reset Configuration Enable

In Target's `main.c`, call `Wdg_Enable_RstConfig()` (implementation in `Wdg_Common.c`, declaration in `Wdg_Prv.h`) to complete the low-level enablement related to the watchdog side and MCU reset/notification link.

| Name | Description |
|---|---|
| `Wdg_Enable_RstConfig` | Reset configuration enable |

### MCU-Side Handling Flow

When the A-core watchdog times out, the interrupt is sent to the MCU0 side, and the MCU0 side initiates a reset after a delay so that the A-core can print stack and other information.

The flow is: interrupt sets flag → delay in dedicated task → trigger long reset. The responsibility for executing the long reset lies with the OS task.

| Name | Location | Description |
|---|---|---|
| Fault collection configuration | `McalCdd/Boot/src/Boot.c`: `AcoreBootWwdtFlush()` | During the boot phase, configure the Acore WWDT to FCHM collection via `L2fchm_ReConfigPort(ACORE_WWDT_FCHMID, ACORE_WWDT0_ERRCODE, TRUE, 8U)`, write the timeout value, feed the watchdog, and enable the WWDT |
| Interrupt (entry) | `Target/.../HorizonISR.c`: `ISR(Wdt_CfIntIsr)` | Set `g_need_reset = 1` (`g_need_reset` is in `McalCdd/Wdg/src/Wdg_Common.c`), call `Os_Disable_Wdt_CfIntIsr()`; bound with IntRouter and `ConfigInterrupts.h` |
| OS task (delay + long reset) | `Target/.../HorizonTask.c`: `TASK(OsTask_SysCore_WDG_RST)` | When `g_need_reset` is true: print logs → `vTaskDelay(MS_TO_TICK(5000))` (about 5s) → `Rfchm_TriggerSocLongReset()` to perform the SoC long reset |

## Debugging

- **Timeout configuration check**: After calling `Wdg0_SetTriggerCondition(Timeout)`, verify that the timeout value matches the target; the timeout period is jointly determined by `Wdg_GptPeriod` and the GPT channel frequency.
- **Interrupt check**: Verify the binding status of the watchdog interrupt vectors and handler functions; for vector numbers, see [Interrupt Resources](#interrupt-resources). Note that watchdog interrupts are not enabled by default in the SDK.
- **Reset flow verification**: Trigger an A-core watchdog timeout and verify that the MCU executes "interrupt sets flag → OS task delays about 5s → long reset".

## FAQ

<!-- TODO(Sx): pending collection -->
