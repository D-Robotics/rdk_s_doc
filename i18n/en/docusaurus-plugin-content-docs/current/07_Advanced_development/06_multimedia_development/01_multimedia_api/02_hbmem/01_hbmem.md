---
title: "hbmem"
sidebar_position: 1
slug: /Advanced_development/multimedia_development/multimedia_api/hbmem_api
description: "RDK S100/S600 hbmem shared memory user guide: module description, reference examples, API reference, interface description, data structures, memory allocation attributes, image formats, return values, and FAQ"
---

# hbmem

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

## Module Description

The SoC provides various hardware acceleration units, including ISP, PYM, GDC, STITCH, VPU, JPU, and BPU. Data transfer between these hardware acceleration units and between them and the CPU relies on DDR. Because hardware acceleration units require physically contiguous DDR memory when accessing data, while Linux user-space memory allocation interfaces (such as malloc) can only guarantee virtual address contiguity, and as the system runs, memory fragmentation may prevent allocation of large blocks of contiguous physical memory even when sufficient physical memory exists, physical memory is reserved for these hardware acceleration units in the device tree (see [ION](02_ion.md) for details).

The Hbmem module provides a rich set of interfaces at the application layer, supporting five management modes for system-reserved memory: **memory allocation**, **memory sharing**, **memory queue management**, **memory pool management**, and **shared memory pool management**.

| Feature Name | Feature Description |
|---|---|
| Memory allocation | Allocates contiguous physical memory from system-reserved memory and supports DMA copy |
| Memory sharing | Allows users to share memory space between different threads or processes using memory handles, with automatic memory reference counting management to prevent memory in use from being accidentally released |
| Memory queue management | Provides input/output queue management: the memory allocator puts memory into the input queue for the memory consumer to use, and the memory consumer puts memory that is no longer used into the output queue for the allocator to release (**Note**: multi-process is not supported) |
| Memory pool | Allows users to create a local memory pool through the memory allocation feature, and then allocate and release small blocks of memory from that pool |
| Shared memory pool | Supports multi-process sharing, but buffers allocated from the shared memory pool have the same size, and the buffer size can only be specified when creating the shared memory pool |

### Memory Allocation

Memory allocation is the foundation of the hbmem functionality. The other four management features (memory sharing, memory queue management, memory pool, and shared memory pool) are all related to memory allocation. The memory allocation interfaces mainly implement allocation, release, and flushing of contiguous physical memory, and specifically:

1. Provide the most basic interfaces for allocating and releasing contiguous physical memory; see [API Reference](#api-reference) for details.
2. After memory allocation succeeds, the user obtains the corresponding file handle (fd). Based on this file handle, the user can perform Cache operations (invalidate/flush), DMA copy, and buffer information retrieval on the related physical memory. The module also supports invalidate/flush and buffer information retrieval using virtual addresses (the series of interfaces whose names contain `_with_vaddr`).
3. Support configuring various attributes, including Cache attributes, memory heap attributes, and hardware acceleration unit identification attributes; see [Memory Allocation Attribute Description](#memory-allocation-attribute-description-hb_mem_usage_) for details.
4. Provide three categories of memory units: contiguous whole-block memory units (com_buf, suitable for audio, pure featuremap, and similar scenarios), image data memory units (graph_buf, used for memory allocation of RGB, RAW, and YUV images, suitable for scenarios such as PYM output buffers), and image data memory group units (supports requesting multiple graphic buffers at once and returning them as a group); see [Memory Allocation Unit Description](#memory-allocation-unit-description) for details.

**Note**: Users are not advised to directly mmap or pass physical addresses, as these operations **do not increase the memory reference count**, and memory may still be accessed by the user after it has been released.

#### Memory Allocation Unit Description

| Memory Category | Structure | Scenario | Features |
|---|---|---|---|
| Contiguous whole-block memory | `hb_mem_common_buf_t` | Stream output by encoders or pure featuremap used by BPU | A simple contiguous physical space |
| Image data memory | `hb_mem_graphic_buf_t` | Image data used by ISP, GDC, and PYM | Supports multiple contiguous spaces for multiple planes |
| Image data memory group | `hb_mem_graphic_buf_group_t` | Multi-layer image data used by the PYM module | Multiple image data stored in 1 array |

#### Cache Operation Description

To speed up data access, modern CPUs introduce Cache to store part of the data in main memory (DDR) and improve access speed:

1. CPU write to DDR: When the CPU modifies some data, it usually does not immediately write the data back to DDR, but first updates the copy in Cache. This mechanism is called "write-back cache" and effectively reduces direct write operations to DDR, improving performance.
2. CPU read from DDR: When the CPU reads data from DDR, it first checks Cache. If a copy of the target data already exists in Cache, it is read directly from Cache without accessing DDR. This mechanism significantly improves read efficiency.

Cache is a hardware unit exclusive to the CPU. When only the CPU accesses DDR, data consistency is automatically guaranteed by the CPU's internal mechanism, so no problems occur. However, when other hardware acceleration units (such as ISP, PYM, GDC, and GPU) also need to access DDR, because these units cannot perceive the CPU's Cache state, data consistency problems arise.

Therefore, the hbmem module provides two types of API interfaces to actively operate the CPU Cache at the application layer:

1. Cache flush: `hb_mem_flush_buf` — writes back data already cached in Cache to DDR
2. Cache invalidate: `hb_mem_invalidate_buf` — discards DDR data already cached in Cache, making it enter the miss state so that subsequent accesses are forced to read the latest data from DDR

##### Cache Flush

The Cache flush operation writes back data already cached in Cache to DDR.

The following example considers the scenario of reading video frames from eMMC to DDR and then handing them to PYM for processing:

1. Left figure: the case where Cache flush is not called
2. Right figure: the case where Cache flush is called at the appropriate time (`hb_mem_flush_buf`)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/hbmem/hbm_cache_flush.png" alt="Cache flush (hb_mem_flush_buf) scenario diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Explanation of the left figure flow (cache consistency problem exists):

- Step 1: The CPU reads video data from eMMC; during transfer, the data passes through Cache.
- Step 2: The read video data is stored in DDR. However, after the video data read completes, some data may still be in Cache and not fully written to DDR.
- Step 3: PYM reads video data from DDR for processing, but because the data is incomplete (part of the data is in Cache), the data processed by PYM is incorrect.

Explanation of the right figure flow (cache consistency problem resolved):

- Step 1: Same as the left figure.
- Step 2: Same as the left figure.
- Step 3: Call the Cache flush interface `hb_mem_flush_buf` to write back data in Cache to DDR.
- Step 4: PYM reads video data from DDR for processing and can read complete video data.

##### Cache Invalidate

The Cache invalidate operation discards DDR data already cached in Cache, making it enter the miss state. When DDR is subsequently accessed, the system no longer uses old data in Cache, but is forced to read the latest data from DDR.

The following example considers the scenario of PYM reading video data from DDR, processing it, and saving it to eMMC:

1. Left figure: the case where the Cache invalidate interface is not called
2. Right figure: the case where the Cache invalidate interface is called at the appropriate time (`hb_mem_invalidate_buf`)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/hbmem/hbm_cache_invalidate.png" alt="Cache invalidate (hb_mem_invalidate_buf) scenario diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

Explanation of the left figure flow (cache consistency problem exists):

- Step 1: The CPU reads video data from DDR and processes it with some algorithm; at this point Cache caches part of the data in DDR.
- Step 2: PYM reads video data from DDR.
- Step 3: PYM processes the data internally (for example, OSD text overlay) and continues writing it back to DDR.
- Step 4: The CPU continues reading video data from DDR. Because PYM wrote new data in step 3, but Cache still caches part of the old data from step 1, the CPU only reads old data from Cache and cannot read the new data written by PYM.
- Step 5: The CPU writes the read data to eMMC. Because step 4 only read part of the new data, the data written to eMMC is incorrect.

Explanation of the right figure flow (cache consistency problem resolved):

- Step 1: Same as the left figure.
- Step 2: Same as the left figure.
- Step 3: Same as the left figure.
- Step 4: Call the Cache invalidate interface `hb_mem_invalidate_buf` to discard old data in Cache, making it enter the miss state.
- Step 5: The CPU reads video data from DDR. Because step 4 discarded the old data in Cache, the CPU reads all the latest video data from DDR.
- Step 6: The CPU writes the read data to eMMC. Because all data read in step 5 is the latest, there is no problem with the data written to eMMC.

:::info Note

Only buffers with the cacheable attribute need invalidate/flush operations; calling them on non-cacheable buffers produces the warning "No need to invalidate for uncached buffer".

:::

### Memory Sharing

The memory sharing module interfaces implement safe memory sharing between multiple threads or processes. Users can directly pass a com_buf or graph_buf type buffer to another thread or process, then import the buffer through the corresponding import interface to obtain information about the buffer and increase its reference count, preventing it from being released by other modules and thereby achieving safe buffer sharing. Graphic buffer groups also support safe memory sharing between multiple threads or processes, with a usage method similar to graphic buffers. The usage flow is as follows:

1. The user can directly pass the structure corresponding to the memory allocation unit to another thread or process.
2. After receiving the structure information, the other process imports it through the `hb_mem_import_xxx` interface to achieve safe buffer sharing.

The structures corresponding to the memory allocation units and the import interfaces are as follows:

| Memory Category | Structure | Import Interface |
|---|---|---|
| Contiguous whole-block memory | `hb_mem_common_buf_t` | `hb_mem_import_com_buf` |
| Image data memory | `hb_mem_graphic_buf_t` | `hb_mem_import_graph_buf` |
| Image data memory group | `hb_mem_graphic_buf_group_t` | `hb_mem_import_graph_buf_group` |

The essence of the import operation is to increase the reference count of the corresponding buffer and generate a new virtual address mapping for the current process; the accompanying `hb_mem_free_buf` decreases the reference count.

The following figure shows the memory sharing flow between multiple processes (using `hb_mem_common_buf_t` sharing between processes as an example):

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/hbmem/hbm_share_flow.png" alt="Multi-process memory sharing flow diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Memory Queue Management

The memory queue management module provides a general queue management mechanism that supports producers and consumers operating queue elements in 4 states: **FREE / DEQUEUE / QUEUE / REQUEST**:

1. **FREE**: The producer can obtain this queue slot and fill in element information
2. **DEQUEUE**: The element is obtained by the producer and has not been returned
3. **QUEUE**: The producer has filled this queue element and it is available for the consumer
4. **REQUEST**: The element is obtained by the consumer and has not been released

The producer and consumer use their respective interfaces to ensure normal rotation of buffer elements between them.

:::info Note

- This queue only supports operations within a single process.
- The memory queue uses fixed slot state management: when there is no FREE slot available for dequeue, or no slot in QUEUE state available for request, if timeout is 0 it returns `HB_MEM_ERR_QUEUE_NO_AVAILABLE_SLOT` immediately; if timeout is greater than 0 and the wait times out it returns `HB_MEM_ERR_TIMEOUT`; performing a queue operation on a slot that is not in DEQUEUE state returns `HB_MEM_ERR_QUEUE_WRONG_SLOT`.

:::

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/hbmem/hbm_queue.png" alt="Memory queue management diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

### Memory Pool

The memory pool module interfaces allow users to create a local memory pool through the memory allocation feature, and then allocate and release small blocks of memory from that pool.

Using the memory pool module ensures that users can quickly allocate memory without entering kernel mode, thereby achieving more efficient memory management.

Currently, user programs (hbrt, dnn, etc.) often have their own memory management modules to improve memory allocation speed, resulting in code duplication and inconvenience in development and maintenance. Therefore, users can use the memory pool module for memory management, improving module reusability.

During system startup, a large block of memory is requested for users in advance, so that when users request memory, they can directly use memory from the memory pool, bypassing the step of entering kernel mode to request memory, or in other words, implementing that step in advance.

Note that the creation, allocation, release, and destruction of a normal memory pool are only supported within the creating process; buffers allocated from a normal memory pool can be passed to other processes and shared after being imported through hb_mem_import_com_buf. If multiple processes need to allocate and release buffers directly from the same memory pool, use the shared memory pool interfaces.

### Shared Memory Pool

The shared memory pool function is the same as the memory pool, except that memory allocated by the shared memory pool supports multi-process sharing; however, buffers allocated from the shared memory pool have the same size, and the buffer size can only be specified when creating the shared memory pool.

Because it supports multi-process sharing, memory allocated by the shared memory pool is slightly less efficient than normal memory during import and free operations.

## Reference Examples

- For some hbmem example code, refer to the board-side `/app/communication_demo/hbmem_demo/sample_hbmem/` section (including allocation/sharing/queue/pool examples); for details, see [hbmem sample usage guide](../../02_multimedia_sample/12_hbmem_sample_guide.md).

## API Reference

1. Link library: libhbmem.so (`-lhbmem`)
2. Header files: `hb_mem_mgr.h`, `hb_mem_err.h`

### Basic Interfaces

| API Interface | Function |
|---|---|
| hb_mem_get_version | Get the module version number |
| hb_mem_module_open | Open the memory module |
| hb_mem_module_close | Close the memory module |

### Memory Allocation Interfaces

| API Interface | Function |
|---|---|
| hb_mem_alloc_com_buf | Allocate a common buffer |
| hb_mem_get_com_buf | Get common buffer information by fd |
| hb_mem_alloc_graph_buf | Allocate a graphic buffer |
| hb_mem_get_graph_buf | Get graphic buffer information by fd |
| hb_mem_free_buf | Release a buffer by fd |
| hb_mem_invalidate_buf | Invalidate the Cache of the buffer corresponding to fd |
| hb_mem_flush_buf | Flush the Cache of the buffer corresponding to fd back to memory |
| hb_mem_is_valid_buf | Determine whether the input virtual address is a valid address allocated from the memory module |
| hb_mem_get_phys_addr | Get physical address information corresponding to the input virtual address |
| hb_mem_get_buf_info | Get the starting virtual address and buffer size information corresponding to the input virtual address |
| hb_mem_invalidate_buf_with_vaddr | Invalidate the Cache of the buffer corresponding to the virtual address |
| hb_mem_flush_buf_with_vaddr | Flush the Cache of the buffer corresponding to the virtual address back to memory |
| hb_mem_get_com_buf_with_vaddr | Get common buffer information by virtual address |
| hb_mem_get_graph_buf_with_vaddr | Get graphic buffer information by virtual address |
| hb_mem_free_buf_with_vaddr | Release a buffer by virtual address |
| hb_mem_alloc_graph_buf_group | Allocate a group of graphic buffers |
| hb_mem_get_graph_buf_group | Get a graphic buffer group by fd (any valid fd in the group) |
| hb_mem_get_graph_buf_group_with_vaddr | Get a graphic buffer group by virtual address (any valid virtual address in the group) |
| hb_mem_scatter_alloc_com_buf_with_label | Request or share memory (supports carrying a label) |
| hb_mem_dma_copy | Copy data from the source address to the destination address through DMA |

### Memory Sharing Interfaces

| API Interface | Function |
|---|---|
| hb_mem_import_com_buf | Import shared memory of a common buffer and obtain new common buffer information |
| hb_mem_import_com_buf_with_paddr | Share memory by physical address; can only be used for memory allocated by hbmem |
| hb_mem_import_graph_buf | Import shared memory of a graphic buffer and obtain new graphic buffer information |
| hb_mem_import_graph_buf_group | Share a group of graphic buffers |
| hb_mem_get_share_info | Get the number of shared clients of the corresponding buffer by fd |
| hb_mem_get_share_info_with_vaddr | Get the number of shared clients of the corresponding buffer by virtual address |
| hb_mem_wait_share_status | Wait until the number of shared clients of the buffer corresponding to fd is less than or equal to the target value |
| hb_mem_wait_share_status_with_vaddr | Wait until the number of shared clients of the buffer corresponding to the virtual address is less than or equal to the target value |

### Memory Queue Management Interfaces

| API Interface | Function |
|---|---|
| hb_mem_create_buf_queue | Create a memory queue |
| hb_mem_destroy_buf_queue | Destroy a memory queue |
| hb_mem_dequeue_buf | Producer obtains available slot information |
| hb_mem_queue_buf | Producer fills in element information and queues it into the slot |
| hb_mem_request_buf | Consumer obtains element information queued by the producer from the queue |
| hb_mem_release_buf | Consumer releases a used element index |
| hb_mem_cancel_buf | Producer cancels a slot obtained by dequeue or consumer cancels a slot obtained by request |

### Memory Pool Interfaces

| API Interface | Function |
|---|---|
| hb_mem_pool_create | Create a memory pool |
| hb_mem_pool_destroy | Destroy a memory pool |
| hb_mem_pool_alloc_buf | Allocate a common buffer from the memory pool |
| hb_mem_pool_free_buf | Release a buffer allocated from the memory pool |
| hb_mem_pool_get_info | Get real-time information of the memory pool |

### Shared Memory Pool Interfaces

| API Interface | Function |
|---|---|
| hb_mem_share_pool_create | Create a shared memory pool |
| hb_mem_share_pool_destroy | Destroy a shared memory pool |
| hb_mem_share_pool_alloc_buf | Allocate a common buffer from the shared memory pool |
| hb_mem_share_pool_free_buf | Release a buffer allocated from the shared memory pool |
| hb_mem_share_pool_get_info | Get real-time information of the shared memory pool |

### General Information Retrieval or Setting Interfaces

| API Interface | Function |
|---|---|
| hb_mem_get_buf_type_with_vaddr | Get the buffer type corresponding to the virtual address |
| hb_mem_get_buf_type_and_buf_with_vaddr | Get the buffer type corresponding to the virtual address and convert it to a com buf or graph buf |
| hb_mem_get_buf_and_type_with_vaddr | Get the type of the corresponding buffer and the corresponding buffer by virtual address (can obtain a graphic buffer group) |
| hb_mem_get_buffer_process_info | Get the pid of the process holding the buffer by virtual address |
| hb_mem_get_buffer_process_info_with_share_id | Get the pid of the process holding the corresponding buffer by share_id |
| hb_mem_get_buffer_process_cons_info_with_share_id | Get the pids and consume cnt of all processes holding consume cnt for the specified buffer |
| hb_mem_get_consume_info | Get the consume cnt of the corresponding buffer by fd |
| hb_mem_get_consume_info_with_vaddr | Get the consume cnt of the corresponding buffer by virtual address |
| hb_mem_wait_consume_status | Wait until the consume cnt of the buffer corresponding to fd reaches the target value, with timeout as the timeout time |
| hb_mem_wait_consume_status_with_vaddr | Wait until the consume cnt of the buffer corresponding to the virtual address reaches the target value, with timeout as the timeout time |
| hb_mem_inc_com_buf_consume_cnt | Increase the consume cnt of the corresponding common buffer |
| hb_mem_inc_graph_buf_consume_cnt | Increase the consume cnt of the corresponding graphic buffer |
| hb_mem_inc_graph_buf_group_consume_cnt | Increase the consume cnt of all buffers in the graphic buffer group |
| hb_mem_dec_consume_cnt | Decrease the consume cnt of the corresponding buffer by fd |
| hb_mem_dec_consume_cnt_with_vaddr | Decrease the consume cnt of the corresponding buffer by virtual address |
| hb_mem_inc_user_consume_cnt | Increase the user-space reference count of the specified buffer by fd |
| hb_mem_dec_user_consume_cnt | Decrease the user-space reference count of the specified buffer by fd |
| hb_mem_inc_user_consume_cnt_with_vaddr | Increase the user-space reference count of the specified buffer by virtual address |
| hb_mem_dec_user_consume_cnt_with_vaddr | Decrease the user-space reference count of the specified buffer by virtual address |
| hb_mem_get_heap_size | Get the total size of the specified heap |

### Compatibility Interfaces (Not Recommended for New Feature Development)

| API Interface | Function |
|---|---|
| hbmem_version | Get the version of the currently used hbmem library |
| hbmem_alloc | Allocate a physically contiguous memory space |
| hbmem_free | Release a memory space allocated by hbmem_alloc |
| hbmem_mmap | Map a known physical address memory space with hbmem; only memory in the ion heap is allowed to call this interface |
| hbmem_mmap_with_share_id | Map a known physical address memory space with hbmem using share_id |
| hbmem_munmap | Release a mapping created by hbmem_mmap |
| hbmem_dmacpy | Use system DMA to complete the copy operation of data within two hbmem memory spaces |
| hbmem_is_cacheable | Get the cache type of the hbmem space corresponding to hbmem_addr_t |
| hbmem_cache_invalid | Perform an invalid operation on the cache of the hbmem memory space |
| hbmem_cache_clean | Perform a clean operation on the cache of the hbmem memory space |
| hbmem_phyaddr | Get the actual DDR physical address corresponding to the hbmem memory space address |
| hbmem_virtaddr | Get the actual virtual address corresponding to the hbmem memory space address |
| hbmem_info | Get information about the passed hbmem_addr_t address value |
| hbmem_get_share_id | Get the share_id of the virtual address |

### Memory Allocation Attribute Description (HB_MEM_USAGE_*)

| Data Item | Description |
|---|---|
| HB_MEM_USAGE_CPU_READ_NEVER | The CPU never reads this memory; the read attribute is not allocated for the memory |
| HB_MEM_USAGE_CPU_READ_OFTEN | The CPU often reads this memory; the read attribute is allocated for the memory |
| HB_MEM_USAGE_CPU_READ_MASK | Mask for obtaining read-related attributes; HB_MEM_USAGE_CPU_READ_OFTEN has higher priority than HB_MEM_USAGE_CPU_READ_NEVER |
| HB_MEM_USAGE_CPU_WRITE_NEVER | The CPU never writes this memory; the write attribute is not allocated for the memory |
| HB_MEM_USAGE_CPU_WRITE_OFTEN | The CPU often writes this memory; the write attribute is allocated for the memory, and this attribute automatically adds the read attribute |
| HB_MEM_USAGE_CPU_WRITE_MASK | Mask for obtaining write-related attributes; HB_MEM_USAGE_CPU_WRITE_OFTEN has higher priority than HB_MEM_USAGE_CPU_WRITE_NEVER |
| HB_MEM_USAGE_HW_CIM | Indicates that this memory is used for camera interface module related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_PYRAMID | Indicates that this memory is used for pyramid related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_GDC | Indicates that this memory is used for input buffers of geometric distortion correction related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_GDC_OUT | Indicates that this memory is used for output buffers of geometric distortion correction related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_STITCH | Indicates that this memory is used for stitch related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_OPTICAL_FLOW | Indicates that this memory is used for optical flow related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_BPU | Indicates that this memory is used for the BPU module; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_ISP | Indicates that this memory is used for the ISP module; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_DISPLAY | Indicates that this memory is used for Display related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_VIDEO_CODEC | Indicates that this memory is used for video codec related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_JPEG_CODEC | Indicates that this memory is used for jpeg codec related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_VDSP | Indicates that this memory is used for vdsp related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_IPC | Indicates that this memory is used for ipc related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_PCIE | Indicates that this memory is used for PCIe related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_YNR | Indicates that this memory is used for YNR related modules; does not affect memory allocation and is used for debug information |
| HB_MEM_USAGE_HW_MASK | Mask for obtaining hardware-related attributes. Attributes under this mask are mutually exclusive, with priority decreasing from top to bottom. When multiple attributes are specified or a value other than the above is specified, it defaults to "other" |
| HB_MEM_USAGE_MAP_INITIALIZED | This memory needs to be initialized; after allocation it is initialized to 0. When neither MAP_INITIALIZED nor MAP_UNINITIALIZED is specified, DMA heap is initialized by default and RESERVED heap is not initialized. This attribute is mutually exclusive with HB_MEM_USAGE_MAP_UNINITIALIZED and has higher priority |
| HB_MEM_USAGE_MAP_UNINITIALIZED | This memory does not need to be initialized; after allocation it is not initialized to 0. This attribute is mutually exclusive with HB_MEM_USAGE_MAP_INITIALIZED and has lower priority |
| HB_MEM_USAGE_CACHED | Indicates that this buffer has the cache attribute |
| HB_MEM_USAGE_GRAPHIC_CONTIGUOUS_BUF | Specifies that graph_buf allocates contiguous physical memory |
| HB_MEM_USAGE_MEM_POOL | Indicates that this buffer is used for a memory pool; users do not need to specify this parameter when allocating buffers, and even if specified it is ignored internally by default |
| HB_MEM_USAGE_MEM_SHARE_POOL | Indicates that this buffer is used for a memory share pool; users do not need to specify this parameter when allocating buffers, and even if specified it is ignored internally by default |
| HB_MEM_USAGE_STRICT_RW_PERMISSION | Only allows inputting lower read/write permissions when importing a buffer |
| HB_MEM_USAGE_SG | Scatter list memory allocation (SRAM heap only) |
| HB_MEM_USAGE_ALLOC_ALIGN_0x10-0x100 | Allocation alignment size: 16B/32B/64B/128B/256B (mutually exclusive, default 16B alignment) |
| HB_MEM_USAGE_ALIGN_MASK | Mask for obtaining alignment attributes |
| HB_MEM_USAGE_PRIV_HEAP_DMA | Specifies allocating memory from ion_cma (DMA heap) |
| HB_MEM_USAGE_PRIV_HEAP_RESERVERD | Specifies allocating memory from carveout heap; original definition (compatible with enumerations already used by customers), not recommended |
| HB_MEM_USAGE_PRIV_HEAP_RESERVED | Specifies allocating memory from carveout heap; latest definition, recommended |
| HB_MEM_USAGE_PRIV_HEAP_2_RESERVERD | Specifies allocating memory from cma_reserved (Carveout heap2); original definition (compatible with enumerations already used by customers), not recommended |
| HB_MEM_USAGE_PRIV_HEAP_2_RESERVED | Specifies allocating memory from cma_reserved (Carveout heap2); latest definition, recommended |
| HB_MEM_USAGE_PRIV_HEAP_SRAM | Specifies allocating memory from sram heap (custom) (S600) |
| HB_MEM_USAGE_PRIV_HEAP_SRAM_LIMIT | Specifies allocating memory from sram limit heap (S600) |
| HB_MEM_USAGE_PRIV_HEAP_INLINE_ECC | Specifies allocating memory from inline ecc heap (S600) |
| HB_MEM_USAGE_PRIV_MASK | Mask for obtaining private attributes. Attributes under this mask are mutually exclusive, with priority decreasing from top to bottom. When multiple attributes are specified, the higher-priority attribute is used by default; when a value other than the above is specified, the buffer is allocated from the DMA heap by default |

### hbmem Image Formats

Selectable values for the format parameter when allocating graph_buf (`mem_pixel_format_t` enumeration):

| Data Item | Description |
|---|---|
| MEM_PIX_FMT_NONE | Invalid format |
| MEM_PIX_FMT_RGB565 | packed RGB 5:6:5, 16bpp |
| MEM_PIX_FMT_RGB24 | packed RGB 8:8:8, 24bpp |
| MEM_PIX_FMT_BGR24 | packed RGB 8:8:8, 24bpp |
| MEM_PIX_FMT_ARGB | packed ARGB 8:8:8:8, 32bpp |
| MEM_PIX_FMT_RGBA | packed RGBA 8:8:8:8, 32bpp |
| MEM_PIX_FMT_ABGR | packed ABGR 8:8:8:8, 32bpp |
| MEM_PIX_FMT_BGRA | packed BGRA 8:8:8:8, 32bpp |
| MEM_PIX_FMT_YUV420P | planar YUV 4:2:0, 12bpp |
| MEM_PIX_FMT_NV12 | planar YUV 4:2:0, 12bpp (two planes: Y and UV) |
| MEM_PIX_FMT_NV21 | Same as NV12, with U/V order swapped |
| MEM_PIX_FMT_YUV422P | planar YUV 4:2:2, 16bpp |
| MEM_PIX_FMT_NV16 | YUV 4:2:2, UV interleaved |
| MEM_PIX_FMT_NV61 | YUV 4:2:2, VU interleaved |
| MEM_PIX_FMT_NV24 | YUV 4:4:4, UV interleaved |
| MEM_PIX_FMT_NV42 | YUV 4:4:4, VU interleaved |
| MEM_PIX_FMT_YUYV422 | packed YUV 4:2:2, 16bpp, Y0 Cb Y1 Cr |
| MEM_PIX_FMT_YVYU422 | packed YUV 4:2:2, 16bpp, Y0 Cr Y1 Cb |
| MEM_PIX_FMT_UYVY422 | packed YUV 4:2:2, 16bpp, Cb Y0 Cr Y1 |
| MEM_PIX_FMT_VYUY422 | packed YUV 4:2:2, 16bpp, Cr Y0 Cb Y1 |
| MEM_PIX_FMT_YUV444 | packed YUV 4:4:4, 24bpp |
| MEM_PIX_FMT_YUV444P | planar YUV 4:4:4, 24bpp |
| MEM_PIX_FMT_YUV440P | planar YUV 4:4:0 |
| MEM_PIX_FMT_YUV400 | Gray Y, YUV 4:0:0 |
| MEM_PIX_FMT_RAW8 / RAW10 / RAW12 / RAW14 / RAW16 / RAW20 / RAW24 | RAW format, bit depth 8-24bit |
| MEM_PIX_FMT_YUV420P_10_8_8 | planar YUV 4:2:0, 10bit 8bit 8bit |
| MEM_PIX_FMT_YUV420P_12_8_8 | planar YUV 4:2:0, 12bit 8bit 8bit |

## Interface Description

The following interface descriptions are extracted from the interface comments of the S100 board-side header file `hb_mem_mgr.h` (parameters/return values are subject to the header file).

### Basic Interfaces

#### hb_mem_get_version

**Function Declaration**

```c
int32_t hb_mem_get_version(uint32_t *major, uint32_t *minor, uint32_t *patch_version);
```

**Description**

Get the version number of the memory module.

**Parameter Description**

- [OUT] major: Major version number
- [OUT] minor: Minor version number
- [OUT] patch_version: Patch version number

**Return Value**

- 0: Success
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_module_open

**Function Declaration**

```c
int32_t hb_mem_module_open(void);
```

**Description**

Open the memory module.

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_OPEN_FAIL: Failed to open the memory module
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory

#### hb_mem_module_close

**Function Declaration**

```c
int32_t hb_mem_module_close(void);
```

**Description**

Close the memory module.

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open

### Memory Allocation Interfaces

#### hb_mem_alloc_com_buf

**Function Declaration**

```c
int32_t hb_mem_alloc_com_buf(uint64_t size, int64_t flags, hb_mem_common_buf_t * buf);
```

**Description**
Allocate a common buffer

**Parameter Description**

- [IN] size: Buffer size, range (0, ), default 0
- [IN] flags: Buffer attributes, see Memory Allocation Attribute Description
- [OUT] buf: Common buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_INVALID_FD: File handle exception
- HB_MEM_ERR_TOO_MANY_FD: Number of file handles exceeds the upper limit

#### hb_mem_get_com_buf

**Function Declaration**

```c
int32_t hb_mem_get_com_buf(int32_t fd, hb_mem_common_buf_t *buf);
```

**Description**
Get common buffer information by fd

**Parameter Description**

- [IN] fd: File descriptor fd, range [0, ), default 0
- [OUT] buf: Common buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_alloc_graph_buf

**Function Declaration**

```c
int32_t hb_mem_alloc_graph_buf(int32_t w, int32_t h, int32_t format, int64_t flags, int32_t stride, int32_t vstride, hb_mem_graphic_buf_t * buf);
```

**Description**
Allocate a graphic buffer

**Parameter Description**

- [IN] w: Image width, range (0, ), default 0
- [IN] h: Image height, range (0, ), default 0
- [IN] format: Image format, see hbmem Image Formats
- [IN] flags: Buffer attributes, see Memory Allocation Attribute Description
- [IN] stride: Image horizontal stride, range (0, ), default 0
- [IN] vstride: Image vertical stride, range (0, ), default 0
- [OUT] buf: Graphic buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_INVALID_FD: File handle exception
- HB_MEM_ERR_TOO_MANY_FD: Number of file handles exceeds the upper limit

#### hb_mem_get_graph_buf

**Function Declaration**

```c
int32_t hb_mem_get_graph_buf(int32_t fd, hb_mem_graphic_buf_t *buf);
```

**Description**
Get graphic buffer information by fd

**Parameter Description**

- [IN] fd: File descriptor fd, range [0, ), default 0
- [OUT] buf: Graphic buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_free_buf

**Function Declaration**

```c
int32_t hb_mem_free_buf(int32_t fd);
```

**Description**
Release a buffer by fd

**Parameter Description**

- [IN] fd: File descriptor fd, range [0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_invalidate_buf

**Function Declaration**

```c
int32_t hb_mem_invalidate_buf(int32_t fd, uint64_t offset, uint64_t size);
```

**Description**
Invalidate the Cache of the buffer corresponding to fd

**Parameter Description**

- [IN] fd: File descriptor fd, range [0, ), default 0
- [IN] offset: Address offset within the buffer, range [0, ), default 0
- [IN] size: Invalidate size, range (0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_flush_buf

**Function Declaration**

```c
int32_t hb_mem_flush_buf(int32_t fd, uint64_t offset, uint64_t size);
```

**Description**
Flush the Cache of the buffer corresponding to fd back to memory

**Parameter Description**

- [IN] fd: File descriptor fd, range [0, ), default 0
- [IN] offset: Address offset within the buffer, range [0, ), default 0
- [IN] size: Flush size, range (0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_is_valid_buf

**Function Declaration**

```c
int32_t hb_mem_is_valid_buf(uint64_t virt_addr, uint64_t size, int32_t *valid);
```

**Description**
Flush the Cache of the buffer corresponding to fd back to memory

**Parameter Description**

- [IN] virt_addr: Virtual address, range (0, ), default 0
- [IN] size: Buffer size, range (0, ), default 0
- [OUT] valid: Whether the virtual address is valid: 0 invalid, 1 valid

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_get_phys_addr

**Function Declaration**

```c
int32_t hb_mem_get_phys_addr(uint64_t virt_addr, uint64_t * phys_addr);
```

**Description**
Get physical address information corresponding to the input virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range (0, ), default 0
- [OUT] phys_addr: Corresponding physical address

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_TOO_MANY_FD: Number of file handles exceeds the upper limit

#### hb_mem_get_buf_info

**Function Declaration**

```c
int32_t hb_mem_get_buf_info(uint64_t virt_addr, uint64_t *start, uint64_t *size, int64_t *flags);
```

**Description**
Get the starting virtual address and buffer size information corresponding to the input virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range (0, ), default 0
- [OUT] start: Corresponding starting virtual address
- [OUT] size: Buffer size
- [OUT] flags: Buffer attributes

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_free_buf_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_free_buf_with_vaddr(uint64_t virt_addr);
```

**Description**
Release a buffer by virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range (0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_invalidate_buf_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_invalidate_buf_with_vaddr(uint64_t virt_addr, uint64_t size);
```

**Description**
Invalidate the Cache of the buffer corresponding to the virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range (0, ), default 0
- [IN] size: Buffer size to invalidate, range (0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_flush_buf_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_flush_buf_with_vaddr(uint64_t virt_addr, uint64_t size);
```

**Description**
Flush the Cache of the buffer corresponding to the virtual address back to memory

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range (0, ), default 0
- [IN] size: Buffer size to flush, range (0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_get_com_buf_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_get_com_buf_with_vaddr(uint64_t virt_addr, hb_mem_common_buf_t *buf);
```

**Description**
Get the common buffer by virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range (0, ), default 0
- [OUT] buf: Common buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_get_graph_buf_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_get_graph_buf_with_vaddr(uint64_t virt_addr, hb_mem_graphic_buf_t *buf);
```

**Description**
Get the graphic buffer by virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range (0, ), default 0
- [OUT] buf: Graphic buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_alloc_graph_buf_group

**Function Declaration**

```c
int32_t hb_mem_alloc_graph_buf_group(int32_t *w, int32_t *h, int32_t *format, int64_t *flags, int32_t *stride, int32_t *vstride, hb_mem_graphic_buf_group_t * buf_group, uint32_t bitmap);
```

**Description**
Allocate a group of graphic buffers

**Parameter Description**

- [IN] w: Image width array
- [IN] h: Image height array
- [IN] format: Image format array, see hbmem Image Formats
- [IN] flags: Buffer attribute array, see Memory Allocation Attribute Description
- [IN] stride: Image horizontal stride array
- [IN] vstride: Image vertical stride array
- [OUT] buf_group: Graphic buffer group structure
- [IN] bitmap: the bitmap for graphic buffer group

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_INVALID_FD: File handle exception
- HB_MEM_ERR_TOO_MANY_FD: Number of file handles exceeds the upper limit

#### hb_mem_get_graph_buf_group

**Function Declaration**

```c
int32_t hb_mem_get_graph_buf_group(int32_t fd, hb_mem_graphic_buf_group_t *buf_group);
```

**Description**
Get graphic buffer group information by fd

**Parameter Description**

- [IN] fd: the file description
- [OUT] buf_group: graphic buffer group

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_get_graph_buf_group_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_get_graph_buf_group_with_vaddr(uint64_t virt_addr, hb_mem_graphic_buf_group_t *buf_group);
```

**Description**
Get graphic buffer group information by virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address in the graphic buffer group
- [OUT] buf_group: graphic buffer group

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_scatter_alloc_com_buf_with_label

**Function Declaration**

```c
int32_t hb_mem_scatter_alloc_com_buf_with_label(uint64_t* sizes, int64_t* flags,
		uint32_t num, const char* label, bool shared, hb_mem_common_buf_t * buf);
```

**Description**
Request or share memory (supports carrying a label)

#### hb_mem_dma_copy

**Function Declaration**

```c
int32_t hb_mem_dma_copy(uint64_t dst_vaddr, uint64_t src_vaddr, uint64_t size);
```

**Description**
Use system DMA to complete the copy of data within two hbmem memory spaces

**Parameter Description**

- [IN] dst_vaddr: Starting address of the destination hbmem space, range (0, ), default 0
- [IN] src_vaddr: Starting address of the source hbmem space, range (0, ), default 0
- [IN] size: Size of the memory space to copy, range (0, ), default 0

**Return Value**

- =0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

### Memory Sharing Interfaces

#### hb_mem_import_com_buf

**Function Declaration**

```c
int32_t hb_mem_import_com_buf(hb_mem_common_buf_t * buf, hb_mem_common_buf_t * out_buf);
```

**Description**
Import shared memory of a common buffer and obtain new common buffer information.

**Parameter Description**

- [IN] buf: Input common buffer
- [OUT] out_buf: Output common buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_TOO_MANY_FD: Number of file handles exceeds the upper limit

#### hb_mem_import_com_buf_with_paddr

**Function Declaration**

```c
int32_t hb_mem_import_com_buf_with_paddr(uint64_t phys_addr, uint64_t size, int64_t flags, hb_mem_common_buf_t *buf);
```

**Description**
Import shared memory of a common buffer by physical address and obtain new common buffer information. Note: This interface is only used for memory not allocated by hbmem; when using this interface to access shared memory, ensure the lifecycle of the memory in use.

**Parameter Description**

- [IN] phys_addr: Physical address
- [IN] size: Buffer size
- [IN] flags: Memory attributes
- [OUT] buf: Output common buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_TOO_MANY_FD: Number of file handles exceeds the upper limit

#### hb_mem_import_graph_buf

**Function Declaration**

```c
int32_t hb_mem_import_graph_buf(hb_mem_graphic_buf_t * buf, hb_mem_graphic_buf_t * out_buf);
```

**Description**
Import shared memory of a graphic buffer and obtain new graphic buffer information.

**Parameter Description**

- [IN] buf: Input graphic buffer
- [OUT] out_buf: Output graphic buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_TOO_MANY_FD: Number of file handles exceeds the upper limit

#### hb_mem_import_graph_buf_group

**Function Declaration**

```c
int32_t hb_mem_import_graph_buf_group(hb_mem_graphic_buf_group_t *in_group, hb_mem_graphic_buf_group_t *out_group);
```

**Description**
Import a group of graphic buffers

**Parameter Description**

- [IN] in_group: Input graphic buffer group
- [OUT] out_group: Graphic buffer group output by import

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_TOO_MANY_FD: Number of file handles exceeds the upper limit

#### hb_mem_get_share_info

**Function Declaration**

```c
int32_t hb_mem_get_share_info(int32_t fd, int32_t * share_client_cnt);
```

**Description**
Get the number of shared clients of the corresponding buffer by fd

**Parameter Description**

- [IN] fd: File descriptor fd, range [0, ), default 0
- [OUT] share_client_cnt: Number of shared clients of the buffer corresponding to fd

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_get_share_info_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_get_share_info_with_vaddr(uint64_t virt_addr, int32_t * share_client_cnt);
```

**Description**
Get the number of shared clients of the corresponding buffer by virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address, which can be the offset virtual address range: (0, )
- [OUT] share_client_cnt: Number of shared clients of the buffer corresponding to fd

**Return Value**

- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_wait_share_status

**Function Declaration**

```c
int32_t hb_mem_wait_share_status(int32_t fd, int32_t share_client_cnt, int64_t timeout);
```

**Description**
Wait until the number of shared clients of the buffer corresponding to fd is less than or equal to the target value

**Parameter Description**

- [IN] fd: File descriptor fd, range [0, ), default 0
- [IN] share_client_cnt: The number of shared clients corresponding to the buffer of fd, range [0, ), default 0
- [IN] timeout: Timeout time (milliseconds), range [0, ), default 0

**Return Value**

- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception
- HB_MEM_ERR_TIMEOUT: Wait timeout

#### hb_mem_wait_share_status_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_wait_share_status_with_vaddr(uint64_t virt_addr, int32_t share_client_cnt, int64_t timeout);
```

**Description**
Wait until the number of shared clients of the buffer corresponding to the virtual address is less than or equal to the target value

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range [0, ), default 0
- [IN] share_client_cnt: The number of shared clients corresponding to the buffer of fd, range [0, ), default 0
- [IN] timeout: Timeout time (milliseconds), range [0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception
- HB_MEM_ERR_TIMEOUT: Wait timeout

### Memory Queue Management Interfaces

#### hb_mem_create_buf_queue

**Function Declaration**

```c
int32_t hb_mem_create_buf_queue(hb_mem_buf_queue_t *queue);
```

**Description**
Create a memory queue.

**Parameter Description**

- [IN] queue: Memory queue structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory

#### hb_mem_destroy_buf_queue

**Function Declaration**

```c
int32_t hb_mem_destroy_buf_queue(hb_mem_buf_queue_t *queue);
```

**Description**
Destroy a memory queue.

**Parameter Description**

- [IN] queue: Memory queue

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_QUEUE_NOT_FOUND: The specified memory queue cannot be found
- HB_MEM_ERR_POOL_DESTROYED: The memory pool has been destroyed

#### hb_mem_dequeue_buf

**Function Declaration**

```c
int32_t hb_mem_dequeue_buf(hb_mem_buf_queue_t * queue, int32_t *slot, void * buf, int64_t timeout);
```

**Description**
Producer obtains available slot information

**Parameter Description**

- [IN] queue: Memory queue
- [OUT] slot: Memory queue element index
- [OUT] buf: Element information
- [IN] timeout: Timeout time (milliseconds), range [0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_QUEUE_NOT_FOUND: The specified memory queue cannot be found
- HB_MEM_ERR_QUEUE_DESTROYED: The memory queue has been destroyed
- HB_MEM_ERR_QUEUE_NO_AVAILABLE_SLOT: No available slot
- HB_MEM_ERR_TIMEOUT: Wait timeout

#### hb_mem_queue_buf

**Function Declaration**

```c
int32_t hb_mem_queue_buf(hb_mem_buf_queue_t * queue, int32_t slot, const void * buf);
```

**Description**
Producer fills in element information and queues it into the slot

**Parameter Description**

- [IN] queue: Memory queue
- [IN] slot: Memory queue element index, range [0, ), default 0
- [IN] buf: Element information

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_QUEUE_NOT_FOUND: The specified memory queue cannot be found
- HB_MEM_ERR_QUEUE_DESTROYED: The memory queue has been destroyed
- HB_MEM_ERR_QUEUE_WRONG_SLOT: Wrong slot

#### hb_mem_request_buf

**Function Declaration**

```c
int32_t hb_mem_request_buf(hb_mem_buf_queue_t * queue, int32_t *slot, void * buf, int64_t timeout);
```

**Description**
Consumer obtains element information queued by the producer from the queue

**Parameter Description**

- [IN] queue: Memory queue
- [OUT] slot: Memory queue element index
- [OUT] buf: Element information
- [IN] timeout: Timeout time (milliseconds), range [0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_QUEUE_NOT_FOUND: The specified memory queue cannot be found
- HB_MEM_ERR_QUEUE_DESTROYED: The memory queue has been destroyed
- HB_MEM_ERR_QUEUE_NO_AVAILABLE_SLOT: No available slot
- HB_MEM_ERR_TIMEOUT: Wait timeout

#### hb_mem_release_buf

**Function Declaration**

```c
int32_t hb_mem_release_buf(hb_mem_buf_queue_t * queue, int32_t slot);
```

**Description**
Consumer releases a used element index.

**Parameter Description**

- [IN] queue: Memory queue
- [IN] slot: Memory queue element index, range [0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_QUEUE_NOT_FOUND: The specified memory queue cannot be found
- HB_MEM_ERR_QUEUE_DESTROYED: The memory queue has been destroyed
- HB_MEM_ERR_QUEUE_WRONG_SLOT: Wrong slot

#### hb_mem_cancel_buf

**Function Declaration**

```c
int32_t hb_mem_cancel_buf(hb_mem_buf_queue_t * queue, int32_t slot);
```

**Description**
Producer cancels a slot obtained by dequeue, or consumer cancels a slot obtained by request.

**Parameter Description**

- [IN] queue: Memory queue
- [IN] slot: Memory queue element index, range [0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_QUEUE_NOT_FOUND: The specified memory queue cannot be found
- HB_MEM_ERR_QUEUE_DESTROYED: The memory queue has been destroyed
- HB_MEM_ERR_QUEUE_WRONG_SLOT: Wrong slot

### Memory Pool Interfaces

#### hb_mem_pool_create

**Function Declaration**

```c
int32_t hb_mem_pool_create(uint64_t size, int64_t flags, hb_mem_pool_t * pool);
```

**Description**
Create a memory pool.

**Parameter Description**

- [IN] size: Memory pool size, range (0, ), default 0
- [IN] flags: Memory pool buffer attributes, see Memory Allocation Attribute Description
- [OUT] pool: Memory pool

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_INVALID_FD: File handle exception
- HB_MEM_ERR_TOO_MANY_FD: Number of file handles exceeds the upper limit

#### hb_mem_pool_destroy

**Function Declaration**

```c
int32_t hb_mem_pool_destroy(int32_t fd);
```

**Description**
Destroy a memory pool.

**Parameter Description**

- [IN] fd: fd of the memory pool, range [0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception
- HB_MEM_ERR_POOL_DESTROYED: The memory pool has been destroyed
- HB_MEM_ERR_POOL_BUSY: The memory pool cannot be destroyed; there are still unreleased memory blocks in the pool

#### hb_mem_pool_alloc_buf

**Function Declaration**

```c
int32_t hb_mem_pool_alloc_buf(int32_t fd, uint64_t size, hb_mem_common_buf_t * buf);
```

**Description**
Allocate a memory buffer from the memory pool.

**Parameter Description**

- [IN] fd: fd of the memory pool, range [0, ), default 0
- [IN] size: Buffer size, range (0, ), default 0
- [OUT] buf: Common buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_POOL_DESTROYED: The memory pool has been destroyed
- HB_MEM_ERR_POOL_NOT_FOUND: The memory pool cannot be found

#### hb_mem_pool_free_buf

**Function Declaration**

```c
int32_t hb_mem_pool_free_buf(uint64_t virt_addr);
```

**Description**
Release a memory buffer back to the memory pool.

**Parameter Description**

- [IN] virt_addr: Virtual address, range (0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception
- HB_MEM_ERR_POOL_DESTROYED: The memory pool has been destroyed
- HB_MEM_ERR_POOL_NOT_FOUND: The memory pool cannot be found

#### hb_mem_pool_get_info

**Function Declaration**

```c
int32_t hb_mem_pool_get_info(int32_t fd, hb_mem_pool_t * pool);
```

**Description**
Get real-time information of the memory pool

**Parameter Description**

- [IN] fd: fd of the memory pool, range [0, ), default 0
- [OUT] pool: Memory pool

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_POOL_DESTROYED: The memory pool has been destroyed
- HB_MEM_ERR_POOL_NOT_FOUND: The memory pool cannot be found

### Shared Memory Pool Interfaces

#### hb_mem_share_pool_create

**Function Declaration**

```c
int32_t hb_mem_share_pool_create(uint32_t num, uint64_t size, int64_t flags, hb_mem_share_pool_t * pool);
```

**Description**
Create a shared memory pool.

**Parameter Description**

- [IN] num: Number of buffers in the shared memory pool, range (0, ), default 0
- [IN] size: Buffer size, range (0, ), default 0
- [IN] flags: Allocation attributes, see Memory Allocation Attribute Description
- [OUT] pool: the share memory pool structure.@hb_mem_share_pool_t

**Return Value**

- 0: Success
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_share_pool_destroy

**Function Declaration**

```c
int32_t hb_mem_share_pool_destroy(int32_t fd);
```

**Description**
Destroy a shared memory pool.

**Parameter Description**

- [IN] fd: Any fd of a buffer in the shared memory pool, range [0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception
- HB_MEM_ERR_POOL_DESTROYED: The memory pool has been destroyed
- HB_MEM_ERR_POOL_BUSY: The memory pool cannot be destroyed; there are still unreleased memory blocks in the pool

#### hb_mem_share_pool_alloc_buf

**Function Declaration**

```c
int32_t hb_mem_share_pool_alloc_buf(int32_t fd, hb_mem_common_buf_t * buf);
```

**Description**
Allocate a memory buffer from the shared memory pool.

**Parameter Description**

- [IN] fd: fd of the memory pool, range [0, ), default 0
- [OUT] buf: common buffer @hb_mem_common_buf_t

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INSUFFICIENT_MEM: Insufficient memory
- HB_MEM_ERR_POOL_DESTROYED: The memory pool has been destroyed
- HB_MEM_ERR_POOL_NOT_FOUND: The memory pool cannot be found

#### hb_mem_share_pool_free_buf

**Function Declaration**

```c
int32_t hb_mem_share_pool_free_buf(uint64_t virt_addr);
```

**Description**
Release a memory buffer allocated from the shared memory pool by virtual address.

**Parameter Description**

- [IN] virt_addr: Virtual address, range (0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception
- HB_MEM_ERR_POOL_NOT_FOUN: The shared memory pool cannot be found

#### hb_mem_share_pool_get_info

**Function Declaration**

```c
int32_t hb_mem_share_pool_get_info(int32_t fd, hb_mem_share_pool_t * pool);
```

**Description**
Get real-time information of the shared memory pool.

**Parameter Description**

- [IN] fd: the file discriptor. range [0, ), default 0
- [OUT] pool: the share memory pool structure.@hb_mem_share_pool_t

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_POOL_DESTROYED: The memory pool has been destroyed
- HB_MEM_ERR_POOL_NOT_FOUN: The memory pool cannot be found

### General Information Retrieval or Setting Interfaces

#### hb_mem_get_buf_type_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_get_buf_type_with_vaddr(uint64_t virt_addr, hb_mem_buffer_type_t *type);
```

**Description**
Get the buffer type by virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range (0, ), default 0

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_get_buf_type_and_buf_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_get_buf_type_and_buf_with_vaddr(uint64_t virt_addr, hb_mem_buffer_type_t *type, hb_mem_common_buf_t *com_buf, hb_mem_graphic_buf_t *graph_buf);
```

**Description**
Get the buffer type and buffer structure by virtual address, with type conversion supported. type cannot be null. Usage scenarios: case1: both com_buf and graph_buf are NULL, returns an error; case2: only graph_buf is passed and the virtual address belongs to a common buffer, returns a graphic buffer converted from the common buffer; case3: only com_buf is passed and the virtual address belongs to a common buffer, returns only the common buffer; case4: both are passed and the virtual address belongs to a common buffer, returns the common buffer and the graphic buffer converted from it; case5: only graph_buf is passed and the virtual address belongs to a graphic buffer, returns only the graphic buffer; case6: only com_buf is passed and the virtual address belongs to a graphic buffer, returns a common buffer converted from the graphic buffer (returns an error when the source graphic buffer physical address is not contiguous); case7: both are passed and the virtual address belongs to a graphic buffer, returns the graphic buffer and the common buffer converted from it (returns an error when the source graphic buffer physical address is not contiguous)

**Parameter Description**

- [IN] virt_addr: Virtual address (can be an offset virtual address), range (0, ), default 0
- [OUT] type: the buffer type
- [OUT] com_buf: Returned common buffer structure
- [OUT] graph_buf: Returned graphic buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_get_buf_and_type_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_get_buf_and_type_with_vaddr(uint64_t virt_addr, hb_mem_buffer_type_t *type, hb_mem_common_buf_t *com_buf, hb_mem_graphic_buf_t *graph_buf, hb_mem_graphic_buf_group_t *graph_group);
```

**Description**
Get the buffer type and buffer structure by virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address
- [OUT] type: the buffer type
- [OUT] com_buf: common buffer structure
- [OUT] graph_buf: graphic buffer structure
- [OUT] graph_group: graphic buffer group structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_VADDR: Invalid virtual address
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_get_buffer_process_info

**Function Declaration**

```c
int32_t hb_mem_get_buffer_process_info(uint64_t virt_addr, int32_t *pid, int32_t num, int32_t *ret_num);
```

**Description**
Get the pids of all processes holding this buffer

**Parameter Description**

- [IN] virt_addr: Virtual address (corresponding to hb_mem_common_buf_t)
- [OUT] pid: pid of the process holding this buffer
- [IN] num: Upper limit of target process count
- [OUT] ret_num: Total number of processes holding this buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_get_buffer_process_info_with_share_id

**Function Declaration**

```c
int32_t hb_mem_get_buffer_process_info_with_share_id(int32_t share_id, int32_t *pid, int32_t num, int32_t *ret_num);
```

**Description**
Get the pids of all processes holding this buffer by share id

**Parameter Description**

- [IN] share_id: share id of the buffer (corresponding to hb_mem_common_buf_t)
- [OUT] pid: pid of the process holding this buffer
- [IN] num: Upper limit of target process count
- [OUT] ret_num: Total number of processes holding this buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_get_buffer_process_cons_info_with_share_id

**Function Declaration**

```c
int32_t hb_mem_get_buffer_process_cons_info_with_share_id(int32_t share_id, int32_t *hb_pid, int32_t *cnt, int32_t num, int32_t *ret_num);
```

**Description**
Get the pids and counts of all processes holding consume count for this buffer

**Parameter Description**

- [IN] share_id: share id of the buffer
- [OUT] hb_pid: pid of the process holding consume count for this buffer
- [OUT] cnt: pid of the process holding this buffer
- [IN] num: Upper limit of target process count
- [OUT] ret_num: Total number of processes holding this buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_get_consume_info

**Function Declaration**

```c
int32_t hb_mem_get_consume_info(int32_t fd, int32_t * share_consume_cnt);
```

**Description**
Get the consume count of the buffer by fd

**Parameter Description**

- [IN] fd: fd descriptor
- [IN] share_consume_cnt: Target consume count of the buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_get_consume_info_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_get_consume_info_with_vaddr(uint64_t virt_addr, int32_t * share_consume_cnt);
```

**Description**
Get the consume count of the corresponding buffer by virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address
- [OUT] share_consume_cnt: consume count of the buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_wait_consume_status

**Function Declaration**

```c
int32_t hb_mem_wait_consume_status(int32_t fd, int32_t share_consume_cnt, int64_t timeout);
```

**Description**
Wait until the consume count of the buffer corresponding to fd reaches the target value

**Parameter Description**

- [IN] fd: fd descriptor
- [IN] share_consume_cnt: Target consume count of the buffer
- [IN] timeout: the wait time

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_wait_consume_status_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_wait_consume_status_with_vaddr(uint64_t virt_addr, int32_t share_consume_cnt, int64_t timeout);
```

**Description**
Wait until the consume count of the buffer corresponding to the virtual address reaches the target value

**Parameter Description**

- [IN] virt_addr: Buffer virtual address
- [IN] share_consume_cnt: Target consume count of the buffer
- [IN] timeout: the wait time

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_inc_com_buf_consume_cnt

**Function Declaration**

```c
int32_t hb_mem_inc_com_buf_consume_cnt(hb_mem_common_buf_t * buf);
```

**Description**
Increase the consume count of the common buffer

**Parameter Description**

- [IN] buf: Common buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_inc_graph_buf_consume_cnt

**Function Declaration**

```c
int32_t hb_mem_inc_graph_buf_consume_cnt(hb_mem_graphic_buf_t * buf);
```

**Description**
Increase the consume count of the graphic buffer

**Parameter Description**

- [IN] buf: Graphic buffer structure

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_inc_graph_buf_group_consume_cnt

**Function Declaration**

```c
int32_t hb_mem_inc_graph_buf_group_consume_cnt(hb_mem_graphic_buf_group_t * buf_group);
```

**Description**
Increase the consume count of all buffers in the graphic buffer group

**Parameter Description**

- [IN] buf_group: graphic buffer group

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_dec_consume_cnt

**Function Declaration**

```c
int32_t hb_mem_dec_consume_cnt(int32_t fd);
```

**Description**
Decrease the consume count of the buffer by fd

**Parameter Description**

- [IN] fd: fd of the buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_FD: File handle exception

#### hb_mem_dec_consume_cnt_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_dec_consume_cnt_with_vaddr(uint64_t virt_addr);
```

**Description**
Decrease the consume count of the buffer by virtual address

**Parameter Description**

- [IN] virt_addr: Virtual address of the buffer

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter
- HB_MEM_ERR_INVALID_VADDR: Virtual address exception

#### hb_mem_inc_user_consume_cnt

**Function Declaration**

```c
int32_t hb_mem_inc_user_consume_cnt(int32_t hb_fd);
```

**Description**
Increase the user consume count of the buffer by fd (does not support graphic buffer groups, memory pool buffers, or shared memory pool buffers)

**Parameter Description**

- [IN] hb_fd: the file description

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_FD: Invalid fd
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_dec_user_consume_cnt

**Function Declaration**

```c
int32_t hb_mem_dec_user_consume_cnt(int32_t hb_fd);
```

**Description**
Decrease the user consume count of the buffer by fd (does not support graphic buffer groups, memory pool buffers, or shared memory pool buffers)

**Parameter Description**

- [IN] hb_fd: the file description

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_FD: Invalid fd
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_inc_user_consume_cnt_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_inc_user_consume_cnt_with_vaddr(uint64_t virt_addr);
```

**Description**
Increase the user consume count of the buffer by fd (does not support graphic buffer groups, memory pool buffers, or shared memory pool buffers)

**Parameter Description**

- [IN] virt_addr: Virtual address

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_VADDR: Invalid virtual address
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_dec_user_consume_cnt_with_vaddr

**Function Declaration**

```c
int32_t hb_mem_dec_user_consume_cnt_with_vaddr(uint64_t virt_addr);
```

**Description**
Decrease the user consume count of the buffer by fd (does not support graphic buffer groups, memory pool buffers, or shared memory pool buffers)

**Parameter Description**

- [IN] virt_addr: Virtual address

**Return Value**

- 0: Success
- HB_MEM_ERR_MODULE_NOT_FOUND: The memory module is not open
- HB_MEM_ERR_INVALID_VADDR: Invalid virtual address
- HB_MEM_ERR_INVALID_PARAMS: Invalid parameter

#### hb_mem_get_heap_size

**Function Declaration**

```c
int32_t hb_mem_get_heap_size(uint64_t flag, uint64_t *size);
```

**Description**
Get the total size of the specified heap

## Data Structures

### hb_mem_common_buf_t

```c
typedef struct hb_mem_common_buf_t {
    int32_t fd;          /* File descriptors of the buffer */
    int32_t share_id;    /* Share id of the buffer */
    int64_t flags;       /* Buffer flags for allocation */
    uint64_t size;       /* Total buffer size specified by user during allocation */
    uint8_t *virt_addr;  /* Buffer starting virtual address */
    uint64_t phys_addr;  /* Buffer starting physical address (not recommended to use/pass physical addresses directly) */
    uint64_t offset;     /* Buffer offset, used to carry pass-through offset information during inter-process transfer */
} hb_mem_common_buf_t;
```

### hb_mem_graphic_buf_t

```c
typedef struct hb_mem_graphic_buf_t {
    int32_t fd[MAX_GRAPHIC_BUF_COMP];   /* File descriptors of the buffer for each component (MAX_GRAPHIC_BUF_COMP = 3)*/
    int32_t plane_cnt;                  /* Plane count of this graphic buffer, range [1, MAX_GRAPHIC_BUF_COMP] */
    int32_t format;                     /* Buffer format for allocation, see hbmem Image Formats */
    int32_t width;                      /* Buffer width */
    int32_t height;                     /* Buffer height */
    int32_t stride;                     /* Buffer horizontal stride */
    int32_t vstride;                    /* Buffer vertical stride */
    int32_t is_contig;                  /* Buffer physical memory is contiguous */
    int32_t share_id[MAX_GRAPHIC_BUF_COMP]; /* Share id of the buffer */
    int64_t flags;                      /* Buffer flags for allocation */
    uint64_t size[MAX_GRAPHIC_BUF_COMP];    /* Total buffer size for each component */
    uint8_t *virt_addr[MAX_GRAPHIC_BUF_COMP]; /* Buffer virtual address for each component */
    uint64_t phys_addr[MAX_GRAPHIC_BUF_COMP]; /* Buffer physical address for each component */
    uint64_t offset[MAX_GRAPHIC_BUF_COMP];    /* Buffer offset for each component */
} hb_mem_graphic_buf_t;
```

### hb_mem_graphic_buf_group_t

```c
typedef struct hb_mem_graphic_buf_group_t {
    hb_mem_graphic_buf_t graph_group[HB_MEM_MAXIMUM_GRAPH_BUF]; /* graphic buffer array */
    int32_t group_id;   /* graphic buffer group id which alloc from ION driver */
    uint32_t bit_map;   /* graphic buffer group bitmap */
} hb_mem_graphic_buf_group_t;
```

### hb_mem_buf_queue_t

```c
typedef struct hb_mem_buf_queue_t {
    uint64_t unique_id; /* Unique id specified by memory manager. Should not be modified */
    uint32_t count;     /* Total items of the buffer queue */
    uint32_t item_size; /* Size of each item */
} hb_mem_buf_queue_t;
```

### hb_mem_pool_t

```c
typedef struct hb_mem_pool_t {
    int64_t flags;          /* Buffer flags for allocation (default 0)*/
    uint64_t size;          /* Total buffer size specified by the user at creation */
    int32_t fd;             /* File descriptor of the memory pool */
    int32_t page_size;      /* Page size (bytes) */
    int32_t total_page_cnt; /* Total number of pages */
    int32_t avail_page_cnt; /* Number of available pages */
    int32_t cur_client_cnt; /* Current memory pool client count */
    int32_t reserved;       /* Reserved field */
} hb_mem_pool_t;
```

### hb_mem_share_pool_t

```c
typedef struct hb_mem_share_pool_t {
    int64_t flags;          /* Buffer flags for allocation (default 0)*/
    uint32_t size;          /* Buffer size specified by the user at creation (all buffers in the shared memory pool have the same size)*/
    int32_t fd;             /* File descriptor of the memory pool */
    int32_t total_buf_cnt;  /* Total number of buffers */
    int32_t avail_buf_cnt;  /* Available buffer count */
    int32_t reserved;       /* Reserved field */
} hb_mem_share_pool_t;
```

## hbmem Return Values

Error code definitions are in `hb_mem_err.h`:

| Error Code | Macro Definition | Description |
|---|---|---|
| 0xFF000001 | HB_MEM_ERR_UNKNOWN | Unknown error |
| 0xFF000002 | HB_MEM_ERR_INVALID_PARAMS | Invalid parameter |
| 0xFF000003 | HB_MEM_ERR_INVALID_FD | Invalid fd |
| 0xFF000004 | HB_MEM_ERR_INVALID_VADDR | Invalid virtual address |
| 0xFF000005 | HB_MEM_ERR_INSUFFICIENT_MEM | Insufficient memory resources |
| 0xFF000006 | HB_MEM_ERR_TOO_MANY_FD | File handles opened exceed the upper limit |
| 0xFF000007 | HB_MEM_ERR_TIMEOUT | Timeout |
| 0xFF000008 | HB_MEM_ERR_MODULE_NOT_FOUND | The memory module is not open |
| 0xFF000009 | HB_MEM_ERR_MODULE_OPEN_FAIL | Failed to open the memory module |
| 0xFF00000A | HB_MEM_ERR_QUEUE_NOT_FOUND | The memory queue has not been created |
| 0xFF00000B | HB_MEM_ERR_QUEUE_DESTROYED | The memory queue has been destroyed |
| 0xFF00000C | HB_MEM_ERR_QUEUE_WRONG_SLOT | Wrong memory queue index |
| 0xFF00000D | HB_MEM_ERR_QUEUE_NO_AVAILABLE_SLOT | Unable to obtain an available memory queue index |
| 0xFF00000E | HB_MEM_ERR_QUEUE_ALREADY_EXIST | The memory queue has already been created |
| 0xFF00000F | HB_MEM_ERR_POOL_NOT_FOUND | The memory pool is not open |
| 0xFF000010 | HB_MEM_ERR_POOL_DESTROYED | The memory pool has been destroyed |
| 0xFF000011 | HB_MEM_ERR_POOL_BUSY | There are still unreleased buffers in the memory pool |
| 0xFF000012 | HB_MEM_ERR_WAIT_SHARE_FAILURE | Failed to wait for share client status |
| 0xFF000013 | HB_MEM_ERR_NOT_ALLOW | This operation is not allowed |
| 0xFF000014 | HB_MEM_ERR_CHECK_VER_FAIL | Version check failed |
| 0xFF000015 | HB_MEM_ERR_REGISTER_FAIL | Failed to register graphic buffer group |
| 0xFF000016 | HB_MEM_ERR_INVALID_GROUPID | Invalid group ID |

## Debugging Methods

For ION memory debugging methods (statistics viewing from the heap/client perspectives, and ION region size adjustment), see [ION](02_ion.md) for details.

## FAQ

**Q: Is there an upper limit on the number of fds opened by a process? What should I do if there are not enough?**

A: Yes. Buffer fds occupy the process fd quota; you can raise the limit through `ulimit -n <目标值>`. If the fd count continues to grow, first check whether interfaces such as import/free are called in pairs.

**Q: Are `hb_mem_invalidate_buf` / `hb_mem_flush_buf` blocking interfaces? Will they deadlock or time out?**

A: They are blocking interfaces. The functions handle concurrency internally and will not deadlock; there is also no timeout mechanism, and they return only after the operation completes.

**Q: Do buffers allocated by hbmem support automatic format conversion?**

A: No. Hardware format conversion can be performed using hardware units such as CIM and PYM.

**Q: What are the memory requirements of `hb_mem_dma_copy`?**

A: Both memory blocks must be buffers allocated by hbmem (virtual addresses can be used directly). When called with memory not allocated by hbmem, it internally falls back to memcpy without DMA acceleration.

**Q: How can I view the memory attributes (cache, heap, etc.) of a buffer?**

A: When holding a com_buf/graph_buf structure, directly check its `flags` member; when only the virtual address is available, obtain the corresponding flags through the `hb_mem_get_buf_info` interface.

**Q: Why does the import interface need both in_buf and out_buf parameters?**

A: During import, dma_buf is recreated for the buffer and associated with a new fd; the shared memory does not necessarily occupy the entire buffer size; the import operation also increases the reference count of the underlying buffer.

**Q: How can I confirm that the obtained buffer is valid?**

A: Within the same process (including multiple threads), you can obtain buffer information stored in libhbmem through `hb_mem_get_com_buf` / `hb_mem_get_graph_buf` and compare it to determine whether it is a buffer allocated by the current process; in cross-process scenarios, libhbmem information in different processes is independent of each other and cannot be confirmed through interfaces.

**Q: What if I am not sure whether the virtual address corresponds to a common buffer or a graphic buffer?**

A: You can obtain the type and structure through `hb_mem_get_buf_type_and_buf_with_vaddr` before importing; the same buffer supports multiple imports.

**Q: If process A allocates memory and shares it with B, and then A is destroyed, will the memory leak?**

A: It will not leak; this is normal behavior. Process B holds a reference count through import, so when A is destroyed this memory is not released and remains until B releases it, after which it is actually reclaimed.

**Q: Why is the virtual address type of graph_buf `uint8_t *`?**

A: For compatibility with writing for 32/64-bit systems; when using it, perform pointer conversion according to the actual format.

**Q: Can the memory queue only store buffers?**

A: No. The content stored in the queue is not required to be buffer information; it can also be other data (usage is similar to a message queue).

**Q: Do modules such as Camera and PYM output com_buf?**

A: Yes. On the current system, the outputs of all hardware modules are com_buf with contiguous memory.



