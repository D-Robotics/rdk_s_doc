---
sidebar_position: 2
title: "sample_v4l2_capture 使用说明"
description: "最小抓帧示例：从采集节点取 NV12 帧并保存，支持驱动分配与 hbmem 两种缓冲方式"
---

# sample_v4l2_capture 使用说明

## 功能概述

`sample_v4l2_capture` 是最小的抓帧示例：打开一个 V4L2 采集节点，循环出队帧并按需保存为 NV12 文件。默认使用驱动分配（mmap）缓冲；加 `--hbmem` 时改用 hbmem 分配并经 dmabuf 导入，缓冲额外携带 `share_id`，供下游零拷贝模块（编码、显示、拼接）共享。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[ISP / CIM]
    B --> C[v4l2 采集节点]
    C --> D[mmap 或 hbmem 缓冲]
    D --> E[NV12 文件]
```

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_v4l2/sample_v4l2_capture`，代码结构如下：

```shell
── sample_v4l2_capture
   ├── v4l2_capture.c   # 示例主程序
   ├── v4l2_capture     # 预编译产物
   └── Makefile         # 引用上级 Makefile.in 的编译规则
```

抓帧核心在公共采集封装 `common/v4l2_video_capture.c` 中，本示例只演示"打开 → 出队 → 归还 → 关闭"的主循环。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_v4l2/sample_v4l2_capture
make
```

## 运行

### 程序运行方法

```bash
cd /app/multimedia_v4l2/sample_v4l2_capture
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30
```

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` / `--dev` | 采集节点，必填 |
| `-w` / `--width`、`-h` / `--height` | 请求的宽、高，默认 1920 x 1080；实际以节点协商结果为准 |
| `--buffers` | 缓冲区数量，默认 6 |
| `--frames` | 抓取帧数，默认 90 |
| `--seconds` | 运行秒数，与 `--frames` 二选一，指定后帧数上限失效 |
| `--save` | 保存文件路径 |
| `--save-skip` | 保存前丢弃的帧数，默认 30，等待曝光收敛 |
| `--hbmem` | 使用 hbmem 分配缓冲 |

说明：

- 输出宽高、stride 由节点上游的 sensor 决定，`-w`/`-h` 只是请求值。例如 og05d1s 模组实际输出 NV12 2592 x 1944，程序按协商结果打印并保存。
- `--save` 在跳过 `--save-skip` 帧后最多保存 10 帧，避免文件过大。

### 运行效果

驱动分配（mmap）模式，og05d1s 双目模组（2592 x 1944 @ 30 fps）：

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_capture# ./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30 --frames 90
capture: /dev/video0 NV12 2592x1944 sizeimage=7558272 bufs=6 mode=MMAP(driver)
buf0: fd=5 share_id=-1 phys=0x406980000 virt=0xffffb0bc0000
...（省略，共 6 个缓冲）
frame 1: idx=0 share_id=-1 phys=0x406980000 size=7558272
frame 2: idx=1 share_id=-1 phys=0x4070c0000 size=7558272
...（省略，每 10 帧打印一行）
frame 81: idx=2 share_id=-1 phys=0x407800000 size=7558272
summary: 90 frames, 30.00 fps
```

- `mode=MMAP(driver)`：当前为驱动分配模式，`share_id=-1` 表示缓冲不携带共享标识。
- `summary` 行给出总帧数与实测帧率，应接近 sensor 标称值。
- `/tmp/out.nv12` 为跳过 30 帧后保存的 10 帧裸 NV12 数据（本例每帧 7 558 272 字节）。

`--hbmem` 模式：

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_capture# ./v4l2_capture -d /dev/video0 --save /tmp/out_hbmem.nv12 --save-skip 30 --frames 90 --hbmem
capture: /dev/video0 NV12 2592x1944 sizeimage=7558272 bufs=6 mode=DMABUF(hbmem)
buf0: fd=5 share_id=169 phys=0x460000000 virt=0xffff99a70000
...
frame 1: idx=0 share_id=169 phys=0x460000000 size=7558272
...
summary: 90 frames, 30.00 fps
```

`mode=DMABUF(hbmem)` 且每个缓冲带有 `share_id`，即进入 hbmem 共享路径。两种方式的差异见 [缓冲区管理与零拷贝](../01_multimedia_api/05_buffer.md)。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `--hbmem` 模式入队失败 | `mops` 为 `ion` | 切换 `mops=dma` 后重载驱动，见 [切换到 V4L2 模式](../01_multimedia_api/02_mode_switch.md) |
| 打开节点失败 | 相机栈未拉起或节点被占用 | 按 [切换到 V4L2 模式](../01_multimedia_api/02_mode_switch.md) 确认链路就绪，用 `fuser -v /dev/video*` 排查占用 |
| 保存图像偏色、过曝 | 保存帧落在曝光收敛前 | 增大 `--save-skip`，默认 30 帧一般足够 |
