---
sidebar_position: 2
title: "Camera Object"
description: "Interface description of the Camera object"
---

# Camera Object

> **Interface level**: encapsulated simple API (mode 1). For the low-level VIO primitives, see [VIN API](/Advanced_development/multimedia_development/multimedia_api/vin_api). For the corresponding C interfaces, see [VIO API](../cdev/vio_api.md).

The Camera object is used for image capture and processing of MIPI cameras. It includes several methods such as `open_cam`, `open_vps`, `get_img`, `set_img`, and `close_cam`. Detailed descriptions are as follows:

## Method List

| Method Name | Description | Section |
| ------ | ---- | -------- |
| `open_cam` | Opens the MIPI camera on the specified channel and sets the camera output frame rate and resolution format | [open_cam](#open_cam) |
| `open_vps` | Enables the vps image processing function of the specified camera channel, supporting scaling, cropping, and rotation | [open_vps](#open_vps) |
| `get_img` | Gets the image output of the camera object | [get_img](#get_img) |
| `set_img` | Inputs an image to the vps module and triggers image processing operations | [set_img](#set_img) |
| `close_cam` | Closes the enabled MIPI camera | [close_cam](#close_cam) |

Multi-camera interfaces are module-level functions (not Camera object methods) that can open multiple cameras at once:

| Function Name | Description | Section |
| ------ | ---- | -------- |
| `libsrcampy.open_cameras` | Open multiple cameras in a batch and return a list of Camera objects | [open_cameras](#open_cameras) |
| `libsrcampy.close_cameras` | Close multiple cameras in a batch | [close_cameras](#close_cameras) |

## open_cam

[Function Description]  

Opens the MIPI camera on the specified channel and sets the camera output frame rate and resolution format.

[Function Declaration]  

```python
Camera.open_cam(pipe_id, video_index, fps, width, height, raw_height, raw_width,
                gdc_bin=None, gdc_out_width=0, gdc_out_height=0)
```

[Parameter Description]  

| Parameter Name      | Description                  | Value Range    |
| ----------- | ------------------------ | --------  |
| pipe_id     | Pipeline channel number corresponding to the camera  | Starts from 0 by default, range 0~7  |
| video_index | Host number corresponding to the camera; -1 means auto-detection | Values: -1, 0, 1, 2. Refer to the Host ID Selection section |
| fps         | Camera image output frame rate          | Depends on the camera model; default is 30   |
| width       | Final image output width of the camera    | Depends on the camera model; default is 1920 |
| height      | Final image output height of the camera  | Depends on the camera model; default is 1080 |
| raw_height       | Original RAW image output height of the camera    | Default is -1 (not set)|
| raw_width      | Original RAW image output width of the camera  | Default is -1 (not set)|
| gdc_bin       | GDC calibration file path; omitted or None means GDC is not enabled | String path, such as `"/path/to/gdc.bin"` |
| gdc_out_width | GDC output width; 0 means the same as the input | Set according to the output width of the GDC calibration file used (must be 16-aligned, such as 1088) |
| gdc_out_height | GDC output height; 0 means the same as the input | Integer |

[Usage] 

```python
#create camera object
camera = libsrcampy.Camera()

#open MIPI Camera, fps: 30, solution: 1080p
ret = camera.open_cam(0, -1, 30, 1920, 1080)
```

[Return Value]  

| Return Value | Description |
| ------ | ----- |
| 0      | Success  |
| -1    | Failure |

[Notes] 

The `width` and `height` parameters support `list` type input, which enables the camera to output multiple groups of different resolutions. The `list` supports up to 6 scale-down groups, and the scaling range is [1, 1/64) of the camera's original resolution. Usage is as follows:

```python
ret = cam.open_cam(0, -1, 30, [1920, 1280], [1080, 720])
```

`raw_height` and `raw_width` only need to be set when the camera is not used at its default resolution. For example, when using an `IMX477` camera, if you want to output both 4k resolution (3840x2160) and 1080P resolution (1920x1080) at the same time, you can use it as follows:
```python
cam.open_cam(0, -1, 10, [3840, 1920], [2160, 1080], 3000, 4000)
```

The currently supported camera resolutions are listed in the table below:

| camera | Resolution |
| ---- | ----- |
|IMX219|1920x1080@30fps(default)|

:::info Note!

Switching the `IMX477` from `1080P` resolution to other resolutions requires a manual reset. You can run `hobot_reset_camera.py` on the board to perform the reset.

:::

:::info Note!

The `S100` chip has alignment requirements for `VPS` output: the output width must be 16-aligned, and the output height must be 2-aligned. If the width and height you set do not meet the alignment requirements, an error will be reported.

:::

[Reference Code]  

None

[GDC Notes]

- Passing `gdc_bin` enables GDC (geometric distortion correction) as the final stage of the pipeline: for MIPI cameras `VIN→ISP→PYM→GDC`, and for GMSL cameras `VIN→PYM→GDC`; `get_img()` automatically retrieves frames from the GDC output
- When `gdc_bin` is omitted or `None`, GDC is not enabled; GDC input resolution is `width/height`, and output resolution is `gdc_out_width/gdc_out_height` (0 means the same as the input)
- The GDC output resolution must match the GDC calibration file used: set `gdc_out_width/gdc_out_height` according to the GDC file's output specification (width must be 16-aligned); for example, if the calibration file outputs 1088x1920, set 1088/1920
- `gdc_bin` is generated by the customer using the GDC calibration tool

[Compatibility]

Supports RDK S100 and RDK S600.

## open_vps

[Function Description]

Enables the vps (video process) image processing function of the specified camera channel, supporting scaling, cropping, and other operations on the input image.

[Function Declaration]  

```python
Camera.open_vps(pipe_id, process_mode, src_width, src_height, dst_width, dst_height, crop_rect, rotate, src_size, dst_size)
```

[Parameter Description]  


| Parameter Name      | Description                  | Value Range    |
| ----------- | ------------------------ | --------  |
| pipe_id    | Pipeline channel number corresponding to the camera  | Starts from 0 by default, range 0~7  |
| process_mode  | Image processing mode configuration, supporting scaling, cropping, and rotation   | Range 1~4, representing `scaling`, `scaling + cropping`, `scaling + rotation`, and `scaling + cropping + rotation` respectively |
| src_width  | Input image width                 | Depends on the camera output width |
| src_height | Input image height                 | Depends on the camera output height |
| dst_width  | Output image width | [1, 1/64) times the input width |
| dst_height | Output image height | [1, 1/64) times the input height |
| crop_rect  | Cropping region, input format [x, y, width, height] | Must not exceed the input image size |
| rotate     | Rotation angle; up to two channels support rotation | Range 0~3, representing `no rotation`, `90 degrees`, `180 degrees`, and `270 degrees` respectively |
| src_size | Reserved parameter | No configuration required by default |
| dst_size | Reserved parameter | No configuration required by default |

[Usage] 

```python
#create camera object
camera = libsrcampy.Camera()

#enable vps function
ret = camera.open_vps(1, 1, 1920, 1080, 512, 512)
```

[Return Value]  

| Return Value | Description |                 
| ------ | ----- |
| 0      | Success  |
| -1    | Failure |

:::info Note!
- The vps processing function supports up to 6 output channels and only supports scaling down. The scaling ratio range is [1, 1/64). Multi-channel configuration is passed via the input parameter `list`.
- The image cropping function takes the top-left corner of the image as the origin and crops according to the configured size.
- Image cropping is performed before the scaling and rotation operations. Multi-channel configuration is passed via the input parameter `list`.
:::


:::info Note!

The `S100` chip has alignment requirements for `VPS` output: the output width must be 16-aligned, and the output height must be 2-aligned. If the width and height you set do not meet the alignment requirements, an error will be reported.

:::

```python
#creat camera object
camera = libsrcampy.Camera()

#enable vps function
#input: 4k, output0: 1080p, output1: 720p
#ouput0 croped by [2560, 1440]
ret = camera.open_vps(0, 1, 3840, 2160, [1920, 1280], [1080, 720], [2560, 1440])
```

[Reference Code]  
None

[Notes]

The camera must be enabled before calling. `process_mode` supports scaling, scaling + cropping, scaling + rotation, and scaling + cropping + rotation (values 1~4). VPS only supports scaling down (ratio [1, 1/64)) with at most 6 output channels; the output width must be 16-aligned and the height 2-aligned.

[Compatibility]

Supports RDK S100 and RDK S600.

## get_img

[Function Description]

Gets the image output of the camera object. It must be called after `open_cam` and `open_vps`.

[Function Declaration] 

```python
Camera.get_img(module, width, height)
```

[Parameter Description]  

| Parameter Name | Description                 | Value Range     |
| -------- | ------- | ----------- |
| module   | Module from which to get the image (0=SP_DEV_VIN, 1=SP_DEV_ISP, 2=SP_DEV_VPS, 4=SP_DEV_GDC) | Default follows the camera output stage: 4 (SP_DEV_GDC) when GDC is enabled, otherwise 2 (SP_DEV_VPS) |
| width    | Width of the image to get | Output width set by `open_cam` and `open_vps` |
| height   | Height of the image to get | Output height set by `open_cam` and `open_vps` |


[Usage] 

```python
cam = libsrcampy.Camera()

#open MIPI Camera, fps: 30, solution: 1080p
ret = cam.open_cam(0, 1, 30, 1920, 1080)

#wait for 1s
time.sleep(1)

#get one image from camera
img = cam.get_img(2)
```

[Return Value]  

| Return Value | Description |                 
| ------ | ----- |
| PyBytesObject | Success, returns the image data |
| None          | Failure |

[Notes] 

This method must be called after `open_cam` and `open_vps`.  

When GDC is enabled (passing `gdc_bin` to `open_cam`/`open_cameras`), frames are retrieved from the GDC output by default and no `module` needs to be passed manually; the returned frame size is the GDC output resolution (for example, 1088x1920 corresponds to 3133440 bytes).

[Reference Code]  

```python
import sys, os, time

from hobot_vio import libsrcampy

def test_camera():
    cam = libsrcampy.Camera()

    #open MIPI camera, fps: 30, solution: 1080p
    ret = cam.open_cam(0, 1, 30, 1920, 1080)
    print("Camera open_cam return:%d" % ret)

    # wait for 1s
    time.sleep(1)

    #get one image from camera   
    img = cam.get_img(2)
    if img is not None:
        #save file
        fo = open("output.img", "wb")
        fo.write(img)
        fo.close()
        print("camera save img file success")
    else:
        print("camera save img file failed")
    
    #close MIPI camera
    cam.close_cam()
    print("test_camera done!!!")

test_camera()
```

[Compatibility]

Supports RDK S100 and RDK S600.

## set_img

[Function Description]

Inputs an image to the `vps` module and triggers image processing operations.

[Function Declaration]  

```python
Camera.set_img(img_obj)
```

[Parameter Description]  

| Parameter Name | Description     | Value Range      |
| -------- | -------------------- | ----- |
| img_obj  | Image data to be processed | Must match the vps input size |

[Usage] 

```python
camera = libsrcampy.Camera()

#enable vps function, input: 1080p, output: 512x512
ret = camera.open_vps(1, 1, 1920, 1080, 512, 512)
print("Camera vps return:%d" % ret)

fin = open("output.img", "rb")
img = fin.read()
fin.close()

#send image to vps module
ret = camera.set_img(img)
```

[Return Value]  

| Return Value | Description |                 
| ------ | ----- |
| 0      | Success  |
| -1    | Failure |

[Notes] 

This interface must be called after `open_vps`.

[Reference Code]  

```python
import sys, os, time

import numpy as np
import cv2
from hobot_vio import libsrcampy

def test_camera_vps():
    vps = libsrcampy.Camera()

    #enable vps function, input: 1080p, output: 512x512
    ret = vps.open_vps(1, 1, 1920, 1080, 512, 512)
    print("Camera vps return:%d" % ret)

    fin = open("output.img", "rb")
    img = fin.read()
    fin.close()

    #send image data to vps
    ret = vps.set_img(img)
    print ("Process set_img return:%d" % ret)

    fo = open("output_vps.img", "wb+")

    #get image data from vps
    img = vps.get_img()
    if img is not None:
        fo.write(img)
        print("encode write image success")
    else:
        print("encode write image failed")
    fo.close()

    #close vps function
    vps.close_cam()
    print("test_camera_vps done!!!")

test_camera_vps()
```

[Compatibility]

Supports RDK S100 and RDK S600.

## close_cam

[Function Description]

Closes the enabled MIPI camera.

[Function Declaration]  

```python
Camera.close_cam()
```

[Parameter Description]  

None

[Usage] 

```python
cam = libsrcampy.Camera()

#open MIPI camera, fps: 30, solution: 1080p
ret = cam.open_cam(0, 1, 30, 1920, 1080)
print("Camera open_cam return:%d" % ret)

#close MIPI camera
cam.close_cam()
```

[Return Value]  

None

[Notes] 

None

[Reference Code]  

None

[Compatibility]

Supports RDK S100 and RDK S600.

## Multi-camera Interfaces

Module-level functions of `libsrcampy` that can open multiple cameras at once (mixed MIPI direct-connected and GMSL deserializer cameras) and capture frames from each stream.

### open_cameras

**[Function Prototype]**

`cams = libsrcampy.open_cameras(descs)`

**[Description]**

Opens multiple cameras in a batch, each with an independent configuration, and returns a list of `Camera` objects whose elements can directly call methods such as `get_img`.

**[Parameters]**

`descs`: A list of dictionaries, each describing one camera stream. Supported fields:

| Field | Type | Description |
| ---- | ---- | ---- |
| `video_index` | int | mipi host number; -1 means auto-detect |
| `sensor_name` | str | Camera model, such as `imx219-30fps`; omitted means auto-detect |
| `des_link` | int | Deserializer link port 0–3; required for GMSL cameras |
| `width` / `height` | int | Output resolution; omitted uses the sensor default |
| `gdc_bin` | str | GDC calibration file path; omitted means GDC is not enabled |
| `gdc_out_width` / `gdc_out_height` | int | GDC output resolution; 0 means the same as the input (set according to the output specification of the GDC calibration file used; width must be 16-aligned, such as 1088) |

**[Return Value]**

Returns a list of `Camera` objects on success (length equals the number of streams actually opened); returns a negative value on failure.

**[Notes]**

- The return value is a **list**, not a stream count; use `len(cams)` to get the number of opened streams
- Call `close_cameras` to release resources after opening; if not called, the objects are closed automatically when garbage collected
- The same mipi host cannot be opened twice
- Passing `gdc_bin` enables GDC; `get_img()` automatically retrieves frames from the GDC output, and the returned frame size is the GDC output resolution (for example, 1088x1920 corresponds to 3133440 bytes)

**[Usage]**

```python
# Set GDC output resolution according to the calibration file (example: calibration file outputs 1088x1920)
cams = libsrcampy.open_cameras(descs=[
    {"video_index": 4,                       # S600: RX4; S100: 0
     "sensor_name": "imx219-30fps",
     "width": 1920, "height": 1080,
     "gdc_bin": "/path/to/gdc.bin",
     "gdc_out_width": 1088, "gdc_out_height": 1920},
])
img = cams[0].get_img()                      # Automatically retrieves frames from the GDC output
print(len(img))                              # 1088 * 1920 * 3 / 2 = 3133440
libsrcampy.close_cameras(cams=cams)
```

**[Compatibility]**

Supports RDK S100 and RDK S600.

### close_cameras

**[Function Prototype]**

`ret = libsrcampy.close_cameras(cams)`

**[Description]**

Closes the cameras opened by `open_cameras` in a batch and releases all resources.

**[Parameters]**

`cams`: The list of Camera objects returned by `open_cameras`; passing a subset also works for closing individual streams.

**[Return Value]**

Returns 0 on success.

**[Notes]**

The interface is idempotent and can be called repeatedly.

**[Compatibility]**

Supports RDK S100 and RDK S600.

### Multi-camera Example

Open six mixed cameras (2 MIPI cameras + 4 GMSL cameras), capture frames from each stream, and close them:

```python
from hobot_vio import libsrcampy as l

# S600: imx219 on RX4/RX5, GMSL on RX0; S100: imx219 on RX0/RX1, GMSL on RX4
descs = [
    {"video_index": 4, "sensor_name": "imx219-30fps"},
    {"video_index": 5, "sensor_name": "imx219-30fps"},
    {"video_index": 0, "sensor_name": "ar0820std-1080p30", "des_link": 0},
    {"video_index": 0, "sensor_name": "ar0820std-1080p30", "des_link": 1},
    {"video_index": 0, "sensor_name": "ar0820std-1080p30", "des_link": 2},
    {"video_index": 0, "sensor_name": "ar0820std-1080p30", "des_link": 3},
]

cams = l.open_cameras(descs=descs)      # Returns 6 Camera objects
print("opened:", len(cams))

for i, cam in enumerate(cams):
    img = cam.get_img()                  # Capture one frame per stream (NV12)
    print(f"cam[{i}]: {len(img)} bytes")

l.close_cameras(cams=cams)               # Close all streams at once
```

## Host ID Selection
The host number corresponding to the camera is shown in the figure below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/20250220-114529.png" alt="Diagram of the host number corresponding to the Camera" style={{ width: '40%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## FAQ

### Error When Setting Output Width/Height

**Symptom**: Calling `open_vps`/`open_cam` to set the output width/height reports an error.

**Cause**: On S100, the `VPS` output width has a 16-alignment requirement and the height has a 2-alignment requirement.

**Solution**: Adjust the output width to be 16-aligned and the height to be 2-aligned.

### IMX477 Capture Is Abnormal After Switching Resolution

**Symptom**: The `IMX477` camera cannot capture normally after switching from `1080P` to another resolution.

**Cause**: Switching the `IMX477` resolution requires a manual reset.

**Solution**: Run `hobot_reset_camera.py` on the board to perform the reset.

### get_img Returns None

**Symptom**: Calling `get_img` cannot retrieve image data.

**Cause**: This method must be called after `open_cam` and `open_vps`.

**Solution**: Make sure `open_cam`/`open_vps` is called before `get_img`.
