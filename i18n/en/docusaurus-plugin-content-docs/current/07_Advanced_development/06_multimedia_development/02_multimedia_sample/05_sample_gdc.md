---
sidebar_position: 5
title: "sample_gdc User Guide"
description: "sample_gdc User Guide - board-side sample usage instructions"
---

import DocScope from '@site/src/components/DocScope';

# sample_gdc User Guide

## Function Overview
The `sample_gdc` directory contains example programs that demonstrate how to use GDC. The main functions are described below:

1. `generate_custom_config.py`: Generates the correction calibration configuration parameters for GDC.
2. `generate_bin`: Reads a local JSON configuration file and generates the corresponding `gdc.bin` file.
3. `gdc_static_valid`: Reads a local `gdc.bin` file and an original YUV file, feeds them into GDC for transformation processing, and saves the result as a YUV file.
4. `gdc_stress_test`: Reads a local `gdc.bin` file and repeatedly feeds an original YUV file into GDC to perform GDC performance testing.
5. `gdc_equisolid`: Reads a local NV12 YUV image and sends the image to GDC for panoramic correction processing.
6. `gdc_transformation`: Reads a local JSON configuration file and sends the image to GDC for 180-degree linear transformation, cylindrical transformation, equidistant transformation, and keystone correction + dewarping processing.

## 1-custom_config

### Function Overview

This example demonstrates how to prepare input images in advance using a custom transformation method, and generate a calibration parameter file to guide GDC correction.

### Code Location and Directory Structure

- Code location: `/app/multimedia_samples/sample_gdc/1-custom_config`
- Directory structure:

	```bash
	sample_gdc/
	├── 1-custom_config
	│   ├── Makefile
	│   ├── chessboard
	│   ├── chessboard.png
	│   ├── custom_config.txt
	│   └── generate_custom_config.py
	```

### Development and Usage Workflow

<DocScope products="RDK S100">
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/02_multimedia_application/sample_gdc/S100-gdc.jpg" alt="S100 GDC Data Flow Diagram" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
</DocScope>

<DocScope products="RDK S600">
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/03_S600_multimedia_application/sample_gdc/S600-gdc.jpg" alt="S600 GDC Data Flow Diagram" style={{ width: '60%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
</DocScope>

Use the `generate_custom_config.py` script on a PC to generate the correction calibration configuration parameters for GDC.

- Prepare a chessboard image (`chessboard.png`). It can be printed out or previewed on a monitor.

- Use the target camera sensor to capture chessboard images from different angles. Capture around 15 images; it is recommended to capture more.

  <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/02_multimedia_application/sample_gdc/Checkerboard_Image.png" alt="Chessboard Calibration Image" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- Use the chessboard images above as input and run the following Python script (make sure the system supports Python 3 and the `opencv-python` library is installed) to generate the GDC correction calibration parameter file (`custom_config.txt`):

  ```bash
  # Enter /app/multimedia_samples/sample_gdc/1-custom_config directory
  python3 ./generate_custom_config.py
  ```

  :::caution Note
  Note: When capturing the chessboard, keep as much distance as possible. If the chessboard occupies a large portion of the frame, the Python script is likely to fail to recognize it.
  :::

  Log output when running in a character terminal:

  ```bash
  No graphical environment detected. Skipping display of images.
  Input images directory: ./chessboard
  Test image file: ./chessboard/vlcsnap-2024-05-06-09h53m19s733.jpg
  Output file: custom_config.txt
  i: 0
  i: 1
  ... omitted ...
  i: 15
  Intrinsic matrix (mtx):
   [[784.57179685   0.         939.01168998]
   [  0.         784.35388599 554.71639175]
   [  0.           0.           1.        ]]
  Distortion coefficients (dist):
   [[-3.16520533e-01  1.02422375e-01 -2.60692201e-04  7.23624256e-04
	-1.44726239e-02]]
  Rotation vectors (rvecs):
   (array([[-0.07424795],
		 [ 0.17820099],
		 [-0.04684888]]), array([[0.44453246],
		 [0.01540531],
		 [0.03596364]]), array([[-0.38217217],
		 [-0.4097845 ],
		 [ 0.16419408]]), array([[-0.0713388 ],
		 [-0.04356189],
		 [ 0.00918689]]), array([[ 0.40326625],
		 [-0.65705694],
		 [ 0.07152059]]), array([[-0.28933582],
		 [ 0.07433653],
		 [ 0.09031559]]), array([[-0.1353966 ],
		 [-0.61689018],
		 [-0.06274773]]), array([[ 0.02193021],
		 [-0.52159079],
		 [ 0.08910704]]), array([[-0.10002557],
		 [-0.25580186],
		 [-0.08683701]]), array([[-0.37827059],
		 [-0.98115358],
		 [ 0.175653  ]]), array([[0.33652166],
		 [0.12869965],
		 [0.03961734]]), array([[ 0.40214666],
		 [-0.38128926],
		 [-0.0051477 ]]), array([[-0.04168182],
		 [ 0.0922567 ],
		 [-0.03109347]]))
  Translation vectors (tvecs):
   (array([[ -71.275847  ],
		 [-106.35748096],
		 [ 224.27593215]]), array([[  3.80981104],
		 [-81.7694762 ],
		 [183.44645072]]), array([[ -81.59651772],
		 [-122.67796656],
		 [ 240.51602851]]), array([[ -86.84292041],
		 [-114.12437351],
		 [ 203.11264832]]), array([[-51.05204629],
		 [-57.97011932],
		 [168.23228488]]), array([[ -25.79903668],
		 [-139.06100345],
		 [ 248.06228137]]), array([[-193.45812779],
		 [-116.55450795],
		 [ 135.39187735]]), array([[ -91.12813213],
		 [-111.74470892],
		 [ 150.61397733]]), array([[ -89.4296275 ],
		 [-117.79736921],
		 [ 196.30732053]]), array([[-156.41212161],
		 [-146.02467216],
		 [ 191.13039641]]), array([[ -60.65720996],
		 [-111.66378957],
		 [ 191.3402483 ]]), array([[-56.56159122],
		 [-72.97166982],
		 [149.97470497]]), array([[ -60.28586566],
		 [-111.66429463],
		 [ 196.1187917 ]]))
  New camera matrix (newcameramtx):
   [[784.57179685   0.         939.01168998]
   [  0.         784.35388599 554.71639175]
   [  0.           0.           1.        ]]
  Validation of distortion correction
  Saving mapx and mapy to 'custom_config.txt'
  No graphical environment detected. The output image has been saved to 'custom_config.txt'.
  ```

  If run in a terminal of a graphical desktop, the calibration and correction effects during execution will be displayed:

  <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/02_multimedia_application/sample_gdc/Calibration_Process.png" alt="Calibration Process" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

  <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/02_multimedia_application/sample_gdc/Correction_Effect.png" alt="Correction Effect" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Command-line options for `generate_custom_config.py`:

```bash
usage: generate_custom_config.py [-h] [-i INPUT_IMAGES_DIR] [-t TEST_IMAGE]
								 [-o OUTPUT_FILE]

Gdc calibration and image undistortion.

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT_IMAGES_DIR, --input_images_dir INPUT_IMAGES_DIR
						Directory containing the chessboard images.
  -t TEST_IMAGE, --test_image TEST_IMAGE
						File path of the image to be undistorted.
  -o OUTPUT_FILE, --output_file OUTPUT_FILE
						File path for the output configuration.
```

## 2-generate_bin

### Function Overview

This program reads a local `gdc_bin_custom_config.json` configuration file and generates the corresponding `gdc.bin` file.

#### Code Location and Directory Structure

- Code location: `/app/multimedia_samples/sample_gdc/2-generate_bin`
- Directory structure:

	```bash
	sample_gdc/
	├── 2-generate_bin
	│   ├── Makefile
	│   ├── gdc_bin_custom_config.json
	│   └── generate_bin.c
	```

### Compilation and Deployment

#### Compilation

- Enter the `sample_gdc/2-generate_bin` directory and run `make` to compile.
- The output artifact is `generate_bin`, located in the `sample_gdc/2-generate_bin` directory.

#### Program Deployment

After installing the hobot-multimedia-samples package and compiling, this sample's executable is located on the board at: `/app/multimedia_samples/sample_gdc/2-generate_bin`.

### Execution

#### How to Run the Program

Run `./generate_bin -h` directly to get help information:

```shell
# Enter /app/multimedia_samples/sample_gdc/2-generate_bin directory
./generate_bin -h
genereate_bin [-c json_config_file] [-o output_file]
```

#### Program Argument Options Description

**Options:**

- `[-c json_config_file]`: Specifies the JSON parameter file for configuring the GDC module (optional). Defaults to `./gdc_bin_custom_config.json`.

- `[-o output_file]`: Specifies the output path of the GDC bin file (optional). Defaults to `./gdc.bin`.

#### Execution Result

Run command:

```shell
# Enter /app/multimedia_samples/sample_gdc/2-generate_bin directory
./generate_bin
```

Execution log:

```shell
Gdc bin custom config: ./gdc_bin_custom_config.json
Generate gdc bin file: ./gdc.bin
gdc gen cfg_buf 0xffff82090010, size 10972
Generate bin file size:10972
```

## 3-gdc_static_valid

### Function Overview

The `gdc_static_valid` program reads a local NV12 YUV image, sends the `gdc.bin` file and the image together to GDC for transformation processing, and finally saves the result as a local NV12-format YUV image.

#### Code Location and Directory Structure

- Code location: `/app/multimedia_samples/sample_gdc/3-gdc_static_valid`
- Directory structure:

	```bash
	sample_gdc/
	├── 3-gdc_static_valid
	│   ├── Makefile
	│   ├── gdc_static_valid.c
	│   └── test_res
	│       ├── test_image_1920x1080.jpg
	│       └── test_image_1920x1080.yuv
	```

### Compilation and Deployment

#### Compilation

- Enter the `sample_gdc/3-gdc_static_valid` directory and run `make` to compile.
- The output artifact is `gdc_static_valid`, located in the `sample_gdc/3-gdc_static_valid` directory.

#### Program Deployment

After installing the hobot-multimedia-samples package and compiling, this sample's executable is located on the board at: `/app/multimedia_samples/sample_gdc/3-gdc_static_valid`.

### Execution

#### How to Run the Program

Run `./gdc_static_valid` directly to get help information:

```bash
Usage: gdc_static_valid [OPTIONS]
Options:
	c, --config <gdc_bin_file>    Specify the gdc configuration bin file.
	i, --input <input_file>       Specify the input image file.
	o, --output <output_file>     Specify the output image file.
	w, --iw <input_width>         Specify the width of the input image.
	h, --ih <input_height>        Specify the height of the input image.
	x, --ow [output_width]        Specify the width of the output image (optional).
	y, --oh [output_height]       Specify the height of the output image (optional).
	f, --feedback                 Specify feedback mode

If --ow and --oh are not specified, they will default to the input width and height, respectively.
```

#### Program Argument Options Description

Option descriptions for `gdc_static_valid`:

Options:

- `c, --config`: Specifies the `gdc.bin` configuration file.
- `i, --input`: Specifies the input NV12 image.
- `o, --output`: Specifies the output NV12 image.
- `w, --iw`: Specifies the input image width (horizontal resolution).
- `h, --ih`: Specifies the input image height (vertical resolution).
- `x, --ow`: Specifies the output image width (horizontal resolution) (optional). Defaults to the same value as `--iw`.
- `y, --oh`: Specifies the output image height (vertical resolution) (optional). Defaults to the same value as `--ih`.

#### Execution Result

Run the following command to perform static-image correction validation:

```bash
# Enter /app/multimedia_samples/sample_gdc/3-gdc_static_valid directory
./gdc_static_valid -c ../../vp_sensors/gdc_bin/imx219_gdc.bin -i test_res/test_image_1920x1080.yuv -o gdc_output_1920x1080.yuv -w 1920 -h 1080
```

Execution log:

```shell
GDC vnode work mode: vflow
config file: ../../vp_sensors/gdc_bin/imx219_gdc.bin
input image: test_res/test_image_1920x1080.yuv
output image: gdc_output_1920x1080.yuv
input:1920x1080
output:1920x1080
(read_yuvv_nv12_file):file read(test_res/test_image_1920x1080.yuv), y-size(2073600)
handle 34661 GDC dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0
```

## 4-gdc_stress_test

### Function Overview

The `gdc_stress_test` program reads a local NV12 YUV image, sends the `gdc.bin` file and the image together to GDC for transformation processing, and finally saves the result as a local NV12-format YUV image. It can specify the number of times GDC processing is performed, record the runtime, and calculate the frame rate (FPS) and total elapsed time.

#### Code Location and Directory Structure

- Code location: `/app/multimedia_samples/sample_gdc/4-gdc_stress_test`
- Directory structure:

	```bash
	sample_gdc/
	├── 4-gdc_stress_test
	│   ├── Makefile
	│   ├── gdc_1920x1080.bin
	│   ├── gdc_stress_test.c
	│   ├── test.sh
	│   └── test_res
	│       ├── test_image_1920x1080.jpg
	│       └── test_image_1920x1080.yuv
	```

### Compilation and Deployment

#### Compilation

- Enter the `sample_gdc/4-gdc_stress_test` directory and run `make` to compile.
- The output artifact is `gdc_stress_test`, located in the `sample_gdc/4-gdc_stress_test` directory.

#### Program Deployment

After installing the hobot-multimedia-samples package and compiling, this sample's executable is located on the board at: `/app/multimedia_samples/sample_gdc/4-gdc_stress_test`.

### Execution

#### How to Run the Program

Run `./gdc_stress_test` directly to get help information:

```bash
Usage: gdc_stress_test [OPTIONS]
Options:
	c, --config <gdc_bin_file>    Specify the gdc configuration bin file.
	i, --input <input_file>       Specify the input image file.
	o, --output <output_file>     Specify the output image file.
	w, --iw <input_width>         Specify the width of the input image.
	h, --ih <input_height>        Specify the height of the input image.
	x, --ow [output_width]        Specify the width of the output image (optional).
	y, --oh [output_height]       Specify the height of the output image (optional).
	C, --Count [run count]        Specify gdc sendframe and getframe count.
	p, --p [process id]           Specify id of process.
	f, --feedback                 Specify feedback mode

If --ow and --oh are not specified, they will default to the input width and height, respectively.
```

#### Program Argument Options Description

Option descriptions for `gdc_stress_test`:

Options:

- `c, --config`: Specifies the `gdc.bin` configuration file.
- `i, --input`: Specifies the input NV12 image.
- `o, --output`: Specifies the output NV12 image.
- `w, --iw`: Specifies the input image width (horizontal resolution).
- `h, --ih`: Specifies the input image height (vertical resolution).
- `x, --ow`: Specifies the output image width (horizontal resolution) (optional). Defaults to the same value as `--iw`.
- `y, --oh`: Specifies the output image height (vertical resolution) (optional). Defaults to the same value as `--ih`.
- `C, --Count`: Specifies the number of times the image is sent to the GDC module.
- `p, --p`: Specifies the process id.
- `f, --feedback`: Uses feedback mode.

#### Execution Result

Run command:

```bash
# Enter /app/multimedia_samples/sample_gdc/4-gdc_stress_test directory
sh test.sh
```

Execution log:

```shell
root@ubuntu:/app/multimedia_samples/sample_gdc/4-gdc_stress_test# GDC vnode work mode: vflow
GDC vnode work mode: vflow
GDC vnode work mode: vflow
config file: ./gdc_1920x1080.bin
config file: ./gdc_1920x1080.bin
config file: ./gdc_1920x1080.bin
input image: ./test_res/test_image_1920x1080.yuv
input image: ./test_res/test_image_1920x1080.yuv
input image: ./test_res/test_image_1920x1080.yuv
output image: ./gdc_output_1920x1080.yuv
output image: ./gdc_output_1920x1080.yuv
output image: ./gdc_output_1920x1080.yuv
input:1920x1080
input:1920x1080
input:1920x1080
output:1920x1080
output:1920x1080
output:1920x1080
(read_yuvv_nv12_file):file read(./test_res/test_image_1920x1080.yuv), y-size(2073600)
(read_yuvv_nv12_file):file read(./test_res/test_image_1920x1080.yuv), y-size(2073600)
(read_yuvv_nv12_file):file read(./test_res/test_image_1920x1080.yuv), y-size(2073600)
gdc temp fps [process3] = 150
gdc temp fps [process2] = 125
gdc temp fps [process1] = 125
gdc temp fps [process3] = 125
gdc temp fps [process2] = 116
gdc temp fps [process1] = 116
gdc temp fps [process3] = 116
gdc temp fps [process2] = 150
gdc temp fps [process1] = 150
gdc temp fps [process3] = 150
gdc temp fps [process2] = 137
.......
Gdc time consuming [process2]: 70
fps average gdc [process2] = 142
Gdc time consuming [process1]: 70
fps average gdc [process1] = 142
Gdc time consuming [process3]: 70
fps average gdc [process3] = 142
```
:::info
- The output above is only an example; the actual output depends on the board-side execution.
- The stress test script runs the stress test program in the background continuously and stops automatically after a period of time. To stop it early, use the command: `sudo killall gdc_stress_test`
:::

## 5-gdc_equisolid
### Function Overview

The `gdc_equisolid` program reads a local NV12 YUV image, sends the image to GDC for panoramic correction processing, and finally saves the corrected result as a local NV12-format YUV image.

#### Code Location and Directory Structure

- Code location: `/app/multimedia_samples/sample_gdc/5-gdc_equisolid`
- Directory structure:

	```bash
	sample_gdc/
	├── 5-gdc_equisolid
	│   ├── Makefile
	│   └── gdc_equisolid.c
	```

### Compilation and Deployment

#### Compilation

- Enter the `sample_gdc/5-gdc_equisolid` directory and run `make` to compile.
- The output artifact is `gdc_equisolid`, located in the `sample_gdc/5-gdc_equisolid` directory.

#### Program Deployment

After installing the hobot-multimedia-samples package and compiling, this sample's executable is located on the board at: `/app/multimedia_samples/sample_gdc/5-gdc_equisolid`.

### Execution

#### How to Run the Program

Run `./gdc_equisolid -h` directly to get help information:

```bash
Usage: gdc_equisolid [OPTIONS]
Options:
	i, --input <input_file>       Specify the input image file.
	o, --output <output_file>     Specify the output image file.
	w, --iw <input_width>         Specify the width of the input image.
	h, --ih <input_height>        Specify the height of the input image.
	f, --feedback                 Specify feedback mode
```

#### Program Argument Options Description

Option descriptions for `gdc_equisolid`:

Options:

- `i, --input`: Specifies the input NV12 image.
- `o, --output`: Specifies the output NV12 image (optional).
- `w, --iw`: Specifies the input image width (horizontal resolution).
- `h, --ih`: Specifies the input image height (vertical resolution).
- `f, --feedback`: Uses feedback mode.

#### Execution Result

Run the following command to perform panoramic correction validation on a static image:

```bash
# Enter /app/multimedia_samples/sample_gdc/5-gdc_equisolid directory
./gdc_equisolid -i ../3-gdc_static_valid/test_res/test_image_1920x1080.yuv --iw 1920 --ih 1080
```

Execution log:

```bash
GDC vnode work mode: vflow
input file: ../3-gdc_static_valid/test_res/test_image_1920x1080.yuv
output file: gdc_output_1920x1080.yuv
input:1920x1080
(read_yuvv_nv12_file):file read(../3-gdc_static_valid/test_res/test_image_1920x1080.yuv), y-size(2073600)
handle 34661 GDC dump yuv 1920x1080(stride:1920), buffer size: 2073600 + 1036800 frame id: 0, timestamp: 0
```

## 6-gdc_transformation

### Function Overview

The `gdc_transformation` described in this document implements the GDC module to apply 180-degree linear transformation, cylindrical transformation, equidistant transformation, and keystone correction + dewarping to the feedback input images.

#### Software Architecture Description

The `gdc_transformation` program uses a feedback workflow: it reads the original YUV file and the JSON file generated by the GDC Tool from system storage as the input image for GDC. It relies on `libgdcbin.so` to compute the GDC coordinate points, and saves the transformation result of the image as a local NV12-format YUV image.

The JSON files generated by the GDC Tool are all in the `gdc_res` directory. The current `gdc_res` directory contains four JSON files, whose transformation effects are Affine, Equisolid (cylinder), Equidistant, and Keystone+dewarping respectively. `gdc_transformation` dumps four YUV images based on these four JSON files.

Note: The number of JSON files in the `gdc_res` directory determines the number of YUV images that will be dumped.

#### Code Location and Directory Structure

- Code location: `/app/multimedia_samples/sample_gdc/6-gdc_transformation`
- Directory structure:

	```bash
	sample_gdc/
	└── 6-gdc_transformation
		├── Makefile
		├── gdc_res
		│   ├── Affine.json
		│   ├── Equidistant.json
		│   ├── Equisolid_cylinder.json
		│   ├── Keystone_dewarping.json
		│   └── test_building_1920x1080.yuv
		└── gdc_transformation.c
	```
The root directory contains the Makefile. The `gdc_res` directory contains resource files, such as JSON files generated by the GDC Tool and YUV images. `gdc_transformation.c` is the file where the main entry is located.

### Compilation and Deployment

#### Compilation

- Enter the `sample_gdc/6-gdc_transformation` directory and run `make` to compile.
- The output artifact is `gdc_transformation`, located in the `sample_gdc/6-gdc_transformation` directory.

#### Program Deployment

After installing the hobot-multimedia-samples package and compiling, this sample's executable is located on the board at: `/app/multimedia_samples/sample_gdc/6-gdc_transformation`.

### Execution

#### How to Run the Program

Run `./gdc_transformation` directly to get help information:

```bash
Usage: gdc_transformation [OPTIONS]
Options:
  i, --input <input_file>       Specify the input image file.
  x, --ix <input_width>         Specify the width of the input image.
  y, --iy <input_height>        Specify the height of the input image.
```

#### Program Argument Options Description

Option descriptions for `gdc_transformation`:

Options:

- `i, --input`: Specifies the input NV12 image.
- `x, --ix`: Specifies the input image width (horizontal resolution).
- `y, --iy`: Specifies the input image height (vertical resolution).

#### Execution Result

Run the following command to perform transformation validation on a static image:

```bash
# Enter /app/multimedia_samples/sample_gdc/6-gdc_transformation directory
./gdc_transformation -i gdc_res/test_building_1920x1080.yuv --ix 1920 --iy 1080
```

Execution log:

```bash
# ./gdc_transformation -i gdc_res/test_building_1920x1080.yuv --ix 1920 --iy 1080
input file: gdc_res/test_building_1920x1080.yuv
input:1920x1080
(read_yuvv_nv12_file):file read(gdc_res/test_building_1920x1080.yuv), y-size(2073600)
gdc gen cfg_buf 0xaaab00d46460, size 5956
Dump image to file(Equidistant.yuv), size(2073600) + size1(1036800) succeeded
gdc gen cfg_buf 0xaaab00d868b0, size 7756
Dump image to file(Affine.yuv), size(2073600) + size1(1036800) succeeded
gdc gen cfg_buf 0xaaab00d868b0, size 5884
Dump image to file(Keystone_dewarping.yuv), size(2073600) + size1(1036800) succeeded
gdc gen cfg_buf 0xaaab00d868b0, size 8548
Dump image to file(Equisolid_cylinder.yuv), size(2073600) + size1(1036800) succeeded
```

Option descriptions for `gdc_transformation`:

```bash
#./gdc_transformation -h
Usage: gdc_transformation [OPTIONS]
Options:
  i, --input <input_file>       Specify the input image file.
  x, --ix <input_width>         Specify the width of the input image.
  y, --iy <input_height>        Specify the height of the input image.
```

#### Description of Execution Results
The original image is shown below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/02_multimedia_application/sample_gdc/Original_Image.png" alt="Actual Image Showing Execution Results" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

After parsing and transforming each JSON file separately, four processed NV12-format YUV images are output. The results are shown below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/02_multimedia_application/sample_gdc/Transformed_Effect.png" alt="Transformation Effect" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## FAQ

### JSON Configuration Parsing or Bin Generation Failure

**Symptom**: When `2-generate_bin` generates the bin, it outputs `Generate bin file failed` or reports a parsing error.

**Cause**: The `gdc_bin_custom_config.json` file has a format error (missing fields or type mismatch), or the input/output resolution exceeds the range supported by GDC.

**Solution**: Verify the JSON fields against the examples in `custom_config.txt` / `generate_custom_config.py`; first use `1-custom_config` to generate a valid configuration, then convert it to bin.

### Abnormal Image After Distortion Correction

**Symptom**: The output image of `3-gdc_static_valid` is black, misaligned, or has the wrong size.

**Cause**: The input/output geometry configured in the bin does not match the actual input image, or `2-generate_bin` was not run first to generate the corresponding bin.

**Solution**: Make sure to use the bin generated by `2-generate_bin` (`gdc.bin`), and keep the input image resolution consistent with the bin configuration.

### Insufficient Memory During Stress Test or Transformation

**Symptom**: `4-gdc_stress_test` / `6-gdc_transformation` reports a memory allocation failure.

**Cause**: Multiple processing channels request large blocks of ION memory at the same time, exceeding the system limit.

**Solution**: Reduce the number of concurrent channels or lower the resolution; adjust the system ION memory allocation if necessary.

## Related Documentation

- [Sample Code Introduction](./01_overview.md)
- [Multimedia API Reference](../01_multimedia_api/01_hbn_api.md)
