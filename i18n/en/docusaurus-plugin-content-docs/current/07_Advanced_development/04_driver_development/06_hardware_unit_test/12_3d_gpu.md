---
sidebar_position: 12
title: "3D GPU Performance Testing"
description: "3D GPU Performance Testing"
---

# 3D GPU Performance Testing

## Features Overview

3D GPU performance testing evaluates GPU performance under different computing and rendering workloads. The GPU on RDK platforms is the ARM Mali-G78AE. For different GPU application scenarios, common tests fall into two categories: rendering performance tests and compute performance tests. This chapter uses `glmark2` and `clpeak` respectively for evaluation.

<DocScope products="RDK S100">

The RDK S100 GPU is Mali-G78AE, configured with 2 Compute Units and an operating frequency of 800 MHz. You can view GPU information with the following command:

```bash
cat /sys/class/misc/mali0/device/gpuinfo
```

:::note
Neither `glmark2-es2-wayland` nor `clpeak` is pre-installed on the board. Obtain them as described in "Preparation" and "Code Location" below: if the board has network access, use `apt install` / `git clone` directly; if the board is offline, download them on a host, then push and install/compile them via adb. The example commands and results in this chapter use RDK S100 as the reference.
:::

</DocScope>

<DocScope products="RDK S600">

The RDK S600 GPU is Mali-G78AE, configured with 4 Compute Units and an operating frequency of 800 MHz. You can view GPU information with the following command:

```bash
cat /sys/class/misc/mali0/device/gpuinfo
```

:::note
Neither `glmark2-es2-wayland` nor `clpeak` is pre-installed on the board. Obtain them as described in "Preparation" and "Code Location" below: if the board has network access, use `apt install` / `git clone` directly; if the board is offline, download them on a host, then push and install/compile them via adb. The measured values on S600 are higher than the reference values given in this chapter.
:::

</DocScope>

## Preparation

1. Connect an HDMI monitor and enter the desktop environment (the rendering performance test requires graphical output):
   - On the login screen, click the small gear icon in the bottom-right corner and select the GNOME or Ubuntu (Wayland) session.
   - The program outputs to the monitor via HDMI, so you can visually observe the 3D GPU rendering effect.
2. Install the rendering test tool glmark2 (for the compute test tool clpeak, see [Code Location](#code-location)).

   Neither `glmark2-es2-wayland` nor `clpeak` is pre-installed on the board; install them over the network or obtain and compile the source code yourself. Choose the corresponding method depending on whether the board has network access:

   - **Method 1 (board online, recommended)**: Install directly on the board
     ```bash
     apt update
     apt install glmark2-es2-wayland -y
     ```
   - **Method 2 (board offline, host proxy)**: Download the deb on a host with network access, then push it to the board via adb for installation (dependencies such as `glmark2-data` and `libwayland-*` are already pre-installed in the image, so generally no additional downloads are needed):
     ```bash
     # Host (adb can reach the board)
     curl -fSL https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/pool/universe/g/glmark2/glmark2-es2-wayland_2023.01+dfsg-1build2_arm64.deb \
       -o glmark2-es2-wayland.deb
     adb push glmark2-es2-wayland.deb /tmp/
     # Board
     dpkg -i /tmp/glmark2-es2-wayland.deb
     ```

## Code Location

The board provides the clpeak patch and build instructions in `/app/chip_base_test/10_gpu_3d_test/clpeak/`:

```text
/app/chip_base_test/10_gpu_3d_test/
└── clpeak/
    ├── Readme.md
    └── 0001-feat-build-add-aarch64-toolchain-for-S100-cross-comp.patch
```

The patch adapts clpeak version 1.1.4: it adds `cmake/aarch64_toolchain.cmake` (specifying the board's native `aarch64-linux-gnu-gcc` and the OpenCL library path `/usr/hobot/lib/libOpenCL.so`), and limits the allocation upper bound of the bandwidth test to 64 MB to avoid runtime issues. The board has pre-installed `aarch64-linux-gnu-gcc`, `cmake`, OpenCL headers, and libraries, so you can compile natively on the board (no host cross-compilation is required).

Obtain the source code (choose one of two methods):

- **Method 1 (board online)**:
  ```bash
  cd /app/chip_base_test/10_gpu_3d_test/
  mkdir -p source && cd source
  git clone --branch 1.1.4 --depth 1 https://github.com/krrishnarraj/clpeak.git
  cd clpeak
  ```
- **Method 2 (board offline, host proxy)**: Download the 1.1.4 source package on a host with network access, push it to the board, and extract it
  ```bash
  # Host
  curl -fSL https://codeload.github.com/krrishnarraj/clpeak/tar.gz/refs/tags/1.1.4 -o clpeak-1.1.4.tar.gz
  adb push clpeak-1.1.4.tar.gz /tmp/
  # Board
  cd /app/chip_base_test/10_gpu_3d_test/
  mkdir -p source && cd source
  tar xzf /tmp/clpeak-1.1.4.tar.gz
  mv clpeak-1.1.4 clpeak
  cd clpeak
  ```

Apply the patch and compile and run on the board:

```bash
cp /app/chip_base_test/10_gpu_3d_test/clpeak/0001-feat-build-add-aarch64-toolchain-for-S100-cross-comp.patch ./
patch -p1 < 0001-feat-build-add-aarch64-toolchain-for-S100-cross-comp.patch
mkdir build && cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../cmake/aarch64_toolchain.cmake ..
make
./clpeak
```

## Usage

### Test Principle

3D GPU performance testing is mainly used to evaluate GPU performance under different computing and rendering workloads. For different GPU application scenarios, common tests can be divided into:

- OpenGL ES (rendering performance test): Test with glmark2 to evaluate the GPU's graphics rendering capability, such as geometry processing, texture fill, and shader performance.
- OpenCL (compute performance test): Test with clpeak to evaluate GPU performance in general-purpose computing (GPGPU) tasks, such as floating-point computation, memory bandwidth, and integer computation.

### Rendering Performance Testing Method

1. Follow [Preparation](#preparation) to install `glmark2-es2-wayland` and enter the desktop Wayland session.
2. Connect a monitor and enter the desktop environment
   - On the login screen, click the small gear icon in the bottom-right corner and select the GNOME or Ubuntu (Wayland) session
   - The program outputs to the monitor via HDMI, so you can visually observe the 3D GPU rendering effect
3. Run `glmark2-es2-wayland` in a desktop terminal

4. The following result is printed:

```bash
=======================================================
	glmark2 2021.02
=======================================================
	OpenGL Information
	GL_VENDOR:     ARM
	GL_RENDERER:   Mali-G78AE
	GL_VERSION:    OpenGL ES 3.2 v1.r50p0-00eac0.5cc01fb93091eb33e0f41313c0fa19a5
=======================================================
[build] use-vbo=false: FPS: 2490 FrameTime: 0.402 ms
[build] use-vbo=true: FPS: 2403 FrameTime: 0.416 ms
[texture] texture-filter=nearest: FPS: 2882 FrameTime: 0.347 ms
[texture] texture-filter=linear: FPS: 2648 FrameTime: 0.378 ms
[texture] texture-filter=mipmap: FPS: 2704 FrameTime: 0.370 ms
[shading] shading=gouraud: FPS: 2218 FrameTime: 0.451 ms
[shading] shading=blinn-phong-inf: FPS: 2339 FrameTime: 0.428 ms
[shading] shading=phong: FPS: 2211 FrameTime: 0.452 ms
[shading] shading=cel: FPS: 2292 FrameTime: 0.436 ms
[bump] bump-render=high-poly: FPS: 1530 FrameTime: 0.654 ms
[bump] bump-render=normals: FPS: 3052 FrameTime: 0.328 ms
[bump] bump-render=height: FPS: 3011 FrameTime: 0.332 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 2187 FrameTime: 0.457 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 826 FrameTime: 1.211 ms
[pulsar] light=false:quads=5:texture=false: FPS: 2928 FrameTime: 0.342 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 723 FrameTime: 1.383 ms
[desktop] effect=shadow:windows=4: FPS: 1914 FrameTime: 0.522 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 711 FrameTime: 1.406 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 684 FrameTime: 1.462 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 947 FrameTime: 1.056 ms
[ideas] speed=duration: FPS: 1532 FrameTime: 0.653 ms
[jellyfish] <default>: FPS: 1360 FrameTime: 0.735 ms
[terrain] <default>: FPS: 128 FrameTime: 7.812 ms
[shadow] <default>: FPS: 1909 FrameTime: 0.524 ms
[refract] <default>: FPS: 328 FrameTime: 3.049 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 3037 FrameTime: 0.329 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 2837 FrameTime: 0.352 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 3015 FrameTime: 0.332 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 2964 FrameTime: 0.337 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 2603 FrameTime: 0.384 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 2922 FrameTime: 0.342 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 2921 FrameTime: 0.342 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 2819 FrameTime: 0.355 ms
=======================================================
								  glmark2 Score: 2093
=======================================================
```

:::note
Because of GPU frequency/temperature, background load, compositor scheduling, and other factors, the FPS of each scene and the total score may fluctuate. Values measured in different runs or on different image versions (such as glmark2 2021.02 and 2023.01) may differ slightly, which is normal. Rely on actual measurements; the data in this chapter is for reference only.
:::

### Compute Performance Testing Method

1. Follow [Code Location](#code-location) to obtain the source code, apply the patch, and compile, then run:
	```sh
	cd /app/chip_base_test/10_gpu_3d_test/source/clpeak/build
	./clpeak
	```

2. The following result is printed:

	```sh
	Platform: ARM Platform
	Device: Mali-G78AE r0p1
		Driver version  : 3.0 (Linux ARM64)
		Compute units   : 2
		Clock frequency : 800 MHz

		Global memory bandwidth (GBPS)
		float   : 10.81
		float2  : 11.32
		float4  : 11.44
		float8  : 9.91
		float16 : 4.91

		Single-precision compute (GFLOPS)
		float   : 100.67
		float2  : 101.59
		float4  : 101.58
		float8  : 101.26
		float16 : 100.54

		Half-precision compute (GFLOPS)
		half   : 101.24
		half2  : 201.40
		half4  : 201.98
		half8  : 200.92
		half16 : 200.11

		No double precision support! Skipped

		Integer compute (GIOPS)
		int   : 25.53
		int2  : 25.53
		int4  : 25.53
		int8  : 25.53
		int16 : 25.54

		Integer compute Fast 24bit (GIOPS)
		int   : 25.52
		int2  : 25.53
		int4  : 25.54
		int8  : 25.53
		int16 : 25.53

		Integer char (8bit) compute (GIOPS)
		char   : 25.53
		char2  : 50.96
		char4  : 101.64
		char8  : 101.65
		char16 : 101.63

		Integer short (16bit) compute (GIOPS)
		short   : 25.53
		short2  : 50.97
		short4  : 50.98
		short8  : 50.99
		short16 : 50.96

		Transfer bandwidth (GBPS)
		enqueueWriteBuffer              : 13.01
		enqueueReadBuffer               : 13.02
		enqueueWriteBuffer non-blocking : 13.06
		enqueueReadBuffer non-blocking  : 13.04
		enqueueMapBuffer(for read)      : 21648.02
			memcpy from mapped ptr        : 13.06
		enqueueUnmap(after write)       : 31956.60
			memcpy to mapped ptr          : 12.89

		Kernel launch latency : 96.12 us
	```

:::note
Compute performance metrics (bandwidth GFLOPS/GIOPS, Kernel launch latency, etc.) may fluctuate with GPU frequency/temperature, DDR load, and the running environment. Values measured in different runs may differ slightly, which is normal. Rely on actual measurements; the data in this chapter is for reference only.
:::

## Expected Results

### Rendering Performance Metrics

Higher FPS (frames per second) values in the test results indicate better GPU performance in that test scenario. The test results are analyzed line by line below:

#### General Rendering Tests

| Test Item | FPS | Description |
|--------|-----|------|
| **use-vbo=false** | 2490 | Performance without VBO (Vertex Buffer Object); the measured frame rate in this scenario is slightly higher |
| **use-vbo=true** | 2403 | VBO (Vertex Buffer Object) enabled, reducing CPU-GPU interaction; the measured frame rate in this scenario is slightly lower than when VBO is disabled |
| **texture-filter=nearest/linear/mipmap** | 2648–2882 | Different texture sampling methods have minimal impact on performance, and all run efficiently |
| **shading=gouraud/phong/blinn-phong-inf/cel** | 2211–2339 | Shader switching causes slight performance differences |
| **bump-render=high-poly/normals/height** | 1530–3052 | Normal-mapping-related techniques show significant differences in performance |

#### Complex Computation Tests

| Test Item | FPS | Description |
|--------|-----|------|
| **effect2d (convolution kernel filtering)** | 2187 / 826 | Large convolution kernels in 2D image processing significantly affect performance |
| **desktop (window blur/shadow)** | 723 / 1914 | Blur and shadow effects impose quite different GPU loads |
| **buffer (large-scale data updates)** | 684 / 711 / 947 | Data update strategies significantly affect performance |
| **ideas (particle system)** | 1532 | Dynamic particle animation performs well |
| **jellyfish (jellyfish simulation)** | 1360 | Used to test GPU animation and complex deformation performance |
| **terrain (terrain rendering)** | 128 | High terrain complexity causes FPS to drop |
| **refract (refraction)** | 328 | Refraction ray simulation has a relatively high overhead |

#### Compute-Oriented Tests

| Test Item | FPS | Description |
|--------|-----|------|
| **conditionals (branching computation)** | 2837–3037 | The GPU handles conditional logic very efficiently |
| **function (fragment computation with increasing complexity)** | 2603–2964 | More complex shader functions cause performance to drop |
| **loop (loop computation)** | 2819–2922 | GPU loop execution capability is stable and strong |

- The score demonstrates the strong capability of Mali-G78AE in modern graphics rendering tasks under high-resolution scenarios, showing very high GPU floating-point computation and parallel processing performance in VBO, texture sampling, conditional logic, loop computation, and other aspects.

### Compute Performance Metrics

#### Memory Bandwidth (GBPS)

```bash
float   : 10.81
float2  : 11.32
float4  : 11.44
float8  : 9.91
float16 : 4.91
```

- Memory bandwidth first increases and then decreases as vector size grows; float4 has the highest bandwidth performance.
- Overall memory bandwidth performance is excellent, suitable for large-scale data throughput scenarios.

#### Single-Precision Compute Performance (GFLOPS)

```bash
float   : 100.67
float2  : 101.59
float4  : 101.58
float8  : 101.26
float16 : 100.54
```

- Single-precision performance remains stable across vector widths, indicating that the compute cores have good SIMD parallel capability.
- Exceeding 100 GFLOPS, the compute capability is far above the average level of embedded GPUs and is suitable for general graphics and compute tasks.

#### Half-Precision Compute Performance (GFLOPS)

```bash
half   : 101.24
half2  : 201.40
half4  : 201.98
half8  : 200.92
half16 : 200.11
```

- Half-precision compute performance is substantially higher than single-precision, with half4 and above all exceeding 200 GFLOPS.
- Very suitable for applications with high throughput requirements but low precision requirements, such as model inference and image preprocessing.

#### Integer Compute Performance (GIOPS)

```bash
int   : 25.53
int2  : 25.53
int4  : 25.53
int8  : 25.53
int16 : 25.54
```

- Integer compute performance is stable and does not scale with vector width.
- Suitable for logic, encryption, and indexing operations.

#### Byte and Short Integer Compute Performance (GIOPS)

```bash
char16 : 101.63
short16: 50.96
```

- 8-bit (char) integer performance reaches a peak of 101+ GIOPS, and 16-bit short integer performance is close to 51 GIOPS.
- The GPU is very efficient when processing 8-bit data such as image pixels.

#### Transfer Bandwidth (GBPS)

```bash
enqueueWriteBuffer              : 13.01
enqueueReadBuffer               : 13.02
enqueueWriteBuffer non-blocking : 13.06
enqueueReadBuffer non-blocking  : 13.04
enqueueMapBuffer(for read)      : 21648.02
  memcpy from mapped ptr        : 13.06
enqueueUnmap(after write)       : 31956.60
  memcpy to mapped ptr          : 12.89
```

- Bandwidth between the GPU and main memory performs well, with both read and write stable at 13 GBPS.
- It is recommended to make full use of non-blocking transfers and the Map/Unmap mechanism to improve overall performance.

#### Kernel Launch Latency

```bash
Kernel launch latency : 96.12 us
```

- Kernel launch latency is relatively high and may be affected by driver scheduling or the OpenCL runtime.
- It may cause a performance bottleneck for real-time computing applications (such as computer vision); reducing the number of Kernel calls is recommended.

## FAQ

1. Execution fails when running the rendering performance test
- Problem description: The error log is as follows

```bash
root@ubuntu:~#  glmark2-es2-wayland
Error: main: Could not initialize canvas
```

- Problem analysis: The system is not currently in a Wayland graphical session (for example, it is running from SSH/serial or another environment without display), so glmark2-es2-wayland cannot connect to the Wayland compositor and cannot initialize the canvas.
- Solution: Connect an HDMI monitor, select the GNOME or Ubuntu (Wayland) session on the login screen, log in, and run `glmark2-es2-wayland` in a desktop terminal.
