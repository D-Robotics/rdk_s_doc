---
sidebar_position: 5
title: "Buffer Management and Zero-Copy"
description: "Buffer usage in V4L2 mode: mmap, dmabuf export and import, userptr, physical address retrieval and cache coherency"
---

# Buffer Management and Zero-Copy

## Overview

The buffer allocation mode is set by the `mops` parameter (see [Switching to V4L2 Mode](./02_mode_switch.md)): `ion` supports mmap and dmabuf, `dma` adds userptr. This chapter describes how to use the three methods and how to hand capture buffers to other hardware or processes without copying.


The buffer allocation mode is set by the `mops` parameter (see [Switching to V4L2 Mode](./02_mode_switch.md)): `ion` supports mmap and dmabuf, `dma` adds userptr. This chapter describes how to use the three methods and how to hand capture buffers to other hardware or processes without copying.

## Three usage modes

| Mode | Requirement | Buffer source | Typical use |
| --- | --- | --- | --- |
| mmap | default | allocated by the driver, mapped by the application | regular capture |
| dmabuf | import requires `mops=dma` | hbmem allocation imported, or driver allocation exported | sharing with encoder, GPU, BPU |
| userptr | `mops=dma` | allocated by the application | application-managed memory layout |

## Exporting dmabuf

Buffers in an mmap queue are exported as dmabuf file descriptors with `VIDIOC_EXPBUF` and handed to a downstream module in the same or another process without copying.

```c
struct v4l2_exportbuffer exp = {0};

exp.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
exp.index = buf.index;      /* the dequeued buffer */
exp.flags = O_CLOEXEC;

if (ioctl(fd, VIDIOC_EXPBUF, &exp) < 0)
	 return 1;
/* exp.fd is the dmabuf descriptor, pass it to the consumer */
```

The exported descriptor can be passed to modules that accept dmabuf input (encoding, GPU processing). The buffer remains owned by the video queue: after the buffer is requeued the descriptor no longer represents valid data, and a new frame requires a new export.

## Allocating with hbmem and importing as dmabuf

Allocate the buffers centrally with hbmem and import them into the capture queue as dmabuf. The allocation result carries fd, virtual address, physical address and share_id directly — no export or lookup needed:

```c
#include "hb_mem_mgr.h"

int queue_hbmem_buffers(int fd, uint32_t sizeimage, int count)
{
	struct v4l2_requestbuffers req = {0};

	req.count = count;
	req.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
	req.memory = V4L2_MEMORY_DMABUF;
	if (ioctl(fd, VIDIOC_REQBUFS, &req) < 0)
		return -1;

	hb_mem_module_open();
	for (int i = 0; i < (int)req.count; i++) {
		hb_mem_common_buf_t hb = {0};
		struct v4l2_buffer b = {0};
		int64_t flags = HB_MEM_USAGE_CPU_READ_OFTEN |
				HB_MEM_USAGE_CPU_WRITE_OFTEN |
				HB_MEM_USAGE_PRIV_HEAP_DMA;

		if (hb_mem_alloc_com_buf(sizeimage, flags, &hb) < 0)
			return -1;
		/* hb.fd / hb.virt_addr / hb.phys_addr / hb.share_id are ready to use */

		b.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
		b.memory = V4L2_MEMORY_DMABUF;
		b.index = i;
		if (ioctl(fd, VIDIOC_QUERYBUF, &b) < 0)
			return -1;
		b.m.fd = hb.fd;
		if (ioctl(fd, VIDIOC_QBUF, &b) < 0)
			return -1;
	}
	return 0;
}
```

`sizeimage` comes from the `VIDIOC_G_FMT` report. The buffers are allocated by the application, and their lifetime is managed by the application.

### Two buffer sources

| Source | fd | Physical address | share_id | Use for |
| --- | --- | --- | --- | --- |
| Driver allocation (mmap) + `EXPBUF` export | via export | private ioctl or `/dev/ion` lookup | none | encoding, GPU, display |
| hbmem allocation + dmabuf import | from allocation | from allocation | from allocation | consumers needing `share_id` (STITCH, GDC mesh); sharing one buffer across modules |

## Using userptr

With `mops=dma` the application allocates the memory itself and queues it directly:

```c
buf.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
buf.memory = V4L2_MEMORY_USERPTR;
buf.m.userptr = (unsigned long)my_buffer;   /* page-aligned */
buf.length = my_buffer_size;
ioctl(fd, VIDIOC_QBUF, &buf);
```

The address must be page-aligned and the length at least `Size Image`. The memory must not be freed before the buffer has been taken back from the queue.

## Getting the buffer physical address

How to obtain the physical address depends on the buffer source:

- hbmem-allocated buffers: `hb_mem_common_buf_t` carries `phys_addr` and `share_id` directly; no lookup is needed
- mmap buffers: the driver provides the private ioctl `VIDIOC_GET_BUF_PHYS`, returning the address of the most recently queued, not-yet-completed buffer:

```c
unsigned int phys = 0;

/* requires at least one queued, not-yet-completed buffer */
ioctl(fd, VIDIOC_GET_BUF_PHYS, &phys);
```

The call requires at least one queued, not-yet-completed buffer; calling on an empty queue returns an invalid value. With `mops=ion` the return is the physical address; with `mops=dma` it is the device DMA address (IOVA) after IOMMU mapping. The address is valid only within the buffer lifetime. A dmabuf exported with `EXPBUF` can also be imported through `/dev/ion` to look up its physical address.

## Cache coherency

- Buffers inside a video queue (mmap, dmabuf and userptr after queueing) are synchronized by the driver on queue and dequeue; no application-side operation is required
- Shared memory that never passes through a video queue (such as the GDC config bin) is not synchronized automatically; flush it explicitly after CPU writes, see [Using GDC Distortion Correction](./06_gdc.md)

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `VIDIOC_EXPBUF` fails | Export not supported on early images with `mops=ion` | Check the image version, or fall back to file transfer |
| dmabuf queueing returns `Invalid argument` | `mops` is `ion`, or the buffer is smaller than `Size Image` | Switch `mops=dma` and reload the drivers; check the hbmem size against `sizeimage` |
| Garbled image with userptr | Address not page-aligned or memory freed early | Allocate page-aligned; confirm the buffer is back before freeing |
| Downstream module reads stale data | New frame captured but an old dmabuf descriptor is reused | Re-export after each frame, or distinguish by buffer index |
| Address access fault | Empty queue, freed queue, or reused buffer | Queue at least one buffer before calling; use the address only within the lifetime |
