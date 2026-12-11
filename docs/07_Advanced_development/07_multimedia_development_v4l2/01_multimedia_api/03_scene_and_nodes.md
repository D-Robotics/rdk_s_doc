---
sidebar_position: 3
title: "选择场景与定位设备节点"
description: "V4L2 模式下选择预置场景或自定义 scene_table，并确定取帧使用的设备节点"
---

import DocScope from '@site/src/components/DocScope';

# 选择场景与定位设备节点
## 概述

`vid_v4l2` 每次加载只构建由参数指定的一组链路，加载完成后链路固定。链路决定生成哪些设备节点、数据经过哪些硬件。选择场景是使用 V4L2 接口的第一步，定位节点是取帧的前提。

## 两种指定方式

| 方式 | 参数 | 适用 |
| --- | --- | --- |
| 预置场景 | `scene=N`，N 取 0~21 | 链路与预置场景一致 |
| 自定义链路 | `scene_table="{...}"` | 预置场景不满足需求 |

两者互斥。同时传入时以 `scene` 为准。命令行都不指定、且镜像未预置 `vid_table.conf` 时，只创建自动的 MIPI 到 CIM 链路，不创建采集节点。

## 使用预置场景

### 加载与切换

```bash
# 首次加载
modprobe vid_v4l2 scene=0

# 已加载时切换场景
rmmod vid_v4l2
modprobe vid_v4l2 scene=5
```

切换前确认没有进程占用 `/dev/video*`。`/etc/modprobe.d/vid_table.conf` 中的默认场景只在加载时未传 `scene` 与 `scene_table` 的情况下生效。

### 按需求选择

<DocScope versions=">=5.3.0" products="RDK S100">

| 需求 | 可用场景 |
| --- | --- |
| 取 sensor 原始数据，不经 ISP | 0、21 |
| 取 ISP 处理后的图像 | 1、4、5 |
| 需要时域降噪 | 9 |
| 多路缩放 | 2、3、19、20 |
| 畸变校正 | 6、10、11、16 |
| 离线回灌处理（M2M） | 7、10、12、13、14 |

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

| 需求 | 可用场景 |
| --- | --- |
| 取 sensor 原始数据，不经 ISP | 0、21 |
| 取 ISP 处理后的图像 | 1、4、5 |
| 需要时域降噪 | 2、3、5、9 |
| 多路缩放 | 2、3、19、20 |
| 畸变校正 | 6、10、11、16 |
| 离线回灌处理（M2M） | 7、10、12、13、14 |

</DocScope>

### 预置场景对照表

<DocScope versions=">=5.3.0" products="RDK S100">

| scene | 主要链路 | 采集节点数 |
| --- | --- | --- |
| 0 | 各 CIM 直出 DDR，不经 ISP | 6 |
| 1 | CIM 在线接入 ISP，输出 DDR | 2 |
| 2 | 2 路 CIM 到 ISP 到 PYM，各 1 个通道 | 2 |
| 3 | 2 路 CIM 到 ISP 到 PYM，各 6 个通道 | 12 |
| 4 | 2 路 CIM 进 ISP 的离线实例，输出 DDR | 2 |
| 5 | 1 路 CIM 到 ISP 到 PYM，1 个通道 | 1 |
| 6 | 1 路 CIM 到 ISP 到 GDC | 1 |
| 7 | PYM、GDC 的离线回灌通道（M2M） | 10 个采集 + 4 个 M2M |
| 8 | 2 路 CIM 到 ISP 到 PYM | 2 |
| 9 | 2 路 CIM 到 ISP 到 YNR 到 PYM | 2 |
| 10 | 2 路 CIM 到 ISP 输出 DDR，另带 PYM 与 GDC 的 M2M 离线通道 | 2 个采集 + 4 个 M2M |
| 11 | 4 路 CIM 到 ISP 到 PYM 到 GDC，PYM 走离线 | 4 |
| 12 | CIM 与 ISP 作为采集前置，另接 PYM 的 M2M 节点 | 7 个采集 + 1 个 M2M |
| 13 | GDC 独立 M2M | 1 个 M2M |
| 14 | CIM 与 ISP 作为采集前置，接 GDC 的 M2M 节点 | 2 个采集 + 1 个 M2M |
| 15 | CIM 离线送 ISP（CIM 的 DDR 输出接 ISP） | 2 |
| 16 | 1 路 CIM 到 ISP 到 GDC | 1 |
| 17 | 2 路 CIM 汇入同一个 ISP | 1 |
| 18 | 仅 ISP 输出，无上游接入 | 1 |
| 19 | 1 路 CIM 到 ISP 到 PYM，2 个通道 | 2 |
| 20 | 2 路 CIM 到 ISP 到 PYM，各 6 个通道 | 12 |
| 21 | 各 CIM 多通道直出 | 12 |

场景 21 定义了 13 条直出链接，其中 `cim1-4` 实例不存在，实际生成 12 个采集节点。

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

| scene | 主要链路 | 采集节点数 |
| --- | --- | --- |
| 0 | 各 CIM 直出 DDR，不经 ISP | 18 |
| 1 | CIM 经 DDR 接入 ISP，输出 DDR | 2 |
| 2 | 2 路 CIM 到 ISP 到 YNR 到 PYM，各 1 个通道 | 2 |
| 3 | 2 路 CIM 到 ISP 到 YNR 到 PYM，各 6 个通道 | 12 |
| 4 | 2 路 CIM 进 ISP 的离线实例，输出 DDR | 2 |
| 5 | 1 路 CIM 到 ISP 到 YNR 到 PYM，1 个通道 | 1 |
| 6 | 1 路 CIM 到 ISP 到 GDC | 1 |
| 7 | PYM、GDC 的离线回灌通道（M2M） | 10 个采集 + 4 个 M2M |
| 8 | 2 路 CIM 到 ISP 到 PYM | 2 |
| 9 | 18 路 CIM 到 ISP 到 YNR 到 PYM | 18 |
| 10 | 2 路 CIM 到 ISP 输出 DDR，另带 PYM 与 GDC 的 M2M 离线通道 | 2 个采集 + 4 个 M2M |
| 11 | 4 路 CIM 到 ISP 到 PYM 到 GDC，PYM 走离线 | 4 |
| 12 | CIM 与 ISP 作为采集前置，另接 PYM 的 M2M 节点 | 7 个采集 + 1 个 M2M |
| 13 | GDC 独立 M2M | 1 个 M2M |
| 14 | CIM 与 ISP 作为采集前置，接 GDC 的 M2M 节点 | 2 个采集 + 1 个 M2M |
| 15 | CIM 离线送 ISP（CIM 的 DDR 输出接 ISP） | 2 |
| 16 | 1 路 CIM 到 ISP 到 GDC | 1 |
| 17 | 2 路 CIM 汇入同一个 ISP | 1 |
| 18 | 仅 ISP 输出，无上游接入 | 1 |
| 19 | 1 路 CIM 到 ISP 到 PYM，2 个通道 | 2 |
| 20 | 2 路 CIM 到 ISP 到 PYM，各 6 个通道 | 12 |
| 21 | 各 CIM 多通道直出 | 12 |

场景 21 定义了 13 条直出链接，其中 `cim1-4` 实例不存在，实际生成 12 个采集节点。

</DocScope>

采集节点数不含 `-meta` 节点，实际 `/dev/video*` 数量为表中数值的两倍。链路中的实例编号由场景定义固定，以 `media-ctl -p` 输出为准。

## 定位设备节点

节点编号由系统加载顺序决定，同一块板在不同场景、不同启动顺序下的编号可能变化。定位节点一律以节点名为准。

```bash
# 列出所有节点
ls /dev/video*

# 查看单个节点的名字
cat /sys/class/video4linux/video0/name

# 按驱动分组列出采集节点
v4l2-ctl --list-devices
```

命名规则：

| 名字 | 类型 | 用途 |
| --- | --- | --- |
| `vs-videoN` | 采集节点 | `VIDIOC_DQBUF` 取帧 |
| `vs-videoN-meta` | 元数据节点 | 逐帧时间戳；读取元数据时需与采集节点同时开流 |
| `video-m2m` 对应节点 | 处理节点 | OUTPUT 队列送入、CAPTURE 队列取结果 |

`vs-videoN` 中的 N 是场景内的创建序号，与 `/dev/videoX` 的 X 无固定关系。

查询当前链路：

```bash
media-ctl -p
```

输出中每个采集节点的上游实体即为数据来源。例如：

```text
- entity 1180: vs-video0 (1 pad, 1 link)
               type Node subtype V4L flags 0
               device node name /dev/video0
	pad0: Sink
		<- "pym0-8":1 [ENABLED]
```

表示 `/dev/video0` 的数据来自 `pym0-8` 的第一个输出 pad。`scene_table` 中的 pad 号按输入、输出方向分别从 0 计数，`media-ctl` 显示的是实体内部的原始 pad 序号，两者可能相差 1 到 2。

## 自定义场景

预置场景无法满足链路需求时，用 `scene_table` 逐条描述链接。

### 语法

```text
scene_table="{src_name,src_pad,sink_name,sink_pad,1}{...}{...}"
```

- 每个 `{}` 描述一条链接，字段依次为：源实体名、源 pad、目的实体名、目的 pad、标志位（固定填 `1`）
- 字段之间用英文逗号分隔，字符串中不能有空格
- 至少一条链接的终点必须是 `video` 或 `video-m2m`；没有终点的链路不会生成采集节点
- 链路之间按数据流向排列，上游在前
- 实体名拼写错误或实体不存在时，该条链接被跳过，不报错

### 平台硬件资源

<DocScope versions=">=5.3.0" products="RDK S100">

`scene_table` 中的实体编号受硬件限制，可用实例：

| 模块 | 实例 |
| --- | --- |
| CIM | `cim0`、`cim1`（支持在线输出）、`cim4`（仅离线输出） |
| MIPI RX | 3 路：RX0、RX1、RX4 |
| ISP | `isp0`、`isp1`（最大分辨率 4096 x 2160） |
| YNR | `ynr1` |
| PYM | `pym0`、`pym1`、`pym4` |
| GDC | `gdc0` |

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

`scene_table` 中的实体编号受硬件限制，可用实例：

| 模块 | 实例 |
| --- | --- |
| CIM | `cim0` ~ `cim3`（支持在线输出）、`cim4`、`cim5`（仅离线输出） |
| MIPI RX | 6 路：RX0 ~ RX5 |
| ISP | `isp0` ~ `isp3`（最大分辨率 5696 x 3328） |
| YNR | `ynr0` ~ `ynr3` |
| PYM | `pym0` ~ `pym4` |
| GDC | `gdc0`、`gdc1` |

</DocScope>

引用不存在的实例时该条链接被跳过。写 `scene_table` 前先按上表核对实际存在的实体，再对照 `media-ctl -p` 输出确认。

### 实体名与 pad

实体名格式为 `<模块><硬件号>-<实例号>`，可用模块为 `cim`、`isp`、`ynr`、`pym`、`gdc`，终点为 `video` 或 `video-m2m`。MIPI 到 CIM 的链路由驱动自动创建，不需要写入 `scene_table`。

各模块的 pad 取值：

| 模块 | 输入 pad（sink） | 输出 pad（source） |
| --- | --- | --- |
| `cim` | 0 | 0 为在线输出，1 为 DDR 输出 |
| `isp` | 0、1 | 0；在线实例另有 1 |
| `ynr` | 0、1 | 0；在线实例另有 1 |
| `pym` | 0 | 0~5，对应 6 个输出通道 |
| `gdc` | 0 | 0 |
| `video`、`video-m2m` | 0 | — |

实例号范围以板上实际存在的实体为准，可先用 `media-ctl -p | grep entity` 查看。

### 示例

<DocScope versions=">=5.3.0" products="RDK S100">

CIM 直出取帧：

```bash
modprobe vid_v4l2 scene_table="{cim0-0,1,video,0,1}"
```

CIM 直出后接 GDC 校正（`cim4`、`gdc0` 为 S100 实体）：

```bash
modprobe vid_v4l2 scene_table="{cim4-1,1,gdc0-0,0,1}{gdc0-0,0,video,0,1}"
```

CIM 送 GDC、再送 PYM 缩放：

```bash
modprobe vid_v4l2 scene_table="{cim0-0,0,gdc0-0,0,1}{gdc0-0,0,pym0-8,0,1}{pym0-8,0,video,0,1}"
```

</DocScope>

<DocScope versions=">=5.3.0" products="RDK S600">

CIM 直出取帧（`cim4` 为 S600 的离线输出 CIM）：

```bash
modprobe vid_v4l2 scene_table="{cim4-0,1,video,0,1}"
```

CIM 直出后接 GDC 校正（S600 有 `gdc0`、`gdc1` 两颗 GDC）：

```bash
modprobe vid_v4l2 scene_table="{cim4-0,1,gdc0-0,0,1}{gdc0-0,0,video,0,1}"
```

CIM 送 GDC、再送 PYM 缩放：

```bash
modprobe vid_v4l2 scene_table="{cim0-0,0,gdc0-0,0,1}{gdc0-0,0,pym0-8,0,1}{pym0-8,0,video,0,1}"
```

</DocScope>

### 验证

```bash
# 查看驱动的解析结果与建链过程
dmesg | grep -E "scene_table|link :"

# 确认链路已建立
media-ctl -p | grep -cE "^[[:space:]]+-> .*\[ENABLED\]"
```

`dmesg` 中 `scene_table: num_link N` 给出解析出的链接条数。`link :` 在查找实体之前打印，实体不存在时同样会打印，不能用来判断建链是否成功。将 `N` 与 `media-ctl -p` 中的 `[ENABLED]` 条数对比，条数减少说明有实体名写错或实例不存在。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 加载成功，`/dev/video*` 无新增节点 | `scene_table` 中没有以 `video` 或 `video-m2m` 结尾的链接，或实体名全部写错 | 检查参数中是否存在终点节点，对照 `media-ctl -p` 的实体名 |
| 加载失败，`dmesg` 报场景解析错误 | 字段数不是 5 个，或使用了中文逗号、空格 | 每条链接按 `名字,数字,名字,数字,1` 书写 |
| 解析条数与实际链路数不一致 | 实体名拼写错误或该实例不存在 | 用 `media-ctl -p` 核对输出中的实体名与实例号 |
| 预置场景加载后节点数与预期不符 | 参考了另一平台的场景数据 | 对照本文场景表，用 `--list-devices` 确认实际节点 |
| 更换场景参数后节点未变化 | 只卸载未重新加载，或参数拼写错误 | `rmmod vid_v4l2` 后带新参数 `modprobe`，用 `dmesg` 确认场景已解析 |
