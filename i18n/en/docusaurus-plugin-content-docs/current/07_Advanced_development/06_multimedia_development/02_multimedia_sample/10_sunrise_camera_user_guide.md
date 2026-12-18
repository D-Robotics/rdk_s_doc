---
sidebar_position: 10
title: "sunrise camera User Guide"
description: "sunrise camera User Guide - On-board sample usage instructions"
---
# sunrise camera User Guide

## Feature Overview

sunrise camera is an official application developed to facilitate rapid evaluation of modules such as Camera, ISP, PYM, GDC, Codec, and BPU. Users can conveniently configure parameters and preview live video streams and algorithm rendering results in real time via a web browser on their PC. The main features of the application are as follows:

- Supports intelligent camera function mode, with a maximum of 2 Camera Sensors supported
- Supports intelligent multi-channel decoding and analysis box function mode
  - Encoding/decoding capability: supports up to 12 channels of 1080p@30 video streams for encoding or decoding
  - In box mode, video files are first decoded and then re-encoded for transmission; therefore, box mode supports a maximum of 6 channels of 1080p@30
- Allows parameter configuration via a PC web browser, including settings for Camera sensor, encoding bitrate, algorithm model, video source, etc.
- Supports previewing video output through multiple methods, including a PC web browser, VLC stream pulling, and HDMI output.
- Supports switching among multiple algorithm models, such as mobilenet_v2, yolov5s, fcos, etc.


## Hardware Setup

- Before running sunrise camera, prepare the following components:
  - Camera modules compatible with the development board, such as SC230AI, SC132GS, IMX219, etc.
  - One Ethernet cable to ensure the PC and development board can ping each other
  - One Micro USB cable (used when no Ethernet port is available); the development board can communicate with the PC via a USB virtual network interface

The overall connection diagram is shown below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/hardware_connection_diagram.png" alt="Hardware environment preparation diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Network Connection Requirements

To ensure stability during `4K` encoding and streaming, it is recommended to directly connect the development board and PC using Gigabit Ethernet ports.

## Compilation and Execution

### Compilation

Navigate to the directory: `/app/multimedia_samples/sunrise_camera`
Run the command: `make`
The generated executable file is: `sunrise_camera`
```sh
root@ubuntu:/app/multimedia_samples/sunrise_camera# ls sunrise_camera/bin/
log  sunrise_camera  www
```

### Execution

sunrise camera can be launched in two ways:
1. Manual startup: suitable for the debugging stage
2. Auto-start on power-up: suitable for deployment in production scenarios after stable debugging

**Manual Startup**:

After compiling sunrise camera, run `sh ./start_app.sh` to start the application.

**Auto-start on Power-up**:
1. Deploy the auto-start service file (only required once)
```sh
cp sunrise_camera.service /etc/systemd/system/sunrise_camera.service
```

2. Enable auto-start on boot
```sh
# Reload systemd configuration
sudo systemctl daemon-reload

# Start the service in the background
sudo systemctl start sunrise_camera

# Check status: confirms successful background startup of sunrise_camera
sudo systemctl status sunrise_camera

# Set auto-start on boot
sudo systemctl enable sunrise_camera

# Reboot
sync
reboot

```

3. Other commands
```sh
# Disable auto-start on boot
sudo systemctl disable sunrise_camera

# Stop the running sunrise_camera service
sudo systemctl stop sunrise_camera

# View logs after background startup
journalctl -u sunrise_camera.service -f --output=cat
```

## Web Client User Guide

### Main Interface

After sunrise camera starts normally, open the Chrome browser and enter the IP address in the address bar (the development board can be configured with a static IP; for details, see [Network Configuration](../../../02_System_configuration/01_network_config.md); this document uses the static IP 192.168.1.10 as an example) to log in to the main user control interface.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/login_method.png" alt="Main interface screenshot" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The interface after successful login appears as follows:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/home_page.png" alt="Main interface diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Detailed descriptions of the interface menu are as follows:

| Feature ID | Description |
| -------- | ------------------------------------------------------------ |
| 1        | Configure application scheme; clicking opens the application scheme selection and parameter configuration page |
| 2        | Displays information about the currently running scenario |
| 3        | Shows key information of the current application scheme, such as sensor model, codec parameters, and algorithm model |
| 4        | Application scheme block diagram; view the data flow of the current application scheme; click to enlarge and view the full diagram |
| 5        | Main video display area; automatically adjusts the number of displayed video channels based on the number of video paths running in the application scheme |
| 6        | Real-time frame rate of the preview video |
| 7        | Real-time frame rate of algorithm processing |

### Parameter Configuration Methods
1. sunrise camera supports two application schemes: `智能摄像机` (Intelligent Camera) and `智能分析盒` (Intelligent Analysis Box) (the default application scheme is `单路视频分析盒` (Single-Channel Video Analysis Box))
2. sunrise camera supports modifying the application scheme, selecting the camera sensor model, setting decoding and encoding parameters, and selecting the algorithm model online through the Web interface

#### Intelligent Camera Configuration
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/sunrise_camera/camera_page.png" alt="Intelligent Camera configuration diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Specific modification steps:

1. Start the sunrise_camera program and open the Chrome browser, entering the device IP address
2. Click the `配置应用方案` (Configure Application Scheme) button, labeled `1` in the figure above
3. View the current device information, including chip type, software version, and RTSP stream URL (this URL can be used in VLC to pull the RTSP video stream and supports recording, screenshots, etc.), labeled `2` in the figure above
4. Select an application scheme, labeled `3` in the figure above; for the parameter settings and precautions of each application scheme, click the `问号` (question mark) button
5. Click the `提交` (Submit) button to immediately switch the application scheme. (Note: Clicking Submit alone does not modify the configuration file on the development board; it can be used to temporarily modify parameters for debugging)
6. Clicking the `保存当前配置` (Save Current Configuration) button writes the configured settings to the configuration file on the development board, so that on the next startup sunrise_camera starts with the current configuration.
7. Clicking `恢复默认配置` (Restore Default Configuration) resets the user configuration back to the `单路视频分析盒` (Single-Channel Video Analysis Box) configuration.

Notes:
1. Camera interfaces correspond one-to-one with the CSI interfaces on the board; only cameras actually connected to the hardware and adapted will appear in the enabled Camera interfaces
2. If the `保存当前配置` (Save Current Configuration) button is clicked, but a new camera is connected after power-on again, the newly inserted camera is disabled by default


#### Intelligent Analysis Box Configuration
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/sunrise_camera/box_page.png" alt="Intelligent Analysis Box configuration diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Specific modification steps:

1. Start the sunrise_camera program and open the Chrome browser, entering the device IP address
2. Click the `配置应用方案` (Configure Application Scheme) button, labeled `1` in the figure above
3. View the current device information, including chip type, software version, and RTSP stream URL (this URL can be used in VLC to pull the RTSP video stream and supports recording, screenshots, etc.), labeled `2` in the figure above
4. Select an application scheme, labeled `3` in the figure above; for the parameter settings and precautions of each application scheme, click the `问号` (question mark) button
5. Click the `提交` (Submit) button to immediately switch the application scheme. (Note: Clicking Submit alone does not modify the configuration file on the development board; it can be used to temporarily modify parameters for debugging)
6. Clicking the `保存当前配置` (Save Current Configuration) button writes the configured settings to the configuration file on the development board, so that on the next startup sunrise_camera starts with the current configuration.
7. Clicking `恢复默认配置` (Restore Default Configuration) resets the user configuration back to the `单路视频分析盒` (Single-Channel Video Analysis Box) configuration.



## Intelligent Camera Configuration

The Intelligent Camera scheme implements Camera sensor image capture, processing, encoding, RTSP streaming, and intelligent computing, helping users quickly evaluate multimedia imaging and algorithm results. The scheme functional block diagram is shown below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/camera_solution.png" alt="Intelligent Camera configuration diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The Intelligent Camera scheme provides the following features:

- Real-time video monitoring
- Supports RTSP streams
- Runs the specified algorithm
- When multiple Camera Sensors are connected, supports multi-channel video preview

### Parameter Description

The Intelligent Camera scheme has the following adjustable parameters:

- Enable Camera interfaces: displays the list of CSI interfaces to which cameras are actually connected, and different interfaces can be enabled as needed
- Sensor model: the program detects the available Camera Sensor models connected to the device, and you can configure them as needed
- GDC enable switch (gdc_status): controls whether GDC lens distortion correction is enabled; this option is valid only when a corresponding GDC calibration file exists for the current Sensor; when a calibration file exists, it is disabled by default and can be enabled as needed
- Encoding type: controls the video encoding format; supports H264/H265/Mjpeg, depending on hardware capabilities and software support
- Encoding bitrate: controls the video encoding bitrate; below are reference bitrates for different video resolutions
  - SD video (480p: 256, 512, 768, 1024, 1536, 2048
  - HD video (720p): 512, 1024, 2048, 3072, 4096, 6144
  - Full HD video (1080p): 1024, 2048, 4096, 6144, 8192, 12288
  - 2K video: 2048, 4096, 8192, 12288, 16384, 24576
  - 4K video: 4096, 8192, 16384, 24576, 32768, 49152
- Algorithm model: select the algorithm model to run

### Notes

When using the Intelligent Camera scheme, please note the following:

- Ensure the Camera Sensor is stably connected to the development board
- Adjust the encoding bitrate as needed to balance video quality and network bandwidth

## Intelligent Analysis Box Configuration

The Intelligent Box scheme implements single-channel and four-channel 1080p video decoding, stitching, encoding, RTSP streaming, and intelligent computing. Users can preview results via the Web interface, HDMI, or stream pulling. The scheme functional block diagram is shown below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/box_solution.png" alt="Intelligent Analysis Box configuration diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The Intelligent Analysis Box scheme provides the following features:

- Decode video streams, run algorithms, and re-encode for streaming
  - Supports reading local video stream files on the development board
  - Supports RTSP streams
  - Supports scaling decoded video files before re-encoding
  - Supports controlling bitrate and frame rate
- Runs the specified algorithm

### Parameter Description

The Intelligent Analysis Box scheme has the following adjustable parameters:

- Number of video channels: select how many video analysis channels to enable
  - The combined decoding and encoding capability of the enabled channels must not exceed 4K@90fps (hardware limitation)
  - The device allocates 1408MB of ION memory to codec and algorithms by default; if too many channels are enabled, insufficient memory may occur, and the ION memory size needs to be adjusted
- Video data stream (stream): supports reading local video stream files on the development board and RTSP streams
- Decode type (decode_type): controls the video decoding format; supports H264/H265/Mjpeg
- Decode width (decode_width): controls the width of decoded video
- Decode height (decode_height): controls the height of decoded video
- Decode frame rate (decode_frame_rate): controls the frame rate of decoded video
- Encoding type (encode_type): controls the video encoding format; supports H264/H265/Mjpeg
- Encode width (encode_width): controls the width of encoded video
- Encode height (encode_height): controls the height of encoded video
- Encode frame rate (encode_frame_rate): controls the frame rate of encoded video
- Encoding bitrate (encode_bitrate): controls the video encoding bitrate; below are reference bitrates for different video resolutions
  - SD video (480p): 256, 512, 768, 1024, 1536, 2048
  - HD video (720p): 512, 1024, 2048, 3072, 4096, 6144
  - Full HD video (1080p): 1024, 2048, 4096, 6144, 8192, 12288
  - 2K video: 2048, 4096, 8192, 12288, 16384, 24576
  - 4K video: 4096, 8192, 16384, 24576, 32768, 49152
- Algorithm model (model): select the algorithm model to run

### Notes

When using the Intelligent Analysis Box scheme, please note the following:

- Ensure stable network connectivity and sufficient network bandwidth to meet data transmission requirements
- Adjust the number of analysis channels and the analysis algorithm as needed to meet application requirements
- The combined decoding and encoding capability of the enabled channels must not exceed 4K@90fps (hardware limitation)
- The device allocates 1GB of ION memory to codec and algorithms by default; if too many channels are enabled, insufficient memory may occur, and ION memory needs to be increased

## Playing RTSP Streams Using VLC Player

When the sunrise camera program runs, it simultaneously pushes RTSP video streams. Users can play the RTSP streams using VLC player for preview, recording, screenshots, and other functions.

sunrise camera supports two encoded output streams: a main stream and a sub stream. Each Camera channel (ch0, ch1) is encoded and streamed independently:

- **Main stream**: the resolution is the current Camera Sensor input resolution; the RTSP address is in the form `rtsp://<开发板 IP>/ch0/main`
- **Sub stream**: automatically scaled from the input resolution according to fixed rules; currently only 1 sub stream is supported per channel; the RTSP address is in the form `rtsp://<开发板 IP>/ch0/sub1`

Sub stream resolution scaling logic:

- If either the width or height of the input resolution is less than 1280x720, both the width and height of the sub stream are halved
- Otherwise, the width is scaled to 1280 and the height is scaled proportionally to the original aspect ratio (rounded to the nearest integer)
- Finally, the width is aligned to 16 bytes and the height to 8 bytes (encoder requirement)

The Web player automatically selects the stream channel based on the encoding type: H264 pulls the main stream, while H265 always pulls the sub stream; when pulling streams with VLC, you can distinguish the main and sub streams by `main` / `sub1` in the URL.



### Playback Method

Open VLC player, select the `媒体` (Media) menu, then choose the `打开网络串流` (Open Network Stream) option.

In the `打开媒体` (Open Media) dialog box, enter the URL address and click the `播放` (Play) button to start playback, as shown below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/sunrise_camera/vlc_play_method.png" alt="Playback method diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The RTSP stream URL can be viewed under "Device Information" on the web page. With the configuration in this example (static IP 192.168.1.10), the main stream URL is rtsp://192.168.1.10/ch0/main, and the sub stream URL is rtsp://192.168.1.10/ch0/sub1

### 4K@30fps Streaming Configuration Notes

1 、 For 4K@30fps with a high bitrate (above 8192Kbps), to ensure smooth video playback without frame drops, it is recommended to use a Gigabit network; otherwise, video mosaics and screen corruption are likely to occur.

2 、 VLC buffer_size setting, modify the VLC receive buffer: the default is 250000, and it is recommended to change it to 1200000.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/vlc_rtsp_buffer_size.png" alt="4K@30fps streaming configuration diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

3 、 Using HTTP mode can effectively resolve screen corruption caused by frame drops during playback.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/vlc_http_mode.png" alt="4K@30fps streaming configuration diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

4 、 Disable clock synchronization in advanced settings.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/vlc_disable_clock_sync.png" alt="4K@30fps streaming configuration diagram" style={{ width: '70%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## FAQ

### RTSP Playback Artifacts/Stuttering

**Symptom**: VLC playback shows mosaics, screen corruption, or frame drops.

**Cause**: The bitrate is too high and exceeds network bandwidth; the VLC buffer is too small; clock synchronization causes buffering anomalies.

**Solution**: For 4K@30fps high bitrate (above 8192Kbps), use a Gigabit network; change VLC buffer_size from the default 250000 to 1200000; prefer HTTP streaming mode; disable clock synchronization in VLC advanced settings.

### Camera Not Enabled After Replacement

**Symptom**: No image from a newly inserted camera after power-on.

**Cause**: After saving the configuration and powering on again, a newly inserted camera is disabled by default.

**Solution**: Re-enable the corresponding Camera interface in the Web configuration page and save.

### Too Many Enabled Channels Cause Insufficient Memory

**Symptom**: The Intelligent Analysis Box scheme reports insufficient memory when enabling multiple decode/encode channels.

**Cause**: The device's default ION memory allocated to codec and algorithms is limited (about 1GB for the Intelligent Box), and too many channels exceed the limit.

**Solution**: Reduce the number of enabled channels, or adjust the system ION memory size.
