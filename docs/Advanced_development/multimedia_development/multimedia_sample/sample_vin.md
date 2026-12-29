---
sidebar_position: 2
title: "sample_vin 使用说明"
description: "sample_vin 使用说明 板端示例使用说明"
---

# sample_vin 使用说明

## 功能概述
`sample_vin` 完成 Camera Sensor 、MIPI CSI 和 CIM 模块的初始化，实现从 vin 模块获取视频帧数据的功能，支持从 VIN 模块获取 Raw 或者 YUV 格式的图像。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[MIPI CSI]
    B --> C[CIM]
    C --> D[VIN 模块]
    D --> E[Raw / YUV 视频帧]
```

### sample_vin 架构说明

`sample_vin` 包含多个示例，每个示例均以子目录形式存在 `/app/multimedia_samples/sample_vin` 下，每个子目录描述如下

| 目录      | 描述 |
| ----------- | ----------- |
| [get_vin_data](#get_vin_data)  | 单路 sensor 获取视频帧示例  |
| [get_multi_vin_data](#get_multi_vin_data)  | 多路 sensor 获取视频帧示例  |

## get_vin_data

### 功能概述

`sample_vin` 完成 Camera Sensor 、MIPI CSI 和 CIM 模块的初始化，实现从 vin 模块获取视频帧数据的功能，支持从 VIN 模块获取 Raw 或者 YUV 格式的图像。

#### 代码位置及目录结构

代码位置：`/app/multimedia_samples/sample_vin/`

目录结构

```shell
/app/multimedia_samples/sample_vin/
└── get_vin_data
    ├── Makefile
    ├── get_vin_data.c
```


### 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples/sample_vin/get_vin_data
make
```

### 运行

#### 程序运行方法

直接执行程序 `./get_vin_data -h` 可以获得帮助信息：

#### 程序参数选项说明

执行命令 `./get_vin_data -h` 可以获得帮助信息和支持的 Camera Sensor 列表。

```shell
root@ubuntu:/app/multimedia_samples/sample_vin/get_vin_data# ./get_vin_data -h
Usage: get_vin_data [OPTIONS]
Options:
  -s <sensor_index>      Specify sensor index
  -l <link_port>         Specify the port for connecting serdes sensors, 0:A 1:B 2:C 3:D
                         For HSMT sensors this is auto-derived from the config's vc_index.
  -m <mipi_rx>           Specify the mipi_rx for connecting serdes/HSMT sensors
  -h                     Show this help message
index: 0  sensor_name: imx219-30fps        config_file:linear_1920x1080_raw10_30fps_1lane.c
index: 1  sensor_name: sc1336_gmsl-30fps   config_file:linear_1280x720_raw10_10fps_2lane.c
index: 2  sensor_name: ar0820std-30fps     config_file:linear_3840x2160_30fps_1lane.c
index: 3  sensor_name: ar0820std-1080p30   config_file:linear_1920x1080_yuv_30fps_1lane.c
index: 4  sensor_name: ovx3cstd-30fps      config_file:linear_1920x1280_yuv_30fps_1lane.c
index: 5  sensor_name: dummy               config_file:dummy_sensor.c
index: 6  sensor_name: sc230ai-30fps       config_file:linear_1920x1080_raw10_30fps_1lane.c
index: 7  sensor_name: sc132gs-30fps       config_file:linear_1088x1280_raw10_30fps_2lane.c
index: 8  sensor_name: isx031_gmsl-30fps   config_file:linear_1920x1536_yuv422_30fps_4lane.c
index: 9  sensor_name: shw3hstd_gmsl-60fps config_file:linear_1920x1536_60fps_1lane.c
...（省略，完整列表以板端 -h 输出为准，与 sample_isp 一致，见 [sample_isp 使用说明](./03_sample_isp.md)）
```

**命令参数说明**：

- `s <sensor_index>`: 该选项用于指定要使用的传感器索引。用户需要提供一个有效的索引值。
- `l <link_port>`: 该选项用于指定 Serdes Sensor 的连接的端口 , Serdes sensor 必须指定。
- `m <mipi_rx>`: 该选项用于指定 Serdes Sensor 连接的 mipi host。
- `h`: 显示帮助信息。

#### 运行效果

以 imx219 sensor 为例，执行 `./get_vin_data -s 0` 。

以连接到 mipi host 2、link port 1 的 ovx3cstd Serdes sensor 为例，则执行 `./get_vin_data -s 4 -m 2 -l 1`。

:::caution 注意
- 非 Serdes sensor 无需设置 link 和 mipi
- link 设定的值是根据 serdes sensor 连接到解串器上的端口而定的，请确保 serdes sensor 接到设定的端口。
- mipi 设定的值是根据 serdes sensor 连接到解串器上的端口所对应的 mipi host 而定的，可参考《[硬件使用指南](./overview.md#硬件使用指南)》
:::

```shell
root@ubuntu:/app/multimedia_samples/sample_vin/get_vin_data# ./get_vin_data -s 0
Using index:0  sensor_name:imx219-30fps  config_file:linear_1920x1080_raw10_30fps_1lane.c
mipi mclk is not configed.
Searching camera sensor on device: /proc/device-tree/soc/vcon@0 i2c bus: 1 mipi rx phy: 0
mipi rx used phy: 00000000
mipi mclk is not configed.
Searching camera sensor on device: /proc/device-tree/soc/vcon@1 i2c bus: 2 mipi rx phy: 1
mipi rx used phy: 00000000
INFO: Found sensor_name:imx219-30fps on mipi rx csi 1, i2c addr 0x10, config_file:linear_1920x1080_raw10_30fps_1lane.c

***************  Command Lists  ***************
 g      -- get single frame
 l      -- get a set frames
 q      -- quit
 h      -- print help message

Command: g
Dumping RAW data: handle 34661, resolution: 1920x1080 (stride: 2400), size: 2592000, frame id: 0, timestamp: 0
Dump image to file(handle_34661_chn0_1920x1080_stride_2400_frameid_0_ts_0.raw), size(2592000) succeeded
```

- g： 获取一帧图像，支持输入多个 g 来连续获取图像，例如输入 gggg ​

```shell
Command: g
Dumping RAW data: handle 34661, resolution: 1920x1080 (stride: 2400), size: 2592000, frame id: 138, timestamp: 1012736827400
Dump image to file(handle_34661_chn0_1920x1080_stride_2400_frameid_138_ts_1012736827400.raw), size(2592000) succeeded
```

- l： 连续获取 12 帧图像，相当于输入 12 个 g ​

```shell
Command: l
Dumping RAW data: handle 34661, resolution: 1920x1080 (stride: 2400), size: 2592000, frame id: 138, timestamp: 1012736827400
Dump image to file(handle_34661_chn0_1920x1080_stride_2400_frameid_138_ts_1012736827400.raw), size(2592000) succeeded
Dumping RAW data: handle 34661, resolution: 1920x1080 (stride: 2400), size: 2592000, frame id: 139, timestamp: 1012769731350
Dump image to file(handle_34661_chn0_1920x1080_stride_2400_frameid_139_ts_1012769731350.raw), size(2592000) succeeded
... ( 省略，总共 Dump 12 帧 ) ...
Dumping RAW data: handle 34661, resolution: 1920x1080 (stride: 2400), size: 2592000, frame id: 995, timestamp: 1040941500225
Dump image to file(handle_34661_chn0_1920x1080_stride_2400_frameid_995_ts_1040941500225.raw), size(2592000) succeeded
```

- q: 退出程序​

```shell
Command: q
quit
```

#### 运行效果说明

执行程序后会获取到如 `handle_34661_chn0_1920x1080_stride_2400_frameid_995_ts_1040941500225.raw` 命名格式的 raw 图像。

## get_multi_vin_data

### 功能概述

`get_multi_vin_data` 支持同时配置多路独立的 video pipeline，每路可指定不同的 sensor 与 SerDes link 端口，多路并发取流并各自 dump 为 Raw/YUV 文件。SerDes/GMSL sensor 共用一个解串器，仅初始化一次。

:::note 双目模组须整体接入
双目模组（如 og05d1sstd，索引 26/27 为左右目）共用一个 GMSL link，两颗 sensor 必须都配置管道才能挂载成功；只配其中一目会报 `The module includes 2 sensors, but only 1 is running` 并退出。
:::

#### 代码位置及目录结构

代码位置：`/app/multimedia_samples/sample_vin/`

目录结构

```shell
/app/multimedia_samples/sample_vin/
└── get_multi_vin_data
    ├── Makefile
    ├── get_multi_vin_data.c
```

### 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples/sample_vin/get_multi_vin_data
make
```

### 运行

#### 程序运行方法

直接执行程序 `./get_multi_vin_data -h` 可以获得帮助信息：

#### 程序参数选项说明

执行命令 `./get_multi_vin_data -h` 可以获得帮助信息和支持的 Camera Sensor 列表。

```shell
root@ubuntu:/app/multimedia_samples/sample_vin/get_multi_vin_data# ./get_multi_vin_data -h
Usage: get_multi_vin_data [Options]
Options:
-c, --config="sensor=id link=port mipi=mipi_rx"
                Configure parameters for each video pipeline, can be repeated up to 6 times.
                sensor   --  Sensor index,can have multiple parameters, reference sensor list.
                link     --  Sensor link port number, serdes sensor must be configured according to the hardware connection, can be set to [0-3] 0:A 1:B 2:C 3:D.
                           For HSMT sensors this is auto-derived from the config's vc_index.
                mipi     --  Specify the mipi_rx for connecting serdes/HSMT sensors
-h, --help      Show help message
Support sensor list:
index: 0  sensor_name: imx219-30fps        config_file:linear_1920x1080_raw10_30fps_1lane.c
index: 1  sensor_name: sc1336_gmsl-30fps   config_file:linear_1280x720_raw10_10fps_2lane.c
index: 2  sensor_name: ar0820std-30fps     config_file:linear_3840x2160_30fps_1lane.c
index: 3  sensor_name: ar0820std-1080p30   config_file:linear_1920x1080_yuv_30fps_1lane.c
index: 4  sensor_name: ovx3cstd-30fps      config_file:linear_1920x1280_yuv_30fps_1lane.c
index: 5  sensor_name: dummy               config_file:dummy_sensor.c
index: 6  sensor_name: sc230ai-30fps       config_file:linear_1920x1080_raw10_30fps_1lane.c
index: 7  sensor_name: sc132gs-30fps       config_file:linear_1088x1280_raw10_30fps_2lane.c
index: 8  sensor_name: isx031_gmsl-30fps   config_file:linear_1920x1536_yuv422_30fps_4lane.c
index: 9  sensor_name: shw3hstd_gmsl-60fps config_file:linear_1920x1536_60fps_1lane.c
...（省略，完整列表以板端 -h 输出为准，与 sample_isp 一致，见 [sample_isp 使用说明](./03_sample_isp.md)）
```

**命令参数说明**：

- `-c, --config="sensor=id link=port mipi=mipi_rx"`: 配置每路 video pipeline，可重复至 6 次。
  - `sensor`: 指定传感器索引。
  - `link`: 指定 Serdes Sensor 的连接端口（0:A 1:B 2:C 3:D），Serdes sensor 必须指定。
  - `mipi`: 指定 Serdes Sensor 连接的 mipi host。
- `h`: 显示帮助信息。

#### 运行效果

以 imx219 sensor 和 ar0820std 4K sensor 为例，执行 `./get_multi_vin_data -c "sensor=0" -c "sensor=2 link=1"` 。

以 imx219 sensor 和连接到 mipi host 2、link port 1 的 ovx3cstd Serdes sensor 为例，执行 `./get_multi_vin_data -c "sensor=0" -c "sensor=4 mipi=2 link=1"` 。

以 og05d1sstd 双目模组（索引 26/27 为左右目）为例，左右目共用同一个解串器 link，需要同时配置两路，执行 `./get_multi_vin_data -c "sensor=26 link=0 mipi=4" -c "sensor=27 link=0 mipi=4"`（`mipi` 取值按相机所接的 mipi host，S100 为 4，S600 为 0）。

:::caution 注意
- 非 Serdes sensor 无需设置 link 和 mipi
- link 设定的值是根据 serdes sensor 连接到解串器上的端口而定的，请确保 serdes sensor 接到设定的端口。
- mipi 设定的值是根据 serdes sensor 连接到解串器上的端口所对应的 mipi host 而定的，可参考《[硬件使用指南](./overview.md#硬件使用指南)》
:::

```shell
Using index:0  sensor_name:imx219-30fps  config_file:linear_1920x1080_raw10_30fps_1lane.c
mipi mclk is not configed.
Searching camera sensor on device: /proc/device-tree/soc/vcon@0 i2c bus: 1 mipi rx phy: 0
mipi rx used phy: 00000000
mipi mclk is not configed.
Searching camera sensor on device: /proc/device-tree/soc/vcon@1 i2c bus: 2 mipi rx phy: 1
mipi rx used phy: 00000000
INFO: Found sensor_name:imx219-30fps on mipi rx csi 1, i2c addr 0x10, config_file:linear_1920x1080_raw10_30fps_1lane.c
Using index:2  sensor_name:ar0820std-30fps  config_file:linear_3840x2160_30fps_1lane.c
Pipeline index 0:
	Sensor index: 0
	Sensor name: imx219-30fps
	Active mipi host: 1
Pipeline index 1:
	Sensor index: 0
	Sensor name: ar0820std-30fps
	Active mipi host: 4
Verbose: 1
vc_index:1
All deserial link info:
	[link_port:0] sc1336_gmsl:0@256
	[link_port:1] ar0820std:5@512
	[link_port:2] sc1336_gmsl:0@256
	[link_port:3] sc1336_gmsl:0@256
deserial_config:29_max96712, des_handle:148274
Dumping RAW data: handle 34661, resolution: 1920x1080 (stride: 2400), size: 2592000, frame id: 1, timestamp: 1317321489925
Dump image to file(handle_34661_chn-1_1920x1080_stride_2400_frameid_1_ts_1317321489925.raw), size(2592000) succeeded
Dumping YUV data: handle 100197, resolution: 3840x2160 (stride: 3840), size: 8294400 + 4147200, frame id: 1, timestamp: 1317379256975
Dump successful: handle_100197_chn1_3840x2160_stride_3840_frameid_1_ts_1317379256975.yuv (size: 256)
```

#### 运行效果说明

执行程序后会获取到 imx219 `handle_34661_chn-1_1920x1080_stride_2400_frameid_1_ts_1317321489925.raw` 命名格式的 RAW 图像 和 ar0820std 对应的 `handle_100197_chn1_3840x2160_stride_3840_frameid_1_ts_1317379256975.yuv` 命名格式的 YUV 图像。

## 常见问题

### 双目模组只配置一目时挂载失败

**现象**：输出 `The module includes 2 sensors, but only 1 is running` 并退出。

**原因**：双目模组两颗 sensor 共用一个 GMSL link，必须同时配置左右目才能挂载。

**解决**：把左右目（如索引 26 与 27）都配上，并使用相同的 `link` 与 `mipi`。

### 提示 `No Camera Sensor found`

**现象**：执行 `./get_vin_data -s <index>` 报 `No Camera Sensor found. Please check if the specified sensor is connected to the Camera interface.`

**原因**：指定的 sensor 未接入开发板，或接入了其他接口（MIPI 直连 / GMSL 端口不匹配）。

**解决**：确认实际接入的 camera 型号与 `-s` 索引对应（可用 `./get_vin_data -h` 查看支持列表）；MIPI 直连 sensor 需接入对应 CSI 接口，GMSL sensor 需指定 `-l <link_port>`。

### GMSL/SerDes sensor 必须指定 link port

**现象**：GMSL sensor 运行报 `[Error] ... is serdes sensor, must config link port according to the hardware connection, can be set to [0-3]`。

**原因**：SerDes sensor 需要知道硬件连接的 link port（0:A 1:B 2:C 3:D）才能与解串器通信。

**解决**：按实际硬件连接指定 `-l 0/1/2/3`。

### 取帧超时或无法取到帧

**现象**：程序运行后 `hbn_vnode_getframe` 返回超时错误，或长时间无输出。

**原因**：sensor 未正常出流（未启动、接线异常）、帧率与配置不匹配、或 mipi_rx 与硬件不符。

**解决**：检查 camera 是否点亮（对比正常运行时的输出日志）、核对 mipi_rx/link_port 与实际接线、确认配置文件中分辨率/帧率与 sensor 匹配。
