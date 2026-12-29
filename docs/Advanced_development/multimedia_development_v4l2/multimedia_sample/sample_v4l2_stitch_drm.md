---
sidebar_position: 8
title: "sample_multi_capture_stitch_display 使用说明"
description: "拼接显示示例：最多 4 路采集经 CPU 缩放到网格单元后由 HBN STITCH 拼成一张画布，送 DRM 显示"
---

# sample_multi_capture_stitch_display 使用说明

## 功能概述

`sample_multi_capture_stitch_display` 采集最多 4 路 V4L2 节点，把每路画面缩放到网格单元大小后交给 HBN STITCH 拼接节点（`hbn_vnode_open(HB_STITCH, ...)` 打开的硬件拼接模块），拼成一张与显示模式同尺寸的画布，再送 DRM（Direct Rendering Manager）平面显示。网格按相机数量决定：1 路为 1 x 1，2 路为 2 x 1，3 路或 4 路为 2 x 2。每路画面拉伸填满自己的单元，不保持宽高比。

采集用驱动分配（mmap）模式，CPU 通过带缓存的映射读帧。STITCH 硬件没有缩放能力，所以缩放放在它前面：每帧由 CPU（NEON 指令加 OpenMP 并行，`common/resize.cpp`）缩放到单元尺寸，写入该路相机独占的一块 hbmem 缓冲，刷缓存后 STITCH 按 `share_id` 读取，整帧 1:1 拷进画布上对应的 ROI（Region of Interest），不裁剪。画布由 HBN 分配，DRM 直接扫描输出。

```mermaid
flowchart LR
    A[相机 0] --> B0[v4l2 采集<br/>mmap 缓冲]
    A2[相机 1] --> B1[v4l2 采集<br/>mmap 缓冲]
    B0 --> C0[CPU 缩放<br/>每路一块 hbmem 缓冲]
    B1 --> C1[CPU 缩放<br/>每路一块 hbmem 缓冲]
    C0 --> D[HBN STITCH 拼接节点<br/>按网格 ROI 拷贝]
    C1 --> D
    D --> E[画布缓冲<br/>显示模式尺寸]
    E --> F[DRM 显示]
```

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples_v4l2/sample_multi_capture_stitch_display`，代码结构如下：

```shell
── sample_multi_capture_stitch_display
   ├── sample_multi_capture_stitch_display.c   # 示例主程序
   ├── Makefile                                # 链接 libvpf、libvio、libhbmem、libspcdev、libdrm
   ├── *.o                                     # make 留下的目标文件
   └── sample_multi_capture_stitch_display     # make 生成的可执行文件
```

拼接走 hbn 接口（`hbn_vnode_open(HB_STITCH, ...)`），需要内核模块 `hobot_stitch` 已加载，`lsmod | grep hobot_stitch` 可确认。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples_v4l2/sample_multi_capture_stitch_display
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
cd /app/multimedia_samples_v4l2/sample_multi_capture_stitch_display
./sample_multi_capture_stitch_display -d 4,6               # 双目，2 x 1 网格
./sample_multi_capture_stitch_display -d 4,6,0,2           # 四路，2 x 2 网格
./sample_multi_capture_stitch_display -d 4,6 -m 1280x720   # 指定显示模式
./sample_multi_capture_stitch_display -l                   # 列出显示模式
```

程序持续显示，Ctrl-C 停止后打印统计。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d N[,N...]` | 采集节点编号，多路用逗号分隔，最多 4 路；不指定时取第一个采集节点 |
| `-m WxH` | 显示模式，也是画布尺寸，须在 `-l` 列出的分辨率之中；默认显示器 EDID（Extended Display Identification Data）的首选模式 |
| `-l` | 列出显示模式后退出 |

画布尺寸等于显示模式，单元尺寸按 `模式宽 / 列数`、`模式高 / 行数` 计算（取偶数），例如 1080p 下 2 x 1 网格的单元为 960 x 1080，2 x 2 网格为 960 x 540。退出码：某路节点不是 NV12 采集、拿不到 DRM master、模式不在 EDID 列表或没有一帧上屏时为 1，否则为 0。

### 运行效果

RDK S100 接 1080p 显示器，og05d1s 双目模组的两路（`/dev/video4`、`/dev/video6`，2592 x 1944 @ 30 fps），2 x 1 网格运行 20 s（2026-12-16 运行记录）：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_multi_capture_stitch_display# ./sample_multi_capture_stitch_display -d 4,6
/dev/video4: NV12 2592x1944 stride=2592 bufs=4
/dev/video6: NV12 2592x1944 stride=2592 bufs=4
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
DRM overlay plane available: 62 (AR24)
DRM overlay plane available: 53 (AR24)
cell 0: 960x1080 at +0+0, 2592x1944 -> 960x1080
cell 1: 960x1080 at +960+0, 2592x1944 -> 960x1080
stitch vnode up: 2 inputs, canvas 1920x1080, grid 2x1
DRM plane geometry: src 1920x1080 -> dst 1920x1080 @ (0,0) within 1920x1080 output (letterbox: remainder is black)
presented 1 frames, /dev/video4=26.3 /dev/video6=26.3
presented 32 frames, /dev/video4=30.0 /dev/video6=30.0
...（省略，每秒一行）
presented 556 frames
DRM display deinit ok
```

- 每路一行 `NV12 WxH stride=... bufs=4`，给出该路节点的协商格式；DRM 库随后打印连接器、平面与模式信息。
- `cell N: 单元宽x高 at +X+Y, 相机宽x高 -> 单元宽x高` 描述每路在画布上的位置与缩放尺寸；`stitch vnode up` 行确认拼接节点按 N 路输入、画布尺寸与网格建立。
- 起流后每路先丢弃 60 帧等待 ISP 自动曝光收敛，这段时间没有输出；随后每秒打印一行 `presented N frames` 与各路帧率，各路 30.0 fps 为正常。
- 拼接以整套新输入为单位：每一路都到了新帧才缩放、送拼接、取画布、上屏，因此任何一路断流都会让整幅画面停住。

未接显示器时 `-l` 仍可运行但列表为空：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_multi_capture_stitch_display# ./sample_multi_capture_stitch_display -l
DRM: using /dev/dri/card0 (hobot-drm)
display modes (0 EDID entries, distinct sizes/refreshes listed):
```

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `stitch vnode open failed: N (hobot_stitch loaded?)` | `hobot_stitch` 内核模块未加载 | 执行 `modprobe hobot_stitch` 后重试 |
| 起流后约 2 s 没有画面 | 前 60 帧预热丢帧，等待自动曝光收敛 | 属预期 |
| 画面停住、`presented` 不再增长 | 某一路没有新帧，整套输入凑不齐 | 用 [sample_capture 使用说明](./sample_v4l2_capture.md) 逐路验证节点，排除链路问题 |
| `-d expects up to 4 comma-separated node numbers, e.g. 0,2,4,6; got ...` | 节点参数格式错误或超过 4 路 | 改为逗号分隔的编号列表 |
| `outputs 'XXX', not NV12; route it through an ISP or configure the sensor for YUV` | 某路是 RAW 节点 | 换用经 ISP 输出的场景，见 [示例代码介绍](./overview.md#场景指定) |
| 显示相关的报错 | 桌面占用 DRM master、HDMI 未接、模式不支持 | 见 [sample_capture_display 使用说明](./sample_v4l2_drm.md) 的常见问题 |
