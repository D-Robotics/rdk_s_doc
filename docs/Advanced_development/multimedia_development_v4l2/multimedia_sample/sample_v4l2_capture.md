---
sidebar_position: 2
title: "sample_capture 使用说明"
description: "最小抓帧示例：交互式从采集节点抓帧落盘，支持驱动分配（mmap）与 hbmem 两种缓冲方式"
---

# sample_capture 使用说明

## 功能概述

`sample_capture` 打开一个 V4L2（Video4Linux2）采集节点并持续出流，在命令提示符下按需抓帧：`g` 抓 1 帧，`l` 连续抓 12 帧并报告这一组的帧率。默认由驱动分配缓冲（mmap 模式），`-m 1` 改为由用户态 hbmem 分配并以 dmabuf 导入采集节点，缓冲携带 `share_id`，供需要共享标识的下游模块使用。节点从启动起持续出流，停在提示符时已完成的帧被归还驱动，每次抓帧先丢弃队列中的旧帧，保证第一个文件是新帧。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[ISP / CIM]
    B --> C[v4l2 采集节点]
    C --> D[mmap 或 hbmem 缓冲]
    D --> E[当前目录下的帧文件]
```

每帧一个文件，写在运行时的当前目录，命名为 `video_<节点号>_<宽>x<高>_<帧序号>_<时间戳>.<nv12|raw>`。文件名中的时间戳是 vb2 缓冲的单调时钟时间（ns）。扩展名取自节点 `G_FMT` 的实际格式：经 ISP 输出 NV12 的节点为 `.nv12`，其他（sensor RAW 或 CIM 直出）为 `.raw`。

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples_v4l2/sample_capture`，代码结构如下：

```shell
── sample_capture
   ├── sample_capture.c   # 示例主程序：参数解析、命令提示符、抓帧与落盘
   ├── Makefile           # 引用上级 Makefile.in，链接 libhbmem
   └── sample_capture     # make 生成的可执行文件
```

采集节点的打开、出队、归还与关闭在公共封装 `../common/v4l2_video_capture.c` 中：`v4l2_video_capture_open_mmap()` 为驱动分配模式，`v4l2_video_capture_open_hbmem()` 为 hbmem dmabuf 模式，两种模式的差异见 [缓冲区管理与零拷贝](../multimedia_api/buffer.md)。

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples_v4l2/sample_capture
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
sh script/switch_scene.sh -s 0                          # 内置场景表 0：CIM 直出，不经 ISP 与 GDC，节点输出 Sensor 原始格式
```

`sample_capture` 验证时使用内置场景表 0，因此用 `switch_scene.sh -s 0` 代替其他示例的 `sh script/scene_preset.sh gdc_disable`（T1，每路经 ISP 输出 NV12）；两种场景的区别见 [场景指定](./overview.md#场景指定)。

#### 更换验证环境

- 根据自己的实际情况接线：GMSL 解串器端口与 MIPI 接口的对应关系、Sensor 模组的接法见 [硬件使用指南](./overview.md#硬件使用指南)。
- 切换到 V4L2 模式：卸载 HBN 驱动、加载 V4L2 驱动并启动 `isp_service` 的步骤见 [切换到 V4L2 模式](../multimedia_api/mode_switch.md)。
### 程序运行方法

```shell
cd /app/multimedia_samples_v4l2/sample_capture
./sample_capture -d 6            # 驱动分配（mmap）模式
./sample_capture -d 6 -m 1       # hbmem 分配（dmabuf 导入）模式
```

进入 `Command:` 提示符后输入命令：`g` 抓 1 帧，`l` 抓 12 帧，`h` 打印命令列表，`q` 退出。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d N` | 采集节点 `/dev/videoN` 的编号，必填 |
| `-s 0\|1` | `1`（默认）把抓到的帧保存为文件，`0` 只抓不存 |
| `-m 0\|1` | `0`（默认）驱动分配 MMAP 缓冲，`1` 用户态 hbmem 缓冲 |

`-s` 与 `-m` 只接受 `0` 或 `1`，其他值报 `<参数> expects 0 or 1` 并退出。退出码：抓到至少 1 帧且没有写文件失败为 0，否则为 1。

### 运行效果

og05d1s 双目模组（2592 x 1944 @ 30 fps），驱动分配模式，依次执行 `l`、`l`、`g`、`q`：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture# ./sample_capture -d 6
capture: /dev/video6 NV12 2592x1944 stride=2592 sizeimage=7558272 bufs=6 mode=MMAP(driver) save=1
buf0: fd=5 share_id=-1 phys=0x404eb0000 virt=0xffffa1be0000
...（省略，共 6 个缓冲）
frame 1: idx=0 share_id=-1 size=7558272 -> video_6_2592x1944_0001_135649644073000.nv12
...（省略）
burst: 12 frames, 30.03 fps
...（省略，第二次 l 的 12 帧）
burst: 12 frames, 30.00 fps
frame 25: idx=0 share_id=-1 size=7558272 -> video_6_2592x1944_0025_135650443642000.nv12
quit
summary: 25 frames grabbed, 25 saved, 188956800 bytes
```

- `capture:` 行给出节点协商后的格式、stride、每帧字节数、缓冲数与缓冲模式；`mode=MMAP(driver)` 为驱动分配模式，`share_id=-1` 表示缓冲不带共享标识。
- `burst:` 行是 `l` 命令这一组 12 帧的实测帧率，应接近 sensor 标称帧率。
- `summary:` 行给出总帧数、保存数与总字节数；本例每帧 7 558 272 字节（2592 x 1944 x 1.5），25 帧共 188 956 800 字节，落盘前确认当前目录所在分区有足够空间。

hbmem 模式（`-m 1`），执行 `l`、`q`：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture# ./sample_capture -d 6 -m 1
capture: /dev/video6 NV12 2592x1944 stride=2592 sizeimage=7558272 bufs=6 mode=DMABUF(hbmem) save=1
buf0: fd=5 share_id=177 phys=0x465700000 virt=0xffff8b720000
...（省略）
frame 1: idx=0 share_id=177 size=7558272 -> video_6_2592x1944_0001_135720644395000.nv12
...（省略）
burst: 12 frames, 30.00 fps
quit
summary: 12 frames grabbed, 12 saved, 90699264 bytes, last burst 12 frames at 30.00 fps
```

`mode=DMABUF(hbmem)` 且每个缓冲带有 `share_id`（本例 177 到 182），即进入 hbmem 共享路径。该模式在 5.3.0 镜像默认的 `mops=ion` 设置下即可运行，不需要改为 `mops=dma`。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `STREAMON: Remote I/O error` | 该路相机链路未起：sensor 未绑定、GMSL serializer 不应答等 | 用 `v4l2-ctl -d /dev/videoN --stream-mmap --stream-count=3` 复现，再看 `dmesg` 中该 sensor 的 `s_stream` 日志；按 [切换到 V4L2 模式](../multimedia_api/mode_switch.md) 重新加载 sensor 驱动并检查硬件连接 |
| `S_FMT: Invalid argument` | `-d` 指向的不是视频采集节点（如 `-meta` 节点、`wave5` 编解码节点），或该节点尚未建立格式 | 用 `cat /sys/class/video4linux/videoN/name` 确认节点名为 `vs-videoN` |
| 文件扩展名是 `.raw` | 场景表让该路由 CIM 直出，节点输出 sensor 原始格式而不是 NV12 | 需要 NV12 时换用经 ISP 输出的场景，见 [示例代码介绍](./overview.md#场景指定) |
| `getframe: Connection timed out` | 起流后 3 s 内没有帧到达 | 检查链路；起流后首帧最长约 1.2 s 到达，重试一次 |
