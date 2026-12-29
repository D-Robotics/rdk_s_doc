---
sidebar_position: 2
title: "切换到 V4L2 模式"
description: "从 HBN 模式切换到 V4L2 模式的完整操作：停止占用程序、卸载与加载驱动、设置 buffer 分配方式、启动 isp_service 与就绪检查"
---

import DocScope from '@site/src/components/DocScope';

# 切换到 V4L2 模式
## 概述

系统默认运行在 HBN 模式。切换到 V4L2 模式分五步：停掉占用相机的程序、卸载 HBN 驱动、按顺序加载 V4L2 驱动、启动 `isp_service`、确认链路就绪。两套驱动互斥，同一时间只能有一套接管相机硬件。

:::warning 切换会中断相机
切换过程中相机链路会重启，正在运行的采集、推流程序会失败。先停掉这些程序再开始。
:::

## 开始之前

### 确认镜像包含 V4L2 驱动

```bash
ls /lib/modules/$(uname -r)/hobot-drivers/camsys/*/*.ko | grep -E "vid_v4l2|v4l2_cim|v4l_mipicsi|hobot_isp_v4l2|pym_v4l_drv|gdc_v4l_drv|hobot_ynr_v4l2"
```

`vid_v4l2`、`v4l2_cim`、`v4l_mipicsi`、`hobot_isp_v4l2`、`pym_v4l_drv`、`gdc_v4l_drv`、`hobot_ynr_v4l2` 七个模块都应能找到，缺失说明当前镜像不支持 V4L2。

### 确认当前驱动模式

```bash
lsmod | grep -E "^hobot_(isp|cim|mipicsi)"
```

有输出说明当前是 HBN 模式；如果已有 `vid_v4l2`，说明已经是 V4L2 模式，跳过卸载 HBN 的步骤，直接重新加载 `vid_v4l2` 换场景即可。

## 步骤 1：停止占用相机的程序

```bash
pgrep -a isp_service
fuser -v /dev/video* 2>&1
```

停掉正在运行的采集、推流程序与 `isp_service`。有进程占用设备时，后续 `rmmod` 会因模块在使用中而失败。

## 步骤 2：卸载 HBN 驱动

```bash
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipidbg \
         hobot_mipicsi hobot_pym_jplus hobot_gdc hobot_ynr \
         hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    rmmod $m 2>/dev/null
done
```

顺序不要调整。

判据：

```bash
lsmod | grep -E "^hobot_(isp|cim|mipicsi|pym_jplus|gdc|ynr|vin_vnode|vin_vcon|stitch)"
```

无输出即卸载完成。`hobot_camsys_adapter`、`hobot_camsys` 等公共模块仍保留，属正常。

## 步骤 3：选择缓冲区分配方式（可选）

默认使用 `ion`。只有需要 `userptr` 时才改为 `dma`：`dma` 下导出的 dmabuf 不能被 JPU 等依赖 ION 导入的模块使用，编码链路会失败。两种分配方式的差别与选型见 [缓冲区管理与零拷贝](./buffer.md)。

```bash
# 必须在加载 vid_v4l2 之前设置，否则报 -EBUSY
echo dma > /sys/module/hobot_camsys_adapter/parameters/mops
cat /sys/module/hobot_camsys_adapter/parameters/mops
```

保持默认的 `ion` 时跳过本步骤。

## 步骤 4：加载 V4L2 驱动

加载顺序固定：sensor 与 serdes 先，V4L2 前端其次，`vid_v4l2` 最后。`vid_v4l2` 提前加载会导致设备节点不生成。

### GMSL 相机

<DocScope versions=">=5.3.0" products="RDK S100">

```bash
modprobe hobot_sensor
modprobe hobot_deserial
modprobe max96712
modprobe max9295a
modprobe ar0820          # 换成实际模组：ar0820 / d457 / g300
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

使用 KANKAN 相机模组（sc233hgs、isx031、og05d1s）时，解串器与串行器对应 `max96712`、`max96717f`（sc233hgs、isx031）与 `max9295d`（og05d1s），sensor 驱动为 `sc233hgs`、`isx031`、`og05d1s`，加载顺序同上；示例目录的 `script/switch_hbn_to_v4l2.sh` 与 `script/install_sensor_sc233hgs_isx031_og05d1s.sh` 封装了步骤 2 与本步，`script/scene_preset.sh` 封装了场景加载，见 [示例代码介绍](../multimedia_sample/overview.md#板端配置脚本)。

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

```bash
modprobe hobot_sensor
modprobe hobot_deserial
modprobe max96712
modprobe max9295a
modprobe ar0820          # 换成实际模组：ar0820 / d457 / og05d1s；og05d1s 配套 max9295d
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

### MIPI 直连相机

<DocScope versions=">=5.3.0" products="RDK S100">

```bash
modprobe hobot_sensor
modprobe imx219
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

```bash
modprobe hobot_sensor
modprobe imx219
modprobe v4l2_cim
modprobe v4l_mipicsi
modprobe hobot_isp_v4l2
modprobe hobot_ynr_v4l2
modprobe gdc_v4l_drv
modprobe pym_v4l_drv
modprobe vid_v4l2 scene=0
```

</DocScope>

`scene` 决定创建哪些设备节点，取值为 0~21。命令行不指定 `scene` 与 `scene_table`、且镜像未预置 `vid_table.conf` 时，不创建采集节点。场景的选择与自定义方法见 [选择场景与定位设备节点](./scene_and_nodes.md)。

:::note 检查默认场景配置
部分镜像在 `/etc/modprobe.d/vid_table.conf` 里预置了 `scene_table`，加载 `vid_v4l2` 时会自动带上。先确认该文件是否存在：

```bash
cat /etc/modprobe.d/vid_table.conf 2>/dev/null
```

命令行传入 `scene=N` 时以内置场景为准，不受该文件影响。
:::

判据：

```bash
lsmod | grep vid_v4l2
ls /dev/video*
```

## 步骤 5：启动 isp_service（RAW sensor 需要）

RAW sensor 经 ISP 出图，依赖 `isp_service` 提供自动曝光与白平衡。

```bash
which isp_service
nohup isp_service > /var/log/isp_service.log 2>&1 &
pgrep -a isp_service
```

YUV sensor（如 ar0820）走 ISP bypass，不需要启动 `isp_service`。

## 步骤 6：确认链路就绪

1. 设备节点

```bash
v4l2-ctl --list-devices
```

应列出 `vs-video` 及其下节点。节点数由场景决定，每个采集节点带一个 `-meta` 元数据节点，节点总数约为采集路数的两倍。

<DocScope versions=">=5.3.0" products="RDK S100">

例如 `scene=0` 生成 12 个节点（6 路采集）。

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

例如 `scene=0` 生成 36 个节点（18 路采集），默认 `scene_table` 生成 4 个节点（2 路采集）。

</DocScope>

2. 节点身份

```bash
cat /sys/class/video4linux/video0/name
```

节点编号随场景和系统内其它视频设备变化，用途以 `name` 为准。

3. 链路

```bash
media-ctl -p | grep -cE "^[[:space:]]+-> .*\[ENABLED\]"
media-ctl -p | grep -A5 "entity.*vs-video0"
```

计数大于 0 且采集节点下有指向它的链路，即为建链成功。计数为 0 说明场景没有生效，检查 `scene` 或 `scene_table` 是否正确传入。未接入当前场景的模块（如没有用到的 YNR）显示 `0 link` 属正常。

4. 格式（接上模组后）

```bash
v4l2-ctl -d /dev/video0 --list-formats
v4l2-ctl -d /dev/video0 --get-fmt-video
```

接口的格式由上游 sensor 决定。没有接模组或没有加载对应 sensor 驱动时，`--list-formats` 可能枚举为空，`--get-fmt-video` 报 `VIDIOC_G_FMT: failed: Invalid argument`，此时以节点生成与链路计数为准。接上模组后，输出的宽高应与 sensor 实际输出一致。

## 更换场景

不需要重启，重新加载 `vid_v4l2` 即可：

```bash
rmmod vid_v4l2
modprobe vid_v4l2 scene=5          # 或 scene_table="{...}"
```

前提是没有进程占用 `/dev/video*`。不带参数执行 `modprobe vid_v4l2` 时，会应用 `/etc/modprobe.d/vid_table.conf` 中的默认场景。示例目录的 `script/switch_scene.sh -s <编号> | -t <链路表>` 封装了上述卸载与加载，并在 `isp_service` 未运行时启动它，见 [示例代码介绍](../multimedia_sample/overview.md#板端配置脚本)。

## 切回 HBN 模式

<DocScope versions=">=5.3.0" products="RDK S100">

```bash
for m in vid_v4l2 v4l2_cim v4l_mipicsi hobot_ynr_v4l2 gdc_v4l_drv \
         pym_v4l_drv hobot_isp_v4l2 v4l2-mem2mem videobuf2-dma-contig \
         isx031 sc233hgs og05d1s ar0820 d457 g300 imx219 \
         max96717f max9295d max9295a max96712; do
    rmmod $m 2>/dev/null
done
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipicsi \
         hobot_pym_jplus hobot_gdc hobot_ynr hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    modprobe $m 2>/dev/null
done
echo ion > /sys/module/hobot_camsys_adapter/parameters/mops
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

```bash
for m in vid_v4l2 v4l2_cim v4l_mipicsi hobot_ynr_v4l2 gdc_v4l_drv \
         pym_v4l_drv hobot_isp_v4l2 v4l2-mem2mem videobuf2-dma-contig \
         ar0820 d457 g300 imx219 og05d1s s36 sdt2bco1 \
         max9295a max9295d max96712; do
    rmmod $m 2>/dev/null
done
for m in hobot_sensor hobot_deserial hobot_isp hobot_cim hobot_mipicsi \
         hobot_pym_jplus hobot_gdc hobot_ynr hobot_vin_vcon hobot_vin_vnode hobot_stitch; do
    modprobe $m 2>/dev/null
done
echo ion > /sys/module/hobot_camsys_adapter/parameters/mops
```

</DocScope>

列表中未加载的模块、以及仍被公共模块引用的模块（如 `videobuf2-dma-contig`），卸载时会跳过，不影响后续步骤。

切回后用 sample_vin 的 `get_vin_data` 验证出图。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `modprobe vid_v4l2` 成功，但没有 `/dev/video*` | 前端模块未加载或加载顺序不对 | 按步骤 4 的顺序重载，`vid_v4l2` 必须最后 |
| 设置 `mops` 报 `-EBUSY` | `vid_v4l2` 已加载 | 先 `rmmod vid_v4l2`，改完再加载 |
| `rmmod` 报模块在使用中 | 有进程占用设备 | `fuser -v /dev/video*` 找到进程并停止 |
| 卸载 `vid_v4l2` 时系统重启 | 有采集实例未关闭 | 停掉所有采集程序后再卸载；重启后按顺序重新操作 |
| 设备节点存在，但 `media-ctl -p` 中 `[ENABLED]` 链路为 0 | 未传 `scene` 或 `scene_table`，或场景名写错 | 按步骤 4 重新加载 `vid_v4l2` 并指定场景 |
| `--get-fmt-video` 报 `Invalid argument`、`--list-formats` 为空 | 未接模组或未加载对应 sensor 驱动，格式未建立 | 加载对应 sensor 驱动并确认硬件连接 |
| `rmmod max96712` 长时间无返回 | 解串器驱动卸载时阻塞 | 重启开发板，重启后按顺序重新操作 |
| `isp_service` 启动失败 | sensor 库或 AE 库不匹配 | 检查 `/var/log/isp_service.log` |
