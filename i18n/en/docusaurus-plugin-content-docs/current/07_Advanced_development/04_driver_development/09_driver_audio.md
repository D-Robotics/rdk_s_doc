---
sidebar_position: 9
title: "Audio Debugging Guide"
description: "Audio Debugging Guide"
---

# Audio Debugging Guide

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

The audio subsystem is based on the Linux **ALSA** (Advanced Linux Sound Architecture) framework. On the RDK Acore side, the Hobot **Super Audio** driver stack connects to the SoC **I2S/PCM** controller; through the device tree, the CPU DAI, Codec DAI, Platform (PDMA), and Sound Card are bound into a complete sound card. User space accesses it through `/dev/snd/*` and `arecord`/`aplay`/`amixer`.

**Module Positioning**: This document describes the RDK platform I2S sound card driver paths, kernel configuration, device tree nodes, recording/playback methods in the kernel and user space, and ALSA debugging methods, used to troubleshoot issues such as the sound card not being registered, the Codec not working, sample parameter mismatch, and xrun. For user-space audio service configuration such as PulseAudio/PipeWire, see the system configuration document; for application-layer command examples, see [Audio Application](../../03_Demos/01_peripheral/03_audio.md).

**Target Audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — BSP/driver engineers who need to port Codecs, customize sound card DTS, or debug audio paths.

**Prerequisites**: RDK OS is flashed and you can log in to the board; you understand the basics of ALSA and device tree; an audio daughter board, USB sound card, or corresponding I2S peripheral is connected.

**Relationships with Other Modules**: The Codec control bus is mostly I2C, see [I2C Debugging Guide](./03_driver_i2c_dev.md); for PCM pin mux, see [Pinctrl Debugging Guide](./05_driver_pinctrl_dev.md); for system output device selection, see [Audio Configuration](../../02_System_configuration/10_audio_output.md).

<DocScope products="RDK S100">

For user-space recording/playback examples, see [Audio Application](../../03_Demos/01_peripheral/03_audio.md).

</DocScope>

<DocScope products="RDK S600">

For user-space USB sound card and 14-pin I2S examples, see [Audio Application](../../03_Demos/01_peripheral/03_audio.md).

</DocScope>

### Hardware Resources

An ALSA sound card consists of the following four parts:

| Component | Description |
|---|---|
| **CPU DAI** | SoC-side I2S/PCM interface driver (`hobot_cpudai_super`) |
| **Codec DAI** | External Codec chip driver (such as `snd-soc-es7210`, `snd-soc-es8156`) |
| **Platform** | PDMA transfer driver (merged into `hobot_cpudai_super`) |
| **Sound Card** | Sound card driver binding CPU/Codec (such as `hobot_snd_super_ac_fdx_host`) |

**I2S controller hardware specifications (SoC IP)**:

- **Channels**: Supports 1 / 2 / 4 / 8 / 16 channels
- **Sampling rate**: 8 kHz, 16 kHz, 32 kHz, 44.1 kHz, 48 kHz, 96 kHz, 192 kHz
- **Sampling precision**: 8 / 16 / 24 / 32 bit
- **Transfer protocol**: I2S, DSP (TDM)
- **Master/Slave mode**: Configurable as Master or Slave
- **Clock relationship**: The I2S module `sysclk` must be **6 times or more** the `bclk`
- **Full duplex**: Full duplex is supported; in full duplex, **SDIO0 is input and SDIO1 is output**, and they cannot be swapped
- **bclk limit**: Output must not exceed **25 MHz**

**Driver-registered capabilities** (`hobot-cpudai-super.c` / `hobot-i2s-super.h`; the actual selectable PCM parameters of `arecord`/`aplay` are subject to this):

- **Channels**: 1-16 (`HOBOT_I2S_CHANNEL_MAX`)
- **Sampling rate**: 8 kHz-192 kHz (`SNDRV_PCM_RATE_8000_192000`)
- **Sample format**: S8, S16_LE, S24_3LE, S24_LE, S32_LE (`HOBOT_I2S_FMTS`)
- **Frame format**: DTS `i2s_mode` is commonly `1` (I2S) or `7` (DSP_A); `dai-format` corresponds to `"i2s"` / `"dsp_a"`
- **Duplex mode**: I2S / sound card node `work_mode`: `0` half duplex, `1` full duplex
- **PDMA alignment**: The PDMA controller requires the data width, buffer address, and period length to be aligned as a whole to **64 bytes** (DTS `pdma,data-width = <64>`, `pdma,is_fix_width = <1>`, see `hobot-pdmac-platform.c`); the I2S DMA driver internally also rounds to 8 bytes (`HOBOT_PDMA_ALIGN`). When configuring `period-size`, you must ensure that the converted period byte count (frames × bytes per frame) is a multiple of 64

<DocScope products="RDK S100">

The S100 SoC provides **I2S0** and **I2S1** controllers; the RDK board-level audio daughter board solution uses **I2S0** (`peri_pcm0`) with ES7210/ES8156 on **I2C5**.

| Component | DTS Node | Base Address | Control/Data | Description |
|---|---|---|---|---|
| I2S0 | `i2s@39480000` | `0x39480000` | `peri_pcm0` | Connects to Audio HAT; `work_mode = <1>` full duplex |
| I2S1 | `i2s@39490000` | `0x39490000` | `peri_pcm1` | Enabled by default in the SoC; not used by the board-level HAT solution |
| Codec (record) | `es7210_0@40` | — | **I2C5** `0x40` / `0x42` | 2× ES7210, 8-channel ADC |
| Codec (playback) | `es8156@8` | — | **I2C5** `0x08` | ES8156 DAC |
| Sound card | `snd2` | — | `model = "s100snd2"` | `compatible = "hobot, super-snd-ac-fdx-master"` |

**40-pin PCM and Wi-Fi multiplexing**: The expansion port PCM pins (SoC `peri_pcm0`, pinctrl pin 35-39) are multiplexed with the PCIe Wi-Fi module. When using the Audio Driver HAT, switch the DIP switches to **PCM** (40 PIN switch to the left, PCM switch to the right); for details, see [Audio Daughter Board and Development Board Connection](#audio-daughter-board-and-development-board-connection).

In the factory SoC DTS, `snd2` is `status = "okay"`, but the sound card related kernel modules **are not loaded automatically at boot by default**; `/dev/snd/*` appears only after `modprobe` (see "Usage").

</DocScope>

<DocScope products="RDK S600">

The S600 SoC provides **I2S0 to I2S3** four controllers; the RDK board level enables **I2S1** and **I2S2** (`hsi_pcm1` / `hsi_pcm2`) by default, and the Codec is attached to **I2C7**.

| Component | DTS Node | Base Address | Board Status | Description |
|---|---|---|---|---|
| I2S0 | `i2s@34852000` | `0x34852000` | disabled | `hsi_pcm0` |
| I2S1 | `i2s@34853000` | `0x34853000` | SoC disabled; board okay | 14-pin I2S / `snd2` recording+playback CPU side |
| I2S2 | `i2s@34854000` | `0x34854000` | SoC okay; board configures pinctrl | `snd3` playback chain CPU side |
| I2S3 | `i2s@34855000` | `0x34855000` | disabled | `hsi_pcm3` |
| Codec | `es7210_0@40` etc. | — | **I2C7** `0x40`/`0x42`/`0x08` | Same type as S100: ES7210×2 + ES8156 |
| Sound card `snd2` | — | — | okay | `model = "s600snd2"`, I2S1 full duplex |
| Sound card `snd3` | — | — | okay | `model = "s600snd3"`, I2S1 recording + I2S2 playback (half-duplex `work_mode`) |

:::info Note

- **When no on-board Codec is connected at factory on the RDK S600**, `arecord -l` / `aplay -l` reports `no soundcards found...`; you can connect a **USB sound card** (`CONFIG_SND_USB_AUDIO`) or an I2S audio daughter board via the **14-pin** connector.
- **I2S1 and SPI1** share the `hsi_pcm1` pin group; enabling the SPI1 overlay may conflict with I2S audio, see [SPI Debugging Guide](./07_driver_spi_dev.md).
- The 14-pin I2S interface IO is **1.8 V**; an external 3.3 V daughter board requires level shifting; for Audio HAT wiring, see [Audio Daughter Board and Development Board Connection (S600)](#audio-daughter-board-and-development-board-connection-s600).

:::

</DocScope>

## Driver Code

Hobot audio drivers are located in the `hobot-drivers/sound/soc/` directory:

```bash
hobot-drivers/sound/soc/hobot/hobot-cpudai-super.c           # CPU DAI
hobot-drivers/sound/soc/hobot/hobot-audio-driver.c           # Audio driver common layer
hobot-drivers/sound/soc/hobot/hobot-i2s-super.c              # I2S controller
hobot-drivers/sound/soc/hobot/hobot-i2s-dma-super.c          # I2S DMA
hobot-drivers/sound/soc/hobot/hobot-platform-super.c         # Platform (PDMA)
hobot-drivers/sound/soc/hobot/hobot-snd-super-ac-fdx-host.c  # Full-duplex sound card snd2 (module hobot_snd_super_ac_fdx_host)
hobot-drivers/sound/soc/hobot/hobot-snd-super-loop.c         # Loopback sound card snd_loop
hobot-drivers/sound/soc/codecs/es7210.c                      # ES7210 Codec (module snd-soc-es7210)
hobot-drivers/sound/soc/codecs/es8156.c                      # ES8156 Codec (module snd-soc-es8156)
hobot-drivers/sound/soc/codecs/dummy_codec.c                 # dummy codec
kernel/sound/soc/soc-core.c                                  # ASoC framework
```

The `hobot_cpudai_super` module is linked from `hobot-cpudai-super.o`, `hobot-audio-driver.o`, `hobot-i2s-super.o`, `hobot-i2s-dma-super.o`, and `hobot-platform-super.o` (see `hobot-drivers/sound/soc/hobot/Makefile`).

### Kernel Configuration

<DocScope products="RDK S100">
Configuration file path: `hobot-drivers/configs/drobot_s100_defconfig`
</DocScope>
<DocScope products="RDK S600">
Configuration file path: `hobot-drivers/configs/drobot_s600_defconfig`
</DocScope>

```bash
CONFIG_SND_SOC=m                  # ASoC framework
CONFIG_HOBOT_SUPER_AUDIO=m        # CPU DAI / I2S / Platform
CONFIG_HOBOT_AC_SND=m             # AC series sound card driver
CONFIG_SND_SOC_ES7210=m           # ES7210 Codec
CONFIG_SND_SOC_ES8156=m           # ES8156 Codec
CONFIG_SND_SOC_DUMMY_CODEC=m      # dummy codec (loopback test)
```

<DocScope products="RDK S600">

```bash
CONFIG_SND_USB_AUDIO=m            # USB sound card (UAC)
```

</DocScope>

Corresponding kernel modules (must be manually loaded in the following order; see "Usage" for steps):

| Module Name | Description |
|---|---|
| `hobot_cpudai_super` | CPU DAI + I2S + PDMA |
| `snd-soc-es7210` | ES7210 Codec |
| `snd-soc-es8156` | ES8156 Codec |
| `hobot_snd_super_ac_fdx_host` | Full-duplex sound card `snd2` (`s100snd2` / `s600snd2`) |

## Device Tree Configuration

Sound card nodes are defined in the SoC DTS (`drobot-s100-soc.dtsi` / `drobot-s600-soc.dtsi`); the Codec is attached as an I2C controller child node; the board-level DTS can override the `status` and `pinctrl-0` of `i2s`/`i2c`.

<DocScope products="RDK S100">

Related DTS files:

- `hobot-drivers/kernel-dts/drobot-s100-soc.dtsi` — I2S, sound card, Codec nodes
- `hobot-drivers/kernel-dts/drobot-s100-pinctrl.dtsi` — `peri_pcm0`
- `hobot-drivers/kernel-dts/drobot-s100-pdma.dtsi` — I2S0 PDMA channels

**I2S0 controller example:**

```dts
i2s0: i2s@39480000 {
	compatible = "hobot, super-i2s0";
	reg = <0x0 0x39480000 0x0 0x10000>;
	interrupt-parent = <&gic>;
	interrupts = <0 151 4>;
	clocks = <&scmi_smc_clk CLK_IDX_TOP_PERI_PERI_PCM0>;
	clock-names = "i2s-sysclk";
	status = "okay";
	dmas = <&pdma0 12			/* read channel */
			&pdma0 13	>;		/* write channel */
	dma-names = "rx", "tx";
	work_mode = <1>; //hal 0 //fall 1
	fifo_depth = <32>;
	pinctrl-names = "default";
	pinctrl-0 = <&peri_pcm0>;
	peri_clk = <24000000 162000000 216000000 307200000 1300000000>;
	peri_clk_num = <5>;
	pcm_ws_len = <0>;
	#sound-dai-cells = <1>;
};
```

**I2C5 Codec node example** (excerpted from the `i2c5` child node in `drobot-s100-soc.dtsi`):

```dts
es7210_0: es7210_0@40 {
	compatible = "MicArray_0";
	reg = <0x40>;
	#sound-dai-cells = <1>;
	channels = <8>;
	adc_dev_num = <2>;
	status = "okay";
};

es7210_1@42 {
	compatible = "MicArray_2";
	reg = <0x42>;
	channels = <8>;
	adc_dev_num = <2>;
	status = "okay";
};

es8156: es8156@8 {
	compatible = "everest,es8156";
	reg = <0x8>;
	#sound-dai-cells = <0>;
	status = "okay";
};
```

**Sound card snd2 node example:**

```dts
snd2: snd2 {
	status = "okay";
	model = "s100snd2";
	compatible = "hobot, super-snd-ac-fdx-master";
	i2s_mode = <1>;/*1:i2s mode; 7:dsp_a mode*/
	work_mode = <1>;/*0:hal-duplex; 1:full-duplex*/
	channel_max = <2>;
	mclk_set = <24576000>;
	dai-link@0 {
		dai-format = "dsp_a"; //"i2s"/"dsp_a"
		link-name = "s100dailink0";
		cpu {
			sound-dai = <&i2s0 0>;
		};
		codec {
			sound-dai = <&es7210_0 0>;
		};
	};

	dai-link@1 {
		dai-format = "dsp_a";
		link-name = "s100dailink1";
		cpu {
			sound-dai = <&i2s0 1>;
		};
		codec {
			sound-dai = <&es8156>;
		};
	};
};
```

</DocScope>

<DocScope products="RDK S600">

Related DTS files:

- `hobot-drivers/kernel-dts/drobot-s600-soc.dtsi`
- `hobot-drivers/kernel-dts/drobot-s600-pinctrl.dtsi`
- `hobot-drivers/kernel-dts/rdk-s600-mcb.dtsi` — board-level `&i2s1` / `&i2s2` / `&i2c7`

The board level enables I2S1/I2S2 by default:

```dts
&i2s1 {
	status = "okay";
	pinctrl-0 = <&hsi_pcm1>;
};

&i2s2 {
	status = "okay";
	pinctrl-0 = <&hsi_pcm2>;
};
```

**I2C7 Codec node example** (excerpted from the `i2c7` child node in `drobot-s600-soc.dtsi`):

```dts
es7210_0: es7210_0@40 {
	compatible = "MicArray_0";
	reg = <0x40>;
	#sound-dai-cells = <1>;
	channels = <8>;
	adc_dev_num = <2>;
	status = "okay";
};

es7210_1@42 {
	compatible = "MicArray_2";
	reg = <0x42>;
	channels = <8>;
	adc_dev_num = <2>;
	status = "okay";
};

es8156: es8156@8 {
	compatible = "everest,es8156";
	reg = <0x8>;
	#sound-dai-cells = <0>;
	status = "okay";
};
```

**Sound card snd2 node example (I2S1 full duplex, model `s600snd2`):**

```dts
snd2: snd2 {
	status = "okay";
	model = "s600snd2";
	compatible = "hobot, super-snd-ac-fdx-master";
	i2s_mode = <1>;/*1:i2s mode; 7:dsp_a mode*/
	work_mode = <1>;/*0:hal-duplex; 1:full-duplex*/
	channel_max = <2>;
	mclk_set = <24576000>;
	dai-link@0 {
		dai-format = "dsp_a"; //"i2s"/"dsp_a"
		link-name = "s600dailink0";
		cpu {
			sound-dai = <&i2s1 0>;
		};
		codec {
			sound-dai = <&es7210_0 0>;
		};
	};

	dai-link@1 {
		dai-format = "dsp_a";
		link-name = "s600dailink1";
		cpu {
			sound-dai = <&i2s1 1>;
		};
		codec {
			sound-dai = <&es8156>;
		};
	};
};
```

**Sound card snd3 node example (half duplex, model `s600snd3`):**

```dts
snd3: snd3 {
	status = "okay";
	model = "s600snd3";
	compatible = "hobot, super-snd-ac-master";
	i2s_mode = <1>;/*1:i2s mode; 7:dsp_a mode*/
	work_mode = <0>;/*0:hal-duplex; 1:full-duplex*/
	channel_max = <2>;
	mclk_set = <24576000>;
	dai-link@0 {
		dai-format = "dsp_a"; //"i2s"/"dsp_a"
		link-name = "s600dailink0";
		cpu {
			sound-dai = <&i2s1 0>;
		};
		codec {
			sound-dai = <&es7210_0 0>;
		};
	};

	dai-link@1 {
		dai-format = "dsp_a";
		link-name = "s600dailink1";
		cpu {
			sound-dai = <&i2s2 1>;
		};
		codec {
			sound-dai = <&es8156>;
		};
	};
};
```

The Codec is attached to **I2C7** (`&i2c7 { status = "okay"; }` in the board-level `rdk-s600-mcb.dtsi`); the node structure is the same as I2C5 on the S100.

</DocScope>

Key property descriptions:

| Property | Description |
|---|---|
| `i2s_mode` | I2S frame format: 1 = I2S, 7 = DSP_A |
| `work_mode` | 0 = half duplex, 1 = full duplex |
| `mclk_set` | Master clock frequency (Hz), commonly 24576000 |
| `dai-format` | DAI link format: `"i2s"` / `"dsp_a"`, etc. |
| `channel_max` | Maximum channel count of the sound card |
| `#sound-dai-cells` | Must be declared in the Codec node; CPU I2S uses `<1>` |

### dummy_codec and Loopback Sound Card

The SoC DTS provides `dummy_codec` and `snd_loop` nodes: when there is no external Codec, or the Codec needs to be configured separately from ALSA, you can bind the virtual Codec loopback sound card to verify the I2S/PDMA path.

<DocScope products="RDK S100">

```dts
dummy_codec: dummy_codec {
	compatible = "drobot,super-dummy-codec";
	status = "okay";
	#sound-dai-cells = <0>;
};

snd_loop: snd_loop {
	status = "okay";
	model = "s100-loop";
	compatible = "hobot, super-snd-loop";
	work_mode = <1>;/*0:hal-duplex; 1:full-duplex*/
	mclk_set = <24576000>;
	mono_mode = <1>;
	dai-link@0 {
		dai-format = "dsp_a"; //"i2s"/"dsp_a"
		link-name = "s100dailink0";
		cpu {
			sound-dai = <&i2s0 0>;
		};
		codec {
			sound-dai = <&dummy_codec>;
		};
	};
};
```

</DocScope>

<DocScope products="RDK S600">

```dts
snd_loop: snd_loop {
	status = "okay";
	model = "s600-loop";
	compatible = "hobot, super-snd-loop";
	work_mode = <1>;/*0:hal-duplex; 1:full-duplex*/
	mclk_set = <24576000>;
	mono_mode = <1>;
	dai-link@0 {
		dai-format = "dsp_a"; //"i2s"/"dsp_a"
		link-name = "s600dailink0";
		cpu {
			sound-dai = <&i2s1 0>;
		};
		codec {
			sound-dai = <&dummy_codec>;
		};
	};
};
```

</DocScope>

### Adding a New Codec

1. **Add the driver**: Place the Codec driver source file in `hobot-drivers/sound/soc/codecs/` (or the kernel `sound/soc/codecs/`), and add build entries in `Kconfig` / `Makefile`, for example:

```kconfig
config SND_SOC_ES7210
	tristate "ES7210 Audio Codec"
	depends on I2C
```

```makefile
obj-$(CONFIG_SND_SOC_ES7210) += snd-soc-es7210.o
```

2. **Enable the configuration**: Run menuconfig in the SDK kernel directory and enable the corresponding `CONFIG_SND_SOC_*`:

```bash
./mk_kernel.sh menuconfig
```

In the Kernel Configuration interface, search for and enable the target option (such as `CONFIG_SND_SOC_ES7210`).

3. **Modify the DTS**:
   - Add a Codec child node under the **I2C bus** where the Codec is attached (`reg`, `compatible`, `#sound-dai-cells`).
   - Add a `dai-link@M` in the `sndN` node, establishing the binding with `cpu { sound-dai = <&i2sX Y>; }` and `codec { sound-dai = <&codec>; }`.

Optional DAI format properties: `bitclock-master` / `frame-master` (clock master/slave), `frame-inversion` (frame polarity inversion), etc., corresponding to the `SND_SOC_DAIFMT_*` flags.

## Usage

### Kernel Stage

<DocScope products="RDK S100">

Sound card modules are provided as `.ko` files and **must be loaded manually in order** (measured on this board: the sound card is not registered automatically after a power cycle):

```bash
modprobe hobot_cpudai_super
modprobe snd-soc-es8156
modprobe snd-soc-es7210
modprobe hobot_snd_super_ac_fdx_host
```

Before loading, you can run `i2cdetect -y -r 5` to check whether the daughter board Codec responds on I2C5 (`0x08`/`0x40`/`0x42`); after the modules are loaded, these addresses may show `UU` (occupied by the driver), which is normal.

Normal `i2cdetect` output before loading:

```text
root@ubuntu:~# i2cdetect -y -r 5
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         08 -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: 40 -- 42 -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

After module loading, the same bus may become:

```text
00:                         UU -- -- -- -- -- -- --
40: UU -- UU -- -- -- -- -- -- -- -- -- -- -- -- --
```

Confirm that the sound card is registered:

```bash
cat /proc/asound/cards
ls -l /dev/snd/
arecord -l
aplay -l
```

Normal output of `cat /proc/asound/cards`:

```text
root@ubuntu:~# cat /proc/asound/cards
 0 [s100snd2       ]: s100snd2 - s100snd2
                      s100snd2
```

Normal output of `ls -l /dev/snd/`:

```text
root@ubuntu:~# ls -l /dev/snd/
total 0
crw-rw-r--+ 1 root misc 116,  4 Apr 29 19:09 controlC0
crw-rw-r--+ 1 root misc 116,  2 Apr 29 19:09 pcmC0D0c
crw-rw-r--+ 1 root misc 116,  3 Apr 29 19:09 pcmC0D1p
```

Normal output of `arecord -l` / `aplay -l`:

```text
root@ubuntu:~# arecord -l
**** List of CAPTURE Hardware Devices ****
card 0: s100snd2 [s100snd2], device 0: s100dailink0 ES7210 4CH ADC 0-0 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0

root@ubuntu:~# aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: s100snd2 [s100snd2], device 1: s100dailink1 ES8156 HiFi-1 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```

Normally the sound card name is `s100snd2`, and the device mapping is as follows:

| Function | ALSA Device | Node |
|---|---|---|
| Record | `hw:0,0` | `/dev/snd/pcmC0D0c` |
| Playback | `hw:0,1` | `/dev/snd/pcmC0D1p` |

</DocScope>

<DocScope products="RDK S600">

**USB sound card**: After insertion, it is automatically registered by `snd-usb-audio`; run `arecord -l` / `aplay -l` to view the card/device number (commonly `hw:1,0`).

**14-pin I2S daughter board (ES7210/ES8156)**: The loading order is the same as on the S100:

```bash
modprobe hobot_cpudai_super
modprobe snd-soc-es8156
modprobe snd-soc-es7210
modprobe hobot_snd_super_ac_fdx_host
```

Before loading, you can run `i2cdetect -y -r 7` to check whether the Codec responds on I2C7. After successful loading, confirm that the sound card is registered:

```bash
cat /proc/asound/cards
ls -l /dev/snd/
arecord -l
aplay -l
```

Normal output of `cat /proc/asound/cards`:

```text
root@ubuntu:~# cat /proc/asound/cards
 0 [s600snd2       ]: s600snd2 - s600snd2
                      s600snd2
```

Normal output of `arecord -l` / `aplay -l`:

```text
root@ubuntu:~# arecord -l
**** List of CAPTURE Hardware Devices ****
card 0: s600snd2 [s600snd2], device 0: s600dailink0 ES7210 4CH ADC 0-0 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0

root@ubuntu:~# aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: s600snd2 [s600snd2], device 1: s600dailink1 ES8156 HiFi-1 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```

For detailed usage examples of `arecord`/`aplay`, see [Audio Application](../../03_Demos/01_peripheral/03_audio.md).

</DocScope>

:::info PDMA Alignment

When configuring `--period-size`, you must ensure that the converted **period byte count** (frames × bytes per frame) is a **multiple of 64**: the PDMA controller works at a fixed 64-byte data width (DTS `pdma,data-width = <64>`, `pdma,is_fix_width = <1>`), and the period byte count and buffer address must be aligned to it; otherwise the kernel log reports `is not align to 0x40`, and DMA transfer cannot start. Note that `--period-size` is a requested value, and ALSA rounds it to the nearest valid value; an error is reported only if the rounded value still does not meet the requirement. Therefore, it is recommended to directly use multiples, for example, for 8 channels at 16 bit (16 bytes per frame), use `--period-size=1024` (period 16384 bytes).

:::

### User-Space Usage

```bash
# Recording (example parameters must fall within the hardware capability range)
arecord -Dhw:0,0 -c 2 -r 48000 -f S16_LE -t wav -d 3 test.wav

# Playback
aplay -Dhw:0,1 test.wav

# Volume/route
amixer scontrols
amixer sset 'HP' on
```

Terminal feedback example when `arecord` / `aplay` executes normally:

```text
root@ubuntu:~# arecord -Dhw:0,0 -c 2 -r 48000 -f S16_LE -t wav -d 3 test.wav
Recording WAVE 'test.wav' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo

root@ubuntu:~# aplay -Dhw:0,1 test.wav
Playing WAVE 'test.wav' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo
```

<DocScope products="RDK S100">

On this board, before playback you usually need to run `amixer sset 'HP' on` to open the headphone path; the recording device is `hw:0,0` and the playback device is `hw:0,1`. For detailed usage examples and `amixer` control descriptions, see [Audio Application](../../03_Demos/01_peripheral/03_audio.md).

</DocScope>

<DocScope products="RDK S600">

The USB sound card device number is subject to `arecord -l`; for the 14-pin I2S daughter board, similar to the S100, recording is `hw:0,0` and playback is `hw:0,1` (sound card name `s600snd2`). For detailed usage examples, see [Audio Application](../../03_Demos/01_peripheral/03_audio.md).

</DocScope>

<DocScope products="RDK S100">

### Connecting the Audio Daughter Board to the Development Board {#audio-daughter-board-and-development-board-connection}

Taking the **Audio Driver HAT REV2** stacked on the RDK S100 40-pin header as an example:

- **ES7210×2** (I2C `0x40`/`0x42`): 8-channel recording (4 analog Mic + 2 AEC loopback, etc.)
- **ES8156** (I2C `0x08`): 2-channel playback

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/audio1.png" alt="Photo of the audio daughter board" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Stacking and wiring:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/audio2.png" alt="Diagram of the audio daughter board connected to the development board" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

**PCM / Wi-Fi DIP switches**: The 40-pin PCM shares pins with PCIe Wi-Fi; when using the audio daughter board, **set the 40 PIN switch to the left and the PCM switch to the right**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/audio3.png" alt="PCM and Wi-Fi DIP switches" style={{ width: '50%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

For the Codec and I2C5 scanning method, see [I2C Application (40-pin)](../../03_Demos/01_peripheral/01_40pin/01_s100/05_i2c.md).

</DocScope>

<DocScope products="RDK S600">

### Connecting the Audio Daughter Board to the Development Board {#audio-daughter-board-and-development-board-connection-s600}

Taking the **Audio Driver HAT** connected to the RDK S600 via a **14-pin** ribbon cable as an example (the Codecs are ES7210×2 + ES8156, attached to **I2C7**):

- **ES7210×2** (I2C `0x40` / `0x42`): recording
- **ES8156** (I2C `0x08`): playback
- The 14-pin interface IO is **1.8 V**; if the daughter board is 3.3 V, level shifting is required, and connect **GND** and **VCC** correctly

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s600/S600_connect_audio_HAT_1.png" alt="RDK S600 Audio HAT 14-pin connection diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

For detailed examples of loading the sound card modules and using `arecord`/`aplay`, see [Audio Application](../../03_Demos/01_peripheral/03_audio.md).

</DocScope>

## Debugging

### Confirming the Driver and Sound Card

```bash
lsmod | grep -E 'hobot|snd|es7210|es8156'
dmesg | grep -iE 'snd|i2s|es7210|es8156|asoc'
cat /proc/asound/cards
ls /dev/snd/
```

When sound card probe fails, `dmesg` may show:

```text
soc:sndcard@0: BUG: Can't get codec
soc:sndcard@0: BUG: Can't get cpu
probe of soc:sndcard@0 failed with error -22
```

Check that each node in the DTS is `status = "okay"`, that the I2C address is correct, and that the kernel modules above have been loaded in order. When the modules and DTS are normal, `dmesg` shows registration messages similar to:

```text
success register cpu dai0 driver
```

(The specific index and `i2s` node number are subject to the on-board `dmesg`.)

### Adjusting Debug Logs

```bash
echo "8 4 1 7" > /proc/sys/kernel/printk
echo -n "file hobot-cpudai-super.c +p" > /sys/kernel/debug/dynamic_debug/control
echo -n "file hobot-i2s-super.c +p" > /sys/kernel/debug/dynamic_debug/control
echo -n "file hobot-platform-super.c +p" > /sys/kernel/debug/dynamic_debug/control
echo -n "file pcm_lib.c +p" > /sys/kernel/debug/dynamic_debug/control
```

### ALSA procfs Nodes

Mount directory: `/proc/asound`.

| Node | Purpose |
|---|---|
| `/proc/asound/cards` | List of registered sound cards |
| `/proc/asound/pcm` | List of PCM stream devices |
| `/proc/asound/cardX/pcmYc/sub0/hw_params` | Sampling rate, bit width, channels, period/buffer after the stream is opened |
| `/proc/asound/cardX/pcmYc/sub0/sw_params` | `start_threshold`, `stop_threshold`, etc. |
| `/proc/asound/cardX/pcmYp/sub0/status` | Stream status, whether `hw_ptr`/`appl_ptr` are advancing |

After the PCM stream is opened, view under `/proc/asound/cardX/pcmY[c,p]/sub0/` (`X` is the sound card number, `Y` is the device number, and `c`/`p` means capture/playback).

`hw_params` example (`cat /proc/asound/card0/pcm0c/sub0/hw_params`):

```text
root@ubuntu:/proc/asound/card0/pcm0c/sub0# cat hw_params
access: RW_INTERLEAVED
format: S16_LE
subformat: STD
channels: 2
rate: 48000 (48000/1)
period_size: 1024
buffer_size: 4096
```

`sw_params` example (`cat /proc/asound/card0/pcm0c/sub0/sw_params`):

```text
root@ubuntu:/proc/asound/card0/pcm0c/sub0# cat sw_params
tstamp_mode: ENABLE
period_step: 1
avail_min: 1
start_threshold: 1
stop_threshold: 40960
silence_threshold: 0
silence_size: 0
boundary: 4611686018427387904
```

When `start_threshold` is too large, the delay from starting playback to sound output becomes longer, and very short sounds may not be heard; `stop_threshold` is used to determine whether an xrun is triggered (an overrun is triggered when the available space exceeds this threshold).

The `status` example (`cat /proc/asound/card0/pcm0c/sub0/status`) can show the substream status (`running`, `xrun`, etc.) and `hw_ptr`/`appl_ptr`. If interrupts are not triggered normally after starting the test and data transfer stalls, these two pointers stop updating.

### xrun Troubleshooting

Playback **underrun** and recording **overrun** cause intermittent sound, popping, or `pcm_read`/`pcm_write` returning **-32**.

Troubleshooting approach:

1. Exclude storage I/O impact: write recording data to a ramdisk or discard it to the null device; reference commands:

```bash
# Write to ramdisk
mkdir -p /data/audio_test
tinycap /data/audio_test/test.wav

# Write to the null device (for troubleshooting only, not a long-term solution)
tinycap /dev/null
```

The above commands are only used to determine whether xrun is caused by storage I/O time consumption and are not a root-cause fix.

2. Run application-layer read/write and file I/O in separate threads, with a ring buffer in between (the ring buffer size can be adjusted as needed). Taking recording as an example: `pcm_read` writes to the ring buffer, and the file-writing thread reads from the ring buffer; as long as the file-writing blocking time does not exceed the ring buffer capacity, xrun can be avoided.

3. Enable xrun debugging. If `/proc/asound/cardX/pcmY[c,p]/xrun_debug` does not exist, enable it in the kernel configuration, then recompile and flash:

```text
CONFIG_SND_PCM_XRUN_DEBUG=y
CONFIG_SND_VERBOSE_PROCFS=y
CONFIG_SND_DEBUG=y
```

Writing `3` to `xrun_debug` enables basic debugging and stack printing, used to check whether the PCM stream has stopped abnormally:

```bash
# The node is located in the stream directory (pcmYc is the capture stream, pcmYp is the playback stream; for the exact number, refer to ls /proc/asound/cardX/)
# Taking the S100 board s100snd2 sound card as an example, its playback stream is pcm1p:
echo 3 > /proc/asound/card0/pcm1p/xrun_debug
```

Mitigation: raise thread priority, increase `period_size`, and use asynchronous I/O.

### Pins and Clocks

When the sound card is registered but there is no sound or the waveform is abnormal, measure I2S **MCLK/BCLK/LRCK/DATA** with an oscilloscope; check whether the master/slave mode and `mclk_set` in the DTS match the Codec datasheet. When the Codec is a Slave, the host-side BCLK/LRCLK must be output stably; otherwise noise or recording abnormalities easily occur.

## FAQ

### open Device Fails or Sound Card Cannot Be Found

**Cause**: Kernel modules are not loaded, the card/device number is wrong, the DTS `status` is not `okay`, or I2C is not working.

Common error example:

```text
Unable to open PCM device (cannot open device '/dev/snd/pcmC0D3c': No such file or directory)
```

When the sound card is not loaded, `arecord -l` may show:

```text
arecord: device_list:274: no soundcards found...
```

**Solution**: Load the modules as described in "Kernel Stage"; use `arecord -l` / `aplay -l` to confirm the device number; on the S100, first run `i2cdetect -y -r 5` to confirm the Codec.

### cannot set hw params: Unknown error -22

**Cause**: The sampling rate, format, or channel count exceeds the intersection of the ranges supported by the I2S and Codec drivers' `snd_soc_dai_driver`.

Common error example:

```text
Unable to open PCM device (cannot set hw params: Unknown error -22)
```

**Solution**: Query the capabilities with `arecord --dump-hw-params -Dhw:x,y`, then specify `-f`/`-c`/`-r` again.

### Opening the Device Does Not Respond

**Cause**: The same PCM device is occupied; ALSA allows only one open at a time.

**Solution**: Confirm there are no leftover `arecord`/`aplay` processes.

### pcm_read/pcm_write Returns -5

**Cause**: DMA or interrupt abnormality.

**Solution**: Increase dynamic_debug (see "Adjusting Debug Logs"); `dmesg` or the terminal may show:

```text
write error (DMA or IRQ trouble?)
```

The print above indicates that no valid interrupt was generated; check the register configuration and hardware connection.

### pcm_read Returns -16

<DocScope products="RDK S100">

**Cause**: The clock is suddenly lost or the link is interrupted in Slave mode (S100 acting as Slave for recording).

</DocScope>

<DocScope products="RDK S600">

**Cause**: The clock is suddenly lost or the link is interrupted in Slave mode (S600 acting as Slave for recording).

</DocScope>

### Recording Is All Zeros or No Sound During Playback

**Cause**: I2S clock is not output, the Codec is not initialized, the playback path is not opened (`HP` is commonly off on the S100), or the power amplifier is not enabled.

**Solution**: Troubleshoot in the following order:

1. Measure whether the I2S clock line frequency is normal with an oscilloscope, and whether the DATA line outputs data.
2. If the clock frequency does not meet expectations, or a clock signal remains at a low level, check whether the I2S register configuration meets expectations (master/slave mode, clock ratio, etc.).
3. If the I2S side is normal, play a sine wave and measure the Codec-side analog output; if there is no output, confirm whether the Codec clock ratio configuration matches the hardware interface (J5 on the S100 Audio HAT) and whether the clock ratio on the S100 side is within the Codec's supported range.
4. If the Codec analog output is normal, check whether the pin amplitudes of the power amplifier chip are normal.

Software side: on the S100, run `amixer sset 'HP' on` before playback; for more command examples, see [Audio Application](../../03_Demos/01_peripheral/03_audio.md).

### Recording/Playback Noise

**Cause**: When the Codec is a Slave, BCLK/LRCLK and the Codec internal clock are not from the same source; grounding or routing issues.

**Solution**: Confirm clock synchronization and `dai-format`; check the analog link.

<DocScope products="RDK S100">

### Daughter Board Stacked but arecord -l Shows No Device

**Cause**: Hardware connection alone is not enough; the sound card `.ko` is not loaded, or the PCM DIP switch is still on the Wi-Fi side.

**Solution**: Switch the PCM DIP switch; `modprobe` the four modules in order; for the distinction from "only I2C can scan the address", see [Audio Application — Environment Preparation](../../03_Demos/01_peripheral/03_audio.md#environment-preparation).

</DocScope>

<DocScope products="RDK S600">

### No Built-in Sound Card at Factory

**Cause**: The Codec is not soldered on board; `i2s0`/`i2s3` are disabled by default.

**Solution**: Connect a USB sound card, or a 14-pin I2S daughter board + the module loading process above; do not occupy `hsi_pcm1` simultaneously with the SPI1 overlay.

</DocScope>
