---
sidebar_position: 2
title: "MCU System Description"
description: "MCU System Description"
---

# MCU System Description

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This document describes the MCU1 build system of RDK S100 / RDK S600, including the directory structure, build process, relationships between key files, as well as the image layout and startup code, and ultimately produces MCU1 firmware that can be loaded and run by MCU0.

- **Positioning**: Describes the directory structure and build entry of the MCU1 build system, relationships between key files, how to add build directories, configurable constants in the image layout and linker scripts, and the `startup.s` startup code.
- **Target audience**: Advanced customization developers who need to build the MCU1 firmware themselves, or need to adjust build directories, linker scripts, and memory layout.
- **Prerequisites**: For the host build environment, see [MCU Quick Start Guide](01_basic_information.md); it is recommended to first understand the directory layout of the code package, see [Introduction to MCU Code Package Structure](00_code_release.md).
- **Relationship with other modules**: The build system is located in the `Build` directory of the code package; the resulting MCU1 firmware is loaded and run by MCU0 during power-on or the remoteproc flow; for application development on the firmware, see [MCU1 Development Guide](03_FreeRTOS_development.md).

**Scope note:** This document only covers building and linking the MCU1 firmware; MCU0 and SBL firmware are out of scope. For how to obtain and burn them, see [MCU Quick Start Guide](01_basic_information.md).

## Build System

### Version Requirements

The MCU build system is based on SCons and requires **SCons 4.0.0 or later**. See the [SCons User Manual](https://scons.org/doc/production/HTML/scons-user.html).

### Directory Structure

<DocScope products="RDK S100">

The MCU1 build system is located in mcu/Build/FreeRtos_mcu1. The specific directory structure is shown below:
```c
FreeRtos_mcu1
├── build_freertos.py                   # Build entry script
├── SConstruct                          # SCons build definition file (unified entry)
├── build_config                        # YAML files required for building; add or remove build folders
│    └── S100
│         └── lite-matrix-B-mcu1.yaml
├── setting_files                       # gcc compile/link parameters
│    └── gcc
│         └── settings_lite_freertos.py
├── site_scons                          # SCons compile/link command file
│    └── site_tools
│         └── gcc_arm.py
└── Linker                              # Directory containing linker scripts
     └── gcc
          └── S100
               └── link_freertos_mcu1.ld
```

</DocScope>
<DocScope products="RDK S600">

The MCU1 build system is located in mcu/Build/FreeRtos_mcu1. The specific directory structure is shown below:

```c
FreeRtos_mcu1
├── build_freertos.py                   # Build entry script
├── SConstruct                          # SCons build definition file (S600 unified entry)
├── build_config                        # YAML files required for building; add or remove build folders
     └── S600
         └── lite-matrix-B-mcu1.yaml
├── setting_files                       # gcc compile/link parameters
     └── gcc
         └── settings_lite_freertos.py
├── site_scons                          # SCons compile/link command file
     └── site_tools
         └── gcc_arm.py
└── Linker                              # Directory containing linker scripts
     └── gcc
         └── S600
             └── link_freertos_mcu1.ld
```
</DocScope>

### Build Process

The build process is completed by three layers of scripts working together:

1. `build_freertos.py` (build entry): Parses command-line arguments, constructs the YAML file name to read, and passes the YAML path and build mode to SCons as command-line variables; after the build completes, post-processes the image according to the `BinProcess` field in the YAML.

2. `SConstruct` (SCons entry): Reads `SettingFile` (build/link parameters) and `LinkFIle` (linker script) from the YAML, invokes each module's `SConscript` according to `BuildPath`, `StaticLib*Path`, and other fields, and finally links the ELF.

3. Each module's `SConscript`: Declares and compiles the module's source files, with build outputs placed in `output/objs/<模块路径>`.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/05_mcu_development/01_S100/MCU_build_system/build_freertos.png" alt="Diagram of the Build Process" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Relationships Between Key Files

<DocScope products="RDK S100">

build_freertos.py is the overall entry point of the build, but when actually dispatching to SCons, the following are the ways that can affect the SCons build environment/process:

1. `SConstruct` file: `SConstruct` is the definition file for the SCons build; together with the `SConscript` in each module, it forms the complete build entry.

2. `setting_files/gcc/settings_lite_freertos.py`: The effective entry of this file is the initialization of the `Variables` class in `SConstruct`, and its core is to introduce a series of statically defined build environment variables. Environment variable names and values come from the definitions in `settings_lite_freertos.py`.

3. `site_scons/site_tools/gcc_arm.py`: The file that actually defines the gcc compile, assemble, and link commands. The real effective entry is the `COMPILER_TOOL` field defined in `settings_lite_freertos.py`; this field is added by `Variables` in `SConstruct` and finally obtained by env.

4. `build_config/S100/lite-matrix-B-mcu1.yaml`: The YAML configuration file used by the S100 MCU1 lite build. In this file, `SettingFile` points to `Build/FreeRtos_mcu1/setting_files/__COMPILER__/settings_lite_freertos.py`, `LinkFIle` points to `Build/FreeRtos_mcu1/Linker/__COMPILER__/S100/link_freertos_mcu1.ld`, and fields such as `BuildPath`, `StaticLibCommonPath`, `StaticLibMcalCddPath`, `StaticLibPlatformPath`, and `StaticLibServicePath` control the directories involved in the build.

</DocScope>
<DocScope products="RDK S600">

build_freertos.py is the overall entry point of the build, but when actually dispatching to SCons, the following are the ways that can affect the SCons build environment/process:
1. SConstruct file: The SConstruct file is the definition file for the SCons build; together with the SConscript in each module, it plays the role of CMakefile in CMake or makefile in the Make system;
2. settings_lite_freertos.py: The effective entry of this file is actually the initialization of the "Variables" class in SConstruct, and its core is to introduce a series of statically defined build environment variables; the variable names of the environment variables are the variable names in settings_lite_freertos.py, and the variable values are the corresponding variable values in settings_lite_freertos.py; the instantiated example of the "Variables" class is used by the Environment class for SCons compilation
3. gcc_arm.py: The definition file that actually defines the build commands. The real effective entry is the "COMPILER_TOOL" field defined in settings_lite_freertos.py; the COMPILER_TOOL field is further added by Variables in the SConstruct file and finally obtained by env, including configurations such as "CC"
4. lite-matrix-B-mcu1.yaml: The folders to be built; add or remove build folders in this file; the `LinkFIle` field points to `Linker/gcc/S600/link_freertos_mcu1.ld`

</DocScope>

### Adding Build Directories

The directories involved in the MCU1 build are controlled by `build_config/<SOC>/lite-matrix-B-mcu1.yaml`; adding or removing modules requires modifying both the YAML and the `SConscript` in the module.

**Step 1:** Register the directory in the YAML. Directories in `BuildPath` are compiled and linked into the firmware; directories that only provide header files go into `HeadPath` (this field is appended to the header file search path). Taking S600 as an example, the file is `Build/FreeRtos_mcu1/build_config/S600/lite-matrix-B-mcu1.yaml`:

```yaml
BuildPath:
  - McalCdd/Uart
  - samples/MyModule        # Newly added module directory
```

**Step 2:** Add a `SConscript` in the module directory. `SConstruct` invokes the `SConscript` of each directory in `BuildPath` and `StaticLib*Path`, and places build outputs in `output/objs/<模块路径>`; the `SConscript` declares source files and returns `objects`. A minimal example is as follows:

```python
Import('*')
import os, glob

objects  = []
includes = []
cwd = Dir(".").abspath

for directory in os.listdir(cwd):
    path = os.path.join(cwd, directory)
    if glob.glob(os.path.join(path, '*.h')):
        includes.append(str(directory))
    for file in glob.glob(os.path.join(path, '*.c')):
        objects += env.Object(os.path.basename(file), file)

for include in includes:
    env.Append(CPPPATH=[Dir(include).abspath])

Return('objects')
```

The `SConscript` of existing modules in the repository (for example, `samples/Uart/SConscript`) is a complete version of this structure; when adding a module, you can copy and modify it directly.

**Tip:** Build and link parameters (including the link entry) are defined in `setting_files/gcc/settings_lite_freertos.py`, and are introduced by `SConstruct` through `Variables`. For example, the firmware entry is specified by `LINKER_FLAGS` as the EL2 exception vector table:

```python
LINKER_FLAGS = '-e EL2_core_exceptions_table' +\
```

It determines that the firmware starts at `EL2_core_exceptions_table` and that `EL2_Reset_Handler` is the execution entry, which is also why `startup.s` in the next section starts execution from the EL2 stage.

## Image layout and Linker Scripts

### Memory Region Division

<DocScope products="RDK S100">

| Region Name | Start Address | Size | Purpose |
|----|---------------|---------------|---------|
| FLASH_STARTUP| 0x0CAB0000|2K |Startup code, exception vector table, etc. |
| FLASH| 0x0CAB0800|2666K |Area used for code, data, stack, etc. (excluding Can) |
| CAN_Reserved| 0x0CD4B000|64K |Loading area for Can module code and data |
| LOG_SHARE_Reserved| 0x0CD5B000|8K |Space for storing MCU1 logs; logs overwrite cyclically |
| SCMI_IPC_Reserved| 0x0CD5D000|12K |Space required for SCMI IPC communication, used for buffers and critical data |
| FREERTOS_HEAP| 0x0CD60000|512K |FreeRTOS heap space |
| ATCM_Reserved| 0x0A000000|64K |Runtime area for Can module code and data |

In the above memory layout, it is strongly not recommended that customers modify **LOG_SHARE_Reserved**, **SCMI_IPC_Reserved**, **FREERTOS_HEAP**, and other regions, as well as **MCU_STATE_START_ADDR** (`0x0C800800`) and other critical shared MCU0/MCU1 addresses defined in the linker script. ATCM_Reserved is used for Can runtime data; modify with caution. To adjust FLASH, CAN_Reserved, and other regions, please consult D-Robotics support personnel first.

Below is the linker file in the D-Robotics version (`Linker/gcc/S100/link_freertos_mcu1.ld`). For the full content, see [Appendix: Full Linker Script](#appendix-full-linker-script).
</DocScope>
<DocScope products="RDK S600">
| Region Name | Start Address | Size | Purpose |
|----|---------------|---------------|---------|
| FLASH_STARTUP| 0x0CAB0000|2K |Startup code, exception vector table, etc. |
| FLASH| 0x0CAB0800|2666K |Area used for code, data, stack, etc. (excluding Can) |
| CAN_Reserved| 0x0CD4B000|64K |Loading area for Can module code and data |
| LOG_SHARE_Reserved| 0x0CD5B000|8K |Space for storing MCU1 logs; logs overwrite cyclically |
| SCMI_IPC_Reserved| 0x0CD5D000|12K |Space required for SCMI IPC communication, used for buffers and critical data |
| FREERTOS_HEAP| 0x0CE00000|512K |FreeRTOS heap space |
| ATCM_Reserved| 0x0A000000|64K |Runtime area for Can module code and data |

In the above memory layout, it is strongly not recommended that customers modify **LOG_SHARE_Reserved**, **SCMI_IPC_Reserved**, **FREERTOS_HEAP**, and other regions, as well as **MCU_STATE_START_ADDR** (`0x0C800800`) and other critical shared MCU0/MCU1 addresses defined in the linker script. ATCM_Reserved is used for Can runtime data; modify with caution. To adjust FLASH, CAN_Reserved, and other regions, please consult D-Robotics support personnel first.

Below is the linker file in the D-Robotics version (`Linker/gcc/S600/link_freertos_mcu1.ld`). For the full content, see [Appendix: Full Linker Script](#appendix-full-linker-script).

</DocScope>

### Configurable Constants in the Linker Scripts

The two linker scripts (S100/S600) define the following constants at the top of the file. These are the parts of the MCU1 memory layout that customers can adjust; for other regions, follow the instructions prohibiting modification above:

| Constant | Value | Purpose |
|---|---|---|
| `HEAP_SIZE` | `0x10000` (64 KB) | `.heap` section size |
| `STACK_SIZE` | `0xC000` (48 KB) | core0 stack size |
| `STACK_SIZE_EXC` | `0xC000` (48 KB) | core0 exception mode stack size |
| `STACK_SIZE_MCU2` | `0x0200` (512 B) | core1 stack size |
| `STACK_SIZE_EXC_MCU2` | `0x0200` (512 B) | core1 exception mode stack size |

Modifying these values changes the occupancy of the `.heap`, `.stack`, `.stack_exc`, `.stack_mcu2`, and `.stack_exc_mcu2` sections; you must also confirm that the SRAM partitioning of MPU regions 2-5 in the previous section remains valid.

## Startup Code startup.s

<DocScope products="RDK S100">
1. The first instruction executed during startup enters the EL2_core_exceptions_table vector table
```c
    .text
    .align 4
    .section ".EL2_core_exceptions_table", "ax"
    .globl  EL2_core_exceptions_table
    .type   EL2_core_exceptions_table, %function
EL2_core_exceptions_table:
    b   EL2_Reset_Handler             /* Reset Handler */
    b   EL2_Undefined_Handler         /* Undefined Handler */
    b   EL2_HVC_Handler               /* SVCall Handler */
    b   EL2_Prefetch_Handler          /* Prefetch Handler */
    b   EL2_Abort_Handler             /* Abort Handler */
    b   EL2_Trap_Handler              /* Reserved */
    b   EL2_IRQ_Handler               /* IRQ Handler */
    b   EL2_FIQ_Handler               /* FIQ Handler */
```
2. It then enters the EL2_Reset_Handler function, and startup officially begins;
```c
EL2_Reset_Handler:
    mov r0, #0
    mov r1, r0
    mov r2, r0
    mov r3, r0
    mov r4, r0
    mov r5, r0
    mov r6, r0
    mov r7, r0
    mov r8, r0
    mov r9, r0
    mov r10, r0
    mov r11, r0
    mov r12, r0
    ldr r0, =0x23000003
    MCR p15, 0, r0, c15, c0, 0

    b MPU_Init
```
3. Before performing other operations, configure the address spaces that may be used later through the MPU. The current RDK S100 `startup.s` configures region 0 through region 10 at the `MPU_Init` label. Region 1 through region 5 partition MCU SRAM into cacheable / non-cacheable areas according to linker script symbols (`__HEAP_START`, `__STACK_START`, `__COPY_TABLE`); region 6 through region 10 cover fixed address spaces such as GIC, peripheral registers, CPUSYS, DDR, and XSPI. For the full implementation, see `Target/Target_S100/Target-hobot-lite-freertos-mcu1/target/startup.s`. To adjust the SRAM partitioning, update both the linker script and the MPU configuration, and refer to the MCU1 image layout in the previous section.

4. The important MPU regions in the D-Robotics version are described as follows:

:::caution
- There are differences between the ARM R52 background region and the memory map actually implemented on the RDK S100 chip. For example, `0x22000000` may belong to normal memory by default in the ARM background region, but on RDK S100 it corresponds to device register space such as MCU GIC. Therefore, before access, the memory type must be made consistent with the actual chip implementation through the MPU; otherwise, access exceptions may occur.

- For fixed peripheral/DDR/XSPI regions, keep them consistent with the D-Robotics code; if SRAM regions need to be adjusted, both the linker script and MPU configuration must be modified together.
:::

| MPU region | Start Address | End Address | Memory Type | Description |
| --- | --- | --- | --- | --- |
| 0 | `0x08000000` | `0x0AFFFFFF` | normal memory (non-cacheable) | cluster0/cluster1 TCM |
| 1 | `0x0C800000` | `0x0CAAFFFF` | normal memory (non-cacheable) | MCU SRAM lower segment |
| 2 | `0x0CAB0000` | `__HEAP_START - 64` | normal memory (cacheable, read-only) | startup section, code, const |
| 3 | `__HEAP_START` | `__STACK_START - 64` | normal memory (non-cacheable) | between heap and stack |
| 4 | `__STACK_START` | `__COPY_TABLE - 64` | normal memory (cacheable) | between stack and copy table |
| 5 | `__COPY_TABLE` | `0x0CDFFFFF` | normal memory (non-cacheable) | MCU SRAM upper segment, including log/SCMI regions |
| 6 | `0x22000000` | `0x223FFFFF` | device memory | MCU GIC related registers |
| 7 | `0x23000000` | `0x2FFFFFFF` | device memory | MCU peripheral register space |
| 8 | `0x30000000` | `0x3FFFFFFF` | device memory | CPUSYS related register space |
| 9 | `0x80000000` | `0xFFFFFFFF` | normal memory (non-cacheable) | DDR space |
| 10 | `0x18000000` | `0x1FFFFFFF` | device memory | XSPI register space |

5. The startup code then performs operations such as enable_prefetch/enable_peri_secure/enabling VFP/configuring SYSCNT registers; it is recommended that customers keep these codes;
6. Next, make the current core jump from hyper mode to el1;
```c
     /* Init ELR_hyp with stack_initialization address - init the return address when jumping from EL2 into EL1 */
     ldr r0, =EL1_Reset_Handler
     msr ELR_hyp, r0

     // Omitted code

     /* Exception return - will jump to address pointed by ELR_hyp (main) */
     eret /* When executed in Hyp mode, ERET loads the PC from ELR_hyp and loads the CPSR from SPSR_hyp */
```
7. Next is stack initialization. The current RDK S100 startup code selects the stack region for MCU1 core0/core1 according to the Core ID, and sets stack pointers for SVC, FIQ, IRQ, ABORT, UNDEF, and SYSTEM modes respectively. If customers need to adjust the stack size or stack layout, they should check `STACK_SIZE`, `STACK_SIZE_EXC`, `STACK_SIZE_MCU2`, and `STACK_SIZE_EXC_MCU2` in the linker script, as well as the corresponding stack initialization logic in `startup.s`.

```asm
EL1_Reset_Handler:
    mrc p15, 0, r0, c0, c0, 5
    and r0, r0, #0x03

    mov r12, r0
    cmp r0, #0
    beq setup_mcu1_stack
    cmp r0, #1
    beq setup_mcu2_stack

setup_mcu1_stack:
    ldr         r3, =__StackTop
    ldr         r2, =__StackLimit
    ...
    /* Setup the stack for supervisor mode */
    ...
    /* Go to FIQ mode and set stack */
    ...
    /* Go to IRQ mode and set stack */
    ...
    /* Go to ABORT mode and set stack */
    ...
    /* Go to UNDEF mode and set stack */
    ...
    /* Go to SYSTEM mode and set stack */
```

8. Jump to main
```c
    /* Enable IRQ and FIQ interrupts for the system/user mode */
    cpsie   i               /* Unmask interrupts (IRQ)*/
    cpsie   f               /* Unmask fast interrupts (FIQ)*/

    /* Go to supervisor mode */
    /* mrs         r0, cpsr */
    /* and         r0, r0, #~0x00FF */
    /* orr         r0, r0, #0x0033 */
    /* msr         cpsr_c, r0 */

    /* Jump to the main() method */
    bl main

	/* Should never get here */
	b .
    .end
```
</DocScope>
<DocScope products="RDK S600">
1. The first instruction executed during startup enters the EL2_core_exceptions_table vector table
```c
    .text
    .align 4
    .section ".EL2_core_exceptions_table", "ax"
    .globl  EL2_core_exceptions_table
    .type   EL2_core_exceptions_table, %function
EL2_core_exceptions_table:
    b   EL2_Reset_Handler             /* Reset Handler */
    b   EL2_Undefined_Handler         /* Undefined Handler */
    b   EL2_HVC_Handler               /* SVCall Handler */
    b   EL2_Prefetch_Handler          /* Prefetch Handler */
    b   EL2_Abort_Handler             /* Abort Handler */
    b   EL2_Trap_Handler              /* Reserved */
    b   EL2_IRQ_Handler               /* IRQ Handler */
    b   EL2_FIQ_Handler               /* FIQ Handler */
```
2. It then enters the EL2_Reset_Handler function, and startup officially begins;
```c
EL2_Reset_Handler:
    mov r0, #0
    mov r1, r0
    mov r2, r0
    mov r3, r0
    mov r4, r0
    mov r5, r0
    mov r6, r0
    mov r7, r0
    mov r8, r0
    mov r9, r0
    mov r10, r0
    mov r11, r0
    mov r12, r0
    ldr r0, =0x23000003
    MCR p15, 0, r0, c15, c0, 0

    b MPU_Init
```
3. Before performing other operations, configure the address spaces that may be used later through the MPU; at the `MPU_Init` label, **region 0 through 9** are configured in total. **Region 1 through 5** partition MCU SRAM into cacheable / non-cacheable areas according to linker script symbols (`__HEAP_START`, `__STACK_START`, `__COPY_TABLE`); **region 6 through 9** cover fixed address spaces such as GIC, main-domain registers, DDR, and XSPI. For the full implementation, see `Target/Target_S600/Target-hobot-lite-freertos-mcu1/target/OsAssembly/gcc/startup.s`. To adjust the SRAM partitioning, update both the linker script and the MPU configuration, and refer to the MCU1 image layout in the previous section.

```c
MPU_Init:
          /* region 0: cluster0/cluster1 TCM, 0x04000000 ~ 0x0BFFFFFF */
          /* region 2~5: MCU SRAM split by __HEAP_START / __STACK_START / __COPY_TABLE */
          /* region 7~9: main domain registers / DDR / XSPI, see startup.s for details */

          /*---------------region 1 mcu sram (uncacheable)---------------*/
          ldr r0, =1                /* Region 1 */
          mcr p15, 4, r0, c6, c2, 1 /* Write HPRSELR */
          mcr p15, 0, r0, c6, c2, 1 /* Write PRSELR */

          ldr r0, =0x0C800000       /* Start address */
          orr r0, r0, #0x2          /* SH=0, AP=1, XN=0*/
          mcr p15, 4, r0, c6, c3, 0 /* Write HPRBAR */
          mcr p15, 0, r0, c6, c3, 0 /* Write PRBAR */

          ldr r0, =0x0CAAFFFF       /* End address */
          and r0, r0, #0xFFFFFFC0
          orr r0, r0, #0x3          /* AttrIndex=1, non-cacheable, enable region */
          mcr p15, 4, r0, c6, c3, 1 /* Write HPRLAR */
          mcr p15, 0, r0, c6, c3, 1 /* Write PRLAR */

          /*---------------region 6 internal gic & peripheral---------------*/
          /* device memory attribute */
          ldr r0, =6                /* Region 6 */
          mcr p15, 4, r0, c6, c2, 1 /* Write HPRSELR */
          mcr p15, 0, r0, c6, c2, 1 /* Write PRSELR */

          ldr r0, =0x22000000       /* Start address */
          orr r0, r0, #0x13         /* SH=2, AP=1, XN=1*/
          mcr p15, 4, r0, c6, c3, 0 /* Write HPRBAR */
          mcr p15, 0, r0, c6, c3, 0 /* Write PRBAR */

          ldr r0, =0x23FFFFFF       /* End address */
          sub r0, r0, #1            /* HPRLAR: end-1, then aligned to 64B */
          and r0, r0, #0xFFFFFFC0
          orr r0, r0, #0x7          /* AttrIndex=3, device memory, enable region */
          mcr p15, 4, r0, c6, c3, 1 /* Write HPRLAR */
          mcr p15, 0, r0, c6, c3, 1 /* Write PRLAR */

          //.....region 0, 2~5, 7~9 and others omitted, see startup.s
```
4. The important MPU regions in the D-Robotics version are described as follows (refer to `startup.s`):

:::caution
The ARM R52 background region differs from the memory map actually implemented on the RDK S600 chip.

For example, 0x2200_0000 belongs to normal memory by default in the ARM background region, but on RDK S600 it corresponds to **device** register space such as GIC.

Therefore, before access, the memory type must be made consistent with the actual chip implementation through the MPU; otherwise, access exceptions will occur. Keep fixed peripheral/DDR regions such as region 6 through 9 consistent with the D-Robotics code; if the SRAM partitioning of region 1 through 5 needs to be adjusted, both the linker script and MPU configuration must be modified together.
:::

| MPU region | Start Address | End Address | Memory Type | Description |
|------------|----------|----------|-------------|------|
| 0 | 0x0400_0000 | 0x0BFF_FFFF | normal memory (non-cacheable) | cluster0/cluster1 TCM |
| 1 | 0x0C80_0000 | 0x0CAA_FFFF | normal memory (non-cacheable) | MCU SRAM lower segment |
| 2 | 0x0CAB_0000 | __HEAP_START - 64 | normal memory (cacheable, read-only) | startup section/code/const |
| 3 | __HEAP_START | __STACK_START - 64 | normal memory (non-cacheable) | between heap and stack |
| 4 | __STACK_START | __COPY_TABLE - 64 | normal memory (cacheable) | between stack and copy table |
| 5 | __COPY_TABLE | 0x0CEF_FFFF | normal memory (non-cacheable) | MCU SRAM upper segment (including log/SCMI, etc.) |
| 6 | 0x2200_0000 | 0x23FF_FFFF | device memory | MCU GIC and MCU peripheral registers |
| 7 | 0x2500_0000 | 0x7FFF_FFFF | device memory | main-domain registers (DDRSYS/CPUSYS/BPUSYS, etc.) |
| 8 | 0x8000_0000 | 0xFFFF_FFFF | normal memory (non-cacheable) | DDR space |
| 9 | 0x1800_0000 | 0x1FFF_FFFF | device memory | XSPI register space |

5. The startup code then configures the EL2 and EL1 exception interrupt vector tables, selecting and setting the EL1 exception vector table according to the Core ID;
```c
/* Init HVBAR (Hypervisor Vector Base Address Register) */
    ldr r0, =EL2_core_exceptions_table
    mcr p15, 4, r0, c12, c0, 0 /* Move to Coprocessor from ARM Register */

/* Init VBAR (Vector Base Address Register) */
    mrc p15, 0, r1, c0, c0, 5
    and r1, r1, #0x03

    cmp r1, #0
    beq set_mcu1_vbar
    cmp r1, #1
    beq set_mcu2_vbar

set_mcu1_vbar:
    ldr r0, =EL1_core_exceptions_table
    b vbar_set_done

set_mcu2_vbar:
    ldr r0, =EL1_core_exceptions_table_MCU2

vbar_set_done:
    mcr p15, 0, r0, c12, c0, 0 /* Move to Coprocessor from ARM Register */
```
6. Initialize the stack pointer in the EL2 stage, select the stack top address according to the Core ID, and set SP;
```c
    mrc p15, 0, r1, c0, c0, 5
    and r1, r1, #0x03

    cmp r1, #0
    beq init_mcu1_stack
    cmp r1, #1
    beq init_mcu2_stack

    b init_mcu1_stack

init_mcu1_stack:
    ldr r3, =__StackTop
    b stack_init_done

init_mcu2_stack:
    ldr r3, =__StackTop_MCU2
    b stack_init_done

init_default_stack:
    ldr r3, =__StackTop

stack_init_done:
    mov SP, r3
```
7. Perform system initialization operations, including GIC/FPU/DATA segment/BSS segment/CPSR, etc., switch to EL1, and jump to EL1_Reset_Handler;
```c
/* Call System Init */
    bl SystemInit
    bl init_data_bss
/* Init CPRS (Current Program Status Register) with the desired Mode (User, System, SVC, ..) */
    mrs r0, cpsr /* Move to ARM register from system coprocessor register */
    and r0, r0, #~0x0010 /* clear mode 10 - usr, 1f - system */
    orr r0, r0, #0x0010 /* Software executing in System mode executes at PL1. System mode has the same registers available as User mode, and is not entered by any exception. An operating system runs applications in User mode to restrict the use of system resources. Software executing in User mode executes at PL0. Execution in User mode is sometimes described as unprivileged execution. */
    msr cpsr, r0
/* Init ELR_hyp with stack_initialization address - init the return address when jumping from EL2 into EL1 */
    ldr r0, =EL1_Reset_Handler
    msr ELR_hyp, r0

    mrs r0, SPSR_hyp
    and r0, r0, #~0x00FF        /* r0 = r0 & FFFF FFE0. Clear SPSR_hyp bits [4:0] -> Execution state bit + Mode bits. */

    /* Software executing in System mode executes at PL1. System mode has the same registers available as User mode, and is not entered by any exception. An operating system runs applications in User mode to restrict the use of system resources. Software executing in User mode executes at PL0. Execution in User mode is sometimes described as unprivileged execution. */
    /* 10 - usr, 1f - system */
    orr r0, r0, #0x1f         /* r0 = r0 | 0x1df set to system mode with AIF mask */
    bic r0, r0, #(0x1 << 5)
    msr SPSR_hyp, r0
/* Configure the GIC CPU Interface */
   /* Disable group 0 interrupts */
   mov r0, #0x00
   mcr p15, 0, r0, c12, c12, 6 /* Write to ICC_IGRPEN0 */

   /* Enable group 1 interrupts */
   mov r0, #0x01
   mcr p15, 0, r0, c12, c12, 7 /* Write to ICC_IGRPEN1 */

   /* Set the interrupt priority mask to biggest value - 0x1F */
   /* Interrupts with all priorities are allowed. */

   mov r0, #0xF8 /* The priority bitfield is shifted with 3 bits - 0x1F becomes 0xF8 */
   mcr p15, 0, r0, c4, c6, 0 /* Write to ICC_PMR */

   /* Set the binary point for group 0 and group 1 interrupts */
   mov r0, #0
   mcr p15, 0, r0, c12, c8, 3  /* Write to ICC_BPR0 */
   mcr p15, 0, r0, c12, c12, 3 /* Write to ICC_BPR1 */

/* Exception return - will jump to address pointed by ELR_hyp (main) */
    eret /* When executed in Hyp mode, ERET loads the PC from ELR_hyp and loads the CPSR from SPSR_hyp */
```
8. Next is stack initialization; each core has its own stack region. The startup code selects the stack configuration according to the Core ID and sets stack pointers for SVC, FIQ, IRQ, ABORT, UNDEF, and SYSTEM modes respectively;
```c
EL1_Reset_Handler:
    mrc p15, 0, r0, c0, c0, 5
    and r0, r0, #0x03

    mov r12, r0
    cmp r0, #0
    beq setup_mcu1_stack
    cmp r0, #1
    beq setup_mcu2_stack

     //.....remaining omitted
```
9. Jump to main
```c
    /* Enable IRQ and FIQ interrupts for the system/user mode */
    cpsie   i               /* Unmask interrupts (IRQ)*/
    cpsie   f               /* Unmask fast interrupts (FIQ)*/

    /* Go to supervisor mode */
    /* mrs         r0, cpsr */
    /* and         r0, r0, #~0x00FF */
    /* orr         r0, r0, #0x0033 */
    /* msr         cpsr_c, r0 */

    /* Jump to the main() method */
    bl main

	/* Should never get here */
	b .
    .end
```
</DocScope>

## Debugging

- **Build output check**: After building, verify that the generated files in the `output` directory match the MCU1 image layout.
- **MPU configuration check**: Before accessing memory, verify that the memory type matches the actual chip implementation, to avoid access exceptions caused by differences between the ARM R52 background region and the chip memory map.
- **Linker script check**: If the SRAM partitioning (region 1-5) is adjusted, both the linker script and MPU configuration must be modified together to keep them consistent.

## FAQ

### Memory access exception

**Cause**: The ARM R52 background region differs from the memory map actually implemented on the chip. For example, `0x22000000` belongs to normal memory by default in the background region, but on the chip it corresponds to device register space such as MCU GIC.

**Solution**: Before access, use the MPU to make the memory type consistent with the actual chip implementation; keep region 6-9 for fixed peripheral/DDR areas consistent with the reference code.

<!-- TODO(Sx): pending collection (add item 2) -->

## Appendix: Full Linker Script

<DocScope products="RDK S100">

The following is the complete content of the S100 and S600 linker scripts; their memory region division and configurable constants have been described in the [Image layout and Linker Scripts](#image-layout-and-linker-scripts) section.

### S100: Linker/gcc/S100/link_freertos_mcu1.ld

The following is the complete content of the S100 linker script; its memory region division and configurable constants have been described in the [Image layout and Linker Scripts](#image-layout-and-linker-scripts) section.


```c
MEMORY
{
    FLASH_STARTUP(rx)       : org = 0x0CAB0000, len = 2K
    FLASH(rw)               : org = 0x0CAB0800, len = 2666K
    CAN_Reserved(rw)        : org = 0x0CD4B000, len = 64K
    LOG_SHARE_Reserved(rw)  : org = 0x0CD5B000, len = 8K
    SCMI_IPC_Reserved(rw)   : org = 0x0CD5D000, len = 12K
    FREERTOS_HEAP(rw)       : org = 0x0CD60000, len = 512K
    ATCM_Reserved(rw)       : org = 0x0A000000, len = 64K
}

/* Define output sections */
SECTIONS
{
    .EL2_core_exceptions_table :
    {
        . = ALIGN(32);
        _start = .;
        *(.EL2_core_exceptions_table)
        . = ALIGN(32);
    } > FLASH_STARTUP

    .EL2_Reset_Handler :
    {
        . = ALIGN(32);
        *(.EL2_Reset_Handler)
        . = ALIGN(32);
    } > FLASH_STARTUP

    .EL1_core_exceptions_table :
    {
		. = ALIGN(32);
        *(.EL1_core_exceptions_table)
        . = ALIGN(32);
    } > FLASH_STARTUP

    .EL1_core_exceptions_table_MCU2 :
    {
        . = ALIGN(32);
        *(.EL1_core_exceptions_table_MCU2)
        . = ALIGN(32);
    } > FLASH_STARTUP

    .text :
    {
        . = ALIGN(4);
        *(.text .text.*)          /* .text sections (code) */
        . = ALIGN(4);
    } > FLASH

    .shell :
    {
        _shell_command_start = .;
        KEEP (*(shellCommand))
        _shell_command_end = .;
    } > FLASH

    .mcal_text :
    {
        *(.mcal_text)
    } > FLASH

    .mcal_const_cfg :
    {
        *(.mcal_const_cfg)
    } > FLASH

    .mcal_const :
    {
        *(.mcal_const)
    } > FLASH

    .common_text :
    {
        *(.common_text)
        PROVIDE(__TEXT_END = .);
    } > FLASH
    /******************text end******************/

    .const :
    {
        . = ALIGN(32);
        *(.const)
        *(.rodata .rodata.*)
    } > FLASH


    .heap :
    {
        . = ALIGN(64);
        __HEAP_START = .;
        __end__ = .;
        __heap_start__ = .;
        PROVIDE(end = .);
        PROVIDE(_end = .);
        PROVIDE(__end = .);
        __HeapBase = .;
        . += HEAP_SIZE;
        __HeapLimit = .;
        __heap_limit = .;
        __heap_end__ = .;
    } > FLASH

    .u_boot_list :
    {
        . = ALIGN(4);
        *(SORT(.u_boot_list*))
        . = ALIGN(4);
     } > FLASH

    .global_data :
    {
        . = ALIGN(64);
        __DATA_RAM = .;
        __data_start__ = .;      /* Create a global symbol at data start. */
        *(.data .data.*)         /* .data sections */
        . = ALIGN(64);
        __data_end__ = .;        /* Define a global symbol at data end. */
        PROVIDE(__DATA_END = .);
        PROVIDE(__DATA_ROM = .);
    } > FLASH

    .stack (NOLOAD) :
    {
        . = ALIGN(64);
        __STACK_START = .;
        __StackLimit = .;
        __stack_start__ = .;
        . += STACK_SIZE;
        __stack_end__ = .;
        __StackTop = .;
    } > FLASH

    .stack_mcu2 (NOLOAD) :
    {
        . = ALIGN(64);
        __STACK_START_MCU2 = .;
        __StackLimit_MCU2 = .;
        __stack_start_mcu2__ = .;
        . += STACK_SIZE_MCU2;
        __stack_end_mcu2__ = .;
        __StackTop_MCU2 = .;
    } > FLASH

    .stack_exc (NOLOAD) :
    {
        . = ALIGN(64);
        __StackLimit_exc = .;
        __stack_start_exc__ = .;
        . += STACK_SIZE_EXC;
        __stack_end_exc__ = .;
        __StackTop_exc = .;
        __STACK_END = .;
    } > FLASH

    .stack_exc_mcu2 (NOLOAD) :
    {
        . = ALIGN(64);
        __StackLimit_exc_MCU2 = .;
        __stack_start_exc_mcu2__ = .;
        . += STACK_SIZE_EXC_MCU2;
        __stack_end_exc_mcu2__ = .;
        __StackTop_exc_MCU2 = .;
        __STACK_END_MCU2 = .;
    } > FLASH

    .init_table :
    {
      . = ALIGN(64);
      __COPY_TABLE = .;
      KEEP(*(.init_table))
    } > FLASH

    .zero_table :
    {
      . = ALIGN(64);
      __ZERO_TABLE = .;
      KEEP(*(.zero_table))
    } > FLASH

    .interrupts :
    {
        __VECTOR_TABLE = .;
        __interrupts_start__ = .;
        . = ALIGN(4);
        KEEP(*(.isr_vector))     /* Startup code */
        __interrupts_end__ = .;
        . = ALIGN(4);
    } > FLASH

  __VECTOR_RAM = __VECTOR_TABLE;
  __RAM_VECTOR_TABLE_SIZE = 0x0;
  __VECTOR_TABLE_COPY_END = __VECTOR_TABLE + __RAM_VECTOR_TABLE_SIZE;


    .interrupt_drv_shared_memory :
    {
      *(.interrupt_drv_shared_memory)
    } > FLASH

    .handlers :
    {
        . = ALIGN(32);
      *(.handlers)
    } > FLASH

    .mcal_data :
    {
        *(.mcal_data)
    } > FLASH

    .mcal_shared_data :
    {
        *(.mcal_shared_data)
    } > FLASH

    .bss (NOLOAD) :
    {
        . = ALIGN(64);
        __BSS_START = .;
        __bss_start__ = .;
        *(.bss .bss.*)
    } > FLASH

    .mcal_bss (NOLOAD) :
    {
        . = ALIGN(64);
        *(.mcal_bss)
    } > FLASH

    .mcal_shared_bss (NOLOAD) :
    {
        . = ALIGN(64);
        *(.mcal_shared_bss)
        __DATA_RAM_END = .;
        __m_ram_init_end = .;
        __bss_end__ = .;
        __BSS_END = .;
    } > FLASH

    .ipc_mdma :
    {
        *(.ipc_mdma)
    } > FLASH

    .ucheap_section (NOLOAD) :
    {
        . = ALIGN(64);
        KEEP(*(.ucheap_section))
        . = ALIGN(64);
    } > FREERTOS_HEAP

    .log (NOLOAD) :
    {
        *(.log)
    } > LOG_SHARE_Reserved

    .tcm_code :
    {
        KEEP(*(.tcm_code))
        KEEP(*(.tcm_data))
    } > ATCM_Reserved

    /*-------- LABELS USED IN CODE -------------------------------*/
    SRAM_START_ADDR         = ORIGIN(FLASH_STARTUP);
    FLASH_STARTUP_LEN       = LENGTH(FLASH_STARTUP);
    FLASH_SEC_ADDR          = ORIGIN(FLASH);
    MCU_LOG_START_ADDR      = ORIGIN(LOG_SHARE_Reserved);
    MCU_LOG_SIZE            = LENGTH(LOG_SHARE_Reserved);
    __SCMI_IPC_START_ADDR   = ORIGIN(SCMI_IPC_Reserved);
    __SCMI_IPC_SIZE         = LENGTH(SCMI_IPC_Reserved);
    NON_SECURE_START_ADDR   = ORIGIN(LOG_SHARE_Reserved);
    CAN_START_ADDR          = ORIGIN(CAN_Reserved);
    ATCM_START_ADDR         = ORIGIN(ATCM_Reserved);
    ATCM_SIZE               = LENGTH(ATCM_Reserved);
    OS_HEAP_START_ADDR      = ORIGIN(FREERTOS_HEAP);
    OS_HEAP_SIZE            = LENGTH(FREERTOS_HEAP);

    PROVIDE(SRAM_SIZE = 0x34FFFF);
    PROVIDE(MCU0_LOG_START_ADDR = 0x0CAAB000); /* Base addr from MCU0 link region "LOG_SHARE_Reserved" */
    PROVIDE(MCU_STATE_START_ADDR = 0x0C800800);/* Base addr from MCU0 link region "MCU_STATE_Reserved" */
}
```
</DocScope>

<DocScope products="RDK S600">

The following is the complete content of the S600 linker script; its memory region division and configurable constants have been described in the [Image layout and Linker Scripts](#image-layout-and-linker-scripts) section.

### S600: Linker/gcc/S600/link_freertos_mcu1.ld

```c
MEMORY
{
    FLASH_STARTUP(rx)       : org = 0x0CAB0000, len = 2K
    FLASH(rw)               : org = 0x0CAB0800, len = 2666K
    CAN_Reserved(rw)        : org = 0x0CD4B000, len = 64K
    LOG_SHARE_Reserved(rw)  : org = 0x0CD5B000, len = 8K
    SCMI_IPC_Reserved(rw)   : org = 0x0CD5D000, len = 12K
    FREERTOS_HEAP(rw)       : org = 0x0CE00000, len = 512K
    ATCM_Reserved(rw)       : org = 0x0A000000, len = 64K
}

/* Define output sections */
SECTIONS
{
    .EL2_core_exceptions_table :
    {
        . = ALIGN(32);
        _start = .;
        *(.EL2_core_exceptions_table)
        . = ALIGN(32);
    } > FLASH_STARTUP

    .EL2_Reset_Handler :
    {
        . = ALIGN(32);
        *(.EL2_Reset_Handler)
        . = ALIGN(32);
    } > FLASH_STARTUP

    .EL1_core_exceptions_table :
    {
		. = ALIGN(32);
        *(.EL1_core_exceptions_table)
        . = ALIGN(32);
    } > FLASH_STARTUP

    .EL1_core_exceptions_table_MCU2 :
    {
        . = ALIGN(32);
        *(.EL1_core_exceptions_table_MCU2)
        . = ALIGN(32);
    } > FLASH_STARTUP

    .text :
    {
        . = ALIGN(4);
        *(.text .text.*)          /* .text sections (code) */
        . = ALIGN(4);
    } > FLASH

    .shell :
    {
        _shell_command_start = .;
        KEEP (*(shellCommand))
        _shell_command_end = .;
    } > FLASH

    .mcal_text :
    {
        *(.mcal_text)
    } > FLASH

    .mcal_const_cfg :
    {
        *(.mcal_const_cfg)
    } > FLASH

    .mcal_const :
    {
        *(.mcal_const)
    } > FLASH

    .common_text :
    {
        *(.common_text)
        PROVIDE(__TEXT_END = .);
    } > FLASH
    /******************text end******************/

    .const :
    {
        . = ALIGN(32);
        *(.const)
        *(.rodata .rodata.*)
    } > FLASH


    .heap :
    {
        . = ALIGN(64);
        __HEAP_START = .;
        __end__ = .;
        __heap_start__ = .;
        PROVIDE(end = .);
        PROVIDE(_end = .);
        PROVIDE(__end = .);
        __HeapBase = .;
        . += HEAP_SIZE;
        __HeapLimit = .;
        __heap_limit = .;
        __heap_end__ = .;
    } > FLASH

    .u_boot_list :
    {
        . = ALIGN(4);
        *(SORT(.u_boot_list*))
        . = ALIGN(4);
     } > FLASH

    .global_data :
    {
        . = ALIGN(64);
        __DATA_RAM = .;
        __data_start__ = .;      /* Create a global symbol at data start. */
        *(.data .data.*)         /* .data sections */
        . = ALIGN(64);
        __data_end__ = .;        /* Define a global symbol at data end. */
        PROVIDE(__DATA_END = .);
        PROVIDE(__DATA_ROM = .);
    } > FLASH

    .stack (NOLOAD) :
    {
        . = ALIGN(64);
        __STACK_START = .;
        __StackLimit = .;
        __stack_start__ = .;
        . += STACK_SIZE;
        __stack_end__ = .;
        __StackTop = .;
    } > FLASH

    .stack_mcu2 (NOLOAD) :
    {
        . = ALIGN(64);
        __STACK_START_MCU2 = .;
        __StackLimit_MCU2 = .;
        __stack_start_mcu2__ = .;
        . += STACK_SIZE_MCU2;
        __stack_end_mcu2__ = .;
        __StackTop_MCU2 = .;
    } > FLASH

    .stack_exc (NOLOAD) :
    {
        . = ALIGN(64);
        __StackLimit_exc = .;
        __stack_start_exc__ = .;
        . += STACK_SIZE_EXC;
        __stack_end_exc__ = .;
        __StackTop_exc = .;
        __STACK_END = .;
    } > FLASH

    .stack_exc_mcu2 (NOLOAD) :
    {
        . = ALIGN(64);
        __StackLimit_exc_MCU2 = .;
        __stack_start_exc_mcu2__ = .;
        . += STACK_SIZE_EXC_MCU2;
        __stack_end_exc_mcu2__ = .;
        __StackTop_exc_MCU2 = .;
        __STACK_END_MCU2 = .;
    } > FLASH

    .init_table :
    {
      . = ALIGN(64);
      __COPY_TABLE = .;
      KEEP(*(.init_table))
    } > FLASH

    .zero_table :
    {
      . = ALIGN(64);
      __ZERO_TABLE = .;
      KEEP(*(.zero_table))
    } > FLASH

    .interrupts :
    {
        __VECTOR_TABLE = .;
        __interrupts_start__ = .;
        . = ALIGN(4);
        KEEP(*(.isr_vector))     /* Startup code */
        __interrupts_end__ = .;
        . = ALIGN(4);
    } > FLASH

  __VECTOR_RAM = __VECTOR_TABLE;
  __RAM_VECTOR_TABLE_SIZE = 0x0;
  __VECTOR_TABLE_COPY_END = __VECTOR_TABLE + __RAM_VECTOR_TABLE_SIZE;


    .interrupt_drv_shared_memory :
    {
      *(.interrupt_drv_shared_memory)
    } > FLASH

    .handlers :
    {
        . = ALIGN(32);
      *(.handlers)
    } > FLASH

    .mcal_data :
    {
        *(.mcal_data)
    } > FLASH

    .mcal_shared_data :
    {
        *(.mcal_shared_data)
    } > FLASH

    .bss (NOLOAD) :
    {
        . = ALIGN(64);
        __BSS_START = .;
        __bss_start__ = .;
        *(.bss .bss.*)
    } > FLASH

    .mcal_bss (NOLOAD) :
    {
        . = ALIGN(64);
        *(.mcal_bss)
    } > FLASH

    .mcal_shared_bss (NOLOAD) :
    {
        . = ALIGN(64);
        *(.mcal_shared_bss)
        __DATA_RAM_END = .;
        __m_ram_init_end = .;
        __bss_end__ = .;
        __BSS_END = .;
    } > FLASH

    .ipc_mdma :
    {
        *(.ipc_mdma)
    } > FLASH

    .ucheap_section (NOLOAD) :
    {
        . = ALIGN(64);
        KEEP(*(.ucheap_section))
        . = ALIGN(64);
    } > FREERTOS_HEAP

    .log (NOLOAD) :
    {
        *(.log)
    } > LOG_SHARE_Reserved

    .tcm_code :
    {
        KEEP(*(.tcm_code))
        KEEP(*(.tcm_data))
    } > ATCM_Reserved

    /*-------- LABELS USED IN CODE -------------------------------*/
    SRAM_START_ADDR         = ORIGIN(FLASH_STARTUP);
    FLASH_STARTUP_LEN       = LENGTH(FLASH_STARTUP);
    FLASH_SEC_ADDR          = ORIGIN(FLASH);
    MCU_LOG_START_ADDR      = ORIGIN(LOG_SHARE_Reserved);
    MCU_LOG_SIZE            = LENGTH(LOG_SHARE_Reserved);
    __SCMI_IPC_START_ADDR   = ORIGIN(SCMI_IPC_Reserved);
    __SCMI_IPC_SIZE         = LENGTH(SCMI_IPC_Reserved);
    NON_SECURE_START_ADDR   = ORIGIN(LOG_SHARE_Reserved);
    CAN_START_ADDR          = ORIGIN(CAN_Reserved);
    ATCM_START_ADDR         = ORIGIN(ATCM_Reserved);
    ATCM_SIZE               = LENGTH(ATCM_Reserved);
    OS_HEAP_START_ADDR      = ORIGIN(FREERTOS_HEAP);
    OS_HEAP_SIZE            = LENGTH(FREERTOS_HEAP);

    PROVIDE(SRAM_SIZE = 0x34FFFF);
    PROVIDE(MCU0_LOG_START_ADDR = 0x0CAAB000);
    PROVIDE(MCU_STATE_START_ADDR = 0x0C800800);
}
```
</DocScope>
