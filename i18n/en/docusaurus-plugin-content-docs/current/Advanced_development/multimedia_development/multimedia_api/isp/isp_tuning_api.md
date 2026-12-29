---
sidebar_position: 3
title: "ISP Tuning API"
description: "RDK S100/S600 ISP runtime tuning interfaces (hbn_isp_*)"
---

# ISP Tuning API

## Overview

The ISP private interfaces (`hbn_isp_*`, board-side `hbn_api_isp.h`) contain 26 functions in total, which perform runtime tuning and status reading on the ISP **after the stream is started**. They **do not touch the data stream and only control the ISP itself**; they can be used in the same process as data stream control or called independently in a separate process.


## API List

The interface overview is as follows (descriptions follow the original header file comments):

| Function | Description |
| --- | --- |
| `hbn_isp_set_algo` | set isp algo opt mode; set the 2A algorithm switch (auto/manual toggle) |
| `hbn_isp_get_algo` | get isp algo opt mode; get the 2A algorithm switch status |
| `hbn_isp_set_module_control` | control isp modual bypass or not; provides an interface to set whether ISP submodules are bypassed |
| `hbn_isp_get_module_control` | get isp modual bypass status; provides an interface to get whether ISP submodules are bypassed |
| `hbn_isp_get_ae_statistics` | get ae statistics; get the ae statistics data of the current path |
| `hbn_isp_release_ae_statistics` | relese ae statistics; release the obtained ae statistics data of the current path |
| `hbn_isp_get_awb_statistics` | get awb statistics; get the awb statistics data of the current path |
| `hbn_isp_release_awb_statistics` | release awb statistics; release the obtained awb statistics data of the current path |
| `hbn_isp_command` | set isp command with api and value; dynamically set the parameters corresponding to the ISP cmd |
| `hbn_isp_set_context` | set isp context value; dynamically set isp ctx data |
| `hbn_isp_get_context` | get isp context value; dynamically get isp ctx data |
| `hbn_isp_set_ae_info` | set isp ae info value; set isp ae related parameters |
| `hbn_isp_get_ae_info` | get isp ae info value; get isp ae related parameters |
| `hbn_isp_set_awb_info` | set isp awb info value; set isp awb related parameters |
| `hbn_isp_get_awb_info` | get isp awb info value; get isp awb related parameters |
| `hbn_isp_get_version` | get current isp,2a, calibration version; get the current system's ISP version, ISP algorithm version, and calibration parameter version |
| `hbn_isp_get_2a_info` | get isp 2a info value; get isp 2a related parameter information |
| `hbn_isp_get_ae5bin_statistics` | get ae 5bin statustics value; get ae 5bin statistics data |
| `hbn_isp_release_ae5bin_statistics` | release ae 5bin statistics; release ae 5bin statistics data |
| `hbn_isp_get_pixel_consistency` | get pixel consistency; get pixel consistency statistics |
| `hbn_isp_release_pixel_consistency` | release pixel consistency; release pixel consistency statistics |
| `hbn_isp_get_zone_info` | get zone info value; get ae zone area information |
| `hbn_isp_set_hist_thresh_info` | set histgram thresh info; set histogram interval threshold information |
| `hbn_isp_get_hist_thresh_info` | get histgram thresh info; get histogram interval threshold information |
| `hbn_isp_get_command_range` | get command range; get the parameter range of command |
| `hbn_isp_get_hardware_range` | get hardware range; get the parameter range of hardware |


## API Description

The following provides the function prototype, parameters, return value, and compatibility one by one in the order of the "API List":

### hbn_isp_set_algo

**Function Prototype**

```c
extern int32_t hbn_isp_set_algo(hbn_vnode_handle_t vnode_fd, isp_algo_type_e algo_type, opt_mode_e opt_mode);
```

**Description**

set isp algo opt mode; set the 2A algorithm switch (auto/manual)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] isp_algo_type_e algo_type: algo type; algorithm type (such as AE/AWB)
- [IN] opt_mode_e opt_mode: opt mode; switch mode (auto/manual)

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_algo

**Function Prototype**

```c
extern int32_t hbn_isp_get_algo(hbn_vnode_handle_t vnode_fd, isp_algo_type_e algo_type, opt_mode_e *opt_mode);
```

**Description**

get isp algo opt mode; get the 2A algorithm switch status

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] isp_algo_type_e algo_type: algo type; algorithm type (such as AE/AWB)
- [OUT] opt_mode_e *opt_mode: opt mode; switch mode (auto/manual)

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_set_module_control

**Function Prototype**

```c
extern int32_t hbn_isp_set_module_control(hbn_vnode_handle_t vnode_fd, const isp_module_ctrl_u *mod_ctrl);
```

**Description**

control isp modual bypass or not; provides an interface to set whether ISP submodules are bypassed

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] const isp_module_ctrl_u *mod_ctrl: module control value; set whether internal ISP modules are running

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_module_control

**Function Prototype**

```c
extern int32_t hbn_isp_get_module_control(hbn_vnode_handle_t vnode_fd, isp_module_ctrl_u *mod_ctrl);
```

**Description**

get isp modual bypass status; provides an interface to get whether ISP submodules are bypassed

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [OUT] isp_module_ctrl_u *mod_ctrl: module control value; get whether internal ISP modules are running

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_ae_statistics

**Function Prototype**

```c
extern int32_t hbn_isp_get_ae_statistics(hbn_vnode_handle_t vnode_fd, isp_statistics_t *ae_statistics, int32_t time_out);
```

**Description**

get ae statistics; get the ae statistics data of the current path

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] int32_t time_out: timeout value; interface timeout; range:[0, 2147483647],default:3000
- [OUT] isp_statistics_t *ae_statistics: ae statistics; ae statistics data

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_release_ae_statistics

**Function Prototype**

```c
extern int32_t hbn_isp_release_ae_statistics(hbn_vnode_handle_t vnode_fd, isp_statistics_t *ae_statistics);
```

**Description**

relese ae statistics; release the obtained ae statistics data of the current path

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] isp_statistics_t *ae_statistics: ae statistics; ae statistics data

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_awb_statistics

**Function Prototype**

```c
extern int32_t hbn_isp_get_awb_statistics(hbn_vnode_handle_t vnode_fd, isp_statistics_t *awb_statistics, int32_t time_out);
```

**Description**

get awb statistics; get the awb statistics data of the current path

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] int32_t time_out: timeout value; interface timeout; range:[0, 2147483647],default:3000
- [OUT] isp_statistics_t *awb_statistics: awb statistics; awb statistics data

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_release_awb_statistics

**Function Prototype**

```c
extern int32_t hbn_isp_release_awb_statistics(hbn_vnode_handle_t vnode_fd, isp_statistics_t *awb_statistics);
```

**Description**

release awb statistics; release the obtained awb statistics data of the current path

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] isp_statistics_t *awb_statistics: awb statistics; awb statistics data

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_command

**Function Prototype**

```c
extern int32_t hbn_isp_command(hbn_vnode_handle_t vnode_fd, isp_cmd_api_t *cmd_api);
```

**Description**

set isp command with api and value; dynamically set the parameters corresponding to the ISP cmd

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] isp_cmd_api_t *cmd_api: isp cmd api and data vale; the id value of the cmd provided by isp and the corresponding parameters

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_set_context

**Function Prototype**

```c
extern int32_t hbn_isp_set_context(hbn_vnode_handle_t vnode_fd, const isp_context_t *ptx);
```

**Description**

set isp context value; dynamically set isp ctx data

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] const isp_context_t *ptx: store context data point; address corresponding to the isp ctx data, must be allocated in advance by the caller

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_context

**Function Prototype**

```c
extern int32_t hbn_isp_get_context(hbn_vnode_handle_t vnode_fd, isp_context_t *ptx);
```

**Description**

get isp context value; dynamically get isp ctx data

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [OUT] isp_context_t *ptx: store context data point; address corresponding to the isp ctx data, must be allocated in advance by the caller

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_set_ae_info

**Function Prototype**

```c
extern int32_t hbn_isp_set_ae_info(hbn_vnode_handle_t vnode_fd, const ae_info_t *ae_info);
```

**Description**

set isp ae info value; set isp ae related parameters

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] const ae_info_t *ae_info: ae info value; ae info parameters

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_ae_info

**Function Prototype**

```c
extern int32_t hbn_isp_get_ae_info(hbn_vnode_handle_t vnode_fd, ae_info_t *ae_info);
```

**Description**

get isp ae info value; get isp ae related parameters

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [OUT] ae_info_t *ae_info: ae info value; ae info parameters

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_set_awb_info

**Function Prototype**

```c
extern int32_t hbn_isp_set_awb_info(hbn_vnode_handle_t vnode_fd, const awb_info_t *awb_info);
```

**Description**

set isp awb info value; set isp awb related parameters

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] const awb_info_t *awb_info: awb info value; awb parameters

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_awb_info

**Function Prototype**

```c
extern int32_t hbn_isp_get_awb_info(hbn_vnode_handle_t vnode_fd, awb_info_t *awb_info);
```

**Description**

get isp awb info value; get isp awb related parameters

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [OUT] awb_info_t *awb_info: awb info value; awb parameters

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_version

**Function Prototype**

```c
extern int32_t hbn_isp_get_version(hbn_vnode_handle_t vnode_fd, char *isp_ver, char *algo_ver, char *calib_ver);
```

**Description**

get current isp,2a, calibration version; get the current system's ISP version, ISP algorithm version, and calibration parameter version

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [OUT] char *isp_ver: isp system software version
- [OUT] char *algo_ver: 2a algorithm version
- [OUT] char *calib_ver: version number of the tuning parameters; the size must be greater than 100byte

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_2a_info

**Function Prototype**

```c
extern int32_t hbn_isp_get_2a_info(hbn_vnode_handle_t vnode_fd, isp_info_t *isp_info, int time_out);
```

**Description**

get isp 2a info value; get isp 2a related parameter information

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] int32_t time_out: timeout value; interface timeout; range:[0, 2147483647],default:3000
- [OUT] isp_info_t *isp_info: isp 2a info; isp 2a statistics information

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_ae5bin_statistics

**Function Prototype**

```c
extern int32_t hbn_isp_get_ae5bin_statistics(hbn_vnode_handle_t vnode_fd, isp_statistics_t *isp_ae5bin_stats, int32_t time_out);
```

**Description**

get ae 5bin statustics value; get ae 5bin statistics data

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] int32_t time_out: timeout value; interface timeout; range: [0, 2147483647], default: 3000
- [OUT] isp_statistics_t *isp_ae5bin_stats: ae 5bin statistics value; ae5bin statistics data

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_release_ae5bin_statistics

**Function Prototype**

```c
extern int32_t hbn_isp_release_ae5bin_statistics(hbn_vnode_handle_t vnode_fd, isp_statistics_t *isp_ae5bin_stats);
```

**Description**

release ae 5bin statistics; release ae 5bin statistics data

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] isp_statistics_t *isp_ae5bin_stats: ae 5bin statistics value; ae5bin statistics data

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_pixel_consistency

**Function Prototype**

```c
extern int32_t hbn_isp_get_pixel_consistency(hbn_vnode_handle_t vnode_fd, isp_statistics_t *pixel_consistency, int32_t time_out);
```

**Description**

get pixel consistency; get pixel consistency statistics

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] int32_t time_out: timeout value; interface timeout; range: [0, 2147483647], default: 3000
- [OUT] isp_statistics_t *pixel_consistency: pixel consistency; pixel consistency statistics data

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_release_pixel_consistency

**Function Prototype**

```c
extern int32_t hbn_isp_release_pixel_consistency(hbn_vnode_handle_t vnode_fd, isp_statistics_t *pixel_consistency);
```

**Description**

release pixel consistency; release pixel consistency statistics

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] isp_statistics_t *pixel_consistency: pixel consistency; pixel consistency statistics data

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_zone_info

**Function Prototype**

```c
extern int32_t hbn_isp_get_zone_info(hbn_vnode_handle_t vnode_fd, uint8_t type, isp_zone_info_t *zoneinfo);
```

**Description**

get zone info value; get ae zone area information

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] uint8_t type: isp zone type; type of isp statistical information
- [OUT] isp_zone_info_t *zoneinfo: isp zone inof; isp statistical zone range information; range:[0, 15],default:0

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_set_hist_thresh_info

**Function Prototype**

```c
extern int32_t hbn_isp_set_hist_thresh_info(hbn_vnode_handle_t vnode_fd, isp_hist_thresh_info_t *isp_hist_thresh_info);
```

**Description**

set histgram thresh info; set histogram interval threshold information

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] isp_hist_thresh_info_t *isp_hist_thresh_info: isp hist thresh info; isp hist partition threshold parameters; range:[0, 255],default:0

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_hist_thresh_info

**Function Prototype**

```c
extern int32_t hbn_isp_get_hist_thresh_info(hbn_vnode_handle_t vnode_fd, isp_hist_thresh_info_t *isp_hist_thresh_info);
```

**Description**

get histgram thresh info; get histogram interval threshold information

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [OUT] isp_hist_thresh_info_t *isp_hist_thresh_info: isp hist thresh info; isp hist partition threshold parameters; range:[0, 255],default:0

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_command_range

**Function Prototype**

```c
extern int32_t hbn_isp_get_command_range(hbn_vnode_handle_t vnode_fd, uint32_t section, uint32_t command, uint32_t *max, uint32_t *min);
```

**Description**

get command range; get the parameter range of command

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] uint32_t section: api section(not used); api section (currently not actually used)
- [IN] uint32_t command: command value; command parameter
- [OUT] uint32_t *max: ptr max; command max data pointer
- [OUT] uint32_t *min: ptr min; command min data pointer

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0

### hbn_isp_get_hardware_range

**Function Prototype**

```c
extern int32_t hbn_isp_get_hardware_range(hbn_vnode_handle_t vnode_fd, const char *name, uint32_t *max, uint32_t *min);
```

**Description**

get hardware range; get the parameter range of hardware

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode fd; device node fd value of the vnode; range: [0, 2147483647], default: 0
- [IN] const char *name: param name; parameter name
- [OUT] uint32_t *max: ptr max; command max data pointer
- [OUT] uint32_t *min: ptr min; command min data pointer

**Return Value**

zero: Success
less than zero: Fail, return error code

**Compatibility**

HW: Ultra/Super; SW: 1.0.0



## Data Structures

The data structures used by the `hbn_isp_*` interfaces are defined in the board-side `hb_comm_isp.h`; they are described one by one below.

### isp_algo_type_e / opt_mode_e — 2A Algorithm and Switch Mode

The two enums used by `hbn_isp_set_algo` / `hbn_isp_get_algo`.

**isp_algo_type_e**:

| Name | Value | Meaning |
| --- | --- | --- |
| ISP_ALGO_AE | 0 | AE algorithm |
| ISP_ALGO_AWB | 1 | AWB algorithm |

**opt_mode_e**:

| Name | Value | Meaning |
| --- | --- | --- |
| OPT_MODE_AUTO | 0 | Auto |
| OPT_MODE_MANUAL | 1 | Manual |

### ae_info_t — AE Exposure Parameters

Used by `hbn_isp_set_ae_info` / `hbn_isp_get_ae_info`.

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| ae_exposure | uint32_t | 0 | 0xFFFF | FFFF | Exposure value | Yes |
| again | uint32_t | 0 | 255 | 0 | Analog gain | Yes |
| dgain | uint32_t | 0 | 255 | 0 | Digital gain | Yes |
| ispgain | uint32_t | 0 | 255 | 0 | ISP gain | Yes |
| sys_exposure | uint32_t | 0 | 0x7FFF,FFFF | FFFF | System exposure value | Yes |
| status_info_exp_log2 | uint32_t | - | - | - | Exposure logarithm (read-only) | No |
| cur_lux | uint32_t | - | - | - | Current illuminance (read-only) | No |

### awb_info_t — AWB White Balance Parameters

Used by `hbn_isp_set_awb_info` / `hbn_isp_get_awb_info`.

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| rgain | uint32_t | 0 | 4095 | - | Red channel gain (4.8 fixed point, actually applied to the image) | Yes |
| bgain | uint32_t | 0 | 4095 | - | Blue channel gain (4.8 fixed point, actually applied to the image) | Yes |
| cct | uint32_t | 0 | 4095 | - | Color temperature | Yes |

:::note Gain Error
Gains do not use floating-point arithmetic. After a set, a subsequent get may return a value that differs from the set value by less than 2 (for example, set to 100 and read back 99); this is normal behavior.
:::

### isp_statistics_t — Statistics Data Handle

Used by `hbn_isp_get_ae_statistics` / `get_awb_statistics` / `get_ae5bin_statistics` / `get_pixel_consistency` and the corresponding `hbn_isp_release_*`.

| Name | Type | Read/Write | Meaning | Required |
| --- | --- | --- | --- | --- |
| crc_en | HB_BOOL | RW | Internal CRC check switch for statistics | No |
| data | void* | RO | Start address of the statistics data | Yes |
| len | uint32_t | RO | Length of the statistics data (bytes) | Yes |
| frame_id | uint32_t | RO | Frame number corresponding to the statistics | Yes |
| timestamp | uint64_t | RO | Statistics timestamp | Yes |
| buf_idx | uint32_t | RO | Buffer index; the corresponding buffer is returned based on this during release | Yes |

After the buffer obtained by get is no longer used, pass the **same struct** as-is to the corresponding `hbn_isp_release_*` to return it according to `buf_idx`.

### isp_cmd_api_t — Online Tuning Commands

Used by `hbn_isp_command`.

| Name | Type | Read/Write | Meaning | Required |
| --- | --- | --- | --- | --- |
| cmd_type | isp_cmd_type_e | RW | cmd category, see the table below | Yes |
| cmd | isp_cmd_e | RW | Specific command id; for values, see the `isp_cmd_e` enum in `hb_comm_isp.h` | Yes |
| set_value | uint32_t | RW | Written value, range [0, 0xffffffff] | Required when dir=SET |
| dir | isp_cmd_dir_e | RW | Direction: `ISP_CMD_DIR_SET`(0) write / `ISP_CMD_DIR_GET`(1) read | Yes |
| ret_value | uint32_t | RW | Read-back value, range [0, 0xffffffff] | Valid when dir=GET |

**isp_cmd_type_e**:

| Name | Value | Meaning |
| --- | --- | --- |
| ISP_CMD_TYPE_TSELFTEST | 0 | Self-test |
| ISP_CMD_TYPE_TGENERAL | 1 | General |
| ISP_CMD_TYPE_TSENSOR | 2 | Sensor-related |
| ISP_CMD_TYPE_TSYSTEM | 3 | System |
| ISP_CMD_TYPE_TIMAGE | 4 | Image |
| ISP_CMD_TYPE_TALGORITHMS | 5 | Algorithm |
| ISP_CMD_TYPE_TREGISTERS | 6 | Register |
| ISP_CMD_TYPE_TSTATUS | 7 | Status |
| ISP_CMD_TYPE_TISP_MODULES | 8 | ISP submodule |

### isp_module_ctrl_u — Submodule Bypass Control

Used by `hbn_isp_set_module_control` / `hbn_isp_get_module_control`.

A 32-bit union: as a whole it can be read and written via `u32Key`; it is controlled bit by bit through bit fields, and setting each `bitBypass<子模块名>` to 1 makes the corresponding processing stage **bypass (pass through without processing)**. Bit field excerpt:

| Name (Bit Field) | Bit | Meaning | Required |
| --- | --- | --- | --- |
| bitBypassInputFormatter | [2] | bypass input formatting | No |
| bitBypassChannelSwitch | [3] | bypass channel switching | No |
| bitBypassVideoTest | [4] | bypass test pattern | No |
| bitBypassRawFrontend | [5] | bypass RAW front-end processing | No |
| bitBypassDefectPixel | [6] | bypass defect pixel correction | No |
| bitBypassGammaFe | [8] | bypass gamma FE | No |

For the complete bit definitions (more than 30 bits, including digital gain, sinter, demosaic, etc.), see `tag_isp_module_ctrl_u` in `hb_comm_isp.h`.

### isp_context_t — ISP Context Data

Used by `hbn_isp_set_context` / `hbn_isp_get_context`.

| Name | Type | Read/Write | Meaning | Required |
| --- | --- | --- | --- | --- |
| frame_id | uint32_t | RO | Frame number | Yes |
| timestamp | uint64_t | RO | Timestamp | Yes |
| crc16 | uint16_t | RO | CRC16 check value | No |
| ptr | void* | RW | context data buffer address, allocated in advance by the user (max 128KB / LEN_ADDR_ISP) | Yes |
| len | uint32_t | RO | Actual number of bytes of register data | Yes |

### isp_info_t — 2A Comprehensive Information

Used by `hbn_isp_get_2a_info` to query the addresses of AE / AWB / statistics data at once.

| Name | Type | Meaning | Required |
| --- | --- | --- | --- |
| frame_id | uint32_t | Frame number | Yes |
| timestamp | uint64_t | Timestamp | Yes |
| ae_info | ae_info_t | Current AE parameters | Yes |
| awb_info | awb_info_t | Current AWB parameters | Yes |
| isp_context | isp_context_t | context information | Yes |
| ae_ptr | void* | AE statistics data address | Yes |
| ae_5bin_ptr | void* | AE 5bin statistics data address | Yes |
| lumvar_ptr | void* | lumvar data address | Yes |
| awb_ptr | void* | AWB statistics data address | Yes |
| af_ptr | void* | AF data address | Yes |

### isp_zone_info_t — Statistical Zone Partitioning

Used by `hbn_isp_get_zone_info`; returns the `h × v` grid partitioning of statistical zones.

| Name | Type | Meaning | Required |
| --- | --- | --- | --- |
| h | uint8_t | Number of zones in the horizontal direction | Yes |
| v | uint8_t | Number of zones in the vertical direction | Yes |

### isp_hist_thresh_info_t — Histogram Interval Thresholds

Used by `hbn_isp_set_hist_thresh_info` / `hbn_isp_get_hist_thresh_info`.

| Name | Type | Meaning | Required |
| --- | --- | --- | --- |
| hist_01 | uint16_t | Histogram interval 0-1 threshold | Yes |
| hist_12 | uint16_t | Histogram interval 1-2 threshold | Yes |
| hist_34 | uint16_t | Histogram interval 3-4 threshold | Yes |
| hist_45 | uint16_t | Histogram interval 4-5 threshold | Yes |
