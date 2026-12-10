---
sidebar_position: 4
title: "sample_v4l2_encode 使用说明"
description: "编码示例：采集 NV12 帧送 VPU 编码为 H.264 或 H.265，相机与编码器共享缓冲无 CPU 拷贝"
---

# sample_v4l2_encode 使用说明

## 功能概述

采集 NV12 帧并送 VPU 编码为 H.264 或 H.265。采集缓冲的 fd 与物理地址直接送入编码器的外部帧缓冲，相机与编码器共享同一缓冲，无 CPU 拷贝。

## 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_encode
./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 --kbps 8000
```

### 程序参数选项说明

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
