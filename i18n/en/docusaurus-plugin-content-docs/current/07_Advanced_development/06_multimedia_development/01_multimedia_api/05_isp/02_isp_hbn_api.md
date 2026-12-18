---
sidebar_position: 2
title: "ISP HBN API"
description: "HBN framework interfaces (hbn_vnode_* / hbn_vflow_*) used for RDK S100/S600 ISP development"
---

# ISP HBN API

## Overview

The interfaces described in this article are those defined by the HBN framework (`hbn_vnode_*` / `hbn_vflow_*`), shared by all hardware modules. As a multimedia submodule using the HBN framework, the ISP also needs these interfaces to create its own vnode node, set the attributes of the vnode node, and bind the vnode node with the upstream vnode and downstream vnode to form a pipeline together — this ensures that the video stream from the upstream module is sent to this module for processing, and the video stream processed by this module is passed to the downstream module for processing.

You can refer to the sample_isp example code to quickly develop an application that controls the ISP; however, it is still recommended to read this document in full — it explains in detail the tips and attribute interpretations for using these interfaces in this module, which will be of great help for advanced development:

- [sample_isp Usage Guide](/Advanced_development/multimedia_development/multimedia_sample/sample_isp)

## API List

The HBN framework interfaces (`hbn_vnode_*` / `hbn_vflow_*`) are shared by all hardware modules; for complete documentation, see [Base Framework - HBN](/Advanced_development/multimedia_development/multimedia_api/hbn_api). The 11 interfaces used for ISP development are listed below in order of use:

| Function | Description |
| --- | --- |
| `hbn_vnode_open` | Initialize the module, open the device node, and return the vnode handle |
| `hbn_vnode_set_attr` | Set the module's basic attributes (ISP uses `isp_attr_t`) |
| `hbn_vnode_set_ichn_attr` | Set the module's input channel attributes (ISP uses `isp_ichn_attr_t`) |
| `hbn_vnode_set_ochn_attr` | Set the module's output channel attributes (ISP uses `isp_ochn_attr_t`) |
| `hbn_vflow_create` | Create a vflow and return the vflow handle |
| `hbn_vflow_bind_vnode` | Bind two modules so that data frames automatically flow from the source module to the destination module |
| `hbn_vflow_start` | Start the vflow; all vnodes in the flow are started |
| `hbn_vnode_getframe` | Retrieve an image from a module output channel (blocking) |
| `hbn_vnode_releaseframe` | Release the image buffer and return it to the output channel |
| `hbn_vflow_stop` | Stop the vflow; all vnodes in the flow are stopped |
| `hbn_vnode_close` | Close the module device node |


## API Description

### hbn_vnode_open

**Function Prototype**

```c
hobot_status hbn_vnode_open(hb_vnode_type vnode_type, uint32_t hw_id, int32_t ctx_id, hbn_vnode_handle_t *vnode_fd);
```

**Description**

Initialize a module, open the module's device node, and return the module's vnode handle.

**Parameters**

- [IN] hb_vnode_type vnode_type: vnode type; each hardware module corresponds to one vnode type, with values such as HB_VIN, HB_ISP, HB_PYM
- [IN] uint32_t hw_id: hardware ID of the module
- [IN] int32_t ctx_id: context ID of the module, a software concept; you can specify a context ID value or set it to AUTO_ALLOC_ID to let the SDK allocate it automatically
- [OUT] hbn_vnode_handle_t *vnode_fd: returns the module's vnode handle

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vnode_set_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_attr(hbn_vnode_handle_t vnode_fd, void *attr);
```

**Description**

Set the module's basic attributes.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] void *attr: pointer to the module's basic attribute struct. The basic attribute struct can be vin_attr_t, isp_attr_t, pym_attr_t, etc., ending with "module name + _attr_t"

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vnode_set_ichn_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_ichn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, void *attr);
```

**Description**

Set the module's input channel attributes.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ichn_id: input channel ID of the module
- [IN] void *attr: pointer to the module's input channel attribute struct, ending with "module name + _ichn_attr_t"

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vnode_set_ochn_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_ochn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, void *attr);
```

**Description**

Set the module's output channel attributes.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ochn_id: output channel ID of the module
- [IN] void *attr: pointer to the module's output channel attribute struct, ending with "module name + _ochn_attr_t"

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vflow_create

**Function Prototype**

```c
hobot_status hbn_vflow_create(hbn_vflow_handle_t *vflow_fd);
```

**Description**

Create a vflow and return the vflow handle.

**Parameters**

- [OUT] hbn_vflow_handle_t *vflow_fd: vflow handle

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vflow_bind_vnode

**Function Prototype**

```c
hobot_status hbn_vflow_bind_vnode(hbn_vflow_handle_t vflow_fd, hbn_vnode_handle_t src_vnode_fd, uint32_t out_chn, hbn_vnode_handle_t dst_vnode_fd, uint32_t in_chn);
```

**Description**

Bind two modules together. After binding, data frames from the src_vnode_fd module automatically flow to the dst_vnode_fd module.

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle
- [IN] hbn_vnode_handle_t src_vnode_fd: vnode handle of the source module
- [IN] uint32_t out_chn: output channel ID of the source module
- [IN] hbn_vnode_handle_t dst_vnode_fd: vnode handle of the destination module
- [IN] uint32_t in_chn: input channel ID of the destination module

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- The vflow must be created first, and the modules must be opened first.

### hbn_vflow_start

**Function Prototype**

```c
hobot_status hbn_vflow_start(hbn_vflow_handle_t vflow_fd);
```

**Description**

Start a vflow. All vnodes contained in the vflow are started.

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- Module vnodes need to have been added to the vflow beforehand.

### hbn_vnode_getframe

**Function Prototype**

```c
hobot_status hbn_vnode_getframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, uint32_t millisecondTimeout, hbn_vnode_image_t *out_img);
```

**Description**

Retrieve an image from a module output channel; this is a blocking interface.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ochn_id: output channel ID of the module
- [IN] uint32_t millisecondTimeout: timeout waiting time
- [OUT] hbn_vnode_image_t *out_img: address of the output image buffer struct

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vnode_releaseframe

**Function Prototype**

```c
hobot_status hbn_vnode_releaseframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, hbn_vnode_image_t *img);
```

**Description**

Release the image buffer; the buffer is returned to the specified output channel.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ochn_id: output channel ID of the module
- [IN] hbn_vnode_image_t *img: address of the image buffer struct

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vflow_stop

**Function Prototype**

```c
hobot_status hbn_vflow_stop(hbn_vflow_handle_t vflow_fd);
```

**Description**

Stop a vflow. All vnodes contained in the vflow are stopped.

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- Use in pairs with hbn_vflow_start.

### hbn_vnode_close

**Function Prototype**

```c
hobot_status hbn_vnode_close(hbn_vnode_handle_t vnode_fd);
```

**Description**

Close the module's device node.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- When the module is chained in a vflow, simply call hbn_vflow_destroy; there is no need to call hbn_vnode_close one by one.


## Data Structures

### hb_vnode_type — vnode type enum

Used for the vnode_type parameter of `hbn_vnode_open` to specify which type of hardware node to create. Used in ISP development:

| Name | Meaning |
| --- | --- |
| HB_VIN | VIN (including CIM) node |
| HB_ISP | ISP node |
| HB_YNR | YNR noise reduction node |
| HB_PYM | PYM node |

For other types (HB_GDC, HB_VSE, HB_N2D, etc.), see `hbn_vpf_data_info.h`.

### isp_cfg_t — ISP configuration container

`isp_cfg_t` is the top-level container for ISP configuration (defined in `hbn_isp_cfg.h`), with the following members:

| Name | Type | Meaning | Required |
| --- | --- | --- | --- |
| isp_attr | isp_attr_t | ISP basic attributes, see below | Yes |
| module_ctrl | isp_module_ctrl_u | Submodule bypass control, see "Data Structures Used by ISP Private Interfaces" | No |
| ochn_attr | isp_ochn_attr_t | Output channel attributes, see below | Yes |
| ichn_attr | isp_ichn_attr_t | Input channel attributes, see below | Yes |
| fb_buf_num | uint32_t | Number of framebuffers | No |

When using it, pass `isp_attr` / `ochn_attr` / `ichn_attr` to `hbn_vnode_set_attr` / `hbn_vnode_set_ochn_attr` / `hbn_vnode_set_ichn_attr` respectively.

### isp_attr_t — ISP basic attributes

Used for `hbn_vnode_set_attr` (the main part of `isp_cfg_t`).

**channel** — which ISP and which channel to use:

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| hw_id | uint32_t | 0 | 1 (S100) / 3 (S600) | - | Which ISP to use, see "Hardware Block Diagram" | Yes |
| slot_id | uint32_t | 0 | 11 | - | Channel slot: online (direct CIM connection) uses 0 to 3, offline (via DDR) uses 4 to 11; each channel must be unique in multi-channel use | Yes |
| ctx_id | int32_t | -1 | - | -1 | Context number; AUTO_ALLOC_ID(-1) is allocated automatically by the library | Yes |

**Main fields**:

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| sched_mode | sched_mode_e | 0 | 2 | 1 | Scheduling mode: 0 = TDMF, 1 = manual time-division multiplexing (commonly used), 2 = passthrough (dedicated direct CIM connection). When chaining YNR / PYM, their work_mode / pym_mode and slot_id must be consistent with the ISP's | Yes |
| work_mode | isp_work_mode_e | 0 | 2 | 0 | Working mode: ISP_WORK_MODE_NOMAL (0, normal, commonly used), TPG / CIM_TPG (test pattern) | Yes |
| hdr_mode | hdr_mode_e | 0 | 7 | - | HDR synthesis mode: LINEAR (0, linear), NATIVE (1, sensor-side synthesis), 2To1/3To1/4To1_LINE (2/4/6) and the corresponding _FRAME (3/5/7) | Yes |
| size | image_size_t | - | 4096 × 2560 | - | Input image width and height, consistent with the sensor output | Yes |
| frame_rate | uint32_t | 0 | 120 | - | Frame rate | Yes |
| isp_sw_ctrl | isp_sw_ctrl_t | - | - | - | Statistics enable switch group, see table below | No |
| algo_state | uint32_t | 0 | 1 | 1 | 2A algorithm master switch: 1 = automatic operation (commonly used), 0 = disabled | Yes |

**isp_sw_ctrl** — statistics enable (enable whichever statistics you want to retrieve):

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| ae_stat_buf_en | uint32_t | 0 | 1 | 0 | AE statistics enable. If not enabled, hbn_isp_get_ae_statistics cannot retrieve data | No |
| awb_stat_buf_en | uint32_t | 0 | 1 | 0 | AWB statistics enable, corresponds to hbn_isp_get_awb_statistics | No |
| ae5bin_stat_buf_en | uint32_t | 0 | 1 | 0 | AE 5bin statistics enable, corresponds to hbn_isp_get_ae5bin_statistics | No |
| ctx_buf_en | uint32_t | 0 | 1 | 0 | ISP context enable | No |
| pixel_consistency_en | uint32_t | 0 | 1 | 0 | Pixel consistency statistics enable | No |

### isp_ochn_attr_t — output channel attributes

Used for `hbn_vnode_set_ochn_attr` (the output part of `isp_cfg_t`).

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| stream_output_mode | isp_stream_output_mode_e | 0 | 1 | - | online direct output switch: STREAM_OUTPUT_MODE_ENABLE (1) / DISABLE (0) | Yes |
| axi_output_mode | isp_axi_output_mode_e | 0 | 21 | - | Output format written to DDR: YUV420 (example value), YUV422, RAW8/10/12/16/24, etc. | Yes |
| output_raw_level | isp_output_raw_level_e | 0 | 5 | - | Which stage's RAW to output: SENSOR_DATA (0, raw sensor data, example value), plus stages after frame stitching, after gamma FE, etc. | Yes |
| buf_num | uint32_t | 0 | - | 3 | Number of output buffers | No |

### isp_ichn_attr_t — input channel attributes

Used for `hbn_vnode_set_ichn_attr` (the input part of `isp_cfg_t`).

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| input_crop_cfg | crop_cfg_t | - | - | No cropping | Input crop configuration: enable = 0 means no cropping | No |

### hbn_vnode_image_t — output image buffer

Used for the `out_img` / `img` parameters of `hbn_vnode_getframe` / `hbn_vnode_releaseframe`:

| Name | Type | Meaning |
| --- | --- | --- |
| info | hbn_frame_info_t | Frame information (frame_id, timestamp, etc.) |
| buffer | hb_mem_graphic_buf_t | Image buffer (width, height, format, stride, plane addresses, etc.) |
| metadata | void* | Additional metadata |

Key fields of `buffer` (`hb_mem_graphic_buf_t`): `width` / `height` are the image width and height, `format` is the pixel format, `stride` / `vstride` are the horizontal / vertical stride, `plane_cnt` is the number of planes, `size[]` is the size of each plane, and `virt_addr[]` / `phys_addr[]` are the virtual / physical addresses of each plane (for the complete definition, see `hb_mem_mgr.h`).
