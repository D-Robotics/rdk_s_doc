---
sidebar_position: 4
title: "GDC Tool"
description: "RDK S100/S600 GDC Tool simulation tool usage guide"
---

# GDC Tool

## GDC Tool Introduction

GDC Tool is a tool for simulating processing effects on a PC. Users can prepare jpg images and load them into gdc-tool for offline correction. After correction is complete, you can directly save a bin file for hardware correction, or save a layout.json file and then generate a bin for hardware correction.

### GDC Tool Startup

#### Windows Environment

- **Environment setup**: requires Node.js; download from [https://nodejs.cn/download/](https://nodejs.cn/download/).
- **Obtaining the tool**: download the gdc tool (gdc-tool-xxxx-windows) from the release package; the path is `software_tools/gdc_tools/` in the release package.
- **Install dependencies**: in the Windows command line, enter the gdc tool directory (such as gdc-tool-gui-xxxx-windows) and run `npm install express`.
- **Start the application**: run `node.exe app.js` in that directory, and log in with the Chrome browser at [http://localhost:3000/](http://localhost:3000/).

#### Unix Environment

- **Environment setup**: on mac, run `brew install node`.
- **Install dependencies**: run `npm install -production` in the tool directory.
- **Start the application**: run `node app.js` and open the web page to log in at [http://localhost:3000/](http://localhost:3000/).

#### Start Simulation

Using GDC Tool generally requires the following steps:

![GDC Tool simulation flow](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/image-20250107-164759.png)

The green arrows in the figure above correspond one-to-one with the steps below.

1. After successfully logging in to the web page, upload the prepared sensor-captured image. Before uploading, convert the YUV image to a jpg image.
   You can use ffmpeg for conversion:

   ```shell
   ffmpeg -s 1920x1080 -pix_fmt yuv420p -i handle_100197_isp_chn0_1920x1080_stride_1920_frameid_0_ts_2411352368066.yuv  output.jpg
   ```

2. Confirm the transformation mode according to the usage scenario. Set Transformation to the corresponding mode; if using custom mode, you also need to prepare and upload the GDC correction calibration parameter file.
3. Configure the Input parameters; for details, see [Transformation Mode Parameter Description](#transformation-mode-parameter-description).
4. Configure the Output parameters; for details, see [Transformation Mode Parameter Description](#transformation-mode-parameter-description).
5. Configure the Settings parameters; for details, see [Transformation Mode Parameter Description](#transformation-mode-parameter-description).
6. After the parameters are configured successfully, click Preview to preview and confirm whether the result meets expectations.
7. After the simulation effect meets expectations, export the layout.json file.
8. After the simulation effect meets expectations, you can also export a bin file for direct use.

For how to use the exported files, see the sample_gdc usage guide:

- [sample_gdc Usage Guide](../../multimedia_sample/sample_gdc.md)

:::caution Note
In steps 7 and 8, the exported bin file and json file are alternatives; only one of them is needed.
:::

## Transformation Modes in GDC Tool

GDC Tool provides six transformation modes: Affine, Equisolid, Equisolid(cylinder), Equidistant, Custom, and Keystone+dewarping. For their correspondence with the transformation modes in the software, see the transformation_t description in [GDC Bin Generation API](./gdc_bin_api.md#transformation_t).

| Transformation Mode | Purpose |
|---|---|
| Affine | Linear transformation, simple image rotation, no distortion correction |
| Equisolid | Panoramic transformation, largest transformation grid |
| Equisolid (cylinder) | Cylindrical transformation |
| Equidistant | Equidistant transformation, distances remain equidistant after transformation |
| Keystone + dewarping | Has two more parameters than Equidistant, trapezoid_left_angle and trapezoid_right_angle; when both are 90° the effect is identical to Equidistant |
| Custom | User-defined transformation |

All transformation types have the following three common parameters: Pan, Tilt, and Zoom (using Equidistant transformation with 1280×720 input/output as an example). In the figures below, the blue rectangle indicates that only the special parameter is set to that value while other parameters remain default.

### Pan

Shift the transformation grid horizontally (-1280, +1280) by a given number of pixels:

![Pan](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-1.png)

### Tilt

Shift the transformation grid vertically (-720, +720) by a given number of pixels:

![Tilt](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-2.png)

### Zoom

Scale the transformation output by a given factor (0, +∞):

![Zoom](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-3.png)

## Affine

### Function Description

Provides linear transformation.

![Affine](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-4.png)

### Member Description

| Member | Meaning |
|---|---|
| int32_t pan | default 0, unchanged |
| int32_t tilt | default 0, unchanged |
| zoom | Scale the transformation output by a given factor |
| double angle (rotation) | 0/90/180/270 |

:::caution Note
- The width of the input and output sizes should be aligned to 16 pixels.
- The zoom parameter must be >=1.03 when the rotation angle is 180 or 270
:::

## Equisolid

### Function Description

This transformation provides equisolid (panoramic) correction and displays the result as a projection on a plane.

![Equisolid](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-5.png)

### Member Description

| Member | Meaning |
|---|---|
| int32_t pan | default 0, unchanged |
| int32_t tilt | default 0, unchanged |
| zoom | Scale the transformation output by a given factor |
| double strength | Transformation strength along the X axis (non-negative) |
| double strengthY | Transformation strength along the Y axis (non-negative) |
| double angle (rotation) | 0/90/180/270 |

:::caution Note
The width of the input and output sizes should be aligned to 16 pixels.
:::

strength x debug effect (X-axis transformation strength, value range 0~+∞):

![strength x](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-6.png)

strength y debug effect (Y-axis transformation strength, value range 0~+∞):

![strength y](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-7.png)

Rotation debug effect (value range -180 to 180):

![Rotation](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-8.png)

## Equisolid(cylinder)

### Function Description

This transformation provides equisolid correction for a complete fisheye frame projected onto a cylindrical panorama.

![Equisolid cylinder](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-9.png)

### Member Description

| Member | Meaning |
|---|---|
| int32_t pan | default 0, unchanged |
| int32_t tilt | default 0, unchanged |
| zoom | Scale the transformation output by a given factor |
| strength | Transformation strength |
| double angle (rotation) | 0/90/180/270 |

:::caution Note
The width of the input and output sizes should be aligned to 16 pixels.
:::

strength debug effect (transformation strength, 0~+∞):

![strength](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-10.png)

rotation debug effect (-180~+180):

![rotation](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-11.png)

## Equidistant

### Function Description

The equidistant transformation contains many parameters, allowing a range of different target planes to be provided for the projection, so that users can more freely choose the desired region of the fisheye frame to transform.

![Equidistant](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-12.png)

### Member Description

| Member | Meaning |
|---|---|
| int32_t pan | Shift the transformation grid horizontally by a given number of pixels |
| int32_t tilt | Shift the transformation grid vertically by a given number of pixels |
| zoom | Scale the transformation output by a given factor |
| double angle (rotation) | Image rotation angle |
| double elevation | Elevation angle of the projection axis, range 0-90 |
| double azimuth | Azimuth angle of the projection axis; when elevation is 0, azimuth has no visible effect |
| int32_t keep_ratio | When enabled, the FOV height parameter is ignored and calculated automatically to keep the same horizontal/vertical stretch strength |
| double FOV_h | Horizontal output field of view size (degrees), valid value 0-180 |
| double FOV_w | Vertical output field of view size (degrees), valid value 0-180 |
| double cylindricity_y | Sphericity of the target projection along the Y axis, 0-1, 1 is spherical; when it is 1 and cylindricity_x is 0, the projection forms a cylinder along the Y axis |
| double cylindricity_x | Sphericity of the target projection along the X axis, 0-1, 1 is spherical; when it is 1 and cylindricity_y is 0, the projection forms a cylinder along the X axis |

:::caution Note
- The width of the input and output sizes should be aligned to 16 pixels.
- Normal vision is about 90°. For transformations with cylindricity 0, a field of view width/height of 180 causes infinite image stretching.
- When both cylindricity_x and cylindricity_y are 1, the projection is spherical; when both are 0, the transformation is rectangular.
:::

elevation debug effect:

![elevation](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-13.png)

azimuth debug effect:

![azimuth](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-14.png)

rotation debug effect:

![rotation](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-15.png)

cylindricity x debug effect (sphericity of the target projection along the X axis, 0-1, 1 is spherical; when it is 1 and cylindricity_y is 0, the projection forms a cylinder along the X axis):

![cylindricity x](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-16.png)

cylindricity y debug effect (sphericity of the target projection along the Y axis, 0-1, 1 is spherical; when it is 1 and cylindricity_x is 0, the projection forms a cylinder along the Y axis):

![cylindricity y](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-17.png)

## Custom

### Function Description

With the custom transformation, each polygon in the input image is transformed into a square. The four neighboring input points of any shape become a square after transformation, but the shape and position of the polygon change after transformation.

![Custom](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-18.png)

The custom transformation is used to create transformations that cannot be described by any built-in transformation. To correct arbitrary distortion, a special calibration file config0.txt must be provided to the GDC tool, as shown below.

![Custom calibration file](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-19.png)

### Member Description

| Member | Meaning |
|---|---|
| int32_t pan | Shift the transformation grid horizontally by a given number of pixels, default 0 |
| int32_t tilt | Shift the transformation grid vertically by a given number of pixels, default 0 |
| zoom | Scale the transformation output by a given factor |
| char custom_file[128] | Sampling point file name |
| custom_tranformation_t custom | Parsed custom transformation structure |

**Sampling Point File Explanation**

Sampling point file rules:

1. The first line indicates whether full tile is enabled in pixel calculation; 1 is enabled, 0 is disabled.
2. The second line is the number of pixels to skip when full tile is enabled; it must be greater than 0, and the smaller the number, the slower libgdc performance (slower performance means a larger config.bin and a longer time for libgdc to generate config.bin).
3. The third line is the number of sampling points in the vertical and horizontal directions; the first value Y is the number of sampling points in the vertical direction, and the second value X is the number of sampling points in the horizontal direction.
4. The fourth line is the center point of the selected area, usually (Y-1)/2, (X-1)/2.
5. Calibration points must be int or float type greater than or equal to 0, and calibration points in two adjacent lines must not be duplicated. Eg. The figure below is a partial screenshot of the data; lines 5 to 9 are the coordinate values of the calibration points in the source image, in the format Y: X. In the figure below, there are 1081x1921 calibration points in total.

The figure below is a partial excerpt of the data; starting from line 5 are the coordinate values of the sampling points in the source image, in the format Y:X. There are Y×X sampling points in total:

![Sampling point data](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-20.png)

6. Sampling points must be equidistant, which means the resolution of the output image depends on the number of sampling points.

![Sampling point resolution](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-21.png)

For example, when the output image Width = 100, Height is calculated as 340; the calculation is: 100/height = (96-1)/(324-1).

The figure below is a simpler 3×3 coordinate point transformation example:

![3x3 coordinate points](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-22.png)

**Downsampling**

The `skip_point` function determines whether the current point can be skipped, to achieve downsampling. Note that the width and height are the actual width and height plus 1 (width + 1, height + 1):

```c
uint32_t skip_point(uint32_t width, uint32_t height, uint32_t x, uint32_t y)
{
    const uint32_t sample_points = 32;
    uint32_t step_x = floor((ceil(((float)width) / (sample_points - 4)) + 1) / 2.) * 2;
    uint32_t step_y = floor((ceil(((float)height) / (sample_points - 4)) + 1) / 2.) * 2;
    uint32_t grid_fit_x = ((x % step_x == step_x / 2) || (x - 1) % step_x == step_x / 2 ||
             (x % step_x == 0) || (x - 1) % step_x == 0 || x == 0 || x == 1);
    uint32_t grid_fit_y = ((y % step_y == step_y / 2) || (y - 1) % step_y == step_y / 2 ||
             (y % step_y == 0) || (y - 1) % step_y == 0 || y == 0 || y == 1);

    return !((grid_fit_x && grid_fit_y) || (x >= width - 2) || (y >= height - 2));
}
```

Usage example, downsampling sampling points of width 608 and height 600:

```c
int row_start = 0, row_end = 601;
int col_start = 0, col_end = 609;
int necessary_point = 1;

for (int i = row_start; i < row_end; i++) {
    for (int j = col_start; j < col_end; j++) {
        int x = j - col_start;
        int y = i - row_start;

        necessary_point = skip_point(col_end - col_start, row_end - row_start, x, y);
        if (necessary_point) {
            /* idx_x, idx_y are the sampling point coordinates; required points are written to the sampling point file */
        } else {
            /* Write 0 for non-required points, which is equivalent to skipping that point */
        }
    }
}
```

## Keystone+dewarping

### Function Description

![Keystone+dewarping](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-23.png)

### Member Description

| Member | Meaning |
|---|---|
| int32_t pan | Shift the transformation grid horizontally by a given number of pixels |
| int32_t tilt | Shift the transformation grid vertically by a given number of pixels |
| zoom | Scale the transformation output by a given factor |
| double angle (rotation) | Image rotation angle |
| double elevation | Elevation angle of the projection axis, range 0-90 |
| double azimuth | Azimuth angle of the projection axis; no visible effect when elevation is 0 |
| int32_t keep_ratio | When enabled, the FOV height parameter is ignored and calculated automatically to keep the same horizontal/vertical stretch strength |
| double FOV_h | Horizontal output field of view size (degrees), valid value 0-180 |
| double FOV_w | Vertical output field of view size (degrees), valid value 0-180 |
| double cylindricity_y | Sphericity of the target projection along the Y axis (0-1), 1 is spherical; when it is 1 and cylindricity_x is 0, the projection forms a cylinder along the Y axis |
| double cylindricity_x | Sphericity of the target projection along the X axis (0-1), 1 is spherical; when it is 1 and cylindricity_y is 0, the projection forms a cylinder along the X axis |
| double trapezoid_left_angle | Default 90, range 0.1-90; angle of the left boundary relative to the bottom boundary in the transformation grid |
| double trapezoid_right_angle | Default 90, range 0.1-90; angle of the right boundary relative to the bottom boundary in the transformation grid |

## Transformation Mode Parameter Description

The configuration file is generated by GDC Tool and stored as layout.json. Different transformation modes have different parameters; taking keystone+dewarping mode and custom mode as examples, the configuration parameters are described below.

### keystone+dewarping Mode

```bash
{
  "inputRes": [
    1920,  /* Width of the input image */
    1080   /* Height of the input image */
  ],
  "param": {
    "fov": 180,      /* Field of view of the input image */
    "diameter": 1080, /* Diameter of the input image, controls the overall size of the transformation grid */
    "offsetX": 0,    /* Horizontal offset of the transformation grid */
    "offsetY": 0     /* Vertical offset of the transformation grid */
  },
  "outputRes": [
    1920, /* Width of the output image */
    1080  /* Height of the output image */
  ],
  "transformations": [
    {
      "transformation": "Dewarp_keystone", /* Transformation mode */
      "position": [ /* Output image ROI region */
        0,    /* Horizontal offset of the output ROI */
        0,    /* Vertical offset of the output ROI */
        1920, /* Width of the output ROI */
        1080  /* Height of the output ROI */
      ],
      "param": {
        "left_base_angle": 90,   /* Default 90, range 0.1~90; angle of the left boundary relative to the bottom boundary */
        "right_base_angle": 90,  /* Default 90, range 0.1~90; angle of the right boundary relative to the bottom boundary */
        "azimuth": 90,           /* Azimuth of the projection axis; no visible effect when elevation is 0 */
        "elevation": 0,          /* Elevation of the projection axis, 0~90 */
        "rotation": 0,           /* Rotation angle of the output image */
        "fovWidth": 90,          /* Horizontal output field of view (degrees), 0~180 */
        "fovHeight": 90,         /* Vertical output field of view (degrees), 0~180 */
        "keepRatio": 0,          /* When 1, fovHeight is ignored and calculated automatically to keep horizontal/vertical stretch equal */
        "cylindricityX": 1,      /* Sphericity of the target projection along the X axis, 0~1; 1 is spherical */
        "cylindricityY": 1       /* Sphericity of the target projection along the Y axis, 0~1; 1 is spherical */
      },
      "ptz": [
        0, /* pan */
        0, /* tilt */
        1  /* zoom */
      ],
      "roi": { /* Input image ROI region */
        "x": 0,
        "y": 0,
        "w": 1920,
        "h": 1080
      }
    }
  ],
  "mode": "semiplanar420",  /* Processing format */
  "eccMode": "eccDisabled", /* ECC mode */
  "colourspace": "yuv"      /* Data format */
}
```

### custom Mode

```bash
{
  "inputRes": [
    1280, /* Input width */
    720   /* Input height */
  ],
  "param": {
    "fov": 192,    /* Field of view */
    "diameter": 720, /* Diameter */
    "offsetX": 0,
    "offsetY": 0
  },
  "outputRes": [
    560, /* Output width */
    258  /* Output height */
  ],
  "transformations": [
    {
      "transformation": "Custom", /* Transformation mode */
      "position": [ /* Output ROI */
        0,
        0,
        560,
        258
      ],
      "ptz": [
        0, /* pan */
        0, /* tilt */
        1  /* zoom */
      ],
      "roi": { /* Ignored in custom mode */
        "x": 0,
        "y": 0,
        "w": 0,
        "h": 0
      },
      "param": {
        "customTransformation": "/path_to/camera_0_gdc.txt" /* Path to the coordinate point file */
      }
    }
  ],
  "mode": "semiplanar420",
  "eccMode": "eccDisabled",
  "colourspace": "yuv"
}
```

:::caution Note
1. ecc mode is always set to ecc disabled; ecc mode can be optionally enabled but has no actual effect.
2. When parameters are decimals, floating-point precision needs 8 decimal places or more; otherwise the generated bin may be inconsistent.
3. When filling in the data structure or json, all items in the examples for each mode should be included.
4. For non-custom modes, the roi parameter in the configuration file represents the ROI of the input image.
5. The position parameter in the configuration file represents the ROI of the output image.
:::

### Affine

Configuration file:

```bash
{
   "inputRes": [1920, 1080],
   "param": { "fov": 160, "diameter": 1080, "offsetX": 0, "offsetY": 0 },
   "outputRes": [1920, 1080],
   "transformations": [
       {
           "transformation": "Affine",
           "position": [0, 0, 1920, 1080],
           "param": { "rotation": 0 },
           "ptz": [0, 0, 1],
           "roi": { "x": 0, "y": 0, "w": 1920, "h": 1080 }
       }
   ],
   "mode": "semiplanar420",
   "eccMode": "eccDisabled",
   "colourspace": "yuv"
}
```

Input image plus transformation grid:

![Affine input + grid](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-24.png)

Output image:

![Affine output](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-25.png)

### Equisolid

Configuration file:

```bash
{
   "inputRes": [1920, 1080],
   "param": { "fov": 160, "diameter": 1080, "offsetX": 0, "offsetY": 0 },
   "outputRes": [1920, 1080],
   "transformations": [
       {
           "transformation": "Panoramic",
           "position": [0, 0, 1920, 1080],
           "param": { "strength": 1, "strengthY": 1, "rotation": 0 },
           "ptz": [0, 0, 1],
           "roi": { "x": 0, "y": 0, "w": 1920, "h": 1080 }
       }
   ],
   "mode": "semiplanar420",
   "eccMode": "eccDisabled",
   "colourspace": "yuv"
}
```

Input image plus transformation grid:

![Equisolid input + grid](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-26.png)

Output image:

![Equisolid output](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-27.png)

### Equisolid(cylinder)

Configuration file:

```bash
{
   "inputRes": [1920, 1080],
   "param": { "fov": 160, "diameter": 1080, "offsetX": 0, "offsetY": 0 },
   "outputRes": [1920, 1080],
   "transformations": [
       {
           "transformation": "Stereographic",
           "position": [0, 0, 1920, 1080],
           "param": { "strength": 1, "rotation": 0 },
           "ptz": [0, 0, 1],
           "roi": { "x": 0, "y": 0, "w": 1920, "h": 1080 }
       }
   ],
   "mode": "semiplanar420",
   "eccMode": "eccDisabled",
   "colourspace": "yuv"
}
```

Input image plus transformation grid:

![Equisolid cylinder input + grid](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-28.png)

Output image:

![Equisolid cylinder output](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-29.png)

### Equidistant

Configuration file:

```bash
{
   "inputRes": [1920, 1080],
   "param": { "fov": 160, "diameter": 1080, "offsetX": 0, "offsetY": 0 },
   "outputRes": [1920, 1080],
   "transformations": [
       {
           "transformation": "Universal",
           "position": [0, 0, 1920, 1080],
           "param": {
               "azimuth": 0, "elevation": 0, "rotation": 0,
               "fovWidth": 90, "fovHeight": 90, "keepRatio": 0,
               "cylindricityX": 1, "cylindricityY": 1
           },
           "ptz": [0, 0, 1],
           "roi": { "x": 0, "y": 0, "w": 1920, "h": 1080 }
       }
   ],
   "mode": "semiplanar420",
   "eccMode": "eccDisabled",
   "colourspace": "yuv"
}
```

Input image plus transformation grid:

![Equidistant input + grid](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-30.png)

Output image:

![Equidistant output](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-31.png)

### Custom

Input 1280×720, output 560×258. Configuration file:

```bash
{
   "inputRes": [1280, 720],
   "param": { "fov": 192, "diameter": 720, "offsetX": 0, "offsetY": 0 },
   "outputRes": [560, 258],
   "transformations": [
       {
           "transformation": "Custom",
           "position": [0, 0, 560, 258],
           "ptz": [0, 0, 1],
           "roi": { "x": 0, "y": 0, "w": 1280, "h": 720 },
           "param": { "customTransformation": "/path_to/camera_0_gdc_config_3.1.txt" }
       }
   ],
   "mode": "semiplanar420",
   "eccMode": "eccDisabled",
   "colourspace": "yuv"
}
```

Input image plus transformation grid:

![Custom input + grid](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-32.png)

Output image:

![Custom output](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-33.png)

### Keystone+dewarping

Configuration file:

```bash
{
   "inputRes": [1920, 1080],
   "param": { "fov": 180, "diameter": 1080, "offsetX": 0, "offsetY": 0 },
   "outputRes": [1920, 1080],
   "transformations": [
       {
           "transformation": "Dewarp_keystone",
           "position": [0, 0, 1920, 1080],
           "param": {
               "left_base_angle": 90, "right_base_angle": 90,
               "azimuth": 0, "elevation": 0, "rotation": 0,
               "fovWidth": 90, "fovHeight": 90, "keepRatio": 0,
               "cylindricityX": 1, "cylindricityY": 1
           },
           "ptz": [0, 0, 1],
           "roi": { "x": 0, "y": 0, "w": 1920, "h": 1080 }
       }
   ],
   "mode": "semiplanar420",
   "eccMode": "eccDisabled",
   "colourspace": "yuv"
}
```

Input image plus transformation grid:

![Keystone input + grid](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-34.png)

Output image:

![Keystone output](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/gdc/gdc_tool/3-35.png)
