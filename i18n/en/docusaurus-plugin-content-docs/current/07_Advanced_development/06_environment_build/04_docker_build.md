---
title: "Build with Docker"
sidebar_position: 4
description: "Build RDK BSP with a Docker container"
---

# Build with Docker

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

Use a Docker container to build RDK BSP without installing the cross-compilation toolchain and build dependencies on the host machine, giving you a reproducible build environment.

Set up the BSP build environment and run `pack_image.sh` to package the system image inside an Ubuntu container. This is suitable for reusing the same build environment across multiple machines or avoiding polluting the host with build dependencies. Build artifacts are generated directly in the host source directory, and the environment is reusable and can be rebuilt at any time.

**Target audience**: Mode 3 deep-customization developers (commercial customers / deep teams) — R&D engineers who want to set up a reproducible BSP build environment in a container.

**Prerequisites**: an x86_64 host machine (Ubuntu 22.04, 16 GB or more memory, 50 GB or more disk); Docker Engine 20.10 or later installed; BSP source code obtained (root directory named `rdk-gen`, see [Set up the Development Environment](./01_environment_build.md)); the host can access `archive.d-robotics.cc` and Docker Hub, or a registry mirror has been configured.

**Relationship with other modules**: this page is the containerized alternative to native host builds ([Set up the Development Environment](./01_environment_build.md)); for build script usage, see [Build System Development Guide (rdk-gen)](./03_rdk_gen.md); for a daemonless alternative, see [Build with Podman](./05_podman_build.md).

## Procedure

### Step 1: Install Docker Engine

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

To run `docker` commands as a regular user, add the current user to the `docker` group:

```bash
sudo usermod -aG docker $USER
# Log out of the current session and log back in for the group change to take effect
```

Verify the installation:

```bash
docker --version
```

Expected output (the version number may differ):

```text
Docker version 24.0.7, build afdd53b
```

:::info Note
`docker.io` comes from the Ubuntu distribution repository, and its version is usually older than the official Docker repository. To get a newer version, refer to [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) to configure the official APT repository and then install `docker-ce`.
:::

### Step 2: Confirm that arm64 binfmt is registered

`pack_image.sh` chroots into the arm64 root filesystem and runs deb package installation scripts there. The host kernel must have the `qemu-aarch64` binfmt handler registered; otherwise, chroot reports `Exec format error`.

binfmt registration is stored in the kernel's `binfmt_misc` and takes effect globally for all containers on the host. First check whether it is registered:

```bash
ls /proc/sys/fs/binfmt_misc/
```

- If the list contains `qemu-aarch64`: it is registered; go directly to step 3.
- If the list does not contain `qemu-aarch64`: run the following command to register it. The image is used only for registration and is automatically deleted after execution.

```bash
sudo docker run --privileged --rm tonistiigi/binfmt --install arm64
```

Run `ls /proc/sys/fs/binfmt_misc/` again; if `qemu-aarch64` appears in the list, registration succeeded.

:::tip Tip
If `qemu-user-static` is already installed on the host (see the dependency list in [Set up the Development Environment](./01_environment_build.md)), binfmt is usually registered by the package, and you can skip this step. If you cannot pull `tonistiigi/binfmt`, you can also run `sudo apt install -y qemu-user-static binfmt-support` to complete registration.
:::

### Step 3: Pull the build image

```bash
docker pull ubuntu:22.04
```

Last line of expected output:

```text
Status: Downloaded newer image for ubuntu:22.04
```

### Step 4: Start the build container

Mount the source root directory `rdk-gen` into `/workspace` in the container:

```bash
docker run -it --privileged --name rdk-build \
  -v /path/to/rdk-gen:/workspace \
  ubuntu:22.04 /bin/bash
```

Command parameter description:

| Parameter | Purpose |
| --- | --- |
| `--privileged` | Grants the container privileges; `pack_image.sh` needs to create loop devices, mount partitions, and chroot |
| `--name rdk-build` | Fixed container name for later reuse with `docker start -ai rdk-build` |
| `-v /path/to/rdk-gen:/workspace` | Mounts the host source directory into the container, so build artifacts are written directly back to the host |
| `ubuntu:22.04 /bin/bash` | Starts the container from the Ubuntu 22.04 image and enters an interactive shell |

After the container starts successfully, the prompt changes to the root prompt inside the container:

```text
root@2f3a1c9b8d7e:/#
```

:::warning Warning
`--privileged` exposes all devices and kernel capabilities of the host; use it only when building trusted source code. Do not keep the container running long-term on a shared build machine.
:::

### Step 5: Install build dependencies inside the container

The container runs as root, so `sudo` is not needed. The dependency list is the same as for host builds; see "Installing Dependency Packages" in [Set up the Development Environment](./01_environment_build.md):

```bash
apt-get update
apt-get install -y build-essential make cmake libpcre3 libpcre3-dev bc bison \
  flex python3-numpy mtd-utils zlib1g-dev libgmp-dev \
  libdata-hexdumper-perl libncurses5-dev zip qemu-user-static ccache \
  curl repo git liblz4-tool apt-cacher-ng libssl-dev checkpolicy autoconf \
  android-sdk-libsparse-utils mtools parted dosfstools udev rsync multistrap whois
```

:::note Note
Dependencies and the toolchain inside the container are valid only for the container's lifetime. Reuse the container with `docker start -ai rdk-build`; if you run `docker rm rdk-build`, you need to repeat steps 4 to 6.

If you later need to build the kernel (`mk_kernel.sh`) or deb packages (`mk_debs.sh`), you also need to install the Python dependencies as described in [Set up the Development Environment](./01_environment_build.md).
:::

### Step 6: Install the cross-compilation toolchain inside the container

The toolchain must be extracted and installed into the `/opt` directory; the `mk_kernel.sh` hardcodes `CROSS_COMPILE` to point to this path. The following commands are executed inside the container, which runs as root, so `sudo` is not needed.

<DocScope products="RDK S100, RDK S600" versions=">= 5.3.0">

RDK S100 and RDK S600 share the same source code and both use the gcc 13.2 toolchain:

```bash
curl -fO http://archive.d-robotics.cc/toolchain/arm-gnu-toolchain-13.2.Rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar -xvf arm-gnu-toolchain-13.2.Rel1-x86_64-aarch64-none-linux-gnu.tar.xz -C /opt
```

Verify the installation: if the path of `aarch64-none-linux-gnu-gcc` in the toolchain can be printed, the installation succeeded:

```bash
ls /opt/arm-gnu-toolchain-13.2.Rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc
```

</DocScope>

<DocScope products="RDK S100" versions="< 5.3.0">

RDK S100 uses the gcc 11.3 toolchain:

```bash
curl -fO http://archive.d-robotics.cc/toolchain/arm-gnu-toolchain-11.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar -xvf arm-gnu-toolchain-11.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz -C /opt
```

```bash
ls /opt/arm-gnu-toolchain-11.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc
```

</DocScope>

<DocScope products="RDK S600" versions="< 5.3.0">

RDK S600 uses the gcc 13.2 toolchain:

```bash
curl -fO http://archive.d-robotics.cc/toolchain/arm-gnu-toolchain-13.2.Rel1-x86_64-aarch64-none-linux-gnu.tar.xz
tar -xvf arm-gnu-toolchain-13.2.Rel1-x86_64-aarch64-none-linux-gnu.tar.xz -C /opt
```

```bash
ls /opt/arm-gnu-toolchain-13.2.Rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc
```

</DocScope>

Expected output: the file path is printed, with no `No such file or directory` error.

### Step 7: Build the system image inside the container

<DocScope products="RDK S100, RDK S600" versions=">= 5.3.0">

Before building, you must first select a build version; `./lunch.sh` points `build_params/current.conf` to the selected configuration, and the script reports an error directly if no version is selected. Kernel and deb package builds read the same symbolic link.

```bash
cd /workspace

# First select the build version: SoC, image type, release or beta
./lunch.sh

# Build the complete system image online; samplefs and deb packages are downloaded automatically
./pack_image.sh
```

</DocScope>

<DocScope products="RDK S100, RDK S600" versions="< 5.3.0">

```bash
cd /workspace

# Build the complete system image online; samplefs and deb packages are downloaded automatically
./pack_image.sh
```

</DocScope>

Other common build modes:

```bash
# Only set up the deb build environment, without packaging the image
./pack_image.sh -p

# Offline build, using the existing deb packages under out/product/deb_packages
./pack_image.sh -l

# Specify a board-level configuration file
./pack_image.sh -c build_params/ubuntu-22.04_desktop_rdk-s100_release.conf
```

Expected result: the command finishes with no `[ERROR]` in the output, and a `*.img` system image is generated under `out/product/img_packages/`.

:::note Note
The first online build needs to download samplefs and deb packages from `archive.d-robotics.cc`; make sure the container has network access. Download time depends on bandwidth.
:::

### Step 8: Retrieve build artifacts on the host

`/workspace` is the mount point of the host source directory, so no extra copy is needed for build artifacts:

```bash
# Run on the host
ls -lh /path/to/rdk-gen/out/product/img_packages/*.img
```

The container runs as root, so newly created files are owned by `root` on the host. To change ownership back to the current user:

```bash
sudo chown -R $USER:$USER /path/to/rdk-gen/out
```

## Verification

| Check Item | Command | Success Criteria |
| --- | --- | --- |
| arm64 binfmt is registered | `ls /proc/sys/fs/binfmt_misc/` | `qemu-aarch64` is in the list |
| Build container exists | `docker ps -a` | `rdk-build` is in the list |
| System image is generated | `ls -lh /path/to/rdk-gen/out/product/img_packages/` | `*.img` exists, with a size comparable to the total size of rootfs and deb packages (usually GB-level) |

After the image is generated, see [System Flashing](../../01_Quick_start/03_install_os_and_setup/01_instruction.md) for the flashing method.

## FAQ

### `Exec format error` or `/bin/bash: not found` during chroot

**Cause**: the host kernel has not registered the `qemu-aarch64` binfmt handler, so programs in the arm64 root filesystem cannot run inside the container.

**Solution**: register arm64 binfmt as described in step 2, then run `ls /proc/sys/fs/binfmt_misc/` to confirm that `qemu-aarch64` appears in the list.

### `Operation not permitted` or `mount: permission denied` during the build

**Cause**: `pack_image.sh` needs to create loop devices and mount partitions, but the container has not been granted privileges.

**Solution**: delete the current container and restart it with `--privileged` (see step 4).

```bash
docker rm rdk-build
docker run -it --privileged --name rdk-build \
  -v /path/to/rdk-gen:/workspace ubuntu:22.04 /bin/bash
```

### Running `docker run` again reports a container name conflict

**Cause**: `--name rdk-build` uses a fixed container name, and a container with the same name already exists.

**Solution**: run `docker start -ai rdk-build` to re-enter the original container; or run `docker rm rdk-build` first and then recreate it.

### `permission denied while trying to connect to the Docker daemon socket`

**Cause**: the current user is not in the `docker` group, or did not log in again after being added to the `docker` group.

**Solution**: run `sudo usermod -aG docker $USER`, then log out of the current session and log back in; you can also temporarily run `docker` commands with `sudo`.

### `Cannot connect to the Docker daemon`

**Cause**: the Docker daemon is not running.

**Solution**:

```bash
sudo systemctl start docker
sudo systemctl status docker
```

### S600 cross-compilation toolchain version mismatch

**Cause**: the commands use the S100 toolchain version `11.3.rel1`.

**Solution**: replace `11.3.rel1` in the toolchain download and extraction commands with `13.2.Rel1` (RDK S600).
