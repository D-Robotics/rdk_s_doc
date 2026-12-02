---
title: "PTP / gPTP 时间同步"
sidebar_position: 17
description: "用 srpi-config 配置多网口 PTP/gPTP 时间同步服务 hobot-timesync，并确认同步成功"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# PTP / gPTP 时间同步

1. hobot-timesync 由 srpi-config 提供可视化的管理和配置，服务出厂关闭。
2. hobot-timesync 服务为每个网口运行一个 ptp4l 实例，支持 gPTP 与 PTP E2E/P2P。同步方式如下：
   - hobot-timesync 服务 支持 板卡网口可以作为主时钟给相机、激光雷达、IMU 等传感器授时
   - hobot-timesync 服务 也可以作为从时钟跟随外部主时钟。phc2sys 负责把一个网口的 PHC 对齐到另一个网口，或用来同步系统时钟。
3. 系统时钟、RTC 与 NTP 的基本用法见 [时钟与 RTC 同步](/System_configuration/rtc_ntp)。

## 能力范围

- 每个网口独立设置角色：master（主时钟）、slave（从时钟）或 off。
- 每个网口独立选择协议：gPTP（IEEE 802.1AS，二层传输）、PTP E2E 或 PTP P2P（IEEE 1588，UDP/IPv4）。
- phc2sys 独立配置：选一个网口的 PHC（PTP Hardware Clock，网卡硬件时钟）作为源，目标可以是其他网口、系统时钟 CLOCK_REALTIME，或两者同时。不配置则不运行 phc2sys，各网口 PHC 互相对齐与否完全由配置决定。
   - CLOCK_REALTIME 是目标时，服务停止 NTP（systemd-timesyncd），ntp 行显示 status(disabled)；服务停止后 NTP 自动恢复。

MCU 对时链（timesync_sample 经 IPC 同步 MCU RTC）不在本服务范围内，仍按 [时间同步方案](/Advanced_development/system_software/driver_timesync) 手工运行。

## 配置方法

### 菜单入口

1. 以 root 运行 srpi-config：

   ```bash
   sudo srpi-config
   ```

2. 选择 3 Interface Options。
3. 选择 I7 Time Sync。

菜单按服务分行：

- 每个支持硬件时间戳的网口一行（S100 为 T1 eth0、T2 eth1，S600 为 T1 eth0 到 T4 eth3），显示该口的 ptp4l 配置，例如 Ptp4l config slave (gPTP) (timesync mode)。
- phc2sys 行，括号里当前配置是未配置状态 Phc2sys config Source disabled (timesync mode)。
- ntp 行，显示 NTP 服务状态。

<DocScope products="RDK S100">

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-ports_s100.png?v=2" alt="S100 的 Time Sync 顶层列表：T1 eth0、T2 eth1、T3 phc2sys、T4 ntp" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-ports_s600.png?v=2" alt="S600 的 Time Sync 顶层列表：T1～T4 eth0～eth3、T5 phc2sys、T6 ntp" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

### 网口行

选中网口后进入 ptp4l 角色菜单，选 master 或 slave 后再选协议：

| 选项 | 角色 | 协议子菜单 |
|---|---|---|
| P1 master | 该口 PHC 是所在局域网的主时钟 | T1 gPTP、T2 PTP(E2E)、T3 PTP(P2P) |
| P2 slave | 该口跟随局域网的主时钟 | T1 gPTP、T2 PTP(E2E)、T3 PTP(P2P) |
| P3 off | 关闭该口的 ptp4l | 无 |

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-role-menu_s100.png?v=2" alt="网口角色菜单：P1 master、P2 slave、P3 off（S100）" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-proto-menu_s100.png?v=2" alt="协议菜单：T1 gPTP、T2 PTP(E2E)、T3 PTP(P2P)" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

### phc2sys 行

phc2sys 行先选源，再勾选目标：

| 层 | 选项 | 含义 |
|---|---|---|
| 源 | P1 eth0、P2 eth1 等，每个已启用网口一项 | 选该口 PHC 作为 phc2sys 的源 |
| 源 | 最后一项 disable | 关闭 phc2sys，不运行任何 phc2sys |
| 目标 | I1、I2、I3 等，除源以外的每个已启用网口一项（S600 以 eth0 为源时为 I1 eth1、I2 eth2、I3 eth3），空格勾选 | 该口 PHC 对齐到源，条目文字为 eth0 timesync to eth1 |
| 目标 | 最后一项 CLOCK_REALTIME，空格勾选 | 系统时钟跟随源 PHC，条目文字为 eth0 timesync to CLOCK_REALTIME |

- 可以同时勾选多个目标，一个源对齐多个网口并喂系统时钟。
- 源必须是已启用（非 off）的网口；目标不能是源本身。把一个口改为 off 时，它自动从目标里去掉；若它是源，phc2sys 自动关闭。
- 勾选 CLOCK_REALTIME 后服务停止 NTP，ntp 行显示 status(disabled)，应用后的提示会说明这一点。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-phc2sys-source_s100.png?v=2" alt="phc2sys 源菜单：P1 eth0、P2 eth1 Is Phc2sys Source，P3 disable（S100）" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-phc2sys-targets_s100.png?v=2" alt="phc2sys 目标勾选框：eth0 timesync to eth1、eth0 timesync to CLOCK_REALTIME（S100）" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

### NTP 行

ntp 配置会显示和配置 systemd-timesyncd 的当前状态。

- S1 Enable and start systemd-timesyncd：启用并启动 NTP。若 phc2sys 正在往 CLOCK_REALTIME 同步，NTP 保持停止，菜单提示 NTP 已启用但因 PHC 喂系统钟而停止，直到去掉 CLOCK_REALTIME 目标。
- S2 Disable and stop systemd-timesyncd：停止并禁用 NTP。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-ntp-menu_s100.png?v=2" alt="NTP 行菜单：S1 Enable and start systemd-timesyncd、S2 Disable and stop systemd-timesyncd" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />


### 非交互命令

脚本或批量配置时可直接调用：

```bash
sudo srpi-config nonint do_timesync eth0 master-e2e                  # eth0 做 PTP E2E 主时钟
sudo srpi-config nonint do_timesync eth1 slave-gptp                  # eth1 做 gPTP 从时钟
sudo srpi-config nonint do_timesync eth1 off                         # 关闭 eth1 的 ptp4l
sudo srpi-config nonint do_timesync phc2sys off                      # 关闭 phc2sys
sudo srpi-config nonint do_timesync phc2sys eth1 eth0 CLOCK_REALTIME # eth1 PHC 为源：对齐 eth0，并同步系统时钟
```

源必须是已启用的网口，目标必须是除源以外的已启用网口或 CLOCK_REALTIME，否则命令返回 1 且不改配置。

### 配置文件

菜单写入 /etc/default/hobot-timesync，可以手工编辑，改完需重启服务生效

| 键 | 含义 | 默认 |
|---|---|---|
| TIMESYNC_PORT_ethX | 每个网口一行，值为 角色-协议 或 off。出现在这里的网口才会被服务管理 | eth0=master-gptp |
| TIMESYNC_PHC2SYS_SOURCE | phc2sys 的源口；none 表示不运行 phc2sys | none |
| TIMESYNC_PHC2SYS_TARGETS | 空格分隔的目标列表：其他已启用网口和/或 CLOCK_REALTIME。源口为 none 时忽略 | 空 |
| TIMESYNC_UTC_OFFSET | 源口不是 slave 口时，往 CLOCK_REALTIME 同步要减去的秒数，37 表示 PHC 为 TAI 时标。源口为 slave 时按主时钟的 currentUtcOffset 换算，不用这个值 | 37 |

- 升级 hobot-configs 会保留该文件里的用户配置，包在安装前后做了备份和恢复。

```bash
sudo systemctl restart hobot-timesync
```

## 状态查看

```bash
systemctl status hobot-timesync          # 服务是否 active，进程状态和 PHC offset打印
sudo journalctl -u hobot-timesync -f     # 实时日志，Ctrl+C 退出
sudo phc_ctl /dev/ptp1 cmp               # PHC 与系统时钟的偏差
systemctl is-active systemd-timesyncd    # NTP 是否在运行
timedatectl                              # 系统时钟是否已同步
```

<!-- TODO(图片)：命令行检查输出示例，截取 systemctl status hobot-timesync、ps 中的 phc2sys 进程、pmc 查到的 portState SLAVE、phc_ctl cmp 与 timedatectl 的关键行。建议文件名 time-sync-status-check_s600.png，放到 OSS 目录 doc/img/02_System_configuration/image/ -->

| 看到的内容 | 含义 |
|---|---|
| ptp4l: master offset 58 s3 freq +2511 path delay 4096 | slave 口已锁定主时钟。s2 为锁定，s3 为稳定锁定。offset 在百纳秒量级为正常，path delay 直连约 4 µs，经交换机约 20 µs |
| phc2sys: CLOCK_REALTIME phc offset -12 s2 | 系统时钟已跟随源 PHC，偏差在几十纳秒 |
| phc2sys: eth0 phc offset 72 s2 | 目标口 eth0 的 PHC 已对齐到源 PHC |
| hobot-timesync: phc2sys: eth1 -> eth0 CLOCK_REALTIME | 当前 phc2sys 的源和目标 |
| hobot-timesync: phc2sys: disabled | 没有运行 phc2sys |
| hobot-timesync: system clock fed by the eth1 PHC; stopping systemd-timesyncd.service | 目标含 CLOCK_REALTIME，NTP 已被停止 |
| hobot-timesync: system clock fed by NTP (systemd-timesyncd.service) | 目标不含 CLOCK_REALTIME，系统时钟由 NTP 维持 |
| hobot-timesync: warning: system clock fed by ethX, which is not a slave port | 源口不是 slave 口，系统时钟跟随一个自由运行的 PHC，没有任何东西校正它 |
| portState SLAVE | 该口已选定主时钟并在同步 |
| portState FAULTY | 网口链路 down。没插线的口配成 master 也会这样，插上网线后自动恢复 |

一次正常的边界时钟加系统时钟同步的日志片段（eth1 为 slave 口和 phc2sys 源，eth0 为 master 口）：

```text
hobot-timesync: system clock fed by the eth1 PHC; stopping systemd-timesyncd.service
hobot-timesync: ports: eth0 eth1
hobot-timesync: phc2sys: eth1 -> eth0 CLOCK_REALTIME
hobot-timesync: ptp4l eth0 (master-gptp) pid=254874
hobot-timesync: ptp4l eth1 (slave-gptp) pid=254883
hobot-timesync: phc2sys -s eth1 -c eth0 -O 0 --step_threshold=0.001 pid=254884
hobot-timesync: phc2sys -s eth1 -c CLOCK_REALTIME -z /run/hobot-timesync/ptp4l-eth1 -w --transportSpecific=1 --step_threshold=1 pid=254892
ptp4l[358942.082]: master offset         50 s3 freq   +2635 path delay      4116
phc2sys[358942.301]: eth0 phc offset        72 s2 freq    -212 delay   2135
phc2sys[358942.423]: CLOCK_REALTIME phc offset      -147 s2 freq   +8882 delay    625
```

## 注意事项

:::note 三种协议的传输层不同，配置前先确认对端
- gPTP 走二层，不需要 IP 地址，目的 MAC 为 01:80:C2:00:00:0E。
- PTP E2E 和 PTP P2P 走 UDP/IPv4，两端网口必须在同一网段。
- 对端协议必须一致：gPTP 对 gPTP，E2E 对 E2E，P2P 对 P2P。
:::

:::warning 系统时钟只能有一个维持者
不要让 NTP 和 PHC 同时生效。
- phc2sys 目标勾选 CLOCK_REALTIME 后 ntp 行显示 status(disabled) 是预期行为，不是故障，应用后的提示会说明。
- 此时在 ntp 行选 S1，NTP 会被启用但保持停止，菜单提示直到去掉 CLOCK_REALTIME 目标。
- 服务停止后 NTP 自动恢复，包括手工 systemctl stop；服务运行且目标不含 CLOCK_REALTIME 时 NTP 自动启动。
:::

## 常见问题

### slave 口未offset锁定

**原因**：对端没有主时钟、网线未接好，或两端协议不一致。

**解决**：确认对端已启动且协议相同；用 pmc 查对端 portState 是否为 MASTER。

### ntp 行显示 status(disabled) 但没有选 S2

**原因**：phc2sys 目标含 CLOCK_REALTIME，服务停止了 NTP。

**解决**：预期行为。在 phc2sys 行去掉 CLOCK_REALTIME 目标，NTP 自动恢复。
