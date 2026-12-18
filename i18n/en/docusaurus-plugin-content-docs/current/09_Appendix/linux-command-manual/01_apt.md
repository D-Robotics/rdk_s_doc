---
sidebar_position: 1
title: "apt"
description: "Usage of the Linux command apt"
---

# apt

apt (Advanced Packaging Tool) is a Shell front-end package manager in Debian and Ubuntu.

The apt command provides commands to find, install, upgrade, and remove a single package, a group of packages, or even all packages. The commands are concise and easy to remember.

Running the apt command requires superuser (root) privileges.

## Syntax

```text
  apt [options] [command] [package ...]
```

- **options**: Optional. Options include -h (help), -y (answer "yes" to all prompts during installation), -q (do not display the installation process), and so on.
- **command**: The operation to perform.
- **package**: The name of the package to install.

## Options

Common options:

- `-h, --help`: Display help information.
- `-y, --yes`: Automatically answer "yes" to all prompts.
- `-q, --quiet`: Quiet mode, reducing output information.
- `-V, --version`: Display version information.
- `-s, --simulate/--no-act`: Simulate execution without actually modifying the system.
- `--no-install-recommends`: Do not install recommended dependency packages during installation.

## Common Commands

- Update the apt package source database: `sudo apt update`
- Upgrade installed packages: `sudo apt upgrade`
- List upgradeable packages and their version information: `apt list --upgradeable`
- Upgrade packages, removing packages that need to be updated before the upgrade: `sudo apt full-upgrade`
- Install a specified package: `sudo apt install <package_name>`
- Install multiple packages: `sudo apt install <package_1> <package_2> <package_3>`
- Display detailed package information, such as version number, installed size, and dependencies: `sudo apt show <package_name>`
- Remove a package: `sudo apt remove <package_name>`
- Clean up unused dependencies and library files: `sudo apt autoremove`
- Remove a package and its configuration files: `sudo apt purge <package_name>`
- Search for a package: `sudo apt search <package_name>`
- List all installed packages: `apt list --installed`

  Expected output (excerpt):

  ```text
  Listing...
  7zip/noble,now 23.01+dfsg-11 arm64 [installed]
  accountsservice/noble,now 23.13.9-2ubuntu6 arm64 [installed]
  acl/noble-updates,now 3.2.3-1build1.1 arm64 [installed]
  adduser/noble,now 3.137ubuntu1 all [installed]
  ...
  ```

- List version information of all installed packages: `apt list --all-versions`
