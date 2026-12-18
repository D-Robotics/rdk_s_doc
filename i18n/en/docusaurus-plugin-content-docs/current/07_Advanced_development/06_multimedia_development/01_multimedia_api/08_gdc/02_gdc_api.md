---
sidebar_position: 2
title: "GDC API"
description: "RDK S100/S600 GDC vnode interfaces, attribute structs, and return values"
---

# GDC API

## Module Description

- The GDC (Geometrical Distortion Correction) module can perform distortion correction, perspective transformation, and rotation by a specified angle (0/90/180/270) on input images.
- The GDC API follows the HBN framework and is used to open/close the GDC node, configure attributes, and send/receive frames. For the HBN framework, see [HBN Framework](../01_hbn_api.md).

### Basic Specifications

:::doc_scope{products="RDK S100"}

| Item | Specification |
|---|---|
| Maximum resolution | 3840×2160 |
| Minimum resolution | 96×96 (odd rows or columns are not supported) |
| Performance | 3840x2160, 60 fps |
| Working mode | ddr-gdc-ddr |
| Input format | YUV420 semi-planar |
| Output format | YUV420 semi-planar |
| GDC modules | 1 |

:::

:::doc_scope{products="RDK S600"}

| Item | Specification |
|---|---|
| Maximum resolution | 3840×2160 |
| Minimum resolution | 96×96 (odd rows or columns are not supported) |
| Performance | 3840x2160, 60 fps |
| Working mode | ddr-gdc-ddr |
| Input format | YUV420 semi-planar |
| Output format | YUV420 semi-planar |
| GDC modules | 2 |

:::

## Reference Samples

For GDC sample code, see:

- [sample_gdc Usage Guide](../../02_multimedia_sample/05_sample_gdc.md)

## API Reference

The GDC vnode reuses the generic HBN vnode interfaces; see each interface description for GDC-specific values.

| API | Function |
|---|---|
| [hbn_vnode_open](#hbn_vnode_open) | Open the vnode |
| [hbn_vnode_close](#hbn_vnode_close) | Close the vnode |
| [hbn_vnode_set_attr](#hbn_vnode_set_attr) | Set vnode attributes |
| [hbn_vnode_set_ichn_attr](#hbn_vnode_set_ichn_attr) | Set input channel attributes |
| [hbn_vnode_get_ichn_attr](#hbn_vnode_set_ichn_attr) | Get input channel attributes |
| [hbn_vnode_set_ochn_attr](#hbn_vnode_set_ochn_attr) | Set output channel attributes |
| [hbn_vnode_get_ochn_attr](#hbn_vnode_set_ochn_attr) | Get output channel attributes |
| [hbn_vnode_set_ochn_buf_attr](#hbn_vnode_set_ochn_buf_attr) | Set output buffer attributes |
| [hbn_vnode_start](#hbn_vnode_start) | Start the vnode |
| [hbn_vnode_stop](#hbn_vnode_start) | Stop the vnode |
| [hbn_vnode_getframe](#hbn_vnode_getframe) | Get a frame from the vnode |
| [hbn_vnode_sendframe](#hbn_vnode_sendframe) | Send a frame to the vnode |
| [hbn_vnode_releaseframe](#hbn_vnode_releaseframe) | Release a frame |

## Interface Description

### hbn_vnode_open {#hbn_vnode_open}

#### Function Prototype

```c
hobot_status hbn_vnode_open(hb_vnode_type vnode_type, uint32_t hw_id,
                            int32_t ctx_id, hbn_vnode_handle_t *vnode_fd);
```

#### Function Description

Initialize the vnode, open the device node, and return the vnode handle.

#### Parameters

- [IN] `hb_vnode_type vnode_type`: vnode type; for GDC, use `HB_GDC`.
- [IN] `uint32_t hw_id`: hardware ID; for GDC, use 0.
- [IN] `int32_t ctx_id`: context ID, a software concept; you can specify it, or set it to `AUTO_ALLOC_ID` to let the framework allocate it automatically.
- [OUT] `hbn_vnode_handle_t *vnode_fd`: returns the vnode handle.

#### Return Value

- Success: 0.
- Failure: negative error code; see [Return Value Description](#return-value-description).

### hbn_vnode_close {#hbn_vnode_close}

#### Function Prototype

```c
void hbn_vnode_close(hbn_vnode_handle_t vnode_fd);
```

#### Function Description

Close the module device node. Must be used in pairs with `hbn_vnode_open`.

#### Parameters

- [IN] `hbn_vnode_handle_t vnode_fd`: vnode handle.

#### Return Value

None.

### hbn_vnode_set_attr {#hbn_vnode_set_attr}

#### Function Prototype

```c
hobot_status hbn_vnode_set_attr(hbn_vnode_handle_t vnode_fd, void *attr);
```

#### Function Description

Set the module's basic attributes.

#### Parameters

- [IN] `hbn_vnode_handle_t vnode_fd`: vnode handle.
- [IN] `void *attr`: pointer to the attribute struct; for GDC, it is [gdc_settings_t](#gdc_settings_t).

#### Return Value

- Success: 0.
- Failure: negative error code.

### hbn_vnode_set_ichn_attr / get_ichn_attr {#hbn_vnode_set_ichn_attr}

#### Function Prototype

```c
hobot_status hbn_vnode_set_ichn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, void *attr);
hobot_status hbn_vnode_get_ichn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, void *attr);
```

#### Function Description

Set/get input channel attributes. GDC has only 1 input channel, with `ichn_id` set to 0; the attribute struct is [gdc_settings_t](#gdc_settings_t).

#### Parameters

- [IN] `hbn_vnode_handle_t vnode_fd`: vnode handle.
- [IN] `uint32_t ichn_id`: input channel ID; for GDC, use 0.
- [IN/OUT] `void *attr`: pointer to the attribute struct (`gdc_settings_t`).

#### Return Value

- Success: 0.
- Failure: negative error code.

### hbn_vnode_set_ochn_attr / get_ochn_attr {#hbn_vnode_set_ochn_attr}

#### Function Prototype

```c
hobot_status hbn_vnode_set_ochn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, void *attr);
hobot_status hbn_vnode_get_ochn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, void *attr);
```

#### Function Description

Set/get output channel attributes. The GDC output channel `ochn_id` is 0; the attribute struct is [gdc_settings_t](#gdc_settings_t).

#### Parameters

- [IN] `hbn_vnode_handle_t vnode_fd`: vnode handle.
- [IN] `uint32_t ochn_id`: output channel ID; for GDC, use 0.
- [IN/OUT] `void *attr`: pointer to the attribute struct (`gdc_settings_t`).

#### Return Value

- Success: 0.
- Failure: negative error code.

### hbn_vnode_set_ochn_buf_attr {#hbn_vnode_set_ochn_buf_attr}

#### Function Prototype

```c
hobot_status hbn_vnode_set_ochn_buf_attr(hbn_vnode_handle_t vnode_fd,
                                         uint32_t ochn_id, hbn_buf_alloc_attr_t *alloc_attr);
```

#### Function Description

Set output channel buffer attributes (buffer count, whether addresses are contiguous, cache policy, etc.). For GDC, `ochn_id` is 0.

#### Parameters

- [IN] `hbn_vnode_handle_t vnode_fd`: vnode handle.
- [IN] `uint32_t ochn_id`: output channel ID; for GDC, use 0.
- [IN] `hbn_buf_alloc_attr_t *alloc_attr`: buffer allocation attributes.

#### Return Value

- Success: 0.
- Failure: negative error code.

### hbn_vnode_start / stop {#hbn_vnode_start}

#### Function Prototype

```c
hobot_status hbn_vnode_start(hbn_vnode_handle_t vnode_fd);
hobot_status hbn_vnode_stop(hbn_vnode_handle_t vnode_fd);
```

#### Function Description

Start/stop the vnode. Before starting, open the vnode and complete attribute configuration.

#### Parameters

- [IN] `hbn_vnode_handle_t vnode_fd`: vnode handle.

#### Return Value

- Success: 0.
- Failure: negative error code.

### hbn_vnode_getframe {#hbn_vnode_getframe}

#### Function Prototype

```c
hobot_status hbn_vnode_getframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                uint32_t millisecondTimeout, hbn_vnode_image_t *out_img);
```

#### Function Description

Get an image from the output channel; blocking. For GDC, `ochn_id` is 0.

#### Parameters

- [IN] `hbn_vnode_handle_t vnode_fd`: vnode handle.
- [IN] `uint32_t ochn_id`: output channel ID; for GDC, use 0.
- [IN] `uint32_t millisecondTimeout`: timeout wait time.
- [OUT] `hbn_vnode_image_t *out_img`: address of the output image buffer struct.

#### Return Value

- Success: 0.
- Failure: negative error code.

### hbn_vnode_sendframe {#hbn_vnode_sendframe}

#### Function Prototype

```c
hobot_status hbn_vnode_sendframe(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id,
                                 hbn_vnode_image_t *img);
```

#### Function Description

Send an image to the input channel to trigger processing; blocking (default timeout 1 second). For GDC, `ichn_id` is 0.

#### Parameters

- [IN] `hbn_vnode_handle_t vnode_fd`: vnode handle.
- [IN] `uint32_t ichn_id`: input channel ID; for GDC, use 0.
- [IN] `hbn_vnode_image_t *img`: address of the input image buffer.

#### Return Value

- Success: 0.
- Failure: negative error code.

### hbn_vnode_releaseframe {#hbn_vnode_releaseframe}

#### Function Prototype

```c
hobot_status hbn_vnode_releaseframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                    hbn_vnode_image_t *img);
```

#### Function Description

Release the image buffer and return it to the specified output channel. For GDC, `ochn_id` is 0.

#### Parameters

- [IN] `hbn_vnode_handle_t vnode_fd`: vnode handle.
- [IN] `uint32_t ochn_id`: output channel ID; for GDC, use 0.
- [IN] `hbn_vnode_image_t *img`: address of the image buffer struct.

#### Return Value

- Success: 0.
- Failure: negative error code.

## Data Structures

### gdc_settings_t {#gdc_settings_t}

The GDC vnode attribute struct, used by `hbn_vnode_set_attr` / `set_ichn_attr` / `set_ochn_attr`.

| Name | Type | Meaning | Maximum | Minimum | Default | Required |
|---|---|---|---|---|---|---|
| gdc_config | gdc_config_t | GDC image-related parameters | - | - | - | Yes |
| binary_ion_id | int32_t | Share ID corresponding to the physical address of the GDC config bin file | - | - | - | Yes |
| binary_offset | uint64_t | Physical address offset of the GDC config bin file | - | - | - | Yes |
| reserved[8] | uint32_t | Reserved fields | - | - | - | No |
| magicNumber | uint32_t | Attribute struct checksum; must be set to the fixed value MAGIC_NUM | - | - | - | Yes |

### gdc_config_t {#gdc_config_t}

| Name | Type | Meaning | Maximum | Minimum | Default | Required |
|---|---|---|---|---|---|---|
| config_addr | uint64_t | Virtual address of the GDC config bin file | - | - | - | Yes |
| config_size | uint32_t | Size of the GDC config bin file | - | - | - | Yes |
| input_width | uint32_t | GDC image input width, 2-aligned | 3840 | 96 | - | Yes |
| input_height | uint32_t | GDC image input height, 2-aligned | 2160 | 96 | - | Yes |
| input_stride | uint32_t | GDC image input stride, 16-aligned | 3840 | 96 | - | Yes |
| output_width | uint32_t | GDC image output width, 2-aligned | 3840 | 96 | - | Yes |
| output_height | uint32_t | GDC image output height, 2-aligned | 2160 | 96 | - | Yes |
| output_stride | uint32_t | GDC image output stride, 16-aligned | 2160 | 96 | - | Yes |
| div_width | uint8_t | Width divisor | - | - | 0 | No |
| div_height | uint8_t | Height divisor | - | - | 0 | No |
| total_planes | uint32_t | Number of planes | - | - | 2 | Yes |
| sequential_mode | uint8_t | GDC processing mode | - | - | 0 | No |

### gdc_cfg_t {#gdc_cfg_t}

JSON configuration layer struct (used by the board-side vflow JSON node parser); fields are parsed by `gdc_node_parser_config`.

| Name | Type | Meaning | Maximum | Minimum | Default | Required |
|---|---|---|---|---|---|---|
| input_width | uint32_t | Input width | - | - | - | Yes |
| input_height | uint32_t | Input height | - | - | - | Yes |
| output_width | uint32_t | Output width | - | - | - | Yes |
| output_height | uint32_t | Output height | - | - | - | Yes |
| buf_num | uint32_t | Number of output buffers | - | - | - | Yes |
| fb_buf_num | uint32_t | Number of feedback buffers | - | - | - | No |
| time_out | uint32_t | Frame fetch timeout (ms) | - | - | - | Yes |
| in_buf_noclean | uint32_t | Do not clean the input buffer | - | - | - | No |
| in_buf_noncached | uint32_t | Input buffer is not cached | - | - | - | No |
| out_buf_noinvalid | uint32_t | Do not invalidate the output buffer | - | - | - | No |
| out_buf_noncached | uint32_t | Output buffer is not cached | - | - | - | No |
| gdc_pipeline | uint32_t | Pipeline parameters | - | - | - | No |
| hw_id | uint32_t | Hardware ID | - | - | - | Yes |
| format | uint32_t | Pixel bit width (Y plane): 0=8bit, 1=10bit, 2=12bit; UV is fixed at 8bit | 2 | 0 | 0 | Yes |

## Return Value Description {#return-value-description}

GDC interfaces return `hobot_status`, where 0 indicates success and negative values indicate error codes. GDC-specific error codes (`HB_GDC` prefix combination):

| Error Code | Macro | Description | Common Cause |
|---|---|---|---|
| 0 | HBN_STATUS_SUCESS | Success | - |
| 0x060008 | HBN_STATUS_GDC_INVALID_NULL_PTR | Null pointer | attr or image pointer is null |
| 0x060009 | HBN_STATUS_GDC_INVALID_PARAMETER | Invalid parameter | Parameter/version check failed |
| 0x06000f | HBN_STATUS_GDC_NODE_UNEXIST | Node does not exist | Failed to open `/dev/gdc*_src` or `_cap` |
| 0x060032 | HBN_STATUS_GDC_BIND_NODE_FAIL | Binding failed | Context binding failed |
| 0x060033 | HBN_STATUS_GDC_INVALID_VERSION | Version mismatch | Library and underlying driver versions are inconsistent |
| 0x060081 | HBN_STATUS_GDC_GEN_CFG_FAIL | Failed to generate configuration | `hbn_gen_gdc_cfg` failed to generate the bin |

For common HBN error codes (INVALID_NODE / INVALID_OCHNID / TIMEOUT / NOMEM, etc.), see the return value description in [HBN Framework](../01_hbn_api.md).

## Quick Example

GDC has no standalone function API; it is used through the configuration flow of "generate configuration bin → set through the HBN vnode". Generate the bin (refer to board-side `sample_gdc/2-generate_bin`):

```c
#include <stdio.h>
#include "hbn_vpf_interface.h"

/* Generate GDC bin from layout.json; cfg_buf is allocated internally */
void *cfg_buf = NULL;
uint64_t cfg_size = 0;
gdc_cfg_bin_gen("./gdc_bin_custom_config.json", "./gdc.bin", &cfg_buf, &cfg_size);

/* Write to file (skip if second arg of gdc_cfg_bin_gen is NULL) */
FILE *fp = fopen("./gdc.bin", "wb");
fwrite(cfg_buf, 1, cfg_size, fp);
fclose(fp);
```

Set it into the pipeline and fetch frames (refer to `sample_gdc/3-gdc_static_valid`):

```c
hbn_vnode_handle_t gdc_fd;
hbn_vnode_open(HB_GDC, 0, AUTO_ALLOC_ID, &gdc_fd);

gdc_settings_t gdc_setting = {0};
gdc_setting.gdc_config.input_width   = 1920;
gdc_setting.gdc_config.input_height  = 1080;
gdc_setting.gdc_config.input_stride  = 1920;
gdc_setting.gdc_config.output_width  = 1920;
gdc_setting.gdc_config.output_height = 1080;
gdc_setting.gdc_config.output_stride  = 1920;
gdc_setting.gdc_config.total_planes   = 2;
gdc_setting.binary_ion_id = cfg_buf_share_id;   /* ion share id of the bin */
gdc_setting.binary_offset = cfg_buf_offset;     /* physical address offset of the bin */

hbn_vnode_set_attr(gdc_fd, &gdc_setting);
hbn_vnode_set_ichn_attr(gdc_fd, 0, &gdc_setting);
hbn_vnode_set_ochn_attr(gdc_fd, 0, &gdc_setting);
hbn_vnode_start(gdc_fd);

hbn_vnode_image_t in_img = {0}, out_img = {0};
/* Fill in_img ... */
hbn_vnode_sendframe(gdc_fd, 0, &in_img);
hbn_vnode_getframe(gdc_fd, 0, 1000, &out_img);
/* Use out_img ... */
hbn_vnode_releaseframe(gdc_fd, 0, &out_img);

hbn_vnode_stop(gdc_fd);
hbn_vnode_close(gdc_fd);
hbn_free_gdc_cfg((uint32_t *)cfg_buf);   /* Free bin buf */
```

Board-side GDC-related samples: `sample_gdc/2-generate_bin` (generate bin), `3-gdc_static_valid` (static distortion correction verification), `4-gdc_stress_test` (stress test), `5-gdc_equisolid` (equisolid projection), `6-gdc_transformation` (geometric transformation). For details, see:

- [sample_gdc Usage Guide](../../02_multimedia_sample/05_sample_gdc.md)
