---
title: "Build with Podman"
sidebar_position: 5
description: "Build RDK BSP with a Podman container"
---

# Build with Podman

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

Podman is an alternative to Docker. It is daemonless and runs as a non-root user by default, providing better security. The build workflow is basically the same as Docker.

**Target audience**: Mode 3 deep-customization developers — R&D engineers who want to set up a reproducible BSP build environment in a daemonless container.

**Prerequisites**: Podman is installed on the host machine; the BSP source code has been obtained (see [Set up the Development Environment](./01_environment_build.md)).

**Relationship with other modules**: this page is the daemonless alternative to [Build with Docker](./04_docker_build.md); the build process and dependencies are the same.

## Environment Preparation

- Podman is installed on the host machine
- BSP source code has been obtained (see [Set up the Development Environment](./01_environment_build.md))

## Installing Podman

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y podman
```

## Building Inside the Container

```bash
# Pull the build image
podman pull docker.io/ubuntu:22.04

# Start a container and mount the source root directory (rdk-gen)
podman run -it --name rdk-build \
  -v /path/to/rdk-gen:/workspace:Z \
  docker.io/ubuntu:22.04 /bin/bash

# Install dependencies and the cross-compilation toolchain inside the container (same as Docker, see Build with Docker)

# Build inside the container (in rootless mode, writing to /opt and mounts require proper permissions)
cd /workspace
```

<DocScope products="RDK S100, RDK S600" versions=">= 5.3.0">

S100 and S600 share the same source code. Before running `pack_image.sh`, you must first select a build version; `./lunch.sh` points `build_params/current.conf` to the selected conf, and the script reports an error directly if no version is selected.

```bash
# First select the build version: SoC, image type, release or beta
./lunch.sh
./pack_image.sh
```

</DocScope>

<DocScope products="RDK S100, RDK S600" versions="< 5.3.0">

```bash
./pack_image.sh
```

</DocScope>

:::note Rootless Mode and /opt
In rootless mode, `/opt` inside the container may not be writable, while the cross-compilation toolchain is installed to `/opt` by default. If you encounter permission errors, switch to rootful mode (run `sudo podman run`), or install the toolchain to a writable path inside the container.
:::

:::tip :Z Label
Under SELinux, the mounted directory must add the `:Z` label, otherwise it cannot be accessed inside the container.
:::

## Differences from Docker

| Aspect | Docker | Podman |
| --- | --- | --- |
| Daemon | Requires dockerd | No daemon needed |
| Root privileges | Runs as root by default | Supports rootless |
| Command compatibility | `docker` | `podman` (alias docker=podman for compatibility) |
| Image format | OCI | OCI (compatible with Docker Hub) |

## FAQ

### /opt is not writable in rootless mode

**Cause**: the cross-compilation toolchain is installed to `/opt` by default, and `/opt` may not be writable inside the rootless container.

**Solution**: run the container in rootful mode (`sudo podman run`), or install the toolchain to a writable path inside the container.

### Container cannot access the mount directory in an SELinux environment

**Cause**: SELinux restricts the container's access to mounted volumes.

**Solution**: add the `:Z` flag when mounting the directory (e.g. `-v /path/to/rdk-gen:/workspace:Z`).
