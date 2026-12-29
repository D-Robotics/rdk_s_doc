---
sidebar_position: 6
title: "sample_capture_bpu 使用说明"
description: "推理示例：采集帧经 CPU 缩放到 224 x 224 后送 BPU 运行 MobileNetV2 分类，逐帧打印 Top-5 结果"
---

# sample_capture_bpu 使用说明

## 功能概述

`sample_capture_bpu` 以 V4L2 采集节点为帧源运行 MobileNetV2 图像分类。采集固定使用 hbmem dmabuf 模式。每帧由 CPU（NEON 指令加 OpenMP 并行，`common/resize.cpp`）缩放到模型输入尺寸 224 x 224，写入一块 hbmem 缓冲，刷缓存后把该缓冲的虚拟地址、物理地址直接交给 BPU（Brain Processing Unit）推理，缩放结果到模型输入之间没有额外拷贝。每帧的 Top-5 类别与分数打印到终端，不上屏。程序运行到 Ctrl-C 为止。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[v4l2 采集节点<br/>hbmem 缓冲]
    B --> C[CPU 缩放<br/>NV12 224x224]
    C --> D[BPU 推理<br/>MobileNetV2]
    D --> E[终端 Top-5 结果]
```

推理模块 `common/bpu_mobilenetv2.c` 复制自 `/app/multimedia_samples/sample_pipeline/single_3dgpu_bpu/` 的同名文件，模型文件由 `hobot-models-basic` 包提供：RDK S100 为 `/opt/hobot/model/s100/basic/mobilenetv2_224x224_nv12.hbm`，RDK S600 为 `/opt/hobot/model/s600/basic/mobilenetv2_224x224_nv12.hbm`，编译时按 `/sys/class/boardinfo/soc_name` 选定其一。

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples_v4l2/sample_capture_bpu`，代码结构如下：

```shell
── sample_capture_bpu
   ├── sample_capture_bpu.c   # 示例主程序
   ├── Makefile               # 编译主程序与 ../common 下的采集、缩放、推理模块，链接 libhbmem、libdnn、libhbucp
   ├── *.o                    # make 留下的目标文件：sample_capture_bpu.o、bpu_mobilenetv2.o、v4l2_video_capture.o、resize.o
   └── sample_capture_bpu     # make 生成的可执行文件
```

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples_v4l2/sample_capture_bpu
make
```

Makefile 读取 `/sys/class/boardinfo/soc_name` 决定模型路径，该文件只在开发板上存在，离开板端编译会报 `SOC_NAME is empty!!!`。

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
cd /app/multimedia_samples_v4l2/sample_capture_bpu
./sample_capture_bpu -d 6
```

程序持续推理，Ctrl-C 停止后打印统计。

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-d N` | 采集节点 `/dev/videoN` 的编号，默认 0 |

采集分辨率取节点的协商结果，不需要与模型输入一致，缩放由程序完成。

### 运行效果

og05d1s 双目模组（2592 x 1944 @ 30 fps），运行 12 s 后 Ctrl-C：

```shell
root@drobot:/app/multimedia_samples_v4l2/sample_capture_bpu# ./sample_capture_bpu -d 6
[VP]: log level = 3
[HPL]: log level = 3
[UCPT]: log level = 6
capture: /dev/video6 NV12 2592x1944 stride=2592
[INFO] BPU model loaded: mobilenetv2_224x224_nv12 (input: 224x224, outputs: 1)
model: /opt/hobot/model/s100/basic/mobilenetv2_224x224_nv12.hbm
frame 1: hourglass(0.306) fountain(0.171) shower curtain(0.072) water bottle(0.067) cocktail shaker(0.055)
frame 2: shower curtain(0.191) bucket, pail(0.184) water bottle(0.044) breastplate, aegis, egis(0.041) poncho(0.032)
...（省略，每帧一行）
frame 332: safety pin(0.097) gasmask, respirator, gas helmet(0.094) padlock(0.047) water bottle(0.043) umbrella(0.038)
summary: 332 frames, 332 inferred, 30.07 fps, 2.7 ms/frame (resize 1.5, infer 1.2)
[INFO] BPU model released
```

- 前 3 行是推理库的日志级别设置，`[INFO] BPU model loaded` 行确认模型已加载到 BPU。
- 每帧一行，列出得分最高的 5 个类别（ImageNet 1000 类标签）与分数，按分数降序。
- 每处理 30 帧打印一次累计的单帧耗时，格式为 `30 frames: 3.4 ms/frame (resize 1.5, infer 1.9)`；`summary` 行给出总帧数、推理帧数、整机帧率与平均单帧耗时（缩放与推理分列）。本例单帧 2.7 ms 远小于 33.3 ms 的帧周期，整机帧率由相机决定。
- 程序每轮先等待新帧再丢弃已排队的旧帧，处理跟随相机实时进行，不回放积压。
- ISP 自动曝光约需 1 s 收敛，起流后前 30 帧左右画面偏亮，分类结果不稳定，属正常现象。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `S_FMT: Invalid argument` 后 `capture open failed` | `-d` 指向的节点不是相机采集节点（如默认 0 在 `v4l2m2m` 模式下是 `wave5` 解码节点） | 用 `cat /sys/class/video4linux/videoN/name` 找到 `vs-videoN` 节点，显式传 `-d N` |
| `capture open failed` 且没有 `S_FMT` 报错 | 该路相机链路未起，或节点编号不存在 | 链路问题见 [sample_capture 使用说明](./sample_v4l2_capture.md) 的常见问题 |
| 编译报 `SOC_NAME is empty!!!` | 在非板端环境编译，读不到 `/sys/class/boardinfo/soc_name` | 在开发板上执行 `make` |
| 前几十帧分类结果跳变 | ISP 自动曝光尚未收敛 | 等 1 s 后再看结果，或丢掉前 30 帧 |
| `model buffer alloc failed` | hbmem 分配失败 | 确认 `hb_mem` 库版本与镜像匹配，重启后重试 |
