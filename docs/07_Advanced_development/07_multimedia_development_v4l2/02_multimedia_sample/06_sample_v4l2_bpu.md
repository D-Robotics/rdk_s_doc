---
sidebar_position: 6
title: "sample_v4l2_bpu 使用说明"
description: "推理示例：以 v4l2 采集节点为帧源运行 YOLOv5x 检测，厂商封装完成前处理、推理与后处理"
---

# sample_v4l2_bpu 使用说明

## 功能概述

`sample_v4l2_bpu` 以 v4l2 采集节点为帧源运行 YOLOv5x 目标检测，调用厂商推理封装完成 NV12 转 BGR、letterbox 缩放到 672 x 672 模型输入、BPU 推理与检测框后处理，逐帧打印检测结果，并可按间隔保存画好检测框的 JPEG。采集侧固定使用 hbmem 缓冲。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 采集节点<br/>hbmem 缓冲]
    B --> C[厂商前处理<br/>NV12→BGR→letterbox 672x672]
    C --> D[BPU 推理 YOLOv5x]
    D --> E[后处理<br/>检测框 + 类别 + 分数]
    E --> F[终端输出 / JPEG]
```

本示例为标准推理路径演示：前处理在厂商封装内完成。需要在帧路径上零拷贝地完成"裁剪缩放 → 推理 → 显示"全链路时，见 [sample_v4l2_gdc_bpu_drm](./07_sample_v4l2_gdc_bpu_drm.md)。

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_v4l2/sample_v4l2_bpu`，代码结构如下：

```shell
── sample_v4l2_bpu
   ├── v4l2_bpu.c       # 示例主程序
   ├── v4l2_bpu         # 预编译产物
   ├── mesh             # GDC mesh 配置（供 sample_v4l2_gdc_bpu_drm 使用，见其使用说明）
   └── Makefile
```

推理封装来自镜像内置的厂商代码（`/app/cdev_demo/bpu` 下的 YOLOv5x 封装与 BPU 工具库），Makefile 自动引用。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_v4l2/sample_v4l2_bpu
make
```

## 运行

### 程序运行方法

```bash
cd /app/multimedia_v4l2/sample_v4l2_bpu
./v4l2_bpu -d /dev/video0 -n 120 -o /tmp/bpu_out -e 60
```

模型与标签有默认值（S100 镜像内置 `/opt/hobot/model/s100/basic/yolov5x_672x672_nv12.hbm` 与 `/app/res/labels/coco_classes.names`），无特殊需求不必显式指定。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `-m` | 模型文件，默认镜像内置 yolov5x 672 x 672 NV12 模型 |
| `-l` | 标签文件，默认 COCO 80 类 |
| `-w` / `-H` | 请求的输入宽、高，实际以节点协商结果为准 |
| `-n` | 处理帧数，默认 300 |
| `-s` / `-N` | 检测分数阈值、NMS 阈值（百分数，默认 25 / 45） |
| `-o` / `-e` | 结果保存目录与保存间隔（每 N 帧存一张） |

### 运行效果

og05d1s 模组（2592 x 1944 @ 30 fps），处理 120 帧并每 60 帧保存一张结果图：

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_bpu# ./v4l2_bpu -d /dev/video0 -n 120 -o /tmp/bpu_out -e 60
[UCP]: UCP version = 3.16.3
...（省略，推理库版本日志）
capture: /dev/video0 NV12 2592x1944
model: /opt/hobot/model/s100/basic/yolov5x_672x672_nv12.hbm, classes: 80
frame 1: scissors 0.31 [22,1101,655,1859]
...（省略，每帧每个检测目标一行）
frame 120: toothbrush 0.26 [1,1040,657,1672]
frame 120: 32.6 ms/frame, dets=1
summary: 120 frames, 28.88 fps, 32.6 ms/frame infer, 97 detections
```

- 每个检测目标一行：类别、分数与检测框坐标（相机分辨率坐标系）。
- 每 30 帧打印一次单帧耗时统计；`summary` 给出总帧数、整机帧率、平均单帧推理耗时与检测总数。
- `-o`/`-e` 指定后，保存目录下生成 `bpu_f0060.jpg`、`bpu_f0120.jpg` 等带检测框的结果图，可用于核对检测效果。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 采集打开失败 | 相机栈未拉起或 `mops` 不是 `dma`（本示例固定 hbmem 采集） | 按 [切换到 V4L2 模式](../01_multimedia_api/02_mode_switch.md) 确认 `mops=dma` 且链路就绪 |
| `classes: 0` | 标签文件路径不对，检测框类别显示 `?` | 用 `-l` 指定正确的标签文件 |
| 检测不到目标 | 分数阈值过高或场景无目标 | 调低 `-s`；用保存的 JPEG 核对画面内容 |
| 帧率明显低于 30 fps | 推理耗时大于帧周期属正常（处理追帧不丢帧） | 关注 `ms/frame` 指标；需要更高帧率时换更小的模型 |
