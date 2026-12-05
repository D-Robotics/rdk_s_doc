---
title: "时钟与 RTC 同步"
sidebar_position: 13
description: "系统时间、RTC 硬件时钟与 NTP 授时"
---

# 时钟与 RTC 同步

板端时间涉及三处可设置的时钟和一个网络授时服务：系统时钟、RTC（Real-Time Clock，实时时钟）、NTP（Network Time Protocol，网络时间协议），以及可选的 PTP（Precision Time Protocol，精确时间协议）/ gPTP（generalized Precision Time Protocol，通用精确时间协议）授时。本页说明它们的默认关系与查看、设置方法。读完可以查看并手动设置系统时间与时区，开关 NTP，把系统时间写入带电池的 RTC 以便断电后保持时间，并配置自动写入。

默认关系如下：

| 时间来源 | 作用 | 默认行为 |
|---|---|---|
| 系统时钟 | 内核维护，系统实际使用的时间 | 启动时从 RTC 恢复，运行中由 NTP 同步 |
| NTP | 网络授时 | 默认开启（`systemd-timesyncd`），自动同步系统时钟。[开关方法](#ntp-授时) |
| RTC | 硬件时钟 | 默认不自动写入，[手动与自动写入方法](#rtc-硬件时钟)。出厂不带电池，断电后时间不维持 |
| PHC（PTP Hardware Clock，网卡硬件时钟） | PTP / gPTP 授时 | 默认关闭，启用方法见 [PTP / gPTP 时间同步](./17_ptp_timesync.md)。启用后可选让某个网口的 PHC 经 phc2sys 同步系统时钟，此时 NTP 被停止 |

要点：NTP 只同步系统时钟，系统时钟不会自动回写 RTC。要让断电后时间不丢，需自备 RTC 电池，并把系统时钟写入外置 RTC。网卡 PHC 与 MCU 侧 RTC 的对齐（`timesync_sample`）及多传感器数据的时间轴模型，见 [时间同步技术解决方案](/Advanced_development/solutions/technical_solutions/time_synchronization/software_config) 与 [时间同步方案](/Advanced_development/solutions/technical_solutions/time_synchronization/hardware)。

## 系统时间

系统时间是内核维护、系统实际使用的时间。本节说明查看系统时间、设置时区和手动设置系统时间的方法。

### 查看系统时间

**步骤 1：查看系统时间、RTC 时间、时区和 NTP 状态**
```bash
timedatectl
date
```
预期结果：输出系统时间、RTC 时间、时区与 NTP 状态，输出示例如下。

```text
               Local time: Tue 2026-09-29 10:47:42 CST
           Universal time: Tue 2026-09-29 02:47:42 UTC
                 RTC time: Tue 2026-09-29 02:47:35
                Time zone: Asia/Shanghai (CST, +0800)
System clock synchronized: no
              NTP service: active
          RTC in local TZ: no
```

各字段的含义：

| 字段 | 含义 |
|---|---|
| `Local time` | 系统时钟（内核维护，日常使用的时间） |
| `Universal time` | UTC（Coordinated Universal Time，协调世界时）时间 |
| `RTC time` | RTC 硬件时钟。`RTC in local TZ` 为 `no` 时按 UTC 显示 |
| `Time zone` | 当前时区 |
| `System clock synchronized` | 系统时钟是否已由 NTP 同步。`yes` 表示已同步，网络可达时为 `yes` |
| `NTP service` | NTP 服务是否开启 |
| `RTC in local TZ` | RTC 是否按本地时区保存时间。`no` 表示按 UTC 保存 |

### 设置时区

**步骤 1：查看可用时区**
```bash
timedatectl list-timezones | grep Asia
```
预期结果：输出名称含 `Asia` 的时区列表。

**步骤 2：设置时区**
```bash
sudo timedatectl set-timezone Asia/Shanghai
```
预期结果：`timedatectl` 的 `Time zone` 行显示 `Asia/Shanghai (CST, +0800)`。

### 手动设置系统时间

没有外部时间源、只需要时间大致正确时，可以直接设置系统时钟。

**步骤 1：设置系统时钟**
```bash
sudo date -s "2026-12-02 10:00:00"
```
预期结果：`date` 输出为设置的时间。

**步骤 2（可选）：把系统时钟写入外置 RTC，即接电池的那个 RTC**
```bash
sudo hwclock --rtc /dev/rtc1 --systohc
```
预期结果：命令执行后无报错。

NTP 开启时，下一次授时会覆盖手动设置的值。要保留手动设置，先关闭 NTP：`sudo timedatectl set-ntp false`。

## NTP 授时

NTP 默认开启，由 `systemd-timesyncd` 服务管理，自动从网络授时服务器同步系统时钟。本节说明查看状态、开关 NTP 与主动触发授时的方法。

### 查看状态

**步骤 1：查看 NTP 状态**
```bash
timedatectl
systemctl status systemd-timesyncd
```
预期结果：`timedatectl` 的 `NTP service` 为 `active`，网络可达时 `System clock synchronized` 为 `yes`。`systemctl status` 显示 `systemd-timesyncd` 处于运行状态。

### 关闭 / 开启

**步骤 1：关闭 NTP**
```bash
sudo timedatectl set-ntp false
```
预期结果：`timedatectl` 的 `NTP service` 显示 `inactive`。

**步骤 2：开启 NTP**
```bash
sudo timedatectl set-ntp true
```
预期结果：`timedatectl` 的 `NTP service` 显示 `active`。

### 主动触发授时

**步骤 1：重启同步服务，立即重新同步**
```bash
sudo systemctl restart systemd-timesyncd
```
预期结果：服务重启，随后立即向授时服务器重新同步。

:::note
NTP 只同步系统时钟，不回写 RTC。

若通过 srpi-config 配置了 PTP / gPTP 时间同步，并在 phc2sys 行勾选了 CLOCK_REALTIME 目标，hobot-timesync 服务会停止 `systemd-timesyncd`，`timedatectl` 中 NTP service 显示 inactive。服务停止后 NTP 自动恢复。详见 [PTP / gPTP 时间同步](./17_ptp_timesync.md)。
:::

## RTC 硬件时钟

RTC 是断电后依靠电池保持时间的硬件时钟。本节说明板上的两个 RTC、默认同步行为，以及手动和自动把系统时钟写入 RTC 的方法。

板上有两个 RTC：

| RTC | 类型 | 设备节点 | 电池 |
|---|---|---|---|
| rtc0 | 内置 super-rtc | `/dev/rtc0` | 无 |
| rtc1 | 外置 YSN8130E | `/dev/rtc1` | 备用电池（出厂不带） |

`hwclock` 默认操作 `rtc0`，操作外置 RTC（接电池的 `rtc1`）需加 `--rtc /dev/rtc1`。

### 默认同步行为

默认不自动同步：板端 `hwclock.service` 被 mask 禁用。

### 手动同步

**步骤 1：读取内置 RTC（默认 rtc0）**
```bash
sudo hwclock --show
```
预期结果：输出 rtc0 当前保存的时间。

**步骤 2：读取外置 RTC（rtc1，YSN8130E，接电池）**
```bash
sudo hwclock --rtc /dev/rtc1 --show
```
预期结果：输出 rtc1 当前保存的时间。

**步骤 3：把系统时钟写入外置 RTC，即接电池的那个 RTC**
```bash
sudo hwclock --rtc /dev/rtc1 --systohc
```
预期结果：命令执行后无报错。再次执行步骤 2，读到的时间更新为系统时钟的时间。

### 配置自动同步

板端默认无自动同步机制。需要自动同步时，自行创建 systemd 服务与定时器：oneshot 服务把系统时钟写入外置 RTC，timer 周期性触发。下面的示例在开机 1 分钟后首次执行，此后每 1 小时执行一次。

**步骤 1：创建服务，执行一次“系统时钟写入外置 RTC”**
```bash
sudo tee /etc/systemd/system/rtc-sync.service <<'EOF'
[Unit]
Description=Sync system clock to external RTC

[Service]
Type=oneshot
ExecStart=/sbin/hwclock --rtc /dev/rtc1 --systohc
EOF
```
预期结果：命令输出写入的内容，文件 `/etc/systemd/system/rtc-sync.service` 已生成。

**步骤 2：创建定时器，开机 1 分钟后触发一次，此后每隔 1 小时触发一次**
```bash
sudo tee /etc/systemd/system/rtc-sync.timer <<'EOF'
[Unit]
Description=Sync system clock to external RTC periodically

[Timer]
OnBootSec=1min
OnUnitActiveSec=1h

[Install]
WantedBy=timers.target
EOF
```
预期结果：命令输出写入的内容，文件 `/etc/systemd/system/rtc-sync.timer` 已生成。

**步骤 3：重载并启用定时器**
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rtc-sync.timer
```
预期结果：命令执行后无报错，`systemctl list-timers rtc-sync.timer` 列出该定时器及下次触发时间。

执行频率由 timer 的两个参数决定：

- `OnBootSec=1min`：开机后 1 分钟首次触发。
- `OnUnitActiveSec=1h`：每次触发后，间隔 1 小时再次触发。

修改频率时修改 `OnUnitActiveSec`，例如 `30min`（半小时）、`1d`（每天）。

**步骤 4：查看下次触发时间，或停用定时器（两条命令按需执行其一）**
```bash
systemctl list-timers rtc-sync.timer        # 查看下次触发时间
sudo systemctl disable --now rtc-sync.timer # 停用
```
预期结果：第一条命令列出下次触发时间。执行第二条命令后，定时器停止并取消开机启用。

## 常见问题

### 断电后系统时间不对

- 原因：默认不写 RTC，出厂不带电池，断电后 RTC 时间丢失，启动时恢复的时间是错的（可能是默认值）。
- 解决：联网后 NTP 会纠正。需要断电保时，自备电池并执行 `sudo hwclock --rtc /dev/rtc1 --systohc` 写入真实时间。

### NTP 不生效

- 排查：确认网络可达，`timedatectl` 中 `NTP service` 为 `active`。查看 `systemctl status systemd-timesyncd` 的同步状态。

### 没有关闭 NTP 但 `NTP service` 显示 inactive

- 原因：phc2sys 目标含 CLOCK_REALTIME 时，hobot-timesync 服务按设计停止了 NTP。
- 解决：属预期行为。去掉该目标或停用 hobot-timesync 服务后，NTP 自动恢复，见 [PTP / gPTP 时间同步](./17_ptp_timesync.md)。

### `hwclock` 报 adjtime 警告

- 原因：`/etc/adjtime` 格式异常。
- 解决：按提示重建，或忽略。该警告不影响主功能。
