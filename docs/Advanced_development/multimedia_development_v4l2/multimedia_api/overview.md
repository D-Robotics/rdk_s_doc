---
sidebar_position: 1
title: "概述"
description: "V4L2 接口多媒体开发概述：文档组成、使用方法与整体说明"
---

import DocScope from '@site/src/components/DocScope';

# 概述

V4L2 是相机子系统的标准 Linux 接口。系统默认以 HBN 模式运行；加载 V4L2 驱动后，相机链路通过 `/dev/videoN` 暴露，可直接使用 `v4l2-ctl`、`media-ctl`、`gstreamer`、OpenCV 等标准工具访问与取帧。

## 文档使用方法

### 文档组成

本指南分为两部分：

**多媒体 API 参考**（本部分）说明 V4L2 接口的原理与使用方法：

- 概述：接口定位、环境检查与快速开始（本文）
- 切换到 V4L2 模式：从 HBN 模式切换到 V4L2 模式
- 选择场景与定位设备节点
- 抓帧与集成：格式设置与取帧，覆盖 v4l2-ctl、gstreamer、OpenCV 与 C 程序
- 缓冲区管理与零拷贝：覆盖 dmabuf、hbmem 与 userptr
- 使用 GDC 畸变校正：链路配置与参数下发
- 排障：按驱动、节点、链路、数据四层定位

**多媒体应用开发**介绍示例代码：示例代码介绍与各示例使用说明，其中 FFmpeg 与 GStreamer 硬件编码各有一页。

### 如何使用文档

1. 阅读本文完成环境检查，通过快速开始取到第一帧
2. 按「切换到 V4L2 模式」完成模式切换后，在「选择场景与定位设备节点」选择预置场景或编写 `scene_table`
3. 应用集成按「抓帧与集成」选择取帧方式；需要与编码器、GPU 等共享缓冲时阅读「缓冲区管理与零拷贝」
4. 需要畸变校正时阅读「使用 GDC 畸变校正」
5. 遇到问题时按「排障」的分层方法定位
6. 各链路的完整实现参考「多媒体应用开发」的示例代码

## 整体概述

两套接口覆盖同一组硬件，同一时间只有一套与相机硬件建立绑定。

V4L2 接口覆盖相机接入与图像处理链路：

| 模块 | 作用 |
| --- | --- |
| SerDes | GMSL 加串器与解串器 |
| MIPI | MIPI CSI 接收 |
| CIM | 相机接入，支持在线与离线输出 |
| ISP | 图像信号处理 |
| YNR | 时域与空域降噪 |
| PYM | 图像缩放与金字塔 |
| GDC | 几何畸变校正 |

各模块的硬件框图与规格见 [多媒体系统概述](/Advanced_development/multimedia_development/multimedia_api)；sensor 驱动编写见 [V4L2 Camera 调试总览](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/v4l2)。

不通过本相机 V4L2 设备提供的能力：STITCH 拼接、显示输出。编解码由 VPU 提供，与相机链路分开：设备树 `v4l2m2m` 模式下是 `wave5` 的 V4L2 M2M 设备，供 FFmpeg 与 GStreamer 使用；`mediacodec` 模式下走厂商 MediaCodec 接口。两种模式互斥，切换方法与示例见「多媒体应用开发」的 sample_ffmpeg、sample_gstreamer 与 sample_capture_encode 使用说明。这些功能与 V4L2 模式并存。

## 环境检查

镜像自带 V4L2 驱动与工具，切换前确认：

```bash
# 驱动模块
ls /lib/modules/$(uname -r)/hobot-drivers/camsys/*/*.ko | grep -E "vid_v4l2|v4l2_cim|v4l_mipicsi|hobot_isp_v4l2|pym_v4l_drv|gdc_v4l_drv|hobot_ynr_v4l2"

# 用户态工具
which v4l2-ctl media-ctl
```

七个驱动模块与两个工具都存在时，满足切换条件。

## 快速开始

以下命令完成从默认 HBN 模式到取到第一帧的完整流程，按平台分别给出。示例使用 imx219（MIPI 直连），其他模组替换为对应平台的 sensor 驱动名。

<DocScope versions=">=5.3.0" products="RDK S100">

```bash
# 1. 卸载 HBN 驱动
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipidbg \
         hobot_mipicsi hobot_pym_jplus hobot_gdc hobot_ynr \
         hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    rmmod $m 2>/dev/null
done

# 2. 加载 V4L2 驱动，sensor 在前、vid_v4l2 最后（示例为 imx219，MIPI 直连）
modprobe hobot_sensor
modprobe imx219
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

```bash
# 1. 卸载 HBN 驱动
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipidbg \
         hobot_mipicsi hobot_pym_jplus hobot_gdc hobot_ynr \
         hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    rmmod $m 2>/dev/null
done

# 2. 加载 V4L2 驱动，sensor 在前、vid_v4l2 最后（示例为 imx219，MIPI 直连）
modprobe hobot_sensor
modprobe imx219
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

```bash
# 3. 启动自动曝光服务（RAW sensor 需要）
nohup isp_service > /var/log/isp_service.log 2>&1 &

# 4. 确认节点与链路
ls /dev/video*
media-ctl -p | grep -cE "^[[:space:]]+-> .*\[ENABLED\]"

# 5. 取一帧
v4l2-ctl -d /dev/video0 --list-formats
v4l2-ctl -d /dev/video0 \
    --set-fmt-video=width=1920,height=1080,pixelformat=NV12 \
    --stream-mmap --stream-skip=30 --stream-count=1 \
    --stream-to=/tmp/frame.yuv
```
预期结果：`ls /dev/video*` 列出 `vs-video*` 节点，链路计数大于 0，`--get-fmt-video` 的宽高与 sensor 输出一致，`/tmp/frame.yuv` 大小为 `Size Image × 1`。

每一步的完整说明与判据见后续章节。切换失败、节点缺失、取不到帧时，先查「切换到 V4L2 模式」末尾的常见问题。

新模组接入时，先完成 sensor 驱动与设备树配置，再按本系列文档取帧。
