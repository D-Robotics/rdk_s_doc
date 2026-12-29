---
sidebar_position: 4
title: "MediaCodec FAQ"
description: "Frequently asked questions about RDK S100/S600 MediaCodec encoding and decoding"
---

import DocScope from '@site/src/components/DocScope';

# MediaCodec FAQ

## Configuration and Usage Questions

### Video encoding performance specification

**Q**: For 4K@30FPS encoding, is it supported to encode into 4 independent 1080p@30fps bitstreams?

**A**: The codec supports multi-channel encoding. To encode 4 channels of 1080p, the input stream must be 4 channels of 1080p images; it is not possible to split 1 channel of 4K images into 4 channels of 1080p encoding.

### GOP configuration

**Q**: When an H265 frame is published each time, what is the combination of each GOP? Are P frames used? Does each frame support independent decoding? Are SPS and PPS inserted into each frame?

**A**: The GOP structure needs to be configured by the user, and can support all-I-frame or IP-frame modes; if all frames are IDR frames, independent decoding is supported, and the all-I-frame gop structure and Intra period=1 need to be configured; whether to insert sps/pps/vps into each IDR frame can be selected via the `hb_mm_mc_request_idr_header` API; by default they are all added.

### How to insert userdata information

**Q**: During encoding, how can userdata information be inserted via the API?

**A**: Insert it via `hb_mm_mc_insert_user_data`; the part after "+" is the information inserted by the user:

```c
// The part after "+" is user-inserted information
uint8_t uuid[] = "dc45e9bd-e6d948b7-962cd820-d923eeef+HorizonAI";
hb_u32 length = sizeof(uuid)/sizeof(uuid[0]);
ret = hb_mm_mc_insert_user_data(context, uuid, length);
```

### Frame information printing

**Q**: Printing encoding/decoding information for every frame generates massive logs.

**A**: At initialization, the codec process sets the log level according to `LOGLEVEL`; when `LOGLEVEL < 5` is configured, frame information is not output.

### External input Buffer mapping failure

**Q**: When using external input buffer mode, the user encounters the "Fail to map phys" error, and the driver reports "Failed to map ion phy due to same phys".

**A**: External input buffer means reusing an ION Buffer allocated by other modules/programs through memory mapping, thereby reducing memory allocation and copying;

When using external input Buffer mode, note the following scenario restrictions.

1. The same Buffer address information cannot be given to two different codec instances for mapping.

2. Do not dynamically allocate and free external buffers, to avoid overlapping addresses causing errors; it is recommended to allocate a fixed number of buffers and reuse them in a loop, then release them all after the instance exits.

### Internal Buffer allocation failure

**Q**: Memory allocation failures occur when users use a large number of codec channels.

**A**: After libmm allocates memory from ion, it also performs map and import operations to obtain iova and vaddr addresses; however, memory allocation may fail due to reaching the system ion memory limit / process fd limit / internal buffer pool count limit.

1. ion memory limit: reduce the number of channels or optimize system ion memory usage.

2. Process fd limit: adjust the process fd limit via `ulimit -n`.

3. Internal buffer pool count limit: may be encountered when decoding specific bitstreams; it is recommended to use bitstreams that limit the dpb size (max_dec_frame_buffering).

## VPU Codec Questions

### What may cause dequeue output buffer timeout

**Q**: During encoding/decoding, what may cause dequeue output buffer timeouts?

**A**: Common causes and troubleshooting order:

1. **Input side**: when decoding, confirm that the feeding method (`feed_mode`) matches the amount of data queued each time—when feeding by frame, a complete frame must be sent each time; if the bitstream lacks SPS / PPS parameter sets, the decoder cannot parse it, which also manifests as never getting output.

2. **CPU pressure**: when CPU load is high, thread scheduling is frequent and related worker threads experience scheduling delays.

3. **Queue water level**: use `hb_mm_mc_get_status` to check `cur_input_buf_cnt` / `cur_output_buf_cnt`. Continuous accumulation on the input side indicates the encoder is not consuming; check whether `bitstream_buf_size` is too small.

4. **Resolution match**: the actual resolution of the input YUV must match the configuration; a mismatch causes the encoder to wait for valid input indefinitely.

5. **API symmetry**: not queueing output back in time after several dequeues, dequeuing without returning buffers exhausting the queue, or dequeuing output directly when there is no input buffer—check that every dequeue has a corresponding queue.

### Video decoding first frame timeout

**Q**: When sequentially calling dequeue/queue inputbuffer/outputbuffer APIs, why does the first dequeue outputbuffer always time out?

**A**: Due to hardware characteristics, h265 decoding outputs an empty frame for the first frame and delays data by one frame.

### Video decoding first frame pts misalignment

**Q**: When decoding, the pts of the first frame obtained is always 0, inconsistent with the assigned value; only when the second frame is obtained does it match the pts of the second frame fed in.

**A**: When the first frame header information and the IDR frame are fed separately, first-frame pts alignment is supported; when fed together, due to hardware processing characteristics, the first frame will be 0.

### Decoding error FAILED TO DEC_PIC_HDR: ret(1) SEQERR(00005000)

**Q**: During video decoding, the error `FAILED TO DEC_PIC_HDR: ret(1) SEQERR(00005000)` appears.

**A**: This is a frame header parsing error. When the decoder decodes, the first frame carries VPS SPS PPS information, but for some bitstreams due to format issues, decoding fails if only VPS SPS PPS is given; VPS+SPS+PPS+IDR must be provided.

### Encoding error Bitstream buffer is too small

**Q**: During encoding, the error `Bitstream buffer is too small` appears.

**A**: Caused by `bitstream_buf_size` being set too small; increase the size value.

### Encoding error Failed to VPU_EncRegisterFrameBuffer (1)

**Q**: During encoding, the error `Failed to VPU_EncRegisterFrameBuffer (1)` appears.

**A**: `vlc_buf_size` is set too small; increase the size value.

### Video color range

**Q**: When using the VPU for H265 encoding, does the encoder forcibly convert to limit range (TV range) output? Test method: take an encoded 265 bitstream and play it directly with ffmpeg; it is parsed as TV range.

**A**: The codec cannot distinguish between full range and limit range, nor can it identify whether the image is full range or limit range; only the user knows what range the input is, and the codec processes pixels in the range [0,255], processing the given pixels directly without conversion, and does not convert during decoding either; however, ffmpeg has a swscaler module that can convert: yuv420p is limit range and yuvj420p is full range, and it internally converts input and output formats based on the video full range information.

So if the user knows whether their input is full range or limit range, they can set the VUI information, so that when decoding with ffmpeg, the ffmpeg output format can be specified based on the VUI information to decide whether to transcode.

Currently, according to user requirements, the default color range mode in the VUI information has been changed to full range.

### Abnormal stripes when encoding a large area of blue sky

**Q**: When encoding a large area of blue sky, abnormal stripe shapes appear; what is the cause?

![Blue sky stripe phenomenon](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/faq-blue-sky.png)

**A**: The original image contains many noise points; after compression the noise distribution is irregular and looks stripe-like, but it is actually caused by noise compression. This phenomenon is a codec hardware characteristic and cannot be eliminated.

### CBR or AVBR output bitrate deviates from expected

**Q**: When using CBR and AVBR modes, users find the actual output bitstream bitrate deviates from the target bitrate by more than 10%.

**A**: Common causes and handling:

1. For all-I-frame encoding (`gop_preset_idx=1`), the I-frame interval (`intra_period`) needs to be set to 1.

2. Check whether the target bitrate setting is reasonable; adjusting quality parameters has upper and lower limits (for reference only: for h264, set the bitrate at a 1:100 compression ratio; for h265, at a 1:150 compression ratio).

3. Whether enough frames are encoded; the rate control process needs some time to adjust quality parameters.

### High-priority encoding restrictions

**Q**: In multi-channel encoding scenarios, how can one channel be prioritized to get the shortest latency?

**A**: Set the priority parameter of the encoding task requiring low latency to 31 (high priority). Note the following constraints:

1. When multiple high-priority tasks exist, the low-latency target cannot be guaranteed.

2. The user needs to ensure the software scheduling environment of the high-priority task program to guarantee stable latency.

   Recommendation: keep the total cpu load below 90%, change the scheduling policy of the thread that creates the high-priority encoding task to FIFO with priority 20, and adjust the thread priority of low-priority tasks accordingly to avoid latency fluctuations caused by preemption after a low-priority task holds the global hardware lock (if there is a decoding service, also raise the thread priority of the queue output API).

3. When the DDR load of the business scenario is too high and the VPU has low priority on the bus, bandwidth contention affects hardware processing latency.

<DocScope products="RDK S100">

Recommendation: keep write bandwidth traffic with higher priority than VPU below 45% of DDR load; setting `rt_task_expect_latency_ms` in the sysfs node to 0 can reduce instruction queuing.

</DocScope>

<DocScope products="RDK S600">

Recommendation: keep write bandwidth traffic with higher priority than VPU below 45% of DDR load; when the DDR stress load is normal (hardware latency meets expectations), the high-priority channel can run on the same core as large-size images; when the DDR stress load is too high (hardware latency increases due to bandwidth contention), adjust the bus qos, or move the 4k large images to other cores; at the same time, setting `rt_task_expect_latency_ms` in the sysfs node to 0 can reduce instruction queuing.

</DocScope>

4. Start/stop scenario impact: when multiple codec channels start and stop simultaneously, the frame latency of high-priority tasks will inevitably fluctuate.

### High encoder Task Buffer memory usage

**Q**: Why is the encoder's Task Buffer memory usage so high, and can it be reduced?

**A**: Because the VPU can only perform offline entropy coding, external DDR buffering is required, and each VLC Buffer size calculation requires safety redundancy reservation, causing the Task Buffer (mainly containing vlcbuf_num * VLC Buffer) to be very prominent in the encoder's overall memory usage, possibly accounting for more than half. Reducing `vlcbuf_num` through the API is an effective way to save memory, at the cost of some performance loss. Users can choose memory-optimal or performance-optimal based on the scenario (performance-first by default).

API example:

```c
mc_av_codec_startup_config_t startup_config;
startup_config.vlcbuf_num = 2;
ret = hb_mm_mc_set_startup_config(context, &startup_config);
```

Memory check: at runtime, running `cat /sys/kernel/debug/ion/heaps/all_heap_info` shows that the Task Buffer size (vpuchn*_9 for encoding) changes.

Performance note: reducing `vlcbuf_num` may cause varying degrees of frame rate reduction, but encoding and decoding will still meet performance specifications.

## JPU Codec Questions

### Green border when viewing 1080p images with the jpg tool

**Q**: When viewing a 1920x1080 image with the jpg tool, a green border appears at the bottom.

![1080p green border phenomenon](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/faq-green-edge.png)

**A**: This is because the current ip encodes with 16-bit alignment; if the final alignment is 8 bits rather than 16 bits, the encoder pads at the end, and this padded data is randomly generated and is not valid data.

### 1080p image md5 differs after multiple encodes

**Q**: After the same 1080p yuv image is encoded multiple times, even with identical encoding parameters, the resulting jpg image's md5 may differ.

**A**: Because the current ip encodes with 16-bit alignment, if the final alignment is 8 bits rather than 16 bits, the encoder pads at the end, and this padded data is randomly generated and is not valid data.

### External input Buffer mapping count limit

**Q**: When using external input Buffer mode (zero-copy), passing more than 32 Buffer addresses raises the exception "Fail to get map idx".

**A**: libmm internally caches jpg input buffer mapping information, with a default limit of 32; all are unmapped collectively on exit. It is recommended to allocate memory for a limited number of buffers and reuse them in a loop.

## Recording-related Questions

### Encapsulated MP4 duration longer than expected

**Q**: The MP4 generated after muxer encapsulation is expected to have a playback duration of 30 seconds, but the actual mp4 file shows 1 hour.

![MP4 duration increase phenomenon](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/media_codec/faq-mp4-time.png)

**A**: This is mainly caused by an inaccurate video time base setting.

When encapsulating as mp4, the numerator and denominator of the video time base are set to fixed values.

```c
numerator = 1;
denominator = 90000;
```
