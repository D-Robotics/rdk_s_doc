---
sidebar_position: 7
title: "Troubleshooting"
description: "Fault localization for V4L2 mode: driver, node, link and data layer checks, symptom index and dmesg keywords"
---

# Troubleshooting

## Overview

This chapter organizes fault localization into four layers — driver, node, link, data — and summarizes common symptoms, dmesg keywords and the information to collect before reporting. The troubleshooting tables at the end of each chapter cover errors specific to that operation; this chapter provides the cross-cutting entry point.


## Localization approach

Check four layers in order — driver, node, link, data — and move to the next layer only when the current one is healthy. When a layer fails, fix that layer first.

| Layer | Command | Healthy criteria | On failure |
| --- | --- | --- | --- |
| Driver | `lsmod \| grep -E "vid_v4l2\|v4l2_cim"` | All seven V4L2 modules loaded, no HBN modules | Reload in order per [Switching to V4L2 Mode](./mode_switch.md) |
| Node | `ls /dev/video*`, `v4l2-ctl --list-devices` | `vs-video*` nodes present | Scene not applied or entity missing, see [Selecting a Scene and Locating Nodes](./scene_and_nodes.md) |
| Link | `media-ctl -p` | Capture node has `[ENABLED]` links, count greater than 0 | Scene parameter or entity name wrong; reload `vid_v4l2` |
| Data | `v4l2-ctl -d /dev/videoN --get-fmt-video`, then capture | Format matches the sensor output, frames arrive | See the symptom index below |

Switching between HBN and V4L2 is all-or-nothing: when a half-switched state appears (some modules HBN, some V4L2), reboot the board and repeat the steps in [Switching to V4L2 Mode](./mode_switch.md).

## Symptom index

| Symptom | Layer | Action |
| --- | --- | --- |
| No `/dev/video*` after loading | Driver | Front-end modules missing or wrong order; `vid_v4l2` must be last |
| Nodes present, link count is 0 | Link | No `scene`/`scene_table` passed, or an entity name is wrong |
| `--get-fmt-video` returns `Invalid argument` | Data | No module connected or sensor driver not loaded; format not established |
| `STREAMON` returns `Remote I/O error` | Link | Sensor failed to start streaming: check `dmesg` for that sensor's `s_stream` log and serdes register read errors (such as `max96717f_read_reg: error`, `serdes wiring failed`), and verify module power and the GMSL link |
| `DQBUF` blocks forever | Link | No frames upstream: check sensor power, MIPI link and whether `isp_service` runs; for I2C and MIPI level debugging see the [camera sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq) |
| Image entirely black or green | Data | Exposure not converged (increase `--stream-skip`), lens covered, or sensor init failed |
| Image shifted, torn or striped at the edges | Data | Decoding with a line width other than the reported `Bytes per Line` |
| Wrong colors (green or purple cast) | Data | Exposure or white balance not converged; RAW node read directly without demosaicing |
| Frame rate below expectation | Data | `isp_service` not running (RAW sensor), multi-channel over bandwidth, or downstream processing blocks buffer requeue |
| Channels not time-aligned | Data | Align with `v4l2_buffer.timestamp` or metadata timestamps, not application receive times |
| GDC correction shifted | Data | Input/output stride mismatch, see [Using GDC Distortion Correction](./gdc.md) |
| `rmmod` never returns | Driver | Deserializer unload blocked (observed with `max96712`): reboot and repeat |
| System reboots while unloading `vid_v4l2` | Driver | A capture instance is still open; stop all capture programs first |

## dmesg keywords

```bash
dmesg | grep -iE "vid_v4l2|vs-video|scene_table|link :|mipi|cim|isp|sensor"
```

| Keyword | Meaning |
| --- | --- |
| `total scene_table:...` | The scene string actually passed at load time |
| `scene_table: num_link N` | Number of parsed links; compare with the `[ENABLED]` count of `media-ctl -p` |
| `link :` | Link creation record per link; printed before the entity lookup, also for missing entities |
| `close sensor failed` repeating | Sensor close failed; the loaded sensor driver usually does not match the connected module; see the [camera sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq) for further debugging |
| `camera_init_result ... invalid wake` | Sensor not woken up; check module power and the I2C link |
| `init_fmt ...` | Format decision after every `S_FMT` (dimensions, stride, buffer size) |
| `calb_load ... timeout` | ISP calibration load timeout; running without calibration causes wrong colors |
| `hs reception check error` | MIPI high-speed reception error; check the lane rate and sensor output config |

When the log level hides the details, reproduce the problem once and read the tail:

```bash
dmesg | tail -50
```

## Information to collect before reporting

Attach the following when reporting a problem; it shortens localization significantly:

```bash
uname -r                                  # kernel and image version
cat /etc/os-release 2>/dev/null | head -3
lsmod | grep -E "v4l2|hobot"              # current module state
cat /sys/module/vid_v4l2/parameters/scene
cat /etc/modprobe.d/vid_table.conf 2>/dev/null
dmesg > /tmp/dmesg.log
media-ctl -p > /tmp/media.txt
v4l2-ctl -d /dev/videoN --get-fmt-video   # the failing node
```

Include the `scene` or `scene_table` string in use, the reproduction command and the expected behavior.

## Module status and logs

### sysfs status nodes

Processing modules expose status nodes under their platform device directories; locate them by name:

```bash
find /sys/devices/platform -name regdump -o -name loading -o -name hw_timeout 2>/dev/null
```

| Module | Nodes | Content |
| --- | --- | --- |
| YNR | `hw_timeout`, `regdump`, `ynr_hblank`, `ynr_vblank` | Timeout count, register snapshot, blanking |
| PYM | `regdump`, `pym_capability` | Register snapshot, capabilities |
| GDC | `loading`, `regdump` | Hardware load, register snapshot |
| ISP | `loading`, `v3a`, `isp_hblank` | Hardware load, 3A firmware version, blanking |

`loading` reads out as a percentage.

### Debug facilities not available in V4L2 mode

- The HBN `cim_stat` nodes do not exist in V4L2 mode; use the CIM configuration line in `dmesg` and the `media-ctl -p` topology instead
- The `status` and `param` nodes under `/sys/class/vin/mipi_host*` come from the separate debug module `hobot_mipidbg`, which depends on the HBN `hobot_mipicsi`; loading it in V4L2 mode brings the HBN front end back and breaks the current stack. Do not load `hobot_mipidbg` in V4L2 mode; debug MIPI issues with `dmesg` and `media-ctl -p`

### Enabling verbose driver logs

Dynamic debug is enabled in the kernel; turn logs on per source file:

```bash
echo 'file video_com.c +p' > /proc/dynamic_debug/control     # format negotiation
echo 'file v4l2_mipi_csi.c +p' > /proc/dynamic_debug/control # MIPI configuration
dmesg | tail -30
```

Turn a file off with `-p`. Tunable per-module parameters are listed under `/sys/module/<module>/parameters/`; reading them confirms the current values.
