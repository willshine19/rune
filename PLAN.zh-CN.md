# Rune：计划

> 本文为 [PLAN.md](PLAN.md) 的中文翻译，内容以英文原文为准。

*Rune 当前在代码中如何工作，见 [`ARCHITECTURE.md`](ARCHITECTURE.zh-CN.md)。各项具体决策背后的调研笔记位于 [`research/`](research/)。标有 **规划中** 的条目描述尚未实现的规划方向。*

## 简述

Rune 是一个 Rust GPU UI 框架，拥有自己的渲染器、文本管线、布局存储、状态模型、解析式弹簧动画和原生平台桥接，面向 macOS、Windows、Linux、web、iOS 和 Android 的 120 Hz 手感而构建，并且从设计之初就面向编码智能体以无头方式编写和验证。

**方向：** Rune 应用在每个平台上都带有自己由 token 驱动的设计语言，而不是模仿各操作系统的原生控件，同时保持行为原生（IME、无障碍、窗口、剪贴板、滚动惯性）。Rune 本身不带任何品牌：`themes/opencode` 和 `rune-kit` 是参考主题与参考组件库，通过在三大桌面平台上原生重现 OpenCode Desktop 来验证。

| 层 | 当前实现与方向 | 取代 |
|---|---|---|
| 语言 | Rust (2024)；仅在操作系统 API 要求时使用轻量的 `objc2`/JNI/Swift 宿主垫片 | Zig、C++、纯 Swift |
| GPU | macOS 默认使用原生 Apple Metal 后端（`metal-backend`，经 `wgpu::custom` 使用 `objc2-metal`）；Windows、Linux、web、Android 以及 iOS 默认使用 `wgpu` | 手写 Vulkan/D3D12 |
| 渲染器 | 单个实例化 128 字节 uber-quad SDF 通道 + R8 字形图集 + GPU 轮廓文本（`Windfoil`、`Slug`、`Lcd`）；内联软边裁剪；用于复杂矢量图形的 `vello_gpu` 稀疏条带仍为 **规划中** | Compute Vello、Skia |
| 外观 | 无品牌的语义 token 核心 + `rune-kit` + 外部主题 crate（`themes/opencode`）；可选的 Apple `NSGlassEffectView` / Windows Mica / Wayland 模糊底层 | 框架内置品牌 |
| 文本 | 自研 `rune-text` 引擎 + HarfRust + skrifa，带两级整形/重排缓存；macOS/Mac web 上使用 `FontSmoothing::On`（CoreGraphics 管线移植），其他平台使用 `WindfoilChromium` | 仅 CoreText、cosmic-text |
| 文本编辑 / IME | **已实现：** `TextEdit`（`rune-edit`：富文本标记、块、pill、多光标、撤销）+ 原生 IME 桥接（macOS、Windows、Wayland、Android `InputConnection`、iOS `UITextInput` + 选区手柄/编辑菜单、web `<textarea>`）。**规划中：** rope/`sum_tree` 存储、iOS 放大镜 UI 和 Writing Tools | 未打补丁的 `winit` IME、隐藏的原生输入框 |
| 布局 | Taffy（flex、grid、block），基于 `rune-taffy::LayoutStore`，外加 `virtual_rows` 虚拟化 | 自定义 flexbox 求解器、SwiftUI proposals |
| 状态 | 普通 Rust `S`、带 key 的保留式 `El` 树、排队执行的 `&mut S` 处理函数、`Live<T>` 绑定、显式的 `rune::machine` 状态机 | Signals、`Rc<RefCell>` 实体、即时模式 |
| 动画 | 解析式弹簧轨道（`Spring::new(duration, bounce)`），目前默认在 UI 线程上采样（可选启用 `rune-present` 中 `El::retained_layer` 的工作线程呈现；参见 `ARCHITECTURE.md`）；基于命令通道的通用专用 display-link 渲染线程仍为 **规划中** | 通过重新运行视图来做动画 |
| 无障碍 | AccessKit（NSAccessibility、UI Automation、AT-SPI、经 `accesskit_android` 的 Android TalkBack、经 `UIAccessibilityElement` 的 iOS VoiceOver）+ web DOM 镜像，与无头智能体的 `--tree` 检查共用 | 各操作系统自定义的无障碍树 |
| 外壳 | vendored `winit` + 各平台原生桥接（`platform/macos`、`win32`、`wayland`/`layer_shell`、`android`、`ios` UIKit / `ios/RuneView` + `LayerHost`、web `<canvas>`） | 单独使用未打补丁的 `winit`、SDL3 |
| 热重载 | **已实现：** 桌面端通过 `subsecond::HotFn` 的 `rune dev` / `hot` feature，外加 `rune-psychoscript`。**规划中：** 无需重新编译的 ≤ 100 ms 实时 token/字面量重载，以及 iPhone 分进程开发模式 | 视图 DSL 解释器 |

---

## 1. 为什么要做这个

小而精致的桌面和移动界面，在现有 Rust UI 栈中反复碰到架构天花板（[01](research/01-gpui-zed-warp.zh-CN.md)、[02](research/02-rust-ui-ecosystem.zh-CN.md)）：

1. **合成与玻璃效果：** 单通道渲染器缺少独立的分组不透明度、应用内金字塔式背景模糊，以及与事务同步的原生玻璃底层。
2. **主线程动画卡顿：** 每个动画 tick 都重新运行应用视图，会把 120 Hz 的动效与应用工作耦合在一起，并有实体重入借用 panic 的风险。
3. **浮层与启动器外壳：** HUD、非激活面板、系统托盘和 layer-shell surface需要一流的焦点、Spaces 和命中形状控制，而不必每帧调整窗口大小。
4. **排版：** 偏细且未校准的灰度字形，以及无缓存的重新整形，达不到 CoreText 和 Chromium 设定的水准。

**决策：** 在基础 crate（Taffy、Parley、AccessKit、`wgpu` + 原生 Metal）之上构建一个干净的保留式栈，并把弹簧轨道和无头验证内建到核心中。

## 2. 原则

1. **手感就是产品。** 120 Hz、保持速度的弹簧重定向、静止边缘上的双边像素对齐、软边裁剪，以及零首帧或 Reduced Motion 跳变。
2. **动画从不经过视图代码。** 视图在提交时声明目标样式和结构；保留式轨道在两次提交之间推进动效。
3. **一切可观测。** 布局矩形、样式、无障碍节点、弹簧和帧追踪都可以在虚拟时钟上以无头方式查询。
4. **只有一种做法。** 返回 `El` 的普通 Rust 函数、显式 key、没有视图宏。
5. **原生行为，统一外观。** IME、无障碍、剪贴板、菜单、托盘和滚动惯性跟随宿主操作系统；视觉 token 来自应用的主题。
6. **自有，而非包装。** 依赖专注的引擎（Taffy、Parley、AccessKit），绝不依赖其他 UI 框架。
7. **为智能体的速度与验证而设计：**
   - **快速路径 + 参考基准：** 标量 CPU 参考渲染（`crates/rune-ref`）以及 CoreText/Storybook 差异比对，用于验证 GPU 着色器和文本管线（[24](research/24-reference-renderer.zh-CN.md)）。
   - **面向数据的运行时：** 扁平 arena、`#[repr(C)]` 类型擦除的 `RuntimeCore`、由计数分配器测试保证的稳态帧零分配，以及预编译着色器。
   - **显式状态机：** 模态和定时逻辑使用 `rune::machine` 枚举和以 `Attempt` 令牌隔离的纯 `step` 函数。

## 3. 架构

```text
                 ┌──────────────────────── dev only: same protocol over USB/Wi-Fi ────────────────────────┐
                 │                                                                                        │
┌────────────────┴─────────────────────────────┐      commands: tree diff,       ┌────────────────────────┴───────────────────────┐
│ APP SIDE  (platform main thread by default)  │      layout rects, targets,     │ RENDER THREAD  (Target; main thread today)     │
│                                              │      springs, text runs         │                                                │
│  plain state S + explicit state machines     │ ──────────────────────────────▶ │  presented tree + analytic spring tracks       │
│  view fns  →  keyed El tree  →  flatten      │                                 │  presence (exiting nodes), layout edge tracks  │
│  Taffy layout at the target state            │ ◀────────────────────────────── │  scroll physics, Live<T> 1:1 bindings          │
│  Parley shaping + two-tier shape/wrap cache  │      events: hits, gestures,    │  paint walk → 128-byte Instance buffers        │
│  queued handlers (&mut S), AccessKit updates │      settles, presented ids     │  encode (native Metal / wgpu) → present        │
└──────────────┬───────────────────────────────┘                                 └──────────────┬─────────────────────────────────┘
               │ platform calls                                                                 │ CATransaction / DirectComposition
┌──────────────┴───────────────────────────────┐                                 ┌──────────────┴─────────────────────────────────┐
│ SHELL (vendored winit + native bridges)      │                                 │ NATIVE LAYERS & SURFACES                       │
│  windows/panels, menus, trays, clipboard,    │                                 │  NSGlassEffectView / Mica / Wayland blur,      │
│  IME bridges, AccessKit, lifecycle           │                                 │  IOSurface / D3D / dmabuf zero-copy video      │
└──────────────────────────────────────────────┘                                 └────────────────────────────────────────────────┘
```

目前，提交、布局、默认动效采样、绘制和 GPU 提交都运行在同一个 UI 线程上，而任务、`Latest<T>`、图像解码、媒体管线和 GPU 预热运行在后台线程池上；另有三条较窄的路径卸载到工作线程：Android Vulkan 提交/呈现、普通 macOS wgpu 浮层提交/呈现、`ThreadedPresenter` 上可选启用的 `El::retained_layer` 采样，以及在 macOS 直连 Metal 上可选启用的单直连层 `PoseOnly` 呈现租约（`RetainedLayerSpec::with_independent_present`），它让一个不透明的移动直连层在应用线程繁忙时仍能继续获取、编码和呈现（最多 16 个待处理报告，命中测试仅采信已确认的结果，并支持无锁撤销；参见 [`ARCHITECTURE.md`](ARCHITECTURE.zh-CN.md)）。把通用的呈现树拆分到基于可序列化命令通道的专用 display-link 渲染线程上，仍为 **规划中**（[06](research/06-reactivity-animation.zh-CN.md)）：

- **应用线程繁忙时动画依然流畅**，每帧零视图、布局或 diff 工作。
- **iPhone 分进程开发模式**可以在 Mac 上热补丁 Rust 的同时，通过 USB 隧道传输同一命令流（§5）。
- **确定性回放**可以直接记录并回放命令流（§6）。

## 4. 核心层

- **4.1 语言：** Rust 2024，纯 Rust crate 中使用 `#![forbid(unsafe_code)]`，FFI 隔离在叶子模块中（[04](research/04-language-gpu-renderer.zh-CN.md)）。
- **4.2 GPU：** `crates/rune-gpu` 在 macOS 上默认通过 `wgpu::custom` 运行 Rune 自己的原生 `objc2-metal` 后端（`metal-backend`）（[34](research/34-own-gpu-plan.zh-CN.md)），在 Windows（D3D12 + WARP 回退）、Linux（Vulkan）、web（WebGPU + 可选 WebGL2）、Android 和 iOS 上使用 `wgpu`。内置着色器在 Apple 上预编译为 `.metallib`，在 Windows 上预编译为 DXBC。
- **4.3 渲染器：** 一条 128 字节 uber-quad 管线（`Classic`、`Windfoil`、`Lcd`），外加用于独立图层、双滤波背景模糊、自定义 `Compositor` 效果（`rune-fx`、`rune-light`）、零拷贝 `NativeSurface` 视频的通道，以及在任何声明支持扩展 sRGB（`Rgba16Float`）的原生surface上可选启用的 Display P3 / 扩展线性广色域（`App::wide_color`、`Color::p3`）。`vello_gpu` 稀疏条带仍为 **规划中**。
- **4.4 原生背景同步：** `El::system_material` 在 drawable 的 `CATransaction` 中同步 macOS `NSGlassEffectView` / `NSVisualEffectView` 的帧（[26](research/26-system-material-sync.zh-CN.md)），同时支持 Windows 11 Mica/Acrylic 和 Wayland 模糊。
- **4.5 文本：** 自研 `rune-text` 引擎 + HarfRust + skrifa（[05](research/05-text-ime-a11y-layout.zh-CN.md)、[23](research/23-text-quality.zh-CN.md)、[28](research/28-resize-rewrap.zh-CN.md)、[32](research/32-engine-plan.zh-CN.md)）。缩放动画中的文本在 Windfoil/Slug 模式下直接从 GPU 轮廓渲染。
- **4.6 文本编辑与 IME：** `crates/rune-edit`（`TextEdit`）负责富内联 `Mark`、原子化的 `Mark::Pill` 对象、段落块、多光标、有界撤销和 HTML 剪贴板支持，并搭配 macOS、Windows、Wayland、Android（`InputConnection`，原生手柄/工具栏/放大镜）、iOS（`UITextInput`、自动更正/听写、原生选区手柄和 `UIEditMenuInteraction`）以及 web 上的原生 IME 桥接。面向数兆字节文件的 rope/`sum_tree` 存储（[27](research/27-long-note-editing.zh-CN.md)），以及渲染式 iOS 放大镜视图和 Apple Intelligence Writing Tools（[03](research/03-flutter-apple-rive-figma.zh-CN.md)）仍为 **规划中**。
- **4.7 布局：** 基于 `rune-taffy::LayoutStore` 的 Taffy（[32](research/32-engine-plan.zh-CN.md)、[37](research/37-what-to-own-next.zh-CN.md)）、`El::virtual_rows` 以及 `rune::memo` 子树复用（[38](research/38-view-rerun-and-commit-cost.zh-CN.md)）。
- **4.8 状态：** 应用状态是由 `Runtime<S>` 持有的普通 Rust 结构体 `S`：

```rust
fn pill(s: &Recorder, _: &mut Cx<Recorder>) -> El {
    row().key("pill").gap(8.0).radius(999.0).motion(motion::SNAPPY)
        .child_if(s.recording, || el().key("dot").size(8.0, 8.0).radius(4.0).fill(s.record_ink))
        .child(text(&s.elapsed).key("time"))
        .on_press(|s: &mut Recorder| s.stop())
}
```

- **4.9 动画：** `Spring::new(duration, bounce)` 与 SwiftUI 的参数化一致；轨道存储解析式分段，使重定向时在帧的呈现时间戳处保持精确的 `(x, v)`（[15](research/15-research-motion-perception.zh-CN.md)）；布局按边动画；退出中的节点保持挂载，直到不透明度降为 0。

## 5. 热重载

- **目前已实现：** 通过 `rune dev`（`crates/rune-cli`）和 `scripts/rune-dev` 实现桌面端 Rust 函数体热补丁（`hot` feature，`crates/rune/src/hot.rs` 中的 `subsecond::HotFn`；在最小的 [08](research/08-spike-hot-patch.zh-CN.md) 验证原型中约 1 s，较大的应用约 8 s），外加 `crates/rune-psychoscript` 中沙箱化的 JavaScript 热重载。
- **规划中：** ≤ 50 ms 的实时 token 文件重载、≤ 100 ms 且无需重新编译的 AST 字面量重载、运行时着色器重载，以及**iPhone 分进程开发模式**（应用侧在 Mac 上热补丁，经 §3 的命令流通过 USB 驱动 iOS `LayerHost` 播放器；[07](research/07-hot-reload.zh-CN.md)）。

## 6. 智能体工具、保证与验证（§6b、§6c）

- **目前已实现：** 在确定性虚拟时钟上运行的无头 `--snap`、`--tree`、`--script`、`--window-script`、`--trace`、`--strip`、`--video` 和 `--html`；实时检查器和合成输入套接字（`--inspect-socket`，位于工具构建中）；`App::playground` story 图库；`scripts/motion-audit` 的流畅度/对齐/卡顿检查；`crates/rune-ref` CPU 参考差分测试（[12](research/12-research-rendering.zh-CN.md)、[14](research/14-research-determinism-verification.zh-CN.md)、[24](research/24-reference-renderer.zh-CN.md)）；零开销的空闲窗口；以及 `CpuFirst` 即时桌面/web 启动（[13](research/13-research-latency-startup.zh-CN.md)）。
- **规划中（[09](research/09-agent-native-and-perf-targets.zh-CN.md)、[16](research/16-research-agent-generative-ui.zh-CN.md)）：** `rune-ref` 中像素到 `file:line` 的溯源缓冲区、确定性的会话记录/回放文件、跨窗口尺寸和文字脚本的场景布局/区域设置模糊测试、合成后对比度审计，以及基于专用硬件的 CI 帧预算门禁。

## 7. 设计语言

- **框架级主题，零内置品牌：** `rune-core` 提供 `Theme` 和 OKLab/OKLCH 颜色运算；`crates/rune-kit` 定义语义 `Kit` schema（`Palette`、`Elevation`、`Type`、`Radius`、`Motion`、`Glyphs`、`Metrics`）和 `Kit::neutral`。
- **参考主题与一致性：** `themes/opencode` 把 `@opencode/ui` 的亮色和暗色 token 映射到 `Kit`，`scripts/kit-diff.py` 将 `examples/kit-gallery` 场景与 Playwright Storybook story 做 diff。

## 8. 性能目标

CI 目前运行 `scripts/file-size.sh`（`file-size.yml`）、覆盖 `rune`、`rune-headless` 和 `rune-kit` 的 Linux/Windows 编译检查，外加 Linux `hot` 和仅 Wayland 检查（`check.yml`）、全工作区 Clippy（`clippy.yml`）、Android 交叉检查和 APK 构建（`android.yml`）、按路径过滤的 iOS 检查、`ios/RuneView` Swift/Xcode 构建以及 `macos-15` 上的模拟器 XCFramework/应用包（`ios.yml`）、macOS（`macos-tests.yml`）和 Linux（Mesa lavapipe）/ Windows（MSVC WARP）（`linux-windows-tests.yml`）上定时/手动触发的测试套件，以及 `site` / `www` 部署。基于专用硬件的实际耗时门禁仍为 **规划中**：

| 指标 | 目标 |
|---|---|
| 冷启动进程 → 首个呈现帧（Mac / iPhone） | Mac p50 ≤ 150 ms（预渲染 ≤ 50 ms），iPhone p95 ≤ 250 ms |
| 输入事件 → 呈现帧（120 Hz） | p50 ≤ 8.3 ms，p95 ≤ 16.7 ms；CPU 分发 → 提交 p95 ≤ 4 ms |
| 120 Hz 下 1,000 个弹簧动画 quad | CPU p95 ≤ 4 ms，GPU p95 ≤ 4 ms，< 0.1% 错过呈现 |
| 100 万行虚拟化列表 | CPU p95 ≤ 1–2 ms，≤ 200 个已实例化行 |
| 静止时 | 0 次动画 tick，0 次 GPU 提交，Mac RSS ≤ 50 MiB |
| 热重载（token / 字面量 / Rust 桌面端） | 目标 ≤ 50 ms / ≤ 100 ms / ≤ 300 ms（目前已实现的约 1–8 s） |

## 9. 主要风险

1. **移动端文本输入打磨（`UITextInput`）：** 桌面 IME 桥接、Android `InputConnection` + 原生选区浮层，以及 iOS `UITextInput`（自动更正、听写、浮动光标、原生选区手柄和编辑菜单）均已上线，而渲染式 iOS 放大镜视图和 Writing Tools 仍为 **规划中**，移动端文本编辑依然是自绘渲染栈最容易出明显问题的地方。
2. **大型单字段文档：** 增量的逐段落布局（`ParagraphLayout`，对较长的 ASCII 插入使用有预算的惰性整形）已为换行的多段落字段实现，而连续的 `String` 存储（rope/`sum_tree` 仍为 **规划中**）以及单段落或不换行的字段仍随整个缓冲区规模增长（[27](research/27-long-note-editing.zh-CN.md)）。
3. **跨平台驱动差异：** 通过在 macOS 上自有原生 Metal、在 Windows/Linux/web 上使用 `CpuFirst` 软件适配器回退，以及 `rune-ref` 差分测试来缓解。

## 10. 里程碑

| 里程碑 | 范围 | 状态 |
|---|---|---|
| **M0–M1** 核心、主题、图库、站点 | `rune` 核心、Taffy 布局、解析式弹簧、`rune-kit`、`themes/opencode`、无头 `--snap`/`--tree`/`--trace`、`site/` 和 `www/` | **已实现** |
| **M2** 桌面设置与外壳 | 原生菜单、托盘、快捷键、文件对话框、IME 桥接、AccessKit、macOS 上的 `metal-backend` | **已实现** |
| **M3** 旗舰桌面应用 | `rune-kit` 应用外壳、流式 Markdown、80 种语言语法高亮（`rune-highlights`）、17 种 Mermaid 图（`rune-mermaid`）、虚拟化 Tree/Table/DiffView | **已实现** |
| **M4** Mac 浮层与材质 | 非激活 `NSPanel` / Wayland `wlr-layer-shell` / Win32 浮层、`NSGlassEffectView` 事务同步、零拷贝视频 | **已实现** |
| **M5** Web（`wasm32`） | WebGPU + WebGL2 canvas 宿主、DOM 无障碍镜像、滑动式 `<textarea>` IME、`CpuFirst`、静态 `--html` 导出（[`WEB.md`](WEB.zh-CN.md)） | **已实现** |
| **M6** iOS | UIKit `RuneView` 外壳（`platform/ios`、`ios/RuneView`、[`IOS.md`](IOS.zh-CN.md)）、`LayerHost` `CAMetalLayer`、预编译 iOS `.metallib`、`UITextInput` + 选区手柄/编辑菜单、VoiceOver、剪贴板/触感反馈已实现；放大镜 UI、Writing Tools 和分进程开发模式为 **规划中** | **进行中** |
| **M7** Android | 原生 `RuneView` JNI 宿主、触摸/IME/剪贴板、APK 工具链与 CI（[`ANDROID.md`](ANDROID.zh-CN.md)） | **已实现** |
| **M8** 渲染线程与检查器 | 基于可序列化命令通道的专用渲染线程（§3；可选启用的 macOS 直连 Metal 单直连层 `PoseOnly` 呈现租约已实现）、rope 版 `TextEdit`、CI 性能/模糊测试门禁（`--inspect-socket` 已在工具构建中实现） | **规划中** |
