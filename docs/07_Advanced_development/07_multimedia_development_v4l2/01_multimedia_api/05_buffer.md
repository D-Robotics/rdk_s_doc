---
sidebar_position: 5
title: "缓冲区管理与零拷贝"
description: "V4L2 模式下的缓冲区使用方式：mmap、dmabuf 导出与导入、userptr、物理地址获取与缓存一致性"
---

# 缓冲区管理与零拷贝
## 概述

缓冲区的分配方式由 `mops` 参数决定（见 [切换到 V4L2 模式](./02_mode_switch.md)）：`ion` 支持 mmap 与 dmabuf，`dma` 额外支持 userptr。本章说明三种方式的使用方法，以及把采集缓冲区交给其它硬件或进程时避免拷贝的做法。

## 三种使用方式

| 方式 | 前提 | 缓冲区来源 | 典型用途 |
| --- | --- | --- | --- |
| mmap | 默认 | 驱动分配，应用映射 | 常规取帧 |
| dmabuf | 导入需 `mops=dma` | hbmem 分配后导入，或驱动分配后导出 | 与编码器、GPU、BPU 等共享缓冲 |
| userptr | `mops=dma` | 应用自行分配 | 应用管理内存布局 |

## 导出 dmabuf

mmap 队列中的缓冲区通过 `VIDIOC_EXPBUF` 导出为 dmabuf 文件描述符，交给同一进程或其它进程的下游模块使用，数据不拷贝。

```c
struct v4l2_exportbuffer exp = {0};

exp.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
exp.index = buf.index;      /* the dequeued buffer */
exp.flags = O_CLOEXEC;

if (ioctl(fd, VIDIOC_EXPBUF, &exp) < 0)
	 return 1;
/* exp.fd is the dmabuf descriptor, pass it to the consumer */
```

导出的 dmabuf 描述符可传给支持 dmabuf 输入的模块（编码、GPU 处理等）。缓冲区仍归视频队列所有：归还缓冲区后描述符不再代表有效数据，取到新帧后需要重新导出。

## 用 hbmem 分配并经 dmabuf 导入

统一由 hbmem 分配缓冲区，再作为 dmabuf 导入采集队列。缓冲区从分配结果直接获得 fd、虚拟地址、物理地址与 share_id，不需要导出或查询：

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

`sizeimage` 取 `VIDIOC_G_FMT` 的上报值。缓冲区由应用分配，生命周期归应用管理。

### 两种缓冲来源

| 来源 | fd | 物理地址 | share_id | 适用 |
| --- | --- | --- | --- | --- |
| 驱动分配（mmap）+ `EXPBUF` 导出 | 导出获得 | 私有 ioctl 或 `/dev/ion` 查询 | 无 | 编码、GPU、显示 |
| hbmem 分配 + dmabuf 导入 | 分配即得 | 分配即得 | 分配即得 | 需要 `share_id` 的消费方（STITCH 拼接、GDC mesh）；多模块共享同一缓冲 |

## 使用 userptr

`mops=dma` 时应用自行分配内存并直接入队：

```c
buf.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
buf.memory = V4L2_MEMORY_USERPTR;
buf.m.userptr = (unsigned long)my_buffer;   /* page-aligned */
buf.length = my_buffer_size;
ioctl(fd, VIDIOC_QBUF, &buf);
```

地址按页对齐，长度不小于 `Size Image`。应用释放该内存前必须确保缓冲区已从队列取回。

## 获取缓冲区物理地址

物理地址的获取方式取决于缓冲来源：

- hbmem 分配的缓冲区：`hb_mem_common_buf_t` 直接携带 `phys_addr` 与 `share_id`，无需查询
- mmap 缓冲区：驱动提供私有 ioctl `VIDIOC_GET_BUF_PHYS`，返回最近一次入队且尚未完成的缓冲区地址：

```c
unsigned int phys = 0;

/* requires at least one queued, not-yet-completed buffer */
ioctl(fd, VIDIOC_GET_BUF_PHYS, &phys);
```

调用前提是队列中至少有一个已入队且未完成的缓冲区，空队列调用返回无效值。`mops=ion` 时返回物理地址，`mops=dma` 时返回经 IOMMU 映射的设备 DMA 地址（IOVA）。地址仅在缓冲区生命周期内有效。经 `EXPBUF` 导出的 dmabuf 也可通过 `/dev/ion` 导入后查询物理地址。

## 缓存一致性

- 视频队列内的缓冲区（mmap、dmabuf、userptr 入队后）由驱动在入队与出队时完成缓存同步，应用不需额外操作
- 不经过视频队列的共享内存（如 GDC 的 config bin）不会被自动同步，CPU 写入后需要显式 flush，见 [使用 GDC 畸变校正](./06_gdc.md)

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `VIDIOC_EXPBUF` 失败 | `mops=ion` 的早期镜像不支持导出 | 确认镜像版本，或改用文件落盘中转 |
| dmabuf 入队返回 `Invalid argument` | `mops` 为 `ion`，或缓冲区容量小于 `Size Image` | 切换 `mops=dma` 后重载驱动；核对 hbmem 分配大小与 `sizeimage` |
| userptr 画面错乱 | 地址未按页对齐或内存被提前释放 | 按页对齐分配；释放前确认缓冲区已取回 |
| 下游模块读到旧数据 | 取了新帧但沿用旧的 dmabuf 描述符 | 每次出帧后重新导出，或按 buffer index 区分 |
| 地址访问异常 | 队列为空、队列已释放或缓冲区已被复用 | 先入队至少一个缓冲区再调用；仅在生命周期内使用该地址 |
