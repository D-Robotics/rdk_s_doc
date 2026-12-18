---
sidebar_position: 3
title: "Camera Interface - Camera"
description: "RDK S100/S600 Camera capture entry API (hbn_camera_* / hbn_deserial_* / hbn_txser_*)"
---

# Video Input - Camera

## Module Description

- Camera is the capture entry of the RDK multimedia pipeline.
- It wraps Sensor, Serializer, and Deserializer configuration, channel initialization, and VIN binding, and forms a vflow with HBN vnodes (VIN/ISP/PYM).

**Camera access modes**:

- Supports both MIPI CSI camera input and Serdes camera access.
- Both modes require the attach / detach interfaces to bind and unbind with the VIN node, thereby initializing and deinitializing the sensor.
  1. MIPI CSI direct access: bind/unbind Camera and the VIN node through `hbn_camera_attach_to_vin` / `hbn_camera_detach_from_vin`.
  2. Serdes camera access: bind/unbind deserial and the VIN node through `hbn_deserial_attach_to_vin` / `hbn_deserial_detach_from_vin`, and then attach Camera to deserial.
- For the VIN node, see [Video Input - VIN](./04_vin_api.md).

### Hardware Block Diagram

**Main components**:

:::doc_scope{products="RDK S100"}
- Serializer: converts the sensor's MIPI parallel data into a serial data stream and connects to Deserializer through a coaxial cable
- Deserializer: converts the serial data stream on the coaxial cable into parallel data and connects it to S100 MIPI RX
- Sensor: can be directly connected to S100 MIPI RX, or connected to S100 MIPI RX through a Serializer in series with a Deserializer
- POC: used to supply power to the remote Serializer and sensor
- Control pins: I2C, LPWM (synchronous trigger), reset, deserr (Serdes link error reporting pin)
- The first S100 connection example below shows the maximum number of connected sensors; the second S100 connection example shows 4 Serdes and 2 MIPI paths
:::

:::doc_scope{products="RDK S100"}
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camera/s100_hardware.png?v=20260924b" alt="S100 Camera hardware data path" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
:::

:::doc_scope{products="RDK S600"}
- Serializer: converts the sensor's MIPI parallel data into a serial data stream and connects to Deserializer through a coaxial cable
- Deserializer: converts the serial data stream on the coaxial cable into parallel data and connects it to S600 MIPI RX
- Sensor: can be directly connected to S600 MIPI RX, or connected to S600 MIPI RX through a Serializer in series with a Deserializer
- POC: used to supply power to the remote Serializer and sensor
- Control pins: I2C, LPWM (synchronous trigger), reset, deserr (Serdes link error reporting pin)
- The S600 connection example below shows the maximum number of connected sensors
:::

:::doc_scope{products="RDK S600"}
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camera/s600_hardware.png?v=20260924b" alt="S600 Camera hardware data path" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
:::


**Key features**:
:::doc_scope{products="RDK S100"}

- S100 has 3 MIPI RX interfaces: MIPI RX0, MIPI RX1, and MIPI RX4.
- S100 MIPI RX supports C/DPHY; DPHY rate is 2.5Gbps x 4lane, CPHY rate is 2.5Gsps x 3trios.
- Each S100 MIPI RX channel supports 4VC, with up to 12 access paths.
- MIPI TX: 2 DPHY channels, each 2.5Gbps/lane x 4lane.
:::

:::doc_scope{products="RDK S600"}

- S600 has 6 MIPI RX interfaces: MIPI RX0, MIPI RX1, MIPI RX2, MIPI RX3, MIPI RX4, and MIPI RX5.
- Each S600 MIPI RX channel supports DPHY up to 2.5Gbps/lane x 4lane and CPHY up to 2.5Gsps/trio x 3trio.
- Each S600 MIPI RX channel supports 4VC, with up to 24 access paths.
- MIPI TX: 2 DPHY channels, each 2.5Gbps/lane x 4lane.

:::


## Reference Examples

For Camera access example code, refer to sample_vin:

- [sample_vin usage guide](../02_multimedia_sample/02_sample_vin.md)

## Framework

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camera/camera-framework.png?v=20260923" alt="Camera framework layers" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The Camera framework is divided into four layers: APP, HBN interfaces (SENSOR, DESERIAL, and TXSER HAL submodules), driver, and hardware.

### HBN Interfaces

- `hbn_camera_xxx()`: Open a camera channel, including sensor configuration, SerDes link establishment, and attachment to the VIN node.
- `hbn_deserial_xxx()`: The SoC acts as the MIPI receiver, receiving data sent by the external deserializer through RX_PHY, and configuring external deserializer chips such as max9296 and max96712.
- `hbn_txser_xxx()`: The SoC acts as the MIPI transmitter, sending data out through TX_PHY.

#### SENSOR HAL Submodule

- `SENSOR common`: Sensor framework layer; performs parameter checking and ops dispatch.
- `SENSOR LIBs`: so libraries for each sensor (such as ar0233 and ovx8b). Each .so loads the sensor's register configuration table and control functions; sensor initialization, stream start/stop, and register read/write are all implemented here.
- `TUNING HAL`: Entry point for calibration and IQ tuning; sends IQ parameters and calibration data to the sensor.
- `CALIB LIBs`: Calibration library; stores calibration data such as lens shading and AE/AWB for TUNING HAL to read.

#### DESERIAL HAL Submodule

- `DES common`: Deserial framework layer; performs parameter checking and ops dispatch.
- `DES LIBs`: so libraries for each deserializer chip (max9296, max96712, max96722, etc.). Configure deserializer registers and set the MIPI output format and Link→CSI/VC mapping.
- `POC LIBs`: Power-over-Coax power control library; supplies power to the remote sensor/serializer through the coaxial cable and reads back status.

#### TXSER HAL Submodule

- `TXSER common`: txser framework layer; performs parameter checking and ops dispatch.
- `SER LIBs`: so libraries for each serializer chip (max9295e, max96717, etc.).
  - Configure serializer registers and MIPI lane mode, and establish the serial link from the SoC TX_PHY to the remote end.

### driver

- `I2C dev`: Kernel I2C character device, corresponding to user-space I2C funs.
- `GPIO sysfs`: Kernel GPIO sysfs interface, corresponding to user-space GPIO funs.
- `SENSOR driver`: Sensor kernel driver, containing three parts:
  - `Sensor Driver`: Sensor register access and stream control.
  - `Sensor IQ Driver`: IQ parameter delivery path.
  - `Sensor STL Driver`: Safety/lockstep monitoring driver, connected to SENSOR_ERR send/receive error interrupts.
- `DERSERIAL Driver`: Deserial kernel driver.
- `ISP Module Control Driver`: ISP module control driver, managing the ISP processing path.

### hardware

- `I2Cs`: I2C controller hardware.
- `GPIOs`: GPIO controller hardware.
- `SENSOR_ERR`: Sensor error interrupt line.
- `RX_PHY`: MIPI receive PHY.
- `TX_PHY`: MIPI transmit PHY.
- `LPWM`: Lite PWM, outputting trigger and exposure synchronization signals.

## API Reference

| API Interface | Function |
|---|---|
| [hbn_camera_create](#hbn_camera_create) | Create a camera handle according to the configuration passed in camera_config_t |
| [hbn_camera_destroy](#hbn_camera_destroy) | Destroy the corresponding software resources according to the camera handle |
| [hbn_camera_attach_to_vin](#hbn_camera_attach_to_vin) | Bind the camera to the vin node and initialize the camera hardware |
| [hbn_camera_detach_from_vin](#hbn_camera_detach_from_vin) | Unbind the camera from the vin node and deinitialize |
| [hbn_camera_attach_to_deserial](#hbn_camera_attach_to_deserial) | Bind the camera to the deserial and initialize the hardware |
| [hbn_camera_detach_from_deserial](#hbn_camera_detach_from_deserial) | Unbind the camera from the deserial and deinitialize |
| [hbn_camera_start](#hbn_camera_start) | Configure camera registers and start outputting the stream |
| [hbn_camera_stop](#hbn_camera_stop) | Configure camera registers and stop the stream |
| [hbn_camera_reset](#hbn_camera_reset) | Reinitialize the sensor to perform a reset |
| [hbn_camera_change_fps](#hbn_camera_change_fps) | Dynamically switch the sensor frame rate |
| [hbn_camera_read_register](#hbn_camera_read_register) | Read a camera register value |
| [hbn_camera_write_register](#hbn_camera_write_register) | Write a camera register value |
| [hbn_camera_read_registers](#hbn_camera_read_registers) | Read camera registers in batches |
| [hbn_camera_write_registers](#hbn_camera_write_registers) | Write camera registers in batches |
| [hbn_camera_parse_emb](#hbn_camera_parse_emb) | Parse embedded raw data into embed_info |
| [hbn_camera_update_ae_info](#hbn_camera_update_ae_info) | Update ae information to the camera sensor driver |
| [hbn_camera_get_sns_info](#hbn_camera_get_sns_info) | Get camera sensor parameter information |
| [hbn_camera_set_event_callback](#hbn_camera_set_event_callback) | Set the camera event callback function |
| [hbn_camera_get_status](#hbn_camera_get_status) | Get the camera running status |
| [hbn_camera_get_version](#hbn_camera_get_version) | Get camera library version information |
| [hbn_camera_get_handle](#hbn_camera_get_handle) | Get the camera handle by vin handle or camera port |
| [hbn_camera_init_cfg](#hbn_camera_init_cfg) | Create and bind camera/deserial handles through JSON configuration |
| [hbn_deserial_create](#hbn_deserial_create) | Create a deserial handle according to the configuration |
| [hbn_deserial_destroy](#hbn_deserial_destroy) | Destroy deserial software resources |
| [hbn_deserial_attach_to_vin](#hbn_deserial_attach_to_vin) | Bind the deserial to the vin node |
| [hbn_deserial_detach_from_vin](#hbn_deserial_detach_from_vin) | Unbind the deserial from the vin node |
| [hbn_txser_create](#hbn_txser_create) | Create a serializer txser handle according to the configuration |
| [hbn_txser_destroy](#hbn_txser_destroy) | Destroy txser software resources |
| [hbn_txser_attach_to_vin](#hbn_txser_attach_to_vin) | Bind the txser to the vin node |
| [hbn_txser_detach_from_vin](#hbn_txser_detach_from_vin) | Unbind the txser from the vin node |

## API Interface Description

### hbn_camera_create {#hbn_camera_create}

#### Function Declaration

```c
int32_t hbn_camera_create(camera_config_t *cam_config, camera_handle_t *cam_fd);
```

#### Parameter Description

- [IN] `camera_config_t *cam_config`: Pointer to the camera parameter structure to configure.
- [OUT] `camera_handle_t *cam_fd`: fd returned according to the configuration, used as the operation handle for the camera.

#### Return Value

- Success: 0.
- Failure: Negative error code; refer to [Return Value Description](#return-value-description).

#### Description

Create a camera handle according to the configuration passed in `camera_config_t`.

#### Notes

- The API checks the sensor lib; if the sensor driver code does not comply with the HBN framework specification, it reports an error.
- The API checks cam_config; if the configuration does not match the IP hardware capabilities, it reports an error.

### hbn_camera_destroy {#hbn_camera_destroy}

#### Function Declaration

```c
int32_t hbn_camera_destroy(camera_handle_t cam_fd);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Operation handle of the camera, created by `hbn_camera_create`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Destroy the corresponding software resources according to the camera handle.

#### Notes

- `hbn_camera_destroy` must be used in pairs with `hbn_camera_create`.
- It releases the sensor lib; after execution, the sensor cannot be accessed normally.
- Internally it calls `hbn_camera_detach_from_vin`, which triggers the sensor to stop streaming, so it must be called before `hbn_vflow_destroy`.

### hbn_camera_attach_to_vin {#hbn_camera_attach_to_vin}

#### Function Declaration

```c
int32_t hbn_camera_attach_to_vin(camera_handle_t cam_fd, vpf_handle_t vin_fd);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle, created by `hbn_camera_create`.
- [IN] `vpf_handle_t vin_fd`: vin node handle created by `hbn_vnode_open`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Bind the camera and vin node in the vpf framework through their handles, and initialize the camera hardware. Use this interface when there is no deserial.

#### Notes

- `hbn_camera_attach_to_vin` cannot be executed repeatedly for the same camera; otherwise an attach error is reported.

### hbn_camera_detach_from_vin {#hbn_camera_detach_from_vin}

#### Function Declaration

```c
int32_t hbn_camera_detach_from_vin(camera_handle_t cam_fd);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle, created by `hbn_camera_create`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Unbind the camera from the vin node and perform deinitialization.

#### Notes

- Must be used in pairs with `hbn_camera_attach_to_vin`.
- `hbn_camera_destroy` internally calls this interface; after calling `hbn_camera_destroy`, this interface does not need to be called again.

### hbn_camera_attach_to_deserial {#hbn_camera_attach_to_deserial}

#### Function Declaration

```c
int32_t hbn_camera_attach_to_deserial(camera_handle_t cam_fd, deserial_handle_t des_fd, camera_des_link_t link);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle, created by `hbn_camera_create`.
- [IN] `deserial_handle_t des_fd`: Deserial handle, created by `hbn_deserial_create`.
- [IN] `camera_des_link_t link`: Link mode between camera and deserial, determined by which link the camera is connected to.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Bind the camera and deserial through their handles, and initialize the deserial and camera hardware.

#### Notes

- This interface only needs to be called when the hardware includes a deserializer.
- After calling this interface, there is no need to call `hbn_camera_attach_to_vin`; instead, the deserial binds to the vin node.

### hbn_camera_detach_from_deserial {#hbn_camera_detach_from_deserial}

#### Function Declaration

```c
int32_t hbn_camera_detach_from_deserial(camera_handle_t cam_fd);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle, created by `hbn_camera_create`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Unbind the camera from the deserial and perform deinitialization.

#### Notes

- Must be used in pairs with `hbn_camera_attach_to_deserial`.

### hbn_camera_start {#hbn_camera_start}

#### Function Declaration

```c
int32_t hbn_camera_start(camera_handle_t cam_fd);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle, created by `hbn_camera_create`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Configure camera registers and start outputting the stream. Only operates the camera sensor hardware and does not affect internal hardware.

#### Notes

- After the camera handle is attached to a vflow, this interface does not need to be called. If it is called, you must call `hbn_vflow_start` first and then `hbn_camera_start`.

### hbn_camera_stop {#hbn_camera_stop}

#### Function Declaration

```c
int32_t hbn_camera_stop(camera_handle_t cam_fd);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle, created by `hbn_camera_create`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Configure camera registers and stop the stream. Only operates the camera sensor hardware and does not affect internal hardware.

#### Notes

- Must be used in pairs with `hbn_camera_start`.

### hbn_camera_reset {#hbn_camera_reset}

#### Function Declaration

```c
int32_t hbn_camera_reset(camera_handle_t cam_fd);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle, created by `hbn_camera_create`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Perform a reset by reinitializing the sensor.

#### Notes

- When called before camera attaches to vin: initialize the sensor through `hbn_camera_attach_to_vin` to achieve the reset effect.
- When called after camera attaches to vin: sensor stop → deinit → init → start in sequence.

### hbn_camera_change_fps {#hbn_camera_change_fps}

#### Function Declaration

```c
int32_t hbn_camera_change_fps(camera_handle_t cam_fd, int32_t fps);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle, created by `hbn_camera_create`.
- [IN] `int32_t fps`: Sensor output frame rate, range [1, 120].

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Dynamically switch the sensor frame rate.

#### Notes

- This function requires the callback `dynamic_switch_fps` to be implemented in the sensor lib; otherwise it has no effect.

### hbn_camera_read_register {#hbn_camera_read_register}

#### Function Declaration

```c
int32_t hbn_camera_read_register(camera_handle_t cam_fd, camera_reg_type_t type, uint32_t reg_addr);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [IN] `camera_reg_type_t type`: Register type (`CAMERA_SENSOR_REG` / `CAMERA_EEPROM_REG`).
- [IN] `uint32_t reg_addr`: Register address, range [0x0, 0xFFFF].

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Read the value of a camera register. Hardware information is configured when `camera_config_t` is created; type must match the sensor in use.

#### Notes

- None.

### hbn_camera_write_register {#hbn_camera_write_register}

#### Function Declaration

```c
int32_t hbn_camera_write_register(camera_handle_t cam_fd, camera_reg_type_t type, uint32_t reg_addr, uint32_t reg_value);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [IN] `camera_reg_type_t type`: Register type (`CAMERA_SENSOR_REG` / `CAMERA_EEPROM_REG`).
- [IN] `uint32_t reg_addr`: Register address, range [0x0, 0xFFFF].
- [IN] `uint32_t reg_value`: Register value, range [0x0, 0xFFFF].

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Write a value to a camera register.

#### Notes

- None.

### hbn_camera_read_registers {#hbn_camera_read_registers}

#### Function Declaration

```c
int32_t hbn_camera_read_registers(camera_handle_t cam_fd, camera_reg_type_t type,
                                   uint32_t *reg_addr, uint32_t *reg_value,
                                   uint32_t size_addr, uint32_t size_value);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [IN] `camera_reg_type_t type`: Register type.
- [IN] `uint32_t *reg_addr`: Array of register addresses to read.
- [OUT] `uint32_t *reg_value`: Array of read register values.
- [IN] `uint32_t size_addr`: Size of the reg_addr array; 0 indicates block read, >0 indicates the number of addresses, range [0, 64].
- [IN] `uint32_t size_value`: Size of the reg_value array; 0 indicates no read, >0 indicates the number to read, range [0, 64].

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Read camera registers in batches.

#### Notes

- None.

### hbn_camera_write_registers {#hbn_camera_write_registers}

#### Function Declaration

```c
int32_t hbn_camera_write_registers(camera_handle_t cam_fd, camera_reg_type_t type,
                                    uint32_t *reg_addr, uint32_t *reg_value,
                                    uint32_t *reg_hist, uint32_t acount, uint32_t vcount);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [IN] `camera_reg_type_t type`: Register type.
- [IN] `uint32_t *reg_addr`: Array of register addresses to write.
- [IN] `uint32_t *reg_value`: Array of register values to write.
- [IN/OUT] `uint32_t *reg_hist`: Historical value array, used for comparison and optimized storage.
- [IN] `uint32_t acount`: Size of the reg_addr array; 0 indicates block, >0 indicates the number of addresses.
- [IN] `uint32_t vcount`: Size of the reg_value array; 0 indicates no write, >0 indicates the number to write.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Write camera registers in batches.

#### Notes

- None.

### hbn_camera_parse_emb {#hbn_camera_parse_emb}

#### Function Declaration

```c
int32_t hbn_camera_parse_emb(camera_handle_t cam_fd, char *embed_raw, struct embed_data_info_s *embed_info);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [IN] `char *embed_raw`: Buffer of embedded raw data to parse.
- [OUT] `struct embed_data_info_s *embed_info`: Embedded info structure output after parsing.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Parse embedded raw data into an `embed_data_info_s` structure.

#### Notes

- Requires the sensor lib to support the corresponding function; otherwise it has no effect.

### hbn_camera_update_ae_info {#hbn_camera_update_ae_info}

#### Function Declaration

```c
int32_t hbn_camera_update_ae_info(camera_handle_t cam_fd, camera_ae_info_t *ae_info);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [IN] `camera_ae_info_t *ae_info`: ae information structure to update.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Update ae information to the camera sensor driver.

#### Notes

- Requires the sensor lib to support the corresponding function; otherwise it has no effect.

### hbn_camera_get_sns_info {#hbn_camera_get_sns_info}

#### Function Declaration

```c
int32_t hbn_camera_get_sns_info(camera_handle_t cam_fd, camera_param_type_t type, cam_parameter_t *sp);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [IN] `camera_param_type_t type`: Parameter type (`CAMERA_SENSOR_PARAM` / `CAMERA_EEPROM_FULL_PARAM`).
- [OUT] `cam_parameter_t *sp`: Output camera parameter structure.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Get camera sensor parameter information. Basic parameters come from config, and internal parameters come from eeprom hardware.

#### Notes

- Requires the sensor lib to support the corresponding function; otherwise it has no effect.

### hbn_camera_set_event_callback {#hbn_camera_set_event_callback}

#### Function Declaration

```c
int32_t hbn_camera_set_event_callback(camera_handle_t cam_fd, void (*event_callback)(cam_event_t *fault_info));
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [IN] `void (*event_callback)(cam_event_t *fault_info)`: Camera event callback function pointer.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Set the camera event callback function.

#### Notes

- None.

### hbn_camera_get_status {#hbn_camera_get_status}

#### Function Declaration

```c
int32_t hbn_camera_get_status(camera_handle_t cam_fd, camera_staus_t *status);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [OUT] `camera_staus_t *status`: Camera running status structure (init / start / link / recovery, etc.).

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Get the camera running status.

#### Notes

- None.

### hbn_camera_get_version {#hbn_camera_get_version}

#### Function Declaration

```c
int32_t hbn_camera_get_version(camera_handle_t cam_fd, camera_version_type_t type, char *name, char *version);
```

#### Parameter Description

- [IN] `camera_handle_t cam_fd`: Camera handle.
- [IN] `camera_version_type_t type`: Library type (`CAMERA_CAM_VERSION` / `CAMERA_TXSER_VERSION`).
- [OUT] `char *name`: Library name string buffer; can be NULL (ignored).
- [OUT] `char *version`: Library version string buffer; size must be greater than `CAMERA_VERSON_LEN_MAX`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Get camera library version information.

#### Notes

- None.

### hbn_camera_get_handle {#hbn_camera_get_handle}

#### Function Declaration

```c
camera_handle_t hbn_camera_get_handle(vpf_handle_t vin_fd, int32_t camera_port);
```

#### Parameter Description

- [IN] `vpf_handle_t vin_fd`: vin handle; if already attached, use it for lookup; can be NULL.
- [IN] `int32_t camera_port`: camera port index.

#### Return Value

- Success: Non-NULL (matched camera handle).
- Failure: NULL (not found).

#### Description

Get the corresponding camera handle through the vin handle or camera port index. The vin handle is preferred; when invalid, the camera index is used.

#### Notes

- None.

### hbn_camera_init_cfg {#hbn_camera_init_cfg}

#### Function Declaration

```c
int32_t hbn_camera_init_cfg(const char *cfg_file);
```

#### Parameter Description

- [IN] `const char *cfg_file`: Path to the camera configuration JSON file, containing all camera and deserial configurations.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Initialize the camera through the JSON configuration file, automatically creating and binding the camera handle and deserial handle.

#### Notes

- This API creates cameras by parsing JSON, which differs from the non-JSON interfaces in the sample; consult FAE for details.

### hbn_deserial_create {#hbn_deserial_create}

#### Function Declaration

```c
int32_t hbn_deserial_create(deserial_config_t *des_config, deserial_handle_t *des_fd);
```

#### Parameter Description

- [IN] `deserial_config_t *des_config`: Pointer to the deserial configuration parameter structure.
- [OUT] `deserial_handle_t *des_fd`: Deserial handle created according to the configuration.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Create a deserial handle according to the configuration passed in.

#### Notes

- This interface only needs to be called when the hardware includes a deserializer.
- The deserial configuration is checked, and an error is reported if it is out of range.
- The deserial lib is checked, and an error is reported if it does not comply with the HBN architecture specification.

### hbn_deserial_destroy {#hbn_deserial_destroy}

#### Function Declaration

```c
int32_t hbn_deserial_destroy(deserial_handle_t des_fd);
```

#### Parameter Description

- [IN] `deserial_handle_t des_fd`: Deserial handle, created by `hbn_deserial_create`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Destroy the corresponding software resources according to the deserial handle.

#### Notes

- Must be used in pairs with `hbn_deserial_create`.

### hbn_deserial_attach_to_vin {#hbn_deserial_attach_to_vin}

#### Function Declaration

```c
int32_t hbn_deserial_attach_to_vin(deserial_handle_t des_fd, camera_des_link_t link, vpf_handle_t vin_fd);
```

#### Parameter Description

- [IN] `deserial_handle_t des_fd`: Deserial handle, created by `hbn_deserial_create`.
- [IN] `camera_des_link_t link`: Link number of the deserial.
- [IN] `vpf_handle_t vin_fd`: vin node handle to bind to.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Bind the deserial to the vin node.

#### Notes

- When the hardware includes a deserializer, the camera is bound to the deserial, and the deserial is bound to the vin node.

### hbn_deserial_detach_from_vin {#hbn_deserial_detach_from_vin}

#### Function Declaration

```c
int32_t hbn_deserial_detach_from_vin(deserial_handle_t des_fd, camera_des_link_t link);
```

#### Parameter Description

- [IN] `deserial_handle_t des_fd`: Deserial handle, created by `hbn_deserial_create`.
- [IN] `camera_des_link_t link`: Link number of the deserial.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Unbind the deserial from the vin node.

#### Notes

- Must be used in pairs with `hbn_deserial_attach_to_vin`.

### hbn_txser_create {#hbn_txser_create}

#### Function Declaration

```c
int32_t hbn_txser_create(txser_config_t *txs_config, txser_handle_t *txs_fd);
```

#### Parameter Description

- [IN] `txser_config_t *txs_config`: Pointer to the tx serial configuration parameter structure.
- [OUT] `txser_handle_t *txs_fd`: tx serial handle created according to the configuration.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Create a serializer txser handle according to the configuration passed in.

#### Notes

- This interface only needs to be called when the hardware includes a serializer.
- The txser configuration is checked, and an error is reported if it is out of range.
- The txser lib is checked, and an error is reported if it does not comply with the HBN architecture specification.

### hbn_txser_destroy {#hbn_txser_destroy}

#### Function Declaration

```c
int32_t hbn_txser_destroy(txser_handle_t txs_fd);
```

#### Parameter Description

- [IN] `txser_handle_t txs_fd`: tx serial handle, created by `hbn_txser_create`.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Destroy the corresponding software resources according to the tx serial handle.

#### Notes

- Must be used in pairs with `hbn_txser_create`.

### hbn_txser_attach_to_vin {#hbn_txser_attach_to_vin}

#### Function Declaration

```c
int32_t hbn_txser_attach_to_vin(txser_handle_t txs_fd, camera_txs_csi_t csi, vpf_handle_t vin_fd);
```

#### Parameter Description

- [IN] `txser_handle_t txs_fd`: tx serial handle, created by `hbn_txser_create`.
- [IN] `camera_txs_csi_t csi`: tx csi index.
- [IN] `vpf_handle_t vin_fd`: vin node handle to bind to.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Bind the tx serial to the vin node.

#### Notes

- This interface only needs to be called when the hardware includes a serializer.
- Initializes the txser hardware.
- When the hardware includes a serializer, the camera is bound to the txser, and the txser is bound to the vin node.

### hbn_txser_detach_from_vin {#hbn_txser_detach_from_vin}

#### Function Declaration

```c
int32_t hbn_txser_detach_from_vin(txser_handle_t txs_fd, camera_txs_csi_t csi);
```

#### Parameter Description

- [IN] `txser_handle_t txs_fd`: tx serial handle, created by `hbn_txser_create`.
- [IN] `camera_txs_csi_t csi`: tx csi index.

#### Return Value

- Success: 0.
- Failure: Negative error code.

#### Description

Unbind the tx serial from the vin node.

#### Notes

- Must be used in pairs with `hbn_txser_attach_to_vin`.

## Data Structures

### camera_config_t {#camera_config_t}

Camera configuration structure, used by `hbn_camera_create` (derived from board-side `hb_camera_data_config.h`).

| Name | Type | Min | Max | Default | Meaning | Required |
|---|---|---|---|---|---|---|
| name | char[CAMERA_MODULE_NAME_LEN] | - | CAMERA_MODULE_NAME_LEN(108) | - | Camera module name, which must correspond to the sensor lib name (for example, for driver `libsc1330t.so`, name is `sc1330t`) | Yes |
| addr | uint32_t | 0x00 | 0x7f | 0x00 | Sensor device address, generally the i2c 7-bit address | Yes |
| isp_addr | uint32_t | 0x00 | 0x7f | 0x00 | isp device address (if any) | No |
| eeprom_addr | uint32_t | 0x00 | 0x7f | 0x00 | eeprom device address (intrinsic parameters, if any) | No |
| serial_addr | uint32_t | 0x00 | 0x7f | 0x00 | serdes device address (if any) | No |
| sensor_mode | uint32_t | 1 | 6 | 1 | Sensor work mode: 1=NORMAL_M(linear); 2=DOL2_M(hdr2 merge 1); 3=DOL3_M(hdr3 merge 1); 4=DOL4_M(hdr4 merge 1); 5=PWL_M(hdr internal merge); 6=SLAVE_M(external trigger required) | Yes |
| sensor_clk | uint32_t | - | - | 0x00 | sensor clk clock configuration; currently not effective, reserved | No |
| gpio_enable | uint32_t | 0 | 0xFFFFFFFF | 0 | GPIO operation enable (bit index from VCON); enable gpio control of sensor power-on/off pins (such as XSHUTDN) by bit; 0 means not used | Yes |
| gpio_level | uint32_t | 0 | 1 | 0 | GPIO working level, configured by bit: 0=low then high; 1=high then low. Customize according to the sensor spec power-on sequence | Yes |
| bus_select | uint32_t | 0 | 6 | 0 | sensor i2c number selection; recommended to configure in dts, can be omitted here | No |
| bus_timeout | uint32_t | 0 | - | 0 | i2c timeout configuration; only required if bus_select is configured | No |
| fps | uint32_t | 0 | 120 | 0 | Sensor frame rate | Yes |
| width | uint32_t | 0 | 8192 | 0 | Sensor output width (pixel) | Yes |
| height | uint32_t | 0 | 4096 | 0 | Sensor output height (pixel) | Yes |
| format | uint32_t | - | - | - | Sensor data type: RAW8=0x2A; RAW10=0x2B; RAW12=0x2C; YUV422 8-bit=0x1E | Yes |
| flags | uint32_t | 0 | - | 0 | Optional features: diagnostics, recovery, debug, etc. | No |
| extra_mode | uint32_t | 0 | - | 0 | Custom configuration inside the sensor library, mostly used to distinguish modules and feature switches | Yes |
| config_index | uint32_t | 0 | - | 0 | Custom configuration inside the sensor library, mostly used to distinguish modules and feature switches | Yes |
| ts_compensate | int32_t | 0 | - | 0 | Timestamp compensation configuration | No |
| mipi_cfg | mipi_config_t * | - | - | - | MIPI configuration pointer; when NULL, automatically obtained from the sensor driver `get_csi_attr` | Yes |
| calib_lname | char[CAMERA_MODULE_NAME_LEN] | - | - | - | Sensor tuning library path, default `/usr/hobot/lib/sensor`; custom paths supported (total length ≤100 bytes) | Yes |
| sensor_param | char * | - | - | - | Sensor custom data pointer | No |
| iparam_mode | uint32_t | - | - | - | Reserved, spare | No |
| end_flag | uint32_t | - | - | - | Structure end marker | No |

### deserial_config_t {#deserial_config_t}

Deserial configuration structure, used by `hbn_deserial_create`.

| Name | Type | Min | Max | Default | Meaning | Required |
|---|---|---|---|---|---|---|
| name | char[CAMERA_MODULE_NAME_LEN] | - | - | - | Deserial name, such as `max9296` | Yes |
| addr | uint32_t | 0 | - | - | Deserial device address | Yes |
| gpio_enable_bit | uint32_t | 0 | - | - | GPIO operation enable bit (index from VCON) | Yes |
| gpio_level_bit | uint32_t | 0 | - | - | GPIO working state bit | Yes |
| gpio_mfp | uint8_t[CAMERA_DES_GPIO_MAX] | 0 | CAMERA_DES_GPIO_MAX | 0x0 | GPIO function selection for MFP | Yes |
| bus_select | uint32_t | 0 | - | - | i2c bus selection (index from VCON) | Yes |
| bus_timeout | uint32_t | 0 | - | - | i2c timeout (milliseconds) | Yes |
| lane_mode | uint32_t | 0 | - | - | PHY lane mode selection | Yes |
| lane_speed | uint32_t | 0 | - | - | PHY lane speed | Yes |
| link_map | uint32_t | 0 | - | - | Mapping between link and CSI/VC | Yes |
| link_desp | char[CAMERA_DES_LINKMAX][CAMERA_DES_PORTDESP_LEN] | - | - | - | Configuration description of the module connected to each link, used for multi-process | Yes |
| reset_delay | uint32_t | 0 | - | - | Reset delay (milliseconds) | Yes |
| flags | uint32_t | 0 | - | - | Optional feature flags: diagnostics, debug, etc. | No |
| poc_cfg | poc_config_t * | - | - | NULL | POC configuration pointer; NULL means no POC function | No |
| mipi_cfg | mipi_config_t * | - | - | NULL | MIPI configuration pointer; NULL means automatically obtained | No |
| deserial_param | char * | - | - | NULL | Deserial custom data pointer | No |
| end_flag | uint32_t | 0 | 0xFFFFFFFF | - | Structure end marker | Yes |

### poc_config_t {#poc_config_t}

POC configuration structure, used as `deserial_config_t.poc_cfg`.

| Name | Type | Min | Max | Default | Meaning | Required |
|---|---|---|---|---|---|---|
| name | char[CAMERA_MODULE_NAME_LEN] | - | - | - | POC name, such as `max20087` | Yes |
| addr | uint32_t | 0 | - | - | POC device address | Yes |
| gpio_enable_bit | uint32_t | 0 | - | - | GPIO operation enable bit (index from VCON) | Yes |
| gpio_level_bit | uint32_t | 0 | - | - | GPIO working state bit | Yes |
| poc_map | uint32_t | 0 | - | - | Mapping between POC and link | Yes |
| power_delay | uint32_t | 0 | - | - | POC switch delay (milliseconds) | Yes |
| end_flag | uint32_t | 0 | 0xFFFFFFFF | - | Structure end marker | Yes |

### Handle Types

| Type | Definition | Meaning |
|---|---|---|
| camera_handle_t | int64_t | camera operation handle, returned by `hbn_camera_create` |
| deserial_handle_t | int64_t | deserial handle, returned by `hbn_deserial_create` |
| txser_handle_t | int64_t | tx serial handle, returned by `hbn_txser_create` |

## Return Value Description {#return-value-description}

Camera/deserial/txser interfaces return `int32_t`; 0 indicates success and negative values indicate error codes. Common error codes:

| Error Code | Macro Definition | Description | Common Cause |
|---|---|---|---|
| 0 | HBN_STATUS_SUCESS | Success | - |
| 2 | HBN_STATUS_INVALID_NODETYPE | Invalid vnode type | The type should be HB_VIN when opening VIN |
| 3 | HBN_STATUS_INVALID_HWID | Invalid hardware id | See [VIN Platform Specifications](./04_vin_api.md) for VIN hw_id values |
| 8 | HBN_STATUS_INVALID_NULL_PTR | Null pointer | config / handle pointer is null |
| 9 | HBN_STATUS_INVALID_PARAMETER | Invalid parameter | Configuration/version check failed |
| 21 | HBN_STATUS_TIMEOUT | Timeout | i2c / sensor response timeout |
| 25 | HBN_STATUS_NOMEM | Insufficient memory | Resource request failed |

For the complete set of general HBN error codes, see the Return Value Description in [HBN Framework](./01_hbn_api.md).
