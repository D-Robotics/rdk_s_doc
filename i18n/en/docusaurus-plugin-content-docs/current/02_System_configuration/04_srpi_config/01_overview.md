---
sidebar_position: 1
title: "srpi-config Tool Configuration"
description: "srpi-config system configuration tool: System/Interface/Performance/Localisation/Advanced options"
---

# srpi-config Tool Configuration

:::note
`srpi-config` is a cross-platform configuration tool. Features not available in the current version of this platform are not mentioned in this document; however, the corresponding options may still appear in the menu, please ignore them.
:::

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Introduction

`srpi-config` is a system configuration tool. To open the configuration tool, type the following command:

```text
sudo srpi-config
```

> sudo is a privilege escalation command and must be entered here, so that configuration management can be performed with root permissions. The default sunrise account does not have permission to modify system files.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-home_s100.png" alt="Introduction illustration" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


If you are using a desktop system, you can find the `RDK Configuration` application in the menu to perform configuration. This will also open the same configuration terminal as shown in the image above. The difference in background color is related to the environment variable `TERM` of the environment in which the terminal is opened.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/desktop_rdk_configuration_s100.png" alt="Introduction illustration" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-home_s100.png" alt="Introduction illustration" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## System Options

The System Options menu allows configuration changes to Wi-Fi network, user password, hostname, system login mode, browser selection and other parts, as well as some system-level changes.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-system_s100.png" alt="System Options illustration" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **Wireless LAN**

  Set the `SSID` and `密码` of the wireless network.

- **Password**

  Change the password of the "default" user. The default account is `sunrise` (for the default account/password, see
  [Network Configuration](../01_network_config.md)).

- **Hostname**

  Set the visible name of the current device on the network.

- **Boot / Auto login**

  Choose whether to boot to the console or the desktop, and whether to log in automatically. If automatic login is selected, it logs in with the identity of the system default account `sunrise`.

- **Browser**

  If you are using a desktop system, you can set the default browser. Without configuration, `firefox` is used by default. Users can install the `chromium` browser with the command `sudo apt install chromium`.

- **Update miniboot**

  If you need to upgrade miniboot-related partitions, you can do it in this option. For the upgrade principle and the partitions involved in the upgrade, refer to: [miniboot Upgrade](../../07_Advanced_development/03_system_software/07_ota_miniboot.md).

## Interface Options

The Interface Options menu. The following options can be enabled/disabled: SSH, peripherals and other functions.

<!-- 临时 cache-busting：OSS 对象无 Cache-Control，同名覆盖后浏览器命中旧缓存。确认看到新图后必须去掉 ?v= -->
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-intf_s100.png?v=20261201" alt="srpi-config Interface Options menu" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **SSH**

  Enable/disable remote login to the development board via SSH. By default the system has the SSH option enabled.

- **VNC**

  <DocScope products="RDK S100">

  VNC is not supported; please use NoMachine for remote desktop access.

  </DocScope>

  <DocScope products="RDK S600">

  VNC is supported (based on x11vnc).

  </DocScope>

- **Peripheral Configuration**

  It is recommended to refer to [config.txt Configuration Guide](../05_config_txt/00_overview.md) for peripheral configuration.

- **Time Sync**

  Configure the PTP / gPTP time synchronization role and protocol for each network port, and manage the system clock source and NTP service. The service is provided by hobot-timesync in the hobot-configs package and requires hobot-configs and hobot-io 5.3.0 or later. See [PTP / gPTP Time Synchronization](../17_ptp_timesync.md) for details.


## Performance Options

Performance options, including CPU running mode and fixed-frequency settings, ION memory size adjustment and other functions.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-performance_s100.png" alt="Performance Options illustration" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **CPU frequency**

  Configure the CPU running mode and fixed frequency.

- **ION memory**

  The preset size of this menu item is relatively small for the S series. For S100 / S600, use [`hb_switch_ion.sh`](../../09_Appendix/rdk-command-manual/07_hb_switch_ion.md) to adjust the ION memory size instead.

> ION memory is physical memory space reserved for the BPU and image/video multimedia functions. It consists of `ion_reserved`, `ion_carveout`, and `ion_cma` (S600 also has `ion_uncache`). When running large models or multiple encoding/decoding streams, you can adjust it as needed.

## Localisation Options

Localisation options. The following options are provided for you to choose: local language, time zone, keyboard layout.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-localisation_s100.png" alt="Localisation Options illustration" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **Locale**

  Choose a locale. For example, configure the Chinese environment `zh_CN.UTF-8`. It takes effect after reboot.

- **Time Zone**

  Choose your local time zone, starting from the region, for example Asia, and then choose a city, for example Shanghai. Type a letter to jump the list down to that point in the alphabet.

- **Keyboard**

  Reading all keyboard types takes a long time to display. Changes usually take effect immediately, but a reboot may be required.

## Advanced Options

Advanced options. You can set options such as disk expansion and network proxy.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-advanced_s100.png" alt="Advanced Options illustration" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **Expand Filesystem**

  This option expands the filesystem to fill the entire storage medium (eMMC by default on S100), providing more space for the filesystem.

- **Network Proxy Settings**

  Configure the network proxy settings.

## Update

Update the `srpi-config` tool to the latest version.

## About srpi-config

Information about `srpi-config`

Selecting this option displays the following information:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-about_s100.png" alt="About srpi-config illustration" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

## Finish Button

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/srpi-config-gui-finish_s100.png" alt="Finish button illustration" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

After completing your changes, select the **Finish** button. For the system configuration provided by `srpi-config`, options that depend on a reboot to take effect will ask you whether to reboot. If you do not reboot, the configuration will not take effect properly. Please decide the reboot timing according to your usage.

## Verification

- Tool opens: `sudo srpi-config` entering the configuration menu means it works (on the Desktop edition, open `RDK Configuration` from the menu).
- Configuration takes effect: after making changes, choose reboot at the **Finish** prompt, and the configuration takes effect after reboot; for example, after `Expand Filesystem`, `df -h /` shows more space, and after changing `Hostname`, `hostname` outputs the new name.

## FAQ

### Changes Do Not Take Effect

**Cause**: Some configurations require a reboot, and you did not choose to reboot after **Finish**.

**Solution**: Choose reboot at the **Finish** prompt, or manually run `reboot` and then verify.

### Running as a Regular User Reports a Permission Error

**Cause**: The default `sunrise` account does not have permission to modify system files.

**Solution**: Run `sudo srpi-config` with root privileges.

### Abnormal Background Color in the Terminal UI

**Cause**: Different `TERM` environment variables lead to color-scheme differences.

**Solution**: This does not affect functionality; adjust the terminal type as needed, based on the text of the menu options.
