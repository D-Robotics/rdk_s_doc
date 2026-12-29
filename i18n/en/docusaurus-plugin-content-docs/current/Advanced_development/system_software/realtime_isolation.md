---
sidebar_position: 14
title: "Isolated-Core Real-Time Configuration"
description: "Isolate real-time cores on RDK S100 / S600, configure boot parameters, RT throttling, watchdog, and device interrupts, and keep the maximum scheduling latency under full load within 20 µs"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# Isolated-Core Real-Time Configuration

## Overview

RDK S100 / S600 uses the PREEMPT_RT kernel by default. When a real-time workload uses only the last cluster, these cores need to be isolated from normal scheduling, peripheral interrupts, and periodic kernel work; without isolation, the maximum scheduling latency under full load reaches the hundreds-of-microseconds range.

- **Purpose**: Provide complete configuration steps, verification methods, and measured results for isolated cores.
- **Intended audience**: Mode 3 deep customization developers—system, driver, or application engineers running hard real-time workloads on the board.
- **Prerequisites**: RDK OS V5.3.0 or later flashed; can log in to the board with root privileges; real-time threads need to be bound to isolated cores.
- **Relationship with other modules**: For latency measurement methods, see [Real-Time Kernel Application](/Advanced_development/system_software/realtime_kernel); for the file format and other configuration options of `/boot/config.txt`, see [config.txt Configuration Guide](/System_configuration/config_txt/overview).
- **Scope**: S100 and S600 differ in core numbers, number of isolated cores, and interrupt cores; the page displays the corresponding configuration for the currently selected product.

## Isolated Core Partitioning

<DocScope products="RDK S600">

S600 has 18 cores in 5 clusters: CPU0–1, 2–5, 6–9, 10–13, and 14–17. CPU14–17 form a cluster of their own; isolating these 4 cores isolates the L3 along with the cluster.

</DocScope>

<DocScope products="RDK S100">

S100 has 6 cores in 2 clusters: CPU0–3 and 4–5. CPU4–5 form a cluster of their own; isolating these 2 cores isolates the L3 along with the cluster.

</DocScope>

The lower-level system-level cache (SLC) is shared across the whole chip and cannot be isolated further. Therefore, isolation is done per cluster, and real-time tasks are pinned to isolated cores.

## Boot Parameters

Only two parameters need to be appended: `isolcpus` removes real-time cores from normal scheduling, and `irqaffinity` limits the kernel's default interrupt affinity to non-isolated cores.

<DocScope products="RDK S600">

```text
isolcpus=14-17 irqaffinity=0-13
```

- `isolcpus=14-17`: The scheduler no longer places normal tasks on CPU14–17; `/sys/devices/system/cpu/isolated` shows `14-17`.
- `irqaffinity=0-13`: The kernel default interrupt affinity mask is limited to CPU0–13, so peripheral interrupts do not land on isolated cores when registered.

Write to `/boot/config.txt`:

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

- `isolcpus=4-5`: The scheduler no longer places normal tasks on CPU4–5; `/sys/devices/system/cpu/isolated` shows `4-5`.
- `irqaffinity=0-3`: The kernel default interrupt affinity mask is limited to CPU0–3, so peripheral interrupts do not land on isolated cores when registered.

Write to `/boot/config.txt`:

```bash
cat > /boot/config.txt <<'EOF'
bootargs=isolcpus=4-5 irqaffinity=0-3
EOF
```

</DocScope>

U-Boot reads this file at boot and appends the value of `bootargs=` to the end of the existing command line without affecting existing parameters such as `root=`; the merged command line is limited to 1024 bytes. After the system boots, check:

```bash
cat /proc/cmdline | tr ' ' '\n' | grep -E 'isolcpus|irqaffinity'
cat /sys/devices/system/cpu/isolated
```

<DocScope products="RDK S600">

Expected: `isolcpus=14-17`, `irqaffinity=0-13`, and `isolated` shows `14-17`.

</DocScope>

<DocScope products="RDK S100">

Expected: `isolcpus=4-5`, `irqaffinity=0-3`, and `isolated` shows `4-5`.

</DocScope>

## RT Throttling and softlockup Detection Scope

Create `/etc/sysctl.d/90-rt.conf`:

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

- `sched_rt_runtime_us=-1`: Disables RT bandwidth throttling. When enabled, the kernel traverses the RT run queues of all cores in the hard IRQ once per second (6–35 µs), and that timer often stops on an isolated core, delaying real-time threads that wake within the following 0–50 µs.
- `watchdog_cpumask`: Limits softlockup detection to non-isolated cores. This detection triggers once every 4 seconds per core and wakes the stopper thread, whose priority is higher than all RT tasks; if it coincides, it adds about 8 µs.

This file is applied at boot by systemd-sysctl. After rebooting, verify:

```bash
sysctl kernel.sched_rt_runtime_us kernel.watchdog_cpumask
```

## Pinning Device Interrupts to Non-Isolated Cores

`irqaffinity` only limits the default affinity range, not the distribution. In addition, when the interrupt affinity mask contains multiple CPUs, the Generic Interrupt Controller (GIC) delivers the interrupt to all cores in the mask, so each device interrupt must be pointed to only one non-isolated core.

<DocScope products="RDK S600">

Create `/usr/local/sbin/irq-isolate.sh` to pin each device interrupt to a single core among CPU1–13:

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

Create `/usr/local/sbin/irq-isolate.sh` to pin each device interrupt to a single core among CPU1–3:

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

Create `/etc/systemd/system/irq-isolate.service`:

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

Enable the service:

```bash
install -m 755 irq-isolate.sh /usr/local/sbin/irq-isolate.sh
install -m 644 irq-isolate.service /etc/systemd/system/irq-isolate.service
systemctl enable irq-isolate.service
```

The service runs about 20 seconds after boot, waiting for later-loaded drivers to register their interrupts. New devices inserted afterward (such as a USB network adapter) are not automatically pinned; run `systemctl restart irq-isolate` as needed.

Check whether any interrupts remain on isolated cores:

<DocScope products="RDK S600">

```bash
for d in /proc/irq/[0-9]*; do
    m=$(cat $d/smp_affinity 2>/dev/null) || continue
    v=$((0x$m))
    [ $((v & 0x3c000)) -ne 0 ] && echo "${d#/proc/irq/} $(cat $d/smp_affinity_list)"
done
```

`0x3c000` is the bitmask of CPU14–17 in the 32-bit affinity word. The output should contain only per-core private interrupts that cannot be changed (timers, IPIs, PMU, DSU, etc.) and queue interrupts self-managed by the NVMe driver; NVMe's `nvme0q13`–`nvme0q16` are bound to CPU14–17, and their counts stay at 0 as long as isolated cores do not issue disk reads or writes.

</DocScope>

<DocScope products="RDK S100">

```bash
for d in /proc/irq/[0-9]*; do
    m=$(cat $d/smp_affinity 2>/dev/null) || continue
    v=$((0x$m))
    [ $((v & 0x30)) -ne 0 ] && echo "${d#/proc/irq/} $(cat $d/smp_affinity_list)"
done
```

`0x30` is the bitmask of CPU4–5 in the 32-bit affinity word. The output should contain only per-core private interrupts and cluster-level interrupts that cannot be changed (such as `arm_dsu_1`), which is expected.

</DocScope>

## Application Program Constraints

The following three items can only be guaranteed by the application program:

1. Real-time threads are bound to isolated cores and use `SCHED_FIFO`.
2. Lock memory with `mlockall(MCL_CURRENT | MCL_FUTURE)`; do not allocate memory during runtime, and do not create processes or threads frequently.
3. Stagger the wake-up times of periodic tasks on isolated cores so that adjacent cores are separated by at least 20 µs, with 50 µs or more recommended. When multiple cores wake up at the same time, the measured maximum latency reaches 27–29 µs; after staggering by 20 µs, this no longer occurs. This situation is most likely when multiple real-time tasks are triggered by the same timer or the same external signal.

## Optional: Disable CONFIG_VMAP_STACK

When processes are created and destroyed frequently, kernel stacks are allocated by vmalloc, and regions after exit enter the lazy reclamation queue; reclamation happens when the accumulated amount exceeds `fls(在线核数) × 32 MB`. During reclamation, a large address span degrades into a single all-core TLB invalidation (`flush_tlb_all()`, `TLBI VMALLE1IS`), and all cores rebuild their TLBs at the same time. Loads such as hackbench continuously amplify this path. In V5.1.0 stress test records, vmalloc reclamation correlated with spikes on the order of 90–180 µs.

<DocScope products="RDK S600">

S600's 18 cores correspond to a reclamation threshold of about 160 MB.

</DocScope>

<DocScope products="RDK S100">

S100's 6 cores correspond to a reclamation threshold of about 96 MB.

</DocScope>

After disabling `CONFIG_VMAP_STACK`, kernel stacks are allocated contiguous physical pages by the page allocator, and this reclamation path no longer occurs. This option is a compile-time configuration, so a kernel variant must be built: add `# CONFIG_VMAP_STACK is not set` to `source/hobot-drivers/configs/drobot_<soc>_defconfig`, generate the kernel deb package with `mk_kernel.sh`, install the whole package with `dpkg -i`, and reboot. Verify:

```bash
grep CONFIG_VMAP_STACK /boot/config-$(uname -r)
```

**Security cost**: `CONFIG_VMAP_STACK` provides a guard page for the kernel stack and stack overflow detection. After disabling it, stack overflow no longer reports an error immediately; instead, it may silently overwrite adjacent memory, causing data corruption, or may be exploited for privilege escalation or information disclosure. The default image keeps it enabled; disable it only on real-time variants where product security requirements explicitly allow it and a risk assessment has been completed.

The size of the benefit needs to be re-measured under the real workload of the target application. There is currently no controlled A/B data with the option enabled and disabled under the same conditions, and 15–30 minute tests are insufficient to prove or disprove the effect of this change.

## Verification Method

Check in the following order whether the configuration has taken effect, and measure latency only after all checks pass:

```bash
cat /proc/cmdline | tr ' ' '\n' | grep -E 'isolcpus|irqaffinity'
cat /sys/devices/system/cpu/isolated
sysctl kernel.sched_rt_runtime_us kernel.watchdog_cpumask
systemctl is-active irq-isolate
```

Use `cyclictest` for latency measurement: one independent process per isolated core, FIFO 99, 1 ms period, main thread bound to CPU0, staggering the phases of each core, and `--latency=0` to prevent CPUs from entering deep sleep. Use `hackbench` in a loop plus `stress` for load: `hackbench` creates process creation, pipe read/write, and scheduling pressure, and `stress` creates cpu/io/mem pressure; place the working directory on a RAM disk or NVMe, not on UFS.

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

Load commands (isolated cores do not participate; processes naturally land on non-isolated cores):

```bash
while true; do hackbench -s 512 -l 100 -g 10 -f 20 -P; done &
cd /dev/shm && stress -q -c 4 -i 4 -d 4 --hdd-bytes 20M -m 4 --vm-bytes 10M &
```

Under this combination, the measured utilization of non-isolated cores is: 88%–94% for CPU0–13 on S600 (average 91%), and 98%–99% for CPU0–3 on S100 (average 98.7%); isolated cores remain at 0% throughout.

The criterion for judging results is `# Max Latencies` (single maximum latency) in the histogram, not the average; the average is usually 2–4 µs and has no reference value for the worst case.

## Measured Results

<DocScope products="RDK S600">

Test conditions: RDK S600 V0P2 (64 GB), SDK V5.3.0, kernel 6.1.158-rt58. After completing the configuration on this page, measured under full load for 900 seconds:

| CPU | min | avg | max | Histogram Overflows |
|-|-|-|-|-|
| CPU14 | 2 µs | 3 µs | 18 µs | 0 |
| CPU15 | 2 µs | 2 µs | 12 µs | 0 |
| CPU16 | 2 µs | 2 µs | 13 µs | 0 |
| CPU17 | 2 µs | 2 µs | 13 µs | 0 |

In repeated measurements, the maximum latency of all four isolated cores is 12–18 µs, with 0 histogram overflows. For comparison, the factory configuration of V5.1.0 (managed by LantinHV, without interrupt isolation, and with RT throttling not adjusted) has a maximum latency on the order of 90–180 µs under the same load.

</DocScope>

<DocScope products="RDK S100">

Test conditions: RDK S100, SDK V5.3.0, kernel 6.1.158-rt58. After completing the configuration on this page, measured under full load for 900 seconds:

| CPU | min | avg | max | Histogram Overflows |
|-|-|-|-|-|
| CPU4 | 2 µs | 3 µs | 12 µs | 0 |
| CPU5 | 2 µs | 3 µs | 12 µs | 0 |

The maximum latency of both isolated cores is 12 µs, with 0 histogram overflows, meeting the target of within 20 µs.

</DocScope>

## Risks and Rollback

| Configuration Item | Cost | Rollback Method |
|-|-|-|
| Disable LantinHV (V5.3.0 default) | Loses the hypervisor's multi-domain isolation capability | Reinstall the older kernel and image packages |
| `isolcpus`, `irqaffinity` | Isolated cores no longer participate in normal scheduling; interrupts are concentrated on non-isolated cores | Delete `/boot/config.txt` and reboot |
| `sched_rt_runtime_us=-1` | Runaway RT tasks are no longer forced to yield the CPU and can starve other tasks on the same core | Delete `/etc/sysctl.d/90-rt.conf` and reboot |
| `watchdog_cpumask` | softlockup detection no longer covers isolated cores, so an unresponsive isolated core cannot be detected | Delete `/etc/sysctl.d/90-rt.conf` and reboot, or change it back to all cores |
| Watchdog IPI excludes isolated cores (already merged in SDK) | Isolated cores are not monitored by hobot_watchdog | Remove `isolcpus=` from the boot parameters |
| Interrupt pinning service | Interrupts of newly connected devices are not automatically distributed | `systemctl disable irq-isolate` |
| Disable `CONFIG_VMAP_STACK` | Loses the kernel stack guard page and overflow detection, which is a security downgrade | Rebuild and install the kernel deb with the option enabled |

## FAQ

**Boot parameters do not take effect.** Confirm that `/boot/config.txt` has only one line containing `bootargs=` and that `isolcpus` and `irqaffinity` are visible in `/proc/cmdline` after rebooting; `/sys/devices/system/cpu/isolated` should show the isolated cores.

**Interrupts still appear on isolated cores after the interrupt pinning service runs.** Per-core private interrupts and cluster-level interrupts cannot have their affinity changed from user space and are expected to remain; if other interrupts are still on isolated cores, run `systemctl restart irq-isolate` and check again.

**Replacing the kernel.** Use the SDK's `mk_kernel.sh` to generate the deb package for `linux-image-rdk-<soc>`, install the whole package with `dpkg -i`, and reboot. Do not manually replace kernel files or individual modules in the boot partition; the version strings of the kernel and modules must come from the same build.
