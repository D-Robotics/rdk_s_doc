---
sidebar_position: 14
title: "隔离核实时性配置"
description: "在 RDK S100 / S600 上隔离实时核，配置启动参数、RT 限流、看门狗与设备中断，把满载下的最大调度延迟控制在 20 µs 以内"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 隔离核实时性配置

## 概述

RDK S100 / S600 默认使用 PREEMPT_RT 内核。实时业务只使用最后一个 cluster 时，需要把这几个核从普通调度、外设中断和内核周期性工作中隔离出来；不隔离时，满载条件下的最大调度延迟会达到百微秒量级。

- **定位**：给出隔离核的完整配置步骤、验证方法与实测水平。
- **适用读者**：模式 3 深度定制开发者——在板端运行硬实时业务的系统、驱动或应用工程师。
- **前置条件**：已烧录 RDK OS V5.3.0 或更新版本；可登录板端并具有 root 权限；实时线程需要绑定到隔离核。
- **与其他模块关系**：延迟测量方法见《[应用实时内核](/Advanced_development/system_software/realtime_kernel)》；`/boot/config.txt` 的文件格式与其他配置项见《[config.txt 配置指南](/System_configuration/config_txt/overview)》。
- **范围说明**：S100 与 S600 的核号、隔离核数量和中断核数不同，页面按当前选择的产品显示对应配置。

## 隔离核划分

<DocScope products="RDK S600">

S600 有 18 个核，5 个 cluster：CPU0～1、2～5、6～9、10～13、14～17。CPU14～17 自成一个 cluster，隔离这 4 个核时 L3 随 cluster 一起被隔离。

</DocScope>

<DocScope products="RDK S100">

S100 有 6 个核，2 个 cluster：CPU0～3、4～5。CPU4～5 自成一个 cluster，隔离这 2 个核时 L3 随 cluster 一起被隔离。

</DocScope>

更下层的系统级缓存（SLC）为全片共享，无法进一步隔离。因此隔离以 cluster 为单位，实时任务固定绑定到隔离核。

## 启动参数

需要追加的参数只有两项：`isolcpus` 把实时核从普通调度中摘出，`irqaffinity` 把内核默认中断亲和限制在非隔离核。

<DocScope products="RDK S600">

```text
isolcpus=14-17 irqaffinity=0-13
```

- `isolcpus=14-17`：调度器不再向 CPU14～17 投放普通任务，`/sys/devices/system/cpu/isolated` 显示 `14-17`。
- `irqaffinity=0-13`：内核默认中断亲和掩码限制在 CPU0～13，外设中断注册时不会落到隔离核。

写入 `/boot/config.txt`：

```bash
cat > /boot/config.txt <<'EOF'
bootargs=isolcpus=14-17 irqaffinity=0-13
EOF
```

</DocScope>

<DocScope products="RDK S100">

```text
isolcpus=4-5 irqaffinity=0-3
```

- `isolcpus=4-5`：调度器不再向 CPU4～5 投放普通任务，`/sys/devices/system/cpu/isolated` 显示 `4-5`。
- `irqaffinity=0-3`：内核默认中断亲和掩码限制在 CPU0～3，外设中断注册时不会落到隔离核。

写入 `/boot/config.txt`：

```bash
cat > /boot/config.txt <<'EOF'
bootargs=isolcpus=4-5 irqaffinity=0-3
EOF
```

</DocScope>

U-Boot 启动时读取该文件，把 `bootargs=` 的值合并到现有命令行末尾，不影响已有的 `root=` 等参数；合并后的命令行上限 1024 字节。系统启动后核对：

```bash
cat /proc/cmdline | tr ' ' '\n' | grep -E 'isolcpus|irqaffinity'
cat /sys/devices/system/cpu/isolated
```

<DocScope products="RDK S600">

预期 `isolcpus=14-17`、`irqaffinity=0-13`，`isolated` 显示 `14-17`。

</DocScope>

<DocScope products="RDK S100">

预期 `isolcpus=4-5`、`irqaffinity=0-3`，`isolated` 显示 `4-5`。

</DocScope>

## RT 限流与 softlockup 检测范围

新建 `/etc/sysctl.d/90-rt.conf`：

<DocScope products="RDK S600">

```bash
# S600 real-time tuning
kernel.sched_rt_runtime_us = -1
kernel.watchdog_cpumask = 0-13
```

</DocScope>

<DocScope products="RDK S100">

```bash
# S100 real-time tuning
kernel.sched_rt_runtime_us = -1
kernel.watchdog_cpumask = 0-3
```

</DocScope>

- `sched_rt_runtime_us=-1`：关闭 RT 带宽限制。开启时内核每秒在硬中断里遍历所有核的 RT 运行队列（6～35 µs），且该定时器常停在隔离核上，之后 0～50 µs 内唤醒的实时线程会被推迟。
- `watchdog_cpumask`：把 softlockup 检测限制在非隔离核。该检测每核每 4 秒触发一次并唤醒优先级高于所有 RT 任务的 stopper 线程，恰好撞上时约多出 8 µs。

该文件由 systemd-sysctl 开机应用，重启后核对：

```bash
sysctl kernel.sched_rt_runtime_us kernel.watchdog_cpumask
```

## 设备中断固定到非隔离核

`irqaffinity` 只限制默认亲和范围，不限制分布。并且中断亲和掩码包含多个 CPU 时，通用中断控制器（GIC）会把中断发给掩码内的所有核，所以需要让每个设备中断只指向一个非隔离核。

<DocScope products="RDK S600">

新建 `/usr/local/sbin/irq-isolate.sh`，把每个设备中断固定到 CPU1～13 中的一个核：

```bash
#!/bin/sh
# Pin each device interrupt to a single CPU in 1..13 so that isolated CPUs
# 14-17 never receive device interrupts.
i=0
for d in /proc/irq/[0-9]*; do
	[ -w "$d/smp_affinity_list" ] || continue
	cpu=$(( i % 13 + 1 ))
	if echo "$cpu" > "$d/smp_affinity_list" 2>/dev/null; then
		i=$(( i + 1 ))
	fi
done

bad=0
for d in /proc/irq/[0-9]*; do
	[ -r "$d/smp_affinity" ] || continue
	mask=$(cat "$d/smp_affinity" 2>/dev/null)
	[ -n "$mask" ] || continue
	val=$((0x$mask))
	if [ $(( val & 0x3c000 )) -ne 0 ]; then
		bad=$(( bad + 1 ))
		echo "WARN: irq ${d#/proc/irq/} affinity=$(cat "$d/smp_affinity_list") includes isolated cpus"
	fi
done

echo "irq-isolate: $i irqs pinned to one cpu in 1-13, $bad still on isolated cpus"
```

</DocScope>

<DocScope products="RDK S100">

新建 `/usr/local/sbin/irq-isolate.sh`，把每个设备中断固定到 CPU1～3 中的一个核：

```bash
#!/bin/sh
# Pin each device interrupt to a single CPU in 1..3 so that isolated CPUs
# 4-5 never receive device interrupts.
i=0
for d in /proc/irq/[0-9]*; do
	[ -w "$d/smp_affinity_list" ] || continue
	cpu=$(( i % 3 + 1 ))
	if echo "$cpu" > "$d/smp_affinity_list" 2>/dev/null; then
		i=$(( i + 1 ))
	fi
done

bad=0
for d in /proc/irq/[0-9]*; do
	[ -r "$d/smp_affinity" ] || continue
	mask=$(cat "$d/smp_affinity" 2>/dev/null)
	[ -n "$mask" ] || continue
	val=$((0x$mask))
	if [ $(( val & 0x30 )) -ne 0 ]; then
		bad=$(( bad + 1 ))
		echo "WARN: irq ${d#/proc/irq/} affinity=$(cat "$d/smp_affinity_list") includes isolated cpus"
	fi
done

echo "irq-isolate: $i irqs pinned to one cpu in 1-3, $bad still on isolated cpus"
```

</DocScope>

新建 `/etc/systemd/system/irq-isolate.service`：

```ini
[Unit]
Description=Pin device IRQs to housekeeping CPUs (RT tuning)
After=multi-user.target
Conflicts=irqbalance.service

[Service]
Type=oneshot
ExecStartPre=/bin/sleep 20
ExecStart=/usr/local/sbin/irq-isolate.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

启用服务：

```bash
install -m 755 irq-isolate.sh /usr/local/sbin/irq-isolate.sh
install -m 644 irq-isolate.service /etc/systemd/system/irq-isolate.service
systemctl enable irq-isolate.service
```

服务在开机约 20 秒后执行，等待较晚加载的驱动注册完中断。之后插入的新设备（例如 USB 网卡）不会被自动固定，需要执行 `systemctl restart irq-isolate`。

核对隔离核上是否还有中断：

<DocScope products="RDK S600">

```bash
for d in /proc/irq/[0-9]*; do
    m=$(cat $d/smp_affinity 2>/dev/null) || continue
    v=$((0x$m))
    [ $((v & 0x3c000)) -ne 0 ] && echo "${d#/proc/irq/} $(cat $d/smp_affinity_list)"
done
```

`0x3c000` 是 CPU14～17 在 32 位亲和字中的位掩码。输出中只应剩下改不了的各核私有中断（定时器、IPI、PMU、DSU 等）和 NVMe 驱动自管的队列中断；NVMe 的 `nvme0q13`～`nvme0q16` 绑在 CPU14～17，隔离核不发起磁盘读写时计数保持为 0。

</DocScope>

<DocScope products="RDK S100">

```bash
for d in /proc/irq/[0-9]*; do
    m=$(cat $d/smp_affinity 2>/dev/null) || continue
    v=$((0x$m))
    [ $((v & 0x30)) -ne 0 ] && echo "${d#/proc/irq/} $(cat $d/smp_affinity_list)"
done
```

`0x30` 是 CPU4～5 在 32 位亲和字中的位掩码。输出中只应剩下改不了的各核私有中断和 cluster 级中断（例如 `arm_dsu_1`），属预期。

</DocScope>

## 业务程序约束

以下三项只能由业务程序保证：

1. 实时线程绑定到隔离核，使用 `SCHED_FIFO`。
2. 用 `mlockall(MCL_CURRENT | MCL_FUTURE)` 锁定内存；运行期间不分配内存，不频繁创建进程或线程。
3. 各隔离核上周期任务的唤醒时刻互相错开，相邻核至少 20 µs，建议 50 µs 以上。多个核同时唤醒时实测最大延迟可达 27～29 µs，错开 20 µs 后不再出现。多个实时任务由同一个定时器或同一个外部信号触发时最容易遇到这种情况。

## 可选：关闭 CONFIG_VMAP_STACK

进程频繁创建销毁时，内核栈由 vmalloc 分配，退出后的区域进入惰性回收队列；累计超过 `fls(在线核数) × 32 MB` 时回收，回收过程中一次很大的地址跨度会退化为一发全核 TLB 失效（`flush_tlb_all()`，`TLBI VMALLE1IS`），所有核同时重建 TLB。hackbench 这类负载会持续放大这条路径。V5.1.0 的压测记录里，vmalloc 回收与 90～180 µs 量级的尖峰相关。

<DocScope products="RDK S600">

S600 的 18 核对应约 160 MB 的回收阈值。

</DocScope>

<DocScope products="RDK S100">

S100 的 6 核对应约 96 MB 的回收阈值。

</DocScope>

关闭 `CONFIG_VMAP_STACK` 后内核栈改由页分配器分配连续物理页，这条回收路径不再产生。该选项是编译期配置，需要出一个内核变体：在 `source/hobot-drivers/configs/drobot_<soc>_defconfig` 中增加 `# CONFIG_VMAP_STACK is not set`，用 `mk_kernel.sh` 生成内核 deb 包，`dpkg -i` 整包安装后重启。核对：

```bash
grep CONFIG_VMAP_STACK /boot/config-$(uname -r)
```

**安全代价**：`CONFIG_VMAP_STACK` 提供内核栈的 guard page 和栈溢出检测。关闭后栈溢出不再立即报错，而是可能静默覆盖相邻内存，造成数据损坏，也可能被利用做提权或信息泄露。默认镜像保持开启，只在产品安全要求明确允许并完成风险评估的实时变体上关闭。

收益大小需要在目标业务的真实负载下复测。目前还没有开启与关闭同条件的对照数据，15～30 分钟级测试不足以证明或否定这项改动的效果。

## 验证方法

配置是否生效，按以下顺序核对，全部通过后再测延迟：

```bash
cat /proc/cmdline | tr ' ' '\n' | grep -E 'isolcpus|irqaffinity'
cat /sys/devices/system/cpu/isolated
sysctl kernel.sched_rt_runtime_us kernel.watchdog_cpumask
systemctl is-active irq-isolate
```

延迟测量用 `cyclictest`：每个隔离核一个独立进程，FIFO 99，周期 1 ms，主线程绑定 CPU0，各核相位错开，`--latency=0` 禁止 CPU 进入深度睡眠。加压用 `hackbench` 循环加 `stress`：`hackbench` 制造进程创建、管道读写与调度压力，`stress` 制造 cpu/io/mem 压力；工作目录放在内存盘或 NVMe，不要写 UFS。

<DocScope products="RDK S600">

```bash
for spec in "14 10" "15 30" "16 60" "17 120"; do
    set -- $spec
    taskset -c 0 cyclictest -q -m -p 99 -i 1000 -D 900 -h 400 \
        --latency=0 --secaligned="$2" -a "$1" -t 1 --histfile="/root/lat/cpu$1.hist" &
done
wait
```

</DocScope>

<DocScope products="RDK S100">

```bash
for spec in "4 10" "5 120"; do
    set -- $spec
    taskset -c 0 cyclictest -q -m -p 99 -i 1000 -D 900 -h 400 \
        --latency=0 --secaligned="$2" -a "$1" -t 1 --histfile="/root/lat/cpu$1.hist" &
done
wait
```

</DocScope>

加压命令（隔离核不参与，进程自然落在非隔离核）：

```bash
while true; do hackbench -s 512 -l 100 -g 10 -f 20 -P; done &
cd /dev/shm && stress -q -c 4 -i 4 -d 4 --hdd-bytes 20M -m 4 --vm-bytes 10M &
```

该组合下非隔离核的实测利用率：S600 的 CPU0～13 为 88%～94%（平均 91%），S100 的 CPU0～3 为 98%～99%（平均 98.7%），隔离核始终保持 0%。

结果的判定指标是直方图的 `# Max Latencies`（单次最大延迟），不是平均值；平均值通常在 2～4 µs，对最坏情况没有参考意义。

## 实测水平

<DocScope products="RDK S600">

测试条件：RDK S600 V0P2（64 GB），SDK V5.3.0，内核 6.1.158-rt58。完成本页配置后满载测量 900 秒：

| CPU | min | avg | max | 直方图溢出 |
|-|-|-|-|-|
| CPU14 | 2 µs | 3 µs | 18 µs | 0 |
| CPU15 | 2 µs | 2 µs | 12 µs | 0 |
| CPU16 | 2 µs | 2 µs | 13 µs | 0 |
| CPU17 | 2 µs | 2 µs | 13 µs | 0 |

重复测量中四个隔离核的最大延迟都在 12～18 µs，直方图溢出为 0。作为对照，V5.1.0 的出厂配置（LantinHV 托管、无中断隔离、未调整 RT 限流）在同一负载下的最大延迟为 90～180 µs 量级。

</DocScope>

<DocScope products="RDK S100">

测试条件：RDK S100，SDK V5.3.0，内核 6.1.158-rt58。完成本页配置后满载测量 900 秒：

| CPU | min | avg | max | 直方图溢出 |
|-|-|-|-|-|
| CPU4 | 2 µs | 3 µs | 12 µs | 0 |
| CPU5 | 2 µs | 3 µs | 12 µs | 0 |

两个隔离核的最大延迟均为 12 µs，直方图溢出为 0，满足 20 µs 以内的目标。

</DocScope>

## 风险与回退

| 配置项 | 代价 | 回退方法 |
|-|-|-|
| 关闭 LantinHV（V5.3.0 默认） | 失去 hypervisor 的多域隔离能力 | 安装回旧版本的内核与镜像包 |
| `isolcpus`、`irqaffinity` | 隔离核不再参与普通调度，中断集中到非隔离核 | 删除 `/boot/config.txt` 并重启 |
| `sched_rt_runtime_us=-1` | 失控的 RT 任务不再被强制让出 CPU，会饿死同核其他任务 | 删除 `/etc/sysctl.d/90-rt.conf` 并重启 |
| `watchdog_cpumask` | softlockup 检测不覆盖隔离核，隔离核无响应无法被发现 | 删除 `/etc/sysctl.d/90-rt.conf` 并重启，或改回全部核 |
| 看门狗 IPI 排除隔离核（SDK 已合入） | 隔离核不受 hobot_watchdog 监测 | 启动参数去掉 `isolcpus=` |
| 中断固定服务 | 新接入设备的中断不自动分摊 | `systemctl disable irq-isolate` |
| 关闭 `CONFIG_VMAP_STACK` | 失去内核栈 guard page 与溢出检测，属安全降级 | 编回开启该选项的内核 deb 并安装 |

## 常见问题

**启动参数没有生效。** 确认 `/boot/config.txt` 只有一行 `bootargs=`，且重启后 `/proc/cmdline` 里能看到 `isolcpus` 与 `irqaffinity`；`/sys/devices/system/cpu/isolated` 应显示隔离核。

**中断固定服务执行后隔离核上仍有中断。** 各核私有中断和 cluster 级中断无法从用户态改亲和，属预期；其余中断如果仍在隔离核上，执行 `systemctl restart irq-isolate` 后重新核对。

**更换内核。** 用 SDK 的 `mk_kernel.sh` 生成 `linux-image-rdk-<soc>` 的 deb 包，`dpkg -i` 整包安装后重启。不要手工替换启动分区里的内核文件或单个模块，内核与模块的版本串必须由同一次构建产出。
