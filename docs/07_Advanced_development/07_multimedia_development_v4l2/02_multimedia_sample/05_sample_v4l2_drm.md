---
sidebar_position: 5
title: "sample_v4l2_drm 使用说明"
description: "显示示例：采集一个或多个视频节点铺到 DRM 平面显示，端到端零拷贝并叠加 OSD 信息"
---

# sample_v4l2_drm 使用说明

## 功能概述

采集一个或多个视频节点并铺到 DRM 平面显示，端到端零拷贝：hbmem 缓冲经 dmabuf 入队，显示侧直接扫描出相机写入的缓冲。画面叠加 OSD 信息（每路帧率与当前 CSC），CPU 不读帧数据。

## 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_drm
./v4l2_drm --dev /dev/video0 --dev /dev/video2 --seconds 0
```

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `--dev` | 采集节点，可多次指定；不指定时自动使用当前场景的全部采集节点 |
| `--buffers` | 每路缓冲区数量，默认 4 |
| `--seconds` | 运行秒数，`0` 表示持续运行 |
| `--no-osd` | 关闭 OSD 叠加 |
| `--hbmem` | 显式指定 hbmem 模式（默认即为该模式） |
| `--list` | 列出可用节点后退出 |
