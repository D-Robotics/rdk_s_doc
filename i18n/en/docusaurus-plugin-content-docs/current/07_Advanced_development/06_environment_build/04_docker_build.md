---
title: "Build with Docker"
sidebar_position: 4
description: "Build RDK BSP with a Docker container"
---

# Build with Docker

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

Using a Docker container avoids installing the cross-compilation toolchain and dependencies on the host machine, providing a reproducible build environment.

## Prerequisites

- Docker installed on the host machine
- BSP source code obtained (see [Set up the development environment](./01_environment_build.md))

## Installing Docker

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker

# Add the current user to the docker group (no sudo needed)
sudo usermod -aG docker $USER
# Log out and back in for the change to take effect
```

## Building Inside the Container

```bash
# Pull the build image (Ubuntu 22.04 as an example)
docker pull ubuntu:22.04

# Start a container and mount the source root directory (rdk-gen)
docker run -it --name rdk-build \
  -v /path/to/rdk-gen:/workspace \
  ubuntu:22.04 /bin/bash

# Install dependencies inside the container (same list as the host, see Set up the development environment)
apt-get update
apt-get install -y build-essential make cmake libpcre3 libpcre3-dev bc bison \
  flex python3-numpy mtd-utils zlib1g-dev libgmp-dev \
  libdata-hexdumper-perl libncurses5-dev zip qemu-user-static ccache \
  curl repo git liblz4-tool apt-cacher-ng libssl-dev checkpolicy autoconf \
  android-sdk-libsparse-utils mtools parted dosfstools udev rsync multistrap whois

# Install the cross-compilation toolchain inside the container
# 5.3.0 and later (S100 and S600 share the gcc 13.2 toolchain):
curl -fO http://archive.d-robotics.cc/toolchain/arm-gnu-toolchain-13.2.Rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar -xvf arm-gnu-toolchain-13.2.Rel1-x86_64-aarch64-none-linux-gnu.tar.xz -C /opt
# Before 5.3.0, RDK S100 uses gcc 11.3 instead:
#   arm-gnu-toolchain-11.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz

# Build inside the container (the container runs as root by default, no sudo needed)
cd /workspace
./pack_image.sh
```

<DocScope products="RDK S100, RDK S600" versions=">= 5.3.0">

From 5.3.0, select the build variant first with `./lunch.sh <variant>` (for example `./lunch.sh s600_desktop_beta`); it repoints `build_params/current.conf`, which every build script reads.

</DocScope>

:::note Container Restart
`docker run --name rdk-build` creates a container with a fixed name. Running the same `docker run` again after exiting will report a name conflict. In that case, run `docker start -ai rdk-build` to re-enter, or run `docker rm rdk-build` first and then recreate it.
:::

## Build Artifacts

The build artifacts are located under `/workspace/out/` inside the container (`out/product/img_packages/` contains the system image, `out/product/deb_packages/` contains deb packages). After exiting the container, they are directly accessible in the host mount directory.

## FAQ

### Running docker run again reports a container name conflict

**Cause**: `docker run --name rdk-build` uses a fixed container name, and a container with the same name already exists.

**Solution**: run `docker start -ai rdk-build` to re-enter the original container, or run `docker rm rdk-build` first and then recreate it.

### Cross-compilation toolchain version mismatch

**Cause**: the command uses the wrong toolchain version for the platform or SDK version.

**Solution**: from 5.3.0 both RDK S100 and RDK S600 use `13.2.Rel1`; before 5.3.0, RDK S100 uses `11.3.rel1`. Adjust the download and extraction commands accordingly.

## Related Documentation

- [Set up the development environment](./01_environment_build.md)
- [BSP source directory structure](./02_bsp_source_layout.md)
- [RDK build system (rdk-gen)](./03_rdk_gen.md)
- [Build with Podman](./05_podman_build.md)
