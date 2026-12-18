---
sidebar_position: 9
title: "Kernel Headers"
description: "Kernel Headers"
---

# Kernel Headers

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

If you need to compile kernel modules or similar code on the development board, you must install the Linux kernel headers. These header files contain various constant definitions, macro definitions, function interface definitions, and data structure definitions of the Linux kernel, and are dependencies required to compile kernel module code.

**Target audience**: Mode 3 deep-customization developers — driver or kernel engineers who need to compile and load kernel modules on the board.

**Prerequisites**: RDK OS is flashed and you can log in to the board; the board can access the internet (to install dependencies via apt).

**Relationship with other modules**: The kernel headers are a prerequisite for [Applying the Real-Time Kernel](./08_realtime_kernel.md) and third-party driver module compilation; module development and signing are described below, and kernel debugging is described in [Introduction to Linux Debugging Features](./10_kernel_debug.md).

## Environment Support

- Products supported: RDK S100, RDK S600 (both based on the Linux 6.1 kernel).
- Header package: `linux-headers-6.1.158-rt58` (the version varies with the system release; refer to `uname -r`).

## Installation

You can install the kernel headers and kernel compilation dependencies with the following commands.

```bash
sudo apt update
sudo apt install linux-headers-6.1.158-rt58
sudo apt install bison flex
```
After the commands run successfully, the kernel headers will be installed in the `/usr/src` directory
```bash
sunrise@ubuntu:~$ ls /usr/src/linux-headers-$(uname -r)
Documentation  Makefile        arch   crypto   include   ipc     mm    samples   sound  virt
Kbuild         Module.symvers  block  drivers  init      kernel  net   scripts   tools
Kconfig        System.map      certs  fs       io_uring  lib     rust  security  usr
```

:::warning
Please **do not** run the `make clean` command in the `/usr/src/linux-headers-$(uname -r)` directory, as this will break the kernel module compilation environment on the board;
if you have executed `make clean`, please reinstall the `linux-headers-6.1.158-rt58` package to restore the environment.
:::

## Usage Example
### Hello World Kernel Module
We use the development of a simple `Hello World` kernel module to introduce how to use the kernel headers. The steps are summarized as follows:

1. Prepare the program code, taking the build path `${HOME}/test_ko` of the `sunrise` user as an example
2. Write a Makefile to compile the driver module
3. Sign the driver module
4. Test loading and unloading the module
5. (Optional) Configure automatic loading at boot

#### Writing the Hello World Kernel Module
Open your preferred editor (such as VIM), create a file `hello.c`, and enter the following content:
```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Your Name");
MODULE_DESCRIPTION("Simple Hello World kernel module");

static int __init hello_init(void)
{
	printk(KERN_INFO "Hello, World! Kernel module loaded.\n");
	return 0;
}

static void __exit hello_exit(void)
{
	printk(KERN_INFO "Goodbye, World! Kernel module unloaded.\n");
}

module_init(hello_init);
module_exit(hello_exit);

```
When the module is loaded, it prints `Hello, World!`; when the module is unloaded, it prints `Goodbye, World!`.

#### Writing the Makefile
Open your preferred editor (such as VIM), create a file `Makefile`, and enter the following content:
```makefile
ifneq ($(KERNELRELEASE),)
obj-m := hello.o
else
KERN_VER ?= $(shell uname -r)

KERN_DIR ?= /lib/modules/$(KERN_VER)/build

PWD := $(shell pwd)

.PHONY := all prepare clean

all: prepare
$(MAKE) -C $(KERN_DIR) M=$(PWD) modules
	$(MAKE) -C $(KERN_DIR) KERNELRELEASE=$(KERN_VER) M=$(PWD) modules_install

prepare:
	$(MAKE) -C $(KERN_DIR) prepare

clean:
	$(MAKE) -C $(KERN_DIR) M=$(PWD) clean

endif
```
- `PWD` specifies the source code path, that is, the path of hello.c;
- `KERN_DIR` specifies the kernel source path;
- `KERNELRELEASE` is a variable defined in the top-level Makefile of the kernel source, generally used to determine whether the current compilation is under the `Kbuild` framework;
- Invoke the kernel's native `prepare` target to prepare the tools required for compiling and installing kernel modules;
- Invoke the kernel's native `modules` target to compile the kernel module;
- Invoke the kernel's native `modules_install` target to sign and install the compiled kernel module into the system module directory.

After saving the `Makefile`, run the `make` command to compile the module and generate the `hello.ko` file.
```bash
sunrise@ubuntu:~/test_ko$ sudo make
make -C /lib/modules/6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c/build prepare
make[1]: Entering directory '/usr/src/linux-headers-6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c'
  SYNC    include/config/auto.conf.cmd
  HOSTCC  scripts/basic/fixdep
  HOSTCC  scripts/kconfig/conf.o
  HOSTCC  scripts/kconfig/confdata.o
  HOSTCC  scripts/kconfig/expr.o
  LEX     scripts/kconfig/lexer.lex.c
  YACC    scripts/kconfig/parser.tab.[ch]
  HOSTCC  scripts/kconfig/lexer.lex.o
  HOSTCC  scripts/kconfig/menu.o
  HOSTCC  scripts/kconfig/parser.tab.o
  HOSTCC  scripts/kconfig/preprocess.o
  HOSTCC  scripts/kconfig/symbol.o
  HOSTCC  scripts/kconfig/util.o
  HOSTLD  scripts/kconfig/conf
  HOSTCC  scripts/dtc/dtc.o
  HOSTCC  scripts/dtc/flattree.o
  HOSTCC  scripts/dtc/fstree.o
  HOSTCC  scripts/dtc/data.o
  HOSTCC  scripts/dtc/livetree.o
  HOSTCC  scripts/dtc/treesource.o
  HOSTCC  scripts/dtc/srcpos.o
  HOSTCC  scripts/dtc/checks.o
  HOSTCC  scripts/dtc/util.o
  LEX     scripts/dtc/dtc-lexer.lex.c
  YACC    scripts/dtc/dtc-parser.tab.[ch]
  HOSTCC  scripts/dtc/dtc-lexer.lex.o
  HOSTCC  scripts/dtc/dtc-parser.tab.o
  HOSTLD  scripts/dtc/dtc
  HOSTCC  scripts/dtc/libfdt/fdt.o
  HOSTCC  scripts/dtc/libfdt/fdt_ro.o
  HOSTCC  scripts/dtc/libfdt/fdt_wip.o
  HOSTCC  scripts/dtc/libfdt/fdt_sw.o
  HOSTCC  scripts/dtc/libfdt/fdt_rw.o
  HOSTCC  scripts/dtc/libfdt/fdt_strerror.o
  HOSTCC  scripts/dtc/libfdt/fdt_empty_tree.o
  HOSTCC  scripts/dtc/libfdt/fdt_addresses.o
  HOSTCC  scripts/dtc/libfdt/fdt_overlay.o
  HOSTCC  scripts/dtc/fdtoverlay.o
  HOSTLD  scripts/dtc/fdtoverlay
  HOSTCC  scripts/kallsyms
  HOSTCC  scripts/sorttable
  HOSTCC  scripts/asn1_compiler
  HOSTCC  scripts/sign-file
  UPD     include/config/kernel.release
  UPD     include/generated/utsrelease.h
  UPD     include/generated/compile.h
  GEN     arch/arm64/include/generated/asm/cpucaps.h
  GEN     arch/arm64/include/generated/asm/sysreg-defs.h
  CC      scripts/mod/empty.o
  HOSTCC  scripts/mod/mk_elfconfig
  MKELF   scripts/mod/elfconfig.h
  HOSTCC  scripts/mod/modpost.o
  CC      scripts/mod/devicetable-offsets.s
  UPD     scripts/mod/devicetable-offsets.h
  HOSTCC  scripts/mod/file2alias.o
  HOSTCC  scripts/mod/sumversion.o
  HOSTLD  scripts/mod/modpost
  CALL    scripts/checksyscalls.sh
  CHKSHA1 include/linux/atomic/atomic-arch-fallback.h
  CHKSHA1 include/linux/atomic/atomic-instrumented.h
  CHKSHA1 include/linux/atomic/atomic-long.h
  LD      arch/arm64/kernel/vdso/vdso.so.dbg
  VDSOSYM include/generated/vdso-offsets.h
  OBJCOPY arch/arm64/kernel/vdso/vdso.so
make[1]: Leaving directory '/usr/src/linux-headers-6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c'
make -C /lib/modules/6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c/build M=/home/sunrise/test_ko modules
make[1]: Entering directory '/usr/src/linux-headers-6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c'
  CC [M]  /home/sunrise/test_ko/hello.o
  MODPOST /home/sunrise/test_ko/Module.symvers
  CC [M]  /home/sunrise/test_ko/hello.mod.o
  LD [M]  /home/sunrise/test_ko/hello.ko
make[1]: Leaving directory '/usr/src/linux-headers-6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c'
make -C /lib/modules/6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c/build KERNELRELEASE=6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c M=/home/sunrise/test_ko modules_install
make[1]: Entering directory '/usr/src/linux-headers-6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c'
  INSTALL /lib/modules/6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c/extra/hello.ko
  SIGN    /lib/modules/6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c/extra/hello.ko
  DEPMOD  /lib/modules/6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c
make[1]: Leaving directory '/usr/src/linux-headers-6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c'
```

:::info
- The kernel version shown in the output above varies with the release;
- For more information about compiling kernel modules, see: [Linux Kernel Doc | Building External Modules](https://kernel.org/doc/html/v6.1/kbuild/modules.html).
:::

#### Module Signing

:::note
Module signing is required only for older versions. Module signature verification has been removed starting from 5.1.1 for RDK S600 and from 4.1.0 for RDK S100, and drivers are not signed by default. `.ko` files compiled on newer versions can be loaded directly without signing. The following signing steps apply only to older versions.
:::

<DocScope products="RDK S600" versions="< 5.1.1">

The compiled driver module file has already been automatically signed via `modules_install`. If you want to sign it manually, run the following commands:

```bash
# Create a signing script.
sunrise@ubuntu:~/test_ko#
cat << EOF > drobot-sign-file.sh
#!/bin/bash

signing_ko=\$1
output_f=\$2

if [ ! -f "\${signing_ko}" ];then
	echo "\${signing_ko} not found!"
	exit 1
fi

module_build_dir=/lib/modules/\$(uname -r)/build

signing_algo=\$(cat \${module_build_dir}/.config | grep -w CONFIG_MODULE_SIG_HASH | awk -F '=' '{print \$2}' | tr -d '"')
signing_key_name=\$(cat \${module_build_dir}/.config | grep -w CONFIG_MODULE_SIG_KEY | awk -F '=' '{print \$2}' | tr -d '"')

signing_key_f=\${module_build_dir}/\${signing_key_name}
signing_key_x509_f=\${module_build_dir}/certs/signing_key.x509

if [ -z "\${output_f}" ];then
	echo -n "Saving signed module to \${signing_ko} ..."
else
	echo -n "Saving signed module to \${output_f} ..."
fi

\${module_build_dir}/scripts/sign-file \${signing_algo} \${signing_key_f} \${signing_key_x509_f} \${signing_ko} \${output_f}

echo "Done!"
EOF

sunrise@ubuntu:~/test_ko# chmod +x ./drobot-sign-file.sh
sunrise@ubuntu:~/test_ko# ./drobot-sign-file.sh hello.ko
Saving signed module to hello.ko ...Done!
```

If you load the driver module file without signing it, the following error is reported:

```text
ERROR: could not insert module hello.ko: Required key not available
```

</DocScope>

<DocScope products="RDK S100" versions="< 4.1.0">

The compiled driver module file has already been automatically signed via `modules_install`. If you want to sign it manually, run the following commands:

```bash
# Create a signing script.
sunrise@ubuntu:~/test_ko#
cat << EOF > drobot-sign-file.sh
#!/bin/bash

signing_ko=\$1
output_f=\$2

if [ ! -f "\${signing_ko}" ];then
	echo "\${signing_ko} not found!"
	exit 1
fi

module_build_dir=/lib/modules/\$(uname -r)/build

signing_algo=\$(cat \${module_build_dir}/.config | grep -w CONFIG_MODULE_SIG_HASH | awk -F '=' '{print \$2}' | tr -d '"')
signing_key_name=\$(cat \${module_build_dir}/.config | grep -w CONFIG_MODULE_SIG_KEY | awk -F '=' '{print \$2}' | tr -d '"')

signing_key_f=\${module_build_dir}/\${signing_key_name}
signing_key_x509_f=\${module_build_dir}/certs/signing_key.x509

if [ -z "\${output_f}" ];then
	echo -n "Saving signed module to \${signing_ko} ..."
else
	echo -n "Saving signed module to \${output_f} ..."
fi

\${module_build_dir}/scripts/sign-file \${signing_algo} \${signing_key_f} \${signing_key_x509_f} \${signing_ko} \${output_f}

echo "Done!"
EOF

sunrise@ubuntu:~/test_ko# chmod +x ./drobot-sign-file.sh
sunrise@ubuntu:~/test_ko# ./drobot-sign-file.sh hello.ko
Saving signed module to hello.ko ...Done!
```

If you load the driver module file without signing it, the following error is reported:

```text
ERROR: could not insert module hello.ko: Required key not available
```

</DocScope>

#### Loading the Module

Load the ko: `modprobe hello`
```bash
sunrise@ubuntu:~/test_ko# sudo modprobe hello
```

Check whether the ko is loaded: `lsmod | grep hello`
```bash
sunrise@ubuntu:~/test_ko# lsmod | grep hello
hello                  262144  0
```

Unload the ko: `modprobe -r hello`
```bash
sunrise@ubuntu:~/test_ko# sudo modprobe -r  hello
[ 3136.909409] Goodbye, World!
```

Run the command `dmesg` to view the kernel messages as follows:
```bash
sunrise@ubuntu:~/test_ko$ dmesg | tail -n 2
[  525.710661] Hello, World! Kernel module loaded.
[  612.716435] Goodbye, World! Kernel module unloaded.
```

#### Configuring Automatic Loading at Boot

Create a configuration file with the `conf` extension in the `/lib/modules-load.d` directory, for example `hello.conf`. Add the names of the modules to load automatically to the configuration file (module names do not need the `.ko` extension). For example, to load `hello.ko` automatically, write a line `hello`. If multiple modules need to be loaded, one configuration file can contain multiple auto-loaded modules, one module name per line. You can easily create and configure the file with the following command:
```bash
sudo echo hello > /lib/modules-load.d/hello.conf
```

### Example of Compiling a Third-Party Kernel Driver Module
:::info
**Disclaimer**:

- D-Robotics assumes no development or maintenance responsibility of any kind for any third-party driver modules.

- D-Robotics is not responsible for any problems caused by running third-party source code on the D-Robotics platform.
:::

#### PCAN
1. Make sure your RDK development board is connected to the internet and can access the PCAN official website. For example, use the `ping peak-system.com` command. Sample input is as follows:
    ```shell
    sunrise@ubuntu:~$ ping peak-system.com -c 5
    PING peak-system.com (37.202.3.222) 56(84) bytes of data.
    64 bytes from r2096.agenturserver.it (37.202.3.222): icmp_seq=1 ttl=45 time=280 ms
    64 bytes from r2096.agenturserver.it (37.202.3.222): icmp_seq=3 ttl=45 time=279 ms
    64 bytes from r2096.agenturserver.it (37.202.3.222): icmp_seq=4 ttl=45 time=278 ms
    64 bytes from r2096.agenturserver.it (37.202.3.222): icmp_seq=5 ttl=45 time=277 ms

    --- peak-system.com ping statistics ---
    5 packets transmitted, 4 received, 20% packet loss, time 4024ms
    rtt min/avg/max/mdev = 277.180/278.460/280.280/1.152 ms
    ```
2. According to the official `peak-system` documentation, download the `pcan-kernel-version.sh` script and confirm the driver version to download:
    ```shell
    # Download pcan-kernel-version.sh
    wget https://www.peak-system.com/fileadmin/media/linux/files/pcan-kernel-version.sh.tar.gz
    # Extract script
    tar -xzf pcan-kernel-version.sh.tar.gz
    # Run the script
    ./pcan-kernel-version.sh
    ```
    :::info
    D-Robotics RDK S100/S600 series only support Linux kernel version 6.1.
    :::
3. Download the PCAN driver
    ```shell
    # Depending on the actual internet environment, the download may take minutes to hours
    wget --content-disposition https://www.peak-system.com/quick/PCAN-Linux-Driver
    ```
    - The `--content-disposition` option: changes the filename saved locally to match the server pointed to by the link;
4. Extract the PCAN driver archive. Here we take PCAN driver version "8.20.0" released on 2025-08-16 as an example; please modify the command according to the actual file downloaded.
    ```shell
    tar -xzf peak-linux-driver-8.20.0.tar.gz
    ```
5. Compile the driver:

    ```shell
    # Install local module build prerequisites
    sudo apt install flex bison -y

    # Install PCAN driver prerequisites
    sudo apt install libpopt-dev -y

    # Setup local module build environment
    sudo make -C /usr/src/linux-headers-$(uname -r) prepare

    # Build PCAN Driver modules
    cd peak-linux-driver-8.20.0
    make

    # Install PCAN drivers and libraries
    sudo make install
    ```
6. Sign and use the PCAN driver. The following example uses PCAN driver version 8.20.0; in this version, the PCAN driver module is installed by default to the path `/lib/modules/6.1.158-rt58/misc/`. Signing is required only for older versions; on newer versions drivers are not signed by default, so you can directly perform step 3:
     1. Refer to the [Module Signing](#module-signing) section to create the script;
     2. Execute the signing command:
        ```shell
        # Sign file
        sudo bash drobot-sign-file.sh /lib/modules/6.1.158-rt58/misc/pcan.ko
        ```
     3. Use the PCAN driver:
        ```shell
        # Insert PCAN driver
        sudo insmod /lib/modules/6.1.158-rt58/misc/pcan.ko
        ```

## FAQ

### Module Compilation Fails After Accidentally Running make clean

**Cause**: Running `make clean` in the `/usr/src/linux-headers-$(uname -r)` directory broke the on-board kernel module compilation environment.

**Solution**: Reinstall the `linux-headers-6.1.158-rt58` package to restore the environment (subject to `uname -r`).

### "Required key not available" Error When Loading a Module

**Cause**: The driver module is not signed, while module signature verification is enabled on the board (older versions only; see the version note in [Module Signing](#module-signing)).

**Solution**: Sign the `.ko` file as described in the "Module Signing" section, then load it via `modprobe` or `insmod`.
