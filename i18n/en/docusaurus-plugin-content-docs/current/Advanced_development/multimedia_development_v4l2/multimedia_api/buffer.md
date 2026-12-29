---
sidebar_position: 5
title: "Buffer Management and Zero-Copy"
description: "Buffer usage in V4L2 mode: mmap, dmabuf export and import, userptr, physical address retrieval and cache coherency"
---

# Buffer Management and Zero-Copy

## Overview

The V4L2 capture queue supports three buffer modes: mmap, dmabuf and userptr. Which modes are available is set by the `mops` parameter at driver load (see [Switching to V4L2 Mode](./mode_switch.md)): `mops=ion` (default) supports mmap, dmabuf export and dmabuf import of hbmem-allocated buffers; `mops=dma` additionally supports importing dmabuf from any source and userptr. This chapter describes how to use the three modes and how to hand capture buffers to other hardware or processes, such as encoders and GPUs, without copying data.

| Mode | Requirement | Buffer source | Typical use |
| --- | --- | --- | --- |
| mmap | default; available with both `ion` and `dma` | allocated by the driver, mapped by the application | regular capture |
| dmabuf | export: available with both `ion` and `dma`; import: limited to hbmem-allocated buffers with `ion`, any source with `dma` | export: driver-allocated mmap buffers exported as dmabuf; import: hbmem-allocated buffers imported into the capture queue | sharing buffers with the encoder, GPU, BPU, display |
| userptr | requires `mops=dma` | allocated by the application | application-managed memory layout |

dmabuf has two directions that differ in who allocates the buffer. Export turns a driver-allocated mmap buffer into a dmabuf descriptor for downstream modules; import hands an hbmem-allocated buffer to the capture queue. The two directions place different requirements on `mops` and are described separately below. Buffer physical address retrieval and cache coherency are not specific to one mode and are covered in their own sections.

## mmap Mode

mmap is the default mode and is available with both `mops=ion` and `mops=dma`. The driver allocates buffers on a `VIDIOC_REQBUFS` request (with the `memory` field set to `V4L2_MEMORY_MMAP`); the application maps each buffer into its own address space with `mmap()`, then queues with `VIDIOC_QBUF` and dequeues frames with `VIDIOC_DQBUF`. `v4l2-ctl --stream-mmap` and the default mode of the `sample_capture` example (`-m 0`) both work this way; see [sample_capture User Guide](../multimedia_sample/sample_v4l2_capture.md) for a reference implementation.

mmap buffers are allocated by the driver, and the application only holds the mapped virtual address. To hand a buffer to an encoder, GPU or other module without copying data, export it as dmabuf from the mmap queue, as described in the next section.

## dmabuf Mode

dmabuf passes capture buffers between modules as file descriptors; downstream modules access the same memory directly and no data is copied. Depending on who allocates the buffer, dmabuf is used in one of two directions: export or import.

### Exporting dmabuf

A dequeued buffer in an mmap queue is exported as a dmabuf file descriptor with `VIDIOC_EXPBUF` and handed to a downstream module in the same or another process without copying. Export works with both `mops=ion` and `mops=dma`. Early `mops=ion` images do not support it; see Troubleshooting for the workaround.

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

### Importing dmabuf

What can be imported depends on `mops`: with `mops=ion` only dmabuf exported by the hobot ION allocator can be imported; hbmem-allocated buffers fall into this category and import directly. Queueing a dmabuf from any other source returns `Invalid argument` and requires `mops=dma`. The application allocates buffers with hbmem and imports them into the capture queue as dmabuf; the `sample_capture -m 1` and `sample_capture_bpu` samples capture this way under the default `mops=ion`. The allocation result carries fd, virtual address, physical address and `share_id` directly, so no export or lookup is needed:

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

### Comparison of the two buffer sources

The two sources differ in how the fd, physical address and `share_id` are obtained. Choose according to what the downstream module needs:

| Source | fd | Physical address | share_id | Use for |
| --- | --- | --- | --- | --- |
| Driver allocation (mmap) + `VIDIOC_EXPBUF` export | via export | private ioctl or `/dev/ion` lookup | none | encoding, GPU, display |
| hbmem allocation + dmabuf import | from allocation | from allocation | from allocation | consumers needing `share_id` (STITCH, GDC mesh); sharing one buffer across modules |

Use export when the downstream module only needs a dmabuf descriptor; the default mmap queue is sufficient. Use hbmem allocation with import when the downstream module needs `share_id`, or when several modules must share one buffer.

## userptr Mode

userptr requires `mops=dma`. The application allocates the memory itself and queues it directly:

```c
buf.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
buf.memory = V4L2_MEMORY_USERPTR;
buf.m.userptr = (unsigned long)my_buffer;   /* page-aligned */
buf.length = my_buffer_size;
ioctl(fd, VIDIOC_QBUF, &buf);
```

The address must be page-aligned and the length at least `sizeimage`. The memory must not be freed before the buffer has been taken back from the queue.

## Buffer physical address

How to obtain the physical address depends on who allocated the buffer:

- hbmem-allocated buffers: `hb_mem_common_buf_t` carries `phys_addr` and `share_id` directly; no lookup is needed
- mmap buffers: the driver provides the private ioctl `VIDIOC_GET_BUF_PHYS`, returning the address of the most recently queued, not-yet-completed buffer:

```c
unsigned int phys = 0;

/* requires at least one queued, not-yet-completed buffer */
ioctl(fd, VIDIOC_GET_BUF_PHYS, &phys);
```

The call requires at least one queued, not-yet-completed buffer; calling on an empty queue returns an invalid value. With `mops=ion` the return is the physical address; with `mops=dma` it is the device DMA address (IOVA) after IOMMU mapping. The address is valid only within the buffer lifetime. A dmabuf exported with `VIDIOC_EXPBUF` can also be imported through `/dev/ion` to look up its physical address.

## Cache coherency

Whether the driver synchronizes the cache automatically depends on whether the buffer passes through the video queue:

- Buffers inside a video queue (mmap, dmabuf and userptr after queueing) are synchronized by the driver on queue and dequeue; no application-side operation is required
- Shared memory that never passes through a video queue (such as the GDC config bin) is not synchronized automatically; flush it explicitly after CPU writes, see [Using GDC Distortion Correction](./gdc.md)

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| `VIDIOC_EXPBUF` fails | Export not supported on early images with `mops=ion` | Check the image version, or fall back to file transfer |
| Downstream module reads stale data | New frame captured but an old dmabuf descriptor is reused | Re-export after each frame, or distinguish by buffer index |
| dmabuf queueing returns `Invalid argument` | A dmabuf from a non-hbmem (non-ION) source was imported with `mops=ion`, or the buffer is smaller than `sizeimage` | hbmem-allocated buffers import directly with `ion`; for other sources switch to `mops=dma` and reload the drivers; check the hbmem allocation size against `sizeimage` |
| No frames ever arrive after streaming starts with mmap capture | `hb_mem_module_open()` was called before opening the capture node (`mops=ion`) | Open the capture node first, then call `hb_mem_module_open()`; for the order see [sample_multi_capture_stitch_display User Guide](../multimedia_sample/sample_v4l2_stitch_drm.md) |
| Garbled image with userptr | Address not page-aligned or memory freed early | Allocate page-aligned; confirm the buffer is back before freeing |
| Address access fault | Empty queue, freed queue, or reused buffer | Queue at least one buffer before calling; use the address only within the lifetime |

## Summary

The buffer mode is decided by two settings: the `mops` parameter at driver load determines which modes are available, and the V4L2 memory type the application specifies when requesting and queueing buffers determines which one is actually used. With `mops=ion`, mmap, dmabuf export and dmabuf import of hbmem buffers are available; `mops=dma` additionally enables importing dmabuf from any source and userptr.

Choose the mode by need:

- Use mmap for regular capture only.
- Use dmabuf to share buffers with the encoder, GPU, BPU or other modules: export from the mmap queue when the downstream module only needs a descriptor, and allocate with hbmem and import when it needs `share_id` or several modules must share one buffer.
- Use userptr when the application must manage the memory layout itself.

Every mode carries its own lifetime constraint:

- A dmabuf descriptor exported from mmap no longer represents valid data once the buffer is requeued, so a new frame requires a new export.
- userptr memory must not be freed until the buffer has been dequeued.
- The address returned by `VIDIOC_GET_BUF_PHYS` is valid only within the buffer lifetime.

The driver synchronizes the cache on queue and dequeue, provided the buffer passes through the video queue. Shared memory that bypasses the queue must be flushed explicitly after CPU writes.
