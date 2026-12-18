---
sidebar_position: 7
title: "Image Pyramid - PYM"
description: "RDK S100/S600 PYM (pyramid downsampling module)"
---

# Image Pyramid - PYM

## Overview

PYM (Pyramid) is a hardware-accelerated video processing unit in the HBN framework. It performs **scaling and cropping** on the input image in the form of **pyramid layers**: the source image is scaled into multiple outputs of different scales and written to DDR, for multi-scale consumption by algorithms (detection/tracking, etc.), encoding, and other units.

## Hardware Block Diagram

### PYM Video Path

The video path consists of multiple CPEs (Camera Process Engine). Each CPE is formed by MIPI RX + CIM + ISP + YNR + PYM connected in series as a continuous online processing unit. PYM is placed at the end of the path; the key points of the data path are as follows:

- **online input** (directly connected to upstream hardware):
  - YUV sensor scenario: CIM is directly connected to PYM
  - RAW sensor scenario: connected through ISP (optionally YNR)
- **offline input**: read from DDR when not using the online path
- **feedback input**: the user-space program writes the image into the PYM input buffer
- **output**: multi-scale outputs are all written to DDR

<DocScope products="RDK S100">

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/pym/vps_hardware_S100.png" alt="Number and position of S100 PYMs in the Camsys subsystem (3 PYMs: PYM0 / PYM1 / PYM4)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **3** PYMs in total: PYM0 / PYM1 / PYM4
- online connection: the online YUV output of CIM can only be connected to PYM0 / PYM1
- PYM4 supports only offline / feedback

</DocScope>

<DocScope products="RDK S600">

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/pym/vps_hardware_S600.png" alt="Number and position of S600 PYMs in the Camsys subsystem (5 PYMs: PYM0 ~ PYM4)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **5** PYMs in total: PYM0 ~ PYM4
- online connection: the online YUV output of CIM can only be connected to PYM0 ~ PYM3
- PYM4 supports only offline / feedback

</DocScope>

### PYM Layer Structure

PYM layers are divided into three categories, with data progressively downsampled from top to bottom:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/pym/pym_arch.png" alt="PYM hardware features (SRC layer → BL Base 0-4 bilinear downsampling → DS layer ROI output to DDR)" style={{ width: '100%', maxWidth: '1000px', height: 'auto', display: 'block', margin: '0 auto' }} />

| Layer | Count | Description |
| --- | --- | --- |
| SRC layer | 1 | Source image layer, i.e. the original input image |
| BL layer | 5 (BL Base 0-4) | Bilinear downsampling layers (scaling), respectively 1/2, 1/4, 1/8, 1/16, 1/32 of the source image |
| DS layer | Up to 6 | **Output layer**. Each layer freely selects an input layer (SRC or BL0-4), then performs downsampling (scaling ratio ∈ (1/2, 1]) + ROI (cropping), and outputs to DDR |

- Each layer selects one input (the SRC original image or a BL scaled layer); the DS layer then scales and crops the ROI and outputs to DDR
- Because a DS layer can first take a BL layer and then scale it down further, cascading can produce outputs smaller than 1/32 (for example, taking BL4 at 1/32 and scaling down to close to 1/2 gives about 1/64)

For details on the value ranges of each configuration item, see [Data Structures](#data-structures).

## Hardware Specifications

### Platform Specifications

<DocScope products="RDK S100">

| Item | S100 |
| --- | --- |
| PYM instances | 3: PYM0 / PYM1 / PYM4 |
| Processing performance | PYM0 / PYM1: 4K@120fps; PYM4: 4K@90fps |
| online input | PYM4 **does not support** online input; offline / feedback only |

</DocScope>

<DocScope products="RDK S600">

| Item | S600 |
| --- | --- |
| PYM instances | 5: PYM0 ~ PYM4 |
| Processing performance | PYM0 ~ PYM4: 4K@120fps |
| online input | PYM4 does not support online input; offline / feedback only |

</DocScope>

> Note: In software, `hw_id` distinguishes different PYM hardware instances; `hw_id` is the PYM instance number. Valid `hw_id` values correspond one-to-one with the PYM hardware.

### Processing Capabilities

<DocScope products="RDK S100">

| Item | S100 |
| --- | --- |
| Maximum input width × height | 4096 × 4096 |
| Minimum input width × height | 32 × 32 |
| online input format | YUV422 / YUV420 |
| offline input format | YUV420SP (NV12) |
| Output format | YUV420SP (NV12) |
| Scaling range | BL layers have fixed scaling of 1/2, 1/4, 1/8, 1/16, 1/32; DS layers have downscaling ratio ∈ (1/2, 1]; **upscaling is not supported** |
| DS layer output capabilities | 6 independently configurable layers; each layer supports ROI crop, independent UV plane bypass, configurable output stride, and configurable vertical/horizontal phase |

</DocScope>

<DocScope products="RDK S600">

| Item | S600 |
| --- | --- |
| Maximum input width × height | 5696 × 5696 |
| Minimum input width × height | 32 × 32 |
| online input format | YUV422 / YUV420 |
| offline input format | YUV420SP (NV12) |
| Output format | YUV420SP (NV12) |
| Scaling range | BL layers have fixed scaling of 1/2, 1/4, 1/8, 1/16, 1/32; DS layers have downscaling ratio ∈ (1/2, 1]; **upscaling is not supported** |
| DS layer output capabilities | 6 independently configurable layers; each layer supports ROI crop, independent UV plane bypass, configurable output stride, and configurable vertical/horizontal phase |

</DocScope>

> Note: The input width and height must be **2-aligned**, and the input stride must be **16-aligned**. For full value constraints, see [Constraints and Notes](#constraints-and-notes).

## API Call Flow

**Feedback mode (`pym_mode = 3`, offline)** — each frame is actively submitted by the application:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/pym/pym_feedback.png" alt="PYM API call flow (feedback mode)" width="600" />

**vflow link mode (`pym_mode = 1 / 2`, online)** — frames flow in automatically from the previous stage:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/pym/pym_flow.png" alt="PYM API call flow (vflow link)" width="600" />

## Quick Example

For the compilation method, run commands, parameter descriptions, and running results of the complete board-side sample, see the sample topic documents:

- [sample_pym Usage Guide](../02_multimedia_sample/04_sample_pym.md) — PYM offline feedback mode
- [sample_pipeline Usage Guide](../02_multimedia_sample/09_sample_pipeline.md) — complete path of VIN → ISP → PYM / encoding

### Minimal Example

The minimal usage sequence of offline feedback (M2M) mode: 1080p NV12 input, with DS layer 0 enabled to output 720p:

```c
#include <stdio.h>
#include "hbn_vpf_interface.h"
#include "hbn_pym_cfg.h"
#include "hb_mem_mgr.h"

#define AUTO_ALLOC_ID  (-1)   /* Automatically allocated by the framework */

static pym_cfg_t pym_cfg = {
    .hw_id = 0,
    .pym_mode = 3,             /* offline (M2M) mode: input YUV420SP, output YUV420SP */
    .slot_id = 0,
    .output_buf_num = 6,       /* Number of output bufs (bufs fed back in offline mode are allocated per this count) */
    .fb_buf_num = 2,           /* Number of feedback buffers */
    .timeout = 0,
    .chn_ctrl = {
        .src_in_width = 1920,      /* Input width, aligned to 2 */
        .src_in_height = 1080,     /* Input height, aligned to 2 */
        .src_in_stride_y = 1920,   /* Input Y stride, aligned to 16 */
        .src_in_stride_uv = 1920,
        .bl_max_layer_en = 5,
        .ds_roi_en = 0x1,          /* Enable DS layer 0 (bits 0~5 correspond to layers 0~5) */
        .ds_roi_sel = { 0 },       /* Input layer selected for each layer: 0 = SRC */
        .ds_roi_layer = { 0 },     /* Must be 0 when ds_roi_sel = 0 */
        .ds_roi_info = {
            [0] = {
                .start_top = 0, .start_left = 0,
                .region_width = 1920, .region_height = 1080,
                .out_width = 1280, .out_height = 720,  /* Downscale ratio ∈ (1/2, 1] */
                .wstride_y = 1280, .wstride_uv = 1280,
            },
        },
    },
    .magicNumber = 0x12345678, /* Fixed value MAGIC_NUMBER; automatically refilled when submitted by the library, and overwritten if incorrect */
};

int main(void)
{
    hbn_vnode_handle_t pym_fd;
    hbn_buf_alloc_attr_t alloc_attr = {0};
    hbn_vnode_image_t in_img = {0};
    hbn_vnode_image_group_t out_group = {0};
    int32_t ret;

    hb_mem_module_open();

    /* 1. Open the PYM vnode and submit the configuration */
    ret = hbn_vnode_open(HB_PYM, pym_cfg.hw_id, AUTO_ALLOC_ID, &pym_fd);
    if (ret < 0) return ret;

    hbn_vnode_set_attr(pym_fd, &pym_cfg);
    /* Both input and output channels pass the same pym_cfg_t */
    hbn_vnode_set_ichn_attr(pym_fd, 0, &pym_cfg);
    hbn_vnode_set_ochn_attr(pym_fd, 0, &pym_cfg);

    /* 2. Allocate output buffers */
    alloc_attr.buffers_num = pym_cfg.output_buf_num;
    alloc_attr.is_contig = 1;
    alloc_attr.flags = (int64_t)((uint64_t)HB_MEM_USAGE_CPU_READ_OFTEN |
                                 (uint64_t)HB_MEM_USAGE_CPU_WRITE_OFTEN |
                                 (uint64_t)HB_MEM_USAGE_CACHED);
    ret = hbn_vnode_set_ochn_buf_attr(pym_fd, 0, &alloc_attr);
    if (ret < 0) return ret;

    hbn_vnode_start(pym_fd);

    /* 3. Feed back one input frame (NV12).
       in_img.buffer is allocated by hb_mem_alloc_graph_buf and filled with image data;
       flush the cache for both Y/UV planes before sending the frame */
    hb_mem_flush_buf_with_vaddr((uint64_t)in_img.buffer.virt_addr[0],
                                in_img.buffer.size[0]);
    hb_mem_flush_buf_with_vaddr((uint64_t)in_img.buffer.virt_addr[1],
                                in_img.buffer.size[1]);
    hbn_vnode_sendframe(pym_fd, 0, &in_img);

    /* 4. Get a set of multi-layer outputs and return them after processing.
       out_group.buf_group contains image buffers for each DS layer;
       see hb_mem_graphic_buf_group_t in hb_mem_mgr.h for the full definition */
    if (hbn_vnode_getframe_group(pym_fd, 0, 10000, &out_group) == 0) {
        hbn_vnode_releaseframe_group(pym_fd, 0, &out_group);
    }

    /* 5. Clean up */
    hbn_vnode_stop(pym_fd);
    hbn_vnode_close(pym_fd);
    hb_mem_module_close();
    return 0;
}
```

> Note: In online link mode (`pym_mode = 1/2`), omit `hbn_vnode_sendframe` in step 3 and instead use `hbn_vflow_bind_vnode` to bind the online channel of the previous stage (CIM / ISP / YNR) to the PYM input so frames flow in automatically; for the complete link implementation, see sample_pipeline.

## API List

PYM reuses the generic vnode interfaces of HBN and has no private ioctl of its own. The interfaces used in development are listed in order of use (for complete documentation, see [Base Framework - HBN](/Advanced_development/multimedia_development/multimedia_api/hbn_api)):

| Interface | Function |
| --- | --- |
| `hbn_vnode_open` | Open the PYM vnode (`HB_PYM`) |
| `hbn_vnode_set_attr` | Set module basic attributes (PYM uses `pym_cfg_t`) |
| `hbn_vnode_set_ichn_attr` | Set input channel attributes (PYM uses `pym_cfg_t`) |
| `hbn_vnode_set_ochn_attr` | Set output channel attributes (PYM uses `pym_cfg_t`) |
| `hbn_vnode_set_ochn_buf_attr` | Set output channel buffer attributes (allocate output buffers) |
| `hbn_vflow_create` / `hbn_vflow_bind_vnode` / `hbn_vflow_start` | Create a flow, bind the previous stage, and start (see the HBN article) |
| `hbn_vnode_getframe_group` | Get a group of multi-layer outputs (blocking) |
| `hbn_vnode_releaseframe_group` | Return a group of multi-layer outputs |
| `hbn_vnode_sendframe` | Send a frame to the input channel (feedback scenario) |
| `hbn_vflow_stop` / `hbn_vflow_destroy` / `hbn_vnode_close` | Stop the flow and release |

## API Interface Description

As an HBN vnode in the pipeline, PYM has **few standalone function APIs; its main body is configuration structs + HBN vnode calls**:

- Configuration: all concentrated in one `pym_cfg_t` struct (input size, layer selection, per-layer ROI), submitted in one call via `hbn_vnode_set_attr`; hierarchy `pym_cfg_t` → `chn_ctrl_t` → `roi_box_t`, see [Data Structures](#data-structures)
- Interfaces: `hbn_vnode_*` / `hbn_vflow_*` are shared by all hardware modules and located in `libvpf.so`; for complete documentation, see [Base Framework - HBN](/Advanced_development/multimedia_development/multimedia_api/hbn_api)
- Return codes: those actually encountered on PYM are listed in [Common Return Codes](#common-return-codes)

The following subsections share one common convention, which is not repeated section by section:

- **Single `pym_cfg_t` struct**: PYM's `set_attr` / `set_ichn_attr` / `set_ochn_attr` all pass the **same `pym_cfg_t` pointer** (unlike the split structs of VIN/ISP); for the complete field definitions, see [Data Structures](#data-structures).

### hbn_vnode_open

**Function Prototype**

```c
hobot_status hbn_vnode_open(hb_vnode_type vnode_type, uint32_t hw_id,
                            int32_t ctx_id, hbn_vnode_handle_t *vnode_fd);
```

**Description**

Initialize the PYM module, open the module's device node, and return the module's vnode handle. Used in pairs with hbn_vnode_close.

**Parameters**

- [IN] hb_vnode_type vnode_type: vnode type; each hardware module corresponds to one vnode type; for PYM, use HB_PYM (see `hbn_vpf_data_info.h` for the enum definition)
- [IN] uint32_t hw_id: hardware ID of the module, i.e. the PYM instance number. Valid values for S100: 0/1/4; for S600: 0-4
- [IN] int32_t ctx_id: context ID of the module, a software concept; you can specify a context ID value or set it to AUTO_ALLOC_ID to let the SDK allocate it automatically
- [OUT] hbn_vnode_handle_t *vnode_fd: returns the module's vnode handle

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- Writing an instance number that does not exist on the board to hw_id causes opening to fail directly

### hbn_vnode_set_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_attr(hbn_vnode_handle_t vnode_fd, void *attr);
```

**Description**

Set the module's basic attributes; all PYM configuration is concentrated here.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] void *attr: pointer to the module's basic attribute struct; PYM uses pym_cfg_t, see [Data Structures](#data-structures)

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- The magicNumber of pym_cfg_t is fixed to MAGIC_NUMBER (0x12345678); the library automatically refills this field when submitting attributes (the value filled in by the user is overwritten), so you do not need to worry about it
- For field value ranges and alignment requirements, see [Constraints and Notes](#constraints-and-notes)

### hbn_vnode_set_ichn_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_ichn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, void *attr);
```

**Description**

Set the module's input channel attributes. PYM passes pym_cfg_t to this interface, and the channel ID is always 0.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ichn_id: PYM input channel ID, fixed at 0
- [IN] void *attr: pointer to the same attribute struct as in hbn_vnode_set_attr

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vnode_set_ochn_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_ochn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, void *attr);
```

**Description**

Set the module's output channel attributes. PYM passes pym_cfg_t to this interface, and the channel ID is always 0.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ochn_id: PYM output channel ID, fixed at 0
- [IN] void *attr: pointer to the same attribute struct as in hbn_vnode_set_attr

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

### hbn_vnode_set_ochn_buf_attr

**Function Prototype**

```c
hobot_status hbn_vnode_set_ochn_buf_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                         hbn_buf_alloc_attr_t *alloc_attr);
```

**Description**

Set the output channel's buffer attributes; this is the interface that actually initiates output buffer allocation.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ochn_id: output channel ID, fixed at 0
- [IN] hbn_buf_alloc_attr_t *alloc_attr: buffer allocation attributes, including buffers_num / is_contig / flags; buffers_num is generally set to pym_cfg_t.output_buf_num

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- In offline (feedback) mode, feedback buffers are also allocated by default according to this count

### hbn_vnode_getframe_group

**Function Prototype**

```c
hobot_status hbn_vnode_getframe_group(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                      uint32_t millisecondTimeout, hbn_vnode_image_group_t *out_img);
```

**Description**

Get a group of multi-layer pyramid outputs from the output channel (corresponding to each DS layer enabled by chn_ctrl_t); blocking interface.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ochn_id: output channel ID, fixed at 0
- [IN] uint32_t millisecondTimeout: timeout wait time
- [OUT] hbn_vnode_image_group_t *out_img: address of the output image group struct, a group of multi-layer outputs (frame information + `hb_mem_graphic_buf_group_t`)

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- A fetched group must be returned via hbn_vnode_releaseframe_group; otherwise frames cannot be fetched any more once buffers are exhausted
- To fetch only a single layer, use hbn_vnode_getframe; for conditional frame fetching, use hbn_vnode_getframe_group_cond

### hbn_vnode_releaseframe_group

**Function Prototype**

```c
hobot_status hbn_vnode_releaseframe_group(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                          hbn_vnode_image_group_t *img_group);
```

**Description**

Return a group of multi-layer outputs fetched by hbn_vnode_getframe_group; used in pairs with the frame fetch interface.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ochn_id: output channel ID, fixed at 0
- [IN] hbn_vnode_image_group_t *img_group: the output group returned by hbn_vnode_getframe_group

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- If the bufferindex of the returned output group is out of range, -44 (HBN_STATUS_ILLEGAL_BUF_INDEX) is returned
- To return a single layer, use hbn_vnode_releaseframe

### hbn_vnode_sendframe

**Function Prototype**

```c
hobot_status hbn_vnode_sendframe(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id,
                                 hbn_vnode_image_t *img);
```

**Description**

Send one frame to the input channel; used in offline / feedback (pym_mode = 3) scenarios.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle
- [IN] uint32_t ichn_id: input channel ID, fixed at 0
- [IN] hbn_vnode_image_t *img: the frame to send (NV12, with size matching the chn_ctrl configuration)

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- Before sending, perform cache flush on the input buffer (e.g. `hb_mem_flush_buf_with_vaddr`)
- In online link scenarios, this interface does not need to be called; frames flow in automatically from the previous stage
- Blocking interface; for scenarios that do not need to wait, use hbn_vnode_sendframe_async

### hbn_vnode_close

**Function Prototype**

```c
hobot_status hbn_vnode_close(hbn_vnode_handle_t vnode_fd);
```

**Description**

Close the PYM module's device node.

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: the module's vnode handle

**Return Value**

- Success: HBN_STATUS_SUCESS 0
- Failure: negative error code on exception

**Notes**

- When PYM is chained in a vflow, simply call hbn_vflow_destroy; there is no need to call hbn_vnode_close separately

## Data Structures

The following structs are defined in the board-side `hbn_pym_cfg.h`; field semantics and value ranges are compiled from the header file and the upstream manual. Refer to the header file for the complete definitions.

### pym_cfg_t — PYM Top-Level Configuration

Used for the `attr` parameter of `hbn_vnode_set_attr` / `set_ichn_attr` / `set_ochn_attr`.

<DocScope products="RDK S100">

| Name | Type | Meaning | Value Range/Default | Required |
| --- | --- | --- | --- | --- |
| `hw_id` | `uint8_t` | PYM hardware module ID | 0 / 1 / 4 | Yes |
| `pym_mode` | `uint8_t` | Working mode: 1 Manual (online, previous stage sw trigger); 2 single-channel online (previous stage hardware direct connection); 3 offline (M2M, user-space feedback, input/output YUV420SP) | 1-3 | Yes |
| `slot_id` | `uint8_t` | PYM hardware channel ID | 0-7 | No |
| `axi_burst_len` | `uint8_t` | AXI burst length (reserved tuning item) | See header file | No |
| `in_linebuff_watermark` | `uint8_t` | Line buffer watermark (reserved tuning item) | See header file | No |
| `out_buf_noinvalid` | `uint8_t` | Whether to perform invalid cache operation on output buf | 0/1, default 1 | Yes |
| `out_buf_noncached` | `uint8_t` | Whether output buf is allocated as non-cache memory | 0/1 | No |
| `in_buf_noclean` | `uint8_t` | Whether to perform cache clean on input buf | 0/1, default 1 | Yes |
| `in_buf_noncached` | `uint8_t` | Whether input buf (feedback buf) is allocated as non-cache memory | 0/1 | No |
| `buf_consecutive` | `uint8_t` | Whether memory is allocated contiguously | 0/1 | No |
| `pingpong_ring` | `uint8_t` | Whether ping-pong buffer is enabled | 0/1 | No |
| `output_buf_num` | `uint32_t` | Number of output bufs; in offline mode, feedback bufs are allocated by default according to this count | ≤ 64 | Yes |
| `timeout` | `uint32_t` | Timeout | ≤ 10000 (ms) | No |
| `threshold_time` | `uint32_t` | Threshold time (reserved) | - | No |
| `layer_num_trans_next` | `int32_t` | Number of layers transmitted to the next-stage module | &lt; 6, default -1 | Yes |
| `layer_num_share_prev` | `int32_t` | Number of layers shared with the previous-stage module | &lt; 6, default -1 | Yes |
| `chn_ctrl` | `chn_ctrl_t` | Input size and layer configuration, see the table below | - | Yes |
| `fb_buf_num` | `uint32_t` | Number of feedback buffers | ≤ 16, default 2 | Yes |
| `reserved` | `uint32_t[6]` | Reserved fields | - | No |
| `magicNumber` | `uint32_t` | Attribute struct check value, fixed `MAGIC_NUMBER` (`0x12345678`); automatically refilled by the library | `0x12345678` | Yes |

</DocScope>

<DocScope products="RDK S600">

> The 3 additional fields of S600 in the table below (`indata_type` / `outdata_type` / `expand_layer_en`)

| Name | Type | Meaning | Value Range/Default | Required |
| --- | --- | --- | --- | --- |
| `hw_id` | `uint8_t` | PYM hardware module ID | 0-4 | Yes |
| `pym_mode` | `uint8_t` | Working mode: 1 Manual (online, previous stage sw trigger); 2 single-channel online (previous stage hardware direct connection); 3 offline (M2M, user-space feedback, input/output YUV420SP) | 1-3 | Yes |
| `slot_id` | `uint8_t` | PYM hardware channel ID | 0-7 | No |
| `axi_burst_len` | `uint8_t` | AXI burst length (reserved tuning item) | See header file | No |
| `in_linebuff_watermark` | `uint8_t` | Line buffer watermark (reserved tuning item) | See header file | No |
| `out_buf_noinvalid` | `uint8_t` | Whether to perform invalid cache operation on output buf | 0/1, default 1 | Yes |
| `out_buf_noncached` | `uint8_t` | Whether output buf is allocated as non-cache memory | 0/1 | No |
| `in_buf_noclean` | `uint8_t` | Whether to perform cache clean on input buf | 0/1, default 1 | Yes |
| `in_buf_noncached` | `uint8_t` | Whether input buf (feedback buf) is allocated as non-cache memory | 0/1 | No |
| `buf_consecutive` | `uint8_t` | Whether memory is allocated contiguously | 0/1 | No |
| `pingpong_ring` | `uint8_t` | Whether ping-pong buffer is enabled | 0/1 | No |
| `output_buf_num` | `uint32_t` | Number of output bufs; in offline mode, feedback bufs are allocated by default according to this count | ≤ 64 | Yes |
| `timeout` | `uint32_t` | Timeout | ≤ 10000 (ms) | No |
| `threshold_time` | `uint32_t` | Threshold time (reserved) | - | No |
| `layer_num_trans_next` | `int32_t` | Number of layers transmitted to the next-stage module | &lt; 6, default -1 | Yes |
| `layer_num_share_prev` | `int32_t` | Number of layers shared with the previous-stage module | &lt; 6, default -1 | Yes |
| `chn_ctrl` | `chn_ctrl_t` | Input size and layer configuration, see the table below | - | Yes |
| `fb_buf_num` | `uint32_t` | Number of feedback buffers | ≤ 16, default 2 | Yes |
| `indata_type` | `uint8_t` | Input data bit width: 0 = 8bit (default), 1 = 10bit, 2 = 12bit | 0-2 | No |
| `outdata_type` | `uint8_t` | Output data bit width, same values as above | 0-2 | No |
| `expand_layer_en` | `uint8_t` | Extended layer enable | 0/1 | No |
| `reserved` | `uint8_t[1]` + `uint32_t[5]` | Reserved fields (`reserved_u8` and `reserved`) | - | No |
| `magicNumber` | `uint32_t` | Attribute struct check value, fixed `MAGIC_NUMBER` (`0x12345678`); automatically refilled by the library | `0x12345678` | Yes |

</DocScope>

### chn_ctrl_t — Channel Control (Input Size + Layer Selection)

`pym_cfg_t.chn_ctrl`, configures input image parameters and pyramid layers.

| Name | Type | Meaning | Value Range/Default | Required |
| --- | --- | --- | --- | --- |
| `pixel_num_before_sol` | `uint32_t` | Number of pixels before start of line | Default 2 | Yes |
| `invalid_head_lines` | `uint32_t` | Number of invalid head lines | - | No |
| `src_in_width` | `uint32_t` | Input width, **2-aligned** | [32, 4096]; S600 upper limit 5696 | Yes |
| `src_in_height` | `uint32_t` | Input height, **2-aligned** | [32, 4096]; S600 upper limit 5696 | Yes |
| `src_in_stride_y` | `uint32_t` | Input y plane stride, **16-aligned** | ≥ `src_in_width`, ≤ upper limit (same as input width) | Yes |
| `src_in_stride_uv` | `uint32_t` | Input uv stride, **16-aligned** | ≥ `src_in_width`, ≤ upper limit (same as input width) | Yes |
| `suffix_hb_val` | `uint32_t` | End-of-line blanking | [16, 152], default 100 | Yes |
| `prefix_hb_val` | `uint32_t` | Start-of-line blanking | [0, 2], default 2 | Yes |
| `suffix_vb_val` | `uint32_t` | End-of-frame blanking | [0, 20], default 10 | Yes |
| `prefix_vb_val` | `uint32_t` | Start-of-frame blanking | [0, 2], default 0 | Yes |
| `bl_max_layer_en` | `uint8_t` | Number of enabled BL layers | > `ds_roi_layer[chn]`, default 5 | Yes |
| `ds_roi_en` | `uint8_t` | DS layer output enable, set per bit for layers 0-5 | &lt; (1 &lt;&lt; 6) | Yes |
| `ds_roi_uv_bypass` | `uint8_t` | DS layer uv plane output bypass, set per bit | &lt; (1 &lt;&lt; 6) | No |
| `ds_roi_sel[MAX_DS_NUM]` | `uint8_t[]` | Input layer selected for each layer: 0 = SRC layer, 1 = BL layer | &lt; 2 | Yes |
| `ds_roi_layer[MAX_DS_NUM]` | `uint8_t[]` | BL layer number selected for each layer | Can only be 0 when `ds_roi_sel = 0` | Yes |
| `ds_roi_info[MAX_DS_NUM]` | `roi_box_t[]` | ROI configuration for each layer (DS channel), see the table below | - | Yes |
| `pre_int_set_y[MAX_PRE_INT]` / `pre_int_set_uv[MAX_PRE_INT]` | `uint32_t[]` | Pre-integration configuration (reserved) | See header file | No |

### roi_box_t — Single-Layer ROI Configuration

Element type of `chn_ctrl_t.ds_roi_info[]`, describing the cropping and scaling output of one DS layer.

| Name | Type | Meaning | Value Range/Default | Required |
| --- | --- | --- | --- | --- |
| `start_top` | `uint32_t` | Y-axis position of the image cropped from the original image | ds layer: `[region_height - out_height, region_height]`; bl layer: `[bl_base_height - out_height, bl_base_height]`, where `bl_base_height = region_height >> (ds_roi_layer + 1)` | Yes |
| `start_left` | `uint32_t` | X-axis position of the image cropped from the original image | ds layer: `[region_width - out_width, region_width]`; bl layer: `[bl_base_width - out_width, bl_base_width]`, where `bl_base_width = region_width >> (ds_roi_layer + 1)` | Yes |
| `region_width` | `uint32_t` | Width of the cropped image | - | Yes |
| `region_height` | `uint32_t` | Height of the cropped image | - | Yes |
| `wstride_uv` | `uint32_t` | Output uv plane stride | - | Yes |
| `wstride_y` | `uint32_t` | Output y plane stride | - | Yes |
| `vstride` | `uint32_t` | Height stride, hidden parameter, not recommended to configure | Default `out_height` | No |
| `step_v` | `uint32_t` | Vertical scaling step (computed by the default formula if not configured) | Default `(1 << 16) * (out_height - region_height) / out_height` | No |
| `step_h` | `uint32_t` | Horizontal scaling step (computed by the default formula if not configured) | Default `(1 << 16) * (out_width - region_width) / out_width` | No |
| `out_width` | `uint32_t` | Width of the output image | Downscaling ratio ∈ (1/2, 1] | Yes |
| `out_height` | `uint32_t` | Height of the output image | Downscaling ratio ∈ (1/2, 1] | Yes |
| `phase_y_v` | `uint32_t` | Vertical phase | Default 0 | No |
| `phase_y_h` | `uint32_t` | Horizontal phase | Default 0 | No |

### Mode Macros and Constants

Values and semantics of `pym_mode`:

| Value | Macro | Mode | Description |
| --- | --- | --- | --- |
| 0 | `PYM_AUTO_MODE` | Auto | Value reserved in the header file |
| 1 | `PYM_MANUAL_MODE` | Manual | online link, previous-stage module sw trigger |
| 2 | `PYM_OTF_MODE` | Single-channel online | Previous stage directly connected to PYM hardware |
| 3 | `PYM_M2M_MODE` | offline (M2M) | Input/output YUV420SP, user-space feedback |

> In the `isp-online-(ynr-)online-pym` scenario, PYM's `pym_mode` and `slot_id` must be consistent with ISP's `sched_mode` and `slot_id`.

Other constants are defined in `hbn_pym_cfg.h` / `pym_cfg.h` (board-side `libvpf` source tree):

| Macro | Value | Description |
| --- | --- | --- |
| `MAX_DS_NUM` | 6 | Maximum number of DS layers |
| `MAX_BL_NUM` | 5 | Maximum number of BL layers |
| `MAX_PRE_INT` | 8 | Length of the pre-integration configuration array |
| `PYM_MIN_WIDTH` / `PYM_MIN_HEIGHT` | 32 | Minimum input width/height |
| `PYM_MAX_WIDTH` / `PYM_MAX_HEIGHT` | S100: 4096; S600: 5696 | Maximum input width/height |
| `PYM_MAX_TIMEOUT` | 10000 | Upper limit of `timeout` (ms) |
| `PYM_MAX_BUF_NUM` | 64 | Upper limit of `output_buf_num` |

## Constraints and Notes

Field value constraints are already marked in the field tables of [Data Structures](#data-structures); the frequently checked items are summarized here (compiled from the board-side `hbn_pym_cfg.h` and the upstream API reference manual):

| Constraint Item | Requirement |
| --- | --- |
| `hw_id` | S100: `0` / `1` / `4`; S600: `0` ~ `4` |
| `pym_mode` | 1-3 (`0` is a value reserved in the header file) |
| `src_in_width` / `src_in_height` | ≥ 32 and ≤ upper limit (S100 4096 / S600 5696), **2-aligned** |
| `src_in_stride_y` / `src_in_stride_uv` | **16-aligned**, and ≥ `src_in_width`, ≤ upper limit |
| `bl_max_layer_en` | > `ds_roi_layer[chn]` |
| `ds_roi_layer` when `ds_roi_sel = 0` | Can only be `0` |
| `output_buf_num` / `fb_buf_num` / `timeout` | ≤ 64 / ≤ 16 / ≤ 10000 |
| `magicNumber` | Fixed value `MAGIC_NUMBER` (`0x12345678`); automatically refilled by the library when submitting attributes, and the user-filled value is overwritten |
| PYM4 | Does not support online input; offline / feedback only |

## Common Return Codes

Interface failures return **negative values**, which are the macros negated (macros are defined in `hbn_error.h`; for the complete list, see [Base Framework - HBN](/Advanced_development/multimedia_development/multimedia_api/hbn_api#return-value-description)):

| Return Value | Macro | Meaning |
| --- | --- | --- |
| `-3` | `HBN_STATUS_INVALID_HWID` | Invalid hardware ID |
| `-8` | `HBN_STATUS_INVALID_NULL_PTR` | Null pointer |
| `-10` | `HBN_STATUS_ILLEGAL_ATTR` | Illegal attribute |
| `-43` | `HBN_STATUS_NODE_DEQUE_ERROR` | Node channel dequeue buffer error |
