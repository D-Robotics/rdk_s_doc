---
sidebar_position: 5
title: "sample_capture_display 使用说明"
description: "显示示例：单路采集铺到一个 DRM 平面，尺寸匹配时零拷贝，不匹配时 CPU 缩放后送显"
---

# sample_capture_display 使用说明

## 功能概述

`sample_capture_display` 采集一路 V4L2 节点，铺到 DRM（Direct Rendering Manager）的一个视频平面上显示。相机输出尺寸与显示模式一致时零拷贝：相机缓冲的 dma-buf fd 直接交给平面扫描，CPU 不读帧数据。尺寸不一致时每帧由 CPU（NEON 指令加 OpenMP 并行，`common/resize.cpp`）缩放到显示模式，写入 3 个 hbmem 缓冲组成的环形队列，平面的 fd 指向这组缓冲。走 CPU 缩放是因为 `hobot-drm` 驱动的 IDU 硬件显示层不能缩小、内核拒绝宽度超过 2880 的帧缓冲，4K 或非标准尺寸的相机只有缩放后才能铺满 1080p 屏幕。程序启动时把平面的 `COLOR_ENCODING` 固定为 BT.601 limited，避免驱动默认值越界导致 NV12 偏色。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 采集节点<br/>mmap 缓冲]
    B -->|尺寸与显示模式一致| D[DRM 视频平面<br/>dma-buf fd 直接扫描]
    B -->|尺寸不一致| C[CPU 缩放<br/>3 个 hbmem 缓冲]
    C --> D
    D --> E[显示器]
```

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples_v4l2/sample_capture_display`，代码结构如下：

```shell
── sample_capture_display
   ├── sample_capture_display.c   # 示例主程序
   ├── Makefile                   # 编译主程序与 ../common 下的采集、缩放、DRM 显示模块，链接 libhbmem、libdrm
   ├── *.o                        # make 留下的目标文件：sample_capture_display.o、v4l2_video_capture.o、drm_display.o、resize.o
   └── sample_capture_display     # make 生成的可执行文件
```

DRM 显示封装在 `../common/drm_display.c`，复制自镜像内 `/app/multimedia_samples/sample_pipeline/common/` 的厂商显示库，接口为 `drm_display_open()`、`drm_display_setup()`、`drm_display_present()` 与 `drm_display_close()`。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples_v4l2/sample_capture_display
make
```

## 运行

### 运行前准备

#### 示例验证环境

本页的节点编号与运行输出来自以下验证环境，硬件连接、场景与节点编号的总体说明见 [示例运行环境](./overview.md#示例运行环境)。

验证时在 `/app/multimedia_samples_v4l2` 下以 root 依次执行以下脚本。首次使用 KANKAN 相机模组时先执行 `sh script/install_dtb_overlay.sh`，让 U-Boot 加载本板的相机 dtbo（已配置时不做改动，改动后自动重启）。各脚本的作用见 [板端配置脚本](./overview.md#板端配置脚本)，手工步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。

```shell
cd /app/multimedia_samples_v4l2
sh script/switch_hbn_to_v4l2.sh                         # 卸载 HBN 驱动、加载 V4L2 驱动并启动 isp_service
sh script/install_sensor_sc233hgs_isx031_og05d1s.sh     # 加载 KANKAN 模组的解串器、串行器与 sensor 驱动
sh script/scene_preset.sh gdc_disable                   # 加载不含 GDC 的场景表 T1
sh script/desktop.sh stop                               # 释放 DRM master，跑完执行 sh script/desktop.sh start 恢复桌面
```

#### 更换验证环境

- 根据自己的实际情况接线：GMSL 解串器端口与 MIPI 接口的对应关系、Sensor 模组的接法见 [硬件使用指南](./overview.md#硬件使用指南)。
- 切换到 V4L2 模式：卸载 HBN 驱动、加载 V4L2 驱动并启动 `isp_service` 的步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。
### 程序运行方法

```shell
cd /app/multimedia_samples_v4l2/sample_capture_display
./sample_capture_display -l              # 列出显示器支持的模式，不打开相机
./sample_capture_display -d 4            # 相机铺满显示器首选模式（默认 1920x1080）
./sample_capture_display -d 4 -m 1280x720
```

程序持续显示，Ctrl-C 停止后打印统计。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d N` | 采集节点 `/dev/videoN` 的编号；不指定时取 sysfs 中第一个带采集能力且名字不含 `-meta` 的节点 |
| `-m WxH` | 显示模式，必须是 `-l` 列出的分辨率之一；默认取显示器 EDID（Extended Display Identification Data）的首选模式，读不到时回退 1920x1080 |
| `-l` | 列出显示模式后退出，不打开相机、不占用 DRM master |

退出码：拿不到 DRM master、模式不在 EDID 列表或没有一帧上屏时为 1，否则为 0。

### 运行效果

RDK S100 接 1080p 显示器，og05d1s 双目模组（2592 x 1944 @ 30 fps），相机尺寸大于显示模式，走 CPU 缩放路径，运行 12 s 后 Ctrl-C（2026-12-15 运行记录）：

```shell
/dev/video6: NV12 2592x1944 stride=2592 size=7558272 bufs=4 phys=0x404dc0000
Connector 161 modes:
scaling 2592x1944 -> 1920x1080 on the CPU, 3 output buffers
fps=29.0, presented 364 frames, 0 failures
```

相机尺寸与显示模式一致时走零拷贝路径，没有 `scaling` 行：

```shell
/dev/video0: NV12 1920x1080 stride=1920 size=3110400 bufs=4 phys=0x404dc0000
Connector 161 modes:
fps=30.0, presented 373 frames, 0 failures
```

- 首行是采集节点的协商格式、缓冲数与首块缓冲的物理地址；`scaling WxH -> WxH on the CPU, 3 output buffers` 表示启用了 CPU 缩放。
- DRM 库在初始化阶段依次打印 `DRM: using /dev/dri/card0 (hobot-drm)`、CRTC 与平面分配、`Connector 161 modes:` 下的模式列表、`DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080` 与 `DRM plane geometry: src ... -> dst ... @ ... within ... output (letterbox: remainder is black)`，退出时打印 `DRM display deinit ok`。
- 末行 `fps` 是最近一秒的采集帧率，`presented` 是成功提交的帧数。2592 x 1944 缩放到 1080p 占用 CPU，帧率略低于 30 fps 属正常；零拷贝路径稳定在 30 fps。
- 缩放结果写入带缓存的 hbmem 映射，同样的缩放在不带缓存的映射上约需 64 ms，带缓存约 1.6 ms。

未接显示器时 `-l` 仍可运行，但列表为空；带相机运行会失败：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture_display# ./sample_capture_display -l
DRM: using /dev/dri/card0 (hobot-drm)
display modes (0 EDID entries, distinct sizes/refreshes listed):
root@drobot:/app/multimedia_samples_v4l2/sample_capture_display# ./sample_capture_display -d 6
No connected HDMI connector found on hobot-drm.
mode 1920x1080 not in the EDID list; run ./sample_capture_display/sample_capture_display -l
/dev/video6: NV12 2592x1944 stride=2592 size=7558272 bufs=4 phys=0x404eb0000
DRM: using /dev/dri/card0 (hobot-drm)
```

程序在相机与 DRM 都初始化完成后才报错退出，退出码为 1。错误行与采集行交错是标准输出经管道缓冲所致。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `drmSetMaster failed: stop the desktop first (./toggle_desktop.sh, or: systemctl isolate multi-user.target): Device or resource busy` | 桌面环境占用 DRM master | 执行 `sh script/desktop.sh stop` 释放，跑完 `desktop.sh start` 恢复；提示中的 `toggle_desktop.sh` 是旧脚本名，已由 `desktop.sh` 取代 |
| `No connected HDMI connector found on hobot-drm.` | HDMI 未接显示器或线缆未识别 | 检查 `cat /sys/class/drm/card0-HDMI-A-1/status`，应为 `connected` |
| `mode WxH not in the EDID list; run ... -l` | `-m` 指定的分辨率显示器不支持，或没有 EDID | 用 `-l` 列出可用模式后从中选择 |
| `outputs 'BG12', not NV12; route it through an ISP or configure the sensor for YUV` | 节点是 RAW sensor 的 CIM 直出，不是 NV12 | 换用经 ISP 输出的场景，见 [示例代码介绍](./overview.md#场景指定) |
| 缩放路径帧率低于 30 fps | CPU 缩放大尺寸帧的耗时 | 属预期；需要满帧率时换 1080p 相机走零拷贝路径 |
