---
title: "Audio Configuration"
sidebar_position: 10
description: "Audio output device selection and basic control"
---

# Audio Configuration

The RDK board requires an audio device to be connected before it can output audio: on the S100, connect the Audio Driver HAT REV2 audio daughter board; on the S600, connect a USB sound card or a 14PIN I2S audio daughter board. Audio can also be output via HDMI when an HDMI display is connected. Select the output device and adjust the volume via the desktop settings or the command line.

**Target readers**: Mode 1 Desktop edition users — developers who need to connect an audio device to output sound.

**Prerequisites**: Connect an audio device according to the product; the system has `alsa-utils` preinstalled, which provides `aplay`, `arecord`, and `amixer`.

**Relation to other modules**: For application-level recording and playback examples, see [Audio Application](../03_Demos/01_peripheral/03_audio.md); for codec and sound card driver debugging, see [Audio Debugging Guide](../07_Advanced_development/04_driver_development/09_driver_audio.md).

## Checking Audio Devices

```bash
aplay -l                  # List playback devices
amixer scontrols          # List adjustable volume controls
```

Measured on RDK S600 (no audio device):

```text
$ aplay -l
aplay: device_list:277: no soundcards found...
$ arecord -l
arecord: device_list:277: no soundcards found...
```

Once an audio device is connected, `aplay -l` will list card/device entries such as `hw:0,0`.

## Selecting the Output Device

On the Desktop edition, select the output device in "Settings → Sound". Command line:

```bash
# List the current default device
pactl info | grep "Default Sink"

# Set the default output (example)
pactl set-default-sink alsa_output.pci-0000_00_01.0
```

Without PulseAudio, use ALSA directly:

```bash
aplay -D hw:0,0 test.wav     # Play on the specified device
```

## Volume Control

```bash
amixer set Master 50%        # Set master volume to 50%
amixer set Master unmute     # Unmute
alsamixer                    # Interactive mixer
```

## Playback Test

```bash
speaker-test -t sine -f 440 -l 1   # Play a 1-second sine test tone
aplay /app/res/assets/chi_sound.wav
```

## FAQ

- **No sound**: Check whether `aplay -l` lists the device; check whether the output is muted (`amixer`); for HDMI audio, you need to select the HDMI sink.
- **USB sound card not recognized**: Verify with `lsusb`, and check the driver loading with `dmesg`.
- **Noise/crackling**: Lower the sample rate, and check the buffer/period settings.

## Verification

- Device list: `aplay -l` lists the playback devices (with an audio device connected, card/device entries such as `hw:0,0` appear; with no device, it reports `no soundcards found`).
- Volume: `amixer scontrols` lists the controllable elements, and `amixer get Master` shows the current volume.
- Playback: `speaker-test -t sine -f 440 -l 1` or `aplay <wav>` producing sound means the output is working.
