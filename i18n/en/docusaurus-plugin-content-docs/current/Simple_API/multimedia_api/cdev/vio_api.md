---
sidebar_position: 1
title: "VIO (Video Input) API"
description: "VIO (video input) API reference"
---

# VIO (Video Input) API

The `VIO` module provides the functionality to operate `MIPI` cameras and perform image processing.

- **Interface level**: encapsulated simple API (mode 1). For the low-level VIO primitives, see [VIO API](/Advanced_development/multimedia_development/multimedia_api/vin_api).
- **Applicable scenarios**: running the multimedia demos (capture / capture+display / capture+encode). See [Multimedia Demos](../../../Demos/multimedia_demo/cdev/vio_capture.md).
- **Prerequisites**: RDK OS is flashed, a compile toolchain (`gcc`/`make`) is available on the board, and a MIPI camera can be connected.

The `VIO` API provides the following interfaces:

| Function | Description |
| ---- | ----- |
| sp_init_vio_module | **Initialize the VIO object** |
| sp_release_vio_module | **Destroy the VIO object** |
| sp_open_camera | **Open the camera** |
| sp_open_camera_v2 | **Open the camera with a specified resolution** |
| sp_open_cameras | **Open multiple cameras in a batch** |
| sp_close_cameras | **Close multiple cameras in a batch** |
| sp_camera_get_info | **Read back actual camera parameters** |
| sp_open_vps | **Open VPS** |
| sp_vio_close | **Close the camera or VPS** |
| sp_vio_get_frame | **Get a video image frame** |
| sp_vio_get_raw | **Get the RAW image data from the camera** |
| sp_vio_get_yuv | **Get the YUV data from the camera** |
| sp_vio_set_frame | **Send a video image frame to the VPS module** |


## sp_init_vio_module  

**[Function Prototype]**  

`void *sp_init_vio_module()`

**[Description]**  

Initializes the `VIO` object and creates the operation handle. This must be called before calling any other interfaces.

**[Parameters]**

None

**[Return Value]**  

Returns a `VIO` object pointer on success, and `NULL` on failure.

**Note**:

This interface must be called to complete initialization before calling any other interface. Each `VIO` object should be initialized only once; repeated initialization causes a handle leak.

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_release_vio_module  

**[Function Prototype]**  

`void sp_release_vio_module(void *obj)`

**[Description]**  

Destroys the `VIO` object.

**[Parameters]**

- `obj`: the `VIO` object pointer obtained by calling the initialization interface.

**[Return Value]**  

None

**Note**:

The passed `obj` must be a valid object pointer returned by `sp_init_vio_module`. Call this interface to release resources when the `VIO` object is no longer in use.

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_open_camera  

**[Function Prototype]**  

`int32_t sp_open_camera(void *obj, const int32_t pipe_id, const int32_t video_index, int32_t chn_num, int32_t *width, int32_t *height)`

**[Description]**  

Initializes the MIPI camera connected to the RDK S100.
Setting the output resolution is supported. Up to 6 sets of resolutions can be configured, and only downscaling is supported. The downscale ratio range is [1, 1/64)

**[Parameters]**

- `obj`: the already initialized `VIO` object pointer
- `pipe_id`: multiple data inputs are supported. It is recommended to set this to 0
- `video_index`: the host number corresponding to the camera. -1 means auto-detection; for 0, 1, 2 refer to the host number selection section
- `chn_num`: sets how many different output resolutions to produce. Maximum 6, minimum 1.
- `width`: the array address holding the configured output widths
- `height`: the array address holding the configured output heights

**[Return Value]** 

Returns 0 on success, and -1 on failure

**Note**:

The `VIO` object must be initialized before calling. `chn_num` indicates the number of output resolution groups, at most 6 and at least 1. Only downscaling is supported, with a downscale ratio range of [1, 1/64).

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_open_camera_v2  

**[Function Prototype]**  

`int32_t sp_open_camera_v2(void *obj, const int32_t pipe_id, const int32_t video_index, int32_t chn_num, sp_sensors_parameters *parameters, int32_t *input_width, int32_t *input_height)`

**[Description]**  

Initializes the MIPI camera connected to the RDK S100.  
The resolution of the camera's original RAW output can be specified via `sp_sensors_parameters`.  
Setting the output resolution is supported. Up to 6 sets of resolutions can be configured, and only downscaling is supported. The downscale ratio range is [1, 1/64)

The currently supported camera resolutions are listed in the table below:

| camera | Resolution |
| ---- | ----- |
|IMX219|1920x1080@30fps(default)|


**[Parameters]**

- `obj`: the already initialized `VIO` object pointer
- `pipe_id`: multiple data inputs are supported. It is recommended to set this to 0
- `video_index`: the host number corresponding to the camera. -1 means auto-detection; for 0, 1, 2 refer to the host number selection section
- `chn_num`: sets how many different output resolutions to produce. Maximum 6, minimum 1.
- `parameters`: the camera RAW output related structure, used to specify the resolution and frame rate
- `input_width`: the array address holding the configured output widths
- `input_height`: the array address holding the configured output heights

The members of the `sp_sensors_parameters` structure are listed in the table below:

| Data Type | Member | Description |
| ---- | ----- | ----- |
|int32_t|raw_height|The RAW output height of the camera|
|int32_t|raw_width|The RAW output width of the camera|
|int32_t|fps|The output frame rate of the camera|

:::info Note!

The `S100` chip has alignment requirements for the `VPS` output width: the output width must be aligned to 16, and the output height must be aligned to 2. If the width and height you set do not meet the alignment requirements, an error will be reported during validation.

:::

**[Return Value]** 

Returns 0 on success, and -1 on failure

**Note**:

The `VIO` object must be initialized before calling. `parameters` specifies the resolution and frame rate of the camera RAW output via `sp_sensors_parameters`. Only downscaling of the output resolution is supported, with a downscale ratio range of [1, 1/64).

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_open_cameras

**[Function Prototype]**

`int32_t sp_open_cameras(void **objs, int32_t cam_num, sp_cam_desc_t *descs)`

**[Description]**

Opens multiple cameras in a batch, initializing `cam_num` streams at once. Supports mixed MIPI direct-connected cameras and GMSL deserializer-connected cameras; each stream uses an independent sensor configuration and does not affect the others.

**[Parameters]**

- `objs`: Output parameter, array of camera object pointers (length `cam_num`); the entry for a stream that fails to open is `NULL`
- `cam_num`: Number of streams to open, range 1–12
- `descs`: Per-stream camera descriptor array, see `sp_cam_desc_t`; pass `NULL` for fully automatic detection and opening

**[Return Value]**

Returns the actual number of opened streams on success (0–`cam_num`); returns a negative value on failure, and already opened streams are closed in reverse order as rollback.

**Note**:

- `struct_size` in each entry of `descs` must be filled with `sizeof(sp_cam_desc_t)`
- MIPI direct-connected cameras: fill in `video_index` (host number) and `sensor_name` (optional)
- GMSL cameras: `video_index` is the mipi host connected to the deserializer, `sensor_name` is the camera model, and `des_link` is the deserializer link port (0–3)
- `des_idx` is a reserved field; the deserializer number is derived from `video_index` and does not need to be filled in
- The same mipi host cannot be opened by two streams at the same time
- When `gdc_bin` is non-empty, GDC (geometric distortion correction) is enabled as the final stage of the pipeline: for MIPI cameras the pipeline is `VIN→ISP→PYM→GDC`, and for GMSL cameras it is `VIN→PYM→GDC`; frames are retrieved from the GDC output (`sp_vio_get_yuv` automatically retrieves frames at the output size)
- When `gdc_bin` is NULL or an empty string, GDC is not enabled and the pipeline remains unchanged
- GDC input resolution = `width/height` (or the sensor's default resolution); GDC output resolution = `gdc_out_width/gdc_out_height` (0 means the same as the input)
- `gdc_bin` is generated by the customer using the GDC calibration tool; `gdc_out_width/gdc_out_height` are invalid when GDC is disabled
- The GDC output resolution must match the GDC calibration file used: fill in `gdc_out_width/gdc_out_height` according to the output specification of the GDC file (width must be 16-aligned). For example, if the calibration file output is 1088x1920, fill in 1088/1920

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_close_cameras

**[Function Prototype]**

`int32_t sp_close_cameras(void **objs, int32_t cam_num)`

**[Description]**

Closes the multiple cameras opened by `sp_open_cameras` in a batch and releases all resources.

**[Parameters]**

- `objs`: Array of camera object pointers
- `cam_num`: Number of streams to close

**[Return Value]**

Returns 0 on success.

**Note**:

The interface is idempotent and can be called repeatedly; after closing, each element in `objs` is set to `NULL`.

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_camera_get_info

**[Function Prototype]**

`int32_t sp_camera_get_info(void *obj, sp_cam_info_t *info)`

**[Description]**

Reads back the actual parameters in use by a camera, including the mipi host number, resolution, frame rate, backend type, deserializer information, and sensor name.

**[Parameters]**

- `obj`: Camera object pointer
- `info`: Output parameter, readback information structure, see `sp_cam_info_t`; `struct_size` must be filled with `sizeof(sp_cam_info_t)`

**[Return Value]**

Returns 0 on success and -1 on failure.

**Note**:

Also works for single cameras opened with `sp_open_camera` or `sp_open_camera_v2`.

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_open_vps  

**[Function Prototype]**  

`int32_t sp_open_vps(void *obj, const int32_t pipe_id, int32_t chn_num, int32_t proc_mode, int32_t src_width, int32_t src_height, int32_t *dst_width, int32_t *dst_height, int32_t *crop_x, int32_t *crop_y, int32_t *crop_width, int32_t *crop_height, int32_t *rotate)`

**[Description]**  

Opens one image processing module, which supports performing downscaling and cropping tasks on the input image.

**[Parameters]**

- `obj`: the already initialized `VIO` object pointer
- `pipe_id`: it can be opened multiple times, distinguished by `pipe_id`.
- `chn_num`: sets the number of output images. Maximum 6, minimum 1, related to the size of the configured target height/width arrays
- `proc_mode`: processing mode. Currently supported: `SP_VPS_SCALE` scale only, `SP_VPS_SCALE_CROP` crop and scale
- `src_width`: the original frame width
- `src_height`: the original frame height
- `dst_width`: the array address holding the configured target output widths
- `dst_height`: the array address holding the configured target output heights
- `crop_x`: the set of top-left x coordinates of the crop regions. Pass `NULL` when `proc_mode` is not configured with the crop function
- `crop_y`: the set of top-left y coordinates of the crop regions. Pass `NULL` when `proc_mode` is not configured with the crop function
- `crop_width`: the widths of the crop regions. Pass `NULL` when `proc_mode` is not configured with the crop function
- `crop_height`: the heights of the crop regions. Pass `NULL` when `proc_mode` is not configured with the crop function
- `rotate`: the set of rotation angles. Rotation is currently not supported, so `NULL` must be passed

:::info Note!

The `S100` chip has alignment requirements for the `VPS` output width: the output width must be aligned to 16, and the output height must be aligned to 2. If the width and height you set do not meet the alignment requirements, an error will be reported during validation.

:::

**[Return Value]**  

Returns 0 on success, and -1 on failure

**Note**:

The `VIO` object must be initialized before calling. VPS source data usually comes from an already opened camera. `proc_mode` supports `SP_VPS_SCALE` (scale only) and `SP_VPS_SCALE_CROP` (crop and scale). When crop is not enabled, pass `NULL` for the crop parameters. Rotation is not supported yet, so `NULL` must be passed to `rotate`.

This interface reinitializes the object's PYM pipeline and **must not be used on multi-camera objects opened by `sp_open_cameras`** (this would disrupt the opened multi-camera pipelines).

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_vio_close  

**[Function Prototype]**  

`int32_t sp_vio_close(void *obj)`

**[Description]**  

Depending on whether the passed `obj` is an opened `camera` or `vps`, it closes either the camera or the vps module.

**[Parameters]**

- `obj`: the already initialized `VIO` object pointer  

**[Return Value]**  

Returns 0 on success, and -1 on failure

**Note**:

The passed `obj` must be a pointer to an opened camera or VPS object. Whether the camera or the VPS is closed is determined automatically by the object type.

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_vio_get_frame  

**[Function Prototype]**  

`int32_t sp_vio_get_frame(void *obj, char *frame_buffer, int32_t width, int32_t height, const int32_t timeout)`

**[Description]**  

Gets the image frame data of the specified resolution (the resolution must be passed in when opening the module, otherwise the retrieval will fail). The returned data format is an `NV12` `YUV` image.

**[Parameters]**

- `obj`: the already initialized `VIO` object pointer
- `frame_buffer`: a buffer pointer with memory already pre-allocated, used to store the retrieved image. Currently the retrieved images are all in `NV12` format, so the pre-allocated memory size can be computed by the formula `height * width * 3 / 2 `, or by using the provided macro `FRAME_BUFFER_SIZE(w, h)` to calculate the memory size
- `width`: the width of the image stored in `frame_buffer`. It must be one of the output widths configured in `sp_open_camera` or `sp_open_vps`
- `height`: the height of the image stored in `frame_buffer`. It must be one of the output heights configured in `sp_open_camera` or `sp_open_vps`
- `timeout`: the timeout for retrieving the image, in `ms`. Usually set to `2000`

**[Return Value]**  

Returns 0 on success, and -1 on failure 

**Note**:

Open the camera or VPS before calling. `frame_buffer` must have memory pre-allocated (`NV12` size `height * width * 3 / 2`, computable with the `FRAME_BUFFER_SIZE(w, h)` macro). `width`/`height` must match the resolution configured when opening the module.

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_vio_get_raw  

**[Function Prototype]**  

`int32_t sp_vio_get_raw(void *obj, char *frame_buffer, int32_t width, int32_t height, const int32_t timeout)`

**[Description]**  

Gets the RAW image data from the camera

**[Parameters]**

- `obj`: the already initialized `VIO` object pointer
- `frame_buffer`: a buffer pointer with memory already pre-allocated, used to store the retrieved RAW image. The pre-allocated memory size in bytes can be computed by the formula `(height * width * image bit depth)/8`
- `width`: pass `NULL` when retrieving the RAW image
- `height`: pass `NULL` when retrieving the RAW image
- `timeout`: the timeout for retrieving the image, in `ms`. Usually set to `2000`

**[Return Value]**  

Returns 0 on success, and -1 on failure 

**Note**:

Open the camera before calling. `frame_buffer` must have memory pre-allocated (size computable as `(height * width * image bit depth) / 8`). Pass `NULL` for `width`/`height`.

Only cameras with `RAW` output support this interface (such as MIPI direct-connected IMX219). Cameras that output YUV (such as GMSL AR0820) have no RAW data, and calling this interface returns -1.

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_vio_get_yuv  

**[Function Prototype]**  

`int32_t sp_vio_get_yuv(void *obj, char *frame_buffer, int32_t width, int32_t height, const int32_t timeout)`

**[Description]**  

Gets the YUV data from the camera's ISP module

**[Parameters]**

- `obj`: the already initialized `VIO` object pointer
- `frame_buffer`: a buffer pointer with memory already pre-allocated, used to store the retrieved image. Currently the retrieved images are all in `NV12` format, so the pre-allocated memory size can be computed by the formula `height * width * 3 / 2 `, or by using the provided macro `FRAME_BUFFER_SIZE(w, h)` to calculate the memory size
- `width`: pass `NULL` when retrieving the ISP YUV data
- `height`: pass `NULL` when retrieving the ISP YUV data
- `timeout`: the timeout for retrieving the image, in `ms`. Usually set to `2000`

**[Return Value]**  

Returns 0 on success, and -1 on failure 

**Note**:

Open the camera before calling. `frame_buffer` must have memory pre-allocated (`NV12` size `height * width * 3 / 2`, computable with the `FRAME_BUFFER_SIZE(w, h)` macro). Pass `NULL` for `width`/`height`.

**Compatibility**:

Supports RDK S100 and RDK S600.

## sp_vio_set_frame  

**[Function Prototype]**  

`int32_t sp_vio_set_frame(void *obj, void *frame_buffer, int32_t size)`

**[Description]**  

When using the `vps` module functionality, the source data must be fed in by calling this interface. The data in `frame_buffer` must be image data in `NV12` format, and its resolution must match the original frame resolution used when calling the `sp_open_vps` interface.

**[Parameters]**

- `obj`: the already initialized `VIO` object pointer
- `frame_buffer`: the image frame data to be processed. It must be image data in `NV12` format, and its resolution must match the original frame resolution used when calling the `sp_open_vps` interface.
- `size`: the frame size

**[Return Value]**  

Returns 0 on success, and -1 on failure

**Note**:

Open VPS before calling. The `frame_buffer` data must be in `NV12` format, and its resolution must match the original frame resolution configured in `sp_open_vps`.

**Compatibility**:

Supports RDK S100 and RDK S600.

## Host Number Selection
The host numbers corresponding to the cameras are shown in the figure below

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/20250220-114529.png" alt="Diagram of host numbers corresponding to cameras" style={{ width: '40%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Data Structures and Constants

The following constants are defined in `sp_vio.h`:

| Constant | Value | Description |
| ---- | --- | ---- |
| `SP_VPS_SCALE` | 1 | VPS processing mode: scale only |
| `SP_VPS_SCALE_CROP` | 2 | VPS processing mode: scale + crop |
| `SP_VPS_SCALE_ROTATE` | 3 | VPS processing mode: scale + rotate |
| `SP_VPS_SCALE_ROTATE_CROP` | 4 | VPS processing mode: scale + rotate + crop |
| `SP_HOST_0` ~ `SP_HOST_3` | 0 ~ 3 | Specifies the host number (see [Host Number Selection](#host-number-selection)) |
| `SP_HOST_AUTO_DETECT` | -1 | Auto-detect the host number |
| `FRAME_BUFFER_SIZE(w, h)` | macro | Computes the byte size of an NV12 frame buffer `w*h*3/2` |

The sensor parameter structure used by `sp_open_camera_v2`:

```c
typedef struct {
    int32_t raw_height;  // sensor output height
    int32_t raw_width;   // sensor output width
    int32_t fps;         // frame rate
} sp_sensors_parameters;
```

Descriptor and information structures used by the multi-camera interfaces:

```c
typedef struct {
    uint32_t    struct_size;   // Required = sizeof(sp_cam_desc_t)
    int32_t     video_index;   // mipi host number; -1 means auto-detect
    int32_t     chn_num;       // Number of PYM output channels; 0 means default
    int32_t    *width;         // Output width; NULL means the sensor default resolution
    int32_t    *height;        // Output height; NULL means the sensor default resolution
    const char *gdc_bin;       // GDC calibration file path; NULL means GDC disabled
    int32_t     des_idx;       // Reserved field (deserializer number is derived from video_index)
    int32_t     des_link;      // Deserializer link port, 0–3
    const char *sensor_name;   // Camera model; NULL means auto-detect
    int32_t     gdc_out_width; // GDC output width; 0 means same as input
    int32_t     gdc_out_height;// GDC output height; 0 means same as input
} sp_cam_desc_t;
```

```c
typedef struct {
    uint32_t struct_size;      // Required = sizeof(sp_cam_info_t)
    int32_t  video_index;      // Actual occupied mipi host number
    int32_t  width;            // Capture resolution width (sensor output, not PYM-scaled)
    int32_t  height;           // Capture resolution height (same as above)
    int32_t  fps;              // Actual frame rate
    int32_t  backend;          // 0 = HBN backend, 1 = V4L2 backend
    int32_t  des_idx;          // Actual deserializer number
    int32_t  des_link;         // Actual deserializer link port
    char     sensor_name[32];  // Actual sensor name in use
} sp_cam_info_t;
```

## Quick Example

The typical call sequence for capturing one image frame (see [Capture Example](../../../Demos/multimedia_demo/cdev/vio_capture.md) for a fully compilable example):

```c
void *vio = sp_init_vio_module();            // 1. Initialize the VIO object
sp_open_camera(vio, /*pipe_id*/0, /*video_index*/0, /*chn_num*/1,
               &width, &height);             // 2. Open the camera, width/height are filled in
char *buf = malloc(FRAME_BUFFER_SIZE(width, height));
sp_vio_get_frame(vio, buf, width, height, /*timeout*/2000);  // 3. Get one frame (NV12)
// ... use the image data in buf ...
sp_vio_close(vio);                           // 4. Close the camera/VPS
sp_release_vio_module(vio);                  // 5. Destroy the VIO object
free(buf);
```

Typical call sequence for multiple mixed cameras (MIPI camera + GMSL camera):

```c
void *cams[6] = {0};
sp_cam_desc_t descs[6];
int width = 1920, height = 1080;

memset(descs, 0, sizeof(descs));
for (int i = 0; i < 6; i++) {
    descs[i].struct_size = sizeof(sp_cam_desc_t);
    descs[i].width  = &width;
    descs[i].height = &height;
    if (i < 2) {                        // 2 MIPI direct-connected cameras
        descs[i].video_index = 4 + i;   // S600: RX4/RX5 (S100: 0/1)
        descs[i].sensor_name = "imx219-30fps";
    } else {                            // 4 GMSL cameras sharing one deserializer
        descs[i].video_index = 0;       // mipi host connected to the deserializer (S600 RX0, S100 RX4)
        descs[i].sensor_name = "ar0820std-1080p30";
        descs[i].des_link    = i - 2;   // link 0–3
    }
}

int n = sp_open_cameras(cams, 6, descs);  // Return value 6 means all six streams opened successfully

sp_cam_info_t info;
memset(&info, 0, sizeof(info));
info.struct_size = sizeof(sp_cam_info_t);
sp_camera_get_info(cams[0], &info);       // Read back actual parameters for stream 0

/* Capture frames via cams[i]; see sp_vio_get_yuv for an example */
sp_close_cameras(cams, 6);                // Close all streams at once
```

GDC output resolution configuration (set according to the output specification of the GDC calibration file used; 1088x1920 in the example):

```c
sp_cam_desc_t desc;
int in_w = 1920, in_h = 1080;
int out_w = 1088, out_h = 1920;

memset(&desc, 0, sizeof(desc));
desc.struct_size    = sizeof(sp_cam_desc_t);
desc.video_index    = 4;                     // S600: RX4; S100: 0
desc.sensor_name    = "imx219-30fps";
desc.width          = &in_w;
desc.height         = &in_h;
desc.gdc_bin        = "/path/to/gdc.bin";    // Customer GDC calibration file
desc.gdc_out_width  = out_w;                 // Set to the calibration file output width (16-aligned)
desc.gdc_out_height = out_h;                 // Set to the calibration file output height

void *cam = NULL;
int n = sp_open_cameras(&cam, 1, &desc);     // Passing gdc_bin enables GDC
char *buf = malloc(out_w * out_h * 3 / 2);
sp_vio_get_yuv(cam, buf, out_w, out_h, 2000);  // Capture frames at the GDC output size
free(buf);
sp_close_cameras(&cam, 1);
```

## FAQ

### Error When Setting the VPS Output Resolution

**Symptom**: Configuring the output width/height in `sp_open_vps` or `sp_open_camera_v2` reports an error during validation.

**Cause**: On S100, the `VPS` output width has a 16-alignment requirement, and the height has a 2-alignment requirement.

**Solution**: Adjust the output width to be 16-aligned and the height to be 2-aligned.

### sp_vio_get_frame Fails to Retrieve an Image Frame

**Symptom**: Calling `sp_vio_get_frame` fails to retrieve an image frame.

**Cause**: The required resolution was not passed in when opening the module, or the pre-allocated `frame_buffer` is too small.

**Solution**: Confirm the resolution is configured in `sp_open_camera`/`sp_open_vps`, and pre-allocate `frame_buffer` by `height * width * 3 / 2` (or the `FRAME_BUFFER_SIZE(w, h)` macro).

### Abnormal Result After sp_vio_set_frame Processing

**Symptom**: The result processed by the `vps` module is abnormal.

**Cause**: The fed data is not in `NV12` format, or its resolution does not match the original frame resolution used in `sp_open_vps`.

**Solution**: Ensure the `frame_buffer` data is in `NV12` format and its resolution matches the original frame resolution configured in `sp_open_vps`.
