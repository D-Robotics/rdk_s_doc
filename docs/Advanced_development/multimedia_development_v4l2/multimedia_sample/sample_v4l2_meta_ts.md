---
sidebar_position: 3
title: "sample_v4l2_meta_ts 使用说明"
description: "元数据读取示例：读取采集节点配对的元数据节点，逐帧输出帧号、相机编号与时间戳"
---

# sample_v4l2_meta_ts 使用说明

## 功能概述

每个采集节点都有一个配对的元数据节点（sysfs 名为 `<采集节点名>-meta`），每出一帧视频就同步产生一条 HBTS 元数据记录。`sample_v4l2_meta_ts` 同时打开采集节点与其配对元数据节点，逐帧打印 HBTS 记录中的帧号、相机编号与硬件时间戳，并与视频帧的软件时间戳（vb2）并排对照，用于验证多相机时间同步的精度。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 采集节点]
    B --> C[视频帧<br/>vb2 软件时间戳]
    B --> D[配对 meta 节点<br/>HBTS 硬件时间戳]
    C --> E[并排打印与统计]
    D --> E
```

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_v4l2/sample_v4l2_meta_ts`，代码结构如下：

```shell
── sample_v4l2_meta_ts
   ├── v4l2_meta_ts.c   # 示例主程序
   ├── v4l2_meta_ts     # 预编译产物
   └── Makefile
```

配对元数据节点由程序根据 `-d` 传入的采集节点在 sysfs 中按名字自动查找，无需手动指定。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_v4l2/sample_v4l2_meta_ts
make
```

## 运行

### 程序运行方法

```bash
cd /app/multimedia_v4l2/sample_v4l2_meta_ts
./v4l2_meta_ts -d /dev/video0 --frames 20
```

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点，程序自动定位其配对的元数据节点 |
| `--frames` | 处理帧数，默认 90 |

### 运行效果

og05d1s 模组（2592 x 1944 @ 30 fps），处理 20 帧：

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_meta_ts# ./v4l2_meta_ts -d /dev/video0 --frames 20
video: /dev/video0 NV12 2592x1944 bufs=4 mode=MMAP(driver)
meta node: /dev/video1
meta format: 'HBTS' buffer size 72
f1   v2 rtc+valid fid=274   cam=0 mono=9627752367500 sys=1796915924133056175 trig=9644133269728 fs=9644154358246 fe=9644181610800 dt=0.000ms vb2=9627784384000
f2   v2 rtc+valid fid=275   cam=0 mono=9627785698500 sys=1796915924166387425 trig=9644166595384 fs=9644187739794 fe=9644214991356 dt=33.327ms vb2=9627817717000
...（省略）
f20  v2 rtc+valid fid=293   cam=0 mono=9628285767825 sys=1796915925166449025 trig=9644666665710 fs=9644687753648 fe=9644715006222 dt=33.349ms vb2=9628317772000
video: 20 frames, 30.00 fps (vb2 timestamps)
summary: 20 hbts records, hw dt mean 33.333 ms, max 33.349 ms
```

输出字段说明：

| 字段 | 含义 |
| --- | --- |
| `f` | 视频帧序号（程序计数） |
| `v` | HBTS 记录版本 |
| `rtc+valid` | 时间戳域（rtc）且元数据有效位置位 |
| `fid` | 硬件帧号，由 sensor 帧递增 |
| `cam` | 相机编号，多相机系统用于区分来源 |
| `mono` | mono 时域时间戳（ns） |
| `sys` | 系统时域时间戳（ns），与 mono 的偏差反映时钟域关系 |
| `trig` / `fs` / `fe` | 全局时域的触发、帧起始、帧结束时间戳（ns），多相机对齐以 `fs` 为准 |
| `dt` | 相邻两条 HBTS 记录 `mono` 的间隔，稳定在帧周期附近说明产流均匀 |
| `vb2` | 视频帧出队时的软件时间戳（ns），与 `mono` 并排对照 |

- `video:` 行按 vb2 时间戳统计帧率；`summary:` 行统计 HBTS 记录数与相邻记录间隔的均值、最大值。30 fps 相机 `dt` 均值应约 33.3 ms。
- 本例 `/dev/video0` 的配对元数据节点是 `/dev/video1`；节点编号随系统内视频设备变化，以程序打印的 `meta node:` 为准。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `no paired meta node for /dev/videoN` | 传入的是元数据节点或非采集节点 | 用 `v4l2-ctl -d /dev/videoN --all` 确认 Card type 为 `vs-video` 的视频采集节点 |
| `meta format` 不是 `HBTS` | 镜像版本不含 HBTS 元数据支持 | 确认镜像为 5.3.0 及以上 |
| 长时间运行 `dt` 抖动变大 | 系统负载高或省电策略影响 | 降负载后重试，必要时关注 CPU 频率策略 |
