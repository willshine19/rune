# Rune 架构

> 本文为 [ARCHITECTURE.md](ARCHITECTURE.md) 的中文翻译，内容以英文原文为准。

本文梳理 Rune 目前在代码中的工作方式，重点是稳定的 crate 边界、帧流程、状态归属、宿主（host）和渲染管线，并有意省略易变的计数（字段、文件、线程或测试的总数）。

长期方向以及规划中的应用线程/渲染线程双线程架构，见 [`PLAN.md`](PLAN.zh-CN.md)（§3）。当前实现与该规划不一致之处，本文描述的是实际已构建的内容。

## 工作区 crate 与分层

所有工作区成员都列在根目录的 [`Cargo.toml`](Cargo.toml) 中。应用只依赖 `rune`；`crates/rune` 重新导出其下方核心栈的公开 API。

### 无 Rune 依赖的基础 crate

- `crates/rune-motion`：解析式弹簧动画（springs）、补间（tweens）、衰减（decay）、出现/消失过渡（presence transitions）和 `Scene`。
- `crates/rune-layout`：零依赖、`#![forbid(unsafe_code)]`、基于迭代式 SoA 的保留式布局引擎（`LayoutStyle` / `CompactStyle`、`LayoutStore`），实现 Flexbox、CSS Grid 和 Block 布局。
- `crates/rune-justify`：根据测得的宽度，做整体最优（Knuth–Plass 风格）的段落断行和词间距调整。
- `crates/procwatch`：进程内存占用（footprint）、按线程统计的 CPU、计数分配器、字节计量器（gauge）和回环 JSON（仅依赖 `libc`）。
- `crates/rune-highlights`：构建期翻译生成的语法高亮器（80 种语言）。
- `crates/rune-notify`：操作系统通知（macOS 与 iOS 的 `UNUserNotificationCenter`、Android 经 JNI 调用的 `NotificationManager`、Windows toast 通知，以及 Linux XDG portal / `org.freedesktop.Notifications`；不在默认工作区成员中）。
- `crates/rune-preview`：静态优先的 story 预览包 schema、HTML/SVG 净化器、确定性渲染器、按视口的 diff 引擎和交付状态机（`rune preview`）。
- `crates/rune-register`：基于 `linkme` 构建的自注册宏。

### `rune` 之下的核心栈

```text
rune-motion   rune-justify   rune-layout  rune-preview   procwatch
    │              │             │             │            │
    ▼              │             │             │            │
rune-core ─────────┼─────────────┼──► rune-gpu ──► rune-staging
  │   │   │        │             │       │                  │
  │   │   ▼        │              │       │                    │            │
  │   │ rune-image │              │       │                    │            │
  │   │     │      │              │       │                    │            │
  │   ▼     ▼      │              │       │                    │            │
  │  rune-text ◄───┘ (also depends on procwatch, rune-motion)  │            │
  │     │                                                      │            │
  ├──► rune-cpu-boot (depends on procwatch, rune-core, rune-image, rune-paint, rune-text)
  ├──► rune-edit (depends on rune-core, rune-text)             │            │
  │       │                                                    │            │
  │       └──► rune-transfer (depends on rune-core, rune-edit, rune-image)  │
  ├──► rune-paint (depends on rune-core, rune-motion)          │            │
  │       │                                                    │            │
  │       └──► rune-present (depends on procwatch, rune-core, rune-motion, rune-paint)
  ├──► rune-spell (depends on rune-core)                       │            │
  ├──► rune-media-surface (depends on rune-core, rune-gpu, rune-image, rune-staging)
  └──► rune-media-av (depends on rune-core, rune-gpu, rune-image, rune-media-surface, rune-staging)
                   │
                   ▼
             crates/rune (depends on all core crates above, including procwatch and rune-preview)
```

- `crates/rune-core`：不依赖 GPU 或窗口系统的基础原语——颜色、设计 token、主题、矢量形状、状态机（`machine`）、时钟、UI 线程之外的任务（`task`）、被追踪的读取（tracked reads）、增长曲线（growth curves）、live value（`Live`）、最新者胜出的请求（latest-wins requests，`Latest`）、启动标记（launch marks）、应用目录和偏好设置。
- `crates/rune-paint`：已解析的 128 字节设备像素 `Instance` ABI、由 WGSL 派生的 `shader_consts`、`LayerSpec`、打包辅助函数、几何边界和点平移表，不依赖 GPU、运行时或窗口系统。
- `crates/rune-present`：零 GPU、零窗口依赖的独立呈现引擎（`InlinePresenter` 和原生 `ThreadedPresenter`）、保留式图层的合成桥接，以及帧时序/节奏控制状态机。
- `crates/rune-gpu`：GPU 适配器选择、后端分发、设备错误日志，以及 Rune 原生的 Apple Metal 后端（`metal-backend`）。
- `crates/rune-image`：内容寻址的图像解码、线性光 mip 生成、货架式（shelf）像素图集、可选的 SVG/AVIF/JXL 编解码器，以及操作系统应用图标光栅化。
- `crates/rune-spell`：平台拼写检查（Windows `ISpellChecker`、macOS `NSSpellChecker`、Linux 和 Web 上的 Hunspell）。
- `crates/rune-text`：文本整形与布局（Parley）、字体发现、字形光栅化（包括与 CoreGraphics 一致的字体平滑、Windows 上的 DirectWrite 以及 Windfoil 轮廓），以及图标渲染。
- `crates/rune-cpu-boot`：软件 CPU 光栅器，用于首帧启动、无 GPU 回退、常驻 CPU 浮层和同步的子树捕获（依赖 `procwatch`、`rune-core`、`rune-image`、`rune-paint` 和 `rune-text`；不依赖 GPU、render、运行时或窗口系统）。
- `crates/rune-edit`：单行与富文本编辑（`TextEdit`）、撤销历史、输入法（IME）组合输入、按键事件，以及 HTML 导入/导出。
- `crates/rune-transfer`：跨平台的剪贴板与拖出载荷编解码器和操作系统字节传输（macOS、Windows、Wayland、X11、iOS、Android 以及 `wasm32` 文件句柄）；宿主窗口/seat 的接线仍留在 `crates/rune`。
- `crates/rune-media-surface`：零拷贝原生surface（macOS `IOSurface`、Windows D3D 共享纹理、Linux dmabuf、Android `AHardwareBuffer`、Web 外部纹理）、引用计数的视频帧句柄，以及有理数时间原语。
- `crates/rune-media-av`：视频与音频播放、调色、远程流式传输、缩略图、语音和音频录制（依赖 `rune-media-surface`）。
- `crates/rune`：元素树（`el`）、保留式运行时与提交/绘制管线（`runtime`）、GPU 渲染器与着色器（`render`、`shaders`）、原生窗口/浮层/Web/嵌入式宿主（`window`、`overlay`、`platform`）、无障碍（`a11y`）和无头智能体工具（`tooling`）。

### `rune` 之上与并列的 crate

- `rune` 之上：`crates/rune-headless`（与设计系统无关的无头 WAI-ARIA 行为原语；依赖 `rune`，被 `rune-kit-core` 依赖）、`crates/rune-kit-core`（可主题化组件的规范实现；依赖 `rune`、`rune-headless`、`rune-motion` 和 `procwatch`，带可选的 `studio`、`markdown`、`mermaid`、`math` 和 `syntax` feature）、`crates/rune-kit`（对 `rune-kit-core` 的向后兼容重导出门面，默认启用 `syntax` 和 `studio`，可通过 `default-features = false` 关闭）、`crates/rune-mermaid`（17 种原生 Mermaid 图表类型：流程图、时序图、状态图、类图、ER 图、甘特图、饼图、思维导图、时间线、用户旅程图、git 图、象限图、XY 图表、桑基图、块图、需求图和 C4；依赖 `rune` 和 `procwatch`）、`crates/rune-knobs`（实时调参 knob 及面板）、`crates/rune-embed`（外部运行时嵌入 API，通过增量补丁、受控文本输入、事件和布局矩形驱动保留式 Rune 元素树，支持桌面与 `wasm32`；依赖 `rune`；不在默认工作区成员中）、`crates/rune-perf-monitor`（可选的按窗口实时性能监视器与按需驱动的进程内存采样器；依赖 `rune`、`rune-perf` 和 `procwatch`）、`crates/rune-psychoscript`（经由 `psychoscript` 的纯 Rust 沙箱化 JavaScript UI 脚本；`rune` 为可选依赖，不在默认工作区成员中）、`themes/opencode`（`rune-theme-opencode`），以及 `crates/rune-ref`（用于差分测试的标量 CPU 参考渲染器；带可选的 `gpu` feature，不在默认工作区成员中）。
- 与 `rune` 并列：`crates/rune-i18n`（编译期检查的消息目录、CLDR 复数/数字/列表，以及系统语言环境发现；依赖 `rune-core`；不在默认工作区成员中）、`crates/rune-fx`（特效 pass；依赖 `rune-gpu`、`rune-motion`、`rune-staging`）、`crates/rune-light`（实时 SDF 光照与玻璃效果；依赖 `rune-gpu`、`rune-staging`）、`crates/rune-mac`（macOS 窗口边框辅助；依赖 `rune-notify`；不在默认工作区成员中）和 `crates/rune-perf`（有界的本地性能记录与可移植的 `live` 归约器；依赖 `procwatch`）。
- 工作区 CLI：`crates/rune-cli`（`rune` 二进制，用于项目脚手架、Rune pin 校验、检查、story 预览和带保护的热重载开发循环；依赖 `rune-preview`）。
- 零 vendored crate：直接的 GPU 后端（`crates/rune-gpu`）、窗口系统（`crates/rune-window`）、无障碍（`crates/rune-a11y`）、SVG 解析/描边/光栅化（`crates/rune-svg`）以及两阶段文本整形/布局/字体发现（`crates/rune-text`）全都位于自家工作区 crate 中，没有任何 `[patch.crates-io]` 条目。

## 单线程帧模型与后台工作

与 [`PLAN.md`](PLAN.zh-CN.md) §3 中的通用双线程目标不同，Rune 目前没有通用的渲染线程。输入分发、`poll`、视图函数、`rune-layout` 布局、默认的动效采样和实例绘制，都在调用方线程上同步运行（窗口化应用中是平台 UI/主线程，无头运行和测试中是调用线程）。已有三条更窄的路径运行在工作线程上：Android Vulkan 命令缓冲区的提交与呈现（`crates/rune/src/platform/android/surface.rs`）、wgpu 路径上普通 macOS 浮层的提交与呈现（`crates/rune/src/overlay/frame.rs`）、原生 `ThreadedPresenter` 上可选的 `El::retained_layer` 呈现采样（`crates/rune-present/src/bridge/mod.rs`），以及——在使用原生 Metal（`metal-backend`）的 macOS 上——可选的、独占且可撤销的单直接图层 `PoseOnly` 呈现租约（`RetainedLayerSpec::with_independent_present`、`crates/rune/src/window/host/present/lease.rs`、`crates/rune-render-core/src/pose/lease.rs` 中的 `PoseLeaseEncoder`，以及 `crates/rune-gpu/src/metal/exports/surface.rs` 中的 `MetalSurfaceLease`），它在 UI 线程繁忙时于 `ThreadedPresenter` 工作线程上获取、编码并呈现新的姿态（pose），以 16 个待处理报告为上限，并在调整大小、帧延迟更新、会修改状态的 drain、宿主绘制、隐藏或关闭之前被撤销。

视图依然不会仅仅为了动画而运行。视图只在提交时返回目标样式和结构；两次提交之间，保留式轨道（retained tracks）、滚动物理、growth 栈、live 绑定和 reveal 都会推进，而无需调用视图函数。

缓慢或阻塞的工作通过专门机制留在 UI 线程之外：

- **共享任务池与服务线程**（`crates/rune-core/src/task.rs`）：`rune::task::spawn` 在原生目标上把工作交给共享工作线程池（在 `wasm32` 上则交给 JS Promise Integration 纤程）；`rune::task::serve` 在专用线程上运行长期存活的服务。
- **最新者胜出的请求**（`crates/rune-core/src/latest.rs`）：`rune::Latest` 在有界的共享工作线程池上运行带防抖的查询（例如搜索），丢弃过期结果，并通过 `Waker` 唤醒 UI 线程，使 `poll` 只交付最新的答案。
- **图像解码**（`crates/rune-image/src/lib.rs`）：图像解码任务运行在 `rune_core::task::spawn` 上，而不是 UI 线程。
- **媒体管线**（`crates/rune-media-surface/src/`、`crates/rune-media-av/src/`）：视频/音频解码、音频输出和原生surface的完成处理都运行在后台线程。
- **GPU 预热**（`crates/rune/src/render/prewarm.rs`、`crates/rune/src/render/warm.rs`）：`prewarm_gpu` 在操作系统窗口循环启动期间，于后台线程创建 GPU 设备并编译管线。

## 一帧：从操作系统事件到呈现

在原生应用中，`crates/rune/src/window/event_loop.rs` 持有 `winit` 事件循环，并把操作系统事件、定时器唤醒和 `Waker` 通知路由到各个宿主。每一帧绘制都经过 `RuntimeCore::frame_split` 和 `RuntimeCore::frame_step`（`crates/rune/src/runtime/frame.rs`）：

1. **时钟与追赶**：`frame_step` 更新逻辑/墙钟时间，并通过 `catch_up`（`catch_up_motion`）把已在运行的动效向前推进，这样处理器和提交就会基于该帧时间戳处的姿态重新设定目标，而不是把空闲时间一股脑堆到新动画上。
2. **唤醒、定时器、`poll` 与排队的输入**：到期的唤醒截止时间、悬停延迟、按压重复、边缘滚动、自动滚动、触摸长按和拼写检查 tick 依次触发；随后运行应用的 `poll` 回调，再处理排队的输入以及指针/键盘/IME/拖放动作（`run_action`）。如果某个已路由的按键、IME 或文件拖放事件在状态变化之后才到达，会先执行一次中间提交，使焦点和命中目标反映新的树。
3. **提交（`Measurement` 边界进入 `apply`）**：如果应用状态、布局读取、视口大小或虚拟列表窗口发生变化，`RuntimeCore::measure`（`crates/rune/src/runtime/commit/measure.rs`）会构造一个 `Measurement` 能力结构体，由它运行视图、把 `El` 节点展平为保留式节点数组（`commit/flatten.rs`）、整形并测量文本（`commit/text_layout.rs`）、在目标状态下运行 `rune-layout`，最终产出一个 `Measured` 值。`RuntimeCore::apply`（`crates/rune/src/runtime/commit/apply.rs`）只接受 `Measured`（绝不接受原始 `El` 树），并据此协调 `rune_motion::Scene`、growth 栈、流式 reveal、滚动视口、live 绑定和正在退出的节点。
4. **动效与绘制（`step_motion` → `build`）**：`RuntimeCore::step_motion`（`crates/rune/src/runtime/frame/motion.rs`）推进 `rune_motion::Scene`、growth 栈（`step_growth`）、滚动动量（`step_scroll`）、reveal 和文本飞行（text flights），然后运行 `self.build()`（`crates/rune/src/runtime/paint/build/`），产出扁平的 `Vec<Instance>` 流和命中测试列表。每个 `Instance` 都是设备像素下 128 字节的 `#[repr(C)]` `Pod` 记录（`crates/rune-paint`，由 `crates/rune/src/render/instance.rs` 重导出）。
5. **GPU 渲染与呈现**：`crates/rune/src/render/` 通过 `rune-staging` 上传脏的字形图集页、图像图集区域以及实例/uniform 缓冲区，编码所有隔离图层、背景模糊、原生视频surface或自定义 `Compositor` pass，提交命令缓冲区，并呈现到交换链（无头模式下则回读像素）。

## 状态归属

### `Runtime<S>` 内部类型擦除的 `RuntimeCore`

`Runtime<S>`（`crates/rune/src/runtime.rs`）对应用的状态类型 `S` 是泛型的，但几乎所有运行时逻辑都作为 `RuntimeCore` 上的非泛型方法只编译一次。这两个结构体都是 `#[repr(C)]`，由同一个 `runtime_core_fields!` 宏生成，共享前缀以一个零大小、16 字节对齐的 `CoreEnd` 标记结束。编译期的 `offset_of!` 断言证明：前缀中的每个字段在两个结构体里偏移量相同，且依赖 `S` 的尾部（`state`、`poll`、`on_key`、`hooks`）从 `size_of::<RuntimeCore>()` 处或之后开始。`Runtime::split` 和 `Runtime::split_mut` 把 `RuntimeCore` 与依赖 `S` 的尾部投影为互不相交的借用。

### 由能力拥有的子系统结构体

在 `RuntimeCore` 内部，运行时状态存放在由能力（capability）拥有的子系统结构体中，而不是扁平字段：

- `tree`（`TreeState`）：保留式节点数组、id/key 查找表，以及每次提交的能力标志。
- `hit`（`HitState`）：按绘制顺序构建的每帧命中测试列表。
- `paint`（`PaintState`）：绘制临时缓冲区、复用缓存、隔离图层缓存、文本 quad 和原生材质绘制列表。
- `motion`（`MotionState`）：growth 栈、流式逐词 reveal、文本飞行、动画循环和回溯捕获（rewind capture）。
- `scroll`（`ScrollTables`）：滚动视口、滚轮轴锁定、滚动请求和吸顶标题。
- `frame`（`FrameState`）：动作队列、待处理的 `Tx`、唤醒截止时间、live value 锁存、追踪和热重载状态。
- `commit`（`CommitState`）：`rune-layout` 引擎、memo 缓存、虚拟列表窗口，以及布局/可见性回调的追踪。
- `pointer`（`PointerState`）：指针位置、捕获、悬停/工具提示延迟、触摸、自动滚动，以及文件/操作系统拖拽。
- `kbd`（`KeyboardState`）：键盘焦点、模态焦点/作用域、type-select、按住的按键和修饰键追踪。
- `edit`（`TextInputState`）：可选择文本、链接、光标、IME、拼写检查和剪贴板状态。
- `host`（`HostState`）：窗口/宿主设置、缩放、标题栏 chrome、窗口请求、弹出层、对话框、无障碍适配器状态和 Web 页面元数据。

除这些子系统之外，`RuntimeCore` 还直接持有 `scene`（`rune_motion::Scene`）、`text`（`TextSystem`）、`images`（`ImageAtlas`）、`instances`、`marks`、`surfaces`，以及帧时钟/环境标量。

### 显式状态机

模态和定时行为使用 `rune::machine`（`crates/rune-core/src/machine.rs`）：一个只携带各阶段有效数据的 `enum State`，加一个纯函数 `step(state, event) -> Effects<Effect>`，由调用方执行其返回的 effect。定时状态和异步回复携带由 `Seq` 签发的 `Attempt` 隔离令牌（fencing token），因此过期的定时器或乱序的响应会被忽略。`crates/rune/src/` 中的示例包括焦点（`runtime/input/focus_machine.rs`）、悬停延迟（`runtime/input/hover_delay.rs`）、按压重复（`runtime/input/press_repeat.rs`）、滚动模式（`runtime/scroll/mode.rs`）、选择阶段（`runtime/selection/phase.rs`）、浮层出现/消失（`overlay/presence.rs`）、着色器变体选择（`render/variant.rs`）和surface恢复（`window/surface/backoff.rs`、`platform/web_math.rs`）。

## 宿主

每个宿主都通过同一条提交/绘制管线驱动一个 `Runtime<S>`（或多个运行时）：

- **原生窗口**（`crates/rune/src/window/`、`crates/rune/src/platform/`）：`winit` 窗口，配合各平台外壳：IME（`platform/ime/`）、原生 `rune-a11y` 无障碍（`crates/rune/src/a11y/`，通过 `accessibility` feature 默认启用）、原生菜单（`native_menu/`、`popup_menu/`）、系统托盘（`tray/`）、全局快捷键（`shortcuts/`）、剪贴板/拖放的宿主接线（`clipboard/`、`drag_out/`，由 `crates/rune-transfer/src/` 中的平台后端支撑），以及 macOS 系统背景材质（`system_material/`，在 macOS 26+ 上由 `NSGlassEffectView` 支撑，更早版本由 `NSVisualEffectView` 支撑，并与 Core Animation 事务同步）。
- **浮层与面板**（`crates/rune/src/overlay.rs`、`crates/rune/src/overlay/`）：透明的置顶surface，拥有各自的状态和 `Runtime`，可通过 `OverlayHandle` 从任意线程更新。在 macOS 上由非激活的 `NSPanel` 支撑，在 Wayland 上用 `wlr-layer-shell`（缺少 layer-shell 时回退到 XWayland），在 X11 上用 override-redirect 窗口，在 Windows 上用 `WS_EX_NOACTIVATE` 的置顶工具窗口。
- **嵌入式surface（`LayerHost<S>`）**（`crates/rune/src/platform/embed.rs`、`embed/`、`embed_frame.rs`）：通过 `LayerHost::from_window_handle`，把一个 `Runtime` 直接挂到调用方提供的 Apple `CAMetalLayer`、Android `ANativeWindow` 或桌面窗口句柄上（支撑嵌入式 Apple 视图、iOS、Android 以及桌面插件/宿主）。
- **iOS**（`crates/rune/src/platform/ios/`、`ios/RuneView/`、[`IOS.md`](IOS.zh-CN.md)）：独立（`UIApplicationMain`）和嵌入式的 UIKit/SwiftUI `RuneView` 外壳，在 `CAMetalLayer` 上驱动 `LayerHost`，使用 `CADisplayLink` 目标时间戳做节奏控制，并提供 `UITextInput` + 选区手柄/编辑菜单、VoiceOver（`UIAccessibilityElement`）、`UIPasteboard` 和 `UIFeedbackGenerator` 触觉反馈。
- **Android**（`crates/rune/src/platform/android/`、`crates/rune/android/`、[`ANDROID.md`](ANDROID.zh-CN.md)）：Kotlin `RuneActivity`/`RuneView`（`SurfaceView` + `Choreographer`）经 JNI 在 `ANativeWindow` 上驱动 `LayerHost`，带 activity 内的 `open_window` 页面栈、`InputConnection` IME、原生选区手柄/工具栏/放大镜、TalkBack（基于 `jni-sys` 的 `rune_a11y::android`）、剪贴板和触觉反馈。
- **自定义 `Compositor`**（`crates/rune/src/compose.rs`）：应用通过 `App::compositor` 或 `rune::run_with` 挂接 `Compositor<S>`，接管帧编码（例如绘制 `rune-fx` 或 `rune-light` 的 pass 以及自定义的 `El::effect` 插槽），同时保留 Rune 的布局、动画、输入、窗口和无头工具。
- **Web canvas**（`crates/rune/src/platform/web.rs`、`crates/rune/src/runtime/web/`）：`wasm32` 宿主，通过 WebGPU（或启用 `webgl` feature 时的 WebGL2）绘制到 HTML `<canvas>`，带 DOM 无障碍镜像（`web/a11y`）、滑动窗口式隐藏 `<textarea>` IME 桥接（`web/runtime.rs`），以及静态 `--html` 首帧导出（`web/export`）。
- **无头工具**（`crates/rune-devtools/src/tooling.rs`、`crates/rune-devtools/src/tooling/`）：在固定的虚拟时钟下，离屏驱动同一个 `Runtime` 和 `Renderer`，用于 `--snap`、`--tree`、`--script`、`--trace`、`--strip`、`--video`、`--html` 和 `--desktop`。在 debug 构建中始终编译进来；release 构建中通过 `tooling` feature 选择启用。

## 渲染器、后端与着色器

### GPU 后端

`crates/rune-gpu` 在各平台之间分发 GPU 工作：

- **wgpu**：Windows 上用 D3D12（带 WARP 软件回退），Linux 上用 Vulkan，Android 上用 Vulkan 和 GLES，Apple 上用 Metal，`wasm32` 上用 WebGPU（或可选的 WebGL2）。
- **原生 Apple Metal 后端**（`metal-backend` feature，在 `rune` 和 `rune-gpu` 中默认开启）：在 Apple 目标上，把 Rune 原生的 `objc2-metal` 实现接入 wgpu 的 `custom` 后端。macOS 应用默认使用它（可通过 `App::gpu_backend(GpuBackend::Wgpu)` 或 `RUNE_GPU_BACKEND=wgpu` 关闭）；iOS 应用默认使用 wgpu，除非选择 `GpuBackend::Metal`。

### 着色器与 uber-quad 变体

大多数 UI 元素通过一条实例化的 uber-quad 管线绘制，它消费 128 字节的 `Instance` 记录（`crates/rune-paint`，由 `crates/rune/src/render/instance.rs` 重导出）：圆角矩形、边框、解析式高斯外/内阴影、垂直/斜向/径向渐变、虚线边框、矢量线段与三角形、RGBA 图像、图集字形或轮廓文本，以及图层合成。

`crates/rune/src/render/variant.rs` 以显式状态机管理 uber 着色器的选择（`Uber`，外加 `Lcd`）：

- **`Classic`**：仅 `crates/rune/src/shaders/shader.wgsl`（字形从 R8 字形图集采样）。在 macOS 上附带预编译字节码（`uber_native.metallib`）；Windows 从 WGSL 编译 `Classic`。
- **`Windfoil`**：`shader.wgsl` 与 `crates/rune/src/shaders/outline.wgsl` 合并（外加 binding 4 的轮廓纹理），直接根据分带的二次轮廓计算字形覆盖率。在 macOS 上附带预编译字节码（`uber_windfoil_native.metallib`），在 Windows 上附带 DXBC（`uber.vs.dxbc`、`uber.fs.dxbc`，以及固定 kind 的 `uber.fs-k0/k1/k2.dxbc` 和内置 pass 着色器）。
- **`Lcd`**：`Windfoil` 的双源混合子像素变体（`dual_wgsl()`），当在支持的设备上绘制子像素文本（`FontSmoothing::WindfoilRgb` 或 `ClearType`）时按需创建；Windows 附带预编译 DXBC（`uber.vs-dual.dxbc`、`uber.fs-dual.dxbc`）。

`crates/rune/src/shaders/` 中的配套着色器：

- `clip.wgsl`：共享的矩形、圆角、Apple 连续圆角和柔边裁剪数学，被前置拼入 uber 着色器和合成器着色器中。
- `backdrop_blur.wgsl` 和 `backdrop_composite.wgsl`：用于 `El::backdrop_blur` 的双滤波降采样/升采样金字塔，以及圆角/裁剪的合成。
- `layer_blur.wgsl`：隔离图层的模糊 pass。
- `surface_alpha.wgsl`：预乘 alpha 到直通 alpha 的转换。
