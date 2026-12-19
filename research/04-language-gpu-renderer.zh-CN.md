# 04 — 语言、GPU API、2D 渲染器设计与输入到光子延迟

> 本文为 [04-language-gpu-renderer.md](04-language-gpu-renderer.md) 的中文翻译，内容以英文原文为准。

## 1. 摘要

Rune 的基础押注是 **Rust + 一层很薄的自研 GPU HAL（每个原生后端约 1,800 行代码），在 Apple 平台（macOS/iOS）上直接用 Metal，在 Linux/Windows/WebGPU 上用 `wgpu`；搭配混合式 Core Animation 合成器宿主（`NSGlassEffectView`/`UIVisualEffectView` + `CAMetalLayer`），以及 uber 图元实例化 SDF + Sparse-Strips/Slug 渲染器**。

1. **语言 — Rust（配少量 Swift/ObjC2 平台胶水层和 Dioxus `subsecond` 热补丁）：** 到 2026 年，Rust 仍是唯一同时具备以下条件的系统语言：无 GC 的确定性帧时间；生产级的文本/布局/无障碍 crate（`taffy`、`parley`、`harfrust`、`fontations`、`swash`、`accesskit`）；无畏的多线程后台工作；以及顶级的 LLM/智能体生成可靠性（编译器诊断加严格的类型/借用检查，能在运行前拦下幻觉）。它历来的弱点——1–3 秒的增量 UI 迭代——在 2025–2026 年已由 **ThinLink + 跳转表二进制热补丁（`subsecond`）**（<200–500 ms 的有状态 UI 补丁）加上 `-Zthreads=8`、`-Zshare-generics=y` 以及 `mold`/`wild`/Apple `ld_prime` 解决。
2. **GPU API — 自研薄 HAL（`RuneGpu`），Apple 上一等公民级的原生 Metal，其他平台用 `wgpu` 28+：** 到处都用纯 `wgpu`，或者手写四个原生后端，都不是最优解。在 macOS/iOS 上，原生 Metal（`objc2-metal`）加一棵浅层 `CALayer` 宿主树是必需的：零拷贝 `IOSurface` 视频/相机 surface、`NSGlassEffectView` 液态玻璃背景、与 `CATransaction` 同步的窗口缩放（`presentsWithTransaction`）、可编程 tile/framebuffer fetch，以及 EDR 余量都依赖它。在 Linux、Windows 和 Web 上，Zed 于 2026 年 2 月从 `blade-graphics` 迁移到 `wgpu`（[zed#46758](https://github.com/zed-industries/zed/pull/46758)，CPU 绘制时间中位数从 301 µs 降到 236 µs），证明 `wgpu` 现在已经足够快，既省去了数千行 Vulkan/D3D12 驱动怪癖的维护，又白得了 WebGPU。
3. **2D 渲染器 — 单 pass uber-SDF 图元 + 公有领域的 `Slug`（大号/变换文本与图标）+ `vello_gpu` Sparse Strips（复杂矢量图形）：**
   - **95% 的 UI**（圆角框、逐角半径、椭圆内边框、解析式 4 采样 `erf` 高斯投影/内阴影、斜面/高光表面材质、带 Jimenez IGN 三角抖色（dithering）的 Oklab 渐变，以及**解析式四边软裁剪遮罩**）在**一个实例化 uber-shader pass** 中渲染，无需几何细分，也没有任何中间 pass。
   - **文本**采用双路径管线：正文/代码文本（`≤ 32 px` 且轴对齐）使用清晰的带 hinting 灰度/子像素光栅图集（`R8Unorm`/`RGBA8Unorm`）；可缩放 canvas 文本、大标题、旋转/剪切的标签和单色矢量图标则无缝切换到 **Eric Lengyel 的 Slug 算法**（2026 年 3 月已捐献给公有领域，[EricLengyel/Slug](https://github.com/EricLengyel/Slug)，并已在 Makepad 的 `draw_text.rs` 中得到验证）。
   - **任意矢量路径**（图表、复杂 SVG、描边）使用 Linebender 2026 年的 **`vello_gpu` Sparse Strips** 管线（SIMD CPU 展平后生成 4×4 像素块），而不是重量级的全 GPU 计算 `vello` 或 CPU 三角形细分（`lyon`）。
4. **延迟 — 事件驱动、不限流的输入快速路径 + `CADisplayLink` 动画节奏（120 Hz ProMotion 上 < 6 ms p50）：** 等 display link 回调后才处理输入或获取 drawable，会增加 16–49 ms 的管线提前量（在 120 Hz macOS 上，窗口模式的 `CAMetalDisplayLink` 实测为 41.5 ms / 5 个刷新周期）。Rune 把离散输入与 `CADisplayLink` 解耦：按键、点击和触控板滚动会立即唤醒 UI 线程、更新状态、把 <0.4 ms 的 Metal pass 编码进 `maximumDrawableCount = 2` 的环形缓冲，并在紧接着的下一次扫描输出时呈现（120 Hz ProMotion 上输入到光子约 4–8 ms）；只有在弹簧动画或时间线动画进行中才启用 `CADisplayLink`（`preferredFrameRateRange`）。

---

## 2. 按主题的详细发现

### 主题 1：编程语言评估（2026 年格局）

#### 对比矩阵

| 维度 | Rust（2024 Ed. / 1.86+） | Swift 6.3 / 6.4 | Zig 0.15 / 0.16-dev | C++23 / C++26 | Odin / Jai / Mojo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **运行时性能与尾延迟** | **A+**（无 GC，没有无处不在的 ARC 原子操作流量，SIMD 通过 `wide`/`std::simd`） | **B+**（ARC retain/release 流量与存在类型装箱，除非仔细标注） | **A+**（手动分配器，`@Vector` SIMD，无隐藏控制流） | **A+**（零成本抽象，成熟的 intrinsics） | **A**（Odin/Jai 手动内存管理；Mojo 专注 AI 内核） |
| **平台覆盖（macOS、iOS、Win、Linux、Android、Web）** | **A+**（到处都是 Tier-1 原生 + `wasm32-unknown-unknown` <1 MB） | **B**（macOS/iOS 为 A+；6.3 新增 Android SDK；Wasm 6.2+ 仍然臃肿；Linux/Win GUI 不成熟） | **A**（到处都能交叉编译；移动端/Web 绑定需要手写 C 胶水） | **A**（通过 CMake/Emscripten 到处可用，打包痛苦） | **C**（Odin/Jai 在 iOS/Android/Web 上薄弱；Mojo 没有 GUI 目标） |
| **UI 生态（文本、布局、无障碍）** | **A+**（`taffy`、`parley`、`harfrust`、`fontations`、`swash`、`accesskit`、`kurbo`） | **C**（仅限 Apple 的 `CoreText`/`NSAccessibility`；没有任何跨平台对应物） | **C**（封装 C 库：`harfbuzz`、`freetype`、`stb_truetype`；没有 `accesskit`） | **A-**（`HarfBuzz`、`Skia`、`DirectWrite`、`Yoga`、`ICU` —— C++ 依赖很重） | **D**（必须从头绑定 C 库） |
| **增量编译速度** | **B**（接近冷启动的 crate 重建 0.8–2.5 s；用 `subsecond` ThinLink 则 **<0.4 s**） | **B-**（Swift Build 6.4 对小模块很快，对重泛型/宏很慢） | Linux x86_64 上 **A+**（通过 `Elf2` <150 ms）；macOS arm64 上 **C+**（Mach-O 增量仍在开发中） | **C**（头文件/模块膨胀；增量链接 2–10 s） | **A+**（Odin 约 0.3 s；Jai 完整构建 <0.2 s） |
| **热重载友好度** | **A-**（`subsecond` 跳转表二进制补丁 + dylib 状态保留） | **A-**（`@_dynamicReplacement` + Mach-O `-bundle_loader`，macOS 上约 100–300 ms） | **B+**（干净的 C ABI `dlopen` 状态重载） | **B**（Windows 上用 Live++；macOS 上 `dlopen` 脆弱） | **A**（Odin/Jai 的 DLL 重载很简单） |
| **智能体可写性（LLM 生成）** | **A+**（详尽的 `rustc`/Clippy 错误引导自主自修复；语料庞大） | **B+**（Swift 6 严格并发的 region 错误经常绊倒 LLM） | **C+**（0.14→0.15→0.16 的 stdlib/build.zig 变动导致 LLM 语法过时） | **B**（模板 SFINAE 错误和 UB 能逃过编译器检查） | **D**（训练语料小；Jai 仍是封闭测试） |
| **内存与线程安全** | **A+**（`Send`/`Sync` 在编译期保证无数据竞争；`unsafe` 隔离在 FFI 内） | **A**（Swift 6 数据竞争安全 + ARC，但循环引用会泄漏） | **C**（Debug 下做空间检查，生命周期/线程纪律靠手动） | **D**（释放后使用、迭代器失效、数据竞争） | **C**（手动内存管理） |

#### 主要竞争者深入分析

1. **2026 年 Rust 的编译时间与热重载现状：**
   - **编译器与链接器的进步：** [2025 Rust Compiler Performance Survey](https://blog.rust-lang.org/2025/09/10/rust-compiler-performance-survey-2025-results) 指出，单 crate 增量重建以及 `cargo check`/`cargo build` 缓存拆分是最大痛点。2026 年，启用并行前端（`-Zthreads=8`）、`-Zshare-generics=y`、`-Cdebuginfo=line-tables-only` 和快速链接器（macOS 上的 `ld_prime`，Linux 上的 `mold` 或增量式 [`wild`](https://github.com/davidlattimore/wild)），可将工作区增量重建时间缩短 30–45%。
   - **Cranelift（`rustc_codegen_cranelift`）：** 据 [February 2026 Rust Project Goal](https://goals.rust-lang.org/2026/improve-cg_clif-performance.html)，在 16 核机器上增量构建 Zed 时，配合 `-Cdebug-info=line-tables-only`，Cranelift 目前比 LLVM **快 12%**（在整个 `rustc` 基准测试套件上快 10–15%），2026 年的路线图还计划做内存中的机器码缓存守护进程，目标是后端提速 2 倍。
   - **Subsecond（`subsecond` 0.7）二进制热补丁：** 由 Dioxus 构建（[`docs.rs/subsecond/0.7.10`](https://docs.rs/subsecond/0.7.10/subsecond/)），`subsecond` 引入了 **ThinLinking**（自动动态链接工作区依赖 + 目标文件 diff + 运行时跳转表）。开发者或智能体编辑某个 UI 视图函数时，只有被修改的函数会被重新编译成一个很小的补丁对象，并通过跳转表重定向，无需重启进程，也不丢失应用状态，把 Rust 的增量 UI 迭代缩短到 **< 500 ms**（叶子视图编辑通常为 150–350 ms）。
   - **编译时间的架构纪律：** Zed 里 GPUI 编译慢，主要是因为对庞大的视图树做单态化（`Div::child(impl IntoElement)`），并把 10 万多行代码塞进单个巨型 crate。让 Rune 的元素树在容器边界保持类型擦除（`SmallVec<[AnyElement; 4]>`），并把控件 crate 干净地拆分，即使没有热补丁，标准的增量 `cargo build` 也能保持在 1.2 s 以内。

2. **Zig（2026 年的 0.15 / 0.16-dev）：**
   - Ghostty 证明了 Zig + Metal + AppKit/SwiftUI（`libghostty`）可以交付出色的 macOS/Linux 终端。
   - **Zig 为什么不适合 Rune：** 第一，Zig 旗舰的增量编译（`-fincremental` + 原地二进制补丁）可以在 `x86_64-linux`（`Elf2`）上工作，但在 `aarch64-macos`（我们的主要目标）上，自托管 `aarch64` 后端和 Mach-O 增量原地链接器到 2026 年仍不完整（[ziglang/zig#21165](https://github.com/ziglang/zig/issues/21165)）。第二，Zig 会迫使 Rune 放弃整套纯 Rust 的 Linebender/AccessKit 技术栈（`taffy`、`parley`、`harfrust`、`fontations`、`accesskit`），退回到对 `HarfBuzz`/`FreeType` 的 C FFI，并且要从头写一棵跨平台无障碍树。第三，由于 0.13、0.14、0.15 和 0.16 之间的破坏性变更，LLM 经常对 Zig 的 `build.zig` 和 `std.Io` API 产生幻觉。

3. **Swift（2026 年的 Swift 6.3 / 6.4）：**
   - Swift 在跨平台上取得了实质进展：[Swift 6.3](https://www.swift.org/blog/swift-6.3-released/) 发布了官方 Android SDK，[Swift 6.4](https://www.swift.org/blog/) 默认使用统一的 `Swift Build` 引擎，`JavaScriptKit` 优化了 Wasm 桥接。Kit 自己的 `hot-reload-kit` 展示了在 macOS 上通过 `@_dynamicReplacement` 和 `-bundle_loader` 实现 100–300 ms 的热重载。
   - **Swift 为什么不适合做核心语言（但很适合做 Apple 宿主胶水层）：** 在 Apple 平台之外，Swift 没有跨平台的 GUI/文本/无障碍生态；Wasm 二进制带着沉重的运行时，除非限定在 Embedded Swift；而在密集的保留式/即时 UI 树上遍布的 ARC 引用计数，会带来原子 retain/release 流量和意外的闭包循环引用。不过，通过 `objc2` 用约 500 行 Swift/Objective-C 做 macOS/iOS 系统集成（例如 `NSGlassEffectView`、菜单栏、`RPSystemBroadcastPickerView`、分享面板，如 `launcher/native/LauncherView.swift` 中所做），非常轻松，也强烈推荐。

4. **C++23/26、Odin、Jai、Mojo：**
   - **C++** 缺乏内存安全，头文件/构建碎片化，使无畏的多线程 UI 状态调度变得危险。
   - **Odin** 和 **Jai** 编译很快，擅长独立游戏，但几乎没有无障碍、国际化文本整形或移动/Web 平台基础设施，LLM 训练语料也很小。
   - **Mojo** 专注于异构 AI/张量计算，没有桌面/移动窗口系统或 UI 生态。

---

### 主题 2：GPU API 与合成器集成

#### 被分析的竞争者

1. **macOS 与 iOS 上的原生 Metal（`objc2-metal`）：**
   - **来自 GPUI、Scrawl 和 Makepad 的证据：**
     - GPUI 最初的 macOS 渲染器（`kitlangton/gpui/src/platform/mac/metal_renderer.rs:1-850`）是 **850 行 Rust**。
     - Kit 在 Scrawl 中的生产级录音胶囊渲染器（`scrawl/src/native/pill/mod.rs:1-420` + `pill.metal:1-369`）**总共约 790 行**，在 `NSGlassEffectView` 之上的 `CAMetalLayer` 上直接驱动 3 pass 可分离高斯模糊 + SDF 胶囊管线。
     - Makepad 的直接 Metal 后端（`makepad/platform/src/os/apple/metal.rs:1-1100`）提供了直接的 `IOSurface` 跨进程纹理共享，以及精确的 `MTLCommandBuffer` GPU 起止时间戳（`GPUStartTime`/`GPUEndTime`，第 318–326 行）。
   - **`wgpu` 在 Apple 上隐藏或复杂化的能力：**
     - **可编程 Framebuffer Fetch / Tile 内存（`[[color(0)]]`、`[[imageblock_data]]`、`[[raster_order_group(0)]]`）**：Apple Silicon 是基于 tile 的延迟渲染器（TBDR）。Rive 的 Metal 着色器（`rive-runtime/renderer/src/shaders/metal.glsl:301-450`）直接在片上 tile SRAM（`[[color(IDX)]]`）中读写 4 个像素本地平面（`colorBuffer`、`clipBuffer`、`scratchColorBuffer`、`coverageCountBuffer`），系统内存带宽开销为零。`wgpu` 在 Metal 上不暴露多平面 tile 内存/可编程混合。
     - **零拷贝视频与相机（`CVMetalTextureCache` / `IOSurface`）**：GPUI 的 `surface_fragment`（`shaders.metal:874-890`）直接从 `CVPixelBuffer` 硬件解码器采样双平面 `Y`（`R8Unorm`）和 `CbCr`（`RG8Unorm`）的 `IOSurface` 平面，没有 CPU/GPU 拷贝。
     - **实时缩放同步（`presentsWithTransaction`）**：GPUI（`zed/crates/gpui_macos/src/window.rs:3202,3328`）和 Scrawl（`scrawl/src/native/pill/mod.rs:403-417`）都在窗口缩放/frame 变化期间的 `CATransaction` 内切换 `layer.setPresentsWithTransaction(true)`，使 Metal 内容不会落后于窗口边框。
     - **预编译 `.metallib` 即时启动**：`xcrun metal` 在 `build.rs` 阶段把 `.metal` 编译成二进制 `.metallib`。启动时 `newLibraryWithData` 的加载时间 **< 0.5 ms**，而运行时 WGSL→Naga→MSL 字符串转换 + `newLibraryWithSource` 需要 15–60 ms。

2. **`wgpu`（2026 年的 v28+）对比 `blade-graphics`：**
   - 历史上，`wgpu` 的状态跟踪和校验开销很重，促使 Zed 为 Linux/Windows 采用 Kvark 更轻量的 `blade-graphics`。
   - **2026 年的关键更新：** 2026 年 2 月，Zed 合并了 [PR #46758 ("Migrate from blade-graphics to wgpu")](https://github.com/zed-industries/zed/pull/46758)（`zed/crates/gpui_wgpu/src/wgpu_renderer.rs`）。该 PR 中的基准测试显示，相比 `blade-graphics`，**`wgpu` 把 CPU 绘制时间中位数从 301.29 µs 降到了 235.67 µs（-21.8%）**，同时增加了用于子像素文本 AA 的 `wgpu::Features::DUAL_SOURCE_BLENDING`（`wgpu_renderer.rs:781-795`）、管线磁盘缓存（`PipelineCache`）、Vulkan/Wayland 稳定性修复，以及 WebGPU/WebGL2 目标。
   - **权衡：** `wgpu` + `naga` 会给剥离符号后的二进制增加约 2.5–3.8 MB，并把 WGSL 翻译成各后端的着色器。如果把它作为 macOS/iOS 上的*唯一*后端，对 Apple 特有能力来说是不可接受的代价；但对 Linux（Vulkan）、Windows（D3D12/Vulkan）、Android 和 Web（WebGPU）来说是**压倒性的收益**。

3. **SDL3 `SDL_gpu`、Google `Dawn` 和 Flutter `Impeller`：**
   - **`SDL_gpu`（随 SDL 3.2+ 发布）：** 干净的 C API，二进制体积约 400 KB，适合游戏，但缺少 `wgpu` 的 Rust 安全性、storage buffer 的易用性、可移植的双源混合设置，以及 WebGPU 浏览器集成。
   - **Dawn：** 为 Chromium 的 WebGPU 提供支持；C++ 构建（CMake/GN + `tint` + `spirv-tools`）会给二进制增加 8–15 MB，C++ 构建时间也很重。
   - **Flutter Impeller：** 证明了 **100% AOT 编译着色器**（`impellerc`）的价值，可以消除运行时 PSO 编译带来的卡顿——Rune 必须通过构建期的 `.metallib` / SPIR-V / DXIL / WGSL 校验来借鉴这一点。

4. **混合式 Core Animation（`CALayer` 树 + 自定义 Metal）对比纯单 Drawable：**
   - **macOS/iOS 实际是怎么工作的：** WindowServer 合成器本身就是一个硬件加速的 `CALayer` 树求值器，带有直接的显示控制器扫描输出平面。
   - **`CALayer` 比自定义着色器做得更好的地方：**
     - **系统材质与液态玻璃（`NSGlassEffectView` / `NSVisualEffectView`）：** 私有的 WindowServer 背景滤镜在应用 GPU 零开销的前提下，对应用*背后*的窗口做模糊和折射。Zed（`gpui_macos/src/window.rs:301,3810`）和 Scrawl（`scrawl/src/native/pill/mod.rs:348-380`）都把 `NSVisualEffectView` / `NSGlassEffectView` 放在透明的 `CAMetalLayer` 后面。
     - **进程外的 HDR 视频与 WebView（`AVSampleBufferDisplayLayer`、`WKWebView`）：** 由 WindowServer 直接通过硬件平面合成，无需唤醒 UI 渲染 pass。
   - **`CALayer` 做得不好的地方（避免每个控件一个 Layer）：** 为普通按钮/行分配数百个 `CALayer` 会带来 Core Animation IPC 序列化开销、布局与 GPU 之间的不同步，并破坏跨平台行为。
   - **最佳平衡点（「浅层合成器宿主」）：** 1 个根 `NSGlassEffectView`/`NSVisualEffectView` + 1 个承载全部 2D UI 的主 `CAMetalLayer` + 仅为硬件视频/相机/WebView 开洞而设的可选同级原生 `CALayer`。

---

### 主题 3：2D UI 渲染器设计

#### 3.1 实例化 SDF 图元与解析式表面着色
- **GPUI 的基线（`kitlangton/gpui/src/platform/mac/shaders.metal:102-545`）：**
  - 把 `Shadow`、`Quad` 和 `Underline` 绘制为实例化的 4 顶点单位四边形，从 storage/constant buffer（`[[buffer(QuadInputIndex_Quads)]]`）读取逐实例结构体。
  - `quad_fragment` 计算精确的外圆角框 SDF（`quad_sdf_impl`，第 1065 行）和内边框 SDF（`quarter_ellipse_sdf`，第 440 行），后者能处理非均匀边框宽度（`top != left`），另有按周长参数化的虚线边框（`dash_alpha`，第 421 行）。
  - **GPUI 的局限：** 因为 `Shadow`、`Quad` 和 `Border` 在 `scene.rs`（`zed/crates/gpui/src/scene.rs:88-115`）中是各自独立的图元批次，带投影、背景填充、内高光和边框的按钮会产生多个绘制实例，或者需要打断批次的 z 序排序。
- **Makepad 的解析式 `Material` 突破（`makepad/draw/src/shader/surface.rs:27-165`）：**
  - 在*单个*片元 pass 中，纯粹作为有符号距离 `d` 的函数，计算**斜面轮廓与法线（`m_normal`）**、**包裹式 Lambert 漫反射 + Blinn-Phong 高光（`m_lit`）**、**边缘环境光遮蔽（`m_ao`）**、**边缘光（`m_rim`）**、**天空盒光泽（`m_gloss`）**，以及 **4 采样 `erf` 高斯内/外阴影（`box_cov`）**！
- **解析式投影与内阴影：**
  - GPUI（`shaders.metal:525-542,1087-1104`）和 Makepad（`sdf.rs:10-76`）都使用 Evan Wallace 的可分离公式：沿 X 方向用多项式 `erf()` 近似（`blur_along_x`）得到精确的闭式一维高斯积分，再沿 Y 方向用限制在 `[-3σ, +3σ]` 内的 4 步中点求积做积分。
  - **值得从 GPUI 偷师的关键细节（`shaders.metal:541,1170-1177`）：** 8 位 `BGRA8Unorm` 帧缓冲在柔和阴影和 Oklab 渐变的 `[0.0, 0.02]` alpha 尾部会出现可见的色带。GPUI 加入了**带 2 采样三角 PDF（`±1/255` 振幅）的 Jimenez 交错梯度噪声（IGN）**，并用 `smoothstep(0.0, 0.02, alpha) * smoothstep(1.0, 0.98, alpha)` 调制，每像素只需 3 条 ALU 指令，就彻底消除了阴影和渐变的马赫带。
- **Rune 的 uber 图元升级：**
  - 把圆角/Squircle（G2 连续的 $L^p$ 超椭圆选项）框 + 边框 + 内阴影/斜面/边缘光 + 外阴影合并进一个 128 字节的 `UberQuad` 实例结构体，这样一整张带样式的卡片只需 **1 个实例**、**1 次 SDF 计算**就能渲染。

#### 3.2 矢量路径与曲线：2026 年对决

| 技术 | 代表引擎 | 工作原理 | CPU 开销 | GPU 开销与内存 | 对 Rune 的结论 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CPU 三角形细分** | `lyon`、Iced 回退、GPUI 旧版 | CPU 上做 Ear-clipping / 扫描线 → 索引三角形 | **高**（复杂路径 0.5–4 ms；对动画变形很差） | 片元开销低，顶点数高，需要 4× MSAA | **避免**（动态矢量 UI 会卡在 CPU 上） |
| **Loop-Blinn + 4× MSAA 中间纹理** | GPUI（`shaders.metal:737-838`） | CPU 对外壳三角化；片元着色器求解 $u^2 - v$ 并写入全视口 4× MSAA 纹理，然后 blit | 中（CPU earcut 外壳） | **高**（分配全窗口 4× MSAA 纹理 + resolve + blit pass） | **避免**（对小图标是巨大的内存与带宽浪费） |
| **完整计算管线** | `vello`（经典 compute） | 9 个以上 compute 阶段（pathtag、bbox、flatten、bin、tile、backdrop、coarse、fine） | 很低 | **基线高**（即使只有 1 条路径也有约 0.4–0.8 ms 的 dispatch 开销；着色器复杂） | **避免**（Linebender 2026 年已将其移入 `research/`） |
| **Sparse Strips（CPU+GPU 混合）** | `vello_gpu` / `vello_hybrid`（`vello/ARCHITECTURE.md`） | SIMD CPU 展平 + 切成 4×4 像素 alpha strip；简单的实例化 GPU 光栅 pass | 低（通过 NEON/AVX 约 50–200 µs） | **很低**（简单的顶点/片元着色器，没有 compute dispatch 开销） | **用于通用矢量图/图表/复杂 SVG，值得借鉴** |
| **GPU 直接二次 Bézier 缠绕数** | **Slug**（[EricLengyel/Slug](https://github.com/EricLengyel/Slug)，`makepad/.../draw_text.rs:42-350`） | 曲线只存一次到 `curve_texture` + 水平/垂直 `band_texture`；片元着色器对精确根做射线求交 | **每帧为零**（每个字形/图标只上传一次 em 空间静态数据） | **低**（任意缩放/旋转/透视下都有精确的解析式 AA；图集零失效） | **用于大号/变换文本与矢量图标，值得借鉴！** |
| **PLS / 原子解析覆盖率** | Rive（`draw_raster_order_path.frag`） | 顶点着色器中做三次曲线细分 + 在 tile 内存（`[[color(n)]]`）中精确累积缠绕数 | 低 | 对 10,000 条路径的动画极快；需要 tile 内存/ROV 着色器变体 | 作为嵌入 `.riv` 文件的可选插件 |

- **为什么 2026 年 3 月 Slug 捐献给公有领域会改变一切：**
  - 2026 年 3 月 17 日，Eric Lengyel 把美国专利 `#10,373,352`（Slug GPU Bézier 渲染）捐献给了公有领域（[`github.com/EricLengyel/Slug`](https://github.com/EricLengyel/Slug)）。
  - Makepad 立刻在 `makepad/draw/src/text/slug_atlas.rs:1-200` 和 `draw_text.rs:41-350` 中集成了 Slug。
  - 在 Slug 中，字形或 SVG 图标的二次 Bézier 曲线（三次曲线通过 `CUBIC_TO_QUAD_TOLERANCE = 0.05` 拆分一次）会在 em 空间中**一次性**上传到只追加的 `RGBA32F`/`RGBA16F` `curve_texture`，并按水平和垂直空间 band（`band_texture`）建立索引。顶点着色器在屏幕空间把包围四边形膨胀 0.5 px（`slug_dilate`），片元着色器只扫描与该像素水平/垂直 band 相交的曲线（`scan_horizontal_list`、`scan_vertical_list`），并使用 Lengyel 的位移根资格码 `(u32(11892) >> shift) & u32(257)`（`draw_text.rs:237`）来避免数值上的边缘缺失。
  - **结果：** 文本和 UI 图标可以无限缩放、旋转、做 3D 透视和缩放动画，**零 CPU 重新光栅化、零字形图集抖动**。

#### 3.3 文本渲染：混合光栅图集 + Slug
- **为什么不对*所有*文本都用 Slug？** 在正文字号（2× Retina 上 `11–18 px` = `22–36` 设备像素）下，一次 `R8Unorm` 纹理采样只需 1 次纹理读取（约 2 个 GPU 周期），并且保留了平台特有的 stem darkening / 光学 hinting（macOS 上的 `CoreText`、Windows 上的 `DirectWrite`、Linux 上的 `fontations`+`swash` 自动 hinting）。Slug 每像素需要 4–10 次纹素读取加二次方程求根运算。
- **Retina 上的子像素与灰度 AA（2026）：**
  - 在 macOS 上，Apple 在 Mojave 中从 CoreGraphics 移除了子像素 LCD 布局，所有现代 Mac/iPhone 都配备 ≥2× 的 Retina 面板（许多 OLED 或 mini-LED 面板，如 iPad Pro M4 / iPhone，采用非 RGB 条纹的子像素排布）。不过，CoreText 仍会应用**字体平滑 / stem darkening**（`CGContextSetAllowsFontSmoothing`）。
  - 如 `scrawl/src/native/pill/atlas.rs:133-201` 所证明的，用 CoreText 把字形光栅化到 `R8Unorm` 货架式打包图集（对小数 X 偏移使用 2×2 子像素分箱定位），显存占用比 `RGBA8` 少 4 倍，并且一个 pass 就能完成混合。
  - 对于 Windows/Linux 的 1× 外接显示器，`wgpu::Features::DUAL_SOURCE_BLENDING`（如 `zed/crates/gpui_wgpu/src/wgpu_renderer.rs:781-795` 中的实现）可以在一次绘制调用里做正确的逐通道 RGB 子像素 alpha 混合。
- **Rune 的混合文本规则：**
  - **静态缩放的轴对齐文本 `≤ 32 pt`：** 使用货架式打包的 `R8Unorm`（macOS/iOS Retina）或 `RGBA8` 双源子像素（1× Windows/Linux）字形图集，键为 `(FontId, GlyphId, FontSizeFixed, SubpixelBinX)`。
  - **文本 `> 32 pt`、任何旋转/倾斜/3D 变换的文本，或正在经历连续缩放/缩放动画的文本：** 直接通过 **Slug**（`SlugAtlas`）渲染，从而消除臭名昭著的「缩放图集发糊」，以及「双指缩放时 100 MB 图集的淘汰风暴」。

#### 3.4 模糊、背景滤镜与峰值 Alpha 可读性
- **窗口级背景模糊（应用 GPU 零开销）：** 委托给 `NSGlassEffectView`（macOS 26+）/ `NSVisualEffectView`（macOS 14–15）/ `UIVisualEffectView`（iOS）/ `DwmEnableBlurBehindWindow` / `Mica`（Windows）。
- **应用内元素背景模糊（`backdrop-filter: blur()`）：**
  - 大半径（`σ > 6 px`）使用 **Dual Kawase 金字塔**：每个 pass 下采样 2×（4 采样双线性偏移 `(±1, ±1)`），共 $N$ 级（通常 2–3 级，降到 1/4 或 1/8 分辨率），然后每个 pass 上采样 2×（8 采样 tent 滤波），并严格限制在模糊元素的脏区/裁剪包围矩形内。在 1/4 分辨率下，对一个 400×300 的弹出层做模糊，在 Apple M 系列 GPU 上只需 **< 60 µs**。
  - 动画变形与小模糊（`σ ≤ 6 px`）使用**可分离一维高斯 + 峰值 Alpha 增强**：直接借鉴 Kit 的 `scrawl/src/native/pill/pill.metal:208-360`。模糊 UI 元素（如变形中的胶囊标签或交叉淡入淡出的图标）时，标准高斯模糊会降低峰值 alpha，让文本看起来发灰。Scrawl 的 `composite_fragment`（`pill.metal:326-349`）计算 `boost = 1.0 + smoothstep(0.0, 0.35, b) * 2.5` 和 `pow(a, 1.0 / boost)`，使模糊中的文本在整个过渡过程中保持清晰明亮。

#### 3.5 每个裁剪边缘上低成本的软边渐变遮罩
- **问题：** 传统 UI 引擎裁剪滚动视图和容器的方式，要么是硬件 `glScissor`/`setScissorRect`（像素级硬边，只能轴对齐），要么是硬件 `[[clip_distance]]` 平面（GPUI `shaders.metal:56,80`，硬边），要么是离屏遮罩纹理（代价高昂的 render pass 切换）。内容滚到标题栏之下或胶囊变宽时，硬裁剪显得很突兀；开发者希望在上/下/左/右裁剪边缘有 6–16 px 的软 alpha 渐隐，又不想分配离屏图层。
- **零 pass 方案（解析式软裁剪遮罩 + 空间门控）：**
  1. **逐片元解析式圆角裁剪与四边羽化：** 每个绘制实例带一个 `clip_index: u32`，索引到 GPU 上紧凑的 `ClipStackBuffer`。每个 `ClipNode`（32 字节）存储：
     - `bounds: float4`（`origin.xy, size.zw`）
     - `corner_radii: float4`（`tl, tr, br, bl`）
     - `edge_feather: half4`（`top, right, bottom, left` 的羽化距离，单位为缩放后像素；`0.0` = 清晰的 1px 抗锯齿 SDF 裁剪；`> 0.0` = 在 `edge_feather` px 范围内做平滑渐变遮罩渐隐！）。

     在片元着色器中，计算裁剪约需 8 条 ALU 指令：
     ```metal
     // Signed distance to the rounded clip rect (negative inside, positive outside)
     float clip_sdf = quad_sdf(frag_pos, clip.bounds, clip.corner_radii);
     float hard_aa = saturate(0.5 - clip_sdf);
     // Directional 4-edge soft gradient fade inside the clip rect
     float4 dist_to_edges = float4(
         frag_pos.y - clip.bounds.origin.y,                          // top
         (clip.bounds.origin.x + clip.bounds.size.x) - frag_pos.x,   // right
         (clip.bounds.origin.y + clip.bounds.size.y) - frag_pos.y,   // bottom
         frag_pos.x - clip.bounds.origin.x                           // left
     );
     float4 edge_alpha = saturate(dist_to_edges / max(float4(clip.edge_feather), float4(1e-4)));
     // Hermite smoothstep across each feathered edge
     edge_alpha = edge_alpha * edge_alpha * (3.0 - 2.0 * edge_alpha);
     float clip_mask = hard_aa * edge_alpha.x * edge_alpha.y * edge_alpha.z * edge_alpha.w;
     color *= clip_mask; // Premultiplied alpha modulation
     ```
  2. **逐元素 SDF 空间门控（借鉴 `scrawl/src/native/pill/model.rs:146-184`）：** 当某个元素位于正在变形的容器（如胶囊或收起的侧边栏）内时，在 CPU 或顶点着色器上计算 `box_clearance`（容器的解析式 SDF 在子元素包围盒周围的余量），得到连续的 `presence = smoothstep((room + feather) / feather)` 乘数，在子元素碰到边框之前就驱动不透明度以及细微的缩放/模糊。
  3. **结果：** 每个滚动视图、溢出容器、圆角卡片和变形胶囊，都能获得任意圆角裁剪**以及**独立的上/右/下/左软渐变渐隐遮罩，**零离屏纹理、零模板缓冲、零 render pass 中断**。

#### 3.6 图层、离屏缓存与组不透明度
- **何时需要离屏 pass：** 仅限于 (a) 真正的组不透明度（容器上 `0.0 < opacity < 1.0` 且子元素*相互重叠*，此时逐元素 alpha 会显出内部接缝），(b) 容器级 `backdrop-filter` / `filter: blur()`，或 (c) 显式缓存的复杂子树（`will_change` / `cache_layer`）。
- **Apple Silicon 上的 tile 本地组不透明度捷径：** 当一个 `opacity < 1.0` 的组能放进单个 pass 且不需要模糊时，Metal 可编程混合（tile 内存中的 `[[color(0)]]` 暂存平面，如 Rive 在 `draw_raster_order_path.frag:10` 中的 `scratchColorBuffer`）可以在片上 tile 内存里合成该组，并把它混合到主颜色平面上，全程无需分配或把带宽冲刷到离屏纹理！
- **瞬态纹理池：** 对确实跨像素邻域的效果（模糊），维护一个按 2 的幂/分桶的 `MTLTexture` / `wgpu::Texture` 池，并按帧龄淘汰（空闲 120 帧后淘汰）。

#### 3.7 损伤追踪、局部呈现与 120 Hz 功耗成本
- **120 Hz 的功耗现实：**
  - 即使只有一个 2×18 px 的文本光标在闪烁，以 120 Hz 运行全窗口 4K/5K Metal render pass 也会消耗 4–9 W 的整包功耗。
  - 完全静止时（零脏视图、零活动弹簧动画），Rune **必须每秒绘制 0 帧**（0% CPU，0% GPU）。
- **Metal 与 D3D12/Vulkan 上的局部呈现与损伤追踪：**
  - Metal 的 `CAMetalLayer` **没有**与 `EGL_KHR_swap_buffers_with_damage` 或 `IDXGISwapChain1::Present1(DirtyRects)` 等价的接口——当你呈现一个 `CAMetalDrawable` 时，WindowServer 会把该 drawable 当作完整 surface，而且由于 `nextDrawable` 在 2–3 个缓冲区的环（`maximumDrawableCount`）中循环，直接往 `nextDrawable()` 里只渲染脏 scissor 矩形，会让 scissor 矩形之外残留 2–3 帧之前的旧内容！
  - **如何让 Metal 上的损伤追踪真正生效：**
    1. **持久化后备纹理 + scissor 脏区渲染：** 把 UI 场景渲染到单个持久的 `MTLTexture`（`StorageModePrivate`、`BGRA8Unorm` / `RGBA16Float`）中，使用 `MTLLoadActionLoad` 和 `setScissorRect(dirty_bbox)`，让 Apple Silicon 的 TBDR GPU 只对与 `dirty_bbox` 重叠的 tile 着色。然后编码一次硬件 blit（`MTLBlitCommandEncoder::copyFromTexture`）或带 scissor 的拷贝到 `CAMetalDrawable`。在 Apple Silicon 统一内存上，5K 缓冲区按 tile 对齐的 blit 耗时约 80 µs，却能在局部更新（如打字或光标闪烁）时省下 95% 以上的片元着色器执行。
    2. **ProMotion 动态帧率缩放（`preferredFrameRateRange`）：** 使用 `CADisplayLink` 的 `CAFrameRateRangeMake(min, max, preferred)`（[Apple ProMotion Docs](https://developer.apple.com/documentation/quartzcore/optimizing-iphone-and-ipad-apps-to-support-promotion-displays)）：
       - 交互式滚动、拖拽或快速弹簧速度：`CAFrameRateRangeMake(80, 120, 120)`（8.33 ms）。
       - 弹簧动画的收尾阶段（`velocity < threshold`）或轻微的转圈/脉冲动画：`CAFrameRateRangeMake(30, 60, 60)` 或 `24–48 Hz`。
       - 光标闪烁 / 静态定时器：**暂停 display link**，仅在闪烁切换时通过定时器调度。

#### 3.8 广色域（Display P3）、EDR/HDR、线性混合与抖色
- **颜色管线：**
  - 颜色以 sRGB、Display P3 或 **Oklab / Oklch**（感知均匀的明度/色度）书写。
  - 渐变在 **Oklab**（如 GPUI `shaders.metal:950-988,1225`）或线性 Display P3 中插值，并配合 Jimenez IGN 三角抖色（`±1/255`）。
  - **Surface 格式：** 默认 `MTLPixelFormatBGRA8Unorm`，在广色域显示器上配 `CGColorSpaceCreateWithName(kCGColorSpaceDisplayP3)`（内存带宽比 `RGBA16Float` 少 50%）；只有当场景中挂载了 HDR/EDR surface 或镜面 HDR 高光（> 1.0 余量）时，才动态升级到 `MTLPixelFormatRGBA16Float` 并设置 `wantsExtendedDynamicRangeContent = YES`。

---

### 主题 4：输入到光子的延迟架构

#### 4.1 真实世界的延迟测量（macOS 与 iOS，2025–2026）

| 系统 / 基准测试 | 显示刷新率 | 实测输入到光子（p50 / p99） | 架构原因 |
| :--- | :--- | :--- | :--- |
| **硬件 + 操作系统合成器下限**（窗口模式 macOS ProMotion） | 120 Hz（8.33 ms） | **约 4.2–8.5 ms** | USB/SPI 键盘扫描（约 1 ms）+ AppKit 事件投递（约 0.5 ms）+ GPU 渲染（<0.5 ms）+ WindowServer 下一次扫描输出（0–8.33 ms） |
| **Blackbird Terminal**（[`vtebench-2026-04-20.md`](https://github.com/conjfrnk/blackbird/blob/main/docs/benchmarks/vtebench-2026-04-20.md)） | 120 Hz ProMotion | **p50 ≤ 6 ms，p99 ≤ 20 ms**（CI 门禁） | 直接由事件触发渲染，不等待 display link 提前量 |
| **Alacritty 0.17**（[`komsit37/ghostty-input-latency`](https://github.com/komsit37/ghostty-input-latency)，2026 年 7 月） | 60 Hz（16.67 ms） | **p50 17.9 ms**（比 14 ms 的采集下限高约 4 ms） | PTY/按键事件触发立即重绘；`maximumDrawableCount = 2` |
| **Ghostty 1.3.2**（[`komsit37/ghostty-input-latency`](https://github.com/komsit37/ghostty-input-latency)，2026 年 7 月） | 60 Hz（16.67 ms） | **p50 58.6 ms**（比 Alacritty 慢约 40 ms） | 帧调度排队 / 多个刷新周期的 display-link 管线提前量 |
| **`CAMetalDisplayLink` 窗口模式**（[`rrva/metal-display-link-pacing`](https://github.com/rrva/metal-display-link-pacing)，2026） | 60 Hz / 120 Hz | 回调 → 屏幕为 **66.5 ms（60 Hz）/ 41.5 ms（120 Hz）** | 窗口模式的 `CAMetalDisplayLink` 比其回调提前 **3 个刷新周期（60 Hz 下 49.8 ms）** 或 **5 个刷新周期（120 Hz 下 41.5 ms）** 的目标！ |
| **Zed（`gpui_macos`）** | 120 Hz ProMotion | **约 12–20 ms** | `CVDisplayLink` io 线程 → GCD `DispatchSource` → 主线程 `step()`（`display_link.rs:122-160`），比直接由输入触发绘制多 1 个刷新周期 |

#### 4.2 为什么误用 `CAMetalDisplayLink` 和 `CVDisplayLink` 会增加延迟
1. **`CAMetalDisplayLink` 陷阱：** Apple 在 macOS 14 / iOS 17 引入了 `CAMetalDisplayLink`，带有 `preferredFrameLatency`（只接受 `1.0` 或 `2.0`）。但 Apple 的文档指出：*"The final latency may be bigger if the system needs more time, such as for windowed modes on macOS."* 2026 年的独立实测（[`rrva/metal-display-link-pacing`](https://github.com/rrva/metal-display-link-pacing)）证明，在 **macOS 窗口模式**下，`CAMetalDisplayLink` 会把回调安排在 **120 Hz 面板扫描输出之前 5 个刷新周期（41.5 ms）**、**60 Hz 面板之前 3 个刷新周期（49.8 ms）**。这能保证重型 3D 游戏平滑的 120 fps 吞吐量，但如果输入要等 `CAMetalDisplayLinkUpdate`，就会给 UI 框架增加 **33–50 ms 的输入延迟**！
2. **`CVDisplayLink` 陷阱：** 如 Zed 的 `zed/crates/gpui_macos/src/display_link.rs:1-52` 所记录，`CVDisplayLink` 运行在单独的高优先级 CoreVideo I/O 线程上，拆除语义有问题（`CVDisplayLinkStop` 与正在执行的回调竞争，导致 `CVHWTime::reset` 中的段错误），缺少用于 ProMotion 省电的 `preferredFrameRateRange`，并且需要跨线程信号（`dispatch_source_merge_data`）来唤醒主 runloop。

#### 4.3 Rune 的零等待输入到光子管线（120 Hz 上 < 6 ms p50）

要在保持丝滑 120 Hz 动画的同时，实现亚帧（约 4–6 ms p50）的输入到光子延迟：
1. **两种不同的帧触发（输入即时 vs DisplayLink 节奏）：**
   - **路径 A — 离散输入快速路径（KeyDown、MouseDown、触控板滚动阶段、直接操作）：** 当 `NSEvent` / `UIEvent` 到达主 runloop，且当前 VSync 间隔内还没有呈现过帧（`now - last_present_time > 0.75 * refresh_period`）时，**不要等下一次 `CADisplayLink` tick**。合并 runloop 队列中当前所有待处理事件，运行增量布局/绘制（< 0.4 ms），获取 `layer.nextDrawable()`，立即编码并 `commit()`。由于一个 UI render pass 在 Apple Silicon 上耗时约 0.2–0.4 ms，drawable 在合成器的下一次 VSync 截止时间之前早已渲染完成，并在**紧接着的下一个刷新周期**（0–8.33 ms 之后，**p50 约 4.8 ms**）扫描输出。
   - **路径 B — 连续动画节奏（主 `NSRunLoop` 上的 `CADisplayLink`）：** 当弹簧动画、物理滚动惯性或着色器正在动画时，`CADisplayLink`（macOS 14+ / iOS）在 `NSRunLoopCommonModes` 上驱动帧 tick，用 `targetTimestamp` 把解析式弹簧（`model.rs` 中精确闭式的 `spring(duration, bounce)`）推进到精确的显示呈现时间，消除 dt 抖动。
2. **双缓冲（`maximumDrawableCount = 2`）加完成回调节奏：**
   - 三缓冲（`maximumDrawableCount = 3`）允许 CPU 领先显示器运行 2 整帧，在持续的触控板拖拽期间增加 8.3–16.6 ms 的延迟。
   - 设置 `CAMetalLayer.maximumDrawableCount = 2`（或通过 `MTLSharedEvent` / 在 `commandBuffer.addCompletedHandler` 中发信号的 `dispatch_semaphore_t` 把在途帧限制为 1），确保 `nextDrawable()` 永远不会排入过期的帧。
3. **无抖动的实时窗口缩放（`presentsWithTransaction`）：**
   - 正常运行期间保持 `presentsWithTransaction = false`（这样异步提交永远不会阻塞主线程）。
   - 在 `setFrameSize:` / `displayLayer:` 内（`zed/crates/gpui_macos/src/window.rs:3327-3340`、`scrawl/src/native/pill/mod.rs:403-417`），临时设置 `presentsWithTransaction = true`，调用 `commandBuffer.commit()`、`commandBuffer.waitUntilScheduled()` 和 `drawable.present()`，然后恢复 `presentsWithTransaction = false`。

---

## 3. 该借鉴什么，该避免什么

### 该借鉴什么
1. **Zed（`gpui_macos` 与 `gpui_wgpu`）：**
   - `kitlangton/gpui/src/platform/mac/shaders.metal:950-988,1170-1177` 中的 **Oklab 渐变插值 + Jimenez IGN 2 采样三角抖色**（`±1/255`），用来消除阴影和渐变中的 8 位色带。
   - **四分之一椭圆内边框 SDF** 和**按周长参数化的虚线边框**（`shaders.metal:194-449`）。
   - 面向 Linux/Windows/Web 的 **`wgpu` 后端架构**，使用 storage buffer + 双源子像素混合（`zed/crates/gpui_wgpu/src/wgpu_renderer.rs:781-795`）。
   - **零拷贝双平面 `Y`/`CbCr` `IOSurface` 视频渲染**（`shaders.metal:874-890` 中的 `surface_fragment`）。
2. **Kit 的 Scrawl（`scrawl/src/native/pill/`）：**
   - **高斯模糊期间的峰值 alpha 增强**（`boost = 1.0 + smoothstep(0.0, 0.35, b) * 2.5`，`scrawl/src/native/pill/pill.metal:326-349`），让变形/模糊中的文本保持清晰易读。
   - **解析式 SDF `box_clearance` 空间门控**（`scrawl/src/native/pill/model.rs:146-184`），在容器边界变形时让子元素平滑地渐隐/缩放。
   - **混合式 `NSGlassEffectView` + `CAMetalLayer` 宿主**（`scrawl/src/native/pill/mod.rs:348-380`）。
3. **Makepad（`makepad/draw/src/shader/`）：**
   - **公有领域的 Slug GPU Bézier 文本与图标渲染器**（`makepad/draw/src/shader/draw_text.rs:41-350` 和 `slug_atlas.rs:1-200`）。
   - **单 pass 解析式 SDF `Material` 着色**（斜面、包裹式 Lambert 漫反射、Blinn-Phong 高光、边缘光、内阴影覆盖率，`makepad/draw/src/shader/surface.rs:27-165`）。
4. **Linebender（`vello_gpu` / `parley` / `harfrust` / `fontations`）：**
   - 用于复杂多轮廓矢量路径和描边的 **Sparse Strips（`vello_gpu`）** 4×4 像素 alpha tile strip（`vello/vello_gpu/src/render/wgpu/mod.rs`）。
5. **Rive（`rive-runtime/renderer/src/shaders/`）：**
   - **Apple Silicon 可编程 framebuffer fetch（`[[color(IDX)]]`）**（`rive-runtime/renderer/src/shaders/metal.glsl:396-450`），用于零带宽的 tile 本地组不透明度与混合。
6. **Dioxus（`subsecond`）：**
   - 用于 <400 ms 有状态 Rust UI 热重载的 **ThinLink + 跳转表热补丁**（[`docs.rs/subsecond`](https://docs.rs/subsecond/0.7.10/subsecond/)）。

### 该避免什么
1. **避免 GPUI 为路径使用的 4× MSAA 全窗口中间纹理**（`kitlangton/gpui/src/platform/mac/metal_renderer.rs:195-235`）：仅仅为了画几个 SVG 图标，就分配全窗口 4× MSAA 纹理并运行单独的 resolve + sprite-blit pass，会浪费数十 MB 显存并破坏批处理。图标/曲线用 **Slug**，复杂矢量图用 **`vello_gpu` Sparse Strips**。
2. **在 macOS 14+ 上避免 `CVDisplayLink`**（`zed/crates/gpui_macos/src/display_link.rs:1-52`）：已弃用，缺少 ProMotion 的 `preferredFrameRateRange`，并且有不安全的线程拆除竞争。使用主 `NSRunLoop` 上的 `CADisplayLink`，配合由输入触发的即时绘制快速路径。
3. **对延迟敏感的输入，避免窗口模式的 `CAMetalDisplayLink`**：它 3–5 个刷新周期的提前量（macOS 窗口模式下 41–50 ms）会让打字和拖拽手感迟钝。
4. **避免完整 compute 的 `vello`**：Linebender 在 2026 年把它移入了 `research/`，因为它 9 阶段的 compute 管线基线 dispatch 开销太高，不适合低延迟 120 Hz 的 UI 帧。
5. **避免维护自研的 Vulkan 与 D3D12 后端（`blade-graphics` / `gpui_windows`）**：Zed 2026 年迁移到 `wgpu` 证明，`wgpu` 在 Linux/Windows 上更快，同时省去了数千行驱动规避代码。

---

## 4. 决定性建议与渲染器架构草图

### 决定性的技术栈选择
- **核心语言：** **Rust（2024 Edition）**，Apple 平台上配薄薄的 `objc2` / Swift 6 宿主胶水层，开发构建中使用 `subsecond` 跳转表热补丁。
- **GPU 层（`rune-gpu`）：** 一个约 400 行的内部 trait（`GpuDevice`、`RenderPass`、`BufferSlice`、`TextureHandle`），有**两个后端**：
  1. **`rune-metal`（macOS 与 iOS）：** 直接使用 `objc2-metal`（约 1,600 行），带构建期 `.metallib`、`IOSurface` 零拷贝纹理、可编程 framebuffer fetch（`[[color(0..1)]]`），以及 `CAMetalLayer` + `NSGlassEffectView` 宿主集成。
  2. **`rune-wgpu`（Linux、Windows、Android、WebGPU）：** `wgpu` 28+（约 1,200 行），共用完全相同的场景缓冲区布局。

### 线程与延迟架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│ MAIN / UI THREAD (NSRunLoop / UIEventLoop)                              │
│  1. Input Fast-Path (NSEvent/UIEvent) OR CADisplayLink(targetTimestamp) │
│  2. Step analytical springs (exact closed-form at targetTimestamp)      │
│  3. Reactive view diff -> Taffy incremental layout -> SceneBuilder      │
│  4. Pack flat GPU instance buffers (UberQuad, GlyphRun, Slug, Strip)    │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Lock-free triple-buffered SceneArena
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ GPU SUBMISSION (Inline on Main Thread <250 µs, or Dedicated Render Q)   │
│  • Acquire persistent backing texture + dirty scissor bbox              │
│  • Upload dirty glyph/Slug/strip pages via UMA mapped ring buffer       │
│  • Encode RenderPass -> Blit to CAMetalDrawable -> commit()             │
└─────────────────────────────────────────────────────────────────────────┘
                                ▲
┌───────────────────────────────┴─────────────────────────────────────────┐
│ BACKGROUND WORKER POOL (Rayon / Async Executor)                         │
│  • Async image decoding -> staging ring buffer                          │
│  • Large text paragraph shaping (Parley + HarfRust)                     │
│  • Heavy SVG / chart flattening into vello_gpu Sparse Strips            │
└─────────────────────────────────────────────────────────────────────────┘
```

### 帧图（典型的一帧 = 1 个 render pass + 1 次带 scissor 的 blit）

```
[Pass 0: Atlas Upload (Blit Encoder, only when new glyphs/icons/strips added)]
   └── Append dirty R8/RGBA8 glyph tiles, Slug curve/band texels, or Sparse Strip alphas

[Pass 1: Backdrop Blur Pyramid (Only if scene contains active in-app BackdropBlur)]
   └── Scissored Dual-Kawase 2x downsample (2 levels) -> 2x tent upsample

[Pass 2: Main UI Uber-Pass (Single RenderCommandEncoder, Scissored to Dirty Union)]
   ├── DrawBatch::UberQuad     (Rounded/Squircle box, border, outer/inner erf shadow,
   │                            analytic surface material, Oklab gradient + IGN dither)
   ├── DrawBatch::AtlasSprite  (Hinted body text R8/dual-source RGB + raster images)
   ├── DrawBatch::SlugVector   (Large/rotated/zooming text + crisp SVG icons via Slug)
   ├── DrawBatch::SparseStrips (Complex multi-color vector paths via vello_gpu 4x4 strips)
   └── DrawBatch::NativeSurface(Zero-copy YCbCr / RGBA IOSurface video & camera frames)
   * Every primitive evaluates `ClipStackBuffer[instance.clip_id]` in-shader for
     rounded-rect clipping + 4-edge analytic soft-gradient masks (zero mask passes!).
   * On Apple Silicon, non-blurred group opacity uses tile-local `[[color(1)]]` scratch
     plane without breaking Pass 2!

[Pass 3: Present]
   └── Copy/present persistent backing texture to `CAMetalDrawable` (`maximumDrawableCount = 2`)
```

### 核心 GPU 图元集合（共 6 种图元）

| 图元 | 实例大小 | 职责 |
| :--- | :--- | :--- |
| `ClipNode`（GPU 缓冲区表） | 32 B | `bounds`、`corner_radii`、`edge_feather (top, right, bottom, left)`、`parent_clip_id`、`transform_id`。被所有图元索引。 |
| `UberQuad` | 128 B | 填充（纯色 / 线性/径向/角向 Oklab 渐变 / 噪声）、逐角半径 + squircle 指数、边框宽度/样式/颜色、解析式 4 采样 `erf` 外/内阴影、可选的 Makepad 风格 `Material`（斜面/边缘光/光泽）。 |
| `AtlasSprite` | 64 B | 单色（`R8Unorm`）、子像素（`RGBA8` 双源）或多色（`RGBA8`）图集 tile + 着色 + 圆角半径 + 变换引用。 |
| `SlugInstance` | 64 B | em 空间四边形边界、`curve_offset`、`curve_count`、`band_offset`、`band_count`、填充规则、颜色/渐变引用。 |
| `SparseStripInstance` | 32 B | 用于任意描边/填充矢量图的 `vello_gpu` 4×4 像素 strip 头部（`x, y, width, alpha_offset, paint_id`）。 |
| `BackdropEffect` | 64 B | Kawase 模糊半径、饱和度/对比度矩阵、峰值 alpha 可读性增强（`pill.metal`）、着色，以及圆角矩形遮罩。 |

---

## 5. 待原型验证的开放问题

1. **低端集成 GPU 上 uber-shader 分支与专用 PSO 的取舍：** 在 Apple M1–M4 上，用统一的 uniform 提前退出分支（`if (quad.shadow_sigma == 0 && quad.bevel == 0)`）计算统一的 `UberQuad` 着色器，在 32 线程 SIMD 组内的分歧开销几乎为零。而在通过 `wgpu` 运行的较老 Intel/Qualcomm 集成 GPU 上，`UberQuad` 是否应该拆成 `SimpleQuad`（64 B，纯色/圆角 + 边框）和 `RichQuad`（128 B，阴影 + 渐变 + 材质）两条管线？
2. **2× 与 3× Retina 上的 Slug 切换阈值：** 在多大的像素尺寸（`24 px` vs `32 px` vs `48 px`）下，Slug 的片元射线求交才能在 macOS Retina 显示器上匹配 CoreText 经 stem darkening 的光学字重，而无需在 Slug 顶点着色器里做合成的 stem 膨胀？
3. **持久纹理 blit 与直接渲染 drawable 的阈值：** 当 >60% 的窗口面积是脏区（如全窗口滚动）时，直接渲染到 `CAMetalDrawable` 可以省掉 80 µs 的 blit 拷贝。什么样的脏区比例（如 `dirty_area / window_area > 0.35`）是在持久纹理局部重绘与直接 drawable 全量重绘之间切换的最佳滞回阈值？
