---
title: "Graphics Processing - GPU"
sidebar_position: 14
description: "RDK S100/S600 3D GPU (Mali-G78AE) graphics and general-purpose computing: EGL / OpenGL ES / OpenCL / Vulkan standard APIs, sleep/wake APIs, debugging methods, and application scenarios"
---

# Graphics Processing - GPU

## Module Description

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

<DocScope products="RDK S100">

The GPU hardware model on RDK S100 is Mali-G78AE, providing an open-standard-based graphics acceleration platform that supports 2D graphics, 3D graphics, and GPGPU (General Purpose computing on GPU) general-purpose computing. The GPU obtains graphics commands from applications running on the processor and stores the results back in system memory after processing.

</DocScope>
<DocScope products="RDK S600">

The GPU hardware model on RDK S600 is Mali-G78AE, providing an open-standard-based graphics acceleration platform that supports 2D graphics, 3D graphics, and GPGPU (General Purpose computing on GPU) general-purpose computing. The GPU obtains graphics commands from applications running on the processor and stores the results back in system memory after processing.

</DocScope>

### Hardware Features

The hardware features of the Mali-G78AE GPU are as follows:

- Programmable architecture.
- Supports both shader-based and fixed-function graphics APIs.
- Supports anti-aliasing.
- Delivers high memory bandwidth and low power consumption in 3D graphics rendering scenarios.
- Supports compressed texture formats.
- Supports tile-based rendering.
- Has energy-efficient cores for general-purpose computing (GPGPU) applications.
- High latency tolerance.
- Supports configurable power management to achieve the optimal power and performance combination for each application.
- Supports coherent operations for system memory and resource sharing.
- Supports 8-bit, 10-bit, and 16-bit YUV input and output formats.
- Up to 8 128-bit Arm AMBA 5 ACE-Lite memory interfaces for external memory access.

### Software Framework

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/07_Advanced_development/06_multimedia_development/GPU/gpu_framework.png" alt="GPU Software Framework Diagram" style={{ width: '80%', maxWidth: '980px', height: 'auto', display: 'block', margin: '0 auto' }} />

- **Hardware layer**: the GPU Core is Mali-G78AE, which accelerates 3D image processing; rendering output can be stored in DDR
- **Kernel driver layer**: in S100/S600, neither GPU driver is integrated with DRM; instead, interfaces are exposed upward through ioctl interfaces of a character device driver, while the display path is handled independently by the hobot-drm display driver
- **User driver layer**: encapsulates ioctl interfaces to implement interaction between the GPU interface layer and the driver layer
- **Framework layer**: contains 4 layers
  - **GPU interface layer**: includes four standard APIs: EGL, OpenGL ES, Vulkan, and OpenCL; detailed descriptions are provided in the following sections
  - **Server protocol layer**: the display server protocol is Wayland, and the compositor for desktop scenarios is Mutter
  - **Desktop environment**: GnomeShell is a modern desktop environment implemented based on Mutter, responsible for the user interaction interface
  - **Graphics toolkit**: GTK provides graphics controls and UI building tools for developers
- **Application layer**: there are two cases for the application layer:
  - **Case 1**: with a desktop environment, applications can develop complex games and UI interfaces based on various graphics libraries
  - **Case 2**: without a desktop environment, applications call GPU APIs directly and display GPU-rendered images through DRM and GBM

### Basic Specifications

<DocScope products="RDK S100">

- `clpeak` single-precision floating-point performance approximately 100 GFLOPS
- `glmark2-es2-drm` performance score approximately 723

</DocScope>
<DocScope products="RDK S600">

- `clpeak` single-precision floating-point performance approximately 200 GFLOPS
- `glmark2-es2-drm` performance score approximately 1277

</DocScope>

## Reference Examples

### On-board sample sample_gpu_3d

For the code location, compilation, and running instructions of the GPU development sample (OpenCL matrix multiplication, OpenGL ES Bezier curve rendering), see the [sample_gpu_3d User Guide](../02_multimedia_sample/08_sample_gpu_3d.md).

### OpenGL ES and hbmem Interoperability

You can use the `eglCreateImage` API to create an EGL Image based on the memory fd of hbmem, and then create an OpenGL ES texture through the `glEGLImageTargetTexture2DOES` API. Reference code:

```c
int32_t ret = 0;
int64_t hb_alloc_flags = HB_MEM_USAGE_CPU_WRITE_OFTEN | HB_MEM_USAGE_CACHED;
hb_mem_common_buf_t imported_buf;

image_in_size = imported_image[file_index].width * imported_image[file_index].height * 3 / 2;
ret = hb_mem_module_open();
if (ret != 0) {
        throw std::runtime_error("Open hbmem module failed");
}
// Create hbmem memory
ret = hb_mem_alloc_com_buf(image_in_size, hb_alloc_flags, &imported_buf);
if (ret != 0) {
        throw std::bad_alloc();
}
......
EGLAttrib image_attribs[] = {
        EGL_WIDTH,                      imported_buf.width,
        EGL_HEIGHT,                     imported_buf.height,
        EGL_LINUX_DRM_FOURCC_EXT,       DRM_FORMAT_NV12,
        EGL_GL_COLORSPACE_KHR,          EGL_GL_COLORSPACE_DEFAULT_EXT,
        EGL_DMA_BUF_PLANE0_FD_EXT,      imported_buf.fd[0], // memory fd of hbmem
        EGL_DMA_BUF_PLANE0_OFFSET_EXT,  0,
        EGL_DMA_BUF_PLANE0_PITCH_EXT,   imported_buf.width,
        EGL_DMA_BUF_PLANE1_FD_EXT,      imported_buf.fd[0], // memory fd of hbmem
        EGL_DMA_BUF_PLANE1_OFFSET_EXT,  imported_buf.width * imported_buf.height,
        EGL_DMA_BUF_PLANE1_PITCH_EXT,   imported_buf.width,
        EGL_NONE
};

imported_image = eglCreateImage(egl_display,
                                EGL_NO_CONTEXT,
                                EGL_LINUX_DMA_BUF_EXT,
                                NULL,
                                image_attribs);
if (imported_image == EGL_NO_IMAGE) {
        eglCheckError();
        throw std::runtime_error("create egl image failed");
}

glGenTextures(1, &imported_texture);
glBindTexture(GL_TEXTURE_EXTERNAL_OES, imported_texture);
glTexParameteri(GL_TEXTURE_EXTERNAL_OES, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_EDGE);
glTexParameteri(GL_TEXTURE_EXTERNAL_OES, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_EDGE);
glTexParameteri(GL_TEXTURE_EXTERNAL_OES, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
glTexParameteri(GL_TEXTURE_EXTERNAL_OES, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glEGLImageTargetTexture2DOES(GL_TEXTURE_EXTERNAL_OES, imported_image);
......
```

For a detailed description of the hbmem memory allocation API, see the [hbmem User Guide](02_hbmem/01_hbmem.md).

### Unbinding EGL from drm

Controlled via the environment variable `EGL_GBM_DISABLE_DRM`:

```c
// Default configuration: gbm is bound to drm
setenv("EGL_GBM_DISABLE_DRM", "0", 1);

// Unbind gbm from drm; gbm_create_device succeeds with any value passed
setenv("EGL_GBM_DISABLE_DRM", "1", 1);
gbm_device = gbm_create_device(-1);
```

## API Reference

### Standard APIs

The GPU supports the following 4 standard APIs; for detailed descriptions, refer to the Khronos website:

| Standard | Supported Versions | Website Link |
| --- | --- | --- |
| EGL | 1.5, 1.4, 1.3, 1.2, 1.1, 1.0 | [registry.khronos.org/EGL](https://registry.khronos.org/EGL/) |
| OpenGL ES | 3.2, 3.1, 3.0, 2.0 | [registry.khronos.org/OpenGL](https://registry.khronos.org/OpenGL/index_es.php) |
| OpenCL | 3.0, 2.2, 2.1, 2.0, 1.1, 1.0 | [registry.khronos.org/OpenCL](https://registry.khronos.org/OpenCL/) |
| Vulkan | 1.3, 1.2, 1.1, 1.0 | [registry.khronos.org/vulkan](https://registry.khronos.org/vulkan/) |

### Header File Description

When writing OpenGL ES, OpenCL, or Vulkan applications, header files of the related standard protocols are used. The folders containing these header files and brief folder descriptions are shown in the table below:

| Standard | Header File Folder | Folder Description |
| --- | --- | --- |
| EGL | `EGL` | Contains header files for all EGL versions |
| OpenGL ES | `GLES2` | Contains OpenGL ES 2.x related header files and OpenGL ES extension related header files |
| OpenGL ES | `GLES3` | Contains OpenGL ES 3.x related header files |
| OpenCL | `CL` | Contains OpenCL C-style header files |
| OpenCL | `CL_HPP` | Contains OpenCL CPP-style header files |
| GBM | `gbm` | Contains GBM header files |
| Vulkan | `vulkan` | Contains Vulkan header files |

Header file path for the sleep/wake load/unload APIs: `{sdk_dir}/hbre/gpu/inc/loader`.

### Dynamic Library Description

When writing OpenGL ES, OpenCL, or Vulkan applications, dynamic libraries of the related standards are used. The names of the relevant dynamic libraries are shown in the table below:

| Standard | Dynamic Library Name | Dynamic Library Description |
| --- | --- | --- |
| EGL | `libEGL.so` | EGL dynamic library |
| OpenGL ES | `libGLESv2.so` | OpenGL ES 2.x and OpenGL ES 3.x dynamic library |
| OpenCL | `libOpenCL.so` | OpenCL dynamic library |
| GBM | `libgbm.so` | GBM dynamic library |
| Vulkan | `libvulkan.so` | Vulkan ICD Loader dynamic library |

### Sleep/Wake API

The GPU supports sleep and wake. The following requirements apply before sleep and after wake:

- Before sleep, release all GPU resources (such as GBM device, EGL context, OpenCL mem, etc.).
- After releasing resources, call the unload API of the corresponding module.
- After wake, call the load API.

The load/unload APIs of each module are as follows (when a call succeeds, the API returns `0`; when a call fails, the API returns `-1`):

| Standard | load/unload API |
| --- | --- |
| GBM | `int hb_load_gbm(void);` / `int hb_unload_gbm(void);` |
| EGL | `int hb_load_egl(void);` / `int hb_unload_egl(void);` |
| OpenGL ES | `int hb_load_gles(void);` / `int hb_unload_gles(void);` |
| OpenCL | `int hb_load_cl(void);` / `int hb_unload_cl(void);` |

:::info Note

- Do not call any API of the related module during an unload API call.
- After calling the unload API, do not call any API of the related module.
- After calling the unload API, the corresponding load API must be called successfully before calling APIs of the related module.
- Do not call APIs of the related module during a load API call.
:::

### Standard Descriptions and Feature Overview

#### EGL

EGL is the interface between Khronos rendering APIs (such as OpenGL ES) and the underlying native platform window system. It can handle graphics context management, surface buffer binding, and rendering synchronization, helping to implement high-performance, accelerated 3D rendering.

##### Extension List

The following EGL 1.5 extensions are supported (for extension details, see [EGL Registry](https://registry.khronos.org/EGL/)):

- `EGL_EXT_client_extensions`
- `EGL_EXT_create_context_robustness`
- `EGL_EXT_image_dma_buf_import`
- `EGL_EXT_image_dma_buf_import_modifiers`
- `EGL_EXT_image_gl_colorspace`
- `EGL_EXT_pixel_format_float`
- `EGL_KHR_platform_gbm`
- `EGL_EXT_yuv_surface`
- `EGL_IMG_context_priority`
- `EGL_KHR_client_get_all_proc_addresses`
- `EGL_KHR_create_context`
- `EGL_KHR_fence_sync`
- `EGL_KHR_get_all_proc_addresses`
- `EGL_KHR_gl_colorspace`
- `EGL_KHR_gl_texture_2D_image`
- `EGL_KHR_gl_texture_3D_image`
- `EGL_KHR_gl_texture_cubemap_image`
- `EGL_KHR_gl_renderbuffer_image`
- `EGL_KHR_image`
- `EGL_KHR_image_base`
- `EGL_KHR_no_config_context`
- `EGL_KHR_partial_update`

##### Debugging Methods

With the debugging features provided by EGL, application developers can identify errors in their applications based on the debug feature output together with the EGL spec.

Each time an EGL API is called, the corresponding error state is recorded; `eglGetError` retrieves this error state (the current state can also be determined from the return value of the EGL API). All EGL versions support `eglGetError`. Example:

```c
void eglCheckError_(const char *file, int line);
#define eglCheckError() eglCheckError_(__FILE__, __LINE__)

void eglCheckError_(const char *file, int line)
{
        EGLint errorCode;
        while ((errorCode = eglGetError()) != EGL_SUCCESS)
        {
                std::string error;
                switch (errorCode)
                {
                        case EGL_NOT_INITIALIZED:          error = "EGL_NOT_INITIALIZED"; break;
                        case EGL_BAD_ACCESS:               error = "EGL_BAD_ACCESS"; break;
                        case EGL_BAD_ALLOC:                error = "EGL_BAD_ALLOC"; break;
                        case EGL_BAD_ATTRIBUTE:            error = "EGL_BAD_ATTRIBUTE"; break;
                        /* ...The remaining error code branches follow the same pattern; see the EGL spec */
                }
                std::cout << error << " | " << file << " (" << line << ")" << std::endl;
        }
}
```

#### OpenGL ES

OpenGL ES is a standard API for writing 3D graphics applications. It is divided into two versions:

- OpenGL ES 1.1 (not supported; listed here only to explain OpenGL ES version evolution)
- OpenGL ES 2.0, OpenGL ES 3.0, OpenGL ES 3.1, and OpenGL ES 3.2

The biggest difference between the two is whether the rendering pipeline is programmable. The following subsections briefly describe the features of each version.

##### OpenGL ES 1.1

OpenGL ES 1.1 is a subset of the OpenGL 1.5 standard and defines the rendering pipeline used on graphics hardware. Geometry transformation, lighting, and shading are all specified by selecting various predefined algorithms.

##### OpenGL ES 2.0

OpenGL ES 2.0 is a subset of the OpenGL 2.0 standard and defines a programmable rendering pipeline for programmable graphics hardware. Rendering applications need to specify two types of information:

- Geometry processing using vertex shaders.
- Pixel processing using fragment shaders.

Both types of shaders are written in the OpenGL ES Shading Language. To simplify the API, OpenGL ES 2.0 removed the fixed rendering pipeline from OpenGL ES 1.1; therefore, OpenGL ES 2.0 is not compatible with OpenGL ES 1.1.

###### Extension List

The following OpenGL ES 2.0 extensions are supported (for extension details, see [OpenGL ES Registry](https://registry.khronos.org/OpenGL/index_es.php)):

- `GL_ARM_mali_program_binary`
- `GL_ARM_mali_shader_binary`
- `GL_ARM_rgba8`
- `GL_ARM_shader_framebuffer_fetch`
- `GL_ARM_shader_framebuffer_fetch_depth_stencil`
- `GL_EXT_blend_minmax`
- `GL_EXT_color_buffer_half_float`
- `GL_EXT_clip_control`
- `GL_EXT_discard_framebuffer`
- `GL_EXT_disjoint_timer_query`
- `GL_EXT_draw_elements_base_vertex`
- `GL_EXT_fragment_shading_rate`
- `GL_EXT_fragment_shading_rate_attachment`
- `GL_EXT_fragment_shading_rate_primitive`
- `GL_EXT_multisampled_render_to_texture`
- `GL_EXT_multisampled_render_to_texture2`
- `GL_EXT_occlusion_query_boolean`
- `GL_EXT_polygon_offset_clamp`
- `GL_EXT_read_format_bgra`
- `GL_EXT_robustness`
- `GL_EXT_shader_framebuffer_fetch`
- `GL_EXT_shadow_samplers`
- `GL_EXT_sRGB`
- `GL_EXT_sRGB_write_control`
- `GL_EXT_texture_border_clamp`
- `GL_EXT_texture_filter_anisotropic`
- `GL_EXT_texture_format_BGRA8888`
- `GL_EXT_texture_rg`
- `GL_EXT_texture_storage`
- `GL_EXT_texture_type_2_10_10_10_REV`
- `GL_EXT_unpack_subimage`
- `GL_EXT_EGL_image_array`
- `GL_KHR_blend_equation_advanced`
- `GL_KHR_blend_equation_advanced_coherent`
- `GL_KHR_debug`
- `GL_KHR_robust_buffer_access_behavior`
- `GL_KHR_texture_compression_astc_hdr`
- `GL_KHR_texture_compression_astc_ldr`
- `GL_KHR_texture_compression_astc_sliced_3d`
- `GL_OES_compressed_ETC1_RGB8_texture`
- `GL_OES_compressed_paletted_texture`
- `GL_OES_depth_texture`
- `GL_OES_depth_texture_cube_map`
- `GL_OES_depth24`
- `GL_OES_draw_elements_base_vertex`
- `GL_OES_element_index_uint`
- `GL_OES_fbo_render_mipmap`
- `GL_OES_get_program_binary`
- `GL_OES_mapbuffer`
- `GL_OES_packed_depth_stencil`
- `GL_OES_required_internalformat`
- `GL_OES_rgb8_rgba8`
- `GL_OES_standard_derivatives`
- `GL_OES_surfaceless_context`
- `GL_OES_texture_3D`
- `GL_OES_texture_border_clamp`
- `GL_OES_texture_compression_astc`
- `GL_OES_texture_npot`
- `GL_OES_vertex_array_object`
- `GL_OES_vertex_half_float`
- `GL_OES_EGL_image`
- `GL_OES_EGL_image_external`
- `GL_OES_EGL_sync`

##### OpenGL ES 3.0

OpenGL ES 3.0 is backward compatible with OpenGL ES 2.0 and introduces OpenGL ES Shading Language 3.0. It includes the following features:

- More texture formats.
- 3D textures and 2D texture arrays.
- Transform feedback.
- Pixel buffers.
- Multiple render targets.
- Occlusion queries.
- Display synchronization.
- Sampler objects.
- Uniform buffers.

###### Extension List

The following OpenGL ES 3.0 extensions are supported:

- `GL_ARM_texture_unnormalized_coordinates`
- `GL_EXT_color_buffer_float`
- `GL_EXT_copy_image`
- `GL_EXT_draw_buffers_indexed`
- `GL_EXT_float_blend`
- `GL_EXT_protected_textures`
- `GL_EXT_shader_pixel_local_storage`
- `GL_EXT_texture_sRGB_R8`
- `GL_EXT_texture_sRGB_RG8`
- `GL_EXT_YUV_target`
- `GL_OES_draw_buffers_indexed`
- `GL_OES_sample_shading`
- `GL_OES_sample_variables`
- `GL_OES_shader_multisample_interpolation`
- `GL_OES_texture_float_linear`
- `GL_OES_EGL_image_external_essl3`
- `GL_OVR_multiview`
- `GL_OVR_multiview2`
- `GL_OVR_multiview_multisampled_render_to_texture`

##### OpenGL ES 3.1

OpenGL ES 3.1 is backward compatible with OpenGL ES 2.0 and OpenGL ES 3.0. OpenGL ES 3.1 introduces OpenGL ES Shading Language 3.1, including the following new features:

- Compute pipelines.
- Indirect rendering.
- Shader buffers.
- Multisampled textures.

###### Extension List

The following OpenGL ES 3.1 extensions are supported:

- `GL_EXT_buffer_storage`
- `GL_EXT_clear_texture`
- `GL_EXT_external_buffer`
- `GL_EXT_geometry_shader`
- `GL_EXT_gpu_shader5`
- `GL_EXT_primitive_bounding_box`
- `GL_EXT_shader_io_blocks`
- `GL_EXT_tessellation_shader`
- `GL_EXT_texture_buffer`
- `GL_EXT_texture_cube_map_array`
- `GL_KHR_robustness`
- `GL_OES_copy_image`
- `GL_OES_geometry_shader`
- `GL_OES_gpu_shader5`
- `GL_OES_primitive_bounding_box`
- `GL_OES_shader_image_atomic`
- `GL_OES_shader_io_blocks`
- `GL_OES_tessellation_shader`
- `GL_OES_texture_buffer`
- `GL_OES_texture_cube_map_array`
- `GL_OES_texture_stencil8`
- `GL_OES_texture_storage_multisample_2d_array`

##### OpenGL ES 3.2

OpenGL ES 3.2 is backward compatible with OpenGL ES 2.0, OpenGL ES 3.0, and OpenGL ES 3.1. OpenGL ES 3.2 introduces OpenGL ES Shading Language 3.2, including the following new features:

- Floating-point render targets.
- Per-sample shading.
- Per-attachment color blending.
- Geometry shaders.
- Tessellation shaders.

###### Extension List

The following OpenGL ES 3.2 extensions are supported:

- `GL_ARM_shader_core_properties`
- `GL_EXT_shader_non_constant_global_initializers`

##### Debugging Methods

Each OpenGL ES API call records the corresponding error state, which can be retrieved with `glGetError`. Example:

```c
GLenum glCheckError_(const char *file, int line);
#define glCheckError() glCheckError_(__FILE__, __LINE__)

GLenum glCheckError_(const char *file, int line)
{
    GLenum errorCode;
    while ((errorCode = glGetError()) != GL_NO_ERROR)
    {
        std::string error;
        switch (errorCode)
        {
            case GL_CONTEXT_LOST:                  error = "CONTEXT_LOST"; break;
            case GL_INVALID_ENUM:                  error = "INVALID_ENUM"; break;
            case GL_INVALID_VALUE:                 error = "INVALID_VALUE"; break;
            case GL_INVALID_OPERATION:             error = "INVALID_OPERATION"; break;
            case GL_STACK_OVERFLOW:                error = "STACK_OVERFLOW"; break;
            case GL_STACK_UNDERFLOW:               error = "STACK_UNDERFLOW"; break;
            case GL_OUT_OF_MEMORY:                 error = "OUT_OF_MEMORY"; break;
            case GL_INVALID_FRAMEBUFFER_OPERATION: error = "INVALID_FRAMEBUFFER_OPERATION"; break;
        }
        std::cout << error << " | " << file << " (" << line << ")" << std::endl;
    }
    return errorCode;
}
```

OpenGL ES 3.2 adds a debug output feature, which makes OpenGL ES application development more convenient; users can define custom callback functions for debug output. When an error occurs, the callback function is invoked and prints the relevant information. Example:

```c
/* This is the callback function */
void glDebugContexOutput(GLenum source,
                         GLenum type,
                         unsigned int id,
                         GLenum severity,
                         GLsizei length,
                         const char *glmessage,
                         const void *user_param)
{
        std::cout << "gles debug message:" << glmessage << std::endl;
}

glGetIntegerv(GL_CONTEXT_FLAGS, &flags);
if (flags & GL_CONTEXT_FLAG_DEBUG_BIT)
{
        glEnable(GL_DEBUG_OUTPUT);               // Enable the debug output feature
        glEnable(GL_DEBUG_OUTPUT_SYNCHRONOUS);
        glDebugMessageCallback(glDebugContexOutput, nullptr); // Set the callback function
        glDebugMessageControl(GL_DONT_CARE, GL_DONT_CARE, GL_DONT_CARE, 0, nullptr, GL_TRUE);
} else {
        std::cout << "Failed to set gles debug context!" << std::endl;
        return -INIT_FAILED;
}
```

#### OpenCL

OpenCL is one of the parallel computing standards. It can be applied to supercomputers, cloud servers, personal computers, mobile devices, and embedded platforms, enabling applications to process tasks and datasets in parallel.

##### Extension List

The following OpenCL extensions are supported (for extension details, see [OpenCL Registry](https://registry.khronos.org/OpenCL/)):

- `cl_arm_core_id`
- `cl_arm_controlled_kernel_termination`
- `cl_arm_import_memory`
- `cl_arm_import_memory_dma_buf`
- `cl_arm_import_memory_host`
- `cl_arm_import_memory_protected`
- `cl_arm_integer_dot_product_int8`
- `cl_arm_integer_dot_product_accumulate_int8`
- `cl_arm_integer_dot_product_accumulate_int16`
- `cl_arm_integer_dot_product_accumulate_saturate_int8`
- `cl_arm_job_slot_selection`
- `cl_arm_non_uniform_work_group_size`
- `cl_arm_printf`
- `cl_arm_protected_memory_allocation`
- `cl_arm_scheduling_controls`
- `cl_ext_cxx_for_opencl`
- `cl_ext_yuv_images`
- `cl_ext_image_drm_format_modifier`
- `cl_ext_image_from_buffer`
- `cl_ext_image_requirements_info`
- `cl_ext_image_tiling_control`
- `cl_khr_3d_image_writes`
- `cl_khr_byte_addressable_store`
- `cl_khr_create_command_queue`
- `cl_khr_command_buffer_mutable_dispatch`
- `cl_khr_depth_images`
- `cl_khr_device_uuid`
- `cl_khr_egl_image`
- `cl_khr_extended_bit_ops`
- `cl_khr_extended_versioning`
- `cl_khr_external_memory`
- `cl_khr_external_memory_dma_buf`
- `cl_khr_fp16`
- `cl_khr_global_int32_base_atomics`
- `cl_khr_global_int32_extended_atomics`
- `cl_khr_icd`
- `cl_khr_il_program`
- `cl_khr_image2d_from_buffer`
- `cl_khr_int64_base_atomics`
- `cl_khr_int64_extended_atomics`
- `cl_khr_integer_dot_product`
- `cl_khr_local_int32_base_atomics`
- `cl_khr_local_int32_extended_atomics`
- `cl_khr_priority_hints`
- `cl_khr_semaphore`
- `cl_khr_subgroups`
- `cl_khr_subgroup_extended_types`
- `cl_khr_suggested_local_work_size`

##### Debugging Methods

Applications can be debugged through OpenCL API return values or by throwing exceptions.

After calling an OpenCL API, the API returns an error code, from which the operating status can be determined. The following uses the C style as an example (the CPP style may differ, but the principle is the same):

```c
// Form 1: return the error code via an output pointer
cl_command_queue queue = clCreateCommandQueue(context, device_id, 0, &err);
if (err != CL_SUCCESS)
{
        print_error(errCodeResult, msg);
        return retValue;
}
// Form 2: return the error code via the return value
err = clEnqueueNDRangeKernel(queue, kernel[1], 2, NULL, threads, NULL, 0, NULL, NULL);
if (err != CL_SUCCESS)
{
        print_error(errCodeResult, msg);
        return retValue;
}
```

When using the C++ style API, exception throwing can be enabled via `CL_HPP_ENABLE_EXCEPTIONS`:

```c
// Enable exception throwing
#define CL_HPP_ENABLE_EXCEPTIONS
#include <CL/opencl.hpp>

try {
        // OpenCL business logic
}
// Catch exceptions
catch (const cl::Error& e) {
        std::cout << e.what() << ": Error code " << e.err() << std::endl;
}
```

#### Vulkan

Vulkan is one of the open standards for 3D graphics and computing. It has 3 characteristics: low-level, low-overhead, and cross-platform. Vulkan aims to address the shortcomings of OpenGL; its "low-level" characteristic means developers get more control over the GPU, and multi-threaded rendering is one of its important features.

:::info Tip

Vulkan applications can interact with the display in two ways: one is via the WSI Layer (currently not integrated), and the other is through self-implemented display interaction logic.
:::

##### Extension List

The following Vulkan extensions are supported (for extension details, see [Vulkan Registry](https://registry.khronos.org/vulkan/)):

- `VK_ARM_rasterization_order_attachment_access`
- `VK_EXT_rasterization_order_attachment_access`
- `VK_ARM_scheduling_controls`
- `VK_ARM_shader_core_builtins`
- `VK_ARM_shader_core_properties`
- `VK_EXT_border_color_swizzle`
- `VK_EXT_calibrated_timestamps`
- `VK_EXT_conservative_rasterization`
- `VK_EXT_custom_border_color`
- `VK_EXT_debug_utils`
- `VK_EXT_descriptor_indexing`
- `VK_EXT_device_fault`
- `VK_EXT_device_memory_report`
- `VK_EXT_depth_clamp_zero_one`
- `VK_EXT_depth_clip_enable`
- `VK_EXT_device_address_binding_report`
- `VK_EXT_extended_dynamic_state`
- `VK_EXT_extended_dynamic_state2`
- `VK_EXT_external_memory_acquire_unmodified`
- `VK_EXT_external_memory_dma_buf`
- `VK_EXT_fragment_density_map`
- `VK_EXT_fragment_density_map2`
- `VK_EXT_frame_boundary`
- `VK_EXT_global_priority`
- `VK_EXT_global_priority_query`
- `VK_EXT_host_query_reset`
- `VK_EXT_image_2d_view_of_3d`
- `VK_EXT_image_compression_control`
- `VK_EXT_image_robustness`
- `VK_EXT_index_type_uint8`
- `VK_EXT_inline_uniform_block`
- `VK_EXT_legacy_dithering`
- `VK_EXT_line_rasterization`
- `VK_EXT_load_store_op_none`
- `VK_EXT_multisampled_render_to_single_sampled`
- `VK_EXT_pipeline_creation_cache_control`
- `VK_EXT_pipeline_creation_feedback`
- `VK_EXT_pipeline_protected_access`
- `VK_EXT_pipeline_robustness`
- `VK_EXT_primitive_topology_list_restart`
- `VK_EXT_primitives_generated_query`
- `VK_EXT_private_data`
- `VK_EXT_sampler_filter_minmax`
- `VK_EXT_scalar_block_layout`
- `VK_EXT_separate_stencil_usage`
- `VK_EXT_shader_demote_to_helper_invocation`
- `VK_EXT_shader_image_atomic_int64`
- `VK_EXT_shader_subgroup_ballot`
- `VK_EXT_shader_subgroup_vote`
- `VK_EXT_shader_tile_image`
- `VK_EXT_subgroup_size_control`
- `VK_EXT_subpass_merge_feedback`
- `VK_EXT_texel_buffer_alignment`
- `VK_EXT_texture_compression_astc_hdr`
- `VK_EXT_transform_feedback`
- `VK_EXT_4444_formats`
- `VK_KHR_8bit_storage`
- `VK_KHR_16bit_storage`
- `VK_KHR_bind_memory2`
- `VK_KHR_cooperative_matrix`
- `VK_KHR_copy_commands2`
- `VK_KHR_create_renderpass2`
- `VK_KHR_dedicated_allocation`
- `VK_KHR_deferred_host_operations`
- `VK_KHR_depth_stencil_resolve`
- `VK_KHR_descriptor_update_template`
- `VK_KHR_device_group`
- `VK_KHR_device_group_creation`
- `VK_KHR_driver_properties`
- `VK_KHR_dynamic_rendering`
- `VK_KHR_external_fence`
- `VK_KHR_external_fence_capabilities`
- `VK_KHR_external_fence_fd`
- `VK_KHR_external_memory`
- `VK_KHR_external_memory_capabilities`
- `VK_KHR_external_memory_fd`
- `VK_KHR_external_semaphore`
- `VK_KHR_external_semaphore_capabilities`
- `VK_KHR_external_semaphore_fd`
- `VK_KHR_format_feature_flags2`
- `VK_KHR_fragment_shading_rate`
- `VK_KHR_get_memory_requirements2`
- `VK_KHR_get_physical_device_properties2`
- `VK_KHR_get_surface_capabilities2`
- `VK_KHR_global_priority`
- `VK_KHR_image_format_list`
- `VK_KHR_maintenance1`
- `VK_KHR_maintenance2`
- `VK_KHR_maintenance3`
- `VK_KHR_maintenance4`
- `VK_KHR_maintenance5`
- `VK_KHR_map_memory2`
- `VK_KHR_multiview`
- `VK_KHR_pipeline_library`
- `VK_KHR_relaxed_block_layout`
- `VK_KHR_sampler_mirror_clamp_to_edge`
- `VK_KHR_sampler_ycbcr_conversion`
- `VK_KHR_shader_atomic_int64`
- `VK_KHR_shader_draw_parameters`
- `VK_KHR_shader_float16_int8`
- `VK_KHR_shader_float_controls`
- `VK_KHR_shader_integer_dot_product`
- `VK_KHR_shader_terminate_invocation`
- `VK_KHR_spirv_1_4`
- `VK_KHR_storage_buffer_storage_class`
- `VK_KHR_uniform_buffer_standard_layout`
- `VK_KHR_variable_pointers`
- `VK_KHR_vulkan_memory_model`
- `VK_KHR_zero_initialize_workgroup_memory`

##### Debugging Methods

The Vulkan driver only performs minimal error checking internally; applications should take responsibility for using the API correctly. Any misuse of the Vulkan API may cause a crash, and without other tools it is difficult for application developers to locate the error.

`VK_LAYER_KHRONOS_validation` is a Vulkan layer implemented by Khronos. This layer can serve as a validation layer for Vulkan, providing error-checking assistance for using the Vulkan API. After the validation layer is enabled, Vulkan API usage errors are printed while the application is running. For detailed information, refer to [VK_LAYER_KHRONOS_validation](https://vulkan.lunarg.com/doc/view/latest/linux/khronos_validation_layer.html). Related to this is the `VK_EXT_debug_report` feature; for details, refer to [VK_EXT_debug_report](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VK_EXT_debug_report.html).

### GPU Driver Parameters

The GPU driver provides sysfs nodes for tuning performance-related parameters. These parameters generally keep their default values; change them only if specially required:

| Node | Default Value | Node Function |
| --- | --- | --- |
| `/sys/class/misc/mali0/device/js_ctx_scheduling_mode` | 0 | Determines the GPU task scheduling policy: `0` for priority policy; `1` for time-slice round-robin |
| `/sys/class/misc/mali0/device/js_scheduling_period` | 100（ms） | Determines the GPU task switching time |
