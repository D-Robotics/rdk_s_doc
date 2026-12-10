---
sidebar_position: 3
title: "sample_v4l2_meta_ts 使用说明"
description: "元数据读取示例：读取采集节点配对的元数据节点，逐帧输出帧号、相机编号与时间戳"
---

# sample_v4l2_meta_ts 使用说明

## 功能概述

读取采集节点配对的元数据节点（`vs-videoN-meta`），逐帧输出 HBTS 记录中的帧号、相机编号与全局时域帧起始时间戳，并与视频帧的软件时间戳并排打印。元数据随视频流产生，示例同时运行采集。

## 运行

```bash
cd /app/multimedia_samples/multimedia_v4l2/sample_v4l2_meta_ts
./v4l2_meta_ts -d /dev/video6 --frames 90
```

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `--frames` | 处理帧数，默认 90 |
