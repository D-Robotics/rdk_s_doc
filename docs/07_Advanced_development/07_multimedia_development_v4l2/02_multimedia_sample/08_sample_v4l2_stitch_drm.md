---
sidebar_position: 8
title: "sample_v4l2_stitch_drm 使用说明"
description: "拼接示例：多路采集经 HBN STITCH 拼接到画布并显示，输入侧零拷贝，最多 4 路输入"
---

# sample_v4l2_stitch_drm 使用说明

## 功能概述

`sample_v4l2_stitch_drm` 将多路 v4l2 采集（最多 4 路）送到 HBN STITCH 拼接节点，按网格铺到一张画布上并经 DRM 显示。输入侧零拷贝：采集缓冲以 hbmem dmabuf 入队，送入拼接节点时描述符只携带 `share_id`，内核导入并映射的正是同一块相机缓冲；拼接画布由 hbn 分配，DRM 直接扫描输出。

```mermaid
flowchart LR
    A[相机 0] --> B0[v4l2 采集<br/>hbmem share_id]
    A2[相机 1] --> B1[v4l2 采集<br/>hbmem share_id]
    B0 --> C[HBN STITCH 拼接节点<br/>按网格 ROI 混合]
    B1 --> C
    C --> D[画布缓冲]
    D --> E[DRM 显示]
```

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_v4l2/sample_v4l2_stitch_drm`，代码结构如下：

```shell
── sample_v4l2_stitch_drm
   ├── v4l2_stitch_drm.c   # 示例主程序
   ├── v4l2_stitch_drm     # 预编译产物
   └── Makefile
```

拼接走 hbn 接口（`libvpf` / `libvio`），墙模式（wall mode）参考 `sample_pipeline` 的多路拼接示例：每路输入一个 BLENDING_MODE_SRC ROI，居中放在自己的网格单元里。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_v4l2/sample_v4l2_stitch_drm
make
```

## 运行

### 程序运行方法

```bash
cd /app/multimedia_v4l2/sample_v4l2_stitch_drm
./v4l2_stitch_drm --dev /dev/video0 --dev /dev/video2 --cols 2 --rows 1 --seconds 12
```

先运行 `./v4l2_stitch_drm --list` 可列出当前场景下全部可用采集节点。桌面环境运行时先释放 DRM master（见 [sample_v4l2_drm](./05_sample_v4l2_drm.md)）。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `--dev` | 采集节点，可多次指定，最多 4 路 |
| `--cols` / `--rows` | 画布网格列数、行数 |
| `--canvas` | 画布尺寸，`WxH` 形式，默认 1920x1080 |
| `--buffers` | 每路缓冲数量，默认 4 |
| `--seconds` | 运行秒数，`0` 表示持续运行 |
| `--size` | 每格输出尺寸 |
| `--dump` / `--dump-after` / `--dump-every` | 画布转储文件（NV12）、起始帧与间隔 |
| `--list` | 列出可用节点后退出 |

### 运行效果

双路 og05d1s（2592 x 1944 @ 30 fps），2 x 1 网格显示 12 秒并转储一帧画布：

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_stitch_drm# ./v4l2_stitch_drm --dev /dev/video0 --dev /dev/video2 --cols 2 --rows 1 --seconds 12 --dump /tmp/stitch.nv12 --dump-after 60
  buf0: share_id=165 phys=0x460000000
  ...（省略，每路 4 个 hbmem 缓冲）
stitch vnode up: 2 inputs, 2 rois, wall 1920x1080, grid 2x1
DRM: using /dev/dri/card0 (hobot-drm)
DRM: crtc 31, 6 planes; video 35, spare video 44 71 80, overlay 62 53
...（省略，DRM 连接器与模式信息）
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
DRM plane geometry: src 1920x1080 -> dst 1920x1080 @ (0,0) within 1920x1080 output (letterbox: remainder is black)
dumped stitched canvas 1920x1080 stride 1920 to /tmp/stitch.nv12
...（省略，周期性打印）
stitched=307 fail=0 fps /dev/video0=30.0 /dev/video2=30.0
P0: fps=30.0
P1: fps=30.0
DRM display deinit ok
```

- `stitch vnode up` 确认拼接节点按 2 输入、2 ROI、1920 x 1080 画布、2 x 1 网格建立。
- 周期打印 `stitched=N fail=M` 与各路输入帧率；`fail=0` 且各路 30.0 fps 为正常。
- `--dump` 转储一帧画布为裸 NV12（1920 x 1080 x 1.5 = 3 110 400 字节），可离线查看拼接效果。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `no discrete NV12 framesize` | 场景表带 GDC 实体时采集节点不再枚举离散 NV12 帧尺寸 | 换回不带 GDC 的场景表（见 [切换到 V4L2 模式](../01_multimedia_api/02_mode_switch.md)） |
| 拼接无输出 | 某路采集无帧 | 单路验证各节点（如 `v4l2_capture -d /dev/videoN --frames 30`）后再组合运行 |
| 画布上某格黑块 | 对应路起流慢或缓冲未就绪 | 等待数秒；持续黑块则检查该路链路 |
| DRM 初始化失败 | 桌面占用 DRM master | `systemctl isolate multi-user.target` 后重试 |
