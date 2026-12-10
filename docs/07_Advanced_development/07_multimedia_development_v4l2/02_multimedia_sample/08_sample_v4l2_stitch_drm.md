---
sidebar_position: 8
title: "sample_v4l2_stitch_drm 使用说明"
description: "拼接示例：多路采集经 HBN STITCH 拼接到画布并显示，输入侧零拷贝，最多 4 路输入"
---

# sample_v4l2_stitch_drm 使用说明

## 功能概述

多路采集经 HBN STITCH 拼接到画布并显示，最多 4 路输入。输入侧零拷贝：采集缓冲以 hbmem dmabuf 入队，送入拼接节点时只传递 `share_id`，内核导入同一相机缓冲。

## 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_stitch_drm
./v4l2_stitch_drm --dev /dev/video0 --dev /dev/video2 --cols 2 --rows 1
```

### 程序参数选项说明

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
