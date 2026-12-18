---
sidebar_position: 2
title: "EtherCAT"
description: "EtherCAT master usage guide for RDK S100/S600: IgH software stack, Native/Generic drivers, master NIC configuration, and slave debugging"
---

# EtherCAT

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

:::warning
Using the EtherCAT protocol requires system version V4.0.4 or later.
:::

## Overview

EtherCAT is a real-time industrial Ethernet protocol based on standard Ethernet. The RDK platform supports two EtherCAT driver modes, Native (hobot) and Generic, and supports using eth0 or eth1 as the EtherCAT master.

<DocScope products="RDK S100">
RDK S100 V4.0.7 and later versions use the Native (hobot) EtherCAT driver by default, rather than the Generic driver.
</DocScope>

<DocScope products="RDK S600">
RDK S600 V5.1.0 and later versions use the Native (hobot) EtherCAT driver by default, rather than the Generic driver.
</DocScope>

**Intended audience**: Mode 3 deeply customized developers (commercial customers/deep teams) — BSP/driver engineers who need to deploy an EtherCAT master, switch driver modes, or debug slaves.

**Prerequisites**: A system version that supports EtherCAT has been flashed and you can log in to the board; you understand the basics of the EtherCAT master (igh) and network configuration.

**Relationship with other modules**: This driver depends on the Ethernet controller, see "[Ethernet](./01_ethernet.md)"; for the MCU-side master, see "EtherCAT User Manual (MCU Side)"; using the EtherCAT protocol requires system version V4.0.4 or later.

## Terminology

| Abbreviation | Full English Name | Description |
| ------ | -------- | -------- |
| EtherCAT | Ethernet for Control Automation Technology | Real-time industrial Ethernet protocol based on standard Ethernet |
| MainDevice / Master | EtherCAT Main Device | Master station, responsible for network setup, state machine, and cyclic data transmission/reception |
| SubDevice / Slave | EtherCAT Sub Device | Slave station, such as servo, IO, and encoder devices |
| ESC | EtherCAT Slave Controller | Slave controller, hardware-implements real-time frame reading and writing |
| PDO | Process Data Object | Process data object, cyclic real-time data |
| SDO | Service Data Object | Service data object, acyclic parameter reading and writing |
| CoE | CANopen over EtherCAT | Mailbox protocol based on the CANopen object dictionary |
| FoE | File over EtherCAT | File transfer protocol over EtherCAT |
| EoE | Ethernet over EtherCAT | Ethernet tunnel over EtherCAT |
| DC | Distributed Clocks | Distributed clocks, used for time synchronization between master and slaves |
| SII | Slave Information Interface | Slave information interface, stores slave configuration (EEPROM) |
| ESI | EtherCAT Slave Information | Slave description file (XML), provided by the slave vendor |
| IgH | IgH EtherCAT Master | Open-source EtherCAT master software stack used by RDK |

## EtherCAT Protocol Basics

The EtherCAT master encapsulates process data in standard Ethernet frames (EtherType `0x88A4`), and the slave controller (ESC) performs data reading and writing while the frame "passes through" it (processing on the fly). Therefore, one frame can traverse all slaves on the bus in one cycle, which is the source of EtherCAT real-time performance.

```mermaid
flowchart LR
    Master["EtherCAT Master<br/>MainDevice"]
    S1["Slave 1<br/>ESC"]
    S2["Slave 2<br/>ESC"]
    Sn["Slave N<br/>ESC"]
    Master -->|"downlink frame"| S1
    S1 -->|"forward while reading/writing"| S2
    S2 -->|"forward while reading/writing"| Sn
    Sn -->|"uplink frame (data updated)"| Master
```

- **Cyclic process data**: Transmitted via PDO. A slave starts cyclic transmission and reception after entering the `OP` state; the cycle time is set by the master.
- **Acyclic data**: Transmitted via mailbox, including CoE/SDO parameter read/write, FoE firmware upgrade, and EoE Ethernet tunnel.
- **Distributed clocks (DC)**: Used to align the clocks of each slave and the master, achieving synchronous sampling and synchronous output.
- **Slave state machine**: A slave passes through `INIT` → `PREOP` → `SAFEOP` → `OP` in sequence; only the `OP` state allows cyclic process data exchange; the `ethercat slaves` output's `PREOP` and `OP` are the current states of this state machine.

## RDK EtherCAT Software Stack

RDK uses the open-source **IgH EtherCAT Master**, with master software stack version **1.5.3**.

| Layer | Component | Description |
| ---- | ---- | ---- |
| User-layer command | `ethercat` | Master and slave debugging command line, see "Quick Reference for Key Commands" |
| User-layer service | `ethercatctl`, `ethercat.service` | Reads `/etc/ethercat.conf`, loads kernel modules and binds NICs |
| Master kernel module | `ec_master` | IgH master core: state machine, mailbox, and cyclic frame transmission |
| Device driver module | `ec_hobot` (Native) / `ec_generic` (Generic) | Selected by the `/etc/ethercat.conf` `DEVICE_MODULES` setting |
| Hardware | Ethernet controller (GMAC/XGMAC) | Sends and receives EtherCAT frames, see [Ethernet](./01_ethernet.md) |

```mermaid
flowchart TB
    Ctl["ethercatctl / ethercat.service<br/>Read /etc/ethercat.conf, load modules and bind NIC"]
    Tool["User layer: ethercat command / IgH application"]
    Master["Master kernel module: ec_master"]
    Dev["Device driver module: ec_hobot (Native) / ec_generic (Generic)"]
    Hw["Hardware: Ethernet controller (GMAC / XGMAC)"]
    Ctl -->|"modprobe ec_master"| Master
    Ctl -->|"modprobe ec_hobot / ec_generic"| Dev
    Tool --> Master
    Master --> Dev
    Dev --> Hw
```

The actual actions of `ethercatctl start` are as follows (source code: `ethercat-igh/script/ethercatctl.in`):

1. Read `/etc/ethercat.conf` and resolve `MASTER0_DEVICE` (MAC address or NIC name) to a MAC address;
2. Run `modprobe ec_master main_devices="<MAC>"` to load the master;
3. Iterate over `DEVICE_MODULES` to load the corresponding `ec_<模块名>` (for example `hobot` → `ec_hobot`); when the module name is not `generic`/`ccat`, first run `rmmod` on the normal NIC driver with the same function; the default mapping is specified by `DEVICE_MODULE_MAP="hobot:hobot_eth_super"`;
4. `ethercatctl stop` performs the reverse: after unloading `ec_hobot` and `ec_master`, run `modprobe hobot_eth_super` again.

Therefore, the three phenomena — "Native driver is mutually exclusive with `hobot_eth_super`", "the taken-over NIC disappears from `ip a`", and "after stopping the service all NICs return to normal network mode" — are all determined by the above flow. Also, precisely because the taken-over NIC no longer appears in `ip a`, `ethercatctl` can no longer resolve the MAC backward through the NIC name, so in Native mode `MASTER0_DEVICE` must be filled with the MAC address directly.

### Quick Reference for Key Commands

| Command | Function |
| ---- | ---- |
| `ethercat master` | View master and Ethernet device information (bound NIC, frame transmit/receive statistics) |
| `ethercat slaves` | List slaves on the bus and their state machine states |
| `ethercat config` | View slave configuration |
| `ethercat pdos` | List SyncManager, PDO assignment, and mapping |
| `ethercat sdos` | List the SDO object dictionary |
| `ethercat upload` / `ethercat download` | Read / write an SDO entry |
| `ethercat states` | View or request the application-layer state |
| `ethercat domains` | View configured domains |
| `ethercat rescan` | Rescan the bus |
| `ethercat xml` | Export slave information XML |
| `ethercatctl start` / `stop` / `restart` / `status` | Load / unload master and device modules, bind or unbind NICs |


## Native Driver and Generic Driver

### Version Notes

<DocScope products="RDK S100">
**RDK S100 V4.0.7 and later versions use the Native (hobot) EtherCAT driver by default**, rather than the Generic driver.

:::warning
The EtherCAT usage described in subsequent sections of this document ("[Network Configuration Before Use](#network-configuration-before-use)", "[EtherCAT Usage Guide](#ethercat-usage-guide)", etc.) is **based on Generic driver mode**. If you are using the **V4.0.7 default image**, the system is preconfigured for Native driver mode; refer to the Native driver usage instructions in this section first.
:::
</DocScope>

<DocScope products="RDK S600">
**RDK S600 V5.1.0 and later versions use the Native (hobot) EtherCAT driver by default**, rather than the Generic driver.

:::warning
The EtherCAT usage described in subsequent sections of this document ("[Network Configuration Before Use](#network-configuration-before-use)", "[EtherCAT Usage Guide](#ethercat-usage-guide)", etc.) is **based on Generic driver mode**. If you are using the **V5.1.0 default image**, the system is preconfigured for Native driver mode; refer to the Native driver usage instructions in this section first.
:::
</DocScope>


### Differences Between Native and Generic Drivers

| Feature | Native Driver (`ec_hobot`) | Generic Driver (`ec_generic`) |
|------|--------------------------|---------------------------|
| Driver module | `ec_hobot` | `ec_generic` |
| Network performance | Better (directly operates hardware, bypassing the Linux network stack) | Standard Linux network stack |
| Compatibility with gmac driver | **Mutually exclusive**; must unload `hobot_eth_super` | **Compatible**; can coexist |
| NIC configuration method | **Must use MAC address** | Supports NIC name or MAC address |
| NIC visibility in the system | After being taken over by the Native driver, the NIC with the corresponding MAC **disappears from `ip a`** | NIC is always visible |

## Native Driver Usage Steps

### NIC MAC Address Reference

The following are four example Ethernet port MAC addresses for S100/S600:

| NIC | MAC Address |
|------|----------|
| eth0 | `xx:xx:xx:xx:01:18` |
| eth1 | `xx:xx:xx:xx:01:19` |
| eth2 | `xx:xx:xx:xx:01:1a` |
| eth3 | `xx:xx:xx:xx:01:1b` |

:::tip
Actual MAC addresses may differ slightly due to hardware versions. Rely on the `ip link show` command output on the device.
:::

### Native Driver Configuration Steps

**Step 1: Confirm the configuration file**

In the default image, `/etc/ethercat.conf` is preconfigured for Native mode. To switch the NIC used by EtherCAT, change `MASTER0_DEVICE` to the MAC address of the corresponding NIC:

:::warning
**The Native driver only supports configuration using MAC addresses**. The default MASTER0_DEVICE value is ff:ff:ff:ff:ff:ff, which uses the eth0 NIC by default when enabled; change it as needed.
:::

```ini
MASTER0_DEVICE="xx:xx:xx:xx:01:18"  # MAC address of eth0
DEVICE_MODULES="hobot"
```

If you need to use eth1 as the EtherCAT NIC:
```ini
MASTER0_DEVICE="xx:xx:xx:xx:01:19"  # MAC address of eth1
DEVICE_MODULES="hobot"
```

:::warning[SSH Connection Notes]
If you connect to the development board remotely via SSH and use systemctl or ethercatctl to manage the ethercat service, because the gmac driver is unloaded/reloaded, **the network is briefly interrupted for a few seconds** (ping shows `Destination Host Unreachable`), and the SSH client usually reconnects automatically. This is normal and requires no manual intervention.
:::

**Step 2: Start EtherCAT**

```bash
sudo systemctl start ethercat
sudo systemctl status ethercat
# 5.4.13.2 EtherCAT
sudo ethercatctl start
sudo ethercatctl status
```

Normal output example:
```console
● ethercat.service - EtherCAT Master Kernel Modules
     Loaded: loaded (/usr/lib/systemd/system/ethercat.service; disabled; preset: enabled)
    Drop-In: /etc/systemd/system/ethercat.service.d
             └─prestart.conf
     Active: active (exited) since Thu 2026-03-26 20:48:36 CST; 4s ago
    Process: 6476 ExecStartPre=/sbin/rmmod hobot_eth_super (code=exited, status=0/SUCCESS)
    Process: 6504 ExecStart=/sbin/ethercatctl start (code=exited, status=0/SUCCESS)
   Main PID: 6504 (code=exited, status=0/SUCCESS)
```

**Step 3: Verify**

After startup, check `ip a` and you can see that the MAC address of the NIC bound by EtherCAT has disappeared from the kernel protocol stack (no longer in the list):

```bash
$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> ...
6: wlan0: <NO-CARRIER,BROADCAST,MULTICAST,UP> ...
7: eth0: <NO-CARRIER,BROADCAST,MULTICAST,UP> ...    # MAC is an unbound NIC
8: eth1: <NO-CARRIER,BROADCAST,MULTICAST,UP> ...    # MAC is an unbound NIC
9: eth2: <NO-CARRIER,BROADCAST,MULTICAST,UP> ...    # MAC is an unbound NIC
# Note: eth0 with MAC xx:xx:xx:xx:01:18 is no longer in the list (taken over by the Native driver)
```

Check the EtherCAT master status:

```bash
$ sudo ethercat master
Master0
  Phase: Idle
  Active: no
  Slaves: 1
  Ethernet devices:
    Main: xx:xx:xx:xx:01:18 (attached)
      Link: UP
      ...

$ sudo ethercat slaves
0  0:0  PREOP  +  SSC-Device
```

**Step 4: Stop EtherCAT (switch back to normal network mode)**

After stopping the EtherCAT service, `hobot_eth_super` is automatically loaded and all NICs return to normal network mode:

```bash
sudo systemctl stop ethercat
```

### Switching the NIC Used by the Native Driver

To switch the NIC used by EtherCAT, simply modify `/etc/ethercat.conf` and change `MASTER0_DEVICE` to the MAC address of the corresponding NIC, and then restart the EtherCAT service:

1. Modify the configuration (for example, switch from eth0 to eth1):
   ```ini
   MASTER0_DEVICE="xx:xx:xx:xx:01:19"  # Change to the MAC of eth1
   DEVICE_MODULES="hobot"
   ```

2. Restart the service:
   ```bash
   sudo systemctl restart ethercat
   ```

3. Verify the new NIC is in effect:
   ```bash
   sudo ethercat master
   # Should show the new MAC address: Main: xx:xx:xx:xx:01:19 (attached)
   ```

### Risks and Impacts of the Native Driver

:::warning[Important]
Because the Native driver and gmac driver are mutually exclusive, this involves unloading and loading the NIC driver. When switching between the Native driver and generic driver, **you must first modify the configuration file and then reboot the system to complete the driver switch**, otherwise network interruption may occur.
:::

#### Conflict with gmac Driver

The Native driver `ec_hobot` is **mutually exclusive** with the system's `hobot_eth_super` (xgmac) driver; both cannot be loaded at the same time. Before starting EtherCAT, `hobot_eth_super` must be unloaded; otherwise the EtherCAT service cannot start normally.

**Impact**: After `hobot_eth_super` is unloaded, the NIC bound by the EtherCAT master is taken over by the Native driver, and **the other Ethernet ports remain usable** (they can be configured with IPs, used for SSH connections, etc.). However, at the instant of `rmmod`/`modprobe hobot_eth_super`, all Ethernet ports are briefly interrupted for a few seconds and then recover automatically; SSH connections usually reconnect automatically.

#### NIC Exclusively Occupied by Native Driver

After the Native driver starts, the NIC corresponding to the MAC address bound by `MASTER0_DEVICE` in the configuration file **disappears** from the Linux kernel protocol stack (the NIC is no longer shown in `ip a`) and is completely exclusively occupied by EtherCAT. The remaining unbound NICs are still visible and usable.

#### MAC Address Configuration Requirements

In Native driver mode, in `/etc/ethercat.conf`, `MASTER0_DEVICE` **must be configured as the actual MAC address of the corresponding NIC** (such as `"xx:xx:xx:xx:01:18"`), and cannot use a NIC name (such as `"eth0"`); otherwise the driver cannot bind correctly.

### Notes on deb Package Upgrades

When upgrading EtherCAT-related deb packages, **the versions must be consistent**; upgrade the following two packages together:

```bash
# Both packages must be upgraded together, and their version numbers must match
dpkg -i hobot-ethercat_5.1.0-20260525160326_arm64.deb
dpkg -i linux-image-rdk-s600_6.1.158-rt58-DR-5.1.0-2605251554-g369e4b-gf8e87c-29_arm64.deb
```

If only `hobot-ethercat` is upgraded without upgrading `linux-image`, the driver may fail to load due to a kernel module version mismatch.

### Switching to Generic Driver Mode

If you need to use Generic driver mode (supports multiple NICs eth0/eth1, can coexist with the gmac driver, and the service can be stopped normally), modify `/etc/ethercat.conf`:

```bash
# Change to Generic driver configuration
sudo sed -i 's/DEVICE_MODULES="hobot"/DEVICE_MODULES="generic"/' /etc/ethercat.conf
sudo sed -i 's/MASTER0_DEVICE=".*"/MASTER0_DEVICE="eth0"/' /etc/ethercat.conf
```

After modification, restart the device for it to take effect. For detailed usage in Generic mode, refer to subsequent sections (starting from "Network Configuration Before Use").

## Network Configuration Before Use

<DocScope products="RDK S100">
:::warning
The following content applies to **Generic driver mode**. If you are using the V4.0.7 default Native driver mode, refer to "[Native Driver Usage Steps](#native-driver-usage-steps)" above.

The EtherCAT protocol and the Ethernet protocol are mutually exclusive and **cannot coexist**. **The development board uses eth0 as the DHCP management interface by default**. If you want to use eth0 as the EtherCAT network interface, you can use the following solutions for network configuration. **[Click here to view using eth0 as the EtherCAT master](#using-eth0-as-the-ethercat-master)**.

**Special note: RDK S100 uses eth0 as the DHCP port by default. If you originally used eth0 as the main mode for SSH connection to the development board, after using eth0 as the EtherCAT master, you need to configure eth1 as DHCP, or configure a fixed IP available in your local network as the SSH connection method, and change the connected network cable to the eth1 port. [Click here to view the eth1 network configuration scheme when using eth0 as the master](#eth1-network-configuration-when-using-eth0-as-the-master)**.
:::
</DocScope>

<DocScope products="RDK S600">
:::warning
The following content applies to **Generic driver mode**. If you are using the V5.1.0 default Native driver mode, refer to "[Native Driver Usage Steps](#native-driver-usage-steps)" above.

The EtherCAT protocol and the Ethernet protocol are mutually exclusive and **cannot coexist**. **The development board uses eth0 as the DHCP management interface by default**. If you want to use eth0 as the EtherCAT network interface, you can use the following solutions for network configuration. **[Click here to view using eth0 as the EtherCAT master](#using-eth0-as-the-ethercat-master)**.

**Special note: RDK S600 uses eth0 as the DHCP port by default. If you originally used eth0 as the main mode for SSH connection to the development board, after using eth0 as the EtherCAT master, you need to configure eth1 as DHCP, or configure a fixed IP available in your local network as the SSH connection method, and change the connected network cable to the eth1 port. [Click here to view the eth1 network configuration scheme when using eth0 as the master](#eth1-network-configuration-when-using-eth0-as-the-master)**.
:::
</DocScope>

## EtherCAT Usage Guide

:::info
This section applies to **Generic driver mode**. If you are using Native driver mode, refer to "[Native Driver Usage Steps](#native-driver-usage-steps)" above.
:::

1. Confirm the hardware connection:
    - The slave is powered on.
    - The network cable is connected to the master NIC you selected (`eth0` or `eth1`).
2. Select the master NIC (before selecting the master port, carefully read the **notes in [Network Configuration Before Use](#network-configuration-before-use)**):
    - Using `eth0` as the master: see **[Using eth0 as the EtherCAT Master](#using-eth0-as-the-ethercat-master)**.
    - Using `eth1` as the master: see **[Using eth1 as the EtherCAT Master](#using-eth1-as-the-ethercat-master)**.
3. Start the EtherCAT master (using ethercatctl):
    ```bash
    sudo ethercatctl start
    ```
<DocScope products="RDK S100">
4. If using IgH 1.5.x (the default version in S100 firmware), and NetworkManager is configured not to manage the master NIC, you must manually enable the NIC before use:
</DocScope>
<DocScope products="RDK S600">
4. If using IgH 1.5.x (the default version in S600 firmware), and NetworkManager is configured not to manage the master NIC, you must manually enable the NIC before use:
</DocScope>

    ```bash
    sudo ip link set dev eth0 up
    # If the master NIC is eth1, replace with eth1
    ```
5. Check the master using user-layer commands:
    ```bash
    sudo ethercat master
    # Sample output:
    sunrise@ubuntu:~$ sudo ethercat master
    Master0
      Phase: Idle
      Active: no
      Slaves: 0
      Ethernet devices:
        Main: xx:xx:xx:xx:xx:xx (attached)
        Link: UP
        Tx frames:   9477
        Tx bytes:    568620
        Rx frames:   0
        Rx bytes:    0
        Tx errors:   0
        Tx frame rate [1/s]:    124    125     89
        Tx rate [KByte/s]:      7.3    7.3    5.2
        Rx frame rate [1/s]:      0      0      0
        Rx rate [KByte/s]:      0.0    0.0    0.0
      Common:
        Tx frames:   9477
        Tx bytes:    568620
        Rx frames:   0
        Rx bytes:    0
        Lost frames: 9477
        Tx frame rate [1/s]:    124    125     89
        Tx rate [KByte/s]:      7.3    7.3    5.2
        Rx frame rate [1/s]:      0      0      0
        Rx rate [KByte/s]:      0.0    0.0    0.0
        Loss rate [1/s]:        124    125     89
        Frame loss [%]:       100.0  100.0  100.0
    Distributed clocks:
      Reference clock:   None
      DC reference time: 0
      Application time:  0
    ```
6. Configure the IgH service to start automatically:
    ```bash
    sudo systemctl enable ethercat
    ```

## EtherCAT Development Guide

### Software Stack
RDK S100 provides the EtherCAT-IgH 1.5 software stack by default (this section uses S100 as an example; S600 is similar). [EtherCAT-IgH software stack](https://docs.etherlab.org/ethercat/1.5/pdf/ethercat_doc.pdf) is currently a mainstream open-source EtherCAT master protocol.

EtherCAT official website: [EtherLab | EtherCAT](https://etherlab.org/en_GB/ethercat)
EtherCAT open-source code repository: [Gitlab | EtherLab - EtherCAT](https://gitlab.com/etherlab.org/ethercat)

### Compilation and Deployment
<DocScope products="RDK S100">
:::info
V4.0.7 uses the Native driver (`ec_hobot`) by default, and this driver is precompiled in the system image. The following Host-side and board-side build instructions apply to the scenario of compiling the EtherCAT software stack yourself.
:::
</DocScope>

<DocScope products="RDK S600">
:::info
V5.1.0 uses the Native driver (`ec_hobot`) by default, and this driver is precompiled in the system image. The following Host-side and board-side build instructions apply to the scenario of compiling the EtherCAT software stack yourself.
:::
</DocScope>

#### Host-Side Build
Host-side build supports two build methods:
1. Build the debian package separately and deploy
   ```bash
   # Construct debian package
   ./mk_debs.sh hobot-ethercat

   # Deploy
   ## Transfer generated out/product/deb_packages/hobot-ethercat_<***>_arm64.deb package to RDK S100/S600, the "<***>" is the version string
   ## On RDK S100/S600, presuming debian package is transferred to /userdata
   dpkg -i /userdata/hobot-ethercat_4.0.4-20250827135836_arm64.deb
   ```

   The hobot-ethercat build includes two major parts: kernel modules and user-layer applications. The kernel module build depends on the kernel output built locally by the user. If the user has not built the kernel locally, the kernel module build is automatically skipped.

   :::info
   The `hobot-ethercat` debian package contains both the Native driver (`ec_hobot`) and the Generic driver (`ec_generic`), switched via the `/etc/ethercat.conf` `DEVICE_MODULES` setting.
   :::

2. Full build \
   After the default rdk-gen build system builds the full disk image, the image integrates the hobot-ethercat debian package by default, including kernel modules and user-layer applications.

#### Board-Side Build
1. Download the source code:
   ```bash
   git clone https://gitlab.com/etherlab.org/ethercat.git -b stable-1.5
   ```
2. Build
   ```bash
   # Install build dependencies
   sudo apt install automake libtool m4 autoconf

   # Setup kernel module build environment
   sudo apt install flex bison
   sudo make -C /lib/modules/$(uname -r)/build prepare

   # Setup build environment
   cd ethercat
   ./bootstrap

   ./configure --enable-kernel --enable-generic --enable-igb --disable-eoe --enable-hrtimer --disable-8139too --with-linux-dir=/lib/modules/$(uname -r)/build/

   # Compile and install
   make -j
   make modules -j
   sudo make install
   sudo make modules_install
   ```
3. Edit `/usr/local/etc/ethercat.conf` and add the following content:
   ```ini
   MASTER0_DEVICE="eth0" # Device or MAC
   DEVICE_MODULES="generic"
   ```

## Using eth0 as the EtherCAT Master

### Modify the EtherCAT Configuration File to Use eth0 as the EtherCAT Master

First modify the `/etc/ethercat.conf` file to use eth0 as the EtherCAT master.

```bash
...
# Main Ethernet devices.
#
# The MASTER<X>_DEVICE variable specifies the Ethernet device for a master
# with index 'X'.
#
# Specify the MAC address (hexadecimal with colons) of the Ethernet device to
# use. Example: "00:00:08:44:ab:66"
#
# Alternatively, a network interface name can be specified. The interface
# name will be resolved to a MAC address using the 'ip' command.
# Example: "eth0"
#
# The broadcast address "ff:ff:ff:ff:ff:ff" has a special meaning: It tells
# the master to accept the first device offered by any Ethernet driver.
#
# The MASTER<X>_DEVICE variables also determine, how many masters will be
# created: A non-empty variable MASTER0_DEVICE will create one master, adding a
# non-empty variable MASTER1_DEVICE will create a second master, and so on.
#
# Examples:
# MASTER0_DEVICE="00:00:08:44:ab:66"
# MASTER0_DEVICE="eth0"
#
MASTER0_DEVICE="eth0"
#MASTER1_DEVICE=""
...
```

According to your usage scenario, select an appropriate eth0 network interface configuration solution:

### Solution Overview

**[Solution 1: Configure NetworkManager Not to Manage the eth0 Interface (Recommended)](#solution-1-configure-networkmanager-not-to-manage-the-eth0-interface-recommended)**
- **Applicable scenario**: Need NetworkManager to manage other network interfaces, but do not want eth0 to be managed
- **Prerequisite**: Keep the NetworkManager service running
- **Advantage**: Retains the NetworkManager service while avoiding interference with the interface used by EtherCAT
- **Note**: After configuring NetworkManager not to manage the eth0 interface, the corresponding NIC will not automatically come up at system boot. Refer to the note information and configuration method below when using it.
:::warning
Currently the board has igh 1.5.x pre-installed, which by default cannot automatically bring the NIC up/down; you need to manually enable the **eth0** NIC used by EtherCAT. igh 1.6.4 and later versions support configuring automatic NIC up/down in the configuration file; for details, see: [Automatic NIC Start/Stop](#automatic-nic-startstop-supported-after-ethercat-igh-master-164)
:::

**[Solution 2: Use netplan to Configure eth0 with a Static IP Address](#solution-2-use-netplan-to-configure-eth0-with-a-static-ip-address)**

**[Solution 3: Use netplan to Configure eth0 as a Local Link](#solution-3-use-netplan-to-configure-eth0-as-a-local-link)**: Keep the NetworkManager service running and configure eth0 through netplan
- **Applicable scenario**: Need NetworkManager to manage other network interfaces
- **Prerequisite**: Retain NetworkManager's control permission for eth0
- **Tip**: Use netplan to specially configure the network interface used by EtherCAT according to the solution below

:::warning[Special Note]
Do not disable NetworkManager auto-start; otherwise, after reboot the system cannot automatically bring up all network interfaces!!! There is a risk of the device becoming unreachable!!!
:::

### Solution 1: Configure NetworkManager Not to Manage the eth0 Interface (Recommended)

1. Create a NetworkManager configuration file and set eth0 to the unmanaged state:

    :::info
    **Important**: The section name in the configuration file must start with `device-`.
    :::
    Example (change according to your tool's own requirements):
    ```bash
    vim /etc/NetworkManager/conf.d/99-unmanaged-devices.conf
    ```
    Change it to the following content:
    ```ini
    [device-eth0-unmanaged]
    match-device=interface-name:eth0
    managed=0
    ```
2. Reboot the system to clear the NetworkManager device state cache:
    ```bash
    sudo reboot
    ```

    :::info
    Rebooting clears the state in the `/run/NetworkManager/devices/` directory. This prevents NetworkManager from using existing connections in that directory for devices set to unmanaged.
    :::
3. Verify the configuration (after reboot):
    Check the network interface status; you can see that eth0 is now unmanaged:
    ```bash
    sunrise@ubuntu:~$ sudo nmcli device status
    DEVICE         TYPE      STATE                   CONNECTION
    eth1           ethernet  connected               netplan-eth1
    lo             loopback  connected (externally)  lo
    wlan0          wifi      disconnected            --
    p2p-dev-wlan0  wifi-p2p  disconnected            --
    eth2           ethernet  unavailable             --
    eth3           ethernet  unavailable             --
    eth0           ethernet  unmanaged               --
    ```
    At this point, check the IP address; you can see that eth0 is in DOWN state:
    ```bash
    sunrise@ubuntu:~$ sudo ip a
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
           valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host noprefixroute
           valid_lft forever preferred_lft forever
    2: eth0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
        altname end2
    3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff permaddr xx:xx:xx:xx:xx:xx
        altname end3
        inet 192.168.127.10/24 brd 192.168.127.255 scope global noprefixroute eth1
           valid_lft forever preferred_lft forever
        inet6 fe80::xxxx:xxff:fexx:xxxx/64 scope link
           valid_lft forever preferred_lft forever
    ...
    ```
4. Start the IgH EtherCAT master:

    ```bash
    # Start the EtherCAT service
    sudo ethercatctl start

    # Check the service status
    sudo ethercatctl status
    ```

    Example output:
    ```bash
    sudo ethercatctl status
    # sample output
    Checking for EtherCAT master 1.5.3
    Master0  running

    sudo ethercat master
    # sample output
    Master0
      Phase: Idle
      Active: no
      Slaves: 0
      Ethernet devices:
        Main: xx:xx:xx:xx:xx:xx (attached)
          Link: DOWN
          Tx frames:   0
          Tx bytes:    0
          Rx frames:   0
          Rx bytes:    0
          Tx errors:   0
          Tx frame rate [1/s]:      0      0      0
          Tx rate [KByte/s]:      0.0    0.0    0.0
          Rx frame rate [1/s]:      0      0      0
          Rx rate [KByte/s]:      0.0    0.0    0.0
        Common:
          Tx frames:   0
          Tx bytes:    0
          Rx frames:   0
          Rx bytes:    0
          Lost frames: 0
          Tx frame rate [1/s]:      0      0      0
          Tx rate [KByte/s]:      0.0    0.0    0.0
          Rx frame rate [1/s]:      0      0      0
          Rx rate [KByte/s]:      0.0    0.0    0.0
          Loss rate [1/s]:          0      0      0
          Frame loss [%]:         0.0    0.0    0.0
      Distributed clocks:
        Reference clock:   None
        DC reference time: 0
        Application time:  0
                           2000-01-01 00:00:00.000000000

    sunrise@ubuntu:~$ sudo ethercat slaves
    # No slave detected at this time
    ```

5. Manually enable the eth0 NIC (required by IgH 1.5.x):

    ```bash
    sudo ip link set dev eth0 up
    ```

    After enabling, check again; EtherCAT works normally now:

    ```bash
    sunrise@ubuntu:~$ sudo ip a
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
           valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host noprefixroute
           valid_lft forever preferred_lft forever
    2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
        altname end2
        inet6 fe80::xxxx:xxff:fexx:xxxx/64 scope link
           valid_lft forever preferred_lft forever
    3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff permaddr xx:xx:xx:xx:xx:xx
        altname end3
        inet 192.168.127.10/24 brd 192.168.127.255 scope global noprefixroute eth1
           valid_lft forever preferred_lft forever
        inet6 fe80::xxxx:xxff:fexx:xxxx/64 scope link
           valid_lft forever preferred_lft forever
    ...

    sunrise@ubuntu:~$ sudo ethercat master
    Master0
      Phase: Idle
      Active: no
      Slaves: 1
      Ethernet devices:
        Main: xx:xx:xx:xx:xx:xx (attached)
          Link: UP
          Tx frames:   5236
          Tx bytes:    373552
          Rx frames:   5235
          Rx bytes:    373492
          Tx errors:   0
          Tx frame rate [1/s]:    249    313     77
          Tx rate [KByte/s]:     14.6   22.0    5.4
          Rx frame rate [1/s]:    249    313     77
          Rx rate [KByte/s]:     14.6   22.0    5.4
        Common:
          Tx frames:   5236
          Tx bytes:    373552
          Rx frames:   5235
          Rx bytes:    373492
          Lost frames: 0
          Tx frame rate [1/s]:    249    313     77
          Tx rate [KByte/s]:     14.6   22.0    5.4
          Rx frame rate [1/s]:    249    313     77
          Rx rate [KByte/s]:     14.6   22.0    5.4
          Loss rate [1/s]:          0      0      0
          Frame loss [%]:         0.0    0.0    0.0
      Distributed clocks:
        Reference clock:   Slave 0
        DC reference time: 0
        Application time:  0
                           2000-01-01 00:00:00.000000000

    sunrise@ubuntu:~$ sudo ethercat slaves
    0  0:0  PREOP  +  SSC-Device-ADDOUT
    ```

    :::tip
    You can now see `Link: UP` and `Slaves: 1`; the EtherCAT slave has been successfully identified and works normally.
    :::

If you are using EtherCAT igh master version 1.6.4 or later, you can refer to [Automatic NIC Start/Stop (Supported After EtherCAT igh Master 1.6.4)](#automatic-nic-startstop-supported-after-ethercat-igh-master-164) for configuration.

### Solution 2: Use netplan to Configure eth0 with a Static IP Address
<details>
    <summary>Click here to expand more content</summary>
1. Modify the configuration file `/etc/netplan/01-hobot-net.yaml` as follows (the following configuration is an example; configure as needed):
    ```yaml
    network:
      version: 2
      renderer: NetworkManager
      ethernets:
        eth0:
          addresses:
            - "192.168.127.10/24"
          nameservers:
            addresses:
              - 10.9.1.2
              - 8.8.8.8
              - 8.8.4.4
          macaddress: "xx:xx:xx:xx:xx:xx"
        eth1:
          addresses:
            - "192.168.127.11/24"
          nameservers:
            addresses:
              - 10.9.1.2
              - 8.8.8.8
              - 8.8.4.4
          macaddress: "xx:xx:xx:xx:xx:xx"
    ```
2. Apply the configuration file
    ```bash
    netplan generate
    netplan apply
    ```
3. View IP address information
    ```bash
    root@ubuntu:/etc/netplan# ip a
    # Sample output:
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
            valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host
            valid_lft forever preferred_lft forever
    2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff permaddr xx:xx:xx:xx:xx:xx
        inet 192.168.127.10/24 brd 192.168.127.255 scope link noprefixroute eth0
            valid_lft forever preferred_lft forever
        inet6 fe80::xxxx:xxff:fexx:xxxx/64 scope link
            valid_lft forever preferred_lft forever
    3: eth1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    ```
</details>

### Solution 3: Use netplan to Configure eth0 as a Local Link
<details>
    <summary>Click here to expand more content</summary>
1. Modify the configuration file `/etc/netplan/01-hobot-net.yaml` as follows: (the following configuration is an example; configure as needed):
    ```yaml
    network:
      version: 2
      renderer: NetworkManager
      ethernets:
        eth0:
          #nameservers:
          #  addresses:
          #    - 10.9.1.2
          #    - 8.8.8.8
          #    - 8.8.4.4
          dhcp4: false
          dhcp6: false
          macaddress: "xx:xx:xx:xx:xx:xx"
        eth1:
          addresses:
            - "192.168.127.11/24"
          nameservers:
            addresses:
              - 10.9.1.2
              - 8.8.8.8
              - 8.8.4.4
          macaddress: "xx:xx:xx:xx:xx:xx"
    ```
2. Apply the configuration file
    ```bash
    netplan generate
    netplan apply
    ```
3. View IP address information
    ```bash
    root@ubuntu:/etc/netplan# ip a
    # Sample output:
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
            valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host
            valid_lft forever preferred_lft forever
    2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff permaddr xx:xx:xx:xx:xx:xx
        inet 169.254.245.98/16 brd 169.254.255.255 scope link noprefixroute eth0
            valid_lft forever preferred_lft forever
        inet6 fe80::xxxx:xxff:fexx:xxxx/64 scope link
            valid_lft forever preferred_lft forever
    3: eth1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    ```
</details>


### eth1 Network Configuration When Using eth0 as the Master

The network configuration below only provides the configuration for eth1; for eth0 configuration, refer to **[Using eth0 as the EtherCAT Master](#using-eth0-as-the-ethercat-master)** above.

#### Configure eth1 as DHCP
<details>
    <summary>Click here to expand more content</summary>

    ```yaml
    network:
      version: 2
      renderer: NetworkManager
      ethernets:
        eth0:
          # Refer to the above for configuration
        eth1:
          nameservers:
            addresses:
              - 10.9.1.2
              - 8.8.8.8
              - 8.8.4.4
          dhcp4: true
          dhcp6: true
          macaddress: "xx:xx:xx:xx:xx:xx"
    ```
</details>

#### Configure eth1 with a Static IP
<details>
    <summary>Click here to expand more content</summary>

    ```yaml
    network:
      version: 2
      renderer: NetworkManager
      ethernets:
        eth0:
          # Refer to the above for configuration
        eth1:
          addresses:
            - "192.168.127.11/24"
          routes:
            - to: default
              via: "192.168.127.1"
          nameservers:
            addresses:
              - 10.9.1.2
              - 8.8.8.8
              - 8.8.4.4
          macaddress: "xx:xx:xx:xx:xx:xx"
    ```
</details>

## Using eth1 as the EtherCAT Master

The network configuration for using eth1 as the EtherCAT master is similar to [Using eth0 as the EtherCAT Master](#using-eth0-as-the-ethercat-master) above; only the recommended solution is shown below.

### Modify the EtherCAT Configuration File to Use eth1 as the EtherCAT Master

First modify `/etc/ethercat.conf` to use eth1 as the EtherCAT master

```bash
...
# Main Ethernet devices.
#
# The MASTER<X>_DEVICE variable specifies the Ethernet device for a master
# with index 'X'.
#
# Example: "eth1"
#
# The broadcast address "ff:ff:ff:ff:ff:ff" has a special meaning: It tells
# the master to accept the first device offered by any Ethernet driver.
#
# The MASTER<X>_DEVICE variables also determine, how many masters will be
# created: A non-empty variable MASTER0_DEVICE will create one master, adding a
# non-empty variable MASTER1_DEVICE will create a second master, and so on.
#
# Examples:
# MASTER0_DEVICE="00:00:08:44:ab:66"
# MASTER0_DEVICE="eth1"
#
MASTER0_DEVICE="eth1"
#MASTER1_DEVICE=""
...
```

<DocScope products="RDK S100">
:::warning
RDK S100 uses eth0 as the DHCP port by default, and eth1 is configured with a static IP. Users can directly follow the steps below to configure NetworkManager not to manage the eth1 interface (recommended)
:::
</DocScope>
<DocScope products="RDK S600">
:::warning
RDK S600 uses eth0 as the DHCP port by default, and eth1 is configured with a static IP. Users can directly follow the steps below to configure NetworkManager not to manage the eth1 interface (recommended)
:::
</DocScope>

### Configure NetworkManager Not to Manage the eth1 Interface (Recommended)

1. Create a NetworkManager configuration file and set eth1 to the unmanaged state:

    :::info
    **Important**: The section name in the configuration file must start with `device-`.
    :::
    Example (change according to your tool's own requirements):
    ```bash
    vim /etc/NetworkManager/conf.d/99-unmanaged-devices.conf
    ```
    Change it to the following content:
    ```ini
    [device-eth1-unmanaged]
    match-device=interface-name:eth1
    managed=0
    ```
2. Reboot the system to clear the NetworkManager device state cache:
    ```bash
    sudo reboot
    ```

    :::info
    Rebooting clears the state in the `/run/NetworkManager/devices/` directory. This prevents NetworkManager from using existing connections in that directory for devices set to unmanaged.
    :::
3. Verify the configuration (after reboot):
    Check the network interface status; you can see that eth1 is now unmanaged:
    ```bash
    sunrise@ubuntu:~$ sudo nmcli device status
    nmcli device status
    DEVICE         TYPE      STATE                   CONNECTION
    lo             loopback  connected (externally)  lo
    wlan0          wifi      disconnected            --
    p2p-dev-wlan0  wifi-p2p  disconnected            --
    eth0           ethernet  unavailable             --
    eth2           ethernet  unavailable             --
    eth3           ethernet  unavailable             --
    eth1           ethernet  unmanaged               --
    ```
    At this point, check the IP address; you can see that eth1 is in DOWN state:
    ```bash
    sunrise@ubuntu:~$ sudo ip a
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
        valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host noprefixroute
        valid_lft forever preferred_lft forever
    2: eth0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
        altname end2
    3: eth1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
        altname end3
    ...
    ```
4. Start the IgH EtherCAT master:

    ```bash
    # Start the EtherCAT service
    sudo ethercatctl start

    # Check the service status
    sudo ethercatctl status
    ```

    Example output:
    ```bash
    sunrise@ubuntu:~$ sudo ethercatctl start
    [  458.587518] ec_generic: Binding socket to interface 3 (eth1).

    sunrise@ubuntu:~$ sudo ethercatctl status
    Checking for EtherCAT master 1.5.3
    Master0  running

    sunrise@ubuntu:~$ sudo ethercat master
    Master0
    Phase: Idle
    Active: no
    Slaves: 0
    Ethernet devices:
        Main: xx:xx:xx:xx:xx:xx (attached)
        Link: DOWN
        Tx frames:   0
        Tx bytes:    0
        Rx frames:   0
        Rx bytes:    0
        Tx errors:   0
        Tx frame rate [1/s]:      0      0      0
        Tx rate [KByte/s]:      0.0    0.0    0.0
        Rx frame rate [1/s]:      0      0      0
        Rx rate [KByte/s]:      0.0    0.0    0.0
        Common:
        Tx frames:   0
        Tx bytes:    0
        Rx frames:   0
        Rx bytes:    0
        Lost frames: 0
        Tx frame rate [1/s]:      0      0      0
        Tx rate [KByte/s]:      0.0    0.0    0.0
        Rx frame rate [1/s]:      0      0      0
        Rx rate [KByte/s]:      0.0    0.0    0.0
        Loss rate [1/s]:          0      0      0
        Frame loss [%]:         0.0    0.0    0.0
    Distributed clocks:
        Reference clock:   None
        DC reference time: 0
        Application time:  0
                        2000-01-01 00:00:00.000000000

    sunrise@ubuntu:~$ sudo ethercat slaves
    # No slave detected at this time
    ```

5. Manually enable the eth1 NIC (required by IgH 1.5.x):

    ```bash
    sudo ip link set dev eth1 up
    ```

    After enabling, check again; EtherCAT works normally now:

    ```bash
    sunrise@ubuntu:~$ sudo ip a
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
        valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host noprefixroute
        valid_lft forever preferred_lft forever
    2: eth0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
        altname end2
    3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
        link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
        altname end3
        inet6 fe80::xxxx:xxff:fexx:xxxx/64 scope link
        valid_lft forever preferred_lft forever
    ...

    sunrise@ubuntu:~$ sudo ethercat master
    Master0
    Phase: Idle
    Active: no
    Slaves: 1
    Ethernet devices:
        Main: xx:xx:xx:xx:xx:xx (attached)
        Link: UP
        Tx frames:   7071
        Tx bytes:    483524
        Rx frames:   7070
        Rx bytes:    483464
        Tx errors:   0
        Tx frame rate [1/s]:    249    280     98
        Tx rate [KByte/s]:     14.6   18.1    6.5
        Rx frame rate [1/s]:    249    280     98
        Rx rate [KByte/s]:     14.6   18.1    6.5
        Common:
        Tx frames:   7071
        Tx bytes:    483524
        Rx frames:   7070
        Rx bytes:    483464
        Lost frames: 0
        Tx frame rate [1/s]:    249    280     98
        Tx rate [KByte/s]:     14.6   18.1    6.5
        Rx frame rate [1/s]:    249    280     98
        Rx rate [KByte/s]:     14.6   18.1    6.5
        Loss rate [1/s]:          0     -0      0
        Frame loss [%]:         0.0   -0.0    0.0
    Distributed clocks:
        Reference clock:   Slave 0
        DC reference time: 0
        Application time:  0
                        2000-01-01 00:00:00.000000000

    sunrise@ubuntu:~$ sudo ethercat slaves
    0  0:0  PREOP  +  SSC-Device-ADDOUT
    ```

    :::tip
    You can now see `Link: UP` and `Slaves: 1`; the EtherCAT slave has been successfully identified and works normally.
    :::

If you are using EtherCAT igh master version 1.6.4 or later, you can refer to [Automatic NIC Start/Stop (Supported After EtherCAT igh Master 1.6.4)](#automatic-nic-startstop-supported-after-ethercat-igh-master-164) for configuration.

## FAQ

### Generic Driver Mode: All EtherCAT Frames Time Out (frame time out)

**Cause**: Before the master starts, the corresponding NIC is not activated (not `ip link set up`), or the NIC is not added to `UPDOWN_INTERFACES`.

**Solution**: Write the NIC into the `/etc/ethercat.conf` `UPDOWN_INTERFACES`, or manually run `ip link set dev eth0 up` before starting the master.

### Master Does Not Work After Switching Between Native and Generic

**Cause**: After switching driver modes, the NIC is not reconfigured according to the chapter for the corresponding mode, or the `deb` package versions do not match.

**Solution**: Refer to "Switching the NIC Used by the Native Driver" and "Network Configuration Before Use" to reconfigure; when upgrading via `deb`, ensure the two EtherCAT packages have matching version numbers.

### Automatic NIC Start/Stop (Supported After EtherCAT igh Master 1.6.4)

:::info
**New version support**: Newer versions of the EtherCAT igh master (after version 1.6.4) have configuration and startup scripts that support automatically bringing up ports (the command `ip link set dev eth0 up` was added to the startup script). If your version does not support automatic enabling, you can manually execute the above command.
:::
1. Modify `/etc/ethercat.conf` to add the corresponding NIC to the `UPDOWN_INTERFACES` variable. For example, add the eth0 interface so that when running `ethercatctl start` or `ethercatctl stop`, the corresponding network interface is automatically brought UP/DOWN.
    ```bash
    #
    # List of interfaces to bring up and down automatically.
    #
    # Specify a space-separated list of interface names (such as eth0 or
    # enp0s1) that shall be brought up on `ethercatctl start` and down on
    # `ethercatctl stop`.
    #
    # When using the generic driver, the corresponding Ethernet device has to be
    # activated before the master is started, otherwise all frames will time out.
    # This the perfect use-case for `UPDOWN_INTERFACES`.
    #
    UPDOWN_INTERFACES="eth0"
    ```
