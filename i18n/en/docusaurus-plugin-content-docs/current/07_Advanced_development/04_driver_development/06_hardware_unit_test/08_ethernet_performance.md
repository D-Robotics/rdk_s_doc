---
sidebar_position: 8
title: "Ethernet Performance Testing"
description: "Ethernet Performance Testing"
---

# Ethernet Performance Testing

## Features Overview

This chapter guides you on how to perform Ethernet performance testing using the `iperf3` tool. You can refer to the [iperf3 documentation](https://iperf.fr/iperf-doc.php#3doc) for detailed command instructions.

**Key focus areas of Ethernet performance testing**:

1. **Bandwidth and throughput**: Test the actual available bandwidth of the Ethernet to determine its performance under high load.
2. **Latency**: Evaluate the latency during data transmission over the Ethernet. Under high load in particular, increased latency can negatively affect real-time applications.
3. **Packet loss rate**: Test the packet loss rate of the Ethernet to determine its stability. An excessively high packet loss rate affects the integrity of data transmission.

## Preparation

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/Ethernet_usage_diagram.png" alt="Test preparation diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

1. **Select the connection method**: Direct connection between `开发板` (development board) and `电脑` (PC), or direct connection between `开发板` and `开发板`, or connect both ends to the same ordinary switch (same VLAN). Note: both ends must be in the **same Layer 2 broadcast domain**. Cross-subnet or cross-VLAN communication cannot use direct ARP and requires an additional gateway configuration.
2. **Identify the server and client**: The development board can act as either the client or the server. The peer device can be a personal computer (PC) or another development board.
3. **Determine the subnet**: Configure both ends with static IP addresses in the same subnet (test scenarios usually have no DHCP server, so static IP addresses are recommended).
4. **Clear expired ARP cache on the peer**: If the peer (especially a Windows PC) has previously connected to another development board or other IP addresses, **static/expired entries** may remain in the ARP table. As a result, ARP resolves to the wrong MAC during ping, and reply packets are sent to the wrong MAC and dropped. This appears as "ARP can resolve, but ping has 100% packet loss". Clear the cache on the peer before testing:

   ```bash
   # Windows (Administrator PowerShell / cmd)
   Remove-NetNeighbor -IPAddress 192.168.127.10 -Confirm:$false
   netsh interface ip delete arpcache
   # Linux
   ip neigh flush all
   ```
5. **Configure only one test IP on the PC NIC**: If multiple subnet IP addresses are configured on the same PC NIC (for example, both `192.168.127.195` and `192.168.1.7`), Windows may select the wrong source IP, causing packets received by the development board to have a source IP outside its subnet and be dropped. During testing, configure **only one test-subnet IP** on the PC test NIC.
6. **Disable the firewall / allow ports**: Disable the PC firewall, or allow the port used by `iperf3` (such as `5002`/`5201`) and inbound ICMP in the firewall.
7. **Verify connectivity**: Ensure `ping` succeeds with 0 packet loss before starting `iperf3`.

:::note Note
The test configuration in this chapter is for reference only. Adjust the test configuration based on your actual hardware.
:::

### Example Configuration

The following configuration is used in this test:

- **Connection method**: Direct connection between `开发板` (development board) and `电脑` (PC).
- **Server (PC)**: IP address `192.168.127.195`
- **Client (development board)**: IP address `192.168.127.10`

Run the following command to test Ethernet connectivity between the PC and the development board:

```bash
ping -I eth0 192.168.127.195
```

Execution result:

```bash
PING 192.168.127.195 (192.168.127.195) from 192.168.127.10 eth0: 56(84) bytes of data.
64 bytes from 192.168.127.195: icmp_seq=1 ttl=128 time=1.54 ms
64 bytes from 192.168.127.195: icmp_seq=2 ttl=128 time=1.28 ms
64 bytes from 192.168.127.195: icmp_seq=3 ttl=128 time=1.57 ms
64 bytes from 192.168.127.195: icmp_seq=4 ttl=128 time=1.40 ms
```

## Code Location

`iperf3` is an open-source network throughput testing tool and must be installed on both the board and the PC:

- **PC side**: Go to the [iperf official website](https://iperf.fr/iperf-download.php) to download and install the `iperf3` package for your platform.
- **Board side**: Install via `apt`, or cross-compile and deploy to the board:

  ```bash
  apt install iperf3 -y
  ```

  If the board has no network access, cross-compile `iperf3` on the PC (source code: [iperf3 GitHub](https://github.com/esnet/iperf)), then push it via `scp` or a USB flash drive to `/usr/bin/` on the board.

:::tip
Before testing, confirm that the link has negotiated to the expected rate: `ethtool eth0 | grep -E 'Speed|Link|Duplex'`.
:::

:::warning iperf3 server listens on IPv6 by default
On the board, the `iperf3` server (3.x) listens on IPv6 `[::]:5201` by default and **does not accept IPv4 connections**. Connecting from a PC over IPv4 reports `Connection refused`. When starting the server on the board, explicitly bind to IPv4:

```bash
iperf3 -s -B 0.0.0.0 -p 5201
```

If the PC uses a Cygwin-based `iperf3.exe` (such as 3.1.1), run it **from its installation directory** (it depends on `cygwin1.dll` in the same directory); otherwise it may report `unable to create a new stream`. Keep the `iperf3` versions on both ends as consistent as possible (the board commonly uses 3.16).
:::

## Usage

### Testing Principle

Ethernet performance testing relies on data transmission between a client and a server. The principle is as follows:

1. **Server side**: `iperf3` listens on a specified port and waits for client connections. The server calculates the actual bandwidth and throughput by recording the amount of received data and the time interval.
2. **Client side**: The client actively connects to the server and sends packets at a specified rate and interval to simulate network traffic load.
3. **Statistics**: During the test, `iperf3` records key data, including bandwidth, latency, packet loss rate, and retransmission count, to help analyze network performance.

### Step 1: Start the Server

Start the server on the PC using `iperf3`. First, go to the [iperf official website](https://iperf.fr/iperf-download.php) to download the iperf3 installation package and complete the installation.

On a Windows system, run the following command in Command Prompt (cmd):

```bash
iperf3 -s -p 5002
```

Startup log:

```bash
-----------------------------------------------------------
Server listening on 5002
-----------------------------------------------------------
```

Log after the client connects successfully:

```bash
Accepted connection from 192.168.127.10, port 51592
[  5] local 192.168.127.195 port 5002 connected to 192.168.127.10 port 51598
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-1.00   sec   112 MBytes   937 Mbits/sec
[  5]   1.00-2.01   sec   113 MBytes   940 Mbits/sec
[  5]   2.01-3.01   sec   112 MBytes   941 Mbits/sec
[  5]   3.01-4.01   sec   113 MBytes   942 Mbits/sec
[  5]   4.01-5.01   sec   112 MBytes   941 Mbits/sec
[  5]   5.01-6.01   sec   113 MBytes   942 Mbits/sec
[  5]   6.01-7.01   sec   112 MBytes   942 Mbits/sec
[  5]   7.01-8.01   sec   112 MBytes   941 Mbits/sec
[  5]   8.01-9.00   sec   111 MBytes   941 Mbits/sec
[  5]   8.01-9.00   sec   111 MBytes   941 Mbits/sec
```

### Step 2: Start the Client

Start the iperf3 client on the board, specify the IP address and port number of the server to connect to, and then start the test.

Run the following command:

```bash
iperf3 -c 192.168.127.195 -i 1 -t 600 -p 5002
```

Command parameter description:

- `-c `: Specifies the IP address of the server.
- `-i `: Data reporting interval (unit: seconds).
- `-t `: Total test running time (unit: seconds).
- `-p `: Specifies the port number that the server listens on.

Execution log:

```bash
Connecting to host 192.168.127.195, port 5002
[  5] local 192.168.127.10 port 51598 connected to 192.168.127.195 port 5002
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   115 MBytes   965 Mbits/sec    0    381 KBytes
[  5]   1.00-2.00   sec   113 MBytes   947 Mbits/sec    0    402 KBytes
[  5]   2.00-3.00   sec   113 MBytes   949 Mbits/sec    0    402 KBytes
[  5]   3.00-4.00   sec   113 MBytes   950 Mbits/sec    0    402 KBytes
[  5]   4.00-5.00   sec   113 MBytes   949 Mbits/sec    0    402 KBytes
[  5]   5.00-6.00   sec   114 MBytes   956 Mbits/sec    0    425 KBytes
[  5]   6.00-7.00   sec   113 MBytes   947 Mbits/sec    0    492 KBytes
[  5]   7.00-8.00   sec   114 MBytes   954 Mbits/sec    0    492 KBytes
```

## Expected Results

### Test Results

Refer to [iperf3 test result analysis](https://iperf.fr/iperf-doc.php#3doc) for the meaning of each output field.

To obtain ideal performance test results, ensure the following conditions:

- The client and server are directly connected via a high-quality network cable.
- The client and server negotiate a rate of 1000M.
- No other high-load tasks are running on the client or server during the test.

Our measured performance metrics are as follows (for reference only, direct connection over Gigabit ports):

Receive bandwidth: **949 Mbits/sec**

Transmit bandwidth: **950 Mbits/sec**

<DocScope products="RDK S100">

Measured reference (RDK S100, Gigabit port connected to PC through a switch, board `iperf3` 3.16 / PC `iperf3` 3.1.1, single stream `-t 10`):

| Direction | Bandwidth | Retransmissions |
|------|------|------|
| Downlink (PC → board, received on board) | Approx. 928 Mbits/sec | 0 |
| Uplink (board → PC, sent from board) | Approx. 853 Mbits/sec | 0 |

> The theoretical limit of a Gigabit link is approximately 940 Mbits/sec (after deducting Ethernet/IP/TCP overhead). Measured values between 850–950 Mbits/sec are normal; differences mainly come from peer performance, cable quality, and link negotiation results.

</DocScope>

## FAQ

### Why can't the iperf3 client connect to the server?

- **Cause analysis**:
  1. The client and server are not on the same subnet, or the IP addresses are configured incorrectly.
  2. A firewall blocks the port used by `iperf3`.
  3. The server is not started correctly or is not listening on the specified port.
- **Solution**:
  1. Ensure the client and server IP addresses are on the same subnet and can communicate with each other via `ping`.
  2. Check firewall settings and allow communication on the port used by `iperf3` (for example, `5002`).
  3. Ensure the server has correctly run `iperf3 -s` and is listening.

### Why is the measured bandwidth lower than expected?

- **Cause analysis**:
  1. Network hardware such as the NIC does not support Gigabit rates, or the link has not negotiated to a Gigabit rate.
  2. The client or server is running other high-load tasks that affect performance.
- **Solution**:
  1. Check that the device hardware supports Gigabit Ethernet; if necessary, force the NIC to negotiate at a Gigabit rate.
  2. Before testing, stop other tasks on the client and server that may consume network or system resources.

### Why is there a high packet loss rate during testing?

- **Cause analysis**:
  1. The test network environment has interference, or the network cable quality is poor.
  2. The network configuration of the test device (such as buffer size) does not meet requirements.
- **Solution**:
  1. Use a high-quality network cable and ensure the connection is stable and free of interference.
  2. Adjust network configurations, for example, increase TCP buffer sizes:

     ```bash
     sysctl net.core.rmem_max                          # View the maximum receive buffer size (rmem_max)
     sysctl net.core.wmem_max                          # View the maximum send buffer size (wmem_max)
     sysctl -w net.core.rmem_max=2500000               # Set the maximum receive buffer size (rmem_max) to 2,500,000 bytes
     sysctl -w net.core.wmem_max=2500000               # Set the maximum send buffer size (wmem_max) to 2,500,000 bytes
     ```

### How do I resolve the "Address already in use" error when running iperf3?

- **Cause analysis**: This error usually occurs because the server port is already occupied, possibly by another `iperf3` instance that has not been closed.
- **Solution**:
  1. Ensure no other `iperf3` instance is running on the server, or start it on a different port:

     ```bash
     iperf3 -s -p <new port number>
     ```
  2. Check and terminate the process occupying the port:

     ```bash
     netstat -tuln | grep 5002
     kill <process ID>
     ```

### Why does ping work but iperf3 reports Connection refused?

- **Cause analysis**: The board's `iperf3` (3.x) server listens on IPv6 `[::]` by default and does not accept IPv4 connections, so IPv4 connections from the PC are refused.
- **Solution**: When starting the server on the board, explicitly bind to IPv4: `iperf3 -s -B 0.0.0.0 -p 5201`, and use `ss -tlnp4 | grep 5201` to confirm that it listens on `0.0.0.0:5201`.

### Why does iperf3 report unable to create a new stream: No such file or directory?

- **Cause analysis**: When a Cygwin-based `iperf3.exe` (such as 3.1.1) is used on the PC, running it outside its installation directory causes it to fail to find `cygwin1.dll` in the same directory.
- **Solution**: Run `cd` to the directory containing `iperf3.exe` before executing it, or add that directory to `PATH`. Keep the `iperf3` versions on both ends as consistent as possible.

### Why does ping still have 100% packet loss (though ARP can resolve) when both ends are configured with static IPs?

- **Cause analysis**: The peer (commonly a Windows PC) has **static/expired entries** left in its ARP table, pinning the development board IP to the wrong MAC. The request sent by the development board is received by the peer, but the reply is sent to the wrong MAC and directly dropped by the development board NIC hardware. This appears as `ip neigh` showing the peer as `REACHABLE` and `tcpdump` showing replies, but `ping` receiving 0 packets.
- **Solution**: Clear the ARP cache on the peer and run `ping` again:

  ```bash
  # Windows (Administrator)
  Remove-NetNeighbor -IPAddress 192.168.127.10 -Confirm:$false
  netsh interface ip delete arpcache
  # Linux
  ip neigh flush all
  ```

  Also check whether the PC test NIC has multiple subnet IPs configured, causing the wrong source IP to be selected (see "Preparation", item 5).

:::note Tip
If the above methods do not resolve the issue, refer to the [iperf3 official documentation](https://iperf.fr/) or relevant technical forums for further assistance.
:::
