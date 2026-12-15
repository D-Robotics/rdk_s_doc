---
sidebar_position: 5
title: "sample_v4l2_drm 使用说明"
description: "显示示例：采集一个或多个视频节点铺到 DRM 平面显示，端到端零拷贝并叠加 OSD 信息"
---

# sample_v4l2_drm 使用说明

## 功能概述

`sample_v4l2_drm` 采集一个或多个视频节点，铺到 DRM 视频平面显示。显示侧直接扫描出相机写入的缓冲，CPU 不读帧数据；`--hbmem` 时缓冲以 hbmem dmabuf 入队，端到端零拷贝。画面上叠加 OSD 信息（每路帧率与当前 CSC），检测框等绘制类需求可参考独立的 OSD overlay 平面用法。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 采集节点]
    B --> C[帧缓冲]
    C --> D[DRM 视频平面<br/>直接扫描输出]
    E[OSD overlay 平面<br/>ARGB] --> F[显示器]
    D --> F
```

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_v4l2/sample_v4l2_drm`，代码结构如下：

```shell
── sample_v4l2_drm
   ├── v4l2_drm.c   # 示例主程序
   ├── v4l2_drm     # 预编译产物
   └── Makefile
```

DRM 显示封装复用 `sample_pipeline` 的 `drm_display.c`（Makefile 自动引用）。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_v4l2/sample_v4l2_drm
make
```

## 运行

### 程序运行方法

```bash
cd /app/multimedia_v4l2/sample_v4l2_drm
./v4l2_drm --dev /dev/video0 --dev /dev/video2 --seconds 0
```

先运行 `./v4l2_drm --list` 可列出当前场景下全部可用采集节点。

:::note 桌面环境占用 DRM master
运行 GNOME 等桌面时 DRM master 被占用，示例会初始化失败。先切到多用户目标释放，跑完再恢复：

```bash
systemctl isolate multi-user.target   # 释放 DRM master
systemctl isolate graphical.target    # 恢复桌面
```
:::

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `--dev` | 采集节点，可多次指定；不指定时自动使用当前场景的全部采集节点 |
| `--buffers` | 每路缓冲区数量，默认 4 |
| `--seconds` | 运行秒数，`0` 表示持续运行 |
| `--no-osd` | 关闭 OSD 叠加 |
| `--hbmem` | 使用 hbmem dmabuf 缓冲（默认为驱动分配 mmap 模式） |
| `--list` | 列出可用节点后退出 |

### 运行效果

双路 og05d1s（2592 x 1944 @ 30 fps）显示 12 秒：

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_drm# ./v4l2_drm --dev /dev/video0 --dev /dev/video2 --seconds 12
/dev/video0: NV12 2592x1944 size=7558272 bufs=4 mode=MMAP(driver) share_id=-1..-1 phys=0x404ac0000
/dev/video2: NV12 2592x1944 size=7558272 bufs=4 mode=MMAP(driver) share_id=-1..-1 phys=0x408e40000
DRM: using /dev/dri/card0 (hobot-drm)
DRM: crtc 31, 6 planes; video 35, spare video 44 71 80, overlay 62 53
DRM: 4 video plane(s), 3 spare layer(s) available
Connector 161 modes:
  1920x1080 @ 60Hz
  ...（省略，显示器支持的分辨率列表）
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
DRM plane geometry: src 1920x1080 -> dst 1920x1080 @ (0,0) within 1920x1080 output (letterbox: remainder is black)
/dev/video0: 2592x1944 shown as its centre 960x1024 crop at 1:1 (the display layers do not scale down)
/dev/video2: 2592x1944 shown as its centre 960x1024 crop at 1:1 (the display layers do not scale down)
DRM overlay ok: 640x56 @ (0,0) on plane 62
P0: fps=30.0
P1: fps=30.0
presented 659 frames, 0 failures
DRM overlay off (plane 62)
DRM display deinit ok
```

- 启动时打印每路的格式、缓冲模式与物理地址，以及 DRM 平面、连接器与模式信息。
- 相机分辨率大于显示输出且显示层不支持缩放时，自动居中裁剪 1:1 显示（本例 2592 x 1944 显示为中心 960 x 1024 裁剪区域）。
- `P0:` / `P1:` 为每路实测帧率；结束时 `presented 659 frames, 0 failures` 表示提交零失败。
- 首行可能出现的 `present_planes drmModeAtomicCommit: Numerical result out of range` 是启动探测阶段的单次原子提交探测日志，不影响后续显示。
- `--hbmem` 模式下每路显示 `mode=DMABUF(hbmem)` 并携带 `share_id`，需要 `mops=dma`（见 [缓冲区管理与零拷贝](../01_multimedia_api/05_buffer.md)）。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| DRM 初始化失败 | 桌面环境占用 DRM master | 先 `systemctl isolate multi-user.target` 释放，跑完恢复 |
| 画面只显示图像中心区域 | 显示层不支持缩小，超大分辨率自动居中裁剪 | 属预期行为；需要全画幅时可先经 GDC 缩放（见 [sample_v4l2_gdc_bpu_drm](./07_sample_v4l2_gdc_bpu_drm.md)） |
| `--hbmem` 模式入队失败 | `mops` 为 `ion` | 切换 `mops=dma` 后重载驱动，见 [切换到 V4L2 模式](../01_multimedia_api/02_mode_switch.md) |
| 显示黑屏 | HDMI 未连接或模式协商失败 | 检查 `cat /sys/class/drm/card0-HDMI-A-1/status` 应为 `connected` |
