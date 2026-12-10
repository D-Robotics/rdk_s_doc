---
sidebar_position: 6
title: "sample_v4l2_bpu 使用说明"
description: "推理示例：以 v4l2 采集节点为帧源运行 YOLOv5x 检测，GDC mesh 配置裁剪缩放到模型输入"
---

# sample_v4l2_bpu 使用说明

## 功能概述

以 v4l2 采集节点为帧源运行 YOLOv5x 检测，调用厂商推理封装（前处理、推理、后处理）。GDC mesh 配置（`mesh/` 目录）把相机输入裁剪缩放到 672 x 672 的模型输入，两份 JSON 分别对应 1080p 与 1536p 相机输入。

## 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_bpu
./v4l2_bpu -d /dev/video0 -m model.hbm -l labels.txt
```

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `-m` | 模型文件 |
| `-l` | 标签文件 |
| `-w` / `-H` | 输入宽、高 |
| `-n` | 处理帧数 |
| `-s` / `-N` | 检测分数阈值、NMS 阈值 |
| `-o` / `-e` | 结果保存目录与保存间隔 |
