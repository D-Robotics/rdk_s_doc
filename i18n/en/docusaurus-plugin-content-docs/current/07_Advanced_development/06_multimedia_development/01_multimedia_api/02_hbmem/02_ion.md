---
title: "ION"
sidebar_position: 2
description: "RDK S100/S600 ION memory subsystem debugging: ION memory regions (heaps) and DDR memory layout, allocation rules, viewing heap/client statistics with debugfs, and ION region resizing"
---

# ION

## Overview

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

The ION system is a memory management subsystem in the Linux kernel used to manage memory sharing between devices. The hbmem library is implemented based on ION (see [hbmem](01_hbmem.md)).

In RDK S100/S600 systems, ION memory is mainly used by the following modules:

- Multimedia system: includes hardware acceleration units such as VIN, ISP, YNR, PYM, GDC, STITCH, VPU, and JPU
- BPU subsystem

### ION Memory Regions

- The ION memory management subsystem uses independent memory regions: regions reserved in the device tree specifically for the ION system. For detailed adjustment methods, see [Resizing ION Regions](#ion-区域大小调整)
- General-purpose memory allocators in Linux cannot allocate memory from ION memory regions, such as kmalloc and vmalloc in kernel space and malloc in user space
- The ION memory management subsystem gives each region a different name. Software commonly uses the heap data structure to manage dynamically allocated memory regions, so each ION region is also called a heap region in this document and in debugging logs
- ION is an open-source memory management system implemented by Google in Android. For details, see [The Android ION memory allocator](https://lwn.net/Articles/480055/)
<DocScope products="RDK S100">

- RDK S100/S100P systems mainly use 3 ION regions: cma_reserved, carveout, ion_cma
  - cma_reserved mainly provides memory for the multimedia system
  - carveout mainly provides memory for the BPU subsystem
  - ion_cma is a backup region; when the above two regions have no space, the ION management subsystem automatically allocates memory from the ion_cma region

</DocScope>
<DocScope products="RDK S600">

- RDK S600 systems mainly use 5 ION regions: cma_reserved, carveout, ion_cma, ion_uncache, custom (sram)
  - cma_reserved mainly provides memory for the multimedia system
  - carveout mainly provides memory for the BPU subsystem
  - ion_cma is a backup region; when the above two regions have no space, the ION management subsystem automatically allocates memory from the ion_cma region
  - ion_uncache is used for non-cacheable memory
  - custom (sram) is used for sram memory

</DocScope>

#### DDR Memory Layout (memory map)

<DocScope products="RDK S100">

Memory map for S100 (12G interleave mode):

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/hbmem/12g_interleave_mem_map.png" alt="Memory map diagram for S100 12G interleave mode" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Memory map for S100P (24G interleave mode):

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/hbmem/24g_interleave_mem_map.png" alt="Memory map diagram for S100P 24G interleave mode" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>
<DocScope products="RDK S600">

Memory map for S600 (32G interleave mode):

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/hbmem/32g_interleave_mem_map.png" alt="Memory map diagram for S600 32G interleave mode" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

</DocScope>

#### ION Region List

<DocScope products="RDK S100">

S100/S100P (12G/24G interleave) uses 3 ION regions (the reserved sizes are the same in both memory modes):

| ION Region Name | dts Node | Default Reserved Size | Purpose |
|---|---|---|---|
| cma_reserved | ion_reserved | 1GiB | Mainly provides memory for the multimedia system |
| carveout | ion_carveout | 512MiB | Mainly provides memory for the BPU subsystem |
| ion_cma | ion_cma | 512MiB | Backup region; automatically allocated when the above regions have no space |

</DocScope>
<DocScope products="RDK S600">

S600 (32G interleave) uses 5 ION regions:

| ION Region Name | dts Node | Default Reserved Size | Purpose |
|---|---|---|---|
| cma_reserved | ion_reserved | 2G | Mainly provides memory for the multimedia system |
| carveout | ion_carveout | 2G | Mainly provides memory for the BPU subsystem |
| ion_cma | ion_cma | 1G | Backup region; automatically allocated when the above regions have no space |
| ion_uncache | ion_uncache | 2G | non-cacheable memory |
| custom | ion_sram | 24M | sram memory |

</DocScope>

#### How to Specify a Specific ION Region

The multimedia system and BPU software frameworks specify preferred ION regions internally:

| Module | Preferred ION Region |
|---|---|
| Multimedia system | cma_reserved region |
| BPU system | carveout region |

Note: The above are allocation principles on the system and application side, and are **not hard isolation**; libhbmem also does not automatically select a heap based on the `HB_MEM_USAGE_HW_*` usage flag.

When developers allocate ION memory through the hbmem interface, they can specify a preferred ION region through the flag parameter (`HB_MEM_USAGE_PRIV_HEAP_*`); for details, see [hbmem](01_hbmem.md).

#### ION Region Allocation Rules

When the ION management subsystem allocates memory, it needs to **specify a specific ION region**, so it may happen that ION has free memory overall but allocation fails because the specified region is already exhausted.

Solution: The ION management subsystem supports automatically allocating memory from other regions when the specified region cannot satisfy the allocation. The allocation logic is as follows:

<DocScope products="RDK S100">

- When the cma_reserved region is specified and has no memory: prefer the carveout region, then the ion_cma region
- When the carveout region is specified and has no memory: prefer the cma_reserved region, then the ion_cma region
- When the ion_cma region is specified and has no memory: select the cma_reserved region

</DocScope>
<DocScope products="RDK S600">

S600 first determines the cache attribute of the memory: if non-cacheable memory is requested, it tries to allocate from the uncache heap and returns directly on failure; for cacheable memory, allocation follows the logic below:

(Measured on board: allocation during boot driver initialization (bpu0/ispstat/vpu/stitch) mostly consists of non-cacheable requests, landing on ion_uncache, so carveout may be empty)

- When the cma_reserved region is specified and has no memory: prefer the carveout region, then the ion_cma region
- When the carveout region is specified and has no memory: prefer the cma_reserved region, then the ion_cma region
- When the ion_cma region is specified and has no memory: select the cma_reserved region
- If no expected heap is specified, allocate memory from the ion_cma region by default

</DocScope>

Note: The ion_cma region exists as a fallback for other regions; fallback allocation does not concatenate the two regions, but allocates space from another region, and is still limited by the total size of the target region.

### Characteristics of ION Memory

| Feature | Description |
|---|---|
| Memory management | ION provides a general memory management mechanism, supporting user space and kernel space in requesting and releasing memory from ION regions |
| Contiguous physical memory allocation | Memory allocated by the ION memory management system is physically contiguous and can be used directly by hardware acceleration units (such as ISP, VPU, and other video hardware units) |
| Inter-device memory sharing | ION allows different devices (such as ISP, VPU, and other video hardware units) to share memory, implementing communication and data exchange between devices through the kernel |
| Inter-process memory sharing | Supports multiple processes sharing the same ION memory region without memory copy |
| Zero copy | Multiple processes can directly access the shared memory region without explicit memory copying, thereby improving memory usage efficiency and overall system performance |

## ION Usage

### Resizing ION Regions {#ion-区域大小调整}

ION regions are a segment of physical address space reserved in the device tree. To adjust them: modify the `reg` (start address and size) of the `ion_*` nodes under `reserved-memory` in the dts file of the corresponding SoC, rebuild the kernel, and create and flash an image.

<DocScope products="RDK S100">

On S100, modify the kernel dts file `arch/arm64/boot/dts/hobot/drobot-s100-soc.dtsi`:

```dts
reserved-memory {
    ion_reserved: ion_reserved@C80000000 {
        compatible = "ion-pool";
        reg = <0x4 0x00000000 0x0 0x40000000>;   /* cma_reserved, 1GiB */
        status = "okay";
    };

    ion_carveout: ion_carveout@800000000 {
        compatible = "ion-carveout";
        reg = <0x8 0x00000000 0x0 0x20000000>;   /* carveout, 512MiB */
        status = "okay";
    };

    ion_cma: ion_cma@400000000 {
        compatible = "ion-cma";
        reg = <0xC 0x80000000 0x0 0x20000000>;   /* ion_cma, 512MiB */
        status = "okay";
    };
};
```

</DocScope>
<DocScope products="RDK S600">

On S600, modify the kernel dts file `arch/arm64/boot/dts/hobot/drobot-s600-soc.dtsi`:

```dts
reserved-memory {
    ion_reserved: ion_reserved@40C000000 {
        compatible = "ion-pool";
        reg = <0x40 0xC0000000 0x0 0x80000000>;  /* cma_reserved, 2G */
        status = "okay";
    };

    ion_carveout: ion_carveout@4140000000 {
        compatible = "ion-carveout";
        reg = <0x41 0x40000000 0x0 0x80000000>;  /* carveout, 2G */
        status = "okay";
    };

    ion_cma: ion_cma@41C0000000 {
        compatible = "ion-cma";
        reg = <0x41 0xC0000000 0x0 0x40000000>;  /* ion_cma, 1G */
        status = "okay";
    };

    ion_uncache: ion_uncache@400000000 {
        compatible = "ion-uncache";
        reg = <0x42 0x00000000 0x0 0x80000000>;  /* ion_uncache, 2GiB */
        status = "okay";
    };

    ion_sram: ion_sram@4000000 {
        compatible = "ion-sram";
        reg = <0x0 0x04000000 0x0 0x01800000>;   /* sram, 24MiB */
        status = "okay";
        no-map;
    };
};
```

</DocScope>

:::info Note

- When resizing ION regions, reserve enough memory for the system, and the addresses of reserved regions must not overlap
- After adjustment, verify whether `heap total size` takes effect using the method in "Viewing Statistics for Each ION Region (heap)"

:::

### ION Debugging Methods

RDK S100/S600 provides methods to view ION debugging information from two perspectives:

- **ION region (heap) perspective** (memory provider): Describes information for each ION region, such as total size, used size, and information about each specific allocated memory block
- **client perspective** (memory consumer): A client represents the consumer's identity, such as a process ID or kernel module name; it shows the client's overall occupied size and information about each specific allocated memory block

#### Viewing Statistics for Each ION Region (heap)

<DocScope products="RDK S100">

```shell
cat /sys/kernel/debug/ion/heaps/ion_cma
cat /sys/kernel/debug/ion/heaps/cma_reserved
cat /sys/kernel/debug/ion/heaps/carveout
cat /sys/kernel/debug/ion/heaps/all_heap_info
```

</DocScope>
<DocScope products="RDK S600">

```shell
cat /sys/kernel/debug/ion/heaps/ion_cma
cat /sys/kernel/debug/ion/heaps/cma_reserved
cat /sys/kernel/debug/ion/heaps/carveout
cat /sys/kernel/debug/ion/heaps/ion_uncache
cat /sys/kernel/debug/ion/heaps/custom
cat /sys/kernel/debug/ion/heaps/all_heap_info
```

</DocScope>

Taking `/sys/kernel/debug/ion/heaps/cma_reserved` as an example (actual board output, excerpted; values vary with runtime state):

<DocScope products="RDK S100">

S100 board output:

```shell
root@drobot:~# cat /sys/kernel/debug/ion/heaps/cma_reserved
-------------------------------------------------------------------------
the heap id is 6
-------------------------------------------------------------------------
    cma_reserved  heap total size       1073741824
-------------------------------------------------------------------------
       heap name           client              pid             size
-------------------------------------------------------------------------
    cma_reserved         modprobe              538         50069504
    cma_reserved         modprobe              531          3145728
-------------------------------------------------------------------------
allocations (info is from last known client):
------------------------------------------------------------------------------------------------------------------------------------------
          client              pid             tgid             type             size         kmap_cnt            label          shareid            paddr
------------------------------------------------------------------------------------------------------------------------------------------
        modprobe              708              538          ispstat         17694720                1          no-label                7        400e00000
        modprobe              717              538           stitch            65536                1          no-label                4        400300000
        modprobe              531              531              vpu          3145728                1          no-label                2        400000000
 gnome-initial-s             4805             4805            other          4128768                0         no-label               10        4032c0000 orphaned
------------------------------------------------------------------------------------------------------------------------------------------
  total orphaned          4128768
          total          57344000
-------------------------------------------------------------------------
```

</DocScope>
<DocScope products="RDK S600">

S600 board output:

```shell
root@drobot:~# cat /sys/kernel/debug/ion/heaps/cma_reserved
-------------------------------------------------------------------------
the heap id is 6
-------------------------------------------------------------------------
    cma_reserved  heap total size       2147483648
-------------------------------------------------------------------------
       heap name           client              pid             size
-------------------------------------------------------------------------
    cma_reserved         modprobe              674          8323072
-------------------------------------------------------------------------
allocations (info is from last known client):
------------------------------------------------------------------------------------------------------------------------------------------
          client              pid             tgid             type             size         kmap_cnt            label          shareid            paddr
------------------------------------------------------------------------------------------------------------------------------------------
 gnome-initial-s             5069             5069            other          4128768                0         no-label               19       40c07f0000 orphaned
        modprobe              757              674           stitch          8323072                1          no-label                7       40c0000000
------------------------------------------------------------------------------------------------------------------------------------------
  total orphaned          4128768
          total          12451840
-------------------------------------------------------------------------
```

</DocScope>

- First part, `heap id`: the numbering of each type of ION region within the ION subsystem (see `enum ion_heap_type` in BSP source `hobot-drivers/ion/uapi/ion.h`; measured on board: 2=carveout, 3=chunk, 4=ion_cma, 5=custom, 6=cma_reserved, 10=ion_uncache)
- Second part, `heap total size`: total size reserved in the system for the current ION region (in bytes, decimal)
- Third part: summary of usage by each client (process/module). When the `client` column is `modprobe`, it means this memory was requested through ION during driver initialization when the driver ko was automatically loaded at boot
- Fourth part, `allocations`: details of each specific allocation; column meanings:
  - `client`: process/application name
  - `pid` / `tgid`: thread ID / thread group ID (that is, process ID) that initiated the allocation; may differ on each start and is for reference only
  - `type`: module identifier, derived from the flag passed at allocation (`HB_MEM_USAGE_HW_*`); the correspondence is shown in the following table
  - `size`: allocated size (in bytes, decimal)
  - `kmap_cnt`: kernel map (kmap) count of the buffer
  - `label`: label string carried at allocation (set only by allocation interfaces with a label parameter, such as `hb_mem_scatter_alloc_com_buf_with_label`; when not set by a normal allocation, displays `no-label`)
  - `shareid`: share id of the buffer (corresponds to the `share_id` member of `hb_mem_common_buf_t`)
  - `paddr`: allocated physical address (hexadecimal)
  - `orphaned` marker at the end of the line: the buffer has no handle references (typical scenario: the requesting process has exited but the memory was not released), counted in `total orphaned`
- Fifth part: summary
  - `total orphaned`: size of memory not used by any client but not released
  - `total`: total memory currently allocated from this heap (in bytes, decimal)

Common module identifiers and their corresponding flags (some modules have multiple identifiers, such as ISP's `ispstat`/`isp_yuv`; refer to actual board output):

| Module Identifier | Corresponding Module | Flag Specified at Allocation |
|---|---|---|
| ispstat / isp_yuv | ISP | HB_MEM_USAGE_HW_ISP |
| stitch | STITCH stitching | HB_MEM_USAGE_HW_STITCH |
| vpu | VPU video encoding/decoding | HB_MEM_USAGE_HW_VIDEO_CODEC |
| jpu | JPU image encoding/decoding | HB_MEM_USAGE_HW_JPEG_CODEC |
| bpu0 | BPU | HB_MEM_USAGE_HW_BPU |
| cimdma | VIN | HB_MEM_USAGE_HW_CIM |
| gdc | GDC output | HB_MEM_USAGE_HW_GDC_OUT |
| gdcfb | GDC BIN file | HB_MEM_USAGE_HW_GDC |
| other | Allocation without a module flag specified | - |

#### Viewing Statistics for Clients That Requested ION Memory

The `/sys/kernel/debug/ion/clients/` directory lets you view clients that have requested ION memory in the current system; the number and names of clients vary with the modules used by running programs:

<DocScope products="RDK S100">

S100 board output (excerpted):

```shell
root@drobot:~# ls /sys/kernel/debug/ion/clients/
4013-0  bpu-0            ide_display-12  ide_display-4   jpu0-0         vdsp0-0
4798-0  ide_display-0    ide_display-13  ide_display-5   vpu0-0         vio_driver_ion-0
        ide_display-1    ...             ide_display-6
        ide_display-10                   ide_display-7
        ide_display-11                   ide_display-8
                                       ide_display-9
```

</DocScope>
<DocScope products="RDK S600">

S600 board output (excerpted):

```shell
root@drobot:~# ls /sys/kernel/debug/ion/clients/
4271-0  bpu-0            ide_display-14  ide_display-2   jpu0-0  jpu2-0  vdsp0-0  vpu0-0
5069-0  ide_display-0    ...             ide_display-3   jpu1-0  vdsp1-0  vpu1-0  vpu2-0
        ide_display-1                    ide_display-4
        ...                              ...
```

</DocScope>

Common client meanings:

| client | Description |
|---|---|
| `进程名-序号` (such as 4013-0, 4798-0) | User process (process ID-sequence number) |
| bpu-0 | BPU subsystem |
| vio_driver_ion-0 | VIO (multimedia capture and processing pipeline) |
| vpu0-0 (vpu0~vpu2 multiple instances on S600) | VPU video encoding/decoding |
| jpu0-0 (jpu0~jpu2 multiple instances on S600) | JPU image encoding/decoding |
| vdsp0-0 (vdsp0/vdsp1 dual instances on S600) | vDSP |
| ide_display-N | Display driver (generates multiple clients per display path for import management of buffers sent to display; their memory allocations are counted under the original allocator's statistics, so display entries do not appear in heap statistics) |

Each client's specific usage is viewed with `cat /sys/kernel/debug/ion/clients/<client name>`:

<DocScope products="RDK S100">

S100 board output:

```shell
root@drobot:~# cat /sys/kernel/debug/ion/clients/vpu0-0
       heap_name:    size_in_bytes :  handle refcount :    handle import :       buffer ptr :  buffer refcount :  buffer share id : buffer share count
    cma_reserved:           300000 :                1 :                1 : ffff000402e29600 :                2:                3 :                1

--------------------------------------------------------------------------
          total            300000
--------------------------------------------------------------------------
```

</DocScope>
<DocScope products="RDK S600">

S600 board output:

```shell
root@drobot:~# cat /sys/kernel/debug/ion/clients/vpu0-0
       heap_name:    size_in_bytes :  handle refcount :    handle import :       buffer ptr :  buffer refcount :  buffer share id : buffer share count
     ion_uncache:           300000 :                1 :                1 : ffff004286a63300 :                2:                2 :                1

--------------------------------------------------------------------------
          total            300000
--------------------------------------------------------------------------
```

</DocScope>

Meaning of each column:

- `heap_name`: ION region to which the buffer belongs
- `size_in_bytes`: size of the buffer (**hexadecimal**, e.g. `300000` is 0x300000 = 3MiB = 3145728 bytes)
- `handle refcount`: handle reference count of this buffer within this client
- `handle import`: whether this buffer was obtained by import
- `buffer ptr`: address of the buffer's kernel object (hexadecimal, **not a physical address**; the physical address can be viewed in the `paddr` column of heap statistics)
- `buffer refcount`: global reference count of the buffer (number of users holding it)
- `buffer share id`: share id of the buffer (corresponds to the `share_id` member of hbmem `hb_mem_common_buf_t`)
- `buffer share count`: share count of the buffer
- `total`: total ION memory occupied by the current client (**hexadecimal**)
