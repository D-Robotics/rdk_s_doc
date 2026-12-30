---
title: "PTP / gPTP Time Synchronization"
sidebar_position: 17
description: "Configure the multi-port PTP/gPTP time synchronization service hobot-timesync with srpi-config and verify synchronization"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# PTP / gPTP Time Synchronization

This page describes how to configure the hobot-timesync service with srpi-config. srpi-config provides graphical management and configuration for hobot-timesync, and the service is disabled by default. After reading this page, you can configure the role and protocol of PTP (Precision Time Protocol) / gPTP (generalized Precision Time Protocol) for each Ethernet port, configure phc2sys alignment and the system clock source, and verify that synchronization succeeds.

The hobot-timesync service runs one ptp4l instance for each Ethernet port and supports gPTP and PTP E2E (End-to-End delay measurement mechanism) / P2P (Peer-to-Peer delay measurement mechanism):

- A board Ethernet port can act as the master clock (master) to provide time to sensors such as cameras, LiDAR, and IMU (Inertial Measurement Unit).
- A board Ethernet port can also act as the slave clock (slave) to follow an external master clock.
- phc2sys aligns the PHC (PTP Hardware Clock) of one Ethernet port to another port, or synchronizes the system clock.

For basic usage of the system clock, RTC, and NTP, see [Clock and RTC Synchronization](/System_configuration/rtc_ntp).

:::note Version Availability
The Time Sync feature of srpi-config is provided by the hobot-timesync service of the hobot-configs package and requires hobot-configs and hobot-io 5.3.0 or later (see [srpi-config Tool Configuration](./srpi_config/overview.md)). S100 4.0.5 does not have this menu; use [Running ptp4l / phc2sys Manually](#manual_ptp4l) in this document.
<DocScope products="RDK S600">

S600 5.3.0 and later already include this service.

</DocScope>
:::

## Capabilities

The hobot-timesync service provides the capabilities in the following table; each item is configured independently.

| Configuration Item | Capability |
|---|---|
| Ethernet port role | Set independently per port: master (master clock), slave (slave clock), or off |
| Ethernet port protocol | Selected independently per port: gPTP (IEEE 802.1AS, Layer 2 transport), PTP E2E, or PTP P2P (IEEE 1588, UDP/IPv4) |
| phc2sys | Configured independently. Select the PHC of one port as the source; targets can be other ports, the system clock CLOCK_REALTIME, or both. If not configured, phc2sys does not run, and whether the port PHCs align with each other is determined entirely by the configuration |
| Relationship with NTP | When CLOCK_REALTIME is a target, the service stops NTP (systemd-timesyncd) and the ntp line shows status(disabled). NTP resumes automatically after the service stops |

The MCU time sync chain (`timesync_sample` synchronizes the MCU RTC via IPC) is outside the scope of this service: for procedures, see [Time Synchronization Solution](/Advanced_development/solutions/technical_solutions/time_synchronization/software_config#quick_start); for parameters, see [Joint Synchronization with timesync_sample and the MCU](/Advanced_development/solutions/technical_solutions/time_synchronization/software_config#timesync_sample) on the same page. To understand the entire alignment chain from the sensor interface perspective, see [Time Synchronization Technical Solution](/Advanced_development/solutions/technical_solutions/time_synchronization/hardware).

## Configuration Methods

hobot-timesync provides three configuration methods: the srpi-config menu, non-interactive commands, and the configuration file. After reading this section, you can configure and apply the Ethernet port role, phc2sys, and NTP.

### Menu Entry

**Step 1: Run srpi-config as root**
```bash
sudo srpi-config
```
Expected result: The srpi-config main menu opens.

**Step 2: Select `3 Interface Options`**

Expected result: The Interface Options list opens.

**Step 3: Select `I7 Time Sync`**

Expected result: The Time Sync list opens. The menu is arranged in rows by service:

- Port rows: one row for each Ethernet port that supports hardware timestamping (T1 eth0 and T2 eth1 on S100; T1 eth0 through T4 eth3 on S600), showing the ptp4l configuration of that port, for example `Ptp4l config slave (gPTP) (timesync mode)`.
- phc2sys row: the current configuration appears in parentheses. When not configured, it shows `Phc2sys config Source disabled (timesync mode)`.
- ntp row: the NTP service status.

<DocScope products="RDK S100">

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-ports_s100.png?v=2" alt="Time Sync top-level list on S100: T1 eth0, T2 eth1, T3 phc2sys, T4 ntp" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

<DocScope products="RDK S600">

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-ports_s600.png?v=2" alt="Time Sync top-level list on S600: T1–T4 eth0–eth3, T5 phc2sys, T6 ntp" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

### Port Rows

After selecting a port, the ptp4l role menu opens; select master or slave, then select the protocol:

| Option | Role | Protocol Submenu |
|---|---|---|
| P1 master | The PHC of this port is the master clock of the LAN | T1 gPTP, T2 PTP(E2E), T3 PTP(P2P) |
| P2 slave | This port follows the master clock of the LAN | T1 gPTP, T2 PTP(E2E), T3 PTP(P2P) |
| P3 off | Disables ptp4l on this port | None |

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-role-menu_s100.png?v=2" alt="Port role menu: P1 master, P2 slave, P3 off (S100)" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-proto-menu_s100.png?v=2" alt="Protocol menu: T1 gPTP, T2 PTP(E2E), T3 PTP(P2P)" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

### phc2sys Row

In the phc2sys row, select the source first, then check the targets:

| Layer | Option | Meaning |
|---|---|---|
| Source | P1 eth0, P2 eth1, and so on, one item for each enabled port | Select this port's PHC as the phc2sys source |
| Source | The last item, disable | Disables phc2sys; no phc2sys runs |
| Target | I1, I2, I3, and so on, one item for each enabled port other than the source; press Space to check. On S600, when eth0 is the source, these are I1 eth1, I2 eth2, and I3 eth3 | Aligns this port's PHC to the source; the item text is `eth0 timesync to eth1` |
| Target | The last item, CLOCK_REALTIME; press Space to check | The system clock follows the source PHC; the item text is `eth0 timesync to CLOCK_REALTIME` |

Constraints and effects:

- Multiple targets can be checked at the same time, so one source aligns multiple ports and synchronizes the system clock.
- The source must be an enabled (not off) port, and the target cannot be the source itself. When a port is changed to off, it is automatically removed from the targets. If that port is the source, phc2sys is automatically disabled.
- After CLOCK_REALTIME is checked, the service stops NTP and the ntp line shows status(disabled); the message shown after applying explains this.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-phc2sys-source_s100.png?v=2" alt="phc2sys source menu: P1 eth0, P2 eth1 Is Phc2sys Source, P3 disable (S100)" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-phc2sys-targets_s100.png?v=2" alt="phc2sys target checkboxes: eth0 timesync to eth1, eth0 timesync to CLOCK_REALTIME (S100)" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

### NTP Row

The ntp row shows and configures the current state of systemd-timesyncd:

- S1 Enable and start systemd-timesyncd: enables and starts NTP. If phc2sys is synchronizing to CLOCK_REALTIME, NTP stays stopped, and the menu indicates that NTP is enabled but stopped because the PHC synchronizes the system clock, until the CLOCK_REALTIME target is removed.
- S2 Disable and stop systemd-timesyncd: stops and disables NTP.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/02_System_configuration/image/srpi-config/time-sync-ntp-menu_s100.png?v=2" alt="NTP row menu: S1 Enable and start systemd-timesyncd, S2 Disable and stop systemd-timesyncd" style={{ width: '65%', maxWidth: '640px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Non-Interactive Commands

For scripts or batch configuration, call the commands below directly; choose one of each command as needed:
```bash
sudo srpi-config nonint do_timesync eth0 master-e2e                  # Use eth0 as the PTP E2E master clock
sudo srpi-config nonint do_timesync eth1 slave-gptp                  # Use eth1 as the gPTP slave clock
sudo srpi-config nonint do_timesync eth1 off                         # Disable ptp4l on eth1
sudo srpi-config nonint do_timesync phc2sys off                      # Disable phc2sys
sudo srpi-config nonint do_timesync phc2sys eth1 eth0 CLOCK_REALTIME # Use eth1 PHC as source: align to eth0 and sync the system clock
```
Expected result: The command returns 0. The source must be an enabled port, and targets must be enabled ports other than the source or CLOCK_REALTIME; otherwise, the command returns 1 without changing the configuration.

### Configuration File

The srpi-config menu writes the configuration to `/etc/default/hobot-timesync`. The file can be edited manually; restart the service after editing for the change to take effect:

```bash
sudo systemctl restart hobot-timesync
```

The ptp4l configuration file path actually used by the service is determined by the process arguments shown in `ps`.

| Key | Meaning | Default |
|---|---|---|
| TIMESYNC_PORT_ethX | One line per port; the value is role-protocol or off ([value examples](#non-interactive-commands)). Only ports listed here are managed by the service | eth0=master-gptp |
| TIMESYNC_PHC2SYS_SOURCE | Source port for phc2sys; none means phc2sys does not run | none |
| TIMESYNC_PHC2SYS_TARGETS | Space-separated target list: other enabled ports and CLOCK_REALTIME, or both. Ignored when the source port is none | Empty |
| TIMESYNC_UTC_OFFSET | Number of seconds to subtract when synchronizing to CLOCK_REALTIME when the source port is not a slave port; 37 means the PHC uses the TAI (International Atomic Time) timescale. When the source port is a slave, this value is not used; conversion uses the master clock's currentUtcOffset | 37 |

Upgrading hobot-configs preserves the user configuration in this file; the package backs up and restores it before and after installation.

## Running ptp4l / phc2sys Manually (Debugging) {#manual_ptp4l}

srpi-config is the official configuration path and generates and maintains the ptp4l and phc2sys processes for each port. Manual commands are suitable for debugging, earlier system versions, or fixed commands given in sample documentation.

### Command Examples

Master side (the board provides time to devices such as LiDAR):
```bash
ptp4l -i eth0 -f /usr/hobot/lib/pkgconfig/automotive-master.cfg -m -l 7
```

Equivalent commands used by the multi-sensor time synchronization sample:
```bash
ptp4l -H -2 -f /usr/share/doc/linuxptp/configs/automotive-master.cfg -i eth0 -p /dev/ptp0 -m
```

Slave side (follows an external gPTP master and synchronizes the PHC to the system time):
```bash
systemctl stop systemd-timesyncd
ptp4l -i eth0 -f /usr/hobot/lib/pkgconfig/automotive-slave.cfg -m -l 7 > ptp4l.log &
phc2sys -s eth0 -c CLOCK_REALTIME --transportSpecific=1 -m --step_threshold=1000 -w > phc2sys.log &
```

`automotive-master.cfg` and `automotive-slave.cfg` are standard linuxptp automotive profile configurations, installed in `/usr/hobot/lib/pkgconfig/` on the board by the hobot package; use `cat` to view them.

Slave-side log example:

```text
  ptp4l[8330.884]: PI servo: sync interval 1.000 kp 0.700 ki 0.300000
  ptp4l[8330.885]: master offset 21 s3 freq -391 path delay 690
  ptp4l[8330.998]: port 1: delay timeout
  ptp4l[8330.999]: delay filtered 689 raw 687
  ptp4l[8331.884]: master offset 35 s3 freq -371 path delay 689
  ptp4l[8332.885]: master offset 47 s3 freq -349 path delay 689
  ptp4l[8333.885]: master offset 50 s3 freq -332 path delay 689
  ptp4l[8334.885]: master offset 22 s3 freq -345 path delay 689
```

Master-side log example:

```text
  ptp4l[3469.136]: config item /var/run/ptp4l.inhibit_delay_req is 1
  ptp4l[3469.136]: config item (null).uds_address is '/var/run/ptp4l'
  ptp4l[3469.136]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
  ptp4l[3469.136]: config item (null).slaveOnly is 0
  ptp4l[3469.136]: port 1: received link status notification
  ptp4l[3469.136]: interface index 2 is up
  ptp4l[3469.261]: port 1: master sync timeout
  ptp4l[3469.386]: port 1: master sync timeout
  ptp4l[3469.511]: port 1: master sync timeout
  ptp4l[3469.636]: port 1: master sync timeout
  ptp4l[3469.761]: port 1: master sync timeout
  ptp4l[3469.886]: port 1: master sync timeout
```

### Version Support for the E2E Delay Measurement Mechanism {#e2e_delay}

P2P delay measurement is supported by default. The version support for the E2E delay measurement mechanism is as follows:

<DocScope products="RDK S100" versions=">= 4.1.0">

S100 4.1.0 and later support the E2E delay measurement mechanism; no additional operations are required.

</DocScope>
<DocScope products="RDK S600" versions=">= 5.1.0">

S600 5.1.0 and later support the E2E delay measurement mechanism; no additional operations are required.

</DocScope>

<DocScope products="RDK S100" versions="< 4.1.0">

When using the E2E delay measurement mechanism on earlier S100 versions, ptp4l reports `received DELAY_REQ without timestamp`. Modify the kernel driver `source/hobot-drivers/ethernet/hobot/hobot_eth_super_ptp.c` to stop forcing `PTP_TCR_TSEVNTENA` (keep only `PTP_TCR_CSC`):

```diff
diff --git a/ethernet/hobot/hobot_eth_super_ptp.c b/ethernet/hobot/hobot_eth_super_ptp.c
--- a/ethernet/hobot/hobot_eth_super_ptp.c
+++ b/ethernet/hobot/hobot_eth_super_ptp.c
@@ -355,7 +355,7 @@ s32 ptp_set_ts_config(struct net_device *ndev, struct ifreq *ifr)
   } else {
     value = (u32)(PTP_TCR_TSENA|PTP_TCR_TSCFUPDT|PTP_TCR_TSCTRLSSR|(ctr_config.tstamp_all)|(ctr_config.ptp_v2)|(ctr_config.ptp_over_ethernet)| \
       (ctr_config.ptp_over_ipv6_udp)|(ctr_config.ptp_over_ipv4_udp)|(ctr_config.ts_event_en)|(ctr_config.ts_master_en)|(ctr_config.snap_type_sel));
-    value |= (u32)(PTP_TCR_CSC | PTP_TCR_TSEVNTENA);
+    value |= (u32)PTP_TCR_CSC;
     value &= (u32)~PTP_TCR_SNAPTYPSEL_2;
```

After modifying, rebuild the kernel.

</DocScope>

<DocScope products="RDK S600" versions="< 5.1.0">

When using the E2E delay measurement mechanism on earlier S600 versions, ptp4l reports `received DELAY_REQ without timestamp`. Modify the kernel driver `source/hobot-drivers/ethernet/hobot/hobot_eth_super_ptp.c` to stop forcing `PTP_TCR_TSEVNTENA` (keep only `PTP_TCR_CSC`):

```diff
diff --git a/ethernet/hobot/hobot_eth_super_ptp.c b/ethernet/hobot/hobot_eth_super_ptp.c
--- a/ethernet/hobot/hobot_eth_super_ptp.c
+++ b/ethernet/hobot/hobot_eth_super_ptp.c
@@ -355,7 +355,7 @@ s32 ptp_set_ts_config(struct net_device *ndev, struct ifreq *ifr)
   } else {
     value = (u32)(PTP_TCR_TSENA|PTP_TCR_TSCFUPDT|PTP_TCR_TSCTRLSSR|(ctr_config.tstamp_all)|(ctr_config.ptp_v2)|(ctr_config.ptp_over_ethernet)| \
       (ctr_config.ptp_over_ipv6_udp)|(ctr_config.ptp_over_ipv4_udp)|(ctr_config.ts_event_en)|(ctr_config.ts_master_en)|(ctr_config.snap_type_sel));
-    value |= (u32)(PTP_TCR_CSC | PTP_TCR_TSEVNTENA);
+    value |= (u32)PTP_TCR_CSC;
     value &= (u32)~PTP_TCR_SNAPTYPSEL_2;
```

After modifying, rebuild the kernel.

</DocScope>

## Checking Status

This section provides check commands and log criteria for confirming successful synchronization. After reading, you can determine whether the slave port is locked to the master clock and which time source the system clock follows.

**Step 1: Run the check commands (run one of the commands as needed)**
```bash
systemctl status hobot-timesync          # Whether the service is active, process status, and PHC offset output
sudo journalctl -u hobot-timesync -f     # Live logs; press Ctrl+C to exit
sudo phc_ctl /dev/ptp1 cmp               # Offset between the PHC and the system clock
systemctl is-active systemd-timesyncd    # Whether NTP is running
timedatectl                              # Whether the system clock is synchronized
```
Expected result: Lines indicating synchronization appear in the log as described in the following table.

<!-- TODO(Image): Example command-line check output, capturing key lines from systemctl status hobot-timesync, the phc2sys process in ps, portState SLAVE from pmc, phc_ctl cmp, and timedatectl. Suggested file name: time-sync-status-check_s600.png, placed in the OSS directory doc/img/02_System_configuration/image/ -->

| What You See | Meaning |
|---|---|
| ptp4l: master offset 58 s3 freq +2511 path delay 4096 | The slave port has locked to the master clock. s2 means locked; s3 means stable lock. An offset in the hundreds-of-nanoseconds range is normal; path delay is about 4 µs for a direct connection and about 20 µs through a switch |
| phc2sys: CLOCK_REALTIME phc offset -12 s2 | The system clock has followed the source PHC, with an offset of tens of nanoseconds |
| phc2sys: eth0 phc offset 72 s2 | The PHC of target port eth0 has aligned to the source PHC |
| hobot-timesync: phc2sys: eth1 -> eth0 CLOCK_REALTIME | Current phc2sys source and targets |
| hobot-timesync: phc2sys: disabled | phc2sys is not running |
| hobot-timesync: system clock fed by the eth1 PHC; stopping systemd-timesyncd.service | Targets include CLOCK_REALTIME, so NTP has been stopped |
| hobot-timesync: system clock fed by NTP (systemd-timesyncd.service) | Targets do not include CLOCK_REALTIME, so the system clock is maintained by NTP |
| hobot-timesync: warning: system clock fed by ethX, which is not a slave port | The source port is not a slave port; the system clock follows a free-running PHC with nothing correcting it |
| portState SLAVE | The port has selected a master clock and is synchronizing |
| portState FAULTY | The port link is down. A port configured as master with no cable connected also reports this; it recovers automatically after the cable is connected |

A log excerpt of a normal boundary clock plus system clock synchronization (eth1 is the slave port and phc2sys source, and eth0 is the master port):

```text
hobot-timesync: system clock fed by the eth1 PHC; stopping systemd-timesyncd.service
hobot-timesync: ports: eth0 eth1
hobot-timesync: phc2sys: eth1 -> eth0 CLOCK_REALTIME
hobot-timesync: ptp4l eth0 (master-gptp) pid=254874
hobot-timesync: ptp4l eth1 (slave-gptp) pid=254883
hobot-timesync: phc2sys -s eth1 -c eth0 -O 0 --step_threshold=0.001 pid=254884
hobot-timesync: phc2sys -s eth1 -c CLOCK_REALTIME -z /run/hobot-timesync/ptp4l-eth1 -w --transportSpecific=1 --step_threshold=1 pid=254892
ptp4l[358942.082]: master offset         50 s3 freq   +2635 path delay      4116
phc2sys[358942.301]: eth0 phc offset        72 s2 freq    -212 delay   2135
phc2sys[358942.423]: CLOCK_REALTIME phc offset      -147 s2 freq   +8882 delay    625
```

## Notes

:::note The Three Protocols Use Different Transport Layers; Confirm the Peer Before Configuration
- gPTP uses Layer 2 and does not require an IP address; the destination MAC is 01:80:C2:00:00:0E.
- PTP E2E and PTP P2P use UDP/IPv4; the Ethernet ports on both ends must be on the same subnet.
- The peer protocol must match: gPTP to gPTP, E2E to E2E, P2P to P2P.
:::

:::warning Only One Source Can Maintain the System Clock
Do not enable NTP and PHC at the same time.
- After CLOCK_REALTIME is checked as a phc2sys target, the ntp line showing status(disabled) is expected behavior, not a fault; the message shown after applying explains this.
- If you select S1 in the ntp row at this time, NTP is enabled but stays stopped, and the menu indicates this until the CLOCK_REALTIME target is removed.
- NTP resumes automatically after the service stops, including a manual systemctl stop. When the service is running and the targets do not include CLOCK_REALTIME, NTP starts automatically.
:::

## FAQ

### Slave Port Not Locked

- Cause: The peer has no master clock, the Ethernet cable is not properly connected, or the protocols on both ends differ.
- Solution: Confirm that the peer is started and uses the same protocol. Use pmc to check whether the peer's portState is MASTER.

### ntp Row Shows status(disabled) but S2 Was Not Selected

- Cause: The phc2sys targets include CLOCK_REALTIME, so the service stopped NTP.
- Solution: This is expected behavior. Remove the CLOCK_REALTIME target in the phc2sys row, and NTP resumes automatically.
