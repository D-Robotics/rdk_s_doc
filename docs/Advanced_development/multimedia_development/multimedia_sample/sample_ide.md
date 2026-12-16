---
sidebar_position: 14
title: "sample_ide 使用说明"
description: "spdev 显示链路验证示例：Wayland/DRM 双路径输出颜色测试画面，无显示时自动降级 headless"
---

# sample_ide 使用说明

## 功能概述

`sample_ide` 验证 spdev 显示链路（Wayland/DRM 双路径）：生成 NV12 颜色循环帧并经 spdev 输出到 HDMI/DP 显示器。Wayland 会话可用时优先走 Wayland/EGL 渲染；否则在可取得 DRM master 时走 DRM+GBM；两者都不可用时自动降级为 headless 日志模式，仍执行颜色循环与信息输出，便于无显示设备时验证流程。

```mermaid
flowchart LR
    A[NV12 颜色帧生成] --> B[spdev 显示框架]
    B --> C{环境判断}
    C -->|Wayland 会话可用| D[Wayland / EGL 渲染]
    C -->|DRM master 可用| E[DRM + GBM 直显]
    C -->|都不可用| F[headless 日志模式]
    D --> G[显示器]
    E --> G
```

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples/sample_ide`，代码结构如下：

```shell
── sample_ide
   ├── sample_ide.c   # 示例主程序
   ├── README.md      # 板端说明（与本文内容一致）
   └── Makefile
```

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples/sample_ide
make
```

## 运行

### 程序运行方法

```bash
cd /app/multimedia_samples/sample_ide
./sample_ide                          # HDMI 输出，默认 1920x1080
./sample_ide -o dp -w 1280 -h 720     # DP 输出，帧缓冲 1280x720
```

### 程序参数选项说明

| 参数 | 含义 |
| --- | --- |
| `-o` | 输出端口，`hdmi`（默认）或 `dp` |
| `-w` / `-h` | 帧缓冲宽、高，默认 1920x1080；实际显示分辨率由显示器 EDID 与 Wayland surface 决定 |

### 运行效果

**场景一：HDMI 显示器已连接（root 用户、无 Wayland 会话）**，自动选择 DRM/GBM 路径：

```shell
root@ubuntu:/app/multimedia_samples/sample_ide# ./sample_ide
HDMI mode
2026/12/11 13:15:21.587 !INFO [OpenDisplay][0133]DRM is available, using GBM for rendering.
2026/12/11 13:15:21.688 !INFO [drm_init_config][0723]Initializing HDMI display.
------------------------------------------------------
Plane 0:
  Plane ID: 35
  Src W: 1920
  Src H: 1080
...（省略，逐平面打印能力信息）
```

**场景二：无显示器（HDMI 未连接）**，尝试 DRM/GBM 路径失败后自动降级 headless：

```shell
root@ubuntu:/app/multimedia_samples/sample_ide# ./sample_ide
HDMI mode
2026/12/11 14:14:16.013 !INFO [OpenDisplay][0133]DRM is available, using GBM for rendering.
2026/12/11 14:14:16.022 ERROR [drm_init_config][0702]Failed to initialize DRM: No valid display connectors available.
2026/12/11 14:14:16.022 ERROR [vp_display_init][0787]DRM display initialization failed: No valid display connectors found.
...（省略，降级为 headless 颜色循环与日志输出）
```

- `DRM is available, using GBM for rendering`：Wayland 不可用、DRM master 可获取，进入 DRM/GBM 直显路径。
- 有显示器时程序持续输出颜色循环帧，`Ctrl+C` 退出；无显示器时降级 headless 继续循环。
- 图形会话（桌面）中以桌面用户运行时走 Wayland/EGL 路径。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `Failed to initialize DRM: No valid display connectors available` | HDMI/DP 未连接显示器 | 连接显示器后重试；用 `cat /sys/class/drm/card0-HDMI-A-1/status` 确认连接状态为 `connected`；无显示器时程序自动降级 headless 属预期 |
| DRM 初始化失败（有显示器） | 桌面（gdm/gnome-shell）占用 DRM master | `systemctl stop gdm` 后重试 |
| 无法改变输出分辨率 | `-w`/`-h` 只影响渲染帧大小，实际分辨率由 EDID/spdev 决定 | 如需强制分辨率，在 spdev DRM 初始化中修改 mode |
| 颜色显示不正确 | 线缆或显示器问题 | 更换 HDMI 线缆/接口后重试 |
