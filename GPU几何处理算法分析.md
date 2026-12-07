# GPU 几何处理算法分析

对 MeshLab 源码（本仓库，分支 `develop_tora`，与上游一致）中 GPU 计算功能的只读源码分析：梳理哪些几何处理算法真正用到了 GPU 计算、各自的 GPU 技术与代码入口，供 GPU 编程学习定位。所有结论给出 `文件:行号` 证据；分类图见 [GPU 计算路径图](./images/MeshLab_GPU计算路径.png)（图源 [diagrams/MeshLab_GPU计算路径.drawio](./diagrams/MeshLab_GPU计算路径.drawio)）。

## 本文目录

- [1. 核心结论](#1-核心结论)
- [2. 用了 GPU 计算的几何处理算法](#2-用了-gpu-计算的几何处理算法)
  - [2.1. filter_sdfgpu SDF 深度复杂度与遮蔽度](#21-filter_sdfgpu-sdf-深度复杂度与遮蔽度)
  - [2.2. filter_ao 环境光遮蔽](#22-filter_ao-环境光遮蔽)
  - [2.3. filter_img_patch_param 阴影图可见性与纹理颜色校正](#23-filter_img_patch_param-阴影图可见性与纹理颜色校正)
  - [2.4. filter_texture_defragmentation 纹理图集重排](#24-filter_texture_defragmentation-纹理图集重排)
  - [2.5. filter_color_projection 与互信息配准系列](#25-filter_color_projection-与互信息配准系列)
  - [2.6. filter_sample_gpu 官方教学模板](#26-filter_sample_gpu-官方教学模板)
- [3. 框架机制 filter 如何获得 GL 上下文](#3-框架机制-filter-如何获得-gl-上下文)
- [4. 仅渲染用途的 GPU 使用](#4-仅渲染用途的-gpu-使用)
- [5. CUDA 与 OpenCL 排查结论](#5-cuda-与-opencl-排查结论)
- [6. 硬件与驱动要求](#6-硬件与驱动要求)
- [7. 学习路径建议](#7-学习路径建议)

## 1. 核心结论

- <span style="background-color: #40E0D0;">仓库构建目标中没有任何 CUDA 或 OpenCL 代码，也没有 compute shader；全部 GPU 计算通过 OpenGL + GLSL（vertex/fragment shader）+ FBO 实现</span>，shader 停留在 `#version 120` profile（证据见第 5、6 节）。
- 真正用 GPU 做几何计算的算法共 4 个 filter（另有 3 个混合式），可归为三类求交密集问题：<span style="background-color: #40E0D0;">射线求交（SDF，depth peeling）、多视角可见性聚合（环境光遮蔽）、阴影图可见性与纹理校正（shadow mapping + push-pull）</span>。
- 共同模式：把「射线求交 / 可见性 / 图层剥离」转成**屏幕空间光栅化**——GPU 把网格渲染进 FBO（离屏帧缓冲），再用 `glReadPixels` 把浮点结果回读，写入顶点质量或纹理。这是没有 compute shader 时代做 GPU 通用计算的经典套路（GPGPU）。
- GPU 使用点共 15 处（按模块计）：7 个 filter 类 + 8 个渲染/交互类；后者不修改网格数据，不属于几何处理（见第 4 节）。

## 2. 用了 GPU 计算的几何处理算法

以下 filter 全部声明 `requiresGLContext()`（接口定义 `src/common/plugins/interfaces/filter_plugin.h:141`），在框架提供的插件专属离屏 GL 上下文中运行。

### 2.1. filter_sdfgpu SDF 深度复杂度与遮蔽度

- **功能**：Shape Diameter Function（形状直径函数）、Depth complexity（深度复杂度）、Volumetric obscurance（体积遮蔽度），结果写入顶点质量。
- **GPU 做法**：多层 FBO **depth peeling**（深度剥离）完成射线-网格求交——每遍 shader 剥离一层表面、记录交点距离，逐层累积；`glReadPixels` 回读 RGBA 浮点结果。射线求交这一步完全由 GPU 光栅化并行完成，CPU 只做剥离调度与后处理。
- **学习点**：depth peeling 是多层透明度/射线求交的经典 GPU 技术，本插件代码完整、无多余依赖，适合作为第一个精读对象。
- **证据**：`filter_sdfgpu.cpp:332-335`（多层 FBO 分配）、`:387,639-682,871`（三个 GLSL program 的 `glUseProgram`）、`:776-991`（`glReadPixels` 浮点回读）、`shaders/shaderDepthPeeling.fs`；`CMakeLists.txt:4-9`（编入复用 render_radiance_scaling 的 `gpuProgram/framebufferObject/gpuShader` 封装类）。

### 2.2. filter_ao 环境光遮蔽

- **功能**：Ambient Occlusion——128 个视角渲染深度图，聚合逐点可见性，写入顶点质量并计算 `BentNormal` 顶点属性。
- **GPU 做法**：FBO + GLSL fragment shader 做可见性聚合；FP32 混合依赖 `GL_EXT_gpu_shader4`（注释明言 "Only DX10-grade cards"）。`useGPU` 参数默认 false，有完整 CPU 回退路径，可对照学习同一算法的 GPU/CPU 两种实现。
- **证据**：`filter_ao.cpp:455-475`（扩展检查）、`:540-573`（depth FBO 与多颜色附件 result FBO）、`:772,812`（汇聚 pass `glUseProgram`）、`:911-933`（手工 `glCreateShader/glCompileShader`）、`:827,863,899`（回读）；shader 源码在 Qt 资源 `:/AmbientOcclusion/shaders/ambient_occlusion*`。

### 2.3. filter_img_patch_param 阴影图可见性与纹理颜色校正

- **功能**：网格-照片配准后的纹理处理：顶点可见性检测（shadow map）、纹理颜色 push-pull 校正、可见集计算。
- **GPU 做法**：基于 vcglib 的 `wrap/glw` RAII 库 + 内嵌 GLSL + FBO。可见性检测：把网格按相机渲染成 shadow map，fragment shader 输出 `V_VISIBLE/V_BACKFACE/V_UNDEFINED` 判定后回读；纹理校正：Push-Pull 四个 GLSL program（init/push/pull/combine）逐层下采样-上采样填补空洞。
- **学习点**：shadow mapping 从「渲染效果」变成「几何查询工具」的用法；glw 的现代 RAII 封装风格。
- **证据**：`VisibilityCheck.cpp:331-332,389-437,583`、`TexturePainter.cpp:156-164`（Push-Pull 四 program 与逐层纹理操作）。

### 2.4. filter_texture_defragmentation 纹理图集重排

- **功能**：纹理图集去碎片化——把旧图集里的三角形按新布局重新渲染进新纹理。
- **GPU 做法**：本仓库里**最接近现代 OpenGL 写法**的一个：VAO + FBO + `glFramebufferTexture`（完整 4.x 风格管线）+ `CompileShaders`，结果 `glReadPixels` 回读写入 QImage。
- **证据**：`filter_texture_defragmentation/TextureDefragmentation/src/texture_rendering.cpp:169-245,318`。

### 2.5. filter_color_projection 与互信息配准系列

这两个（组）插件属于**混合式**：GPU 负责把网格按相机位姿渲染成通道图像（成像/采样），后续几何计算在 CPU。

- **filter_color_projection**（顶点取色）：各相机视角的光栅化成像用内联 GLSL（FLAT/NORMAL/COLOR 三个 program）+ `QGLFramebufferObject`，回读 color+depth 后，逐顶点深度比较、颜色合成、push-pull 填洞全在 CPU（`pushpull.h`）。证据：`render_helper.cpp:125-131,198-201,293-294`、`filter_color_projection.cpp:329-340,825-839`。
- **filter_mutualinfo / filter_mutualglobal / edit_mutualcorrs**（photometric 配准）：三插件各持一份相同的 `AlignSet` 代码；GPU 用 6 个内联 GLSL program（COLOR/NORMALMAP/COMBINE/SPECULAR/SILHOUETTE/SPECAMB）渲染通道图像并回读，互信息计算与优化求解在 CPU（`mutual.cpp`、`levmarmethods.cpp`、`solver.cpp`）。证据：`filter_mutualinfo/alignset.cpp:44-62,165-168,252-290`。

### 2.6. filter_sample_gpu 官方教学模板

- **功能**：官方自述 "Small useless filter"——不是真算法，而是**演示「如何在 filter 内使用 GL 渲染上下文」的最小样板**：`glw` 创建 renderbuffer/texture/framebuffer，`GLW_STRINGIFY` 内嵌 Lambert vertex/fragment shader，渲染后销毁。
- **证据**：`filter_sample_gpu.cpp:79-88`（`requiresGLContext` 声明）、`:199-217`（内嵌 shader 源码）。
- <span style="background-color: #40E0D0;">学「filter 里用 GPU」的框架接入方式，从这个插件开始最省力</span>。

## 3. 框架机制 filter 如何获得 GL 上下文

- **声明**：filter 重写 `requiresGLContext()` 返回 true（`filter_plugin.h:141`）。当前声明者共 8 个：filter_ao、filter_color_projection、filter_img_patch_param、filter_mutualglobal、filter_mutualinfo、filter_sample_gpu、filter_sdfgpu、filter_texture_defragmentation。
- **上下文供给**：`src/common/ml_shared_data_context/ml_plugin_gl_context.{h,cpp}` 的 `MLPluginGLContext` 为插件创建专属离屏 GL 上下文；`MLSceneGLSharedDataContext` 管理全场景多视口共享的 VBO 渲染数据。
- **扩展初始化**：`src/common/GLExtensionsManager.{h,cpp}` 统一封装 GLEW（`glewExperimental = GL_TRUE`，`GLExtensionsManager.cpp:25-70`）。
- **可复用封装类**：`render_radiance_scaling/gpuProgram.{h,cpp}`、`gpuShader.{h,cpp}`、`framebufferObject.{h,cpp}`、`texture2D.h`（被 filter_sdfgpu 跨插件复用，见 2.1）；vcglib `wrap/glw/` 的 RAII 风格 GL 对象包装（glw.h，被 filter_img_patch_param、filter_sample_gpu、decorate_raster_proj 使用）。

## 4. 仅渲染用途的 GPU 使用

以下使用点【已核实】**只做显示与交互，不修改网格数据**，学习时应与几何处理区分：

| 模块 | GPU 内容 | 性质 |
|---|---|---|
| `src/meshlab/glarea.cpp:480,482-546` | 主渲染管线：VBO 绘制（MLSceneGLSharedDataContext 管理缓冲）+ 可挂载 RenderPlugin shader | 每帧显示 |
| `render_gdp`（meshrender.cpp:68-131） | 加载 `resources/shaders/*.gdp` 外部 GLSL 定义（Cook-Torrance、gooch、glass、envmap 等） | 非真实感渲染 |
| `render_radiance_scaling`（radianceScalingRenderer.cpp:196-203,262） | `GPUProgram` 两遍渲染做凹凸感知的 radiance scaling 视觉增强 | 渲染效果 |
| `decorate_shadow`（ssao.cpp:55-79、shadow_mapping.cpp、variance_shadow_mapping*.cpp） | SSAO（normal map/ssao/blur 三 program）+ Shadow Mapping + Variance Shadow Mapping | **屏幕空间视觉效果；名字里有 AO 但与 filter_ao 完全无关** |
| `decorate_base`（decorate_base.cpp:750-755） | `QGLShaderProgram` 加载 `:/decorate/contour.vert/.frag` 画质量等值线 | 显示 |
| `decorate_raster_proj`（decorate_raster_proj.h:69-108） | glw 上下文 + shadow map shader，实时把栅格照片投影显示到网格 | 显示 |
| `edit_paint`（edit_paint.cpp:268,522,733-734） | `glReadPixels` 读深度/颜色缓冲定位笔刷落点 | 交互拾取 |
| `src/common/ml_selection_buffers.cpp:78-135` | 选中顶点/面打包上传 VBO 绘制高亮 | 显示 |

vcglib 侧（`src/vcglib/`）的 GPU 代码同为渲染辅助：`wrap/glw/`（RAII 包装）、`wrap/gl/` 的 BO manager（主渲染核心，`gl_mesh_attributes_multi_viewer_bo_manager.h:329,747,1917`）、`wrap/gl/splatting_apss/`（APSS GPU splatting 渲染器，**代码完整但本仓库无任何插件接线**，想学 GPU splatting 可单独读它）。

## 5. CUDA 与 OpenCL 排查结论

- 关键词 `cuda|CUDA|nvcc|__global__|__device__` 全仓命中仅两类：`src/vcglib/eigenlib/`（Eigen 自带的 GPU/SYCL 张量模板与 `.cu` 测试，vendored 第三方，构建未启用 CUDA 语言）；`unsupported/plugins_unsupported/external/GotoBLAS2/common*.h:185` 的 `#ifndef __CUDACC__` 宏保护（假阳性）。
- `OpenCL|clCreate|cl_kernel|cl_mem` 仅命中 eigenlib 的 SYCL 测试文件，与 MeshLab 无关。
- `GL_COMPUTE_SHADER` 在 `src/` 内仅出现在 external/glew 头文件的定义里，无使用。

## 6. 硬件与驱动要求

- 各 filter 用 `glewIsSupported` 检查扩展：`GL_ARB/EXT_vertex_shader + fragment_shader`（filter_sdfgpu.cpp:296-298、render_helper.cpp:74-75）、`GL_EXT_gpu_shader4`（filter_ao.cpp:475，FP32 混合需 DX10 级显卡）。
- GPU 计算相关 shader 全部为 `#version 120` + `GL_EXT_gpu_shader4`（如 `render_radiance_scaling/shaders/02_rs.fs:1-2`）。
- 兜底机制：`src/use_cpu_opengl/` 是 Windows 专用辅助程序，驱动不支持新版 OpenGL 导致 `glewInit()` 失败时，把 Mesa 软件实现 `opengl32sw.dll` 换名为 `opengl32.dll` 强制 MeshLab 跑 CPU OpenGL。
- 上下文格式：`src/meshlab/main.cpp:72-73` 请求 8 位 alpha 的 `QGLFormat`，未显式请求 OpenGL 版本（兼容 profile 由 Qt 默认决定）。

## 7. 学习路径建议

按由易到难、由框架到算法排序：

1. **框架接入**：`filter_sample_gpu`（最小 GPU filter 样板）→ `MLPluginGLContext`（离屏上下文从哪来）。
2. **经典 GPGPU 算法**：`filter_sdfgpu`（depth peeling 射线求交）→ `filter_ao`（多 pass 可见性聚合 + FP32 混合，且有 CPU 对照实现）。
3. **纹理管线**：`filter_img_patch_param`（shadow map 当查询工具 + push-pull）→ `filter_texture_defragmentation`（VAO/FBO 4.x 风格，最接近现代写法）。
4. **渲染后处理**：`decorate_shadow`（SSAO、Shadow Mapping、VSM）、`render_radiance_scaling`（两遍 GPUProgram）。
5. **扩展阅读**：vcglib `wrap/gl/splatting_apss`（未接线的 GPU splatting 渲染器）。

注意：本仓库的 GPU 编程模型是 GL 2.x 时代的 GLSL + FBO 回读（GPGPU 套路），<span style="background-color: #40E0D0;">想学 compute shader / CUDA 需另找教材，MeshLab 中没有现成范例</span>。
