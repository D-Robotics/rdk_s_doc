---
sidebar_position: 7
title: "PWM Driver Debugging Guide"
description: "PWM Driver Debugging Guide"
---

# PWM Driver Debugging Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

PWM (Pulse Width Modulation) is used to output a square wave with adjustable frequency and duty cycle on a pin. The RDK Acore side uses the CAM domain **LPWM** (Light Pulse Width Modulation) hardware controller, which is connected to the Linux standard PWM subsystem by the `hobot_lpwm` driver and exposes the `/sys/class/pwm/pwmchip*` sysfs interface to user space.

**Module Positioning**: This document describes the LPWM driver code and kernel configuration, device tree nodes, PWM configuration methods in the kernel and user space, and debugfs troubleshooting methods, used to locate issues such as the controller not being registered, no waveform on a channel, or abnormal frequency/duty cycle. The linkage timing of LPWM with subsystems such as camera/CIM is not covered in this document.

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — BSP/driver engineers who need to debug the PWM/LPWM driver, device tree, or output waveform.

**Prerequisites**: RDK OS is flashed and you can log in to the board; you understand the basics of the Linux PWM subsystem and device tree; the PWM output pin is correctly muxed; if you verify 40-pin header output, prepare an oscilloscope or logic analyzer.

**Relationships with Other Modules**: This driver is the low-level implementation of user-space PWM applications (expansion pin applications); for pin mux, see [Pinctrl Debugging Guide](./05_driver_pinctrl_dev.md); for GPIO operations in the same library, see [GPIO Usage](./04_driver_gpio_dev.md).

<DocScope products="RDK S100">

For user-space 40-pin examples, see [PWM Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/03_pwm.md).

</DocScope>

### Hardware Resources

<DocScope products="RDK S100">

The PWM controller on the S100 is LPWM, located in the CAM domain. The SDK configures 3 controller nodes `lpwm0`~`lpwm2`, each providing 4 output channels. The measured correspondence on the board is as follows:

| LPWM Controller | Register Base Address | pwmchip Node | Channel Count | Board Enablement | Typical Use |
|---|---|---|---|---|---|
| lpwm0 | `0x370f0000` | `/sys/class/pwm/pwmchip0` | 4 | 4 channels (`channel = <1 1 1 1>`) | Camera/CIM/Deserializer synchronization (`vin_vcon*` bound to `lpwm_chn`) |
| lpwm1 | `0x370f1000` | `/sys/class/pwm/pwmchip4` | 4 | 2 channels (`channel = <1 1 0 0>`) | **40-pin** expansion port Pin 32/33 |
| lpwm2 | `0x370f2000` | `/sys/class/pwm/pwmchip8` | 4 | Disabled by default (`channel = <0 0 0 0>`) | Reserved; requires a custom DTS before use |

The 40-pin expansion port only brings out two outputs of **LPWM1**; the SoC side uses 1.8 V IO, which appears as 3.3 V on the header after board-level level shifting.

| Physical Pin (BOARD) | Header Signal Name | pwmchip | Channel |
|---|---|---|---|
| **33** | `LPWM1_DOUT0` | `pwmchip4` | 0 |
| **32** | `LPWM1_DOUT1` | `pwmchip4` | 1 |

LPWM output capabilities (hardware specifications):

| Parameter | Range |
|---|---|
| Frequency | 1 Hz-26 MHz |
| 0%-100% duty cycle (frequency-adjustable range) | 200 Hz-26 MHz |
| Output pulse width | 0 ms-5 ms |

:::info Note

- The table above is quoted from the reference manual (maximum 26 MHz); the driver design upper limit is 1 MHz: period/duty are converted and validated at 1 µs granularity, sysfs actually supports 1 Hz-1 MHz, and 100% duty cycle requires period ≤ 4095 µs (approximately ≥ 244 Hz).
- The other GPIO pins on the 40-pin header do **not** support `Hobot.GPIO.PWM` software-emulated PWM; only Pin 32/33 are hardware LPWM.
- When measuring or connecting a load externally, note that the header is at **3.3 V** level; level shifting is already done on the board, so avoid adding another level shifter on the peripheral side (consistent with the 40-pin description in [UART Driver Debugging Guide](./02_driver_uart_dev.md)).

:::

</DocScope>

<DocScope products="RDK S600">

The PWM controller on the S600 is LPWM, located in the CAM domain. The SDK configures 4 controller nodes `lpwm0`~`lpwm3`, each providing 4 output channels (`npwm = 4`).

PWM controllers measured on the board:

| Controller | Register Base Address | pwmchip Node | Channel Count |
|---|---|---|---|
| lpwm0 | `0x3712C000` | `/sys/class/pwm/pwmchip0` | 4 |
| lpwm1 | `0x3712D000` | `/sys/class/pwm/pwmchip4` | 4 |
| lpwm2 | `0x3712E000` | `/sys/class/pwm/pwmchip8` | 4 |
| lpwm3 | `0x3712F000` | `/sys/class/pwm/pwmchip12` | 4 |

The specific pin routing and muxing are subject to the corresponding RDK S600 board DTS (such as `rdk-s600-camsys-v0p1.dtsi`) and expansion interface definitions. `lpwm0`~`lpwm3` are bound to `lpwm_chn` of camera `vin_vcon*` by default; when debugging in user space, confirm that the target channel is not occupied by the imaging pipeline.

</DocScope>

## Driver Code

The LPWM controller driver is located in the `hobot-drivers/camsys/lpwm_super/` directory, and its synchronous wrapper driver is in the `hobot-drivers/pwm/` directory.

```bash
hobot-drivers/camsys/lpwm_super/hobot_lpwm_dev.c   # LPWM controller driver (module hobot_lpwm)
hobot-drivers/camsys/lpwm_super/hobot_lpwm_ops.c   # LPWM operation implementation
hobot-drivers/camsys/lpwm_super/hobot_lpwm_hw_reg.c # LPWM register access
hobot-drivers/pwm/lpwm_sync.c                      # LPWM synchronous wrapper (module lpwm_sync)
kernel/drivers/pwm/pwm-sysfs.c                     # PWM sysfs interface (generic kernel)
```

The `compatible` property of the LPWM controller is `"hobot,hobot-lpwm"`, and the driver name is `hobot-lpwm`.

### Kernel Configuration

<DocScope products="RDK S100">
Configuration file path: `hobot-drivers/configs/drobot_s100_defconfig`
</DocScope>
<DocScope products="RDK S600">
Configuration file path: `hobot-drivers/configs/drobot_s600_defconfig`
</DocScope>

```bash
CONFIG_PWM=y             # Linux PWM subsystem
CONFIG_HOBOT_LPWM=m      # LPWM controller driver (module)
CONFIG_LPWM_SYNC=m       # LPWM synchronous wrapper (module)
```

## Device Tree Configuration

LPWM controller nodes are defined in the CAM subsystem DTS; the board-level DTS overrides pinctrl, channel enablement, and so on through `&lpwmN { ... }`. The `cam_lpwm0` and other nodes referenced by `pinctrl-0` define the PWM output pins; to output PWM on a pin, you must ensure that the corresponding pin is muxed to the `cam_lpwm*` function.

<DocScope products="RDK S100">

SoC base nodes: `hobot-drivers/kernel-dts/drobot-camsys-base.dtsi`
RDK S100 board-level override: `hobot-drivers/kernel-dts/rdk-camsys-v0p5.dtsi` (and other `rdk-camsys-*.dtsi`)
Pin group definitions: `hobot-drivers/kernel-dts/drobot-s100-pinctrl.dtsi`

**lpwm0 controller example:**

```dts
lpwm0: lpwm0@370f0000 {
    compatible = "hobot,hobot-lpwm";
    reg = <0 0x370f0000 0 0x1000>;
    pinctrl-names = "default";
    pinctrl-0 = <&cam_lpwm0>;
    interrupt-parent = <&gic>;
    interrupts = <GIC_SPI CAMERASYS_LPWM_INTR_0 CAMERASYS_LPWM_INTR_0_TRIG_TYPE>;
    offset = <1 1 1 1>;
    trigger-source = <4>;
    channel = <1 1 1 1>;
    #pwm-cells = <3>;
    status = "okay";
};
```

**40-pin PWM (lpwm1) board-level override example:**

```dts
&lpwm1 {
    pinctrl-0 = <&cam_lpwm1_dout01>;  /* Only DOUT0/DOUT1 are routed -> Pin 33/32 */
    channel = <1 1 0 0>;              /* Enable channel 0 and 1 */
};
```

`cam_lpwm1_dout01` pin mux example:

```dts
cam_lpwm1_dout01: cam_lpwm1_dout01_func {
    pinmux {
        function = "cam_lpwm1";
        pins = "cam_lpwm1_dout0", "cam_lpwm1_dout1";
    };
};
```

</DocScope>

<DocScope products="RDK S600">

SoC/board-level nodes: `hobot-drivers/kernel-dts/drobot-s600-camsys.dtsi`
Board-level override example: `hobot-drivers/kernel-dts/rdk-s600-camsys-v0p1.dtsi`
Pin group definitions: `hobot-drivers/kernel-dts/drobot-s600-pinctrl.dtsi`

**lpwm0 controller example:**

```dts
lpwm0: lpwm0@3712C000 {
    compatible = "hobot,hobot-lpwm";
    reg = <0 0x3712C000 0 0x1000>;
    pinctrl-names = "default";
    pinctrl-0 = <&cam_lpwm0>;
    interrupt-parent = <&gic>;
    interrupts = <GIC_SPI CAMERASYS_LPWM_INTR_0 IRQ_TYPE_EDGE_RISING>;
    offset = <1 1 1 1>;
    trigger-source = <4>;
    channel = <1 1 1 1>;
    #pwm-cells = <3>;
    status = "okay";
};
```

</DocScope>

Key property descriptions:

| Property | Description |
|---|---|
| `reg` | LPWM controller register base address |
| `pinctrl-0` | PWM output pin mux group |
| `channel` | Enablement of each output channel (`1` means enabled) |
| `offset` / `trigger-source` | Synchronization/trigger configuration between LPWM and modules such as CIM |
| `#pwm-cells` | Number of PWM binding parameters (period, duty, etc.) |

## Usage

The PWM driver is based on the kernel standard PWM subsystem; in user space, configuration is done through the sysfs interface under `/sys/class/pwm/`.

### Kernel Stage

After the kernel boots, the `hobot_lpwm` driver registers a `pwmchip` device for each enabled LPWM controller.

### Viewing PWM Controllers

```bash
ls /sys/class/pwm/

# View the channel count of a single controller
cat /sys/class/pwm/pwmchip0/npwm
# 4
```

<DocScope products="RDK S100">

Example measured on the S100 board:

```bash
root@ubuntu:~# ls /sys/class/pwm/
pwmchip0  pwmchip4  pwmchip8

root@ubuntu:~# cat /sys/class/pwm/pwmchip4/npwm
4

root@ubuntu:~# lsmod | grep lpwm
hobot_lpwm            327680  0
lpwm_sync             262144  1 hobot_lpwm
```

Startup log example:

```text
[I|LPWM|hobot_lpwm_dev.c+711]: [lpwm0]hobot_lpwm_probe Probe success
[I|LPWM|hobot_lpwm_dev.c+711]: [lpwm1]hobot_lpwm_probe Probe success
[I|LPWM|hobot_lpwm_dev.c+711]: [lpwm2]hobot_lpwm_probe Probe success
```

</DocScope>

<DocScope products="RDK S600">

S600 board output example:

```text
pwmchip0  pwmchip12  pwmchip4  pwmchip8
```

</DocScope>

### User-Space Usage

#### Configure and Output PWM

Take channel 0 of `pwmchip0` as an example to output a 1 kHz PWM with 50% duty cycle:

```bash
# Export channel 0
echo 0 > /sys/class/pwm/pwmchip0/export

# View the generated channel directory
ls /sys/class/pwm/pwmchip0/
# device  export  npwm  power  pwm0  subsystem  uevent  unexport

# Set the period to 1 ms (i.e. 1 kHz), in ns
echo 1000000 > /sys/class/pwm/pwmchip0/pwm0/period

# Set the duty cycle to 0.5 ms (50%), in ns
echo 500000 > /sys/class/pwm/pwmchip0/pwm0/duty_cycle

# Enable the output
echo 1 > /sys/class/pwm/pwmchip0/pwm0/enable

# Disable the output
echo 0 > /sys/class/pwm/pwmchip0/pwm0/enable

# Release the channel
echo 0 > /sys/class/pwm/pwmchip0/unexport
```

:::tip

The unit of `period` and `duty_cycle` is **nanoseconds (ns)**. You must write `period` first, then `duty_cycle`, and `duty_cycle` must not be greater than `period`; otherwise the write reports an error. Frequency conversion: `f = 1e9 / period` (Hz).

:::

<DocScope products="RDK S100">

#### Example Usage

The 40-pin expansion port corresponds to **lpwm1**; use **pwmchip4**. The following outputs a 1 kHz PWM with 50% duty cycle on channel 0 (commands and readback measured on the board):

```bash
root@ubuntu:~# echo 0 > /sys/class/pwm/pwmchip4/export
root@ubuntu:~# echo 1000000 > /sys/class/pwm/pwmchip4/pwm0/period
root@ubuntu:~# echo 500000 > /sys/class/pwm/pwmchip4/pwm0/duty_cycle
root@ubuntu:~# echo 1 > /sys/class/pwm/pwmchip4/pwm0/enable

root@ubuntu:~# cat /sys/class/pwm/pwmchip4/pwm0/period \
                   /sys/class/pwm/pwmchip4/pwm0/duty_cycle \
                   /sys/class/pwm/pwmchip4/pwm0/enable
1000000
500000
1

root@ubuntu:~# echo 0 > /sys/class/pwm/pwmchip4/pwm0/enable
root@ubuntu:~# echo 0 > /sys/class/pwm/pwmchip4/unexport
```

You can also call it through `Hobot.GPIO`. On-board script: `/app/40pin_samples/simple_pwm.py` (SDK: `hobot-io-samples/debian/app/40pin_samples/simple_pwm.py`).

```bash
root@ubuntu:/app/40pin_samples# python3 simple_pwm.py
PWM running. Press CTRL+C to exit.
```

The script outputs on **Pin 33** (`lpwm1` channel 0) at **48 kHz**, with the duty cycle sweeping automatically between 0% and 100% (measured on this board at about **47.6 kHz**). For full parameters, waveform screenshots, and wiring instructions, see [PWM Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/03_pwm.md).

</DocScope>

## Debugging

### Confirming the Driver Load Status

```bash
lsmod | grep lpwm
# hobot_lpwm            327680  0
# lpwm_sync             262144  1 hobot_lpwm
```

### Viewing Kernel Logs

```bash
dmesg | grep -i lpwm
```

You should normally see `hobot_lpwm_probe Probe success` for each `lpwmN`.

### Viewing Pin Muxing

If the sysfs configuration succeeds but there is no waveform on the pin, check whether the LPWM pin is muxed to `cam_lpwm*`:

```bash
cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep -i lpwm
```

You can also use `cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/pinmux-pins` to view the pin mux status.

### Troubleshooting No PWM Output

1. Confirm the controller is registered: check whether `ls /sys/class/pwm/` contains `pwmchip*` nodes.
2. Confirm the channel is exported and `enable` is `1`.
3. Confirm `period` and `duty_cycle` are written correctly.
4. Confirm the pin is muxed to the `cam_lpwm*` function; use `cat /sys/kernel/debug/pinctrl/<pinctrl_dev>/pinmux-pins` to view the pin mux status.

<DocScope products="RDK S100">

5. For the 40-pin scenario, confirm that Pin `32`/`33` is not occupied by other functions.

</DocScope>

## FAQ

### PWM Outputs No Waveform

**Cause**: The controller is not registered, the channel is not enabled, `period`/`duty_cycle` are not written correctly, or the pin is not muxed to the `cam_lpwm*` function.

**Solution**: Check item by item following the "Debugging" section: use `ls /sys/class/pwm/` to confirm `pwmchip*` exists, `enable` is `1`, the period and duty cycle are written, and use `pinmux-pins` to view the pin mux status.

<DocScope products="RDK S100">

On the 40-pin expansion port, only Pin `32`/`33` can output hardware LPWM.

</DocScope>

### Written Period/Duty Cycle Does Not Match the Expected Frequency

**Cause**: In sysfs, the unit of `period` and `duty_cycle` is nanoseconds (ns), but it was mistaken for frequency (Hz) or a percentage.

**Solution**: Convert the frequency using `f = 1e9 / period`, and the duty cycle = `duty_cycle / period`; for example, a period of `1000000` (ns) corresponds to 1 kHz.

<DocScope products="RDK S100">

The set frequency must be within the driver-supported range (sysfs: period 1 µs-1.048 s, approximately 1 Hz-1 MHz; 100% duty cycle requires period ≤ 4095 µs).

</DocScope>

### Writing duty_cycle Fails

**Cause**: `duty_cycle` is greater than `period`, or `period` has not been written yet.

**Solution**: Write `period` first, then `duty_cycle`, and ensure `duty_cycle ≤ period`.

<DocScope products="RDK S100">

### Running simple_pwm.py Reports PWM Not Supported

**Cause**: The current hardware does not route out the 40-pin LPWM pins, or the BOARD number used is not Pin `32`/`33`.

**Solution**: Run on an RDK S100 development board with 40-pin LPWM routed out; only Pin `32` and `33` support `Hobot.GPIO.PWM`. For details, see [PWM Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/03_pwm.md).

### pwmchip0/pwmchip8 Conflict with Camera Functions

**Cause**: All four channels of `lpwm0` are enabled by default on the RDK S100 and bound to `vin_vcon*` camera synchronization; although `lpwm2` registers `pwmchip8`, the board-level `channel = <0 0 0 0>` does not enable output.

**Solution**: For 40-pin user-space verification, use **pwmchip4** (`lpwm1` channel 0/1). If you need to reuse `lpwm0`/`lpwm2` for custom triggering, you must also adjust `channel` in `rdk-camsys-*.dtsi` and the camera pipeline configuration, and evaluate the impact on imaging synchronization.

</DocScope>

<DocScope products="RDK S600">

### LPWM Channel Conflict with Camera Pipeline

**Cause**: By default, the S600 binds multiple `lpwm*` channels to `lpwm_chn` of `vin_vcon*`, which may conflict with channels `export`ed by user space itself.

**Solution**: Confirm that the target `pwmchip` and channel number are not occupied by the imaging subsystem; if necessary, adjust `channel` and `pinctrl-0` in the board-level DTS, then verify the waveform.

</DocScope>
