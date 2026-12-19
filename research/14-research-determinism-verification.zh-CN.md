# 14. 确定性、验证与测试：适用于 Rune 的前沿思路

> 本文为 [14-research-determinism-verification.md](14-research-determinism-verification.md) 的中文翻译，内容以英文原文为准。

范围：原则 7（快速路径 + 参考路径、精确计数器、即时检查）与 §6b（各处像素一致、bug 报告即回放、每个像素都能追溯到代码）。撰写于 2026-10-21。

**来源说明。** 撰写时网络搜索不可用。标为 **[read]** 的条目是我在本次会话中对照源码或文档核实过的（vello 检出、WGSL 规范、gungraun/FLIP/Kani/shuttle 的 README）。标为 **[recalled]** 的条目来自对论文和工具的记忆，任何人依赖其中的数字之前都需要核对链接。

## 摘要

- 正确的架构已在上游得到验证：**Vello 带有一个 `cpu_gpu_differential` cargo-fuzz 目标**，它生成有界的结构化场景（形状、描边、渐变、裁剪、图层），分别用 `vello_cpu` 和 `vello_gpu` 渲染，并按通道容差（默认 2，最多 4 个离群像素）比较 RGBA8 [read: `vello/fuzz/README.md`]。Rune 的「参考渲染器 vs 快速渲染器」就是这一套，只是用 Rune 自己的场景模型。
- **WGSL/wgpu 无法提供跨 GPU 的逐位一致**：规范允许实现重新结合运算顺序、融合（FMA）以及使用较低精度 [read: WGSL §15.7.4–5]。所以「各处像素一致」必须是一条*CPU 参考*通道（整数/定点，精确），GPU 通道则是容差通道。不要追求 GPU 逐位一致，要追求*有已证明预算的有界误差*。
- **u8/定点 CPU 管线是确定性的锚点。** `vello_cpu` 有 `u8_pipeline`（整数运算）和可选的 `f32_pipeline`，还有 `libm` feature，让浮点函数不依赖平台 libc [read: `vello_cpu/src/lib.rs`]。整数运算 + `libm` + 禁止 FMA 收缩，在 x86 和 arm64 上得到相同的字节。
- **按指令数设置性能门禁**（gungraun / iai-callgrind、CodSpeed）在虚拟化 CI 中精确且无噪声 [read: gungraun README]，但 Valgrind 无法在 macOS arm64 上运行；这类门禁放在 Linux（一台 Linux 运行器）上跑，Apple 计数器（`kpc`/Instruments）只用于在专用硬件上确认。
- **应用层的录制/回放胜过 `rr`。** Rune 自己掌控时钟、输入和随机性，所以确定性的事件日志回放（KB 级）能在 rr 不可用的 macOS/iOS 上提供 rr/Pernosco 的大部分价值 [read: rr README 只列出 Linux；不支持 Apple Silicon]。
- **并发**：渲染线程/主线程的交接足够小，可以用 **shuttle**（随机化、可重放的调度）和 **loom**（穷举、仅限微型模型）测试 [read: shuttle README]。便宜，价值高。
- **验证**：Kani（逐位精确的模型检查，对快速路径内核中的 `unsafe` 和溢出尤其有效）是实用的形式化工具；Verus 只用于 1–2 个核心不变量。智能体擅长编写 Kani 测试框架和规约，而这曾是人类的瓶颈。

## 发现

### 1. 快速路径与参考路径的差分模糊测试（立即采用）
- 来源：Vello 的 [`fuzz/` 目标](https://github.com/linebender/vello/tree/main/fuzz) [read]；cargo-fuzz + `arbitrary` 生成结构化输入；Vello 还保留 `fuzz_regression.rs`，让每个崩溃都变成快照测试（容差随用例一起记录）[read]。
- 收益：自动发现后端分歧；README 指出已知有差异的功能（图像质量 Medium/High）被排除在外，以免淹没新发现。这是工作流上的经验：**用棘轮的方式逐个功能扩展生成器**。
- Rune：一个 `Scene` 生成器（`arbitrary`）供给*所有*子系统：布局（快速 SoA 类 Taffy 实现 vs 朴素递归参考实现）、弹簧动画（解析闭式解 vs dt 为 1e-6 的细步长 RK4 积分）、文本（缓存的整形 vs 全新整形）、渲染器（GPU vs CPU 参考）。容差建模为（最大通道差，最大离群数），与 Vello 完全一致。每个模糊测试崩溃都会自动最小化（`tmin`），并作为命名的回归场景提交。
- 成本：低；需要维护生成器。风险：容差蔓延。缓解：容差按基元记录；CPU 快速路径 vs CPU 参考是**零容差**。
- 结论：**立即采用。** Spike S：在首个渲染器里程碑中照搬 Vello 的测试框架形态。

### 2. 基于整数/定点 CPU 渲染的零容差精确通道（立即采用，限定范围）
- 来源：`vello_cpu` 的 u8 管线 + `libm` feature [read]；`tiny-skia`（Skia 子集，带标量回退的 SIMD）[read README]；Skia 自己的 GM 测试以 CPU「raster」后端作为 GPU 后端的基线（Skia Gold 在操作系统/架构/后端维度上比较，每次提交超过 50 万张图像）[read: [文档](https://docs.skia.org/docs/dev/testing/skiagold/)]。
- 收益：任何机器上字节都相同，所以 golden 是哈希，而不是带模糊容差的图像。
- Rune：规范的 golden 来自 CPU 参考渲染器。精确性的规则：禁止 FMA 收缩（`-C llvm-args=-fp-contract=off`，或通过 clippy 的 `disallowed_methods` 禁用 `mul_add`）、禁止顺序依赖平台的浮点 `sum()`、超越函数用 `libm`、固定迭代顺序、渲染路径中不迭代 HashMap、固定字体字节。增加一个 CI 任务，在 x86-64 Linux 和 arm64 macOS 上运行*同一份*二进制测试并比较哈希；不一致是硬性失败，并指出第一个不同的场景。
- 成本：CPU 路径必须实现每一种基元（UberQuad、字形精灵、渐变、模糊）。这已在计划之内（§4.3 差分渲染器）。风险：参考渲染器偏离「GPU 应该做的事」；第 1 项的差分模糊测试就是那根缰绳。
- 结论：**立即采用**；这就是计划中的「规范通道」。

### 3. GPU 浮点分歧：约束它，而不是禁止它（立即采用为策略）
- 来源：WGSL 规范 §15.7.4/5：实现可以重新结合、融合，精度可以高于或低于参考公式 [read]；NVIDIA FLIP 的精度说明列出 FMA、sqrt 精度和循环顺序，作为同一指标的五种实现永远无法逐位一致的原因 [read: [precision.md](https://github.com/NVlabs/flip/blob/main/misc/precision.md)]。
- Rune：用**保守的数值风格**编写着色器：输入为预乘 u8 / unorm、定点覆盖率（尽可能由整数边函数得到解析抗锯齿，例如在 CPU 上对齐到 8.8 子像素位置）、上传前在 CPU 上把位置量化到 1/64 px（已在 §6b 中）、让 GPU 只做 CPU 已决定好的值的混合/采样。在 GPU 之前用整数做出的决定越多，跨厂商的差异面就越小。然后度量残差：通过 wgpu 在 M 系列、一台 NVIDIA 机器和软件 Vulkan（lavapipe）上渲染场景语料库，记录每种基元的最大通道误差，把这张表作为容差预算。
- Apple 上的 Metal 属于单一厂商家族，所以对 macOS/iOS，在固定设备上取得精确的 GPU 哈希是可能的；视为额外通道，而不是契约。
- 结论：**立即采用**（策略 + 一次性的度量 spike，1 天）。

### 4. 感知差异：FLIP 加上「是否重要」的门禁（spike）
- 来源：[NVIDIA FLIP](https://github.com/NVlabs/flip)（LDR/HDR-FLIP，v1.7，收录于 Ray Tracing Gems II；民间已有 Rust 移植版 [recalled]）；Skia Gold 的分流模型（正/负摘要，基线存放在 git 之外）[read]。
- 收益：按人眼敏感度加权的误差图；每张图像一个汇总分数。
- Rune：仅用于*容差通道*（GPU vs CPU 参考、跨厂商），当 `max(FLIP) > t` **或**离群像素数超限（取更严格者）时失败；精确通道仍要求哈希相等。把 FLIP 热力图与 expected/actual/diff 一并输出，让智能体（或 Kit）看到差异在哪里。不要把 SSIM 当门禁（它对平滑渐变的色带不敏感，而 Rune 在意这一点：抖动）。
- Gold 风格：把基线以内容哈希的形式存放在 git 之外（或放在 `goldens/` 的哈希清单 + blob 存储中），按「blame」提交分流。对单人仓库现在是过度设计；等多平台基线增多后才有用。
- 结论：在容差通道上对 FLIP 做 **spike**；类 Gold 服务**以后再说**。

### 5. 布局与渲染的蜕变测试（立即采用；便宜，能发现真实 bug）
- 来源：应用于 GUI/渲染器的蜕变测试文献（例如 GraphicsFuzz/glsl-reduce 中用保持语义的变换测试图形着色器编译器，Donaldson 等 [recalled]；浏览器布局的差分/蜕变研究，如「Hidden costs of browser layout」一类的研究 [recalled]）。视为一种技术，而不是某条具体引用。
- Rune 无需任何判定基准（oracle）就能断言的关系：
  1. **平移不变性**：把子树按整数 px 平移 → 输出相同，只是被平移（在 CPU 通道上精确）。
  2. **包裹不变性**：把节点包进零样式容器或空操作的 opacity(1) 图层，像素不变（能抓到图层/裁剪 bug；应当逐位相等）。
  3. 互不重叠的兄弟节点**顺序无关**。
  4. **缩放单调性**：加宽容器不会增加文本行数；文本缩放增大时高度不会缩小（能抓到布局/整形缓存 bug）。
  5. **缩放等变性**：对矢量内容，2 倍缩放因子渲染后降采样，与 1 倍渲染的差异在容差之内。
  6. **保留式 vs 即时**：全新构建树与从先前状态修改得到相同输出（能抓到过期缓存 bug：保留式 UI 的经典 bug 类别）。这是价值最高的关系。
  7. **弹簧的时间拆分不变性**：步进 1×16.6 ms == 2×8.3 ms == 1×（seek 16.6 ms），误差在 1e-9 内（解析弹簧使其*在舍入误差范围内精确*；少有框架能宣称的性质）。
  8. **打断组合**：在 t 时刻重定向，然后求值：位置和速度在 t 处连续。
- 成本：很小；每条在场景生成器之上约 30 行。结论：**立即采用。**

### 6. 带有状态化收缩的属性测试与基于模型的 UI 测试（立即采用）
- 来源：proptest 状态机测试 / `proptest-state-machine` 以及 quickcheck 风格的模型测试；Hypothesis 的有状态测试 [recalled]；以 Elm/Redux 的 reducer 作为模型 [recalled]。
- Rune：模型 = 一个简单的 `Vec<Item>` / 表单状态；被测系统 = 真实的树 + 协调器 + 带键 diff + 进入/退出。生成的操作 = 插入/删除/移动/重排、带时间戳的输入事件、调整大小、推进时间。属性：移动时标识保持不变（同一节点 id → 同一弹簧状态）、没有节点在不透明度 > 0 时被卸载、无障碍树等于视图树、滚动偏移被限制在范围内、无 panic。收缩得到的是一份*最小事件脚本*，它本身就是回放文件（第 8 项）。智能体很喜欢这个：失败用例只是 6 行 JSON。
- 结论：**立即采用。** 与第 1 项共用同一个生成器。

### 7. GUI 模糊测试与智能体式探索（以后 / spike）
- 来源：Android GUI 测试研究（Monkey、Sapienz、Stoat、APE）[recalled]；2023–2025 年由 LLM 驱动的 GUI 探索论文（例如 GPTDroid 风格、VisionDroid 风格）[recalled；数字未经验证]；Skia 的模糊测试文档 [链接在 Skia 文档侧边栏，未读]。
- Rune 的优势：不需要基于像素/OCR 的探索。检查器暴露语义树（角色、矩形、操作），所以**基于无障碍树的覆盖率引导事件模糊测试**很直接：在可操作节点中选择，注入脚本化输入，覆盖率 = 不同的（节点角色，状态哈希）对加上代码覆盖率（`-C instrument-coverage`）。用假时钟运行模糊器，无头模式下每秒可达数千次交互。
- 判定基准：无 panic、无布局或动效 linter 发现、计数器模型中没有超出预算的卡顿、树不变量。内部的动效 linter 作为*模糊测试判定基准*是真正的差异化优势（能发现随机打断序列下的突跳）。
- 结论：场景/检查器就绪后做 **spike**；LLM 引导的变体**以后再说**。

### 8. 录制/回放：应用层事件日志，rr 仅作 Linux 上的退路（立即采用）
- 来源：[rr](https://github.com/rr-debugger/rr)（Linux；README 列出内核 ≥4.7，以及部分 AArch64）[read]，[Pernosco](https://pernos.co)（基于 rr 轨迹的全知调试）[recalled]，Replay.io（带应用层插桩的浏览器/Node 录制回放）[recalled]，Elm/Redux 时间旅行 [recalled]。
- 为什么不用 rr：它在 Linux 上记录系统调用和硬件事件；在 macOS 上够不到 Metal/CoreAnimation/AppKit。
- Rune：输入 + 时钟 + RNG + 窗口度量 + 字体/资源清单 + 环境哈希，是*仅有的*非确定性输入（原则：固定时钟、带种子的随机性）。把它们记录为紧凑的二进制/JSONL 流；通过无头 CPU 渲染器回放，得到相同的像素（§6b 的「bug 报告即回放」保证）。另外增加：
  - **周期性关键帧**：每 N 帧做一次状态快照（arena 转储），使回放能以 O(N 帧) 的代价 *seek*，并通过从上一个关键帧重放来支持反向单步（廉价的时间旅行调试，Elm 的技巧）。
  - 日志中每帧一个**状态哈希**；回放时第一个不匹配的帧哈希能立刻定位非确定性（确定性游戏引擎和锁步网络代码就是这样发现失步的 [recalled]）。
  - 一个 `--chaos` 模式，扰动调度（shuttle，第 10 项）并断言帧哈希不变。
- 仅在 Linux CI 上，对失败的回放用 `rr record` 运行，若崩溃发生在原生代码中，则把轨迹附给 Pernosco。
- 结论：**立即采用**（日志 + 状态哈希 + 关键帧）；rr/Pernosco 在 macOS 上**跳过**，Linux 崩溃**以后再说**。

### 9. CI 中的精确性能计数器（立即采用，按平台拆分）
- 来源：[gungraun](https://github.com/gungraun/gungraun)（iai-callgrind 的继任者；指令数、估算周期、DHAT、单次运行，可在有噪声的虚拟化 CI 中使用；crates.io 上为 v0.20）[read]；[iai](https://github.com/bheisler/iai)，cachegrind 的原始版本 [read]；CodSpeed（基于 Valgrind 的 CPU 模拟仪器，外加专用宏运行器上的挂钟时间）和 Bencher（跟踪包括 iai 指令数在内的指标，带统计阈值）[recalled；文档页面抓取时 404，需核实]。
- Rune：在 Linux 上用 gungraun 对*纯*函数做基准测试（固定场景的布局、N 个弹簧的弹簧步进、字形运行编码、CPU 光栅化一个图块）：指令数、L1/LL 未命中，以及 **DHAT 堆分配**（这是「每帧零分配」的门禁，比计数分配器更强，因为它还报告字节数和位置）。门禁：指令数回归 >0.5% 则 PR 失败；失败报告包含按函数的 callgrind diff，让智能体能直接修复。挂钟时间只在专用硬件上用于确认，因为在 Apple 芯片上指令数 ≠ 时间。
- 注意：Valgrind 不支持 macOS arm64，x86-64 Linux 上的指令数也无法预测 Apple 的缓存/NEON 行为。用于回归检测和算法成本，而不是绝对的 8.33 ms 声明。对后者：用与平台无关的计数单位（实例、字形、节点）为预算建模（已在计划中）。
- 结论：**立即采用**（gungraun；只有在想要托管的趋势 UI 时，再考虑 CodSpeed/Bencher）。

### 10. 渲染线程交接的确定性并发测试（立即采用）
- 来源：[shuttle](https://github.com/awslabs/shuttle)（随机化调度器，含具有概率保证的 PCT；失败的调度可重放；提供 tokio/rand 的封装）[read]；[loom](https://github.com/tokio-rs/loom)（穷举的 C11 内存模型探索；仅限小模型）[recalled]；Antithesis 风格的全系统确定性模拟 [recalled，商业产品，跳过]。
- Rune：主线程↔渲染线程的协议（三缓冲的目标/命令队列、弹簧轨道更新、输入时间戳交接、在途帧计数）应当是一个小的、隔离的模块，其同步原语经由 `rune_sync` 门面（生产环境用 `std::sync`，在 `cfg` 下用 `shuttle::sync`/`loom::sync`）。测试：随机调度 × 数千次；不变量是「呈现的帧序列只是（输入日志，时钟）的函数」，即并发下的 §6b 回放保证。失败的调度就是一个能精确复现的种子。
- 成本：门面的纪律（智能体处理得很好）。风险：loom 状态爆炸；模型保持在 2–3 个线程。
- 结论：交接部分**立即采用**；应用的其余部分按设计是单线程的。

### 11. 实用的形式化方法：先 Kani，始终 Miri，选择性使用 Verus（spike）
- 来源：[Kani](https://github.com/model-checking/kani)（逐位精确的模型检查器，检测 `unsafe` 中的 UB，函数契约，Linux/macOS）[read]；AWS/Rust Foundation 的 [标准库验证工作](https://github.com/model-checking/verify-rust-std)，使用 Kani、与 Verus 相邻的工具、VeriFast、Flux 等 [read]；[Verus](https://github.com/verus-lang/verus)（经 SMT 检查的 Rust 子集；Atmosphere 及其他大型证明）[read README；案例研究凭记忆]；Miri，用于 `unsafe` 中与 SIMD 相邻代码的别名/UB 检查 [recalled]。
- Rune 的契合点：小型 `unsafe` 内核（SoA arena 索引运算、SIMD 图块混合、arena 空闲链表、定点舍入）正是 Kani 能在几秒内证明「对所有输入无溢出/越界」的地方，也是智能体能同时写出测试框架和 `#[kani::proof]` 的地方。值得证明的例子：`blend_u8(a,b)` 对全部 2^16 个输入都等于参考的 `(a*b+127)/255` 类公式（穷举，也可以直接做成暴力测试：**8/16 位域优先暴力测试**）；arena 代数计数器永不别名；26.6 定点对齐是幂等的。
- Verus：只有当某个核心不变量难以靠测试覆盖时才用（例如带键 diff 的协调保持标识）。很重；标为**以后再说**。
- Miri：在非 GPU 的 crate 上，用 Miri nightly 运行整套单元测试；任何未经 Miri 通过就合入的 `unsafe` 都会被拒绝。结论：Miri **立即采用**，Kani **spike**（1 个内核），Verus **以后再说**。

### 12. 像素溯源 / 追溯到源码（立即采用，一半已在计划中）
- 来源：通用思路：Chrome DevTools 的绘制闪烁/「layer reasons」、Flutter DevTools 对控件的「创建位置」（`debugCreator`/inspector 的 `creationLocation`）[recalled]、React 的 `__source`。
- Rune：构造时给每个节点标上 `file:line`（`#[track_caller]` 免费）；渲染器*仅在调试/CI 快照模式下*输出一个紧凑的 **ID 缓冲区**（每像素/每图块一个 u32 节点 id），作为 CPU 参考渲染器上的第二个附件（在快速路径上零成本）。有了它，`mk inspect --at x,y` 会返回最上层节点、该像素上所有贡献者的完整栈（混合顺序）、它们的 `file:line` 以及弹簧 token。差异报告于是可以*按节点归因*：「37 px 不同，全部属于节点 #412 `pill.rs:88`，其阴影半径从 12.0 → 12.5」。这把截图 diff 变成了智能体无需看图就能据以行动的语义 diff。
- 扩展：**先做语义 diff**：在像素之前先 diff（树、布局矩形、样式哈希、弹簧状态）；报告「布局未变，只有阴影颜色变了」，把纯视觉变化与布局变化分开。
- 成本：在 CPU 渲染器上不大；对生产环境无风险。结论：**立即采用**（CPU ID 缓冲区 + 语义 diff）。

### 13. 带自动解释的帧哈希 golden（立即采用）
- Rune：golden = CPU 帧的 BLAKE3，仅在失败时才保存 PNG（产物为 expected/actual/diff/FLIP/ID 归因）。`mk snap --bless` 重写哈希；认可操作会打印哪些场景变了以及它们的语义 diff，让审阅 PR 的智能体能看到意图。逐场景的序列 golden（t = 0、0.1、… s 处的哈希）以确定性的方式覆盖动效，因为时钟是固定的；这*就是*无需视频的动效回归测试。
- 结论：**立即采用。**

## 借鉴
- Vello 的 `cpu_gpu_differential` 模糊测试目标、容差模型和回归快照循环。
- `vello_cpu` 的 u8/f32 双管线思路（快速整数 vs 精确浮点）以及用于可移植浮点的 `libm` feature。
- gungraun 的单次指令/DHAT 门禁；失败报告中按函数的 callgrind diff。
- 把 shuttle 种子当作可重放的调度；Elm 风格的关键帧时间旅行；锁步游戏的状态哈希失步检测。
- Skia Gold 按哈希存放基线、按 blame 分流的做法（以后）。
- 用于容差通道的 FLIP，连同它明确的精度注意事项。

## 避免
- 承诺跨厂商的 GPU 逐位一致（WGSL 禁止依赖它）。
- 把 SSIM/PSNR 作为唯一门禁。在共享 CI 上用挂钟时间做基准测试。在 macOS 上用全系统的 rr/Pernosco。
- 在整个代码库上使用 Verus；在小内核之外，证明的投入超过收益。
- 容差宽松到掩盖回归的模糊测试；精确通道保持精确，记录每一项容差。

## 对 Rune 的建议
1. 把 CPU 参考渲染器构建为整数/`libm`、零 FMA、哈希 golden 的规范通道；GPU 通道使用度量得到的、按基元划分的容差预算（第 2、3 项）。
2. 由一个结构化的 `Scene` 生成器驱动差分模糊测试、蜕变关系和有状态模型测试（1、5、6）。失败自动最小化为回放脚本。
3. 带状态哈希和关键帧的应用层回放（8）；Linux 上的 gungraun 门禁（9）；用 shuttle 测试交接（10）；每个 PR 上跑 Miri（11）。
4. 用 CPU ID 缓冲区和语义 diff 做归因（12）。FLIP 和 Kani 作为 spike。

否决：把 rr/Pernosco 作为主要回放方案（平台限制）、把 CodSpeed/Bencher 作为必需基础设施（有则更好）、大范围使用 Verus、以 GPU 精确哈希作为契约、把 Gold 做成服务（为时过早）。

## 开放问题
- arm64 macOS 与 x86 Linux 在自动向量化代码下能否给出相同的 CPU 通道字节？需要一次真正的双机哈希测试（CPU 通道可能需要显式标量或固定宽度的 `fearless_simd` 风格内核才能保证精确）。
- Apple GPU 在同一设备、同一驱动下的多次运行之间是否足够确定，可作为额外通道使用精确哈希？可能是，但未度量。
- 文本整形（Parley/HarfRust）的输出在固定字体的情况下，能否跨版本、跨平台保持逐位稳定？固定版本并增加整形哈希通道。
- Linux x86-64 与 Apple arm64 上的指令数：对 Rune 的内核相关性如何？用 `kpc` 计数器在一台 Mac 上校准一次。
- CodSpeed/Bencher/Replay.io/GUI 模糊测试论文的确切数字，需要在搜索恢复后核实。
