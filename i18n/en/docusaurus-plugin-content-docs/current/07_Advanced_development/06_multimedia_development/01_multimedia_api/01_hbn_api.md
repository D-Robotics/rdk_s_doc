---
sidebar_position: 1
title: "HBN Framework Overview"
description: "RDK S100/S600 Multimedia Base Framework HBN API"
---

# HBN Framework Overview
## Overview
The modules in the camera pipeline use a unified HBN API (the **orange** part in the figure), which mainly consists of the following three parts:
1. `HBN Framework API` (the **red** part in the figure): software abstraction of the hardware acceleration units in the SoC; this chapter describes it in detail
2. `Camera API` (the **green** part in the figure): abstraction of hardware modules outside the SoC, including camera, serializer, and deserializer
3. `ISP API` (the **purple** part in the figure): dynamic adjustment of ISP module parameters

The HBN framework covers most modules in the camera capture pipeline, including VIN, ISP, PYM, GDC, and STITCH.
`Camera API` is not included in the HBN framework, but it can be bound to the HBN framework through the corresponding `attach` function.
In general, the HBN framework covers all modules in the camera capture pipeline and provides simple and flexible APIs.

![Software framework](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/soft_framework_hbn_highlight.png)

## Software Abstraction

In the HBN framework, each module in VIN, ISP, PYM, GDC, and STITCH is abstracted as a vnode, and multiple `vnode` objects are connected into a `vflow` (similar to a pipeline).
Because `Camera` uses an independent API, the HBN framework provides an attach interface to bind Camera and VIN, thereby forming a complete pipeline.

1. A vnode is an abstraction of a hardware acceleration unit. In the HBN framework, VIN, ISP, PYM, GDC, and STITCH are all abstracted as vnodes. A vnode has the following attributes:
   - Attributes of the hardware acceleration unit itself, [for example isp_attr_t](#isp_attr_t--isp-basic-attributes)
   - Attributes of the input channel of the hardware acceleration unit, [for example isp_ichn_attr_t](#isp_ichn_attr_t--isp-input-channel-attributes)
   - Attributes of the output channel of the hardware acceleration unit, [for example isp_ochn_attr_t](#isp_ochn_attr_t--isp-output-channel-attributes)
2. Multiple vnodes are connected to form one vflow. Multiple vflows can be created at the same time, and different vflows are completely independent of each other. The procedure for connecting vnodes is as follows:
    - Interface to create a vflow: [hbn_vflow_create](#hbn_vflow_create)
    - Interface to add a vnode to a vflow: [hbn_vflow_add_vnode](#hbn_vflow_add_vnode)
    - Interface to bind two vnodes in a vflow: [hbn_vflow_bind_vnode](#hbn_vflow_bind_vnode)
    - Interface to start a vflow: [hbn_vflow_start](#hbn_vflow_start)
3. For modules that are in `HBN API` but not in `HBN Framework API`, such as Camera, the attach interface can be used to bind them to a vflow.
4. For modules that are not in `HBN API`, such as BPU and Display, call the interface `hbn_vnode_get_output_frame` to obtain video frames from the vflow and then call the corresponding interface to send them to the hardware unit.

The following figure shows vflow examples for three scenarios (the meaning of **loopback** in scenario 1: the data source comes from DDR):

![Software abstraction](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/hbn_framework_abstract.png)

1. Scenario 1: Single-channel vflow (loopback)
   - Scenario description: Video frames come from DDR (for example, reading a video file into DDR), and GDC is used to correct distortion of the video frames.
   - Data source: The data source is not included in the vflow; video frames in DDR need to be actively sent into the vflow in a thread.
   - A vflow contains at least 1 vnode and can contain multiple vnodes. When there is only 1 node, it does not need to be bound to the vflow; when there are multiple vnode nodes that need to be connected, they must be bound to the vflow.
   - ISP, GDC, and STITCH all support the loopback mode.
2. Scenario 2: Single-channel vflow
   - Scenario description: One Camera is connected and passes through VIN, ISP, GDC, and PYM respectively. PYM outputs 3 channels, which are processed as follows:
     - Channel 0: sent to CODEC for encoding
     - Channel 1: sent to Display for display
     - Channel 2: sent to BPU for inference
   - Data source: A Camera Sensor connected through the MIPI interface.
   - The vflow contains the data source. After the vflow is started, the HBN framework automatically schedules and completes data stream transfer without developer intervention.
   - After the vflow is started, video frames can be continuously obtained from the last node and sent to acceleration units outside the HBN API, such as the devices in the dashed box in the figure (Codec, Display, BPU).
3. Scenario 3: Multi-channel vflow
   - Scenario description: Two Cameras are connected and pass through different processing pipelines.
   - Data source: Each vflow connects to one Camera.
   - Two vflows are used to complete capture of two video pipelines.
   - The two vflows are completely independent of each other.

## vnode Connection
vnode objects are connected through input channels and output channels:

- Each vnode node has one input channel and multiple output channels.
- The output channel of an upstream vnode is connected to the input channel of a downstream vnode, and multiple vnodes are connected into a vflow.
- The output channel of an upstream vnode node determines how the vnode is connected.

The following describes three aspects: input channels, output channels, and connection methods.

### Input Channel

Each vnode has only one input channel, described in three cases:
1. Source node (VIN): The data source comes from a camera. After binding the camera to VIN through `hbn_camera_attach_to_vin`, the framework automatically sends the input from the camera to the VIN node.
2. Intermediate node: The `hbn_vflow_bind_vnode` function determines which output of the upstream node is bound to the input channel of the downstream node.
3. Loopback scenario: The input of the vnode is not bound to any element, and the user needs to actively call the `hbn_vnode_sendframe` interface to send data to the input channel of the vnode.

### Output Channel

- Output channels are divided according to two aspects: connection method and output data content, for example for a VIN node
  - Different connection methods: Channels 0 and 1 both output camera frames; the difference is how they connect to the next vnode.
  - Different output data content: Channels 0, 3, and 4 all use offline connections; the difference is the data content.
- Connection methods support online mode and offline mode. For details, see [System Overview](01_system_overview.md#data-interaction).

- Only `VIN 到 ISP/PYM` and `ISP 到 YNR/PYM` support online channels; only offline channels are supported between other modules.

| Module | Output Channel Number | Channel Function |
|--------|----------------------|------------------|
| VIN  | 0            | offline channel, outputs camera frames to DDR |
|      | 1            | online channel, connects to ISP or PYM |
|      | 3            | offline channel, outputs only emb data to DDR |
|      | 4            | offline channel, crops camera frames and outputs them to DDR |
| ISP  | 0            | offline channel, outputs frames processed by ISP to DDR |
|      | 1            | online channel, connects to YNR or PYM |
| PYM  | 0            | offline channel, outputs PYM images to DDR |
| GDC  | 0            | offline channel, outputs frames processed by GDC to DDR |


### Connection Method

#### Usage Instructions
Only `VIN 到 ISP/PYM` and `ISP 到 YNR/PYM` support online channels; only offline channels are supported between other modules. Therefore, the combinations of VIN, ISP, PYM, and YNR are described as follows:

| Module Combination | Connection Method | Description |
|--------------------|-------------------|-------------|
| VIN - ISP | VIN online ISP, ISP work mode PASSTHROUGH_MODE | VIN and ISP are connected by hardware without passing through DDR; each hardware instance supports at most 1 channel using this connection method |
|           | VIN offline ISP, ISP work mode DDR_MODE | DDR is required in between; each hardware instance supports at most 8 channels using this connection method |
| VIN - PYM | VIN online PYM | VIN and PYM are connected by hardware without passing through DDR; each hardware instance supports at most 1 channel using this connection method |
|           | VIN offline PYM | DDR is required in between; each hardware instance supports at most 1 channel using this connection method |
| ISP/YNR - PYM | ISP/YNR online PYM | ISP/YNR and PYM are connected by hardware without passing through DDR; each hardware instance supports at most 1 channel using this connection method |
|           | ISP offline PYM | DDR is required in between; each hardware instance supports at most 8 channels using this connection method |

#### Parameter Configuration
When the `hbn_vflow_bind_vnode` function binds two vnode nodes, the connection method between modules is determined by the function parameters, and the VIN and ISP nodes need to be set to the corresponding configuration, as follows:

##### General Configuration
1. `hbn_vflow_bind_vnode` needs the following distinction:
  - online: `src_out_channel=1` `dst_input_channel=0`
  - offline: `src_out_channel=0` `dst_input_channel=0`
2. When a vnode is configured to connect to the next vnode in offline mode, the function `hbn_vnode_set_ochn_buf_attr` must be called to configure the output buffer.

##### VIN and ISP
| Connection Method | vin_node_attr Struct | isp_node_attr Struct |
|-------------------|----------------------|----------------------|
| online | `cim_isp_flyby=1` | `sched_mode=2` `slot_id=0` `hw_id=同VIN` |
| offline | `ddr_en=1` `cim_isp_flyby=0` | `sched_mode=1` `slot_id=4-11` `hw_id可选` |

##### VIN and PYM

| Connection Method | vin_node_attr Struct | pym_cfg_t Struct |
|-------------------|----------------------|------------------|
| online | `cim_isp_flyby=1` | `pym_mode=2` `slot_id=0` `hw_id=同VIN` |
| offline | `ddr_en=1` `cim_isp_flyby=0` | `pym_mode=3` `slot_id=4-11` `hw_id可选` |

##### ISP and PYM

| Connection Method | isp_node_attr Struct | isp_ochn_attr_t Struct | pym_cfg_t Struct |
|-------------------|----------------------|------------------------|------------------|
| Single-channel online | `sched_mode=2` `slot_id=0` `hw_id=同VIN` | `axi_output_mode=0` | `pym_mode=1` `slot_id=同ISP` `hw_id=同ISP` |
| Multi-channel online | `sched_mode=1` `slot_id=4-11` `hw_id可选` | `axi_output_mode=0` | `pym_mode=2` `slot_id=同ISP` `hw_id=同ISP` |
| offline | `sched_mode=1` `slot_id=4-11` `hw_id可选` | `axi_output_mode=9` | `pym_mode=3` `slot_id=4-11` `hw_id可选` |

Both single-channel online and multi-channel online connect ISP online to PYM, but there are differences, described as follows:
1. Multi-channel online: VIN to ISP is offline and multi-channel, and then ISP is online to PYM.
2. Single-channel online: VIN to ISP is online and single-channel, and then ISP is online to PYM.
##### ISP and YNR
Because the YNR input does not support reading from DDR and the output cannot be written to DDR, when YNR is enabled, PYM must be enabled, ISP must be online to YNR, and YNR must be online to PYM. Because the YNR mode is related to the ISP mode and the ISP mode is related to the VIN mode, the following two cases are described:

Scenario 1: VIN and ISP are online:
1. VIN online to ISP
  - `vin_node_attr` `cim_isp_flyby=1`
  - `isp_node_attr` `sched_mode=2`
  - `isp_node_attr` `hw_id=同VIN`
2. ISP must be online to YNR
  - `isp_node_attr` `slot_id=0`
  - `isp_ochn_attr_t` `axi_output_mode=0`
  - `ynr_init_attr` `slot_id=同ISP`
  - `ynr_init_attr` `work_mode=1`
3. YNR must be online to PYM
  - `pym_cfg_t` `pym_mode=2`
  - `pym_cfg_t` `slot_id=同ISP`
  - `pym_cfg_t` `hw_id=同ISP`

Scenario 2: VIN and ISP are offline:
1. VIN offline to ISP
  - `vin_node_attr` `ddr_en=1`
  - `vin_node_attr` `cim_isp_flyby=0`
  - `isp_node_attr` `sched_mode=1`
  - `isp_node_attr` `hw_id=选择的ISP硬件的ID`
2. ISP must be online to YNR
  - `isp_node_attr` `slot_id=4-11`
  - `isp_ochn_attr_t` `axi_output_mode=0`
  - `ynr_init_attr` `slot_id=同ISP`
  - `ynr_init_attr` `slot_id=同ISP`
  - `ynr_init_attr` `work_mode=1`
3. YNR must be online to PYM
  - `pym_cfg_t` `pym_mode=1`
  - `pym_cfg_t` `slot_id=同ISP`
  - `pym_cfg_t` `hw_id=同ISP`

Explanation of the meanings of some numbers in the tables:
- Enumeration values corresponding to sched_mode numbers in `isp_node_attr`
  - `SCHED_MODE_MANUAL` (1): ISP time-division multiplexing mode
  - `SCHED_MODE_PASS_THRU` (2): CIM module exclusively uses ISP

- Enumeration values corresponding to stream_output_mode numbers in `isp_ochn_attr_t`
  - `STREAM_OUTPUT_MODE_DISABLE`(0): ISP does not connect to downstream modules in online mode
  - `STREAM_OUTPUT_MODE_ENABLE`(1): ISP connects directly online to downstream modules

- Enumeration values corresponding to axi_output_mode numbers in `isp_ochn_attr_t` (commonly used)
  - `AXI_OUTPUT_MODE_DISABLE`(0): disable ISP writing to DDR
  - `AXI_OUTPUT_MODE_RAW8`(1): write to DDR in RAW8 format
  - `AXI_OUTPUT_MODE_RAW10`(3): write to DDR in RAW10 format
  - `AXI_OUTPUT_MODE_YUV420`(9): write to DDR in YUV420 format

- Enumeration values corresponding to pym_mode numbers in `pym_cfg_t`
  - `PYM_MANUAL_MODE`(1): directly connected to ISP, and ISP uses SCHED_MODE_MANUAL (this option cannot be configured when VIN is connected to PYM)
  - `PYM_OTF_MODE`(2): directly connected to VIN/ISP; when directly connected to ISP, `isp_node_attr` `sched_mode` must be SCHED_MODE_PASS_THRU
  - `PYM_M2M_MODE`(3): PYM input data comes from DDR

## API Call Flow

### Creation Flow
#### Camera Module with MIPI Interface
![Creation flow](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/hbn_software_framework_api_flow_create_and_start.png)

- `hbn_vnode_open` opens each module and obtains the vnode handle.
- `hbn_vnode_set_attr` / `set_ochn_attr` / `set_ichn_attr` configure module and channel attributes.
- `hbn_vflow_create` creates a vflow, `hbn_vflow_add_vnode` adds each vnode, and `hbn_vflow_bind_vnode` binds upstream and downstream channels.
- `hbn_camera_create` and `hbn_camera_attach_to_vin` create a camera and then bind it to VIN.
- `hbn_vnode_start` starts each module, and the vflow begins transferring data frames.

#### Camera Module with Serdes Interface
![Creation flow](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/hbn_software_framework_api_flow_create_and_start_serdes.png)

- `hbn_vnode_open` opens each module and obtains the vnode handle.
- `hbn_vnode_set_attr` / `set_ochn_attr` / `set_ichn_attr` configure module and channel attributes.
- `hbn_vflow_create` creates a vflow, `hbn_vflow_add_vnode` adds each vnode, and `hbn_vflow_bind_vnode` binds upstream and downstream channels.
- `hbn_camera_create` and `hbn_deserial_create` create the camera and Deserial.
- `hbn_camera_attach_to_vin` and `hbn_deserial_attach_to_vin` bind the camera, deserial, and vin modules in order.
- `hbn_vnode_start` starts each module, and the vflow begins transferring data frames.
### Loop Processing Flow
![Creation flow](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/hbn_software_framework_api_flow_loop_process.png)

### Destruction Flow
The destruction flow is the reverse of the creation flow, but note the following points:
- After calling `hbn_vflow_destroy`, there is no need to call hbn_vnode_close or hbn_vflow_unbind_vnode.
- After calling `hbn_camera_destroy`, there is no need to call hbn_camera_detach_from_vin.

![Creation flow](https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/camsys/hbn_software_framework_api_flow_stop_and_destroy.png)

- `hbn_vnode_stop` stops each module.
- `hbn_vflow_destroy` destroys the vflow (vnodes already chained into the vflow do not need to be closed separately with `hbn_vnode_close`; independently used modules such as GDC loopback need to be closed separately).

## Quick Example

The following example refers to the minimal call sequence of the board-side `/app/multimedia_samples/sample_isp/get_isp_data/` and demonstrates creating, starting, and retrieving frames from a two-level VIN→ISP vflow:

```c
#include "hbn_vpf_interface.h"
#include "hb_mem_mgr.h"

hbn_vnode_handle_t vin_fd, isp_fd;
hbn_vflow_handle_t vflow_fd;

// 1. Open the VIN / ISP modules
hbn_vnode_open(HB_VIN, mipi_rx, AUTO_ALLOC_ID, &vin_fd);
hbn_vnode_open(HB_ISP, 0, AUTO_ALLOC_ID, &isp_fd);

// 2. Configure module attributes and channel attributes
hbn_vnode_set_attr(vin_fd, &vin_attr);
hbn_vnode_set_ichn_attr(vin_fd, 0, &vin_ichn_attr);
hbn_vnode_set_ochn_attr(vin_fd, 0, &vin_ochn_attr);
hbn_vnode_set_attr(isp_fd, &isp_attr);
hbn_vnode_set_ichn_attr(isp_fd, 0, &isp_ichn_attr);
hbn_vnode_set_ochn_attr(isp_fd, 0, &isp_ochn_attr);

// 3. Create a vflow, add vnodes, and bind upstream/downstream channels
hbn_vflow_create(&vflow_fd);
hbn_vflow_add_vnode(vflow_fd, vin_fd);
hbn_vflow_add_vnode(vflow_fd, isp_fd);
hbn_vflow_bind_vnode(vflow_fd, vin_fd, 0, isp_fd, 0);

// 4. Start the vflow; data frames automatically flow from VIN to ISP
hbn_vflow_start(vflow_fd);

// 5. Retrieve frames from the ISP output channel and return them after processing
hbn_vnode_image_group_t out_group;
hbn_vnode_getframe_group(isp_fd, 0, 10000, &out_group);
/* Process out_group ... */
hbn_vnode_releaseframe_group(isp_fd, 0, &out_group);

// 6. Stop and destroy
hbn_vflow_stop(vflow_fd);
hbn_vflow_destroy(vflow_fd);
```

## API List

| API Interface | Function |
| --- | --- |
| [hbn_vnode_open](#hbn_vnode_open) | Open the module device node and return the vnode handle |
| [hbn_vnode_close](#hbn_vnode_close) | Close the module device node |
| [hbn_vnode_set_attr](#hbn_vnode_set_attr) | Set the vnode attributes |
| [hbn_vnode_get_attr](#hbn_vnode_get_attr) | Get the vnode attributes |
| [hbn_vnode_set_attr_ex](#hbn_vnode_set_attr_ex) | Set the vnode extended attributes |
| [hbn_vnode_get_attr_ex](#hbn_vnode_get_attr_ex) | Get the vnode extended attributes |
| [hbn_vnode_set_ochn_attr](#hbn_vnode_set_ochn_attr) | Set the output channel attributes of the module |
| [hbn_vnode_get_ochn_attr](#hbn_vnode_get_ochn_attr) | Get the output channel attributes of the module |
| [hbn_vnode_set_ochn_attr_ex](#hbn_vnode_set_ochn_attr_ex) | Set the output channel extended attributes of the module; can be dynamically set while the application is running |
| [hbn_vnode_set_ichn_attr](#hbn_vnode_set_ichn_attr) | Set the input channel attributes of the module |
| [hbn_vnode_get_ichn_attr](#hbn_vnode_get_ichn_attr) | Get the input channel attributes of the module |
| [hbn_vnode_set_ichn_attr_ex](#hbn_vnode_set_ichn_attr_ex) | Set the input channel extended attributes of the module; can be dynamically set while the application is running |
| [hbn_vnode_set_ochn_buf_attr](#hbn_vnode_set_ochn_buf_attr) | Set output channel buffer attributes |
| [hbn_vnode_start](#hbn_vnode_start) | Start the vnode; the module must be opened before starting |
| [hbn_vnode_stop](#hbn_vnode_stop) | Stop the vnode |
| [hbn_vnode_getframe](#hbn_vnode_getframe) | Get an image from a module output channel; blocking interface |
| [hbn_vnode_releaseframe](#hbn_vnode_releaseframe) | Release the image buffer; the buffer is returned to the specified output channel |
| [hbn_vnode_sendframe](#hbn_vnode_sendframe) | Send an image to a module input channel, triggering module processing. Blocking interface that waits for hardware processing to complete before returning; default timeout is 1 second |
| [hbn_vnode_sendframe_async](#hbn_vnode_sendframe_async) | Send an image to a module input channel, triggering module processing. Non-blocking interface |
| [hbn_vnode_set_output_frame](#hbn_vnode_set_output_frame) | Set the image buffer of a module output channel; non-blocking interface where the output buffer is provided externally |
| [hbn_vnode_get_output_frame](#hbn_vnode_get_output_frame) | Get the image buffer processed by the module; used together with hbn_vnode_set_output_frame; non-blocking interface |
| [hbn_vflow_create](#hbn_vflow_create) | Create a vflow and return the vflow handle |
| [hbn_vflow_destroy](#hbn_vflow_destroy) | Destroy a vflow according to the vflow handle |
| [hbn_vflow_add_vnode](#hbn_vflow_add_vnode) | Add a module to a vflow so that it is managed by the vflow |
| [hbn_vflow_bind_vnode](#hbn_vflow_bind_vnode) | Bind two modules together; after binding, data frames from the src_vnode_fd module automatically flow to the dst_vnode_fd module |
| [hbn_vflow_unbind_vnode](#hbn_vflow_unbind_vnode) | Unbind the src_vnode_fd and dst_vnode_fd modules |
| [hbn_vflow_start](#hbn_vflow_start) | Start a vflow; all vnodes contained in the vflow are started |
| [hbn_vflow_stop](#hbn_vflow_stop) | Stop a vflow; all vnodes contained in the vflow are stopped |
| [hbn_vflow_get_vnode_handle](#hbn_vflow_get_vnode_handle) | Get a vnode handle by module id and context id |
| [hbn_vflow_get_version](#hbn_vflow_get_version) | Get HBN API version information |
| [hbn_vnode_getframe_group](#hbn_vnode_getframe_group) | Get the multi-layer aggregate image of a module output channel (hbn_vnode_image_group_t); blocking interface; required to obtain images output by ISP and PYM |
| [hbn_vnode_releaseframe_group](#hbn_vnode_releaseframe_group) | Release the multi-layer aggregate image buffer; the buffer is returned to the specified output channel |
| [hbn_vnode_getframe_cond](#hbn_vnode_getframe_cond) | Get an image from a module output channel with a time condition: automatically discard old frames whose timestamp is earlier than the set condition and return a sufficiently new frame; blocking interface |
| [hbn_vnode_getframe_group_cond](#hbn_vnode_getframe_group_cond) | Multi-layer aggregate image version of hbn_vnode_getframe_cond; get a group image with a time condition; blocking interface |
| [hbn_vnode_sendframe_group](#hbn_vnode_sendframe_group) | Send a multi-layer aggregate image to a module input channel, triggering module processing (group loopback scenario) |
| [hbn_vnode_set_output_groupframe](#hbn_vnode_set_output_groupframe) | Set an external multi-layer aggregate image buffer for a module output channel |
| [hbn_vnode_get_output_groupframe](#hbn_vnode_get_output_groupframe) | Get the multi-layer aggregate image buffer processed by the module; used together with hbn_vnode_set_output_groupframe |
| [hbn_vnode_get_fd](#hbn_vnode_get_fd) | Get the device file descriptor of a module output channel for user-defined poll monitoring |
| [hbn_vflow_del_vnode](#hbn_vflow_del_vnode) | Remove a vnode from a vflow and release the vflow's management of the module |
| [hbn_vflow_pause](#hbn_vflow_pause) | Pause data flow of a vflow |
| [hbn_vflow_resume](#hbn_vflow_resume) | Resume data flow of a paused vflow |
| [hbn_vflow_get_fd](#hbn_vflow_get_fd) | Get the fd array of currently created vflows (copy of the global vflow handle table) |

## API Interface Description

### hbn_vnode_open

**Function Prototype**

hobot_status hbn_vnode_open(hb_vnode_type vnode_type, uint32_t hw_id, int32_t ctx_id, hbn_vnode_handle_t *vnode_fd)

**Parameters**

- [IN] hb_vnode_type vnode_type: vnode type. Each hardware module corresponds to one vnode type. Values include HB_VIN, HB_ISP, HB_PYM, etc.

- [IN] uint32_t hw_id: hardware id of the module.

- [IN] uint32_t ctx_id: context id of the module, a software concept. You can specify a context id value or set it to AUTO_ALLOC_ID, in which case the SDK allocates the context id automatically.

- [OUT] hbn_vnode_handle_t *vnode_fd: returns the vnode handle of the module.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Initialize a module, open the device node of the module, and return the vnode handle of the module.

**Notes**

None

### hbn_vnode_close

**Function Prototype**

hobot_status hbn_vnode_close(hbn_vnode_handle_t vnode_fd)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Close the device node of the module.

**Notes**

If hbn_vflow_destroy has been called, there is no need to call hbn_vnode_close.

When a module is used independently (for example, only for GDC loopback), you can call hbn_vnode_close. When a module is chained into a vflow, calling hbn_vflow_destroy is sufficient; there is no need to call hbn_vnode_close.

### hbn_vnode_set_attr

**Function Prototype**

hobot_status hbn_vnode_set_attr(hbn_vnode_handle_t vnode_fd, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] void *attr: pointer to the basic attribute structure of the module. The basic attribute structure can be vin_attr_t, isp_attr_t, pym_attr_t, etc., that is, attributes ending with module name + _attr_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Set the basic attributes of the module.

**Notes**

None

### hbn_vnode_get_attr

**Function Prototype**

hobot_status hbn_vnode_get_attr(hbn_vnode_handle_t vnode_fd, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [OUT] void *attr: pointer to the basic attribute structure of the module. The basic attribute structure can be vin_attr_t, isp_attr_t, pym_attr_t, etc., that is, attributes ending with module name + _attr_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get the basic attributes of the module.

**Notes**

None

### hbn_vnode_set_attr_ex

**Function Prototype**

hobot_status hbn_vnode_set_attr_ex(hbn_vnode_handle_t vnode_fd, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] void *attr: pointer to the extended attribute structure of the module. The extended attribute structure can be vin_attr_ex_t, etc., that is, attributes ending with module name + _attr_ex_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Set the extended attributes of the module; can be dynamically set while the application is running.

**Notes**

None

### hbn_vnode_get_attr_ex

**Function Prototype**

hobot_status hbn_vnode_get_attr_ex(hbn_vnode_handle_t vnode_fd, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [OUT] void *attr: pointer to the extended attribute structure of the module. The extended attribute structure can be vin_attr_ex_t, etc., that is, attributes ending with module name + _attr_ex_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get the extended attributes of the module.

**Notes**

None

### hbn_vnode_set_ochn_attr

**Function Prototype**

hobot_status hbn_vnode_set_ochn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids;;

- [IN] void *attr: pointer to the output channel attribute structure of the module. The output channel attribute can be vin_ochn_attr_t, isp_ochn_attr_t, etc., that is, attributes ending with module name + _ochn_attr_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Set the output channel attributes of the module.

**Notes**

None

### hbn_vnode_get_ochn_attr

**Function Prototype**

hobot_status hbn_vnode_get_ochn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [OUT] void *attr: pointer to the output channel attribute structure of the module. The output channel attribute can be vin_ochn_attr_t, isp_ochn_attr_t, etc., that is, attributes ending with module name + _ochn_attr_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get the output channel attributes of the module.

**Notes**

None

### hbn_vnode_set_ochn_attr_ex

**Function Prototype**

hobot_status hbn_vnode_set_ochn_attr_ex(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] void *attr: pointer to the output channel extended attribute structure of the module. The output channel extended attribute can be pym_ochn_attr_ex_t, etc., that is, attributes ending with module name + _ochn_attr_ex_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Set the output channel extended attributes of the module; can be dynamically set while the application is running.

**Notes**

None

### hbn_vnode_set_ichn_attr

**Function Prototype**

hobot_status hbn_vnode_set_ichn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ichn_id: input channel id of the module; see the module channel description for channel ids.

- [IN] void *attr: pointer to the input channel attribute structure of the module. The input channel attribute can be vin_ichn_attr_t, isp_ichn_attr_t, etc., that is, attributes ending with module name + _ichn_attr_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Set the input channel attributes of the module.

**Notes**

None

### hbn_vnode_get_ichn_attr

**Function Prototype**

hobot_status hbn_vnode_get_ichn_attr(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ichn_id: input channel id of the module; see the module channel description for channel ids.

- [OUT] void *attr: pointer to the input channel attribute structure of the module. The input channel attribute can be vin_ichn_attr_t, isp_ichn_attr_t, etc., that is, attributes ending with module name + _ichn_attr_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get the input channel attributes of the module.

**Notes**

None

### hbn_vnode_set_ichn_attr_ex

**Function Prototype**

hobot_status hbn_vnode_set_ichn_attr_ex(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, void *attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ichn_id: input channel id of the module; see the module channel description for channel ids.

- [IN] void *attr: pointer to the input channel extended attribute structure of the module. Input channel extended attributes end with module name + _ichn_attr_ex_t.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Set the input channel extended attributes of the module; can be dynamically set while the application is running.

**Notes**

None

### hbn_vnode_set_ochn_buf_attr

**Function Prototype**

hobot_status hbn_vnode_set_ochn_buf_attr(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, hbn_buf_alloc_attr_t *alloc_attr)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] hbn_buf_alloc_attr_t *alloc_attr: buffer allocation attributes.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Set output channel buffer attributes.

**Notes**

None

### hbn_vnode_start

**Function Prototype**

hobot_status hbn_vnode_start(hbn_vnode_handle_t vnode_fd)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Start the module.

**Notes**

The module must be opened before starting.

### hbn_vnode_stop

**Function Prototype**

hobot_status hbn_vnode_stop(hbn_vnode_handle_t vnode_fd)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Stop the module.

**Notes**

None

### hbn_vnode_getframe

**Function Prototype**

hobot_status hbn_vnode_getframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, uint32_t millisecondTimeout, hbn_vnode_image_t *out_img)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] uint32_t millisecondTimeout: timeout wait time.

- [OUT] hbn_vnode_image_t *out_img: address of the output image buffer structure.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get an image from a module output channel; blocking interface.

**Notes**

None

### hbn_vnode_releaseframe

**Function Prototype**

hobot_status hbn_vnode_releaseframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, hbn_vnode_image_t *img)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] hbn_vnode_image_t *img: address of the image buffer structure.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Release the image buffer; the buffer is returned to the specified output channel.

**Notes**

None

### hbn_vnode_getframe_group

**Function Prototype**

hobot_status hbn_vnode_getframe_group(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, uint32_t millisecondTimeout,hbn_vnode_image_group_t *out_img);

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] uint32_t millisecondTimeout: timeout wait time.

- [OUT] hbn_vnode_image_group_t *out_img: address of the output image buffer structure.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get the multi-layer aggregate image from a module output channel; blocking interface.

**Notes**

Images output by ISP and PYM must be obtained by calling this interface.

### hbn_vnode_releaseframe_group

**Function Prototype**

hobot_status hbn_vnode_releaseframe_group(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, hbn_vnode_image_group_t*img)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] hbn_vnode_image_group_t *img_group: address of the multi-layer aggregate image buffer structure.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Release the multi-layer aggregate image buffer; the buffer is returned to the specified output channel.

**Notes**

None

### hbn_vnode_sendframe

**Function Prototype**

hobot_status hbn_vnode_sendframe(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, hbn_vnode_image_t *img)

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ichn_id: input channel id of the module; see the module channel description for channel ids.

- [IN] hbn_vnode_image_t *img: address of the input image buffer.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Send an image to a module input channel, which triggers module processing. Blocking interface that waits for hardware processing to complete before returning; default timeout is 1 second.

**Notes**

None

### hbn_vflow_create

**Function Prototype**

hobot_status hbn_vflow_create(hbn_vflow_handle_t *vflow_fd)

**Parameters**

- [OUT] hbn_vflow_handle_t *vflow_fd: vflow handle.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Create a vflow and return the vflow handle.

**Notes**

None

### hbn_vflow_destroy

**Function Prototype**

hobot_status hbn_vflow_destroy(hbn_vflow_handle_t vflow_fd)

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Destroy a vflow according to the vflow handle.

**Notes**

None

### hbn_vflow_add_vnode

**Function Prototype**

hobot_status hbn_vflow_add_vnode(hbn_vflow_handle_t vflow_fd, hbn_vnode_handle_t vnode_fd)

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Add a module to a vflow so that it is managed by the vflow.

**Notes**

None

### hbn_vflow_bind_vnode

**Function Prototype**

hobot_status hbn_vflow_bind_vnode(hbn_vflow_handle_t vflow_fd, hbn_vnode_handle_t src_vnode_fd, uint32_t out_chn, hbn_vnode_handle_t dst_vnode_fd, uint32_t in_chn)

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

- [IN] hbn_vnode_handle_t src_vnode_fd: vnode handle of the source module.

- [IN] uint32_t out_chn: output channel id of the source module; see the module channel description for channel ids.

- [IN] hbn_vnode_handle_t dst_vnode_fd: vnode handle of the destination module.

- [IN] uint32_t in_chn: input channel id of the destination module; see the module channel description for channel ids.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Bind two modules together. After binding, data frames from the src_vnode_fd module automatically flow to the dst_vnode_fd module.

**Notes**

The flow needs to be created, and the modules need to be opened.

### hbn_vflow_unbind_vnode

**Function Prototype**

hobot_status hbn_vflow_unbind_vnode(hbn_vflow_handle_t vflow_fd, hbn_vnode_handle_t src_vnode_fd, uint32_t out_chn, hbn_vnode_handle_t dst_vnode_fd, uint32_t in_chn)

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

- [IN] hbn_vnode_handle_t src_vnode_fd: vnode handle of the source module.

- [IN] uint32_t out_chn: output channel id of the source module; see the module channel description for channel ids.

- [IN] hbn_vnode_handle_t dst_vnode_fd: vnode handle of the destination module.

- [IN] uint32_t in_chn: input channel id of the destination module; see the module channel description for channel ids.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Unbind the src_vnode_fd and dst_vnode_fd modules.

**Notes**

Not supported currently.

### hbn_vflow_start

**Function Prototype**

hobot_status hbn_vflow_start(hbn_vflow_handle_t vflow_fd)

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Start a vflow. All vnodes contained in the vflow are started.

**Notes**

Module vnodes need to be added to the vflow in advance.

### hbn_vflow_stop

**Function Prototype**

hobot_status hbn_vflow_stop(hbn_vflow_handle_t vflow_fd)

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Stop a vflow. All vnodes contained in the vflow are stopped.

**Notes**

Used in pairs with hbn_vflow_start.

### hbn_vflow_get_vnode_handle

**Function Prototype**

hbn_vnode_handle_t hbn_vflow_get_vnode_handle(hbn_vflow_handle_t vflow_fd, hb_vnode_type vnode_type, uint32_t index)

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

- [IN] hb_vnode_type vnode_type: module id.

- [IN] uint32_t index: context id, range [0, 7].

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get a vnode handle by module id and context id.

**Notes**

The module needs to be opened in advance.

### hbn_vnode_get_fd

**Function Prototype**

```c
hobot_status hbn_vnode_get_fd(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, int32_t *fd);
```

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [OUT] int32_t *fd: returns the device file descriptor of the output channel.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get the device file descriptor fd of a module output channel, which can be used for user-defined poll/epoll monitoring of frame arrival events.

**Notes**

The output channel needs to be configured and activated; otherwise HBN_STATUS_NOT_SUPPORT is returned.

### hbn_vnode_getframe_cond

**Function Prototype**

```c
hobot_status hbn_vnode_getframe_cond(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, uint32_t millisecondTimeout, int32_t cond_time, hbn_vnode_image_t *out_img); // block function;
```

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] uint32_t millisecondTimeout: timeout wait time.

- [IN] int32_t cond_time: time condition in milliseconds. When 0, cached old frames in the channel are discarded before retrieving a frame; when greater than 0, frames are retrieved repeatedly until a frame with a timestamp later than (start time - cond_time) is obtained.

- [OUT] hbn_vnode_image_t *out_img: address of the output image buffer structure.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get an image from a module output channel with a time condition, automatically discarding frames that are too old and returning a sufficiently new frame. Blocking interface.

**Notes**

None

### hbn_vnode_getframe_group_cond

**Function Prototype**

```c
hobot_status hbn_vnode_getframe_group_cond(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, uint32_t millisecondTimeout, int32_t cond_time, hbn_vnode_image_group_t *out_img); // block function;
```

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] uint32_t millisecondTimeout: timeout wait time.

- [IN] int32_t cond_time: time condition in milliseconds; semantics are the same as hbn_vnode_getframe_cond.

- [OUT] hbn_vnode_image_group_t *out_img: address of the output multi-layer aggregate image buffer structure.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Multi-layer aggregate image version of hbn_vnode_getframe_cond; discards frames that are too old according to the time condition and returns a sufficiently new group image. Blocking interface.

**Notes**

Images output by ISP and PYM must be obtained by calling the group interface.

### hbn_vnode_sendframe_async

**Function Prototype**

```c
hobot_status hbn_vnode_sendframe_async(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, hbn_vnode_image_t *img); // no block function
```

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ichn_id: input channel id of the module; see the module channel description for channel ids.

- [IN] hbn_vnode_image_t *img: address of the input image buffer.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Send an image to a module input channel, which triggers module processing. Non-blocking interface that returns immediately after the call without waiting for hardware processing to complete.

**Notes**

None

### hbn_vflow_del_vnode

**Function Prototype**

```c
hobot_status hbn_vflow_del_vnode(hbn_vflow_handle_t vflow_fd, hbn_vnode_handle_t vnode_fd);
```

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Remove a vnode from a vflow and release the vflow's management of the module.

**Notes**

None

### hbn_vflow_pause

**Function Prototype**

```c
hobot_status hbn_vflow_pause(hbn_vflow_handle_t vflow_fd);
```

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Pause data flow of a vflow.

**Notes**

The vflow must contain a VIN node; the pause command is issued through the VIN node internally.

### hbn_vflow_resume

**Function Prototype**

```c
hobot_status hbn_vflow_resume(hbn_vflow_handle_t vflow_fd);
```

**Parameters**

- [IN] hbn_vflow_handle_t vflow_fd: vflow handle.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Resume data flow of a paused vflow.

**Notes**

The vflow must contain a VIN node; the resume command is issued through the VIN node internally.

### hbn_vflow_get_version

**Function Prototype**

```c
hobot_status hbn_vflow_get_version(hbn_version_t *version);
```

**Parameters**

- [OUT] hbn_version_t *version: returns version information.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get version information of the HBN API (vpf).

**Notes**

None

### hbn_vnode_set_output_frame

**Function Prototype**

```c
hobot_status hbn_vnode_set_output_frame(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, hbn_vnode_image_t *img);
```

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] hbn_vnode_image_t *img: address of the externally set output image buffer.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Set the image buffer of a module output channel; the output buffer is provided externally. Non-blocking interface.

**Notes**

None

### hbn_vnode_set_output_groupframe

**Function Prototype**

```c
hobot_status hbn_vnode_set_output_groupframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, hbn_vnode_image_group_t *img_group);
```

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [IN] hbn_vnode_image_group_t *img_group: address of the externally set output multi-layer aggregate image buffer.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Set an external multi-layer aggregate image buffer for a module output channel.

**Notes**

None

### hbn_vnode_sendframe_group

**Function Prototype**

```c
hobot_status hbn_vnode_sendframe_group(hbn_vnode_handle_t vnode_fd, uint32_t ichn_id, hbn_vnode_image_group_t *img_group);
```

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ichn_id: input channel id of the module; see the module channel description for channel ids.

- [IN] hbn_vnode_image_group_t *img_group: address of the input multi-layer aggregate image buffer.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Send a multi-layer aggregate image to a module input channel, which triggers module processing; used in the group loopback scenario.

**Notes**

None

### hbn_vnode_get_output_groupframe

**Function Prototype**

```c
hobot_status hbn_vnode_get_output_groupframe(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, hbn_vnode_image_group_t *img_group);
```

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [OUT] hbn_vnode_image_group_t *img_group: returns the processed multi-layer aggregate image buffer.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get the multi-layer aggregate image buffer processed by the module; used together with hbn_vnode_set_output_groupframe.

**Notes**

None

### hbn_vnode_get_output_frame

**Function Prototype**

```c
hobot_status hbn_vnode_get_output_frame(hbn_vnode_handle_t vnode_fd, uint32_t ochn_id, hbn_vnode_image_t *img);
```

**Parameters**

- [IN] hbn_vnode_handle_t vnode_fd: vnode handle of the module.

- [IN] uint32_t ochn_id: output channel id of the module; see the module channel description for channel ids.

- [OUT] hbn_vnode_image_t *img: returns the processed image buffer.

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get the image buffer processed by the module; used together with hbn_vnode_set_output_frame. Non-blocking interface.

**Notes**

None

### hbn_vflow_get_fd

**Function Prototype**

```c
hobot_status hbn_vflow_get_fd(hbn_vflow_handle_t *vflow_fd);
```

**Parameters**

- [OUT] hbn_vflow_handle_t *vflow_fd: returns the vflow fd array (HBN_VFLOW_PIPELINE_MAX entries in total).

**Return Value**

Success: HBN_STATUS_SUCESS 0

Failure: negative error code for exceptions; refer to the return value description.

**Description**

Get the fd array of vflows created by the current process (copy of the global vflow handle table, HBN_VFLOW_PIPELINE_MAX entries in total).

**Notes**

None

## Data Structures

### Common

#### hbn_vnode_image_t —— Single-layer Image Buffer

Used for the `img` / `out_img` parameters of `hbn_vnode_getframe` / `hbn_vnode_releaseframe` / `hbn_vnode_sendframe` (and their `_async` and `_cond` variants):

| Name | Type | Meaning |
| --- | --- | --- |
| info | hbn_frame_info_t | Frame information (frame number, timestamp, etc.), see below |
| buffer | hb_mem_graphic_buf_t | Image buffer (width, height, format, stride, address, etc.), see below |
| metadata | void * | Additional metadata |

#### hbn_frame_info_t —— Frame Information

The `info` member of `hbn_vnode_image_t`:

| Name | Type | Meaning |
| --- | --- | --- |
| frame_id | uint32_t | Frame number |
| timestamps | uint64_t | System timestamp |
| tv | struct timeval | Hardware timestamp |
| trig_tv | struct timeval | Externally triggered hardware timestamp |
| bufferindex | int32_t | Buffer index |

#### hb_mem_graphic_buf_t —— Image Memory

The `buffer` member of `hbn_vnode_image_t`, managed by HB_MEM and implemented based on dmabuf for cross-module zero-copy transfer (full definition in `hb_mem_mgr.h`):

| Name | Type | Meaning |
| --- | --- | --- |
| fd[MAX_GRAPHIC_BUF_COMP] | int32_t | dmabuf file descriptor of each plane |
| plane_cnt | int32_t | Number of planes |
| format | int32_t | Image format |
| width | int32_t | Image width |
| height | int32_t | Image height |
| stride | int32_t | Horizontal stride |
| vstride | int32_t | Vertical stride |
| is_contig | int32_t | Whether the buffer physical address is contiguous |
| share_id[MAX_GRAPHIC_BUF_COMP] | int32_t | Share id |
| flags | int64_t | Flag bits |
| size[MAX_GRAPHIC_BUF_COMP] | uint64_t | Buffer size of each plane |
| virt_addr[MAX_GRAPHIC_BUF_COMP] | uint8_t * | Virtual address of each plane |
| phys_addr[MAX_GRAPHIC_BUF_COMP] | uint64_t | Physical address of each plane |
| offset[MAX_GRAPHIC_BUF_COMP] | uint64_t | Memory offset of each plane |

#### hbn_vnode_image_group_t —— Multi-layer Aggregate Image Buffer

Used for the `img_group` / `out_img` parameters of group interfaces such as `hbn_vnode_getframe_group` / `hbn_vnode_releaseframe_group` / `hbn_vnode_sendframe_group`. ISP and PYM output multi-layer images, which must be obtained using the group structure:

| Name | Type | Meaning |
| --- | --- | --- |
| info | hbn_frame_info_t | Frame information, same as hbn_frame_info_t |
| buf_group | hb_mem_graphic_buf_group_t | Group image memory, see below |
| metadata | void * | Additional metadata |

#### hb_mem_graphic_buf_group_t —— Group Image Memory

The `buf_group` member of `hbn_vnode_image_group_t`:

| Name | Type | Meaning |
| --- | --- | --- |
| graph_group[HB_MEM_MAXIMUM_GRAPH_BUF] | hb_mem_graphic_buf_t | Image memory of each layer |
| group_id | int32_t | Group id number |
| bit_map | uint32_t | Identifies available layers in graph_group by bit |

### VIN

#### vin_attr_t —— VIN Node Attributes

Used for `hbn_vnode_set_attr` (vnode type `HB_VIN`):

| Name | Type | Meaning | Required |
| --- | --- | --- | --- |
| vin_node_attr | vin_node_attr_t | VIN node attributes, see below | Yes |
| magicNumber | uint32_t | Attribute structure check value; fixed to MAGIC_NUM | Yes |

#### vin_node_attr_t

The main body of `vin_attr_t`, aggregating submodule parameters such as CIM:

| Name | Type | Meaning | Required |
| --- | --- | --- | --- |
| cim_attr | cim_attr_t | CIM parameters, see below | Yes |
| lpwm_attr | lpwm_attr_t | LPWM parameters | No |
| vcon_attr | vcon_attr_t | VCON parameters | No |
| magicNumber | uint32_t | Attribute structure check value; fixed to MAGIC_NUM | Yes |

#### cim_attr_t —— CIM Input Attributes

Configures MIPI RX input and hardware direct (online) paths:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| mipi_en | uint32_t | 0 | 1 | - | Whether to enable MIPI input | Yes |
| mipi_rx | uint32_t | 0 | 4 | - | MIPI RX index; common values are 0, 1, 4 | Yes |
| vc_index | uint32_t | 0 | 3 | - | Virtual channel (VC) index | Yes |
| cim_pym_flyby | uint32_t | 0 | 1 | - | Enable hardware direct (online) connection between CIM and PYM | Yes |
| cim_isp_flyby | uint32_t | 0 | 1 | - | Enable hardware direct (online) connection between CIM and ISP | Yes |

#### vin_ichn_attr_t —— VIN Input Channel Attributes

Used for `hbn_vnode_set_ichn_attr` (VIN); describes the MIPI input image:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| format | uint32_t | 0x1E | 0x27 | - | MIPI input image format, for example raw12 corresponds to 0x2c | Yes |
| width | uint32_t | 32 | 4096 | - | MIPI input image width | Yes |
| height | uint32_t | 32 | 2160 | - | MIPI input image height | Yes |

#### vin_ochn_attr_t —— VIN Output Channel Attributes

Used for `hbn_vnode_set_ochn_attr` (VIN). The correspondence between output channel numbers and functions is described in the "Output Channel" subsection of the "vnode Connection" chapter:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| ddr_en | uint32_t | 0 | 1 | - | Enable CIM main path writing to DDR (offline output) | No |
| roi_en | uint32_t | 0 | 1 | - | Enable ROI channel output | No |
| emb_en | uint32_t | 0 | 1 | - | Enable embedded data channel output | No |
| rawds_en | uint32_t | 0 | 1 | - | Enable raw scaler | No |
| pingpong_ring | uint32_t | 0 | 1 | - | Enable ping-pong buffer | No |
| ochn_attr_type | vin_ochn_attr_type_e | - | - | - | Output channel type: VIN_MAIN_FRAME (main data path), VIN_ONLINE (online path), VIN_EMB (embedded data path), VIN_ROI (ROI data path) | Yes |
| vin_basic_attr | vin_basic_attr_t | - | - | - | Basic attributes, see below | Yes |
| rawds_attr | vin_rawds_attr_t | - | - | - | Raw scaler attributes | No |
| roi_attr | struct vin_roi_attr_s | - | - | - | ROI attributes | No |
| emb_attr | vin_emb_attr_t | - | - | - | Embedded attributes | No |
| magicNumber | uint32_t | - | - | - | Attribute structure check value; fixed to MAGIC_NUM | Yes |

#### vin_basic_attr_t

The `vin_basic_attr` member of `vin_ochn_attr_t`:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| pack_mode | uint32_t | 0 | 1 | 1 | Pack enable; pack is used by default if not configured | No |
| wstride | uint32_t | 0 | 1 | 1 | Output horizontal stride; set to 0 for automatic internal calculation | No |
| vstride | uint32_t | 0 | 1 | 1 | Output vertical stride; set to 0 for automatic internal calculation | No |
| format | uint32_t | 0x1E | 0x27 | - | Output image format, for example raw12 corresponds to 0x2c | Yes |

### ISP

#### isp_attr_t —— ISP Basic Attributes

Used for `hbn_vnode_set_attr` (vnode type `HB_ISP`):

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| channel | isp_channel_t | - | - | - | ISP channel attributes (hw_id / slot_id), see below | Yes |
| sched_mode | sched_mode_e | 0 | 2 | - | Scheduling mode: SCHED_MODE_TDMF (0), SCHED_MODE_MANUAL (1, time-division multiplexing, commonly used), SCHED_MODE_PASS_THRU (2, CIM direct exclusive). When chaining YNR / PYM, their work_mode / pym_mode and slot_id must be consistent with ISP | Yes |
| work_mode | isp_work_mode_e | 0 | 2 | 0 | Work mode: ISP_WORK_MODE_NOMAL (0, normal), ISP_WORK_MODE_TPG (1, ISP outputs test pattern), ISP_WORK_MODE_CIM_TPG (2, CIM outputs test pattern) | No |
| hdr_mode | hdr_mode_e | 0 | 7 | - | HDR combination mode: LINEAR (0, linear), NATIVE (1, sensor-side combination), _LINE and _FRAME of 2To1 / 3To1 / 4To1 (2\~7) | No |
| size | image_size_t | - | - | - | ISP processing size, see below | No |
| frame_rate | uint32_t | 1 | 120 | - | Frame rate | No |
| isp_combine | isp_combine_t | - | - | - | ISP master-slave mode | No |
| algo_state | uint32_t | 0 | 1 | - | 2A algorithm enable: 1 = run automatically (commonly used), 0 = disabled | No |

#### isp_channel_t

The `channel` member of `isp_attr_t`:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| hw_id | uint32_t | 0 | 1 (S100) / 3 (S600) | - | ISP hardware id; selects which ISP to use | Yes |
| slot_id | uint32_t | 0 | 11 | 0 | Hardware channel slot: online (CIM direct) input uses 0\~3, offline (via DDR) input uses 4\~11; channels must be unique when using multiple paths | Yes |

#### image_size_t

The `size` member of `isp_attr_t`:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| width | uint32_t | 32 | 4096 | - | ISP processing width | Yes |
| height | uint32_t | 32 | 2160 | - | ISP processing height | Yes |

#### isp_ichn_attr_t —— ISP Input Channel Attributes

Used for `hbn_vnode_set_ichn_attr` (HB_ISP):

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| input_crop_cfg | crop_cfg_t | - | - | No crop | Input crop configuration, see below | No |
| in_buf_noclean | uint32_t | 0 | 1 | - | Whether to perform cache clean on the input buffer | No |
| in_buf_noncached | uint32_t | 0 | 1 | - | Whether to allocate the input buffer as non-cached memory | No |

#### crop_cfg_t —— Crop Configuration

Used for the crop fields of `isp_ichn_attr_t` / `isp_ochn_attr_t`:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| rect | image_rect_t | - | - | - | Crop rectangle, see below | No |
| enable | HB_BOOL | 0 | 1 | 0 | Whether to enable cropping | No |

#### image_rect_t —— Rectangle

The `rect` member of `crop_cfg_t`:

| Name | Type | Meaning |
| --- | --- | --- |
| x | uint32_t | Starting x coordinate |
| y | uint32_t | Starting y coordinate |
| width | uint32_t | Rectangle width |
| height | uint32_t | Rectangle height |

#### isp_ochn_attr_t —— ISP Output Channel Attributes

Used for `hbn_vnode_set_ochn_attr` (HB_ISP):

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| stream_output_mode | isp_stream_output_mode_e | 0 | 1 | 0 | Online (OTF) pass-through output switch: STREAM_OUTPUT_MODE_ENABLE (1) / STREAM_OUTPUT_MODE_DISABLE (0) | Yes |
| axi_output_mode | isp_axi_output_mode_e | 0 | 21 | 0 | Output format for writing DDR: DISABLE (0), RGB888 (1), RAW8/10/12/16/24 (2\~6), YUV444/422/420 (7\~9), IR8 (10), combined YUV and RAW output (11\~17), YUV420/422 10_8_8 and 12_8_8 (18\~21) | Yes |
| output_crop_cfg | crop_cfg_t | - | - | - | Output crop configuration, see crop_cfg_t | Yes |
| out_buf_noinvalid | uint32_t | 0 | 1 | 0 | Whether to perform cache invalid on the output buffer | No |
| out_buf_noncached | uint32_t | 0 | 1 | 0 | Whether to allocate the output buffer as non-cached memory | No |
| buf_num | uint32_t | 3 | 16 | - | Number of allocated output buffers | Yes |

### YNR

#### ynr_init_attr —— YNR Initialization Attributes

Used for attribute configuration of a YNR node (HB_YNR). YNR supports only online mode, with input directly connected to ISP and output directly connected to PYM:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| work_mode | uint32_t | 1 | 2 | - | Work mode: 1 = Manual (online connection, upstream module is sw trigger); 2 = single-path Online (hardware direct connection to upstream) | Yes |
| slot_id | uint32_t | 0 | 7 | - | YNR hardware channel id; must match ISP slot_id when directly connected to ISP | Yes |
| width | uint32_t | 32 | 2048 | - | YNR processing width | Yes |
| height | uint32_t | 32 | 2048 | - | YNR processing height | Yes |
| nr_static_switch | uint32_t | - | - | - | Noise reduction switch combination: (nr3d_en \<\< 1) \| nr2d_en | - |
| in_stride | uint32_t | - | - | - | Input stride of Y and UV | Yes |
| nr2d_en | uint32_t | 0 | 1 | - | 2D NR enable | Yes |
| nr3d_en | uint32_t | 0 | 1 | - | 3D NR enable | Yes |
| dma_output_en | uint32_t | 0 | 1 | - | DMA output enable; DMA output must be enabled when 3D NR is enabled | Yes |
| debug_en | uint32_t | 0 | 1 | - | Debug switch | No |

#### hobot_ynr_channel_input_config —— YNR Channel Input Configuration

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| ch_img_width | uint32_t | 32 | 4096 | - | YNR input width | Yes |
| ch_img_height | uint32_t | 32 | 2160 | - | YNR input height | Yes |

#### hobot_ynr_channel_output_config —— YNR Channel Output Configuration

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| ch_nr3d_pix_out_dma_byps | uint32_t | 32 | 4096 | - | 3D NR pixel output DMA bypass; recommended to configure as 0 | Yes |
| ch_nr3d_debug_en | uint32_t | 0 | 1 | - | Debug switch; recommended to configure as 0 | Yes |

### PYM

#### roi_box_t —— Single ds Layer Configuration

An element of the `ds_roi_info[]` array of `chn_ctrl_t`; describes ROI cropping and scaling output for one layer:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| start_top | uint32_t | - | - | - | Y-axis position for cropping the ROI from the original image; for the ds layer it must be ≤ region_height, for the bl layer it must be ≤ bl_base_height | Yes |
| start_left | uint32_t | - | - | - | X-axis position for cropping the ROI from the original image; subject to the same constraint as start_top | Yes |
| region_width | uint32_t | - | - | - | Width of the cropped ROI | Yes |
| region_height | uint32_t | - | - | - | Height of the cropped ROI | Yes |
| wstride_uv | uint32_t | - | - | - | Output UV layer stride | Yes |
| wstride_y | uint32_t | - | - | - | Output Y layer stride | Yes |
| vstride | uint32_t | - | - | out_height | Vertical stride; hidden parameter, not recommended to configure | Yes |
| step_v | uint32_t | - | - | (1\<\<16)\*(out_height-region_height)/out_height | Vertical scaling step; defaults to automatic calculation from ROI and output size | No |
| step_h | uint32_t | - | - | (1\<\<16)\*(out_width-region_width)/out_width | Horizontal scaling step; defaults to automatic calculation from ROI and output size | No |
| out_width | uint32_t | - | - | - | Output image width | Yes |
| out_height | uint32_t | - | - | - | Output image height | Yes |
| phase_y_v | uint32_t | - | - | 0 | Vertical scaling initial phase | No |
| phase_y_h | uint32_t | - | - | 0 | Horizontal scaling initial phase | No |

#### chn_ctrl_t —— PYM Channel Control

The `chn_ctrl` member of `pym_cfg_t`, configuring input/output formats and layer settings. There are 6 ds layers in total (MAX_DS_NUM = 6):

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| pixel_num_before_sol | uint32_t | - | - | 2 | Number of pixels before SOL | Yes |
| invalid_head_lines | uint32_t | - | - | - | Number of invalid head lines | No |
| src_in_width | uint32_t | 32 | 4096 | - | Input width, 2-aligned | Yes |
| src_in_height | uint32_t | 32 | 4096 | - | Input height, 2-aligned | Yes |
| src_in_stride_y | uint32_t | src_in_width | 4096 | - | Input Y plane stride, 16-aligned | Yes |
| src_in_stride_uv | uint32_t | src_in_width | 4096 | - | Input UV stride, 16-aligned | Yes |
| suffix_hb_val | uint32_t | 16 | 152 | 100 | Horizontal blanking (suffix) | Yes |
| prefix_hb_val | uint32_t | 0 | 2 | 2 | Horizontal blanking (prefix) | Yes |
| suffix_vb_val | uint32_t | 0 | 20 | 10 | Vertical blanking (suffix) | Yes |
| prefix_vb_val | uint32_t | 0 | 2 | 0 | Vertical blanking (prefix) | Yes |
| bl_max_layer_en | uint8_t | ds_roi_layer | - | 5 | Number of enabled bl layers; configure when selecting bl layers | Yes |
| ds_roi_en | uint8_t | - | \< (1\<\<6) | - | ds layer output enable; 6 layers in total, enabled by bit | Yes |
| ds_roi_uv_bypass | uint8_t | - | \< (1\<\<6) | - | ds layer UV plane output bypass; enabled by bit | No |
| ds_roi_sel[MAX_DS_NUM] | uint8_t | - | \< 3 | - | Layer selection: 0 = src layer, 1 = bl layer | Yes |
| ds_roi_layer[MAX_DS_NUM] | uint8_t | - | - | - | Index of the layer participating in scaling; can only be 0 when ds_roi_sel = 0 | Yes |
| ds_roi_info[MAX_DS_NUM] | roi_box_t | - | - | - | Configuration of each ds layer, see above | Yes |

#### pym_cfg_t —— PYM Node Attributes

Used for `hbn_vnode_set_attr` (vnode type `HB_PYM`):

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| hw_id | uint8_t | - | - | - | PYM hardware module id; values are 0, 1, 4 | Yes |
| pym_mode | uint8_t | 1 | 3 | - | Work mode: PYM_MANUAL_MODE (1, online connection, upstream is sw trigger), PYM_OTF_MODE (2, hardware direct connection to VIN/ISP), PYM_M2M_MODE (3, offline mode, input/output YUV420SP) | Yes |
| slot_id | uint8_t | 0 | 7 | - | PYM hardware channel id; must match ISP slot_id when directly connected to ISP | No |
| out_buf_noinvalid | uint8_t | 0 | 1 | 1 | Whether to perform invalid cache on the output buf internally | Yes |
| out_buf_noncached | uint8_t | 0 | 1 | - | Whether to enable non-cached memory allocation for the output buf | No |
| in_buf_noclean | uint8_t | 0 | 1 | 1 | Whether to perform cache clean on the input buf | Yes |
| in_buf_noncached | uint8_t | 0 | 1 | - | Whether to enable non-cached memory allocation for the input buf (generally the loopback buf) | No |
| buf_consecutive | uint8_t | 0 | 1 | - | Whether memory is contiguous | No |
| pingpong_ring | uint8_t | 0 | 1 | - | Whether to enable ping-pong buffer | No |
| output_buf_num | uint32_t | 0 | 64 | - | Number of output bufs; in offline mode, loopback bufs are allocated according to this number | Yes |
| timeout | uint32_t | - | 10000 | - | Timeout | No |
| threshold_time | uint32_t | - | - | - | Threshold time | No |
| layer_num_trans_next | int32_t | - | \< 6 | -1 | Number of layers transferred to the downstream module | Yes |
| layer_num_share_prev | int32_t | - | \< 6 | -1 | Number of layers shared with the upstream module | Yes |
| chn_ctrl | chn_ctrl_t | - | - | - | Input/output formats and layer configuration, see above | Yes |
| fb_buf_num | uint32_t | - | 16 | 2 | Number of loopback buffers | Yes |
| reserved[6] | uint32_t | - | - | - | Reserved field | No |
| magicNumber | uint32_t | - | - | - | Attribute structure check value; fixed to MAGIC_NUM | Yes |

### GDC

#### gdc_cfg_t —— GDC Node Attributes

Used for `hbn_vnode_set_attr` (vnode type `HB_GDC`). GDC supports only the offline (loopback) mode:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| input_width | uint32_t | 96 | 3840 | - | Input image width, 2-aligned | Yes |
| input_height | uint32_t | 96 | 2160 | - | Input image height, 2-aligned | Yes |
| output_width | uint32_t | 96 | 3840 | - | Output image width | Yes |
| output_height | uint32_t | 96 | 2160 | - | Output image height | Yes |
| buf_num | uint32_t | 0 | 32 | 6 | Number of normal input bufs | Yes |
| fb_buf_num | uint32_t | 0 | 32 | 2 | Number of loopback bufs | Yes |
| in_buf_noclean | uint32_t | 0 | 1 | 1 | Whether to perform cache clean on the input buf | No |
| in_buf_noncached | uint32_t | 0 | 1 | - | Whether to enable non-cached memory allocation for the input buf (generally the loopback buf) | No |
| out_buf_noinvalid | uint32_t | 0 | 1 | 1 | Whether to perform invalid cache on the output buf internally | No |
| out_buf_noncached | uint32_t | 0 | 1 | - | Whether to enable non-cached memory allocation for the output buf | No |
| gdc_pipeline | uint32_t | - | - | - | Pipeline configuration | No |

### STITCH

#### stitch_base_attr —— STITCH Basic Attributes

Basic configuration of a STITCH node:

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| mode | uint32_t | 0 | 2 | - | Work mode: 0 = external buffer loopback, 1 = internal buffer loopback, 2 = flow binding | No |
| roi_nums | uint32_t | 1 | 12 | - | Number of ROI regions | Yes |
| img_nums | uint32_t | 1 | - | - | Number of input images | Yes |
| alpha_lut | lut_attr | - | - | - | Alpha lookup table, see below | No |
| beta_lut | lut_attr | - | - | - | Beta lookup table, see below | No |
| blending | blending_attr | - | - | - | Blending attributes, see below | Yes |

#### lut_attr —— Lookup Table

Alpha / beta lookup table of STITCH; the lut buffer needs to be allocated through hbmem:

| Name | Type | Meaning | Required |
| --- | --- | --- | --- |
| share_id | int32_t | Share id of the hbmem buffer | - |
| vaddr | uint64_t | lut virtual address | No |
| offset | uint64_t | Offset | No |
| size | uint64_t | Size | No |

#### blending_attr —— Blending Attributes

| Name | Type | Min | Max | Default | Meaning | Required |
| --- | --- | --- | --- | --- | --- | --- |
| roi_index | uint32_t | - | - | - | ROI index | Yes |
| blending_mode | uint32_t | 0 | 5 | - | Blending mode: ONLINE (0), ALPHA (1), ALPHA_BETA (2), SRC (3, src copy), ALPHA_SRC (5) | Yes |
| direct | uint32_t | 0 | 3 | - | Blending direction: LT (0, top-left), RB (1, bottom-right), LB (2, bottom-left), RT (3, top-right) | Yes |
| uv_en | uint32_t | 0 | 1 | - | Whether the input image contains UV | Yes |
| src0_index | uint32_t | - | - | - | Input source index corresponding to src0 | Yes |
| src1_index | uint32_t | - | - | - | Input source index corresponding to src1 | Yes |
| margin | uint32_t | - | - | - | Blending margin; can be left unconfigured | No |
| margin_inv | uint32_t | - | - | - | Reciprocal of blending margin; can be left unconfigured | No |
| gain_src0_yuv | uint32_t | - | - | 256 | src0 gain; fixed to 256 (0:Y 1:U 2:V) | Yes |
| gain_src1_yuv | uint32_t | - | - | 256 | src1 gain; fixed to 256 (0:Y 1:U 2:V) | Yes |

#### roi_info —— ROI Region Description

An element of the `rois[]` array of `stitch_ch_attr`:

| Name | Type | Meaning | Required |
| --- | --- | --- | --- |
| roi_index | uint32_t | ROI index | Yes |
| roi_x | uint32_t | Starting x coordinate | Yes |
| roi_y | uint32_t | Starting y coordinate | Yes |
| roi_w | uint32_t | Width | Yes |
| roi_h | uint32_t | Height | Yes |

#### stitch_ch_attr —— STITCH Channel Attributes

| Name | Type | Meaning | Required |
| --- | --- | --- | --- |
| width | uint32_t | Input or output width | Yes |
| height | uint32_t | Input or output height | Yes |
| stride[MAX_STH_FRAME_PLAN] | uint32_t | Stride of each plane | Yes |
| rois[MAX_STH_ROI_NUMS] | struct roi_info | ROI region description, see above | Yes |


## Return Value Description

| Error Code | Macro Definition | Description |
|------------|------------------|-------------|
| 0      | HBN_STATUS_SUCESS                | Success |
| 1      | HBN_STATUS_INVALID_NODE          | Invalid vnode; the corresponding vnode cannot be found |
| 2      | HBN_STATUS_INVALID_NODETYPE      | Invalid vnode type; the corresponding vnode cannot be found |
| 3      | HBN_STATUS_INVALID_HWID          | Invalid hardware module id |
| 4      | HBN_STATUS_INVALID_CTXID         | Invalid context id |
| 5      | HBN_STATUS_INVALID_OCHNID        | Invalid output channel id |
| 6      | HBN_STATUS_INVALID_ICHNID        | Invalid input channel id |
| 7      | HBN_STATUS_INVALID_FORMAT        | Invalid format |
| 8      | HBN_STATUS_INVALID_NULL_PTR      | Null pointer |
| 9      | HBN_STATUS_INVALID_PARAMETER     | Invalid parameter; version check failed |
| 10     | HBN_STATUS_ILLEGAL_ATTR          | Invalid parameter |
| 11     | HBN_STATUS_INVALID_FLOW          | Invalid flow; the corresponding flow cannot be found |
| 12     | HBN_STATUS_FLOW_EXIST            | Flow already exists |
| 13     | HBN_STATUS_FLOW_UNEXIST          | Flow does not exist |
| 14     | HBN_STATUS_NODE_EXIST            | Node already exists |
| 15     | HBN_STATUS_NODE_UNEXIST          | Node does not exist |
| 16     | HBN_STATUS_NOT_CONFIG            | Reserved |
| 17     | HBN_STATUS_CHN_NOT_ENABLED       | Channel not enabled |
| 18     | HBN_STATUS_CHN_ALREADY_ENABLED   | Channel already enabled |
| 19     | HBN_STATUS_ALREADY_BINDED        | Node already bound |
| 20     | HBN_STATUS_NOT_BINDED            | Node not bound |
| 21     | HBN_STATUS_TIMEOUT               | Timeout |
| 22     | HBN_STATUS_NOT_INITIALIZED       | Not initialized |
| 23     | HBN_STATUS_NOT_SUPPORT           | Channel not supported or not activated |
| 24     | HBN_STATUS_NOT_PERM              | Operation not permitted |
| 25     | HBN_STATUS_NOMEM                 | Insufficient memory |
| 26     | HBN_STATUS_INVALID_VNODE_FD      | Invalid node file descriptor |
| 27     | HBN_STATUS_INVALID_ICHNID_FD     | Invalid input channel file descriptor |
| 28     | HBN_STATUS_INVALID_OCHNID_FD     | Invalid output channel file descriptor |
| 29     | HBN_STATUS_OPEN_OCHN_FAIL        | Failed to open output channel |
| 30     | HBN_STATUS_OPEN_ICHN_FAIL        | Failed to open input channel |
| 31     | HBN_STATUS_JSON_PARSE_FAIL       | JSON parsing failed |
| 32     | HBN_STATUS_REQ_BUF_FAIL          | Failed to request buffer |
| 33     | HBN_STATUS_QUERY_BUF_FAIL        | Failed to query buffer information |
| 34     | HBN_STATUS_SET_CONTROL_FAIL      | Failed to set module control and adjustment parameters (such as ISP effect parameters) |
| 35     | HBN_STATUS_GET_CONTROL_FAIL      | Failed to get module control and adjustment parameters (such as ISP effect parameters) |
| 36     | HBN_STATUS_NODE_START_FAIL       | Failed to start node |
| 37     | HBN_STATUS_NODE_STOP_FAIL        | Failed to stop node |
| 38     | HBN_STATUS_NODE_POLL_ERROR       | Node channel poll error |
| 39     | HBN_STATUS_NODE_POLL_TIMEOUT     | Node channel poll timeout |
| 40     | HBN_STATUS_NODE_POLL_FRAME_DROP  | Frame drop occurred during node channel poll |
| 41     | HBN_STATUS_NODE_POLL_HUP         | Node channel poll descriptor hang-up |
| 42     | HBN_STATUS_NODE_ILLEGAL_EVENT    | Illegal event during node channel poll |
| 43     | HBN_STATUS_NODE_DEQUE_ERROR      | Node channel dequeue buffer error |
| 44     | HBN_STATUS_ILLEGAL_BUF_INDEX     | Invalid buffer index |
| 45     | HBN_STATUS_NODE_QUE_ERROR        | Node channel queue buffer error |
| 46     | HBN_STATUS_FLUSH_FRAME_ERROR     | Node channel frame flush error |
| 47     | HBN_STATUS_INIT_BIND_ERROR       | Error occurred during JSON parsing and binding |
| 48     | HBN_STATUS_ADD_NODE_FAIL         | Failed to add node to flow |
| 49     | HBN_STATUS_WRONG_CONFIG_ID       | Node id not supported by the system |
| 50     | HBN_STATUS_BIND_NODE_FAIL        | Error occurred when flow binds node |
| 51     | HBN_STATUS_INVALID_VERSION       | Version mismatch between the underlying driver module and the upper-layer library |
| 52     | HBN_STATUS_GET_VERSION_ERROR     | Failed to get the version of the underlying driver module |
| 53     | HBN_STATUS_MEM_INIT_FAIL         | hbmem memory initialization failed |
| 54     | HBN_STATUS_MEM_IMPORT_FAIL       | hbmem memory import failed |
| 55     | HBN_STATUS_MEM_FREE_FAIL         | hbmem memory release failed |
| 56     | HBN_STATUS_SYSFS_OPEN_FAIL       | Failed to open system file |
| 57     | HBN_STATUS_STRUCT_SIZE_NOT_MATCH | HAL layer structure size does not match kernel layer |
| 58     | HBN_STATUS_RGN_UNEXIST           | Unable to get the corresponding rgn data |
| 59     | HBN_STATUS_RGN_INVALID_OPERATION | Invalid rgn operation |
| 60     | HBN_STATUS_RGN_OPEN_FILE_FAIL    | Failed to open file in rgn module |
| 128    | HBN_STATUS_ERR_UNKNOW            | Unknown error |
