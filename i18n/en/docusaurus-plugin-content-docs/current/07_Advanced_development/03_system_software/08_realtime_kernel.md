---
sidebar_position: 8
title: "Applying the Real-Time Kernel"
description: "Applying the Real-Time Kernel"
---

# Applying the Real-Time Kernel

RDK S100/S600 enable the real-time kernel (PREEMPT_RT) by default. A real-time kernel is an operating system kernel capable of providing more precise and reliable response times, and is commonly used in applications with high time-sensitivity requirements, such as robotic control and industrial automation. The following describes the performance testing methods for the real-time kernel.

**Target audience**: Mode 3 deep-customization developers — R&D and test engineers who need to evaluate or verify the system's real-time performance.

**Prerequisites**: RDK OS is flashed and you can log into the board; the `rt-tests` testing tool has been installed via apt.

**Relationship with other modules**: this page provides the performance testing method for the real-time kernel; for the complete configuration of isolated cores, see [Isolated-Core Real-Time Configuration](./14_realtime_isolation.md); for kernel debugging methods, see [Linux Debug Features](./10_kernel_debug.md); for the kernel development environment, see [Kernel Headers](./09_kernel_headers.md).

## Environment Support

- Products supported: RDK S100 and RDK S600 enable the real-time kernel (PREEMPT_RT) by default.
- Testing tool: `rt-tests` (including `cyclictest`, etc.), installed via apt.

## Real-Time Performance Testing

When testing the performance of a real-time kernel, a commonly used tool is `rt-tests`, which includes multiple test programs for evaluating real-time kernel performance. The following is an example of using `rt-tests` for performance testing:

### Installing the rt-tests Tool

If `rt-tests` is not yet installed, use the following commands to install it:

```bash
sudo apt update
sudo apt install rt-tests
```

### Isolating Test Cores

To obtain stable and reproducible latency results, it is recommended to first isolate a CPU core as a dedicated real-time core to avoid interference from preemption by other tasks. Isolation is implemented by configuring `bootargs` in U-Boot:

```bash
setenv bootargs ${bootargs} isolcpus=<CPU> nohz_full=<CPU> rcu_nocbs=all
saveenv
reset
```

Here, `<CPU>` is the number of the core to be isolated. RDK S100 and RDK S600 have different CPU core counts, so the isolated core must be selected according to the actual core count:

| Product | CPU Cores | Isolated Core Example |
|---|---|---|
| RDK S100 | 6 cores (CPU0~CPU5) | `isolcpus=5 nohz_full=5 rcu_nocbs=all` |
| RDK S600 | 18 cores (CPU0~CPU17) | `isolcpus=17 nohz_full=17 rcu_nocbs=all` |

After a reboot takes effect, the isolated core will not be occupied by other tasks, and the latency results of `cyclictest` on that core will be more stable.

### Running the cyclictest Test

`cyclictest` is a commonly used test in `rt-tests`, used to evaluate the system's timing behavior and response time. Execute the following command to run the `cyclictest` test:

```bash
sudo cyclictest -l50000000 -m -S -p90 -i200 -h400
```

This command runs a real-time performance test with the following parameters:

- `-l50000000`: Sets the number of test iterations.
- `-m`: Instructs `cyclictest` to lock current and subsequent memory pages using mlock during the test, preventing swapping from affecting results.
- `-S`: Specifies a standard SMP architecture test where all threads use the same -a -t -n and priority settings.
- `-p90`: Specifies the real-time thread priority. `-p90` means the test runs under real-time scheduling class with priority 90.
- `-i200`: Sets the sleep interval (in microseconds) for test threads.
- `-h400`: After completion, outputs a histogram showing the count of latencies below the specified threshold (400 microseconds).

The test results will display the system's minimum, maximum, and average latency, along with other performance statistics.

### Analyzing Test Results

Analyze the `cyclictest` results to evaluate the real-time kernel's performance. Pay close attention to the minimum and maximum latencies to ensure they fall within acceptable ranges. A lower maximum latency and more consistent latency values indicate better real-time kernel performance. The figures below show test results obtained while using the real-time kernel and running the `/app/pydev_demo/03_mipi_camera_sample` example.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/realtime_kernel/image-20230914145619064.png" alt="cyclictest real-time performance test latency histogram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />
<br/>
<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/02_linux_development/image/realtime_kernel/image-20230914145234528.png" alt="cyclictest real-time performance test latency statistics" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

The fields in the `cyclictest` output have the following meanings:

- `T`: Thread number and thread ID used in the test.
- `P`: Priority used during the test. In your output, the value is 90, indicating the test ran under real-time scheduling class with priority 90.
- `I`: Expected wake-up interval (in microseconds) for the latency measurement thread.
- `C`: Number of latency measurements taken (i.e., loop count).
- `Min`: Minimum latency (in microseconds) observed in the current test cycle.
- `Act`: Actual latency (in microseconds) observed in the current test cycle.
- `Avg`: Average latency (in microseconds) observed in the current test cycle.
- `Max`: Maximum latency (in microseconds) observed in the current test cycle.
