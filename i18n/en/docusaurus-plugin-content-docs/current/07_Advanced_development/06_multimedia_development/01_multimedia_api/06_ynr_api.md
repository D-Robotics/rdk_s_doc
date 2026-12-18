---
sidebar_position: 6
title: "Video Noise Reduction - YNR"
description: "RDK S100/S600 YNR (video noise reduction) module"
---

# Video Noise Reduction - YNR

## Overview

YNR stands for Y (Luma) Noise Reduction, i.e. luma noise reduction, and is an independent IP in the VPS subsystem. It complements the ISP function and is chained after the ISP and before the PYM to perform 2D / 3D noise reduction on the image.

Image noise reduction is divided into two types: 2DNR and 3DNR.

2DNR is spatial noise reduction, which only uses image information within the current frame to apply stronger low-pass filtering to flat areas and pixels with large motion. The stronger the noise reduction, the cleaner the picture; excessive noise reduction causes image blur. Noise reduction algorithms can be divided into many types according to their implementation principles, such as linear/nonlinear and spatial/frequency domain; the frequency domain further includes wavelet transform, Fourier transform, or other transforms.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/ynr/ynr-dnr-flow.png" alt="Basic flow of image noise reduction (noisy image → identify noise → suppress noise → high-quality image)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

3DNR is temporal noise reduction. Its main idea is to use the temporal correlation of multiple frames to achieve noise reduction, using the correlation of image content between adjacent frames and the non-correlation of noise to enhance the image signal and cancel the noise signal. It works very well on static scenes, but excessive noise reduction causes trailing or ghosting in the image.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/ynr/ynr-3dnr.png" alt="Principle of 3DNR temporal noise reduction (multi-frame fusion: historical frames for static areas, current frame for moving areas)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

As shown in the figure above, the output of the current frame is used together with the next frame as input, fused according to the detected motion (motion information of the image) of the two frames to produce the output of the second frame. In static areas the historical frame contributes more, and in moving areas the current frame contributes more, and so on.

In simple terms, using only information from the same frame is 2D noise reduction; using information from preceding and following frames is 3D noise reduction.

## Hardware Block Diagram

The video path consists of multiple CPEs (Camera Process Engines). Each CPE consists of MIPI RX + CIM + ISP + YNR + PYM chained into a continuous online processing unit. YNR is chained after the ISP and before the PYM: the upstream ISP outputs the image to YNR for noise reduction, and after YNR finishes processing it passes it to the downstream PYM for further processing.

YNR is an optional noise reduction stage — when chained, it follows the `ISP → YNR → PYM` fully online link; without YNR, outputting directly via `ISP → PYM` is also possible. The path block diagram is as follows:

:::doc_scope{products="RDK S100"}
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/ynr/video-path-hw.png" alt="S100 video path hardware block diagram (Sensor → MIPI RX → CIM → ISP → YNR → PYM + AXI bus)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **YNR**: 1 (YNR1), supporting 2DNR / 3DNR.
- **Link**: only the ISP1 downstream of the CPE1 path can be directly connected to YNR, following the `ISP1 → YNR1 → PYM1` fully online link.
:::

:::doc_scope{products="RDK S600"}
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/ynr/s600-video-path-hw.png" alt="S600 video path hardware block diagram (Sensor → MIPI RX → CIM → ISP → YNR → PYM + AXI bus)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **YNR**: 4 (YNR0 ~ YNR3), supporting only the `isp-online-ynr-online-pym` scenario.
- **2D/3DNR**: YNR0 ~ YNR2 support only 2DNR, and YNR3 supports 2DNR & 3DNR.
:::

## YNR Working Modes

YNR currently supports only online mode: both 2DNR and 3DNR operate in this mode. For 3DNR temporal noise reduction, YNR downloads and retrieves buffers from DDR to compare historical frames; this buffer is not exposed to users and is used only by YNR itself.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/ynr/ynr-online-ddr.png" alt="YNR online mode data flow (3DNR retrieves historical frames from DDR for temporal noise reduction)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

## YNR Hardware Specifications

:::doc_scope{products="RDK S100"}
- **Connection**: only ISP1 is connected to YNR, ISP0 is not; and YNR can only be enabled when the ISP is processing online.
- **Maximum resolution**: supports only 2048 × 2048 (single-frame processing takes about 1ms; multiple channels can be time-division multiplexed to meet multi-camera needs). Larger resolutions (such as 4K sensors) are not supported and will cause screen artifacts.
- **Enabling recommendation**: customers with human-vision requirements must enable YNR, at minimum 2DNR.
:::

:::doc_scope{products="RDK S600"}
- **YNR**: 4 (YNR0 ~ YNR3), supporting only the `isp-online-ynr-online-pym` scenario.
- **2D/3DNR**: YNR0 ~ YNR2 support only 2DNR, and YNR3 supports 2DNR & 3DNR.
- **Maximum resolution**: YNR0 ~ YNR2 support up to 5696 × 5696, and YNR3 supports up to 4096 × 4096.
:::

For the YNR function to take effect, enable the `nr2d_en` / `nr3d_en` parameters in the configuration file.

## API List

YNR is a vnode under the HBN framework. For quick development and verification of YNR, refer to the `single_pipe_vin_isp_ynr_pym_vpu` example; the selected sensor needs `ynr_attr` configured in `vp_sensor_config_t`, as follows (using sc230ai as an example):

```c
vp_sensor_config_t sc230ai_linear_1920x1080_raw10_30fps_1lane = {
	.chip_id_reg = 0x3107,
	.chip_id = 0xcb34,
	.sensor_i2c_addr_list = {0x30,0x32},
	.sensor_name = "sc230ai-30fps",
	.config_file = "linear_1920x1080_raw10_30fps_1lane.c",
	.camera_config = &sc230ai_camera_config,
	// .deserial_config = NULL,
	.vin_ichn_attr = &sc230ai_vin_ichn_attr,
	.vin_node_attr = &sc230ai_vin_node_attr,
	.vin_attr_ex = &sc230ai_vin_attr_ex,
	.vin_ochn_attr = &sc230ai_vin_ochn_attr,

	.isp_attr      = &sc230ai_isp_attr,
	.isp_ichn_attr = &sc230ai_isp_ichn_attr,
	.isp_ochn_attr = &sc230ai_isp_ochn_attr,
	.ynr_attr = &sc230ai_ynr_attr,
	.pym_config = &sc230ai_pym_config,
};
```

The `sc230ai_ynr_attr` pointed to by `.ynr_attr` is the YNR configuration, corresponding to `ynr_init_attr` in the "Data Structures" section.

In addition to the sensor configuration, the creation, attribute setting, and data flow binding of the YNR node itself are done through the following HBN framework interfaces (`hbn_vnode_*` / `hbn_vflow_*`), in order of use. These are common interfaces shared by all hardware modules; for complete documentation, see [Base Framework - HBN](/Advanced_development/multimedia_development/multimedia_api/hbn_api):

| Function | Description |
| --- | --- |
| `hbn_vnode_open` | Initialize the module, open the device node, and return the vnode handle (YNR uses `HB_YNR`) |
| `hbn_vnode_set_attr` | Set the module's basic attributes (YNR uses `ynr_init_attr`) |
| `hbn_vnode_set_ichn_attr` | Set the module's input channel attributes |
| `hbn_vnode_set_ochn_attr` | Set the module's output channel attributes |
| `hbn_vnode_set_ochn_buf_attr` | Set the output channel buffer attributes (allocate reference frame buffers for 3DNR) |
| `hbn_vflow_create` | Create a vflow and return the vflow handle |
| `hbn_vflow_bind_vnode` | Bind two modules so that data frames automatically flow from the source module to the destination module |
| `hbn_vflow_start` | Start the vflow; all vnodes in the flow are started |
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

- [IN] hb_vnode_type vnode_type: vnode type; YNR uses `HB_YNR`
- [IN] uint32_t hw_id: hardware ID of the module
- [IN] int32_t ctx_id: context ID of the module; you can specify a context ID value or set it to AUTO_ALLOC_ID to let the SDK allocate it automatically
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

Set the module's basic attributes. YNR's `attr` is `ynr_init_attr` (see "Data Structures").

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] void *attr: pointer to the module's basic attribute struct; YNR uses `ynr_init_attr`

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vnode_set_ichn_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_ichn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, void *attr);
```

**Description**

Set the module's input channel attributes. YNR's `attr` is `hobot_ynr_channel_input_config`, usually set once each for channel 0 and channel 1.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ichn_id: input channel ID of the module
- [IN] void *attr: pointer to the input channel attribute struct; YNR uses `hobot_ynr_channel_input_config`

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vnode_set_ochn_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_ochn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, void *attr);
```

**Description**

Set the module's output channel attributes. YNR's `attr` is `hobot_ynr_channel_output_config`.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ochn_id: output channel ID of the module
- [IN] void *attr: pointer to the output channel attribute struct; YNR uses `hobot_ynr_channel_output_config`

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vnode_set_ochn_buf_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_ochn_buf_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, hbn_buf_alloc_attr_t *alloc_attr);
```

**Description**

Set the output channel buffer attributes. When 3DNR is enabled, reference frame buffers need to be allocated additionally.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ochn_id: output channel ID of the module
- [IN] hbn_buf_alloc_attr_t *alloc_attr: buffer allocation attributes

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

The data structures used by YNR are defined in `hbn_ynr_cfg.h` on board.

### ynr_info_t — YNR channel configuration

The YNR configuration structure, filled in by the user.

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| hw_id | uint32_t | 0 | - | - | Which YNR to use, see "Hardware Block Diagram" | Yes |
| link_mode | uint32_t | 0 | 2 | - | Working mode (corresponds to `ynr_init_attr.work_mode`) | Yes |
| slot_id | uint32_t | 0 | 11 | - | Keep consistent with the upstream ISP's slot_id | Yes |
| ch_img_width | uint32_t | 8 | 4096 | - | Image width, multiple of 2 | Yes |
| ch_img_height | uint32_t | 8 | 4096 | - | Image height, multiple of 2 | Yes |
| nr2d_en | uint32_t | 0 | 1 | - | 2D noise reduction switch, 1 enabled / 0 disabled | Yes |
| nr3d_en | uint32_t | 0 | 1 | - | 3D noise reduction switch, 1 enabled / 0 disabled | Yes |
| debug_en | uint32_t | 0 | 1 | - | Debug switch | No |

### ynr_init_attr — YNR set_attr attributes

Used for the `attr` parameter of `hbn_vnode_set_attr`.

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| work_mode | uint32_t | 1 | 2 | - | ynr working mode: 1 = Manual (online link, upstream module sw trigger); 2 = single-channel Online (upstream PYM hardware direct connection) | Yes |
| slot_id | uint32_t | 0 | 7 | - | ynr hardware channel ID | Yes |
| width | uint32_t | 32 | 2048 | - | ynr processing width | Yes |
| height | uint32_t | 32 | 2048 | - | ynr processing height | Yes |
| nr_static_switch | uint32_t | - | - | - | Static noise reduction switch bit combination: `nr3d_en << 1 \| nr2d_en` | Yes |
| in_stride[2] | uint32_t | - | - | - | y stride and uv stride | Yes |
| nr2d_en | uint32_t | 0 | 1 | - | 2dnr enable | Yes |
| nr3d_en | uint32_t | 0 | 1 | - | 3dnr enable | Yes |
| dma_output_en | uint32_t | 0 | 1 | - | dma output enable (dma output must be enabled when 3dnr is enabled) | Yes |
| debug_en | uint32_t | 0 | 1 | - | Whether to enable debug | No |

### hobot_ynr_channel_input_config — input channel configuration

Used for the `attr` parameter of `hbn_vnode_set_ichn_attr`.

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| ch_img_width | uint32_t | 32 | 4096 | - | ynr input width | Yes |
| ch_img_height | uint32_t | 32 | 2160 | - | ynr input height | Yes |

### hobot_ynr_channel_output_config — output channel configuration

Used for the `attr` parameter of `hbn_vnode_set_ochn_attr`.

| Name | Type | Minimum | Maximum | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| ch_nr3d_pix_out_dma_byps | uint32_t | 32 | 4096 | - | dma output count, recommended to be 0 | Yes |
| ch_nr3d_debug_en | uint32_t | 0 | 1 | - | debug switch, recommended to be 0 | Yes |
