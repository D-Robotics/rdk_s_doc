---
title: "PTP / gPTP 时间同步"
sidebar_position: 17
description: "用 srpi-config 配置多网口 PTP/gPTP 时间同步服务 hobot-timesync，并确认同步成功"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# PTP / gPTP 时间同步

本页说明用 srpi-config 配置 hobot-timesync 服务的方法。hobot-timesync 由 srpi-config 提供图形化的管理和配置，服务出厂关闭。读完可以按网口配置 PTP（Precision Time Protocol，精确时间协议）/ gPTP（generalized Precision Time Protocol，通用精确时间协议）的角色与协议，配置 phc2sys 对齐与系统时钟来源，并确认同步成功。

hobot-timesync 服务为每个网口运行一个 ptp4l 实例，支持 gPTP 与 PTP E2E（End-to-End，端到端延迟测量机制）/ P2P（Peer-to-Peer，对等延迟测量机制）：

- 板卡网口可以作为主时钟（master），给相机、激光雷达、IMU（Inertial Measurement Unit，惯性测量单元）等传感器授时。
- 板卡网口也可以作为从时钟（slave），跟随外部主时钟。
- phc2sys 负责把一个网口的 PHC（PTP Hardware Clock，网卡硬件时钟）对齐到另一个网口，或用来同步系统时钟。

系统时钟、RTC 与 NTP 的基本用法见 [时钟与 RTC 同步](/System_configuration/rtc_ntp)。

:::note 版本可用性
srpi-config 的 Time Sync 由 hobot-configs 包的 hobot-timesync 服务提供，需要 hobot-configs、hobot-io 5.3.0 及以上（见 [srpi-config 工具配置](./04_srpi_config/01_overview.md)）。S100 4.0.5 没有该菜单，用本文的 [手工运行 ptp4l / phc2sys](#manual_ptp4l)。
<DocScope products="RDK S600">

S600 5.3.0 以上已包含该服务。

</DocScope>
:::

## 能力范围

hobot-timesync 服务提供下表的能力，各项均独立配置。

| 配置项 | 能力 |
|---|---|
| 网口角色 | 每个网口独立设置：master（主时钟）、slave（从时钟）或 off |
| 网口协议 | 每个网口独立选择：gPTP（IEEE 802.1AS，二层传输）、PTP E2E 或 PTP P2P（IEEE 1588，UDP/IPv4） |
| phc2sys | 独立配置。选一个网口的 PHC 作为源，目标可以是其他网口、系统时钟 CLOCK_REALTIME，或两者同时。不配置则不运行 phc2sys，各网口 PHC 互相对齐与否完全由配置决定 |
| 与 NTP 的关系 | CLOCK_REALTIME 是目标时，服务停止 NTP（systemd-timesyncd），ntp 行显示 status(disabled)。服务停止后 NTP 自动恢复 |

MCU 对时链（`timesync_sample` 经 IPC 同步 MCU RTC）不在本服务范围内：操作步骤见 [时间同步方案](/Advanced_development/solutions/technical_solutions/time_synchronization/software_config#quick_start)，参数见同页 [timesync_sample 与 MCU 联合同步](/Advanced_development/solutions/technical_solutions/time_synchronization/software_config#timesync_sample)。从传感器接口角度理解整条对齐链路，见 [时间同步技术解决方案](/Advanced_development/solutions/technical_solutions/time_synchronization/hardware)。

## 配置方法

hobot-timesync 有三种配置方式：srpi-config 菜单、非交互命令和配置文件。读完本节可以完成网口角色、phc2sys 与 NTP 的配置并使其生效。

### 菜单入口

**步骤 1：以 root 运行 srpi-config**
```bash
sudo srpi-config
```
预期结果：打开 srpi-config 主菜单。

**步骤 2：选择 `3 Interface Options`**

预期结果：进入 Interface Options 列表。

**步骤 3：选择 `I7 Time Sync`**

预期结果：进入 Time Sync 列表。菜单按服务分行：

- 网口行：每个支持硬件时间戳的网口一行（S100 为 T1 eth0、T2 eth1，S600 为 T1 eth0 到 T4 eth3），显示该口的 ptp4l 配置，例如 `Ptp4l config slave (gPTP) (timesync mode)`。
- phc2sys 行：括号内为当前配置。未配置时为 `Phc2sys config Source disabled (timesync mode)`。
- ntp 行：NTP 服务状态。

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
| 目标 | I1、I2、I3 等，除源以外的每个已启用网口一项，空格勾选。S600 以 eth0 为源时为 I1 eth1、I2 eth2、I3 eth3 | 该口 PHC 对齐到源，条目文字为 `eth0 timesync to eth1` |
| 目标 | 最后一项 CLOCK_REALTIME，空格勾选 | 系统时钟跟随源 PHC，条目文字为 `eth0 timesync to CLOCK_REALTIME` |

约束与效果：

- 可以同时勾选多个目标，一个源对齐多个网口并同步系统时钟。
- 源必须是已启用（非 off）的网口，目标不能是源本身。把一个口改为 off 时，该口自动从目标里去掉。若该口是源，phc2sys 自动关闭。
- 勾选 CLOCK_REALTIME 后服务停止 NTP，ntp 行显示 status(disabled)，应用后的提示会说明这一点。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-phc2sys-source_s100.png?v=2" alt="phc2sys 源菜单：P1 eth0、P2 eth1 Is Phc2sys Source，P3 disable（S100）" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-phc2sys-targets_s100.png?v=2" alt="phc2sys 目标勾选框：eth0 timesync to eth1、eth0 timesync to CLOCK_REALTIME（S100）" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

### NTP 行

ntp 行显示并配置 systemd-timesyncd 的当前状态：

- S1 Enable and start systemd-timesyncd：启用并启动 NTP。若 phc2sys 正在往 CLOCK_REALTIME 同步，NTP 保持停止，菜单提示 NTP 已启用但因 PHC 同步系统时钟而停止，直到去掉 CLOCK_REALTIME 目标。
- S2 Disable and stop systemd-timesyncd：停止并禁用 NTP。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-ntp-menu_s100.png?v=2" alt="NTP 行菜单：S1 Enable and start systemd-timesyncd、S2 Disable and stop systemd-timesyncd" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

### 非交互命令

脚本或批量配置时直接调用下面的命令，每条命令按需选其一：
```bash
sudo srpi-config nonint do_timesync eth0 master-e2e                  # eth0 做 PTP E2E 主时钟
sudo srpi-config nonint do_timesync eth1 slave-gptp                  # eth1 做 gPTP 从时钟
sudo srpi-config nonint do_timesync eth1 off                         # 关闭 eth1 的 ptp4l
sudo srpi-config nonint do_timesync phc2sys off                      # 关闭 phc2sys
sudo srpi-config nonint do_timesync phc2sys eth1 eth0 CLOCK_REALTIME # eth1 PHC 为源：对齐 eth0，并同步系统时钟
```
预期结果：命令返回 0。源必须是已启用的网口，目标必须是除源以外的已启用网口或 CLOCK_REALTIME，否则命令返回 1 且不改配置。

### 配置文件

srpi-config 菜单把配置写入 `/etc/default/hobot-timesync`。该文件可以手工编辑，改完需重启服务生效：

```bash
sudo systemctl restart hobot-timesync
```

服务实际使用的 ptp4l 配置文件路径以 `ps` 中的进程参数为准。

| 键 | 含义 | 默认 |
|---|---|---|
| TIMESYNC_PORT_ethX | 每个网口一行，值为 角色-协议 或 off（[取值示例](#非交互命令)）。出现在这里的网口才会被服务管理 | eth0=master-gptp |
| TIMESYNC_PHC2SYS_SOURCE | phc2sys 的源口，none 表示不运行 phc2sys | none |
| TIMESYNC_PHC2SYS_TARGETS | 空格分隔的目标列表：其他已启用网口和 CLOCK_REALTIME，或两者都有。源口为 none 时忽略 | 空 |
| TIMESYNC_UTC_OFFSET | 源口不是 slave 口时，往 CLOCK_REALTIME 同步要减去的秒数，37 表示 PHC 为 TAI（International Atomic Time，国际原子时）时标。源口为 slave 时按主时钟的 currentUtcOffset 换算，不用这个值 | 37 |

升级 hobot-configs 会保留该文件里的用户配置，包在安装前后做了备份和恢复。

## 手工运行 ptp4l / phc2sys（调试）{#manual_ptp4l}

srpi-config 是正式的配置路径，会为每个网口生成并维持 ptp4l、phc2sys 进程。手工命令适合调试、更早版本的系统，或样例文档给出的固定命令。

### 命令示例

Master 端（板端给雷达等设备授时）：
```bash
ptp4l -i eth0 -f /usr/hobot/lib/pkgconfig/automotive-master.cfg -m -l 7
```

多传感器时间同步样例使用的等价命令：
```bash
ptp4l -H -2 -f /usr/share/doc/linuxptp/configs/automotive-master.cfg -i eth0 -p /dev/ptp0 -m
```

Slave 端（跟随外部 gPTP master，并把 PHC 同步到系统时间）：
```bash
systemctl stop systemd-timesyncd
ptp4l -i eth0 -f /usr/hobot/lib/pkgconfig/automotive-slave.cfg -m -l 7 > ptp4l.log &
phc2sys -s eth0 -c CLOCK_REALTIME --transportSpecific=1 -m --step_threshold=1000 -w > phc2sys.log &
```

`automotive-master.cfg` 与 `automotive-slave.cfg` 是标准 linuxptp automotive profile 配置，随 hobot 包安装到板端 `/usr/hobot/lib/pkgconfig/` 目录，可用 `cat` 查看。

Slave 端日志示例：

```text
  ptp4l[8330.884]: PI servo: sync interval 1.000 kp 0.700 ki 0.300000
  ptp4l[8330.885]: master offset 21 s3 freq -391 path delay 690
  ptp4l[8330.998]: port 1: delay timeout
  ptp4l[8330.999]: delay filtered 689 raw 687
  ptp4l[8331.884]: master offset 35 s3 freq -371 path delay 689
  ptp4l[8332.885]: master offset 47 s3 freq -349 path delay 689
  ptp4l[8333.885]: master offset 50 s3 freq -332 path delay 689
  ptp4l[8334.885]: master offset 22 s3 freq -345 path delay 689
```

Master 端日志示例：

```text
  ptp4l[3469.136]: config item /var/run/ptp4l.inhibit_delay_req is 1
  ptp4l[3469.136]: config item (null).uds_address is '/var/run/ptp4l'
  ptp4l[3469.136]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
  ptp4l[3469.136]: config item (null).slaveOnly is 0
  ptp4l[3469.136]: port 1: received link status notification
  ptp4l[3469.136]: interface index 2 is up
  ptp4l[3469.261]: port 1: master sync timeout
  ptp4l[3469.386]: port 1: master sync timeout
  ptp4l[3469.511]: port 1: master sync timeout
  ptp4l[3469.636]: port 1: master sync timeout
  ptp4l[3469.761]: port 1: master sync timeout
  ptp4l[3469.886]: port 1: master sync timeout
```

### E2E 延迟测量机制的版本支持{#e2e_delay}

默认支持 P2P 延迟测量机制。E2E 延迟测量机制的版本支持情况如下：

<DocScope products="RDK S100" versions=">= 4.1.0">

S100 4.1.0 及以后版本支持 E2E 延迟测量机制，无需额外操作。

</DocScope>
<DocScope products="RDK S600" versions=">= 5.1.0">

S600 5.1.0 及以后版本支持 E2E 延迟测量机制，无需额外操作。

</DocScope>

<DocScope products="RDK S100" versions="< 4.1.0">

S100 较早版本使用 E2E 延迟测量机制时，ptp4l 报 `received DELAY_REQ without timestamp`。需修改内核驱动 `source/hobot-drivers/ethernet/hobot/hobot_eth_super_ptp.c`，取消强制置位 `PTP_TCR_TSEVNTENA`（只保留 `PTP_TCR_CSC`）：

```diff
diff --git a/ethernet/hobot/hobot_eth_super_ptp.c b/ethernet/hobot/hobot_eth_super_ptp.c
--- a/ethernet/hobot/hobot_eth_super_ptp.c
+++ b/ethernet/hobot/hobot_eth_super_ptp.c
@@ -355,7 +355,7 @@ s32 ptp_set_ts_config(struct net_device *ndev, struct ifreq *ifr)
   } else {
     value = (u32)(PTP_TCR_TSENA|PTP_TCR_TSCFUPDT|PTP_TCR_TSCTRLSSR|(ctr_config.tstamp_all)|(ctr_config.ptp_v2)|(ctr_config.ptp_over_ethernet)| \
       (ctr_config.ptp_over_ipv6_udp)|(ctr_config.ptp_over_ipv4_udp)|(ctr_config.ts_event_en)|(ctr_config.ts_master_en)|(ctr_config.snap_type_sel));
-    value |= (u32)(PTP_TCR_CSC | PTP_TCR_TSEVNTENA);
+    value |= (u32)PTP_TCR_CSC;
     value &= (u32)~PTP_TCR_SNAPTYPSEL_2;
```

修改完成后重新编译内核。

</DocScope>

<DocScope products="RDK S600" versions="< 5.1.0">

S600 较早版本使用 E2E 延迟测量机制时，ptp4l 报 `received DELAY_REQ without timestamp`。需修改内核驱动 `source/hobot-drivers/ethernet/hobot/hobot_eth_super_ptp.c`，取消强制置位 `PTP_TCR_TSEVNTENA`（只保留 `PTP_TCR_CSC`）：

```diff
diff --git a/ethernet/hobot/hobot_eth_super_ptp.c b/ethernet/hobot/hobot_eth_super_ptp.c
--- a/ethernet/hobot/hobot_eth_super_ptp.c
+++ b/ethernet/hobot/hobot_eth_super_ptp.c
@@ -355,7 +355,7 @@ s32 ptp_set_ts_config(struct net_device *ndev, struct ifreq *ifr)
   } else {
     value = (u32)(PTP_TCR_TSENA|PTP_TCR_TSCFUPDT|PTP_TCR_TSCTRLSSR|(ctr_config.tstamp_all)|(ctr_config.ptp_v2)|(ctr_config.ptp_over_ethernet)| \
       (ctr_config.ptp_over_ipv6_udp)|(ctr_config.ptp_over_ipv4_udp)|(ctr_config.ts_event_en)|(ctr_config.ts_master_en)|(ctr_config.snap_type_sel));
-    value |= (u32)(PTP_TCR_CSC | PTP_TCR_TSEVNTENA);
+    value |= (u32)PTP_TCR_CSC;
     value &= (u32)~PTP_TCR_SNAPTYPSEL_2;
```

修改完成后重新编译内核。

</DocScope>

## 状态查看

本节给出确认同步成功的检查命令与日志判据。读完可以判断 slave 口是否锁定主时钟、系统时钟跟随哪个时间源。

**步骤 1：执行检查命令（每条命令按需执行其一）**
```bash
systemctl status hobot-timesync          # 服务是否 active，进程状态和 PHC offset 打印
sudo journalctl -u hobot-timesync -f     # 实时日志，Ctrl+C 退出
sudo phc_ctl /dev/ptp1 cmp               # PHC 与系统时钟的偏差
systemctl is-active systemd-timesyncd    # NTP 是否在运行
timedatectl                              # 系统时钟是否已同步
```
预期结果：日志中出现下表中表示已同步的行。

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
- 服务停止后 NTP 自动恢复，包括手工 systemctl stop。服务运行且目标不含 CLOCK_REALTIME 时，NTP 自动启动。
:::

## 常见问题

### slave 口未锁定

- 原因：对端没有主时钟、网线未接好，或两端协议不一致。
- 解决：确认对端已启动且协议相同。用 pmc 查对端 portState 是否为 MASTER。

### ntp 行显示 status(disabled) 但没有选 S2

- 原因：phc2sys 目标含 CLOCK_REALTIME，服务停止了 NTP。
- 解决：属预期行为。在 phc2sys 行去掉 CLOCK_REALTIME 目标，NTP 自动恢复。
