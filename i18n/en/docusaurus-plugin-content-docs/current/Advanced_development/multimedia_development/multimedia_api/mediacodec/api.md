---
sidebar_position: 2
title: "MediaCodec API Reference"
description: "RDK S100/S600 MediaCodec 70 interface descriptions, data structures and return values"
toc_max_heading_level: 4
---

import DocScope from '@site/src/components/DocScope';

# MediaCodec API Reference

This document describes the 70 interfaces, data structures, and return value conventions one by one; for hardware specifications and usage instructions, see [MediaCodec Usage Guide](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage).

## API Reference

MediaCodec has 70 interfaces in total. Most configuration interfaces come in **pairs** of `get_*` / `set_*`: `set_*` issues parameters, and `get_*` reads back the current values.

### Lifecycle and State

| Interface | Function |
| --- | --- |
| [`hb_mm_mc_get_descriptor`](#hb_mm_mc_get_descriptor) | Query codec description information to determine whether the codec is available |
| [`hb_mm_mc_get_default_context`](#hb_mm_mc_get_default_context) | Get the default context |
| [`hb_mm_mc_initialize`](#hb_mm_mc_initialize) | Initialize the codec and context |
| [`hb_mm_mc_configure`](#hb_mm_mc_configure) | Issue parameters and make the configuration take effect |
| [`hb_mm_mc_start`](#hb_mm_mc_start) | Start encoding/decoding |
| [`hb_mm_mc_stop`](#hb_mm_mc_stop) | Stop and reset |
| [`hb_mm_mc_pause`](#hb_mm_mc_pause) | Pause |
| [`hb_mm_mc_flush`](#hb_mm_mc_flush) | Clear input and output buffer queues |
| [`hb_mm_mc_release`](#hb_mm_mc_release) | Release the codec |
| [`hb_mm_mc_get_state`](#hb_mm_mc_get_state) | Query the current state |
| [`hb_mm_mc_get_status`](#hb_mm_mc_get_status) | Query detailed runtime status |

### Callbacks and Device Association

| Interface | Function |
| --- | --- |
| [`hb_mm_mc_set_callback`](#hb_mm_mc_set_callback) | Set callbacks and switch to asynchronous mode |
| [`hb_mm_mc_set_vlc_buffer_listener`](#hb_mm_mc_set_vlc_buffer_listener) | Set the bitstream buffer size listener callback |
| [`hb_mm_mc_set_camera`](#hb_mm_mc_set_camera) | Specify associated camera channel information |
| [`hb_mm_mc_vpf_init`](#hb_mm_mc_vpf_init) | Associate with a VPF channel |
| [`hb_mm_mc_get_fd`](#hb_mm_mc_get_fd) | Get the device fd |
| [`hb_mm_mc_close_fd`](#hb_mm_mc_close_fd) | Close the device fd |

### Data Transfer

| Interface | Function |
| --- | --- |
| [`hb_mm_mc_dequeue_input_buffer`](#hb_mm_mc_dequeue_input_buffer) | Get an idle input buffer |
| [`hb_mm_mc_queue_input_buffer`](#hb_mm_mc_queue_input_buffer) | Return an input buffer |
| [`hb_mm_mc_dequeue_output_buffer`](#hb_mm_mc_dequeue_output_buffer) | Get an output buffer containing results |
| [`hb_mm_mc_queue_output_buffer`](#hb_mm_mc_queue_output_buffer) | Return an output buffer |

### Bitrate and IDR Control

| Interface | Function |
| --- | --- |
| [`hb_mm_mc_get_rate_control_config`](#hb_mm_mc_get_rate_control_config) | Read rate control parameters |
| [`hb_mm_mc_set_rate_control_config`](#hb_mm_mc_set_rate_control_config) | Set rate control parameters |
| [`hb_mm_mc_get_max_bit_rate_config`](#hb_mm_mc_get_max_bit_rate_config) | Read the maximum bitrate |
| [`hb_mm_mc_set_max_bit_rate_config`](#hb_mm_mc_set_max_bit_rate_config) | Set the maximum bitrate |
| [`hb_mm_mc_get_longterm_ref_mode`](#hb_mm_mc_get_longterm_ref_mode) | Read long-term reference frame configuration |
| [`hb_mm_mc_set_longterm_ref_mode`](#hb_mm_mc_set_longterm_ref_mode) | Set long-term reference frame mode |
| [`hb_mm_mc_get_intra_refresh_config`](#hb_mm_mc_get_intra_refresh_config) | Read Intra Refresh configuration |
| [`hb_mm_mc_set_intra_refresh_config`](#hb_mm_mc_set_intra_refresh_config) | Set Intra Refresh |
| [`hb_mm_mc_request_idr_frame`](#hb_mm_mc_request_idr_frame) | Request output of an IDR frame |
| [`hb_mm_mc_request_idr_header`](#hb_mm_mc_request_idr_header) | Enable / disable IDR frames |
| [`hb_mm_mc_enable_idr_frame`](#hb_mm_mc_enable_idr_frame) | Enable / disable IDR frames |
| [`hb_mm_mc_skip_pic`](#hb_mm_mc_skip_pic) | Skip the current picture |

### Encoding Quality Tools

| Interface | Function |
| --- | --- |
| [`hb_mm_mc_get_deblk_filter_config`](#hb_mm_mc_get_deblk_filter_config) | Read deblocking filter configuration |
| [`hb_mm_mc_set_deblk_filter_config`](#hb_mm_mc_set_deblk_filter_config) | Set deblocking filter |
| [`hb_mm_mc_get_sao_config`](#hb_mm_mc_get_sao_config) | Read SAO configuration |
| [`hb_mm_mc_set_sao_config`](#hb_mm_mc_set_sao_config) | Set SAO |
| [`hb_mm_mc_get_entropy_config`](#hb_mm_mc_get_entropy_config) | Read entropy coding configuration |
| [`hb_mm_mc_set_entropy_config`](#hb_mm_mc_set_entropy_config) | Set entropy coding mode |
| [`hb_mm_mc_get_pred_unit_config`](#hb_mm_mc_get_pred_unit_config) | Read intra prediction configuration |
| [`hb_mm_mc_set_pred_unit_config`](#hb_mm_mc_set_pred_unit_config) | Set intra prediction parameters |
| [`hb_mm_mc_get_transform_config`](#hb_mm_mc_get_transform_config) | Read transform coding configuration |
| [`hb_mm_mc_set_transform_config`](#hb_mm_mc_set_transform_config) | Set transform parameters |
| [`hb_mm_mc_get_mode_decision_config`](#hb_mm_mc_get_mode_decision_config) | Read mode decision configuration |
| [`hb_mm_mc_set_mode_decision_config`](#hb_mm_mc_set_mode_decision_config) | Set mode decision parameters |
| [`hb_mm_mc_get_smart_bg_enc_config`](#hb_mm_mc_get_smart_bg_enc_config) | Read smart background encoding configuration |
| [`hb_mm_mc_set_smart_bg_enc_config`](#hb_mm_mc_set_smart_bg_enc_config) | Set smart background encoding |
| [`hb_mm_mc_get_3dnr_enc_config`](#hb_mm_mc_get_3dnr_enc_config) | Read 3D noise reduction configuration |
| [`hb_mm_mc_set_3dnr_enc_config`](#hb_mm_mc_set_3dnr_enc_config) | Set 3D noise reduction |

### ROI Encoding

| Interface | Function |
| --- | --- |
| [`hb_mm_mc_get_roi_config`](#hb_mm_mc_get_roi_config) | Read ROI configuration |
| [`hb_mm_mc_set_roi_config`](#hb_mm_mc_set_roi_config) | Set ROI encoding |
| [`hb_mm_mc_get_roi_config_ex`](#hb_mm_mc_get_roi_config_ex) | Read ROI region configuration by index |
| [`hb_mm_mc_set_roi_config_ex`](#hb_mm_mc_set_roi_config_ex) | Set ROI region configuration by index |
| [`hb_mm_mc_get_roi_avg_qp`](#hb_mm_mc_get_roi_avg_qp) | Read ROI average QP |
| [`hb_mm_mc_set_roi_avg_qp`](#hb_mm_mc_set_roi_avg_qp) | Set ROI average QP |

### Bitstream Structure and User Data

| Interface | Function |
| --- | --- |
| [`hb_mm_mc_get_vui_config`](#hb_mm_mc_get_vui_config) | Read VUI configuration |
| [`hb_mm_mc_set_vui_config`](#hb_mm_mc_set_vui_config) | Set VUI |
| [`hb_mm_mc_get_vui_timing_config`](#hb_mm_mc_get_vui_timing_config) | Read VUI timing configuration |
| [`hb_mm_mc_set_vui_timing_config`](#hb_mm_mc_set_vui_timing_config) | Set VUI timing information |
| [`hb_mm_mc_get_slice_config`](#hb_mm_mc_get_slice_config) | Read slice parameters |
| [`hb_mm_mc_set_slice_config`](#hb_mm_mc_set_slice_config) | Set slice parameters |
| [`hb_mm_mc_insert_user_data`](#hb_mm_mc_insert_user_data) | Insert user-defined data |
| [`hb_mm_mc_get_user_data`](#hb_mm_mc_get_user_data) | Get user data |
| [`hb_mm_mc_release_user_data`](#hb_mm_mc_release_user_data) | Release user data |
| [`hb_mm_mc_get_explicit_header_config`](#hb_mm_mc_get_explicit_header_config) | Read explicit header configuration |
| [`hb_mm_mc_set_explicit_header_config`](#hb_mm_mc_set_explicit_header_config) | Set explicit header |

### MJPEG / JPEG Encoding

| Interface | Function |
| --- | --- |
| [`hb_mm_mc_get_mjpeg_config`](#hb_mm_mc_get_mjpeg_config) | Read MJPEG encoding parameters |
| [`hb_mm_mc_set_mjpeg_config`](#hb_mm_mc_set_mjpeg_config) | Set MJPEG encoding parameters |
| [`hb_mm_mc_get_jpeg_config`](#hb_mm_mc_get_jpeg_config) | Read JPEG encoding parameters |
| [`hb_mm_mc_set_jpeg_config`](#hb_mm_mc_set_jpeg_config) | Set JPEG encoding parameters |

## Interface Reference
The 70 interfaces below share the following conventions, which are not repeated in each subsection.

- **Return value**: returns `0` on success, and a negative error code on failure; for meanings, see [Return Values](#return-values).
- **Dynamic adjustment**: configuration interfaces marked "supports dynamic adjustment" can be called during runtime after `hb_mm_mc_start` and take effect immediately.

### Lifecycle and State

#### hb_mm_mc_get_descriptor

**【Function Prototype】**

```c
const media_codec_descriptor_t *hb_mm_mc_get_descriptor( media_codec_id_t codec_id);
```

**【Description】**

Queries the description information of the specified codec. A `NULL` return means the codec is unavailable on the current platform; use this to check availability before creating a pipeline.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `codec_id` | `media_codec_id_t` | codec type, values in [media_codec_id_t](#media_codec_id_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- This interface does not depend on a context and can be called at any time.

**【Example】**

```c
const media_codec_descriptor_t *desc = hb_mm_mc_get_descriptor(MEDIA_CODEC_ID_H264);  /* NULL = unavailable */
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_default_context

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_default_context(media_codec_id_t codec_id, hb_bool encoder, media_codec_context_t *context);
```

**【Description】**

Gets the default context of the specified codec. Pass `1` for `encoder` to get an encoder context, and `0` to get a decoder context. After obtaining the defaults, the caller modifies fields as needed and passes the context to `hb_mm_mc_initialize`.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `codec_id` | `media_codec_id_t` | codec type, values in [media_codec_id_t](#media_codec_id_t) |
| `encoder` | `hb_bool` | `1` for encoder, `0` for decoder |
| `context` | `media_codec_context_t *` | **Out parameter**. codec context |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Business parameters such as resolution, bitrate, and GOP all need to be modified based on the default values.

**【Example】**

```c
media_codec_context_t context = {0};
hb_mm_mc_get_default_context(MEDIA_CODEC_ID_H264, 1, &context);  /* 1 = encoder */
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_initialize

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_initialize(media_codec_context_t *context);
```

**【Description】**

Initializes the codec and context, making them configurable. Only valid when called in the `MEDIA_CODEC_STATE_UNINITIALIZED` state. On success, enters the `MEDIA_CODEC_STATE_INITIALIZED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- `codec_id` and `encoder` in `context` must be determined beforehand and cannot be changed after initialization.

**【Example】**

```c
hb_mm_mc_initialize(&context);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_configure

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_configure(media_codec_context_t *context);
```

**【Description】**

Issues the parameters already filled in the context to the codec so that they take effect. Requires the `MEDIA_CODEC_STATE_INITIALIZED` state. On success, enters the `MEDIA_CODEC_STATE_CONFIGURED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- If any `set_*_config` interface needs to be configured before start, it should be done before `hb_mm_mc_configure`.

**【Example】**

```c
hb_mm_mc_configure(&context);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_start

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_start(media_codec_context_t *context, const mc_av_codec_startup_params_t * info);
```

**【Description】**

Starts encoding/decoding processing. The VPU creates codec instances, registers frame buffers, generates encoding headers, etc. accordingly. Requires the `MEDIA_CODEC_STATE_CONFIGURED` state. On success, enters the `MEDIA_CODEC_STATE_STARTED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `info` | `mc_av_codec_startup_params_t *` | startup parameters, see [mc_av_codec_startup_params_t](#mc_av_codec_startup_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- `hb_mm_mc_set_callback` and `hb_mm_mc_set_vlc_buffer_listener` must be called before this interface.

**【Example】**

```c
mc_av_codec_startup_params_t startup_params = {0};
hb_mm_mc_start(&context, &startup_params);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_stop

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_stop(media_codec_context_t *context);
```

**【Description】**

Stops encoding/decoding processing and resets the instance. On success, returns to the `MEDIA_CODEC_STATE_INITIALIZED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
hb_mm_mc_stop(&context);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_pause

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_pause(media_codec_context_t *context);
```

**【Description】**

Pauses encoding/decoding processing. Input buffers are no longer consumed while paused. On success, enters the `MEDIA_CODEC_STATE_PAUSED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
hb_mm_mc_pause(&context);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_flush

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_flush(media_codec_context_t *context);
```

**【Description】**

Clears unprocessed buffers from the input and output buffer queues. Enters the `MEDIA_CODEC_STATE_FLUSHING` state during execution, and automatically returns to the `MEDIA_CODEC_STATE_STARTED` state when clearing completes.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- flush discards existing data in the queues; use it when switching bitstreams or realigning timestamps.

**【Example】**

```c
hb_mm_mc_flush(&context);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_release

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_release(media_codec_context_t *context);
```

**【Description】**

Releases the codec and the instance resources it occupies. It is recommended to call `hb_mm_mc_stop` first. After release, returns to the `MEDIA_CODEC_STATE_UNINITIALIZED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
hb_mm_mc_release(&context);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_state

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_state(media_codec_context_t *context, media_codec_state_t *state);
```

**【Description】**

Queries the current state of MediaCodec; values in [media_codec_state_t](#media_codec_state_t).

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `state` | `media_codec_state_t *` | **Out parameter**. codec state, see [media_codec_state_t](#media_codec_state_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Useful during debugging to confirm whether an interface is called in an allowed state.

**【Example】**

```c
media_codec_state_t state;
hb_mm_mc_get_state(&context, &state);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_status

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_status(media_codec_context_t *context, mc_inter_status_t *status);
```

**【Description】**

Queries detailed runtime status information of the codec (frame count, buffer usage, etc.); values in [mc_inter_status_t](#mc_inter_status_t).

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `status` | `mc_inter_status_t *` | **Out parameter**. detailed codec status, see [mc_inter_status_t](#mc_inter_status_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
mc_inter_status_t status;
hb_mm_mc_get_status(&context, &status);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

### Callbacks and Device Association

#### hb_mm_mc_set_callback

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_callback(media_codec_context_t *context, const media_codec_callback_t *callback, hb_ptr userdata);
```

**【Description】**

Sets callback functions; the encoder/decoder then switches to **asynchronous mode**: when an input buffer or output buffer becomes available, the codec notifies via callback and the caller handles it in the callback without polling.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `callback` | `media_codec_callback_t *` | callback functions |
| `userdata` | `hb_ptr` | user data pointer, passed back as an argument in callbacks |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Must be called before `hb_mm_mc_start`.
- Choose either asynchronous mode or synchronous polling mode; after setting callbacks, do not actively dequeue in business threads.

**【Example】**

```c
media_codec_callback_t callback = {0};
hb_ptr userdata = 0;
hb_mm_mc_set_callback(&context, &callback, userdata);  /* Enters asynchronous mode afterwards */
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_vlc_buffer_listener

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_vlc_buffer_listener( media_codec_context_t *context, const media_codec_callback_t *callback, hb_ptr userdata);
```

**【Description】**

Sets the bitstream buffer size listener callback. When the encoder finds the bitstream buffer insufficient, it notifies via callback, and the caller can adjust the buffer size in the callback.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `callback` | `media_codec_callback_t *` | see [media_codec_callback_t](#media_codec_callback_t) |
| `userdata` | `hb_ptr` | user data pointer, passed back as-is in callbacks |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Must be called before `hb_mm_mc_start`.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_camera

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_camera(media_codec_context_t *context, hb_s32 pipeline, hb_s32 channel_port_id);
```

**【Description】**

Specifies the camera channel information associated with this encoding/decoding path, used to identify the data source when interfacing with a VPF channel.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `pipeline` | `hb_s32` | pipeline number |
| `channel_port_id` | `hb_s32` | IPU channel port number |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_vpf_init

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_vpf_init(media_codec_context_t * context, hb_s32 channel_idx);
```

**【Description】**

Associates MediaCodec with the specified VPF channel, so the codec can take frames directly from or send frames to the VPF channel. **Must be called after `hb_mm_mc_initialize` and before `hb_mm_mc_configure`**; reversed order returns `HB_MEDIA_ERR_OPERATION_NOT_ALLOWED`.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `channel_idx` | `hb_s32` | VPF channel number |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Not needed in scenarios that do not use a VPF channel and rely entirely on the caller to feed frames.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_fd

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_fd(media_codec_context_t * context, hb_s32 *fd);
```

**【Description】**

Gets the codec's device fd, usable for event waiting such as `select` / `poll`, integrating codec readiness events into the caller's own event loop.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `fd` | `hb_s32 *` | **Out parameter**. device fd |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- The obtained fd must be closed with `hb_mm_mc_close_fd`; do not call `close` directly.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_close_fd

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_close_fd(media_codec_context_t * context, hb_s32 fd);
```

**【Description】**

Closes the device fd obtained by `hb_mm_mc_get_fd`.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `fd` | `hb_s32` | device fd |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

### Data Transfer

#### hb_mm_mc_dequeue_input_buffer

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_dequeue_input_buffer( media_codec_context_t *context, media_codec_buffer_t *buffer, hb_s32 timeout);
```

**【Description】**

Takes an idle buffer from the input queue for the caller to fill with data to encode (or decode). Valid only in the `MEDIA_CODEC_STATE_STARTED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `buffer` | `media_codec_buffer_t *` | **Out parameter**. buffer descriptor, containing virtual address, physical address, and size |
| `timeout` | `hb_s32` | timeout, in ms |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- A dequeued buffer must be returned with `hb_mm_mc_queue_input_buffer` after use, otherwise the queue will be exhausted.

**【Example】**

```c
media_codec_buffer_t in_buf = {0};
hb_mm_mc_dequeue_input_buffer(&context, &in_buf, 2000);  /* Timeout 2000 ms */
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_queue_input_buffer

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_queue_input_buffer( media_codec_context_t *context, media_codec_buffer_t *buffer, hb_s32 timeout);
```

**【Description】**

Returns a data-filled input buffer to the codec, triggering one encoding/decoding process. Valid only in the `MEDIA_CODEC_STATE_STARTED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `buffer` | `media_codec_buffer_t *` | **Out parameter**. buffer descriptor, containing virtual address, physical address, and size |
| `timeout` | `hb_s32` | timeout, in ms |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
/* in_buf is the descriptor obtained from dequeue_input_buffer; return it after filling in data */
hb_mm_mc_queue_input_buffer(&context, &in_buf, 2000);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_dequeue_output_buffer

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_dequeue_output_buffer( media_codec_context_t *context, media_codec_buffer_t *buffer, media_codec_output_buffer_info_t*info, hb_s32 timeout);
```

**【Description】**

Takes a buffer containing encoding/decoding results from the output queue. For encoding it is a bitstream; for decoding it is a YUV image. Valid only in the `MEDIA_CODEC_STATE_STARTED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `buffer` | `media_codec_buffer_t *` | **Out parameter**. buffer descriptor, containing virtual address, physical address, and size |
| `info` | `media_codec_output_buffer_info_t*` | **Out parameter**. additional bitstream information, see [media_codec_output_buffer_info_t](#media_codec_output_buffer_info_t) |
| `timeout` | `hb_s32` | timeout, in ms |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- The `info` out parameter brings back additional information about the bitstream or image (frame type, timestamp, etc.); parse as needed.

**【Example】**

```c
media_codec_buffer_t out_buf = {0};
media_codec_output_buffer_info_t out_info = {0};
hb_mm_mc_dequeue_output_buffer(&context, &out_buf, &out_info, 2000);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_queue_output_buffer

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_queue_output_buffer( media_codec_context_t *context, media_codec_buffer_t *buffer, hb_s32 timeout);
```

**【Description】**

Returns a consumed output buffer to the codec for subsequent reuse. Valid only in the `MEDIA_CODEC_STATE_STARTED` state.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `buffer` | `media_codec_buffer_t *` | **Out parameter**. buffer descriptor, containing virtual address, physical address, and size |
| `timeout` | `hb_s32` | timeout, in ms |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

```c
/* out_buf is the descriptor obtained from dequeue_output_buffer; return it after consuming */
hb_mm_mc_queue_output_buffer(&context, &out_buf, 0);
```

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

### Bitrate and IDR Control

#### hb_mm_mc_get_rate_control_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_rate_control_config( media_codec_context_t *context, mc_rate_control_params_t *params);
```

**【Description】**

Reads the current rate control parameters. H.264 / H.265 / MJPEG codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_rate_control_params_t *` | **Out parameter**. rate control parameters, see [Rate Control](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#rate-control) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_rate_control_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_rate_control_config( media_codec_context_t *context, const mc_rate_control_params_t *params);
```

**【Description】**

Sets rate control parameters, including the rate control mode and parameter items of each mode. H.264 / H.265 / MJPEG codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_rate_control_params_t *` | rate control parameters, see [Rate Control](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#rate-control) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Supports **dynamic adjustment** during runtime without restarting the encoder.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_max_bit_rate_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_max_bit_rate_config( media_codec_context_t *context, hb_u32 *params);
```

**【Description】**

Reads the maximum bitrate configuration. Meaningful only for AVBR and CBR rate control modes.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `hb_u32 *` | **Out parameter**. maximum bitrate configuration |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_max_bit_rate_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_max_bit_rate_config( media_codec_context_t *context, hb_u32 params);
```

**【Description】**

Sets the maximum bitrate in AVBR mode, in kbps, value `[0, 700000]`. Meaningful only for AVBR and CBR rate control modes.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `hb_u32` | rate control parameters, see [Rate Control](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#rate-control) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- When the set value is less than the target bitrate `bit_rate`, the peak transmission bitrate is treated as infinite, i.e. this limit imposes no constraint.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_longterm_ref_mode

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_longterm_ref_mode( media_codec_context_t *context, mc_video_longterm_ref_mode_t *params);
```

**【Description】**

Reads the long-term reference frame mode configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_longterm_ref_mode_t *` | **Out parameter**. long-term reference frame parameters, see [mc_video_longterm_ref_mode_t](#mc_video_longterm_ref_mode_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_longterm_ref_mode

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_longterm_ref_mode( media_codec_context_t *context, const mc_video_longterm_ref_mode_t *params);
```

**【Description】**

Sets the long-term reference frame mode, used to suppress cumulative error in inter prediction. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_longterm_ref_mode_t *` | long-term reference frame parameters, see [mc_video_longterm_ref_mode_t](#mc_video_longterm_ref_mode_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Supports **dynamic adjustment** during runtime.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_intra_refresh_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_intra_refresh_config( media_codec_context_t *context, mc_video_intra_refresh_params_t *params);
```

**【Description】**

Reads the Intra Refresh configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_intra_refresh_params_t *` | **Out parameter**. Intra Refresh parameters, see [mc_video_intra_refresh_params_t](#mc_video_intra_refresh_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_intra_refresh_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_intra_refresh_config( media_codec_context_t *context, const mc_video_intra_refresh_params_t *params);
```

**【Description】**

Sets Intra Refresh. Periodically inserts intra-coded blocks inside non-I frames, providing repair points for the decoder and improving bitstream error resilience. You can specify the number of rows, columns, or stride to insert, or provide only the total amount and let the encoder determine positions. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_intra_refresh_params_t *` | Intra Refresh parameters, see [mc_video_intra_refresh_params_t](#mc_video_intra_refresh_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_request_idr_frame

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_request_idr_frame(media_codec_context_t *context);
```

**【Description】**

Requests the encoder to encode the next frame as an IDR frame. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Call when a random access point needs to be inserted into the bitstream; typical scenarios are a new decoder joining or recovery after packet loss.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_request_idr_header

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_request_idr_header( media_codec_context_t *context, hb_u32 force_header);
```

**【Description】**

Enables or disables IDR frame output; enabled by default. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `force_header` | `hb_u32` | enable / disable IDR frame header output; enabled by default |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_enable_idr_frame

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_enable_idr_frame( media_codec_context_t *context, hb_bool enable);
```

**【Description】**

Enables or disables IDR frame output; enabled by default. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `enable` | `hb_bool` | enable / disable IDR frames; enabled by default |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_skip_pic

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_skip_pic(media_codec_context_t * context, hb_s32 src_idx);
```

**【Description】**

Requests skipping the current picture. The encoder ignores input image content and directly reuses the reconstructed frame of the previous frame, outputting a P-frame — the picture seen by the decoder is exactly the same as the previous frame. H.264 / H.265 codec only, and effective only for non-I frames.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `src_idx` | `hb_s32` | source buffer index |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Regardless of the current GOP structure, skip frames are always encoded as P-frames.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

### Encoding Quality Tools

#### hb_mm_mc_get_deblk_filter_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_deblk_filter_config( media_codec_context_t *context, mc_video_deblk_filter_params_t *params);
```

**【Description】**

Reads the deblocking filter configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_deblk_filter_params_t *` | **Out parameter**. deblocking filter parameters, see [mc_video_deblk_filter_params_t](#mc_video_deblk_filter_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_deblk_filter_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_deblk_filter_config( media_codec_context_t *context, const mc_video_deblk_filter_params_t *params);
```

**【Description】**

Sets the deblocking filter. Used to reduce blocking artifacts; when disabled, obvious blocks appear at low bitrates. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_deblk_filter_params_t *` | deblocking filter parameters, see [mc_video_deblk_filter_params_t](#mc_video_deblk_filter_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_sao_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_sao_config(media_codec_context_t *context, mc_h265_sao_params_t *params);
```

**【Description】**

Reads the SAO (Sample Adaptive Offset) configuration. H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_h265_sao_params_t *` | **Out parameter**. SAO parameters, see [mc_h265_sao_params_t](#mc_h265_sao_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_sao_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_sao_config(media_codec_context_t *context, const mc_h265_sao_params_t *params);
```

**【Description】**

Sets SAO. SAO further compensates pixels after deblocking filtering to improve reconstructed quality; it is an H.265-specific coding tool. H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_h265_sao_params_t *` | SAO parameters, see [mc_h265_sao_params_t](#mc_h265_sao_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_entropy_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_entropy_config( media_codec_context_t *context, mc_h264_entropy_params_t *params);
```

**【Description】**

Reads the entropy coding configuration. H.264 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_h264_entropy_params_t *` | **Out parameter**. entropy coding parameters, see [mc_h264_entropy_params_t](#mc_h264_entropy_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_entropy_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_entropy_config( media_codec_context_t *context, const mc_h264_entropy_params_t *params);
```

**【Description】**

Sets the entropy coding mode (CABAC / CAVLC). CABAC has higher compression but more computation. H.264 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_h264_entropy_params_t *` | entropy coding parameters, see [mc_h264_entropy_params_t](#mc_h264_entropy_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_pred_unit_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_pred_unit_config( media_codec_context_t *context, mc_video_pred_unit_params_t *params);
```

**【Description】**

Reads the intra prediction configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_pred_unit_params_t *` | **Out parameter**. intra prediction parameters, see [mc_video_pred_unit_params_t](#mc_video_pred_unit_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_pred_unit_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_pred_unit_config( media_codec_context_t *context, const mc_video_pred_unit_params_t *params);
```

**【Description】**

Sets intra prediction related parameters. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_pred_unit_params_t *` | intra prediction parameters, see [mc_video_pred_unit_params_t](#mc_video_pred_unit_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_transform_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_transform_config( media_codec_context_t *context, mc_video_transform_params_t *params);
```

**【Description】**

Reads the transform coding configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_transform_params_t *` | **Out parameter**. transform parameters, see [mc_video_transform_params_t](#mc_video_transform_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_transform_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_transform_config( media_codec_context_t *context, const mc_video_transform_params_t *params);
```

**【Description】**

Sets transform related parameters. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_transform_params_t *` | transform parameters, see [mc_video_transform_params_t](#mc_video_transform_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_mode_decision_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_mode_decision_config( media_codec_context_t *context, mc_video_mode_decision_params_t *params);
```

**【Description】**

Reads the encoding mode decision configuration. H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_mode_decision_params_t *` | **Out parameter**. mode decision parameters, see [mc_video_mode_decision_params_t](#mc_video_mode_decision_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_mode_decision_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_mode_decision_config( media_codec_context_t *context, const mc_video_mode_decision_params_t *params);
```

**【Description】**

Sets encoding mode decision parameters, used to trade off encoding speed and compression efficiency. H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_mode_decision_params_t *` | mode decision parameters, see [mc_video_mode_decision_params_t](#mc_video_mode_decision_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_smart_bg_enc_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_smart_bg_enc_config( media_codec_context_t *context, mc_video_smart_bg_enc_params_t *params);
```

**【Description】**

Reads the smart background encoding configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_smart_bg_enc_params_t *` | **Out parameter**. smart background encoding parameters, see [mc_video_smart_bg_enc_params_t](#mc_video_smart_bg_enc_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_smart_bg_enc_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_smart_bg_enc_config( media_codec_context_t *context, const mc_video_smart_bg_enc_params_t *params);
```

**【Description】**

Sets smart background encoding. For scenarios such as surveillance where the background remains unchanged for a long time, reduces the bitrate overhead of static regions. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_smart_bg_enc_params_t *` | smart background encoding parameters, see [mc_video_smart_bg_enc_params_t](#mc_video_smart_bg_enc_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_3dnr_enc_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_3dnr_enc_config( media_codec_context_t *context, mc_video_3dnr_enc_params_t *params);
```

**【Description】**

Reads the 3D noise reduction configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_3dnr_enc_params_t *` | **Out parameter**. 3D noise reduction parameters, see [mc_video_3dnr_enc_params_t](#mc_video_3dnr_enc_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_3dnr_enc_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_3dnr_enc_config( media_codec_context_t *context, const mc_video_3dnr_enc_params_t *params);
```

**【Description】**

Sets 3D noise reduction (3D Noise Reduction). Uses temporal information to suppress noise, improving encoding quality in low-light scenarios. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_3dnr_enc_params_t *` | smart background encoding parameters, see [mc_video_smart_bg_enc_params_t](#mc_video_smart_bg_enc_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

### ROI Encoding

#### hb_mm_mc_get_roi_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_roi_config(media_codec_context_t * context, mc_video_roi_params_t * params);
```

**【Description】**

Reads the ROI encoding configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_roi_params_t *` | **Out parameter**. ROI parameters, see [mc_video_roi_params_t](#mc_video_roi_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_roi_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_roi_config(media_codec_context_t * context, const mc_video_roi_params_t *params);
```

**【Description】**

Sets ROI encoding. Specifies a QP value for each block in raster scan order, achieving high quality in key regions and bitrate savings in secondary regions. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_roi_params_t *` | ROI parameters, see [mc_video_roi_params_t](#mc_video_roi_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- Block size is 16×16 pixels for H.264 and 32×32 pixels for H.265; each QP value occupies 1 byte, value `[0, 51]`.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_roi_config_ex

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_roi_config_ex(media_codec_context_t *context, hb_u32 roi_idx, mc_video_roi_params_ex_t *params);
```

**【Description】**

Reads the configuration of one ROI region by index (ROI extended interface). H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `roi_idx` | `hb_u32` | ROI region index |
| `params` | `mc_video_roi_params_ex_t *` | **Out parameter**. ROI parameters, see [mc_video_roi_params_ex_t](#mc_video_roi_params_ex_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_roi_config_ex

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_roi_config_ex(media_codec_context_t *context, const mc_video_roi_params_ex_t *params);
```

**【Description】**

Sets the configuration of one ROI region by index (ROI extended interface).

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_roi_params_ex_t *` | ROI parameters, see [mc_video_roi_params_ex_t](#mc_video_roi_params_ex_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_roi_avg_qp

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_roi_avg_qp(media_codec_context_t * context, hb_u32 * params);
```

**【Description】**

Reads the average QP value of ROI regions. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `hb_u32 *` | **Out parameter**. average QP of ROI regions |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_roi_avg_qp

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_roi_avg_qp(media_codec_context_t * context, hb_u32 params);
```

**【Description】**

Sets the average QP value of ROI regions, value `[0, 51]`. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `hb_u32` | average QP of ROI regions, value `[0, 51]` |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- **Meaningful only in CBR or AVBR rate control modes** — in these modes the actual QP of a block is jointly determined by the ROI table value, the rate control internal value, and this average value.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

### Bitstream Structure and User Data

#### hb_mm_mc_get_vui_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_vui_config( media_codec_context_t *context, mc_video_vui_params_t *params);
```

**【Description】**

Reads the VUI (Video Usability Information) configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_vui_params_t *` | **Out parameter**. VUI parameters, see [mc_video_vui_params_t](#mc_video_vui_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_vui_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_vui_config( media_codec_context_t *context, const mc_video_vui_params_t *params);
```

**【Description】**

Sets VUI, writing auxiliary information such as pixel aspect ratio and color description into the bitstream. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_vui_params_t *` | VUI parameters, see [mc_video_vui_params_t](#mc_video_vui_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_vui_timing_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_vui_timing_config( media_codec_context_t *context, mc_video_vui_timing_params_t *params);
```

**【Description】**

Reads the timing information configuration in VUI. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_vui_timing_params_t *` | **Out parameter**. VUI timing parameters, see [mc_video_vui_timing_params_t](#mc_video_vui_timing_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_vui_timing_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_vui_timing_config( media_codec_context_t *context, const mc_video_vui_timing_params_t *params);
```

**【Description】**

Sets VUI timing information, writing frame rate related parameters into the bitstream for frame rate control at the decoder. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_vui_timing_params_t *` | VUI timing parameters, see [mc_video_vui_timing_params_t](#mc_video_vui_timing_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_slice_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_slice_config(media_codec_context_t *context, mc_video_slice_params_t *params);
```

**【Description】**

Reads slice partitioning parameters. H.264 / H.265 / MJPEG / JPEG codec.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_slice_params_t *` | **Out parameter**. slice parameters, see [mc_video_slice_params_t](#mc_video_slice_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_slice_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_slice_config(media_codec_context_t *context, const mc_video_slice_params_t *params);
```

**【Description】**

Sets slice partitioning parameters. Splitting a frame into multiple slices helps parallel encoding and packet-loss recovery. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_video_slice_params_t *` | slice parameters, see [mc_video_slice_params_t](#mc_video_slice_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_insert_user_data

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_insert_user_data(media_codec_context_t * context, hb_u8 *data, hb_u32 length);
```

**【Description】**

Inserts user-defined data into the bitstream, such as device number, time, and other business information. H.264 / H.265 / MJPEG / JPEG codec.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `data` | `hb_u8 *` | user data, must be organized in the format `UUID + 字符串` |
| `length` | `hb_u32` | data length, value `(0, 1024]` bytes |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

- `data` must be organized in the format `UUID + 字符串`.
- `length` value range `(0, 1024]` bytes.

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_user_data

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_user_data(media_codec_context_t * context, mc_user_data_buffer_t *params, hb_s32 timeout);
```

**【Description】**

Retrieves user data previously inserted by the caller from the bitstream. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_user_data_buffer_t *` | **Out parameter**. user data, see [mc_user_data_buffer_t](#mc_user_data_buffer_t) |
| `timeout` | `hb_s32` | timeout, in ms |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_release_user_data

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_release_user_data(media_codec_context_t * context, const mc_user_data_buffer_t * params);
```

**【Description】**

Releases retrieved user data; used in pairs with `hb_mm_mc_get_user_data`. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_user_data_buffer_t *` | **Out parameter**. user data, see [mc_user_data_buffer_t](#mc_user_data_buffer_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_explicit_header_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_explicit_header_config( media_codec_context_t *context, hb_s32 *status);
```

**【Description】**

Reads the explicit header configuration. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `status` | `hb_s32 *` | **Out parameter**. explicit header configuration |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_explicit_header_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_explicit_header_config( media_codec_context_t *context, hb_s32 status);
```

**【Description】**

Enables or disables explicit header output; enabled by default. H.264 / H.265 codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `status` | `hb_s32` | enable / disable explicit header; enabled by default |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

### MJPEG / JPEG Encoding

#### hb_mm_mc_get_mjpeg_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_mjpeg_config(media_codec_context_t * context, mc_mjpeg_enc_params_t *params);
```

**【Description】**

Reads MJPEG encoding parameters. MJPEG codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_mjpeg_enc_params_t *` | **Out parameter**. MJPEG encoding parameters, see [mc_mjpeg_enc_params_t](#mc_mjpeg_enc_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_mjpeg_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_mjpeg_config(media_codec_context_t * context, const mc_mjpeg_enc_params_t *params);
```

**【Description】**

Sets MJPEG encoding parameters. MJPEG codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_mjpeg_enc_params_t *` | MJPEG encoding parameters, see [mc_mjpeg_enc_params_t](#mc_mjpeg_enc_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_get_jpeg_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_get_jpeg_config(media_codec_context_t * context, mc_jpeg_enc_params_t *params);
```

**【Description】**

Reads JPEG encoding parameters. JPEG codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_jpeg_enc_params_t *` | **Out parameter**. JPEG encoding parameters, see [mc_jpeg_enc_params_t](#mc_jpeg_enc_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

#### hb_mm_mc_set_jpeg_config

**【Function Prototype】**

```c
hb_s32 hb_mm_mc_set_jpeg_config(media_codec_context_t * context, const mc_jpeg_enc_params_t *params);
```

**【Description】**

Sets JPEG encoding parameters. JPEG codec only.

**【Parameters】**

| Parameter | Type | Description |
| --- | --- | --- |
| `context` | `media_codec_context_t *` | codec context |
| `params` | `mc_jpeg_enc_params_t *` | JPEG encoding parameters, see [mc_jpeg_enc_params_t](#mc_jpeg_enc_params_t) |

**【Return Value】**

Returns `0` on success; on failure returns a negative error code; see [Return Values](#return-values).

**【Notes】**

None

**【Example】**

For a complete runnable version, see [Minimal Encoding Example](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#minimal-encoding-example) and `/app/multimedia_samples/sample_codec/` on the board.

## Data Structures

### Type Overview

MediaCodec exposes a set of `hb_mm_mc_*` functions. All configuration of one encoding/decoding task is concentrated in `media_codec_context_t` and issued once during initialization; during runtime, the `set_*_config` interfaces are used for incremental changes. Input and output each use a buffer queue; the caller only takes and returns buffers and does not handle memory allocation.

| Type | Purpose | Key members |
| --- | --- | --- |
| `media_codec_context_t` | All configuration of one encoding/decoding task | `codec_id`, `encoder`, `video_enc_params` / `video_dec_params`, `priority` |
| `mc_video_codec_enc_params_t` | Encoding parameters | `width` / `height`, `pix_fmt`, `rc_params`, `gop_params`, `frame_buf_count` |
| `mc_video_codec_dec_params_t` | Decoding parameters | `feed_mode`, `pix_fmt`, `bitstream_buf_size` |
| `media_codec_buffer_t` | Buffer for one transfer | `type`, `vframe_buf`, `vstream_buf` |
| `media_codec_callback_t` | Callback set for asynchronous mode | `on_input_buffer_available`, `on_output_buffer_available` |
| `media_codec_descriptor_t` | Static description of a codec | `id`, `name`, `mime_types` |
| `media_codec_state_t` | State machine values | See [State Transitions](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#state-transitions) |

**`codec_id` and `encoder`**: these two fields determine which union member in `video_*_params` takes effect, and **cannot be changed after initialization**.

**Relationship with VPF channels**: the codec can be used as an ordinary module (the caller feeds YUV and gets bitstreams itself), or can be attached to a VPF channel via `hb_mm_mc_vpf_init`, where the channel delivers and retrieves frames directly.

**The interfaces belong to two libraries**: `hb_mm_mc_*` in `libmultimedia.so`, and `hb_mem_*` (buffer memory allocation and cache operations, etc.) in `libhbmem.so`.

### Core Data Structures

#### media_codec_context_t

| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `codec_id` | `media_codec_id_t` | Codec standard, **cannot be changed after initialization** | `MEDIA_CODEC_ID_H264` | — | See [media_codec_id_t](#media_codec_id_t) |
| `encoder` | `hb_bool` | `1` = encoder, `0` = decoder, **cannot be changed after initialization** | `1` | — | `0` / `1` |
| `instance_index` | `hb_s32` | Internal private, do not modify | — | — | — |
| `video_enc_params` | `mc_video_codec_enc_params_t` | Video encoding parameters, effective when `encoder = 1` | — | — | — |
| `video_dec_params` | `mc_video_codec_dec_params_t` | Video decoding parameters, effective when `encoder = 0` | — | — | ↑ |
| `vpf_context` | `hb_ptr` | Internal private, do not modify | — | — | — |
| `priority` | `mc_video_cmd_prio_t` | Command priority when multiple tasks compete for hardware | — | `0` (`PRIO_0`) | See [mc_video_cmd_prio_t](#mc_video_cmd_prio_t) |

#### mc_video_codec_enc_params_t

| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `width` / `height` | `hb_s32` | Input image width and height (luma pixel count) | `1920` × `1080` | — | Width aligned to 32 / height to 8; for limits see [Hardware Specifications](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#hardware-specifications) |
| `pix_fmt` | `mc_pixel_format_t` | Input pixel format | `MC_PIXEL_FORMAT_NV12` | — | See [mc_pixel_format_t](#mc_pixel_format_t) |
| `frame_buf_count` | `hb_u32` | Number of input frame buffers | — | — | — |
| `external_frame_buf` | `hb_bool` | `1` = input reuses upstream module's hbmem memory, saving one copy | `0` | `0` | `0` / `1` |
| `bitstream_buf_count` | `hb_u32` | Number of bitstream buffers | — | — | — |
| `bitstream_buf_size` | `hb_u32` | Bitstream buffer size | — | `0` | `0` = calculated by the codec itself |
| `rc_params` | `mc_rate_control_params_t` | Rate control parameters, **the only member that can be modified during runtime** | — | — | See [Rate Control](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#rate-control) |
| `gop_params` | `mc_video_gop_params_t` | GOP structure | — | — | See [GOP and Reference Frames](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#gop-and-reference-frames) |
| `rot_degree` | `mc_rotate_degree_t` | Rotation before encoding (not supported for decoding) | `0` | `0` | `0°` / `90°` / `180°` / `270°` |
| `mir_direction` | `mc_mirror_direction_t` | Mirroring before encoding (not supported for decoding) | `0` | `0` | Vertical / horizontal / vertical + horizontal |
| `frame_cropping_flag` | `hb_u32` | Whether to enable input cropping | `0` | `0` | `0` / `1` |
| `crop_rect` | `mc_av_codec_rect_t` | Crop rectangle | — | — | — |
| `enable_user_pts` | `hb_bool` | `1` = use input buffer's pts as the bitstream pts | `0` | `0` | `0` / `1` |
| `h264_enc_config` | `mc_h264_enc_config_t` | H.264-specific configuration | — | — | Union selects one of four by `codec_id` |
| `h265_enc_config` | `mc_h265_enc_config_t` | H.265-specific configuration | — | — | ↑ |
| `mjpeg_enc_config` | `mc_mjpeg_enc_config_t` | MJPEG-specific configuration | — | — | ↑ |
| `jpeg_enc_config` | `mc_jpeg_enc_config_t` | JPEG-specific configuration | — | — | ↑ |

#### mc_video_codec_dec_params_t

| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `feed_mode` | `mc_av_stream_feeding_mode_t` | Bitstream feeding mode, **must be set** | — | — | See [mc_av_stream_feeding_mode_t](#mc_av_stream_feeding_mode_t) |
| `pix_fmt` | `mc_pixel_format_t` | Output pixel format | `MC_PIXEL_FORMAT_NV12` | — | See [mc_pixel_format_t](#mc_pixel_format_t) |
| `bitstream_buf_size` | `hb_u32` | Input bitstream buffer size | — | — | — |
| `bitstream_buf_count` | `hb_u32` | Number of input bitstream buffers | — | — | — |
| `external_bitstream_buf` | `hb_bool` | `1` = bitstream buffer reuses external hbmem memory | `0` | `0` | `0` / `1` |
| `frame_buf_count` | `hb_u32` | Number of output frame buffers | — | — | — |
| `h264_dec_config` | `mc_h264_dec_config_t` | H.264-specific configuration | — | — | Union selects one of four by `codec_id` |
| `h265_dec_config` | `mc_h265_dec_config_t` | H.265-specific configuration | — | — | ↑ |
| `mjpeg_dec_config` | `mc_mjpeg_dec_config_t` | MJPEG-specific configuration | — | — | ↑ |
| `jpeg_dec_config` | `mc_jpeg_dec_config_t` | JPEG-specific configuration | — | — | ↑ |

#### mc_av_codec_startup_params_t

Startup parameters, passed as the input of `hb_mm_mc_start`. The union member is selected according to `codec_id` and `encoder`.

| Field | Type | Description |
| --- | --- | --- |
| `video_enc_startup_params` | `mc_video_enc_startup_params_t` | Union member |
| `video_dec_startup_params` | `mc_video_dec_startup_params_t` | Union member |

#### media_codec_buffer_t

| Field | Type | Description | Typical | Default | Range |
| --- | --- | --- | --- | --- | --- |
| `type` | `media_codec_buffer_type_t` | Determines which union member takes effect | — | — | See [media_codec_buffer_type_t](#media_codec_buffer_type_t) |
| `vframe_buf` | `mc_video_frame_buffer_info_t` | Image frame: encoding input, decoding output | — | — | — |
| `vstream_buf` | `mc_video_stream_buffer_info_t` | Bitstream: encoding output, decoding input | — | — | ↑ |

#### mc_inter_status_t

Out parameter of `hb_mm_mc_get_status`, used to observe queue watermarks and troubleshoot backlogs and timeouts. Fields correspond to the `encode status` group in the [Multimedia Debugging Guide](/Advanced_development/multimedia_development/multimedia_api/multimedia_debug_guide/mediacodec_debug_guide).

Detailed runtime status of the codec, returned by `hb_mm_mc_get_status`. Can be used to observe queue watermarks and troubleshoot backlogs and timeouts.

| Field | Type | Description |
| --- | --- | --- |
| `cur_input_buf_cnt` | `hb_u32` | Number of input buffers currently pending processing (frames to encode or bitstreams to decode). For decoding with frame-size feeding, this value also indicates the number of frames to decode |
| `cur_input_buf_size` | `hb_u64` | Bytes occupied by current input buffers |
| `cur_output_buf_cnt` | `hb_u32` | Number of output buffers currently waiting to be taken (encoded bitstreams or decoded frames) |
| `cur_output_buf_size` | `hb_u64` | Bytes occupied by current output buffers |
| `left_recv_frame` | `hb_u32` | Number of frames still to receive. Effective only when `receive_frame_number` is set in the startup parameters |
| `left_enc_frame` | `hb_u32` | Number of frames still to encode. Effective only when `receive_frame_number` is set in the startup parameters |
| `total_input_buf_cnt` | `hb_u32` | Cumulative number of buffers received |
| `total_output_buf_cnt` | `hb_u32` | Cumulative number of buffers processed (cumulative encoded frames or cumulative decoded frames) |
| `pipeline` | `hb_s32` | Camera pipeline number, effective for video encoding only |
| `channel_port_id` | `hb_s32` | Channel port number of the camera pipeline, effective for video encoding only |

#### mc_video_frame_buffer_info_t

Image frame description — encoding input, decoding output; one of the union members of `media_codec_buffer_t`.

| Field | Type | Description |
| --- | --- | --- |
| `vir_ptr[3]` | `hb_u8 *[3]` | Virtual addresses of each component plane. NV12 uses `[0]` = Y, `[1]` = UV |
| `phy_ptr[3]` | `hb_u64[3]` | Physical addresses of each component plane |
| `size` | `hb_u32` | Frame data size in bytes |
| `compSize[3]` | `hb_u32[3]` | Size of each component plane in bytes |
| `width` / `height` | `hb_s32` | Frame width and height |
| `pix_fmt` | `mc_pixel_format_t` | Pixel format |
| `stride` / `vstride` | `hb_s32` | Line stride / vertical stride |
| `fd[3]` | `hb_s32[3]` | dma-buf fd of each component plane |
| `pts` | `hb_u64` | Timestamp |
| `src_idx` | `hb_s32` | Source buffer index, used by `hb_mm_mc_skip_pic` |
| `frame_end` | `hb_bool` | Whether this is the last frame of the current frame batch |
| `qp_map_valid` | `hb_bool` | Whether this frame carries a QP map table |
| `qp_map_array` | `hb_byte` | QP map table address (declared as a scalar in the header, used with pointer semantics; see [Return Values](#return-values)) |
| `qp_map_array_count` | `hb_u32` | Number of entries in the QP map table |
| `flags` | `hb_s32` | Flag bits |

#### mc_video_stream_buffer_info_t

Bitstream description — encoding output, decoding input.

| Field | Type | Description |
| --- | --- | --- |
| `vir_ptr` | `hb_u8 *` | Virtual address of the bitstream |
| `phy_ptr` | `hb_u64` | Physical address of the bitstream |
| `size` | `hb_u32` | Bitstream size in bytes |
| `pts` | `hb_u64` | Timestamp |
| `fd` | `hb_s32` | dma-buf fd |
| `src_idx` | `hb_s32` | Source buffer index |
| `stream_end` | `hb_bool` | Whether this is the end of the bitstream; set to `1` for the last packet |

#### media_codec_callback_t

Callback set for asynchronous mode, passed as the input of `hb_mm_mc_set_callback`. Implement the four callbacks as needed; fill `NULL` for those not needed.

| Callback | Trigger condition | Description |
| --- | --- | --- |
| `on_input_buffer_available` | An idle input buffer is available | Fill in the data to encode/decode in the callback and queue it back |
| `on_output_buffer_available` | An output buffer is available | Consume the bitstream or image in the callback and queue it back; `info` brings back frame type and timestamp |
| `on_media_codec_message` | Codec reports a message | `error` is the error code, used for exception awareness in asynchronous scenarios |
| `on_vlc_buffer_message` | Bitstream buffer size needs adjustment | `vlc_buf` is the suggested buffer size; triggered only when `hb_mm_mc_set_vlc_buffer_listener` is set |

> The `userdata` of all callbacks is the `userdata` pointer passed to `hb_mm_mc_set_callback`, which can be used to return the caller's own context.

#### media_codec_output_buffer_info_t

Additional information of the output buffer, returned by the out parameter of `hb_mm_mc_dequeue_output_buffer`, carrying frame type, timestamp, bitstream frame order, etc. The effective union member is determined by the buffer type.

| Field | Type | Description |
| --- | --- | --- |
| `video_frame_info` | `mc_h264_h265_output_frame_info_t` | H.264 / H.265 decoded output frame information (frame type, pts, etc.) |
| `video_stream_info` | `mc_h264_h265_output_stream_info_t` | H.264 / H.265 encoded output bitstream information (frame type, pts, slice count, etc.) |
| `jpeg_frame_info` | `mc_mjpeg_jpeg_output_frame_info_t` | MJPEG / JPEG decoded output frame information |
| `jpeg_stream_info` | `mc_mjpeg_jpeg_output_stream_info_t` | MJPEG / JPEG encoded output bitstream information |

### Rate Control

Carried by `mc_rate_control_params_t`: `mode` selects the mode, and parameters are filled into the union member of the corresponding mode. For the basis of mode selection, see [Usage Guide](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#rate-control).

#### mc_rate_control_params_t

| Field | Type | Description |
| --- | --- | --- |
| `mode` | `mc_video_rate_control_mode_t` | Rate control mode (`MC_AV_RC_MODE_H264CBR`, etc., encoding direction) |
| `h264_cbr_params` / `h265_cbr_params` / `h264_avbr_params` / `h265_avbr_params` | Per-mode structs | Union, effective according to `mode` |
| `h264_vbr_params` / `h265_vbr_params` | | ↑ |
| `h264_fixqp_params` / `h265_fixqp_params` / `mjpeg_fixqp_params` | | ↑ |
| `h264_qpmap_params` / `h265_qpmap_params` | | ↑ |

#### mc_h264_cbr_params_t / mc_h265_cbr_params_t (CBR) and mc_h264_avbr_params_t / mc_h265_avbr_params_t (AVBR)

The CBR and AVBR parameter sets are the same, except that the default value of `vbv_buffer_size` differs (10 for CBR, 3000 for AVBR). Fill into `video_enc_params.rc_params.h264_cbr_params` or the corresponding member:

| Parameter | Meaning | Value | Default |
| --- | --- | --- | --- |
| `intra_period` | I-frame interval | `[0,2047]` | 28 |
| `intra_qp` | QP of I-frames | `[0,51]` | 30 |
| `bit_rate` | Target average bitrate, in kbps | `[0,700000]` | 1000 |
| `frame_rate` | Target frame rate, in fps | `[1,240]` | 30 |
| `initial_rc_qp` | Initial QP; if outside `[0,51]`, the encoder chooses it | `[0,63]` | 63 |
| `vbv_buffer_size` | VBV buffer size, in ms. **The smaller the value, the more accurate the bitrate and the worse the quality; the larger the value, the opposite** | `[10,3000]` | CBR 10 / AVBR 3000 |
| `mb_level_rc_enalbe` / `ctu_level_rc_enalbe` | Rate control at block level for precision (H264 struct uses `mb_level_rc_enalbe`, H265 uses `ctu_level_rc_enalbe`, spelling as in the header); trades quality for precision; **mutually exclusive with ROI** | `0` / `1` | 0 |
| `min_qp_I` · `max_qp_I` | Lower and upper limits of I-frame QP | `[0,51]` | 8 / 51 |
| `min_qp_P` · `max_qp_P` | Lower and upper limits of P-frame QP | `[0,51]` | 8 / 51 |
| `min_qp_B` · `max_qp_B` | Lower and upper limits of B-frame QP | `[0,51]` | 8 / 51 |
| `hvs_qp_enable` | Fine-tune QP by block variance to improve subjective quality | `0` / `1` | 1 |
| `hvs_qp_scale` | Strength of the above fine-tuning; 1 means the original value | `[0,4]` | 2 |
| `max_delta_qp` | Upper limit of the above fine-tuning magnitude | `[0,12]` | 10 |
| `qp_map_enable` | Whether to enable the QP map table | `0` / `1` | 0 |

#### mc_h264_vbr_params_t / mc_h265_vbr_params_t

Much fewer than CBR — no bitrate target and no QP limits:

| Parameter | Meaning | Value | Default |
| --- | --- | --- | --- |
| `intra_period` | I-frame interval | `[0,2047]` | 28 |
| `intra_qp` | QP of I-frames | `[0,51]` | 30 |
| `frame_rate` | Target frame rate, in fps | `[1,240]` | 30 |
| `qp_map_enable` | Whether to enable the QP map table | `0` / `1` | 0 |

#### mc_h264_fix_qp_params_t / mc_h265_fix_qp_params_t / mc_mjpeg_fix_qp_params_t

Directly specify the QP for each frame type. MJPEG does not use QP values and instead uses `quality_factor` (quality factor, value `[0,100]`, default `50`):

| Parameter | Meaning | Value | Default |
| --- | --- | --- | --- |
| `intra_period` | I-frame interval | `[0,2047]` | 28 |
| `frame_rate` | Target frame rate, in fps | `[1,240]` | 30 |
| `force_qp_I` | Forced QP of I-frames | `[0,51]` | 0 |
| `force_qp_P` | Forced QP of P-frames | `[0,51]` | 0 |
| `force_qp_B` | Forced QP of B-frames | `[0,51]` | 0 |
| `quality_factor` | Quality factor of MJPEG / JPEG (`mjpeg_fixqp_params` only, does not use QP values) | `[0,100]` | `50` |

#### mc_h264_qp_map_params_t / mc_h265_qp_map_params_t

Specify a separate QP for each block within a frame — H264 block size is 16 × 16, H265 is 32 × 32. The QP map table can also be carried with the input frame (`qp_map_valid` / `qp_map_array`, see [mc_video_frame_buffer_info_t](#mc_video_frame_buffer_info_t)), and used together with mode2 of [ROI](#mc_video_roi_params_t):

| Parameter | Meaning | Value | Default |
| --- | --- | --- | --- |
| `intra_period` | I-frame interval | `[0,2047]` | 28 |
| `frame_rate` | Target frame rate, in fps | `[1,240]` | 30 |
| `qp_map_array` | QP map table address, one QP value per block (1 byte), arranged in raster scan order | Pointer | `NULL` |
| `qp_map_array_count` | Number of entries in the QP map table | H.264 ≤ `MC_VIDEO_MAX_MB_NUM`, H.265 ≤ `MC_VIDEO_MAX_SUB_CTU_NUM`; entry count is `(ALIGN16(宽)>>4) × (ALIGN16(高)>>4)` for H.264 and `(ALIGN64(宽)>>5) × (ALIGN64(高)>>5)` for H.265; for details see [ROI Encoding Parameters](#roi-encoding-parameters) | 0 |

> The default values in the table above are the return results of `hb_mm_mc_get_default_context` (CBR / AVBR); the default values in the VBR / FixQP / QpMap tables are taken from the authoritative debugging manual.

### GOP and Reference Frames

#### mc_video_gop_params_t

GOP structure parameters. Except for `custom_gop_pic_param`, **cannot be changed within the same bitstream**. Effective for H.264 / H.265 only.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `decoding_refresh_type` | `hb_s32` | Default `IDR` | Type of I-frame inserted every `intra_period`: `0` normal I-frame (not a random access point), `1` CRA, `2` IDR. Effective for H.265 only |
| `gop_preset_idx` | `hb_u32` | Default `2` | GOP preset structure index, value `[0,9]`, meanings in [GOP Preset Structures](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#gop-preset-structures). The default is consistent on both platforms |
| `custom_gop_size` | `hb_u32` | — | Length of custom GOP, value `[1,8]`. Effective only when `gop_preset_idx = 0` |
| `custom_gop_pic_param[MC_MAX_GOP_NUM]` | `mc_video_custom_gop_pic_params_t[]` | — | Per-frame parameters in custom GOP, see [mc_video_custom_gop_pic_params_t](#mc_video_custom_gop_pic_params_t) |

#### mc_video_custom_gop_pic_params_t

Parameters of a single frame in a custom GOP. Effective only when `gop_preset_idx = 0`.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `pic_type` | `hb_u32` | Default `0` | Frame type: `0` I-frame, `1` P-frame, `2` B-frame |
| `poc_offset` | `hb_s32` | Default `0` | Display order of this frame within the GOP (POC), value `[1, custom_gop_size]` |
| `pic_qp` | `hb_u32` | Default `30` | Quantization parameter of this frame, value `[0,51]` |
| `num_ref_picL0` | `hb_s32` | Default `0` | Number of L0 reference frames, value `[0,1]`. Effective only when `pic_type = 1` (P-frame) |
| `ref_pocL0` | `hb_s32` | Default `0` | POC of L0 reference frame, value `[-custom_gop_size, custom_gop_size]` |
| `ref_pocL1` | `hb_s32` | Default `0` | POC of L1 reference frame, value `[-custom_gop_size, custom_gop_size]` |
| `temporal_id` | `hb_u32` | Default `0` | Temporal layer number, value `[0,6]`. Lower-layer frames cannot reference higher-layer frames |

#### mc_video_longterm_ref_mode_t

Long-term reference frame parameters. Used to keep an encoded frame in the reference frame list for a long time, suppressing cumulative error in inter prediction. **Supports dynamic adjustment during runtime**. Effective for H.264 / H.265 codec only.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `use_longterm` | `hb_u32` | Default `0` | Whether to enable long-term reference frame mode, `0` off / `1` on |
| `longterm_pic_period` | `hb_u32` | Default `0` | Designate one long-term reference frame every how many frames |
| `longterm_pic_using_period` | `hb_u32` | Default `0` | How many frames the long-term reference frame is continuously used |

H264/H265 encoding supports setting the GOP structure; users can choose from multiple preset GOP structures or define a custom GOP structure.

The GOP structure table can define a set of periodic GOP structures, which will be used throughout the encoding process. The elements in a single structure table are shown in the table below, where the reference frame of the image can be specified. If a frame after an IDR frame specifies a reference frame that is a data frame before the IDR frame, the encoder handles this internally so that it does not reference other frames; users do not need to care about this. When defining a custom GOP structure, the user needs to specify the number of frames in the GOP (value [1,8]); the parameters of each frame in the structure table are arranged in decoding order.

The following describes the meaning of each element in the structure table:

| Element | Description |
| --- | --- |
| Type | Frame type (I, P, B) |
| POC | Display order of frames within the GOP, value range [1,gop_size] |
| QPoffset | Quantization parameter of pictures in the custom GOP |
| NUM_REF_PIC_L0 | Marks that P-frames use multiple reference pictures; effective only when PIC_TYPE is P |
| temporal_id | Temporal layer of the frame; a frame cannot be predicted from frames with a higher temporal id (0-6) |
| 1st_ref_POC | POC of the first L0 reference picture |
| 2nd_ref_POC | When Type is B, the first reference picture's POC is L1's; when Type is P, the second reference picture's POC is L0's; reference_L1 and reference pictures in B slices can have the same POC, but for compression efficiency it is recommended that reference_L1 and reference_L0 have different POCs |


### Intra Refresh

#### mc_video_intra_refresh_params_t

Intra Refresh parameters. **Cannot be changed within the same bitstream**. Effective for H.264 / H.265 only.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `intra_refresh_mode` | `hb_s32` | Default `0` | Refresh mode: `0` off; `1` by row; `2` by column; `3` by stride; `4` adaptive (H.265 only) |
| `intra_refresh_arg` | `hb_u32` | `[0, 2^31-1]`, default `0` | Refresh argument; meaning varies with `intra_refresh_mode`: mode 1 consecutive rows, mode 2 consecutive columns, mode 3 stride, mode 4 blocks refreshed per frame |

> **Note**: `intra_refresh_mode = 4` (adaptive) cannot be used together with lossless encoding and ROI.

### ROI Encoding Parameters

When ROI and rate control are enabled at the same time, the actual QP of a block is composed as follows:

| Rate control mode | Actual QP of the block |
| --- | --- |
| CBR / AVBR not enabled | Exactly the value specified in the ROI table |
| CBR / AVBR enabled | `QP(i) = MQP(i) + RQP(i) - ROIAvgQP`, where `MQP` is the value in the ROI table, `RQP` is the value calculated internally by rate control, and `ROIAvgQP` is the average QP of the ROI table |

#### mc_video_roi_params_t

ROI QpMap-form parameters: specify a QP value for every block in the image. More suitable for scenarios where an algorithm generates QP block by block.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `roi_enable` | `hb_u32` | Default `0` | Whether to enable ROI encoding, `0` off / `1` on. **Requires rate control to be enabled** |
| `roi_map_array` | `hb_byte` | Default `0` | QP map table, storing a 1-byte QP value for each block in raster scan order, value `[0,51]` |
| `roi_map_array_count` | `hb_u32` | Default `0` | Number of elements in the map table. H.264 should be `(ALIGN16(宽)>>4) × (ALIGN16(高)>>4)`; H.265 should be `(ALIGN64(宽)>>5) × (ALIGN64(高)>>5)` |

#### mc_video_roi_params_ex_t

ROI region-form parameters: supports up to 64 rectangular regions, each specifying an importance level or QP. Suitable for scenarios focusing on only a few key regions.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `roi_mode` | `hb_u32` | Default `0` | ROI mode: `0` off; `1` CTU importance mapping (value `[0,8]`, **requires rate control enabled**); `2` CTU QP mapping (value `[0,51]`, **cannot be used together with rate control**) |
| `roi_idx` | `hb_u32` | Default `0` | ROI region index, value `[0,63]`. Region with index 0 has the highest priority |
| `roi_enable` | `hb_u32` | Default `0` | Whether this region is enabled, `0` off / `1` on |
| `roi_val` | `hb_u8` | Default `0` | Value of this region. Under mode 1 it is importance `[0,8]` (larger is more important); under mode 2 it is QP `[0,51]` (larger is worse quality) |
| `roi_delta_qp` | `hb_u32` | Default `3` | QP adjustment step under mode 1, value `[0,51]`. Final region QP is calculated as `QP - roi_delta_qp × 重要程度` |
| `crop_rect` | `mc_av_codec_rect_t` | — | Rectangle range corresponding to this region, see [mc_av_codec_rect_t](#mc_av_codec_rect_t) |

#### mc_av_codec_rect_t

Rectangular region, used to describe a crop range or ROI region.

| Field | Type | Description |
| --- | --- | --- |
| `x_pos` | `hb_u32` | Top-left X coordinate |
| `y_pos` | `hb_u32` | Top-left Y coordinate |
| `width` | `hb_u32` | Width |
| `height` | `hb_u32` | Height |

### Encoding Quality Tools

#### mc_video_deblk_filter_params_t

Deblocking filter parameters. The union member is selected by `codec_id`.

| Field | Type | Description |
| --- | --- | --- |
| `h264_deblk` | `mc_h264_deblk_filter_params_t` | Union member |
| `h265_deblk` | `mc_h265_deblk_filter_params_t` | Union member |

#### mc_h265_sao_params_t

H.265 SAO (Sample Adaptive Offset) parameters.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `sample_adaptive_offset_enabled_flag` | `hb_u32` | Default `1` | Whether to enable SAO, `0` off / `1` on. Applies to both luma and chroma components |

#### mc_h264_entropy_params_t

H.264 entropy coding parameters. Supports dynamic adjustment during runtime.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `entropy_coding_mode` | `hb_u32` | Default `1` | Entropy coding method: `0` CAVLC; `1` CABAC (higher compression, more computation) |

#### mc_video_pred_unit_params_t

Intra prediction parameters. The union member is selected by `codec_id`.

| Field | Type | Description |
| --- | --- | --- |
| `h264_intra_pred` | `mc_h264_intra_pred_params_t` | Union member |
| `h265_pred_unit` | `mc_h265_pred_unit_params_t` | Union member |

#### mc_video_transform_params_t

Transform parameters. The union member is selected by `codec_id`.

| Field | Type | Description |
| --- | --- | --- |
| `h264_transform` | `mc_h264_transform_params_t` | Union member |
| `h265_transform` | `mc_h265_transform_params_t` | Union member |

#### mc_video_mode_decision_params_t

Encoding mode decision parameters, used to trade off encoding speed and compression efficiency. All fields support dynamic adjustment during runtime. Effective for H.265 codec only.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `mode_decision_enable` | `hb_u32` | Default `0` | Whether to enable mode decision, `0` off / `1` on |
| `pu04_delta_rate` | `hb_s32` | Default `0` | Additional total cost for 4×4 blocks, value `[0,255]` |
| `pu08_delta_rate` | `hb_s32` | Default `0` | Additional total cost for 8×8 blocks, value `[0,255]` |
| `pu16_delta_rate` | `hb_s32` | Default `0` | Additional total cost for 16×16 blocks, value `[0,255]` |
| `pu32_delta_rate` | `hb_s32` | Default `0` | Additional total cost for 32×32 blocks, value `[0,255]` |
| `pu04_intra_planar_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 4×4 blocks in Planar intra prediction mode, value `[0,255]` |
| `pu04_intra_dc_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 4×4 blocks in DC intra prediction mode, value `[0,255]` |
| `pu04_intra_angle_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 4×4 blocks in angle intra prediction mode, value `[0,255]` |
| `pu08_intra_planar_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 8×8 blocks in Planar intra prediction mode, value `[0,255]` |
| `pu08_intra_dc_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 8×8 blocks in DC intra prediction mode, value `[0,255]` |
| `pu08_intra_angle_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 8×8 blocks in angle intra prediction mode, value `[0,255]` |
| `pu16_intra_planar_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 16×16 blocks in Planar intra prediction mode, value `[0,255]` |
| `pu16_intra_dc_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 16×16 blocks in DC intra prediction mode, value `[0,255]` |
| `pu16_intra_angle_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 16×16 blocks in angle intra prediction mode, value `[0,255]` |
| `pu32_intra_planar_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 32×32 blocks in Planar intra prediction mode, value `[0,255]` |
| `pu32_intra_dc_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 32×32 blocks in DC intra prediction mode, value `[0,255]` |
| `pu32_intra_angle_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost (distortion + bitrate) for 32×32 blocks in angle intra prediction mode, value `[0,255]` |
| `cu08_intra_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost for 8×8 CU in intra mode, value `[0,255]` |
| `cu08_inter_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost for 8×8 CU in inter mode, value `[0,255]` |
| `cu08_merge_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost for 8×8 CU in merge mode, value `[0,255]` |
| `cu16_intra_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost for 16×16 CU in intra mode, value `[0,255]` |
| `cu16_inter_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost for 16×16 CU in inter mode, value `[0,255]` |
| `cu16_merge_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost for 16×16 CU in merge mode, value `[0,255]` |
| `cu32_intra_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost for 32×32 CU in intra mode, value `[0,255]` |
| `cu32_inter_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost for 32×32 CU in inter mode, value `[0,255]` |
| `cu32_merge_delta_rate` | `hb_s32` | Default `0` | Bitrate bias when computing cost for 32×32 CU in merge mode, value `[0,255]` |

#### mc_video_smart_bg_enc_params_t

Smart background encoding parameters. For surveillance and other scenarios where the background remains unchanged for a long time, reduces the bitrate overhead of static regions.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `bg_detect_enable` | `hb_u32` | Default `0` | Whether to enable background detection, `0` off / `1` on |
| `bg_threshold_diff` | `hb_s32` | Default `8` | Max intra-block difference threshold, value `[0,255]`. Effective only when background detection is enabled |
| `bg_threshold_mean_diff` | `hb_s32` | Default `1` | Intra-block average difference threshold, value `[0,255]`. Effective only when background detection is enabled |
| `bg_lambda_qp` | `hb_s32` | Default `32` | Minimum QP for background regions, value `[0,51]` |
| `bg_delta_qp` | `hb_s32` | Default `3` | QP difference between background and foreground, value `[-16,15]` |
| `s2fme_disable` | `hb_u32` | Default `0` | Whether to disable the s2me_fme process, `0` enable / `1` disable. Affects the H.264 encoder only |

#### mc_video_3dnr_enc_params_t

3D noise reduction parameters. Suppresses noise using temporal information, improving encoding quality in low-light scenarios. All fields **support dynamic adjustment during runtime**.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `nr_y_enable` | `hb_u32` | Default `0` | Whether to denoise the Y component, `0` off / `1` on |
| `nr_cb_enable` | `hb_u32` | Default `0` | Whether to denoise the Cb component |
| `nr_cr_enable` | `hb_u32` | Default `0` | Whether to denoise the Cr component |
| `nr_est_enable` | `hb_u32` | Default `0` | Whether to enable noise estimation. When disabled, the caller specifies the noise level manually via `nr_noise_sigma*` |
| `nr_intra_weightY` | `hb_u32` | Default `7` | Noise weight of the Y component under I-frames, value `[0,31]`. The actual strength is this value divided by 4 |
| `nr_intra_weightCb` | `hb_u32` | Default `7` | Noise weight of the Cb component under I-frames, value `[0,31]` |
| `nr_intra_weightCr` | `hb_u32` | Default `7` | Noise weight of the Cr component under I-frames, value `[0,31]` |
| `nr_inter_weightY` | `hb_u32` | Default `4` | Noise weight of the Y component under P/B frames, value `[0,31]`. The actual strength is this value divided by 4 |
| `nr_inter_weightCb` | `hb_u32` | Default `4` | Noise weight of the Cb component under P/B frames, value `[0,31]` |
| `nr_inter_weightCr` | `hb_u32` | Default `4` | Noise weight of the Cr component under P/B frames, value `[0,31]` |
| `nr_noise_sigmaY` | `hb_u32` | Default `0` | Noise standard deviation of the Y component, value `[0,255]`. Effective only when `nr_est_enable = 0` |
| `nr_noise_sigmaCb` | `hb_u32` | Default `0` | Noise standard deviation of the Cb component, value `[0,255]`. Effective only when `nr_est_enable = 0` |
| `nr_noise_sigmaCr` | `hb_u32` | Default `0` | Noise standard deviation of the Cr component, value `[0,255]`. Effective only when `nr_est_enable = 0` |

### Bitstream and Metadata

#### mc_video_slice_params_t

Slice partitioning parameters. The union member is selected by `codec_id`.

| Field | Type | Description |
| --- | --- | --- |
| `h264_slice` | `mc_h264_slice_params_t` | Union member |
| `h265_slice` | `mc_h265_slice_params_t` | Union member |
| `mjpeg_slice` | `mc_mjpeg_slice_params_t` | Union member |

#### mc_video_vui_params_t

VUI parameters. The union member is selected by `codec_id`.

| Field | Type | Description |
| --- | --- | --- |
| `h264_vui` | `mc_h264_vui_params_t` | Union member |
| `h265_vui` | `mc_h265_vui_params_t` | Union member |

#### mc_video_vui_timing_params_t

VUI timing parameters. The union member is selected by `codec_id`.

| Field | Type | Description |
| --- | --- | --- |
| `h264_timing` | `mc_h264_timing_params_t` | Union member |
| `h265_timing` | `mc_h265_timing_params_t` | Union member |

#### mc_user_data_buffer_t

User data buffer, used by `hb_mm_mc_get_user_data` to retrieve user data carried in the bitstream.

| Field | Type | Value / Default | Description |
| --- | --- | --- | --- |
| `user_data_valid` | `hb_bool` | Default `0` | Whether this buffer is valid, `0` invalid / `1` valid |
| `size` | `hb_u32` | Default `0` | Data length, in bytes |
| `phys_addr` | `hb_u64` | Default `0` | Physical address of the data; convert to a virtual address when reading |
| `virt_addr` | `hb_u8` | Default `0` |  |

### Images and Formats

#### mc_mjpeg_enc_params_t

MJPEG encoding parameters, issued via `hb_mm_mc_set_mjpeg_config`. Cannot be changed within the same bitstream.

| Field | Type | Description |
| --- | --- | --- |
| `restart_interval` | `hb_u32` | Restart interval; insert a restart marker every how many MCUs, `0` means no insertion. Default `0` |
| `huff_table_valid` | `hb_bool` | Whether the custom Huffman table is valid, `0` invalid (use default table) / `1` valid. Default `0` |
| `huff_luma_dc_bits[16]` / `huff_luma_dc_val[16]` | `hb_u8[16]` | Luma DC Huffman table: 16 bit-length values + 12 (Baseline) / 13 (Extended) Huffman values |
| `huff_luma_ac_bits[16]` / `huff_luma_ac_val[256]` | `hb_u8[]` | Luma AC Huffman table: 16 bit-length values + 162 (Baseline) / 256 (Extended) Huffman values |
| `huff_chroma_dc_bits[16]` / `huff_chroma_dc_val[16]` | `hb_u8[16]` | Chroma DC Huffman table, same structure as luma DC |
| `huff_chroma_ac_bits[16]` / `huff_chroma_ac_val[256]` | `hb_u8[]` | Chroma AC Huffman table, same structure as luma AC |
| `extended_sequential` | `hb_bool` | Whether to enable Extended Sequential mode |

#### mc_jpeg_enc_params_t

JPEG encoding parameters, issued via `hb_mm_mc_set_jpeg_config`. The Huffman table structure is the same as MJPEG.

| Field | Type | Description |
| --- | --- | --- |
| `dcf_enable` | `hb_bool` | Whether to generate a DCF (Design rule for Camera File system) header for Exif |
| `restart_interval` | `hb_u32` | Restart interval; insert a restart marker every how many MCUs |
| `quality_factor` | `hb_u32` | Quality factor, value `[0,100]`, default `50`; larger values give higher quality and larger bitstreams |
| `huff_table_valid` | `hb_bool` | Whether the custom Huffman table is valid |
| `huff_luma_dc_bits[16]` / `huff_luma_dc_val[16]` | `hb_u8[16]` | Luma DC Huffman table |
| `huff_luma_ac_bits[16]` / `huff_luma_ac_val[256]` | `hb_u8[]` | Luma AC Huffman table |
| `huff_chroma_dc_bits[16]` / `huff_chroma_dc_val[16]` | `hb_u8[16]` | Chroma DC Huffman table |
| `huff_chroma_ac_bits[16]` / `huff_chroma_ac_val[256]` | `hb_u8[]` | Chroma AC Huffman table |
| `extended_sequential` | `hb_bool` | Whether to enable Extended Sequential mode |

#### mc_h264_enc_config_t / mc_h265_enc_config_t

Union members of `mc_video_codec_enc_params_t`, one of four selected by `codec_id`.

| Field | Type | Description |
| --- | --- | --- |
| `h264_profile` / `h264_level` | `mc_h264_profile_t` / `mc_h264_level_t` | H.264 profile and level (H.264 only) |
| `main_still_picture_profile_enable` | `hb_bool` | Enable Main Still Picture profile (H.265 only) |
| `h265_level` / `h265_tier` | `mc_h265_level_t` / `hb_s32` | H.265 level and tier |
| `transform_skip_enabled_flag` | `hb_u32` | Transform skip switch (H.265 only) |
| `lossless_mode` | `hb_u32` | Lossless encoding mode (H.265 only) |
| `tmvp_enable` | `hb_u32` | Temporal motion vector prediction switch (H.265 only) |
| `wpp_enable` | `hb_u32` | Wavefront parallel processing switch (H.265 only) |
| `extended_sequential` | `mc_pixel_10bit_format_t` | Extended format selection for 10bit input |

#### mc_h264_dec_config_t / mc_h265_dec_config_t

Union members of `mc_video_codec_dec_params_t`.

| Field | Type | Description |
| --- | --- | --- |
| `reorder_enable` | `hb_bool` | Enable the decoder to output frames in display order |
| `skip_mode` | `hb_u32` | Frame decoding skip mode |
| `cra_as_bla` | `hb_bool` | Treat CRA as BLA (H.265 only) |
| `bandwidth_Opt` | `hb_bool` | Enable bandwidth-saving mode |
| `dec_temporal_id_mode` | `hb_u32` | Temporal id selection mode (H.265 only) |
| `target_dec_temporal_id_plus1` | `hb_u32` | Target temporal id value (H.265 only) |

#### mc_mjpeg_dec_config_t / mc_jpeg_dec_config_t

Union members for MJPEG / JPEG decoding; the two have identical fields.

| Field | Type | Description |
| --- | --- | --- |
| `rot_degree` | `mc_rotate_degree_t` | Decoded output rotation |
| `mir_direction` | `mc_mirror_direction_t` | Decoded output mirroring |
| `frame_crop_enable` | `hb_bool` | Whether to crop the output |
| `crop_rect` | `mc_av_codec_rect_t` | Crop rectangle |

#### mc_rotate_degree_t

| Value | Description |
| --- | --- |
| `MC_CCW_0` | No rotation |
| `MC_CCW_90` / `MC_CCW_180` / `MC_CCW_270` | Rotate counterclockwise by 90° / 180° / 270° |

Only encoding supports rotation; decoding does not.

#### mc_mirror_direction_t

| Value | Description |
| --- | --- |
| `MC_DIRECTION_NONE` | No mirroring |
| `MC_VERTICAL` | Vertical mirroring |
| `MC_HORIZONTAL` | Horizontal mirroring |
| `MC_HOR_VER` | Horizontal + vertical mirroring (equivalent to rotating 180°) |

Only encoding supports mirroring; decoding does not.

#### mc_pixel_format_t

| Value | Description |
| --- | --- |
| `MC_PIXEL_FORMAT_NONE` | Unspecified |
| `MC_PIXEL_FORMAT_YUV420P` | YUV420 planar format |
| `MC_PIXEL_FORMAT_NV12` | YUV420 semi-planar, Y plane + interleaved UV plane (**most commonly used**) |
| `MC_PIXEL_FORMAT_NV21` | YUV420 semi-planar, Y plane + interleaved VU plane |
| `MC_PIXEL_FORMAT_YUV422P` / `MC_PIXEL_FORMAT_NV16` / `MC_PIXEL_FORMAT_NV61` | YUV422 planar and semi-planar formats |
| `MC_PIXEL_FORMAT_YUYV422` / `MC_PIXEL_FORMAT_YVYU422` / `MC_PIXEL_FORMAT_UYVY422` / `MC_PIXEL_FORMAT_VYUY422` | YUV422 packed formats, mainly used by JPEG / MJPEG |
| `MC_PIXEL_FORMAT_YUV444` / `MC_PIXEL_FORMAT_YUV444P` / `MC_PIXEL_FORMAT_NV24` / `MC_PIXEL_FORMAT_NV42` | YUV444 formats |
| `MC_PIXEL_FORMAT_YUV440P` | YUV440 format, used when JPEG decoding rotates 90°/270° |
| `MC_PIXEL_FORMAT_YUV400` | Grayscale format, JPEG / MJPEG only |
| `MC_PIXEL_FORMAT_NV12_Y10C8` / `MC_PIXEL_FORMAT_NV21_Y10C8` / `MC_PIXEL_FORMAT_NV12_Y10C8_LSB` / `MC_PIXEL_FORMAT_NV21_Y10C8_LSB` | 10bit luma compressed formats, not supported by the codec on this product line |
| `MC_PIXEL_FORMAT_TOTAL` | Total number of formats, not a valid value |

#### mc_h264_profile_t / mc_h264_level_t / mc_h265_level_t

`profile` and `level` determine which standard tier the encoder output bitstream conforms to, affecting the decoding-side compatibility range. Common values:

| Type | Value |
| --- | --- |
| `mc_h264_profile_t` | `MC_H264_PROFILE_BP` (Baseline), `MC_H264_PROFILE_MP` (Main), `MC_H264_PROFILE_HP` (High), etc. |
| `mc_h264_level_t` | `MC_H264_LEVEL1`(10) … `MC_H264_LEVEL5_2`(52), value is level × 10 |
| `mc_h265_level_t` | `MC_H265_LEVEL1`(30) … `MC_H265_LEVEL5_1`(153), value is level × 30 |

For the complete definition of each type, see `/usr/hobot/include/hb_media_codec.h` on the board. For fields marked "union member", which one actually takes effect is determined by `codec_id` (and `encoder`).

### Enumerations and Values

#### media_codec_mode_t

| Value | Description |
| --- | --- |
| `MC_SOFTWARE` | Software implementation |
| `MC_HARDWARE` | Hardware implementation. Video encoding/decoding on RDK uses VPU / JPU, i.e. this item |

#### media_codec_state_t

| Value | Description |
| --- | --- |
| `MEDIA_CODEC_STATE_NONE` | Invalid state |
| `MEDIA_CODEC_STATE_UNINITIALIZED` | Uninitialized. Initial state after creating a context |
| `MEDIA_CODEC_STATE_INITIALIZED` | Initialized, configuration not yet issued. `hb_mm_mc_configure` and `hb_mm_mc_vpf_init` are called in this state |
| `MEDIA_CODEC_STATE_CONFIGURED` | Configuration effective, ready to start |
| `MEDIA_CODEC_STATE_STARTED` | Running. Buffer dequeue / queue can only be performed in this state |
| `MEDIA_CODEC_STATE_PAUSED` | Paused |
| `MEDIA_CODEC_STATE_FLUSHING` | Clearing buffer queues; automatically returns to `STARTED` when done |
| `MEDIA_CODEC_STATE_ERROR` | Error |
| `MEDIA_CODEC_STATE_TOTAL` | Total number of states, not a valid state |

#### mc_video_cmd_prio_t

| Value | Description |
| --- | --- |
| `PRIO_0` … `PRIO_31` | Command priority; larger values have higher priority |
| `MAX_PRIO_32` | Total number of priorities, not a valid value |

Priority is used for scheduling when multiple encoding/decoding tasks compete for hardware resources. Defaults to `PRIO_0` if not explicitly set.

#### media_codec_id_t

| Value | Description |
| --- | --- |
| `MEDIA_CODEC_ID_H264` / `MEDIA_CODEC_ID_H265` / `MEDIA_CODEC_ID_MJPEG` / `MEDIA_CODEC_ID_JPEG` | Video and image encoding/decoding, using VPU / JPU hardware |
| Other `MEDIA_CODEC_ID_*` values | Not used |

<DocScope products="RDK S100">

**Only 4 values are available on S100**: `MEDIA_CODEC_ID_H264`, `MEDIA_CODEC_ID_H265`, `MEDIA_CODEC_ID_MJPEG`, `MEDIA_CODEC_ID_JPEG`. `hb_mm_mc_get_descriptor` returns `NULL` for all other values.

</DocScope>

<DocScope products="RDK S600">

**Values available on S600**: `MEDIA_CODEC_ID_H264`, `MEDIA_CODEC_ID_H265`, `MEDIA_CODEC_ID_MJPEG`, `MEDIA_CODEC_ID_JPEG`. In addition, there are 8 `MEDIA_CODEC_ID_*_HW1` / `_HW2` variants (two each for H264/H265/MJPEG/JPEG), used to specify a specific hardware codec unit, available on S600 only.

</DocScope>


#### mc_av_stream_feeding_mode_t

Bitstream feeding mode during decoding.

| Value | Description |
| --- | --- |
| `MC_FEEDING_MODE_NONE` | Unspecified |
| `MC_FEEDING_MODE_STREAM_SIZE` | Feed by byte stream length. Queue one contiguous bitstream segment each time |
| `MC_FEEDING_MODE_FRAME_SIZE` | Feed by frame. Queue one whole frame of bitstream each time, convenient for per-frame statistics |
| `MC_FEEDING_MODE_TOTAL` | Total number of modes, not a valid value |

#### media_codec_buffer_type_t

| Value | Description |
| --- | --- |
| `MC_VIDEO_FRAME_BUFFER` | Video frame buffer. Input for encoding, output for decoding |
| `MC_VIDEO_STREAM_BUFFER` | Video bitstream buffer. Output for encoding, input for decoding |

## Return Values

All interfaces return `0` on success and a **negative error code** on failure. The high bits of the error code are fixed to `0xF`; for example, `HB_MEDIA_ERR_INVALID_PARAMS` is `-268435447` in decimal, i.e. `0xF0000009` in hexadecimal. Defined in `/usr/hobot/include/hb_media_error.h` on the board.

| Hexadecimal | Macro | Description | Common Cause and Handling |
| --- | --- | --- | --- |
| `0xF0000001` | `HB_MEDIA_ERR_UNKNOWN` | Unknown error | — |
| `0xF0000002` | `HB_MEDIA_ERR_CODEC_NOT_FOUND` | Corresponding codec not found | — |
| `0xF0000003` | `HB_MEDIA_ERR_CODEC_OPEN_FAIL` | Cannot open codec device | — |
| `0xF0000004` | `HB_MEDIA_ERR_CODEC_RESPONSE_TIMEOUT` | Codec response timeout | — |
| `0xF0000005` | `HB_MEDIA_ERR_CODEC_INIT_FAIL` | Codec initialization failed | — |
| `0xF0000006` | `HB_MEDIA_ERR_OPERATION_NOT_ALLOWED` | Operation not allowed in current state | The current state does not allow this operation. Check the call order, especially the positions of `hb_mm_mc_vpf_init` and each `set_*` |
| `0xF0000007` | `HB_MEDIA_ERR_INSUFFICIENT_RES` | Insufficient internal memory resources | Insufficient memory resources. Usually the buffer count or size is configured too large |
| `0xF0000008` | `HB_MEDIA_ERR_NO_FREE_INSTANCE` | No available instance | Instances exhausted. Each encoding/decoding path occupies one instance; VPU limit 32, JPU limit 64; check whether any instance was not `release`d |
| `0xF0000009` | `HB_MEDIA_ERR_INVALID_PARAMS` | Invalid parameter | Illegal parameter. Common causes: resolution not aligned to 32×8, `bitstream_buf_size` too small, ROI table length not matching resolution |
| `0xF000000A` | `HB_MEDIA_ERR_INVALID_INSTANCE` | Invalid instance | — |
| `0xF000000B` | `HB_MEDIA_ERR_INVALID_BUFFER` | Invalid buffer | Illegal buffer. Common causes: queueing a buffer that was not dequeued, or a buffer already released |
| `0xF000000C` | `HB_MEDIA_ERR_INVALID_COMMAND` | Invalid command | — |
| `0xF000000D` | `HB_MEDIA_ERR_WAIT_TIMEOUT` | Wait timeout | dequeue timeout. See the next section |
| `0xF000000E` | `HB_MEDIA_ERR_FILE_OPERATION_FAILURE` | File operation failed | — |
| `0xF000000F` | `HB_MEDIA_ERR_PARAMS_SET_FAILURE` | Failed to set parameters | — |
| `0xF0000010` | `HB_MEDIA_ERR_PARAMS_GET_FAILURE` | Failed to get parameters | — |
| `0xF0000011` | `HB_MEDIA_ERR_CODING_FAILED` | Encoding/decoding failed | — |
| `0xF0000012` | `HB_MEDIA_ERR_OUTPUT_BUF_FULL` | Output buffer full | Output buffer full. The caller did not take output in time; check whether queue / dequeue are paired |
| `0xF0000013` | `HB_MEDIA_ERR_UNSUPPORTED_FEATURE` | Unsupported feature | This codec does not support this feature. Check [codec Applicability](/Advanced_development/multimedia_development/multimedia_api/mediacodec/usage#codec-applicability) |
| `0xF0000014` | `HB_MEDIA_ERR_INVALID_PRIORITY` | Unsupported priority | — |
