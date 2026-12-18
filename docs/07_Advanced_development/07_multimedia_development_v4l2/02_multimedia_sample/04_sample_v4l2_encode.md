---
sidebar_position: 4
title: "sample_v4l2_encode 使用说明"
description: "编码示例：采集 NV12 帧送 VPU 编码为 H.264 或 H.265，相机与编码器共享缓冲无 CPU 拷贝"
---

# sample_v4l2_encode 使用说明

## 功能概述

`sample_v4l2_encode` 采集 NV12 帧并送 VPU 编码为 H.264 或 H.265 码流。采集缓冲的 fd 与物理地址直接送入编码器的外部帧缓冲，相机与编码器共享同一块缓冲，帧数据无 CPU 拷贝。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 采集节点]
    B --> C[共享帧缓冲<br/>fd + phys]
    C --> D[VPU 编码器<br/>h264 / h265]
    D --> E[码流文件]
```

本示例走厂商 VPU 驱动（mediacodec 模式）。ffmpeg / gstreamer 的 `wave5` 硬件编解码验证见 [硬编解码验证](./09_sample_codec_verify.md)，两种模式互斥。

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_v4l2/sample_v4l2_encode`，代码结构如下：

```shell
── sample_v4l2_encode
   ├── v4l2_encode.c   # 示例主程序
   ├── v4l2_encode     # 预编译产物
   └── Makefile
```

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_v4l2/sample_v4l2_encode
make
```

## 运行

### 程序运行方法

```bash
cd /app/multimedia_v4l2/sample_v4l2_encode
./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 -w 2592 -h 1944 --kbps 8000
```

:::note 编码尺寸须与采集一致
`-w`/`-h` 必须等于采集节点的实际输出（可用 `v4l2-ctl -d /dev/video0 --get-fmt-video` 查询）。示例启动时会校验 stride：编码宽度与采集 stride 不一致时拒绝运行并提示 `stride 2592 != width 1920, refusing to run as packed`，此时按提示改为实际宽高即可。
:::

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d` | 采集节点 |
| `-o` | 输出码流文件，后缀 `.h264` / `.h265` |
| `--codec` | `h264` 或 `h265` |
| `-w` / `-h` | 编码宽、高，默认 1920 x 1080，须与采集输出一致 |
| `--fps` | 帧率，默认 30 |
| `--kbps` | 目标码率，默认 8000 |
| `--init-qp` | 初始 QP，默认由编码库决定 |
| `--frames` / `--seconds` | 帧数或运行秒数 |
| `--skip` | 起流后丢弃的帧数 |
| `--hbmem` | 使用 hbmem 分配缓冲 |

### 运行效果

H.264，og05d1s 模组 2592 x 1944 @ 30 fps，编码 90 帧：

```shell
root@ubuntu:/app/multimedia_v4l2/sample_v4l2_encode# ./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 -w 2592 -h 1944 --kbps 8000 --frames 90
encoder: H264 2592x1944 30fps 8000kbps zero-copy
rate control: CBR, initial QP from the library
capture: NV12 2592x1944 stride=2592 sizeimage=7558272 mode=MMAP(driver)
[ERROR][][vdi_osal.c:166] ... Component venc_reader isn't ready! Please wait for a moment.
...（省略，起流阶段的 VPU 固件预热日志，不影响编码）
summary: captured=90 encoded=90 bytes=39097832
bitrate: measured 104261 kbps over 90 frames, target 8000 kbps
bitrate misses the target by more than 25%: the rate controller
keeps the stream near its initial QP, adjust --init-qp
```

- `summary` 行确认 90 帧全部采集并编码，输出文件 39 097 832 字节，`ffprobe` 可解析为 h264 2592x1944 码流。
- `venc_reader isn't ready` 是起流阶段 VPU 固件的预热日志，随首帧编码完成即消失，不视为错误。
- 实测码率明显高于目标时的提示见下方常见问题。

H.265 与 hbmem 模式：

```shell
./v4l2_encode -d /dev/video0 -o /tmp/out.h265 --codec h265 -w 2592 -h 1944 --kbps 8000 --frames 90
./v4l2_encode -d /dev/video0 -o /tmp/out.h264 --codec h264 -w 2592 -h 1944 --frames 60 --hbmem
```

H.265 同样输出 `summary: captured=90 encoded=90`；hbmem 模式下 `capture:` 行显示 `mode=DMABUF(hbmem)`。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `stride ... refusing to run as packed` | `-w`/`-h` 与采集实际输出不一致 | 按采集实际宽高传参（本例 2592 x 1944） |
| 实测码率远高于 `--kbps` 目标 | CBR 起始阶段码控保持在初始 QP 附近，未压到目标码率 | 按程序提示调大 `--init-qp`，或接受起始阶段的高码率 |
| 打开编码器失败 | 设备树处于 `v4l2m2m` 模式，厂商 VPU 节点被禁用 | 切回 mediacodec 模式，见 [硬编解码验证](./09_sample_codec_verify.md) |
| `--hbmem` 模式入队失败 | `mops` 为 `ion` | 切换 `mops=dma` 后重载驱动，见 [切换到 V4L2 模式](../01_multimedia_api/02_mode_switch.md) |
