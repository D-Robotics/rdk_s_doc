---
title: 目标检测-Ultralytics YOLO11 (C/C++)
sidebar_position: 2
description: "用 C/C++ 部署 YOLO11 做目标检测的预装示例"
---

# 目标检测-Ultralytics YOLO11 (C/C++)

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

本示例演示如何用 `C/C++` 在 BPU 上部署 Ultralytics YOLO11 模型，对一张图片做目标检测（前处理 + 推理 + 解码 + NMS），并把结果保存成图片。Python 版见 [YOLO11 (Python)](./yolo11_py.md)。

示例代码位于板端 `/app/cdev_demo/bpu/detection_sample/ultralytics_yolo11/` 目录下。

## 前置条件

- 开发板已烧录 RDK OS 并通过 SSH 登录（见 [远程登录](../../../Quick_start/install_os_and_setup/remote_login.md)）。
- 板端有编译工具链（`cmake`、`make`、`g++`，镜像已预装）。
- 预装模型已就位：
  - S100：`/opt/hobot/model/s100/basic/yolo11n_detect_nashe_640x640_nv12.hbm`
  - S600：`/opt/hobot/model/s600/basic/yolo11n_detect_nashp_640x640_nv12.hbm`

## 环境依赖

编译需要 `libgflags-dev`：

```bash
sudo apt update && sudo apt install libgflags-dev
```

## 代码位置

示例代码位于板端 `/app/cdev_demo/bpu/detection_sample/ultralytics_yolo11/` 目录，结构如下：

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

## 编译

```bash
cd /app/cdev_demo/bpu/detection_sample/ultralytics_yolo11
mkdir build && cd build
cmake ..
make -j$(nproc)
```

编译产物为 `build/ultralytics_yolo11`。

## 参数说明

| 参数 | 说明 | 默认值 |
|---|---|---|
| `--model_path` | 模型文件路径（.hbm） | S600: `/opt/hobot/model/s600/basic/yolo11n_detect_nashp_640x640_nv12.hbm`；S100: `/opt/hobot/model/s100/basic/yolo11n_detect_nashe_640x640_nv12.hbm` |
| `--test_img` | 测试图片路径 | `/app/res/assets/kite.jpg` |
| `--label_file` | 类别标签（COCO 80 类） | `/app/res/labels/coco_classes.names` |
| `--score_thres` | 置信度阈值 | `0.25` |
| `--nms_thres` | NMS 的 IoU 阈值 | `0.7` |

## 使用方法

在 `build` 目录中运行：

```bash
./ultralytics_yolo11
```

指定参数运行（等价于默认值）：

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

**注意事项**：

- 须在 `build` 目录中运行，`--test_img`、`--label_file` 等默认路径均按板端预装目录给出。
- 检测结果图保存到相对路径 `result.jpg`（即 `build/result.jpg`），在其他目录运行会找不到结果图。
- 首次编译前需按"环境依赖"安装 `libgflags-dev`，否则 `make` 会报错。
- 模型须位于默认路径（S600 为 `/opt/hobot/model/s600/basic/yolo11n_detect_nashp_640x640_nv12.hbm`，S100 为 `/opt/hobot/model/s100/basic/yolo11n_detect_nashe_640x640_nv12.hbm`），缺失时 `--model_path` 需显式指定。

## 运行效果

RDK S600 实测输出（测试图 `kite.jpg`）：

```text
[BPU][[BPU_MONITOR]][INFO]BPULib verison(2, 2, 15)[f21ee84]!
[DNN]: 3.13.6_(4.7.5 HBRT)
[Saved] Result saved to: result.jpg
```

**成功标志**：末尾出现 `[Saved] Result saved to: result.jpg`，`BPULib verison(2, 2, 15)` 与 `DNN: 3.13.6` 表示 BPU 运行时正常。打开 `build/result.jpg` 可见检测框。

## 软件说明

数据流：读图 → resize 到 640×640 → 转 NV12 → BPU 推理 → 解码检测头 → 置信度过滤 → NMS → 绘制框 → 保存。模型输入 `1x3x640x640`，归一化 `data_scale`（scale≈1/255）。

## 常见问题

- **`make` 报错找不到 `gflags`**：未装 `libgflags-dev`。
- **`result.jpg` 看不到框**：确认测试图含可识别目标；调低 `--score_thres`。
- **报错找不到模型**：检查 `--model_path`，S600 模型在 `/opt/hobot/model/s600/basic/`。
