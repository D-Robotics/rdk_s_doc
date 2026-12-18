---
sidebar_position: 7
title: "Image Stitching - STITCH"
description: "RDK S100/S600 5.5.1.7 STITCH (image stitching module)"
toc_max_heading_level: 4
---

# Image Stitching - STITCH

## Overview

STITCH **places multiple input frames into one output canvas by ROI** and performs Alpha blending in overlapping regions. Typical scenarios include:

- **Robot surround view**: fisheye cameras around the body are stitched into a top-down view, for teleoperation and close-range obstacle avoidance.
- **Multiple streams composited into one for transmission**: frames from cameras such as the head, wrists, and chassis are stitched into the same canvas and output by one encoder; teleoperation and data collection only need to transmit one bitstream.
- **Ultra-wide stitching**: adjacent cameras have overlapping fields of view; Alpha blending in the overlap band produces a field of view wider than a single camera.

STITCH hardware does not include scaling, geometric transform, or color conversion units; ROI transfer is performed as 1:1 pixel mapping. The output canvas resolution is configured independently by output channel attributes and decoupled from each input resolution: it can cover only a local region of the input, or be larger than any single input. If the input image is fisheye, geometric correction must be done via GDC (see [GDC Overview](/Advanced_development/multimedia_development/multimedia_api/gdc/gdc_overview)); STITCH only writes at positions according to ROI coordinates and performs Alpha blending in overlap regions to eliminate seams. Data access supports two models: user-space offline feedback, or binding to upstream nodes via vflow; both use the same set of vnode interfaces.

Division of responsibilities between the two modules:

- **GDC — change the shape**: geometric correction, turning distorted fisheye images into top-down views (IPM)
- **STITCH — place the position**: layout and blending, placing multiple images onto one canvas, with weighted blending in overlap regions

The typical order for surround-view stitching is `Camera → GDC → STITCH → 显示/编码`. **STITCH does not perform distortion correction**; images passed to it must already be corrected, otherwise stitching seams cannot align.

## Hardware Specification

- **Input channels**: 4 (`stitch0_ich0` ~ `stitch0_ich3`)
- **Output channels**: 1 (`stitch0_och`)
- **Hardware instances**: 1 (`hw_id` fixed at 0)
- **Concurrent pipelines**: up to 5 (`ctx_id` 0-4)
- **Max ROIs per stitching**: 12
- **Input format**: NV12
- **Input size**: minimum **16 × 2**, maximum **3840 × 3840** (width × height, in pixels); width must be a multiple of 16, height must be even
- **Output canvas size**: minimum **16 × 2**, maximum **3840 × 3840** (width × height, in pixels); width must be a multiple of 16, height must be even
- **Scaling capability**: none; only 1:1 transfer and cropping

<DocScope products="RDK S100">

- **Throughput**: max frame rate decreases as the canvas grows; about 610 fps for a 1920×1080 canvas and about 183 fps for a 3840×2160 canvas

</DocScope>

<DocScope products="RDK S600">

- **Throughput**: max frame rate decreases as the canvas grows; about 687 fps for a 1920×1080 canvas and about 206 fps for a 3840×2160 canvas

</DocScope>

**Hardware constraints without a scaler**:

- The source crop window and destination placement of each ROI **must be exactly equal in size**; scaling is not supported
- To place frames of different sizes on the canvas, each path must be scaled before STITCH (for example, each path's PYM node)

## Usage

### Pipeline Planning

When planning a stitching pipeline, determine the following first:

- **Canvas size**: determined by the final image to display or encode; max 3840 × 3840, width must be a multiple of 16. The canvas is stored as NV12; one 1920 × 1080 frame is about 3.0 MB, and output buffers remain resident in memory
- **Size of each cell**: determined by how the canvas is divided. STITCH does not scale, so once sizes are fixed the upstream must scale each path to size (in video-wall scenarios, done by each path's PYM)
- **Number of input paths**: one input corresponds to one input channel, 4 channels in hardware; for more paths, either stitch in multiple stages or composite upstream first
- **Number of ROIs**: limit 12; each rectangle that needs independent placement takes one, and Alpha blending in an overlap region takes one extra; see [Typical Solution](#typical-solution-four-camera-surround-view-stitching) for the partitioning method
- **Concurrent pipelines**: there is only one STITCH instance chip-wide, with at most 5 concurrent pipelines; beyond that no more can be created; to run more stitching paths simultaneously, only merge onto the same canvas (larger canvas, more ROIs) or time-share

#### Typical Solution: Four-Camera Surround-View Stitching

STITCH placement methods fall into two categories (360° surround view, multi-view video wall); this section covers 360° surround view:

![Schematic of two types of multi-path ROI placement](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/stitch/fig2-roi-layout.svg)

A fisheye camera is mounted at the front, rear, left, and right of the body; the solution is implemented in two steps:

1. **GDC geometric correction** — each of the four fisheye images is converted into a top-down view, yielding four IPM images; see [GDC Overview](/Advanced_development/multimedia_development/multimedia_api/gdc/gdc_overview).
2. **STITCH placement and blending** — the four images are placed on one canvas according to actual positions around the body; Alpha blending is done at the boundary between adjacent paths; outputs a top-down panorama for teleoperation and close-range obstacle avoidance.

The whole solution requires three types of parameters:

| Parameter | Applies to | Content | How to obtain |
| --- | --- | --- | --- |
| GDC distortion configuration | GDC | Distortion model and mapping for each camera | Generated by `hbn_gen_gdc_cfg`, see [GDC Tool](/Advanced_development/multimedia_development/multimedia_api/gdc/gdc_tool) |
| ROI partition table | STITCH | Placement of each image on the canvas, and cropping and blending of overlap bands | Calculated from camera mounting positions and coverage of each image |
| alpha weight table | STITCH | **Per-pixel** blending weights in overlap bands, a two-dimensional weight field | Generated according to overlap geometry; this platform provides no generation tool; board `sample_gdc_stitch` ships finished bin directly with the sample. `BLENDING_MODE_ONLINE` does not need it |

##### ROI Partitioning Method

The ROI partition table describes two kinds of information: **the placement of each of the four images on the canvas**, and **the partitioning of each overlap region**. There are only two partitioning principles: **non-overlapping parts are copied directly; overlapping parts use Alpha blending**. The four paths each occupy one direct-copy ROI to fill the canvas, and the four corner overlap regions each occupy one blending ROI.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/stitch/roi-layout-4cam.png" alt="ROI partition example for four-camera surround view" width="100%" />

The figure above illustrates this partitioning: front, rear, left, and right each occupy one direct-copy ROI (`BLENDING_MODE_SRC`), and the four corner overlap regions each occupy one blending ROI (`BLENDING_MODE_ALPHA`), 8 in total. The coordinates and sizes annotated in the figure are examples of the figure itself; actual values from the board sample are given below.

Board `sample_gdc_stitch` is a directly runnable eight-ROI solution, four inputs, canvas 896 × 896:

| ROI | Placement (x, y) | Size (w × h) | Source | Blending |
| --- | --- | --- | --- | --- |
| 0 | (0, 16) | 390 × 778 | Input 2 | Direct copy |
| 1 | (506, 14) | 390 × 780 | Input 3 | Direct copy |
| 2 | (0, 598) | 896 × 298 | Input 0 | Direct copy |
| 3 | (0, 0) | 892 × 298 | Input 1 | Direct copy |
| 4 | (0, 16) | 390 × 282 | Input 2 + 1 | Alpha blending |
| 5 | (506, 14) | 388 × 284 | Input 3 + 1 | Alpha blending |
| 6 | (0, 598) | 390 × 196 | Input 2 + 0 | Alpha blending |
| 7 | (506, 598) | 390 × 196 | Input 3 + 0 | Alpha blending |

The four direct-copy ROIs first fill the canvas with the four images, and the four blending ROIs then cover the overlap regions at the four corners. **Later ROIs overwrite earlier ones**, so blending ROI indices must come after direct-copy ROIs.

### Key Configuration

#### Frame Submission Modes

`stitch_base_attr.mode` determines **where source frames come from**.

| Value | Enum | Meaning |
| --- | --- | --- |
| 0 | `STH_MODE_FB_EXTERNAL_BUF` | External buffer feedback. Source frames are sent in by user space via `hbn_vnode_sendframe` |
| 1 | `STH_MODE_FB_INTERNAL_BUF` | Internal buffer feedback |
| 2 | `STH_MODE_FLOW` | flow binding mode. Source frames come from upstream nodes bound in the vflow; user space does not send frames |

The stitching timing of external buffer feedback (`STH_MODE_FB_EXTERNAL_BUF`) is triggered by the **arrival edge of input channel 0**: when channel 0 receives a source frame, this stitching starts; other channels not yet delivered are treated as missing frames and filled by the driver with all-zero frames, so the corresponding region appears green on the display side (see [Configurations that pass setup but surface only at frame output](#runtime-phase)). Therefore it is recommended to deliver in the order **paths 1 ~ N-1 first, channel 0 last** (example in [Quick Example](#quick-example)); sending channel 0 first can also complete stitching, at the cost that current frames of the other paths do not participate in this composition. `STH_MODE_FLOW` does not require the application to send frames actively: the driver groups frames by path according to frame timestamps, and frames with time difference within a 15 ms window are grouped to trigger stitching; late frames beyond the window are dropped, while early frames trigger immediately. When frame rates or latencies differ greatly across paths, prefer `STH_MODE_FLOW`.

#### Blending Modes

`blending_attr.blending_mode` determines **the blending method of each ROI**, independent of the frame submission mode.

| Value | Enum | Needs LUT | Hardware behavior |
| --- | --- | --- | --- |
| 0 | `BLENDING_MODE_ONLINE` | No | Hardware automatically computes weights according to the `direct` direction; the transition band is derived from the ROI's own geometry. **`margin` must be `0`, `margin_inv` must be `128`**; ROI width and height may be unequal |
| 1 | `BLENDING_MODE_ALPHA` | alpha | Per-pixel weighted blending by the alpha table. **The table value is the weight of src0**: 0 takes all src1, 255 takes all src0 |
| 2 | `BLENDING_MODE_ALPHA_BETA` | alpha + beta | Weighted blending by the alpha and beta tables |
| 3 | `BLENDING_MODE_SRC` | No | Directly copies src0, pixel by pixel unchanged |
| 5 | `BLENDING_MODE_ALPHA_SRC` | alpha | Blends with src0 according to the alpha table |

> The enum values are `0,1,2,3,5` — there is no 4.

For the remaining fields of `blending_attr` (direction, gain, transition band, etc.), see [Data Structures](#data-structures).

Blending process of a single ROI: take one block from each of the two source images, blend according to `blending_mode`, and write to the placement on the canvas.

![Blending mechanism of a single ROI](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/stitch/fig4-roi-blend.svg)

alpha / beta are **per-pixel** blending weight tables. The standard approach computes the blending weights of the two paths pixel by pixel according to overlap positions in the ROI partition, producing two tables, alpha and beta:

![LUT table generation flow](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/stitch/lut-generation.svg)

The table content is provided by the caller; weights need not be standard blending: making a region transparent by gradient yields a **watermark**, and fading one path by a curve yields **background blur**.

Table layout and size: packed tightly in ROI index order; each ROI that needs a LUT occupies `roi_w × roi_h` bytes (1 byte/pixel), while direct-copy ROIs occupy none; see the "Needs LUT" column above for which modes need a LUT. Example: 4 `BLENDING_MODE_ALPHA` ROIs, area 390×282 + 388×284 + 390×196 + 390×196 = **373052** bytes, which is the alpha table size.

`BLENDING_MODE_ALPHA_BETA` must provide both alpha and beta tables.

Another balancing means alongside weight tables is gain: `blending_attr.gain_src0_yuv` / `gain_src1_yuv` are the Y/U/V gains of the two source images (scale 256 = 1.0×). The two sides of the overlap band come from different cameras; exposure and white balance may differ, and without gain, color steps appear at seams.

#### Pipeline Binding

When binding STITCH into a vflow, **only `CHN_BIND_M2M` is supported**; other binding types are rejected. At binding time, it also checks whether the input channel's `width` / `height` / `strid[0]` are equal field by field to the upstream channel attributes; if inconsistent, returns `-EINVAL`, see [Configurations that are rejected](#initialization-phase).

Typical binding: each path `VIN → ISP → YNR → PYM` forms an independent chain; the end PYM scales the frame to the cell size, then binds to STITCH's i-th input channel with `CHN_BIND_M2M`; STITCH output connects to display.

### API Call Flow

The complete call flow of one stitching from open and configure to stop flow and release is as follows:

![STITCH API call flow](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/stitch/stitch-pipeline.png)

<details>
<summary>Expand: function call reference</summary>

**Open and global configuration**

1. `hbn_vnode_open(HB_STITCH, hw_id, AUTO_ALLOC_ID, &handle)` — open one STITCH instance; `hw_id` is fixed at `0`, `handle` is an out parameter
2. `hb_mem_alloc_com_buf(size, flags, &lut_buf)` — allocate the LUT buffer; `size` is the sum of areas of ROIs that need a LUT (1 byte/pixel)
3. After filling the LUT content, call `hb_mem_flush_buf_with_vaddr(lut_buf.virt_addr, size)` to flush the cache, and fill `share_id` / `offset` / `size` into `base_attr.alpha_lut` / `base_attr.beta_lut`
4. `hbn_vnode_set_attr(handle, &base_attr)` — issue the global configuration. `stitch_base_attr` contains `mode` (frame submission mode), `roi_nums`, `img_nums`, `alpha_lut` / `beta_lut`, and `blending[]` (one entry per ROI)

**Channels and buffers**

5. `hbn_vnode_set_ichn_attr(handle, ichn_id, &ichn_attr)` — set input channels path by path; `ichn_id` takes `0` ~ `3`; fill in the width, height, and crop origin of that path's source image
6. `hbn_vnode_set_ochn_attr(handle, 0, &ochn_attr)` — set the output canvas size and the placement of each ROI; `ochn_id` is fixed at `0`
7. `hbn_vnode_set_ochn_buf_attr(handle, 0, &alloc_attr)` — configure the buffer count and memory attributes for the canvas

**Start**

8. `hbn_vnode_start(handle)` — start the vnode; when bound into a vflow, use `hbn_vflow_start()` instead

**Per frame**

9. `hbn_vnode_sendframe_async(handle, ichn_id, &img)` — asynchronously send source frames for paths 1 ~ N-1
10. `hbn_vnode_sendframe(handle, 0, &img)` — synchronously send channel 0 last; its arrival triggers this stitching
11. `hbn_vnode_getframe(handle, 0, timeout, &img)` — retrieve the whole canvas; return it with `hbn_vnode_releaseframe(handle, 0, &img)` when done

**Cleanup**

12. `hbn_vnode_stop(handle)` / `hbn_vnode_close(handle)` — stop the flow and release

</details>

### Quick Example

STITCH placement methods fall into two categories, with the same 1920 × 1080 canvas:

![Schematic of two types of multi-path ROI placement](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/stitch/fig2-roi-layout.svg)

The complete board sample is at `/app/multimedia_samples/sample_pipeline/multi_pipe_vin_isp_ynr_pym_stitch_display`.

#### Minimal Example

Two left/right camera frames of 1024×1080, overlapping by 128 pixels, stitched into one 1920×1080 wide image: the left and right paths are first directly copied as the base, and the overlap band is then covered with Alpha blending.

```c
#include <stdio.h>
#include "hbn_vpf_interface.h"
#include "hbn_sth_cfg.h"
#include "hb_mem_mgr.h"

#define AUTO_ALLOC_ID  (-1)
#define SRC_W          1024     /* Width of each source image */
#define SRC_H          1080     /* Height of each source image */
#define WALL_W         1920     /* Canvas width */
#define WALL_H         1080     /* Canvas height */
#define OVERLAP_X      896      /* Start x of overlap band on canvas = WALL_W - SRC_W */
#define OVERLAP_W      128      /* Overlap band width */
#define LUT_SIZE       (OVERLAP_W * SRC_H)

static struct stitch_base_attr base_attr = {
	.mode     = STH_MODE_FB_EXTERNAL_BUF,
	.roi_nums = 3,
	.img_nums = 2,
	.blending = {
		{ .roi_index = 0, .blending_mode = BLENDING_MODE_SRC, .uv_en = 1,
		  .src0_index = 0, .src1_index = 0,
		  .gain_src0_yuv = {256, 256, 256}, .gain_src1_yuv = {256, 256, 256} },
		{ .roi_index = 1, .blending_mode = BLENDING_MODE_SRC, .uv_en = 1,
		  .src0_index = 1, .src1_index = 1,
		  .gain_src0_yuv = {256, 256, 256}, .gain_src1_yuv = {256, 256, 256} },
		{ .roi_index = 2, .blending_mode = BLENDING_MODE_ALPHA, .uv_en = 1,
		  .src0_index = 0, .src1_index = 1,
		  .gain_src0_yuv = {256, 256, 256}, .gain_src1_yuv = {256, 256, 256} },
	},
};

static struct stitch_ch_attr inch_attr[2] = {
	{ .width = SRC_W, .height = SRC_H, .strid = {SRC_W, SRC_W},
	  .rois = { [0] = { .roi_index = 0, .roi_x = 0, .roi_y = 0 },
	            [2] = { .roi_index = 2, .roi_x = OVERLAP_X, .roi_y = 0 } } },
	{ .width = SRC_W, .height = SRC_H, .strid = {SRC_W, SRC_W},
	  .rois = { [1] = { .roi_index = 1, .roi_x = 0, .roi_y = 0 },
	            [2] = { .roi_index = 2, .roi_x = 0, .roi_y = 0 } } },
};

static struct stitch_ch_attr och_attr = {
	.width = WALL_W, .height = WALL_H, .strid = {WALL_W, WALL_W},
	.rois = {
		[0] = { .roi_index = 0, .roi_x = 0,         .roi_y = 0, .roi_w = SRC_W,     .roi_h = SRC_H },
		[1] = { .roi_index = 1, .roi_x = OVERLAP_X, .roi_y = 0, .roi_w = SRC_W,     .roi_h = SRC_H },
		[2] = { .roi_index = 2, .roi_x = OVERLAP_X, .roi_y = 0, .roi_w = OVERLAP_W, .roi_h = SRC_H },
	},
};

int main(void)
{
	hbn_vnode_handle_t sth_fd;
	hbn_buf_alloc_attr_t alloc_attr = {0};
	hb_mem_common_buf_t alpha_buf;
	hbn_vnode_image_t in_img[2] = {0};
	hbn_vnode_image_t out_img = {0};
	uint8_t *lut;
	int32_t ret, x, y;

	hb_mem_module_open();

	/* 1. Allocate alpha weight table: ROI2 is 128×1080, table size = 128×1080 bytes (1 byte/pixel) */
	ret = hb_mem_alloc_com_buf(LUT_SIZE,
			HB_MEM_USAGE_MAP_INITIALIZED | HB_MEM_USAGE_PRIV_HEAP_2_RESERVERD |
			HB_MEM_USAGE_CPU_READ_OFTEN | HB_MEM_USAGE_CPU_WRITE_OFTEN |
			HB_MEM_USAGE_CACHED, &alpha_buf);
	if (ret < 0) return ret;

	/* 2. Fill table: linear gradient 0 → 255 along x; blending band transitions from src0 to src1 left to right */
	lut = (uint8_t *)alpha_buf.virt_addr;
	for (y = 0; y < SRC_H; y++) {
		for (x = 0; x < OVERLAP_W; x++) {
			lut[y * OVERLAP_W + x] = (uint8_t)(x * 255 / (OVERLAP_W - 1));
		}
	}
	hb_mem_flush_buf_with_vaddr((uint64_t)alpha_buf.virt_addr, LUT_SIZE);
	base_attr.alpha_lut.share_id = alpha_buf.share_id;
	base_attr.alpha_lut.size     = LUT_SIZE;

	/* 3. Open STITCH node; hw_id is fixed at 0 */
	ret = hbn_vnode_open(HB_STITCH, 0, AUTO_ALLOC_ID, &sth_fd);
	if (ret < 0) return ret;

	/* 4. Global configuration */
	ret = hbn_vnode_set_attr(sth_fd, &base_attr);
	if (ret < 0) return ret;

	/* 5. Configure input channels one by one */
	for (x = 0; x < 2; x++) {
		ret = hbn_vnode_set_ichn_attr(sth_fd, x, &inch_attr[x]);
		if (ret < 0) return ret;
	}

	/* 6. Configure output canvas */
	ret = hbn_vnode_set_ochn_attr(sth_fd, 0, &och_attr);
	if (ret < 0) return ret;

	/* 7. Canvas buffer is allocated by the framework */
	alloc_attr.buffers_num = 3;
	alloc_attr.is_contig   = 1;
	alloc_attr.flags = HB_MEM_USAGE_CPU_READ_OFTEN | HB_MEM_USAGE_CPU_WRITE_OFTEN |
	                   HB_MEM_USAGE_MAP_INITIALIZED | HB_MEM_USAGE_CACHED;
	ret = hbn_vnode_set_ochn_buf_attr(sth_fd, 0, &alloc_attr);
	if (ret < 0) return ret;

	ret = hbn_vnode_start(sth_fd);
	if (ret < 0) return ret;

	/* 8. Allocate two source frame buffers (only allocated here; fill image data when actually used) */
	for (x = 0; x < 2; x++) {
		ret = hb_mem_alloc_graph_buf(SRC_W, SRC_H, MEM_PIX_FMT_NV12,
				HB_MEM_USAGE_MAP_INITIALIZED | HB_MEM_USAGE_CPU_READ_OFTEN |
				HB_MEM_USAGE_CPU_WRITE_OFTEN, SRC_W, SRC_H, &in_img[x].buffer);
		if (ret < 0) return ret;
	}

	/* 9. Send frames: path 1 async first, path 0 sync last — path 0 triggers the feedback mode */
	hbn_vnode_sendframe_async(sth_fd, 1, &in_img[1]);
	hbn_vnode_sendframe(sth_fd, 0, &in_img[0]);

	/* 10. Retrieve the stitched full canvas */
	ret = hbn_vnode_getframe(sth_fd, 0, 1000, &out_img);
	if (ret < 0) return ret;
	printf("wall: frame_id=%u, fd=%d, %dx%d\n", out_img.info.frame_id,
	       out_img.buffer.fd[0], out_img.buffer.width, out_img.buffer.height);
	hbn_vnode_releaseframe(sth_fd, 0, &out_img);

	/* 11. Clean up */
	hbn_vnode_stop(sth_fd);
	hbn_vnode_close(sth_fd);
	hb_mem_module_close();
	return 0;
}
```

The blending weights of the overlap band are given per pixel by `alpha_lut`; **the table value is the weight of src0 at that pixel**: 0 takes all src1, 255 takes all src0. The example above applies a linear gradient 0 → 255 along x, so the overlap band smoothly transitions from the right image to the left image.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/stitch/minexample-output.png" alt="Measured board output of the minimal example" width="100%" />

The figure above is the measured board output of this example: source frames are solid-color test images filled by the program (left red, right blue); the left and right segments of the canvas are direct-copy ROIs transferred as-is, and the middle 128-pixel overlap band gradients from the right color to the left color according to the alpha table. The top annotation bar was added afterwards; the canvas content is the original program output.

In non-overlapping scenarios (for example, four 960×540 paths each occupying one cell, stitched into 1920×1080), only tile the ROIs adjacently and use `BLENDING_MODE_SRC` for all of them; no LUT is needed.

If the example above is changed to a four-path video wall (four 960 × 540 paths each occupying one cell), only three changes are needed:

1. Change `roi_nums` / `img_nums` to `4`, and add `inch_attr` for two additional input channels;
2. Use `BLENDING_MODE_SRC` for all four ROIs in `blending[]`, with `src0_index` / `src1_index` both pointing to the corresponding path;
3. No longer allocate `alpha_lut` (also remove the filling of `base_attr.alpha_lut`), and tile the four ROIs in `och_attr` adjacently without overlap.

## API Reference

STITCH reuses the generic HBN vnode interfaces and has no private ioctl of its own. The commonly used interfaces:

| Interface | Purpose |
| --- | --- |
| [`hbn_vnode_open`](#hbn_vnode_open) | Open a STITCH vnode |
| [`hbn_vnode_close`](#hbn_vnode_close) | Close a STITCH vnode |
| [`hbn_vnode_set_attr`](#hbn_vnode_set_attr) | Set the module's basic attributes (`stitch_base_attr`) |
| [`hbn_vnode_set_ichn_attr`](#hbn_vnode_set_ichn_attr) | Set input channel attributes (`stitch_ch_attr`) |
| [`hbn_vnode_get_ichn_attr`](#hbn_vnode_get_ichn_attr) | Get input channel attributes |
| [`hbn_vnode_set_ochn_attr`](#hbn_vnode_set_ochn_attr) | Set output channel attributes (`stitch_ch_attr`) |
| [`hbn_vnode_get_ochn_attr`](#hbn_vnode_get_ochn_attr) | Get output channel attributes |
| [`hbn_vnode_set_ochn_buf_attr`](#hbn_vnode_set_ochn_buf_attr) | Set output channel buffer attributes |
| [`hbn_vnode_start`](#hbn_vnode_start) | Start the vnode |
| [`hbn_vnode_stop`](#hbn_vnode_stop) | Stop the vnode |
| [`hbn_vnode_getframe`](#hbn_vnode_getframe) | Get the stitching result |
| [`hbn_vnode_releaseframe`](#hbn_vnode_releaseframe) | Release frame data |
| [`hbn_vnode_sendframe`](#hbn_vnode_sendframe) | Send a source frame into an input channel (blocking) |
| [`hbn_vnode_sendframe_async`](#hbn_vnode_sendframe_async) | Send a source frame into an input channel (non-blocking) |

When bound into a vflow, use `hbn_vflow_create` / `hbn_vflow_add_vnode` / `hbn_vflow_bind_vnode` / `hbn_vflow_start` / `hbn_vflow_stop` / `hbn_vflow_destroy`; see [Base Framework - HBN](/Advanced_development/multimedia_development/multimedia_api/hbn_api) for details.

## Interface Reference

The 14 interfaces below share two common conventions, which are not repeated in each subsection.

- **Return value**: returns `HBN_STATUS_SUCESS` (0) on success, and a negative error code on failure (implemented as `-HBN_STATUS_xxx`). The codes STITCH actually encounters and handling advice are in [Return Values](#return-values).
- **Five macros**: `set_attr` / `set_ichn_attr` / `get_ichn_attr` / `set_ochn_attr` / `get_ochn_attr` are implemented as macros; `attr` must be a pointer to the corresponding struct, and `void *` cannot be passed.

### hbn_vnode_open

**【Function Prototype】**

```c
hobot_status hbn_vnode_open(hb_vnode_type vnode_type, uint32_t hw_id,
                            int32_t ctx_id, hbn_vnode_handle_t *vnode_fd);
```

**【Description】**

Opens the STITCH device node and returns the module's vnode handle. Used in pairs with `hbn_vnode_close`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_type` | `hb_vnode_type` | Yes | — | vnode type; STITCH uses `HB_STITCH` |
| `hw_id` | `uint32_t` | Yes | — | Hardware instance number. STITCH has only one hardware instance; **always pass 0** |
| `ctx_id` | `int32_t` | Yes | `AUTO_ALLOC_ID` | context id, a software concept; pass a concrete value (valid range for STITCH is 0-4), or `AUTO_ALLOC_ID` to let the framework allocate one. Out of range returns `-655407` |
| `vnode_fd` | `hbn_vnode_handle_t *` | Yes | — | **Out parameter**, the returned vnode handle |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- The STITCH instance corresponds to `/dev/stitch0_ich0` ~ `/dev/stitch0_ich3` and `/dev/stitch0_och` under `/dev`. When using `hbn_vnode_*` interfaces normally, you do not need to operate on them directly.

**【Example】**

```c
hbn_vnode_open(HB_STITCH, 0, AUTO_ALLOC_ID, &sth_fd);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_close

**【Function Prototype】**

```c
hobot_status hbn_vnode_close(hbn_vnode_handle_t vnode_fd);
```

**【Description】**

Closes the STITCH device node and releases the handle. Must be used in pairs with `hbn_vnode_open`; it is recommended to call `hbn_vflow_stop` before closing.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
hbn_vnode_close(sth_fd);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_set_attr

**【Function Prototype】**

```c
hobot_status hbn_vnode_set_attr(hbn_vnode_handle_t vnode_fd, stitch_base_attr *attr);
```

**【Description】**

Sets the module's basic attributes; for STITCH, pass `stitch_base_attr` (frame submission mode, ROI count, number of images participating in stitching, LUT descriptors, and blending configuration for each ROI).

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `attr` | `stitch_base_attr *` | Yes | — | Global configuration; fields in [stitch_base_attr](#stitch_base_attr) |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- The LUT buffers used must be allocated before this interface, with `share_id` / `offset` / `size` filled into `stitch_base_attr`
- When `roi_nums` exceeds 12, this interface fails directly (returns `-22`)

**【Example】**

```c
hbn_vnode_set_attr(sth_fd, &base_attr);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_set_ichn_attr

**【Function Prototype】**

```c
hobot_status hbn_vnode_set_ichn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id,
                                     stitch_ch_attr *attr);
```

**【Description】**

Sets the attributes of one input channel; for STITCH, pass `stitch_ch_attr` (source image width and height, line stride, and crop origin of that path).

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ichn_id` | `uint32_t` | Yes | — | Input channel id, 0-3 |
| `attr` | `stitch_ch_attr *` | Yes | — | Attributes of this input channel; fields in [stitch_ch_attr](#stitch_ch_attr) and [roi_info](#roi_info) |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- Call for the four input channels **path by path**; `width` / `height` / `strid[0]` must exactly match the incoming frame of that path, otherwise frame output fails
- Input channels use only `roi_x` / `roi_y` in `rois[]`; `roi_w` / `roi_h` may be left 0

**【Example】**

```c
hbn_vnode_set_ichn_attr(sth_fd, 0, &inch_attr[0]);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_get_ichn_attr

**【Function Prototype】**

```c
hobot_status hbn_vnode_get_ichn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id,
                                     stitch_ch_attr *attr);
```

**【Description】**

Reads back the currently effective attributes of one input channel.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ichn_id` | `uint32_t` | Yes | — | Input channel id; values same as `hbn_vnode_set_ichn_attr` |
| `attr` | `stitch_ch_attr *` | Yes | — | **Out parameter**, the input channel attributes read back |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_set_ochn_attr

**【Function Prototype】**

```c
hobot_status hbn_vnode_set_ochn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                     stitch_ch_attr *attr);
```

**【Description】**

Sets the output channel attributes; for STITCH, pass `stitch_ch_attr` (canvas width and height, line stride, and the placement and transfer block size of each ROI).

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id; STITCH has only one output, **always pass 0** |
| `attr` | `stitch_ch_attr *` | Yes | — | Output canvas attributes; fields in [stitch_ch_attr](#stitch_ch_attr) and [roi_info](#roi_info) |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- The transfer block size of each ROI is determined by `rois[].roi_w` / `roi_h` of this interface and must equal the source crop size of that ROI
- When `width` / `strid` is not a multiple of 16 bytes, this interface fails (returns `-22`)

**【Example】**

```c
hbn_vnode_set_ochn_attr(sth_fd, 0, &och_attr);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_get_ochn_attr

**【Function Prototype】**

```c
hobot_status hbn_vnode_get_ochn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                     stitch_ch_attr *attr);
```

**【Description】**

Reads back the currently effective attributes of the output channel.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id; values same as `hbn_vnode_set_ochn_attr` |
| `attr` | `stitch_ch_attr *` | Yes | — | **Out parameter**, the output canvas attributes read back |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_set_ochn_buf_attr

**【Function Prototype】**

```c
hobot_status hbn_vnode_set_ochn_buf_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                         hbn_buf_alloc_attr_t *alloc_attr);
```

**【Description】**

Sets the output channel's buffer attributes; **this interface is what actually initiates canvas buffer allocation**.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id; always pass 0 |
| `alloc_attr` | `hbn_buf_alloc_attr_t *` | Yes | — | Contains the three members `buffers_num` / `is_contig` / `flags` |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- When the application reads the stitching result, `flags` must include `HB_MEM_USAGE_CACHED`, and cache coherency must be ensured before reading `virt_addr`
- `buffers_num` determines how many canvases can be held simultaneously; too small a value causes frame retrieval to wait

**【Example】**

```c
hbn_vnode_set_ochn_buf_attr(sth_fd, 0, &alloc_attr);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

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

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- When bound into a vflow, `hbn_vflow_start` can be used instead to manage the whole flow uniformly

**【Example】**

```c
hbn_vnode_start(sth_fd);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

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

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- When bound into a vflow, `hbn_vflow_stop` can be used instead to manage the whole flow uniformly

**【Example】**

```c
hbn_vnode_stop(sth_fd);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_getframe

**【Function Prototype】**

```c
hobot_status hbn_vnode_getframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                uint32_t millisecondTimeout, hbn_vnode_image_t *out_img);
```

**【Description】**

Fetches one stitched canvas from the output channel. **Blocking interface.**

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id; always pass 0 |
| `millisecondTimeout` | `uint32_t` | Yes | — | Timeout (milliseconds) |
| `out_img` | `hbn_vnode_image_t *` | Yes | — | **Out parameter**, the whole stitched canvas |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- A fetched frame **must** be returned via `hbn_vnode_releaseframe`, otherwise fetching cannot continue once the buffers are exhausted
- When hardware processing fails, returns `-41` (rather than an ordinary frame fetch timeout); check the kernel log to locate the cause

**【Example】**

```c
hbn_vnode_getframe(sth_fd, 0, 1000, &out_img);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_releaseframe

**【Function Prototype】**

```c
hobot_status hbn_vnode_releaseframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id,
                                    hbn_vnode_image_t *img);
```

**【Description】**

Returns one canvas.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ochn_id` | `uint32_t` | Yes | — | Output channel id; must match the one used when fetching |
| `img` | `hbn_vnode_image_t *` | Yes | — | The frame to return |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
hbn_vnode_releaseframe(sth_fd, 0, &out_img);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_sendframe

**【Function Prototype】**

```c
hobot_status hbn_vnode_sendframe(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id,
                                 hbn_vnode_image_t *img);
```

**【Description】**

Sends a source frame into one input channel. **Blocking interface**, used in feedback scenarios.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ichn_id` | `uint32_t` | Yes | — | Input channel id, 0-3 |
| `img` | `hbn_vnode_image_t *` | Yes | — | The source frame to send |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- The source frame size must match `stitch_ch_attr.width` / `height` of that input channel
- Blocking path by path during multi-path feedback slows the whole-frame pace; see the next section

**【Example】**

```c
hbn_vnode_sendframe(sth_fd, 0, &in_img[0]);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

### hbn_vnode_sendframe_async

**【Function Prototype】**

```c
hobot_status hbn_vnode_sendframe_async(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id,
                                       hbn_vnode_image_t *img);
```

**【Description】**

Non-blocking version of the frame sending interface, with the same semantics as `hbn_vnode_sendframe`.

**【Parameters】**

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vnode_fd` | `hbn_vnode_handle_t` | Yes | — | The module's vnode handle |
| `ichn_id` | `uint32_t` | Yes | — | Input channel id, 0-3 |
| `img` | `hbn_vnode_image_t *` | Yes | — | The source frame to send |

**【Return Value】**

Returns `HBN_STATUS_SUCESS` (`0`) on success; on failure returns a negative error code — the codes STITCH actually encounters are in [Return Values](#return-values).

**【Notes】**

- Pattern for multi-path feedback: **paths 1 ~ N-1 are sent with `hbn_vnode_sendframe_async`, and channel 0 is sent last synchronously with `hbn_vnode_sendframe`**. Channel 0 is the trigger point of feedback mode; when it arrives, this stitching starts immediately; if channel 0 arrives first, the other paths are treated as missing frames and replaced with all-zero frames (appearing green on the display side)

**【Example】**

```c
hbn_vnode_sendframe_async(sth_fd, 1, &in_img[1]);
```

For a complete runnable version, see `/app/multimedia_samples/sample_gdc_stitch/` on the board.

## Data Structures
The complete fields are subject to the SDK header `hbn_sth_cfg.h`; this section is a reading version of it. The **semantics** of fields are distributed by function across the sections — `mode` in [Frame Submission Modes](#frame-submission-modes), `blending_mode` and LUT-related rules in [Blending Modes](#blending-modes), and channel field usage in [Interface Reference](#interface-reference).

### Type Overview

STITCH is a single vnode externally and has no function API of its own; configuration is issued in three places: global configuration via `hbn_vnode_set_attr`, and input/output channel attributes via `hbn_vnode_set_ichn_attr` / `hbn_vnode_set_ochn_attr` respectively; stream creation and binding are handled by `hbn_vflow_*`.

| Type | Purpose | Key members |
| --- | --- | --- |
| `stitch_base_attr` | Global configuration, issued via `hbn_vnode_set_attr` | `mode`, `roi_nums`, `img_nums`, `alpha_lut`, `beta_lut`, `blending[MAX_STH_ROI_NUMS]` |
| `stitch_ch_attr` | Channel attributes; input and output channels share the same struct, with asymmetric field meanings | `width`, `height`, `strid[MAX_STH_FRAME_PLAN]`, `rois[MAX_STH_ROI_NUMS]` |
| `roi_info` | Rectangle of one ROI | `roi_x`, `roi_y`, `roi_w`, `roi_h` (plus `roi_index`) |
| `blending_attr` | Blending method of one ROI | `blending_mode`, `direct`, `uv_en`, `src0_index`, `src1_index`, `margin`, `margin_inv`, `gain_src0_yuv[3]`, `gain_src1_yuv[3]` |
| `lut_attr` | Descriptor of the blending weight table | `share_id`, `offset`, `size`, `vaddr` |

**`hw_id`**: the hardware number specified when opening STITCH, fixed at `0` on this platform.

**`ochn_id`**: STITCH has only one output channel, `0`.

**The subscript of `rois[]` is the ROI number**: the driver processes them one by one in subscript order, one-to-one with `blending[]`; the `roi_index` field does not affect behavior. Input channels use only `roi_x` / `roi_y` (source image crop origin), and `roi_w` / `roi_h` may be left 0; on output channels, `roi_x` / `roi_y` are placement coordinates, `roi_w` / `roi_h` are transfer block sizes, and all four must be filled.

**Channel `width` and `strid` must be multiples of 16 bytes**, otherwise `hbn_vnode_set_ochn_attr` returns `-22`. `strid[0]` fills the actual line stride of that path's buffer: equal to `width` is the most common value; a buffer with alignment padding using its actual stride also works (measured on both boards: `strid[0] = width + 16` configuration passes, hardware reads by stride). `roi_x` / `roi_y` are recommended to be even: odd numbers shift the UV components by half a pixel on rounding.

**The interfaces belong to two libraries**: `hbn_vnode_*` / `hbn_vflow_*` in `libvpf.so`, `hb_mem_*` in `libhbmem.so`.

### stitch_base_attr

Issued in one call to `hbn_vnode_set_attr`.

| Field | Type | Description |
| --- | --- | --- |
| `mode` | `uint32_t` | Frame submission mode; values in [Frame Submission Modes](#frame-submission-modes) |
| `roi_nums` | `uint32_t` | Number of ROIs in this stitching, limit 12 |
| `img_nums` | `uint32_t` | Number of input images participating in stitching, value 1-4 |
| `alpha_lut` | `lut_attr` | Alpha weight table; must be provided for the modes that use it |
| `beta_lut` | `lut_attr` | Beta weight table; only needed for `BLENDING_MODE_ALPHA_BETA` |
| `blending` | `blending_attr[MAX_STH_ROI_NUMS]` | One blending configuration per ROI, indexed by ROI subscript |

### stitch_ch_attr

Input channels and output channels **share the same struct**; the same field has different meanings on the two sides.

| Field | Type | Description |
| --- | --- | --- |
| `width` / `height` | `uint32_t` | Input side: source image width and height of that path, must exactly match incoming frames; output side: canvas width and height |
| `strid` | `uint32_t[MAX_STH_FRAME_PLAN]` | `strid[0]` = Y line stride, `strid[1]` = UV line stride; fill the buffer's actual stride, not required to equal `width`, must be a multiple of 16 bytes |
| `rois` | `roi_info[MAX_STH_ROI_NUMS]` | Input side uses only `roi_x` / `roi_y` as crop origin; output side must fill all four fields |

### roi_info

Rectangle of one ROI.

| Field | Type | Description |
| --- | --- | --- |
| `roi_index` | `uint32_t` | Not read by the framework; the subscript is the ROI number |
| `roi_x` / `roi_y` | `uint32_t` | Input side = source image crop origin; output side = canvas placement coordinates |
| `roi_w` / `roi_h` | `uint32_t` | Transfer block size, used on the output side only |

### blending_attr

One entry per ROI, describing the two source images and blending method for this region.

| Field | Type | Description |
| --- | --- | --- |
| `blending_mode` | `uint32_t` | Blending mode; values in [Blending Modes](#blending-modes) |
| `direct` | `uint32_t` | Blending direction, values `0`=top-left `1`=bottom-right `2`=bottom-left `3`=top-right (enums `BLENDING_DIRECT_LT` / `_RB` / `_LB` / `_RT`). `BLENDING_MODE_ONLINE` uses it to determine the transition band direction; other modes do not validate it; board `sample_gdc_stitch` fills `0` ~ `3` respectively according to the corner on its 4 `BLENDING_MODE_ALPHA` ROIs |
| `uv_en` | `uint32_t` | Whether to transfer UV components as well, values 0 / 1 |
| `src0_index` / `src1_index` | `uint32_t` | Input channel numbers of the two source images, values 0-3 |
| `margin` / `margin_inv` | `uint32_t` | Transition band parameters. **Only `BLENDING_MODE_ONLINE` validates these two values, and only accepts `0` / `128`**; other blending modes do not validate them (board `sample_gdc_stitch` uses `10` / `0` for each ROI) |
| `gain_src0_yuv` / `gain_src1_yuv` | `uint32_t[3]` | Y/U/V gains of the two source images (`[0]`=Y, `[1]`=U, `[2]`=V), scale 256 = 1.0× |

### lut_attr

| Field | Type | Description |
| --- | --- | --- |
| `share_id` | `int32_t` | hbmem share ID holding the LUT (return value of `hb_mem_alloc_com_buf`) |
| `offset` | `uint64_t` | Offset of the table within the buffer |
| `size` | `uint64_t` | Table size (bytes); fill 0 to indicate the table is not used |
| `vaddr` | `uint64_t` | User-space virtual address |

## Return Values

| Return Value | Macro | Meaning and next step |
| --- | --- | --- |
| `-8` | `HBN_STATUS_INVALID_NULL_PTR` | A null pointer was passed; frame retrieval also returns this value after a source frame is dropped by the driver, see [Configurations that pass setup but surface only at frame output](#runtime-phase) |
| `-22` | `-EINVAL` | Illegal attribute combination (size mismatch, alignment not satisfied, etc.) |
| `-41` | `HBN_STATUS_NODE_POLL_HUP` | Hardware processing failed, and the driver sent a hang-up signal to the frame retrieval queue. Check the kernel line `hw process faild` to confirm the cause |
| `-655368` | `HBN_STATUS_STH_INVALID_NULL_PTR` | Null pointer on the STITCH side |
| `-655369` | `HBN_STATUS_STH_INVALID_PARAMETER` | Invalid parameter on the STITCH side |
| `-655389` | `HBN_STATUS_STH_OPEN_OCHN_FAIL` | Failed to open the output channel |
| `-655390` | `HBN_STATUS_STH_OPEN_ICHN_FAIL` | Failed to open the input channel |
| `-655407` | `HBN_STATUS_STH_INIT_BIND_ERROR` | Binding initialization failed |
| `-655411` | `HBN_STATUS_STH_INVALID_VERSION` | Version mismatch |

## Troubleshooting

### Constraints and Caveats

#### Initialization Phase

| Constraint | Symptom |
| --- | --- |
| Binding type is not `CHN_BIND_M2M` | `-EINVAL`, log `stitch only support CHN_BIND_M2M` |
| `roi_nums > 12` | `hbn_vnode_set_attr` returns `-22` |
| `img_nums > 4` | `hbn_vnode_set_attr` returns `-22` |
| `width` / `strid` is not a multiple of 16 bytes | Returns `-22` on the input side in `hbn_vnode_set_ichn_attr`, and on the output side in `hbn_vnode_set_ochn_attr` |

#### Runtime Phase

| Misconfiguration | Symptom after misconfiguration |
| --- | --- |
| ROI size differs from source crop size | Frame output fails, `getframe` returns `-41`, kernel `reg status = 0x2`. STITCH does not scale |
| A mode that should have a LUT is given no LUT | Frame output fails, `getframe` returns `-41`, kernel `reg status = 0x40` |
| Write order of ROIs | Written sequentially by subscript `0 → roi_nums-1`; **later writes overwrite earlier ones**. In overlap regions, blending ROIs must come after the whole-block ROIs being overwritten, otherwise the blending result is covered by later direct copies |
| Areas of the canvas not covered by any ROI | Not written, keeping the buffer as-is. With an uninitialized buffer, such areas appear **pure green rather than black**; do not mistake it for an image error during troubleshooting |
| Source frame format is not NV12, or channel `width` / `strid` does not match the incoming frame | `sendframe` accepts it as usual; the frame is dropped by the driver, `getframe` gets no canvas (returns `-8`), and the kernel prints `drop frame, drop_flag = 1` |
| Odd height of input or canvas | No error at configuration; frame output fails: `getframe` returns `-41` |

### Debug Nodes

The nodes are under `stitch0_ich0`; the output channel `stitch0_och` does not have this set of nodes:

```bash
cat /sys/class/vps/stitch0_ich0/loading        # Hardware utilization; default sampling window 200 ms
cat /sys/class/vps/stitch0_ich0/hw_timeout     # Hardware timeout; default 1000 ms
cat /sys/class/vps/stitch0_ich0/regdump        # Register snapshot, read-only
```

- `loading` is meaningful only while running; if read too close to the previous read it returns `0.0 %`; read it from another session while streaming, with an interval of 1 s or more.
- The sampling window of `loading` is writable: `echo 1000 > /sys/class/vps/stitch0_ich0/loading`, range `(0, 10000]` ms; writing 0 falls back to the default.
- `hw_timeout` is writable: `echo 2000 > /sys/class/vps/stitch0_ich0/hw_timeout`, valid range 1-5000 ms; writing 0 or above 5000 reads back 0, not falling back to the default (measured on both boards).
- Frame rate is not on the STITCH node; see the flow-level `/sys/class/vps/flow/fps`.
