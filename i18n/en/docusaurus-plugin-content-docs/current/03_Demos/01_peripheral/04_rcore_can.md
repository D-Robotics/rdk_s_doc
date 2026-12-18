---
sidebar_position: 4
title: "CAN Application"
description: "CAN bus send/receive examples on RDK S100/S600, no system code modification required"
---

# CAN Application

This example demonstrates sending and receiving data over the CAN bus on the RDK development board, without modifying system code. Two approaches are provided on the board: a HAL-based CAN example and a SocketCAN-based example.

:::note
For CAN driver debugging, see [CAN Driver Development](../../07_Advanced_development/11_mcu_development/09_mcu_can.md).
:::

## Environment Preparation

- The development board has RDK OS flashed and booted
- The CAN bus is connected (CAN_H/CAN_L + common ground)
- If using a CAN analyzer, it is connected and the baud rate is configured

## Code Location

On-board path: `/app/Can/`

```text
Can/
├── can_get/         # HAL approach: receive CAN data
├── can_send/        # HAL approach: send CAN data
├── can_multi_ch/    # HAL approach: multi-channel send/receive
├── socketcan/       # SocketCAN approach: stress test (S600 only)
└── can_fast_bidir/  # HAL fast path: dual-port loopback test (S100 only)
```

| Directory | Platform | Key Files | Description |
|------|------|----------|------|
| `can_get/` | S100 / S600 | `canhal_get.c`, `config/` | HAL receive example |
| `can_send/` | S100 / S600 | `canhal_send.c`, `config/` | HAL send example |
| `can_multi_ch/` | S100 / S600 | `main.cpp`, `readme.md`, `run.sh`, `config/` | HAL multi-channel send/receive example |
| `socketcan/` | S600 only | `can_stress.c`, `can_stress.py`, `README.md` | SocketCAN stress test tool |
| `can_fast_bidir/` | S100 only | `can_fast_bidir_test.c`, `can_fast_api_guide.md` | HAL fast-path dual-port loopback test example |

Source code path (`source/hobot-io-samples/debian/app/Can/`):

:::note
The example directories differ slightly between S100 and S600: S100 uses `can_fast_bidir` while S600 uses `socketcan`; the rest (`can_get`/`can_send`/`can_multi_ch`) are the same.
:::

## Build and Run

### HAL Approach

```bash
# Send (target is the IPCF channel name, default bypass; canid is the CAN channel number)
cd /app/Can/can_send
make
./canhal_send bypass 2

# Receive
cd /app/Can/can_get
make
./canhal_get bypass

# Multi-channel
cd /app/Can/can_multi_ch
make
./can_multi_ch
```

Parameter description for the HAL approach examples:

| Example | Usage | Description |
|------|------|------|
| `canhal_send` | `canhal_send <target> <canid>` | `target` is the IPCF channel name (corresponding to `config/ipcf_channel.json`, where `bypass` is configured), and `canid` is the CAN channel number |
| `canhal_get` | `canhal_get <target>` | The receiving side only needs to specify `target` |
| `can_multi_ch` | `can_multi_ch [-t <can_type>] [-l <can_length>] [-n <帧数>]` | `-t`: 0 standard frame / 1 extended frame / 2 FD standard frame / 3 FD extended frame; `-l`: 8 / 64; for example `./can_multi_ch -t 2 -l 64 -n 5` |

### SocketCAN Approach

SocketCAN uses the standard Linux Socket interface and requires no dedicated HAL:

```bash
cd /app/Can/socketcan
make
sudo ./can_stress -i can0 -f 1 -l 64 -t 0x100 -r 0x100 -p 1 -w 1000 -L -D 60
```

A Python version is also available (parameter semantics are the same as the C version):

```bash
sudo python3 can_stress.py -i can0 -f 1 -l 64 -t 0x100 -r 0x100 -p 1 -w 1000 -L -D 60 -S 1
```

:::tip SocketCAN

- The SocketCAN approach is compatible with standard Linux CAN tools (`cansend`, `candump`), with no extra API learning cost.
- Before running, the CAN module must be loaded and the CAN interface configured (e.g. `ip link set can0 ...`); see `socketcan/README.md` for the specific steps and parameters.

:::

## CAN FD Parameter Description

The arbitration phase and data phase of CAN FD can use different bitrates. When configuring the interface, you need to provide both rates and their corresponding sample points; parameters of `can_stress` such as `-f`/`-l` determine whether the test frames use FD format and their data length.

### Interface Configuration

Taking `can0` as an example (from `socketcan/README.md`):

```bash
modprobe can
modprobe can-raw
modprobe flexcan
ip link set can0 down
ip link set can0 type can fd on loopback off bitrate 1000000 sample-point 0.75 dbitrate 5000000 dsample-point 0.75
ip link set can0 up
```

| Configuration Item | Meaning |
|--------|------|
| `bitrate` | Arbitration phase bitrate |
| `sample-point` | Arbitration phase sample point |
| `dbitrate` | Data phase bitrate |
| `dsample-point` | Data phase sample point |
| `loopback off` | Disable loopback and use the real physical bus |

### can_stress Parameters

| Parameter | Meaning |
|------|------|
| `-i <canX>` | CAN interface name, supports multiple interfaces (such as `can0`, `can1`) |
| `-f <0/1>` | Whether to enable CAN FD mode |
| `-l <byte>` | Data length; 64 is recommended for CAN FD |
| `-p <ms>` | Send period; 1 means 1000 fps |
| `-w <us>` | Latency warning threshold; values exceeding it are counted in `ALM_RATIO` |
| `-t <id>` / `-r <id>` | Send / receive CAN ID |
| `-L` | Enable detailed latency log |
| `-S` | Statistics print period |
| `-D <sec>` | Test duration |

## Code Walkthrough

### HAL Approach (`can_get`/`can_send`)

- `canhal_get.c` — calls the CAN HAL interface to initialize the CAN channel and reads CAN frames in a loop
- `canhal_send.c` — calls the CAN HAL interface to initialize the CAN channel and sends CAN frames
- `can_multi_ch/main.cpp` — simultaneous send/receive on multiple channels

### SocketCAN Approach (`socketcan/can_stress.c`)

- Uses the standard Linux Socket API (`socket`/`bind`/`read`/`write`); the CAN controller is mapped to the `can0`/`can1` network interfaces

## Runtime Result

Running the HAL send example `./canhal_send bypass 2` produces the following output (the IPCF channel is initialized successfully; if the peer MCU/receiver is not connected, sending returns an error code):

```text
root@drobot:/app/Can/can_send# ./canhal_send bypass 2
group name is bypass
[INFO][hb_ipcf_hal.cpp] [channel] bypass [ins] 0 [id] 4 init success.
[INFO][hb_ipcf_hal.cpp] [channel] bypass [ins] 0 [id] 4 config success.
[CANHAL][ERROR] HorizonHal_IPCF_Send of id:0 failed, ret is -14
canSendMsgFrame failed ret: -14
Send end, send package total: 1 frame total: 1
```

- After `can_send` sends a CAN frame, the `can_get` side can receive the corresponding data
- In the SocketCAN approach, `candump can0` can be used to verify reception

## FAQ

### Send error canSendMsgFrame failed ret: -14

**Symptom**: The HAL send example outputs `[CANHAL][ERROR] HorizonHal_IPCF_Send ... failed` and `canSendMsgFrame failed ret: -14`.

**Cause**: The peer MCU/receiver is not connected.

**Solution**: Confirm the CAN bus is connected (CAN_H/CAN_L plus common ground), and the receiver is ready.

### SocketCAN Cannot Send or Receive Data Normally

**Symptom**: The SocketCAN example cannot send or receive CAN data normally.

**Cause**: The CAN module was not loaded and the CAN interface was not configured before running.

**Solution**: Load the CAN module and configure the CAN interface first (such as `ip link set can0 ...`); for specific steps and parameters, see `socketcan/README.md`.
