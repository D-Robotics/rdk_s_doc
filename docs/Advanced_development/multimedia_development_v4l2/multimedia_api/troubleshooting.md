---
sidebar_position: 7
title: "排障"
description: "V4L2 模式的故障定位：驱动、节点、链路、数据四层检查，现象速查与 dmesg 关键字"
---

# 排障
## 概述

本章按「驱动 → 节点 → 链路 → 数据」四层组织故障定位方法，并汇总常见现象、dmesg 关键字与提单所需信息。各操作篇末尾的常见问题表针对该篇的具体错误，本章提供跨环节的定位入口。

## 定位思路

按「驱动 → 节点 → 链路 → 数据」四层检查，当前层正常再查下一层；某一层异常时，优先解决该层问题再继续。

| 层 | 检查命令 | 正常判据 | 异常去向 |
| --- | --- | --- | --- |
| 驱动 | `lsmod \| grep -E "vid_v4l2\|v4l2_cim"` | V4L2 七个模块都在，HBN 模块不在 | 回到 [切换到 V4L2 模式](./mode_switch.md) 按顺序重载 |
| 节点 | `ls /dev/video*`、`v4l2-ctl --list-devices` | 出现 `vs-video*` 节点 | 场景未生效或实体缺失，见 [选择场景与定位设备节点](./scene_and_nodes.md) |
| 链路 | `media-ctl -p` | 采集节点有 `[ENABLED]` 链路，计数大于 0 | 场景参数或实体名有误，重新加载 `vid_v4l2` |
| 数据 | `v4l2-ctl -d /dev/videoN --get-fmt-video` 后抓帧 | 格式与 sensor 输出一致，能取到帧 | 见下方现象速查 |

切换 HBN 与 V4L2 是全有或全无的操作：出现半残状态（部分模块属于 HBN、部分属于 V4L2）时，重启开发板后按 [切换到 V4L2 模式](./mode_switch.md) 的顺序重新操作。

## 现象速查

| 现象 | 定位 | 处理 |
| --- | --- | --- |
| 加载后没有 `/dev/video*` | 驱动层 | 前端模块未加载或顺序不对；`vid_v4l2` 必须最后加载 |
| 节点在，链路计数为 0 | 链路层 | 未指定 `scene`/`scene_table`，或实体名写错 |
| `--get-fmt-video` 报 `Invalid argument` | 数据层 | 未接模组或 sensor 驱动未加载，格式未建立 |
| `STREAMON` 返回 `Remote I/O error` | 链路层 | sensor 起流失败：`dmesg` 看该 sensor 的 `s_stream` 日志与 serdes 读寄存器错误（如 `max96717f_read_reg: error`、`serdes wiring failed`），核对模组供电与 GMSL 链路 |
| `DQBUF` 一直阻塞 | 链路层 | 上游无帧：核对 sensor 供电、MIPI 链路、`isp_service` 是否运行；I2C 与 MIPI 层面的排查见 [Camera Sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq) |
| 图像全黑或全绿 | 数据层 | 曝光未收敛（增大 `--stream-skip`）、镜头遮挡、sensor 初始化失败 |
| 图像错位、撕裂或边缘彩色条纹 | 数据层 | 解码行宽与上报的 `Bytes per Line` 不一致 |
| 颜色异常（偏绿、偏紫） | 数据层 | 曝光或白平衡未收敛；RAW 节点直读未做去马赛克 |
| 帧率低于预期 | 数据层 | `isp_service` 未运行（RAW sensor）、多路超出带宽、下游处理阻塞未及时归还缓冲 |
| 多路画面时间不同步 | 数据层 | 用 `v4l2_buffer.timestamp` 或元数据时间戳对齐，不使用应用侧收帧时刻 |
| GDC 校正结果错位 | 数据层 | 输入输出 stride 与链路不符，见 [使用 GDC 畸变校正](./gdc.md) |
| `rmmod` 卡住不返回 | 驱动层 | 解串器卸载阻塞（`max96712` 实测出现过）：重启开发板后重做 |
| 卸载 `vid_v4l2` 时系统重启 | 驱动层 | 有采集实例未关闭；先停所有采集程序再卸载 |

## dmesg 关键字

```bash
dmesg | grep -iE "vid_v4l2|vs-video|scene_table|link :|mipi|cim|isp|sensor"
```

| 关键字 | 含义 |
| --- | --- |
| `total scene_table:...` | 加载时实际传入的场景字符串 |
| `scene_table: num_link N` | 解析出的链接条数，与 `media-ctl -p` 的 `[ENABLED]` 计数对比 |
| `link :` | 每条链接的建链记录；在实体查找之前打印，实体缺失时也会打印 |
| `close sensor failed` 持续出现 | sensor 关闭失败，常见于加载的 sensor 驱动与实际接入的模组不匹配；进一步排查见 [Camera Sensor FAQ](/Advanced_development/multimedia_development/multimedia_api/sensor_bringup/bringup/camera_faq) |
| `camera_init_result ... invalid wake` | sensor 未被唤醒，核对模组供电与 I2C 链路 |
| `init_fmt ...` | 每次 `S_FMT` 后驱动的格式决策（宽高、行宽、缓冲区大小） |
| `calb_load ... timeout` | ISP 标定加载超时；无标定运行会导致颜色异常 |
| `hs reception check error` | MIPI 高速接收校验错误，核对 lane 速率与 sensor 输出配置 |

日志等级不足以输出细节时，先复现一次问题再看 `dmesg` 尾部：

```bash
dmesg | tail -50
```

## 提单前收集的信息

反馈问题时附带以下信息，可显著缩短定位时间：

```bash
uname -r                                  # 内核与镜像版本
cat /etc/os-release 2>/dev/null | head -3
lsmod | grep -E "v4l2|hobot"              # 当前模块状态
cat /sys/module/vid_v4l2/parameters/scene
cat /etc/modprobe.d/vid_table.conf 2>/dev/null
dmesg > /tmp/dmesg.log
media-ctl -p > /tmp/media.txt
v4l2-ctl -d /dev/videoN --get-fmt-video   # 出问题的节点
```

连同使用的 `scene` 或 `scene_table` 字符串、复现命令与预期现象一并提交。

## 模块状态与日志

### sysfs 状态节点

处理类模块在各自平台设备目录下提供状态节点，按名字检索：

```bash
find /sys/devices/platform -name regdump -o -name loading -o -name hw_timeout 2>/dev/null
```

| 模块 | 节点 | 内容 |
| --- | --- | --- |
| YNR | `hw_timeout`、`regdump`、`ynr_hblank`、`ynr_vblank` | 超时计数、寄存器快照、消隐配置 |
| PYM | `regdump`、`pym_capability` | 寄存器快照、能力 |
| GDC | `loading`、`regdump` | 硬件占用率、寄存器快照 |
| ISP | `loading`、`v3a`、`isp_hblank` | 硬件占用率、3A 固件版本、消隐配置 |

`loading` 为百分比占用率，可直接读出。

### V4L2 模式下不可用的调试面

- HBN 的 `cim_stat` 系列节点在 V4L2 模式下不存在，CIM 状态改看 `dmesg` 中的 CIM 配置行与 `media-ctl -p` 拓扑
- `/sys/class/vin/mipi_host*` 的 `status`、`param` 节点由独立调试模块 `hobot_mipidbg` 提供，该模块依赖 HBN 的 `hobot_mipicsi`；在 V4L2 模式下加载它会把 HBN 前端带回并破坏当前栈。V4L2 模式下不要加载 `hobot_mipidbg`，MIPI 问题用 `dmesg` 与 `media-ctl -p` 排查

### 打开驱动详细日志

内核启用了动态调试，按源码文件打开：

```bash
echo 'file video_com.c +p' > /proc/dynamic_debug/control     # 格式协商过程
echo 'file v4l2_mipi_csi.c +p' > /proc/dynamic_debug/control # MIPI 配置
dmesg | tail -30
```

不需要时用 `-p` 关闭。各模块的可调参数列在 `/sys/module/<模块名>/parameters/` 下，直接读取可确认当前取值。
