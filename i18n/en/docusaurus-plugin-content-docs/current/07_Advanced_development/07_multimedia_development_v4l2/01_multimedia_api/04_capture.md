---
sidebar_position: 4
title: "Capture and Integration"
description: "Confirm and set the format in V4L2 mode, capture frames with v4l2-ctl, gstreamer, OpenCV and C, read metadata and run multiple channels"
---

# Capture and Integration

## Overview

This chapter covers confirming and setting the format of capture nodes, the four capture paths (v4l2-ctl, gstreamer, OpenCV, C), metadata reading and multi-channel streaming. The prerequisites are listed below.


## Prerequisites

All of the following are required before frames can be captured:

- The system is in V4L2 mode with a scene loaded (see [Switching to V4L2 Mode](./02_mode_switch.md))
- The camera module is connected and its sensor driver is loaded
- `media-ctl -p` shows an `[ENABLED]` link into the capture node

Without a sensor input the nodes still exist, but no format can be established and capture fails.

## Confirm and set the format

### Format source

The format of a capture node is determined by the last module in the pipeline:

| Last module | Available formats |
| --- | --- |
| CIM direct output | RAW8, RAW10, RAW12 (packed included), Y8I, NV12, NV16, YUV422, Z16 |
| ISP | NV12 |
| YNR | NV12 |
| PYM | NV12 |
| GDC | NV12 |

### Query

```bash
v4l2-ctl -d /dev/video0 --list-formats
v4l2-ctl -d /dev/video0 --get-fmt-video
```

`Bytes per Line` and `Size Image` in the `--get-fmt-video` output are computed by the driver for the current format. Allocate buffers from those values.

### Set

```bash
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12
```

Read the effective format back after setting; the driver may adjust dimensions or alignment:

```bash
v4l2-ctl -d /dev/video0 --get-fmt-video
```

Constraints:

- Each node has a single plane; the Y and UV parts of NV12 share one contiguous buffer
- NV12 width and height must be even
- The line stride is aligned to 32 bytes; use the `Bytes per Line` reported by `--get-fmt-video` and do not compute it
- For NV12, `Size Image = Bytes per Line × height × 3 / 2`

Example: at width 1920 the stride is 1920, and a 1080-line NV12 buffer is 3110400 bytes.

### Packed RAW

For RAW10 and RAW12 direct output, `--list-formats` lists two variants: the 16-bit container (fourcc `BG10`, `BG12`) and the packed form (fourcc `pBAA`, `pBCC` and siblings, prefixed by the Bayer arrangement):

| Variant | Bytes per pixel | Stride |
| --- | --- | --- |
| Container `BG10` / `BG12` | 2 | `ALIGN(width × 2, 32)` |
| Packed `pBAA` (RAW10) | 1.25 | `ALIGN(width × 10 / 8, 32)`, width aligned to 4 pixels |
| Packed `pBCC` (RAW12) | 1.5 | `ALIGN(width × 12 / 8, 32)`, width aligned to 2 pixels |

At the same 1920 x 1080 input, `BG12` takes 4147200 bytes and `pBCC` 3110400 bytes — packed saves about 25% bandwidth and memory. When the downstream is the ISP the driver selects packed automatically.

Packed data is a little-endian bit stream, different from the MIPI RAW arrangement; ffmpeg does not accept packed 10/12-bit input directly, offline decoding requires custom bit expansion. Switching between container and packed within the same open returns `EBUSY` from `S_FMT`; reopen the node and set again.

## Capture with v4l2-ctl

```bash
v4l2-ctl -d /dev/video0 \
    --set-fmt-video=width=1920,height=1080,pixelformat=NV12 \
    --stream-mmap --stream-skip=30 --stream-count=10 \
    --stream-to=/tmp/frame.yuv
```

- `--stream-skip` drops the specified number of frames before counting begins, to let auto exposure and white balance converge. Without warm-up the first frames may be dark or have a color cast
- `--stream-count` sets the number of frames to capture
- `--stream-to` writes contiguous raw data; the file size equals `Size Image × frames`

Convert the raw data to an image:

```bash
ffmpeg -f rawvideo -pix_fmt nv12 -s 1920x1080 -i /tmp/frame.yuv -frames:v 1 /tmp/frame.jpg
```

## Capture and preview with gstreamer

Capture:

```bash
gst-launch-1.0 -e v4l2src device=/dev/video0 num-buffers=10 \
    ! video/x-raw,format=NV12,width=1920,height=1080,framerate=30/1 \
    ! filesink location=/tmp/frame.yuv
```

Preview:

```bash
gst-launch-1.0 v4l2src device=/dev/video0 \
    ! video/x-raw,format=NV12,width=1920,height=1080 \
    ! videoconvert ! autovideosink
```

The width and height in the `caps` must match a format the driver accepts, otherwise `S_FMT` fails.

## Read with OpenCV

```python
import cv2

cap = cv2.VideoCapture(0, cv2.CAP_V4L2)
cap.set(cv2.CAP_PROP_FOURCC, cv2.VideoWriter_fourcc(*"NV12"))
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1920)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 1080)

ok, frame = cap.read()
if ok:
    gray = cv2.cvtColor(frame, cv2.COLOR_YUV2BGR_NV12)
    cv2.imwrite("/tmp/frame.jpg", gray)
cap.release()
```

The `VideoCapture` index maps to `/dev/videoN`: `0` is `/dev/video0`. Whether the format change succeeds depends on the backend. Confirm the effective format with `--get-fmt-video` before reading and process the data accordingly.

## Capture with a C program

The minimal mmap flow below omits error handling.

```c
#include <fcntl.h>
#include <linux/videodev2.h>
#include <stdio.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <unistd.h>

#define BUF_CNT 4

int main(void)
{
	int fd = open("/dev/video0", O_RDWR);
	struct v4l2_format fmt = {0};
	struct v4l2_requestbuffers req = {0};
	struct v4l2_buffer buf = {0};
	void *addr[BUF_CNT];
	enum v4l2_buf_type type = V4L2_BUF_TYPE_VIDEO_CAPTURE;

	/* format must be set before streaming starts */
	fmt.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
	fmt.fmt.pix.width = 1920;
	fmt.fmt.pix.height = 1080;
	fmt.fmt.pix.pixelformat = V4L2_PIX_FMT_NV12;
	if (ioctl(fd, VIDIOC_S_FMT, &fmt) < 0)
		return 1;

	/* at least four buffers are required by the driver */
	req.count = BUF_CNT;
	req.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
	req.memory = V4L2_MEMORY_MMAP;
	if (ioctl(fd, VIDIOC_REQBUFS, &req) < 0)
		return 1;

	for (int i = 0; i < BUF_CNT; i++) {
		buf.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
		buf.memory = V4L2_MEMORY_MMAP;
		buf.index = i;
		ioctl(fd, VIDIOC_QUERYBUF, &buf);
		addr[i] = mmap(NULL, buf.length, PROT_READ | PROT_WRITE,
			       MAP_SHARED, fd, buf.m.offset);
		ioctl(fd, VIDIOC_QBUF, &buf);
	}

	ioctl(fd, VIDIOC_STREAMON, &type);

	/* blocking dequeue, process, then requeue */
	ioctl(fd, VIDIOC_DQBUF, &buf);
	printf("frame %u, bytes %u, data %p\n", buf.index, buf.bytesused,
	       addr[buf.index]);
	ioctl(fd, VIDIOC_QBUF, &buf);

	ioctl(fd, VIDIOC_STREAMOFF, &type);
	close(fd);
	return 0;
}
```

Build:

```bash
gcc -o capture capture.c
```

Key points:

- When fewer than 4 buffers are requested the driver raises the count to 4
- `VIDIOC_S_FMT` must be called before `VIDIOC_REQBUFS`; `VIDIOC_STREAMON` returns `EINVAL` when no buffers are allocated
- Changing the format while buffers exist returns `EBUSY`; first set the count to 0 with `REQBUFS`. `STREAMOFF` alone does not free the buffers
- With mmap, the driver handles cache coherency; no userspace operation is required
- Every dequeued buffer must be requeued, otherwise the queue drains and stops producing frames

## Frame number and timestamps

`v4l2_buffer` returned by `VIDIOC_DQBUF` carries:

| Field | Meaning |
| --- | --- |
| `sequence` | Frame number, incremented in output order |
| `timestamp` | Frame timestamp; the clock type is given by the `V4L2_BUF_FLAG_TIMESTAMP_*` flags in `flags`, monotonic clock for capture nodes |
| `bytesused` | Bytes used by this frame |

The timestamp is written at the capture side and is independent of scheduling delay in the capture thread. Use it for multi-channel alignment, not the application-side receive time. On M2M nodes the OUTPUT and CAPTURE queues get their timestamps and sequence numbers written independently by the driver, counting from the same starting point, with no cross-queue copying.

## Reading metadata

Each capture node and each processing node has a metadata node named `vs-videoN-meta`, with the `Metadata Capture` capability.

```bash
# confirm the metadata node and buffer size
v4l2-ctl -d /dev/video1 --get-fmt-meta
```

Reading uses the same mmap queue as capture. The metadata node supports mmap only. Capture works with the capture node alone; to read metadata the metadata node must be streaming together with the capture node, and metadata is paired with capture frames.

The payload is an 8-byte header followed by per-frame timestamp fields: the header contains the magic (`HBTS`), a version and flags; the timestamp fields contain the frame id, monotonic time, realtime, global readout time and trigger time. The field layout varies with the driver version; before parsing, use the buffer size returned by `--get-fmt-meta` and the driver header of the corresponding version.

```c
/* header layout is stable; payload fields depend on driver version */
struct hbts_hdr {
	__u32 magic;
	__u16 version;
	__u8 flags;
	__u8 reserved;
};
```

## Multiple channels

Use a separate file descriptor and buffer queue per channel, and dequeue in separate threads or with `poll`. Buffers are independent per channel; frame rate and latency follow each channel's pipeline.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `VIDIOC_S_FMT` or `VIDIOC_REQBUFS` returns `Invalid argument` | No module connected or sensor driver not loaded; no format available | Load the sensor driver and confirm the pipeline is built |
| `VIDIOC_DQBUF` blocks | No frames from upstream | Check the `media-ctl -p` links, sensor power and clock |
| Image is entirely black | Exposure not converged, lens covered, or sensor not configured | Increase `--stream-skip`, check the module and exposure settings |
| Image is shifted or has colored stripes | Decoded with the wrong stride | Decode with the `Bytes per Line` reported by `--get-fmt-video` |
| Captured file size differs from expectation | Wrong frame count or `Size Image` | File size must equal `Size Image × frames` |
| gstreamer reports `S_FMT failed` | `caps` width/height or format not accepted by the driver | Remove the fixed dimensions from `caps` or use the `--get-fmt-video` values |
| One channel produces no frames | Its links are missing or buffers are held | Verify that channel separately with `media-ctl -p` and a capture test |
