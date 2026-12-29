---
sidebar_position: 1
title: "V4L2 MIPI Sensor Driver Development Guide"
description: "v4l2 subdev driver framework: private struct, callback ops, probe, device tree"
---

# V4L2 Sensor Driver Development Guide

The S100 Camsys sensor v4l2 driver software framework is a standard v4l2 sub-device driver.

![V4L2 sensor driver framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/multimedia_api/sensor_bringup/v4l2_sensor_driver/screenshot-20261023-160236.png)

The following uses the IMX219 driver as an example to describe the development process of a MIPI direct-connect sensor v4l2 driver. The imx219 driver source code is located at: `kernel/drivers/media/i2c/imx219.c`.

## Define the Sensor Private Structure

The imx219 private structure is as follows:

```c
struct imx219 {
	struct v4l2_subdev sd;
	struct media_pad pad;
	struct i2c_client *i2c_client;
	...
	struct v4l2_ctrl *xxx_ctrl;
	...
};
```

- sd: v4l2 sub-device handle, used to operate subdev ops.
- pad: media pad, used to establish media links with downstream modules.
- i2c_client: i2c client handle, used to communicate with the sensor over the i2c bus.
- xxx_ctrl: v4l2 control attributes, such as exposure, flip, and blank controls; optional to implement.

## V4L2 Callback Function Implementation

A sensor driver compliant with the v4l2 standard needs to implement some ops functions; the V4L2 framework controls the sensor through these ops functions.

```c
static const struct v4l2_subdev_ops imx219_subdev_ops = {
	.core = &imx219_core_ops,
	.video = &imx219_video_ops,
	.pad = &imx219_pad_ops,
};
```

Implement the v4l2 subdev ops callbacks, which include core ops, video ops, and pad ops.

```c
static const struct v4l2_subdev_pad_ops imx219_pad_ops = {
	.enum_mbus_code = imx219_enum_mbus_code,
	.get_fmt = imx219_get_pad_format,
	.set_fmt = imx219_set_pad_format,
	.enum_frame_size = imx219_enum_frame_size,
};
```

pad ops defines callback interfaces for format configuration and format negotiation, and must be implemented.

```c
static const struct v4l2_subdev_video_ops imx219_video_ops = {
	.s_stream = imx219_set_stream,
};
```

video ops mainly defines the interface for sensor stream on/off, and must be implemented.

```c
static const struct v4l2_subdev_core_ops imx219_core_ops = {
	.subscribe_event = v4l2_ctrl_subdev_subscribe_event,
	.unsubscribe_event = v4l2_event_subdev_unsubscribe,
};
```

core ops defines items such as ioctl event implementations; optional to implement.

```c
static const struct v4l2_subdev_internal_ops imx219_internal_ops = {
	.open = imx219_open,
};
```

internal ops mainly defines ops for managing the sub-device lifecycle; implement callbacks such as open, close, and release as needed.

## Sensor probe Function

```c
static int imx219_probe(struct i2c_client *client)
{
	imx219 = devm_kzalloc(&client->dev, sizeof(*imx219), GFP_KERNEL); // 1
	if (!imx219)
		return -ENOMEM;
	...
	v4l2_i2c_subdev_init(&imx219->sd, client, &imx219_subdev_ops);  // 2

	imx219->sd.flags |= V4L2_SUBDEV_FL_HAS_DEVNODE |
				V4L2_SUBDEV_FL_HAS_EVENTS;
	imx219->sd.entity.function = MEDIA_ENT_F_CAM_SENSOR;
	imx219->pad.flags = MEDIA_PAD_FL_SOURCE;
	ret = media_entity_pads_init(&imx219->sd.entity, 1, &imx219->pad);  // 3

	ret = v4l2_async_register_subdev_sensor(&imx219->sd);  // 4
	...
}
```

1. Initialize the sensor structure and allocate memory.
2. Initialize a v4l2 subdev and bind it to the I2C client.
3. Initialize the media entity pad information so that the media controller knows the current sensor has one output pad that can connect to downstream modules.
4. Asynchronous registration: register the current sensor subdev with the v4l2 framework.

## Sensor Device Tree

S100 loads the imx219 device tree by default; its organization is shown below. If another MIPI sensor is connected, you need to override the imx219 dts with a dts overlay.

```dts
&i2c1 {
	status = "okay";

	imx219@10 {
		status = "okay";
		compatible = "sony,imx219";
		...
		reg = <0x10>; // sensor i2c address
		...
		port {
			cam_to_mipi_csi0: endpoint {  // MIPI-related properties
				remote-endpoint = <&rdk_s100_mipi_csi0_from_cam>;  // connect to mipi RX0
				clock-lanes = <0>;
				data-lanes = <1 2>;
				link-frequencies =
					/bits/ 64 <456000000>;
				virtual-channel = <0>;
			};
		};
	};
};

&mipi_host0 {
	ports {
		port@0 {
			rdk_s100_mipi_csi0_from_sensor0: endpoint {
				remote-endpoint = <&sensor0_to_mipi_csi0>;
				clock-lanes = <0>;
				data-lanes = <1 2>;    // mipi data lane is 2 lanes
				lane-rate = <1728>;    // mipi rate
				vc_id = <0>;           // virtual channel output by sensor
				emb-en = <1>;          // whether sensor output includes embedded data
			};
		};
	};
};
```
