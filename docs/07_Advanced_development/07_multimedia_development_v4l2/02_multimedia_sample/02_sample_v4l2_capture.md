---
sidebar_position: 2
title: "sample_v4l2_capture 使用说明"
description: "最小抓帧示例：从采集节点取 NV12 帧并保存，支持驱动分配与 hbmem 两种缓冲方式"
---

# sample_v4l2_capture 使用说明

## 功能概述

最小抓帧示例，从采集节点取 NV12 帧并保存。默认使用驱动分配（mmap）缓冲；`--hbmem` 切换为 hbmem 分配并经 dmabuf 导入，缓冲区额外携带 `share_id`。

## 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_capture
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30 --hbmem
```

### 程序参数选项说明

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
