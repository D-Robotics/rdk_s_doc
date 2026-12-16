---
title: Object Detection - Ultralytics YOLO11 (C/C++)
sidebar_position: 2
description: "Pre-installed sample for deploying YOLO11 with C/C++ for object detection"
---

# Object Detection - Ultralytics YOLO11 (C/C++)

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

This sample demonstrates how to deploy the Ultralytics YOLO11 model on the BPU with `C/C++`, run object detection on a single image (preprocessing + inference + decoding + NMS), and save the result as an image. For the Python version, see [YOLO11 (Python)](./yolo11_py.md).

The sample code is located in the `/app/cdev_demo/bpu/detection_sample/ultralytics_yolo11/` directory on the board.

## Prerequisites

- The development board is flashed with RDK OS and logged in via SSH (see [Remote Login](../../../Quick_start/install_os_and_setup/remote_login.md)).
- The board has a compilation toolchain (`cmake`, `make`, `g++`, pre-installed in the image).
- The pre-installed model is in place:
  - S100: `/opt/hobot/model/s100/basic/yolo11n_detect_nashe_640x640_nv12.hbm`
  - S600: `/opt/hobot/model/s600/basic/yolo11n_detect_nashp_640x640_nv12.hbm`

## Environment Dependencies

Compilation requires `libgflags-dev`:

```bash
sudo apt update && sudo apt install libgflags-dev
```

## Code Location

The sample code is located in the `/app/cdev_demo/bpu/detection_sample/ultralytics_yolo11/` directory on the board, with the following structure:

```text
/app/cdev_demo/bpu/detection_sample/ultralytics_yolo11/
├── CMakeLists.txt
├── README.md
├── inc/
│   └── ultralytics_yolo11.hpp
└── src/
    ├── main.cc
    └── ultralytics_yolo11.cc
```

## Build

```bash
cd /app/cdev_demo/bpu/detection_sample/ultralytics_yolo11
mkdir build && cd build
cmake ..
make -j$(nproc)
```

The build artifact is `build/ultralytics_yolo11`.

## Parameters

| Parameter | Description | Default |
|---|---|---|
| `--model_path` | Model file path (.hbm) | S600: `/opt/hobot/model/s600/basic/yolo11n_detect_nashp_640x640_nv12.hbm`; S100: `/opt/hobot/model/s100/basic/yolo11n_detect_nashe_640x640_nv12.hbm` |
| `--test_img` | Test image path | `/app/res/assets/kite.jpg` |
| `--label_file` | Class labels (COCO 80 classes) | `/app/res/labels/coco_classes.names` |
| `--score_thres` | Confidence threshold | `0.25` |
| `--nms_thres` | IoU threshold for NMS | `0.7` |

## Usage

Run in the `build` directory:

```bash
./ultralytics_yolo11
```

Run with specified parameters (equivalent to the defaults):

<DocScope products="RDK S600">

```bash
./ultralytics_yolo11 \
  --model_path /opt/hobot/model/s600/basic/yolo11n_detect_nashp_640x640_nv12.hbm \
  --test_img /app/res/assets/kite.jpg \
  --label_file /app/res/labels/coco_classes.names \
  --score_thres 0.25 \
  --nms_thres 0.7
```

</DocScope>

**Notes**:

- It must be run in the `build` directory. The default paths such as `--test_img` and `--label_file` are given according to the pre-installed directories on the board.
- The detection result image is saved to the relative path `result.jpg` (i.e., `build/result.jpg`). Running it in another directory will make the result image hard to find.
- Before compiling for the first time, install `libgflags-dev` as described in "Environment Dependencies", otherwise `make` will fail.
- The model must be located at the default path (S600: `/opt/hobot/model/s600/basic/yolo11n_detect_nashp_640x640_nv12.hbm`, S100: `/opt/hobot/model/s100/basic/yolo11n_detect_nashe_640x640_nv12.hbm`). If missing, `--model_path` must be explicitly specified.

## Execution Results

Actual output on RDK S600 (test image `kite.jpg`):

```text
[BPU][[BPU_MONITOR]][INFO]BPULib verison(2, 2, 15)[f21ee84]!
[DNN]: 3.13.6_(4.7.5 HBRT)
[Saved] Result saved to: result.jpg
```

**Success indicator**: `[Saved] Result saved to: result.jpg` appears at the end. `BPULib verison(2, 2, 15)` and `DNN: 3.13.6` indicate that the BPU runtime is working properly. Open `build/result.jpg` to see the detection boxes.

## Software Notes

Data flow: read image → resize to 640×640 → convert to NV12 → BPU inference → decode detection head → confidence filtering → NMS → draw boxes → save. Model input `1x3x640x640`, normalization `data_scale` (scale≈1/255).

## FAQ

- **`make` fails with `gflags` not found**: `libgflags-dev` is not installed.
- **No boxes visible in `result.jpg`**: Confirm that the test image contains recognizable objects; lower `--score_thres`.
- **Error that the model cannot be found**: Check `--model_path`; the S600 model is in `/opt/hobot/model/s600/basic/`.

## Related Documentation

- [Python version of the YOLO11 detection sample](./yolo11_py.md)
- [Object Detection - YOLOv5x (C/C++)](./yolov5x.md)
- [C/C++ Demo Build Guide](../../demo_support/c_cpp_build.md)
- [Model Acquisition and Placement](../../demo_support/model_files.md)
- [C Inference API](../../../Simple_API/inference_api/c_api.md)
