---
sidebar_position: 2
title: "Using USB Camera"
description: "USB camera data path test and object detection on RDK"
---

# Using USB Camera

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

Video demo: https://www.bilibili.com/video/BV1rm4y1E73q/?p=18



The development board comes pre-installed with the `usb_camera_yolov5x.py` script for testing the data path of the USB camera: it captures images from the USB camera in real time, runs YOLOv5X object detection, and displays the results overlaid with detection results on the HDMI interface.

:::tip
<DocScope products="RDK S100">
The example code of this document is located in the on-board `/app/pydev_demo/09_usb_camera_sample/` directory and has been verified on the board; the C++ version is located at `/app/cdev_demo/bpu/09_usb_camera_sample/`.
</DocScope>
<DocScope products="RDK S600">
The example code of this document is located in the on-board `/app/pydev_demo/usb_camera_sample/` directory; the C++ version is located at `/app/cdev_demo/bpu/usb_camera_sample/`.
</DocScope>
:::

## Environment Preparation

- Connect the USB camera to the development board and confirm that the `/dev/videoX` device node is generated (`X` is a number, e.g. `/dev/video0`)
- Connect the development board and the monitor with an HDMI cable

## Code Location

<DocScope products="RDK S100">
On-board path: `/app/pydev_demo/09_usb_camera_sample/`

```text
09_usb_camera_sample/
├── usb_camera_yolov5x.py   # YOLOv5X object detection main program
├── usb_camera_snap.py      # USB camera snapshot example (saved as img.jpg)
└── README.md               # Usage instructions
```
</DocScope>
<DocScope products="RDK S600">
On-board path: `/app/pydev_demo/usb_camera_sample/`

```text
usb_camera_sample/
├── usb_camera_yolov5x.py   # YOLOv5X object detection main program
└── README.md               # Usage instructions
```
</DocScope>

## How to Run

Run the program with the following commands:

<DocScope products="RDK S100">
```shell
root@drobot:~# cd /app/pydev_demo/09_usb_camera_sample
root@drobot:/app/pydev_demo/09_usb_camera_sample# python3 usb_camera_yolov5x.py
```
</DocScope>
<DocScope products="RDK S600">
```shell
root@drobot:~# cd /app/pydev_demo/usb_camera_sample
root@drobot:/app/pydev_demo/usb_camera_sample# python3 usb_camera_yolov5x.py
```
</DocScope>

After running, the screen displays the object detection image in real time; place the mouse inside the display window and press the `q` key to exit.

## Expected Result

After the program runs, the monitor displays the camera view and the object detection results (object type, confidence) in real time, as shown below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/03_Basic_Application/01_Image/image/usb_camera/image-20220612110739490.png" alt="USB camera object detection algorithm results" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

When no USB camera is detected, the program outputs:

```text
No USB camera found.
```

:::tip

Before connecting two USB cameras, you need to run `rmmod uvcvideo; modprobe uvcvideo quirks=128` to limit the bandwidth usage of uvcvideo.

:::

## Notes on Connecting USB 2.0 Cameras{#usb-2.0-note}

:::tip
1. The USB 2.0 bandwidth is 480Mb/s. The theoretical bandwidth of a 720p30fps USB camera, 1280x720x16x30=442Mb/s, is already close to the USB 2.0 theoretical bandwidth. In addition, UVC protocol overhead also consumes part of the bandwidth, so the remaining bandwidth actually available for transmitting image data may be around 50%. Therefore, two USB 2.0 720p30fps cameras cannot be connected to the same USB host at the same time; connecting two USB 2.0 640x480 20 fps cameras is feasible.
2.
   <DocScope products="RDK S100">
   The 4 USB 3.0 Type-A ports on the RDK S100 development board are provided by 2 USB host controllers, and the upper and lower ports on each dual-stacked connector belong to the same USB host. If you need to connect two USB 2.0 720p cameras at the same time, insert the two cameras into ports corresponding to two different hosts (that is, one into each of the two stacked connectors), so that each camera exclusively uses the bandwidth of one host.
   </DocScope>
   <DocScope products="RDK S600">
   The 6 USB 3.0 Type-A ports on the RDK S600 development board belong to multiple USB host controllers. If you need to connect two USB 2.0 720p cameras at the same time, insert the two cameras into ports corresponding to different hosts, so that each camera exclusively uses the bandwidth of one host.
   </DocScope>
:::

## FAQ

### Program Reports "No USB camera found"

**Symptom**: After running the script, the program outputs `No USB camera found.`.

**Cause**: The USB camera is not properly connected, or the `/dev/videoX` device node was not created.

**Solution**: Confirm the USB camera is connected to the board, and check whether the `/dev/videoX` device node (where `X` is a number) was created.

### Two USB Cameras Cannot Work Simultaneously

**Symptom**: Abnormal capture or insufficient bandwidth when two USB cameras are connected at the same time.

**Cause**: The default bandwidth usage of `uvcvideo` may prevent two cameras from working reliably.

**Solution**: Before connecting, run `rmmod uvcvideo; modprobe uvcvideo quirks=128` to limit the bandwidth usage of `uvcvideo`.

### No Image or Dropped Frames With Two Cameras on the Same USB Host

**Symptom**: Abnormal image when two high-resolution cameras are connected to the same USB host at the same time.

**Cause**: The USB 2.0 bandwidth is 480Mb/s; the theoretical bandwidth of 720p30fps is already close to the limit, and with UVC protocol overhead a single USB host cannot carry two 720p30fps cameras.

**Solution**: On the same USB host, connecting two 640x480 20 fps cameras is recommended; if you need to connect two 720p cameras, insert them into ports corresponding to different USB hosts so that the two cameras do not share the bandwidth of the same host.
