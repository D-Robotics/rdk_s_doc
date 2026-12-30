---
sidebar_position: 1
title: "MediaCodec User Guide"
description: "RDK S100/S600 MediaCodec encoding and decoding overview, hardware specifications, usage instructions, and troubleshooting"
toc_max_heading_level: 4
---

import DocScope from '@site/src/components/DocScope';

# MediaCodec User Guide

## Overview

MediaCodec is the RDK video and image codec API. It encapsulates two hardware acceleration units underneath and provides a unified interface upward.

- **VPU**: Video Processing Unit, responsible for H.264 / H.265 encoding and decoding
- **JPU**: JPEG Processing Unit, responsible for JPEG / MJPEG encoding and decoding

Encoding compresses YUV images into bitstreams, and decoding goes in the opposite direction. Input and output flow through **buffer queues**, driven throughout by a **state machine**; whether an API can be called depends on the current state. For the specifications of each unit, see [Hardware Specifications](#hardware-specifications).

## Hardware Specifications

### H.265/HEVC Encoder

<DocScope products="RDK S100">

- Number of VPU hardware units is 1, shared by encoding and decoding
- Performance is 4K@90fps
- Maximum input resolution is 8192 x 4096
- Minimum input resolution is 256 x 128
- Input image width must be a multiple of 32, and height must be a multiple of 8
- Input image formats support 4:2:0 / 4:2:2
- Input bit depths support 8bit, 10bit
- Supports I frames, P frames, and B frames
- Maximum number of instances is 32
- Supports input cropping
- Rate control supports CBR / VBR / AVBR / FIXQP / QPMAP
- Supports 90° / 180° / 270° rotation
- Supports vertical / horizontal / vertical+horizontal mirroring
- Long-term reference frame prediction supports custom settings
- Supports intra refresh
- Supports deblocking filter
- Supports requesting IDR
- ROI modes: mode1—up to 64 regions set importance (0–8), requires CBR / AVBR; mode2—up to 64 regions set QP (0–51), incompatible with CBR / AVBR
- GOP modes: 0 custom + 1–9 presets; for structures, see [GOP and Reference Frames](#gop-and-reference-frames)
- Complies with the ISO/IEC 23008-2 High Efficiency Video Coding (HEVC) standard

</DocScope>

<DocScope products="RDK S600">

- Number of VPU hardware units is 3, shared by encoding and decoding
- Performance is 3 × 4K@80fps
- Maximum input resolution is 8192 x 4096
- Minimum input resolution is 256 x 128
- Input image width must be a multiple of 32, and height must be a multiple of 8
- Input image formats support 4:2:0 / 4:2:2
- Input bit depths support 8bit, 10bit
- Supports I frames, P frames, and B frames
- Maximum number of instances is 32
- Supports input cropping
- Rate control supports CBR / VBR / AVBR / FIXQP / QPMAP
- Supports 90° / 180° / 270° rotation
- Supports vertical / horizontal / vertical+horizontal mirroring
- Long-term reference frame prediction supports custom settings
- Supports intra refresh
- Supports deblocking filter
- Supports requesting IDR
- ROI modes: mode1—up to 64 regions set importance (0–8), requires CBR / AVBR; mode2—up to 64 regions set QP (0–51), incompatible with CBR / AVBR
- GOP modes: 0 custom + 1–9 presets; for structures, see [GOP and Reference Frames](#gop-and-reference-frames)
- Complies with the ISO/IEC 23008-2 High Efficiency Video Coding (HEVC) standard

</DocScope>

### H.264/AVC Encoder

<DocScope products="RDK S100">

- Number of VPU hardware units is 1, shared by encoding and decoding
- Performance is 4K@90fps
- Maximum input resolution is 8192 x 4096
- Minimum input resolution is 256 x 128
- Input image width must be a multiple of 32, and height must be a multiple of 8
- Input image formats support 4:2:0 / 4:2:2
- Input bit depths support 8bit, 10bit
- Supports I frames, P frames, and B frames
- Maximum number of instances is 32
- Supports input cropping
- Rate control supports CBR / VBR / AVBR / FIXQP / QPMAP
- Supports 90° / 180° / 270° rotation
- Supports vertical / horizontal / vertical+horizontal mirroring
- Long-term reference frame prediction supports custom settings
- Supports intra refresh
- Supports deblocking filter
- Supports requesting IDR
- ROI modes: mode1—up to 64 regions set importance (0–8), requires CBR / AVBR; mode2—up to 64 regions set QP (0–51), incompatible with CBR / AVBR
- GOP modes: 0 custom + 1–9 presets; for structures, see [GOP and Reference Frames](#gop-and-reference-frames)
- Complies with the ITU-T H.264 specification

</DocScope>

<DocScope products="RDK S600">

- Number of VPU hardware units is 3, shared by encoding and decoding
- Performance is 3 × 4K@80fps
- Maximum input resolution is 8192 x 4096
- Minimum input resolution is 256 x 128
- Input image width must be a multiple of 32, and height must be a multiple of 8
- Input image formats support 4:2:0 / 4:2:2
- Input bit depths support 8bit, 10bit
- Supports I frames, P frames, and B frames
- Maximum number of instances is 32
- Supports input cropping
- Rate control supports CBR / VBR / AVBR / FIXQP / QPMAP
- Supports 90° / 180° / 270° rotation
- Supports vertical / horizontal / vertical+horizontal mirroring
- Long-term reference frame prediction supports custom settings
- Supports intra refresh
- Supports deblocking filter
- Supports requesting IDR
- ROI modes: mode1—up to 64 regions set importance (0–8), requires CBR / AVBR; mode2—up to 64 regions set QP (0–51), incompatible with CBR / AVBR
- GOP modes: 0 custom + 1–9 presets; for structures, see [GOP and Reference Frames](#gop-and-reference-frames)
- Complies with the ITU-T H.264 specification

</DocScope>

### H.265/HEVC Decoder

<DocScope products="RDK S100">

- Number of VPU hardware units is 1, shared by encoding and decoding
- Performance is 4K@90fps
- Maximum input resolution is 8192 x 4096
- Minimum input resolution is 256 x 128
- Output image format is 4:2:0
- Maximum number of instances is 32
- Complies with the ISO/IEC 23008-2 High Efficiency Video Coding (HEVC) standard

</DocScope>

<DocScope products="RDK S600">

- Number of VPU hardware units is 3, shared by encoding and decoding
- Performance is 3 × 4K@80fps
- Maximum input resolution is 8192 x 4096
- Minimum input resolution is 256 x 128
- Output image format is 4:2:0
- Maximum number of instances is 32
- Complies with the ISO/IEC 23008-2 High Efficiency Video Coding (HEVC) standard

</DocScope>

### H.264/AVC Decoder

<DocScope products="RDK S100">

- Number of VPU hardware units is 1, shared by encoding and decoding
- Performance is 4K@90fps
- Maximum input resolution is 8192 x 4096
- Minimum input resolution is 256 x 128
- Output image format is 4:2:0
- Maximum number of instances is 32
- Complies with the ITU-T H.264 specification

</DocScope>

<DocScope products="RDK S600">

- Number of VPU hardware units is 3, shared by encoding and decoding
- Performance is 3 × 4K@80fps
- Maximum input resolution is 8192 x 4096
- Minimum input resolution is 256 x 128
- Output image format is 4:2:0
- Maximum number of instances is 32
- Complies with the ITU-T H.264 specification

</DocScope>

### JPEG and MJPEG Encoder/Decoder

<DocScope products="RDK S100">

- Number of JPU hardware units is 1
- Performance is 4K@90fps
- Maximum input resolution is 8192 x 8192
- Minimum input resolution is 32 x 32
- Maximum number of instances is 64
- Input bit depths support 8bit, 12bit
- Input image formats support 4:0:0 / 4:2:0 / 4:2:2 / 4:4:0 / 4:4:4; the output image format is the same as the input image format
- Supports input cropping
- Rate control supports FIXQP (MJPEG)
- Supports 90° / 180° / 270° rotation
- Supports vertical / horizontal / vertical+horizontal mirroring
- Quantization tables support custom settings
- Huffman tables support custom settings
- Complies with the Baseline and Extended sequential profiles of the ISO/IEC 10918-1 JPEG standard

</DocScope>

<DocScope products="RDK S600">

- Number of JPU hardware units is 3
- Performance is 3 × 4K@50fps
- Maximum input resolution is 8192 x 8192
- Minimum input resolution is 32 x 32
- Maximum number of instances is 64
- Input bit depths support 8bit, 12bit
- Input image formats support 4:0:0 / 4:2:0 / 4:2:2 / 4:4:0 / 4:4:4; the output image format is the same as the input image format
- Supports input cropping
- Rate control supports FIXQP (MJPEG)
- Supports 90° / 180° / 270° rotation
- Supports vertical / horizontal / vertical+horizontal mirroring
- Quantization tables support custom settings
- Huffman tables support custom settings
- Complies with the Baseline and Extended sequential profiles of the ISO/IEC 10918-1 JPEG standard

</DocScope>

Note:

- **Combined encoding and decoding capability** refers to the sum of the encoding and decoding loads of all instances at the same moment. It is derived by summing the pixel throughput of each channel's "width × height × frame rate", counting both encoding and decoding, with the upper limit being the combined capability above
- The VPU 10bit decoding performance of RDK S100 is limited by the bus outstanding bottleneck; the specification target is 4K@80fps
- If the input size does not meet the alignment requirements, you can use the VPU read-in CROP function to crop before encoding; see [Minimal Encoding Example](#minimal-encoding-example)
- For YUV 4:2:2, the VPU only supports **encoding input** 4:2:2; hardware internally downsamples to 4:2:0 before encoding
- JPU decoding is mainly limited by bus write bandwidth; throughput for non-YUV420 8bit formats is converted proportionally by output data volume: YUV422 8bit is about 0.75 times YUV420 8bit, and YUV420 12bit is about 0.5 times



## Software Framework

![MediaCodec software framework: applications call through the MediaCodec API and components, reaching VPU / JPU hardware through the driver](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/framework.png)

Applications initiate encoding and decoding through the MediaCodec API. The API layer encapsulates parameter delivery and buffer queues, and reaches the VPU / JPU hardware units through the driver. MediaCodec is independent of the HBN vnode framework; configuration, start, and stop go through its own `hb_mm_mc_*` APIs.

## Usage Instructions

### Data Flow
A frame of data follows a fixed loop from acquisition to return: **dequeue to get → fill or read → queue to return**. There is one queue each for input and output; the caller is only responsible for getting and returning buffers, and memory is allocated by MediaCodec (or directly reuses memory from upstream modules).

![Allocation and return of buffers](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/fig2-buffer-flow.svg)

**The encoding and decoding directions are exact mirrors**—the same `media_codec_buffer_t`: during encoding, the input holds the image and the output produces the bitstream; during decoding, it is the reverse:

| | Input buffer | Output buffer |
| --- | --- | --- |
| **Encoding** | Image (`vframe_buf`) | Bitstream (`vstream_buf`) |
| **Decoding** | Bitstream (`vstream_buf`) | Image (`vframe_buf`) |

**There are two sources of input buffers**, selected by `mc_video_codec_enc_params_t.external_frame_buf`:

| Mode | `external_frame_buf` | Description |
| --- | --- | --- |
| Internal input buffer | `0` | Input memory is allocated internally by MediaCodec via hbmem; the source is transparent to the caller |
| External input buffer | `1` | Input memory comes from other modules (such as PYM output) and must also be memory allocated by hbmem |

The point of external input buffers is to **save one copy**: the image frame output by the upstream module is itself hbmem memory; use it directly as encoder input instead of copying it again.

> Even with external input buffers, **you still need to go through dequeue / queue**: after dequeuing the buffer descriptor, change the address it records to the upstream frame's address, then queue it back. The buffer memory is reused; only the content source changes.

For the complete definition of each buffer field (image frames and bitstreams), see [Core Data Structures](/Advanced_development/multimedia_development/multimedia_api/mediacodec/api#core-data-structures).
> **dequeue and queue must be paired**. If a dequeued buffer is not returned, the queue will quickly be exhausted, and subsequent dequeues will keep timing out.

### Typical Scenarios

- **Single-channel encoding**: file transcoding (reading YUV and writing the bitstream to disk) or real-time streaming (camera images sent directly to encoding via the camera path, with the bitstream sent over the network)
- **Single-channel decoding**: feeding a file back to produce YUV, or receiving a stream over the network, decoding it, and sending it to display
- **Multi-channel encoding**: batch file transcoding, or concurrent multi-camera encoding—one encoding instance per channel, sharing VPU throughput
- **Multi-channel decoding**: concurrent decoding of multiple bitstreams, used for batch processing or multi-screen video walls

For complete link diagrams for each scenario (file link and camera link), see [Application Scenarios](/Advanced_development/multimedia_development/multimedia_api/mediacodec/scene).


### Encoding Configuration

The encoder's configurable items fall into six categories, all delivered through `set_*_config` APIs, or written into `media_codec_context_t` before `hb_mm_mc_configure`: **rate control** (which rate control mode to choose), **GOP and reference frames** (frame structure and reference relationships), **Intra Refresh** (error resilience), **ROI** (region-based quality allocation), **frame Skip** (skipping frames to maintain frame rate), and **encoding tool switches** (quality / performance details).

#### Rate Control

The encoder's trade-off between **image quality** and **bitrate** is determined by `video_enc_params.rc_params.mode`: after selecting a mode, fill in the parameters corresponding to that mode.

| Mode | `mode` Value | Features |
| --- | --- | --- |
| **CBR** | `MC_AV_RC_MODE_H264CBR` / `H265CBR` | Constant bitrate. Stable bitrate; lowers quality when the scene is complex |
| **VBR** | `MC_AV_RC_MODE_H264VBR` / `H265VBR` | Variable bitrate. Quality-first; bitrate fluctuates with scene complexity |
| **AVBR** | `MC_AV_RC_MODE_H264AVBR` / `H265AVBR` | Average bitrate. Short-term fluctuations allowed; converges to the target over the long term |
| **FixQP** | `MC_AV_RC_MODE_H264FIXQP` / `H265FIXQP` / `MJPEGFIXQP` | No rate control; QP is fixed |
| **QpMap** | `MC_AV_RC_MODE_H264QPMAP` / `H265QPMAP` | Specify QP per block; finest control |

**Mode selection**:

| Usage Scenario | Recommendation | Reason |
| --- | --- | --- |
| Fixed bandwidth, predictable bitrate required | **CBR** | Stable bitrate is its sole priority |
| Local storage, quality preferred over file size | **VBR** | Gives bitrate to scene complexity |
| Most scenarios | **AVBR** | Balances both—long-term bitrate controllable and quality acceptable |
| Debugging and verification, deterministic quality required | **FixQP** | No rate control convergence process; output is reproducible |
| Fine quality allocation with ROI | **QpMap** | See [ROI](#roi) |

![Trade-offs of rate control modes](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/fig3-rate-control.svg)

For the parameter field table of each mode, see [Rate Control Parameters](/Advanced_development/multimedia_development/multimedia_api/mediacodec/api#rate-control).

#### Encoding Effect Tuning

In scenarios where customers use codec for video encoding, the bitrate mode is often set to CBR. When the encoding scene is complex, to ensure video quality, the hardware automatically increases the bitrate, causing the output video to be larger than expected. Therefore, to balance video quality and actual bitrate, the settings of `bit_rate` and `max_qp_I/P` need to be coordinated. The following shows the actual bitrate and qp under different `max_qp_I` values when the bitrate is set to 15000kbps in all-I-frame mode for scenes of different complexity (scene complexity varies; the following data is for reference only):

| Scene & Parameters | Outdoor daytime complex scene<br />bitrate(15000)<br />max_qp_I(35) | Outdoor daytime complex scene<br />bitrate(15000)<br />max_qp_I(38) | Outdoor daytime complex scene<br />bitrate(15000)<br />max_qp_I(39) |
| --- | --- | --- | --- |
| Bit allocation(bps) (higher means better image quality) | 60300045 | 42186920 | 35898230 |
| Qp avg (lower means better image quality) | 35 | 38 | 39 |

#### GOP and Reference Frames

The GOP structure determines the I-frame insertion interval and inter-frame reference relationships, and is configured by `mc_video_gop_params_t`. `gop_preset_idx` takes `0`–`9`: `0` is custom, and `1`–`9` are 9 preset structures.

##### GOP Preset Structures

Nine GOP preset structures are supported on RDK in total:

| `gop_preset_idx` | GOP Structure | Low Latency (encoding order equals display order) | GOP Size | Encoding Order | Minimum Source Frame Buffer Count | Minimum Decoded Picture Buffer Count | Intra-period (I-frame interval) Requirement |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | I | Yes | 1 | I0-I1-I2… | 1 | 1 | N/A |
| 2 | P | Yes | 1 | I0-P1-P2-P3… | 1 | 2 | N/A |
| 3 | B | Yes | 1 | I0-B1-B2-B3… | 1 | 3 | N/A |
| 4 | BP | NO | 2 | I0-B2-P1-B4-P3… | 1 | 3 | N/A |
| 5 | BBBP | Yes | 1 | I0-B3-B2-B4-P1… | 7 | 4 | N/A |
| 6 | PPPP | Yes | 4 | I0-P1-P2-P3-P4… | 1 | 2 | N/A |
| 7 | BBBB | Yes | 4 | I0-B1-B2-B3-B4… | 1 | 3 | N/A |
| 8 | BBBB BBBB | Yes | 1 | I0-B4-B3-B5-B2-B7-B6-B8-B1… | 12 | 5 | N/A |
| 9 | P | Yes | 1 | I0-P1… | 1 | 2 | N/A |

The preset GOP structures are described below.

**GOP Preset 1**

Only I frames, no mutual references;

- Low latency;

![GOP Preset 1 structure](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop1.png)

![GOP Preset 1 encoding order](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop2.png)

**GOP Preset 2**

- Only I frames and P frames;
- P frames reference 2 forward reference frames;
- Low latency;

![GOP Preset 2 structure](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop3.png)

![GOP Preset 2 encoding order](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop4.png)

**GOP Preset 3**

- Only I frames and B frames;
- B frames reference 2 forward reference frames;
- Low latency;

![GOP Preset 3 structure](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop5.png)

![GOP Preset 3 encoding order](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop6.png)

**GOP Preset 4**

- Only I frames, P frames, and B frames;
- P frames reference 2 forward reference frames;
- B frames reference 1 forward reference frame and 1 backward reference frame;

![GOP Preset 4 structure](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop7.png)

![GOP Preset 4 encoding order](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop8.png)

**GOP Preset 5**

- Only I frames, P frames, and B frames;
- P frames reference 2 forward reference frames;
- B frames reference 1 forward reference frame and 1 backward reference frame; the backward reference frame may be a P frame or a B frame;

![GOP Preset 5 structure](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop9.png)

![GOP Preset 5 encoding order](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop10.png)

**GOP Preset 6**

- Only I frames and P frames;
- P frames reference 2 forward reference frames;
- Low latency;

![GOP Preset 6 structure](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop11.png)

![GOP Preset 6 encoding order](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop12.png)

**GOP Preset 7**

- Only I frames and B frames;
- B frames reference 2 forward reference frames;
- Low latency;

![GOP Preset 7 structure](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop13.png)

![GOP Preset 7 encoding order](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop14.png)

**GOP Preset 8**

- Only I frames and B frames;
- B frames reference 1 forward reference frame and 1 backward reference frame;

![GOP Preset 8 structure](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop15.png)

![GOP Preset 8 encoding order](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop16.png)

**GOP Preset 9**

- Only I frames and P frames;
- P frames reference 1 forward reference frame;
- Low latency;

![GOP Preset 9 structure](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop17.png)

![GOP Preset 9 encoding order](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/gop18.png)


**Custom GOP** (`gop_preset_idx = 0`): the structure is described by `mc_video_custom_gop_params_t`: specify the type (I / P / B), display order (POC), QP offset, reference frames, etc. for each picture individually. One structure can describe at most 8 pictures (`MC_MAX_GOP_NUM`), and picture entries are arranged in **decoding order**.

> If a reference frame in a custom structure points to an image before the IDR frame, it is handled automatically inside the encoder.

Normal P frames reference the previous frame, so errors accumulate frame by frame. **Long-term reference frame** mode designates an already encoded frame to remain in the reference frame list for a long time, so that subsequent frames can reference it at any time, suppressing accumulated error. It is configured by `mc_video_longterm_ref_mode_t`:

| Member | Description |
| --- | --- |
| `use_longterm` | Whether to enable long-term reference frame mode; `0` off / `1` on (default `0`) |
| `longterm_pic_period` | Designate a long-term reference frame every N frames |
| `longterm_pic_using_period` | Number of frames for which the long-term reference frame is continuously used |

At runtime, it can be **dynamically adjusted** via `hb_mm_mc_set_longterm_ref_mode` without restarting the encoder.

See [GOP and Reference Frames](/Advanced_development/multimedia_development/multimedia_api/mediacodec/api#gop-and-reference-frames) for the field table.


#### Intra Refresh

Packet loss or bit errors cause temporal errors at the decoder and propagate along the reference chain to subsequent frames. **Intra Refresh** periodically inserts intra-coded blocks (MB in H.264 / CTU in H.265) inside non-I frames, giving the decoder more repair points and thereby limiting the propagation range of errors. It is suitable for scenarios where the bitstream is transmitted over unreliable channels (wireless / lossy links); it is usually not needed for local storage or reliable links.

It is configured by `mc_video_intra_refresh_params_t`; you can specify the number of rows, columns, or the step size to insert. You can also provide only the total amount and let the encoder decide internally which blocks need intra coding.

For the field table, see [Intra Refresh](/Advanced_development/multimedia_development/multimedia_api/mediacodec/api#intra-refresh).


#### ROI

ROI encoding specifies QPs for different regions of the image to achieve "high quality in important regions and bitrate savings in secondary regions". The configuration method is similar to QpMap: specify one QP value for each block **in raster scan order**.

- Block size is **16 × 16** pixels for H.264 and **32 × 32** pixels for H.265
- Each QP value occupies 1 byte, with a value range of `[0, 51]`

When ROI and rate control are enabled at the same time, the actual QP of a block is combined from the ROI table and rate control (you need to first use `hb_mm_mc_set_roi_avg_qp` to inform the encoder of the average QP of the ROI table); for the combination formula, see [ROI Encoding Parameters](/Advanced_development/multimedia_development/multimedia_api/mediacodec/api#roi-encoding-parameters).

Related APIs: `hb_mm_mc_set_roi_config` / `hb_mm_mc_get_roi_config`, `hb_mm_mc_set_roi_avg_qp` / `hb_mm_mc_get_roi_avg_qp`, and the index-based `hb_mm_mc_set_roi_config_ex` / `hb_mm_mc_get_roi_config_ex`.

For the field table, see [ROI Encoding Parameters](/Advanced_development/multimedia_development/multimedia_api/mediacodec/api#roi-encoding-parameters).


#### Frame Skip

Calling `hb_mm_mc_skip_pic` makes the frame queued **the next time** use skip mode: the encoder ignores the input image content, directly reuses the reconstructed frame of the previous frame, and outputs a P frame.

Typical use is to maintain frame rate and timestamp continuity at very low cost when the upstream does not deliver frames in time or the picture genuinely has not changed.

Three constraints:

- skip is only valid for **non-I frames**
- the input image is ignored, but the dequeue / queue flow still needs to be completed normally
- regardless of the GOP structure, skipped frames are always encoded as **P frames**


#### Encoding Tool Switches

Several built-in image quality / performance switches of the encoder can all be adjusted at runtime. For the field table of each switch, see [Encoding Quality Tools](/Advanced_development/multimedia_development/multimedia_api/mediacodec/api#encoding-quality-tools).

- **Encoding tool details** (deblocking filter, SAO, entropy coding, intra prediction, transform, mode decision): adjustment items at the coding standard implementation layer; default values suffice for most scenarios
- **Smart background encoding**: long-term reference for static background regions to reduce background bitrate
- **3D noise reduction**: temporal noise reduction to suppress noise before encoding

### API Call Flow

MediaCodec is driven by a state machine, and the legality of API calls depends on the current state. For state values, see [media_codec_state_t](/Advanced_development/multimedia_development/multimedia_api/mediacodec/api#media_codec_state_t).

#### State Transitions

![MediaCodec state transitions](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/fig1-state-machine.svg)

<details>
<summary>Expand: state transition table and two error-prone rules</summary>

The following table shows the state change after each API call succeeds.

| Call | Previous State | Next State |
| --- | --- | --- |
| `hb_mm_mc_initialize` | `UNINITIALIZED` | `INITIALIZED` |
| `hb_mm_mc_configure` | `INITIALIZED` | `CONFIGURED` |
| `hb_mm_mc_start` | `CONFIGURED` or `PAUSED` | `STARTED` |
| `hb_mm_mc_pause` | `STARTED` | `PAUSED` |
| `hb_mm_mc_flush` | `STARTED` | `FLUSHING` during the process, automatically returns to `STARTED` after completion |
| `hb_mm_mc_stop` | `STARTED` | `INITIALIZED` |
| `hb_mm_mc_release` | Any | `UNINITIALIZED` |

Two error-prone rules:

- **To resume from `PAUSED`, use `hb_mm_mc_start`**, not another API
- **After `hb_mm_mc_stop`, you cannot directly call `hb_mm_mc_start`** — `stop` resets the state to `INITIALIZED`, while `start` requires `CONFIGURED`. Calling `start` directly at this point returns `HB_MEDIA_ERR_OPERATION_NOT_ALLOWED`. To restart, you must go through `hb_mm_mc_configure` again

</details>

#### Call Sequence

Typical encoding flow (the decoding flow is in the opposite direction, with the same API sequence):

![MediaCodec API call flow mind map: main branches 1–11, item 9 is the per-frame loop](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/fig4-api-sequence.svg)

<details>
<summary>Expand: complete call sequence</summary>

1. `hb_mm_mc_get_descriptor(codec_id)` checks whether the codec is available.
2. `hb_mm_mc_get_default_context(codec_id, 1, &context)` gets the default context (`1` = encoder), then modify fields according to your service.
3. `hb_mm_mc_initialize(&context)` initializes.
4. `hb_mm_mc_set_*_config(...)` (optional) configures rate control, GOP, ROI, encoding tools, etc. via API calls, or write them directly into the context and deliver them together with `configure`; most `set_*_config` support dynamic adjustment after start; see each API description.
5. `hb_mm_mc_configure(&context)` delivers the parameters.
6. `hb_mm_mc_set_callback(...)` / `hb_mm_mc_set_vlc_buffer_listener(...)` (optional) switches to asynchronous mode — **must be before `start`**.
7. `hb_mm_mc_start(&context, &startup_params)` starts.
8. Per frame: `hb_mm_mc_dequeue_input_buffer` gets an empty buffer → fill in YUV → `hb_mm_mc_queue_input_buffer` returns it → `hb_mm_mc_dequeue_output_buffer` gets the bitstream → consume → `hb_mm_mc_queue_output_buffer` returns it.
9. Adjustable during runtime: `hb_mm_mc_set_rate_control_config`, `hb_mm_mc_request_idr_frame`, `hb_mm_mc_set_roi_config`, `hb_mm_mc_pause`, `hb_mm_mc_flush`.
10. Cleanup: `hb_mm_mc_stop(&context)` + `hb_mm_mc_release(&context)`.

</details>

#### Synchronous and Asynchronous

By default, it is **synchronous mode**: the caller actively dequeues / queues in a loop, using timeout parameters to control waiting.

After calling `hb_mm_mc_set_callback`, it enters **asynchronous mode**: the encoder/decoder notifies via callbacks when input buffers or output buffers become available, and the caller handles them in the callbacks. Asynchronous mode is suitable for scenarios where upstream data is driven by external events.

The choice between the two modes is **either/or**; `hb_mm_mc_set_callback` must be called before `hb_mm_mc_start`.

### Quick Example
The on-board sample program `sample_codec` is a directly runnable MediaCodec reference implementation. Its source code is at `/app/multimedia_samples/sample_codec/`, and it provides encoding and decoding examples for H.264 / H.265 / JPEG. For running instructions and configuration items, see [sample_codec User Guide](/Advanced_development/multimedia_development/multimedia_sample/sample_codec).

#### Minimal Encoding Example

The core sequence executed internally by the sample program for each bitstream channel (encoding as an example; decoding is the opposite direction):

```c
#include "hb_media_codec.h"

const media_codec_descriptor_t *desc = hb_mm_mc_get_descriptor(MEDIA_CODEC_ID_H264);

/* 1. Get default context, then modify service parameters */
media_codec_context_t context = {0};
hb_mm_mc_get_default_context(MEDIA_CODEC_ID_H264, 1, &context);   /* 1 = encoder */
context.video_enc_params.width   = 1920;
context.video_enc_params.height  = 1080;
context.video_enc_params.pix_fmt = MC_PIXEL_FORMAT_NV12;
/* Frame rate and bitrate are rate control parameters, not on video_enc_params */
context.video_enc_params.rc_params.mode = MC_AV_RC_MODE_H264CBR;
context.video_enc_params.rc_params.h264_cbr_params.bit_rate   = 8192;   /* Unit: kbps */
context.video_enc_params.rc_params.h264_cbr_params.frame_rate = 30;

/* 2. Initialize and configure */
hb_mm_mc_initialize(&context);
hb_mm_mc_configure(&context);

/* 3. Start */
mc_av_codec_startup_params_t startup_params = {0};
hb_mm_mc_start(&context, &startup_params);

/* 4. Per-frame loop: get input buffer -> fill YUV -> return -> get output buffer -> consume bitstream -> return */
while (frame_count--) {
    media_codec_buffer_t in_buf  = {0};
    media_codec_buffer_t out_buf = {0};
    media_codec_output_buffer_info_t out_info = {0};

    hb_mm_mc_dequeue_input_buffer(&context, &in_buf, 2000);
    /* NV12 has two planes: write Y to vir_ptr[0] (width*height bytes), UV to vir_ptr[1] */
    hb_mm_mc_queue_input_buffer(&context, &in_buf, 2000);

    hb_mm_mc_dequeue_output_buffer(&context, &out_buf, &out_info, 2000);
    /* Read out_buf.vstream_buf.size bytes of bitstream from out_buf.vstream_buf.vir_ptr and write to file */
    hb_mm_mc_queue_output_buffer(&context, &out_buf, 0);
}

/* 5. Stop and release */
hb_mm_mc_stop(&context);
hb_mm_mc_release(&context);
```

> For decoding usage, see the next section [Minimal Decoding Example](#minimal-decoding-example)—there are two differences from encoding, and if `feed_mode` is not set it fails directly.

#### Minimal Decoding Example

Isomorphic to the encoding sequence; the differences are how the context is obtained, `feed_mode` being mandatory, and the buffer direction. Complete code:

```c
#include <stdio.h>
#include <string.h>
#include "hb_media_codec.h"

FILE *fi = fopen("input.h264", "rb");
unsigned char chunk[256 * 1024];
int eos = 0;

/* 1. Get default context — passing 0 to encoder means decoder */
media_codec_context_t context = {0};
hb_mm_mc_get_default_context(MEDIA_CODEC_ID_H264, 0, &context);
context.video_dec_params.pix_fmt = MC_PIXEL_FORMAT_NV12;
/* feed_mode must be set explicitly: the default MC_FEEDING_MODE_NONE is invalid and configure will fail */
context.video_dec_params.feed_mode           = MC_FEEDING_MODE_STREAM_SIZE;
context.video_dec_params.bitstream_buf_size  = 1024 * 1024;
context.video_dec_params.bitstream_buf_count = 5;

/* 2. Initialize, configure, start — identical to encoding */
hb_mm_mc_initialize(&context);
hb_mm_mc_configure(&context);
mc_av_codec_startup_params_t startup_params = {0};
hb_mm_mc_start(&context, &startup_params);

/* 3. Feed bitstream, get images */
while (!eos) {
    media_codec_buffer_t in_buf = {0}, out_buf = {0};
    media_codec_output_buffer_info_t out_info = {0};
    size_t n = fread(chunk, 1, sizeof(chunk), fi);
    eos = (n < sizeof(chunk));          /* Reached end of file; mark the last packet */

    hb_mm_mc_dequeue_input_buffer(&context, &in_buf, 2000);
    memcpy(in_buf.vstream_buf.vir_ptr, chunk, n);
    in_buf.vstream_buf.size       = n;
    in_buf.vstream_buf.stream_end = eos;   /* Set to 1 so the decoder flushes all buffered frames */
    hb_mm_mc_queue_input_buffer(&context, &in_buf, 2000);

    while (hb_mm_mc_dequeue_output_buffer(&context, &out_buf, &out_info, 300) == 0) {
        /* Read NV12 image from out_buf.vframe_buf.vir_ptr[0] (Y) and [1] (UV) and write to file */
        hb_mm_mc_queue_output_buffer(&context, &out_buf, 0);
    }
}

/* 4. Stop and release */
hb_mm_mc_stop(&context);
hb_mm_mc_release(&context);
```

Three points differ from encoding, and the second one **fails directly** if omitted:

1. Pass `0` for `encoder` in `hb_mm_mc_get_default_context`, and change `codec_id` to the target bitstream format
2. **`feed_mode` must be explicitly set**. The default value `MC_FEEDING_MODE_NONE` (`-1`) is invalid, and `hb_mm_mc_configure` returns `HB_MEDIA_ERR_INVALID_PARAMS`. Use `MC_FEEDING_MODE_STREAM_SIZE` for byte-based feeding and `MC_FEEDING_MODE_FRAME_SIZE` for full-frame feeding
3. **The buffer directions are reversed**: input is the bitstream (write `vstream_buf`), and output is the image (read `vframe_buf`)

When feeding the bitstream, `bitstream_buf_size` must be greater than the number of bytes sent at one time; for the last packet, set `vstream_buf.stream_end` to `1`, and only then will the decoder output all buffered frames (it outputs one extra end-of-stream frame with `size = 0`, which is normal).

## Notes and Constraints

### State and Call Order

| Constraint | Description |
| --- | --- |
| Position of `hb_mm_mc_set_callback` | Must be before `hb_mm_mc_start` |
| Position of `hb_mm_mc_set_vlc_buffer_listener` | Must be before `hb_mm_mc_start` |
| States for buffer operations | The four `dequeue` / `queue` APIs are valid only in the `MEDIA_CODEC_STATE_STARTED` state |
| `codec_id` and `encoder` | Cannot be changed after `hb_mm_mc_initialize` |
| Each `set_*_config` | When called before start, must be before `hb_mm_mc_configure`; those marked "supports dynamic adjustment" can be called during runtime |

### codec Applicability

Different encoding standards support different configuration items. Calling the corresponding API on an unsupported codec returns `HB_MEDIA_ERR_UNSUPPORTED_FEATURE` or `HB_MEDIA_ERR_INVALID_PARAMS`.

| Configuration Item                              | H.264          | H.265          | MJPEG / JPEG   |
| ----------------------------------------------- | -------------- | -------------- | -------------- |
| Rate control                                    | Supported      | Supported      | FixQP only     |
| GOP / long-term reference / Intra Refresh / IDR / skip | Supported | Supported | Not supported |
| SAO                                             | Not supported  | Supported      | Not supported  |
| Entropy coding mode                             | Supported      | Not supported  | Not supported  |
| Mode decision                                   | Not supported  | Supported      | Not supported  |
| Deblocking filter / intra prediction / transform / smart background / 3D noise reduction | Supported | Supported | Not supported |
| ROI / QpMap                                     | Supported      | Supported      | Not supported  |
| VUI / user data / explicit header               | Supported      | Supported      | Not supported  |
| slice partitioning                              | Configurable   | Configurable   | Read only      |
| Rotation / mirroring                            | Supported (encoding only) | Supported (encoding only) | Supported (encoding only) |

### Parameter Settings

- **Resolution alignment**: width must be a multiple of 32, and height must be a multiple of 8. If not satisfied, use the VPU crop function to crop before encoding
- **`bitstream_buf_size` and single-frame bitstream size**: the buffer must be larger than the maximum single-frame bitstream. Set `0` to let the codec calculate it automatically
- **Combination of ROI and rate control**: the QpMap form (`mc_video_roi_params_t`) requires rate control to be enabled; for the region form (`mc_video_roi_params_ex_t`), mode 1 requires rate control, and mode 2 cannot be used together with rate control
- **Intra Refresh adaptive mode** (`intra_refresh_mode = 4`) cannot be used together with lossless encoding and ROI
- **When `external_frame_buf = 1`**: the external buffer address still needs to be filled in through the dequeue / queue flow; just change the buffer address directly

For specific fault symptoms and troubleshooting, see [FAQ](/Advanced_development/multimedia_development/multimedia_api/mediacodec/faq); for debugging nodes and status output, see [Multimedia Debugging Guide](/Advanced_development/multimedia_development/multimedia_api/multimedia_debug_guide/mediacodec_debug_guide).
