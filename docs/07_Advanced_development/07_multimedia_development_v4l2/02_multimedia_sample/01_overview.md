---
sidebar_position: 1
title: "示例代码介绍"
description: "V4L2 示例代码总览：目录结构、编译与运行方法、常见问题"
---

# 示例代码介绍

本章介绍 V4L2 接口的示例代码，覆盖抓帧、元数据读取、编码、显示、BPU 推理与多路拼接等典型链路。示例共用一份采集封装，演示了驱动分配与 hbmem 分配两种缓冲方式在零拷贝链路中的用法。参考示例实现可快速完成功能评测，并在此基础上开发适合自身需求的应用。

## 示例源码目录结构

所有示例随镜像安装在开发板的 `/app/multimedia_v4l2` 目录下，按照功能和场景命名：

```text
.
├── common              # 公共采集封装 v4l2_video_capture.c，供各示例引用
├── Makefile.in         # 编译参数配置
├── sample_codec_mode   # 切换 VPU 的 v4l2m2m 与 mediacodec 设备树模式
├── sample_ffmpeg       # ffmpeg 采集与硬编解码验证脚本
├── sample_gstreamer    # gstreamer 采集与硬编码验证脚本
├── sample_v4l2_bpu     # 采集接 BPU 推理（YOLOv5x）
├── sample_v4l2_capture # 最小抓帧示例
├── sample_v4l2_drm     # 多路采集接 DRM 显示
├── sample_v4l2_encode  # 采集接 VPU 编码
├── sample_v4l2_gdc_bpu_drm # GDC 校正、BPU 推理、DRM 显示全链路
├── sample_v4l2_meta_ts # 元数据节点读取与时间戳解析
└── sample_v4l2_stitch_drm # 多路采集经 HBN STITCH 拼接后显示
```

`sample_v4l2_bpu` 目录下的 `mesh/` 子目录存放 GDC mesh 配置，供 [sample_v4l2_gdc_bpu_drm](./07_sample_v4l2_gdc_bpu_drm.md) 使用。

## 示例使用指南

示例源码随镜像部署在板端，进入对应目录编译后运行，以 `sample_v4l2_capture` 为例：

```text
# 1. 进入源码目录
cd /app/multimedia_v4l2/sample_v4l2_capture

# 2. 编译程序
make

# 3. 运行程序
./v4l2_capture -d /dev/video0 --save /tmp/out.nv12 --save-skip 30
```

`sample_ffmpeg` 与 `sample_gstreamer` 为 shell 脚本，无需编译，直接 `sh` 运行。

运行示例前确认 V4L2 相机链路已就绪（驱动加载、场景表与 `isp_service` 的准备见 [切换到 V4L2 模式](../01_multimedia_api/02_mode_switch.md)）；DRM 显示类示例还需先释放被桌面占用的 DRM master。

多数示例支持 `--hbmem` 参数切换缓冲分配方式：默认为驱动分配（mmap）模式，`--hbmem` 改用 hbmem 分配并经 dmabuf 导入，两种方式的差异见 [缓冲区管理与零拷贝](../01_multimedia_api/05_buffer.md)。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 编译失败 | 板端缺少头文件或库版本不匹配 | 确认镜像为 5.3.0；`make clean` 后重试 |
| `--hbmem` 模式入队失败 | `mops` 为 `ion` | 切换 `mops=dma` 后重载驱动，见 [切换到 V4L2 模式](../01_multimedia_api/02_mode_switch.md) |
| 硬编解码脚本走软件路径 | 无 `wave5-enc` 节点 | 按硬编解码验证确认设备树模式与节点 |
| 拼接示例无输出 | 某路采集无帧 | 单路验证各节点后再组合运行 |
| 相机节点编号与文档示例不一致 | 节点编号随系统内视频设备变化（如 v4l2m2m 模式下 wave5 占用前两个编号） | 以 `cat /sys/class/video4linux/videoN/name` 确认节点身份 |
| DRM 显示示例初始化失败 | 桌面环境占用 DRM master | 先 `systemctl isolate multi-user.target`，跑完恢复 `graphical.target` |
