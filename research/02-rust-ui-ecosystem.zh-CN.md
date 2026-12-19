# 02 — Rust UI 生态与共享基础设施调研（2025–2026）

> 本文为 [02-rust-ui-ecosystem.md](02-rust-ui-ecosystem.md) 的中文翻译，内容以英文原文为准。

## 执行摘要

- **Rust UI 生态已经清晰地分成了共享的底层基础和各自分化的上层范式。** 在彼此竞争的框架之间，文本、布局、几何和无障碍已经收敛到同一批 crate：`taffy`（布局）、`parley` + `fontique` + `harfrust` + `skrifa`（文本发现、整形、度量/轮廓）、`kurbo` + `peniko` + `color`（2D 几何与样式）以及 `accesskit`（平台无障碍）。就连 `egui` 0.37 也把 `epaint` 迁移到了 `fontique` + `harfrust` + `skrifa` + `vello_cpu` 之上（`egui/crates/epaint/Cargo.toml:88-100`）。
- **Linebender 把 Vello 从纯计算着色器路线转向 Sparse Strips（`vello_cpu` + `vello_gpu`）。** 2026 年，最初的计算着色器渲染器（`vello` 0.8.0，26k+ 行 WGSL/Rust）被移入 `research/vello_research/`（`vello/ARCHITECTURE.md:5-31`）。当前的生产路径是 **Sparse Strips**（`vello_common` 0.3、`vello_cpu` 0.3 和 `vello_gpu` 0.3——由 `vello_hybrid` 于 2026-10-02 更名而来，见 `vello/vello_gpu/CHANGELOG.md:9-19`）：它在 CPU 上借助 `fearless_simd` 把路径切成 4×N 的条带（strip）区间，再通过多线程 SIMD CPU 管线或通用的顶点/片段着色器 GPU 管线完成光栅化与合成（包括 WebGL2，以及计算着色器会遇到驱动 bug 和内存限制的分块式（tile-based）移动 GPU）。
- **Makepad 2.0（`dev` 分支，2026）是与 Rune 的实时调参和智能体驱动论点最相关的先例。** Makepad 用 **Splash（`script_mod!`）** 取代了旧的 `live_design!` 宏，这是一个响应式字节码虚拟机（`makepad-script`，`makepad/platform/script/Cargo.toml:1-12`），其代码块直接从磁盘上的 `.rs` 源文件中热提取，无需重新编译（`makepad/platform/src/live_reload.rs:144-179`）。它还内置了 HTTP `--remote` 智能体控制协议（`/snap`、`/g`、`/gseq`、`/click`、`if_user_seq`，见 `makepad/platform/src/remote.rs:1-42`、`makepad/docs/agents/app-remote.md:1-120`），一个会把布局修改写回 Rust 源码行的可视化实时 `/tweak` 检查器（`makepad/widgets/families/tweaker/src/tweaker.rs:1-50`），一个让大号字形保持清晰的 GPU **Slug** 二次贝塞尔文本渲染器（`makepad/draw/src/text/slug_atlas.rs:1-45`），以及惯性/弹簧滚动物理（`makepad/widgets/src/scroll_motion.rs:1-40`）。
- **GPUI v0.2 和 `gpui-component`（`gpui-kit` 0.8）证明了：对桌面应用来说，定制的 2D UI Uber-shader 优于通用矢量渲染器，但原生 GPUI 缺少好用的上层原语。** GPUI 在单个可批处理的 GPU pass 中渲染一小组固定的 UI 原语（`Quad`、`Shadow`、`Path`、`Underline`、`MonochromeSprite`、`PolychromeSprite`）（`zed/crates/gpui/src/scene.rs:1-120`），并加入了 `subsecond` 热重载（`zed/crates/gpui/Cargo.toml:50-56`）。Longbridge 的 `gpui-kit`（`gpui-base` + `gpui-component` + `gpui-shell`）补上了缺失的 75+ 个无障碍控件、无头 UI 集成测试，以及经过验证的 AI 编码范例（`gpui-component/README.md:13-51`、`gpui-component/docs/ARCHITECTURE.md:18-48`）。
- **Dioxus 0.7 / Blitz 0.3 和 Subsecond 改变了 Rust 的迭代速度曲线。** `subsecond` 二进制热补丁现已嵌入 Dioxus（`dioxus/packages/devtools/Cargo.toml:19`）、GPUI（`zed/crates/gpui/Cargo.toml:55`）和 Freya（`freya/crates/freya-core/Cargo.toml:62`），可以在不丢失状态的情况下实现亚秒级的 Rust 视图函数补丁。与此同时，`dioxus-native` 通过 Servo 的 `stylo` + `taffy` + `parley` + `anyrender`（`vello_hybrid`/`vello_cpu`/`skia`）原生渲染 HTML/CSS，不需要 WebView（`dioxus/packages/native/Cargo.toml:13-88`）。
- **Iced 0.14 / 0.15-dev 的运行时和开发者工具趋于成熟（`comet`、`iced_test`、`lilt` 动画、`cargo-hot`），而 Slint 1.19 加入了内嵌 MCP 服务器（`SLINT_MCP_PORT`）。** 但是 Iced 的 `iced` master 上仍没有合入上游的 `accesskit` 支持（`iced/Cargo.toml:25-94`），而 Slint 的 `.slint` DSL 把应用逻辑拆在两种语言里，并且采用 GPLv3/商业双许可（`slint/Cargo.toml:83`）。
- **动画、音频和多感官的打磨，在几乎所有 Rust UI crate 里仍是三等公民。** 只有 Makepad（`Animator` + 着色器驱动的状态轨道 + `scroll_motion.rs`）、Iced（基于 `lilt` 0.8 的 `iced_core::animation::Animation`）、GPUI（逐帧插值的 `AnimationElement`）和 Floem（响应式关键帧/弹簧过渡）提供了内置的动画原语——而且没有一个把可中断的 2D/3D 弹簧速度、布局过渡的 FLIP 变形或程序化 UI 音频合成当作核心原语。
- **对 Rune 的明确建议：** **不要**自己写字体解析器、整形器、bidi/换行器、CSS Flexbox/Grid 求解器或操作系统无障碍桥接。依赖 **`taffy`**、**`parley`**（它会带来 **`fontique`**、**`harfrust`**、**`skrifa`**、**`read-fonts`** 和 **`icu4x`**）、**`kurbo`**、**`peniko`**、**`color`** 和 **`accesskit`**。只在复杂的任意 SVG/矢量路径层使用 **`vello_cpu` / `vello_gpu`**（`AnyRender` 式的逃生通道），而 Rune 的**主 UI 合成器以及定制的 SDF/box-shadow/材质/弹簧动画 quad 管线则直接建立在 `wgpu` 之上**（GPUI / Makepad 的模式），同时配上一层 **Splash/Knobs 式的可热调参数 + 智能体检查层**。

---

## 1. Linebender 技术栈（`Xilem`、`Masonry`、`Vello`、`Parley`、`Fontations`、`HarfRust`、`AccessKit`、`Kurbo`、`Peniko`）

2026 年第一季度，Linebender 的核心作者 Raph Levien 和 Daniel McNab 加入了 Canva，同时继续负责 Linebender 技术栈的开源维护。到 2026 年 10 月，Linebender 的模块化 crate 已成为 Rust UI 生态下半部分事实上的标准。

### 1.1 `Xilem`（0.4.0）与 `Masonry`（0.4.0）
- **架构与状态模型：** Linebender 把响应式视图树（`xilem_core` / `xilem_masonry`）与保留式控件树（`masonry_core` / `masonry`）分开（`xilem/ARCHITECTURE.md:1-60`）。
  - **`xilem_core::View`**（`xilem/xilem_core/src/view.rs:53-103`）是一个轻量、静态类型、短生命周期的描述，以 `(State, Action, Context)` 为参数，带有两个关联类型——`type Element: ViewElement` 和 `type ViewState`——以及四个核心方法：`build`、`rebuild(prev, view_state, ctx, element, app_state)`、`teardown` 和 `message`。由于控件序列被类型化为实现了 `ViewSequence` 的嵌套元组，树的 diff 在编译期静态单态化，对未变化的子树（`memoize`）没有堆分配，也没有动态分发。
  - **`masonry_core::core::Widget`**（`xilem/masonry_core/src/core/widget.rs:140-260`）是保留式、可变的对象层，存放在 `WidgetPod` 中，用带代数的 `WidgetId(NonZeroU64)` 句柄（`widget.rs:42`）引用。控件会经历明确的生命周期 pass：`on_pointer_event`、`on_text_event`、`on_access_event`、`on_anim_frame`、`update`、`measure`、`layout`、`compose`、`paint` 和 `accessibility`（`widget.rs:115-123`）。
- **渲染器方案：** 在 2026 年（`v0.4.0`），Masonry 引入 `imaging` 绘制器抽象（`xilem/Cargo.toml:98-103`、`masonry_core/src/core/widget.rs:20`），不再硬编码 `vello`，使 Masonry 窗口可以通过 `imaging_vello`、`imaging_vello_hybrid`、`imaging_vello_cpu` 或 `imaging_skia` 渲染。
- **布局：** Masonry 0.4 用明确的 `measure` + `layout` + `compose` pass 取代了旧的 Druid 盒约束（`widget.rs:121`）。独立的 `compose` pass 让滚动/变换更新可以重新定位子节点，而无需重跑布局。
- **无障碍与测试：** 一等公民级的 `accesskit` 0.24 集成（`xilem/Cargo.toml:90`）。每个控件都实现 `accessibility(&mut self, ctx: &mut AccessCtx, props: &PropertiesRef, node: &mut accesskit::Node)`（`widget.rs:122`）。`masonry_testing` 提供无头测试框架，可以驱动指针/文本/无障碍事件，并对渲染输出做快照。
- **弱点：** 如果 `ViewMarker` / `Action` 类型不匹配，`Xilem` 中深层嵌套的元组类型会产生长达数屏的编译器错误；`Xilem` 也还没有提供声明式的弹簧/布局过渡动画（`widget.rs:206-211` 中的 `on_anim_frame` 是手动逐帧按纳秒增量步进）。

### 1.2 `Vello`（0.8.0 研究版 vs. Sparse Strips 的 `vello_cpu` 0.3.0 与 `vello_gpu` 0.3.0）

2025–2026 年间 Rust 2D 图形领域最重要的架构转变发生在 `linebender/vello` 内部：
- **Linebender 为什么从计算式 Vello 转向 Sparse Strips：**
  - 最初的 **`vello`** crate（`v0.8.0`，现已按 `vello/ARCHITECTURE.md:5-31` 迁到 `research/vello_research/`）是完整的 GPU 计算着色器管线（`wgpu` 计算着色器中的 `pathtag_reduce`、`bbox_clear`、`flatten`、`tile_alloc`、`coarse`、`fine`）。
  - 计算式 Vello 在高端桌面 GPU 上处理海量矢量场景（如含 10 万+ 路径的 Paris 地图 SVG）表现出色，但在通用 UI 和移动/Web 部署上遇到了严重的生产阻碍（`vello/vello_gpu/README.md:84-90`、`vello/vello_gpu/CHANGELOG.md:105-145`）：
    1. **移动 GPU 驱动 bug 与 tile 内存限制：** Android 上的 Adreno 和 ARM Mali GPU（如 Mali-G52）在复杂的计算前缀扫描上出现驱动编译失败、工作组共享内存耗尽和管线停顿。
    2. **不支持 WebGL2 / 降级路径：** 计算着色器需要完整的 WebGPU/Vulkan/Metal/DX12 计算队列，排除了 WebGL2 浏览器和较老的 GLES 设备。
    3. **GPU 缓冲区预分配没有上界：** 复杂路径可能在帧中途溢出固定大小的临时 bump 缓冲区。
    4. **着色器编译的启动延迟和二进制体积过大。**
- **Sparse Strips 架构（`vello_common` 0.3、`vello_cpu` 0.3、`vello_gpu` 0.3）：**
  - Sparse Strips 源自 Laurenz Stampfl 2025 年在 ETH Zürich 的论文（*High-performance 2D graphics rendering on the CPU using sparse strips*，引用见 `vello/vello_cpu/README.md:169`），它把渲染拆成：
    1. **CPU 路径展平与 4×N 条带分块（`vello_common`）：** 展平 `kurbo::BezPath` 曲线，并把抗锯齿的 alpha 覆盖率打包成紧凑的、4 像素高的水平条带区间（`vello/vello_common/Cargo.toml:1-31`）。
    2. **`vello_cpu`（0.3.0）：** 完全在 CPU 上光栅化并合成这些条带，借助 `fearless_simd` 1.0 的可移植显式 SIMD（aarch64 上的 `NEON`、x86_64 上的 `AVX2`/`SSE4.2`、`wasm32` SIMD128），提供两条可选管线：`u8_pipeline`（`RenderMode::OptimizeSpeed`）和 `f32_pipeline`（`RenderMode::OptimizeQuality`），另外可选多线程分块（`vello/vello_cpu/README.md:113-136`）。
    3. **`vello_gpu`（0.3.0，2026-10-02 前名为 `vello_hybrid`）：** 在 CPU 上做路径展平和条带生成，把体积很小的条带缓冲区上传到 GPU，再在 `wgpu` 29 或 `webgl2` 之上通过标准的**顶点 + 片段着色器**完成条带光栅化、图像采样、渐变、裁剪蒙版和模糊圆角矩形（`vello/vello_gpu/README.md:29-66`、`vello/vello_gpu/CHANGELOG.md:9-48`）。
    4. **`glifo`（0.4.0）：** 位于 `vello_common` 和 `skrifa` 之上的共享字形 run 准备与图集缓存 crate（`vello/glifo/Cargo.toml:1-35`）。
- **性能与状态（2026 年 10 月）：**
  - `vello_cpu`（`u8_pipeline` + `fearless_simd`）在 Apple Silicon 和 x86_64 上，对典型 UI 场景可以达到亚毫秒到个位数毫秒的帧时间（`https://laurenzv.github.io/vello_chart/`，引用见 `vello/vello_cpu/README.md:159-164`），快到足以让 `egui` 0.37 把 `vello_cpu` 用作内置的字形/彩色 emoji 光栅化器（`egui/crates/epaint/Cargo.toml:41,100`）。
  - `vello_gpu` 0.3.0 明确在 Adreno、Mali-G52（`max_textures_per_shader_stage = 16`）、Apple Silicon Metal、Vulkan、DX12 和 WebGL2 上做过验证（`vello/vello_gpu/CHANGELOG.md:36-46, 118-137`），不过复杂的滤镜图和非隔离的混合模式仍未实现（`vello/vello_gpu/README.md:94-96`）。

### 1.3 `Parley`（0.12.0）、`Fontations`（`skrifa` 0.49 / `read-fonts` 0.46）与 `HarfRust`（0.14.0）
- **纯 Rust 文本栈：**
  - **`fontations`（`read-fonts` 0.46 + `skrifa` 0.49）：** Google Fonts 用来替代 FreeType 的内存安全实现，已在生产环境的 Chrome 和 Android 中出货（`fontations/Cargo.toml:25-73`）。提供零拷贝的 OpenType 表解析、可变字体变化轴插值、TrueType/CFF 字体微调（`autohint`）、字形度量、轮廓提取（`kurbo`）以及 `COLR` v0/v1 彩色字形绘制。
  - **`harfrust`（0.14.0）：** HarfBuzz 官方团队把完整的 HarfBuzz OpenType 整形引擎移植到安全 Rust 的成果，直接建立在 `read-fonts` 之上（`harfrust/Cargo.toml:5-27`）。以与上游一致的行为取代 `rustybuzz`，并有 Google Fonts 的积极支持。
  - **`fontique`（0.12.0）：** 系统字体枚举、按文字/语言环境的字体回退，以及通用字体族解析（`parley/Cargo.toml:45`）。
  - **`parley`（0.12.0）：** 富文本布局引擎，整合了 `fontique`、`harfrust`、`skrifa` 和 `icu4x`（`icu_properties`、`icu_segmenter`、`unicode-bidi`），提供双向文本重排、文字分段、词典/UAX#14 换行（`complex-scripts` feature）、行内盒以及光标/选区命中测试（`parley/parley/Cargo.toml:16-51`）。
  - **2026 年的重要拆分（`parley` 与 `parley_engine`）：** 在 0.12 中，Parley 拆出了 `parley_engine` 和 `parlance`（`parley/parley/Cargo.toml:38-39`），让想自己管理样式缓存的框架可以直接驱动布局引擎，而不必经过 Parley 的高层 `LayoutContext` 封装。

### 1.4 `Kurbo`（0.13.1）、`Peniko`（0.6.1）、`Color`（0.3.3）与 `AccessKit`（0.25.1）
- **`kurbo`（0.13.1）：** `#![forbid(unsafe_code)]`、支持 `no_std` 的 2D 曲线与几何库（`Point`、`Vec2`、`Size`、`Rect`、`RoundedRect`、`Affine`、`BezPath`、三次/二次曲线展平、描边展开、虚线样式、紧致包围盒）（`kurbo/Cargo.toml:10-36`）。
- **`peniko`（0.6.1）与 `color`（0.3.3）：** 共享的词汇类型（`Brush`、`Gradient`、`ImageBrush`、`BlendMode`、`Fill`、`FontData`，以及经由 `linebender_resource_handle` 提供的 `Blob`），外加 CSS Color 4 色彩空间（`Oklab`、`Oklch`、`DisplayP3`、`Srgb`、`PremulRgba8` 插值）（`peniko/peniko/Cargo.toml:34-38`）。
- **`accesskit`（0.25.1）：** 跨平台的无障碍树 diff（`TreeUpdate`、`Node`、`Role`、`ActionRequest`），并为 **macOS（`NSAccessibility`）**、**iOS（`UIAccessibility`）**、**Windows（`UIAutomation`）**、**Linux（经 D-Bus 的 `AT-SPI`）** 和 **Android（`AccessibilityNodeProvider`）** 提供原生适配器（`accesskit/Cargo.toml:3-14`、`accesskit/accesskit/Cargo.toml:1-30`）。

---

## 2. Makepad（v1.0 crates.io / v2.0 `dev` 分支，2026）

Makepad（`makepad/makepad`，由 Rik Arends 创建）是一个全栈的 GPU 渲染 UI 与应用环境，完全不依赖 `wgpu`、`winit` 或 `taffy`。它在 `dev` 分支（`v2.0.0`）上 2025–2026 年的演进，包含了 Rust 生态中最先进的实时编码、着色器样式和 AI 智能体检查基础设施。

- **从 `live_design!` 到 Splash（`script_mod!`）与 `makepad-script`：**
  - 在 Makepad 1.0（2025 年 5 月）中，UI 布局和着色器声明在 `live_design! { ... }` 宏里。在 Makepad 2.0（2026 年 `dev`）中，`live_design!` 被基于 `makepad-script` 的 **Splash**（`script_mod! { ... }`）整体取代（`makepad/AGENTS.md:27-88`、`makepad/platform/script/Cargo.toml:1-12`）。
  - `makepad-script` 是一门自研的、依赖极少的动态类型脚本语言及字节码虚拟机，支持原型继承（`+WidgetBase { ... }`）、响应式属性传播、闭包和内嵌着色器代码（`makepad/platform/script/src/vm.rs`）。
- **无需重新编译的真正热重载（`live_reload.rs`）：**
  - 为什么 Makepad 要把 `script_mod!` 嵌在 `.rs` 文件里？因为在运行时（`MAKEPAD=lines cargo run` 或 Makepad Studio），`makepad_platform::live_reload::extract_script_mod_from_file`（`makepad/platform/src/live_reload.rs:144-179`）会监视磁盘上的 `.rs` 文件，对文件做词法切分以提取 `script_mod! { ... }` 内的 token 流（不调用 `rustc`），在 `makepad-script` 虚拟机中重新求值脚本模块，并在保留 Rust 结构体状态的同时，在个位数毫秒内给控件属性、布局和 GPU 着色器打补丁。
- **着色器 DSL 与渲染管线（`makepad-draw`）：**
  - 每个控件的视觉原语（`DrawQuad`、`DrawColor`、`DrawText`、自定义 SDF 形状）都用 Makepad 内嵌于 Rust 的着色器语言编写（`draw_bg: { pixel: fn() -> vec4 { ... } }`），在运行时交叉编译到 **Metal MSL**、**DirectX 11 HLSL**、**OpenGL/GLES GLSL** 和 **WebGL2**（`makepad/platform/src/os/`）。
  - Makepad 不在 CPU 上对标准 UI 控件的矢量路径做曲面细分，而是把控件画成带实例的 quad，并在片段着色器中做解析式 SDF 运算——使逐像素动画、程序化材质、辉光和形变在 GPU 上几乎没有成本。
- **文本栈（GPU Slug + MSDF + 光栅图集）：**
  - 2026 年，Makepad 使用混合文本引擎（`makepad/draw/src/text/`）：
    - **`slug_atlas.rs`（`makepad/draw/src/text/slug_atlas.rs:1-45`）：** 实现了 Eric Lengyel 的 **Slug** 算法，把二次贝塞尔曲线以及水平/垂直的空间分带打包进 GPU 纹理，并在片段着色器中逐像素求精确的绕数。用于位图图集会发糊或撑爆显存的大号/缩放文本。
    - **光栅/SDF 字形图集 + `rustybuzz`（`makepad/draw/Cargo.toml:14`）：** 用于经过字体微调的小号正文。
- **布局与动画：**
  - `makepad-draw` 中的自研单 pass turtle/flow 布局引擎（`Walk`、`Layout`、`Flow::Right`、`Flow::Down`、`Flow::Overlay`、`Size::fill()`、`Size::fit()`）——非常快（$O(N)$ 单 pass），但在 CSS Grid/Flexbox 对齐的边界情况上表达力较弱。
  - 内置 `Animator` 状态机（`animator: { hover = { default: off, on = { from: { all: Forward { duration: 0.15 } }, apply: { draw_bg: { hover: 1.0 } } } } }`），直接对着色器 uniform 和布局属性做插值，另有用于甩动惯性和弹簧回弹的 `ScrollMotion`（`makepad/widgets/src/scroll_motion.rs:1-40`）。
- **一等公民级的智能体检查、帧追踪与实时调参器（2026）：**
  - **`--remote` HTTP 控制协议（`makepad/platform/src/remote.rs:1-42`、`makepad/docs/agents/app-remote.md:1-120`）：** 用 `--remote 127.0.0.1:8123` 运行任意 Makepad 应用（验证无头运行时还可加 `MAKEPAD_HIDE_WINDOWS=1`），即可暴露：
    - `GET /snap` → 精简的语义控件层级 + 包围盒 + `user_seq` 计数器。
    - `GET /g` 和 `GET /gseq?frames=10&interval_ms=33` → 对活动窗口的单帧或多帧 PNG 截图，且不会唤醒操作系统屏幕。
    - `POST /click`、`/scroll`、`/type`、`/key`、`/Eval`，带有 `if_user_seq` 乐观并发保护，因此智能体永远不会点到过期的坐标。
  - **`/tweak` 实时调参器（`makepad/widgets/families/tweaker/src/tweaker.rs:1-50`、`makepad/docs/agents/tweaker.md:1-90`）：** 按住 `Alt/Option`（或调用 `GET/POST /tweak`）即可检查每个实时的 `Walk`/`Layout`/`DrawQuad` 值及其精确的 `file:line:col` 来源，并把交互式滑块的拖动直接写回磁盘上的 `.rs` 文件。
  - **帧与呈现追踪（`makepad/platform/src/frame_trace.rs`、`present_trace.rs`）：** 逐帧的耗时埋点，用于调试卡顿。
- **平台：** `makepad/platform/src/os/` 中自研的、零 `winit` 的操作系统后端：**macOS / iOS / tvOS / visionOS**（`apple/`）、**Windows**（`windows/`）、**Linux X11/Wayland/Direct DRM**（`linux/`）、**Android**（`android/`）、**WebAssembly/WebGL2**（`web/`）以及 **Meta Quest OpenXR**（`linux/openxr*.rs`）。
- **编译时间与二进制体积：** 由于 Makepad 避开了沉重的过程宏（`syn`/`quote`）、`wgpu` 和 `winit`，`makepad-example-simple` 的干净 debug 构建在 Apple Silicon 上约编译 120 个 crate（`wgpu`+`winit` 技术栈则是 400+），耗时约 15–25 秒，strip 后的 release 二进制约 **4–7 MB**（来自 Makepad 各次构建的实测/文档数据）。
- **弱点：** 外部文档很差（`makepad/AGENTS.md` 实际上比 crates.io 上给人看的文档更适合 AI 智能体阅读），没有 `accesskit` 集成（屏幕阅读器读不了 Makepad 窗口；已在 `blog.wybxc.cc` 2026 年 8 月的调研中核实），IME 预编辑（preedit）组合浮层的定位也不完整。

---

## 3. 主要的 Rust UI 框架（2025–2026）

### 3.1 Slint（`v1.19.0`）
- **方案与 DSL：** 使用专门的、类 QML 的 `.slint` 声明式语言（`slint/Cargo.toml:1-87`）。`.slint` 文件既可以提前编译成 Rust/C++ 代码（`slint-build` / `slint!` 宏），使用静态 vtable（`helper_crates/vtable`）和细粒度的双向属性绑定（`Property<T>`），也可以通过 `slint-interpreter`（`internal/interpreter`）动态加载以进行实时预览（`SLINT_LIVE_PREVIEW=1`）。
- **渲染器：** 可插拔的四种后端（`slint/api/rs/slint/Cargo.toml:210-239`）：
  1. **`renderer-femtovg`**（桌面默认，OpenGL，或通过 `renderer-femtovg-wgpu` 用 `wgpu`）。
  2. **`renderer-skia`**（Metal、Vulkan、D3D、OpenGL 或 CPU）。
  3. **`renderer-software`**（支持 `#![no_std]` 的脏矩形扫描线渲染器，支持 `RGB565` 和 `Gray8`，面向 RAM 小于 300 KB 的 MCU）。
  4. **`renderer-vello` / `i-slint-renderer-anyrender`**（`slint/Cargo.toml:101`、`slint/api/rs/slint/Cargo.toml:231-238`，实验性的 Vello/AnyRender 后端）。
- **文本、布局、动画与无障碍：**
  - **文本：** 在 1.18–1.19 中迁移到 `parley` + `fontique` 0.12 + `skrifa` 0.44 + `read-fonts` 0.41 + `rustybuzz` 0.20 + `icu_*`（`slint/Cargo.toml:133, 148-172`）。
  - **布局：** 内置 `HorizontalLayout`、`VerticalLayout`、`GridLayout`，以及类 Flexbox 的拉伸约束，直接编译进属性依赖图。
  - **动画：** `.slint` 中声明式的 `animate prop { duration: 250ms; easing: ease-in-out-back; }` 与 `states [ ... ]` 过渡。
  - **无障碍与智能体工具：** 完整的 `accesskit` 集成（`accessibility` feature 在 `slint/api/rs/slint/Cargo.toml:28, 85` 中默认启用），开箱即可配合 macOS VoiceOver 和 IME 使用。值得一提的是，**Slint 1.19 加入了内嵌 MCP 服务器（`mcp` feature，`SLINT_MCP_PORT`）** 和系统测试服务器（`slint/api/rs/slint/Cargo.toml:136-152`），AI 智能体可以通过 Streamable HTTP 检查并驱动运行中的 Slint UI。
- **平台：** 桌面（macOS、Windows、Linux X11/Wayland/KMS-DRM）、Android（`backend-android-activity-06`）、iOS、WebAssembly，以及裸机 MCU（ESP32、STM32、RP2040）。
- **许可：** 三重许可（`GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0`，`slint/Cargo.toml:83`）——对 Rune 这样的 MIT/Apache-2.0 开源框架来说限制过多。

### 3.2 Dioxus（`v0.7.x`）与 Blitz（`v0.3.0-beta.4`）+ `Subsecond`
- **架构：** Dioxus 0.7 提供两条原生桌面路径：
  1. **`dioxus-desktop`：** 在操作系统 WebView（`wry`/`tao`）内渲染 `rsx!` VirtualDOM。
  2. **`dioxus-native`（`dioxus/packages/native/Cargo.toml:1-99`）：** 通过 **Blitz**（`blitz-dom`、`blitz-paint`、`blitz-shell`）在 GPU 上原生渲染 Dioxus 的 `rsx!` HTML/CSS 组件，不使用 WebView。
- **Blitz 的工作方式（`blitz/packages/blitz-dom/Cargo.toml:46-84`）：**
  - 用 **Servo 的 `stylo`**（`style`、`selectors`、`cssparser`）做并行的 CSS 层叠/选择器匹配，用 **`stylo_taffy` + `taffy` 0.15**（Flexbox、CSS Grid、Block、Float、`calc()`）做布局，用 **`parley` + `skrifa` + `icu4x`** 做行内/富文本布局，用 **`accesskit`** 做无障碍，并用 **`anyrender`**（`dioxus/packages/native/Cargo.toml:13, 37-45` 中默认为 `anyrender_vello_hybrid`，可选 `vello`、`vello_cpu` 和 `skia`）做绘制。
- **状态模型：** 可复制的、arena 分配的响应式 signal（`Signal<T>`、`Memo<T>`、`Resource<T>`），由 `generational-box` 支撑（`dioxus/packages/signals/`），搭配结构化的 `rsx!` 模板 diff（`dioxus-core`）。
- **`Subsecond` 热补丁（`dioxus/packages/devtools/Cargo.toml:19`）：**
  - Dioxus 0.7 引入了 `subsecond`，一套 Rust 二进制热补丁运行时和链接器工作流（`dx serve --hot-patch`）。当某个 Rust 函数改变时，`dx` 会编译一个只包含被修改符号的微型动态对象，并给运行中进程里的跳转表打补丁——使任意 Rust 视图代码、闭包和新控件能在 500ms 内热重载，而无需重启应用或丢失 signal 状态。
- **弱点：** 带上 `stylo` 和完整的 HTML DOM 语义，会显著增加编译时间负担（约 500+ 个 crate），并且迫使桌面 UI 陷入 Web CSS 的怪癖，而不是专为原生动效/交互设计的原语。

### 3.3 Iced（`v0.14.0` / `v0.15.0-dev`）
- **状态模型与运行时：** 严格遵循 Elm 架构（`State`、`Message`、`update(&mut State, Message) -> Task<Message>`、`view(&State) -> Element<Message>`）（`iced/Cargo.toml:1-198`）。在 `0.14.0`（`iced/CHANGELOG.md:9-48`）中，Iced 引入了**响应式渲染**（仅当视觉输出变化时才重新绘制和重新布局）和 **`Task`**（通过 `sipper` 用可组合的异步流取代 `Command`）。
- **渲染器与文本：**
  - 双渲染器架构（`iced/Cargo.toml:25-31`）：**`iced_wgpu`**（基于 `wgpu` 30，使用带实例的 quad、`cryoglyph` 字形图集，以及用于矢量画布的 `lyon` 曲面细分），并可自动回退到 **`iced_tiny_skia`**（`tiny-skia` 0.12 软件光栅化器 + `softbuffer`）。
  - 文本整形与布局使用 **`cosmic-text`**（`iced/Cargo.toml:206`），它封装了 `swash`、`rustybuzz` 和 `fontdb`。
- **布局与动画：**
  - `iced_core::layout` 中自研的、受 Flexbox 启发的 `Layout` 与 `Node` 求解器（不使用 `taffy`）。
  - 在 0.14 中加入了一等公民级的 `iced_core::animation::Animation`（`iced/Cargo.toml:215`），由 `lilt` 0.8 弹簧/缓动过渡 crate 支撑，并与 `window::frames()` 配合，实现由 vsync 驱动的平滑过渡。
- **2025–2026 年的工具链（`comet`、`iced_test`、`cargo-hot`）：**
  - **`comet` 与时间旅行调试（`iced/Cargo.toml:46-47`）：** 由于所有状态变更都经过 `Message`，Iced 0.14 推出了 `comet`，一个外部的可视化调试器，可以在消息历史和性能指标上做实时的时间旅行回放（`F12`）。
  - **`iced_test` 与 `iced_tester`（`iced/Cargo.toml:50, 193-194`）：** 无头 `Simulator`，可按文本/ID 查询控件（`iced_selector`）、合成点击/按键，并跨 `wgpu` 和 `tiny-skia` 比较视觉快照。
  - **`cargo-hot`（`iced/Cargo.toml:48-49, 205`）：** 实验性的 `view` 函数热重载。
- **生态采用（System76 COSMIC）：** System76 的 Iced 分支 `libcosmic` 驱动着生产环境的 COSMIC Linux 桌面环境（并在其分支中加入了 `accesskit` + `taffy`），但上游 `iced` 0.15-dev 仍然没有内置的 `accesskit` 集成（`blog.wybxc.cc` 调研，2026 年 8 月）。

### 3.4 GPUI（Zed 中的 `v0.2.2`）与 `gpui-component` / `gpui-kit`（`v0.8.0`）
- **GPUI 架构（`zed/crates/gpui/`）：**
  - 混合式的 **Entity + 即时模式 Element + 保留式 Fiber** 架构。应用状态存放在由 `App` 上下文持有的引用计数 `Entity<T>` 句柄里（`cx.new(...)`、`cx.notify()`）。视图实现 `Render::render(&mut self, window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement`。
  - **渲染器（`zed/crates/gpui/src/scene.rs`）：** GPUI 不做通用的 2D 路径曲面细分，而是把图元按绘制顺序/层叠上下文排序成一个扁平的 GPU `Scene`，包含 `Quad`（带解析式边框/圆角半径/背景）、`Shadow`（解析式盒阴影）、`Underline`、`MonochromeSprite`（文本字形/图标）、`PolychromeSprite`（图片/emoji）和 `Path`（少见的自定义形状，通过 `lyon` / 屏幕空间 MSAA）。在 macOS 上通过直接的 Metal 渲染（Linux/Windows/WebGPU 上为 `objc2-metal` / `blade-graphics`），在 Zed 里轻松达到 120 FPS。
  - **布局与文本：** 布局使用 **`taffy`**（`zed/crates/gpui/Cargo.toml:107-115`）做 Flexbox/Grid，文本使用原生平台文本 API（macOS 上的 **CoreText**、Windows 上的 **DirectWrite**、Linux 上的 ** cosmic-text / font-kit**），获得与操作系统一致的字形光栅化和亚像素抗锯齿。
  - **2026 年的新增：** 加入了 WebAssembly 目标支持（`wasm32-unknown-unknown`）、`accesskit` 工作区依赖（`zed/crates/gpui/Cargo.toml:62`）、`leak-detection`（`Cargo.toml:38`）和 `subsecond` 的 `hot-reload`（`Cargo.toml:50-56`）。
- **为什么 `gpui-kit` / `gpui-component`（`v0.8.0`）重要（`gpui-component/README.md:1-146`、`docs/ARCHITECTURE.md:1-150`）：**
  - 原生 GPUI 一个高层控件都不带（连 `TextInput` 都没有）。Longbridge 构建了 **`gpui-kit`**（驱动 Longbridge Pro 桌面端），采用清晰的三层划分：
    1. **`gpui-base`：** 无样式的行为原语（焦点陷阱、弹出层碰撞 `Positioner`、`InputState`、`EditorState`、`VirtualList`、`TreeState`、`DockArea`，以及 `AccessKit` 角色/动作的接线）。
    2. **`gpui-component`：** 75+ 个受 Shadcn 启发的、带样式的桌面控件（`DataTable`、20 万行的 Tree-sitter `CodeEditor`、`Select`、`Dialog`、`Sheet`、`Calendar`、`Toast`）。
    3. **`gpui-shell`：** 以能力为门控的 QuickJS（`quickjs-jit`）扩展运行时，用于 JS 插件。
  - 值得注意的是，`gpui-kit` 还附带 **`examples/ai_recipes/`**（`gpui-component/examples/ai_recipes/README.md:1-40`）——一套经过验证的、可执行的使用方范例，以及 `script/check-ai` 漂移检查门，专门设计来让 AI 编码智能体第一次就写出能编译、不泄漏的 GPUI 代码。

### 3.5 `egui`（`v0.37.0`）
- **架构：** 纯即时模式 GUI（`ui.button("Click").clicked()`）。每一帧都重建一个由带纹理三角形组成的扁平网格（`epaint::Mesh`，带一张一维羽化/渐变纹理 + 字体图集），因此整个 UI 只需在 `egui_wgpu`（自 0.34 起为 `eframe` 的默认选项）或 `egui_glow` 上用寥寥几次 draw call 渲染。
- **2026 年的文本改造（`egui/crates/epaint/Cargo.toml:38-42, 88-100`）：** 在 `0.37.0` 中，`epaint` 把旧的 `ab_glyph` 光栅化器换成了 **`fontique` + `harfrust` + `skrifa` + `vello_cpu`**，获得了正经的 OpenType 整形、系统字体回退（`egui_system_font_provider`），以及 `COLR`/`sbix`/`CBDT` 彩色 emoji 渲染！
- **无障碍与测试：** 对 `accesskit` 0.24 支持良好，并提供 **`egui_kittest`**（`egui/Cargo.toml:25, 111`），让测试可以通过 AccessKit 节点以语义方式查询并驱动控件（`harness.get_by_label("Submit").click()`）。
- **为什么 `egui` 适合做工具，却不适合追求高工艺的消费级手感：**
  - *适合工具：* 没有状态同步的样板代码，可以轻松嵌入游戏/3D 视口（`rerun.io`），编译很快。
  - *不适合手感：* 即时模式的单 pass 布局要求在放置父节点*之后*才知道子节点的尺寸（导致动态内容在第一帧调整尺寸时出现一帧的布局滞后/闪烁），缺少保留式的逐元素速度状态，无法实现可中断的弹簧物理或 FLIP 布局形变，并迫使自定义外观落入过程式的 `Painter` 数学，而不是可组合的样式/动画树。

### 3.6 `Floem`（`v0.2.0`）、`Freya`（`v0.5.0-beta.12`）、`Vizia`（`v0.4.0`）与 `Cushy`（`v0.4.0`）/ `Kludgine`（`v0.11.0`）
- **Floem（`v0.2.0`，`floem/Cargo.toml:1-150`）：**
  - 细粒度响应式 signal（`RwSignal<T>` 是 `Copy` 的，由 `floem_reactive` 中的 arena ID 支撑），视图只构建一次，由闭包精准地给样式/文本打补丁，不做虚拟 DOM diff。
  - 使用 **`taffy` 0.9.2** 做 Flexbox/Grid 布局，**`parley` 0.7 + `fontique` 0.7** 处理文本，**`ui-events` 0.3**，以及 J.R. Moulton 的新 **`understory`** 系列 crate（`floem/Cargo.toml:117-121` 中的 `understory_box_tree`、`understory_event_state`、`understory_focus`、`understory_virtual_list`）做空间索引和焦点管理。
  - 可插拔的渲染器 trait（`floem_renderer`），后端有 `vger`（GPU SDF 着色器）、`vello`、`skia`，以及 `tiny_skia` 回退。内置响应式关键帧与弹簧动画（`.animation(...)`）和丰富的样式过渡系统，但在 2026 年，它在 macOS 上的 IME 和 AccessKit 接线仍然是坏的（`blog.wybxc.cc` 调研）。
- **Freya（`v0.5.0-beta.12`，`freya/Cargo.toml`、`freya/crates/freya-core/Cargo.toml:1-96`）：**
  - **2025–2026 年的重大转向：** Freya 0.4/0.5 彻底抛弃了 Dioxus 的 VirtualDOM/RSX 运行时，构建了自己的 **`freya-core`** 响应式系统（`generational-box` signal + `pathgraph` 树 + `ragnarok` 事件分发），采用干净的构建器 API，而不是 HTML 标签。
  - 使用 **`torin`**（`freya/crates/torin/`，自研的、类 Flexbox 的带缓存布局引擎）、**`freya-skia-safe`**（`skia-safe` 0.93 用于渲染，`skia::textlayout::Paragraph` 用于文本）、**`accesskit` 0.21**、**`freya-testing`** 无头测试框架，以及 **`subsecond` 0.7.4** 做热重载。
- **Vizia（`v0.4.0`，`vizia/ARCHITECTURE.md:1-90`、`vizia/Cargo.toml:50-111`）：**
  - 受 ECS 启发的保留式树（`Entity` ID 索引样式/布局缓存的稀疏集组件存储），带细粒度 signal（`vizia_reactive`）、CSS 样式表解析（`cssparser` 0.37 + `selectors` 0.39）及 CSS 属性动画，**`morphorm` 0.9**（自研单 pass 拉伸布局）、**`skia-safe` 0.99**（带 Skia `textlayout`）、**`accesskit` 0.24**，并有面向 VST/CLAP 音频插件窗口的 `vizia_baseview`，与 `vizia_winit` 并存。
- **Cushy（`v0.4.0`）与 Kludgine（`v0.11.0`）（`cushy/Cargo.toml:1-66`、`kludgine/Cargo.toml:1-49`）：**
  - 由 Khonsu Labs 围绕单一的、好用的响应式原语（`Dynamic<T>`）构建，通过 `kludgine`（`lyon_tessellation` + `cosmic-text` 0.12 + `etagere` 图集打包器）在 `wgpu` 24 上渲染。控件组合干净，并内置 `Dynamic` 缓动动画，但自 2024 年末以来开发基本处于停滞，也没有 `accesskit` 屏幕阅读器支持。

### 3.7 `Taffy`（`v0.15.0`）
- **状态与能力（`taffy/Cargo.toml:1-91`）：** 由 Nico Burns、Alice Cecile 和 Jonathan Kelley 在 `DioxusLabs/taffy` 下维护。`taffy` 0.15 实现了 **CSS Flexbox**（包括 CSS Flexbox Level 2 的 `flex-wrap: balance`）、**CSS Grid**、**CSS Block**、**CSS Float（`float_layout`）** 和 **`calc()`** 表达式。
- **架构：** 既暴露开箱即用的 arena（由 `slotmap` 支撑的 `TaffyTree`），也暴露底层 trait（`TraversePartialTree`、`LayoutFlexboxContainer`、`LayoutGridContainer`），让框架可以把布局样式直接存放在自己的控件树或 ECS 中而无需复制节点，并通过自定义测量回调（`measure_function`）调用 `parley` 来测量行内文本。
- **使用者：** **Zed（`gpui`）**、**Bevy（`bevy_ui`）**、**Dioxus Native / Blitz（`stylo_taffy`）**、**Floem**、**Lapce**、**System76 `libcosmic`**、**Rosin** 和 **Tessera**。

### 3.8 2025–2026 年值得关注的新入局者（`Blinc`、`Rosin`、`Tessera`、`Ply`）
- **Blinc（`project-blinc/Blinc`，2026 年初）：** 基于 `wgpu` 的响应式跨平台 UI 框架，面向桌面、iOS 和 Android，带有有状态组件；处于早期 alpha，CJK 字体回退不完整，输入框需要手动接响应式事件，没有 `accesskit` 集成（`blog.wybxc.cc` 调研，2026 年 8 月）。
- **Rosin（`docs.rs/rosin`，2026）：** 把顶层集中式状态与细粒度响应式 lens 结合起来，使用 CSS 样式表，用 `vello` 渲染（通过 `.on_canvas(...)` 为每个节点暴露原始的 `vello` 画布回调），IME 可用，并集成了 `accesskit`。
- **Tessera（`tessera-ui` 2.5.0，2025–2026）：** 声明式即时模式 UI 框架，使用过程宏的位置记忆化（`#[tessera]`）和可插拔的 `wgpu` 着色器管线（如磨砂玻璃/流体着色器），目标是 Material Design 3；在 macOS 上仍受平台 `wgpu` surface bug 困扰（`blog.wybxc.cc` 调研）。
- **Ply（`plyx.iz.rs`，2026 年 3 月发布 v1.0）：** 受 Clay 启发的即时模式构建器式 UI 库，主打极少的样板代码和便于自动补全的布局构建器，可选配置 `accesskit`。

---

## 4. 生态对比矩阵（2026 年 10 月）

| 框架（版本） | 渲染方式 | 文本栈 | 布局引擎 | 状态模型 | 动画支持 | 无障碍（`accesskit`） | 平台（桌面 / 移动 / Web） | 热重载 / 实时工具 | 干净调试编译时间 / strip 后发布体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Xilem / Masonry** (`0.4.0`) | `imaging` trait（`vello`、`vello_gpu`、`vello_cpu`、`skia`） | `parley` 0.12（`fontique` + `harfrust` + `skrifa` + `icu4x`） | Masonry 自研 `measure` / `layout` / `compose` | 静态类型的 `View` 树 diff（`ViewSequence`） | 每个控件手动 `on_anim_frame(ns)` | **有**（`accesskit` 0.24，内置 + `masonry_testing`） | Win、Mac、Linux、Android（`xilem_web` 是独立的 DOM crate） | 无内置（兼容 `subsecond`） | ~45–60s（估算） / ~8–12 MB（估算） |
| **Makepad** (`1.0` / `2.0-dev`) | 自研 GPU 带实例 SDF 着色器（Metal、DX11、GL、WebGL2） | GPU **Slug** 曲线图集（`slug_atlas.rs`）+ SDF/光栅 + `rustybuzz` | 自研单 pass Turtle `Walk` / `Flow` | `script_mod!`（Splash 虚拟机）+ Rust `Widget` 结构体 | 着色器驱动的 `Animator` 轨道 + `ScrollMotion` 弹簧 | **无** | Win、Mac、Linux、**iOS、Android、WebGL2、visionOS、Quest** | **同类最佳：** 零重编译的 `script_mod!` 重载 + `/tweak` + `--remote` HTTP API | **~15–25s** / **~4–7 MB**（实测/仓库数据） |
| **Slint** (`1.19.0`) | `femtovg`（GL/wgpu）、`skia`、`software`（`no_std`）、`anyrender`/`vello` | `parley` + `fontique` 0.12 + `skrifa` 0.44 + `rustybuzz` | 内置的编译式约束/网格/弹性求解器 | `.slint` 双向响应式 `Property<T>` 绑定 | `.slint` 中声明式的 `animate` 与 `states` | **有**（桌面默认启用，可配合 VoiceOver） | Win、Mac、Linux（KMS）、**Android、iOS、WASM、MCU** | `SLINT_LIVE_PREVIEW` 解释器 + VS Code 预览 + **`SLINT_MCP_PORT`** | ~35–50s / **~2–5 MB**（`software`/`femtovg`） |
| **Dioxus Native / Blitz** (`0.7` / `0.3-b4`) | `anyrender`（默认 `vello_hybrid`，可选 `vello`、`vello_cpu`、`skia`） | `parley` + `fontique` + `skrifa` + `icu4x` | Servo `stylo` + `stylo_taffy` + **`taffy` 0.15** | 可复制的 arena `Signal<T>` + `rsx!` 模板 diff | CSS 过渡（Blitz 中部分支持）或帧 signal | **有**（`blitz-dom` 中的 `accesskit`） | Win、Mac、Linux、iOS/Android（实验性）、WASM | **`subsecond`** 二进制热补丁 + RSX 模板热重载（`dx serve`） | ~60–90s（`stylo` 很重） / ~15–25 MB（估算） |
| **Iced** (`0.14` / `0.15-dev`) | `iced_wgpu`（`wgpu` 30 quad + `lyon`）+ `tiny-skia` CPU 回退 | `cosmic-text`（`swash` + `rustybuzz` + `fontdb`）+ `cryoglyph` | 自研 `iced_core::layout` Flexbox 求解器 | Elm 架构（`State`、`Message`、`Task`） | `Animation<T>`（`lilt` 0.8 弹簧/缓动） | 上游**无**（System76 `libcosmic` 分支中有） | Win、Mac、Linux、WASM（移动端有限） | **`comet`** 时间旅行调试器 + `cargo-hot` + `iced_test` | ~35–50s / ~8–14 MB（估算） |
| **GPUI + `gpui-kit`** (`0.2.2` / `0.8.0`) | 自研 Uber-shader（`Quad`、`Shadow`、`Sprite`、`Path`），跑在 Metal/Blade/WebGPU 上 | 操作系统原生（**CoreText**、**DirectWrite**）+ `font-kit` | **`taffy`**（Flexbox + CSS Grid） | 保留式 `Entity<T>` 模型 + 即时模式 `Element` fiber | `AnimationElement` + `gpui-base` 动效辅助 | **有**（`gpui-base` 中接入了 `accesskit`） | Mac、Win、Linux、**WASM**（移动端极少） | **`subsecond`**（`hot-reload` feature）+ `gpui-shell` QuickJS + Inspector | ~45–70s / ~15–30 MB（`gpui-shell` strip 后 78 MB） |
| **egui** (`0.37.0`) | 即时模式 2D 三角形网格（`egui_wgpu` / `egui_glow`） | `fontique` + `harfrust` + `skrifa` + **`vello_cpu`** | 自研单 pass 即时模式游标布局 | 即时模式 + `Context` ID 内存存储 | `ctx.animate_bool` / `animate_value_with_time` | **有**（`accesskit` 0.24 + **`egui_kittest`**） | Win、Mac、Linux、**WASM**、Android/iOS（经 `winit`） | 仅外部方案（`subsecond` / `hot-lib-reloader`） | **~20–30s** / **~5–9 MB** |
| **Floem** (`0.2.0`) | `vger`（GPU SDF）、`vello`、`skia`、`tiny_skia` | `parley` 0.7 + `fontique` 0.7 + `swash` | **`taffy` 0.9.2** + `understory_box_tree` | 细粒度 `Copy` 的 `RwSignal<T>`（无 VDOM） | 内置响应式关键帧与弹簧 `.animation()` | 0.2 中部分支持 / 在 macOS 上损坏 | Win、Mac、Linux、WASM | 仅有 Inspector 浮层 | ~40–55s / ~10–15 MB（估算） |
| **Freya** (`0.5.0-beta.12`) | `freya-skia-safe`（`skia-safe` 0.93 Metal/GL/Vulkan/D3D） | Skia `textlayout::Paragraph` | 自研 **`torin`** Flexbox 布局引擎 | `freya-core` 的 `generational-box` signal + 构建器视图 | `freya-animation` 基于 hook 的缓动/弹簧 | 已接入（`accesskit` 0.21），macOS 屏幕阅读器有问题 | Win、Mac、Linux | **`subsecond` 0.7.4** + `freya-devtools` + `freya-testing` | ~30–45s（用预编译 Skia 二进制） / ~18–28 MB |
| **Vizia** (`0.4.0`) | `skia-safe` 0.99（Metal、Vulkan、D3D、GL） | Skia `textlayout` + `unicode-bidi` | **`morphorm` 0.9**（单 pass 拉伸布局） | ECS 稀疏集 + `vizia_reactive` signal | CSS 样式表动画（`vizia_style`） | 已接入（`accesskit` 0.24），编辑 signal 时崩溃 | Win、Mac、Linux（`winit` + 面向音频插件的 **`baseview`**） | 运行时 CSS 样式表重载 | ~35–50s（预编译 Skia） / ~18–28 MB |
| **Cushy / Kludgine** (`0.4` / `0.11`) | `wgpu` 24 上的 `kludgine`（`lyon_tessellation`） | `cosmic-text` 0.12 | 自研 `Widget` 约束布局（`figures` 单位） | 响应式 `Dynamic<T>` 值与绑定 | `Dynamic` 值过渡（`easing-function`） | **无** | Win、Mac、Linux、WASM | 无 | ~35–45s / ~9–13 MB（估算） |

---

## 5. Rune 该借鉴什么，该避免什么

### 借鉴
1. **借鉴 GPUI 和 Makepad 的「UI Uber-Shader + SDF 带实例 Quad」主渲染器，而不是对界面外观（chrome）做通用的路径曲面细分。**
   - 98% 的 UI 帧都由带边框、渐变、内/外解析式阴影、裁剪蒙版的圆角矩形，以及带纹理的 sprite 和字形 run 组成（`zed/crates/gpui/src/scene.rs`）。把它们渲染成单个 uber-shader pass 里带实例的 SDF quad，可以得到 120–240 Hz 的性能，弹簧动画期间零 CPU 曲面细分成本，并轻松实现着色器效果（背景模糊、噪点、高光边框、液态形变）。
2. **借鉴 Makepad 的 `--remote` 智能体协议和 `/tweak` 源码回写（`makepad/platform/src/remote.rs`、`makepad/docs/agents/tweaker.md`）。**
   - 每个 Rune 应用都应当可以带上一个可选的、内嵌的本地智能体/检查器服务器（类似 Makepad 的 `--remote` 和 Slint 的 `SLINT_MCP_PORT`），支持：
     - 无头的离屏窗口渲染（`RUNE_HEADLESS=1`，绝不唤醒用户的显示器）。
     - 带单调递增交互序号保护（`if_user_seq`）的语义 + 几何快照（`GET /snap`）。
     - 多帧动效捕获（`GET /gseq?frames=N&interval_ms=16`）和逐帧动效追踪导出（`frame_trace.rs`），让智能体能够确定性地验证弹簧曲线，并抓出 1 帧的布局跳变。
     - 实时的 knob/样式调参（`#[knob]` / `script_mod!`），把调好的常量写回 `.rs` 源码中精确的 `file!():line!():column!()`。
3. **借鉴 `egui_kittest` 和 `gpui-base` 由 AccessKit 驱动的无头测试以及 AI Recipes（`egui/crates/kittest`、`gpui-component/examples/ai_recipes/README.md`）。**
   - 从第一天起就把 `accesskit` 接入无样式的行为原语，既能获得真实的操作系统屏幕阅读器无障碍，又能得到一棵零偶发失败（zero-flake）的语义查询树（`get_by_role`、`get_by_label`）用于自动化测试。再配上 `gpui-kit` 风格的 `check-ai` 标准使用方范例。
4. **借鉴 Makepad 的 GPU Slug 文本（`makepad/draw/src/text/slug_atlas.rs`）用于缩放/变换动画的排版，并搭配用于正文的、经过字体微调的光栅图集（`skrifa` + `vello_cpu`/`glifo`）。**
   - 在弹簧过渡、可缩放画布平移或 3D 卡片倾斜期间，文本连续缩放时，传统的位图字形图集会闪烁或发糊。对静态 1x 正文使用经微调的光栅图集，对变换后/大号的展示文本使用 Slug GPU 曲线求值（或高分辨率 SDF），就能同时解决清晰度和动态排版的问题。
5. **借鉴 Floem 的 `Copy` arena signal（`RwSignal<T>`）+ Xilem/Masonry 的 `measure` / `layout` / `compose` 分离（`masonry_core/src/core/widget.rs:121`）。**
   - 把 `layout`（昂贵的 Taffy 盒计算）和 `compose`（廉价的变换/滚动/弹簧偏移矩阵更新）分开，意味着只要盒尺寸并不真正依赖它们，弹簧动画和滚动物理就永远不会触发布局重算。
6. **借鉴 `Subsecond` 集成（`zed/crates/gpui/Cargo.toml:55`）+ 零重编译的样式/knob 热重载（`makepad/platform/src/live_reload.rs`）。**
   - 把针对字面量样式/弹簧/着色器块的零重编译文件监视，与针对 Rust 代码结构性改动的 `subsecond` 二进制跳转表补丁结合起来。

### 避免
1. **避免依赖 C++ FFI 的渲染依赖（`skia-safe`、Qt、GTK、WebView）。**
   - `skia-safe`（Freya 和 Vizia 使用）会让二进制体积膨胀 15–25 MB，让面向 iOS/Android/WASM 的交叉编译变复杂，还会隐藏 GPU 命令编码器，导致你无法把自定义 `wgpu` 着色器或 3D 图层与 UI 控件无缝交错。
2. **避免构建一门取代 Rust 来承担控制流和业务逻辑的自定义 DSL（`.slint`、旧版 Makepad 的 `live_design!`、Ribir 的 `@ { pipe!(...) }` 宏）。**
   - 自定义 DSL 会破坏标准的 `rust-analyzer` 重构，把状态拆在两种语言里，并且在语法偏离训练数据时让编码智能体感到困惑（正如 2026 年 8 月对 Ribir 和 Makepad 的调研所示）。视图树保持用普通 Rust 语法；只对那些其值可以不经重新编译、直接从 `.rs` 文件中解析出来的、可实时重载的字面量/着色器，才使用轻量的宏或 `#[knob]` 属性。
3. **避免把纯计算式的 Vello（`vello` 0.8）当作主 UI 渲染器。**
   - 就连 Linebender 也把计算式 `vello` 移到了 `research/vello_research/`（`vello/ARCHITECTURE.md:27-31`），因为计算管线在移动 tile 式 GPU、WebGL2 和内存受限设备上很吃力。
4. **避免在原生应用 UI 里使用完整的 HTML/CSS 引擎（Blitz 中的 `stylo`）。**
   - 引入 Servo 的 `stylo` 会增加数百个 crate 和浏览器布局的历史包袱，却换不来可中断的弹簧、FLIP 布局形变或自定义 GPU 材质。单靠 `taffy` 就能以极小的编译成本提供全部所需的 Flexbox/Grid 易用性。
5. **避免即时模式的单 pass 布局（`egui`、`ply`）。**
   - 即时模式布局如果不做两 pass 测量，或者不接受一帧的视觉跳变，就无法让父容器适应动态子节点的尺寸——这对 Kit 的动效标准是致命的。

---

## 6. Rune 的具体建议：哪些依赖现成 crate，哪些自研

### Rune 应直接依赖的 crate
| 层 | 推荐的 crate | 版本（2026 年 10 月） | 为什么依赖而不自研 |
| :--- | :--- | :--- | :--- |
| **2D 几何与曲线** | `kurbo` | `0.13.1` | `#![forbid(unsafe_code)]`、`no_std`，被 `skrifa`、`parley`、`vello_common` 和 `accesskit` 共用。完全没有理由重造 `Point`、`Rect`、`RoundedRect`、`Affine` 或 `BezPath`。 |
| **颜色与画刷类型** | `color`、`peniko` | `0.3.3`、`0.6.1` | 一等公民级的 CSS Color 4（`Oklch`、`Oklab`、`DisplayP3`、`Srgb`）感知颜色插值，以及共享的 `Brush`/`Gradient`/`FontData` 句柄。 |
| **盒布局（Flexbox 与 Grid）** | `taffy` | `0.15.0` | 在 Zed、Bevy、Dioxus 和 Floem 中久经考验；依赖极少（`slotmap`、`smallvec`、`grid`、`flexbox`、`block_layout`）；基于 trait 的 API 让 Rune 可以直接在自己的保留式节点 arena 上运行布局。 |
| **字体解析、微调与整形** | `parley`（或 `parley_engine` + `fontique` + `harfrust` + `skrifa` + `read-fonts`） | `parley` `0.12.0`、`skrifa` `0.49`、`harfrust` `0.14` | Google Fonts（`skrifa`/`harfrust`）+ Linebender（`fontique`/`parley`）是 2026 年无可争议的纯 Rust 标准。处理可变字体、自动微调、OpenType 整形、bidi、UAX#14/CJK 换行以及光标命中测试。 |
| **矢量 / Emoji 光栅逃生通道** | `vello_cpu`（+ 可选的 `vello_gpu` / `glifo`） | `0.3.0`（`glifo` `0.4.0`） | 用 `vello_cpu`（就像 `egui` 0.37 在 `epaint` 里所做的那样）处理彩色 emoji（`COLR`）、复杂 SVG 图标和 CPU 快照测试，并可选用 `vello_gpu` 处理复杂的画布矢量层。 |
| **无障碍** | `accesskit`（+ 平台适配器） | `0.25.1` | 对 macOS VoiceOver、Windows UIA、Linux AT-SPI、iOS 和 Android 来说不可或缺，同时也是无头 UI 测试和智能体自省的语义骨架。 |
| **输入事件词汇** | `ui-events` | `0.3.0` | 与 W3C 对齐的 `PointerEvent`、`KeyboardEvent` 和修饰键状态类型（与 `kurbo` 集成），Masonry 和 Floem 已经共用。 |
| **空间索引（可选）** | `understory_box_tree` / `etagere` | `0.1` / `0.2.8` | 久经验证的 R 树 / 包围盒命中测试（`understory`）和货架式纹理图集打包（`etagere`，GPUI、Iced 和 Kludgine 都在用）。 |
| **热补丁钩子（可选）** | `subsecond` | `0.7.10` | 在 Dioxus、GPUI 和 Freya 中已被验证，可对 Rust 视图函数做亚秒级的符号热补丁。 |

### Rune 应自研的子系统（及原因）
1. **保留式响应系统 + 明确的四阶段帧管线（`Update → Measure/Layout → Animate/Compose → Paint`）：**
   - *为什么自建：* Xilem、Iced、Floem 和 GPUI 都没有把 **FLIP 布局过渡**（当 Taffy 移动某个节点时，自动用弹簧对其边界做动画）和**可中断、保持速度的弹簧**当作 `Layout` 与 `Compose` 之间的一等步骤。Rune 需要一个自研的保留式节点图：由 Taffy 计算目标布局盒，`Compose` 阶段在生成 GPU 实例之前应用活动中的弹簧/手势增量。
2. **自研 `wgpu` UI Uber-Shader + 解析式材质/阴影/SDF pass（+ GPU Slug/SDF 文本）：**
   - *为什么自建：* 通用的 2D 矢量渲染器（`vello_gpu`、`femtovg`、`tiny-skia`）并不原生暴露逐 quad 的解析式超椭圆（squircle）圆角、多层级的海拔阴影、背景模糊/折射，或每个控件各自的 WGSL 材质着色器。参考 GPUI 的 `Scene` 以及 Makepad 的 `DrawQuad` + `SlugAtlas`，构建一个约 2,500 行的紧凑 `wgpu` 带实例图元合成器，让 Rune 完全掌控视觉工艺和 120Hz 的帧节奏。
3. **一等公民级的多感官与动效引擎（弹簧、手势、程序化音频/触觉）：**
   - *为什么自建：* 现有的 Rust UI 框架没有一个把指针速度、弹簧物理和亚毫秒级的程序化 UI 音频/触觉反馈，联结成统一的交互原语。
4. **内置的实时调参（`knobs`）+ 无头智能体远程协议（`/snap`、`/gseq`、`/tweak`、动效追踪）：**
   - *为什么自建：* Makepad 已经证明了这套架构（`remote.rs`、`tweaker.rs`、`frame_trace.rs`、`live_reload.rs`），Rune 应当原生构建一个干净的纯 Rust 版本，从第一天起就与 Kit 的 `knobs` 和 Scrawl 的动效追踪格式集成——让人和编码智能体都能在不重新编译的情况下实时调节弹簧/样式，并以无头方式验证动效追踪。

### 否决的备选方案（及原因）
- **基于 `Xilem` / `Masonry` 做分叉或直接在其上构建：** Masonry 的 `Widget` trait 和 `imaging` 抽象设计得很好，但 Xilem 深层嵌套的静态元组视图类型会给人和智能体都带来不友好的编译器诊断，而且 Masonry 的渲染模型假定一个传统的 2D 矢量绘制器（`vello`），而不是着色器优先、带 FLIP 布局弹簧和背景材质的带实例合成器。
- **基于 `GPUI` 或 `gpui-kit` 构建：** GPUI 的 macOS 后端与 Zed 内部的工作区 crate 紧密耦合（`gpui-pre` 快照需要精确的 `=0.3.9` 版本固定，见 `gpui-component/Cargo.toml:62-71`），缺少 iOS/Android 支持，并且依赖平台特定的图形抽象（`blade-graphics` / 原始的 `objc2-metal`），而不是一条干净的跨平台 `wgpu` 管线。
- **基于 `Makepad` 构建：** Makepad 自研的 `script_mod!` 虚拟机、自研的 turtle 布局（没有 Flexbox/CSS Grid），以及缺少 `accesskit` 和标准 Rust 生态类型（`kurbo`/`taffy`/`parley`），使它成为一座孤岛式的生态，而不是一个可组合的 Rust 库。
- **基于 `Iced` 或 `Slint` 构建：** Iced 的 Elm 架构迫使所有组件的动画/手势状态都经过顶层消息（或不透明的控件内部状态），并且缺少 `accesskit`；Slint 的 `.slint` DSL 和 GPLv3/商业许可，与一个采用宽松许可的、Rust 原生的库不相容。

---

## 7. Rune 架构的开放问题

1. **`parley` 高层 API 还是直接集成 `parley_engine`：** Rune 应该直接使用 `parley::LayoutContext`，还是依赖较新的、更底层的 `parley_engine` + `fontique` + `skrifa` crate（在 Parley 0.12 中引入，`parley/parley/Cargo.toml:37-39`），以避免在高频文本布局时产生中间的样式缓冲区分配？
2. **文本渲染双路径的切换阈值：** 在什么像素尺寸或变换状态下，Rune 应该在经过 `skrifa` + `vello_cpu` 微调的光栅字形图集（在 10–18px 的静态 UI 文本上最清晰）与 Makepad 式的 GPU Slug / MSDF 曲线求值器（在弹簧缩放/旋转/3D 变换期间没有瑕疵）之间切换？
3. **窗口层（`winit` 0.30/0.31 与 macOS/iOS 上的自研平台外壳）：** 对于 Rune 的帧节奏（`CADisplayLink` / `CAMetalDisplayLink` 120Hz ProMotion 同步、触控板手势阶段，以及透明/毛玻璃（vibrancy）窗口外观），`winit` 是否足够？还是 Rune 应该像 GPUI 和 Makepad 那样，自己持有一层薄薄的原生 `objc2` macOS/iOS 窗口外壳，而把 `winit` 作为 Linux/Windows/Web 的回退？
4. **零重编译的调参语法与 `Subsecond`：** Rune 是否应该直接从磁盘上的 `.rs` 源文件中解析 `#[knob]` / 样式宏字面量（就像 `makepad/platform/src/live_reload.rs:144` 中的 `makepad_platform::live_reload::extract_script_mod_from_file` 那样），以实现低于 5ms 的零重编译参数重载，并在 Rust 代码结构发生变化时，搭配可选的 `subsecond` 二进制补丁？
