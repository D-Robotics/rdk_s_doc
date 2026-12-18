---
sidebar_position: 3
title: "Audio Application"
description: "Functional test methods for the RDK audio module alsa-lib"
---

# Audio Application

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Overview

This example is based on the Linux **ALSA** framework and uses the **alsa-utils** (`arecord` / `aplay` / `amixer`) pre-installed on the board to verify recording, playback, and volume adjustment. There is no standalone Python demo on the board; command-line tools are used directly for testing.

<DocScope products="RDK S100">

The RDK S100 uses the **Audio Driver HAT REV2** audio daughter board (2× ES7210 recording + 1× ES8156 playback), stacked via the 40-pin header; you must complete the **PCM DIP switch** configuration and **load the sound card kernel modules** in order before the system registers the sound card `s100snd2`.

After completing [Environment Preparation](#environment-preparation) and [Load the Sound Card Driver](#load-the-sound-card-driver), running `arecord -l` / `aplay -l` should list the recording and playback devices:

```shell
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

</DocScope>

<DocScope products="RDK S600">

The RDK S600 can connect a **USB sound card** (such as the ReSpeaker XVF3800) or connect an audio daughter board via **14PIN I2S**. After the USB sound card is loaded successfully, `ls /dev/snd` should show `pcmC*D*` nodes.

```shell
root@ubuntu:~# ls /dev/snd
controlC1  pcmC1D0c  pcmC1D0p  seq  timer
```

</DocScope>

:::tip
The sound card number and device number (`hw:x,y`) in the following commands vary with the hardware connection method; refer to the actual output of `arecord -l` / `aplay -l`. When the S100 daughter board is seated but **the sound card driver is not loaded**, `arecord -l` still reports `no soundcards found...` (the same symptom as when the daughter board is not seated; you must distinguish it by combining [Load the Sound Card Driver](#load-the-sound-card-driver) with an I2C5 scan).
:::

## Environment Preparation

<DocScope products="RDK S100">

### Hardware Checklist

| Item | Description |
|------|-------------|
| RDK S100 development board (40-pin) | RDK OS is already flashed |
| Audio Driver HAT REV2 | Waveshare audio daughter board, stacked via the 40-pin header; Codec is ES7210×2 + ES8156 |
| Headphones or speaker (recommended) | Connect to the daughter board playback output; measured on this board, the `HP` control must be turned on for headphone sound |
| Microphone | The daughter board has 4 analog Mic channels built in; an external microphone can also be used |

### Peripheral Connection and DIP Switches

Align and press the Audio Driver HAT REV2 onto the 40-pin header (it is the same daughter board as in [I2C Application](./01_40pin/01_s100/05_i2c.md)):

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/image-rdk_100_funcreuse_40pin_i2c_demo_connect.png" alt="Audio Driver HAT stacked with the 40-pin header" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

For audio functions, the **40-pin PCM and Wi-Fi multiplexing DIP switch** must be switched to the PCM side: **40 PIN DIP switch to the left, PCM DIP switch to the right** (for details, see [Audio Debugging Guide — Connecting the Audio Daughter Board to the Development Board](../../07_Advanced_development/04_driver_development/09_driver_audio.md#connecting-the-audio-daughter-board-to-the-development-board)):

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/driver_development_s100/audio3.png" alt="PCM and Wi-Fi DIP switches" style={{ width: '50%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Pre-Power-On Checks

1. The daughter board is fully seated on the 40-pin header with no floating pins.
2. The PCM DIP switch is set to PCM mode (not Wi-Fi multiplexing).
3. The development board is powered on and has booted to a shell.

### System and Software

- **System**: RDK OS is already flashed, and you can log in as `root@ubuntu`
- **Dependencies**: `alsa-utils` (`arecord`, `aplay`, `amixer`) and `ffmpeg` (generates test audio for the loopback capture test) are pre-installed in the system

After power-on and **before loading the sound card driver**, you can use an **I2C5 scan** to confirm that the daughter board Codec is recognized (**measured on this board**; this only verifies hardware connectivity and does not mean the ALSA sound card is registered):

```shell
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

If the matrix is all `--`, check the seating and the I2C5 DIP switch (see [I2C Application — Environment Preparation](./01_40pin/01_s100/05_i2c.md#environment-preparation)). After `08`/`40`/`42` appear, you also need to perform [Load the Sound Card Driver](#load-the-sound-card-driver) before using `arecord`/`aplay`.

:::info

After completing `modprobe` and loading the sound card driver, running `i2cdetect -y -r 5` again may show `0x08`/`0x40`/`0x42` as **`UU`** (occupied by the driver), which is normal; **perform the pre-check before `modprobe`**, using the numeric addresses as the reference.

:::

</DocScope>

<DocScope products="RDK S600">

### Hardware Checklist (USB Sound Card)

| Item | Description |
|------|-------------|
| RDK S600 development board | RDK OS is already flashed |
| USB sound card | e.g. [ReSpeaker XVF3800](https://wiki.seeedstudio.com/respeaker_xvf3800_introduction), connected via USB |

### Hardware Checklist (14PIN I2S Daughter Board)

| Item | Description |
|------|-------------|
| RDK S600 development board | RDK OS is already flashed |
| I2S audio daughter board | Connected via a 14PIN dupont wire |

**Note**: The 14PIN interface IO is **1.8V**; if the daughter board is 3.3V, level shifting is required before connection. In addition to the I2S/I2C signals, **GND** and **VCC** must also be connected correctly.

### System and Software

- **System**: RDK OS is already flashed, and you can log in as `root@ubuntu`
- **Dependencies**: `alsa-utils` (`arecord`, `aplay`, `amixer`), pre-installed in the system

</DocScope>

## Code Location

There is no standalone audio demo on the board; use the system **alsa-utils** commands directly for testing.

<DocScope products="RDK S100">

| Type | Path / Node |
|------|-------------|
| Recording device | `hw:0,0` → `/dev/snd/pcmC0D0c` (ES7210) |
| Playback device | `hw:0,1` → `/dev/snd/pcmC0D1p` (ES8156) |
| Control node | `/dev/snd/controlC0` |
| Sound card info | `/proc/asound/cards` |

The sound card driver is provided as a kernel module (`.ko`) and must be loaded manually with `modprobe` (see [Load the Sound Card Driver](#load-the-sound-card-driver)).

</DocScope>

<DocScope products="RDK S600">

- The USB sound card device number is subject to `arecord -l` (commonly `hw:1,0`)
- Node directory: `/dev/snd/`

</DocScope>

- SDK audio configuration tool (optional): `hobot-audio-config/audio_gadget/audio_gadget.c`

```text
# The board mainly uses system commands; no preset audio scripts in /app
arecord / aplay / amixer    # alsa-utils, preinstalled in the system
```

## How to Use

<DocScope products="RDK S100">

### Load the Sound Card Driver

The S100 sound card driver **is not loaded automatically at boot by default** (measured on this board after a fresh power-on: the daughter board is seated and I2C5 has recognized `08`/`40`/`42`, but `arecord -l` still reports `no soundcards found...`). The kernel modules must be loaded in the following order:

```shell
root@ubuntu:~# modprobe hobot_cpudai_super
root@ubuntu:~# modprobe snd-soc-es8156
root@ubuntu:~# modprobe snd-soc-es7210
root@ubuntu:~# modprobe hobot_snd_super_ac_fdx_host
```

After successful loading, verify:

```shell
root@ubuntu:~# cat /proc/asound/cards
 0 [s100snd2       ]: s100snd2 - s100snd2
                      s100snd2

root@ubuntu:~# ls /dev/snd/
by-path  controlC0  pcmC0D0c  pcmC0D1p  seq  timer
```

Note: The module loading order is consistent with the [Audio Debugging Guide](../../07_Advanced_development/04_driver_development/09_driver_audio.md); if this step is skipped, subsequent `arecord`/`aplay`/`amixer` commands will not work. After loading, I2C5 scanning may show `UU` (see the note in [Environment Preparation](#environment-preparation)).

</DocScope>

### Confirm Sound Card Devices

List the recording and playback devices and confirm the sound card number and device number:

```shell
root@ubuntu:~# arecord -l
root@ubuntu:~# aplay -l
```

<DocScope products="RDK S100">

Typical S100 mapping:

| Function | `hw` Device | ALSA Device Name | Chip |
|------|-----------|-------------|------|
| Recording | `hw:0,0` | `pcmC0D0c` | ES7210 4CH ADC |
| Playback | `hw:0,1` | `pcmC0D1p` | ES8156 HiFi-1 |

View the sample rates, channels, and formats supported by the hardware (excerpt of **on-board measurements**):

```shell
root@ubuntu:~# arecord --dump-hw-params -Dhw:0,0 2>&1 | grep -E 'CHANNELS|RATE|FORMAT'
FORMAT:  S16_LE S24_LE S32_LE
CHANNELS: [1 16]
RATE: [8000 96000]
```

```shell
root@ubuntu:~# aplay --dump-hw-params -Dhw:0,1 /dev/zero 2>&1 | grep -E 'CHANNELS|RATE|FORMAT'
FORMAT:  S16_LE S24_LE S32_LE
CHANNELS: [1 8]
RATE: [8000 96000]
```

Note: The table above is an excerpt of capability queries (`grep` filtered output); for actual recording/playback, specify parameters within the supported range via `-f`/`-c`/`-r`.

</DocScope>

<DocScope products="RDK S600">

For the USB sound card scenario, you can first confirm that the nodes exist:

```shell
root@ubuntu:~# ls /dev/snd
root@ubuntu:~# arecord -Dhw:1,0 --dump-hw-params
```

</DocScope>

### Record Audio

<DocScope products="RDK S100">

Record a 3 s, 48 kHz, stereo, 16 bit WAV on the recording device `hw:0,0` (**measured on this board**):

```shell
root@ubuntu:~# arecord -Dhw:0,0 -c 2 -r 48000 -f S16_LE -t wav -d 3 test.wav
Recording WAVE 'test.wav' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo

root@ubuntu:~# ls -la test.wav
-rw-r--r-- 1 root root 576044 test.wav
```

Note: `-c`/`-r`/`-f` must be within the [Hardware Capabilities](#confirm-sound-card-devices) range; a 3 s stereo 48 kHz/16 bit file is about **576 KB** (including the WAV header), which can serve as an auxiliary indicator of successful recording.

</DocScope>

<DocScope products="RDK S600">

```shell
root@ubuntu:~# arecord -Dhw:1,0 -c 2 -r 16000 -f S16_LE -t wav -d 10 test.wav
```

</DocScope>

### Play Audio

<DocScope products="RDK S100">

Before playback, turn on the headphone path first (measured on this board: `HP` is `off` by default, see [Adjust Volume](#adjust-volume)), then play the recorded file on `hw:0,1`:

```shell
root@ubuntu:~# amixer sset 'HP' on
root@ubuntu:~# aplay -Dhw:0,1 test.wav
Playing WAVE 'test.wav' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo
```

Note: `aplay` parses the format from the WAV header; if the command reports no error but there is no sound from the headphones, check whether `amixer sget 'HP'` is `off` and whether the `DAC` volume is too low.

</DocScope>

<DocScope products="RDK S600">

```shell
root@ubuntu:~# aplay -Dhw:1,0 test.wav
```

</DocScope>

### Adjust Volume

Query Codec controls:

```shell
root@ubuntu:~# amixer scontrols
root@ubuntu:~# amixer scontents
```

<DocScope products="RDK S100">

Key controls related to playback as measured on this board:

| Control | Default State on This Board | Description |
|------|--------------|------|
| `DAC` | `152/255` (about 60%, -20 dB) | Playback digital volume |
| `HP` | **`Playback [off]`** | Headphone/speaker path switch; **must be turned on before playback** |

Turn on the headphone path and confirm:

```shell
root@ubuntu:~# amixer sset 'HP' on
Simple mixer control 'HP',0
  Capabilities: pswitch pswitch-joined
  Playback channels: Mono
  Mono: Playback [on]

root@ubuntu:~# amixer sget 'DAC'
Simple mixer control 'DAC',0
  Capabilities: pvolume pvolume-joined
  Playback channels: Mono
  Limits: Playback 0 - 255
  Mono: Playback 152 [60%] [-20.00dB]
```

Increase the playback volume as needed:

```shell
root@ubuntu:~# amixer sset 'DAC' 200
```

Note: Control names are subject to the actual output of `amixer scontrols`; on the recording side, controls such as `ADC*_DIRECT_GAIN` are also available to adjust Mic gain.

</DocScope>

### Common Parameter Description

| Parameter | Description |
|------|------|
| `-D hw:x,y` | Specify sound card number `x` and device number `y` |
| `-c` | Number of channels (S100 recording supports up to 16 ch, playback up to 8 ch) |
| `-r` | Sample rate (Hz); S100 supports 8 kHz-96 kHz |
| `-f` | Sample format (`S16_LE` / `S24_LE` / `S32_LE`) |
| `-t` | File type (such as `wav`) |
| `-d` | Recording duration (seconds) |
| `--period-size` | Number of frames processed per interrupt. The derived period size in bytes (frames × bytes per frame) must be a multiple of 64 (PDMA data width is 64 bytes, see [Audio Debugging Guide](../../07_Advanced_development/04_driver_development/09_driver_audio.md#pdma-alignment)) |
| `--buffer-size` | Buffer size |

<DocScope products="RDK S100">

### Audio Loopback Capture Test (Advanced)

The loopback capture signal of the Audio Driver HAT REV2 is mapped to recording channels **7 and 8**. The loopback capture test must use **8-channel, 16 kHz, 16 bit (`S16_LE`)** recording, and the playback file must match the recording parameters in **sample rate, bit depth, and channel count** (the same I2S group must use the same format).

**1. Generate an 8-channel 16 kHz test tone** (**measured on this board**; `ffmpeg` is pre-installed on the board):

```shell
root@ubuntu:~# ffmpeg -y -f lavfi -i 'sine=frequency=1000:duration=3' -ac 8 -ar 16000 -sample_fmt s16 1khz_16k_8ch.wav
```

**2. Turn on the headphone path** (see [Adjust Volume](#adjust-volume)):

```shell
root@ubuntu:~# amixer sset 'HP' on
```

**3. Play and record simultaneously** (both playback and recording are **16 kHz / 8 ch / S16_LE**):

```shell
root@ubuntu:~# aplay -Dhw:0,1 1khz_16k_8ch.wav --period-size=1024 --buffer-size=1024 &
root@ubuntu:~# sleep 0.5
root@ubuntu:~# arecord -Dhw:0,0 -c 8 -r 16000 -f S16_LE -t wav -d 3 8chn_test.wav --period-size=256 --buffer-size=1024
Recording WAVE '8chn_test.wav' : Signed 16 bit Little Endian, Rate 16000 Hz, Channels 8

root@ubuntu:~# wait
root@ubuntu:~# ls -la 8chn_test.wav 1khz_16k_8ch.wav
-rw-rw-rw- 1 root root 768102 1khz_16k_8ch.wav
-rw-r--r-- 1 root root 768044 8chn_test.wav
```

Note: `aplay` must run in the background (`&`) before starting `arecord`; if you only perform 8-channel recording without playback, you can omit steps 1-2 and `aplay` and just run the `arecord` command (**measured on this board**: a 3 s file is about **768 KB**).

After recording, you can open `8chn_test.wav` with a tool such as Audacity and check whether a spectrum around **1 kHz** appears on channels **7 and 8** to verify that loopback capture works properly.

</DocScope>

## Expected Result

<DocScope products="RDK S100">

- **Run command**: load driver → `arecord -Dhw:0,0 -c 2 -r 48000 -f S16_LE -t wav -d 3 test.wav` → `amixer sset 'HP' on` → `aplay -Dhw:0,1 test.wav`
- **Success indicators**: `i2cdetect -y -r 5` shows `08`/`40`/`42`; after `modprobe`, `arecord -l`/`aplay -l` lists `s100snd2`; a `test.wav` of about **576 KB** is generated; `aplay` prints `Playing WAVE` and playback is audible through the headphones
- **Troubleshooting**: `no soundcards found` and devices on I2C5 → `modprobe` not run; I2C5 all `--` → daughter board/DIP switch issue; `aplay` no error but no sound → check whether `amixer sget 'HP'` is `off`; parameter error → compare with `--dump-hw-params`
- **Result preview**: After stacking the Audio Driver HAT REV2, the complete measured session on this board is as follows (including driver loading, I2C5 pre-check, recording, turning on HP, and playback); for hardware, see [Environment Preparation](#environment-preparation)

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

root@ubuntu:~# arecord -l
arecord: device_list:274: no soundcards found...

root@ubuntu:~# modprobe hobot_cpudai_super
root@ubuntu:~# modprobe snd-soc-es8156
root@ubuntu:~# modprobe snd-soc-es7210
root@ubuntu:~# modprobe hobot_snd_super_ac_fdx_host

root@ubuntu:~# i2cdetect -y -r 5
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         UU -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: UU -- UU -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --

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

root@ubuntu:~# arecord -Dhw:0,0 -c 2 -r 48000 -f S16_LE -t wav -d 3 test.wav
Recording WAVE 'test.wav' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo

root@ubuntu:~# ls -la test.wav
-rw-r--r-- 1 root root 576044 test.wav

root@ubuntu:~# amixer sget 'HP'
  Mono: Playback [off]

root@ubuntu:~# amixer sset 'HP' on
  Mono: Playback [on]

root@ubuntu:~# aplay -Dhw:0,1 test.wav
Playing WAVE 'test.wav' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo
```

</DocScope>

<DocScope products="RDK S600">

- **Run command**: `arecord -Dhw:1,0 -c 2 -r 16000 -f S16_LE -t wav -d 10 test.wav`, then `aplay -Dhw:1,0 test.wav` (device numbers are subject to actual conditions)
- **Success indicators**: `ls /dev/snd` shows `pcmC*D*`; `arecord --dump-hw-params` can list the supported channels/sample rates/bit widths; recording generates `test.wav` and playback reports no errors
- **Troubleshooting**: no `/dev/snd` node → check the USB connection or 14PIN wiring; parameter error → refer to `--dump-hw-params` and adjust `-c`/`-r`/`-f`
- **Result preview**: After loading the USB sound card, `ls /dev/snd` should list nodes such as `pcmC*D*`; if the recording/playback commands execute without errors, the path is working normally

</DocScope>

## FAQ

### `no soundcards found...` is displayed but I2C5 has recognized the daughter board

**Cause**: The daughter board hardware connection is normal, but **the sound card kernel modules are not loaded** (symptom measured on this board after a fresh power-on).

**Solution**: First run `i2cdetect -y -r 5` to confirm `08`/`40`/`42`; then perform the four `modprobe` commands as described in [Load the Sound Card Driver](#load-the-sound-card-driver); finally, `arecord -l` should list `s100snd2`.

### No sound card detected (I2C5 is also empty)

**Cause**: The audio daughter board is not seated, has poor contact, or the PCM DIP switch is still on the Wi-Fi side.

**Solution**: Check the seating and DIP switches as described in [Environment Preparation](#environment-preparation); before `modprobe`, the I2C5 scan should show `08`/`40`/`42` (after loading the driver it may become `UU`, which cannot be used to determine that the daughter board is disconnected).

### `aplay` reports no error but there is no sound from the headphones

**Cause**: Measured on this board, the **`HP` control defaults to `off`**, so the headphone path is not enabled; or the `DAC` volume is too low.

**Solution**: Run `amixer sset 'HP' on`; if necessary, run `amixer sset 'DAC' 200`; confirm that the headphones are plugged into the daughter board playback jack.

### Recording or playback parameter error

**Cause**: `-c`/`-r`/`-f` exceed the hardware-supported range, or the WAV format is inconsistent with the command.

**Solution**: Check with `arecord --dump-hw-params -Dhw:0,0` / `aplay --dump-hw-params -Dhw:0,1`; `-f S16_LE` is recommended for recording.

### Parameter write fails or intermittent noise

**Cause**: The period size in bytes derived from `--period-size` does not meet the 64-byte alignment constraint of PDMA (the kernel log shows `is not align to 0x40`), and DMA transfer fails to start.

**Solution**: Choose a `--period-size` / `--buffer-size` for which the period size in bytes (frames × bytes per frame) is a multiple of 64; see the PDMA alignment description in the [Audio Debugging Guide](../../07_Advanced_development/04_driver_development/09_driver_audio.md#pdma-alignment).

<DocScope products="RDK S100">

### No signal on loopback capture channels

**Cause**: 8-channel recording is not used, or the channel count, bit depth, and sample rate of playback and recording are not aligned.

**Solution**: Use an **8-channel, 16 kHz, `S16_LE`** `arecord` (loopback capture is on channels 7 and 8); the playback file must also be **16 kHz / 8 ch / S16_LE** (you can use the `ffmpeg` command above to generate `1khz_16k_8ch.wav`); measured on this board, a 3 s recording is about **768 KB**.

</DocScope>
