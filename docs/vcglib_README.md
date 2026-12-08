# VCGlib 模块导读

VCGlib 是 MeshLab 的核心几何处理库，本仓库以 git 子模块形式引用在 [src/vcglib](../src/vcglib)（上游 [cnr-isti-vclab/vcglib](https://github.com/cnr-isti-vclab/vcglib) 的 `devel` 分支）。本文面向本仓库读者，梳理它的目录结构、核心数据结构、算法家族，以及在 MeshLab 中的使用方式。

> 说明：本文档放在 `docs/` 而不是 `src/vcglib/` 内——子模块中的文件不属于父仓库，无法在本仓库提交；`src/vcglib/README.md` 是上游自述，两者不重复。

## 本文目录

- [1. 模块定位](#1-模块定位)
- [2. 目录结构](#2-目录结构)
- [3. 核心数据结构](#3-核心数据结构)
- [4. 算法家族](#4-算法家族)
- [5. IO 与渲染绑定（wrap）](#5-io-与渲染绑定wrap)
- [6. 在 MeshLab 中的使用](#6-在-meshlab-中的使用)
- [7. 学习路径](#7-学习路径)

## 1. 模块定位

MeshLab 的每一层网格、每一个滤镜背后的几何运算，最终都落在 VCGlib 上。它由与 MeshLab 同源的 ISTI Visual Computing Lab 维护，是一个以头文件为主的 C++ 模板库：上游自述 10 万+ 行代码、GPL 许可、无外部依赖（见 `src/vcglib/README.md`）。<span style="background-color: #40E0D0;">MeshLab 的「几何处理能力」本质上是 VCGlib 能力的插件化封装。</span>

对 MeshLab 而言 VCGlib 承担三件事：

- 定义网格的数据结构（顶点 / 面 / 边组件与 `TriMesh` 容器）；
- 提供几何算法（清理、细分、平滑、重网格化、采样、测地等 58 个算法头）；
- 绑定 IO 与渲染（`wrap/`：PLY / OBJ / STL 等格式、OpenGL 绘制、Embree 求交）。

## 2. 目录结构

<p align="center">
  <img src="../images/VCGlib_模块结构.png" alt="VCGlib 模块结构" width="100%">
</p>

<p align="center">顶层 6 个目录：vcg/（核心库）与 wrap/（IO 与渲染绑定）参与 MeshLab 构建；vcg/ 下 6 个子包 2×3 排布——simplex（组件）、complex（TriMesh + 算法★）、container、space、math、connectors；wrap 与 MeshLab 侧（src/common）之间是「依赖 + include 头文件」两条虚线</p>

顶层目录一览：

| 目录 | 说明 |
|---|---|
| `apps/` | 示例与测试程序，不参与 MeshLab 构建 |
| `docs/` | doxygen 文档脚本 |
| `eigenlib/` | 内置 Eigen 线性代数后端，构建期一并编译 |
| `img/` | 图像读写 |
| `vcg/` | 核心库（6 个子包，共 234 个头文件） |
| `wrap/` | IO 与渲染绑定（见第 5 节） |

`vcg/` 六个子包：

| 子包 | 内容 | 关键位置 |
|---|---|---|
| `simplex/` | vertex / face / edge / tetrahedron 的组件定义；`vector_ocf` 动态属性容器 | `simplex/vertex/component_ocf.h` |
| `complex/` | `TriMesh` 聚合容器、58 个算法头、`update/` 拓扑更新 | `complex/base.h:178` |
| `container/` | `vector_occ` 等底层占用容器——OCF 的内存底座 | `container/vector_occ.h` |
| `space/` | Point / Box / Line / Color 类型，距离、求交、拟合 | `space/distance3.h`、`fitting3.h` |
| `math/` | Matrix44、Quaternion、Quadric、Camera / Shot、Histogram | `math/camera.h`、`shot.h` |
| `connectors/` | 半边组件，多边形 / 流形遍历用 | `connectors/hedge.h`、`halfedge_pos.h` |

## 3. 核心数据结构

<p align="center">
  <img src="../images/VCGlib_数据结构与算法.png" alt="VCGlib 数据结构与算法" width="100%">
</p>

<p align="center">左列泛型层：space 基础类型 → simplex 组件拼装 → TriMesh 聚合（base.h:178）→ tri:: 算法家族；右列实例层：CVertexO / CFaceO → CMeshO（cmesh.h:126-128）→ 插件静态调用（cleanfilter.cpp:587）；两条链由「实例化 / 继承 / 静态调用」三条虚线缝合</p>

VCGlib 的数据结构是**组件化拼装**的：顶点和面不是固定类，而是由位置、邻接、颜色、法线等组件按需组合；`vector_ocf` 容器为这些组件提供按需分配的存储。`vcg::tri::TriMesh<VertexType, FaceType>`（`complex/base.h:178`）再把顶点容器与面容器聚合为一个网格类型。

<span style="background-color: #40E0D0;">VCGlib 本身不定义任何具体网格类型——具体类型全部由使用方在编译期拼装。</span>MeshLab 在 `src/common/ml_document/cmesh.h:126-128` 完成这件事：

```cpp
class CMeshO : public vcg::tri::TriMesh<vertex::vector_ocf<CVertexO>, face::vector_ocf<CFaceO>>
```

即：顶点类型 `CVertexO`、面类型 `CFaceO` 选定了 float 坐标 + OCF 动态属性（质量 / 法线 / 颜色 / 邻接）这组组件，一个 `CMeshO` 对象就是 MeshLab 文档中的一层网格。

## 4. 算法家族

几何算法集中在 `vcg/complex/algorithms/`，共 58 个头文件，全部以 `tri::算法<MeshType>::函数` 的静态模板形式调用，操作数就是一个 `TriMesh` 实例。代表性头文件：

| 头文件 | 能力 |
|---|---|
| `clean.h` | 清理：去重复顶点、删除孤立 / 退化元素 |
| `refine.h`（及 `refine_loop.h`、`refine_catmullclark.h`、`refine_doosabin.h`） | 网格细化与细分曲面 |
| `smooth.h`、`implicit_smooth.h` | 平滑与 fairing |
| `isotropic_remeshing.h` | 各向同性重网格化 |
| `hole.h` | 孔洞填充 |
| `geodesic.h`、`geodesic_heat.h` | 测地距离计算 |
| `point_sampling.h`、`clustering.h`、`occupancy_grid.h` | 采样与空间聚合 |
| `voronoi_processing.h` 等 | Voronoi 处理与重网格 |
| `stat.h`、`inertia.h` | 统计与惯性量 |
| `intersection.h`、`closest.h` | 求交与最近点查询 |

调用方只管把网格类型代入模板，例如 MeshLab 清理滤镜中的（`src/meshlabplugins/filter_clean/cleanfilter.cpp:587`）：

```cpp
tri::Clean<CMeshO>::RemoveDuplicateVertex(m.cm, /*...*/);
```

编译期完成类型代入，无虚函数开销。拓扑遍历依赖 `tri::UpdateTopology`（`complex/update/`）预先构建的 FF / VF 邻接，算法由此获得随机遍历能力。

## 5. IO 与渲染绑定（wrap）

`wrap/` 是 VCGlib 与外部世界的绑定层，依赖 `vcg/`：

| 模块 | 说明 |
|---|---|
| `io_trimesh` | 三角网格导入导出统一入口（PLY / OBJ / STL / OFF 等） |
| `ply`、`nanoply` | PLY 底层读写 |
| `openfbx`、`dae` | OBJ（OpenFBX）与 Collada 导入 |
| `io_edgemesh`、`io_tetramesh` | 边网格 / 四面体网格 IO |
| `gl`、`glw` | OpenGL 绘制（FBO / shader / 绘制调用）与 RAII GL 包装 |
| `embree` | Intel Embree 加速求交 |
| `qt`、`system`、`img`、`gcache` | Qt 集成、系统工具、图像、缓存 |
| `bmt`、`mt`、`minpack`、`newuoa`、`tsai`、`opensg`、`igl`、`gui` 等 | 其他内嵌第三方与辅助绑定 |

MeshLab 的各 `io_*` 插件即构建在 `wrap/io_trimesh` 与其格式子模块之上。

## 6. 在 MeshLab 中的使用

- **类型接入**：`CVertexO` / `CFaceO` / `CMeshO` 在 `src/common/ml_document/cmesh.h` 中定义（126-128 行），MeshLab 全部网格数据结构都建立在这个类型上。
- **算法调用**：75 个插件目录中 39 个直接 include `vcg/complex/algorithms/` 下的算法头，在当前层 `m.cm` 上静态调用；另有 51 个插件直接 include `vcg/` 各头文件。
- **构建接入**：CMake 把子模块头文件路径加入 include 链，`eigenlib/` 一并提供线性代数后端。

<span style="background-color: #40E0D0;">注意：src/vcglib 是 git 子模块，改动其中代码需要在子模块内单独提交并推送到自己的 fork；父仓库只记录指向的 commit。</span>同步上游更新时 `git submodule update --init --recursive` 不能省略，完整流程见根 [README 第 5 节](../README.md#5-从上游同步到开发分支)。

## 7. 学习路径

按依赖顺序阅读：

1. `space/`：Point3、Box3 等基础取值类型；
2. `simplex/vertex/component*.h`：看懂「顶点 = 组件拼装」；
3. `complex/base.h`：`TriMesh` 如何聚合顶点与面容器；
4. `complex/algorithms/clean.h`：挑一个算法（如 `RemoveDuplicateVertex`）读实现；
5. `wrap/io_trimesh/`：看一种格式（PLY）如何进出网格；
6. 回到 MeshLab 侧 `src/common/ml_document/cmesh.h` 与任一滤镜插件，串起完整链路。

配套文档：GPU 计算路径分析见 [GPU几何处理算法分析.md](../GPU几何处理算法分析.md)；整体架构四图见根 [README 第 6 节](../README.md#6-架构与代码导读)。上游资料：`src/vcglib/README.md` 与 [www.vcglib.net](http://www.vcglib.net)。
