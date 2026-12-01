---
sidebar_position: 1
title: "srpi-config 工具配置"
description: "srpi-config 系统配置工具：System/Interface/Performance/Localisation/Advanced 选项"
---

# srpi-config 工具配置

:::note
`srpi-config` 是跨平台配置工具。本平台当前版本不具备的功能，不会在本文档中提及；但菜单中仍可能看到对应选项，请忽略。
:::

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## 简介

`srpi-config` 是一个系统配置工具，要打开配置工具，请输入以下命令：

```text
sudo srpi-config
```

> sudo 是提权管理命令，必须输入，这样才以 root 权限进行配置管理；默认的 sunrise 账号不具备系统文件修改权限。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-home_s100.png" alt="简介示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


如果您使用的是桌面系统，那么您可以在菜单中找到 `RDK Configuration` 应用来进行配置。同样会打开如上图一样的配置终端。背景颜色的不同与开启终端的环境变量 `TERM` 相关。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/desktop_rdk_configuration_s100.png" alt="简介示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-home_s100.png" alt="简介示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## System Options

系统选项菜单，允许对 Wi-Fi 网络、用户密码、主机名、系统登录模式、浏览器选择等各个部分进行配置更改，以及一些系统级别的更改。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-system_s100.png" alt="System Options示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **Wireless LAN**

  设置无线网络的 `SSID` 和 `密码`。

- **Password**

  更改“默认”用户密码，默认账号为 `sunrise`（默认账号/密码见
  [网络配置](../01_network_config.md)）。

- **Hostname**

  设置当前设备在网络上的可见名称。

- **Boot / Auto login**

  选择是引导到控制台还是桌面，以及是否需要自动登录。如果选择自动登录，会使用系统默认账号 `sunrise` 的身份进行登录。

- **Browser**

  如果使用桌面系统，可以设置默认的浏览器。不配置的情况下默认使用 `firefox`，用户可以通过命令 `sudo apt install chromium` 安装 `chromium` 浏览器。

- **Update miniboot**

  如果需要进行 miniboot 相关分区的升级可在此选项中进行操作，具体升级的原理以及升级涉及的分区请参考：[miniboot 升级](../../07_Advanced_development/03_system_software/07_ota_miniboot.md)。

## Interface Options

接口选项菜单，有以下选项可启用/禁用：SSH，外设等功能。

<!-- 临时 cache-busting：OSS 对象无 Cache-Control，同名覆盖后浏览器命中旧缓存。确认看到新图后必须去掉 ?v= -->
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-intf_s100.png?v=20261201" alt="srpi-config Interface Options接口选项菜单" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **SSH**

  使用 SSH 启用/禁用对开发板的远程登录。默认情况下系统是启用 SSH 选项的。

- **VNC**

  <DocScope products="RDK S100">

  不支持 VNC，请使用 NoMachine 进行远程桌面访问。

  </DocScope>

  <DocScope products="RDK S600">

  支持 VNC（基于 x11vnc）。

  </DocScope>

- **外设配置**

  建议参考 [config.txt 配置指南](../05_config_txt/00_overview.md) 进行外设的配置。

- **Time Sync**

  配置每个网口的 PTP / gPTP 时间同步角色与协议，管理系统时钟来源与 NTP 服务。服务由 hobot-configs 包的 hobot-timesync 提供，需要 hobot-configs、hobot-io 5.3.0 及以上。详见 [PTP / gPTP 时间同步](../17_ptp_timesync.md)。


## Performance Options

性能选项，包括 CPU 运行模式和定频设置、调整 ION 内存大小等功能。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-performance_s100.png" alt="Performance Options示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **CPU frequency**

  配置 CPU 运行模式与定频。

- **ION memory**

  该菜单项预设大小对 S 系列偏小。S100 / S600 请改用 [`hb_switch_ion.sh`](../../09_Appendix/rdk-command-manual/07_hb_switch_ion.md) 调整 ION 内存大小。

> ION 内存是预留出来给 BPU 和图像、视频多媒体功能的物理内存空间，由 `ion_reserved`、`ion_carveout`、`ion_cma` 组成（S600 另有 `ion_uncache`）。运行大模型或多路编解码时可按需调整。

## Localisation Options

本地化选项，为您提供以下选项供您选择：本地语言、时区、键盘布局。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-localisation_s100.png" alt="Localisation Options示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **Locale**

  选择一个语言环境，例如配置中文环境 `zh_CN.UTF-8`，重启生效。

- **Time Zone**

  选择您当地的时区，从地区开始，例如亚洲，然后选择一个城市，例如上海。输入一个字母可将列表跳到该字母所在位置。

- **Keyboard**

  读取所有键盘类型需要很长时间才能显示。更改通常会立即生效，但可能需要重新启动。

## Advanced Options

高级选项，可以对磁盘扩展、网络代理等选项进行设置。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-advanced_s100.png" alt="Advanced Options示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **Expand Filesystem**

  此选项将扩展文件系统以填满整个储存介质（S100 默认为 eMMC），提供更多空间用于文件系统。

- **Network Proxy Settings**

  配置网络的代理设置。

## Update

将 `srpi-config` 工具更新到最新版本。

## About srpi-config

关于 `srpi-config` 的信息

选择此选项会显示以下信息：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-about_s100.png" alt="About srpi-config示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Finish 按钮

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-finish_s100.png" alt="Finish 按钮示意图" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

完成更改后单击 **Finish** 按钮。`srpi-config` 提供的系统配置，依赖重启生效的选项将会询问您是否要重新启动，如果不重新启动，配置将无法正常生效，请用户根据使用情况决定重启时机。

## 验证

- 工具可打开：`sudo srpi-config` 能进入配置菜单即正常（桌面版可从菜单打开 `RDK Configuration`）。
- 配置生效：改动后在 **Finish** 提示处选择重启，重启后对应配置生效；如 `Expand Filesystem` 后 `df -h /` 空间变大、改 `Hostname` 后 `hostname` 输出新名。

## 常见问题

### 修改后配置未生效

**原因**：部分配置依赖重启，**Finish** 后未选择重启。

**解决**：在 **Finish** 提示重启时选择重启，或手动 `reboot` 后再验证。

### 普通用户执行报权限错误

**原因**：默认 `sunrise` 账号不具备系统文件修改权限。

**解决**：用 `sudo srpi-config` 以 root 权限运行。

### 终端界面背景颜色异常

**原因**：开启终端的环境变量 `TERM` 不同导致配色差异。

**解决**：不影响功能，可按需调整终端类型，以菜单文字选项为准。
