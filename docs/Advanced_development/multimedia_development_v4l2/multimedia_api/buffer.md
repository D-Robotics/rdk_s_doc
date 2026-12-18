---
sidebar_position: 5
title: "缓冲区管理与零拷贝"
description: "V4L2 采集缓冲区的来源与 mops 分配方式；mmap、dmabuf 导出与导入、userptr 的用法，物理地址获取、缓存一致性与选型建议"
---

# 缓冲区管理与零拷贝

## 概述

采集队列的缓冲区由两个互相独立的设置共同决定：

- 应用侧的 V4L2 内存类型：mmap、dmabuf（分导出与导入两个方向）、userptr，由 `VIDIOC_REQBUFS` 与 `VIDIOC_QBUF` 的 `memory` 字段指定。
- 驱动侧的缓冲区分配方式：模块参数 `mops`，取值 `ion`（默认）或 `dma`，在加载 `vid_v4l2` 之前设置，方法见 [切换到 V4L2 模式](./mode_switch.md) 步骤 3。

两者组合后的可用范围与限制如下，后文各节只讲用法，不再重复。

| 内存类型 | `mops=ion`（默认） | `mops=dma` | 缓冲区来源 |
| --- | --- | --- | --- |
| mmap | 可用 | **S100 当前驱动（5.3.0）不可用**：帧不会写入应用映射的缓冲，见「缓冲区来源与 mops」 | 驱动分配 |
| dmabuf 导出 | 可用。导出的 dmabuf 属于 ION，JPU 等依赖 ION 导入的模块可以导入 | 可用。导出的 dmabuf 属于 videobuf2，JPU 等依赖 ION 导入的模块导入失败 | 驱动分配的 mmap 缓冲区 |
| dmabuf 导入 | 可用，来源不限 | 可用，来源不限 | 应用分配（hbmem 或其它导出方） |
| userptr | 不可用，`VIDIOC_REQBUFS` 返回 `Invalid argument` | 可用 | 应用自行分配 |

`mops` 的两种取值在 dmabuf 导入方向没有差别，差别在导出方向与 userptr。需要 userptr 时才切到 `dma`，切换前先确认下游没有依赖 ION 导入的模块。

## 缓冲区来源与 mops

`mops` 决定驱动从哪里、经哪个分配器为队列取内存，同时决定导出 dmabuf 的归属：

| | `mops=ion` | `mops=dma` |
| --- | --- | --- |
| 分配路径 | `vb2_ion_memops`（`hobot_camsys_adapter.ko`）→ hobot ION → 设备树保留区 `ion-pool` | `vb2_dma_contig_memops`（`videobuf2-dma-contig.ko`）→ DMA API → 系统页分配器，经 SMMU 映射为连续 IOVA |
| 物理布局 | 物理连续 | 不保证物理连续 |
| 容量 | 保留区大小，S100 为 1 GiB、S600 为 2 GiB，用完返回 `ENOMEM` | 系统可用内存 |
| 交给硬件的地址 | 物理地址，驱动按设备做 IOMMU 映射 | 设备 DMA 地址（IOVA） |
| 导出 dmabuf 的归属 | ION | videobuf2 |

导入方向两者相同：驱动对任何来源的 dmabuf 只检查容量不小于 `sizeimage`、映射后 IOVA 连续，通过即可入队。导出方向决定下游能否导入：ION 消费者用 `ion_import_dma_buf()` 导入时校验导出方，`dma` 下导出的 dmabuf 会得到 `can not import dmabuf from another exporter`，表现为编码等链路失败。

> **S100 已知问题（2026-12-18 在 RDK S100 V1P1、内核 6.1.158-DR-5.3.0 上实测）**：`mops=dma` 下用 mmap 方式（驱动分配缓冲）采集，`VIDIOC_DQBUF` 正常返回、帧率正常，但帧数据写到了别处的物理内存，应用映射到的缓冲保持旧内容。原因是 `dma` 下缓冲区经 SMMU 以 IOVA 交付，驱动把这个 IOVA 当作物理地址又做了一次 IOMMU 映射。CIM 直出与经 ISP 的节点都复现。同一条件下 dmabuf 导入（hbmem 分配）正常。需要 `mops=dma` 时只用 dmabuf 导入方式；mmap 方式请保持 `mops=ion`。

## 驱动分配：mmap

mmap 是默认方式，两种 `mops` 下均可使用。驱动按 `VIDIOC_REQBUFS` 请求（`memory` 字段设为 `V4L2_MEMORY_MMAP`）分配缓冲区，应用用 `mmap()` 把每块缓冲区映射到自己的地址空间，再用 `VIDIOC_QBUF` 入队、`VIDIOC_DQBUF` 出队取帧。`v4l2-ctl --stream-mmap` 与示例 `sample_capture` 的默认模式（`-m 0`）均采用这种方式，参考实现见 [sample_capture 使用说明](../multimedia_sample/sample_v4l2_capture.md)。

mmap 缓冲区由驱动分配，应用只持有映射后的虚拟地址。需要把缓冲区交给编码器、GPU 等模块而不拷贝数据时，在 mmap 队列上导出 dmabuf，见下节。

## 零拷贝导出：从 mmap 队列导出 dmabuf

dmabuf 以文件描述符的形式在模块之间传递采集缓冲区，下游模块直接访问同一块内存，数据不拷贝。导出把 mmap 队列中已出队的缓冲区通过 `VIDIOC_EXPBUF` 转为 dmabuf 文件描述符，交给同一进程或其它进程的下游模块使用。两种 `mops` 下均可导出，导出 dmabuf 的归属随 `mops` 不同而不同，见「缓冲区来源与 mops」。

```c
struct v4l2_exportbuffer exp = {0};

exp.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
exp.index = buf.index;      /* the dequeued buffer */
exp.flags = O_CLOEXEC;

if (ioctl(fd, VIDIOC_EXPBUF, &exp) < 0)
	 return 1;
/* exp.fd is the dmabuf descriptor, pass it to the consumer */
```

导出的 dmabuf 描述符可传给支持 dmabuf 输入的模块（编码、GPU 处理等）。缓冲区仍归视频队列所有：归还缓冲区后描述符不再代表有效数据，取到新帧后需要重新导出。早期 `mops=ion` 镜像不支持导出，处理方法见常见问题。

## 零拷贝导入：hbmem 分配后导入

导入的缓冲区由应用分配，两种 `mops` 下都可导入，来源不限：hbmem 分配的缓冲区、其它模块导出的 dmabuf 均可，驱动只检查容量与 IOVA 连续性。用 hbmem 分配的好处是分配结果直接带 fd、虚拟地址、64 位物理地址与 `share_id`，不需要再导出或查询；示例 `sample_capture -m 1` 与 `sample_capture_bpu` 以这种方式采集。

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

`sizeimage` 取 `VIDIOC_G_FMT` 的上报值，缓冲区小于它入队失败。缓冲区由应用分配，生命周期归应用管理。

## 应用自管：userptr

userptr 要求 `mops=dma`，`mops=ion` 下 `VIDIOC_REQBUFS` 指定 `V4L2_MEMORY_USERPTR` 返回 `Invalid argument`。应用自行分配内存并直接入队：

```c
buf.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
buf.memory = V4L2_MEMORY_USERPTR;
buf.m.userptr = (unsigned long)my_buffer;   /* page-aligned */
buf.length = my_buffer_size;
ioctl(fd, VIDIOC_QBUF, &buf);
```

地址按页对齐，长度不小于 `sizeimage`。应用释放该内存前必须确保缓冲区已从队列取回。

## 物理地址获取

物理地址的获取方式取决于缓冲区的分配方：

- hbmem 分配的缓冲区：`hb_mem_common_buf_t` 直接携带 64 位 `phys_addr` 与 `share_id`，不需要查询。
- mmap 缓冲区：驱动提供私有 ioctl `VIDIOC_GET_BUF_PHYS`，返回最近一次入队且尚未完成的缓冲区地址。该 ioctl 的返回值是 32 位；S100 与 S600 上 `mops=ion` 的缓冲区物理地址从 `0x4_0000_0000`（S600 为 `0x40_C0000_0000`）起，大于 4 GiB，返回值被截断，不能直接使用。

```c
unsigned int phys = 0;

/* requires at least one queued, not-yet-completed buffer;
 * only meaningful when the physical address fits in 32 bits */
ioctl(fd, VIDIOC_GET_BUF_PHYS, &phys);
```

需要 64 位物理地址时，把 mmap 队列导出的 dmabuf 经 `/dev/ion` 以 `ION_IOC_IMPORT` 导入，再用 `ION_IOC_CUSTOM(ION_GET_PHY)` 查询。该路径要求 dmabuf 属于 ION，即 `mops=ion`；参考实现见示例公共封装 `common/v4l2_video_capture.c` 的 `ion_get_phys()`。`mops=dma` 下 `VIDIOC_GET_BUF_PHYS` 返回的是设备 DMA 地址（IOVA），不是物理地址。调用前提是队列中至少有一个已入队且未完成的缓冲区，空队列调用返回无效值；地址仅在缓冲区生命周期内有效。

## 缓存一致性

缓冲区是否由驱动自动完成缓存同步，取决于它是否经过视频队列，以及 `mops` 与内存类型的组合：

- 视频队列内的缓冲区，`mops=ion` 下三种内存类型都由驱动在入队与出队时完成缓存同步（`vb2_ion_prepare()` 与 `vb2_ion_finish()`）；`mops=dma` 下 mmap 缓冲区是一致性内存，无需同步，userptr 由驱动在入队与出队时同步。
- `mops=dma` 下导入的 dmabuf 不由视频队列同步：驱动只在 userptr 路径开启入队与出队同步，vb2 核心也不调用 `dma_buf_begin_cpu_access()` 与 `dma_buf_end_cpu_access()`。缓存一致性依赖导出方映射时的同步方向；应用在 CPU 写入后、入队前，以及出队后、CPU 读取前，应对该 dmabuf 调用 `DMA_BUF_IOCTL_SYNC`。
- 不经过视频队列的共享内存（如 GDC 的 config bin）不会被自动同步，CPU 写入后需要显式 flush，见 [使用 GDC 畸变校正](./gdc.md)。

## 选型建议

| 需求 | 做法 | `mops` 要求 |
| --- | --- | --- |
| 只做常规取帧 | mmap | 无 |
| 交给编码器、GPU、显示等模块，下游只需要 dmabuf 描述符 | mmap 队列上 `VIDIOC_EXPBUF` 导出 | 下游依赖 ION 导入（如 JPU）时必须 `ion` |
| 下游需要 `share_id`（STITCH 拼接、GDC mesh），或多个模块共用同一块缓冲 | hbmem 分配后作为 dmabuf 导入 | 无 |
| 自行管理内存布局 | userptr | `dma` |

各方式的生命周期约束：

- mmap 导出的 dmabuf 描述符在缓冲区归还队列后不再代表有效数据，取到新帧后需重新导出。
- userptr 内存必须在缓冲区从队列取回之后才能释放。
- `VIDIOC_GET_BUF_PHYS` 返回的地址只在缓冲区生命周期内有效，且高 32 位在 S100 与 S600 上丢失。
- 缓存同步：`mops=ion` 下由驱动在入队与出队时完成；`mops=dma` 下导入的 dmabuf 需要应用调用 `DMA_BUF_IOCTL_SYNC`；不经过视频队列的共享内存需要在 CPU 写入后显式 flush。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `VIDIOC_EXPBUF` 失败 | `mops=ion` 的早期镜像不支持导出 | 确认镜像版本，或改用文件落盘中转 |
| 下游模块读到旧数据 | 取了新帧但沿用旧的 dmabuf 描述符 | 每次出帧后重新导出，或按 buffer index 区分 |
| `mops=dma` 下编码器等 ION 模块导入采集 dmabuf 失败，dmesg 有 `can not import dmabuf from another exporter` | `dma` 下导出的 dmabuf 属于 videobuf2，ION 消费者拒绝导入 | 切回 `mops=ion`：卸载 `vid_v4l2`，`echo ion > /sys/module/hobot_camsys_adapter/parameters/mops`，再加载 |
| dmabuf 入队失败（`Invalid argument` 或 `Bad address`） | 缓冲区容量小于 `sizeimage`、映射后 IOVA 不连续，或 `VIDIOC_QBUF` 的 `memory` 字段与申请队列时不一致 | 核对分配大小与 `sizeimage`；核对 `memory` 字段 |
| `VIDIOC_REQBUFS` 指定 `V4L2_MEMORY_USERPTR` 返回 `Invalid argument` | 当前为 `mops=ion` | 需要 userptr 时按 [切换到 V4L2 模式](./mode_switch.md) 步骤 3 切到 `dma` |
| 用 `VIDIOC_GET_BUF_PHYS` 得到的物理地址访问异常 | S100 与 S600 上 32 位返回值被截断 | 改用 `/dev/ion` 导入后 `ION_IOC_CUSTOM(ION_GET_PHY)` 取 64 位地址 |
| `mops=dma` 下导入的 dmabuf，CPU 读到上一帧或旧数据 | 该路径不由视频队列做缓存同步 | CPU 读写该 dmabuf 前后调用 `DMA_BUF_IOCTL_SYNC`，或改用 `mops=ion` |
| `mops=dma` 下 mmap 采集，帧率正常但图像是旧帧、固定图案或全黑 | S100 当前驱动把 IOVA 当物理地址二次映射，帧写到了别处（见「缓冲区来源与 mops」） | 改用 `mops=ion`，或在该模式下改用 dmabuf 导入 |
| userptr 画面错乱 | 地址未按页对齐或内存被提前释放 | 按页对齐分配；释放前确认缓冲区已取回 |
| 地址访问异常 | 队列为空、队列已释放或缓冲区已被复用 | 先入队至少一个缓冲区再调用；仅在生命周期内使用该地址 |
