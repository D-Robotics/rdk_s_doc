---
sidebar_position: 7
title: "sample_v4l2_gdc_bpu_drm 使用说明"
description: "全链路示例：GDC 校正、BPU 推理与 DRM 显示，帧路径零拷贝，检测框绘制在独立 OSD 平面"
---

# sample_v4l2_gdc_bpu_drm 使用说明

## 功能概述

GDC 校正、BPU 推理与 DRM 显示的全链路示例：采集缓冲同时作为 BPU 输入与显示扫描输出，帧路径零拷贝；检测框绘制在独立的 OSD 平面，不写视频缓冲。

## 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_gdc_bpu_drm
./v4l2_gdc_bpu_drm -d /dev/video0 --gdc-mesh mesh/gdc672.bin --seconds 0
```

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `--gdc-mesh` | GDC mesh bin 文件 |
| `--gdc-in` | GDC 输入尺寸，`WxH` 形式 |
| `-m` / `-l` | 模型文件、标签文件 |
| `--frames` / `--seconds` | 帧数或运行秒数 |
| `--score` / `--nms` | 检测分数阈值、NMS 阈值 |
| `--no-osd` | 关闭 OSD 叠加 |
