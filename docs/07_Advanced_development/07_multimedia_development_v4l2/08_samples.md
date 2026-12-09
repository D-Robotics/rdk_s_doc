---
sidebar_position: 8
title: "示例代码"
description: "V4L2 示例代码：目录结构、编译与各示例的运行方法、参数说明"
---

import DocScope from '@site/src/components/DocScope';

# 示例代码

本章介绍 V4L2 接口的示例代码，覆盖抓帧、元数据读取、编码、显示、BPU 推理与多路拼接等典型链路。示例共用一份采集封装，演示了驱动分配与 hbmem 分配两种缓冲方式在零拷贝链路中的用法。参考示例实现可快速完成功能评测，并在此基础上开发适合自身需求的应用。

## 示例源码目录结构

所有示例随镜像安装在开发板的 `/app/multimedia_samples/multimedia_v4l2` 目录下，按照功能和场景命名：

```text
.
├── common              # 公共采集封装 v4l2_video_capture.c，供各示例引用
├── Makefile.in         # 编译参数配置
├── sample_codec_mode   # 切换 VPU 的 v4l2m2m 与 mediacodec 设备树模式
├── sample_ffmpeg       # ffmpeg 采集与硬编解码验证脚本
├── sample_gstreamer    # gstreamer 采集与硬编码验证脚本
├── sample_v4l2_bpu     # 采集接 BPU 推理（YOLOv5x），含 GDC mesh 配置
├── sample_v4l2_capture # 最小抓帧示例
├── sample_v4l2_drm     # 多路采集接 DRM 显示
├── sample_v4l2_encode  # 采集接 VPU 编码
├── sample_v4l2_gdc_bpu_drm # GDC 校正、BPU 推理、DRM 显示全链路
├── sample_v4l2_meta_ts # 元数据节点读取与时间戳解析
└── sample_v4l2_stitch_drm # 多路采集经 HBN STITCH 拼接后显示
```

## 示例使用指南

示例源码随镜像部署在板端，进入对应目录编译后运行，以 `sample_v4l2_capture` 为例：

```text
# 1. 进入源码目录
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_capture

# 2. 编译程序
make

# 3. 运行程序
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30
```

`sample_ffmpeg` 与 `sample_gstreamer` 为 shell 脚本，无需编译，直接 `sh` 运行。

多数示例支持 `--hbmem` 参数切换缓冲分配方式：默认为驱动分配（mmap）模式，`--hbmem` 改用 hbmem 分配并经 dmabuf 导入，两种方式的差异见[缓冲区管理与零拷贝](./05_buffer.md)。

## v4l2_capture 使用说明

### 功能概述

最小抓帧示例，从采集节点取 NV12 帧并保存。默认使用驱动分配（mmap）缓冲；`--hbmem` 切换为 hbmem 分配并经 dmabuf 导入，缓冲区额外携带 `share_id`。

### 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_capture
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30 --hbmem
```

#### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `-w` / `-h` | 宽、高，默认 1920 x 1080 |
| `--buffers` | 缓冲区数量，默认 6 |
| `--frames` | 抓取帧数 |
| `--seconds` | 运行秒数，与 `--frames` 二选一 |
| `--save` | 保存文件路径 |
| `--save-skip` | 保存前丢弃的帧数，等待曝光收敛 |
| `--hbmem` | 使用 hbmem 分配缓冲 |

## v4l2_meta_ts 使用说明

### 功能概述

读取采集节点配对的元数据节点（`vs-videoN-meta`），逐帧输出 HBTS 记录中的帧号、相机编号与全局时域帧起始时间戳，并与视频帧的软件时间戳并排打印。元数据随视频流产生，示例同时运行采集。

### 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_meta_ts
./v4l2_meta_ts -d /dev/video6 --frames 90
```

#### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `--frames` | 处理帧数，默认 90 |

## v4l2_encode 使用说明

### 功能概述

采集 NV12 帧并送 VPU 编码为 H.264 或 H.265。采集缓冲的 fd 与物理地址直接送入编码器的外部帧缓冲，相机与编码器共享同一缓冲，无 CPU 拷贝。

### 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_encode
./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 --kbps 8000
```

#### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `-o` | 输出码流文件 |
| `--codec` | `h264` 或 `h265` |
| `-w` / `-h` | 宽、高，默认 1920 x 1080 |
| `--fps` | 帧率，默认 30 |
| `--kbps` | 码率，默认 8000 |
| `--frames` / `--seconds` | 帧数或运行秒数 |
| `--skip` | 起流后丢弃的帧数 |
| `--hbmem` | 使用 hbmem 分配缓冲 |

## v4l2_drm 使用说明

### 功能概述

采集一个或多个视频节点并铺到 DRM 平面显示，端到端零拷贝：hbmem 缓冲经 dmabuf 入队，显示侧直接扫描出相机写入的缓冲。画面叠加 OSD 信息（每路帧率与当前 CSC），CPU 不读帧数据。

### 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_drm
./v4l2_drm --dev /dev/video0 --dev /dev/video2 --seconds 0
```

#### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `--dev` | 采集节点，可多次指定；不指定时自动使用当前场景的全部采集节点 |
| `--buffers` | 每路缓冲区数量，默认 4 |
| `--seconds` | 运行秒数，`0` 表示持续运行 |
| `--no-osd` | 关闭 OSD 叠加 |
| `--hbmem` | 显式指定 hbmem 模式（默认即为该模式） |
| `--list` | 列出可用节点后退出 |

## v4l2_bpu 使用说明

### 功能概述

以 v4l2 采集节点为帧源运行 YOLOv5x 检测，调用厂商推理封装（前处理、推理、后处理）。GDC mesh 配置（`mesh/` 目录）把相机输入裁剪缩放到 672 x 672 的模型输入，两份 JSON 分别对应 1080p 与 1536p 相机输入。

### 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_bpu
./v4l2_bpu -d /dev/video0 -m model.hbm -l labels.txt
```

#### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `-m` | 模型文件 |
| `-l` | 标签文件 |
| `-w` / `-H` | 输入宽、高 |
| `-n` | 处理帧数 |
| `-s` / `-N` | 检测分数阈值、NMS 阈值 |
| `-o` / `-e` | 结果保存目录与保存间隔 |

## v4l2_gdc_bpu_drm 使用说明

### 功能概述

GDC 校正、BPU 推理与 DRM 显示的全链路示例：采集缓冲同时作为 BPU 输入与显示扫描输出，帧路径零拷贝；检测框绘制在独立的 OSD 平面，不写视频缓冲。

### 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_gdc_bpu_drm
./v4l2_gdc_bpu_drm -d /dev/video0 --gdc-mesh mesh/gdc672.bin --seconds 0
```

#### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `--gdc-mesh` | GDC mesh bin 文件 |
| `--gdc-in` | GDC 输入尺寸，`WxH` 形式 |
| `-m` / `-l` | 模型文件、标签文件 |
| `--frames` / `--seconds` | 帧数或运行秒数 |
| `--score` / `--nms` | 检测分数阈值、NMS 阈值 |
| `--no-osd` | 关闭 OSD 叠加 |

## v4l2_stitch_drm 使用说明

### 功能概述

多路采集经 HBN STITCH 拼接到画布并显示，最多 4 路输入。输入侧零拷贝：采集缓冲以 hbmem dmabuf 入队，送入拼接节点时只传递 `share_id`，内核导入同一相机缓冲。

### 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_stitch_drm
./v4l2_stitch_drm --dev /dev/video0 --dev /dev/video2 --cols 2 --rows 1
```

#### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `--dev` | 采集节点，可多次指定，最多 4 路 |
| `--cols` / `--rows` | 画布网格列数、行数 |
| `--canvas` | 画布尺寸，`WxH` 形式 |
| `--buffers` | 每路缓冲数量，默认 4 |
| `--seconds` | 运行秒数，`0` 表示持续运行 |
| `--size` | 每格输出尺寸 |
| `--dump` / `--dump-after` / `--dump-every` | 画布转储文件、起始帧与间隔 |
| `--list` | 列出可用节点后退出 |

## 硬编解码验证

`sample_ffmpeg` 与 `sample_gstreamer` 验证 V4L2 采集与 VPU 硬件编解码。硬件编解码走 `wave5` 的 V4L2 M2M 节点；`mediacodec` 与 `v4l2m2m` 两种设备树模式二选一，同一时间只有一个生效。

<DocScope versions=">=5.3.0" products="RDK S100">

S100 用 `codec_mode.sh` 切换，切换后重启生效；`v4l2m2m` 模式重启后加载一次 `wave5`：

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_codec_mode
sh codec_mode.sh v4l2m2m
reboot

# 重启后执行一次
modprobe wave5
v4l2-ctl --list-devices | grep -A1 wave5
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

S600 先用 `v4l2-ctl --list-devices` 确认 `wave5-enc` 节点是否存在；没有该节点时，验证脚本自动走软件路径。

```bash
v4l2-ctl --list-devices | grep -A1 wave5
```

</DocScope>

验证脚本（两平台用法相同，自动探测编码节点并打印实际使用的路径）：

```bash
# ffmpeg 验证：采集 -> 硬件 H.264 编码 -> 硬件解码
sh /app/multimedia_samples/multimedia_v4l2/sample_ffmpeg/ffmpeg_verify.sh /dev/video0 60 /tmp/ffmpeg_verify

# gstreamer 验证：采集 -> 硬件 H.264 编码
sh /app/multimedia_samples/multimedia_v4l2/sample_gstreamer/gst_verify.sh /dev/video0 30 /tmp/gst_verify
```

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 编译失败 | 板端缺少头文件或库版本不匹配 | 确认镜像为 5.3.0；`make clean` 后重试 |
| `--hbmem` 模式入队失败 | `mops` 为 `ion` | 切换 `mops=dma` 后重载驱动，见[切换到 V4L2 模式](./02_mode_switch.md) |
| 硬编解码脚本走软件路径 | 无 `wave5-enc` 节点 | 按上文确认设备树模式与节点 |
| 拼接示例无输出 | 某路采集无帧 | 单路验证各节点后再组合运行 |
