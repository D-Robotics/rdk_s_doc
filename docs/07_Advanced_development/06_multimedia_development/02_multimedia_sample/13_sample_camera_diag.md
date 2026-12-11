---
sidebar_position: 13
title: "sample_camera_diag 使用说明"
description: "相机诊断示例：注册相机事件回调、列举诊断节点并演示故障注入，用于验证相机链路诊断通路"
---

# sample_camera_diag 使用说明

## 功能概述

`sample_camera_diag`（`camera_event_callback`）验证相机框架的诊断（diag）通路：注册相机事件回调、启动取流、枚举当前相机配置下的诊断节点，并可按诊断 ID 或设备类型注入软/硬故障，观察回调是否上报。用于相机链路问题定位与诊断功能的自测试。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[VIN 采集]
    B --> C[cam_diag 诊断框架]
    C --> D[故障注入<br/>des/poc/ser/snr/txs]
    D --> E[事件回调上报]
    C --> F[诊断信息 dump]
```

## 代码位置及目录结构

示例源码路径为 `/app/multimedia_samples/sample_camera_diag/camera_event_callback`，代码结构如下：

```shell
── sample_camera_diag
   └── camera_event_callback
       ├── camera_event_callback.c   # 示例主程序
       └── Makefile
```

## 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples/sample_camera_diag/camera_event_callback
make
```

## 运行

### 程序运行方法

`-m` 取值按相机所接的 mipi host（S100 为 4，S600 为 0）：

```bash
cd /app/multimedia_samples/sample_camera_diag/camera_event_callback
./camera_event_callback -s 16 -l 1 -m 4 -w 15      # S100（mipi host 4）
./camera_event_callback -s 16 -l 1 -m 0 -w 15      # S600（mipi host 0）
```

### 程序参数选项说明

执行 `./camera_event_callback -h` 可以获得帮助信息和 Camera 列表（列表随镜像版本变化，以板端实际输出为准）。

| 参数 | 含义 |
| --- | --- |
| `-s` | Camera 索引，必填 |
| `-l` | GMSL Camera 的 Link Port，0:A 1:B 2:C 3:D，须与实际接线一致 |
| `-m` | GMSL Camera 接入的 MIPI RX |
| `-d` | 注入指定的诊断 ID（十六进制），缺省为自动遍历 |
| `-t` | 按设备类型过滤（`list` 或 `inject`）：`des`/`poc`/`ser`/`snr`/`txs`，默认全部 |
| `-w` | 等待回调的最长秒数，默认 20 |
| `-h` | 显示帮助信息 |

### 运行效果

以 sc233hgsstd 相机为例（S100，解串器接在 mipi_rx 4 的 link 1；S600 上对应 `-m 0`）：

```shell
root@ubuntu:/app/multimedia_samples/sample_camera_diag/camera_event_callback# ./camera_event_callback -s 16 -l 1 -m 4 -w 15
2026/12/11 13:17:23.315 !INFO [main][0715]sensor_index=16 name=sc233hgsstd-30fps config=linear_1920x1080_raw12_30fps_4lane.c
2026/12/11 13:17:23.316 !INFO [create_camera_node][0191]hbn_camera_set_event_callback registered
2026/12/11 13:17:24.115 !INFO [start_camera_stream][0398]hbn_camera_start ok
2026/12/11 13:17:24.115 !INFO [start_camera_stream][0401]wait 5 seconds for diag monitor ready ...
2026/12/11 13:17:29.115 !INFO [run_fault_inject_demo][0593]prepare diag inject ...
2026/12/11 13:17:29.115 !INFO [list_diag_nodes_from_dump][0481]diag nodes (all types):
2026/12/11 13:17:29.115 ERROR [list_diag_nodes_from_dump][0504]current camera config has no diag
2026/12/11 13:17:29.115 !WARN [main][0765]fault inject finished without callback
2026/12/11 13:17:44.116 !INFO [main][0772]done, total callback count=0
```

输出说明：

- `hbn_camera_set_event_callback registered`：事件回调注册成功。
- `hbn_camera_start ok`：相机取流启动成功，随后等待诊断监控就绪（5 秒）。
- `current camera config has no diag`：当前镜像的 `vp_sensors` 相机配置未定义诊断节点，因此无诊断可列举、无故障可注入（见下方常见问题）。

## 常见问题

### 提示 `current camera config has no diag`

**现象**：程序完成回调注册与取流启动，但列举诊断节点时报 `current camera config has no diag`，`total callback count=0`。

**原因**：诊断节点由相机配置（`vp_sensors` 下对应 sensor 的配置文件）定义；当前镜像的相机配置均未包含诊断节点定义。

**解决**：属当前镜像的配置现状；验证回调通路本身（注册、取流、等待）以本示例输出为准。配置了诊断节点的相机接入后，同一命令即可列举节点并注入故障。

### `hbn_deserial_attach_to_vin failed`

**现象**：使用双目模组（如 og05d1sstd 双目）的单目索引启动时报错退出。

**原因**：双目模组两颗 sensor 共用一个 GMSL link，须同时挂载两路后 VIN 才能关联；本示例一次只配置一路。

**解决**：改用单目模组（如 sc233hgsstd）验证；双目模组的多路验证参考 [sample_isp 的 get_multi_isp_data](./03_sample_isp.md)。
