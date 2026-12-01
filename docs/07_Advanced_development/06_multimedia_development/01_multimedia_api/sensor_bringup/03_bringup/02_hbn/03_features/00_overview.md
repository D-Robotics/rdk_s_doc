---
sidebar_position: 0
title: "功能专题总览"
description: "Camera 模组点亮之后的功能级专题索引，当前收录多路 Camera 及与 Lidar 同步"
---

# 功能专题总览

## 范围

本章节收录以 Camera 模组点亮为基础、面向具体功能场景的配置与调试专题，模组点亮流程见 [HBN Camera 调试总览](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/overview)。各篇相互独立，按项目需要选读。

## 文档组成

- [EMB DATA接收解析](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/features/emb_data)：EMB DATA（MIPI CSI-2 Embedded Data，0x12）及图像内嵌 EMB 的硬件支持、接入与解析方案，含 `hb_cam_get_data` / `hb_cam_parse_embed_data` 接口用法。
- [多路 Camera 及与 Lidar 同步](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/hbn/features/multi_camera_lidar_sync)：基于 LPWM 模块的 Camera 触发与曝光同步机制，以及通过 ETH PPS 与 Lidar 同步的典型方案，内容含软件抽象、硬件通路、同步方案、快速示例与常见问题。
