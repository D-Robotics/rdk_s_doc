---
sidebar_position: 1
title: "VIO（视频输入）API"
description: "VIO（视频输入）API 接口说明"
---

# VIO（视频输入）API

`VIO` 模块提供操作 `MIPI` 摄像头和操作图像处理的功能。

- **接口层级**：封装层简易接口（模式 1），底层 VIN 原语见 [VIN API](/Advanced_development/multimedia_development/multimedia_api/vin_api)。
- **适用场景**：跑通多媒体 demo（采集/采集显示/采集编码），见 [多媒体示例](/Demos/multimedia_demo)。
- **前置条件**：已烧录 RDK OS，板端有编译工具链（`gcc`/`make`），可接入 MIPI 摄像头。

`VIO` API 提供了以下的接口：

| 函数 | 功能 |
| ---- | ----- |
| sp_init_vio_module | **初始化 VIO 对象** |
| sp_release_vio_module | **销毁 VIO 对象** |
| sp_open_camera | **打开摄像头** |
| sp_open_camera_v2 | **指定分辨率打开摄像头** |
| sp_open_cameras | **批量打开多路相机** |
| sp_close_cameras | **批量关闭多路相机** |
| sp_camera_get_info | **回读相机实际参数** |
| sp_open_vps | **打开 VPS** |
| sp_vio_close | **关闭摄像头或 VPS** |
| sp_vio_get_frame | **获取视频图像帧** |
| sp_vio_get_raw | **获取摄像头的 RAW 图数据** |
| sp_vio_get_yuv | **获取摄像头的 YUV 数据** |
| sp_vio_set_frame | **发送视频图像帧给 vps 模块** |


## sp_init_vio_module  

**【函数原型】**  

`void *sp_init_vio_module()`

**【功能描述】**  

初始化 `VIO` 对象，创建操作句柄。在其他接口调用前必须执行。

**【参数】**

无

**【返回类型】**  

成功返回一个 `VIO` 对象指针，失败返回 `NULL`

**【注意事项】**

其他接口调用前必须先执行本接口完成初始化；每个 `VIO` 对象只应初始化一次，重复初始化将造成句柄泄漏。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_release_vio_module  

**【函数原型】**  

`void sp_release_vio_module(void *obj)`

**【功能描述】**  

销毁 `VIO` 对象。

**【参数】**

- `obj`： 调用初始化接口时得到的 `VIO` 对象指针。

**【返回类型】**  

无

**【注意事项】**

传入的 `obj` 须为 `sp_init_vio_module` 返回的有效对象指针；在不再使用 `VIO` 对象时调用本接口释放资源。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_open_camera  

**【函数原型】**  

`int32_t sp_open_camera(void *obj, const int32_t pipe_id, const int32_t video_index, int32_t chn_num, int32_t *width, int32_t *height)`

**【功能描述】**  

初始化接入到 RDK S100 上的 MIPI 摄像头。
支持设置输出分辨率，支持设置最多 6 组分辨率，只支持缩小。缩小倍率范围为[1, 1/64)

**【参数】**

- `obj`： 已经初始化的 `VIO` 对象指针
- `pipe_id`：支持多组数据输入，建议填 0
- `video_index`：camera 对应的 host 编号。 -1 表示自动探测；0, 1, 2 请参考 host 编号选择小节
- `chn_num`：设置输出多少种不同分辨率的图像，最大为 6，最小为 1。
- `width`：配置输出宽度的数组地址
- `height`：配置输出高度的数组地址

**【返回类型】** 

成功返回 0，失败返回 -1

**【注意事项】**

调用前须先初始化 `VIO` 对象；`chn_num` 表示输出分辨率组数，最多 6 组、最少 1 组；只支持缩小，缩小倍率范围为 [1, 1/64)。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_open_camera_v2  

**【函数原型】**  

`int32_t sp_open_camera_v2(void *obj, const int32_t pipe_id, const int32_t video_index, int32_t chn_num, sp_sensors_parameters *parameters, int32_t *input_width, int32_t *input_height)`

**【功能描述】**  

初始化接入到 RDK S100 上的 MIPI 摄像头。  
支持指定摄像头原始输出 RAW 的分辨率大小，通过 `sp_sensors_parameters` 设置。  
支持设置输出分辨率，支持设置最多 6 组分辨率，只支持缩小。缩小倍率范围为[1, 1/64)

目前支持的摄像头分辨率见下表：

| camera | 分辨率 |
| ---- | ----- |
|IMX219|1920x1080@30fps(default)|


**【参数】**

- `obj`： 已经初始化的 `VIO` 对象指针
- `pipe_id`：支持多组数据输入，建议填 0
- `video_index`：camera 对应的 host 编号。 -1 表示自动探测；0, 1, 2 请参考 host 编号选择小节
- `chn_num`：设置输出多少种不同分辨率的图像，最大为 6，最小为 1。
- `parameters`：camera RAW 输出相关结构体，用于指定分辨率和帧率
- `input_width`：配置输出宽度的数组地址
- `input_height`：配置输出高度的数组地址

`sp_sensors_parameters` 结构体成员见下表：

| 数据类型 | 成员 | 注释 |
| ---- | ----- | ----- |
|int32_t|raw_height|摄像头输出 RAW 的高度|
|int32_t|raw_width|摄像头输出 RAW 的宽度|
|int32_t|fps|摄像头输出的帧率|

:::info 注意！

`S100` 芯片对于 `VPS` 输出的宽度是有对齐需求的，输出宽度需满足 16 对齐，输出高度需满足 2 对齐，如果您设置的宽度和高度不符合对齐要求，则会检测报错。

:::

**【返回类型】** 

成功返回 0，失败返回 -1

**【注意事项】**

调用前须先初始化 `VIO` 对象；`parameters` 通过 `sp_sensors_parameters` 指定摄像头 RAW 输出的分辨率与帧率；输出分辨率只支持缩小，缩小倍率范围为 [1, 1/64)。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_open_cameras

**【函数原型】**

`int32_t sp_open_cameras(void **objs, int32_t cam_num, sp_cam_desc_t *descs)`

**【功能描述】**

批量打开多路相机，一次初始化 `cam_num` 路。支持 MIPI 直连摄像头与 GMSL 解串器后接摄像头的混合场景，每路使用独立的 sennor 配置，互不影响。

**【参数】**

- `objs`：输出参数，相机对象指针数组（长度 `cam_num`），打开失败的路对应位置为 `NULL`
- `cam_num`：需要打开的路数，取值范围 1~12
- `descs`：每路相机描述数组，见 `sp_cam_desc_t`；传入 `NULL` 表示全自动探测打开

**【返回类型】**

成功返回实际打开的路数（0~`cam_num`）；失败返回负数，已打开的路会按逆序关闭回滚。

**【注意事项】**

- `descs` 中每一项的 `struct_size` 必须填写 `sizeof(sp_cam_desc_t)`
- MIPI 直连摄像头：填 `video_index`（host 编号）与 `sensor_name`（可省略）
- GMSL 摄像头：`video_index` 填解串器接入的 mipi host，`sensor_name` 填摄像头型号，`des_link` 填解串器 link 端口（0~3）
- `des_idx` 为保留字段，解串器编号由 `video_index` 推导，无需填写
- 同一 mipi host 不允许被两路重复打开
- `gdc_bin` 非空时开启 GDC（几何畸变校正），GDC 作为链路末级：MIPI 摄像头为 `VIN→ISP→PYM→GDC`，GMSL 摄像头为 `VIN→PYM→GDC`；取帧从 GDC 输出（`sp_vio_get_yuv` 自动按输出尺寸取帧）
- `gdc_bin` 为 NULL 或空字符串时不开启 GDC，链路保持不变
- GDC 输入分辨率 = `width/height`（或传感器默认分辨率）；GDC 输出分辨率 = `gdc_out_width/gdc_out_height`（0 表示与输入相同）
- `gdc_bin` 由客户通过 GDC 标定工具生成；GDC 关闭时 `gdc_out_width/gdc_out_height` 无效
- GDC 输出分辨率需与所用 GDC 标定文件匹配：按 GDC 文件的输出规格填写 `gdc_out_width/gdc_out_height`（宽度需 16 对齐）；例如标定文件输出为 1088x1920，则填 1088/1920

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_close_cameras

**【函数原型】**

`int32_t sp_close_cameras(void **objs, int32_t cam_num)`

**【功能描述】**

批量关闭由 `sp_open_cameras` 打开的多路相机，释放全部资源。

**【参数】**

- `objs`：相机对象指针数组
- `cam_num`：需要关闭的路数

**【返回类型】**

成功返回 0。

**【注意事项】**

接口幂等，可重复调用；关闭后 `objs` 中各元素被置为 `NULL`。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_camera_get_info

**【函数原型】**

`int32_t sp_camera_get_info(void *obj, sp_cam_info_t *info)`

**【功能描述】**

回读相机实际使用的参数，包括 mipi host 编号、分辨率、帧率、后端类型、解串器信息与 sensor 名称。

**【参数】**

- `obj`：相机对象指针
- `info`：输出参数，回读信息结构体，见 `sp_cam_info_t`；`struct_size` 必须填写 `sizeof(sp_cam_info_t)`

**【返回类型】**

成功返回 0，失败返回 -1。

**【注意事项】**

对 `sp_open_camera`、`sp_open_camera_v2` 打开的单路相机同样有效。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_open_vps  

**【函数原型】**  

`int32_t sp_open_vps(void *obj, const int32_t pipe_id, int32_t chn_num, int32_t proc_mode, int32_t src_width, int32_t src_height, int32_t *dst_width, int32_t *dst_height, int32_t *crop_x, int32_t *crop_y, int32_t *crop_width, int32_t *crop_height, int32_t *rotate)`

**【功能描述】**  

打开一路图像处理模块，支持对输入的图像完成缩小、裁剪任务。

**【参数】**

- `obj`： 已经初始化的 `VIO` 对象指针
- `pipe_id`：支持多次打开，通过 `pipe_id` 进行区分。
- `chn_num`：设置输出图像数量，最大为 6，最小为 1，与设置的目标高宽数组大小有关
- `proc_mode`：处理模式，当前支持：`SP_VPS_SCALE` 仅缩放、`SP_VPS_SCALE_CROP` 裁剪并缩放
- `src_width`：原始帧宽度
- `src_height`：原始帧高度
- `dst_width`：配置目标输出宽度的数组地址
- `dst_height`：配置目标输出高度的数组地址
- `crop_x`：裁剪区域的左上角 x 坐标集合，当 `proc_mode` 没有设置裁剪功能时，传入 `NULL`
- `crop_y`：裁剪区域的左上角 y 坐标集合，当 `proc_mode` 没有设置裁剪功能时，传入 `NULL`
- `crop_width`：裁剪区域的宽度，当 `proc_mode` 没有设置裁剪功能时，传入 `NULL`
- `crop_height`：裁剪区域的高度，当 `proc_mode` 没有设置裁剪功能时，传入 `NULL`
- `rotate`：旋转角度集合，当前不支持旋转功能，需传入 `NULL`

:::info 注意！

`S100` 芯片对于 `VPS` 输出的宽度是有对齐需求的，输出宽度需满足 16 对齐，输出高度需满足 2 对齐，如果您设置的宽度和高度不符合对齐要求，则会检测报错。

:::

**【返回类型】**  

成功返回 0，失败返回 -1

**【注意事项】**

调用前须先初始化 `VIO` 对象，VPS 的源数据通常来自已打开的摄像头；`proc_mode` 支持 `SP_VPS_SCALE`（仅缩放）、`SP_VPS_SCALE_CROP`（裁剪并缩放）；未启用裁剪时裁剪参数传入 `NULL`，`rotate` 暂不支持旋转须传入 `NULL`。

该接口会重新初始化对象的 PYM 管线，**不可用于 `sp_open_cameras` 打开的多路相机对象**（会破坏已打开的多路管线）。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_vio_close  

**【函数原型】**  

`int32_t sp_vio_close(void *obj)`

**【功能描述】**  

根据传入的 `obj` 是打开的 `camera` 还是 `vps` 决定关闭 camera 还是 vps 模块。

**【参数】**

- `obj`： 已经初始化的 `VIO` 对象指针  

**【返回类型】**  

成功返回 0，失败返回 -1

**【注意事项】**

传入的 `obj` 须为已打开的摄像头或 VPS 对象指针，由对象类型自动决定关闭 camera 还是 vps。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_vio_get_frame  

**【函数原型】**  

`int32_t sp_vio_get_frame(void *obj, char *frame_buffer, int32_t width, int32_t height, const int32_t timeout)`

**【功能描述】**  

获取指定分辨率的图像帧数据（分辨率在打开模块时需要传入，否则会获取失败）。返回数据格式为 `NV12` 的 `YUV` 图像。

**【参数】**

- `obj`： 已经初始化的 `VIO` 对象指针
- `frame_buffer`：已经预分配内存的 buffer 指针，用于保存获取出来的图片，目前获取到的图像都是 `NV12` 格式，所以预分配内存大小可以由公式 `高 * 宽 * 3 / 2 `，也可以利用提供的宏定义 `FRAME_BUFFER_SIZE(w, h)` 进行内存大小计算
- `width`：`frame_buffer` 保存图片的宽，必须是在 `sp_open_camera` 或者 `sp_open_vps` 配置好的输出宽
- `height`：`frame_buffer` 保存图片的高，必须是在 `sp_open_camera` 或者 `sp_open_vps` 配置好的输出高
- `timeout`：获取图片的超时时间，单位为 `ms`，一般设置为 `2000`

**【返回类型】**  

成功返回 0，失败返回 -1 

**【注意事项】**

调用前须先打开摄像头或 VPS；`frame_buffer` 须预先分配内存（NV12 格式大小 `高 * 宽 * 3 / 2`，可用 `FRAME_BUFFER_SIZE(w, h)` 宏计算）；`width`/`height` 须与打开模块时配置的分辨率一致。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_vio_get_raw  

**【函数原型】**  

`int32_t sp_vio_get_raw(void *obj, char *frame_buffer, int32_t width, int32_t height, const int32_t timeout)`

**【功能描述】**  

获取摄像头的 raw 图数据

**【参数】**

- `obj`： 已经初始化的 `VIO` 对象指针
- `frame_buffer`：已经预分配内存的 buffer 指针，用于保存获取出来的 raw 图，预分配内存字节大小可以由公式 `(高 * 宽 * 图像深度)/8` 计算得出
- `width`：获取 raw 图时传 `NULL`
- `height`：获取 raw 图时传 `NULL`
- `timeout`：获取图片的超时时间，单位为 `ms`，一般设置为 `2000`

**【返回类型】**  

成功返回 0，失败返回 -1 

**【注意事项】**

调用前须先打开摄像头；`frame_buffer` 须预先分配内存（大小可按 `(高 * 宽 * 图像深度) / 8` 计算）；`width`/`height` 传 `NULL`。

仅 `RAW` 输出的摄像头支持该接口（如 MIPI 直连的 IMX219）。输出 YUV 的摄像头（如 GMSL 的 AR0820）没有 RAW 数据，调用返回 -1。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_vio_get_yuv  

**【函数原型】**  

`int32_t sp_vio_get_yuv(void *obj, char *frame_buffer, int32_t width, int32_t height, const int32_t timeout)`

**【功能描述】**  

获取摄像头的 ISP 模块的 YUV 数据

**【参数】**

- `obj`： 已经初始化的 `VIO` 对象指针
- `frame_buffer`：已经预分配内存的 buffer 指针，用于保存获取出来的图片，目前获取到的图像都是 `NV12` 格式，所以预分配内存大小可以由公式 `高 * 宽 * 3 / 2 `，也可以利用提供的宏定义 `FRAME_BUFFER_SIZE(w, h)` 进行内存大小计算
- `width`：获取 ISP 的 YUV 数据时传 `NULL`
- `height`：获取 ISP 的 YUV 数据传 `NULL`
- `timeout`：获取图片的超时时间，单位为 `ms`，一般设置为 `2000`

**【返回类型】**  

成功返回 0，失败返回 -1 

**【注意事项】**

调用前须先打开摄像头；`frame_buffer` 须预先分配内存（NV12 格式大小 `高 * 宽 * 3 / 2`，可用 `FRAME_BUFFER_SIZE(w, h)` 宏计算）；`width`/`height` 传 `NULL`。

**【兼容性】**

支持 RDK S100、RDK S600。

## sp_vio_set_frame  

**【函数原型】**  

`int32_t sp_vio_set_frame(void *obj, void *frame_buffer, int32_t size)`

**【功能描述】**  

在使用 `vps` 模块功能时，源数据需要通过调用本接口送入，`frame_buffer` 里面的数据必须是 `NV12` 格式的图像数据，分辨率必须和调用 `sp_open_vps` 接口是的原始帧分辨率一致。

**【参数】**

- `obj`： 已经初始化的 `VIO` 对象指针
- `frame_buffer`：需要处理的图像帧数据，必须是 `NV12` 格式的图像数据，分辨率必须和调用 `sp_open_vps` 接口是的原始帧分辨率一致。
- `size`: 帧大小

**【返回类型】**  

成功返回 0，失败返回 -1

**【注意事项】**

调用前须先打开 VPS；`frame_buffer` 数据必须为 `NV12` 格式，分辨率须与 `sp_open_vps` 配置的原始帧分辨率一致。

**【兼容性】**

支持 RDK S100、RDK S600。

## host 编号选择
camera 对应的 host 编号如下图所示

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/20250220-114529.png" alt="Camera对应的host编号示意图" style={{ width: '40%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## 数据结构与常量

以下常量定义于 `sp_vio.h`：

| 常量 | 值 | 说明 |
| ---- | --- | ---- |
| `SP_VPS_SCALE` | 1 | VPS 处理模式：仅缩放 |
| `SP_VPS_SCALE_CROP` | 2 | VPS 处理模式：缩放 + 裁剪 |
| `SP_VPS_SCALE_ROTATE` | 3 | VPS 处理模式：缩放 + 旋转 |
| `SP_VPS_SCALE_ROTATE_CROP` | 4 | VPS 处理模式：缩放 + 旋转 + 裁剪 |
| `SP_HOST_0` ~ `SP_HOST_3` | 0-3 | 指定 host 编号（见 [host 编号选择](#host-编号选择)） |
| `SP_HOST_AUTO_DETECT` | -1 | 自动探测 host 编号 |
| `FRAME_BUFFER_SIZE(w, h)` | 宏 | 计算 NV12 帧缓冲区字节数 `w*h*3/2` |

`sp_open_camera_v2` 使用的传感器参数结构体：

```c
typedef struct {
    int32_t raw_height;  // 传感器输出高度
    int32_t raw_width;   // 传感器输出宽度
    int32_t fps;         // 帧率
} sp_sensors_parameters;
```


多路相机接口使用的描述结构体与信息结构体：

```c
typedef struct {
    uint32_t    struct_size;   // 必填 = sizeof(sp_cam_desc_t)
    int32_t     video_index;   // mipi host 编号，-1 表示自动探测
    int32_t     chn_num;       // PYM 输出通道数，0 表示默认
    int32_t    *width;         // 输出宽度，NULL 表示传感器默认分辨率
    int32_t    *height;        // 输出高度，NULL 表示传感器默认分辨率
    const char *gdc_bin;       // GDC 标定文件路径，NULL 表示不开启 GDC
    int32_t     des_idx;       // 保留字段（解串器编号由 video_index 推导）
    int32_t     des_link;      // 解串器 link 端口，0~3
    const char *sensor_name;   // 摄像头型号，NULL 表示自动探测
    int32_t     gdc_out_width; // GDC 输出宽度，0 表示与输入相同
    int32_t     gdc_out_height;// GDC 输出高度，0 表示与输入相同
} sp_cam_desc_t;
```

```c
typedef struct {
    uint32_t struct_size;      // 必填 = sizeof(sp_cam_info_t)
    int32_t  video_index;      // 实际占用的 mipi host 编号
    int32_t  width;            // 采集分辨率宽度（sensor 输出，非 PYM 缩放后）
    int32_t  height;           // 采集分辨率高度（同上）
    int32_t  fps;              // 实际帧率
    int32_t  backend;          // 0 表示 HBN 后端，1 表示 V4L2 后端
    int32_t  des_idx;          // 实际解串器编号
    int32_t  des_link;         // 实际解串器 link 端口
    char     sensor_name[32];  // 实际使用的 sensor 名称
} sp_cam_info_t;
```

## 快速示例

采集一帧图像的典型调用顺序（完整可编译示例见 [采集示例](/Demos/multimedia_demo/cdev/vio_capture)）：

```c
void *vio = sp_init_vio_module();            // 1. 初始化 VIO 对象
sp_open_camera(vio, /*pipe_id*/0, /*video_index*/0, /*chn_num*/1,
               &width, &height);             // 2. 打开摄像头，回填宽高
char *buf = malloc(FRAME_BUFFER_SIZE(width, height));
sp_vio_get_frame(vio, buf, width, height, /*timeout*/2000);  // 3. 取一帧（NV12）
// ... 使用 buf 中的图像数据 ...
sp_vio_close(vio);                           // 4. 关闭摄像头/VPS
sp_release_vio_module(vio);                  // 5. 销毁 VIO 对象
free(buf);
```


多路混合相机（MIPI 摄像头 + GMSL 摄像头）的典型调用顺序：

```c
void *cams[6] = {0};
sp_cam_desc_t descs[6];
int width = 1920, height = 1080;

memset(descs, 0, sizeof(descs));
for (int i = 0; i < 6; i++) {
    descs[i].struct_size = sizeof(sp_cam_desc_t);
    descs[i].width  = &width;
    descs[i].height = &height;
    if (i < 2) {                        // 2 路 MIPI 直连摄像头
        descs[i].video_index = 4 + i;   // S600：RX4/RX5（S100 为 0/1）
        descs[i].sensor_name = "imx219-30fps";
    } else {                            // 4 路 GMSL 摄像头，共用一颗解串器
        descs[i].video_index = 0;       // 解串器接入的 mipi host（S600 RX0，S100 RX4）
        descs[i].sensor_name = "ar0820std-1080p30";
        descs[i].des_link    = i - 2;   // link 0~3
    }
}

int n = sp_open_cameras(cams, 6, descs);  // 返回 6 表示六路全部打开成功

sp_cam_info_t info;
memset(&info, 0, sizeof(info));
info.struct_size = sizeof(sp_cam_info_t);
sp_camera_get_info(cams[0], &info);       // 回读第 0 路实际参数

/* 使用 cams[i] 取流，示例见 sp_vio_get_yuv */
sp_close_cameras(cams, 6);                // 一次关闭全部
```

GDC 输出分辨率配置（按所用 GDC 标定文件的输出规格设置，示例中为 1088x1920）：

```c
sp_cam_desc_t desc;
int in_w = 1920, in_h = 1080;
int out_w = 1088, out_h = 1920;

memset(&desc, 0, sizeof(desc));
desc.struct_size    = sizeof(sp_cam_desc_t);
desc.video_index    = 4;                     // S600：RX4；S100：0
desc.sensor_name    = "imx219-30fps";
desc.width          = &in_w;
desc.height         = &in_h;
desc.gdc_bin        = "/path/to/gdc.bin";    // 客户 GDC 标定文件
desc.gdc_out_width  = out_w;                 // 按标定文件的输出宽度设置（需 16 对齐）
desc.gdc_out_height = out_h;                 // 按标定文件的输出高度设置

void *cam = NULL;
int n = sp_open_cameras(&cam, 1, &desc);     // 传 gdc_bin 即开启 GDC
char *buf = malloc(out_w * out_h * 3 / 2);
sp_vio_get_yuv(cam, buf, out_w, out_h, 2000);  // 取 GDC 输出尺寸的帧
free(buf);
sp_close_cameras(&cam, 1);
```

## 常见问题

### 设置 VPS 输出分辨率时报错

**现象**：配置 `sp_open_vps` 或 `sp_open_camera_v2` 的输出宽高后检测报错。

**原因**：S100 对 `VPS` 输出宽度有 16 对齐、高度 2 对齐的要求。

**解决**：将输出宽度调整为满足 16 对齐、高度满足 2 对齐。

### sp_vio_get_frame 获取图像帧失败

**现象**：调用 `sp_vio_get_frame` 获取图像帧失败。

**原因**：所需分辨率未在打开模块时传入，或 `frame_buffer` 预分配内存不足。

**解决**：确认分辨率已在 `sp_open_camera`/`sp_open_vps` 配置，并按 `高 * 宽 * 3 / 2`（或 `FRAME_BUFFER_SIZE(w, h)` 宏）预分配 `frame_buffer`。

### sp_vio_set_frame 处理后结果异常

**现象**：`vps` 模块处理后的结果异常。

**原因**：送入的数据不是 `NV12` 格式，或分辨率与 `sp_open_vps` 的原始帧分辨率不一致。

**解决**：确保 `frame_buffer` 数据为 `NV12` 格式，且分辨率与 `sp_open_vps` 配置的原始帧分辨率一致。
