---
sidebar_position: 1
---

# 3.1.1 Using MIPI Camera

The `05_mipi_camera_streamer.py` program is installed on the development board to test the MIPI camera data pipeline. This example captures image data from the MIPI camera in real time and outputs the image data via the HDMI interface.

## Environment Setup

<DocScope versions="<5.1.1" products="RDK-S100">

  - Connect the MIPI camera module to the MIPI CSI interface on the development board. For specific connection instructions, please refer to [Hardware Introduction - MIPI Interface](../../01_Quick_start/01_hardware_introduction/01_rdk_s100/02_rdk_s100_camera_expansion_board/01_rdk_s100_camera_expansion_board.md#mipi-camera-interfaces-j2200-j2201)
  - Currently, this sample only supports MIPI sensors: IMX219, SC230AI
  - Connect the development board to a display using an HDMI cable

</DocScope>

<DocScope versions="<5.1.1" products="RDK-S600">

  - Connect the MIPI camera module to the MIPI CSI interface on the development board. For specific connection instructions, please refer to [MIPI Camera Interface](../../01_Quick_start/01_hardware_introduction/02_rdk_s600/01_rdk_s600.md#mipi-camera-interface-j11j13)
  - Currently, this sample only supports MIPI sensors: IMX219, SC230AI
  - Connect the development board to a display using an HDMI cable

</DocScope>

<DocScope versions=">=5.1.1" products="RDK-S600">

  - Connect the MIPI camera module to the MIPI CSI interface on the development board. For specific connection instructions, please refer to [MIPI Camera Interface](../../01_Quick_start/01_hardware_introduction/02_rdk_s600/01_rdk_s600.md#mipi-camera-interface-j11j13)
  - Currently, this sample supports MIPI sensors: IMX219, SC230AI, `shw3hstd_amsl-60fps`
  - Connect the development board to a display using an HDMI cable

</DocScope>

## How to Run
Execute the program with the following command:

<DocScope products="RDK-S100">

  ```bash
  sunrise@ubuntu:~$ cd /app/pydev_demo/10_mipi_camera_sample
  sunrise@ubuntu:/app/pydev_demo/10_mipi_camera_sample$ python 05_mipi_camera_streamer.py -w 1920 -h 1080
  ```

</DocScope>

<DocScope products="RDK-S600">

  ```bash
  sunrise@ubuntu:~$ cd /app/pydev_demo/mipi_camera_sample
  sunrise@ubuntu:/app/pydev_demo/mipi_camera_sample$ python 05_mipi_camera_streamer.py -w 1920 -h 1080
  ```

</DocScope>

<DocScope versions=">=5.1.1">

The command above first lists the detected sensor configurations and asks you to choose one:

```text
[0] INFO: Found sensor name:imx219-30fps on mipi rx csi 4, i2c addr 0x10, config_file:linear_1920x1080_raw10_30fps_1lane.c
[1] INFO: Found sensor name:shw3hstd_amsl-60fps on mipi rx csi 4, i2c addr 0x10, config_file:linear_1920x1536_60fps_1lane.c
please choose sensor config,the number should small than 2
```

Enter `0` and press Enter to continue. The number corresponds to the `[x] INFO: Found sensor name` entries printed above, so `0` selects the `imx219-30fps` configuration in this example.

</DocScope>

## Expected Result
After running the program, the display will show the live camera feed in real time, as shown below:
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/08_FAQ/image/hardware_and_system/mipi_camera_streamer_2025-06-25_12-12-31.png" alt="MIPI camera live feed display" style={{ width: '100%', maxWidth: "980px", height: "auto", display: "block", margin: "0 auto" }} />

<!--
Video: https://www.bilibili.com/video/BV1rm4y1E73q/?p=19

The `mipi_camera.py` program is installed on the development board to test the MIPI camera data pipeline. This example captures image data from the MIPI camera in real time, runs an object detection algorithm, and then overlays the detection results onto the image before outputting it via the HDMI interface.

## Environment Setup

  - Connect the MIPI camera module to the MIPI CSI interface on the development board. For specific connection instructions, please refer to - [Hardware Introduction - MIPI Interface](../../01_Quick_start/01_hardware_introduction/01_rdk_s100/02_rdk_s100_camera_expansion_board/01_rdk_s100_camera_expansion_board.md)
  - Connect the development board to a display using an HDMI cable

## How to Run
Execute the program with the following commands:

  ```bash
  sunrise@ubuntu:~$ cd /app/pydev_demo/03_mipi_camera_sample/
  sunrise@ubuntu:/app/pydev_demo/03_mipi_camera_sample$ python3 mipi_camera.py
  ```

<details>
  <summary>When using this demo on RDK X5, you will be prompted to select a camera configuration. Click to view details.</summary>

  After running the program in the terminal, you will see a prompt such as “please choose sensor config, xxxx”.

  <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/03_Basic_Application/01_Image/image/mipi_camera/screenshot-20241217-115245.png" alt="MIPI camera sensor configuration selection interface" style={{ width: '100%', maxWidth: "980px", height: "auto", display: "block", margin: "0 auto" }} />

  Select a configuration supported by RDK X5 during execution. In the image above, either option 0 or 1 is acceptable.

  You can refer to the following video for the startup process:
  <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/03_Basic_Application/01_Image/image/mipi_camera/20241217-115536.gif" alt="How to Run demonstration" style={{ width: '100%', maxWidth: "980px", height: "auto", display: "block", margin: "0 auto" }} />

</details>

## Expected Result
After running the program, the display will show the live camera feed along with the object detection results (object class and confidence score) in real time, as shown below:
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/08_FAQ/image/hardware_and_system/image-20220511181747071.png" alt="MIPI camera object detection result on display" style={{ width: '100%', maxWidth: "980px", height: "auto", display: "block", margin: "0 auto" }} />
-->