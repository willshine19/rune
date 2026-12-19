# 03 — Flutter（覆盖面）、SwiftUI/Core Animation（手感）、Rive、Figma、Lottie、Compose

> 本文为 [03-flutter-apple-rive-figma.md](03-flutter-apple-rive-figma.md) 的中文翻译，内容以英文原文为准。

调研日期：2026-10-21。来源在行文中以链接标出。源码读自 `flutter/flutter`（HEAD `77f043bc`，提交于 2026-10-21）和 `rive-runtime`（HEAD 为 2026-10-21 时的状态）在临时目录里的浅克隆。Apple 方面的说法来自 WWDC 逐字稿和 DocC JSON。凡标注 **（推断）** 的是我自己的解读，并非文档记载的事实；凡标注 **（估算）** 的是未经实测的数字。

---

## 摘要

- **Flutter 的覆盖面来自在一层很薄的 C ABI 背后掌控每一个像素**（[`embedder.h`](https://github.com/flutter/flutter/blob/main/engine/src/flutter/shell/platform/embedder/embedder.h)）。每个平台外壳只需提供 surface、vsync、输入、文本输入和无障碍。Web 是例外：它是另一套引擎（CanvasKit/Skwasm），跳过了 C++ 引擎和显示列表（[Impeller FAQ](https://github.com/flutter/flutter/blob/main/docs/engine/impeller/docs/faq.md)）。这种分叉是有代价的，Rune 应当避免，办法是为 wasm + WebGPU 构建同一个 Rust 渲染器，Figma 用 C++/Dawn 做的正是这件事。
- **Impeller 的主要教训是让每条 GPU 管线在构建时就已确定。** 着色器只写一次（GLSL 4.60），离线编译成 MSL、SPIR-V 或 GLSL ES，并反射为 C++ 结构体。运行时不编译任何着色器，因此不会有首次运行的卡顿。截至 3.47，Impeller 已是 iOS 上唯一的渲染器，也是 Android、macOS、Windows 和 Linux 上的默认渲染器（Impeller [README 可用性矩阵](https://github.com/flutter/flutter/blob/main/engine/src/flutter/impeller/README.md)）。
- **Flutter 的线程模型最终收敛到了 GPUI 已有的做法：UI 代码跑在平台主线程上。** 「great thread merge」在 3.29 于 iOS/Android 上线，在 3.35 于 macOS/Windows 上线。光栅化仍留在自己的线程上。
- **手感的基准并不是「渲染服务器包办一切」。** Core Animation 的进程外渲染服务器能让 `CAAnimation` 在主线程阻塞时继续运行。但 Apple 现代的 SwiftUI 动画**不会**创建 `CAAnimation`：它们在进程内计算弹簧，直接写入呈现值，内置效果还是在主线程之外完成的（[WWDC24 10145](https://developer.apple.com/videos/play/wwdc2024/10145/)、[WWDC23 10156](https://developer.apple.com/videos/play/wwdc2023/10156/)）。所以 Rune 只要有一个跑在主线程之外、帧节奏出色的进程内动画时钟，就能达到同样的手感，不需要把一切都下沉到 CA。
- **要照搬的弹簧模型正是 Apple 的 `spring(duration:bounce:)`**：质量为 1，k = (2π/d)²，bounce ≥ 0 时 ζ = 1 − bounce，bounce < 0 时 ζ = 1/(1 + bounce)。动画被重新定向时，会合并并保留其速度。Flutter 现在提供了完全相同的换算（`SpringDescription.withDurationAndBounce`）。手势交接应当来自**合并交互式弹簧**，而不是手算初速度（WWDC24）。
- **iOS 的滚动手感是已知且公开的算术。** 减速率为 0.998/ms（normal）或 0.99/ms（fast）。橡皮筋公式是 `(1 − 1/(x·0.55/d + 1))·d`。甩动投影是 `v/1000 · r/(1 − r)`。Flutter 通过叠放一个原生滚动视图并拟合曲线来调校自己的版本，这个验证回路值得借鉴。
- **Liquid Glass（iOS/macOS 26）无法被自定义渲染器如实复现**，因为系统材质会持续适应其背后的内容。但它*可以被承载*：`UIGlassEffect` 和 `NSGlassEffectView` 会对渲染服务器在它们下方合成的任何内容采样，包括 `CAMetalLayer` **（推断；与启动器的体验一致，需在 spike 中验证）**。16 个月过去，Flutter 仍没有第一方的 Liquid Glass（[flutter#170310](https://github.com/flutter/flutter/issues/170310)），其应用只能回退到 platform view 来实现。
- **Rive 的渲染器是非 Rust 方案里矢量质量最好的参考。** 它通过曲面细分、带符号绕数的三角形补丁做解析覆盖率，使用「clockwise」填充规则，并提供像素本地存储或原子互锁两种模式。它的**矢量羽化**以查找纹理计算沿真实路径边缘的高斯积分作为软边，不需要模糊 pass（[Rive 博客](https://rive.app/blog/how-rive-reinvented-feathering-for-the-vectorian-era)，`renderer/src/shaders/draw_path_common.glsl:186`）。这正是 Kit「软渐变遮罩，绝不用硬裁剪」所需要的原语。
- **Figma 的经验**：一套 C++ 渲染器同时编译到 wasm 和原生，两边底层都是 Dawn；绘制 API 使用显式参数（没有全局绑定状态）；批量上传 uniform；热设备丢失回退（会话中途从 WebGPU 切到 WebGL）；每个 PR 都在真实硬件上跑性能测试（[Figma WebGPU](https://www.figma.com/blog/figma-rendering-powered-by-webgpu/)、[Keeping Figma fast](https://www.figma.com/blog/keeping-figma-fast/)）。
- **动画即数据（Lottie/Skottie、Rive 状态机）给出一个纯函数 `seek(t) → scene`。** 这正是智能体验证所需要的：随时按需得到确定性的第 N 帧。Flutter 的测试 binding 用假时钟（`FakeAsync`，时钟固定在 2015-01-01）和方块字形的测试字体（「Ahem」）做了同样的事，因此 golden 图像是确定性的。

---

## 1. Flutter + Impeller（覆盖面基准）

### 1.1 引擎架构与线程

- **管线。** 框架（Dart）依次执行 build → 布局 → 绘制，产出一个 `Scene`（引擎侧的 `LayerTree`，包含 container、transform、clip、opacity、backdrop-filter 和 picture 图层）。Picture 图层持有 **DisplayList**，即 Flutter 录制的命令缓冲区。Animator 把图层树投递进一条管线。光栅线程上的 Rasterizer 对各图层执行 `Preroll` + `Paint`，再把 DisplayList 操作分派给 Impeller（或 Skia）（[Life of a Flutter Frame](https://github.com/flutter/flutter/blob/main/docs/engine/Life-of-a-Flutter-Frame.md)）。显示列表是渲染器可替换的接缝：「the engine has Skia and Impeller dispatchers for display lists」（[Impeller FAQ](https://github.com/flutter/flutter/blob/main/docs/engine/impeller/docs/faq.md)）。
- **布局**是一次深度优先的遍历：约束向下传，尺寸向上传，首次布局为 O(n)，得益于 relayout boundary，更新是次线性的（[architectural overview](https://docs.flutter.dev/resources/architectural-overview)、[Inside Flutter § Sublinear layout](https://docs.flutter.dev/resources/inside-flutter)）。
- **线程。** 历史上有四个任务运行器：平台（OS 主线程）、UI（Dart）、光栅和 IO。**线程合并：** 自 3.29 起，Dart 在 iOS 和 Android 上跑在平台线程（「the UI thread is removed」）。macOS 和 Windows 在 3.35 跟进（[breaking-change doc](https://docs.flutter.dev/release/breaking-changes/macos-windows-merged-threads)、[flutter#150525](https://github.com/flutter/flutter/issues/150525)）。有二手来源称 Linux 默认仍未启用（[Medium](https://medium.com/easy-flutter/flutters-great-thread-merge-what-it-means-for-your-apps-1f712d6b253d)）。官方给出的理由是，分离的线程「prevented Flutter apps and plugins from using Dart FFI to interoperate with native APIs that must be called on the platform thread」。光栅线程仍是独立的。*相关性：* Rune（主线程上的 Rust UI + 一个渲染线程）与 Flutter 最终的落点一致。在 UI 线程上同步调用原生 API 是特性，不是缺陷。
- **预热帧。** 在第一次 vsync 之前，框架先构建、布局、绘制一次，让第一个真正的帧开销很小（Life of a Flutter Frame § Warm-up frame）。

### 1.2 Impeller 为什么取代 Skia

- **问题在于着色器编译造成的卡顿。** Skia 在首次遇到某种绘制类型时才惰性地生成并编译着色器，所以第一次动画会卡。旧的修复办法（SkSL 预热捕获）很脆弱。
- **Impeller 的目标**（[README](https://github.com/flutter/flutter/blob/main/engine/src/flutter/impeller/README.md)）：
  - 「All shader compilation and reflection is performed offline at build time. All pipeline state objects are built upfront. Caching is explicit.」
  - 每个 GPU 资源都带标签（「Instrumentable」）。
  - 跨后端可移植。
  - 需要时把一帧的工作分摊到多个线程。
- **着色器管线：** GLSL 4.60 → 经 `impellerc` 转成 SPIR-V → MSL、Vulkan SPIR-V 或 GLSL ES 1.00 → 嵌入二进制的单个 blob。反射器为 uniform 和顶点布局生成 C++ 结构体，因此「changes to the shader interface lead to compile time errors」。这个思路可以直接映射到 Rust：在构建时把 WGSL/naga 的反射结果生成为 `#[repr(C)]` 结构体。
- **分层：** `renderer`（与后端无关的 HAL）→ `entity`（2D 渲染器，含 pass 重写/省略类优化）→ `display_list`（DisplayList 分派器）→ `typographer`（只负责字形图集；「Impeller does **not** do any text layout or shaping」）。它还有一个 `playground` 测试工具，可以在窗口中打开任意测试用例，或接入帧调试器。Impeller 层的 golden 测试位于 `impeller/golden_tests`。
- **抗锯齿：** 全程 4× MSAA。图元的 SDF 渲染在桌面上默认开启，在移动端默认关闭（[Impeller AA](https://docs.flutter.dev/perf/antialiasing)）。这比 Rive 或 Vello 的解析覆盖率要弱。例如除非使用 SDF，MSAA 每像素只有四档覆盖率。
- **2026 年的状态**（README 矩阵，3.47 稳定版）：
  - iOS：⭐ 独占。Skia 在 3.29 中移除。
  - Android：✅ 默认，优先 Vulkan，回退到 Impeller-GLES。2026 年路线图的目标是在 Android 10+ 上完全移除 Skia（[Roadmap 2026](https://github.com/flutter/flutter/blob/master/docs/roadmap/Roadmap.md)）。
  - macOS、Windows、Linux：自 3.47 起 ✅ 默认。到 3.44 为止都还是预览或实验性质。
  - Web：🚫。仍是 CanvasKit/Skwasm。FAQ 称把 Web 引擎移植到 Impeller 不是目标，尽管 WGSL 编译做过可行性验证。
  - 仍在使用的 Skia 部分：用于文本布局的 SkParagraph，以及由 Skia 包装的图像编解码器（用系统解码器替换它们的尝试已停滞，见 flutter#144438 和 #177863）。
- **Flutter GPU** 是建立在 Impeller HAL 之上的 Dart API（`engine/src/flutter/lib/gpu`），用于自定义渲染器，并配有用于 3D 的 Flutter Scene。2026 年它仍处于「early preview… switching to the master channel is strongly recommended」（[Flutter-GPU.md](https://github.com/flutter/flutter/blob/main/docs/engine/impeller/Flutter-GPU.md)）。

### 1.3 Platform view（承载原生视图的代价）

- **Android**（[文档](https://docs.flutter.dev/platform-integration/android/platform-views)）有三种模式：
  - **Texture Layer：** 原生视图渲染到纹理，由 Impeller 合成。它「janky during quick scrolling」，并会破坏 SurfaceView、无障碍和放大镜。
  - **Hybrid Composition：** 原生视图留在 Android 层级中，Flutter 渲染到由 `ImageReader` 支撑的覆盖层。它「causes thread merging of raster & platform, which degrades Flutter FPS」。Android 10 之前它还会逐帧拷贝。
  - **HCPP（实验性）：** Flutter 和原生视图都渲染到原生 Surface，由 SurfaceFlinger 借助原生事务同步来合成。它要求 API 34+、Vulkan 和 Impeller。
- **iOS** 只使用 hybrid composition。Flutter 把输出切片，放进每个 `UIView` 上方和下方额外的 Metal 覆盖层里（`FlutterPlatformViewsController.mm`、`overlay_layer_pool.mm`）。mutator（裁剪、变换、不透明度）会被重放到 UIView 上。`ShaderMask` 和 `ColorFiltered` 不支持叠在 platform view 之上，`BackdropFilter` 也受限（[iOS platform views](https://docs.flutter.dev/platform-integration/ios/platform-views)）。文档甚至建议在动画期间把原生视图截图成纹理。
- **macOS：** 光栅线程必须与平台线程同步，因此「any slow or blocking operations on the platform thread can negatively impact Flutter graphics performance」（[macOS platform views](https://docs.flutter.dev/platform-integration/macos/platform-views)）。
- **教训：** 在自绘的 surface 里承载原生视图，是合成同步问题（GPU 帧和 OS 图层事务必须落在同一个 vsync 内），不是绘制问题。正确的原语是原子的 present-with-transaction：
  - iOS/macOS：`CAMetalLayer.presentsWithTransaction`，或在 `CATransaction` 中设置 IOSurface contents。
  - Android：SurfaceControl 事务，HCPP 就是这么做的。
  - Windows：DirectComposition 提交。

### 1.4 语义（无障碍）

框架构建一棵并行的 **SemanticsNode** 树（标签、动作、标志、矩形），并把增量发送给引擎。各个 embedder 再把这棵树映射到原生无障碍：

- iOS：`SemanticsObject.mm` 创建 `UIAccessibilityElement`，另有用于输入框的 `TextInputSemanticsObject` 和用于滚动容器的 `FlutterSemanticsScrollView`。
- Android：`AccessibilityNodeInfo`。
- Web：DOM 影子树。

测试的 pump 默认到 `EnginePhase.sendSemanticsUpdate`，因此每个 widget 测试都会走一遍语义（`flutter_test/lib/src/binding.dart:1454`）。*可借鉴：* 让语义树成为每一帧的一等输出。它同时也是智能体可查询的检查器树。

### 1.5 文本

- **布局/整形：** `txt/` 封装了 **SkParagraph**（Skia 的段落模块，底层是 HarfBuzz + ICU）。它取代了最初的 libtxt，后者是 Android Minikin 的一个分叉（`engine/src/flutter/txt/src/skia/paragraph_skia.cc`）。
- **光栅化：** Impeller 的 typographer 只有一个后端 `typographer/backends/skia`，负责把字形光栅化进图集。
- **文本编辑是软肋。** 在 iOS 上，Flutter 在一个隐藏的代理视图上实现 `UITextInput`，光标、选区和手柄都自己绘制。`FlutterTextInputPlugin.mm` 有 3,403 行，处理：
  - 标记文本（用 `kInvalidFirstRect` 的取巧手法来隐藏或显示 IME 候选）；
  - 浮动光标；
  - 某些模式下的 `UITextInteraction`；
  - 用于原生编辑菜单的 `UIEditMenuInteraction`；
  - 听写占位符；
  - Scribble（`UIIndirectScribbleInteraction`）。

  每一项新的 iOS 文本功能都得重新实现，对齐永远滞后。

### 1.6 热重载（为什么有效，又有哪些做不到）

- **机制**（[文档](https://docs.flutter.dev/tools/hot-reload)）：
  1. 工具只把改动过的库，加上从 `main` 到它们的路径，重新编译成 Dart **kernel** 文件。
  2. 通过 VM service 发送出去。
  3. VM 原地重载这些库。堆和所有对象都保持存活，并且「so far no code is re-executed」。
  4. 然后框架调用 `reassemble`，重建、重新布局并重绘每个 widget。

  文档里给出的是「Reloaded 1 of 448 libraries in 978ms」。实际中通常是 200–800 ms **（估算）**。在 debug（JIT）构建下，它可通过 USB/Wi-Fi 作用于真机 iPhone。
- **为什么效果这么好：**
  - JIT VM 能在存活的堆之上替换函数体和类的形状。
  - UI 是状态的纯函数（`build`），所以在各处重跑 `build`，就能用旧状态展示新代码。
  - 状态存放在 `State` 对象和按树位置作键的 Element 中，它们能在重载后保留下来。
- **做不到的事：**
  - `main()` 和 `initState()` 不会重新执行。
  - 全局和静态字段的初始化器被当作状态，因此不会重新求值（const 除外）。
  - 把 enum 改成 class 或反过来、泛型参数个数变化、原生代码变化，都需要重启。
  - `CupertinoTabView` 的 builder 不会重载。
  - Release 构建是 AOT，根本无法重载。2026 年路线图在探索为临时代码使用「interpreted bytecode in the Dart runtime」。
- **对 Rust 的启示：** 没有 VM，所以等价物只能来自：
  1. 把视图和状态代码放进被重载的 dylib，或 wasm 模块，或被解释执行的 UI DSL；
  2. 状态保存在被重载代码之外（以稳定 id 或树位置作键的 arena）；
  3. 框架提供重建一切的 `reassemble()`。

  Flutter 的失败场景揭示了设计规则：**任何在启动时只求值一次的东西都不会被重载**，所以要把配置放在 getter 或重建路径里。

### 1.7 工具与测试

- **DevTools** 与 VM service（基于 WebSocket 的 JSON-RPC）通信，提供 widget 检查器（树、布局浏览器）、性能视图（UI/光栅帧条、时间线）、CPU 性能剖析器和内存视图（[DevTools](https://docs.flutter.dev/tools/devtools)）。在 2025–26 年，同一个服务通过 Dart/Flutter **MCP server** 向智能体开放（2026 年路线图，[文档](https://docs.flutter.dev/ai/mcp-server)）。
- **Golden：** `matchesGoldenFile` 做精确的逐像素比较（`LocalFileComparator`），失败时写出 master/test/diff/masked-diff 图像（`flutter_test/lib/src/_goldens_io.dart`）。`--update-goldens` 会重新生成它们。确定性来自：
  - **Ahem** 测试字体（每个字形都是方块），通过 `--use-test-fonts` 启用；
  - 带固定时钟的 `FakeAsync`（`DateTime.utc(2015)`，`binding.dart:2687-2689`）；
  - `pump(duration)`，它推进虚拟时间。
- **设备测试：** `integration_test` 在真机上运行 widget 测试 API。它取代了大部分 `flutter_driver` 的用途，后者是一套远程控制协议。
- **Impeller playground：** 任何测试夹具都可以交互式打开，或接入 Xcode/RenderDoc 捕获。

### 1.8 Flutter 如何覆盖六个平台

1. **掌控像素。** 一个渲染器、一套文本栈，在各处输出一致，所以新增平台意味着实现一个 embedder，而不是一整套 widget。
2. **稳定的 C embedder API**（`embedder.h`）。第三方发布了自己的 embedder（车载、嵌入式 Linux、flutter-pi），2026 年路线图希望新平台能「out-of-tree」地开发。
3. **同一份 Dart 的两种编译模式：** 开发用 JIT（热重载），发布用 AOT。
4. **用于原生 API 的平台通道和 FFI。** 线程合并之后，对仅限主线程的 API 发起的 FFI 调用是同步的。
5. **自绘但可适配的设计系统**（Material、Cupertino），目前正被拆分为独立的包（2026 年路线图）。

### 1.9 仍然不像原生的地方

- **滚动物理是近似值。** `BouncingScrollPhysics` 是通过叠放原生滚动视图拟合出来的（`scroll_physics.dart:908`，「Use … platform_tests/scroll_overlay to test with Flutter and platform scroll views superimposed」）：
  - 摩擦系数 0.135 = 0.998¹⁰⁰⁰（`scroll_simulation.dart:50-53`）；
  - 过度滚动阻力 `0.52·(1 − overscroll/viewport)²`（`scroll_physics.dart:826`），不是 Apple 的 0.55 公式；
  - 惯性累积 `0.000816·|v|^1.967`（`:921`）。
- **手势阈值：** `kTouchSlop` = 18 逻辑像素，`kMinFlingVelocity` = 50 lp/s（`gestures/constants.dart:65,90`）。iOS 的滑动滞后是「usually 10 points」（[WWDC18 803](https://developer.apple.com/videos/play/wwdc2018/803/)）。
- **文本选择、IME、放大镜、上下文菜单。** 都是重新实现的，如上所述。`SystemContextMenu` 现在在 iOS 上使用原生菜单。
- **键盘同步。** iOS 没有逐帧的键盘回调，所以 Flutter 用键盘的曲线给一个*隐藏的 UIView* 做动画，并在每次 vsync 采样它的 `presentationLayer`（`KeyboardInsetManager.swift:22-36`）。这是个巧妙且可复用的技巧，可用来跟随任何系统动画。
- **新的系统设计到得晚，甚至不会到。** 至今仍没有第一方的 Liquid Glass（flutter#170310）。`adaptive_platform_ui` 和 `cupertino_native` 之类的包，把真正的 UIKit 控件作为 platform view 嵌入。
- **ProMotion 在 iPhone 上需要 `CADisableMinimumFrameDurationOnPhone`。** Flutter 把 `CADisplayLink.preferredFrameRateRange` 设为 `[max/2, max]`（`VSyncClient.swift:89-104`、`DisplayLinkManager.swift:45-49`）。它还用 **`FlutterMetalLayer`** 取代了 `CAMetalLayer`，这是一个自定义的、由 IOSurface 支撑的 `CALayer`，通过在主线程的 `CATransaction` 内设置 `contents` 来呈现（`FlutterMetalLayer.h:10-15`、`.mm:325-363`）。注释写道「This is needed otherwise frame gets skipped on touch begin / end. Go figure.」连 Google 都没能把原生 `CAMetalLayer` 的节奏调对。

### 1.10 启动与二进制大小

- 旧的官方数字：
  - 2021 年的 FAQ 测得最小的 release APK 约为 4.3 MB（arm32）和 4.8 MB（arm64）**（较旧，出自对 2021 年 FAQ 的记忆；当前 FAQ 只说「a few megabytes compressed」）**（[FAQ](https://docs.flutter.dev/resources/faq#how-big-is-the-flutter-engine)）。
  - Flutter 1.17 中的 iOS 演示应用下载大小为 5.4 MB，安装后 13.7 MB（[app size](https://docs.flutter.dev/perf/app-size)）。
- 引擎在 CI 中跟踪 `hello_world_{android,ios}__compile/release_size_bytes`（[Engine disk footprint](https://github.com/flutter/flutter/blob/main/docs/engine/Engine-disk-footprint.md)）。我没有找到目前公开的大小或冷启动时间数字。引擎初始化加上 isolate 启动的开销很大，因此 add-to-app 文档建议预热一个 `FlutterEngine`（[文档](https://docs.flutter.dev/add-to-app/performance)）。

---

## 2. SwiftUI + Core Animation（手感基准）

### 2.1 渲染循环与渲染服务器

- 五个阶段（[Explore UI animation hitches](https://developer.apple.com/videos/play/tech-talks/10855/)）：
  1. **event**
  2. **commit**：应用更新图层树，并「submits that to the render server」
  3. **render prepare**：在「a separate process called the render server」中进行（iOS 上是 backboardd，macOS 上是 WindowServer）
  4. **render execute**：在 GPU 上
  5. **display**

  帧是双缓冲的，并有三缓冲回退，给渲染服务器多留一帧。
- **为什么 CA 动画在主线程阻塞时仍能存活：** `CAAnimation` 以描述（from/to/timing）的形式提交一次。渲染服务器在自己的进程里逐帧对它做插值。模型图层持有最终值，呈现图层反映进行中的值。
- **Kit 启动器的体验**（把一个 120 Hz 的玻璃形变移到 CA 上）可以由此解释。凡是表达成 CA 图层动画的东西，都不受应用侧卡顿的影响。

### 2.2 隐式、叠加、可打断的动画（UIKit/CA）

- **隐式动作：** 在 `CATransaction` 内设置图层属性会创建默认动画。UIView 在动画块之外会抑制这种行为。
- **自 iOS 8 起默认叠加**（[WWDC14 236 notes](https://wwdcnotes.com/documentation/wwdc14-236-building-interruptible-and-responsive-interactions/)）。对一个正在动画的属性再启动新的 UIView 动画，不再跳变或替换，而是在运行中的动画之上叠加一个相对动画（从旧目标到新目标），所以呈现值保持连续。UIKit 就是这样在不读取呈现状态的情况下获得可打断性的。
- **`UIViewPropertyAnimator`**（iOS 10，[WWDC16 216](https://developer.apple.com/videos/play/wwdc2016/216/)）可打断、可拖动定位（`fractionComplete`）、可反向，并能用新的时间参数继续。`UISpringTimingParameters(initialVelocity:)` 接收*相对单位*的速度（点/秒 ÷ 距离）。
- **`CASpringAnimation`：** iOS 17 增加了 `init(perceptualDuration:bounce:)`，`UIView.animate(duration:bounce:)` 让 UIKit 有了同样的参数化方式（[WWDC23 10158](https://developer.apple.com/videos/play/wwdc2023/10158/)）。

### 2.3 SwiftUI 的 Animation/Transaction 模型

- **事务。** 状态变化发生在一个 `Transaction` 之内，它携带 `Animation` 和 `disablesAnimations` 之类的标志。`withAnimation` 显式地设置它，`.animation(_:value:)` 则为子树隐式地设置。iOS 17 增加了自定义 `TransactionKey` 和完成条件（`.logicallyComplete` 使用感知时长，而不是稳定时间）。
- **可动画属性 vs. 动画**（[WWDC23 10156](https://developer.apple.com/videos/play/wwdc2023/10156/)）。可动画数据是一个 `VectorArithmetic` 值。动画是一个函数 `(target, elapsed, context) → value?`。`CustomAnimation` 协议（iOS 17）有 `animate`、`velocity` 和 `shouldMerge`。
- **合并。** `shouldMerge` 返回 true 时，新动画继承前一个动画的状态和已用时间，并取代它。弹簧会合并并**保留速度**。默认（false）则同时运行两个动画并合并其结果，这与 UIKit 一样是叠加式的（[shouldMerge docs](https://developer.apple.com/documentation/swiftui/customanimation/shouldmerge(previous:value:time:context:))）。`spring(duration:bounce:blendDuration:)` 的文档写道：「each spring animation will be replaced by their successor, preserving velocity from one animation to the next.」
- **在哪里求值：**
  - 「For built-in animatable attributes like scaleEffect, SwiftUI … is able to do this work off the main thread and without calling into any of your view code.」
  - 自定义的 `Animatable` 视图「will run body for every frame of the animation」（WWDC23 10156）。
  - 「The SwiftUI animation does not create a CAAnimation, but instead animates the view's layer's presentation values directly」（WWDC24 10145，关于 iOS 18 中在 UIKit 里使用 SwiftUI `Animation`）。

  **所以最前沿的做法是在非主线程的动画线程上，在进程内逐帧计算弹簧**，而不是渲染服务器上的关键帧。
- **手势的速度交接**（WWDC24 10145）。拖动期间，每个变化事件都会启动一个 `.interactiveSpring`，重新定向前一个。松手时合并进一个普通弹簧，并「uses the velocity from the interactiveSprings, to carry the animation forward with continuous velocity」。不需要手工计算速度。iOS 18 把同样的行为带给了 UIKit 和 AppKit（`UIView.animate(_ animation: Animation)`）。
- **`matchedGeometryEffect`**（iOS 14）为在 `@Namespace` 中共享同一 id 的视图同步几何信息。当同一事务里插入一个视图又移除另一个时，SwiftUI「interpolate[s] their frame rectangles in window space」（[文档](https://developer.apple.com/documentation/swiftui/view/matchedgeometryeffect(id:in:properties:anchor:issource:))）。它只关联几何；进入和退出的渲染仍是普通过渡。Liquid Glass 的 `glassEffectID` 是同一思路在玻璃形变上的应用。

### 2.4 弹簧：duration + bounce

Apple 的换算在 WWDC23 10158 的「Spring Parameter Conversion」幻灯片上。逐字稿的文字版是乱码，所以下面的公式是推导而来的，并且与 Flutter 的实现一致：

```
mass = 1
stiffness k = (2π / duration)²
damping  c = 4π(1 − bounce) / duration          bounce ≥ 0   (ζ = 1 − bounce)
         c = 4π / (duration · (1 + bounce))     bounce < 0   (ζ = 1/(1+bounce))
```

- 「duration」是**感知时长**。它大致是稳定时间，对于弹性很大的弹簧则是振荡周期。它刻意不是稳定时长，因为后者不可预测。
- bounce 的范围是 −1 到 1。默认值为 0（临界阻尼），即「what you get if you don't specify the bounce」。
- 自 iOS 17 起，弹簧是 `withAnimation` 的默认动画。
- 预设：`.smooth`（无回弹）、`.snappy`（小回弹）、`.bouncy`（更多回弹）。每个都接受 `duration:` 和 `extraBounce:`。
- Flutter 的同款实现在 `physics/spring_simulation.dart:70-82`。其文档注释写道「This constructor produces the same result as SwiftUI's `spring(duration:bounce:blendDuration:)`」。

参考值（计算得出）：

| 规格 | k | c / ζ |
|---|---|---|
| d=0.5, b=0 | 157.9 | 25.13 / 1.0 |
| d=0.5, b=0.15 | 157.9 | 21.36 / 0.85 |
| d=0.5, b=0.3 | 157.9 | 17.59 / 0.7 |
| Compose 默认 `spring()` (k=1500, ζ=1) | 1500 | ≡ d≈0.162 s, b=0 |
| M3 Expressive 默认空间动效 (k=380, ζ=0.8) | 380 | ≡ d≈0.322 s, b=0.2 |

### 2.5 滚动物理

- **减速：** `UIScrollView.DecelerationRate.normal` = 0.998，`.fast` = 0.99。两者都是每毫秒的速度乘数（Flutter 的注释印证了 0.998，`scroll_simulation.dart:50`）。速度遵循 v(t) = v₀·rᵗᵐˢ。
- **投影**（WWDC18 803 示例代码）：`project(v) = (v/1000)·r/(1 − r)`。r = 0.998 时，1000 pt/s 的甩动大约滑行 499 pt。取 0.99 则约为 99 pt。用它从*投影*位置而不是松手位置来选择吸附目标。
- **橡皮筋：** `b = (1 − 1/(x·c/d + 1))·d`，其中 c = 0.55，d = 视口尺寸。这是逆向工程得出的（[gist](https://gist.github.com/originell/6961057)），被广泛复用。在 844 pt 高的 iPhone 上，拖动 100 pt 会移动约 51.6 pt，拖动 400 pt 则约 174.5 pt。松手后用一个近似过阻尼的弹簧回弹。
- **滚动边缘效果。** 在 iOS 26 中，系统会在栏的下方应用「subtle blur and fade」（`scrollEdgeEffectStyle`，[WWDC25 323](https://developer.apple.com/videos/play/wwdc2025/323/)）。这是 Apple 把 Kit 的「不要硬裁剪的边缘」正式化了。

### 2.6 ProMotion 帧节奏

- **`CADisplayLink.preferredFrameRateRange`**（iOS 15+）接收 min/max/preferred 范围。在 iPhone 上，高于 60 Hz 的刷新率需要在 Info.plist 中设置 `CADisableMinimumFrameDurationOnPhone = true`（Flutter `DisplayLinkManager.swift:45-49`）。CA 动画的刷新率由系统自动决定。
- **`CAMetalDisplayLink`**（iOS 17、macOS 14，[文档](https://developer.apple.com/documentation/quartzcore/cametaldisplaylink)）为「need more control over the timing window」的 Metal 渲染器而设计：
  - 它的 delegate 会收到一个包含 drawable 和 `targetPresentationTimestamp` 的更新（「update your animations based on the time difference between this timestamp and the previous timestamp」）；
  - `preferredFrameLatency` 只接受 1 或 2 帧，并且「may be bigger … for windowed modes on macOS」。
  - 注意事项：Rive 报告称 `CAMetalDisplayLink`「is currently causing crashes on _some_ iOS devices」，并回退到了 `CADisplayLink`（[rive-ios#349](https://github.com/rive-app/rive-ios/issues/349)）。
- **Mac 上的 Adaptive-Sync**（[WWDC21 10147](https://developer.apple.com/videos/play/wwdc2021/10147/)）：在 VRR 显示器上用 `presentAfterMinimumDuration` / `presentAtTime` 获得均匀的节奏。依赖 drawable 反压会导致帧间隔不均。
- **Rune 的规则：** 始终依据*目标呈现时间*而不是回调时间来做动画。动画时钟必须按实际呈现的间隔推进，这样丢帧时会产生更大的步长而不是停滞。这样才能让动效始终沿着它的曲线走。

### 2.7 Liquid Glass（iOS/macOS 26）

- **它是什么**（[WWDC25 219](https://developer.apple.com/videos/play/wwdc2025/219/)）：
  - 一种以**透镜效果**（对其后内容的折射）定义的材质；
  - 会「continuously adapt based on what's behind it」的图层（阴影、色调、动态范围、独立的明暗翻转）；
  - 控件状态之间的形变。
  - 它的规则：玻璃上不叠玻璃，Regular 和 Clear 两种变体从不混用。
- **API：**
  - SwiftUI：`glassEffect(_:in:)`、`GlassEffectContainer`、`glassEffectID`。
  - UIKit：`UIVisualEffectView` + `UIGlassEffect` / `UIGlassContainerEffect`。
  - AppKit：`NSGlassEffectView`（`contentView`）/ `NSGlassEffectContainerView`（`spacing`）。
  - 这些仅限 OS 26+（[glassEffect 文档](https://developer.apple.com/documentation/swiftui/view/glasseffect(_:in:))）。
- **对承载而言重要的机制：**
  - 「This effect is achieved by sampling content from an area larger than itself. However, glass can not sample other glass」（WWDC25 323）。
  - AppKit：把内容放进 `contentView`，系统才会应用活力（vibrancy）和易读性处理。「Avoid placing the NSGlassEffectView behind your content as a sibling view」（[WWDC25 310](https://developer.apple.com/videos/play/wwdc2025/310/)）。
- **自定义渲染器能复现它吗？** 可以近似：SDF 胶囊形、带位移贴图的背景模糊/折射、边缘高光、依据背景亮度自适应的色调。Rive 羽化或 WGSL 背景着色器可以做到接近。但它跟不上 Apple 每个版本的调校、无障碍设置（降低透明度、提高对比度）或系统级的光照响应。Flutter 贡献者认为它会「not 100% match」并且会落后（[flutter#170310 评论](https://github.com/flutter/flutter/issues/170310#issuecomment-2958004370)）。
- **能承载它吗？可以，但有约束（推断；需要 spike）。**
  - 玻璃是一棵 CA 图层子树。渲染服务器会对合成在它下方的任何内容采样，而 `CAMetalLayer`/IOSurface 图层只是普通的被合成内容，所以位于原生玻璃视图*之下*的 Rune surface 应当能正确折射。
  - 玻璃*之上*的内容（标签、图标）必须放在玻璃的 `contentView` 内才能获得活力效果。这意味着要么用原生视图，要么在 `contentView` 内放置第二个 Rune surface（一个 Metal 图层），由 Rune 而不是系统来应用易读性处理。
  - 玻璃的几何（位置、尺寸、形变）必须与 Rune 的帧在*同一个事务*里用 CA 或 SwiftUI 做动画。否则玻璃和内容会错开一帧。这与 Flutter 的 platform view 是同一个同步问题。
  - 实践中：由 Rune 的布局驱动玻璃形状，并通过 `CATransaction` 与 Metal 的 present 一起提交（`presentsWithTransaction`，或像 `FlutterMetalLayer` 那样设置 IOSurface `contents`）。尽可能使用系统的 `GlassEffectContainer` 形变。

### 2.8 非 Apple 框架要在 iOS 上有原生手感必须复现什么

完整清单见下文的「Rune 必须匹配什么」。核心是：

- 每次打断时位置和速度都连续；
- 以 duration/bounce 描述的、默认为弹簧的动效；
- 通过合并实现手势 → 动画的交接；
- 精确的滚动常数；
- 依据呈现时间戳做 120 Hz 的节奏；
- 原生文本输入和无障碍；
- 系统材质和过渡是被承载而不是被伪造。

---

## 3. Rive、Figma、Lottie/Skottie

### 3.1 Rive 渲染器（`rive-runtime/renderer`，MIT）

- **设计。** 这是一个「custom-built for Rive content, for animation, and for runtime」的矢量与光栅渲染器。后端：Metal、Vulkan、D3D11/12、GL/WebGL2、WebGPU（`renderer/src/{metal,vulkan,d3d11,d3d12,gl,webgpu}`）。`RenderContext`「manages all the GPU buffers… required for Rive's pixel local storage path rendering algorithm」（`include/rive/renderer/render_context.hpp:86-88`）。
- **路径。** 贝塞尔曲线在 *GPU 上*被曲面细分（`shaders/tessellate.glsl`）成边缘周围的三角形补丁。抗锯齿的描述见[羽化博客](https://rive.app/blog/how-rive-reinvented-feathering-for-the-vectorian-era)：「triangle-based coverage interpolation… Depending on whether a triangle naturally falls clockwise or counterclockwise, it contributes positive or negative coverage to a pixel.」
- **互锁模式**（`include/rive/renderer/gpu.hpp:1073-1088`）：
  - `rasterOrdering`：Apple 和 Android 瓦片式 GPU 上的像素本地存储 / 光栅顺序组；
  - `atomics`；
  - `clockwise` 和 `clockwiseAtomic`：它们用「clockwise」覆盖填充规则（只有正绕数才填充），使原子操作在没有屏障的情况下也可用；
  - `depthStencil`（MSAA 回退）。

  渐变进入一张 512 宽的渐变斜坡纹理（`constants.glsl:61`）。高级混合模式在着色器内实现。
- **矢量羽化**（2025 年 2 月上线）：
  - 「Instead of an anti-aliasing ramp that's one pixel wide, we could extend it to any width… shape that transition based on a normal distribution curve.」羽化不透明度「is the integral of the normal distribution function」，以真实边缘为中心。
  - 角点和曲线需要二维积分。着色器使用可分离性技巧加一张预计算的**高斯积分一维纹理**（`constants.glsl:64-73`，`GAUSSIAN_INTEGRAL_TEXTURE_STDDEVS = 3`），并在 `eval_feathered_fill`（`draw_path_common.glsl:186-204`）中逐角点计算覆盖率。
  - 大的羽化走羽化图集（`FEATHER_ATLAS_BLIT`）。
  - 它需要 Clockwise 填充规则。NoesisGUI 指出它「tightly coupled to their own custom renderer」（[论坛](https://www.noesisengine.com/forums/viewtopic.php?t=3718)）。
- **文本：** HarfBuzz + SheenBidi 整形（`premake5_v2.lua:97-98`，`src/text/`）。字形作为路径经由同一套解析 AA 渲染，即「Perfect text… crisp at any size」。
- **这个运行时正悄悄变成一个 UI 框架。** 它有：
  - Yoga 布局（`dependencies/premake5_yoga_v2.lua`，`src/layout/`）；
  - 带图层、混合状态和过渡的状态机；
  - 针对指针、键盘、焦点、手柄的监听器，外加 `semantic_listener_group.cpp`；
  - 数据绑定 / 视图模型（`src/viewmodel`）；
  - Luau 脚本（`src/lua`、`scripting/`）；
  - 多线程的命令队列/服务器（`command_queue.cpp`、`command_server.cpp`）。

  Rive 的状态机是声明式的动画即数据：输入（bool/number/trigger）或视图模型属性驱动带条件和混合时长的过渡。它由 `advance(dt)` 求值，这是确定性的。

### 3.2 Figma 渲染器

- **架构**（2015，[Evan Wallace](https://www.figma.com/blog/building-a-professional-design-tool-on-the-web/)）：
  - 用 Emscripten 编译的 C++ 编辑器（先是 asm.js，后来是 wasm）；
  - 所有内存放在一个类型化数组里，因此没有 GC 暂停；
  - 一个「highly-optimized **tile-based** engine with support for masking, blurring, dithered gradients, blend modes, nested layer opacity」；
  - 「our own DOM, our own compositor, our own **text layout engine**」，因为浏览器的文本布局「is inconsistent between browsers… and even… platforms」。他们在 Web 上最大的痛点是「lack of access to glyph outlines and kerning tables」。
- **WebGPU 迁移**（2025 年 9 月上线，[Figma rendering: Powered by WebGPU](https://www.figma.com/blog/figma-rendering-powered-by-webgpu/)）：
  1. 他们在接触 WebGPU **之前**先重新设计了图形接口。绘制调用接收显式参数，`context->draw(vertexBuffer, framebuffer, {texture}, material, …)`，而不是全局绑定。这「fixed a handful of bugs in our WebGL renderer before we even touched WebGPU」。
  2. Uniform 批量上传：`encodeDraw(uniforms, material)…submit()` 把所有 uniform 数据连同偏移量上传到一个缓冲区。
  3. 着色器保持 WebGL1 GLSL。一个自定义预处理器负责升级它们，随后由 **naga**（wgpu 的翻译器）输出 WGSL，布局则被反射给应用。
  4. 同一套 C++ 渲染器既进入 wasm（通过 Emscripten 绑定使用浏览器 WebGPU，并正迁移到 Dawn 的 `emdawnwebgpu`），也经由 **Dawn** 进入原生 x64/arm64（服务端渲染、测试、调试）。
  5. WebGPU 中回读只能是异步的，因此阻塞加载的 GPU 自检变得不可能。取而代之的是仿照上下文丢失处理的、**会话中途从 WebGPU 动态回退到 WebGL**，外加按回退率设定的设备黑名单。
  6. 结果：「a performance improvement… on some classes of devices… neutral on others, but no regressions」。接下来是计算着色器模糊、MSAA 和 RenderBundles。
- **性能流程**（[Keeping Figma fast](https://www.figma.com/blog/keeping-figma-fast/)）：每个 PR 都在 GPU 虚拟机加一个有针对性的真实硬件农场上并行运行性能场景，耗时不到 10 分钟。他们否决了统计 CPU 指令数的做法，因为瓶颈有时在 GPU 或 I/O。

### 3.3 Lottie 与 Skottie：动画即数据

- **Lottie** 是从 After Effects 导出的 JSON（Bodymovin，2015）。它现在是由 Lottie Animation Community 维护的开放规范，附有已发布的规范、校验器和合规性测试（[lottie.github.io](https://lottie.github.io/)）。
- **Skottie**（Skia 的播放器，`modules/skottie/include/Skottie.h`）做这些事：
  - `Animation::Builder` 把 JSON 一次性解析成 **sksg 场景图**（`sk_sp<sksg::RenderNode>`）加一个动画器列表；
  - `seek(t)` / `seekFrame` / `seekFrameTime(t, InvalidationController*)` 运行动画器来改变节点属性并收集损坏矩形；
  - `render(canvas)` 负责绘制。
  - 钩子：用于运行时覆盖的 `PropertyObserver`、`MarkerObserver`、`PrecompInterceptor`、`ExpressionManager`（AE 表达式），以及可插拔的文本整形器。
- **对 Rune 的意义：**
  1. 输出是 t 的纯函数，所以任何一帧都能以无头方式渲染，这让动效的 golden 变得轻而易举。
  2. 设计师创作，工程师绑定。
  3. 损坏区域跟踪由属性失效自然得出。

  Rive 更进一步，提供交互式状态机。Lottie 只有时间线。

---

## 4. Jetpack Compose（Android 手感参考，简述）

- **运行时。** 编译器插件把 `@Composable` 函数变成针对 **slot table** 的调用：这是一个间隙缓冲区，存放分组、被 remember 的值和 key，带有按位置的 memoization（[Under the hood of Compose, 2020](https://medium.com/androiddevelopers/under-the-hood-of-jetpack-compose-part-2-of-2-37b2c20c6cdd)，较旧）。快照状态按作用域跟踪读取，重组只重新运行读取了变化状态的作用域，输入稳定时则跳过。**2026 年新增：** 一个可选启用的链表式 slot table（`ComposeRuntimeFlags.isLinkBufferComposerEnabled`，默认 false），「designed to improve performance primarily when deleting, moving, and reordering」（[源码](https://github.com/androidx/androidx/blob/androidx-main/compose/runtime/runtime/src/commonMain/kotlin/androidx/compose/runtime/ComposeRuntimeFlags.kt)）。
- **阶段：** 组合 → 布局（先 measure 再 place，各有独立的重启作用域）→ 绘制（[文档](https://developer.android.com/develop/ui/compose/phases)）。在 `Modifier.offset { }` 或 `graphicsLayer { }` lambda 内的**延迟状态读取**会跳过组合和重新测量。逐帧动画就是这样保持低开销的，这也是 Rune 的一个关键模式：动画值应当只让*绘制/变换*失效，绝不重建。
- **动画：**
  - `Animatable`（基于协程的单值）：`animateTo`「continu[es] the current value and velocity」，`animateDecay` 处理甩动。
  - `animate*AsState` 和 `updateTransition` 默认为 `spring()`，它「guarantees the continuity of velocity when target value changes」（[文档](https://developer.android.com/develop/ui/compose/animation/customize)）。
  - `Spring` 常量（`animation-core/api/current.txt:681-690`）：`DampingRatioNoBouncy` 1.0、`LowBouncy` 0.75、`MediumBouncy` 0.5、`HighBouncy` 0.2。`StiffnessHigh` 10000、`Medium` 1500（默认）、`MediumLow` 400、`Low` 200、`VeryLow` 50。
  - Material 3 Expressive 的 `MotionScheme` token：默认空间动效 k=380，ζ=0.8；快速空间动效 k=800，ζ=0.6；效果类 ζ=1（`ExpressiveMotionTokens.kt`）。
  - Compose 用刚度和阻尼比来参数化弹簧。Apple 的 duration/bounce 对设计师更友好，两者可以无损互相换算（见 §2.4 的表）。
- **RenderThread 的类比物。** Android 的 HWUI RenderThread 可以在 UI 线程被阻塞时运行 `RenderNodeAnimator`，水波纹就是这样。这相当于 CA 渲染服务器的部分等价物。

---

## Rune 必须匹配什么才能在 iOS/macOS 上有原生手感

1. **120 Hz，依据呈现时间来调节节奏。**
   - iPhone 需要 `CADisableMinimumFrameDurationOnPhone` 和上限到最大值的 `preferredFrameRateRange`。
   - 依据 `targetPresentationTimestamp` 做动画（iOS 17+/macOS 14+ 上用 `CAMetalDisplayLink`，鉴于 Rive 的崩溃报告，以 `CADisplayLink` 作回退）。
   - 尽可能使用帧延迟 1。
   - 空闲时降到更低的刷新率。
2. **与 CA 事务原子地呈现。** 只要有任何原生图层、玻璃或系统视图随 Rune 内容一起移动，Metal 的 present 和 CA 的几何变化就必须一起提交。向 `FlutterMetalLayer` 学习：IOSurface 池、在 `CATransaction` 内交换 `contents`、跳过尺寸过期的帧。
3. **弹簧与 Apple 完全一致：**
   - `spring(duration, bounce)`，默认 bounce 为 0，采用 §2.4 的公式、以感知时长判定完成，并提供 smooth/snappy/bouncy 预设。
   - 每个属性有各自独立的弹簧，可在不同时间启动和停止。
4. **在每次打断时都保留位置和速度的重新定向：** 合并语义（弹簧替换并继承速度），以及不可合并曲线的叠加语义。
5. **通过合并实现手势交接：** 拖动期间用交互式弹簧（短时长、跟踪），然后是继承速度的最终弹簧。依据投影位置（`v/1000·r/(1−r)`）选择吸附目标。滑动滞后约为 10 pt。
6. **滚动视图要逐位一致：** 减速 0.998/0.99 每毫秒、0.55 的橡皮筋、重复甩动时的惯性累积、过度滚动弹簧、分页、滚动边缘的软淡出。通过叠放真实的 `UIScrollView` 并比较轨迹来验证（Flutter 的 `scroll_overlay` 方法）。
7. **变换、不透明度、裁剪、颜色和滤镜的动画时钟放在主线程之外**，就像 SwiftUI 的内置可动画属性一样。主线程卡住应当只影响布局更新，不影响动效。还可以选择把易于描述的简单动画下沉为 `CAAnimation`，以获得完全的免疫。
8. **带身份的布局动画：** 类似 matched-geometry 的、在窗口空间中跨插入与移除的插值，并为进入和退出配上过渡。没有任何东西会突然弹出。
9. **把软边作为原语：** 解析式的羽化填充和遮罩（Rive 风格的高斯积分覆盖率）。让滚动边缘淡出和裁剪羽化便宜到足以成为默认。
10. **原生文本输入和无障碍。** 正确实现 `UITextInput`/`NSTextInputClient`，包括标记文本、听写、Scribble、浮动光标和编辑菜单。向 `UIAccessibility`/`NSAccessibility` 暴露语义树。跟随系统键盘动画；Flutter 的隐藏视图 `presentationLayer` 采样是一个可用的技巧。
11. **承载而不是伪造系统材质和控件：** 通过 `UIGlassEffect`/`NSGlassEffectView` 承载 Liquid Glass，并由 Rune 的布局来定位；系统菜单、sheet 和分享 UI 同理。

## 从 Flutter 的覆盖面策略中借鉴什么

- **在一份极小的 embedder 契约背后掌控像素**：surface、带时间戳的 vsync、输入、IME、无障碍树、剪贴板、窗口。把它写成一个 Rust trait 加一个 C ABI，让第三方（以及智能体）可以在仓库之外新增平台。
- **预编译每条管线**（Impeller）。使用在构建时编译的 WGSL 或 Slang，反射为 Rust 结构体，运行时不编译着色器。
- **在 UI 与渲染器之间设一道显示列表的接缝**，这样录制下来的帧可以无头重放、做 diff、序列化进缺陷报告，并分派给多个后端。
- **把语义作为一等的帧输出。** 它也是智能体可查询的检查器树。
- **确定性测试模式：** 假时钟、在真实字体 golden 之外提供方块字形测试字体的选项、`pump(duration)`、带 diff 和 masked-diff 产物的精确像素 golden、`--update-goldens`。
- **把状态保存在被重载代码之外的热重载**，加上完整的 `reassemble()` 重建。Flutter 文档中记载的失败清单（启动初始化器、静态变量、类型形状变化）就是需要规避的设计规格。
- **在 Web 上也只用一个渲染器。** 采用 Figma 的架构（原生和 wasm 同一份代码，两边底层都是 Dawn/wgpu），而不是 Flutter 另起一套的 Web 引擎。
- **带标签的 GPU 资源，以及一个「playground」工具**，可以在窗口中打开任意测试，或接入帧捕获。

## 要避免什么

- **重新实现文本编辑和选择。** 这是 Flutter 持续时间最长的对齐缺口（仅 iOS 上就有 3,400 行 `UITextInput` 垫片）。使用平台的文本输入协议和系统菜单。字形自己渲染，行为则委托出去。
- **把 platform view 当作事后补丁。** 线程合并、每个原生视图额外的覆盖层、原生视图之上不受支持的滤镜，都源于没有一开始就围绕原子的 CA/SurfaceControl 合成来设计。
- **没有度量回路、按平台手工调校的近似滚动物理。** 常数要么精确（Apple 的是已知的），要么用叠放测试拟合出来。
- **只靠 MSAA 的抗锯齿**来处理 UI 矢量（Impeller 默认 4× MSAA）。使用解析覆盖率。
- **单独的 Web 引擎。**
- **模仿系统设计语言**（Cupertino 模仿 UIKit）。它们每年都会漂移，Liquid Glass 就是明证。在「原生」重要的地方承载系统组件，其余各处则让 Rune 自己的设计语言成为一等公民。
- **想当然地使用原生 `CAMetalLayer`。** Flutter 需要自定义图层才能避免丢帧，Rive 则遇到了 `CAMetalDisplayLink` 崩溃。要预留一次节奏 spike 的预算，在真机上抓取帧轨迹。

---

## 对 Rune 的建议

1. **动画模型。** 完全采用 Apple 的语义：
   - `Spring { duration, bounce }` 作为唯一面向用户的弹簧类型，并保留刚度/阻尼的后门；
   - 弹簧采用带速度的合并，曲线采用叠加组合；
   - 以交互式弹簧跟踪手势，松手时合并；
   - 以感知时长判定完成。

   在专用的动画与渲染线程上求值，该线程读取可动画属性的快照。主线程只提交目标值。这样既重现了 SwiftUI 内置行为，又能让动效在 UI 线程卡顿时继续运行。
2. **帧节奏。**
   - Darwin：`CAMetalDisplayLink`（延迟 1），以 `CADisplayLink` 作回退。
   - 通过 Flutter 风格的 IOSurface `CALayer`，*或*在原生图层必须保持同步时使用带 `presentsWithTransaction` 的 `CAMetalLayer` 来呈现。通过 spike 决定，在带 ProMotion 的 iPhone Pro 和 Mac 上用 Instruments 的卡顿轨迹验证。
3. **渲染器质量门槛。** 解析 AA 加羽化边缘原语（Rive 的做法）是底线。羽化遮罩是默认的裁剪样式。
4. **原生集成。** 从第一天起就构建一等的「宿主图层」节点，其 CA 图层与 Rune 的帧在同一个事务里摆放和做动画。在承诺做任何自定义玻璃之前，先对 Liquid Glass 的承载做 spike（Metal 内容在 `UIGlassEffect` 之下，玻璃几何由 Rune 驱动）。
5. **测试。** 确定性的无头模式（假时钟、可 seek 的动画、显示列表转储、带 diff 产物的 golden PNG），外加滚动/弹簧叠放工具，把 Rune 的轨迹与 `UIScrollView` 和 `CASpringAnimation` 的轨迹做数值比较。

**被否决的方案**

- *把所有动效下沉到 Core Animation（CA 即渲染器）。* 它能带来完美的卡顿免疫，但会把渲染器绑死在 Apple 上，让动画内容里无法使用自定义着色器和羽化，也无法移植。Apple 自己的 SwiftUI 已不再这样工作。
- *封装 Flutter 或 Impeller。* 项目要求自己掌控整个栈。Impeller 的 MSAA/SDF 质量低于门槛，而且 Dart 不是合适的语言。
- *直接使用 Rive 的渲染器。* 它是 MIT 协议、质量很高，但它是 C++，并且专门针对 `.riv` 内容。应把算法（clockwise 填充、解析羽化）移植进 Rune 的 Rust 渲染器，或与 Vello 做对比（见其他报告）。
- *Cupertino 风格的模仿式 widget 集。* 被 Liquid Glass 的教训排除。

## 开放问题

1. 位于 `UIGlassEffect`/`NSGlassEffectView` 之下的 `CAMetalLayer`（或 IOSurface 图层）能否完全保真地折射？玻璃几何能否在 120 Hz 下与 Metal 的 present 同步地做动画？（在 iOS 26 和 macOS 26 上做 spike。）
2. `CAMetalDisplayLink` 在当前 iOS（26.x）上有多稳定？Rive 的崩溃是否仍可复现？
3. SwiftUI 的主线程之外求值，能否在主线程被完全阻塞时存活，还是只是避免了调用视图代码？在 `.spring` 的 scaleEffect 期间人为制造 200 ms 的主线程停顿，并与 `CASpringAnimation` 对比测量。
4. Apple 精确的橡皮筋和分页常数在 iOS 26 中是否没变？通过逐帧跟踪 `UIScrollView.contentOffset` 并拟合来测量。
5. 在 UI 尺度（A 系列 GPU 上 120 Hz 的数百个软边矩形）下，解析羽化与可分离模糊相比的开销如何？在预留的 Mac 上对 Rive 渲染器的 `path_fiddle` 与 Vello 做基准测试。
6. 在没有 JIT 的真机 iPhone 上做热重载：在 debug 构建的 iOS 代码签名规则下，wasm UI 模块、被解释的 DSL 或 dylib 重载是否可行？（Flutter 在 debug 下依赖 Dart VM 的 JIT。）
