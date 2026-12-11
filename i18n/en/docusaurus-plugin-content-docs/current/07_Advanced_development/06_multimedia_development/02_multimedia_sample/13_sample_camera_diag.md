---
sidebar_position: 13
title: "sample_camera_diag User Guide"
description: "Camera diagnostics sample: registers the camera event callback, lists diag nodes and demonstrates fault injection"
---

# sample_camera_diag User Guide

## Overview

`sample_camera_diag` (`camera_event_callback`) exercises the camera framework's diagnostics (diag) path: it registers a camera event callback, starts streaming, enumerates the diag nodes defined by the current camera config, and can inject soft/hard faults by diag id or device type to see whether callbacks report them. Use it to locate camera-chain issues and to self-test diag support.

```mermaid
flowchart LR
    A[Camera Sensor] --> B[VIN capture]
    B --> C[cam_diag framework]
    C --> D[Fault injection<br/>des/poc/ser/snr/txs]
    D --> E[Event callback report]
    C --> F[Diag info dump]
```

## Source code and directory layout

The sample sources are at `/app/multimedia_samples/sample_camera_diag/camera_event_callback`:

```shell
── sample_camera_diag
   └── camera_event_callback
       ├── camera_event_callback.c   # sample main program
       └── Makefile
```

## Build

```shell
cd /app/multimedia_samples/sample_camera_diag/camera_event_callback
make
```

## Running

### How to run

```bash
cd /app/multimedia_samples/sample_camera_diag/camera_event_callback
./camera_event_callback -s 16 -l 1 -m 4 -w 15
```

### Options

Run `./camera_event_callback -h` for the help text and the camera list (the list follows the image version; trust the board output).

| Option | Meaning |
| --- | --- |
| `-s` | Camera index, required |
| `-l` | GMSL camera link port, 0:A 1:B 2:C 3:D, matching the wiring |
| `-m` | MIPI RX the GMSL camera connects to |
| `-d` | Inject a specific diag id (hex); default walks all |
| `-t` | Filter by device type (`list` or `inject`): `des`/`poc`/`ser`/`snr`/`txs`, default all |
| `-w` | Max seconds to wait for callbacks, default 20 |
| `-h` | Show help |

### Sample output

sc233hgsstd camera (S100, deserializer on mipi_rx 4 link 1):

```shell
root@ubuntu:/app/multimedia_samples/sample_camera_diag/camera_event_callback# ./camera_event_callback -s 16 -l 1 -m 4 -w 15
2026/12/11 13:17:23.315 !INFO [main][0715]sensor_index=16 name=sc233hgsstd-30fps config=linear_1920x1080_raw12_30fps_4lane.c
2026/12/11 13:17:23.316 !INFO [create_camera_node][0191]hbn_camera_set_event_callback registered
2026/12/11 13:17:24.115 !INFO [start_camera_stream][0398]hbn_camera_start ok
2026/12/11 13:17:24.115 !INFO [start_camera_stream][0401]wait 5 seconds for diag monitor ready ...
2026/12/11 13:17:29.115 !INFO [run_fault_inject_demo][0593]prepare diag inject ...
2026/12/11 13:17:29.115 !INFO [list_diag_nodes_from_dump][0481]diag nodes (all types):
2026/12/11 13:17:29.115 ERROR [list_diag_nodes_from_dump][0504]current camera config has no diag
2026/12/11 13:17:29.115 !WARN [main][0765]fault inject finished without callback
2026/12/11 13:17:44.116 !INFO [main][0772]done, total callback count=0
```

Notes:

- `hbn_camera_set_event_callback registered`: the event callback registered successfully.
- `hbn_camera_start ok`: streaming started, followed by a 5-second wait for the diag monitor.
- `current camera config has no diag`: no camera config on the current image defines diag nodes, so there is nothing to list or inject (see troubleshooting).

## Troubleshooting

### `current camera config has no diag`

**Symptom**: the callback registers and streaming starts, but the diag listing reports `current camera config has no diag` and `total callback count=0`.

**Cause**: diag nodes are defined per camera config (under `vp_sensors`); none of the configs on the current image define them.

**Fix**: this is the current image state; verify the callback path itself (registration, streaming, waiting) from the sample output. Once a camera with diag nodes is attached, the same command lists the nodes and injects faults.

### `hbn_deserial_attach_to_vin failed`

**Symptom**: starting with a single-eye index of a stereo module (e.g. og05d1sstd) fails and exits.

**Cause**: the two sensors of a stereo module share one GMSL link and must be attached together before VIN can bind; this sample configures one pipe at a time.

**Fix**: verify with a single-sensor module (e.g. sc233hgsstd); for multi-eye modules see [get_multi_isp_data in sample_isp](./03_sample_isp.md).
