---
sidebar_position: 3
title: MediaCodec Debug Guide
description: Debug information for the VPU / JPU codec modules
---

# MediaCodec Debug Guide

## VPU Module Debug Information

The VPU is the video codec unit, including encoding (VENC) and decoding (VDEC). The debug nodes are located under `/sys/kernel/debug/vpu/`:

```bash
ls /sys/kernel/debug/vpu/
# irqenable  loading  loadingsetting  rt_task_expect_latency_ms  vdec  venc
cat /sys/kernel/debug/vpu/loading
cat /sys/kernel/debug/vpu/venc     # Encoding instance status, empty when idle
cat /sys/kernel/debug/vpu/vdec     # Decoding instance status, empty when idle
```

- `loading` reflects the VPU load. Actual measurement with one 1080p@30fps H.264 encoding stream is about `9.0`, i.e. about 9% of the nominal encoding capability.
- `venc` and `vdec` are the instance status files for encoding and decoding respectively (note that they are files, not directories). They are empty when there is no corresponding task, and output the running status of the instances after encoding/decoding tasks are running.
- `irqenable` is the VPU interrupt enable switch (`1` means enabled), and `loadingsetting` is the load statistics switch.
- `rt_task_expect_latency_ms` is the expected latency for real-time tasks, output in the form `Expect latency of realtime task is 33ms(fix=0ms).`.

### Encoding (VENC)

`venc` outputs only while an encoding task is running (empty when there is no task). Before debugging, you need to get one encoding sample running first. The on-board sample is located at `/app/multimedia_samples/sample_codec/`. An excerpt of the configuration file `codec_config.ini` is as follows (`encode_streams` is a bitmask: `0x01` corresponds to venc_stream1, `0x02` to venc_stream2, `0x04` to venc_stream3, `0x08` to venc_stream4, and `0x10` to venc_stream5; they can be combined, e.g. `0x03` enables the first two streams and `0x0f` the first four streams):

```ini
[encode]
encode_streams = 0x1

[venc_stream1]
; Codec type (0: H264, 1: H265, 2: MJPEG, 3: JPEG)
codec_type = 0
width = 1920
height = 1080
frame_rate = 30
bit_rate = 8192
input = 1920x1080_NV12.yuv
output = 1920x1080_30fps.h264
frame_num = 100
profile = h264_main@L4
```

By default one H.264 encoding stream is enabled. Run:

```bash
cd /app/multimedia_samples/sample_codec
./sample_codec            # Reads codec_config.ini by default, equivalent to ./sample_codec -e 0x1
```

Print output (excerpt):

```text
Config file: codec_config.ini
encode_streams: 0x1
decode_streams: 0x0
Encoding video...
Encode params...
 codec_type: 0, width: 1920, height: 1080, frame_rate: 30, bit_rate: 8192, input_file: 1920x1080_NV12.yuv, output_file: 1920x1080_30fps.h264, frame_num: 100, profile: h264_main@L4, performance_test:0
encode_video...
Encode idx: 0, init successful
Encode idx: 0, start successful
Encode idx: 0, frame= 1
Encode idx: 0, frame= 2
Encode idx: 0, frame= 3
...
```

While encoding is running, open another terminal to view the instance status:

```bash
cat /sys/kernel/debug/vpu/venc
```

The output is grouped by enc param, h264cbr, GOP, intra refresh, longterm ref, ROI, entropy, slice, deblk, timing, intra_pred, transform, VUI, 3DNR, smart bg, encode status, etc. A complete example is as follows (H.264 encoding 1920×1080 30 fps 8Mbps, profile main@L4):

```text
----encode enc param----
enc_idx  enc_id     profile       level width height pix_fmt fbuf_count extern_buf_flag bsbuf_count bsbuf_size mirror rotate
      0    h264          mp      level4  1920   1080       1          3               0           3    3110912      0      0

----encode h264cbr param----
enc_idx rc_mode intra_period intra_qp bit_rate frame_rate initial_rc_qp vbv_buffer_size mb_level_rc_enalbe min_qp_I max_qp_I min_qp_P max_qp_P min_qp_B max_qp_B hvs_qp_enable hvs_qp_scale qp_map_enable max_delta_qp
      0 h264cbr           30       30     8192         30            20              20                  1        8       50        8       50        8       50             1            2             0           10

----encode gop param----
enc_idx  enc_id gop_preset_idx custom_gop_size decoding_refresh_type
      0    h264              1               0                     0

----encode intra refresh----
enc_idx  enc_id intra_refresh_mode intra_refresh_arg
      0    h264                  0                 1

----encode longterm ref----
enc_idx  enc_id use_longterm longterm_pic_period longterm_pic_using_period
      0    h264            0                   0                         0

----encode roi_params----
enc_idx  enc_id roi_enable roi_map_array_count
      0    h264          0                   0

----encode h264 entropy params----
enc_idx  enc_id entropy_coding_mode
      0    h264               CABAC

----encode h264 slice params----
enc_idx  enc_id h264_slice_mode h264_slice_arg
      0    h264               0              0

----encode h264 deblk filter----
enc_idx  enc_id disable_deblocking_filter_idc slice_alpha_c0_offset_div2 slice_beta_offset_div2
      0    h264                             1                          0                      0

----encode h264 timing----
enc_idx  enc_id vui_num_units_in_tick vui_time_scale fixed_frame_rate_flag
      0    h264                  1000          60000                     0

----encode h264_intra_pred----
enc_idx  enc_id constrained_intra_pred_flag
      0    h264                           0

----encode h264_transform----
enc_idx  enc_id transform_8x8_enable chroma_cb_qp_offset chroma_cr_qp_offset user_scaling_list_enable
      0    h264                    1                   0                   0                        0

----encode h264 vui----
enc_idx  enc_id aspect_ratio_info_present_flag aspect_ratio_idc sar_width sar_height overscan_info_present_flag overscan_appropriate_flag video_signal_type_present_flag video_format video_full_range_flag colour_description_present_flag colour_primaries transfer_characteristics matrix_coefficients vui_timing_info_present_flag vui_num_units_in_tick vui_time_scale vui_fixed_frame_rate_flag bitstream_restriction_flag
      0    h264                              0                0         0          0                          0                         0                              1            0                     1                               0                0                        0                   0                            1                  1000          60000                         0                          0

----encode 3dnr----
enc_idx  enc_id nr_y_enable nr_cb_enable nr_cr_enable nr_est_enable nr_intra_weightY nr_intra_weightCb nr_intra_weightCr nr_inter_weightY nr_inter_weightCb nr_inter_weightCr nr_noise_sigmaY nr_noise_sigmaCb nr_noise_sigmaCr
      0    h264           0            0            0             0                0                 0                 0                0                 0                 0               0                0                0

----encode smart bg----
enc_idx  enc_id bg_detect_enable bg_threshold_diff bg_threshold_mean_diff bg_lambda_qp bg_delta_qp s2fme_disable
      0    h264                0                 0                      0            0           0             0

----encode status----
enc_idx  enc_id cur_input_buf_cnt cur_output_buf_cnt left_recv_frame left_enc_frame total_input_buf_cnt total_output_buf_cnt     fps
      0    h264                 0                  1               0              0                  56                   56      29
```

Parameter description (grouped by output section):

| Group | Field | Description |
|---|---|---|
| encode enc param (basic encoding parameters) | `enc_idx` | Encoding instance number |
| | `enc_id` | Encoding type (h264/h265/jpeg) |
| | `profile` / `level` | profile / level type |
| | `width` / `height` | Encoding width / height |
| | `pix_fmt` | Input frame pixel format |
| | `fbuf_count` | Number of input FrameBuffers |
| | `extern_buf_flag` | Whether an external input buffer is used |
| | `bsbuf_count` / `bsbuf_size` | Number / size of bitstream buffers |
| | `mirror` / `rotate` | Mirror / rotate |
| encode h264cbr param (CBR rate control) | `rc_mode` | Rate control type (h264cbr) |
| | `intra_period` / `intra_qp` | I-frame interval / I-frame QP |
| | `bit_rate` / `frame_rate` | Bit rate / frame rate |
| | `initial_rc_qp` | Initial QP |
| | `vbv_buffer_size` | VBV buffer size |
| | `mb_level_rc_enalbe` | Whether rate control operates at macroblock level |
| | `min/max_qp_I`, `min/max_qp_P`, `min/max_qp_B` | Minimum/maximum QP for I/P/B frames |
| | `hvs_qp_enable` / `hvs_qp_scale` | subCTU-level rate control enable / QP scaling factor |
| | `qp_map_enable` | Enable QP map for ROI encoding |
| | `max_delta_qp` | Maximum HVS QP delta |
| encode gop param (GOP parameters) | `gop_preset_idx` | Preset GOP structure |
| | `custom_gop_size` | Custom GOP size |
| | `decoding_refresh_type` | IDR frame refresh type |
| encode intra refresh (intra refresh) | `intra_refresh_mode` / `intra_refresh_arg` | Intra refresh mode / argument |
| encode longterm ref (long-term reference frame) | `use_longterm` | Enable long-term reference frame |
| | `longterm_pic_period` / `longterm_pic_using_period` | Long-term reference frame period / usage period |
| encode roi_params (ROI parameters) | `roi_enable` | Enable ROI encoding |
| | `roi_map_array_count` | Number of ROI map elements |
| encode h264 entropy params | `entropy_coding_mode` | Entropy coding mode (CABAC/CAVLC) |
| encode h264 slice params | `h264_slice_mode` / `h264_slice_arg` | slice mode / argument |
| encode h264 deblk filter (deblocking filter) | `disable_deblocking_filter_idc` | Deblocking filter switch |
| | `slice_alpha_c0_offset_div2` / `slice_beta_offset_div2` | α / β deblocking parameter offset |
| encode h264 timing | `vui_num_units_in_tick` / `vui_time_scale` | Number of time units / number of time units per second |
| | `fixed_frame_rate_flag` | Fixed frame rate flag |
| encode h264_intra_pred | `constrained_intra_pred_flag` | Whether intra prediction is constrained |
| encode h264_transform | `transform_8x8_enable` | Enable 8×8 transform |
| | `chroma_cb_qp_offset` / `chroma_cr_qp_offset` | cb / cr component QP offset |
| | `user_scaling_list_enable` | Enable user scaling list |
| encode h264 vui | each `*_flag`/`sar_*`/`colour_*`/`matrix_*` | VUI information such as aspect ratio, overscan, video signal, color, timing |
| encode 3dnr | `nr_y/cb/cr_enable` | Y/Cb/Cr denoise enable |
| | `nr_est_enable` | Noise estimation enable |
| | `nr_intra_weight*` / `nr_inter_weight*` | Intra / inter denoise weights |
| | `nr_noise_sigma*` | Noise strength |
| encode smart bg (smart background detection) | `bg_detect_enable` | Background detection enable |
| | `bg_threshold_diff` / `bg_threshold_mean_diff` | Background decision thresholds |
| | `bg_lambda_qp` / `bg_delta_qp` | Background QP adjustment |
| | `s2fme_disable` | Small-block motion estimation disable |
| encode status (current encoding status) | `cur_input_buf_cnt` / `cur_output_buf_cnt` | Current number of input / output buffers |
| | `left_recv_frame` / `left_enc_frame` | Number of frames remaining to be received / encoded (valid after `receive_frame_number` is set) |
| | `total_input_buf_cnt` / `total_output_buf_cnt` | Cumulative number of input / output buffers |
| | `fps` | Current frame rate |

### Decoding (VDEC)

`vdec` outputs only while a decoding task is running (empty when there is no task). Likewise, run one H.264 decoding stream with `sample_codec` to trigger it. An excerpt of the decoding configuration (`decode_streams` is a bitmask with the same rules as `encode_streams`):

```ini
[decode]
decode_streams = 0x1

[vdec_stream1]
codec_type = 0
width = 1920
height = 1080
input = 1920x1080_30fps.h264
output = 1920x1080_NV12.yuv
```

Run decoding:

```bash
cd /app/multimedia_samples/sample_codec
./sample_codec -d 0x1      # Enable vdec_stream1 decoding
```

View it while decoding is running:

```bash
cat /sys/kernel/debug/vpu/vdec
```

The output is grouped by decode param, h264 decode param, decode frameinfo, and decode status. Example (H.264 decoding 1920×1080):

```text
----decode param----
dec_idx  dec_id feed_mode pix_fmt bitstream_buf_size bitstream_buf_count frame_buf_count
      0    h264         1       1            3110912                   3               3
----h264 decode param----
dec_idx  dec_id reorder_enable skip_mode bandwidth_Opt
      0    h264              1         0             1

----decode frameinfo----
dec_idx  dec_id display_width display_height
      0    h264          1920           1080
----decode status----
dec_idx  dec_id cur_input_buf_cnt cur_output_buf_cnt total_input_buf_cnt total_output_buf_cnt     fps
      0    h264                 0                  2                  11                   11       0
```

Parameter description (grouped by output section):

| Group | Field | Description |
|---|---|---|
| decode param (basic decoding parameters) | `dec_idx` / `dec_id` | Decoding instance number / type (h264/h265/jpeg) |
| | `feed_mode` | Data feed mode |
| | `pix_fmt` | Output pixel format |
| | `bitstream_buf_size` / `bitstream_buf_count` | Input bitstream buffer size / count |
| | `frame_buf_count` | Number of output FrameBuffer buffers |
| h264 decode param (H.264 decoding parameters) | `reorder_enable` | Enable the decoder to output the frame sequence in display order |
| | `skip_mode` | Enable frame decoding skip mode |
| | `bandwidth_Opt` | Enable bandwidth saving mode |
| decode frameinfo (decoded output frame information) | `display_width` / `display_height` | Display width / height |
| decode status (current decoding status) | `cur_input_buf_cnt` / `cur_output_buf_cnt` | Current number of input / output buffers |
| | `total_input_buf_cnt` / `total_output_buf_cnt` | Cumulative number of input / output buffers |
| | `fps` | Current frame rate |

## JPU Module Debug Information

The JPU is the JPEG codec unit, including JENC and JDEC. The nodes are located under `/sys/kernel/debug/jpu/`:

```bash
ls /sys/kernel/debug/jpu/
# jdec  jenc  loading  loadingsetting
cat /sys/kernel/debug/jpu/loading
cat /sys/kernel/debug/jpu/jenc     # JPEG encoding instance status, empty when idle
cat /sys/kernel/debug/jpu/jdec     # JPEG decoding instance status, empty when idle
```

`loading` is the JPU load. Actual measurement with one 1280×720 JPEG encoding stream (quality 50) is about `1.8`, i.e. about 1.8% of the nominal JPEG encoding capability.

### Encoding (JENC)

`jenc` outputs only while a JPEG encoding task is running (empty when there is no task). Trigger it by running one JPEG encoding stream with `sample_codec`, corresponding to `venc_stream3` in `codec_config.ini` (`codec_type=3`, i.e. JPEG). Run:

```bash
cd /app/multimedia_samples/sample_codec
./sample_codec -e 0x4      # 0x04 enables venc_stream3 (JPEG encoding 1280×720, quality 50)
```

View it while encoding is running:

```bash
cat /sys/kernel/debug/jpu/jenc
```

The output is grouped by encode param, rc param, and encode status. Example (JPEG encoding 1280×720, quality 50):

```text
----encode param----
enc_idx  enc_id width height pix_fmt fbuf_count extern_buf_flag bsbuf_count bsbuf_size mirror rotate
      0    jpeg  1280    720       1          3               0           3    1384448      0      0

----encode rc param----
enc_idx   rc_mode frame_rate quality_factor
      0 noratecontrol          0             50

----encode status----
enc_idx  enc_id cur_input_buf_cnt cur_output_buf_cnt left_recv_frame left_enc_frame total_input_buf_cnt total_output_buf_cnt     fps
      0    jpeg                 0                  1               0              0                  61                   61      31
```

Parameter description (grouped by output section):

| Group | Field | Description |
|---|---|---|
| encode param (basic encoding parameters) | `enc_idx` / `enc_id` | Encoding instance number / type (jpeg) |
| | `width` / `height` | Image width / height |
| | `pix_fmt` | Pixel format |
| | `fbuf_count` | Number of input FrameBuffer buffers |
| | `extern_buf_flag` | Whether a user-allocated input buffer is used |
| | `bsbuf_count` / `bsbuf_size` | Number / size of output bitstream buffers |
| | `mirror` / `rotate` | Mirror / rotate |
| encode rc param (rate control) | `rc_mode` | Rate control mode (noratecontrol) |
| | `frame_rate` | Target frame rate |
| | `quality_factor` | Quantization factor (quality) |
| encode status (current encoding status) | `cur_input_buf_cnt` / `cur_output_buf_cnt` | Current number of input / output buffers |
| | `left_recv_frame` / `left_enc_frame` | Number of frames remaining to be received / encoded (valid after `receive_frame_number` is set) |
| | `total_input_buf_cnt` / `total_output_buf_cnt` | Cumulative number of input / output buffers |
| | `fps` | Current frame rate |

### Decoding (JDEC)

`jdec` outputs only while a JPEG decoding task is running (empty when there is no task). Likewise, run one JPEG decoding stream with `sample_codec` to trigger it, corresponding to `vdec_stream3`. Run:

```bash
cd /app/multimedia_samples/sample_codec
./sample_codec -d 0x4      # 0x04 enables vdec_stream3 (JPEG decoding 1280×720)
```

View it while decoding is running:

```bash
cat /sys/kernel/debug/jpu/jdec
```

The output is grouped by decode param, decode frameinfo, and decode status. Example (JPEG decoding 1280×720):

```text
----decode param----
dec_idx  dec_id feed_mode pix_fmt bitstream_buf_size bitstream_buf_count frame_buf_count mirror rotate
      0    jpeg         1       1            1382400                   3               3      0      0

----decode frameinfo----
dec_idx  dec_id display_width display_height
      0    jpeg          1280            720

----decode status----
dec_idx  dec_id cur_input_buf_cnt cur_output_buf_cnt total_input_buf_cnt total_output_buf_cnt     fps
      0    jpeg                 0                  1                 100                  100       0
```

Parameter description (grouped by output section):

| Group | Field | Description |
|---|---|---|
| decode param (basic decoding parameters) | `dec_idx` / `dec_id` | Decoding instance number / type (jpeg) |
| | `feed_mode` | Data feed mode |
| | `pix_fmt` | Output pixel format |
| | `bitstream_buf_size` / `bitstream_buf_count` | Input bitstream buffer size / count |
| | `frame_buf_count` | Number of output FrameBuffer buffers |
| | `mirror` / `rotate` | Mirror / rotate |
| decode frameinfo (decoded output frame information) | `display_width` / `display_height` | Display width / height |
| decode status (current decoding status) | `cur_input_buf_cnt` / `cur_output_buf_cnt` | Current number of input / output buffers |
| | `total_input_buf_cnt` / `total_output_buf_cnt` | Cumulative number of input / output buffers |
| | `fps` | Current frame rate |

The field meanings correspond to those of the VPU: `loading`/`loadingsetting` are the same as above; `jenc` and `jdec` are the instance status files for JPEG encoding and decoding respectively (files, not directories), and are empty when there is no JPEG task.
