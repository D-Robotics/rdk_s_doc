---
sidebar_position: 1
title: "V4L2 GMSL SERDES Camera Driver Development Guide"
description: "V4L2 GMSL sensor serdes interface, dtbo, gain LUT, exposure sync, and depth cameras"
---

# V4L2 GMSL SERDES Camera Bring-Up

## V4L2 GMSL SerDes Interface Usage

Camsys supports sensors with Maxim serializers; the camera daughter board is equipped with the Maxim deserializer MAX96712 by default. A GMSL sensor is also integrated into the v4l2 framework as a v4l2 subdev; here the serializer and deserializer drivers provide a set of operation functions for the GMSL sensor driver and are not implemented as v4l2 subdevs.

![GMSL SerDes interface framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/camera_bringup/camera_bringup_11.png)

The serdes-related data structures and callback functions are defined in `kernel/include/media/i2c/serdes_core.h`; include this header file with `#include <media/i2c/serdes_core.h>`. This section uses the AR0820C GMSL sensor as an example to introduce camsys GMSL sensor development.

### New Sensor Structure Members

```c
struct ar0820 {
    // ...
    struct serdes_device *ser_dev;
    struct serdes_device *dser_dev;
    struct serdes_ctx g_ctx;
    // ..
};
```

The sensor driver needs to include the `ser_dev` and `dser_dev` structures to operate the serializer and deserializer, and the `serdes_ctx g_ctx` member to store serdes-related attributes. The main structure members used are described below:

```c
struct serdes_ctx {
    u32 serdes_csi_link;    // Stores the deserializer port value in the sensor driver
    u32 ser_reg;            // Target value for serializer i2c address mapping
    u32 sdev_reg;           // Actual i2c address of the sensor
    u32 sdev_def;           // Target value for sensor i2c address mapping
    struct device *sen_dev;
    u32 lane_num;           // Number of mipi data lanes connecting the sensor and serializer
    u32 data_type;          // Data type output by the sensor
    u32 dst_vc;             // Virtual channel output by the sensor
};
```

### serdes Callback Functions

Both the serializer and deserializer provide the following callback functions for the sensor driver to call; calls must use the `SERDES_OP` macro:

```c
/* By default, a return value >= 0 indicates success, and < 0 indicates failure */
struct serdes_ops {
    /* Used to initialize the serializer and deserializer with only basic configurations */
    int (*init)(struct serdes_device *serdes_dev);
    /* Currently used for additional initialization for d457 -> max9295a */
    int (*init_ex)(struct serdes_device *serdes_dev);
    /* Reserved */
    int (*reset)(struct serdes_device *dev);
    /* Passes the parsed dts values to the serializer and deserializer via serdes_ctx */
    int (*set_ctx)(struct serdes_device *serdes_dev, struct serdes_ctx *ctx);
    /* Used by the deserializer to establish a link */
    int (*setup_link)(struct serdes_device *serdes_dev, struct device *sen_dev);
    /* Used as a pair to ensure stability during address remapping */
    int (*remote_contrl_get)(struct serdes_device *serdes_dev, struct device *sen_dev);
    int (*remote_contrl_put)(struct serdes_device *serdes_dev);
    /* Called by the serializer to remap the i2c addresses of the serializer and sensor */
    int (*map_addr)(struct serdes_device *serdes_dev);
    /* Pull a serializer mfp high/low */
    int (*enable_mfp)(struct serdes_device *serdes_dev, uint8_t gpio_index);
    int (*clear_mfp)(struct serdes_device *serdes_dev, uint8_t gpio_index);
    /* The deserializer enables mipi tx and starts streaming */
    int (*set_stream)(struct serdes_device *serdes_dev, struct device *sen_dev, int enable);
    /* Configures gmsl video pipe attributes for the deserializer and serializer */
    int (*set_pipe)(struct serdes_device *serdes_dev, struct device *sen_dev);
    /* Flexibly configures pipes for complex scenarios */
    int (*set_pipe_ex)(struct serdes_device *serdes_dev, struct device *sen_dev,
                       uint8_t pipe, uint8_t vc_id, uint8_t data_type);
    /* Checks whether the deserializer has a free pipe for the given vc value */
    int (*get_pipe_id)(struct serdes_device *serdes_dev, uint8_t vc_id);
    /* Releases the corresponding video pipe */
    int (*release_pipe_id)(struct serdes_device *serdes_dev, uint8_t pipe_id);
};
```

**Call serdes ops in sensor probe for initialization:**

```c
// Call set_ctx on the serializer and deserializer respectively to establish their software link
ret = SERDES_OP(priv->ser_dev, set_ctx, priv->ser_dev, &priv->g_ctx);
ret = SERDES_OP(priv->dser_dev, set_ctx, priv->dser_dev, &priv->g_ctx);

// Call ops to initialize link, addr, pipe, mfp, etc.
ret = SERDES_OP(priv->dser_dev, init, priv->dser_dev);
ret = SERDES_OP(priv->dser_dev, setup_link, priv->dser_dev, sen_dev);
ret = SERDES_OP(priv->dser_dev, remote_contrl_get, priv->dser_dev, sen_dev);
ret = SERDES_OP(priv->ser_dev, map_addr, priv->ser_dev);
ret = SERDES_OP(priv->dser_dev, remote_contrl_put, priv->dser_dev);
ret = SERDES_OP(priv->ser_dev, init, priv->ser_dev);
ret = SERDES_OP(priv->ser_dev, set_pipe, priv->ser_dev, sen_dev);
ret = SERDES_OP(priv->dser_dev, set_pipe, priv->dser_dev, sen_dev);
ret = SERDES_OP(priv->ser_dev, clear_mfp, priv->ser_dev, priv->mfp_reset);
ret = SERDES_OP(priv->ser_dev, enable_mfp, priv->ser_dev, priv->mfp_reset);
```

**Configure deserializer stream-on, serializer mfp enable, etc. in s_stream:**

```c
SERDES_OP(priv->ser_dev, enable_mfp, priv->ser_dev, priv->mfp_trigger);
SERDES_OP(priv->dser_dev, set_stream, priv->dser_dev, sen_dev, 1);
```

### Sensor Device Tree

RDK S100 v4l2 GMSL sensors load the 0820C dts by default. The GMSL sensor device tree is organized as follows:

```dts
ar0820@11 {
    compatible = "d-robotics,ar0820";
    reg = <0x11>;      // Address after mapping
    addr = <0x10>;     // Actual sensor i2c address
    // ...
    mfp-reset = <0>;   // reset is connected to the serializer's mfp
    mfp-trigger = <7>; // trigger pin is connected to the serializer's mfp
    d-robotics,serdes-ser-device = <&ser_a>;  // Linked to the serializer on linkA
    d-robotics,serdes-dser-device = <&dser>;   // Connected to the deserializer
    status = "okay";

    port {
        cam_0_to_mipi_csi4: endpoint {    // Connected to mipi rx4
            remote-endpoint = <&mipi_csi4_from_cam_0>;
            virtual-channel = <0>;
        };
    };
};
```

## Sensor dtbo File Development and Configuration Guide

U-Boot supports the DTB Overlay feature. Without modifying the dts file used for the current boot, you can add or modify (deletion is not supported) the dtb file used for the current boot by writing and configuring a corresponding dtbo file.

### Generate the Sensor dtbo File

**1. Write the dtso file**

```c
/* Note: node names and addresses may differ across platforms */
#include <dt-bindings/gpio/gpio.h>

/dts-v1/;
/plugin/;

/ {
    fragment@1 {
        target-path = "/soc/i2c@39450000/";
        __overlay__ {
            status = "okay";
            d457@11 {
                compatible = "intel,d4xx";
                reg = <0x11>;
                def-addr = <0x10>;
                width = <640>;
                height = <480>;
                cam-type = "Depth";
                data_type = <0x2e>;
                lane_num = <2>;
                vc_id = <0>;
                d-robotics,serdes-ser-device = <&ser_a>;
                d-robotics,serdes-dser-device = <&dser>;
                status = "okay";

                port {
                    sensor_0_to_mipi_csi4: endpoint {
                        remote-endpoint = <&mipi_csi4_from_sensor_0>;
                        virtual-channel = <0>;
                    };
                };
            };
        };
    };
};
```

**2. Compile and generate the dtbo on board**

Install the dtc tool:

```bash
sudo apt install device-tree-compiler -y
```

Preprocess the dtso file (only required when the dtso includes header files or has definitions):

```bash
# Get the dts header path
HEADER_DIR=$(find /usr/src -maxdepth 1 -type d -name "linux-headers-*" | sort -Vr | head -n 1)
DTS_HEAD_PATH="$HEADER_DIR/include"

# Preprocess the written dtso file to generate a dtbi file
cpp -nostdinc -I "$DTS_HEAD_PATH" sample.dtso > sample.dtbi
```

Compile to generate the dtbo file:

```bash
# If a dtbi file exists
dtc -q -@ -I dts -O dtb -o sample.dtbo sample.dtbi

# If no dtbi file exists, generate directly from dtso
dtc -q -@ -I dts -O dtb -o sample.dtbo sample.dtso
```

### Configure Sensor dtbo to Take Effect Automatically at Boot

1. Place the compiled dtbo file in the `/boot/overlays` directory. If this directory does not exist on the board, you can create it yourself, or install `hobot-camera.deb` to obtain the directory and sensor dtbo files.

2. Modify the `/boot/config.txt` file to configure the dtbo file to add:

   ```text
   dtbo_file_path=/overlays/v0p5_d457_2v_depth_color.dtbo
   ```

3. Reboot the development board to enable the configured dtbo file. You can check the dtbo loading status in the U-Boot log of the debug version.

## Sensor Gain LUT Table Development Guide

For RAW-format sensors connected to the ISP imaging system, in addition to writing the sensor v4l2 driver, you also need to build an so that stores the sensor gain lut conversion tables, including the again lut and dgain lut, etc.

Human perception of brightness is closer to a logarithmic scale than a linear scale, and the dB unit better matches this perception. The gain array stored in the sensor gain lut table needs to hold sensor gain register configuration values whose db values are continuous, so that when the ISP adjusts the sensor gain it can find the corresponding sensor register value and send it to the sensor.

Taking imx219 as an example, the v4l2 sensor lut so creation directory in the SDK is `hobot-camera/v4l2/v4l2_helper/imx219_v4l2`:

1. Add the `<sensor_name>_camera_helper.c` file, Makefile, and version file `version.mk`
2. Create the again lut table and dgain lut table in the `xxx_helper.c` file:

```c
static uint32_t imx219_again_lut[] = {
    0x00,   // 0db
    0x05,   // about 0.2db
    0x0B,   // about 0.4db
    0x0F,   // about 0.6db
    0x15,   // about 0.8db
    // ...
    0xE7,   // about 20.4db
    0xE8,   // about 20.6db
    0xffff, // end flag
};

static uint32_t imx219_dgain_lut[] = {
    0x0100,  // 0db
    0x0106,  // about 0.2db
    0x010c,  // about 0.4db
    // ...
    0x0fd9,  // about 24.0db
    0xffff,  // end flag
};
```

:::note
The last entry of the lut table is fixed to 0xffff. The lut table is a uint32 array with at most 256 entries; each entry is a gain register configuration value, and the db values of adjacent entries must be continuous.
:::

3. Write the again/dgain index to reg callback functions and the interface to obtain the callbacks:

```c
typedef uint32_t (*AGainIndexToReg_t)(uint8_t);
typedef uint32_t (*DGainIndexToReg_t)(uint8_t);

typedef struct {
    AGainIndexToReg_t again_index_to_reg_callback;
    DGainIndexToReg_t dgain_index_to_reg_callback;
} Callbacks;

uint32_t again_index_to_reg_function(uint8_t isp_index)
{
    if (isp_index >= sizeof(imx219_again_lut) / sizeof(uint32_t))
        isp_index = sizeof(imx219_again_lut) / sizeof(uint32_t) - 1;
    return imx219_again_lut[isp_index];
}

uint32_t dgain_index_to_reg_function(uint8_t isp_index)
{
    if (isp_index >= sizeof(imx219_dgain_lut) / sizeof(uint32_t))
        isp_index = sizeof(imx219_dgain_lut) / sizeof(uint32_t) - 1;
    return imx219_dgain_lut[isp_index];
}

Callbacks cb = {again_index_to_reg_function, dgain_index_to_reg_function};

Callbacks *get_index_to_reg_callbacks() {
    return &cb;
}
```

The generated so is named `lib<sensor_name>_v4l2.so`; at runtime it is automatically matched and dlopened, and the symbol is called to ultimately obtain the lut table.

## Exposure-Synchronized Sensor Driver Guide

S100/S600 camsys serdes provides trigger-related interfaces that the sensor driver can call to configure the lpwm hardware and enable lpwm. Hardware-synchronized exposure is currently supported only for GMSL sensors, and the sensor dts must configure the correct trigger mfp pin.

In the sensor's initialization format configuration, call trigger_cfg to deliver the lpwm configuration:

```c
// period is in ns, calculated as (1000000/fps)*1000
// duty is in ns; can be configured as 10000 unless otherwise required
SERDES_OP(priv->dser_dev, trigger_cfg, priv->dser_dev, sen_dev, period, duty);
```

When streaming on/off, call trigger_enable to turn the lpwm output on or off:

```c
SERDES_OP(priv->dser_dev, trigger_enable, priv->dser_dev, sen_dev, enable);
```

## Depth Camera Bring-Up Notes

Currently the camera supports two GMSL depth cameras: RealSense D457 and Orbbec Gemini 335Lg. This section explains how depth cameras differ from other ordinary GMSL cameras.

### Limitations

- Only depth data and color data are supported; **IR data is not supported**.
  - Gemini 335Lg can additionally obtain IMU data via the official SDK.
  - D457 does not support obtaining IMU data in this solution.
- Each data path occupies 1 input port on the deserializer.

:::doc_scope{products="RDK S100"}
- The RDK S100 camera daughter board comes with 1 deserializer by default and supports up to 4 data streams (for example, depth + color is 2 streams).
:::

:::doc_scope{products="RDK S600"}
- The RDK S600 camera daughter board supports up to 4 deserializers and up to 16 data streams.
:::

When connecting cameras with different numbers of paths, or combining D457 with 335Lg, you need to adapt the dtb overlay yourself to ensure that the I2C address, virtual channel (VC), and port binding for each path are correct. The D457 and 335Lg firmware themselves also have issues; for specific known issues, refer to the official website documentation and release notes.

### Write and Add dtb Overlay Files

Refer to [dtbo authoring instructions](#sensor-dtbo-file-development-and-configuration-guide) above. The main points to note are shown in the code comments below:

```c
// D457 depth output (port_a, vc_id=0)
d457@11 {
    compatible = "intel,d4xx";
    reg = <0x11>;           // Mapped i2c address
    def-addr = <0x10>;     // Actual i2c physical address of d457
    width = <640>;
    height = <480>;
    cam-type = "Depth";    // d457 output data type, options: Depth, RGB
    data_type = <0x2e>;    // Depth -> 0x2e, RGB -> 0x1e
    lane_num = <2>;       // d457 mipi lane count, fixed at 2 lanes
    vc_id = <0>;          // Mipi virtual channel sent by the deserializer to the SoC
    d-robotics,serdes-ser-device = <&ser_a>;  // Connected to port_a, outputs depth
    d-robotics,serdes-dser-device = <&dser>;
    status = "okay";
    port {
        d457_0_to_mipi_csi4: endpoint {
            remote-endpoint = <&mipi_csi4_from_d457_0>;
            virtual-channel = <0>;
        };
    };
};

// D457 RGB output (port_a, vc_id=1)
d457@12 {
    compatible = "intel,d4xx";
    reg = <0x12>;
    def-addr = <0x10>;
    width = <640>;
    height = <480>;
    cam-type = "RGB";
    data_type = <0x1e>;
    lane_num = <2>;
    vc_id = <1>;
    d-robotics,serdes-ser-device = <&ser_a>;  // Connected to port_a, outputs rgb
    d-robotics,serdes-dser-device = <&dser>;
    status = "okay";
    port {
        d457_1_to_mipi_csi4: endpoint {
            remote-endpoint = <&mipi_csi4_from_d457_1>;
            virtual-channel = <1>;
        };
    };
};

// D457 depth output (port_c, vc_id=2)
d457@13 {
    compatible = "intel,d4xx";
    reg = <0x13>;
    def-addr = <0x10>;
    width = <640>;
    height = <480>;
    cam-type = "Depth";
    data_type = <0x2e>;
    lane_num = <2>;
    vc_id = <2>;
    d-robotics,serdes-ser-device = <&ser_c>;
    d-robotics,serdes-dser-device = <&dser>;
    status = "okay";
    port {
        d457_2_to_mipi_csi4: endpoint {
            remote-endpoint = <&mipi_csi4_from_d457_2>;
            virtual-channel = <2>;
        };
    };
};

// D457 RGB output (port_c, vc_id=3)
d457@14 {
    compatible = "intel,d4xx";
    reg = <0x14>;
    def-addr = <0x10>;
    width = <640>;
    height = <480>;
    cam-type = "RGB";
    data_type = <0x1e>;
    lane_num = <2>;
    vc_id = <3>;
    d-robotics,serdes-ser-device = <&ser_c>;
    d-robotics,serdes-dser-device = <&dser>;
    status = "okay";
    port {
        d457_3_to_mipi_csi4: endpoint {
            remote-endpoint = <&mipi_csi4_from_d457_3>;
            virtual-channel = <3>;
        };
    };
};
```

:::note
- `cam-type` and `data_type` must match, otherwise Depth/RGB parsing fails.
- `vc_id` planning must correspond to the number of depth/color streams per path to avoid multiple streams competing for the same virtual channel.
- Note that the `ser_a`/`ser_c` of `d-robotics,serdes-ser-device` must correspond to the actual physical wiring.
:::

### On-Board Supported dtb Overlays

| dtbo file                                                           | Description                                                                           |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `s100_d457_rx4_4v_dpeth.dtbo`                                       | RDK S100 official camera expansion board; 4 D457 cameras connected via MIPI RX4, capturing 4 depth images     |
| `s100_12v_camera_board_d457_rx4_portAC_rx1_portAC_depth_color.dtbo` | RDK S100 12-channel GMSL expansion board; RX4 + RX1 connect 4 D457 cameras, capturing 4 depth + 4 RGB images |
| `s100_335lg_rx4_2v_portA_portB_depth_color.dtbo`                    | RDK S100 official camera expansion board; RX4 connects 2 335Lg cameras, capturing 2 depth + 2 RGB images     |
| `s600_335lg_rx2_portAC_rx3_portAC_depth_color.dtbo`                 | RDK S600 camera expansion board; RX2 + RX3 connect 4 335Lg cameras, capturing 4 depth + 4 RGB images    |
| `s600_d457_rx2_portAC_rx3_portAC_depth_color.dtbo`                  | RDK S600 camera expansion board; RX2 + RX3 connect 4 D457 cameras, capturing 4 depth + 4 RGB images     |

### Switch to V4L2 Mode

Load the camsys V4L2 ko; note that you need to load the corresponding depth camera ko: `d457.ko` for D457 and `g300.ko` for 335Lg.

### Modify the Official SDK

The official SDKs for D457 and 335Lg were adapted for other platforms; to run normally on the RDK platform, you need to modify the SDK source code.

- D457 SDK official website: [librealsense](https://github.com/realsenseai/librealsense)
- 335Lg SDK official website: [OrbbecSDK_v2](https://github.com/orbbec/OrbbecSDK_v2)

**D457 modification diff:**

```diff
--- a/src/linux/backend-v4l2.cpp
+++ b/src/linux/backend-v4l2.cpp
@@ -1745,7 +1745,12 @@ namespace librealsense
             std::string driver_str = reinterpret_cast<char*>(cap.driver);
             size_t pos = driver_str.find("tegra");
-            return pos != std::string::npos;
+            size_t pos_vs = driver_str.find("vs");
+            if (pos != std::string::npos || pos_vs != std::string::npos) {
+                return true;
+            }
+            return false;
         }
```

**335Lg modification diff:**

```diff
--- a/src/platform/usb/uvc/ObV4lGmslDevicePort.cpp
+++ b/src/platform/usb/uvc/ObV4lGmslDevicePort.cpp
@@ -1779,7 +1779,7 @@
-#define GMSL_MIPI_DEVICE_TAG "platform:tegra-capture-vi"
+#define GMSL_MIPI_DEVICE_TAG "platform"
```

### Create Symlinks for D457

:::note
The D457 official SDK internally matches devices by fixed `/dev/video-rs-*` device names, so you need to create symlinks manually. When the number of paths or video node numbers change, adjust the symlink targets accordingly.
:::

Taking RDK S100 with 2 depth + 2 color streams as an example:

```bash
# modprobe vid_v4l2 scene=0; mipi rx4 then starts at video2
ln -s /dev/video2 /dev/video-rs-depth-0
ln -s /dev/video3 /dev/video-rs-color-0
ln -s /dev/video4 /dev/video-rs-depth-1
ln -s /dev/video5 /dev/video-rs-color-1
# video0 and video1 are RX0/RX1 and are currently unused
# The imu symlinks are added to adapt RDK S100 to librealsense
ln -s /dev/video0 /dev/video-rs-imu-0
ln -s /dev/video0 /dev/video-rs-imu-1
```

### Preview

- **D457**: After the SDK is compiled, enter `realsense-viewer` in the terminal and add the D457 device to preview. The viewer displays one D457 by default; for multiple streams, click the Add Source button in the upper-left corner to add them.

  ![D457 preview](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/camera_bringup/camera_bringup_16.png)

- **335Lg**: After the SDK is compiled, start the viewer and check the depth and color images.

  ![335Lg preview](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/03_multimedia_development/02_S100/camera_bringup/camera_bringup_17.png)
