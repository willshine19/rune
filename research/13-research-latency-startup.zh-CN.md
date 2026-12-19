# 13 – Rune 的启动与输入到光子延迟技巧

> 本文为 [13-research-latency-startup.md](13-research-latency-startup.md) 的中文翻译，内容以英文原文为准。

本文基于对下列来源的既有了解写成；这一轮没有做网络爬取，也没有构建或测过任何东西。除标注 *（估计）* 的以外，数字均来自所引用的来源。依赖前请逐一核对链接。

## 摘要

- 瞬时首帧主要是**合成器交接问题**，而不是渲染问题。最便宜的路线是用 `CALayer`/`IOSurface`（或 Android 启动屏）承载预渲染的像素，由操作系统在我们的代码运行之前显示。随后实时树替换它，而不产生可见的变化。
- 预渲染帧只有在实时首帧**逐位一致**时才是不可见的。Rune 的确定性无头渲染器让这一点可以被测试，而 GPUI/Flutter 做不到。这是最强的独有优势。
- macOS 上的冷启动开销主要来自 dyld、缺页和 wgpu 设备/管线创建。静态链接、页面排序和管线缓存分别针对这三者。
- 输入延迟的收益来自三处：**晚锁存**（late latching，尽可能晚地采样输入）、**预测触摸**和**呈现时间控制**（`CAMetalDisplayLink`、`presentAfterMinimumDuration`、DirectFlip、Wayland commit-timing）。
- 感知阈值为目标提供了依据：直接操纵的触摸到光子延迟约 1 ms 时，感知上明显更好；而 100 ms 是「瞬时」启动的下限。
- 这些想法大多不适合人工维护（order file、按外观和尺寸生成的像素 blob、各平台的呈现循环）。如果由构建管线重新生成，成本就很低。

## 发现

### 1. 由操作系统显示的静态首帧图层（iOS/macOS）— **立即采用**
- iOS：启动屏 storyboard，加上系统截取的应用切换器快照（`applicationDidEnterBackground` 快照、状态恢复）。Apple 的指南是启动图必须与第一屏一致（[HIG: Launching](https://developer.apple.com/design/human-interface-guidelines/launching)）。
- Rune 的用法：构建时生成一个等价于启动 storyboard 的东西，或者更灵活地，生成一个 `CAMetalLayer`/`CALayer`，其 `contents` 是嵌入二进制的 `IOSurface` 或 `CGImage`（从压缩 blob 中惰性解码）。它在 `applicationDidFinishLaunching` 里、任何 wgpu 工作之前安装。之后由 Metal 图层接管 `contents`，静态图层与首次实时呈现在同一个 CA 事务中移除。
- 在 macOS 上，在运行时初始化之前先用该图层显示一个无边框窗口。把窗口背景设成一致的颜色，以避免白屏闪烁。
- 变体：按外观（浅色/深色）、按缩放因子、按常见窗口尺寸。在 CI 中运行无头渲染器生成，并存为 AVIF/zstd 压缩的 BC7，或在尺寸很小时存为原始 8888。1280×800 的 8888 帧约 4 MB *（估计）*，所以优先用 zstd/lz4。该尺寸下的解码开销约 2–5 ms *（估计）*。
- 风险：动态内容（用户数据、恢复的窗口尺寸）。缓解：退出时对**上一次会话**的帧做快照（见第 2 项），并回退到构建时生成的帧。

### 2. 上次会话的快照，类似 iOS 应用切换器快照 — **立即采用**
- 机制与第 1 项相同，但像素来自上一次运行的最后一帧（在退出/进入后台时写入，以外观 + 尺寸 + 缩放为键）。这正是 iOS 对后台应用所做的，也是浏览器对 bfcache/标签页缩略图所做的。
- Rune 的用法：把 `IOSurface` 字节存放在应用缓存目录中。重新启动时首先显示。不匹配时（版本哈希变了）回退到构建时生成的帧。
- 风险：显示过期数据。要求每个视图带「可快照」标志，敏感视图排除在外。

### 3. Chrome 的 paint holding / View Transitions 式交接 — **采用（原则）**
- [Chrome paint holding](https://developer.chrome.com/blog/paint-holding) 在同源导航期间保持绘制上一个页面，直到新页面的首次内容绘制，从而避免白屏闪烁。同样的原则适用于此：**在实时帧就绪之前不呈现；在此之前保持旧像素。**
- Rune 的用法：交接规则是「在通过视觉相等门禁或已就绪的第一个实时帧上完成实时替换」。只有当 golden diff 非零时，才使用过渡（例如 80 ms 交叉淡入，基于弹簧动画）。
- 成本：低。这是外壳中的一项呈现策略。

### 4. 借助确定性渲染的逐位一致交接门禁 — **立即采用（Rune 特有）**
- 计划中的保证（「golden diff = 0」）要求实时 GPU 帧等于预渲染帧。不同的 GPU 和驱动会产生不同的抗锯齿/伽马/子像素文本；CPU 渲染的快照会与 GPU 渲染相差几个最低有效位。
- 选项：(a) 在参考 GPU 上用同样的 wgpu 路径渲染快照，接受一个小容差（例如每通道 ≤ 1/255），并在约 1 帧内淡入；(b) 让**第一个实时帧**就是快照本身（一个带纹理的 quad），然后重新实时渲染，把差异淡化到感知阈值以下；(c) 首次运行时按 GPU 家族做快照（见第 8 项）。
- 采用 (a)+(c)。在 CI 中按设备类别度量最大差值。

### 5. Android SplashScreen API + Baseline Profiles — **以后再说（Android 排在最后），但思路可迁移**
- [SplashScreen API](https://developer.android.com/develop/ui/views/launch/splash-screen) 与 [Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview)：Google 报告称，对热点代码路径做 AOT 编译后冷启动快约 30%（因应用而异）。
- 迁移：基于性能剖析数据的优化思路是通用的。从无头启动中收集缺页和调用顺序轨迹，并交给二进制排序（第 7 项）。启动屏交接与第 1–3 项相同。

### 6. 进程快照：V8/Node 启动快照、Emacs portable dumper、CRIU/CRaC — **spike（部分）/ 跳过（完整）**
- [Node 启动快照](https://nodejs.org/api/cli.html#--build-snapshot)和 V8 快照以毫秒级反序列化堆，而不是重新执行初始化。[Emacs pdumper](https://www.gnu.org/software/emacs/manual/html_node/elisp/Dumping.html) 对 Lisp 状态做同样的事：启动从数秒降到几十 ms。[CRaC](https://openjdk.org/projects/crac/) 和 CRIU 在预热之后恢复进程（已发布的演示中，JVM 启动从数秒降到约 40–100 ms）。
- Rune 的实用子集：不要对进程做快照（GPU 上下文和窗口系统句柄无法恢复）。而是对**纯 CPU 状态**做快照：初始树、已解析的布局、已整形的文本 run（Parley 的字形簇 + 位置）、字形图集内容和字体表，以零拷贝格式序列化（`rkyv` 风格，mmap）。加载就是 `mmap` 加指针修正（用相对指针则无需修正），所以启动时没有解析或整形工作。
- 成本：格式版本管理。智能体可以在每次构建时重新生成。风险是缓存过期；以二进制 + 字体的内容哈希为键。
- macOS 上没有完整进程的 CRIU；跳过。

### 7. 二进制布局：order file、PGO、BOLT、静态链接、dyld 开销 — **立即采用（便宜），先度量**
- macOS dyld：每个 dylib 都会增加映射、重绑定和初始化器的开销。dyld 4 加上[链式修正](https://developer.apple.com/videos/play/wwdc2022/110362/)能降低它。只带系统框架的单个静态链接 Rust 二进制接近下限（Apple 芯片上 hello-world 进程约 10–15 ms *（估计）*）。
- 页面换入主导冷启动：首次执行代码要从磁盘拉取页面（每个 16 KB 缺页在热状态下约几十 µs，冷状态下要多得多）。链接器的 `-order_file`（ld64/lld）把启动时用到的函数放在一起。Apple 文档介绍了 order file 以及 [Xcode 的「Generate Link Map」/order file 性能剖析](https://developer.apple.com/documentation/xcode/improving-your-app-s-performance)。Meta/Google 报告函数排序带来了两位数百分比的启动改善（[LLVM Propeller](https://research.google/pubs/propeller-a-profile-guided-relinking-optimizer-for-warehouse-scale-applications/)、[BOLT](https://github.com/llvm/llvm-project/tree/main/bolt)；BOLT 以 ELF 为主，所以 Linux 上用 Propeller/order file，Mach-O 上用 `-order_file`）。
- Rune 的用法：CI 在追踪器下运行无头启动（例如 `-finstrument` 风格或采样加缺页日志），产出 order file，发布构建时用它链接。另外：`opt-level=3` + `lto="fat"` + `codegen-units=1`、`panic=abort`、启动时不做重型的 `std::fmt` 初始化、避免 `lazy_static` 扇出；在 `main`、窗口创建后、设备创建后、首次呈现处打 `mach_absolute_time` 时间戳。对启动路径做冷热拆分。
- 成本：低到中；智能体可以维护这条管线。收益 *（估计）*：首帧之前的冷启动缩短 10–30%。

### 8. 管线/着色器预热与缓存 — **立即采用**
- Metal 管线创建（MSL 编译 + PSO）冷启动时每个花 5–50 ms；[Metal binary archives](https://developer.apple.com/documentation/metal/mtlbinaryarchive) 存储已编译的 GPU 二进制以避免这一开销。WebGPU/wgpu：较新的 wgpu 中有管线缓存（Vulkan 上的 `PipelineCache`；Metal 上提前用 naga → MSL）。
- Rune 的用法：在构建时预编译所有着色器（naga → MSL → `metallib`），并从 bundle 中加载该库；首次运行时为每个 GPU 家族构建二进制 archive（并在 bundle 中为常见的 Apple GPU 家族附带一份）。限制管线数量（一小组固定的 uber shader 加特化常量），使预热只需寥寥几次调用，并且可以在静态帧已经显示在屏幕上时于后台线程发出。
- 还要为首帧预热字形图集（来自第 6 项缓存的已整形 run）。

### 9. 惰性/并行初始化：关键路径 = 像素 — **立即采用**
- 顺序：(1) 主线程：窗口 + 静态图层（≤ 20 ms）；(2) 线程 A：wgpu instance/adapter/device；(3) 线程 B：通过 mmap 加载字体，从缓存做 Parley 整形；(4) 线程 C：从快照构建树；然后渲染。其他所有事情（无障碍树、IME、网络、热重载服务器）都在首次呈现之后。
- 需要度量的已知开销：`wgpu` 适配器枚举（macOS 上约 5–30 ms *（估计）*）、`CAMetalLayer.nextDrawable` 的首次调用、用 CoreText 做字体回退枚举（可能超过 50 ms；启动时避免枚举系统字体）。
- 与 Flutter 对比：[Flutter AOT](https://docs.flutter.dev/resources/faq#what-technology-is-flutter-built-with) 消除了 JIT 开销，[Impeller](https://docs.flutter.dev/perf/impeller) 预编译着色器，因为 Skia 的运行时着色器编译造成了首次运行的卡顿。Rune 对应的做法已在计划中（第 8 项）。

### 10. 呈现前的输入晚锁存（VR 技术）— **立即采用**
- VR 运行时尽可能晚地采样头部姿态，在 CPU 构建完帧之后、GPU 提交之前（[Oculus late latching](https://developer.oculus.com/blog/optimizing-vr-graphics-with-late-latching/)，据报告在移动端节省约一帧延迟）。
- Rune 的用法：渲染线程（解析弹簧、GPU 驱动）在编码最终 uniform 缓冲区之前，立即从一个无锁原子槽中读取**最新的指针位置/拖动速度**。因为弹簧是解析式的，并且在呈现时间戳处求值，所以跟随拖动的变换可以写入一小块「late」uniform 区域，在主命令缓冲区构建完成后再打补丁（在 `commit` 之前写入的环形缓冲区槽位）。布局和文本不会重做；只有被拖动节点的变换做晚锁存。
- 成本：中等；需要一个用于拖动变换的「late uniform」概念。收益：最多 1 帧（120 Hz 下为 8.3 ms）。

### 11. 预测触摸与指针事件 — **采用（先做 iOS），模型选择做 spike**
- iOS：[`UIEvent.predictedTouches(for:)`](https://developer.apple.com/documentation/uikit/uievent/1613844-predictedtouches)，以及用于获取全速率采样的合并触摸（coalesced touches）。Apple 自己的文档建议绘制预测点，并在下一帧丢弃它们。Chrome：[`getPredictedEvents()`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/getPredictedEvents) 以及 Chromium 输入预测器（kalman、最小二乘、线性/二次变体，见 [Chromium input prediction design](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/ui/base/prediction/)），发现滚动更适合 Kalman 滤波，绘制更适合最小二乘。
- Rune 的用法：对直接操纵手势，用 240 Hz 的 `coalescedTouches` 作为真实采样路径（为弹簧交接提供平滑的速度），并用匀速或带阻尼加速度的 Kalman 模型向前预测约 1 帧，渲染预测位置，但绝不提交到状态中。松手时，把**实测**（而非预测）速度交给弹簧。在 macOS 触控板/鼠标上，只对拖动使用预测。
- 风险：方向变化时的过冲伪影；按置信度限制预测范围（上限 1 帧还是 2 帧），并用确定性回放的真实录制轨迹来检验（很适合智能体验证：录制输入轨迹，无头回放，度量预测误差）。

### 12. 呈现时间：CAMetalDisplayLink、最小时长、DirectFlip、Wayland — **Apple 上采用，其他平台 spike**
- Apple：[`CAMetalDisplayLink`](https://developer.apple.com/documentation/quartzcore/cametaldisplaylink)（iOS 17 / macOS 14）会带着目标呈现时间戳和提交 drawable 的截止时间触发，所以渲染线程可以恰好及时地唤醒，而不是在 vsync 之后固定偏移。用 `drawable.present(afterMinimumDuration:)`/`present(at:)` 保持帧节奏，并在 macOS 上用 `maximumDrawableCount = 2` 获得最低延迟（CAMetalLayer 属性）。设置 `displaySyncEnabled`，除非需要，否则关闭 `wantsExtendedDynamicRangeContent`。用 `presentedTime` / `MTLDrawable.addPresentedHandler` 度量延迟。
- Windows：DXGI flip 模型配合[独立翻转 / DirectFlip](https://devblogs.microsoft.com/directx/dxgi-flip-model/)，在交换链覆盖窗口时跳过 DWM 合成（需要 `DXGI_SWAP_EFFECT_FLIP_DISCARD`，以及通过 `SetMaximumFrameLatency(1)` 和 `GetFrameLatencyWaitableObject` 获得的可等待对象），在已发布的测试中减少约一帧延迟。
- Linux/Wayland：[`wp_presentation`](https://wayland.app/protocols/presentation-time) 反馈提供真实的呈现时间戳；[`wp_commit_timing_v1`](https://wayland.app/protocols/commit-timing-v1)（staging，2024–25）让客户端指定目标呈现时间；[`wp_fifo_v1`](https://wayland.app/protocols/fifo-v1) 提供按 vsync 节奏的正确提交。支持时用于帧节奏控制。
- Rune 的用法：每个外壳一个 `PresentClock` trait，暴露 `next_present_deadline()` 和 `actual_present_time(frame)`。渲染线程的调度：输入锁存 → 在*目标呈现时间*对弹簧求值 → 编码 → 在截止时间前约 1–2 ms 的余量处提交。这与解析弹簧统一起来（在精确预测的显示时间求值，消除了抖动）。
- 风险：各平台的代码以及 wgpu 的限制（wgpu 隐藏了呈现时间；在 Apple 上可能需要绕过 wgpu 的 surface 呈现，直接使用 `CAMetalLayer`，计划似乎允许这样做）。验证 `wgpu` 是否暴露帧时间提示，否则用原始的 `CAMetalLayer`。

### 13. 帧节奏研究 — **采用（原则）**
- [Android Frame Pacing / Swappy](https://developer.android.com/games/sdk/frame-pacing) 与 Apple 自己的文档一致：按显示时间线而不是定时器来控制节奏；降到稳定的较低速率，而不是来回振荡；度量相邻两次呈现之间的差值，而不是帧时间。相关的输入到光子研究（例如 [Nvidia Reflex](https://www.nvidia.com/en-us/geforce/technologies/reflex/) 通过控制 CPU 提交的节奏让队列保持为空，从而降低系统延迟）与第 12 项是同一个恰好及时的思路。
- Rune 的用法：保持渲染队列深度为 1；渲染线程**睡眠到截止时间减去实测的编码 + GPU 时间预算（带 p99 余量的 EWMA）**，然后锁存。把它逐帧记录到计划本来就想要的帧追踪中。

### 14. 感知延迟阈值 — **用作目标**
- Ng、Lepinski、Wigdor、Sanders、Dietz，[*Designing for Low-Latency Direct-Touch Input*（UIST 2012）](https://dl.acm.org/doi/10.1145/2380116.2380174)：在直接触摸拖动中，人们能察觉到低至约 1 ms 的改善；10 ms 是通常能察觉到的「感觉相连」的边界；后续的 [*How Fast is Fast Enough?*（CHI 2013，Jota 等）](https://dl.acm.org/doi/10.1145/2470654.2481317)发现 1 ms、10 ms 与 50 ms 的拖动是可以区分的。Microsoft Research 的 1 ms 触摸演示是「1 ms 触摸」说法的来源。
- Rune 的用法：拖动跟随的预算：iOS 硬件下限在 120 Hz 下约为 2 帧（≈16 ms），预测可抵消约 1 帧；对实测的触摸到呈现设置 CI 门禁（以后在实验室用高速摄像机；现在在软件中用 `presentedTime` 减去事件时间戳）。启动：≤ 100 ms 即为「瞬时」；计划中的 50 ms 完全在其范围内。

### 15. 小幅更新时在输入上立即绘制 — **spike**
- 直接在渲染线程中绘制反馈（按下状态、光标、拖动手柄），不等待主/UI 线程做布局/树 diff：输入线程 → 渲染线程消息 → 给一个保留的「浮层」图层打补丁。这就是 Core Animation 的渲染服务器免费提供给 SwiftUI 的能力（`CAAnimation` 在进程外运行）。
- Rune 的用法：渲染线程拥有一个「交互层」，其中是以节点 id 为键的变换/不透明度/颜色覆盖，由输入事件直接用解析弹簧更新，使按下响应永远不必等待应用线程。应用树随后予以确认。风险：存在两个事实来源；缓解：让覆盖显式、短暂且可追踪。

## 借鉴
- iOS 快照 + paint holding 的交接策略（1–3）。
- Impeller 的「无运行时着色器编译」规则（8）。
- 晚锁存与 Reflex 式的恰好及时提交（10、13）。
- Chromium 的预测器家族，以及它在录制轨迹上测试预测器的习惯（11）。
- Emacs/Node 加载预先计算好的状态而不是现场计算的思路，仅限纯数据（6）。
- 用 order file / Propeller 处理页面换入（7）。

## 避免
- 完整的进程检查点（CRIU/CRaC）——无法移植到 macOS/iOS，GPU 状态也无法保存。
- 在没有标志的情况下，对用户私密或变化很快的视图显示过期快照。
- 预测超过约 1 帧，或把预测状态提交到模型数据中。
- 对 Mach-O 依赖 BOLT（以 ELF 为中心）；改用 `-order_file`。
- 晚锁存路径中的逐帧堆分配或锁竞争。

## 对 Rune 的建议（按优先级）
1. **静态像素图层 + 逐位一致的交接门禁**（第 1–4 项）。把它作为首个里程碑的外壳功能；CI 断言最大差值和启动时间线。
2. **预编译着色器 + Metal binary archive + 并行初始化的关键路径**（8、9）。50 ms 预算中可控的最大一块。
3. **基于 `CAMetalDisplayLink` 的帧时钟，恰好及时锁存，并在目标呈现时间对解析弹簧求值**（12、13、10）。
4. **合并 + 预测的触摸管线，配合录制轨迹回放测试**（11）。
5. **order file/PGO 的启动布局管线，以及缓存的已整形文本/图集快照**（6、7）。

否决：进程快照（6，完整版）；运行时着色器 JIT；固定偏移的 vsync 定时器。

## 开放问题
- wgpu 在 Metal 上是否暴露了足够的呈现控制（目标时间戳、drawable 数量、`presentedTime`），还是 Apple 外壳必须直接拥有 `CAMetalLayer`？
- 在每个 Apple GPU 家族上，CPU/无头快照与实时 GPU 帧之间可达到的最大像素差值；容差 + 1 帧淡入是否足以做到不可见？
- M 系列冷启动时真实的 wgpu 设备初始化和首次 `nextDrawable` 开销（在专用 Mac 上度量，而不是开发者桌上的显示器）。
- 跨外观 × 缩放 × 窗口尺寸变体的嵌入快照大小与解码开销；我们存原始数据、lz4 还是 BC7？
- iOS：启动屏的替代方案能否是在 `didFinishLaunching` 之前设置的 CALayer 图像，还是必须是 storyboard/`UILaunchScreen` 图像？（后者需要静态资源，所以构建必须向资源目录输出一张 PNG。）
- 在 Rune 自己录制的拖动轨迹上，哪种预测器（Kalman 还是最小二乘）表现最好？
