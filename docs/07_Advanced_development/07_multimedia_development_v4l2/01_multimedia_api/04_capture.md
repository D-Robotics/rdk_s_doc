---
sidebar_position: 4
title: "抓帧与集成"
description: "V4L2 模式下确认与设置格式、使用 v4l2-ctl、gstreamer、OpenCV 与 C 程序取帧，以及元数据读取与多路并行"
---

# 抓帧与集成
## 概述

本章说明采集节点的格式确认与设置，以及 v4l2-ctl、gstreamer、OpenCV、C 程序四条取帧路径，并覆盖元数据读取与多路并行。取帧的前提见下节。

## 前置条件

以下条件全部满足后才能取到帧：

- 系统已切换到 V4L2 模式并加载了场景（见 [切换到 V4L2 模式](./02_mode_switch.md)）
- 相机模组已接入，对应的 sensor 驱动已加载
- `media-ctl -p` 中采集节点存在指向它的 `[ENABLED]` 链路

缺少 sensor 输入时，节点仍然存在，但格式无法建立，取帧会失败。

## 确认与设置格式

### 格式来源

采集节点的格式由链路末端模块决定：

| 链路末端 | 可用格式 |
| --- | --- |
| CIM 直出 | RAW8、RAW10、RAW12（含 packed）、Y8I、NV12、NV16、YUV422、Z16 |
| ISP | NV12 |
| YNR | NV12 |
| PYM | NV12 |
| GDC | NV12 |

### 查询

```bash
v4l2-ctl -d /dev/video0 --list-formats
v4l2-ctl -d /dev/video0 --get-fmt-video
```

`--get-fmt-video` 返回的 `Bytes per Line` 与 `Size Image` 是驱动按当前格式计算的结果，缓冲区按该值分配。

### 设置

```bash
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12
```

设置后必须重新读取实际生效的格式，驱动可能对宽高或对齐做调整：

```bash
v4l2-ctl -d /dev/video0 --get-fmt-video
```

约束：

- 每个节点只有一个 plane，NV12 的 Y、UV 位于同一块连续缓冲区
- NV12 的宽、高必须为偶数
- 行宽按 32 字节对齐，`Bytes per Line` 以 `--get-fmt-video` 上报值为准，不自行推算
- NV12 的 `Size Image = Bytes per Line × height × 3 / 2`

示例：宽度 1920 时行宽为 1920，1080 行的 NV12 缓冲区大小为 3110400 字节。

### packed RAW

CIM 直出 RAW10、RAW12 时，`--list-formats` 会同时列出两种写法：16 位容器（fourcc `BG10`、`BG12`）与 packed（fourcc `pBAA`、`pBCC` 等，按 Bayer 排列对应不同前缀）。两者的区别：

| 写法 | 每像素占用 | 行宽计算 |
| --- | --- | --- |
| 容器 `BG10` / `BG12` | 2 字节 | `ALIGN(width × 2, 32)` |
| packed `pBAA`（RAW10） | 1.25 字节 | `ALIGN(width × 10 / 8, 32)`，宽度按 4 像素对齐 |
| packed `pBCC`（RAW12） | 1.5 字节 | `ALIGN(width × 12 / 8, 32)`，宽度按 2 像素对齐 |

同样 1920 x 1080 的输入：`BG12` 缓冲区为 4147200 字节，`pBCC` 为 3110400 字节，packed 省约 25% 带宽与内存。链路下游接 ISP 时驱动自动选择 packed。

packed 数据按小端位流排列，与 MIPI 的 RAW 排列不同；ffmpeg 不直接支持 packed 10/12 位输入，离线解码需自行按位展开。容器与 packed 之间切换时，若同一次打开中已设定另一种 packing，`S_FMT` 返回 `EBUSY`，重新打开节点后再设置。

## 用 v4l2-ctl 抓帧

```bash
v4l2-ctl -d /dev/video0 \
    --set-fmt-video=width=1920,height=1080,pixelformat=NV12 \
    --stream-mmap --stream-skip=30 --stream-count=10 \
    --stream-to=/tmp/frame.yuv
```

- `--stream-skip` 在开始计数前丢弃指定帧数，用于等待自动曝光与白平衡收敛。不预热时首帧可能偏暗或偏色
- `--stream-count` 指定抓取帧数
- `--stream-to` 输出为连续原始数据，文件大小等于 `Size Image × 帧数`

将原始数据转为图片：

```bash
ffmpeg -f rawvideo -pix_fmt nv12 -s 1920x1080 -i /tmp/frame.yuv -frames:v 1 /tmp/frame.jpg
```

## 用 gstreamer 抓帧与预览

抓帧：

```bash
gst-launch-1.0 -e v4l2src device=/dev/video0 num-buffers=10 \
    ! video/x-raw,format=NV12,width=1920,height=1080,framerate=30/1 \
    ! filesink location=/tmp/frame.yuv
```

预览：

```bash
gst-launch-1.0 v4l2src device=/dev/video0 \
    ! video/x-raw,format=NV12,width=1920,height=1080 \
    ! videoconvert ! autovideosink
```

`caps` 中的宽高必须与驱动接受的格式一致，否则 `S_FMT` 失败。

## 用 OpenCV 读取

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

`VideoCapture` 的索引与 `/dev/videoN` 对应，`0` 表示 `/dev/video0`。`VideoCapture` 修改格式是否成功取决于后端实现。读取前用 `--get-fmt-video` 确认实际生效的格式，并按该格式处理数据。

## 用 C 程序取帧

以下为 mmap 方式的最小流程，省略错误处理。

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

编译：

```bash
gcc -o capture capture.c
```

要点：

- 缓冲区数量不足 4 时，驱动自动提升到 4
- `VIDIOC_S_FMT` 必须在 `VIDIOC_REQBUFS` 之前调用；没有分配缓冲区时 `VIDIOC_STREAMON` 返回 `EINVAL`
- 已有缓冲区时修改格式返回 `EBUSY`；必须先 `REQBUFS` 将数量置 0，仅 `STREAMOFF` 不释放缓冲区，仍会返回 `EBUSY`
- mmap 方式下缓冲区由驱动完成缓存同步，用户态不需额外操作
- 每帧取走后必须归还，否则队列耗尽后不再出帧

## 帧号与时间戳

`VIDIOC_DQBUF` 返回的 `v4l2_buffer` 携带帧信息：

| 字段 | 含义 |
| --- | --- |
| `sequence` | 帧号，按出帧顺序递增 |
| `timestamp` | 帧时间戳，时钟类型由 `flags` 的 `V4L2_BUF_FLAG_TIMESTAMP_*` 指明；采集节点为单调时钟 |
| `bytesused` | 本帧数据字节数 |

时间戳在采集端写入，与取帧线程的调度延迟无关。多路对齐时使用该时间戳，不使用应用侧收帧时刻。M2M 节点的 OUTPUT 与 CAPTURE 队列由驱动各自打时间戳与序号，计数独立、起点相同，不跨队列复制。

## 读取元数据

每个采集节点和处理节点各有一个元数据节点，名字为 `vs-videoN-meta`，能力为 `Metadata Capture`。

```bash
# 确认元数据节点与缓冲区大小
v4l2-ctl -d /dev/video1 --get-fmt-meta
```

读取方式与采集节点相同，使用 mmap 队列。元数据节点只支持 mmap。只开采集节点可以正常出帧；读取元数据时，元数据节点需与采集节点同时处于流状态，元数据按帧与采集节点配对。

元数据内容为 8 字节头加逐帧时间戳字段：头包含 magic（`HBTS`）、版本号与标志位；时间戳字段包含帧号、单调时钟时间、实时时间、全局时域读出时刻与触发时刻。字段布局随驱动版本变化，解析前以 `--get-fmt-meta` 返回的缓冲区大小和对应版本的驱动头文件为准。

```c
/* header layout is stable; payload fields depend on driver version */
struct hbts_hdr {
	__u32 magic;
	__u16 version;
	__u8 flags;
	__u8 reserved;
};
```

## 多路并行

每一路使用独立的文件描述符与缓冲区队列，在独立线程或 `poll` 中取帧。多路同时开流时各路缓冲区互不影响，帧率与延迟由各自链路决定。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `VIDIOC_S_FMT` 或 `VIDIOC_REQBUFS` 返回 `Invalid argument` | 未接入模组或 sensor 驱动未加载，链路没有可用格式 | 加载对应 sensor 驱动并确认链路已建立 |
| `VIDIOC_DQBUF` 长时间阻塞 | 上游没有出帧 | 检查 `media-ctl -p` 链路、sensor 供电与时钟 |
| 图像全黑 | 曝光未收敛、镜头遮挡或 sensor 未配置 | 增大 `--stream-skip`，检查模组与曝光参数 |
| 图像错位或出现彩色条纹 | 按错误的行宽解码 | 用 `--get-fmt-video` 上报的 `Bytes per Line` 解码 |
| 抓取文件大小与预期不符 | 帧数或 `Size Image` 计算错误 | 文件大小应为 `Size Image × 帧数` |
| gstreamer 报 `S_FMT failed` | `caps` 中的宽高或格式与驱动不符 | 去掉 `caps` 中的宽高限制，或按 `--get-fmt-video` 结果填写 |
| 多路中某一路无帧 | 该路链路未建立或缓冲区被占用 | 单独对该路 `media-ctl -p` 与抓帧验证 |
