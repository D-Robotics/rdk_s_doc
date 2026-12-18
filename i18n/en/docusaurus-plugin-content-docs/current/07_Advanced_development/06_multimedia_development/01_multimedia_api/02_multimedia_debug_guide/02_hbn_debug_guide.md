---
sidebar_position: 2
title: HBN Debug Guide
description: Multimedia HBN pipeline statistics nodes, logs, and system-level fault localization
---

# HBN Debug Guide

## Statistics Nodes

Statistics nodes are distributed under sysfs (`/sys/class/vps/flow/`), debugfs (`/sys/kernel/debug/`), and procfs (`/proc`), and are the primary observation method for system-level debugging. The paths and commands below are based on actual on-board measurements; platform-specific values are marked by the `DocScope` tags in each section.

### vflow Path Statistics (Frame Rate, Latency, Frame Drops)

The frame rate, latency, and frame drop statistics of a vflow path are distributed under `/sys/class/vps/flow/`, carried by the three files `fps_stats`, `delay_stats`, and `drop_stats`. In each table, `flowid`/`module`/`ctx_id`/`chn` identify the path and channel; `/sys/kernel/debug/vps/vio_stats` is a merged summary view of the three tables (in some driver versions it is not refreshed in real time at runtime; use `flow/*` for troubleshooting).

```bash
cat /sys/class/vps/flow/fps_stats      # Frame rate
cat /sys/class/vps/flow/delay_stats   # Latency
cat /sys/class/vps/flow/drop_stats     # Frame drop statistics
cat /sys/class/vps/flow/drop_info     # Dropped frame details (frameid of most recent drops)
```

<DocScope products="RDK S600">

Example `fps_stats` output (pipeline running, IMX219 single path vin4→isp3→ynr3→pym3):

```text
flowid    module    ctx_id    chn      fcount   avg_fps   cur_fps
0         vin4      0         
                              0            363    30.448     0.000
                              8            362    30.416     0.000
0         ynr3      0         
                              0            362    30.416     0.000
0         pym3      0         
                              0            362    30.416     0.000
                              8            362    30.421     0.000
```

</DocScope>

<DocScope products="RDK S100">

Example `fps_stats` output (pipeline running, IMX219 single path vin0→isp1→ynr1→pym1):

```text
flowid    module    ctx_id    chn      fcount   avg_fps   cur_fps
0         vin0      0         
                              0           665    30.428     0.000
                              8           664    30.411     0.000
0         ynr1      0         
                              0           664    30.411     0.000
                              8           664    30.414     0.000
0         pym1      0         
                              0           664    30.411     0.000
                              8           664    30.414     0.000
```

</DocScope>

<DocScope products="RDK S600">

`delay_stats` outputs the frame latency (in ms) of each channel, for example (pipeline running):

```text
flowid    module    ctx_id    chn   cur_delay_ms min_delay_ms avg_delay_ms max_delay_ms
0         vin4      0         
                              0                0            0            0            0
                              8               20           20           20           20
0         ynr3      0         
                              0               20           20           20           20
0         pym3      0         
                              0               20           20           20           20
                              8               22           22           22           22
```

</DocScope>

<DocScope products="RDK S100">

`delay_stats` outputs the frame latency (in ms) of each channel, for example (pipeline running):

```text
flowid    module    ctx_id    chn   cur_delay_ms min_delay_ms avg_delay_ms max_delay_ms
0         vin0      0         
                              0                0            0            0            0
                              8               20           20           20           20
0         ynr1      0         
                              0               20           20           20           20
                              8               22           22           22           22
0         pym1      0         
                              0               20           20           20           20
                              8               22           22           22           22
```

</DocScope>

<DocScope products="RDK S600">

`drop_stats` lists the `hw drop`/`sw drop`/`user drop` counts per channel, for example (pipeline running, no frame drops):

```text
flowid    module    ctx_id    chn  drop_type   drop_cnt   avg_fps   cur_fps
0         vin4      0         
                              0    hw drop            0     0.000     0.000
                              0    sw drop            0     0.000     0.000
                              0    user drop          0     0.000     0.000
0         pym3      0         
                              0    hw drop            0     0.000     0.000
                              0    sw drop            0     0.000     0.000
                              0    user drop          0     0.000     0.000
```

</DocScope>

<DocScope products="RDK S100">

`drop_stats` lists the `hw drop`/`sw drop`/`user drop` counts per channel, for example (pipeline running, no frame drops):

```text
flowid    module    ctx_id    chn  drop_type   drop_cnt   avg_fps   cur_fps
0         vin0      0         
                              0    hw drop            0     0.000     0.000
                              0    sw drop            0     0.000     0.000
                              0    user drop          0     0.000     0.000
0         pym1      0         
                              0    hw drop            0     0.000     0.000
                              0    sw drop            0     0.000     0.000
                              0    user drop          0     0.000     0.000
```

</DocScope>

`drop_info` outputs the frameids of the most recent dropped frames. When there are no drops, each slot is `F00000000`, and `head_index` and `last_drop_frameid` are also given, which can be used to locate the exact frame at which the drop occurred:

```text
pipe 0: [F00000000] [F00000000] [F00000000] [F00000000] [F00000000] [F00000000] 
      : head_index 0 last_drop_frameid 0 
```

When the pipeline is not running, the three statistics tables (`fps_stats`/`delay_stats`/`drop_stats`) output only the header, and `drop_info` is empty.

Field description:

- `flowid`/`module`/`ctx_id`/`chn` identify a specific output channel of a path; use these four columns to narrow down the target first when troubleshooting.
- `fcount` is the cumulative frame count. If `fcount` does not grow, the channel is producing no data; check upstream.
- `avg_fps`/`cur_fps` are the average and current frame rates. If `cur_fps` is 0 while `fcount` keeps growing, it usually means capture is running but the output is blocked or not retrieved in time.
- `cur_delay_ms`/`min_delay_ms`/`avg_delay_ms`/`max_delay_ms` are the frame latency statistics of the channel, in milliseconds. If `max_delay_ms` is abnormally large, check whether downstream processing or frame retrieval is timely.
- `drop_type` is divided into `hw drop` (dropped by hardware), `sw drop` (dropped by software), and `user drop` (dropped because the user did not retrieve the frame in time). Growth in `drop_cnt` corresponds to drops at different layers and is the primary indicator for stuttering troubleshooting.

### Timestamp Information

`/sys/class/vps/flow/vio_delay` outputs the timestamps of the most recent frames of each path. The columns are FS (frame start) / FE (frame end) / QB (queue buffer) / DQ (dequeue), in seconds with nanosecond precision. This is the basis for locating frame timing and synchronization jitter:

```bash
cat /sys/class/vps/flow/vio_delay
```

Example output:

```text
------------------------------- pipe 0 vio info -------------------------------
frameid  module FS              FE              QB              DQ
00000001 vin    00322673.775402 00322673.795849 00322673.795888 00322673.775377
00000002 vin    00322673.808294 00322673.828748 00322673.828782 00322673.808285
00000003 vin    00322673.841204 00322673.861661 00322673.861698 00322673.841194

00000001 isp    00322673.795884 00322673.797801 00322673.797803 00322673.797797
00000002 isp    00322673.828780 00322673.830686 00322673.830687 00322673.830683
00000003 isp    00322673.861695 00322673.863599 00322673.863600 00322673.863595
```

As the path extends, the `module` column shows nodes such as `vin`→`isp`→`ynr`→`pym` in order. Compare the FS/FE of adjacent nodes row by row to locate timing anomalies in a specific segment.
### vflow Path Information

`/sys/class/vps/flow/path_stat` outputs the node connection topology of the currently running paths, used to confirm whether the actual pipeline links match expectations:

```bash
cat /sys/class/vps/flow/path_stat
```

Example output:

<DocScope products="RDK S600">

```text
(active)[S0] vin4_C0*-m2m-isp3_C0*-otf-ynr3_C0(dma)-otf-pym3_C0(dma)
```

</DocScope>

<DocScope products="RDK S100">

```text
(active)[S0] vin0_C0*-m2m-isp1_C0*-otf-ynr1_C0(dma)-otf-pym1_C0(dma)
```

</DocScope>

- `S[N]` is the flowid; `active`/`inactive` indicates whether the path is running (after stopping, the last link is retained and marked `inactive`).
- The number after a node name is the hardware hw_id, `C[N]` is the software ctx_id, and `*` marks the entry node.
- `dma` means the node output goes to DDR, `m2m` means offline transfer to the next stage, and `otf` means direct connection to the next stage.

### Frame Rate Information

`/sys/class/vps/flow/fps` outputs the frame rate of the input/output channels of each vnode per path, used to quickly confirm whether every node in the chain is producing frames:

```bash
cat /sys/class/vps/flow/fps
```

Example output (pipeline running):

<DocScope products="RDK S600">

```text
Flow0 FPS
vin4 ctx 0: | ich0 31 | och0 31 | och1  0 | och3  0 | och4  0 |
isp3 ctx 0: | ich0  0 | och0  0 |
ynr3 ctx 0: | ich0 31 | ich1  0 | och0 31 |
pym3 ctx 0: | ich0 31 | och0 31 |
```

</DocScope>

<DocScope products="RDK S100">

```text
Flow0 FPS
vin0 ctx 0: | ich0  30 | och0  30 | och1   0 | och3   0 | och4   0 |
isp1 ctx 0: | ich0   0 | och0   0 |
ynr1 ctx 0: | ich0  30 | ich1   0 | och0  30 |
pym1 ctx 0: | ich0  30 | och0  30 |
```

</DocScope>

`ich`/`och` are input/output channels followed by the frame rate; `0` means the channel is not outputting frames. This complements `fps_stats`: `fps_stats` gives the cumulative `fcount` and average/current frame rate, while `flow/fps` visually shows the real-time frame rate of each channel of every node, making it easy to locate where frames are dropped between adjacent nodes. Under debugfs, `/sys/kernel/debug/vps/fps` is a summary view with the same functionality.

### Driver Buffer Status

The buffer status of the frame manager reflects memory usage and flow health:

```bash
cat /sys/kernel/debug/vps/fmgr_stats
```

Example output (pipeline running):

<DocScope products="RDK S600">

```text
----------------------------------------------------------
flowid    module    cid chn   FREE   REQ   PRO   COM  USED
----------------------------------------------------------
0         vin4      0   0      16     0     0     0     0
0         vin4      0   8       0     4     2     0     0
0         isp3      0   0      10     0     0     0     6
0         ynr3      0   1      13     1     0     1     1
0         ynr3      0   8       0     1     0     0     2
0         pym3      0   8       0     3     0     0     0
```

</DocScope>

<DocScope products="RDK S100">

```text
----------------------------------------------------------
flowid    module    cid chn   FREE   REQ   PRO   COM  USED
----------------------------------------------------------
0         vin0      0   0       16     0     0     0     0
0         vin0      0   8        0     4     2     0     0
0         isp1      0   0       10     0     0     0     6
0         isp1      0   8       16     0     0     0     0
0         ynr1      0   0       16     0     0     0     0
0         ynr1      0   1       13     1     0     1     1
0         ynr1      0   8        0     1     0     0     2
0         pym1      0   0       16     0     0     0     0
0         pym1      0   8        0     3     0     0     0
```

</DocScope>

The fields are buffer counts for each state: `FREE` (free), `REQ` (requested), `PRO` (processing), `COM` (completed), and `USED` (in use). If `USED` keeps growing while `FREE` decreases, it indicates slow buffer return or a leak, which is the basis for troubleshooting stuttering and memory issues.

### MIPI Receive (Camera Input) Debug Information

The debug nodes on the camera MIPI receive side (RX) are located under `/sys/class/vps/mipi_hostN/` (sysfs, where `N` is the port number), used to observe the actual RX runtime configuration and error counts.

<DocScope products="RDK S600">

On RDK S600, actual measurement shows that `/sys/class/vps/` contains `mipi_host0` to `mipi_host5`, a total of 6 MIPI RX ports.
</DocScope>

<DocScope products="RDK S100">

On RDK S100, actual measurement shows that `/sys/class/vps/` contains `mipi_host0`, `mipi_host1`, and `mipi_host4`, a total of 3 MIPI RX ports.
</DocScope>

<DocScope products="RDK S600">

```bash
cat /sys/class/vps/mipi_host4/status/cfg      # Actual runtime config, shows not inited when unused
cat /sys/class/vps/mipi_host4/status/icnt     # Counts of each error interrupt type
cat /sys/class/vps/mipi_host4/status/regs     # Register dump: VERSION/N_LANES/PHY/INT_ST_* etc.
cat /sys/class/vps/mipi_host4/status/info     # Runtime info: port, mode, lane, irq number, etc.
```

> The port number depends on how the sensor is actually connected. On RDK S600, the IMX219 is connected to `mipi_host4` in actual measurements; the commands and output examples below are taken from this port.

</DocScope>

<DocScope products="RDK S100">

```bash
cat /sys/class/vps/mipi_host0/status/cfg      # Actual runtime config, shows not inited when unused
cat /sys/class/vps/mipi_host0/status/icnt     # Counts of each error interrupt type
cat /sys/class/vps/mipi_host0/status/regs     # Register dump: VERSION/N_LANES/PHY/INT_ST_* etc.
cat /sys/class/vps/mipi_host0/status/info     # Runtime info: port, mode, lane, irq number, etc.
```

> The port number depends on how the sensor is actually connected. On RDK S100, the IMX219 is connected to `mipi_host0` in actual measurements; the commands and output examples below are taken from this port.

</DocScope>

`status/cfg` shows the actual runtime configuration; when unused it displays `not inited`. The output while IMX219 is running is as follows:

<DocScope products="RDK S600">

```text
phy            : 0 dphy
lane           : 2
datatype       : 0x12b
fps            : 30
mclk           : 24 -> ignore
mipiclk        : 1728 Mbps -> 864Mbps/lane
width          : 1920
height         : 1080
linelenth      : 3555
framelenth     : 1620
settle         : 0
channel_num    : 4
channel_sel[0] : 0
channel_sel[1] : 1
channel_sel[2] : 2
channel_sel[3] : 3
```

</DocScope>

<DocScope products="RDK S100">

```text
phy            : 0 dphy
lane           : 2
datatype       : 0x12b
fps            : 30
mclk           : 24 -> ignore
mipiclk        : 1728 Mbps -> 864Mbps/lane
width          : 1920
height         : 1080
linelenth      : 3555
framelenth     : 1620
settle         : 0
ppi_pg         : 0
hsaTime        : 8
hbpTime        : 8
hsdTime        : 1
channel_num    : 4
channel_sel[0] : 0
channel_sel[1] : 1
channel_sel[2] : 2
channel_sel[3] : 3
```

</DocScope>

`status/icnt` shows the error interrupt counts for each type. Normally all should be 0; a non-zero value indicates an error on the MIPI link. The output while running is as follows (no errors, all 0):

```text
st_main        : 0
phy_fatal      : 0
pkt_fatal      : 0
frm_fatal      : 0
bndry_frm_fatal: 0
seq_frm_fatal  : 0
crc_frm_fatal  : 0
pld_crc_fatal  : 0
data_id        : 0
ecc_corrected  : 0
phy            : 0
pkt            : 0
line           : 0
ipi            : 0
ipi2           : 0
ipi3           : 0
ipi4           : 0
ipi5           : 0
ipi6           : 0
ipi7           : 0
ipi8           : 0
ap_generic     : 0
ap_ipi         : 0
ap_ipi2        : 0
ap_ipi3        : 0
ap_ipi4        : 0
ap_ipi5        : 0
ap_ipi6        : 0
ap_ipi7        : 0
ap_ipi8        : 0
logger_err     : 0
```

`status/regs` is the MIPI RX register dump, used to check the lane count, PHY status, and interrupt bits. `N_LANES` is 0-based (`0x1` means 2 lanes, corresponding to `lane:2` in `cfg`); `PHY_RX`/`PHY_STOPSTATE` reflect the PHY link status and are non-zero during normal reception; each `INT_ST_*` is an interrupt status bit, normally 0, and `INT_MSK_*` is the corresponding interrupt mask. Excerpt:

<DocScope products="RDK S600">

```text
0x000: 0x30313533  - VERSION
0x004: 0x1         - N_LANES
0x008: 0x1         - CSI2_RESETN
0x040: 0x1         - PHY_SHUTDOWNZ
0x044: 0x1         - DPHY_RSTZ
0x048: 0x30000     - PHY_RX
0x04c: 0x3         - PHY_STOPSTATE
0x088: 0x12b       - IPI_DATA_TYPE
0x00c: 0x0         - INT_ST_MAIN
0x0e0: 0x0         - INT_ST_PHY_FATAL
0x0f0: 0x0         - INT_ST_PKT_FATAL
0x110: 0x0         - INT_ST_PHY
0x140: 0x0         - INT_ST_IPI
0x0e4: 0x7010f     - INT_MSK_PHY_FATAL
0x144: 0x7f        - INT_MSK_IPI
```

</DocScope>

<DocScope products="RDK S100">

```text
0x000: 0x30313533  - VERSION
0x004: 0x1         - N_LANES
0x008: 0x1         - CSI2_RESETN
0x040: 0x1         - PHY_SHUTDOWNZ
0x044: 0x1         - DPHY_RSTZ
0x048: 0x10000     - PHY_RX
0x04c: 0x10003     - PHY_STOPSTATE
0x088: 0x12b       - IPI_DATA_TYPE
0x00c: 0x0         - INT_ST_MAIN
0x0e0: 0x0         - INT_ST_PHY_FATAL
0x0f0: 0x0         - INT_ST_PKT_FATAL
0x110: 0x0         - INT_ST_PHY
0x140: 0x0         - INT_ST_IPI
0x0e4: 0x7010f     - INT_MSK_PHY_FATAL
0x144: 0x7f        - INT_MSK_IPI
```

</DocScope>

`status/info` outputs the port, `hw_mode`, `mode`, `lane_mode`, register base address, `irq` number, and `state`, used to confirm hardware instance binding and resources; `state` of `2(start)` means started, and `0(default)` means not started:

<DocScope products="RDK S600">

```text
port           : 4
hw_mode        : g4:0 l4/4 i4
mode           : alone
lane_mode      : 0(4lane)
reg            : 0x37c20000 +0x10000
iomem          : ffff80001a7a0000
phy_reg        : 0x37300000 +0x40000
phy_iomem      : ffff80001bd40000
irq            : 149
state          : 2(start)
```

</DocScope>

<DocScope products="RDK S100">

```text
port           : 0
hw_mode        : g0:0 l4/4 i4
mode           : alone
lane_mode      : 0(4lane)
reg            : 0x37420000 +0x10000
iomem          : ffff80000ce60000
phy_reg        : 0x37200000 +0x40000
phy_iomem      : ffff800010d00000
irq            : 103
state          : 2(start)
```

</DocScope>

- `param/irq_cnt` defaults to 10, limiting the number of error interrupts to avoid excessive error logs. During troubleshooting, you can run `echo 0xffffffff > /sys/class/vps/mipi_hostN/param/irq_cnt` (where N is the actual connected port number) to lift the limit and then observe again.
- MIPI RX has no independent frame start/end (FS/FE) interrupts; "whether there is a stream" is determined by the CIM FS/FE interrupts (see [Video Input - VIN](../04_vin_api.md)).

### MIPI Transmit (Display Output) Debug Information

The MIPI transmit side (CSI TX / DSI TX) is used for Display output, with nodes located at `/sys/kernel/debug/mipi_csi_dev0/` and `/sys/kernel/debug/mipi_dsi_host0/`.

```bash
ls /sys/kernel/debug/mipi_csi_dev0/
# config  curr_irq  idi_fifo  ipi_fifo  trace_log  vpg_hbp  vpg_hfp  vpg_hs  vpg_vbp  vpg_vfp  vpg_vs
cat /sys/kernel/debug/mipi_csi_dev0/config    # CSI TX config
cat /sys/kernel/debug/mipi_dsi_host0/config
```

Under debugfs, the transmit side also has the `mipi_csi_dev1` (same file list as `mipi_csi_dev0`), `csi_panel0`, `csi_panel1`, and `mipi_tx_dphy` nodes; under `mipi_dsi_host0/` there are only three files: `config`, `curr_irq`, and `irq_status`.

When there is no display output task, actual measurements show that all fields of `mipi_csi_dev0/config` are 0; when the CSI TX path is working, actual values are filled in:

```text
  MIPI DEV 0 config:
	 enable: 0
	 mipiclk: 0
	 lane: 0
	 datatype: 0
	 width: 0
	 height: 0
	 linelenth: 0
	 framelenth: 0
	 ipi_lines: 0
	 settle: 0
	 lpclk_mode: 0
	 vpg: 0
	 vpg_mode: 0
	 vpg_hsyncpkt_en: 0
```

`mipi_dsi_host0/config` has the same structure (the DSI side fields include `color_coding`/`hline`/`hbp`/`hsa`/`vfp`/`vbp`/`vsa`/`lp_cmd_en`/`video_mode`, etc.), and actual measurements show that all fields are also 0 when there is no display output task:

```text
  MIPI DSI 0 config:
	 enable: 0
	 mipiclk: 0
	 lane: 0
	 color_coding: 0
	 width: 0
	 height: 0
	 hline: 0
	 hbp: 0
	 hsa: 0
	 vfp: 0
	 vbp: 0
	 vsa: 0
	 lp_cmd_en: 0
	 video_mode: 0
	 vpg: 0
```

After connecting an HDMI monitor and starting the desktop, display output goes through `mipi_dsi_host0`, and `config` is filled with actual values; the timing matches the current DRM mode (the example below is 1280×720@60). At this time `mipi_csi_dev0/config` remains all 0, `curr_irq` is 0, and `idi_fifo`/`ipi_fifo` output `normal`:

```text
  MIPI DSI 0 config:
	 enable: 1
	 mipiclk: 1871
	 lane: 4
	 color_coding: 5
	 width: 1280
	 height: 720
	 hline: 1650
	 hbp: 220
	 hsa: 40
	 vfp: 5
	 vbp: 20
	 vsa: 5
	 lp_cmd_en: 0
	 video_mode: 2
	 vpg: 0
```

- `config` is the current CSI TX configuration, `curr_irq` is the interrupt count, and `trace_log` is the event log.
- `idi_fifo`/`ipi_fifo` are FIFO status; overflow causes frame drops.
- `vpg_*` are test pattern generator parameters, used for screenless self-testing of the TX transmit side.
- Display output is observed through DRM (`/sys/kernel/debug/dri/128/state`, HDMI/Writeback connectors); `mipi_dsi_host0/config` is filled with actual values while display output is running (filled when an HDMI screen is connected), and `mipi_csi_dev0/config` is filled while the CSI TX path is working.
- CSI TX / DSI TX correspond to the `mipi_csi_dev0`, `mipi_csi_dev1`, and `mipi_dsi_host0` lines in `/proc/interrupts`. For display output debugging details, see [Display Output - DISP](../09_disp_api.md).

### ISP Debug Information

ISP debug nodes are distributed under procfs and sysfs:

```bash
ls /proc/ | grep hb_isp
# hb_isp  hb_isp_hw1  hb_isp_hw2  hb_isp_hw3
ls /sys/class/isp_control/
ls /sys/class/isp_sbuf/    # Shared buffer status; check subnodes for the actual ISP instance
```

Actual `ls /sys/class/isp_control/` output (named `isp_hw{N}_control{0..11}`, where `N` is the hardware instance number; excerpt grouped by hardware instance):

<DocScope products="RDK S600">

```text
isp_hw0_control0   isp_hw0_control1   isp_hw0_control2   ...   isp_hw0_control11
isp_hw1_control0   isp_hw1_control1   isp_hw1_control2   ...   isp_hw1_control11
isp_hw2_control0   isp_hw2_control1   isp_hw2_control2   ...   isp_hw2_control11
isp_hw3_control0   isp_hw3_control1   isp_hw3_control2   ...   isp_hw3_control11
```

</DocScope>

<DocScope products="RDK S100">

```text
isp_hw0_control0   isp_hw0_control1   isp_hw0_control2   ...   isp_hw0_control11
isp_hw1_control0   isp_hw1_control1   isp_hw1_control2   ...   isp_hw1_control11
```

</DocScope>

`/sys/class/isp_sbuf/` has the same structure, with names `isp_hw{0..3}_sbuf{0..11}` (on RDK S100, `isp_hw{0,1}_sbuf{0..11}`).

`/proc/hb_isp*` contains the statistics and status of each ISP hardware instance, output per slot (context). The excerpt below shows the active instance output when running a single IMX219 path (on S600 the active instance is `hb_isp_hw3` (i.e. `isp3`), and on S100 it is `hb_isp_hw1`):

<DocScope products="RDK S600">

```text
fw_ctx_count      active          inactive
12                1               11
sched_mode
soft_manual
----------------------------------------------------------------------------------------------
safety_slots      counter         10s/counter
enable            208             0
----------------------------------------------------------------------------------------------
slot      flow_id         base_litmmu     base_phy        data_width  buf_num
4         0               0xff0a4000      0x4208244000      10          3
slot      usecase         mode            s_Width   s_Height
4         remote          native          1920      1080
slot      axi_output      stream_output
4         disable         yuv420
slot      awb_usernum     awb_busynum     awb_freenum
4         0               4               0
slot      ae_usernum      ae_busynum      ae_freenum
4         0               4               0
slot      cur_ustime      max_ustime      min_ustime       avg_ustime
4         1874            1879            1869             1872
slot      input_counter   10s/input_frame mcbe_counter     10s/mcbe_frame
4         0               0               208              0
```

</DocScope>

<DocScope products="RDK S100">

```text
fw_ctx_count      active          inactive
12                2               10
sched_mode
soft_manual
----------------------------------------------------------------------------------------------
safety_slots      counter         10s/counter
enable            1561            304
----------------------------------------------------------------------------------------------
slot      flow_id         base_litmmu     base_phy        data_width  buf_num
0         1               0xff820000      0x401f00000       10          3
slot      usecase         mode            s_Width   s_Height
0         local           native          1920      1080
slot      axi_output      stream_output
0         disable         yuv420
slot      awb_usernum     awb_busynum     awb_freenum
0         0               4               0
slot      ae_usernum      ae_busynum      ae_freenum
0         0               4               0
slot      cur_ustime      max_ustime      min_ustime       avg_ustime
0         2076            2088            2067             2073
slot      input_counter   10s/input_frame mcbe_counter     10s/mcbe_frame
0         365             303             364              304
```

</DocScope>

`active`/`inactive` indicates how many contexts of this ISP instance are running/idle; slots with a `flow_id` other than `255` are active contexts; a non-zero `awb_busynum`/`ae_busynum` indicates that the AWB/AE module is running; `cur_ustime`/`avg_ustime` is the ISP single-frame processing time (μs), and `mcbe_counter` is the ISP output frame count, which is the first-hand basis for determining whether the ISP is outputting images.

<DocScope products="RDK S600">

On RDK S600, actual measurement shows that `/proc/` contains the four ISP hardware instance nodes `hb_isp`, `hb_isp_hw1`, `hb_isp_hw2`, and `hb_isp_hw3`, and `/sys/class/isp_control/` contains `isp_hw{0..3}_control{0..11}`.
</DocScope>

<DocScope products="RDK S100">

On RDK S100, actual on-board measurement shows that `/proc/` contains the two ISP hardware instance nodes `hb_isp` and `hb_isp_hw1`, and `/sys/class/isp_control/` contains `isp_hw{0,1}_control{0..11}`.
</DocScope>

When the image is abnormal, check the ISP nodes first. For tuning details, see [Image Signal Processing - ISP](../05_isp/02_isp_hbn_api.md).

### Interrupt Statistics

To view the overall interrupt distribution, check `/proc/interrupts`, focusing on the vpu, jpu, isp, and mipi related lines:

```bash
cat /proc/interrupts | grep -iE "vpu|jpu|isp|mipi"
```

Example output (the middle of each line contains the per-CPU core counts; per-core counts are omitted here for readability):

<DocScope products="RDK S600">

On RDK S600, actual measurement shows 18 cores in total, and the active ISP instance is `hb_isp3`:

```text
126:  0  0 ... 0   GICv3 659 Edge   36050000.jpu
127:  252 256 ... 252  GICv3 656 Level  36020000.vpu
156:  0  0 ... 0   GICv3 113 Level  37e10000.mipi_csi_dev0
158:  0  0 ... 0   GICv3 111 Level  37e20000.mipi_csi_dev1
161:  0  0 ... 0   GICv3 112 Level  37e30000.mipi_dsi_host0
195:  21 25 ... 28  GICv3 90 Level   hb_isp3
```

</DocScope>

<DocScope products="RDK S100">

On RDK S100, actual on-board measurement shows 6 cores in total (Cortex-A78AE), with 6 columns of per-CPU core counts per line; both the IRQ numbers and GIC interrupt numbers differ from S600. The counts are cumulative since boot — `cim`, `vpu`, and `hb_isp1` are non-zero because a capture/encode pipeline was run before, while other modules that were not run are 0:

```text
 92:  660  862  793  754  780  786   GICv3 142 Level  36020000.vpu
 95:    0    0    0    0    0    0   GICv3 143 Edge   36030000.jpu
100: 1486 1473 1649 1587 1514 1595   GICv3 151 Level  cim
101:    0    0    0    0    0    0   GICv3 161 Level  cim
102:    0    0    0    0    0    0   GICv3 170 Level  cim
103:    0    0    0    0    0    0   GICv3 150 Level  37420000.mipi_host
104:    0    0    0    0    0    0   GICv3 160 Level  37620000.mipi_host
105:    0    0    0    0    0    0   GICv3 165 Level  37c20000.mipi_host
117:    0    0    0    0    0    0   GICv3 145 Level  hb_isp0
122: 2449 2245 2356 2232 2471 2203   GICv3 154 Level  hb_isp1
126:    0    0    0    0    0    0   GICv3 174 Level  37e10000.mipi_csi_dev0
128:    0    0    0    0    0    0   GICv3 173 Level  37e30000.mipi_dsi_host0
```

</DocScope>

The failure of interrupt counts to grow is directly related to the corresponding module not working, making it the first-hand basis for quickly determining "whether a module is active."

## Logs and Dynamic Debugging

In addition to statistics nodes, user-space logs and kernel dynamic debug printing are another type of observation method.

### User-Space Logs

- Set the log level environment variables in the same shell that runs the sample (`export LOGLEVEL=4` for VIN logs, 1=ERR/2=WARN/3=INFO/4=DEBUG; `CAM_LOGLEVEL`/`VPF_LOGLEVEL` control libcam/libvpf logs respectively). Whether a specific variable takes effect depends on the sample implementation.
- View user-space logs: `logcat` (or `logcat -f logcat.txt` to save to disk); on the kernel side, `dmesg | grep -iE "cim|mipi|isp|pym"`.
- Historical logs are located in `/log/usr/`.

### Kernel Dynamic Debugging

Use `dynamic_debug` to enable kernel printing by module or file; `+p` enables and `-p` disables. Examples of available modules on board:

```bash
echo 'module hobot_cim +p' > /sys/kernel/debug/dynamic_debug/control       # CIM
echo 'module hobot_pym_jplus +p' > /sys/kernel/debug/dynamic_debug/control  # PYM
echo 'module hobot_isp +p' > /sys/kernel/debug/dynamic_debug/control        # ISP
echo 'module hobot_stitch +p' > /sys/kernel/debug/dynamic_debug/control     # Stitch
echo 'module hobot_idu_drm +p' > /sys/kernel/debug/dynamic_debug/control    # IDU(Display)
dmesg | grep -i cim                                                         # View logs
echo 'module hobot_cim -p' > /sys/kernel/debug/dynamic_debug/control       # Disable
```

You can also control it at source file granularity (`echo 'file hobot_dev_cim.c +p' > ...`) or function granularity (`echo 'func cim_wait_event +p' > ...`). After enabling, use `dmesg` to observe frame events and error prints of the corresponding module.

## System-Level Fault Localization

This section provides troubleshooting ideas for cross-module faults. Follow the principle of "check segment by segment along the link, check the path before checking the module."

### No Image Output

Confirm segment by segment from upstream to downstream along the capture link:

1. Check MIPI RX: `cat /sys/class/vps/mipi_hostN/status/icnt` (N is the actual port number to which the sensor is connected; IMX219 is measured on `mipi_host4`) to see whether each count is 0, and whether `status/cfg` is `not inited`. If `cfg` is not initialized or `icnt` is non-zero, the MIPI RX is not working or has errors; the problem is in the sensor or MIPI link (wiring and power, sensor initialization, VIN/JSON configuration).
2. Check CIM/VIN: MIPI RX has no independent FS/FE interrupts; "whether there is a stream" is determined by CIM interrupts and frame event prints. Enable CIM driver debug printing with `echo 'module hobot_cim +p' > /sys/kernel/debug/dynamic_debug/control`, then run `dmesg | grep -i cim` to see whether there are frame events; if not, the sensor is not outputting images or the CIM configuration does not match. After troubleshooting, change `+p` back to `-p` to disable it.
3. Check the vflow path: check whether the `fcount` of the target `flowid` in `cat /sys/class/vps/flow/fps_stats` is growing. If it is not growing, the problem is at the VIN/ISP entry.
4. Check the ISP layer: use the `/proc/hb_isp*` node to confirm whether the ISP is outputting images.
5. Check the output side: if ISP/PYM have frames but the display or codec has no output, check the Display and Codec nodes.

### Screen Artifacts or Abnormal Colors

When the image shows artifacts, color cast, or tearing, focus on ISP, PYM, and GDC:

- Whether the ISP output format matches the buffer configuration, see [Image Signal Processing - ISP](../05_isp/02_isp_hbn_api.md).
- Whether the PYM downsampling parameters match the input resolution, see [Video Processing Framework - PYM](../07_vpf_pym_api.md).
- Whether the GDC correction parameters are correct, see [Distortion Correction - GDC](../08_gdc/01_gdc_overview.md).
- Whether the MIPI FIFO overflows (`idi_fifo`/`ipi_fifo`); overflow causes line/field misalignment.

### Stuttering and Frame Drops

For stuttering and frame drops, check three sets of data first:

1. `flow/drop_stats`'s `drop_type` and `drop_cnt`: `hw drop` is mostly due to insufficient bandwidth or processing capability, `sw drop` is mostly due to software scheduling, and `user drop` is due to untimely frame retrieval.
2. `flow/delay_stats`'s `max_delay_ms`: an abnormally large value indicates congestion in some stage.
3. `fmgr_stats`'s `USED`/`FREE`: a persistently high `USED` indicates slow buffer return; check whether downstream releases buffers in time.

### Multi-Channel Synchronization Abnormalities

When multi-channel cameras or synchronization with peripherals is abnormal, check timestamps and the synchronization status of the PPS (Pulse Per Second) signal:

- Timestamp information in the `flow/vio_delay` path table (FS/FE/QB/DQ).
- For the time synchronization mechanism and configuration, see [Multi-Channel Camera and LiDAR Synchronization](/Advanced_development/solutions/technical_solutions/time_synchronization/scenarios).

## FAQ

### A channel in fps_stats has growing fcount but cur_fps is 0

**Cause**: Capture is running, but output frames are not retrieved by downstream in time, so frames accumulate in the buffer.

**Solution**: Check whether downstream consumers are running normally and calling the frame retrieval interface in time; check whether `USED` in `fmgr_stats` is accumulating.

### USED in fmgr_stats keeps growing

**Cause**: Downstream does not return buffers in time, or there is a buffer leak.

**Solution**: Confirm that the buffer is properly released after frame retrieval; check whether a node in the pipeline failed to stop normally, causing buffers not to be reclaimed.

### MIPI RX icnt is non-zero or no image

**Cause**: The sensor is not outputting images or the MIPI link is not working; non-zero counts appear in `mipi_hostN/status/icnt` (N is the actual connected port number).

**Solution**: Confirm the sensor power and initialization, MIPI wiring and configuration, and the SerDes link; check whether the actual configuration in `mipi_hostN/status/cfg` matches expectations; on the CIM side, enable frame event printing with `echo 'module hobot_cim +p' > /sys/kernel/debug/dynamic_debug/control` to confirm whether there is a stream.
