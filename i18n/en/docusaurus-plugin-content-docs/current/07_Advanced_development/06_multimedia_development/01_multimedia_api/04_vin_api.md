---
sidebar_position: 4
title: "Video Input - VIN"
description: "RDK S100/S600 5.5.1.4 VIN (Video Input Module)"
toc_max_heading_level: 4
---

# Video Input - VIN

## Overview
VIN (Video In) is a vnode in the HBN framework, responsible for bringing camera data into the SoC and handing it to downstream processing. It is the first stage of the camera pipeline and consists of four sub-modules:

- **MIPI RX**: receives MIPI CSI-2 data streams, supporting D-PHY / C-PHY; each RX supports 4 virtual channels (VC)
- **CIM**: Camera Interface Manager; distributes images from RX to downstream (Online) or writes them to DDR (Offline)
- **LPWM**: frame sync signals, for sensors that need external triggering
- **VCON**: a virtual device describing hardware interface information (I2C bus / POC / GPIO / MIPI PHY type). It provides a standardized connection view upward, with differences realized in the dts

The responsibilities and access capabilities of MIPI RX and CIM are in [Hardware Block Diagram](#hardware-block-diagram) and [Hardware Specification](#hardware-specification).

## Hardware Block Diagram

<DocScope products="RDK S100">

![S100 media pipeline hardware overview: camera input → CIM → CPE0/CPE1 (ISP/YNR/PYM) and CIM4 offline output, Online/Offline colour-coded](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/vin/media-pipeline-overview.jpeg)

</DocScope>

<DocScope products="RDK S600">

![S600 media pipeline hardware overview: 6× camera input → CIM0-5 → CPE0-3 (ISP/YNR/PYM) and CPElite (GDC/STITCH/PYM4), Online/Offline colour-coded](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/vin/media-pipeline-overview-s600.png)

</DocScope>

*Hardware overview of the full-chip media pipeline — VIN corresponds to the access segment: MIPI RX and CIM.*

MIPI side, from the physical layer to the interface layer:

- **C-PHY / D-PHY** — the MIPI physical layer
- **CSI2 Host** — the CSI-2 protocol controller; parses packets and splits them by virtual channel
- **VC0 ~ VC3** — the MIPI CSI-2 virtual channels. One physical link tells multiple data streams apart by VC
- **IPI0 ~ IPI3** — the **on-chip** data path between MIPI RX and CIM, not an external protocol; one camera stream occupies 1 IPI
- **IDI** — the Image Data Interface

The CIM side is only about input and output: the input is 4 IPIs, and the outputs correspond to the software output channels — main frame, ROI, and EMB. Per-channel limits are in [Hardware Specification](#hardware-specification).

## Hardware Specification

### MIPI RX
<DocScope products="RDK S100">

- MIPI RX: 3 CDPHYs, each supporting D-PHY up to 2.5Gbps/lane × 4 lanes or C-PHY up to 2.5Gsps/trio × 3 trios, with 4VC per port and up to 12 streams in total.
- Supports multiple video formats:
    - RAW 8-/10-/12-/14-/16-bit/20-bit formats
    - YUV 422 format (8-/10-bit)


</DocScope>

<DocScope products="RDK S600">


- MIPI RX: 6 CDPHYs, each supporting D-PHY up to 2.5Gbps/lane × 4 lanes or C-PHY up to 2.5Gsps/trio × 3 trios, with 4VC per port and up to 24 streams in total.
- Supports multiple video formats:
    - RAW 8-/10-/12-/14-/16-bit/20-bit formats
    - YUV 422 format (8-/10-bit)

</DocScope>

For the mapping between each MIPI RX and CIM and the number of usable paths, see [Hardware Block Diagram](#hardware-block-diagram).

### CIM

<DocScope products="RDK S100">
One MIPI RX corresponds to one CIM — 3 in total on S100.
</DocScope>

<DocScope products="RDK S600">
One MIPI RX corresponds to one CIM — 6 in total on S600.
</DocScope>

<DocScope products="RDK S100">

- IPI channels per CIM: 4
- IPI pixel clock (nominal): 600 MHz
- Max input width per IPI: **CIM0** `IPI0` 5696 px, the rest 4096 px; **CIM1** / **CIM4** are all 4096 px

</DocScope>

<DocScope products="RDK S600">

- IPI channels per CIM: 4
- IPI pixel clock (nominal): 670 MHz
- Max input width per IPI: **CIM0** / **CIM1** / **CIM2** are all 5696 px; **CIM3** / **CIM4** / **CIM5** are all 4096 px

</DocScope>

### LPWM
<DocScope products="RDK S100">

- LPWM instances / channels: 3 / 12

</DocScope>

<DocScope products="RDK S600">

- LPWM instances / channels: 4 / 16

</DocScope>

## Usage

### Selection Criteria
| Your case | Recommendation | Why |
| --- | --- | --- |
| Single RAW sensor | **Prefer Online** | Low latency, no DDR bandwidth |
| Only the main image needs cropping | **Keep using Online** | The main-frame crop applies equally to the DDR output and the OTF feed downstream; no need to switch to Offline for this |
| Need an extra cropped small image | **Enable the ROI channel (Offline)** | The ROI channel (`ochn_id=4`) can only write to DDR; it does not affect the main frame's Online mode and can be used at the same time |
| Need embedded data (EMB) | **Enable the EMB channel (Offline)** | The EMB channel (`ochn_id=3`) can only write to DDR; it does not affect the main frame's Online mode and can be used at the same time |
| Need to store frames | **Main frame DDR + OTF both on** | The main frame can write to DDR and feed OTF downstream at the same time; no need to give up Online to store frames, at the cost of DDR bandwidth |
| Multiple camera sensors | **Offline** | Multiple streams are usually distributed across multiple CPEs, and Online requires CIM and downstream to be in the same CPE |
| YUV sensor (ISP already done inside the sensor) | Choose per downstream needs | With Online it connects directly to PYM, and each PYM accepts only 1 stream and is exclusive; multiple YUV streams can only go Offline |

The output mode is determined by three fields in `vin_attr_t`:

- `vin_node_attr.cim_attr.cim_isp_flyby = 1` — CIM connects directly to the ISP (Online)
- `vin_node_attr.cim_attr.cim_pym_flyby = 1` — CIM connects directly to PYM (Online); mutually exclusive with `cim_isp_flyby`, only one of them can be 1 at a time
- `vin_ochn_attr[x].ddr_en = 1` — this output channel writes to DDR (Offline); the main frame can enable both at once, writing to DDR while also sending a copy OTF to the ISP, at the cost of bandwidth

The **EMB channel** carries the line-embedded information the sensor outputs alongside the image (exposure parameters and so on). VIN receives it separately and sends it to DDR separately, without affecting the main frame data.

How EMB data is extracted is determined by `vin_emb_attr_t.embeded_dependence`, corresponding to two sensor output styles:

- `embeded_dependence = 0`: the embedded data forms standalone packets, identified by MIPI CSI-2 datatype `0x12` (embedded 8-bit data); the CIM automatically routes them to the EMB channel by datatype, with no user configuration
- `embeded_dependence = 1`: the embedded data is in the same data stream as the image data (datatype same as the image); in this case ROI must be enabled as well (`roi_en = 1`), and the CIM extracts EMB through the `roi_attr` window; YUV422 input needs no ROI — the driver separates it in software

### Typical Combinations
The 4 IPIs of one CIM can be used in a **mixed** way with Online and Offline, feeding different downstream blocks. Four typical combinations:
![Typical CIM combinations: four scenarios](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/vin/scenes/cim-scenes-zh.png)

### API Call Flow
![API call flow: 11 grouped calls from opening the module to closing the vnode, with the per-frame loop](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/vin/fig4-api-flow.png)

<details>
<summary>Expand: function call reference</summary>

Corresponding to the 12 steps in the diagram above, the application calls in order:

1. `hb_mem_module_open()` — open the hb_mem memory module; must be called before allocating or importing frame buffers
2. `hbn_camera_create(camera_config)` — create the Camera object
3. `hbn_vnode_open(HB_VIN, hw_id, AUTO_ALLOC_ID, &handle)` — open one VIN instance; `hw_id` is the MIPI RX channel number
4. `hbn_vnode_set_attr(handle, &vin_attr)` — issue the global configuration in one call. `vin_attr_t` contains `vin_node_attr` (`cim_attr` / `vcon_attr` / `lpwm_attr`), `vin_attr_ex`, `vin_ichn_attr`, `vin_ochn_attr[VIN_TYPE_INVALID]`, `vin_ochn_buff_attr[VIN_TYPE_INVALID]`
5. Channel attributes and buffers, three calls:
   - `hbn_vnode_set_ichn_attr(handle, ichn_id, &ichn_attr)` — set the input channel's width, height, and format
   - `hbn_vnode_set_ochn_attr(handle, ochn_id, &ochn_attr)` — set output channels one by one; `ochn_id` is `0` main frame / `4` ROI / `3` EMB
   - `hbn_vnode_set_ochn_buf_attr(handle, ochn_id, &alloc_attr)` — configure the buffer count and memory attributes for channels that write to DDR
6. `hbn_vflow_create()` / `hbn_vflow_add_vnode()` / `hbn_vflow_bind_vnode()` — create the flow, attach VIN to it, and bind the downstream
7. `hbn_camera_attach_to_vin()` — attach the sensor to VIN
8. `hbn_vflow_start()` — start the whole flow. When not using vflow for unified management, you can also call `hbn_vnode_start(handle)` directly
9. `hbn_vnode_getframe(handle, ochn_id, timeout, &img)` — fetch a frame
   - Between fetching a frame and returning it is **the user's own processing logic** (inference, encoding, display and so on for that frame)
10. `hbn_vnode_releaseframe(handle, ochn_id, &img)` — return it when done
11. `hbn_vflow_stop()` — stop the flow
12. `hbn_vnode_close(handle)` — release the vnode

> For DDR feedback (RDMA) scenarios, use `hbn_vnode_sendframe(handle, ichn_id, &img)` to send frames into the input channel instead.

</details>

### Quick Example
For how to build and run the complete board samples, their command-line arguments and expected output, see the sample documents:

- [sample_vin usage](../02_multimedia_sample/02_sample_vin.md) — single-channel / multi-channel capture
- [sample_pipeline usage](../02_multimedia_sample/09_sample_pipeline.md) — the full path VIN → ISP → YNR → PYM → GDC / encoding

```c
#include <stdio.h>
#include "hbn_vpf_interface.h"
#include "hbn_vin_cfg.h"
#include "hb_mem_mgr.h"

#define AUTO_ALLOC_ID  (-1)   /* Automatically allocated by framework */

#define VIN_HW_ID 0     /* i.e., MIPI RX channel number */
#define OCHN_MAIN 0     /* VIN_MAIN_FRAME */

static vin_attr_t vin_attr = {
    .vin_node_attr = {
        .cim_attr = {
            .mipi_en      = 1,       /* Input source: MIPI */
            .mipi_rx      = VIN_HW_ID,
            .vc_index     = 0,
            .ipi_channels = 1,
            .func = { .enable_frame_id = 1, .set_init_frame_id = 1 },
        },
        .vcon_attr = { .bus_main = 2, .bus_second = 2 },
        .magicNumber = 0x12345678,
    },
    .vin_ichn_attr = {
        .width  = 1920,
        .height = 1080,
        .format = 43,               /* Use the actual Sensor output format */
    },
    .vin_ochn_attr = {
        [OCHN_MAIN] = {
            .ddr_en = 1,            /* Main frame to DDR (Offline) */
            .vin_basic_attr = { .format = 43, .wstride = 0, .pack_mode = 1 },
            .magicNumber = 0x12345678,
        },
    },
    .vin_ochn_buff_attr = { [OCHN_MAIN] = { .buffers_num = 6 } },  /* This example takes effect via set_ochn_buf_attr */
    .magicNumber = 0x12345678,
};

int main(void)
{
    hbn_vnode_handle_t vin_fd;
    hbn_vflow_handle_t vflow_fd;
    hbn_buf_alloc_attr_t alloc_attr = {0};
    hbn_vnode_image_t img;
    int32_t ret;

    hb_mem_module_open();

    ret = hbn_vnode_open(HB_VIN, VIN_HW_ID, AUTO_ALLOC_ID, &vin_fd);
    if (ret < 0) return ret;

    ret = hbn_vnode_set_attr(vin_fd, &vin_attr);
    if (ret < 0) return ret;
    ret = hbn_vnode_set_ichn_attr(vin_fd, 0, &vin_attr.vin_ichn_attr);
    if (ret < 0) return ret;
    ret = hbn_vnode_set_ochn_attr(vin_fd, OCHN_MAIN, &vin_attr.vin_ochn_attr[OCHN_MAIN]);
    if (ret < 0) return ret;

    alloc_attr.buffers_num = 6;   /* The effective buffer count is set here */
    alloc_attr.is_contig   = 1;
    alloc_attr.flags = HB_MEM_USAGE_CPU_READ_OFTEN | HB_MEM_USAGE_CPU_WRITE_OFTEN | HB_MEM_USAGE_CACHED;
    ret = hbn_vnode_set_ochn_buf_attr(vin_fd, OCHN_MAIN, &alloc_attr);
    if (ret < 0) return ret;

    hbn_vflow_create(&vflow_fd);
    hbn_vflow_add_vnode(vflow_fd, vin_fd);
    hbn_vflow_start(vflow_fd);

    if (hbn_vnode_getframe(vin_fd, OCHN_MAIN, 10000, &img) == 0) {
        printf("frame_id=%u, fd=%d\n", img.info.frame_id, img.buffer.fd[0]);
        hbn_vnode_releaseframe(vin_fd, OCHN_MAIN, &img);
    }

    hbn_vflow_stop(vflow_fd);
    hbn_vflow_destroy(vflow_fd);
    hbn_vnode_close(vin_fd);
    hb_mem_module_close();
    return 0;
}
```

## API Reference

VIN reuses the generic HBN vnode interfaces and has no private ioctl of its own. The commonly used interfaces:

| Interface | Purpose |
| --- | --- |
| [`hbn_vnode_open`](#hbn_vnode_open) | Open a VIN vnode |
| [`hbn_vnode_close`](#hbn_vnode_close) | Close a VIN vnode |
| [`hbn_vnode_set_attr`](#hbn_vnode_set_attr) | Set the module's basic attributes (`vin_attr_t`) |
| [`hbn_vnode_set_ichn_attr`](#hbn_vnode_set_ichn_attr) | Set input channel attributes (`vin_ichn_attr_t`) |
| [`hbn_vnode_get_ichn_attr`](#hbn_vnode_get_ichn_attr) | Get input channel attributes |
| [`hbn_vnode_set_ochn_attr`](#hbn_vnode_set_ochn_attr) | Set output channel attributes (`vin_ochn_attr_t`) |
| [`hbn_vnode_get_ochn_attr`](#hbn_vnode_get_ochn_attr) | Get output channel attributes |
| [`hbn_vnode_set_ochn_buf_attr`](#hbn_vnode_set_ochn_buf_attr) | Set output channel buffer attributes |
| [`hbn_vnode_start`](#hbn_vnode_start) | Start the vnode |
| [`hbn_vnode_stop`](#hbn_vnode_stop) | Stop the vnode |
| [`hbn_vnode_getframe`](#hbn_vnode_getframe) | Fetch frame data |
| [`hbn_vnode_releaseframe`](#hbn_vnode_releaseframe) | Release frame data |
| [`hbn_vnode_sendframe`](#hbn_vnode_sendframe) | Send frame data into an input channel (DDR feedback) |

Stream creation and binding use `hbn_vflow_create` / `hbn_vflow_add_vnode` / `hbn_vflow_bind_vnode` / `hbn_vflow_start` / `hbn_vflow_stop` / `hbn_vflow_destroy`; see [Framework - HBN](/Advanced_development/multimedia_development/multimedia_api/hbn_api).

## Interface Reference
The 13 interfaces below share two common conventions, which are not repeated in each subsection.

- **Return value**: returns `HBN_STATUS_SUCESS` (0) on success, and a negative error code on failure (implemented as `-HBN_STATUS_xxx`). The full list is in [Framework - HBN](/Advanced_development/multimedia_development/multimedia_api/hbn_api#return-value-description) — note that the table lists the codes as **positive** values (`10`, `13`, …), while the interfaces return their **negated** values (`-10`, `-13`, …); the codes VIN actually encounters and handling advice are in [Return Values](#return-values).
- **Five macros**: `set_attr` / `set_ichn_attr` / `get_ichn_attr` / `set_ochn_attr` / `get_ochn_attr` forward to the same-named functions with an `_s` suffix, with the length obtained automatically from `sizeof(*(attr))`. They therefore **cannot take a `void *`**; you must pass a pointer to the concrete type.

### hbn_vnode_open

**【Function Prototype】**

```c
hobot_status hbn_vnode_open(hb_vnode_type vnode_type, uint32_t hw_id,
                            int32_t ctx_id, hbn_vnode_handle_t *vnode_fd);
```

**【Description】**

Opens the VIN device node and returns the module's vnode handle. Used in pairs with `hbn_vnode_close`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_type` | `hb_vnode_type` | Yes | — | vnode type; VIN uses `HB_VIN` |
| `hw_id` | `uint32_t` | Yes | — | Hardware id, **the MIPI RX channel number**. Valid values in [MIPI RX](#mipi-rx) |
| `ctx_id` | `int32_t` | Yes | `AUTO_ALLOC_ID` | context id, a software concept; pass a concrete value, or `AUTO_ALLOC_ID` to let the framework allocate one |
| `vnode_fd` | `hbn_vnode_handle_t *` | Yes | — | **Out parameter**, the returned vnode handle |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

- Each VIN instance has four nodes under `/dev`: `/dev/vinX_src`, `/dev/vinX_cap`, `/dev/vinX_emb`, and `/dev/vinX_roi`, where `X` is the `hw_id`. When using the `hbn_vnode_*` interfaces normally, you do not need to operate on them directly.

**【Example】**

```c
/* Minimal call sequence referencing /app/multimedia_samples/sample_vin/ on the board */
hbn_vnode_handle_t vin_fd;
hbn_vnode_open(HB_VIN, hw_id, AUTO_ALLOC_ID, &vin_fd);
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_close

**【Function Prototype】**

```c
hobot_status hbn_vnode_close(hbn_vnode_handle_t vnode_fd);
```

**【Description】**

Closes the VIN device node and releases the handle. Must be used in pairs with `hbn_vnode_open`; it is recommended to call `hbn_vflow_stop` before closing.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
hbn_vnode_close(vin_fd);
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_set_attr

**【Function Prototype】**

```c
/* Macro: forwards to hbn_vnode_set_attr_s, size obtained automatically via sizeof(*(attr)) */
#define hbn_vnode_set_attr(vnode_fd, attr) \
        hbn_vnode_set_attr_s((vnode_fd), (attr), sizeof(*(attr)))
```

**【Description】**

Sets the module's basic attributes. For VIN, the attributes are `vin_attr_t`, which contains the three sub-module configurations `cim_attr` / `vcon_attr` / `lpwm_attr`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `attr` | `vin_attr_t *` | Yes | — | Pointer to the basic attribute structure |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

- The caller **must fill `magicNumber` in `vin_node_attr_t` / `vin_ochn_attr_t` with `0x12345678`**; the driver's `set_attr` / `set_ochn_attr` validates it and returns failure directly on a mismatch
- This value is not filled in by the framework: the `MAGIC_NUMBER` macro only exists in the driver-internal header `camsys/vpf/vio_config.h` and is not in the published `hbn_vin_cfg.h`; hard-code `0x12345678` as in the board samples

**【Example】**

```c
hbn_vnode_set_attr(vin_fd, &vin_attr);          /* vin_attr see 'Quick Example' */
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_set_ochn_attr

**【Function Prototype】**

```c
/* Macro: forwards to hbn_vnode_set_ochn_attr_s, size obtained automatically via sizeof(*(attr)) */
#define hbn_vnode_set_ochn_attr(vnode_fd, ochn_id, attr) \
        hbn_vnode_set_ochn_attr_s((vnode_fd), (ochn_id), (attr), sizeof(*(attr)))
```

**【Description】**

Sets the module's output channel attributes.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id; values in the table below |
| `attr` | `vin_ochn_attr_t *` | Yes | — | Output channel attributes (whether to write DDR, packing mode, width/height stride, format, ROI and EMB parameters, etc.) |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

**`ochn_id` values**

| Value | Channel | Description |
| --- | --- | --- |
| 0 | `VIN_MAIN_FRAME` | **Data channel**: main frame, and the only channel that can run Online (OTF) |
| 1 | `VIN_ONLINE` | **Non-data channel**: no need to configure it when running Online, and do not fetch frames from it |
| 3 | `VIN_EMB` | **Data channel**: embedded data, DDR only |
| 4 | `VIN_ROI` | **Data channel**: ROI cropping, DDR only |

> Only **3 data channels** can deliver frames to users: main frame / EMB / ROI. **Online (OTF) is not a fourth parallel channel, but an output mode of the main-frame channel** — the main frame can write to DDR while also sending a copy OTF to the ISP or PYM.

- Channels 3 / 4 can only go through DDR and do not support Online
- To use a channel in Offline mode, enable the corresponding switch in the attributes (`vin_ochn_attr[x].ddr_en` / `.emb_en` / `.roi_en`)
- How EMB data is extracted (datatype demux / ROI window) is described in [Selection Criteria](#selection-criteria)

**【Example】**

```c
hbn_vnode_set_ochn_attr(vin_fd, OCHN_MAIN, &vin_attr.vin_ochn_attr[OCHN_MAIN]);
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_get_ochn_attr

**【Function Prototype】**

```c
/* Macro: forwards to hbn_vnode_get_ochn_attr_s, size obtained automatically via sizeof(*(attr)) */
#define hbn_vnode_get_ochn_attr(vnode_fd, ochn_id, attr) \
        hbn_vnode_get_ochn_attr_s((vnode_fd), (ochn_id), (attr), sizeof(*(attr)))
```

**【Description】**

Gets the module's output channel attributes.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id; same values as `hbn_vnode_set_ochn_attr` |
| `attr` | `vin_ochn_attr_t *` | Yes | — | **Out parameter**, the output channel attributes read back |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
vin_ochn_attr_t ochn_attr;
hbn_vnode_get_ochn_attr(vin_fd, OCHN_MAIN, &ochn_attr);
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_set_ichn_attr

**【Function Prototype】**

```c
/* Macro: forwards to hbn_vnode_set_ichn_attr_s, size obtained automatically via sizeof(*(attr)) */
#define hbn_vnode_set_ichn_attr(vnode_fd, ichn_id, attr) \
        hbn_vnode_set_ichn_attr_s((vnode_fd), (ichn_id), (attr), sizeof(*(attr)))
```

**【Description】**

Sets the module's input channel attributes.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ichn_id` | `uint32_t` | Yes | — | Input channel id, **fixed to 0 for VIN** |
| `attr` | `vin_ichn_attr_t *` | Yes | — | Input channel attributes (width, height, format) |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

- `vin_ichn_attr_t.format` must match the sensor's actual output format

**【Example】**

```c
hbn_vnode_set_ichn_attr(vin_fd, 0, &vin_attr.vin_ichn_attr);
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_get_ichn_attr

**【Function Prototype】**

```c
/* Macro: forwards to hbn_vnode_get_ichn_attr_s, size obtained automatically via sizeof(*(attr)) */
#define hbn_vnode_get_ichn_attr(vnode_fd, ichn_id, attr) \
        hbn_vnode_get_ichn_attr_s((vnode_fd), (ichn_id), (attr), sizeof(*(attr)))
```

**【Description】**

Gets the module's input channel attributes.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ichn_id` | `uint32_t` | Yes | — | Input channel id, **fixed to 0 for VIN** |
| `attr` | `vin_ichn_attr_t *` | Yes | — | **Out parameter**, the input channel attributes read back |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
vin_ichn_attr_t ichn_attr;
hbn_vnode_get_ichn_attr(vin_fd, 0, &ichn_attr);
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_set_ochn_buf_attr

**【Function Prototype】**

```c
hobot_status hbn_vnode_set_ochn_buf_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                         hbn_buf_alloc_attr_t *alloc_attr);
```

**【Description】**

Sets the output channel's buffer attributes; **this interface is what actually initiates buffer allocation**.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id |
| `alloc_attr` | `hbn_buf_alloc_attr_t *` | Yes | — | Contains the three members `buffers_num` / `is_contig` / `flags` |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

- Channels that need buffers are those that write to DDR: main frame `vin_ochn_attr[x].ddr_en`, ROI `.roi_en`, EMB `.emb_en`
- In Online mode the main frame does not write to DDR, so no buffer needs to be allocated
- **The channel corresponding to `ochn_id` must already be enabled**, otherwise an unsupported error is returned

**【Example】**

```c
hbn_buf_alloc_attr_t alloc_attr = { .buffers_num = 6, .is_contig = 1 };
hbn_vnode_set_ochn_buf_attr(vin_fd, OCHN_MAIN, &alloc_attr);
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_start

**【Function Prototype】**

```c
hobot_status hbn_vnode_start(hbn_vnode_handle_t vnode_fd);
```

**【Description】**

Starts the vnode.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

- Usually `hbn_vflow_start` manages the whole flow uniformly, so there is no need to call this separately

**【Example】**

```c
hbn_vnode_start(vin_fd);   /* Usually started uniformly by hbn_vflow_start */
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_stop

**【Function Prototype】**

```c
hobot_status hbn_vnode_stop(hbn_vnode_handle_t vnode_fd);
```

**【Description】**

Stops the vnode.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

- Usually `hbn_vflow_stop` manages the whole flow uniformly, so there is no need to call this separately

**【Example】**

```c
hbn_vnode_stop(vin_fd);
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_getframe

**【Function Prototype】**

```c
hobot_status hbn_vnode_getframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                uint32_t millisecondTimeout, hbn_vnode_image_t *out_img);
```

**【Description】**

Fetches one frame from the specified output channel. **Blocking interface.**

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id; same values as `hbn_vnode_set_ochn_attr` |
| `millisecondTimeout` | `uint32_t` | Yes | — | Timeout (milliseconds) |
| `out_img` | `hbn_vnode_image_t *` | Yes | — | **Out parameter**, containing frame id, timestamp, and each plane's dma-buf fd and virtual address |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

- A fetched frame **must** be returned via `hbn_vnode_releaseframe`, otherwise fetching cannot continue once the buffers are exhausted
- Use `hbn_vnode_getframe_cond` when you need conditional frame fetching

**【Example】**

```c
hbn_vnode_image_t img;
hbn_vnode_getframe(vin_fd, OCHN_MAIN, 1000, &img);   /* timeout 1s */
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_sendframe

**【Function Prototype】**

```c
hobot_status hbn_vnode_sendframe(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id,
                                 hbn_vnode_image_t *img);
```

**【Description】**

Sends frame data into an input channel, used for DDR feedback and similar scenarios.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ichn_id` | `uint32_t` | Yes | — | Input channel id |
| `img` | `hbn_vnode_image_t *` | Yes | — | The frame to send |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

- **Blocking interface, default timeout 4 s**; use `hbn_vnode_sendframe_async` in scenarios that do not need to wait
- Not needed for ordinary capture scenarios

**【Example】**

```c
hbn_vnode_sendframe(vin_fd, 0, &img);   /* Feed back: send frame to input channel */
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

### hbn_vnode_releaseframe

**【Function Prototype】**

```c
hobot_status hbn_vnode_releaseframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                    hbn_vnode_image_t *img);
```

**【Description】**

Returns one frame.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id; must match the one used when fetching |
| `img` | `hbn_vnode_image_t *` | Yes | — | The frame to return |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes VIN actually encounters are in [Return Values](#return-values).

**【Notes】**

- Used in pairs with `hbn_vnode_getframe`

**【Example】**

```c
hbn_vnode_releaseframe(vin_fd, OCHN_MAIN, &img);
```

For a complete runnable version, see [Quick Example](#quick-example) and `/app/multimedia_samples/sample_vin/` on the board.

## Data Structures
The complete fields are subject to the SDK header `hbn_vin_cfg.h`; this section is a reading version of it. The **semantics** of fields are distributed by function across the sections — `cim_isp_flyby` / `cim_pym_flyby` in [Usage](#usage), the pattern / frame-skip fields in `func` in [Constraints and Caveats](#constraints-and-caveats), and channel fields in [Interface Reference](#interface-reference).

Fields marked "filled by framework" do not need to be set by you.

### Type Overview
VIN is a single vnode externally, and all configuration is concentrated in `vin_attr_t` and issued in one call (`hbn_vnode_set_attr`); stream creation and binding are handled by `hbn_vflow_*`.

| Type | Purpose | Key members |
| --- | --- | --- |
| `vin_attr_t` | All of VIN's configuration | `vin_node_attr`, `vin_attr_ex`, `vin_ichn_attr`, `vin_ochn_attr[VIN_TYPE_INVALID]`, `vin_ochn_buff_attr[VIN_TYPE_INVALID]`, `magicNumber` |
| `vin_attr_ex_t` | Extended attributes | `cim_static_attr`, `mipi_ex_attr`, `fps_ctrl` (frame skip), `dynamic_fps_attr` (dynamic frame rate), `ipi_reset`, `bypass_enable` |
| `vin_node_attr_t` | Node-level attributes | `cim_attr`, `vcon_attr`, `lpwm_attr`, `flow_id` |
| `cim_attr_t` | Access and path configuration | `mipi_en` / `mipi_rx` / `vc_index` / `ipi_channels`, `cim_isp_flyby`, `cim_pym_flyby`, `rdma_input`, `tpg_input`, `func` |
| `vcon_attr_t` | Board-level connection configuration | `bus_main` / `bus_second`, `poc_map`, `gpios[]`, `lpwm_chn[]`, `rx_phy_mode` / `rx_phy_index` |
| `vin_ichn_attr_t` | Input channel attributes | `width`, `height`, `format` |
| `vin_ochn_attr_t` | Output channel attributes, indexed by `ochn_id` | `ddr_en` / `roi_en` / `emb_en` / `rawds_en`, `vin_basic_attr`, `roi_attr`, `emb_attr` |
| `vin_ochn_buff_attr_t` | Buffer attributes of an output channel | `buffers_num`, `flags` |

**`hw_id`**: the hardware number specified when opening VIN, **i.e. the MIPI RX channel number**.

**`ochn_id`**: VIN exposes 3 data channels — `0` main frame, `4` ROI, `3` EMB. Per-channel capabilities are in [Interface Reference](#interface-reference).

**Interfaces belong to three libraries**: `hbn_vnode_*` / `hbn_vflow_*` in `libvpf.so`, `hbn_camera_*` in `libcam.so`, and `hb_mem_*` in `libhbmem.so`.

### vin_attr_t
All of VIN's configuration, issued in one call to `hbn_vnode_set_attr`.

| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `vin_node_attr` | `vin_node_attr_t` | Node-level attributes | — | — | — |
| `vin_attr_ex` | `vin_attr_ex_t` | Extended attributes | — | — | — |
| `vin_ochn_attr` | `vin_ochn_attr_t[VIN_TYPE_INVALID]` | Output channels, indexed by `ochn_id` | — | — | — |
| `vin_ichn_attr` | `vin_ichn_attr_t` | Input channel | — | — | — |
| `vin_ochn_buff_attr` | `vin_ochn_buff_attr_t[VIN_TYPE_INVALID]` | Buffers of channels that write to DDR, indexed by `ochn_id` | — | — | — |
| `magicNumber` | `uint32_t` | Fill `0x12345678` | `0x12345678` | — | — |

### vin_node_attr_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `cim_attr` | `cim_attr_t` | Access and path selection | — | — | — |
| `lpwm_attr` | `lpwm_attr_t` | Exposure trigger | — | — | — |
| `vcon_attr` | `vcon_attr_t` | I2C / POC / GPIO / PHY and other board-level connections | — | — | — |
| `flow_id` | `uint32_t` | Filled by framework | — | — | Filled back by framework |
| `magicNumber` | `uint32_t` | **Required: `0x12345678`**. The driver's `set_attr` validates this value and returns failure directly on a mismatch | `0x12345678` | — | Must equal the driver-internal macro `MAGIC_NUMBER` |

### cim_attr_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `mipi_en` | `uint32_t` | Input source selection, 1 = MIPI | 1 | 0 | `0` / `1`, one of three alternatives with `func.enable_pattern` and `rdma_input.rdma_en` |
| `mipi_rx` | `uint32_t` | MIPI RX channel number | 0 | — | S100 `0` / `1` / `4`; S600 `0`~`5` |
| `vc_index` | `uint32_t` | Virtual channel (VC) index | 0 | 0 | `0`~`3` |
| `ipi_channels` | `uint32_t` | How many IPIs this access occupies: `1` for a single stream, `2` for DOL2. Limit 2; higher values are rejected by the driver | 1 | — | `1`~`2`, 2 for DOL2 |
| `cim_pym_flyby` | `uint32_t` | 1 = connect directly to PYM (Online) | 0 | 0 | `0` / `1`, mutually exclusive with `cim_isp_flyby` |
| `cim_isp_flyby` | `uint32_t` | 1 = connect directly to ISP (Online) | 0 | 0 | `0` / `1`, mutually exclusive with `cim_pym_flyby` |
| `y_uv_swap` | `uint32_t` | Y / UV byte-order swap switch for YUV422 input: `0` no swap (default), `1` swap. Enable only when the sensor's output YUV byte order does not match the platform; RAW input is unaffected | 0 | 0 | `0` / `1` |
| `rdma_input` | `cim_input_rdma_t` | DDR feedback input | — | — | — |
| `tpg_input` | `cim_input_tpg_t` | Test pattern input | — | — | — |
| `func` | `cim_func_desc_t` | Frame id, frame skip, pattern, etc. | — | — | — |

### cim_func_desc_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `enable_frame_id` | `uint32_t` | Whether to stamp frames with a frame id | 1 | 0 | `0` / `1` |
| `set_init_frame_id` | `uint32_t` | Starting frame id | 0 | 0 | from `0` |
| `enable_pattern` | `uint32_t` | Test pattern enable | 0 | 0 | `0` / `1`, one of three alternatives with MIPI input and `rdma_en` |
| `skip_frame` | `uint32_t` | **Frame-skip mode, not an on/off switch**: `0` no skip, `1` skip by frame-rate ratio, `2` skip the first N frames, `3` hardware frame extraction, `4` software sync, `5` `6` software timer. ≥ `7` is invalid; frame skipping is not allowed in TPG mode | 0 | 0 | `0`~`6` |
| `input_fps` | `uint32_t` | For modes `1` `4`: input frame rate, **must be greater than** `output_fps` | — | 0 | Must be greater than `output_fps` in modes `1` `4` |
| `output_fps` | `uint32_t` | For modes `1` `4`: output frame rate, **must be less than** `input_fps` | — | 0 | Must be less than `input_fps` in modes `1` `4` |
| `skip_nums` | `uint32_t` | For mode `2`: how many frames to skip after power-on | — | 0 | Used in mode `2` |
| `hw_extract_m` | `uint32_t` | For mode `3`: hardware extraction ratio — **one of m / n must be 1**, the other ≤ 63 | — | 0 | `0`~`63`, one of m / n is 1 in mode `3` |
| `hw_extract_n` | `uint32_t` | For mode `3`: same as above | — | 0 | `0`~`63`, same as above |
| `lpwm_trig_sel` | `uint32_t` | Which LPWM channel to use for trigger alignment, value `[0, 12)`; `0xffff` means not used | `0xffff` | `0xffff` | `0`~`11`, or `0xffff` for not used |
| `skip_period_us` | `uint32_t` | For modes `5` `6`: skip period (microseconds), **must be ≥ `frame_duration_us`** | — | 0 | Must be ≥ `frame_duration_us` in modes `5` `6` |
| `frame_duration_us` | `uint32_t` | For modes `5` `6`: frame period (microseconds), cannot be 0 | — | 0 | Cannot be 0 in modes `5` `6` |
| `time_phase_us` | `uint32_t` | For modes `5` `6`: phase alignment window (microseconds) | — | — | — |
| `sparate_frames_mode` | `uint32_t` | Unused by the driver (spelling as in the header); fill `0` | 0 | 0 | Unused by the driver |
| `endian_mode` | `uint32_t` | Endianness when writing to DDR | — | — | — |

### cim_input_rdma_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `rdma_en` | `uint32_t` | Feedback enable | 0 | 0 | `0` / `1`, one of three alternatives with MIPI input and `enable_pattern` |
| `stride` | `uint32_t` | Read stride | — | — | — |
| `pack_mode` | `uint32_t` | Packing mode of feedback data, same convention as `vin_basic_attr_t.pack_mode`; `stride` is calculated from it and the format | 1 | 0 | `0` / `1` |
| `buff_num` | `uint32_t` | Number of feedback buffers | — | — | — |

### cim_input_tpg_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `tpg_en` | `uint32_t` | Test pattern enable | 0 | 0 | `0` / `1` |
| `fps` | `uint32_t` | Pattern frame rate | — | — | — |

### vcon_attr_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `attr_valid` | `int32_t` | Whether this group of attributes takes effect | 1 | 0 | `0` / `1` |
| `bus_main` | `int32_t` | Primary I2C bus | — | — | — |
| `bus_second` | `int32_t` | Secondary I2C bus | — | — | — |
| `poc_map` | `int32_t` | POC power mapping, taken from DTS | — | — | — |
| `gpios` | `int32_t[VGPIO_NUM]` | GPIO indices | — | — | — |
| `sensor_err` | `int32_t[SENSOR_ERR_PIN_NUM]` | Sensor err_pin indices | — | — | — |
| `lpwm_chn` | `int32_t[LPWM_CHN_NUM]` | LPWM channel used by each sensor | — | — | — |
| `rx_phy_mode` | `int32_t` | 0 = not used, 1 = D-PHY, 2 = C-PHY | 0 | 0 | `0` not used / `1` D-PHY / `2` C-PHY |
| `rx_phy_index` | `int32_t` | RX PHY index | — | — | — |
| `rx_phy_link` | `int32_t` | 0 = not used, 1 = CSI, 2 = DSI | 0 | 0 | `0` not used / `1` CSI / `2` DSI |
| `tx_phy_mode` | `int32_t` | Whether this vcon uses a MIPI transmit (TX) PHY: `0` no, `1` as CSI, `2` as DSI. When non-zero, registers as a TX-side device with `tx_phy_index`, for bypass links to find | 0 | 0 | `0` not used / `1` CSI / `2` DSI |
| `tx_phy_index` | `int32_t` | TX PHY index | — | — | — |
| `tx_phy_link` | `int32_t` | TX PHY link index, used by composite types | — | — | — |
| `vcon_type` | `int32_t` | 0 = standalone, 1 = composite master, 2 = composite slave | 0 | 0 | `0` standalone / `1` composite master / `2` composite slave |
| `vcon_link` | `int32_t` | VCON link index, used by composite types | — | — | — |

### lpwm_attr_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `lpwm_chn_attr` | `lpwm_chn_attr_t[LPWM_CHN_NUM]` | Per-channel configuration | — | — | — |

### lpwm_chn_attr_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `enable` | `uint32_t` | Enable this channel | 0 | 0 | `0` / `1` |
| `trigger_source` | `uint32_t` | Trigger source selection | 0 | 0 | `0` / `1` |
| `trigger_mode` | `uint32_t` | Trigger mode | 0 | 0 | `0` / `1` |
| `period` | `uint32_t` | Period | — | — | — |
| `offset` | `uint32_t` | Phase offset | — | — | — |
| `duty_time` | `uint32_t` | Pulse width | — | — | — |
| `threshold` | `uint32_t` | Phase-error threshold for slow sync (microseconds), range 0-65535. `0` disables slow sync; when non-zero, gradually pulls the trigger phase toward the sync source in steps of `adjust_step`, **and requires `offset` to be less than `period`** | 0 | 0 | `0`~`65535`, unit µs; `0` disables slow sync |
| `adjust_step` | `uint32_t` | Step size for each slow-sync adjustment, range 0-15. Only takes effect when `threshold` is non-zero | 0 | 0 | `0`~`15` |

### vin_attr_ex_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `ex_attr_type` | `vin_attr_ex_type_e` | Which extended attributes take effect | — | — | — |
| `cim_static_attr` | `cim_static_attr_t` | CIM static attributes (watermark interrupt) | — | — | — |
| `mipi_ex_attr` | `mipi_attr_ex_t` | MIPI extended attributes | — | — | — |
| `fps_ctrl` | `dynamic_fps_t` | Frame skip | — | — | — |
| `dynamic_fps_attr` | `lpwm_dynamic_fps_t` | Dynamic frame-rate switching | — | — | — |
| `ipi_reset` | `uint32_t` | MIPI IPI reset | — | — | — |
| `bypass_enable` | `uint32_t` | Bypass enable | — | — | — |

### vin_ichn_attr_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `format` | `uint32_t` | Image format | `HW_FORMAT_RAW10` | — | See `HW_FORMAT_*` in `hb_vpm_data_info.h` |
| `width` | `uint32_t` | Width | — | — | — |
| `height` | `uint32_t` | Height | — | — | — |

### vin_ochn_attr_t
Indexed by `ochn_id`: `0` main frame / `4` ROI / `3` EMB.

| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `ddr_en` | `uint32_t` | This channel writes to DDR | 0 | 0 | `0` / `1` |
| `roi_en` | `uint32_t` | ROI enable | 0 | 0 | `0` / `1`, `roi_width` ≥ 32 and 4-aligned |
| `emb_en` | `uint32_t` | EMB enable | 0 | 0 | `0` / `1` |
| `rawds_en` | `uint32_t` | 2×2 downsampling enable | 0 | 0 | `0` / `1`, effective on the main frame channel only |
| `pingpong_ring` | `uint32_t` | Low-level buffer retention mode: `0` do not retain, output pauses if the application does not return buffers; `1` the low level keeps 2 buffers rotating so the hardware streams continuously. The VIN main frame usually uses `1` | — | — | — |
| `ochn_attr_type` | `vin_ochn_attr_type_e` | Which channel attributes take effect | `VIN_BASIC_ATTR` | — | `VIN_BASIC_ATTR` / `VIN_EMB_ATTR` / `VIN_ROI_ATTR` / `VIN_RAWDS_ATTR` |
| `vin_basic_attr` | `vin_basic_attr_t` | Basic attributes for writing to DDR | — | — | — |
| `rawds_attr` | `vin_rawds_attr_t` | Downsampling attributes | — | — | — |
| `roi_attr` | `struct vin_roi_attr_s` | Cropping attributes | — | — | — |
| `emb_attr` | `vin_emb_attr_t` | EMB attributes | — | — | — |
| `magicNumber` | `uint32_t` | **Required: `0x12345678`**. The driver's `set_ochn_attr` validates this value and returns failure directly on a mismatch | `0x12345678` | — | Must equal the driver-internal macro `MAGIC_NUMBER` |

### vin_basic_attr_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `pack_mode` | `uint32_t` | How data is written to DDR | 1 | 0 | `0` / `1` |
| `wstride` | `uint32_t` | Line stride | — | — | — |
| `vstride` | `uint32_t` | Frame stride | — | — | — |
| `format` | `uint32_t` | Format written to DDR | — | — | — |

### vin_rawds_attr_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `rawds_mode` | `uint32_t` | Downsampling mode | 0 | 0 | `0` / `1` |

### vin_roi_attr_s
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `roi_x` | `uint32_t` | Crop origin X | — | — | — |
| `roi_y` | `uint32_t` | Crop origin Y | — | — | — |
| `roi_width` | `uint32_t` | Crop width | — | — | — |
| `roi_height` | `uint32_t` | Crop height | — | — | — |

### vin_emb_attr_t
| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `embeded_dependence` | `uint32_t` | Relationship between embedded data and image data: `0` standalone packets (datatype `0x12`, automatically routed by CIM); `1` interleaved in the same stream as the image (must be combined with ROI extraction, see [Interface Reference](#interface-reference)) | 0 | 0 | `0` / `1` |
| `embeded_width` | `uint32_t` | EMB data width | — | — | — |
| `embeded_height` | `uint32_t` | EMB data height | — | — | — |

### vin_ochn_buff_attr_t
Indexed by `ochn_id`.

| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `buffers_num` | `uint32_t` | Number of buffers for this channel | 6 | — | Depends on path buffer requirements |
| `flags` | `int64_t` | Unused by the driver; fill `0` | 0 | 0 | Unused by the driver |
## Return Values
When an interface fails, it returns a **negative** value, the negative of the macro in the table below. The table lists the codes that **actually come back** when using the `hbn_vnode_*` interfaces:

| Error Code | Macro | Description | Common Cause | Resolution |
| --- | --- | --- | --- | --- |
| `-8` | `HBN_STATUS_INVALID_NULL_PTR` | A null pointer was passed | A required parameter was `NULL` | Check the struct pointers passed in |
| `-10` | `HBN_STATUS_ILLEGAL_ATTR` | Illegal attribute combination | `cim_isp_flyby` and `cim_pym_flyby` both 1; input-source three-way choice not matched; `vin_ichn_attr.format` disagrees with the sensor's actual output | Check item by item per [Constraints and Caveats](#constraints-and-caveats) |
| `-12` | `HBN_STATUS_FLOW_EXIST` | Duplicate stream creation on the same path | `hbn_vflow_create` called repeatedly on the same `hw_id` | Reuse the existing flow, or `hbn_vflow_destroy` first |
| `-13` | `HBN_STATUS_FLOW_UNEXIST` | Operation on a non-existent flow | The flow was destroyed and the handle is invalid | Check the handle's lifecycle |
| `-20` | `HBN_STATUS_NOT_BINDED` | Binding failed when creating the flow | `hbn_vflow_create` was not bound, or the binding order is wrong | Create and bind the flow in the order of "API Call Flow" |
| `-23` | `HBN_STATUS_NOT_SUPPORT` | The combination is not supported | Fetching frames from or setting attributes on a channel that is not enabled | Enable the corresponding channel switch first (`ddr_en` / `roi_en` / `emb_en`) |
| `-25` | `HBN_STATUS_NOMEM` | Memory allocation failed | Buffer count or resolution exceeds available memory | Reduce `buffers_num` or the resolution |
| `-43` | `HBN_STATUS_NODE_DEQUE_ERROR` | `hbn_vnode_getframe` failed to fetch a frame | Timeout is most common, usually because no frames are arriving at all | Check `fs_cnt` in `cim_stat`, then investigate MIPI and the sensor upstream |
| `-50` | `HBN_STATUS_BIND_NODE_FAIL` | Binding failed | Duplicate binding; Online binding conditions not met (not the main frame channel, or flyby not set to 1) | Check whether `ochn_id` is `0` and whether flyby is set to 1 |
| `-786462` | `HBN_STATUS_VIN_OPEN_ICHN_FAIL` | Invalid `hw_id` | Cannot open `/dev/vin<hw_id>_src` | Use a valid `hw_id` from [MIPI RX](#mipi-rx) |

> The macros are defined in `hbn_error.h`. The last row's `HBN_STATUS_VIN_*` is a composite code built by shifting the module number left by 16 bits, which is why the value is very large — `-786462` is `-0xC001E` in hexadecimal, which is more intuitive to compare against.

## Troubleshooting

### Constraints and Caveats

The following combinations are rejected directly by the driver and are easy to spot:

- `cim_isp_flyby` and `cim_pym_flyby` must not both be 1 — the Online direct connection can only choose one of ISP or PYM
- Exactly one of `mipi_en`, `func.enable_pattern`, and `rdma_input.rdma_en` must be 1 — the input source must be unique
- Online binding is only allowed on the main frame channel with flyby set to 1; Offline binding requires the corresponding channel switch to be enabled — `ddr_en` for the main frame, `.emb_en` for EMB, `.roi_en` for ROI
- When `embeded_dependence = 1`, `roi_en = 1` is required (except for YUV422 input, which is separated in software by the driver); when `roi_en` and `emb_en` are both enabled, `embeded_width` / `embeded_height` must equal `roi_width` / `roi_height`
- YUV422-8bit input is not allowed to enable ROI or RAWDS
- Frame skipping is not allowed in TPG mode; `func.skip_frame` must be `0`
- `vin_ichn_attr.width`, `roi_attr.roi_x`, and `roi_attr.roi_width` must be 4-aligned; `roi_width` at least 32, and `roi_x + roi_width` and `roi_y + roi_height` must not exceed the input image
- The main-frame channel's crop can be used together with Online: cropping takes effect on both DDR output and OTF downstream, and downstream width/height configuration must be aligned to the cropped size
- `cim_attr.mipi_rx`, `vc_index`, and `ipi_channels` must not exceed their limits (see the Range column in [Data Structures](#data-structures))
- Online binding requires CIM and downstream to be in the same CPE — cross-CPE links can only go Offline

The following combinations do not report errors but produce incorrect results; check them item by item:

- A mismatch between `pack_mode` and `format` in `vin_basic_attr` makes `wstride` inconsistent with the actual value, causing the image in DDR to be misaligned
- When `vin_ichn_attr_t.format` does not match the sensor's actual output, frames can still be fetched, but pixels are interpreted incorrectly

:::warning Note

`hw_id` is the MIPI RX channel number; the `hw_id` passed when opening VIN indicates which MIPI RX the camera is connected to.

- Valid values on S100: `0` / `1` / `4` — code that hard-codes `hw_id` to `2` or `3` fails to open on S100
- Valid values on S600: `0`–`5`

:::

### CIM Status Nodes
Each CIM exposes a set of read-only nodes under sysfs; `cim_stat` is the first entry point for access-side troubleshooting. Node names come from DTS addresses; replace with the corresponding address for whichever CIM you want to read:

<DocScope products="RDK S100">

```bash
cat /sys/devices/platform/soc/37430000.cim/cim_stat
```

CIM0 / CIM1 / CIM4 are `37430000.cim` / `37630000.cim` / `37c30000.cim`.

</DocScope>

<DocScope products="RDK S600">

```bash
cat /sys/devices/platform/soc/37430000.cim/cim_stat
```

CIM0 ~ CIM5 are `37430000.cim` / `37630000.cim` / `37830000.cim` / `37a30000.cim` / `37c30000.cim` / `37c50000.cim`.

</DocScope>

The same set of nodes can also be read from the VIN side: `/sys/class/vps/vin<hw_id>_src/cim_stat`.

`cim_stat` prints in blocks by input path, with block headers like `CIM IPI0 INFO` ~ `CIM IPI3 INFO`, one block per IPI; an IPI with no configured input source does not appear at all:

| Group | Fields | What to look at |
| --- | --- | --- |
| `source_input` | `mipi` / `test_pattern` / `ddr_in`, `mipi_rx`, `vc_index`, `ipi_channels`, `input_size`, `format` | Which of the three is the input source; whether `input_size` matches the sensor's actual output |
| `online_output` | `isp_flyby`, `pym_flyby` | Whether the Online direct connection is enabled as expected |
| `main_channel` | `ddr_en`, `rawds_en`, `format`, `pack_mode`, ROI parameters | Whether the main frame is writing to DDR |
| `roi_channel` / `emb_channel` | `emb_en`, `emb_dep`, `emb_width`, `emb_height`, ROI parameters | Whether the two bypass channels are enabled and whether the crop position is correct |
| `statistics` | `fs_cnt` / `fe_cnt`, `ipi_drop_cnt`, `drop_done_cnt`, `w_err_cnt` / `h_err_cnt`, `emb_size_error_cnt` | See the table below for interpretation |
| | `dma_done_cnt` / `dma_drop_cnt` / `dma_disable_cnt` for main / `roi` / `emb` respectively, and `free` / `request` / `process` / `done` / `used` of `buf queue` (an extra `rdma` line appears during `ddr_in` feedback) | Transfer status of each path and the five buffer states |

Interpretation:

| Symptom | Meaning and next step |
| --- | --- |
| `fs_cnt` / `fe_cnt` not increasing | Frames are not coming in. Check MIPI and the sensor upstream |
| `w_err_cnt` / `h_err_cnt` increasing | Actual image width/height does not match `vin_ichn_attr`; check `input_size` against the sensor output |
| `drop_done_cnt` increasing | Most likely IPI overflow, i.e. insufficient IPI bandwidth. Go back to [Access Assessment](./sensor_bringup/02_serdes_solution.md#integration-assessment) and recalculate |
| `ipi_drop_cnt` increasing | Frame drops on the IPI side |
| `buf queue`'s `used` does not come down for a long time | Frames are not returned on the application side; check whether `hbn_vnode_getframe` / `hbn_vnode_releaseframe` are paired |

The same directory also provides `cim_capability` (width limit of each IPI on that CIM) and `regdump` (register snapshot).

### MIPI Status Nodes
```bash
cat /sys/class/vps/mipi_host0/status/cfg    # Effective MIPI configuration
cat /sys/class/vps/mipi_host0/status/icnt   # Interrupt error classification counts
cat /sys/class/vps/mipi_host0/status/regs   # Register snapshot
```

`status/cfg` is used to confirm whether the board is actually running the parameters you configured; the error counters in `status/icnt` should all be 0 under normal conditions. Nodes are distinguished by host number, i.e. `mipi_host<hw_id>` (valid `hw_id` values in [MIPI RX](#mipi-rx)).

Under `param/` are writable debug switches, the common ones being `irq_cnt` (interrupt count threshold, after which the driver disables that interrupt to prevent an interrupt storm), `dbg_value` (enable debug logging), and `ipi_overst`. **These parameters change the driver's runtime behavior; do not adjust them casually on production configurations.**
