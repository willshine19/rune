# 热重载：保留原生宿主，重载视图和小型处理函数

> 本文为 [07-hot-reload.md](07-hot-reload.md) 的中文翻译，内容以英文原文为准。

调研日期：2026-10-21。本报告为 Rune 重载架构的选型提供依据。它是资料调研，不是完整的基准测试；实际的 spike 另行进行。

## 摘要

- 目标是在 Mac 和已连接的 iPhone 上，让 token、视图结构和小型解释执行的处理函数从保存编辑到呈现帧不超过 300 ms。渲染、文本、布局、动画求值和持久的应用状态都保持原生。
- 两个平台使用同一种可重载的视图表示。一门小型声明式语言或受限的表达式解释器，可以让设计师最常做的那类编辑避开原生编译和可执行内存的变更。
- 为 Mac 和模拟器上的 Rust 实现编辑加入 Subsecond。它当前的源码明确排除了真机 iOS 设备。它的文档对当前 workspace 支持情况的描述也偏保守，因此应以实际检查过的实现为准，而不是只看简介里的限制。
- 原生函数替换不会迁移 Rust 状态。结构体布局、闭包、future、trait 对象的 vtable、线程局部存储和析构函数的所有权，都需要一条明确的兼容性边界。
- Flutter 证明了在调试器配合下，设备上的热重载和 JIT 仍然可行。当前的 Dart/Flutter 代码包含针对可执行页的特殊处理和随版本变化的 LLDB 变通方案。只附加一次调试器，并不是 Rust dylib 加载器的通用解法。
- InjectionNext 宣称支持真机，但 2026 年 7 月一份详细的 iPhone 失败报告和 10 月维护者的回复，使现代设备上的加载问题仍未解决。HotReloadKit 有意只支持 Mac 和模拟器。两者都没有建立起可靠的 iPhone 真机 Rust 补丁路径。
- wasm3、WAMR 的解释器和 wasmi 可以在没有原生 JIT 的情况下执行替换逻辑。但它们仍有模块加载、解释执行的开销，对于 Rust 客体还要承担 Rust 编译的开销。一份当前的 iPhone 基准测试支持把开销大的 UI 工作留在解释器之外。
- 围绕明确的节点/状态 ID 和 schema 来构建状态保留。保留兼容的状态；迁移已声明的变更；只重置不兼容的子树；原生核心变更则带着快照重启。每一代都原子地应用，并以它的首个呈现帧作为确认。
- 所查阅的资料都没有建立起通用的、低于 300 ms 的原生 Rust 或真机从编辑到像素的保证。下文的预算是拟定的工程目标，不是测量值。

## 1. 度量完整的从编辑到帧的路径

对于由保存触发的重载，需要度量：

```text
file save → detection/batching → parse or compile → link/package
          → device transfer → validate/load → commit generation
          → reconcile/layout → GPU work → presented frame
```

`dlopen` 之后应用给出的回执，或编译之后 CLI 打出的消息，都停得太早。要在每个阶段记录 generation ID。对于交互式控件，起点应取输入事件，而不是文件保存。在 120 Hz 下一帧间隔为 8.33 ms；在 60 Hz 下为 16.67 ms。编译可以在后台进行，但最终的应用也必须塞进当前帧的工作量里。

### 现有数字究竟能说明什么

| 系统 | 数字 | 证据类别与局限 |
|---|---|---|
| Subsecond/ThinLink | 增量构建低于 500 ms | 作者声明，见[运行时文档第 168–183 行](https://github.com/DioxusLabs/dioxus/blob/7a817390a69294f614b3055aae2dacdf25c050a2/packages/subsecond/subsecond/src/lib.rs#L168-L183)。没有从设备到呈现帧的分布数据。 |
| Subsecond 符号缓存 | 文档站的补丁时间从 3 s 降到 1.1 s | 作者自报的测量，见[源码注释第 63–68 行](https://github.com/DioxusLabs/dioxus/blob/7a817390a69294f614b3055aae2dacdf25c050a2/packages/cli/src/build/patch.rs#L63-L68)。硬件和采样方式未说明。表明真实工作负载可能超过 300 ms。 |
| HotReloadKit | 安全编辑大约 100–300 ms | [README](https://github.com/kitlangton/hot-reload-kit/blob/410708f0a204618d7ef3afc923f3e5790bcc80d6/README.md) 的声明，并非公开的延迟数据集。运行时回执发生在失效之后，不代表已确认显示。 |
| Flutter | 示例日志显示 978 ms | [官方热重载指南](https://docs.flutter.dev/tools/hot-reload)。是示意性输出，不是基准测试或 SLA。 |
| React Native Fast Refresh | “一两秒内” | [官方指南](https://reactnative.dev/docs/fast-refresh)，是定性的产品预期，而不是低于 300 ms 的结果。 |
| `hot-lib-reloader` | 默认 500 ms 防抖；建议 20–50 ms | [README](https://github.com/rksm/hot-lib-reloader-rs/blob/master/README.md)。是配置的等待时间，尚未计入编译/加载/渲染的开销。 |
| Slint live preview | 50 ms 重建防抖 | [实现](https://github.com/slint-ui/slint/blob/6a6fe8c874809d8c35a656809ccb33582276989d/internal/live-preview/lib.rs)。它另外在 macOS 上有 200 ms 的[监视器重扫延迟](https://github.com/slint-ui/slint/blob/6a6fe8c874809d8c35a656809ccb33582276989d/internal/live-preview/file_watcher.rs#L98-L108)，用于修复监视变更后漏掉的事件；它不是通用的 200 ms 编辑延迟。 |
| Makepad 当前的脚本重载 | 没有找到可信的端到端数字 | 源码证明脚本编辑存在无需编译 Rust 的路径，但不是测得的延迟。 |

Subsecond CLI 的完成日志同样早于渲染帧的确认（[builder 源码](https://github.com/DioxusLabs/dioxus/blob/7a817390a69294f614b3055aae2dacdf25c050a2/packages/cli/src/build/builder.rs#L883-L895)）。不要把这些数字当成度量的是同一个终点来比较。

## 2. Subsecond 省去了大量链接工作，但 Rust 兼容性仍留给 Rune

所检查的 Dioxus 修订版：`7a817390a69294f614b3055aae2dacdf25c050a2`（2026-10-17）。已发布的 Subsecond 文档当前对应 0.7.10 版；这里的实现结论针对固定的仓库修订版。

### ThinLink 复用运行中程序的符号

基线构建会记录编译器/链接器参数和符号信息。生成补丁时，CLI 重新编译有变更的 workspace crate 和顶层 crate，然后把新代码链接到运行进程中已有的符号上。对于其余未定义的符号，它会生成汇编桩，并使用运行中的应用提供的地址来应对地址空间随机化。因此补丁不必把未变化的依赖归档重新链接进一个全新的应用。

运行时加载补丁镜像，调整地址映射，保留该镜像，并发布新的跳转表。通过 `subsecond::call`/`HotFn` 的调用会到达更新后的实现。何时让视图失效/重建、如何处理保留的状态，仍由框架的集成来决定。参见 [workspace/链接流程](https://github.com/DioxusLabs/dioxus/blob/7a817390a69294f614b3055aae2dacdf25c050a2/packages/cli/src/build/link.rs#L135-L265)、[符号映射](https://github.com/DioxusLabs/dioxus/blob/7a817390a69294f614b3055aae2dacdf25c050a2/packages/cli/src/build/patch.rs#L424-L463)和[运行时加载](https://github.com/DioxusLabs/dioxus/blob/7a817390a69294f614b3055aae2dacdf25c050a2/packages/subsecond/subsecond/src/lib.rs#L498-L546)。

有两处文档与实现不一致，值得注意：

1. **所检查的实现里存在 workspace 支持。** 运行时的简介文档仍然说只有顶层 crate 会打补丁。`compile_workspace_hotpatch` 现在按依赖顺序重放有变更的 workspace crate，并链接它们更新后的 rlib。旧的 [workspace issue #4160](https://github.com/DioxusLabs/dioxus/issues/4160) 已于 2026 年 2 月通过 #5291 关闭。这并不能证明每种 workspace 配置都能工作，但“只有 main.rs”已经是过时的指引。
2. **不要假设能精确到函数体级别的差异。** ThinLink 的文档宣称做目标文件差异。所检查的路径收集新的 `.rcgu.o` 文件加上更新后的 workspace rlib，补丁映射则匹配同名符号。这不能证明只有逐字节发生变化的函数体才会进入每个补丁。要测量补丁大小和失效范围，而不是假设粒度理想。

### 未变化的状态只有在其表示保持兼容时才安全

[运行时自己列出的限制](https://github.com/DioxusLabs/dioxus/blob/7a817390a69294f614b3055aae2dacdf25c050a2/packages/subsecond/subsecond/src/lib.rs#L77-L122)包括：

- 结构体大小/对齐/布局的变化，需要由框架管理重新实例化。用新代码去处理旧布局可能崩溃。
- 被跟踪的全局变量会保留，改名的全局变量算新变量，初始化表达式的变更会被忽略。新引入的全局变量不会运行析构函数。
- 被打补丁的 crate 里的线程局部变量会重置。当前的 [TLS 补丁处理](https://github.com/DioxusLabs/dioxus/blob/7a817390a69294f614b3055aae2dacdf25c050a2/packages/cli/src/build/patch.rs#L1192-L1234)仍然为每个补丁创建各自的副本；初始化的修复并不会让它们成为持久的宿主状态。
- 函数指针的同一性，不是跨代的可靠细粒度变更检测手段。

`subsecond::call` 提供的是一条重载/展开边界，并不能证明任意现有的 Rust 值与新代码相匹配。所检查的 `try_call` 路径会对可调用指针做类型转换；它不提供完整的 schema/布局校验。被修改的 async 函数，其编译器生成的 future 类型也会随之改变。即使顶层函数被替换了，已有的 future、被捕获的闭包和 trait 对象仍可能持有旧实现的指针。

**Rune 的用法：** 把调度器、运行时/Tokio 的所有权、状态存储、GPU 对象和线程局部变量放在稳定的宿主里。只给小型的视图构建器/reducer 入口打补丁。在调用替换代码之前，拒绝不兼容的 schema。使用以 generation 为作用域的任务和回调，并在重载时做静默或取消。在能证明可以安全回收之前，保留旧镜像常驻；用快照/重启策略限制内存。

### 平台标签需要加限定

源码列出了 macOS、Linux、Windows、Android、wasm32 和 iOS arm64，随后明确写道：**由于代码签名，不支持 iOS 真机；请使用模拟器**（[第 193–208 行](https://github.com/DioxusLabs/dioxus/blob/7a817390a69294f614b3055aae2dacdf25c050a2/packages/subsecond/subsecond/src/lib.rs#L193-L208)）。这是项目自己声明的支持范围，不是这里独立测试过的矩阵。对 Rune 而言，Mac/模拟器上的原生补丁算作可供研究，而 iPhone 真机上的原生补丁则算作原版 Subsecond 无法提供。

## 3. 稳定 ABI 的 dylib 更容易推理，但面临同样的设备壁垒

[`hot-lib-reloader`](https://github.com/rksm/hot-lib-reloader-rs) 监视一个动态库，用唯一的影子副本来避开加载器的缓存/锁定问题，通过 `libloading` 加载导出的符号，并协调替换。它并不能免去 Cargo/rustc 的编译。它的示例使用 `#[unsafe(no_mangle)]`，但这并不自动意味着稳定的 C ABI；不改名的符号名和 ABI 稳定是两种不同的属性。

它[文档中列出的限制](https://github.com/rksm/hot-lib-reloader-rs/blob/master/README.md#know-the-limitations)涵盖签名/布局不匹配、泛型导出、全局变量，以及 `TypeId` 的变化。README 还描述了一次 tracing callsite 崩溃，说明第三方全局注册表可能持有指向已卸载镜像的引用。

对于 Rune 自己掌控的边界，使用显式的 `extern "C"` 入口，返回一张带版本号的 `#[repr(C)]` 函数表。传递不透明的宿主句柄、定宽标量或明确归属的字节缓冲区。分配与释放要成对地由所属一方负责。不要让 `Vec`、`String`、Rust trait 对象、带隐藏生命周期的引用或 panic 穿过这条边界。安装之前先校验 ABI 版本和 schema 指纹。

宿主拥有的状态可以在每一代库之间存活。库拥有的状态，则需要在退役旧一代之前，向它发起一次序列化/迁移调用。每个已注册的回调/任务，要么持有其所属的 generation，要么在卸载之前被注销并排空。C ABI 本身并不能解决这些生命周期问题。

**权衡：** 如果 Subsecond 的集成被证明与 Dioxus 工具耦合过深，这是一个有用的 Mac 回退方案。它需要更明确的 API 设计，而且仍然无法在普通的 iOS 真机上加载任意下载来的原生代码。不要把它作为 Mac/iPhone 共用的重载基础。

## 4. Makepad 和 Slint 展示了更可移植的视图边界

### Makepad 重新解析脚本，并重新应用到运行中的原生应用

所检查的 Makepad 修订版：`44ecb822b48106fa76bde4dfd309e5a8a7ff1932`。当前的 Splash 文档使用 `script_mod!`；较早的 `live_design!` 描述指的是已归档的旧系统（[当前脚本指南](https://github.com/makepad/makepad/blob/44ecb822b48106fa76bde4dfd309e5a8a7ff1932/docs/agents/splash.md)）。

重载路径接收变更文件的内容，从 Rust 源码中提取脚本块，把它们匹配到已编译的位置，检查块数量和内嵌的 Rust `#(...)` 占位符数量，然后对替换脚本做词法分析/解析。它先暂存一份新的覆盖映射，在整批校验通过之后才发布。参见 [live_reload.rs，第 186–366 行](https://github.com/makepad/makepad/blob/44ecb822b48106fa76bde4dfd309e5a8a7ff1932/platform/src/live_reload.rs#L186-L366)。

随后应用通过 `ScriptApply` 把脚本重新应用到现有的应用上（[app_main.rs](https://github.com/makepad/makepad/blob/44ecb822b48106fa76bde4dfd309e5a8a7ff1932/platform/src/app_main.rs#L326-L350)）。`StudioToApp::LiveChange { file_name, content }` 提供了一个适合传输的入口（[cx_shared.rs](https://github.com/makepad/makepad/blob/44ecb822b48106fa76bde4dfd309e5a8a7ff1932/platform/src/os/cx_shared.rs)）。这是一个把源码当作数据发送、而不是加载新原生库的具体设计。

状态的保留遵循现有对象的 apply 行为；它不是对任意 Rust 字段的通用迁移。原生 Rust 代码和被改动的内嵌 Rust 值仍然需要编译。着色器缓存的失效与样式属性的应用是两件不同的事。源码检查能够确认这些机制，但无法确认当前 iPhone 端到端传输的可靠性，也无法给出延迟分布。

**可借鉴：** 嵌在原生代码旁的实时语言、稳定的绑定位置、预检校验、批量应用，以及原生热路径。在源码移动后需要保留状态的地方，优先使用显式 ID，而不是由行/列推导出的标识。

### Slint 重建组件，并恢复明确保留的值

所检查的 Slint 修订版：`6a6fe8c874809d8c35a656809ccb33582276989d`。live-preview 的实现监视 `.slint` 依赖和资源，在工作线程上用解释器编译，编译失败时保留上一个可用的组件。成功时，它使用现有窗口创建一个新组件（[live_component.rs，第 118–145 行](https://github.com/slint-ui/slint/blob/6a6fe8c874809d8c35a656809ccb33582276989d/internal/live-preview/live_component.rs#L118-L145)）。

它会恢复保存在显式注册映射中的属性和回调（[第 174–199 行](https://github.com/slint-ui/slint/blob/6a6fe8c874809d8c35a656809ccb33582276989d/internal/live-preview/live_component.rs#L174-L199)）。这比保留每一个当前的内部控件值、焦点目标、滚动偏移或正在运行的动画要窄。只在旧实例内部被改动的值，并不会自动全部出现在这些映射里。

**可借鉴：** 工作线程编译、诊断信息、对现有窗口的接管，以及保留上一个可用版本。**Rune 要改进的：** 把持久状态与生成的视图树分开定义，这样状态的存活就不依赖偶然的属性注册。所检查的预览功能并不能证明存在开箱即用的 iPhone 真机实时预览产品；设备宿主和传输需要由 Rune 自己提供。

## 5. Flutter 和 React 能保留状态，是因为它们的运行时知道状态的身份

### Flutter 同时掌控可执行代码和对象元数据

Flutter 的调试热重载把变更后的 Dart 程序内容发送给 VM，更新代码，并重建 widget 树，同时保留兼容的状态。`main()` 和 `initState()` 不会重新运行；静态/全局初始化通常会保留。原生的 Swift/Objective-C/Kotlin/Java 变更需要重启/重新构建。枚举/类的变更，以及泛型类型参数个数的变更，都在已记录的重载限制之列（[官方指南](https://docs.flutter.dev/tools/hot-reload)）。

[Dart VM 重载设计](https://dart.googlesource.com/sdk/+/42ec219908a0ce38b0f16593302f96cad6f38e9b/docs/Hot-reload.md)解释了方法字典的替换、现有字段值的保留，以及内联缓存和优化假设的失效。这之所以可行，是因为 VM 掌握着对象元数据和代码分派。Rust 里不受管理的既有分配并不具备这种能力。

Flutter 在调试模式下同时支持真机和虚拟目标。它的设备 JIT/调试器机制相当庞大，下文有详述。值得复用的是持久状态与可替换行为之间的划分，而不是假定原生 Rust 函数补丁会继承 Dart 的迁移语义。

### React Fast Refresh 使用组件 family 和 hook 签名

[refresh 运行时](https://github.com/facebook/react/blob/main/packages/react-refresh/src/ReactFreshRuntime.js)把新旧组件实现关联到稳定的 family。它比较组件种类和 hook 签名（包括自定义 hook 的依赖），然后把可以更新的 family 与必须重新挂载的 family 区分开。

函数组件的 hook 状态可以在兼容的编辑中保留；类组件的状态不会保留。hook 结构的变化可能强制重置。即使依赖数组没有变化，effect、memoized 值和回调也会刷新，而模块导出的形态会影响 refresh 传播的范围（[React Native 指南](https://reactnative.dev/docs/fast-refresh)）。

**Rune 的启示：** 给每个可重载组件一个稳定的 family ID 和一个状态 schema 签名。区分“重新计算这个视图”和“重新创建这个状态”。用带清理规则的方式重新运行订阅，而不是保留过期的闭包指针。React 所说的“一两秒”并不能作为目标延迟的依据。

## 6. Swift 工具链是有用的先例，模拟器与真机之间有明显的分界

### HotReloadKit 有一个值得照搬的窄范围兼容性规划器

所检查的修订版：`410708f0a204618d7ef3afc923f3e5790bcc80d6`，以及本地的 `README.md` 和 `docs/architecture.md`。

HotReloadKit 用 SwiftSyntax 解析基线和编辑后的 Swift，把允许的函数/计算属性的函数体替换成空函数体，然后比较剩余结构。兼容的编辑会生成带有源文件作用域的私有导入的 `@_dynamicReplacement` 桩。它用 `swiftc -emit-object` 编译这些桩，用 `clang -bundle -bundle_loader` 把它们链接成针对基线可执行文件的 Mach-O bundle，发布一个原子的清单，用 `dlopen` 加载该 bundle，使受影响的观察者失效，并写出一份回执（[架构说明](https://github.com/kitlangton/hot-reload-kit/blob/410708f0a204618d7ef3afc923f3e5790bcc80d6/docs/architecture.md)）。

存储属性、签名和新类型的变更会回退到重新构建。不透明返回类型需要额外的限制；TCA reducer 的编辑被限制在合适的闭包体内。只要现有的标识保持不变，SwiftUI 状态就会保留。通过 `.rebuildsOnHotReload()` 重新创建子树，会重置其本地状态、焦点和滚动，而外部持有的模型则会保留（[README](https://github.com/kitlangton/hot-reload-kit/blob/410708f0a204618d7ef3afc923f3e5790bcc80d6/README.md)）。

该运行时在真机和 release 构建中是有意设计为不起作用的。它基于文件系统的清单依赖于宿主与模拟器共享的文件系统；加上 socket 能解决传输问题，但解决不了设备上的原生加载。已加载的 Swift 镜像会一直驻留；文档中规定的 50 代重启策略限制了累积。它宣称的 100–300 ms 对于一类窄范围的编辑是有前景的，但不是经过测量的设备保证。

### 现代 SwiftUI 预览并不只是第三方的动态替换

Apple 当前的[构建产物布局文档](https://developer.apple.com/documentation/xcode/understanding-build-product-layout-changes)描述了调试可执行文件桩、应用的 `.debug.dylib` 和 `__preview.dylib`。较早的描述则集中在生成的 dynamic-replacement 桩上。HotReloadKit 有意使用自己兼容的构建布局和替换机制；它的 README 里关于预览的关系，不应被当作对当前 Xcode 内部实现的完整描述。

Apple 支持的预览工作流（包括设备上的预览）并不能证明，普通的开发应用可以把新构建的 dylib 收进自己的数据容器并 `dlopen`。把预览当作编辑分类和工具链的先例，而不是可移植的 Rust 设备加载器的证据。没有找到可比的、当前的从编辑到呈现帧的数据集。

### InjectionNext 的实际加载器比它的支持标签更有参考价值

InjectionIII 及其继任者 InjectionNext 会重新构建变更的 Swift/Objective-C 源码，并用注入/运行时机制替换行为。InjectionNext 宣称支持真机。在所检查的修订版 `b39c9f15cf8d8b99978297cb76514a7e0280ec8c` 上，宿主使用选定的 Apple Development 身份给生成的 dylib 签名（[NextCompiler.swift，第 392–411 行](https://github.com/johnno1962/InjectionNext/blob/b39c9f15cf8d8b99978297cb76514a7e0280ec8c/App/InjectionNext/NextCompiler.swift#L392-L411)）；应用接收字节，写入临时文件，然后加载/打补丁（[运行时，第 349–354 行](https://github.com/johnno1962/InjectionNext/blob/b39c9f15cf8d8b99978297cb76514a7e0280ec8c/Sources/InjectionNext/InjectionNext.swift#L349-L354)）。

反面证据具体且新近。[2026 年 7 月的 issue #81](https://github.com/johnno1962/InjectionNext/issues/81#issuecomment-5106386779) 报告，一台运行 iOS 26.4.2 的 iPhone 15 搭配 Xcode 26.3，尽管签名身份匹配、load command 也已修正，仍以 `code signature invalid … (errno=1)` 拒绝了该 dylib。关于 entitlement 的假设没有解决这个问题。在 [2026-10-06，维护者写道](https://github.com/johnno1962/InjectionNext/issues/81#issuecomment-6006741081)：“Been unable to test this on an iOS 26 phone thus far.”

该讨论串还[引用了 Apple DTS 的话](https://github.com/johnno1962/InjectionNext/issues/81#issuecomment-5106411624)，区分了操作系统/嵌入的库与数据容器中下载的库。原始的 [Apple 论坛帖子](https://developer.apple.com/forums/thread/773210)在本次调研期间被安全验证拦住，因此这段引文是二手证据。该讨论串并不能证明每一种原生注入技术在每个 iOS 版本上都不可能。但它确实排除了把“用同一个身份给 dylib 签名”当作成熟解决方案的做法。

## 7. iPhone 真机重载必须把数据加载与原生可执行代码加载分开

Apple 的[运行时进程安全文档](https://support.apple.com/guide/security/runtime-process-security-sec15bfe098e/web)解释了签名的 entitlement 和 execute-never 保护。开发签名身份、开发者模式和 `get-task-allow`，都不等同于允许执行任意下载来的原生页面。`get-task-allow` 允许附加调试器；macOS 上 hardened runtime 的 JIT entitlement 并不是普通应用可以自行添加的通用 iOS entitlement。

过去，附加调试器和 `CS_DEBUGGED` 会放宽相关检查。参见 [XNU 代码签名标志](https://github.com/apple-oss-distributions/xnu/blob/main/osfmk/kern/cs_blobs.h)和[对 iOS 18.4 变化的技术调查](https://gist.github.com/osy/8940e5ae5f24646b808f58d197883ca5)。在更新的 Trusted Execution Monitor 限制下，可执行页可能需要调试器辅助处理，而不是只附加一次就够了。

当前可工作的源码说明了这一区别：

- Dart 的 [virtual_memory_posix.cc](https://github.com/dart-lang/sdk/blob/main/runtime/vm/virtual_memory_posix.cc) 创建可执行映射/别名，并调用 `NOTIFY_DEBUGGER_ABOUT_RX_PAGES` 做调试器辅助的准备。
- Flutter 的 [ios/lldb.dart](https://github.com/flutter/flutter/blob/master/packages/flutter_tools/lib/src/ios/lldb.dart) 安装了一个 Python 回调，通过 LLDB 的 `WriteMemory` 触碰这些页，包括 `IHELPED!` 标记。所检查的实现里还包含一个针对 iOS 27 的手动继续变通方案。
- [UTM 的对应改动](https://github.com/utmapp/UTM/commit/07c79d17c5c9cc3136d50b00867bdeb56ca070d2)提供了另一个具体的调试器辅助 JIT 先例。

因此，“iOS 上不可能 JIT”和“附加 LLDB 之后普通的 dylib 加载就能工作”这两种说法都过于笼统。原生 Rust 实验可以研究调试器辅助的可执行页，但还需要处理 Mach-O/目标文件重定位、符号解析、展开元数据、TLS 处理、架构相关细节和补丁生命周期管理。这是一个新的加载器/运行时项目，而不是给 Subsecond 打开一个 entitlement 开关就行。

| 路线 | Mac | iOS 模拟器 | iPhone 真机 |
|---|---|---|---|
| Token、资源、已解析的视图描述 | 普通数据重载 | 普通数据重载 | 普通数据重载；需要实现设备传输 |
| 原生 Subsecond 补丁 | 项目支持 | 项目支持 | 当前源码明确不支持 |
| HotReloadKit | 受支持的 Debug 路径 | 受支持的 Debug 路径 | 运行时有意不起作用 |
| InjectionNext dylib 传输 | 原生注入路径 | 原生注入路径 | 宣称支持，但近期的签名/加载失败尚未解决 |
| Dart/Flutter 调试热重载 | 受支持的框架工作流 | 受支持的框架工作流 | 受支持的框架工作流，带调试器机制 |
| 嵌入已签名宿主的解释器 | 可行 | 可行 | 替换用的字节码无需原生可执行映射 |
| 自定义的调试器辅助 Rust 加载器 | 基线不需要 | 基线不需要 | 实验性，Rune 尚无实现，也无延迟证明 |

在开发阶段，把普通数据传给已经安装好的原生宿主。release 构建可以把重载传输编译掉，转而随包附带描述文件，或者附带同一种表示经过原生降级后的产物。App Store 分发政策是另一个问题，与开发者安装的解释器能否运行无关；不要把选择解释器描述成自动获得批准、可以分发任意下载来的生产功能。

## 8. 解释执行的 Wasm 可以承载 Rust 逻辑，但不应承载渲染器

解释器把传入的 Wasm 字节当作数据，通过已有的、已签名宿主中的代码来执行它们。要明确地配置为只含解释器的构建：WAMR 也提供 AOT/JIT 模式，而一个原生代码的 AOT 产物，不会仅因为出自 Wasm 工具链就获得解释执行字节码那样的可移植性。

| 运行时 | 机制与适配度 | Rune 的主要问题 |
|---|---|---|
| [wasm3](https://github.com/wasm3/wasm3) | C 解释器，内部执行表示，没有原生 JIT。当前在标量/密集调用场景的基准测试中表现强劲。 | 所选的 Rust Wasm target 是否只产出受支持的特性？要测量加载时间和宿主调用边界。 |
| [WAMR](https://github.com/bytecodealliance/wasm-micro-runtime) 快速解释器 | 可配置的 C 运行时，带有解释器、AOT 和 JIT 选项。只使用解释器。 | 谨慎选择特性；公开的基准测试补丁不能被误认为上游功能。 |
| [wasmi](https://github.com/wasmi-labs/wasmi) | Rust 解释器，带校验、嵌入 API 和 fuel 计量。2.0 版于 2026-09-01 发布，带有累加器 IR 和修订后的分派。 | 对当前的 v2 做基准测试，而不是沿用历史排名。它的 [changelog](https://github.com/wasmi-labs/wasmi/blob/main/CHANGELOG.md) 声称相比 v1 几何平均提升 2.2×；这不是 iPhone 上的对比。 |

目前找到的最有力的真机证据，是一份 [2026-09-22 的解释器对比](https://github.com/rebeckerspecialties/wasm-benchmark/blob/main/docs/runtime-comparison-2026-09-22.md)，附有原始数据，在 iPhone XS Max/A12、iOS 18.7.10 上以 N=10 次运行，主要在 E-core 上执行。在 17 个各运行时都支持的用例中，以每个用例最快的运行时为基准，CPU 时间的几何平均值分别为：wasm3 **1.04**、WAMR **1.38**、Pulley **1.68**。这些是解释器之间的相对得分，不是相对原生的减速倍数，而且没有 wasmi。WAMR 的构建带有补丁。

在该基准测试中，完整的 femtovg Wasm 客体在 wasm3/A12 上，scene 0 只有 **7.0 fps**。Pulley 对约 1 MB 客体做加载期翻译，花了约 **2.7 s**。这些工作负载无法预测小型处理函数的重载时间，但它们直接否定了这样的假设：完整的解释执行 Rust UI 栈可以轻松保持 120 Hz，或在 300 ms 内完成加载。

建议的边界：

- 原生宿主拥有布局、文本整形、光栅化、弹簧动画/手势集成、资源缓存和权威状态。
- 客体在依赖变化时计算小型的事件归约和视图描述。它不运行完整的逐帧渲染器。
- 宿主调用通过紧凑的命令/结果缓冲区批量进行。避免为每个节点的每个属性都跨一次解释器边界。
- 用稳定的数字句柄标识原生状态和资源。客体内存是 generation 本地的，除非有明确带版本的序列化契约来迁移它。
- 用 fuel/时间限制约束失控的处理函数。候选 generation 失败时，上一代继续保持生效。

Rust 到 Wasm 仍然要调用 rustc。一个小型的独立 crate 可能编译得很快，但这里没有得出低于 300 ms 的结果。对于主要的设计循环，经过解析的视图/表达式语言是延迟上更有把握的选择。当值得为 Rust 复用承担编译和嵌入的成本时，Wasm 是可选的逻辑层。把旧客体的线性内存字节，复用到 Rust 分配器/数据布局已变化的新客体上，并不是状态迁移。

## 9. Token、资源和着色器各自应有直接的重载路径

### 复用 knobs 的类型化远程控制模型

检查的本地来源：knobs 库的 `README.md`（尤其是 `createRemoteControls`）和 `docs/migration.md`。远程描述符携带类型化的值，例如 spring、color、point、easing、gradient 和 curve。`onSet` 处理单个更新；`onSetBatch`/`setMany` 批量处理相关的编辑；`null` 重置一个值。传入的 `.sync` 更新不会回显，也不会产生撤销条目。

所要求的调参文件来自一个私有的 iOS 客户端，当前检出里没有。它们是通过 Git 修订版 `67fbf2b6` 检查的：私有 iOS 客户端中的 `scripts/tune-server.ts` 和 `scripts/tune-page/index.ts`。那份历史实现使用 `/phone` 和 `/ui` 两个 WebSocket、能力协商、原子的批量校验，以及较早的 `setValues` 名称。状态广播以 16 ms 合并。该页面的 `echo: 5000` 设置用于抑制过期的回显；它不是五秒的发送延迟。不要假定这些历史路径或协议名称描述的是当前的检出。

对 Rune 而言，把每个类型化描述符连接到一个稳定的宿主属性 ID。在 UI 线程上应用之前，先校验整个编辑事务。在改变目标或参数时，保持弹簧的位置和速度。拖动时流式发送紧凑的增量；把最终选定的值按明确的策略持久化到源码/配置里，以免把实时值误当成已保存的默认值。

### 资源可以通过稳定的资源句柄来替换

拟定的资源管线：内容哈希 → 传输缺失的字节 → 尽可能在渲染线程之外解码/整形/上传 → 在帧边界替换资源的 generation。解码失败时，以及 GPU 工作仍引用旧资源时，保留旧资源。字体变更必须使受影响的文本/布局缓存失效；它比改变颜色代价更高。大纹理上传和字体处理要单独报告延迟，而不是藏在 token 预算里。

### 无需任意 CPU JIT 也能编译着色器

Metal 通过 [`MTLDevice.makeLibrary(source:options:)`](https://developer.apple.com/documentation/metal/mtldevice/makelibrary(source:options:)) 提供运行时着色器库编译。对于可移植的 WGSL 前端，[naga](https://github.com/gfx-rs/wgpu/tree/trunk/naga) 可以校验并翻译成后端着色器代码。这两种 API 都不意味着存在通用的从着色器到像素的延迟。

拟定的管线：解析/校验 → 异步编译着色器和管线 → 校验资源/绑定的兼容性 → 暂存新管线 → 在帧边界切换。在之前的 GPU 提交完成之前，保留旧管线/资源。绑定布局的变更需要兼容的资源重建，或者拒绝该补丁。出现任何错误时，保留上一个可用的管线，并报告源码诊断。缓存过的小着色器可能满足 300 ms；冷启动或复杂的管线编译需要测量，并且不能阻塞普通的视图/token 编辑。

## 10. 状态保留需要明确的契约

状态宿主应当独立于可替换的视图代码，保留应用的实体/signal、导航、带 key 的列表标识、文本选区/组合输入、焦点、滚动锚点、手势归属，以及动画的位置/速度。稳定标识必须足够明确，才能经受插入兄弟节点或移动源码块。仅靠源码行号或 Rust 的 `TypeId` 是不够的。

### 发布之前先对编辑分类

| 编辑 | 拟定的行为 |
|---|---|
| 颜色、间距、文本、弹簧目标/参数 | 更新数值，使受影响的依赖失效，保留状态并保持动效连续。 |
| 视图结构变化，但节点/状态 ID 相同 | 协调节点；保留兼容的状态、焦点和滚动锚点。 |
| 处理函数/函数体变化，但状态和调用 schema 相同 | 在安全边界安装新行为；保留的状态仍是权威。 |
| 新增带声明默认值的可选状态字段 | 运行事务性的 schema 迁移。现有字段保持其值。 |
| 带明确迁移的字段改名 | 按稳定的字段 ID 或声明的映射迁移，而不是靠偶然的位置。 |
| 不兼容的组件状态，或类似 hook 的签名变化 | 只重置该组件/子树，并报告原因。 |
| 原生渲染器/布局 ABI、分配器或平台外壳变更 | 对受支持的状态做快照，重新构建/重新启动，恢复；必要时重放。 |

Schema 必须捕捉语义兼容性，而不只是 `size_of`/对齐。两个大小相同的字段，含义或顺序可能发生变化。稳定宿主之外的状态需要明确的导出/导入契约；没有迁移就意味着重置或重启，而不是尽力而为的指针强转。

### 提交一个 generation，不出现新旧行为混用

拟定的事务：

1. 接收第 N 代，其中带有基线 generation ID、源码哈希、所需的宿主能力、ABI/schema 指纹，以及所有变更的资源。
2. 在暂存区中解析/编译并校验。拒绝缺失的依赖、过期的基线、不兼容的绑定或无效的迁移计划，且不改动当前生效的 generation。
3. 在安全的事件/帧边界，先完成当前的 reducer。排空或取消该 generation 拥有的工作。迁移快照要取自当前状态，而不是更早的后台副本，否则会丢掉期间的用户输入。
4. 应用迁移，并把视图/处理函数/资源的引用作为一次提交安装。今后的事件通过稳定的处理函数 ID 路由。丢弃已退役 generation 的迟到异步结果，除非其宿主拥有的操作明确要在重载后继续存活。
5. 协调受影响的节点，渲染，并在首个呈现帧上确认第 N 代。只有在 CPU 回调和 GPU 提交都不再引用已退役的资源时，才释放它们。

旧的原生镜像可能需要保持加载，因为析构函数/vtable/代码指针仍然可达。如果强制执行宿主句柄和 generation 所有权，解释执行的 generation 更容易回收。即使解析会分配暂存对象，校验也可以是原子的；执行期的 trap 仍需要明确的回滚/重置策略，而不能声称每个脚本都已被证明安全。

### 快照/重放是回退手段，不能替代实时的标识

记录语义输入、外部 I/O 响应、定时器投递、受控时钟和随机种子。从快照重建，并重放事件，以便在原生变更之后恢复出有用的开发状态。重放期间，网络变更和其他外部副作用必须被抑制或替换，并带上稳定的操作 ID 以避免重复发送。

重放需要使用与无头智能体验证相同的确定性调度器/输入模型。它不会自动重建任意的操作系统句柄、进行中的 IME 会话或未公开的平台状态。要在检查器里展示哪些状态被保留、迁移、重置或重建。

## 11. 借鉴与规避

### 借鉴

- Subsecond 的基线符号复用和跳转表入口，用于桌面原生编辑。
- HotReloadKit 保守的兼容性规划器、原子发布和运行时回执，并把回执延伸到真正的呈现。
- Makepad 把源码当作数据的更新路径，以及对整批脚本的预检。
- Slint 的工作线程编译、诊断信息和保留上一个可用版本。
- React 稳定的组件 family 和兼容性签名。
- Flutter 的持久状态/可替换行为模型，并为只能重启的编辑类别给出明确划分。
- Knobs 的类型化描述符、批量校验、远程同步和回显抑制。

### 规避

- 把模拟器支持称为“iOS 设备热重载”。
- 凭编译器计时器、动画 GIF 或没有限定条件的 README 数字，就声称 <300 ms。
- 在 iPhone 的主要工作流中，依赖往数据容器里加载任意 dylib。
- 在类型布局变化时，给任意 Rust 分配或 async future 打补丁。
- 把可重载 crate 的 TLS/全局变量当作持久状态的宿主。
- 在回调、tracing 注册表、vtable 或析构函数仍引用库的时候卸载库。
- 仅仅为了让一切都可重载，就把文本/布局/渲染或弹簧积分放进解释器。
- 每次编辑都重建整个视图状态，或通过重放外部副作用来重建它。
- 只应用多文件保存中的一半，或在变更的 generation 可见之前就报告成功。

## 12. 推荐的 Rune 分层与延迟预算

使用一个原生运行时，配一个持久的状态存储和一种带 key 的视图表示。通过同一条开发连接暴露四类重载：

1. **Live values：** 类型化的 token、动画参数和资源引用。这应当是所有平台上最快的路径。
2. **Live views：** 一棵声明式树，加上无需调用 Rust 即可解析的有界表达式/处理函数。ID、schema、诊断信息和依赖跟踪与原生运行时共用。同一种表示可以被打包，或降级后用于生产。
3. **可替换的逻辑：** 需要复用 Rust 时，使用小型的解释执行 Wasm 模块；Subsecond 作为 Mac/模拟器上的原生加速路径。在可行的地方，两者共用同一份宿主状态和处理函数 ID 的契约。
4. **原生重新构建：** 渲染器/平台/核心的变更，带着快照恢复和确定性重放支持重新构建。

不要把复杂的语言作为第一个 spike 的前提。从一棵最小的类型化树和一套微型的处理函数/表达式词汇表开始，它要能改变真实的行为。让设备上的结果决定是扩展这门语言，还是加入 Wasm。

### 拟定的热路径预算，不是测量值

下面所有数字的单位都是毫秒。前提：应用已在前台运行；连接已建立；负载很小（token 或视图/处理函数增量最多约 32 KiB）；没有大型资源上传；缓存是热的；没有新的原生构建。这些是待验证的分配额，不是从其他框架推断出的百分位数。

| 阶段 | Token，Mac / iPhone | 视图数据 + 小型解释执行表达式，Mac / iPhone |
|---|---:|---:|
| 检测/等待保存稳定，或收集输入 | 10 / 10 | 20 / 20 |
| 解析、校验、打包 | 2 / 2 | 25 / 25 |
| 已建立的传输 | 2 / 15 | 2 / 20 |
| 接收端解码/校验/暂存 | 2 / 5 | 15 / 30 |
| 等待安全边界并提交 | 10 / 10 | 10 / 10 |
| 协调/布局/渲染/呈现 | 17 / 25 | 25 / 35 |
| 调度/抖动余量 | 15 / 25 | 40 / 60 |
| **分配总计** | **58 / 92** | **137 / 200** |

渲染阶段可以跨越多个显示间隔；这些数字并不授权在 UI 线程上出现一次 25–35 ms 的停顿。后台暂存和增量工作必须保持正常的 8.33 ms 帧预算。视图更新在 300 ms 目标之下有 100 ms 的余量，可能被真实的树、传输波动或缓存未命中消耗掉。

对于小型的 Rust 到 Wasm 的编辑，另有一份**有抱负的 iPhone 分配额**：20 ms 检测 + 100 ms 编译/打包 + 20 ms 传输 + 40 ms 加载/校验 + 10 ms 提交 + 35 ms 渲染/呈现 + 50 ms 余量 = **275 ms**。其中 100 ms 的 Rust 编译和 40 ms 的模块加载分配额都未经证实，可能做不到。如果做不到，就保留快速的解释执行视图路径，而不是把它的目标挪到迁就 Rust 编译时间。

对于 Mac 上的 Subsecond，总量写成 **rustc + 补丁链接 + 大约 50–100 ms 的交付/应用/呈现开销**，这份开销同样是拟定的容许值。300 ms 的总量只会给编译/链接留下约 200–250 ms。所查阅的证据并不能证明这个容许值适用于真实的 Rune crate。把原生补丁当作一个便利层，按每次编辑测量结果，而不是延迟承诺的基础。

### 设备传输必须单独测量

使用长连接的双向通道，带有 generation ID、哈希、能力协商，以及最后应用/最后呈现的确认。分别测试本地网络和有意配置的 USB 转发路径。插着线的手机仍可能通过 Wi-Fi 发送流量；要记录实际使用的路径。USB 配对/转发的设置和冷连接时间，与热路径的编辑延迟是分开的。使用远程构建工作线程到 Mac 的产物传输时，必须算作额外的一个阶段。

使用宿主的单调时钟，度量从保存到收到呈现确认的时间。它包含了确认返回的传输时间，是一个保守的可观测上界。设备时间戳可以划分从接收到呈现的时间，而无需假定跨机器的时钟一致。如需更精确的单向归因，要明确估算时钟偏移及其不确定度。已提交的命令缓冲区不等于已呈现的 drawable；在可用的地方使用呈现时序，并给任何代理指标加上标注。

### 被否决的基础方案

| 备选方案 | 为什么不作为主架构 |
|---|---|
| 到处用 Subsecond | 当前排除 iPhone 真机、Rust 编译时间的波动，以及没有任意状态的自动迁移。 |
| 到处用同一个稳定 ABI 的原生 dylib | 边界更清晰，但有同样的设备可执行代码加载问题。 |
| 构建/签名/下载 dylib 到 iPhone 容器中 | 近期有具体的失败；没有建立起可靠的、受支持的做法。 |
| 先做自定义的、调试器辅助的原生 Rust JIT | 在证明基本设计循环之前，加载器/运行时成本高，且与操作系统版本耦合。留作后续实验。 |
| 整个 UI 栈放进解释执行的 Wasm | 与 120 Hz 的优先级冲突；当前完整渲染器的基准测试和加载时间证据都很差。 |
| 每次间距/文本编辑都走 Rust 到 Wasm | 对本可直接解析的编辑，保留了编译器的延迟。 |
| 每次编辑都重启并重放 | 丢掉即时的交互连续性，并使外部副作用的重建成为常见路径的一部分。 |
| 仅为热重载而采用 Flutter 或 WebView | 放弃了所要求的对 Rune 原生渲染/布局/状态栈的掌控。应复用其状态模型。 |

## 13. 先验证 iPhone 真机路径

第一个 spike 应当在 iPhone 真机上运行一个开发签名的原生宿主，**不附加调试器**启动，并在 Mac 上使用同一种最小的视图表示。在远程编辑修改一个 token、一棵带 key 的子树和一个小型事件处理函数的同时，保持原生状态、渲染和动画持续运行。一个计数器，其每次递增从一变成二，证明的是行为的变化，而不只是远程样式的变化。

该 spike 应按顺序回答下列问题：

1. token、树和处理函数的变更能否以数据的形式传到手机上，并在 300 ms 内出现，且度量一直到呈现？记录硬件、操作系统/工具链、负载大小、传输路径、热/冷状态和管线的每个阶段。每一类至少收集 30 次热编辑，报告中位数、p95、最大值和失败次数；这是拟议的 spike 工作，不是本报告已经做过的工作。
2. 同样的状态能否保留？包括非零的计数器、文本输入/选区、滚动过的带 key 列表、导航，以及一个正在运行的弹簧。检查在参数或子树的编辑期间，位置/速度是否持续。
3. 畸形输入是否仍让上一个可用的 generation 保持可见？不兼容的状态 schema 变更是否只重置其预期的子树？两次快速的编辑，能否在不混用资源的前提下，取代较旧的已暂存 generation？
4. 解释器是否一直在帧关键路径之外？对照现有的原生帧预算，测量处理函数的执行和重载提交的工作。只有在更简单的路径建立起传输和状态行为之后，才加入 Wasm。
5. 另外，在一个划分真实的 workspace 中，Mac 上小型 Subsecond 编辑有多快？包括仅函数体、变更的 workspace 依赖、闭包捕获、新增状态字段和被打补丁 crate 的 TLS 等情形。要记录拒绝/重置的行为，而不只是成功的重载。

之后才考虑单独做一个现代 iPhone 上的原生加载器实验，借助调试器辅助。它的验收标准是在实际的设备/操作系统/工具链组合上可重复地成功，包括重新连接和多个 generation，而不是一次成功的 `dlopen`。

## 开放问题

- 对第一批使用者而言，应用行为中有多少必须是实时的？这决定了在引入 Wasm 之前，小型表达式语言是否足够。
- 共用的类型化视图表示，能否降级为原生的生产代码，而不出现开发/release 语义漂移？哪些构造必须被拒绝，或在两种模式下都被解释执行？
- 哪些状态 schema 可以机械地生成，哪些需要明确的迁移？智能体应如何获得精确的重置/重启诊断信息？
- 在 Kit 已连接的 iPhone 上，USB 转发与本地 Wi-Fi 相比，实际的传输和呈现 p95 延迟是多少？
- 把编译、实例化、宿主调用和内存回收都算进去，当前哪个解释器在 Rune 规模的模块上胜出？要包含 wasmi v2，它在所引用的设备对比中缺席。
- 所选的渲染器是否在每个 target 上都提供可靠的呈现帧时间戳，还是某些 target 必须报告带有明确标注的提交/完成代理指标？
- 在 Subsecond/Swift 式的原生 generation 之间，常驻内存会累积多少？何时应当做快照/重启？
- 着色器/布局的变更能否在界面运动期间保持而不出现可见的不连续？哪些绑定或几何变更需要明确的过渡/重置？
