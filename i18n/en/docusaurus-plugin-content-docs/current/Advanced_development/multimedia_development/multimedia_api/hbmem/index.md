---
title: Memory Management - hbmem/ION
description: ION System Debugging and hbmem Shared Memory Usage Guide
---

# Memory Management - hbmem/ION

Hbmem is the RDK shared memory management library (libhbmem), which manages system reserved memory based on the kernel ION driver and provides memory allocation, sharing, queue management, and memory pool functions for hardware acceleration units that require physically contiguous memory.

Diagram of the relationship between hbmem and ION:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/hbmem/hbmem_ion_framework.png" alt="Diagram of the relationship between hbmem and ION" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />


| Document | Description | Link |
|---|---|---|
| hbmem Usage Guide | API, data structures, usage, and FAQ of the hbmem library | [hbmem](/Advanced_development/multimedia_development/multimedia_api/hbmem_api) |
| ION System | ION memory region partitioning, allocation rules, debugfs debugging methods, and region resizing | [ION](/Advanced_development/multimedia_development/multimedia_api/hbmem/ion) |
