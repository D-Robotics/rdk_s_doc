---
sidebar_position: 12
title: "IPC Module Introduction"
description: "IPC Module Introduction"
---

# IPC Module Introduction

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

The IPC (Inter-Processor Communication) module is used for communication between multiple cores and supports communication between homogeneous and heterogeneous cores. In software, it manages shared memory based on a buffer-ring; in hardware, it implements inter-core interrupts based on MailBox. IPCF features multiple channels, large data transmission, and applicability to multiple platforms. RPMSG is based on an open-source protocol framework and supports inter-core communication between Acore and VDSP.

- **Scope**: Describes the hardware and software composition of IPC/IPCF, how instances and channels are allocated, how to configure the device tree, how to use user-space applications (C++/Python) and configuration files, as well as the transmission process and debugging methods.
- **Intended audience**: Driver/application developers who need to perform inter-core communication between Acore and MCU, and advanced customization developers who need to adjust IPC instances, channel counts, and buffer sizes.
- **Prerequisites**: RDK OS has been flashed and you can log in to the board (via SSH or the debug serial port); when data needs to be exchanged with the MCU, MCU1 should already be started (see [MCU1 Startup](../11_mcu_development/01_basic_information.md#start_mcu1)); you understand the basic concepts of shared memory, ring buffer, and interrupts.
- **Relationship with other modules**: IPCF is the inter-core communication foundation for services such as CANHAL, time synchronization, and OTA. Instance numbers on the Acore side are jointly allocated among services such as CANHAL, PNC, VDSP, and BPU; for the corresponding MCU-side description, see [IPC Usage Guide (MCU Side)](../11_mcu_development/08_mcu_ipc.md).

**Scope note**: This page focuses on IPCF/IPCFHAL; RPMSG is another inter-core communication mechanism between Acore and VDSP and is only briefly described in this document.

## IPCF Software and Hardware Component Diagram

For inter-core communication between Acore and MCU, IPCFHAL is mainly used on the Acore side, and IPCF is used on the MCU side. IPCFHAL wraps an interface layer based on IPCF for data transfer between user space and kernel space.


<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/linux-ipc.jpg" alt="IPCF software and hardware component diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


## Typical IPC Usage Scenarios

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/imageipcscen.png" alt="Typical IPC usage scenarios" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


Typical IPC application scenarios include the OTA module, planning and control, CANHAL, etc.


## IPC Instance Allocation Scheme

<DocScope products="RDK S100">
The IPC Acore-side instance number range is [0-34], used for Acore-MCU communication instances [0-14], Acore-VDSP communication instances [22-24], and Acore-BPU communication instances [32-34], with the remaining instances used for other private purposes. Instances [0-8] can be used for Acore-MCU communication. Instances 4 and 7 are idle and available for customers to apply for; instance 5 is occupied by the onboard RTC (YSN8130), and instance 6 is reserved for internal testing. If users do not need services such as CANHAL and planning and control, they can modify the configuration files themselves. For IPC communication between Acore and MCU on S100, see the IPC usage section in the [MCU IPC User Guide](../11_mcu_development/08_mcu_ipc.md).
</DocScope>
<DocScope products="RDK S600">
The IPC Acore-side instance number range is [0-63], used for Acore-MCU communication instances [0-15] and [50-53], Acore-VDSP communication instances [22-24] and [42-44], and Acore-BPU communication instances [32-39], with the remaining instances used for other private purposes. Customers can use instances [0-15] for Acore-MCU communication; the remaining instances are for internal use.

The IPC VDSP-side instance number range is [0-6], used for VDSP-Acore communication instances [0-2] (VDSP0 corresponds to Acore instances [22-24], and VDSP1 corresponds to Acore instances [42-44]), with the remaining instances used for private purposes.
</DocScope>

### Method for Configuring Instances on the Acore Side

<DocScope products="RDK S100">
Instances on the Acore side can be configured through the device tree file. The configuration paths are:

```text
source/hobot-drivers/kernel-dts/drobot-s100-ipc.dtsi
source/hobot-drivers/kernel-dts/include/drobot_s100_ipc.h
```


The device tree configuration information is as follows (for reference only):

```dts
ipcfhal_cfg: ipcfhal_cfg {
    status = "okay";                     /* Node status, no change needed */
    compatible = "hobot,hobot-ipcfhal";  /* Node property, do not modify */

    /****************instance--num_chans--num_bufs--buf_size****************/
    ipc-ins = <&ipc_instance0    8   8   0x2000>,  /* Acore&MCU, Used by CANHAL */
              <&ipc_instance1    8   8   0x1000>,  /* Acore&MCU, Used by PNC */
              <&ipc_instance2    2   8   0x800>,   /* Acore&MCU, Used by testcase */
              <&ipc_instance3    8   8   0x1000>,  /* Acore&MCU, Used by testcase */
              <&ipc_instance4    8   8   0x1000>,  /* Acore&MCU, Not used, available for user allocation */
              <&ipc_instance6    8   8   0x1000>,  /* Acore&MCU, Used by testcase */
              <&ipc_instance7    8   8   0x1000>,  /* Acore&MCU, Not used, available for user allocation */
              <&ipc_instance8    8   8   0x1000>,  /* Acore&MCU, Used by Mcu1PowerOn */
              <&ipc_instance9    2   5   0x400>,   /* Acore&MCU, Used by DiagTROS */
              <&ipc_instance10   1   5   0x200>,   /* Acore&MCU, Used by TimeSync */
              <&ipc_instance22   8   8   0x1000>,  /* Acore&VDSP0, not yet available to customers */
              <&ipc_instance23   8   8   0x1000>,  /* Acore&VDSP0, not yet available to customers */
              <&ipc_instance24   8   8   0x1000>;  /* Acore&VDSP0, not yet available to customers */
};

```

</DocScope>
<DocScope products="RDK S600">
Instances on the Acore side can be configured through the device tree file. The configuration paths are:

```text
source/hobot-drivers/kernel-dts/drobot-s600-ipc.dtsi
source/hobot-drivers/kernel-dts/include/drobot_s600_ipc.h
```


The device tree configuration information is as follows (for reference only):

```dts
ipcfhal_cfg: ipcfhal_cfg {
    status = "okay";                     /* Node status, no change needed */
    compatible = "hobot,hobot-ipcfhal";  /* Node property, do not modify */

    /****************instance--num_chans--num_bufs--buf_size****************/
    ipc-ins = <&ipc_instance0    8   8   0x2000>,  /* Acore&MCU, Used by CANHAL */
              <&ipc_instance1    8   8   0x1000>,  /* Acore&MCU, Used by PNC */
              <&ipc_instance2    2   8   0x800>,   /* Acore&MCU, Used by testcase */
              <&ipc_instance3    8   8   0x1000>,  /* Acore&MCU, Used by testcase */
              <&ipc_instance4    8   8   0x1000>,  /* Acore&MCU, Not used, available for user allocation */
            //<&ipc_instance5    8   8   0x1000>,  /* Used by RTC-YSN8130, currently disabled */
              <&ipc_instance6    8   8   0x1000>,  /* Acore&MCU, Not used, available for user allocation */
              <&ipc_instance7    8   8   0x1000>,  /* Acore&MCU, Not used, available for user allocation */
              <&ipc_instance8    8   8   0x1000>,  /* Acore&MCU, Not used, available for user allocation */
            //<&ipc_instance9    2   5   0x400>,   /* Currently disabled */
              <&ipc_instance10   1   5   0x200>,   /* Acore&MCU, Not used, available for user allocation */
            //<&ipc_instance11   8   8   0x1000>,  /* Currently disabled */
            //<&ipc_instance12   8   8   0x1000>,  /* Currently disabled */
            //<&ipc_instance13   8   8   0x1000>,  /* Currently disabled */
            //<&ipc_instance14   8   8   0x1000>,  /* Currently disabled */
            //<&ipc_instance15   8   8   0x1000>,  /* Currently disabled */
              <&ipc_instance22   8   8   0x1000>,  /* Acore&VDSP0, not yet available to customers */
              <&ipc_instance23   8   8   0x1000>,  /* Acore&VDSP0, not yet available to customers */
              <&ipc_instance24   8   8   0x1000>,  /* Acore&VDSP0, not yet available to customers */
              <&ipc_instance42   8   8   0x1000>,  /* Acore&VDSP1, not yet available to customers */
              <&ipc_instance43   8   8   0x1000>,  /* Acore&VDSP1, not yet available to customers */
              <&ipc_instance44   8   8   0x1000>;  /* Acore&VDSP1, not yet available to customers */
};

```

</DocScope>

### Device Tree Configuration Description

<DocScope products="RDK S100">
The device tree ipcfhal_cfg node configures the properties of some instances by default:
- The first column in the property indicates the instance number, which must be unique and within the valid range.
- The second column in the property indicates the number of channels allocated to this instance. Users can configure it themselves, with a maximum of 32.
- The third column in the property indicates the number of buffer bufs per channel. Users can configure it themselves, with a maximum of 1024, but it is limited by the control space size. The fourth column in the property indicates the buffer buf size in Bytes. Users can configure it themselves; number of channels \* number of buffer bufs \* buf size must be less than or equal to 0.5MB (currently each instance is pre-allocated 1MB of data space, which will not be expanded for now).

The device tree node for a single instance is as follows:

```dts
#Not used, User can apply for it
ipc_instance3: ipc_instance3 {
        status = "okay"; #Node status, no change needed
        compatible = "hobot,hobot-ipc"; #Node property, do not modify
        mbox-names = "mbox-chan"; #Mailbox name property, do not modify
        mboxes = <&mailbox0 3 19 3>; /* Mailbox communication direction <&mailbox channel index local mailbox ID peer mailbox ID>, generally no change needed */
        instance = <3>; #Instance ID, no change needed
        data_local_addr = /bits/ 64 <IPC_INS3_DATA_LOCAL>; #Acore data segment; modify for instances 5 and 6 only, other instances need no change
        data_remote_addr = /bits/ 64 <IPC_INS3_DATA_REMOTE>; #MCU data segment; modify for instances 5 and 6 only, other instances need no change
        data_size = <IPC_SINGLE_DATA_SIZE>; #Data segment size, do not modify, in Bytes
        ctrl_local_addr = /bits/ 64 <IPC_INS3_CTRL_LOCAL>; #Acore control segment; modify for instances 5 and 6 only, other instances need no change
        ctrl_remote_addr = /bits/ 64 <IPC_INS3_CTRL_REMOTE>; #MCU control segment; modify for instances 5 and 6 only, other instances need no change
        ctrl_size = <IPC_SINGLE_CTRL_SIZE>; #Data segment size, do not modify, in Bytes
};

```

Instance 5 is occupied by the onboard RTC (YSN8130), and instance 6 is used for internal testing; customers who need to extend instances should use instances 4/7


**Device Tree Configuration Precautions:**

- Data segments for instances 3-8 are pre-allocated 1MB of space by default, with 0.5MB used on the Acore side and 0.5MB used on the MCU side, so number of channels \* number of buffer bufs \* buf size must be less than or equal to 0.5MB.
- Control segments for instances 3-8 are pre-allocated 5KB of space by default, with 2.5KB used on the Acore side and 2.5KB used on the MCU side, storing control information and status information of the ring buf, so (number of buffer bufs + 2) \* 16 \* number of channels + 8 must be less than or equal to 2.5KB.
- Instances 5-6 are used for D-Robotics internal testing. Users can modify the device tree nodes according to the configuration above.
- The number of channels per instance must be less than or equal to 32, and the number of buffer bufs must be less than or equal to 1024, while also satisfying the inequalities in the first two points.
- Using different channels of the same instance or different instances for multiple services has little impact on transmission; the main considerations are whether buf_size/buf_num is appropriate and whether service development and maintenance is convenient.
- The underlying Mailbox interrupt allocation cannot be modified.
- The number of channels, number of buffer bufs, and their sizes must be consistent between Acore and MCU, and the local and remote addresses of the data segment and control segment must be opposite.
- The first address of the instance's control segment stores the initialization status of the instance, which can be used to determine whether the instance is initialized; by default, Acore completes initialization when starting the kernel.
- If users need to allocate data segments and address segments themselves, they need to modify the Acore device tree file, the U-Boot device tree file, and the MCU configuration file.
- In the same channel, sending (push) and receiving (pop) use independent ring buffers and interrupt mechanisms, so send and receive operations are independent and do not affect each other.
</DocScope>
<DocScope products="RDK S600">
The device tree ipcfhal_cfg node configures the properties of some instances by default:
- The first column in the property indicates the instance number, which must be unique and within the valid range.
- The second column in the property indicates the number of channels allocated to this instance. Users can configure it themselves, with a maximum of 32.
- The third column in the property indicates the number of buffer bufs per channel. Users can configure it themselves, with a maximum of 1024, but it is limited by the control space size. The fourth column in the property indicates the buffer buf size in Bytes. Users can configure it themselves; number of channels \* number of buffer bufs \* buf size must be less than or equal to 0.5MB (currently each instance is pre-allocated 1MB of data space, which will not be expanded for now).

The device tree node for a single instance is as follows:

```dts
#Not used, User can apply for it
ipc_instance3: ipc_instance3 {
        status = "okay"; #Node status, no change needed
        compatible = "hobot,hobot-ipc"; #Node property, do not modify
        mbox-names = "mbox-chan"; /* Mailbox name property, do not modify */
        mboxes = <&mcu_mailbox0 3 15 3>; /* Mailbox communication direction <&mailbox channel index local mailbox ID peer mailbox ID> */
        instance = <3>; #Instance ID, no change needed
        data_local_addr = /bits/ 64 <IPC_INS3_DATA_LOCAL>; #Acore data segment
        data_remote_addr = /bits/ 64 <IPC_INS3_DATA_REMOTE>; #MCU data segment
        data_size = <IPC_SINGLE_DATA_SIZE>; #Data segment size, do not modify, in Bytes
        ctrl_local_addr = /bits/ 64 <IPC_INS3_CTRL_LOCAL>; #Acore control segment
        ctrl_remote_addr = /bits/ 64 <IPC_INS3_CTRL_REMOTE>; #MCU control segment
        ctrl_size = <IPC_SINGLE_CTRL_SIZE>; #Data segment size, do not modify, in Bytes
};
```

**Device Tree Configuration Precautions:**

- Data segments for instances 0-15 are pre-allocated 1MB of space by default, with 0.5MB used on the Acore side and 0.5MB used on the MCU side, so number of channels \* number of buffer bufs \* buf size must be less than or equal to 0.5MB.
- Control segments for instances 0-15 are pre-allocated 8KB of space by default, with 4KB used on the Acore side and 4KB used on the MCU side, storing control information and status information of the ring buf, so (number of buffer bufs + 2) \* 16 \* number of channels + 8 must be less than or equal to 4KB.
- The number of channels per instance must be less than or equal to 32, and the number of buffer bufs must be less than or equal to 1024, while also satisfying the inequalities in the first two points.
- Using different channels of the same instance or different instances for multiple services has little impact on transmission; the main considerations are whether buf_size/buf_num is appropriate and whether service development and maintenance is convenient.
- The underlying Mailbox interrupt allocation cannot be modified.
- The number of channels, number of buffer bufs, and their sizes must be consistent between Acore and MCU, and the local and remote addresses of the data segment and control segment must be opposite.
- The first address of the instance's control segment stores the initialization status of the instance, which can be used to determine whether the instance is initialized; by default, Acore completes initialization when starting the kernel.
- If users need to allocate data segments and address segments themselves, they need to modify the Acore device tree file, the U-Boot device tree file, and the MCU configuration file.
</DocScope>

## User-Space IPC Application and Configuration File Usage

The IPC Sample implements IPC send/receive communication between Acore and MCU, demonstrating an example of using IPC with multiple instances, multiple channels, and multiple threads.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/sampleframeware.png" alt="IPC send/receive communication between Acore and MCU" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

In the Sample software architecture diagram, Acore uses the libipcfhal interface for data transmission and reception, based on the ipcf driver at the lower level, and MCU directly uses the ipcf interface for transmission and reception. Since the Acore side has multiple sets of IPC interfaces, for ease of distinction they are described as IPCFHAL, RPMSG, and IPCF respectively; the MCU side has only one set of IPC interfaces, so IPCF is uniformly described as IPC in the MCU-side documentation.

### Hardware Data Flow Description

The shared memory data flow and interrupt signal flow of the Sample


<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/sampledataflow.png" alt="Shared memory data flow and interrupt signal flow" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

In the Sample, Acore and MCU transmit data through shared memory and notify each other through mailbox interrupts.

### Acore-Side Sample Code Location and Directory Structure

**Code Path**:
```bash
# Source code path (under the SDK source root directory)
${SDK}/source/hobot-io-samples/debian/app/ipcbox_sample     # ipc C++ Sample
${SDK}/source/hobot-io-samples/debian/app/pyhbipchal_sample # ipc python Sample
${SDK}/source/hobot-io/pyhbipchal                           # ipc C++ library converted to Python library source code

# Board-side runtime path (the sample is packaged with the firmware, works on both S100/S600, and can be compiled directly on the board)
/app/ipcbox_sample
/app/pyhbipchal_sample
```

**Directory Structure**:

```bash
root@ubuntu:/app/ipcbox_sample# tree .
.
├── ipcbox_runcmd # Sample for running MCU-side cmd commands
│   ├── Makefile # Sample build framework
│   ├── ipcbox_runcmd.cpp # Sample code
│   └── ipcfhal_sample_config.json # Sample configuration file
└── ipcbox_uart # ipc transparent UART Sample
    ├── Makefile # Sample build framework
    ├── ipcbox_uart.cpp # Sample code
    └── ipcfhal_sample_config.json # Sample configuration file

```

### IPC Real-Time Performance Optimization Settings
If you need to improve the real-time performance of IPC communication in specific scenarios, you can follow the steps below. Take `ipc_instance5` as an example.
1. First, find the interrupt number and interrupt thread PID corresponding to ipc_instance5
```shell
# Interrupt number lookup:
root@ubuntu:~# cat /proc/interrupts | grep "mailbox"
 14:          0          0          0          0          0          0     GICv3 293 Level     29f00000.mailbox0
 15:          0          0          0          0          0          0     GICv3 294 Level     29f00000.mailbox0
 16:          0          0          0          0          0          0     GICv3 295 Level     29f00000.mailbox0
 17:          0          0          0          0          0          0     GICv3 296 Level     29f00000.mailbox0
 18:          0          0          0          0          0          0     GICv3 297 Level     29f00000.mailbox0
 19:          0          0          0          0          0          0     GICv3 298 Level     29f00000.mailbox0
 20:          0          0          0          0          0          0     GICv3 299 Level     29f00000.mailbox0
 21:          0          0          0          0          0          0     GICv3 300 Level     29f00000.mailbox0
 22:          0          0          0          0          0          0     GICv3 301 Level     29f00000.mailbox0
 23:          0          0          0          0          0          0     GICv3 302 Level     29f00000.mailbox0
 24:          0          0          0          0          0          0     GICv3 303 Level     29f00000.mailbox0
 25:          1          0          1          0          1          1     GICv3 304 Level     29f00000.mailbox0
 26:          0          0          0          0          0          0     GICv3 305 Level     29f00000.mailbox0
 27:          0          0          0          0          0          0     GICv3 306 Level     29f00000.mailbox0
 28:          0          0          0          0          0          0     GICv3 307 Level     29f00000.mailbox0
 29:          0          0          0          0          0          0     GICv3 280 Level     29f01000.mailbox1
 30:          0          0          0          0          0          0     GICv3 281 Level     29f01000.mailbox1
 31:          0          0          0          0          0          0     GICv3 282 Level     29f01000.mailbox1
 32:          0          0          0          0          0          0     GICv3 283 Level     29f01000.mailbox1
 33:          0          0          0          0          0          0     GICv3 284 Level     29f01000.mailbox1
 34:          0          0          0          0          0          0     GICv3 285 Level     29f01000.mailbox1
 35:          0          0          0          0          0          0     GICv3 286 Level     29f01000.mailbox1
 36:          0          0          0          0          0          0     GICv3 287 Level     29f01000.mailbox1
 37:          0          0          0          0          0          0     GICv3 288 Level     29f01000.mailbox1
 38:          0          0          0          0          0          0     GICv3 289 Level     29f01000.mailbox1
 39:          0          0          0          0          0          0     GICv3 290 Level     29f01000.mailbox1
 40:          0          0          0          0          0          0     GICv3 291 Level     29f01000.mailbox1
 41:          0          0          0          0          0          0     GICv3 292 Level     29f01000.mailbox1
 42:          0          0          0          0          0          0     GICv3  50 Level     28109000.mailbox2
 43:          0          0          0          0          0          0     GICv3  52 Level     2810d000.mailbox3
 44:          0          0          0          0          0          0     GICv3  54 Level     28105000.mailbox4
# Interrupt thread PID lookup
root@ubuntu:~# ps aux | grep "mailbox"
root          70  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/14-29f00000.mailbox0]
root          71  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/15-29f00000.mailbox0]
root          72  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/16-29f00000.mailbox0]
root          73  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/17-29f00000.mailbox0]
root          74  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/18-29f00000.mailbox0]
root          75  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/19-29f00000.mailbox0]
root          76  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/20-29f00000.mailbox0]
root          77  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/21-29f00000.mailbox0]
root          78  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/22-29f00000.mailbox0]
root          79  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/23-29f00000.mailbox0]
root          80  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/24-29f00000.mailbox0]
root          81  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/25-29f00000.mailbox0]
root          82  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/26-29f00000.mailbox0]
root          83  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/27-29f00000.mailbox0]
root          84  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/28-29f00000.mailbox0]
root          85  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/29-29f01000.mailbox1]
root          86  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/30-29f01000.mailbox1]
root          87  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/31-29f01000.mailbox1]
root          88  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/32-29f01000.mailbox1]
root          89  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/33-29f01000.mailbox1]
root          90  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/34-29f01000.mailbox1]
root          91  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/35-29f01000.mailbox1]
root          92  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/36-29f01000.mailbox1]
root          93  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/37-29f01000.mailbox1]
root          94  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/38-29f01000.mailbox1]
root          95  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/39-29f01000.mailbox1]
root          96  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/40-29f01000.mailbox1]
root          97  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/41-29f01000.mailbox1]
root          98  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/42-28109000.mailbox2]
root          99  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/43-2810d000.mailbox3]
root         100  0.0  0.0      0     0 ?        S    22:17   0:00 [irq/44-28105000.mailbox4]
# Interrupt number = Linux virq base of the mailbox + channel index in mboxes (the first number):
#   S100: ipc_instance5 has mboxes = <&mailbox0 5 21 5>, channel index 5;
#         29f00000.mailbox0 has virq 14~28, so the interrupt number is 14 + 5 = 19 and the interrupt thread pid is 75.
#   S600: ipc_instance5 has mboxes = <&mcu_mailbox0 5 17 5>, channel index 5;
#         32f00000.mcu_mailbox0 has virq 25~40, so the interrupt number is 25 + 5 = 30 (ipc_instance7 is 25 + 7 = 32).
# virq is dynamically allocated during kernel boot; refer to the actual output of `cat /proc/interrupts | grep mailbox`.
```

2. Bind the interrupt to a CPU core to reduce migration overhead
```shell
# Bind IRQ 19 to CPU2:
root@ubuntu:/# echo 4 > /proc/irq/19/smp_affinity
```

3. Bind the interrupt thread to a CPU core to reduce migration overhead
```shell
# Bind PID 75 to CPU2:
root@ubuntu:/# taskset -p 0x04 75
pid 75's current affinity mask: 3f
pid 75's new affinity mask: 4
```

4. Set the interrupt thread priority to prevent interruption by high-priority tasks
```shell
# Raise the priority of PID 75 to 99
root@ubuntu:/# chrt -f -p 99 75
root@ubuntu:/# chrt -p 75
pid 75's current scheduling policy: SCHED_FIFO
pid 75's current scheduling priority: 99
```

5. Isolate the interrupt CPU to ensure the corresponding CPU is dedicated to real-time tasks
```shell
# Isolate CPU2; this needs to be configured in U-Boot mode
Hobot$ printenv bootargs
bootargs=earlycon=uart8250,mmio32,0x394B0000 no_console_suspend root=/dev/ram0 rdinit=/init  rootwait net.ifnames=0
Hobot$ setenv bootargs "${bootargs} isolcpus=2 nohz_full=2 rcu_nocbs=2"
Hobot$ saveenv
Saving Environment to MMC... Writing to MMC(0)... OK
Hobot$ reset
# Check whether it takes effect after system boot
root@ubuntu:/# cat /sys/devices/system/cpu/isolated
2
```

6. Set the RT kernel scheduler state to prevent RT tasks from being forcefully yielded
```shell
root@ubuntu:/# echo -1 > /proc/sys/kernel/sched_rt_runtime_us
```
:::warning Caution
This setting allows all RT tasks to occupy the CPU without limit, thereby improving the system's real-time performance, but it may also cause normal tasks to be unable to obtain scheduling opportunities and be starved. Therefore, use -1 with caution. For debugging RT thread scheduling, refer to the [kernel official documentation](https://kernel.org/doc/html/v6.1/scheduler/sched-rt-group.html).
:::

### API Flow Description

API Sample operation flow between Acore and MCU (IRQ mode)
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/sampleirqapi.png" alt="API Sample operation flow between Acore and MCU (IRQ mode)" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

API Sample operation flow between Acore and MCU (POLL mode)
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/samplepollapi.png" alt="API Sample operation flow between Acore and MCU (POLL mode)" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Path Configuration

You can increase the number of channels `config_num` in the JSON file and add channel information. This Sample does not support adding channels; if you need to add channels, you must modify the configuration files on both the Acore and MCU sides.

The factory configuration file is **single-channel** (`config_num` is 1, with only `config_0`) and contains no comments. The field descriptions and a multi-channel example are given below (JSON does not support comments; do not copy the descriptions into the file):

| Field | Description |
|------|------|
| `log_level` | Log level; can be omitted |
| `config_num` | Number of configured channels |
| `config_num_max` | Maximum number of configured channels (256) |
| `name` | Channel name |
| `instance` | Instance ID |
| `channel` | Channel ID |
| `pkg_size_max` | Maximum packet size in bytes; 4096 Bytes or less is recommended |
| `fifo_size` | Size of the buffer FIFO; depends on the number of buffers needed |
| `fifo_type` | Type of the buffer FIFO; only 0 is supported |
| `ipcf_dev_path` | Character device driver; only `/dev/ipcdrv` is supported |
| `ipcf_dev_name` | Character device driver name; only `ipcdrv` is supported |

```json
{
  "log_level": 0,
  "config_num": 4,
  "config_num_max": 256,
  "config_0": {
    "name": "cpu2mcu_ins7ch0",
    "instance": 7,
    "channel": 0,
    "pkg_size_max": 4096,
    "fifo_size": 64000,
    "fifo_type": 0,
    "ipcf_dev_path": "/dev/ipcdrv",
    "ipcf_dev_name": "ipcdrv"
  },
  "config_1": {
    "name": "cpu2mcu_ins7ch1",
    "instance": 7,
    "channel": 1,
    "pkg_size_max": 4096,
    "fifo_size": 64000,
    "fifo_type": 0,
    "ipcf_dev_path": "/dev/ipcdrv",
    "ipcf_dev_name": "ipcdrv"
  },
  "config_2": {
    "name": "cpu2mcu_ins8ch0",
    "instance": 8,
    "channel": 0,
    "pkg_size_max": 4096,
    "fifo_size": 64000,
    "fifo_type": 0,
    "ipcf_dev_path": "/dev/ipcdrv",
    "ipcf_dev_name": "ipcdrv"
  },
  "config_3": {
    "name": "cpu2mcu_ins8ch1",
    "instance": 8,
    "channel": 1,
    "pkg_size_max": 4096,
    "fifo_size": 64000,
    "fifo_type": 0,
    "ipcf_dev_path": "/dev/ipcdrv",
    "ipcf_dev_name": "ipcdrv"
  }
}
```

### Instance Description

### Error Code Definition

| Error Code Macro Definition | Error Code Value | Description |
|-------------|---------|---------|
| `IPCF_HAL_E_OK` | 0 | Operation succeeded |
| `IPCF_HAL_E_NOK` | 1 | Operation failed |
| `IPCF_HAL_E_CONFIG_FAIL` | 2 | Configuration failed |
| `IPCF_HAL_E_WRONG_CONFIGURATION` | 3 | Incorrect configuration |
| `IPCF_HAL_E_NULL_POINTER` | 4 | A null pointer argument was passed in |
| `IPCF_HAL_E_PARAM_INVALID` | 5 | Invalid parameter |
| `IPCF_HAL_E_LENGTH_TOO_SMALL` | 6 | Length too small |
| `IPCF_HAL_E_INIT_FAILED` | 7 | Initialization failed |
| `IPCF_HAL_E_UNINIT` | 8 | Called before initialization |
| `IPCF_HAL_E_BUFFER_OVERFLOW` | 9 | Source address or destination address buffer overflow |
| `IPCF_HAL_E_ALLOC_FAIL` | 10 | Resource allocation failed |
| `IPCF_HAL_E_TIMEOUT` | 11 | Operation timed out |
| `IPCF_HAL_E_REINIT` | 12 | Repeated initialization |
| `IPCF_HAL_E_BUSY` | 13 | System busy |
| `IPCF_HAL_E_CHANNEL_INVALID` | 14 | **Data write channel status abnormal: the kernel-mode RingBuffer has reached its capacity limit, causing the data write operation to fail. It is recommended to wait 1-2ms and retry;**<br/>**Data read channel status abnormal: the kernel-mode RingBuffer is empty, causing the data read operation to fail. It is recommended to wait 1-2ms and retry** |

### C++ Application{#IPC_APP}

Multiple applications are implemented on the Acore side to operate peripherals on the MCU side. These applications are located in the `/app/ipcbox_sample` directory:
```bash
root@ubuntu:/app/ipcbox_sample# tree -L 1
.
├── common  # Common files implementing data packing/unpacking, data verification, etc.
├── ipcbox_i2c # Sample for operating MCU-side I2C peripherals
├── ipcbox_runcmd # Sample for running MCU-side cmd commands
├── ipcbox_spi # Sample for operating MCU-side SPI peripherals
└── ipcbox_uart # Sample for operating MCU-side UART peripherals
```

:::tip
- The applications actually operate MCU-side peripherals. Before use, confirm whether MCU1 has started; for starting MCU1, refer to [MCU1 Startup](../11_mcu_development/01_basic_information.md#start_mcu1)
- When operating these peripherals, confirm whether the MCU side has configured these peripherals for transparent transmission; refer to [MCU-Side IPCBOX Configuration](../11_mcu_development/08_mcu_ipc.md#IPCBOX)
:::


#### RunCmd Application

This sample implements reading the voltage of an ADC channel.
<DocScope products="RDK S100">
1. After booting into S100, open the application directory `/app/ipcbox_sample/ipcbox_runcmd`
</DocScope>
<DocScope products="RDK S600">
1. After booting into S600, open the application directory `/app/ipcbox_sample/ipcbox_runcmd`
</DocScope>
2. Compile: `make`
3. Run: `./ipcbox_runcmd`
4. If the output `Extracted adc data:{"adc_ch":1,"adc_result":628,"adc_mv":276}` appears, the test passes; it indicates the pin corresponding to the ADC, and adc_mv indicates the read voltage value
        ```text
        root@ubuntu:/app/ipcbox_sample/ipcbox_runcmd# ./ipcbox_runcmd
        [INFO][hb_ipcf_hal.cpp:282] [channel] cpu2mcu_ins7ch0 [ins] 7 [id] 0 init success.
        [INFO][hb_ipcf_hal.cpp:333] [channel] cpu2mcu_ins7ch0 [ins] 7 [id] 0 config success.
        Extracted adc data:{"adc_ch":1,"adc_result":628,"adc_mv":276}
        [INFO][hb_ipcf_hal.cpp:553] [channel] cpu2mcu_ins7ch0 [ins] 7 [id] 0 deinit success.
        ```


#### UART Transparent Transmission

**Test Prerequisites**
Before testing, short the TX and RX of the `Uart` to be used. The default UARTs used by S100 and S600 are as follows:

| Platform | UART id |
|------|---------|
| S100 | Uart5  |
| S600 | Uart11 |

The UART used can be modified in the `mcu/Config/McalCdd/gen_xxx/Uart/inc/Uart_Board.h` file on the MCU side. For example, for S600, define `UART_IPCBOX_HW_CHANNEL` as the corresponding UART hardware

```text
#define UART_IPCBOX_HW_CHANNEL (UART11_HW_CHANNEL)
```

You also need to check the `IpcBox_InstanceMap` configuration in `mcu/Service/HouseKeeping/ipc_box/src/ipc_box.c` on the MCU side to ensure the `uart` entry is enabled. **The source code defaults are as follows: the `uart` entry is `DISABLE` and must be changed to `ENABLE`**:

```c
{ IPCBOX_COM_ID_UART, "uart", IpcConf_IpcInstance_IpcInstance_7,
#if ((SOC_TYPE_S100 == SOC_TYPE) || (SOC_TYPE_S100P == SOC_TYPE))
  IpcConf_IpcInstance_7_IpcChannel_1, DISABLE, UART5_CHANNEL,   /* Change to ENABLE */
#else
  IpcConf_IpcInstance_7_IpcChannel_1, DISABLE, UART_IPCBOX_HW_CHANNEL,   /* Change to ENABLE */
#endif
  IpcBox_UartInit, IpcBox_UartDeinit },
```

The test sample implements transparent transmission for `Uart`.

<DocScope products="RDK S100">
1. After booting into S100, open the application directory `cd /app/ipcbox_sample/ipcbox_uart`
</DocScope>
<DocScope products="RDK S600">
1. After booting into S600, open the application directory `cd /app/ipcbox_sample/ipcbox_uart`
</DocScope>
2. Compile: `make`
3. Run: `./ipcbox_uart`
4. If the output `tx_data and rx_data are identical.` appears, the test passes. Reference log:
        ```text
        root@ubuntu:/app/ipcbox_sample/ipcbox_uart# ./ipcbox_uart
        [INFO][hb_ipcf_hal.cpp:282] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 init success.
        [INFO][hb_ipcf_hal.cpp:333] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 config success.
        tx_data(32)
        31 32 33 34 35 36 37 38 39 61 62 63 64 65 66 67
        68 69 6A 6B 00 00 00 00 00 00 00 00 00 00 00 00

        rx_packet(32)
        31 32 33 34 35 36 37 38 39 61 62 63 64 65 66 67
        68 69 6A 6B 00 00 00 00 00 00 00 00 00 00 00 00

        [SUCCESS]: tx_data and rx_packet are identical.
        [INFO][hb_ipcf_hal.cpp:553] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 deinit success.
        ```

#### SPI Read/Write Test

**Test Prerequisites**
Before testing, short the MOSI and MISO of the `SPI` to be used. The default SPIs used by S100 and S600 are as follows:

| Platform | SPI id |
|------|--------|
| S100 | SPI2/3/4 (the sample uses 3 by default) |
| S600 | SPI6   |

The SPI used can be modified in the `mcu/Config/McalCdd/gen_xxxx/Spi/inc/Spi_Board.h` file on the MCU side. For example, for S600, define `SPI_IPCBOXUSEBUS` as the corresponding SPI hardware

```text
#define SPI_IPCBOXUSEBUS (SPI_BUS6)
```

You also need to check the `IpcBox_InstanceMap` configuration in `mcu/Service/HouseKeeping/ipc_box/src/ipc_box.c` on the MCU side to ensure the `spi` entry is enabled. **The source code defaults are as follows: the `spi` entry is `DISABLE` and must be changed to `ENABLE`**:

```c
{ IPCBOX_COM_ID_SPI, "spi", IpcConf_IpcInstance_IpcInstance_7,
  IpcConf_IpcInstance_7_IpcChannel_2, ENABLE, IPCBOX_PERIID_INVALID,   /* Change to ENABLE */
  IpcBox_SpiInit, IpcBox_SpiDeinit },
```


The test sample implements an SPI loopback test. Taking S100 using SPI3 as an example, if using S600, note to change `./ipcbox_spi -b 3` to `./ipcbox_spi -b 6`
<DocScope products="RDK S100">
1. After booting into S100, open the application directory `cd /app/ipcbox_sample/ipcbox_spi`
</DocScope>
<DocScope products="RDK S600">
1. After booting into S600, open the application directory `cd /app/ipcbox_sample/ipcbox_spi`
</DocScope>
2. Compile: `make`
3. Run: `./ipcbox_spi`
4. If the output `SPI write successful, 128 bytes` appears, the test passes. Reference log:
        ```text
        root@ubuntu:/app/ipcbox_sample/ipcbox_spi# ./ipcbox_spi -b 3
        [INFO][hb_ipcf_hal.cpp:282] [channel] cpu2mcu_ins7ch2 [ins] 7 [id] 2 init success.
        [INFO][hb_ipcf_hal.cpp:333] [channel] cpu2mcu_ins7ch2 [ins] 7 [id] 2 config success.
        SPI write successful, 128 bytes
        tx_data(128)
        00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
        10 11 12 13 14 15 16 17 18 19 1A 1B 1C 1D 1E 1F
        20 21 22 23 24 25 26 27 28 29 2A 2B 2C 2D 2E 2F
        30 31 32 33 34 35 36 37 38 39 3A 3B 3C 3D 3E 3F
        40 41 42 43 44 45 46 47 48 49 4A 4B 4C 4D 4E 4F
        50 51 52 53 54 55 56 57 58 59 5A 5B 5C 5D 5E 5F
        60 61 62 63 64 65 66 67 68 69 6A 6B 6C 6D 6E 6F
        70 71 72 73 74 75 76 77 78 79 7A 7B 7C 7D 7E 7F

        rx_packet(128)
        00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
        10 11 12 13 14 15 16 17 18 19 1A 1B 1C 1D 1E 1F
        20 21 22 23 24 25 26 27 28 29 2A 2B 2C 2D 2E 2F
        30 31 32 33 34 35 36 37 38 39 3A 3B 3C 3D 3E 3F
        40 41 42 43 44 45 46 47 48 49 4A 4B 4C 4D 4E 4F
        50 51 52 53 54 55 56 57 58 59 5A 5B 5C 5D 5E 5F
        60 61 62 63 64 65 66 67 68 69 6A 6B 6C 6D 6E 6F
        70 71 72 73 74 75 76 77 78 79 7A 7B 7C 7D 7E 7F

        [INFO][hb_ipcf_hal.cpp:553] [channel] cpu2mcu_ins7ch2 [ins] 7 [id] 2 deinit success.
        ```

:::tip
IpcBox implements only control of the SPI Master and has the following limitations:
- Slave mode is not supported
- The MCU side uses interrupt + asynchronous mode by default and supports synchronous mode
- Application-layer control of frame length is not supported
:::

#### I2C Test

The test sample implements an I2C detect test. Taking S100 using I2c6 as an example, if using S600, note to change `./ipcbox_i2c detect 6` to `./ipcbox_i2c detect 13`

You also need to check the `IpcBox_InstanceMap` configuration in `mcu/Service/HouseKeeping/ipc_box/src/ipc_box.c` on the MCU side to ensure the `i2c` entry is enabled. **The source code defaults are as follows: the `i2c` entry is `DISABLE` and must be changed to `ENABLE`**:

```c
{ IPCBOX_COM_ID_I2C, "i2c", IpcConf_IpcInstance_IpcInstance_7,
  IpcConf_IpcInstance_7_IpcChannel_3, ENABLE, IPCBOX_PERIID_INVALID,   /* Change to ENABLE */
  IpcBox_I2cInit, IpcBox_I2cDeinit },
```

<DocScope products="RDK S100">
1. After booting into S100, open the application directory `cd /app/ipcbox_sample/ipcbox_i2c`
</DocScope>
<DocScope products="RDK S600">
1. After booting into S600, open the application directory `cd /app/ipcbox_sample/ipcbox_i2c`
</DocScope>
2. Compile: `make`
3. Run: `./ipcbox_i2c` to see the following reference commands
        ```text
        root@ubuntu:/app/ipcbox_sample/ipcbox_i2c# ./ipcbox_i2c
        Usage: ./ipcbox_i2c detect [i2c_channel]
        ./ipcbox_i2c get [i2c_channel] [slave_addr] [reg_addr]
        ./ipcbox_i2c set [i2c_channel] [slave_addr] [reg_addr] [val]
        Examples:
        ./ipcbox_i2c detect 0
        ./ipcbox_i2c set 0 0x50 0x01 0xAA
        ./ipcbox_i2c get 0 0x50 0x01
        ```
4. Enter `./ipcbox_i2c detect 6` to detect devices on `I2c6`
        ```text
        root@ubuntu:/app/ipcbox_sample/ipcbox_i2c# ./ipcbox_i2c detect 6
        Parsed arguments: operation=detect, channel=6
        [INFO][hb_ipcf_hal.cpp:282] [channel] cpu2mcu_ins7ch3 [ins] 7 [id] 3 init success.
        [INFO][hb_ipcf_hal.cpp:333] [channel] cpu2mcu_ins7ch3 [ins] 7 [id] 3 config success.
        0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
        00:    -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
        10: -- -- -- 13 -- -- -- -- -- -- -- -- -- -- -- --
        20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
        30: -- -- 32 -- -- -- -- -- -- -- -- -- -- -- -- --
        40: -- -- -- -- 44 45 -- 47 48 49 4a 4b 4c 4d 4e 4f
        50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
        60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
        70: -- -- -- -- -- -- -- --
        [INFO][hb_ipcf_hal.cpp:553] [channel] cpu2mcu_ins7ch3 [ins] 7 [id] 3 deinit success.
        ```
5. Read from `I2c6` with slave address `0x13` and register address `0x2`
        ```text
        root@ubuntu:/app/ipcbox_sample/ipcbox_i2c# ./ipcbox_i2c get 6 0x13 0x2
        Parsed arguments: operation=get, channel=6, slave_addr=0x13, reg_addr=0x2
        [INFO][hb_ipcf_hal.cpp:282] [channel] cpu2mcu_ins7ch3 [ins] 7 [id] 3 init success.
        [INFO][hb_ipcf_hal.cpp:333] [channel] cpu2mcu_ins7ch3 [ins] 7 [id] 3 config success.
        Read data[0]: 0x3C
        [INFO][hb_ipcf_hal.cpp:553] [channel] cpu2mcu_ins7ch3 [ins] 7 [id] 3 deinit success.
        ```

:::tip
ipcbox implements only simple transfers for the I2C Master and does not support Slave.

The read/write operations in the test case are all tested against slaves with 8-bit addresses. You need to modify the MCU's IpcBox_I2cGetValue/IpcBox_I2cSetValue according to the actual slave conditions. This function is located in Service/HouseKeeping/ipc_box/src/ipc_i2c.c in the MCU SDK.
:::

### Python Application

**Test Prerequisites**
Because the Python application calls the UART in IpcBox, similar to the C++ test case, before testing, short the TX and RX of the `Uart` to be used. The default UARTs used by S100 and S600 are as follows:

| Platform | UART id |
|------|---------|
| S100 | Uart5  |
| S600 | Uart11 |

The UART used can be modified in the `mcu/Config/McalCdd/gen_xxx/Uart/inc/Uart_Board.h` file on the MCU side. For example, for S600, define `UART_IPCBOX_HW_CHANNEL` as the corresponding UART hardware

```text
#define UART_IPCBOX_HW_CHANNEL (UART11_HW_CHANNEL)
```

:::tip
- The applications actually operate MCU-side peripherals. Before use, confirm whether MCU1 has started; for starting MCU1, refer to [MCU1 Startup](../11_mcu_development/01_basic_information.md#start_mcu1)
- When operating these peripherals, confirm whether the MCU side has configured these peripherals for transparent transmission; refer to [MCU-Side IPCBOX Configuration](../11_mcu_development/08_mcu_ipc.md#IPCBOX)
:::


<DocScope products="RDK S100">
S100 provides Python library files for using IPC. They work by calling C++ interfaces through pybind11, and function names and macro definitions are consistent on both ends.
</DocScope>
<DocScope products="RDK S600">
S600 provides Python library files for using IPC. They work by calling C++ interfaces through pybind11, and function names and macro definitions are consistent on both ends.
</DocScope>

1. Importing the package
```text
import pyhbipchal as pyipc
import pyhbipchal_utils as ipc_utils
from ipcbox_packet import ipcbox_packet
from ipcbox_packet import ipcbox_packet
```

2. Source code path

```bash

├── ipcbox_packet.py // ipcbox_packet object encapsulation

├── ipcbox_packet.py // ipcbox_packet object encapsulation
├── ipcfhal_sample_config.json // Configuration file used to initialize IPC
├── pyhbipchal_test.py // Basic Python application test cases written using the pyhbipchal library
├── pyhbipchal_utils.py // pyhbipchal_utils object source code; secondary encapsulation of pyhbipchal that is more aligned with Python programming habits than pyhbipchal
└── pyhbipchal_utils_test.py // pyhbipchal_utils test cases
```

3. Example

Test whether the Python library works consistently with the interfaces provided by C++
```bash
root@ubuntu:/app/pyhbipchal_sample# python pyhbipchal_test.py
Library version: 1.0.0
====================test error code==================

IPCF_HAL_E_OK (0): General OK

IPCF_HAL_E_NOK (-1): General Not OK

IPCF_HAL_E_CONFIG_FAIL (-2): Config fail

IPCF_HAL_E_WRONG_CONFIGURATION (-3): Wrong configuration

IPCF_HAL_E_NULL_POINTER (-4): A null pointer was passed as an argument

IPCF_HAL_E_PARAM_INVALID (-5): A parameter was invalid

IPCF_HAL_E_LENGTH_TOO_SMALL (-6): Length too small

IPCF_HAL_E_INIT_FAILED (-7): Initialization failed

IPCF_HAL_E_UNINIT (-8): Called before initialization

IPCF_HAL_E_BUFFER_OVERFLOW (-9): Source address or destination address Buffer overflow

IPCF_HAL_E_ALLOC_FAIL (-10): Source alloc fail

IPCF_HAL_E_TIMEOUT (-11): Expired the time out

IPCF_HAL_E_REINIT (-12): Re initilize

IPCF_HAL_E_BUSY (-13): Busy

IPCF_HAL_E_CHANNEL_INVALID (-14): Channel is invalid

=====================test OK=======================

[INFO][hb_ipcf_hal.cpp:282] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 init success.
[INFO][hb_ipcf_hal.cpp:333] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 config success.
=== Sending Packet ===
Original message: This is the PYIPC UART test
Original data length: 27 bytes
Fixed data length: 32 bytes
Fixed data content (hex):
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

IPCBox packet length: 160
Full packet content (hex):
44 49 50 43 01 00 00 00 97 0A 00 00 A0 00 00 00
[INFO][hb_ipcf_hal.cpp:282] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 init success.
[INFO][hb_ipcf_hal.cpp:333] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 config success.
=== Sending Packet ===
Original message: This is the PYIPC UART test
Original data length: 27 bytes
Fixed data length: 32 bytes
Fixed data content (hex):
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

IPCBox packet length: 160
Full packet content (hex):
44 49 50 43 01 00 00 00 97 0A 00 00 A0 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

=== Received Packet ===
Raw received data length: 160
Raw received data (hex):
44 49 50 43 01 00 00 00 97 0A 00 00 A0 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

=== Received Packet ===
Raw received data length: 160
Raw received data (hex):
44 49 50 43 01 00 00 00 97 0A 00 00 A0 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

tx_data(32)
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

rx_data(32)
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

[SUCCESS]: tx_data and rx_data are identical.
[INFO][hb_ipcf_hal.cpp:553] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 deinit success.
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

tx_data(32)
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

rx_data(32)
54 68 69 73 20 69 73 20 74 68 65 20 50 59 49 50
43 20 55 41 52 54 20 74 65 73 74 00 00 00 00 00

[SUCCESS]: tx_data and rx_data are identical.
[INFO][hb_ipcf_hal.cpp:553] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 deinit success.

```

Test whether the IPC communication function of the pyhbipchal_utils package works properly.

```bash
root@ubuntu:/app/pyhbipchal_sample# python pyhbipchal_utils_test.py
[INFO][hb_ipcf_hal.cpp:282] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 init success.
[INFO][hb_ipcf_hal.cpp:333] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 config success.
Sending IPCBox packet:
Original message: ipc_runcmd_send 7 0 123456789 10
Fixed data length: 32 bytes
IPCBox packet length: 160 bytes
IPCBox packet content (hex):
44 49 50 43 01 00 00 00 13 0B 00 00 A0 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
69 70 63 5F 72 75 6E 63 6D 64 5F 73 65 6E 64 20
37 20 30 20 31 32 33 34 35 36 37 38 39 20 31 30

Received data (hex):
44 49 50 43 01 00 00 00 13 0B 00 00 A0 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
69 70 63 5F 72 75 6E 63 6D 64 5F 73 65 6E 64 20
37 20 30 20 31 32 33 34 35 36 37 38 39 20 31 30

Extracted data length: 32 bytes
Extracted data content (hex):
69 70 63 5F 72 75 6E 63 6D 64 5F 73 65 6E 64 20
37 20 30 20 31 32 33 34 35 36 37 38 39 20 31 30
[INFO][hb_ipcf_hal.cpp:282] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 init success.
[INFO][hb_ipcf_hal.cpp:333] [channel] cpu2mcu_ins7ch1 [ins] 7 [id] 1 config success.
Sending IPCBox packet:
Original message: ipc_runcmd_send 7 0 123456789 10
Fixed data length: 32 bytes
IPCBox packet length: 160 bytes
IPCBox packet content (hex):
44 49 50 43 01 00 00 00 13 0B 00 00 A0 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
69 70 63 5F 72 75 6E 63 6D 64 5F 73 65 6E 64 20
37 20 30 20 31 32 33 34 35 36 37 38 39 20 31 30

Received data (hex):
44 49 50 43 01 00 00 00 13 0B 00 00 A0 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
69 70 63 5F 72 75 6E 63 6D 64 5F 73 65 6E 64 20
37 20 30 20 31 32 33 34 35 36 37 38 39 20 31 30

Extracted data length: 32 bytes
Extracted data content (hex):
69 70 63 5F 72 75 6E 63 6D 64 5F 73 65 6E 64 20
37 20 30 20 31 32 33 34 35 36 37 38 39 20 31 30
```

## Transmission Process Between Acore and MCU

Acore-MCU IPC communication uses MCU MDMA to move data between DDR and MCU SRAM. When MCU sends data to Acore, MCU first uses MDMA to move the data from SRAM to DDR and then sends an interrupt notification. When Acore sends data to MCU, after MCU receives the interrupt notification, it uses MDMA to move the data from DDR to SRAM.

### MCU Sending Data to Acore

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/imager52a78-en.jpg" alt="MCU sending data to Acore" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Acore Sending Data to MCU

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/imagea78r52-en.png" alt="Acore sending data to MCU" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### IPCFHAL Interface Usage Sequence

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/imageipcfhalapi.png" alt="Acore sending data to MCU" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

When IPCFHAL is used for communication between Acore and MCU, users on the MCU side use the IPCF interface.

### IPCFHAL Usage Precautions

- The same channel of ipcfhal does not support multiple processes; if multiple threads are used for sending and receiving, the user must ensure the sending and receiving timing and logic.
- The MCU-side SRAM fifo is too small and is for internal use only. To save SRAM, customers can use the DDR solution.
- The interrupt priority corresponding to each instance on the Acore side cannot be configured, but it can be configured on the MCU side.
- If the application is sensitive to fluctuations in system scheduling latency, you can adjust the application's scheduling policy to SCHED_FIFO.

### IPCFHAL Debugging Methods

#### Debug Logs

IPCFHAL and the underlying IPCF and Mailbox drivers provide relatively complete log information. If you encounter debugging issues, check the log output to help locate the problem.

#### Error Code (API Return Values)

IPCFHAL defines several error codes covering common error types. You can use the interface hb_ipcfhal_trans_err to convert error codes into error descriptions.

## sysfs Debug Nodes (Acore Side)

### statistic Debug Node
Prints statistical communication information, including pkg, pkg_len, err_acq, err_shm_tx, err_cb.

#### Node Path
```bash
// ins-X represents insid; if insid is 5, it is ins-5
/sys/kernel/debug/ipcdrv-ins-5/statistic
```
#### Node Function
```c
// Per instance, counts the receive and send counts of all channels
struct ipc_statistic_t {
        uint32_t acq_cnt;/**< tx: acquire buf count*/
        uint32_t shm_tx_cnt;/**< tx: send count*/
        uint32_t cb_cnt;/**< rx: callback count*/
        uint32_t err_acq;/**< tx: error acquire buf count*/
        uint32_t err_shm_tx;/**< tx: error send count*/
        uint32_t err_cb;/**< rx: error callback count*/

        uint32_t packages;/**< tx/rx: packages count*/
        uint64_t datalen;/**< tx/rx: datalen*/
};
```
#### Node Usage
```text
// Method 1: Directly operate the sys node
// After the channel is initialized and before data is sent or received, enable
echo 0 > /sys/kernel/debug/ipcdrv-ins-5/statistic
// After data sending/receiving ends and before the channel is deinitialized, get
cat /sys/kernel/debug/ipcdrv-ins-5/statistic


// Method 2: Use open/write/read/close operations
fd= open(/sys/kernel/debug/ipcdrv-ins-5/statistic, O_RDWR);
write(fd, buf, 1024);
// tx/rx, send and receive data
read(fd, buf, 1024);
close(fd);
```
#### Log
```bash
DataLink:
                                pkg              pkg_len    err_acq err_shm_tx     err_cb
        INS5CH0 TX:              1                   32          0          0          0
        INS5CH0 RX:              1                   32          0          0          0
        INS5CH1 TX:              0                    0          0          0          0
        INS5CH1 RX:              0                    0          0          0          0
        INS5CH2 TX:              0                    0          0          0          0
        INS5CH2 RX:              0                    0          0          0          0
        INS5CH3 TX:              0                    0          0          0          0
        INS5CH3 RX:              0                    0          0          0          0
        INS5CH4 TX:              0                    0          0          0          0
        INS5CH4 RX:              0                    0          0          0          0
        INS5CH5 TX:              0                    0          0          0          0
        INS5CH5 RX:              0                    0          0          0          0
        INS5CH6 TX:              0                    0          0          0          0
        INS5CH6 RX:              0                    0          0          0          0
        INS5CH7 TX:              0                    0          0          0          0
        INS5CH7 RX:              0                    0          0          0          0
```


### tsdump Debug Node
Per channel, prints timestamps when sending and receiving data.

#### Node Path
```bash
// ins-X represents insid; if insid is 5, it is ins-5
/sys/kernel/debug/ipcdrv-ins-5/tsdump
```
#### Node Function
```c
// Per channel, enables printing timestamp logs when sending and receiving data
int32_t tsdump;/**< >=0: enable timestamp log printing for the specified channel; <0: disable timestamp log */
```

#### Node Usage
```c
// Method 1: Directly operate the sys node
// After the channel is initialized and before data is sent or received, enable
echo 0 > /sys/kernel/debug/ipcdrv-ins-5/tsdump
// During data sending/receiving, timestamp logs are printed
// After data sending/receiving ends and before the channel is deinitialized, get
cat /sys/kernel/debug/ipcdrv-ins-5/tsdump


// Method 2: Use open/write/read/close operations
fd= open(/sys/kernel/debug/ipcdrv-ins-5/tsdump, O_RDWR);
write(fd, buf, 1024);
// tx/rx, prints timestamp logs
read(fd, buf, 1024);
close(fd);
```
#### Log
```bash
[ 1173.246630] ipc-shm-hal: dev_print_timestamp()[515]: [5][0] tx wt sta: 1717558158.887241446
[ 1173.246642] ipc-shm-hal: dev_print_timestamp()[515]: [5][0] tx wt end: 1717558158.887253646
[ 1173.246717] ipc-shm-hal: dev_print_timestamp()[515]: [5][0] rx cb sta: 1717558158.887327971
[ 1173.246723] ipc-shm-hal: dev_print_timestamp()[515]: [5][0] rx cb end: 1717558158.887334796
[ 1173.246725] ipc-shm-hal: dev_print_timestamp()[515]: [5][0] rx rd sta: 1717558158.887336446
[ 1173.246727] ipc-shm-hal: dev_print_timestamp()[515]: [5][0] rx sm sta: 1717558158.887338496
[ 1173.246729] ipc-shm-hal: dev_print_timestamp()[515]: [5][0] rx sm end: 1717558158.887340121
[ 1173.246730] ipc-shm-hal: dev_print_timestamp()[515]: [5][0] rx rd end: 1717558158.887341646
libipcfhal-test: TestBody() [2328] info :
tsdump: 0

libipcfhal-test: TestBody() [2329] info :
tsdump: 0
```
### wdump Debug Node
Per channel, prints sent data.

#### Node Path
```bash
// ins-X represents insid; if insid is 5, it is ins-5
/sys/kernel/debug/ipcdrv-ins-5/wdump
```
#### Node Function
```bash
// Per channel, enables sent data dump and prints sent data
// The printed length depends on dumplen; if dumplen is not configured, all data is printed by default
int32_t wdump;/**< = chan_id: enable send dump; otherwise: disable send dump */
```
#### Node Usage
```c
// Method 1: Directly operate the sys node
// After the channel is initialized and before data is sent, enable
echo 0 > /sys/kernel/debug/ipcdrv-ins-5/wdump
// During data sending, the sent data is printed
// After data sending/receiving ends and before the channel is deinitialized, get
cat /sys/kernel/debug/ipcdrv-ins-5/wdump


// Method 2: Use open/write/read/close operations
fd= open(/sys/kernel/debug/ipcdrv-ins-5/wdump, O_RDWR);
write(fd, buf, 1024);
// tx/rx, prints sent data
read(fd, buf, 1024);
close(fd);
```

#### Log
```c
[ 1022.271650] ipc-shm-hal: hal_ipc_shm_write()[926]: [5][0] tx size 32
[ 1022.271666] ipc-shm-hal: ipcf_dump_data()[519]: dump info: tx data len[32] mul[1] remain[0]
[ 1022.271700] ipc-shm-hal: ipcf_dump_data()[522]: 0x0000: 00 01 02 03 04 05 06 07 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
[ 1022.273489] ipc-shm-hal: hal_ipc_shm_write()[926]: [6][0] tx size 32
[ 1022.273505] ipc-shm-hal: ipcf_dump_data()[519]: dump info: tx data len[32] mul[1] remain[0]
[ 1022.273733] ipc-shm-hal: ipcf_dump_data()[522]: 0x0000: 00 01 02 03 04 05 06 07 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
libipcfhal-test: TestBody() [2403] info :
wdump: 0

libipcfhal-test: TestBody() [2404] info :
wdump: 0
```
### rdump Debug Node
Per channel, prints received data.

#### Node Path
```text
// ins-X represents insid; if insid is 5, it is ins-5
/sys/kernel/debug/ipcdrv-ins-5/rdump
```
#### Node Function
```c
// Per channel, enables received data dump and prints received data
// The printed length depends on dumplen; if dumplen is not configured, all data is printed by default
uint32_t rdump;/**< = chan_id: enable receive dump; otherwise: disable receive dump */
```
#### Node Usage
```bash
// Method 1: Directly operate the sys node
// After the channel is initialized and before data is sent or received, enable
echo 0 > /sys/kernel/debug/ipcdrv-ins-5/rdump
// During data sending, the received data is printed
// After data sending/receiving ends and before the channel is deinitialized, get
cat /sys/kernel/debug/ipcdrv-ins-5/rdump


// Method 2: Use open/write/read/close operations
fd= open(/sys/kernel/debug/ipcdrv-ins-5/rdump, O_RDWR);
write(fd, buf, DEV_README_BUFSIZE);
// tx/rx, prints received data
read(fd, buf, DEV_README_BUFSIZE);
close(fd);
```
#### Log
```bash
[  983.730497] ipc-shm-hal: data_callback()[803]: [6][0] callback size 32
[  983.730524] ipc-shm-hal: ipcf_dump_data()[519]: dump info: callback rx len[32] mul[1] remain[0]
[  983.730540] ipc-shm-hal: ipcf_dump_data()[522]: 0x0000: 00 01 02 03 04 05 06 07 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
[  983.731415] ipc-shm-hal: data_callback()[803]: [5][0] callback size 32
[  983.731431] ipc-shm-hal: ipcf_dump_data()[519]: dump info: callback rx len[32] mul[1] remain[0]
[  983.731443] ipc-shm-hal: ipcf_dump_data()[522]: 0x0000: 00 01 02 03 04 05 06 07 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
libipcfhal-test: TestBody() [2478] info :
rdump: 0

libipcfhal-test: TestBody() [2479] info :
rdump: 0
```

### dumplen Debug Node
Per channel, configures the length of dumped data.
Node Path
```bash
// ins-X represents insid; if insid is 5, it is ins-5
/sys/kernel/debug/ipcdrv-ins-5/dumplen
```
#### Node Function
```bash
// Per channel, configures the length of dumped data
// Valid when dumplen>0 and dumplen<data_len
// Prerequisite: wdump or rdump is enabled
uint32_t dumplen;/**< Number of data bytes to print when dumping */
```
#### Node Usage
```bash
// Method 1: Directly operate the sys node
// After the channel is initialized and before data is sent, enable
echo 0 > /sys/kernel/debug/ipcdrv-ins-5/dumplen
// During data sending, the sent data is printed
// After data sending/receiving ends and before the channel is deinitialized, get
cat /sys/kernel/debug/ipcdrv-ins-5/dumplen


// Method 2: Use open/write/read/close operations
fd= open(/sys/kernel/debug/ipcdrv-ins-5/dumplen, O_RDWR);
write(fd, buf, DEV_README_BUFSIZE);
// tx/rx, prints sent data
read(fd, buf, DEV_README_BUFSIZE);
close(fd);
```
#### Log
```bash
[  852.898250] ipc-shm-hal: hal_ipc_shm_write()[926]: [5][0] tx size 32
[  852.898283] ipc-shm-hal: ipcf_dump_data()[519]: dump info: tx data len[16] mul[0] remain[16]
[  852.898315] ipc-shm-hal: ipcf_dump_data()[539]: 0x0000: 00 01 02 03 04 05 06 07 00 00 00 00 00 00 00 00
[  852.898519] ipc-shm-hal: data_callback()[803]: [6][0] callback size 32
[  852.898542] ipc-shm-hal: ipcf_dump_data()[519]: dump info: callback rx len[16] mul[0] remain[16]
[  852.898571] ipc-shm-hal: ipcf_dump_data()[539]: 0x0000: 00 01 02 03 04 05 06 07 00 00 00 00 00 00 00 00
[  853.900076] ipc-shm-hal: hal_ipc_shm_write()[926]: [6][0] tx size 32
[  853.900112] ipc-shm-hal: ipcf_dump_data()[519]: dump info: tx data len[16] mul[0] remain[16]
[  853.900143] ipc-shm-hal: ipcf_dump_data()[539]: 0x0000: 00 01 02 03 04 05 06 07 00 00 00 00 00 00 00 00
[  853.900359] ipc-shm-hal: data_callback()[803]: [5][0] callback size 32
[  853.900373] ipc-shm-hal: ipcf_dump_data()[519]: dump info: callback rx len[16] mul[0] remain[16]
[  853.900401] ipc-shm-hal: ipcf_dump_data()[539]: 0x0000: 00 01 02 03 04 05 06 07 00 00 00 00 00 00 00 00
libipcfhal-test: TestBody() [2576] info :
dumplen: 16

libipcfhal-test: TestBody() [2577] info :
dumplen: 16

libipcfhal-test: TestBody() [2584] info :
rdump: 0

libipcfhal-test: TestBody() [2585] info :
rdump: 0

libipcfhal-test: TestBody() [2592] info :
wdump: 0

libipcfhal-test: TestBody() [2593] info :
wdump: 0
```

## FAQ

### ipcbox Tests Fail (Device Not Detected / No Data Sent or Received)

**Cause**: One of the peripherals of `IpcBox` is not actually enabled. There are three common cases:

- In `IpcBox_InstanceMap` in `mcu/Service/HouseKeeping/ipc_box/src/ipc_box.c` on the MCU side, the `uart`/`spi`/`i2c` entries **default to `DISABLE`** and have not been changed to `ENABLE`;
- The MCU-side hardware channel macros do not point to the peripherals actually used (for example, `UART_IPCBOX_HW_CHANNEL` and `SPI_IPCBOXUSEBUS` on S600);
- The TX/RX (or MOSI/MISO) of the corresponding peripheral is not shorted before the loopback test.

**Solution**: Check item by item according to the [UART Transparent Transmission](#uart-transparent-transmission), [SPI Read/Write Test](#spi-readwrite-test), and I2C Test subsections: change the corresponding entry in `IpcBox_InstanceMap` to `ENABLE`, confirm the hardware channel macro, and short the corresponding transmit/receive pins, then recompile the MCU firmware.

### Customer-Defined IPC Instance Does Not Take Effect

**Cause**: An instance is initialized only if it appears in the `ipcfhal_cfg` → `ipc-ins` list in the Acore-side device tree. In the current image, some instances are occupied by internal services, and some are commented out in `ipc-ins` (for example, instances 5, 9, and 11-15 on S600) or have `status = "disabled"`; these instances do not have a corresponding `ipcdrv-ins-N` directory under `/sys/kernel/debug/`.

**Solution**:

1. Check according to the [IPC Instance Allocation Scheme](#ipc-instance-allocation-scheme) whether the instance to use is already occupied (instances marked `Not used, User can apply for it` in `ipc-ins` are available);
2. Modify the Acore-side device tree `drobot-s100-ipc.dtsi` / `drobot-s600-ipc.dtsi`, add the instance to `ipc-ins`, and recompile the kernel device tree;
3. If you also changed the data segment/control segment addresses or the number of channels, you must modify the U-Boot device tree and the MCU-side configuration accordingly; otherwise, inconsistency between the two sides will cause send/receive failures.

### Cannot See the `/sys/kernel/debug/ipcdrv-ins-N/` Debug Node

**Cause**: There are two possibilities:

- The instance is not added to `ipc-ins` (or the corresponding node has `status = "disabled"`), so the driver does not create a directory for it;
- debugfs is not mounted; when `debugfs_create_dir()` fails, the driver only prints one log message and does not report an error.

**Solution**: First use `mount | grep debugfs` to confirm that debugfs is mounted (mount point `/sys/kernel/debug`); then check `/proc/device-tree/soc/ipcfhal_cfg/ipc-ins` or the device tree source file to confirm that the instance is in the list.

### Sample Send/Receive Failure or Timeout

**Cause**: There are three common cases:

- MCU1 is not running (`cat /sys/class/remoteproc/remoteproc_mcu1/state` is `offline`); the sample operates MCU-side peripherals;
- The channel is already occupied by another process—the same channel of IPCFHAL does not support multiple processes;
- The `instance`/`channel` in the configuration file is inconsistent with the MCU-side configuration.

**Solution**: First confirm that MCU1 has started (see [MCU1 Startup](../11_mcu_development/01_basic_information.md#start_mcu1)); confirm that no other process occupies the same channel; check the configurations on both sides and retry.

### Failed to Parse `ipcfhal_sample_config.json`

**Cause**: This file is standard JSON and **does not support comments**. If `#` or `//` comments are added when referring to online examples, parsing will fail.

**Solution**: Delete all comments in the file and keep only key-value pairs; for field meanings, see [Path Configuration](#path-configuration).
