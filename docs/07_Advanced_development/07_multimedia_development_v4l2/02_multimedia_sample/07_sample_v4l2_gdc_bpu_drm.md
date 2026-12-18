---
sidebar_position: 7
title: "sample_v4l2_gdc_bpu_drm 使用说明"
description: "全链路示例：GDC 校正、BPU 推理与 DRM 显示，帧路径零拷贝，检测框绘制在独立 OSD 平面"
---

# sample_v4l2_gdc_bpu_drm 使用说明

## 功能概述

`sample_v4l2_gdc_bpu_drm` 演示零拷贝的推理显示全链路：GDC 硬件按 mesh 把相机输入裁剪缩放到 672 x 672，采集节点直接输出模型输入尺寸；同一块采集缓冲既作为 BPU 输入（sysMem 别名其物理地址），又作为 DRM 扫描输出，帧路径全程无 CPU 拷贝。检测框绘制在独立的 ARGB OSD 平面，不写视频缓冲。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[GDC<br/>mesh 裁剪缩放 672x672]
    B --> C[v4l2 采集节点]
    C --> D[BPU 推理 YOLOv5x]
    C --> E[DRM 视频平面]
    F[OSD overlay<br/>检测框 ARGB] --> G[显示器]
    D -.检测框.-> F
    E --> G
```

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_v4l2/sample_v4l2_gdc_bpu_drm`，代码结构如下：

```shell
── sample_v4l2_gdc_bpu_drm
   ├── v4l2_gdc_bpu_drm.c   # 示例主程序
   ├── v4l2_gdc_bpu_drm     # 预编译产物
   ├── drm_display.o        # vendor DRM 封装的目标文件
   ├── drm_osd.o
   └── Makefile
```

GDC mesh 的 JSON 配置与说明在 `../sample_v4l2_bpu/mesh/` 目录。

## 前置条件

### 1. 场景表须经过 GDC 实体

mesh 通过 `V4L2_CID_DR_GDC_ATTR` 下发给采集节点，而视频节点只把扩展控制转发给直接相连的上游子设备，因此加载 `vid_v4l2` 时场景表必须让相机链路经过一个 GDC 实体，例如：

```bash
# RAW sensor（经 ISP）：cim -> isp -> gdc -> video
modprobe vid_v4l2 'scene_table={cim4-0,1,isp0-4,0,1}{isp0-4,0,gdc0-0,0,1}{gdc0-0,0,video,0,1}'
# YUV sensor（直出）：cim -> gdc -> video
modprobe vid_v4l2 'scene_table={cim4-2,1,gdc0-2,0,1}{gdc0-2,0,video,0,1}'
```

场景不带 GDC 时，示例在 `S_EXT_CTRLS(GDC_ATTR)` 处返回 `Invalid argument`。场景表的加载与更换方法见 [切换到 V4L2 模式](../01_multimedia_api/02_mode_switch.md)。

### 2. 生成 mesh 二进制

`mesh/` 目录提供对应常用相机的 JSON 配置：

| 配置 | 输入尺寸 | 相机 |
| --- | --- | --- |
| `gdc_672_crop_1080p.json` | 1920 x 1080 | sc233hgs |
| `gdc_672_crop_1536p.json` | 1920 x 1536 | isx031 |
| `gdc_672_crop_5mp.json` | 2592 x 1944 | og05d1s |

镜像内含生成工具源码，编译后按 JSON 生成 bin：

```bash
cd /app/multimedia_samples/sample_gdc/2-generate_bin
gcc -O0 -o generate_bin generate_bin.c gdc_json_parser.c \
    -I/usr/hobot/include -I/usr/include/cjson/ -L/usr/hobot/lib -lvpf -lvio -lcam -lhbmem
./generate_bin -c /app/multimedia_v4l2/sample_v4l2_bpu/mesh/gdc_672_crop_5mp.json -o gdc672_5mp.bin
```

### 3. 释放 DRM master

桌面环境运行时先执行 `systemctl isolate multi-user.target`（见 [sample_v4l2_drm](./05_sample_v4l2_drm.md)）。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_v4l2/sample_v4l2_gdc_bpu_drm
make
```

## 运行

### 程序运行方法

```bash
cd /app/multimedia_v4l2/sample_v4l2_gdc_bpu_drm
./v4l2_gdc_bpu_drm -d /dev/video0 --gdc-mesh gdc672_5mp.bin --gdc-in 2592x1944 --seconds 15
```

`--gdc-mesh` 为必填参数；`--gdc-in` 须与相机实际输出一致。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `--gdc-mesh` | GDC mesh bin 文件，必填 |
| `--gdc-in` | GDC 输入尺寸，`WxH` 形式，与相机输出一致 |
| `-m` / `-l` | 模型文件、标签文件，默认同 [sample_v4l2_bpu](./06_sample_v4l2_bpu.md) |
| `--frames` / `--seconds` | 帧数或运行秒数 |
| `--score` / `--nms` | 检测分数阈值、NMS 阈值 |
| `--no-osd` | 关闭 OSD 叠加 |

### 运行效果

og05d1s 模组（2592 x 1944 @ 30 fps），GDC 场景表 `cim4-0 → isp0-4 → gdc0-0 → video`，运行 15 秒：

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_gdc_bpu_drm# ./v4l2_gdc_bpu_drm -d /dev/video0 --gdc-mesh gdc672_5mp.bin --gdc-in 2592x1944 --seconds 15
capture: /dev/video0 zero-copy NV12 672x672 (mesh gdc672_5mp.bin, in 2592x1944)
DRM: using /dev/dri/card0 (hobot-drm)
DRM: crtc 31, 6 planes; video 35, spare video 44 71 80, overlay 62 53
...（省略，DRM 连接器与模式信息）
DRM display initialized ok: connector 161, crtc 31, plane 35, 1920x1080
drm: 1920x1080, video 1080x1080 at (420,0) scale 1.607
DRM plane geometry: src 672x672 -> dst 1080x1080 @ (420,0) within 1920x1080 output (letterbox: remainder is black)
DRM overlay ok: 1920x1080 @ (0,0) on plane 62
...（省略，检测输出）
frame 450: 30.0 fps display, 449 inferred, 0 dets
summary: 450 displayed, 29.98 fps display, 450 inferred, 33.4 ms/frame (GDC->BPU->DRM, zero-copy)
DRM display deinit ok
```

- `capture:` 行确认节点输出已是 GDC 后的 672 x 672，mesh 输入为 2592 x 1944。
- 672 x 672 视频按显示能力放大到 1080 x 1080 居中显示，两侧黑边为 letterbox。
- `summary` 同时给出显示帧率（29.98 fps，跟随相机 30 fps）与单帧推理耗时（含 GDC 输出直供 BPU 的零拷贝路径）。
- 检测框画在 OSD overlay 平面（plane 62），视频缓冲不被写入。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `S_EXT_CTRLS(GDC_ATTR)` 返回 `Invalid argument` | 场景表未经过 GDC 实体 | 按"前置条件"重载带 GDC 的 `scene_table` |
| 画面比例异常 | mesh JSON 的输入尺寸与相机实际输出不一致 | 选用对应分辨率的 mesh 配置并如实传 `--gdc-in` |
| DRM 初始化失败 | 桌面占用 DRM master | `systemctl isolate multi-user.target` 后重试 |
| 与拼接示例切换后节点格式异常 | GDC 场景表下节点不再枚举离散 NV12 帧尺寸 | 换回不带 GDC 的场景表再跑依赖格式枚举的示例（如拼接） |
