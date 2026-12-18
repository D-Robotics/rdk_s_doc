---
sidebar_position: 3
title: "sample_capture_metadata 使用说明"
description: "元数据读取示例：同时出流采集节点与其配对 meta 节点，逐帧打印 vb2 时间戳与 HBTS 硬件时间戳"
---

# sample_capture_metadata 使用说明

## 功能概述

V4L2 相机栈的每个视频采集节点都带一个配对的元数据节点（sysfs 名为 `<采集节点名>-meta`），视频节点出流时每帧同步产生一条 HBTS 元数据记录。`sample_capture_metadata` 同时打开采集节点与配对 meta 节点，逐帧打印视频帧的 vb2 序号与软件时间戳，以及 HBTS 记录中的硬件时间戳，停止后统计帧率与相邻记录的间隔，用于验证多相机时间同步的精度。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 采集节点<br/>vb2 序号与软件时间戳]
    B --> C[配对 meta 节点<br/>HBTS 硬件时间戳]
    B --> D[逐帧打印与统计]
    C --> D
```

HBTS 记录的时间戳都以纳秒计：`ts` 是帧起始中断时刻的单调时钟（CLOCK_MONOTONIC）读数，`sys` 是同一时刻的实时时钟（realtime）读数，`trig` 是最近一次 lpwm 触发脉冲的时刻，`fs` 是帧起始锁存时刻，`fe` 是帧结束采样时刻。多相机对齐以这些硬件时间戳为准，vb2 时间戳是驱动出队时记录的软件时间，只用于对照。

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples_v4l2/sample_capture_metadata`，代码结构如下：

```shell
── sample_capture_metadata
   ├── sample_capture_metadata.c   # 示例主程序
   ├── Makefile
   └── sample_capture_metadata     # make 生成的可执行文件
```

配对 meta 节点由公共封装 `../common/v4l2_meta_capture.c` 的 `v4l2_meta_capture_find_node()` 按采集节点的 sysfs 名自动查找，不需要手工指定。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples_v4l2/sample_capture_metadata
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
```

#### 更换验证环境

- 根据自己的实际情况接线：GMSL 解串器端口与 MIPI 接口的对应关系、Sensor 模组的接法见 [硬件使用指南](./overview.md#硬件使用指南)。
- 切换到 V4L2 模式：卸载 HBN 驱动、加载 V4L2 驱动并启动 `isp_service` 的步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。
### 程序运行方法

```shell
cd /app/multimedia_samples_v4l2/sample_capture_metadata
./sample_capture_metadata -d /dev/video6
```

程序持续运行，Ctrl-C 或 SIGTERM 停止。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d /dev/videoN` | 采集节点设备路径，必填；程序自动定位其配对的 meta 节点 |

### 运行效果

og05d1s 双目模组（2592 x 1944 @ 30 fps），运行 5 s 后 Ctrl-C：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture_metadata# ./sample_capture_metadata -d /dev/video6
video: /dev/video6 NV12 2592x1944 bufs=4 mode=MMAP(driver)
meta: /dev/video7 HBTS bufs=8
[video] /dev/video6 58 135721644481000
[meta] /dev/video7 58 ts=135722370054475 sys=1797567826062903120 trig=135737033325656 fs=135737037720248 fe=135737064972822
[video] /dev/video6 59 135721677810000
[meta] /dev/video7 59 ts=135722403383075 sys=1797567826096231619 trig=135737066651312 fs=135737071076422 fe=135737098298478
...（省略）
video: 134 frames, 30.00 fps (vb2 timestamps)
summary: 134 hbts records, hw dt mean 33.333 ms, max 33.458 ms
```

输出字段说明：

| 字段 | 含义 |
| --- | --- |
| `[video]` 行的第 2、3 列 | vb2 序号（驱动的帧计数）与 vb2 时间戳（ns） |
| `[meta]` 行的第 2 列 | HBTS 记录的帧号（硬件帧计数） |
| `ts` | 帧起始中断时的单调时钟时间戳（ns） |
| `sys` | 同一时刻的实时时钟时间戳（ns） |
| `trig` | 最近一次 lpwm 触发脉冲的时间戳（ns） |
| `fs` / `fe` | 帧起始锁存、帧结束采样的时间戳（ns） |
| `dt` | 相邻 HBTS 记录 `ts` 的间隔，`summary` 行给出均值与最大值 |

- `meta:` 行是程序自动找到的配对节点，本例 `/dev/video6` 配对 `/dev/video7`；节点编号随场景与系统内视频设备变化，以该行为准。
- 30 fps 相机的 `dt` 均值应约为 33.3 ms，最大值与均值接近说明产流均匀。
- 记录数不少于 3 条时 `summary` 行才输出间隔统计，否则只输出 `summary: N hbts records`。
- 路由为 CIM 直出（不经 ISP）的采集节点同样有配对 meta 节点与 HBTS 记录，本次在 isx031 的 `/dev/video4`（配对 `/dev/video5`）上验证。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `S_FMT: Invalid argument` | `-d` 传的是 meta 节点或其他非采集节点 | 改传 `vs-videoN` 视频节点，meta 节点的名字带 `-meta` 后缀 |
| `unexpected meta payload ... this module reads HBTS` | 节点的元数据格式不是 HBTS | 确认镜像为 5.3.0 及以上 |
| `no paired meta node for /dev/videoN` | sysfs 中没有 `<节点名>-meta` | 确认场景已加载且该节点是 `vs-videoN` 采集节点 |
| `dt` 最大值明显偏离均值 | 系统负载高时出流间隔抖动 | 降低负载后重试 |
