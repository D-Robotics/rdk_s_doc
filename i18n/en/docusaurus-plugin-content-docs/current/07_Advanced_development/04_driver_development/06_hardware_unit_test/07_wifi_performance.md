---
sidebar_position: 7
title: "Wi-Fi Performance Testing"
description: "Wi-Fi Performance Testing"
---
# Wi-Fi Performance Testing

## Overview

This topic describes how to use the iperf3 tool to perform Wi-Fi performance testing on the development board, measuring metrics such as bandwidth/throughput, latency, and packet loss rate to verify wireless network behavior under high load. For instructions on using iperf3, refer to the [iperf3 official documentation](https://iperf.fr/iperf-doc.php#3doc).

Wi-Fi performance testing mainly focuses on the following aspects:

1. **Bandwidth and throughput**: Evaluate the actual available network bandwidth and determine how the Wi-Fi network performs under high load.
2. **Latency**: Measure the latency during data transmission; increased latency under high load can negatively affect real-time applications.
3. **Packet loss rate**: Detect the data packet loss rate; excessive packet loss can affect the integrity of data transmission.
4. **Signal strength and coverage**: Analyze signal strength and coverage to ensure a stable signal within the test area.

**Applicable scope**: RDK S100 / S600 development boards (Wi-Fi is connected through the PCIe-expanded M.2 E-key interface).

**Intended audience**: Test and development engineers performing hardware unit testing and full-machine performance verification.

## Test Preparation

Schematic diagram of the performance test:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/images_to_upload/WiFi_usage_diagram.png" alt="Test preparation diagram" style={{ width: '100%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Before performing the Wi-Fi performance test, ensure the following preparations are complete:
1. **Enable Wi-Fi on the board**: Ensure the development board has Wi-Fi enabled and is connected to the router.
2. **Identify the server and client devices**: The development board can act as either a client or a server; the peer device can be a PC or another development board.
3. **Network communication test**: Ensure the development board and the peer device can communicate normally over Wi-Fi.

The network configuration for this test is as follows:

- Personal computer (PC) as the server, IP address: 192.168.137.1.
- Development board as the client, IP address: 192.168.137.124.

:::note
The IP addresses above are examples. Use the actual values of your network environment.
:::

Verify the connection between the development board and the server using the following command:

```shell
ping -I wlan0 192.168.137.1
```

Execution result:

```text
PING 192.168.137.1 (192.168.137.1) 56(84) bytes of data.
64 bytes from 192.168.137.1: icmp_seq=1 ttl=128 time=15.0 ms
64 bytes from 192.168.137.1: icmp_seq=2 ttl=128 time=8.26 ms
64 bytes from 192.168.137.1: icmp_seq=3 ttl=128 time=6.60 ms
```

## Testing Methodology
### Step 1: Start the Server

Start the iperf3 server on the personal computer (PC):

1. Download and install iperf3:
   - Go to the [iperf official website](https://iperf.fr/iperf-download.php) to download the installation package suitable for your operating system.

2. On a Windows system, run the following command in Command Prompt (cmd) to start the server:

```shell
iperf3 -s -p 5002
```

Example log after the server starts:

```text
-----------------------------------------------------------
Server listening on 5002
-----------------------------------------------------------
```

After the client connects successfully, the server log displays:

```text
Accepted connection from 192.168.137.124, port 48632
[  5] local 192.168.137.1 port 5002 connected to 192.168.137.124 port 48644
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-1.02   sec  14.8 MBytes   121 Mbits/sec
[  5]   1.02-2.00   sec  14.5 MBytes   123 Mbits/sec
[  5]   2.00-3.02   sec  14.8 MBytes   121 Mbits/sec
[  5]   3.02-4.01   sec  12.8 MBytes   108 Mbits/sec
```

### Step 2: Start the Client

Start the iperf3 client on the development board to connect to the server and begin the test:

```shell
iperf3 -c 192.168.137.1 -i 1 -t 60 -p 5002
```

Command parameter description:

```text
-c: Specifies the IP address of the server.
-i: Sets the data reporting interval (unit: seconds).
-t: Sets the total running time (unit: seconds).
-p: Specifies the port number of the server.
```

Example client running log:

```text
Connecting to host 192.168.137.1, port 5002
[  5] local 192.168.137.124 port 48644 connected to 192.168.137.1 port 5002
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec  15.1 MBytes   121 Mbits/sec    0    941 KBytes
[  5]   1.00-2.00   sec  15.0 MBytes   126 Mbits/sec    0    512 KBytes
[  5]   2.00-3.00   sec  15.0 MBytes   126 Mbits/sec    0    552 KBytes
[  5]   3.00-4.00   sec  12.5 MBytes   105 Mbits/sec    0    512 KBytes
```

## Test Results

For the meaning of fields in the iperf3 output log and analysis methods, refer to the [iperf3 official documentation](https://iperf.fr/iperf-doc.php).

## Performance Benchmarks

There is no universal set of data metrics for evaluating Wi-Fi performance. Many external factors affect performance, including hardware and environment. The following are common factors that can affect performance:

1. **Antenna quality and directivity**: The antenna quality and directivity of a Wi-Fi device affect signal propagation and reception. Using high-quality antennas with appropriate directivity can improve signal quality and coverage.
2. **Channel interference**: Other Wi-Fi networks, wireless devices, or electronic devices may cause interference on the same or adjacent frequency bands, affecting Wi-Fi signal quality and performance.
3. **Signal strength and attenuation**: Wi-Fi signal strength is inversely proportional to distance and is also affected by obstacles, walls, and similar factors.
4. **Other wireless devices**: Nearby wireless devices, such as Bluetooth devices, wireless keyboards, and mice, may also affect Wi-Fi performance.

When evaluating Wi-Fi performance data, consider all the above factors and develop optimization strategies to ensure stable and reliable network performance.

## FAQ

### iperf3 client cannot connect to the server

**Cause**: The server is not started, or the Wi-Fi network between the development board and the server is unreachable.

**Solution**: First run `ping -I wlan0 <服务器IP>` to confirm connectivity, then run `iperf3 -s -p 5002` on the PC to start the server and retry.

### Measured bandwidth is significantly lower than expected

**Cause**: Wi-Fi performance is affected by environmental factors such as antenna orientation, channel interference, signal strength/attenuation, and nearby wireless devices.

**Solution**: Refer to [Performance Benchmarks](#performance-benchmarks), check each item, and optimize the test environment.
