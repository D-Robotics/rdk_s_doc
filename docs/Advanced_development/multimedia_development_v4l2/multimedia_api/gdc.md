---
sidebar_position: 6
title: "使用 GDC 畸变校正"
description: "V4L2 模式下使用 GDC：在线校正链路、M2M 离线处理、校正参数下发与 config bin 准备"
---

import DocScope from '@site/src/components/DocScope';

# 使用 GDC 畸变校正
## 概述

GDC 的使用分两部分：把 GDC 放进链路（在线校正或 M2M 离线处理），以及对 GDC 所在节点下发校正参数。校正参数由一份 config bin 和输入输出几何信息组成，通过 `VIDIOC_S_EXT_CTRLS` 下发。GDC 模块的原理与规格见 [GDC 概述](/Advanced_development/multimedia_development/multimedia_api/gdc/gdc_overview)。

## 两种用法

| 用法 | 链路形态 | 适用 |
| --- | --- | --- |
| 在线校正 | `cim → gdc → video`，GDC 在采集链路中，逐帧自动校正 | 相机图像实时去畸变 |
| M2M 离线处理 | `gdc → video-m2m`，OUTPUT 队列送入图像，CAPTURE 队列取结果 | 已落盘图像的离线校正 |

在线校正用自定义 `scene_table` 建链；离线处理使用预置场景 13（独立 GDC M2M）或 14（带 CIM、ISP 采集前置）。

GDC 实例与建链入口按平台区分：

<DocScope versions=">=5.3.0" products="RDK S100">

S100 有一颗 GDC（`gdc0`）。

```bash
# 在线：CIM 直出后接 GDC
modprobe vid_v4l2 scene_table="{cim4-1,1,gdc0-0,0,1}{gdc0-0,0,video,0,1}"

# 离线：独立 GDC M2M
modprobe vid_v4l2 scene=13
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

S600 有两颗 GDC（`gdc0`、`gdc1`）。

```bash
# 在线：CIM 直出后接 GDC
modprobe vid_v4l2 scene_table="{cim4-0,1,gdc0-0,0,1}{gdc0-0,0,video,0,1}"

# 离线：独立 GDC M2M
modprobe vid_v4l2 scene=13
```

</DocScope>

实体存在性以 [平台硬件资源](./scene_and_nodes.md#平台硬件资源) 与 `media-ctl -p` 输出为准。

## 准备 config bin

校正参数由 GDC 工具按镜头标定结果生成，内容与输入分辨率一一对应。工具的使用见 [GDC 工具](/Advanced_development/multimedia_development/multimedia_api/gdc/gdc_tool)，生成物为一份 `.bin` 文件。

bin 与分辨率的对应关系在建链后必须核对：`config bin 的生成分辨率` 要与 GDC 输入图像的宽高一致，分辨率不匹配时校正结果错误。

## 下发校正参数

### 参数结构

参数通过扩展控制 `V4L2_CID_DR_GDC_ATTR` 下发，payload 为 `gdc_settings_t`（定义在 `hb_gdc_cfg.h`，随多媒体头文件发布）：

| 字段 | 含义 |
| --- | --- |
| `config_addr`、`config_size` | config bin 所在缓冲区的虚拟地址与字节数，均不可为 0 |
| `input_width`、`input_height`、`input_stride` | 输入图像几何；stride 单位为像素 |
| `output_width`、`output_height`、`output_stride` | 输出图像几何 |
| `div_width`、`div_height`、`total_planes`、`sequential_mode` | UV 尺寸划分与平面数；NV12 填 `total_planes = 2`，`div` 填 0 |
| `binary_ion_id`、`binary_offset` | config bin 缓冲区的共享内存标识与偏移（不设置时偏移为 0），驱动以此定位 bin 的物理地址 |
| `magicNumber` | 固定填 `0x12345678` |

stride 填写节点的实际上报值：在线校正时输入 stride 取上游写入的行宽、输出 stride 取采集节点的 `Bytes per Line`；M2M 时分别对应 OUTPUT、CAPTURE 队列格式的行宽。自行推算 stride 是校正结果错位的常见原因。

### 分配与填充 config bin

```c
#include "hb_mem_mgr.h"
#include "hb_gdc_cfg.h"

int gdc_load_bin(const char *path, hb_mem_common_buf_t *buf)
{
	int64_t flags = HB_MEM_USAGE_CPU_READ_OFTEN |
			HB_MEM_USAGE_CPU_WRITE_OFTEN |
			HB_MEM_USAGE_PRIV_HEAP_DMA;
	struct stat st;
	FILE *f = fopen(path, "r");

	if (!f || fstat(fileno(f), &st) < 0)
		return -1;
	if (hb_mem_alloc_com_buf(st.st_size, flags, buf) < 0)
		return -1;
	if (fread(buf->virt_addr, 1, st.st_size, f) != st.st_size)
		return -1;
	fclose(f);

	/* the bin buffer is not part of a vb2 queue; flush it for the device */
	hb_mem_flush_buf_with_vaddr((uint64_t)buf->virt_addr, st.st_size);

	/* buf->phys_addr and buf->share_id feed gdc_settings_t directly */
	return 0;
}
```

用完后用 `hb_mem_free_buf_with_vaddr` 释放。

### 下发与开流顺序

以在线校正的采集节点为例，顺序为：设置格式 → 下发参数 → 申请缓冲区 → 开流。

```c
#include <linux/v4l2-ctrls.h>

int gdc_set_attr(int fd, hb_mem_common_buf_t *bin,
		 uint32_t in_w, uint32_t in_h, uint32_t in_stride,
		 uint32_t out_w, uint32_t out_h, uint32_t out_stride)
{
	struct v4l2_ext_control ctrl = {0};
	struct v4l2_ext_controls ctrls = {0};
	gdc_settings_t cfg = {0};

	cfg.gdc_config.config_addr = bin->phys_addr;   /* binary_offset defaults to 0 */
	cfg.gdc_config.config_size = bin->size;
	cfg.gdc_config.input_width = in_w;
	cfg.gdc_config.input_height = in_h;
	cfg.gdc_config.input_stride = in_stride;
	cfg.gdc_config.output_width = out_w;
	cfg.gdc_config.output_height = out_h;
	cfg.gdc_config.output_stride = out_stride;
	cfg.gdc_config.total_planes = 2;
	cfg.binary_ion_id = bin->share_id;
	cfg.binary_offset = bin->offset;
	cfg.magicNumber = 0x12345678;

	ctrl.id = V4L2_CID_DR_GDC_ATTR;   /* 0x009811a4 */
	ctrl.ptr = &cfg;
	ctrl.size = sizeof(cfg);
	ctrls.controls = &ctrl;
	ctrls.count = 1;

	return ioctl(fd, VIDIOC_S_EXT_CTRLS, &ctrls);
}
```

`VIDIOC_S_FMT` 与下发的宽高不一致时，驱动按下发值重设 GDC 格式；输入输出队列格式的行宽仍以 `VIDIOC_G_FMT` 上报为准。

## 用镜头畸变表生成 config bin

镜头厂给出的「畸变表」通常是设计数据：视场角 θ → 实际像高（mm）与参考像高（mm），参考像高 = f·tanθ。把它转成 GDC 的 custom 采样点网格，即可得到把这颗镜头校正回透视相机的 config bin：

1. 像元尺寸（µm）从 sensor 数据手册取，把 mm 换成像素。
2. 对每个输出像素：半径 r_out（mm）→ 由参考像高曲线反解视场角 θ → 实际像高曲线给出源半径 r_src → 写成 `Y:X` 源坐标。
3. 用 `sample_gdc/2-generate_bin/generate_bin` 由网格生成 `.bin`，命名 `res/gdc/<sensor>_<W>x<H>.bin`。

`multimedia_samples_v4l2/res/gdc/` 下提供了三颗镜头的 bin 与生成脚本（`tools/make_custom_config.py`、原始畸变表）。`sample_capture_gdc_display` 按 `/dev/videoN` 的 media 拓扑识别 sensor、按节点帧尺寸拼出文件名并下发，不需要命令行指定 mesh。

<DocScope versions=">=5.3.0" products="RDK S100">

RDK S100 实测（sc233hgs / isx031 / og05d1s 分别接 mipi4 link0 / link1 / link2，T2 gdc 场景，`sample_capture_gdc_display --save` 保存的 NV12 帧）：

| sensor | 分辨率 | 帧率 | 校正后 | 校正前 |
| --- | --- | --- | --- | --- |
| sc233hgs | 1920x1080 | 30 fps | ![sc233hgs 校正后](/img/gdc/sc233hgs_1920x1080_gdc.png) | ![sc233hgs 校正前](/img/gdc/sc233hgs_1920x1080_raw.png) |
| isx031 | 1920x1536 | 30 fps | ![isx031 校正后](/img/gdc/isx031_1920x1536_gdc.png) | 本轮模组输出全黑，见下文说明 |
| og05d1s | 2592x1944 | 27 fps | ![og05d1s 校正后](/img/gdc/og05d1s_2592x1944_gdc.png) | ![og05d1s 校正前](/img/gdc/og05d1s_2592x1944_raw.png) |

校正效果以 sc233hgs 为例（左：校正前；右：校正后）：

![sc233hgs 校正前后对比](/img/gdc/sc233hgs_gdc_compare.png)

校正前画面中部与边缘的像素密度差异明显（桶形畸变把边缘内容压缩），校正后中心行几乎不动（位移 −1 px），顶部/底部行带被拉开（局部细节 ×1.39，角点位移 24–60 px），直线物体在边缘处恢复为直线。isx031 本轮采集到的帧为全黑（Y=16/UV=128，不经 GDC 直出同样全黑，CIM/MIPI 无错误计数），属于模组侧无图像，校正链路本身在该节点上工作正常（帧率 30 fps、文件正常落盘）。

</DocScope>

## M2M 离线处理流程

`video-m2m` 节点有 OUTPUT 与 CAPTURE 两个队列：

1. 对 OUTPUT 队列 `VIDIOC_S_FMT`（输入图像格式）
2. 对 CAPTURE 队列 `VIDIOC_S_FMT`（输出图像格式）
3. 下发 `V4L2_CID_DR_GDC_ATTR`（同一 ioctl，节点为 M2M 节点）
4. 两个队列分别 `VIDIOC_REQBUFS`、`VIDIOC_QBUF`
5. `VIDIOC_STREAMON` 两个队列
6. OUTPUT 队列 `VIDIOC_DQBUF` 取回已消费的输入缓冲，CAPTURE 队列 `VIDIOC_DQBUF` 取校正结果

OUTPUT 与 CAPTURE 队列的缓冲区在完成时由驱动各自写入时间戳与序号，两队列计数独立、起点相同，相互之间不复制。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 在线采集节点下发参数返回 `Invalid argument` | 场景表没有让采集节点的直接上游是 GDC 实体：视频节点只把扩展控制转发给直接相连的上游子设备 | 链路以 `gdc` 实体接到 `video` 收尾（如 `{cim4-1,1,gdc0-0,0,1}{gdc0-0,0,video,0,1}`），带 GDC 的内置链路表与 mesh 自动选择见 [sample_capture_gdc_display 使用说明](../multimedia_sample/sample_v4l2_gdc_bpu_drm.md) |
| 下发参数返回 `Invalid argument` | `config_addr` 或 `config_size` 为 0 | 确认 bin 缓冲区已分配并填充 |
| 校正结果整体错位或边缘彩色条纹 | 输入或输出 stride 与实际链路不符 | 从 `VIDIOC_G_FMT` 读取行宽并重新下发 |
| 输出图像几何与预期不符 | 下发宽高与队列格式不一致 | 以下发宽高为准重设格式，或修改下发值与格式一致 |
| 校正结果畸变方向不对 | config bin 与实际镜头或分辨率不匹配 | 用匹配的标定参数重新生成 bin |
| M2M 处理无输出 | 只开了一个队列 | OUTPUT 与 CAPTURE 队列都需要 STREAMON |
