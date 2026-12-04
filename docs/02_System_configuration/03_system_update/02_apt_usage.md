---
title: "软件包管理 apt"
sidebar_position: 2
description: "RDK OS 上 apt 软件包查询、安装、升级、卸载"
---

# 软件包管理 apt

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

RDK OS 基于 Ubuntu，用 `apt` 管理软件包。系统已配置 D-Robotics 官方 apt 源（提供 RDK 专属包如 `hobot-dnn`、`hobot-camera`）、Ubuntu 官方源和 ROS2 源。用户可用 `apt` 安装常用工具，也可基于 `apt` 与配置层做产品化集成。

## 软件包源

RDK OS 预置了三类软件源：D-Robotics 专属源、Ubuntu 源和 ROS2 源：

<DocScope products="RDK S600">

```text
http://archive.d-robotics.cc/ubuntu-rdk-s600-beta noble main
http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports noble main universe multiverse
http://mirrors4.tuna.tsinghua.edu.cn/ros2/ubuntu noble main
```

</DocScope>

<DocScope products="RDK S100">

```text
http://archive.d-robotics.cc/ubuntu-rdk-s100-beta jammy main
http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports jammy main universe multiverse
http://mirrors4.tuna.tsinghua.edu.cn/ros2/ubuntu jammy main
```

</DocScope>

- **D-Robotics 专属源**（`archive.d-robotics.cc/ubuntu-rdk-s600-beta` / `ubuntu-rdk-s100-beta`）：提供 RDK 专属包（`hobot-*` 系列）和 tros.b 机器人中间件（`tros-*` 系列，不随镜像预装）。
- **Ubuntu 源**（`mirrors.tuna.tsinghua.edu.cn/ubuntu-ports`，清华镜像）：提供通用 Ubuntu 包。
- **ROS2 源**（`mirrors4.tuna.tsinghua.edu.cn/ros2/ubuntu`）：提供 ROS2 软件包（`ros-*`），是 tros.b 的运行依赖，不随镜像预装，需要时通过 `apt install` 下载安装。

## 常用命令

### 查询

```bash
# 列出已安装包
apt list --installed

# 搜索包
apt search <关键词>

# 查看包详情
apt show <包名>
```

### 安装/卸载

```bash
# 安装（以 htop 为例）
sudo apt install htop

# 卸载
sudo apt remove htop          # 保留配置
sudo apt purge htop           # 连配置一起删
```

### 升级

:::warning
`apt upgrade` / `full-upgrade` 可能升级 `hobot-*` 系统包，跨大版本升级有兼容风险。生产环境升级前先在测试板验证。主版本升级（如 RDK OS 大版本变更）须重新烧录镜像，见 [系统升级方式](./01_upgrade_methods.md)。
:::

定期更新系统可及时获得 bug 修复、安全补丁与新功能。但直接执行 `apt upgrade` 会连同 RDK 专属包（`hobot-*` / `tros-*`）一起升级，跨版本有兼容风险。**升级前强烈建议先备份**，再按下面方式只更新 Ubuntu 包、不动 RDK 专属包：

```bash
# 1. 备份当前已装包清单，便于回滚
dpkg --get-selections > ~/dpkg-selections-backup.txt

# 2. 锁定 RDK 专属包（hobot-* / tros-*），避免被误升级
sudo apt-mark hold $(apt list --installed 2>/dev/null | grep -E '^(hobot-|tros-)' | cut -d/ -f1)

# 3. 刷新索引并升级其余系统包
sudo apt update
sudo apt upgrade
```

RDK 专属包用 `sudo update_rdkos` 单独升级（只升 `hobot-*` / `tros-*`，不动 Ubuntu 包），不要混在 `apt upgrade` 里。

## RDK 专属包

RDK 板端预装一批 `hobot-*` 包（`dpkg -l | grep hobot` 节选）：

```text
ii  hobot-audio-config   5.0.0       arm64   Configuration files of audio hat
ii  hobot-camera         5.1.0       arm64   Camera Sensor Support Package
ii  hobot-configs         5.1.0       arm64   Hobot custom system configuration
ii  hobot-dnn             5.1.0       arm64   UCP sdk build
ii  hobot-ethercat       5.1.0       arm64   Ethercat IgH Package
```

这些是 BPU 运行时、相机、音频等系统级包，**勿随意卸载**，否则影响板端能力。

<DocScope products="RDK S100, RDK S600" versions=">= 5.3.0">

## 源码包下载与重编译

5.3.0 起，D-Robotics 源为 `hobot-camera` 和 `hobot-spdev` 提供源码包（`.dsc` 与 `.tar.xz`），可在板端下载源码、重新编译并打包成 deb。其余 `hobot-*` 包暂不提供源码包，用下面命令可以确认某个包是否提供：

```bash
apt-cache showsrc <包名>
```

镜像预置的 `sunrise.list` 已带 `deb-src` 行，地址与二进制源相同，可用下面命令确认：

```bash
grep deb-src /etc/apt/sources.list.d/sunrise.list
```

以 `hobot-spdev` 为例：

```bash
# 1. 下载并解包源码，在当前目录生成 hobot-spdev-<版本>/
apt-get source hobot-spdev

# 2. 安装编译依赖：镜像已带 gcc、cmake 与所需库，只缺打包工具 debhelper
sudo apt-get install -y debhelper

# 3. 进入源码目录，编译并打包（只打二进制包，不做签名）
cd hobot-spdev-<版本>
dpkg-buildpackage -b -us -uc

# 4. 安装新包
sudo dpkg -i ../hobot-spdev_<版本>_arm64.deb
```

解包目录名由 `debian/changelog` 的版本决定，以 `apt-get source` 的输出为准。

系统若不是预装桌面镜像，可能还缺其它 `Build-Depends`，用 `sudo apt-get build-dep hobot-spdev` 一次补齐。

编译只针对包内源码：`hobot-spdev` 会编译自带的 `nanovg` 静态库，以及 `libhbspdev`、`libsrcampy`、`libspcdev` 三个库，包内不含预编译的库。其余依赖动态链接系统已安装的版本，包括 `hobot-multimedia` 的 `libcam` 与 `libvpf`、`hobot-dnn`、ffmpeg 的 `libav*`、`EGL` 与 `GLES`、`python3.12`，编译时不会连带重新编译这些库。

自行编译并安装的包只作用于本机，不影响官方源提供的版本。

`hobot-camera` 流程相同，替换包名即可。S100 6 核板端编译并打包 `hobot-spdev` 约需 1 分钟，S600 的耗时依核数与负载而定。

### 验证

```bash
# 包已安装
dpkg -l hobot-spdev

# Python 接口可导入（postinst 会把 hobot_vio wheel 装进 Python 环境）
python3 -c "import hobot_vio; print(hobot_vio.__file__)"

# 动态库依赖无缺失
ldd /usr/lib/libhbspdev.so | grep -c "not found"
```

板端自建包的 `Depends` 由 `dpkg-shlibdeps` 按板端实际动态库生成，条目可能多于官方包，两者可以替换安装，版本号以 `dpkg -l` 显示为准。

</DocScope>

## 磁盘占用

`apt` 安装的包占用 rootfs 空间。查看与清理：

```bash
# 查看磁盘占用
df -h /

# 清理 apt 缓存
sudo apt clean               # 清 /var/cache/apt/archives
sudo apt autoremove          # 删无用依赖
```

rootfs 扩容见 [存储与磁盘管理](../12_storage.md)。

## 验证

- 源生效：`apt policy` 输出含 `archive.d-robotics.cc`（D-Robotics 专属包源）、Ubuntu 源和 ROS2 源。
- 安装成功：`apt list --installed | grep <包名>` 能查到已装包，或 `apt show <包名>` 显示详情。
- 升级结果：`apt list --upgradable` 查看待升级包；升级后 `df -h /` 查看 rootfs 占用变化。

## 常见问题

### 升级后系统功能异常

**原因**：跨大版本用 `apt upgrade` 升级不被支持，会引入兼容性问题。

**解决**：重新烧录正确版本的镜像；同大版本内升级前先确认待升包，生产环境先在测试板验证。

### 误删 hobot-* 系统包导致能力缺失

**原因**：`hobot-*` 是 BPU 运行时、相机、音频等系统级包，卸载后对应板端能力失效。

**解决**：勿随意卸载；已误删时用 `sudo apt install <包名>` 重新安装并重启对应服务。

### apt 缓存占满磁盘

**原因**：`/var/cache/apt/archives` 下载缓存与无用依赖未清理。

**解决**：`sudo apt clean` 清缓存、`sudo apt autoremove` 删无用依赖；rootfs 仍不足见 [存储与磁盘管理](../12_storage.md)。
