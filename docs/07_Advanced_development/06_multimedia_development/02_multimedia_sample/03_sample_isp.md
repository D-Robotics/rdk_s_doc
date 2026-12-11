---
sidebar_position: 3
title: "sample_isp 使用说明"
description: "sample_isp 使用说明 板端示例使用说明"
---

import DocScope from '@site/src/components/DocScope';

# sample_isp 使用说明

## 功能概述

`sample_isp` 完成 Camera Sensor 、 MIPI CSI 、 CIM 和 ISP 模块的初始化，实现从 ISP 模块获取视频帧数据的功能，支持从 ISP 模块获取 YUV 格式的图像。

```mermaid
flowchart LR
    A[Camera Sensor] --> B[MIPI CSI]
    B --> C[CIM]
    C --> D[ISP]
    D --> E[YUV 视频帧]
```

### sample_isp 架构说明

`sample_isp` 包含多个示例，每个示例均以子目录形式存在 `/app/multimedia_samples/sample_isp` 下，每个子目录描述如下

| 目录      | 描述 |
| ----------- | ----------- |
| [get_isp_data](#get_isp_data)  | 单路 sensor 获取 YUV 视频帧示例  |
| [get_multi_isp_data](#get_multi_isp_data)  | 多路 sensor 同时获取 YUV 视频帧示例  |
| [isp_feedback](#isp_feedback)  | ISP 回灌视频帧示例  |

## get_isp_data

### 功能概述

`get_isp_data` 示例实现单路 sensor 从 ISP 模块获取 YUV 视频帧的功能：完成 Camera Sensor、MIPI CSI、CIM 和 ISP 模块的初始化，通过交互命令获取单帧或多帧 YUV 图像并保存为文件。

### 代码位置及目录结构

`get_isp_data` 相关源码路径为 `/app/multimedia_samples/sample_isp/get_isp_data`，代码结构如下：

```shell
── get_isp_data
   ├── get_isp_data.c
   └── Makefile
```

- Makefile：用于编译程序的 Makefile 文件。
- get_isp_data.c：程序的主要源代码文件。


### 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples/sample_isp/get_isp_data
make
```

### 运行
#### 程序运行方法
直接执行程序 `./get_isp_data -h` 可以获得帮助信息：

#### 程序参数选项说明


执行命令 `./get_isp_data -h` 可以获得帮助信息和支持的 Camera Sensor 列表。

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_isp_data# ./get_isp_data -h
Usage: get_isp_data [OPTIONS]
Options:
  -s <sensor_index>      Specify sensor index
  -o <online>            Specify the connection method from VIN to ISP, 1: online 0: offline, online only use for serdes sensor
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
index: 10 sensor_name: sc233hgs-120fps     config_file:linear_1920x1200_raw10_120fps_4lane.c
index: 11 sensor_name: sc233hgs-30fps      config_file:linear_1920x1200_raw10_30fps_4lane.c
index: 12 sensor_name: sc233hgs_hsmt_vc0   config_file:linear_1920x1200_raw10_30fps_4lane_vc0.c
index: 13 sensor_name: sc233hgs_hsmt_vc1   config_file:linear_1920x1200_raw10_30fps_4lane_vc1.c
index: 14 sensor_name: sc233hgs_hsmt_vc2   config_file:linear_1920x1200_raw10_30fps_4lane_vc2.c
index: 15 sensor_name: sc233hgs_hsmt_vc3   config_file:linear_1920x1200_raw10_30fps_4lane_vc3.c
index: 16 sensor_name: sc233hgsstd-30fps   config_file:linear_1920x1080_raw12_30fps_4lane.c
index: 17 sensor_name: isx031std-30fps     config_file:linear_1920x1536_yuv422_30fps_4lane.c
index: 18 sensor_name: isx031std-30fps-iemb config_file:linear_1920x1536_yuv422_30fps_4lane_iemb.c
index: 19 sensor_name: ovx8bstd-30fps      config_file:linear_3840x2160_raw12_30fps_4lane.c
index: 20 sensor_name: ovx8bstd-30fps-eemb config_file:linear_3840x2160_raw12_30fps_4lane_eemb.c
index: 21 sensor_name: ovx8bstd-30fps-eemb config_file:linear_3840x2160_raw12_30fps_4lane_iemb.c
index: 22 sensor_name: ar0145std-45fps-eemb config_file:ar0145std_linear_2560x800_yuv_45fps_4lane_eemb.c
index: 23 sensor_name: ar0145std-45fps-iemb config_file:ar0145std_linear_2560x800_45fps_4lane_iemb.c
index: 24 sensor_name: pk9210kstd-30fps    config_file:linear_1920x1080_raw12_30fps_1lane_left.c
index: 25 sensor_name: pk9210kstd-30fps    config_file:linear_1920x1080_raw12_30fps_1lane_right.c
index: 26 sensor_name: og05d1sstd-30fps    config_file:linear_2592x1944_raw12_30fps_left.c
index: 27 sensor_name: og05d1sstd-30fps    config_file:linear_2592x1944_raw12_30fps_right.c
```

Camera 列表随镜像版本变化，请以板端 `-h` 实际输出为准。

**命令参数说明**：

- `s <sensor_index>`: 该选项用于指定要使用的传感器索引。用户需要提供一个有效的索引值。
- `o <online>`: 该选项用于指定 VIN 到 ISP 的连接方式，1: online 0: offline；online 模式仅用于 Serdes Sensor，可选参数，默认是 offline 模式。
- `l <link_port>`: 该选项用于指定 Serdes Sensor 的连接端口，0:A 1:B 2:C 3:D，Serdes Sensor 必须指定；对于 HSMT Sensor，该值会根据配置文件的 vc_index 自动推导。
- `m <mipi_rx>`: 该选项用于指定 Serdes/HSMT Sensor 连接的 mipi_rx。
- `h`: 显示帮助信息。

#### 运行效果

以 imx219 sensor 为例，执行 `./get_isp_data -s 0` 。

以连接到 mipi host 2、link port 1 的 ovx3cstd Serdes sensor 为例，则执行 `./get_isp_data -s 4 -m 2 -l 1`。

:::caution 注意
- 非 Serdes sensor 无需设置 link 和 mipi
- link 设定的值是根据 serdes sensor 连接到解串器上的端口而定的，请确保 serdes sensor 接到设定的端口。
- mipi 设定的值是根据 serdes sensor 连接到解串器上的端口所对应的 mipi host 而定的，可参考《[硬件使用指南](./01_overview.md#硬件使用指南)》
- mipi host 的可用编号与硬件设计相关，以开发板实际为准
:::

<DocScope products="RDK S100">

以 sc233hgsstd 相机（GMSL 模组，接在 mipi_rx 4 的 link 1）为例，执行 `./get_isp_data -s 16 -l 1 -m 4`。

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_isp_data# ./get_isp_data -s 16 -l 1 -m 4
Using index:16  sensor_name:sc233hgsstd-30fps  config_file:linear_1920x1080_raw12_30fps_4lane.c
Deserial[4] link info:
	[link_port:0] sc1336_gmsl:0@256
	[link_port:1] sc233hgsstd:0@512
	[link_port:2] sc1336_gmsl:0@256
	[link_port:3] sc1336_gmsl:0@256

INFO: ISP channel info:
    input info: [mipi_rx: 4] [is_online: 0]
    isp channel info: [hw_id: 0] [slot_id: 5]
deserial_config:,29,max96712, des_handle:82738

***************  Command Lists  ***************
 g      -- get single frame
 l      -- get a set frames
 q      -- quit
 h      -- print help message

Command: g
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 3, timestamp: 716391435775, sys_timestamp: 1796965552717303500

Command: q
quit
```

</DocScope>

<DocScope products="RDK S600">

以 sc233hgsstd 相机（GMSL 模组，接在 mipi host 0 的 link 1）为例，执行 `./get_isp_data -s 16 -m 0 -l 1`。

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_isp_data# ./get_isp_data -s 16 -m 0 -l 1
Using index:16  sensor_name:sc233hgsstd-30fps  config_file:linear_1920x1080_raw12_30fps_4lane.c
Deserial[0] link info:
	[link_port:0] sc1336_gmsl:0@256
	[link_port:1] sc233hgsstd:0@512
	[link_port:2] sc1336_gmsl:0@256
	[link_port:3] sc1336_gmsl:0@256

INFO: ISP channel info:
    input info: [mipi_rx: 0] [is_online: 0]
    isp channel info: [hw_id: 0] [slot_id: 5]
deserial_config:,29,max96712, des_handle:82738

***************  Command Lists  ***************
 g      -- get single frame
 l      -- get a set frames
 q      -- quit
 h      -- print help message

Command: g
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 1, timestamp: 10923415435400, sys_timestamp: 1796969190189199176

Command: q
quit
```

</DocScope>


- g： 获取一帧图像，支持输入多个 g 来连续获取图像，例如输入 gggg ​

```shell
Command: g
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 197145649052
```

- l： 连续获取 12 帧图像，相当于输入 12 个 g ​

```shell
Command: l
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 1, timestamp: 197178981635
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 355, timestamp: 208978985224
... ( 省略，总共 Dump 12 帧 ) ...
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 394, timestamp: 210278982766
handle 100197 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 395, timestamp: 210312316183
```

- q: 退出程序​

```shell
Command: q
quit
```

执行程序后会获取到如 `handle_100197_isp_chn0_1920x1080_stride_1920_frameid_3_ts_716391435775.yuv` 命名格式的 YUV 图像。

## get_multi_isp_data

### 功能概述

`get_multi_isp_data` 示例同时创建多路（最多 6 路）ISP 管道获取 YUV 视频帧：每路独立指定 Camera 索引、Link Port 与 MIPI RX，共享一次解串器初始化，适合多相机系统的链路验证。

:::note 双目模组须整体接入
双目模组（如 og05d1sstd，索引 26/27 为左右目）共用一个 GMSL link，两颗 sensor 必须都配置管道才能挂载成功；只配其中一目会报 `The module includes 2 sensors, but only 1 is running` 并退出。
:::

### 代码位置及目录结构

`get_multi_isp_data` 相关源码路径为 `/app/multimedia_samples/sample_isp/get_multi_isp_data`，代码结构如下：

```shell
── get_multi_isp_data
   ├── get_multi_isp_data.c   # 程序的主要源代码文件
   └── Makefile               # 用于编译程序的 Makefile 文件
```

### 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples/sample_isp/get_multi_isp_data
make
```

### 运行

#### 程序运行方法

执行 `./get_multi_isp_data -h` 可以获得帮助信息和支持的 Camera 列表。

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_multi_isp_data# ./get_multi_isp_data -h
Usage: get_multi_isp_data [Options]
Options:
-c, --config="sensor=id link=port mipi=mipi_rx online=0|1"
		Configure parameters for each isp pipeline, can be repeated up to 6 times.
		sensor   --  Sensor index,can have multiple parameters, reference sensor list.
		link     --  Sensor link port number, serdes sensor must be configured according to the hardware connection, can be set to [0-3] 0:A 1:B 2:C 3:D.
		           For HSMT sensors this is auto-derived from the config's vc_index.
		mipi     --  Specify the mipi_rx for connecting serdes/HSMT sensors
		online   --  Connection method from VIN to ISP, 1: online 0: offline(default).
		           Online is only supported on mipi_rx 0-3; a stereo module on one link only supports offline.
-h, --help	Show help message
```

**命令参数说明**：

- `-c`: 配置一路 ISP 管道，可重复指定最多 6 组
  - `sensor`：Camera 索引
  - `link`：GMSL Camera 的 Link Port，0:A 1:B 2:C 3:D，须与实际接线一致
  - `mipi`：GMSL Camera 接入的 MIPI RX
  - `online`：VIN 到 ISP 的连接方式，1: online 0: offline（默认）；online 仅 mipi_rx 0-3 支持，同一 link 上的双目模组仅支持 offline
- `-h`: 显示帮助信息

#### 运行效果

三路 Camera（og05d1sstd 双目左/右目 + sc233hgsstd）同时取帧，`mipi` 取值按相机所接的 mipi host（S100 为 4，S600 为 0）：

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/get_multi_isp_data# ./get_multi_isp_data -c "sensor=26 link=0 mipi=4 online=0" -c "sensor=27 link=0 mipi=4 online=0" -c "sensor=16 link=1 mipi=4 online=0"
Using index:26  sensor_name:og05d1sstd-30fps  config_file:linear_2592x1944_raw12_30fps_left.c
Using index:27  sensor_name:og05d1sstd-30fps  config_file:linear_2592x1944_raw12_30fps_right.c
Using index:16  sensor_name:sc233hgsstd-30fps  config_file:linear_1920x1080_raw12_30fps_4lane.c
Pipeline index 0:
	Sensor index: 26
	Sensor name: og05d1sstd-30fps
	Active mipi host: 4
	Online: 0
...（省略 Pipeline index 1/2 的同类信息）
Deserial[4] link info:
	[link_port:0] og05d1sstd:0@512+og05d1sstd:1@512
	[link_port:1] sc233hgsstd:0@512
	[link_port:2] no sensor
	[link_port:3] no sensor
deserial_config:29_max96712, des_handle:213810
Created deserial for mipi_rx=4, des_fd=213810

 g	-- get single frame
 l	-- get a set frames
 q	-- quit
 h	-- print help message

Pipeline 1: handle 231269 isp dump yuv 2592x1944(stride:2592), buffer size: 5038848 + 2519424 frame id: 1, timestamp: 755118513925, sys_timestamp: 1796965591444381650
Pipeline 2: handle 362341 isp dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 1, timestamp: 755107787750, sys_timestamp: 1796965591433655850
```

- `Deserial[4] link info` 给出该解串器 4 个 link 上的 Camera 识别结果，双目模组显示为 `og05d1sstd:0@512+og05d1sstd:1@512`。
- 输入 `g` 后逐路打印取到的帧（`Pipeline N: handle ... dump yuv WxH ...`），每路在当前目录保存一份 YUV 图像。

### get_multi_isp_data 常见问题

- `The module includes 2 sensors, but only 1 is running`：双目模组只配置了一目，把左右目（如索引 26 与 27）都配上即可。
- `create_and_run_vflow failed`：检查各路 `link`/`mipi` 是否与实际接线一致、路数是否超过硬件能力。

## isp_feedback

### 功能概述

`isp_feedback` 示例实现 ISP 回灌功能：将一张 RAW 图通过 dummy Sensor 回灌到 ISP，使用对应的 ISP 效果库进行调校，并输出调校后的 YUV 图像。

### 代码位置及目录结构

`isp_feedback` 相关源码路径为 `/app/multimedia_samples/sample_isp/isp_feedback`，代码结构如下：

```shell
── isp_feedback
   ├── isp_feedback.c
   └── Makefile
```

- Makefile：用于编译程序的 Makefile 文件。
- isp_feedback.c：程序的主要源代码文件。

### 编译

在源码路径下执行 `make` 命令即可完成编译：

```shell
cd /app/multimedia_samples/sample_isp/isp_feedback
make
```

### 运行
#### 程序运行方法
直接执行程序 `./isp_feedback -h` 可以获得帮助信息：

#### 程序参数选项说明

执行命令 `./isp_feedback -h` 可以获得帮助信息。

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/isp_feedback# ./isp_feedback -h
Usage: isp_feedback [OPTIONS]
Options:
  -f <file>              Specify Raw filename
  -F <format>            Specify Raw format eg: raw8 raw10 raw12
  -W <width>             Specify Raw width
  -H <height>            Specify Raw height
  -l <loop>              Specify feedback Raw loop
  -h                     Show this help message
```

**命令参数说明**：

- `f <file>`: 该选项用于指定要使用 Raw 图的文件名。
- `F <format>`: 该选项用于指定要使用 Raw 图的格式，raw8、raw10、raw12。
- `W <width>`: 该选项用于指定要使用 Raw 图的 width。
- `H <height>`: 该选项用于指定要使用 Raw 图的 height。
- `l <loop>`: 该选项用于指定要使用 Raw 图的回灌的次数，默认 10 次。
- `h`: 显示帮助信息。

#### 运行效果

- 先使用 `get_vin_data -s 0` 获取一张 imx219 的 raw 图，`get_vin_data` 的使用详细参考 [sample_vin](./02_sample_vin.md)。
- 接下来我们可以根据提示准备好的 RAW 图指定 format、width、height 等参数进行回灌，ISP 回灌时会使用对应的 dummy Sensor 的 ISP 效果库进行调校。

<div class="note">
<strong>注意：</strong> <br />
使用 dummy Sensor 进行回灌，无需实际接入硬件设备。程序会将 raw 图进行回灌 isp，并使用对应的 ISP 效果库进行调校。<br />
dummy Sensor 的配置参数路径：/app/multimedia_samples/vp_sensors/dummy_sensor/dummy_sensor.c<br />
在使用 dummy sensor 进行图像调试或 ISP 回灌时，请根据实际采集到的 raw 图，正确配置 sensor_param 中的 bayer_start 和 bayer_pattern 字段。配置错误可能导致图像出现反色或颜色异常。<br />
</div>

以 imx219 sensor 为例，执行 `./isp_feedback  -f handle_34661_chn0_1920x1080_stride_2400_frameid_1_ts_5752227762025.raw -F raw10 -H 1080 -W 1920` 。

```shell
root@ubuntu:/app/multimedia_samples/sample_isp/isp_feedback# ./isp_feedback  -f handle_34661_chn0_1920x1080_stride_2400_frameid_1_ts_5752227762025.raw -F raw10 -H 1080 -W 1920
Using index:5  sensor_name:dummy  config_file:dummy_sensor.c
Creating camera with config: width=1920, height=1080, format=10
[INFO] Create isp node handle: 100197
isp process one frame cost:  2187075 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0
isp process one frame cost:  2128900 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 1, timestamp: 0
isp process one frame cost:  2115925 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 2, timestamp: 0
isp process one frame cost:  2112825 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 3, timestamp: 0
isp process one frame cost:  2112700 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 4, timestamp: 0
isp process one frame cost:  2115200 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 5, timestamp: 0
isp process one frame cost:  2116475 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 6, timestamp: 0
isp process one frame cost:  2112700 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 7, timestamp: 0
isp process one frame cost:  2112775 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 8, timestamp: 0
isp process one frame cost:  2114200 ns
isp(100197) dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 9, timestamp: 0
```

程序运行启动，会在当前目录保存如下调校后的 yuv 图像，默认回灌 10 次，计算每次的回灌耗时：

- Using index / sensor_name / config_file：表明当前使用 sensor index 为 5，sensor 名称为 dummy，对应的 sensor 配置文件为 dummy_sensor.c。
- 每处理一帧 RAW 数据，会输出以下 ISP 处理完成耗时信息，isp process one frame cost:  2170275 ns。

### isp_feedback 常见问题

- 如果指定的图像的分辨率或格式参数与实际回灌图像不匹配，可能会导致图像异常。
