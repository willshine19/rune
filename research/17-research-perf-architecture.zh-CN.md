# 17. 性能架构：Rune 可用的前沿技巧

> 本文为 [17-research-perf-architecture.md](17-research-perf-architecture.md) 的中文翻译，内容以英文原文为准。

范围：UI 引擎的性能架构、增量计算、脏标记追踪、渲染线程交接、GPU 上传、Rust 编译速度、热补丁、PGO/BOLT。写于 2026-10-21，服务于第 7 条原则（由智能体维护代码，所以快速路径加参考路径、再配合差分测试，才能让「丑但快」的写法保持安全）。

**出处说明。** 标记为 **[fetched]** 的是我在本次会话中读过的页面。标记为 **[memory]** 的来自我自己的知识，给出了链接但没有重新读过；采信其中数字前请先核实。估算值都会标明。

## 摘要

- Rune 最大的结构性收益已经在计划里：动画放在渲染线程上，用解析式弹簧。最巧妙的延伸是**在 GPU 上求值弹簧**：从轨道表读取，绘制实例引用属性树节点 id，这样动画帧的 CPU 开销约等于一次 uniform 写入（点子 1）。
- Slate 的失效测量给出了成本模型：一个 10k 控件的 UI「什么都不做」也要付全价，每帧 34.29 ms；加上缓存后是 0.35 ms [fetched]。Rune 的「静止时零工作」需要按节点划分的脏类别，而不只是一个全局的「有东西变了」标志（点子 2）。
- macOS 上最便宜的大幅编译提速，已测量：`[profile.dev.package."*"] debug = false` 让 nushell 的干净 debug 构建缩短 22-30%；`split-debuginfo = "packed"` 让每次编辑多花约 16 s [fetched]。macOS 上链接不是瓶颈（点子 10）。
- Cranelift 在 macOS 上**尚未就绪**（按 2025 年 6 月的报告，macOS 上没有 unwinding，arm64-macOS 的 ABI 与 LLVM 不一致）[fetched]；Rune 在 Apple 平台的 dev 构建先跳过。
- 确定性的通道回放（PLAN §6）同时是一份完美的 PGO 训练语料（点子 12）。
- 不要采用 Salsa / SwiftUI-AttributeGraph 式的通用依赖图；只取**早期截断**（early cutoff，重算结果相等则不再传播）和布局、文本边界上的**基于约束的记忆化**（comemo）。

---

## 点子

### 1. GPU 求值的弹簧轨道 + 属性树（Chromium `cc` 的形态）  — 结论：**spike（S-new，高价值）**

- **来源。** Chromium 合成器的属性树：transform/clip/effect/scroll 树与图层分离，合成线程的动画只需修改树节点（[docs](https://chromium.googlesource.com/chromium/src/+/main/docs/how_cc_works.md)，[memory]；文档较旧，但设计仍然成立）。Flutter/Impeller 和 Core Animation 的渲染服务器也是同样的分离。解析式弹簧分段是 Psychopomp 的模型（PLAN §4.9）。
- **能达到什么。** 在 Chromium 里，transform 动画永远不会重新跑绘制或分层。数字：我拿不出可引用的。
- **Rune 怎么用。** 场景构建发出的实例携带 `(transform_node, clip_node, effect_node)` 这组 u16/u32 索引，而不是烘焙好的位置。轨道以 SoA 形式放在 GPU 缓冲区里：`{t0, x0, v0, target, omega, zeta}`；顶点着色器（或每个节点层级一个很小的 compute 预处理 pass）针对该帧的目标时间戳，按闭式解求出 `x(t)`。弹簧运行期间，CPU 每帧的开销就变成：写一个 `time` uniform，编码同一个命令缓冲区（或复用 Indirect Command Buffer）。重定向目标只写一个 24 字节的分段。命中测试和剔除仍然需要 CPU 侧的值：保留 CPU 求值器作为**参考路径**，并在场景里与 GPU 回读做差分测试（浮点：用 `f32` 和完全相同的公式；允许 1/64 px 的容差，这与计划里的边缘对齐一致）。
- **成本/风险。** 布局边缘的动画会改变节点矩形，所以依赖这些矩形的文本/字形位置，需要让属性树的间接引用覆盖尺寸而不仅是平移（仿射变换无法表达「只改变边缘、圆角不缩放」的圆角矩形缩放；这类情形需要在着色器里按实例求值 `rect = lerp(edges)`）。按已呈现位置做命中测试无论如何都需要 CPU 求值器（它很便宜：每个动画节点只需几次浮点运算）。
- **结论。** 在第一个有 1,000 张动画卡片的场景上做 spike：对比 CPU 重写实例缓冲区与 GPU 求值。预期（估算）收益是每个动画帧的 CPU 时间从 O(动画实例数) 降到 O(1)。

### 2. 按节点划分的脏类别，加一个「volatile」逃生口（Slate 失效机制）  — 结论：**立即采用**

- **来源。** Unreal Slate 的 [Invalidation docs](https://dev.epicgames.com/documentation/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?lang=en-US) [fetched]：四个类别（Volatile/Visibility → Paint → Layout → Child），成本递增，每个类别都隐含后面的步骤，脏列表每帧处理一次；Volatile 控件绕过绘制缓存，但保留布局缓存。独立测量（[ta-dah.tech, Aug 2026](https://www.ta-dah.tech/blog/retainer-box-vs-invalidation-box-what-10000-updating-widgets-taught-me-about-umg-performance/) [fetched]）：10,000 个控件、其中一个在更新：**34.29 ms → 0.35 ms**（Retainer）/ **0.39 ms**（Invalidation Box）；`SWidget::Paint` 的调用次数从 4,487 降到 29。他们踩到的坑：按固定相位渲染的 Retainer *每帧都重新渲染*，耗时 50.9 ms，比不缓存还差。Retainer 在 CPU 上相比失效机制几乎没有额外收益，而且每个 retainer 要占一个渲染目标（Epic 的建议是「先试 Invalidation Box」）。
- **Rune 怎么用。** 每个节点一组脏位，SoA 位集：`PAINT`、`LAYOUT`、`CHILDREN`，外加 `PRESENCE`/`VOLATILE`。树 diff 设置最小的类别（颜色变化 = 只有 PAINT，不调用 Taffy；key 的增删 = CHILDREN）。这些位向上传播成「子树有脏后代」，让遍历可以剪枝。属性轨道永远不设置脏位（它们是渲染线程的数据）。缓存子树纹理（retainer）只用于可证明静态、绘制代价高的子树（模糊、大幅矢量图），并带有精确的失效规则；绝不按相位定时器。
- **性能门禁。** 在精确计数器测试框架里统计 `nodes_visited_per_frame` 和 `nodes_painted`；静止时两者都必须为 0，显示链接（display link）也必须已停止。
- **成本/风险。** 漏掉失效 = 像素过期。缓解办法（原则 7）：参考路径在测试模式下每帧重跑全部内容，并把像素与增量路径做 diff（「paranoid 模式」，Slate 自己也带有类似 `Slate.InvalidationDebugging` 的东西）。
- **结论。** 采用。这是滚动列表和大块静态外框便宜的 100 倍提速。

### 3. 来自 Salsa/Adapton/Incremental 的早期截断与「durability」；跳过通用图  — 结论：**采用截断，跳过引擎**

- **来源。** [Salsa](https://salsa-rs.github.io/salsa/)（backdating：若查询重算出相等的值，其依赖方不会失效；durability 级别让稳定输入免于重新验证）、[Adapton](https://docs.rs/adapton)（按需驱动的增量计算，论文 "Adapton: Composable, Demand-Driven Incremental Computation"，PLDI 2014）、[Jane Street Incremental](https://github.com/janestreet/incremental)（节点上的 cutoff 函数；按高度排序的堆）、SwiftUI 的 AttributeGraph（未公开；通过逆向工程的文章了解，[memory]）。以上均为 [memory]。
- **能达到什么。** Salsa 让 rust-analyzer 在多次编辑之间复用工作；没有 UI 帧方面的数字。
- **Rune 怎么用。** 三个具体用法，都不是通用图：
  1. Taffy 跑完后，把每个节点的新矩形与旧矩形比较；只有矩形变了才向渲染线程发出布局边缘命令（截断）。文本同理：新整形的 run 哈希相等 → 不重新上传。
  2. 视图函数的输入：`cx.read(model)` 记录一个版本号；如果所有读到的版本都没变、props 哈希也相等，就跳过重跑视图，复用它的 `El` 子树（React Compiler 正是通过自动记忆化每个组件的值来做到这一点，[docs](https://react.dev/learn/react-compiler)，[memory]）。
  3. Durability：把 model 标记为 `static-ish`（主题、字体、语言环境）或 `hot`（光标、悬停）；只有主题变化才会让整个世界重新验证。
- **为什么不用完整的引擎。** PLAN §4.8 已经否决了 signal，因为状态必须在热补丁后存活；以代码标识为键的图会在补丁之间失效。带类型 model 上的版本号则不会。
- **结论。** 采用截断 + 版本戳记忆化；不把 Salsa/Adapton 作为依赖。

### 4. 布局与文本的基于约束的记忆化（comemo）  — 结论：**spike**

- **来源。** [comemo](https://github.com/typst/comemo)（Typst）：对参数为*被追踪*类型的纯函数做记忆化；缓存条目只记录被追踪参数的哪些方法被调用过以及它们的结果，所以即使参数变了，只要这些*答案*没变，仍然命中。[memory]
- **Rune 怎么用。** 子树的布局取决于 `(available space, style, children)`。Taffy 已经在每个节点上做缓存，用少量固定槽位，以可用空间为键（已知行为，[memory]）；comemo 式的追踪在文本上能走得更远：整形取决于 `(text, font, size, features)`，但换行只取决于*宽度桶*；记录「在 [w1, w2] 内的任何宽度下换行位置都保持一致」，这样弹簧运行期间容器尺寸变化时就不必重新换行（计划里的两级缓存做的是粗糙一些的版本）。对**布局动画**很有价值，因为宽度连续变化，但目标布局只在目标处计算（所以那里没那么重要）；对可调整大小的窗口有用。
- **成本/风险。** 被追踪调用的簿记开销比重算小节点还大。只有超过某个节点大小或文本长度阈值才值得。
- **结论。** Spike，只针对段落换行区间。因为 Parley 暴露了断行机会，所以试起来很便宜。

### 5. 无锁交接：命令用 SPSC 字节环，「最新状态」用三重缓冲，读多写少的树用 left-right  — 结论：**立即采用**

- **来源。** [triple_buffer](https://docs.rs/triple_buffer)（非阻塞、wait-free 的最新值交接，生产者可以覆盖；读者总能看到完整快照）[fetched via search page]；[left-right](https://github.com/jonhoo/left-right)（Jon Gjengset：结构保留两份，写者把操作日志应用到空闲的那份，读者永不阻塞）[memory]；用于 SPSC 环的 [rtrb](https://github.com/mgeier/rtrb)/ringbuf [memory]；用于微小 POD 的 seqlock [memory]。
- **Rune 怎么用。** 命令通道在语义上是两类东西；用两种原语：
  - *有序、无损*：树 diff、弹簧目标、文本 run → 一个由**带长度前缀的 POD 记录**组成的 SPSC 环（用 bump 方式编码，每条命令零分配，可以直接序列化给 USB/回放路径：环里的字节*就是*回放日志）。
  - *最新者胜*：手势/滚动偏移、视口、回传给应用的已呈现帧 id → 三重缓冲 / 原子变量。
  - *读多写少的共享结构*：命中测试数据（已呈现的矩形），**主线程**在渲染线程更新它的同时查询它来处理输入 → left-right，在场景构建结束时按帧「swap」。替代方案：渲染线程通过消息来回答命中测试（多一跳）；left-right 避免了这一跳。
- **数字。** UI 方面我拿不出可引用的；三重缓冲的全部意义就在于，与互斥锁相比，读写冲突不需要等待（crate 文档）。
- **风险。** 内存序的细微 bug。缓解：为每个原语写 loom 测试（智能体写这个很在行），或者直接用已发布的 crate，不自己写。
- **结论。** 采用，优先用已发布的 crate；只有当分配器计数器提示有必要时，才手写字节环。

### 6. 子树连续的结构数组（SoA）树 + SIMD 命中测试/剔除  — 结论：**采用该布局；SIMD 做 spike**

- **来源。** [Clay](https://github.com/nicbarker/clay)（扁平数组、arena、两遍 flex 布局，README 里宣称「微秒级布局」；作者的讲解视频是最好的说明）[memory/search snippets]；Dear ImGui（ID 栈 + 即时模式绘制列表，每个窗口一个顶点/索引缓冲区）[memory]；Xilem/Masonry 按遍（pass）划分的脏标志（`needs_layout`、`needs_paint`）[memory]。
- **Rune 怎么用。** 节点按 DFS 前序存储，并带 `subtree_end[i]`。子树就是一段连续的索引范围，于是：脏传播 = 范围操作；裁剪/剔除 = 跳过 `i..subtree_end[i]`；「这棵子树是否在动画」= 一个标志；场景构建是一次线性扫描。矩形存成四列 `f32`（`x0,y0,x1,y1`），这样对 4 个或 8 个节点做命中测试或可见性测试，就是一次 NEON/AVX 比较加 movemask（`std::simd` 仍不稳定；用 `wide` 或手写 `core::arch::aarch64` 都行）。在同一个 trait 后面保留一份 `Vec<Node>`（AoS）参考实现，用于差分测试（原则 7）。
- **数字。** 没有实测。**估算**：对 10k 个节点做命中测试，标量约 10-20 µs，用 NEON 约 3-5 µs；在 120 Hz 下，除非指针移动风暴每帧都在发生，否则两者都无所谓，所以 SIMD 优先级低。
- **成本/风险。** 在树中间按 key 插入时，DFS 顺序很别扭（需要重新编号）。用带代数的 id 加每帧压缩来缓解；反正这棵树每次都由视图重建。
- **结论。** 现在采用 DFS 连续的 SoA；SIMD 命中测试放后面，且要有计数器证明它确实重要。

### 7. 每帧 bump arena + 把计数分配器作为测试门禁  — 结论：**立即采用**

- **来源。** [bumpalo](https://github.com/fitzgen/bumpalo) [memory]；计数型 `GlobalAlloc`（例如 [stats_alloc](https://docs.rs/stats_alloc)，或手写约 30 行）[memory]；PLAN 的原则 7 已经要求这样做。
- **Rune 怎么用。** 场景构建、diff 的临时空间和 El 的构造放进每帧重置的 arena；长生命周期的数据（轨道、图集、节点 SoA）用预先定好大小的 `Vec`，并复用容量。一个测试针对固定的场景目录，断言 `begin_frame` 与 `present` 之间 `allocations == 0`，**既在静止时，也在动画时**。注意：视图每次重建所构造的 `El` 树会产生分配，除非 `El` 的子节点是 arena 切片；应当规划成 `&'frame [El]` 而不是 `Vec<El>`，这个签名决策事后补救的代价很高。
- **结论。** 现在采用，并且从第一天起就让 arena 生命周期成为 `El` 类型的一部分。

### 8. Apple Silicon 统一内存上传：原地写入实例数据  — 结论：**spike（在 wgpu 基线之后）**

- **来源。** Apple 的 [Metal Best Practices: Resource Options](https://developer.apple.com/library/archive/documentation/3DDrawing/Conceptual/MTLBestPracticesGuide/ResourceOptions.html)（统一内存：CPU 与 GPU 共享系统内存；`Shared` 是自然的模式；动态数据用信号量做三重缓冲）[search page]；`newBufferWithBytesNoCopy` 需要页对齐、长度为页大小整数倍的内存（StackOverflow 上有读出内容全为零的坑）[search page]。
- **Rune 怎么用。** 每帧的实例缓冲区 = 3 个持久映射的 `Shared` 缓冲区组成的环；场景构建把 `UberQuad` 实例**直接写入映射好的切片**（不经过中间 `Vec`，没有 memcpy）。图集上传：写入 `Shared` 暂存区，只对脏矩形做 `blit`/replaceRegion；Apple 上的字形图集可以直接用 `Shared` 纹理。已整形文本的路径可以直接从缓存的字形 run 发出实例。
- **wgpu 的注意事项。** wgpu 的 `queue.write_buffer` 会经过内部的 staging belt 拷贝；要避开它，用 `mapped_at_creation` 或 `Buffer::map_async` 环，这在 Metal 上映射到同一块统一分配，但在依赖这个说法之前，要先读 wgpu-hal 的 Metal 缓冲区代码来验证 [unverified]。
- **成本/风险。** 老实说：几百 KB 实例数据的 memcpy 在 M 系列上大约是几十 µs（**估算**），所以这是打磨项而不是瓶颈。只有当帧追踪显示 `encode` 被拷贝主导时才优先做它。
- **结论。** 用原生 Metal 在 §4.2 的后续后端里做 spike；不要为此扭曲 wgpu 路径。

### 9. TBDR GPU 上的损伤区域（damage）追踪  — 结论：**以后**

- **来源。** Apple GPU 是基于分块的；load/store action 控制带宽 [memory]。`CAMetalLayer` 呈现整个 drawable，并轮换 2-3 个，所以局部重绘需要「buffer age」簿记（类似 EGL `EXT_buffer_age`），以便重新拷贝或重画在这个 drawable 中已过期的区域 [memory]。
- **机会。** 近乎空闲的帧（光标闪烁、很小的 spinner）只画一个带 scissor 的矩形。PLAN §4.3 已经列出了脏矩形 scissor。收益是**功耗**，不是帧时间。如果只在变化时才呈现，2 Hz 的光标闪烁本来就是「零 tick」。
- **结论。** 以后。在构建损伤历史机制之前，先测量「静止但有小变化时仍整个 pass 重画」是否消耗明显的能量（Instruments 能耗日志）。

### 10. Rust 编译提速手段，已测量  — 结论：**现在采用便宜的那些**

| 手段 | 结果 | 来源 | 结论 |
|---|---|---|---|
| `[profile.dev.package."*"] debug = false` | 干净构建 −22% / −30%（nushell，799 个单元，M 系列，Rust 1.99）；`target/` 从 4.3 GB 降到 2.3 GB | [ImportStatic, Oct 2026](https://importstatic.com/rust/rust-debug-build-cargo-profile) [fetched] | **采用** |
| 让 `split-debuginfo` 保持 macOS 默认值（`unpacked`） | `packed` 使编辑→构建从约 2 s 变成约 18 s | 同上 [fetched] | **采用**（dev 里永远不要设成 `packed`） |
| 全部 `debug = false` | 干净构建 −16/−20%，但编辑后的重新构建*更慢*（3.1-3.7 s 对 1.6-2.8 s，多了一遍 `strip=debuginfo`，原因未证实） | 同上 | 避免 |
| macOS 上的链接器选择 | 最终链接只占 112-216 s 干净构建中的约 2-4 s；增量约 2 s | 同上 [fetched] | 在 Mac 上链接器不是瓶颈 |
| mold | 中位数是 lld 的 4.9 倍、wild 的 1.9 倍；M1 Ultra（Linux）上 debug 链接比 lld 快 1.5-10 倍；README 列出了仓库里的 `macho/`，并说它现在用 Rust 重写，有一篇 ASPLOS 2027 论文 | [mold README](https://github.com/rui314/mold)、[paper](https://arxiv.org/abs/2608.23228) [fetched] | 观望：它的 Mach-O 状态未经核实；采信前先检查 |
| wild | 面向 Linux（"a very fast linker for Linux"） | [wild](https://github.com/wild-linker/wild) [search snippet] | 在 macOS 上没用 |
| Cranelift 后端（`rustc_codegen_cranelift`） | 据报道某些项目上干净构建时间减少 20-30% [reddit anecdote]；**macOS 上没有 unwinding，arm64-macOS 上与 LLVM 有若干 ABI 不兼容**（2025 年 6 月的报告） | [bjorn3 report](https://bjorn3.github.io/2025/06/30/progress-report-june-2025.html) [fetched] | **Apple 上跳过**；Linux CI 上也许可以 |
| 并行前端（`-Zthreads=N`） | nightly 上宣称 20-30%；稳定化是 2026 年的目标；已知的死锁/ICE/增量问题正在修复，还没有可靠的测试套件 | [Rust goals 2026](https://goals.rust-lang.org/2026/parallel-front-end.html) [fetched] | 在 nightly 的一次性 profile 里做 spike，不用于主循环 |
| rustc 本身 | 两个月的编译器工作带来平均约 4.6% 的墙钟时间收益 | ImportStatic 转引自 Nethercote 2026 年 9 月的汇总 [fetched，二手] | 随时间免费获得 |

**Rune 专属的手段（主要是我的建议，未经测量）：**
- **沿热补丁边界拆分 crate：** `rune-core`（arena、树、轨道、协议；很少变化）/ `rune-render` / 应用的视图 crate。Subsecond 只给应用 crate 打补丁；让被打补丁的 crate 保持很小，是决定补丁耗时的主要因素（估算：补丁耗时 ≈ 该 crate 的增量编译 + thin link）。
- **Dev profile：** rune 的各 crate 用 `opt-level = 1`（弹簧/布局在 `opt-level = 0` 下太慢，达不到 120 Hz 的手感），Taffy/Parley/skrifa/wgpu 通过 `[profile.dev.package.taffy]` 等设置 `opt-level = 3`。这是 Bevy 里众所周知的做法 [memory]；重量级依赖只编译一次，之后一直缓存。
- **类型擦除的视图，不搭泛型塔**（已是原则 7）；对泛型而言，`-Zshare-generics` 有助于增量编译 [memory]。
- **面向智能体的 `cargo check` 速度内循环**，更可能被类似 rust-analyzer 的分析而不是链接主导；只在 spike 机器上用 `-Zthreads` 跑 `cargo check`。
- 上面的数字来自一台 12 核 Apple silicon Mac，所以更大的机器应该表现更好。**在构建用 Mac 上对真实的 Rune 工作区做一小时测量**，再决定是否采纳除那两行 profile 配置之外的任何内容。

### 11. 热补丁：缩小被打补丁的范围  — 结论：**spike 已在计划中；收紧设计**

- **来源。** [subsecond](https://docs.rs/subsecond)：通过跳转表对调用做 detour；补丁是单独的目标文件，通过拦截链接步骤并手动驱动 `rustc` 来构建；据作者所说「works across macOS, Windows, Linux, iOS, Android」（[HN](https://news.ycombinator.com/item?id=44369642)，[search snippet]）；需要从运行中的进程取得 ASLR 参考地址。
- **Rune 怎么用。** 计划里的状态设计（带类型的 model 放在视图之外，以稳定 id 为键）正是补丁得以安全的原因，因为结构体布局变化会破坏旧状态。补充：（1）model 是唯一能跨补丁存活的状态，并且与它一起存储**每个 model 类型的布局哈希**；不匹配时只重置该 model，并给出检查器消息，而不是产生 UB；（2）让渲染线程的代码不在补丁集合里（它在 `rune-render` 中，不是热代码），这样补丁期间动画可以继续；（3）补丁粒度 = 视图函数、处理器。
- **成本/风险。** 布局哈希门禁是「通常能用」和「智能体敢信任」之间的差别。已知自 subsecond 文档：改变结构体布局需要重新构建。
- **结论。** 已在计划中；把布局哈希守卫和渲染线程隔离加为必须满足的要求。

### 12. 用回放的命令流做 PGO；BOLT 以后再说  — 结论：**以后（M3 之后）**

- **来源。** [cargo-pgo](https://github.com/Kobzol/cargo-pgo) 与 [Kobzol 的文章](https://kobzol.github.io/rust/cargo/2023/07/28/rust-cargo-pgo.html)（PGO + BOLT；该工具的 README 声称最高约 15% 的提速 [search snippet]；Rust 编译器自己发布的就是经过 PGO/BOLT 优化的构建）。我上次查看时 Mach-O 的 BOLT 支持还不成熟 [memory, unverified]；PGO 在 macOS 上配合 LLVM 可用。
- **智能体特有的招数。** Rune 会记录命令通道用于确定性回放（PLAN §6）。一组回放的会话（滚动长列表、弹簧风暴、打字、窗口缩放）就是一份**可复现、提交在仓库里的 PGO 训练语料**，这是大多数应用所没有的。CI 可以自动生成 profile 并用 `-Cprofile-use` 重新构建，而性能计数器（指令数）可以精确地为回归把关。
- **成本/风险。** profile 过期和构建时间（两阶段构建）；PGO 对本来就分支很少的 SoA 代码效果不一。估算在场景构建/布局路径上是 3-10%；我不指望它会改变对 120 Hz 的判断。
- **结论。** 以后。等场景目录稳定后，用于正式发布的 release 构建。

### 13. 文本：先缓存，再谈 SIMD  — 结论：**跳过 SIMD；采用缓存设计**

- **来源。** [simdutf](https://github.com/simdutf/simdutf)（GB/s 级的 UTF-8↔UTF-16 校验/转码；被 Node、Bun、ghostty 使用）[search page]；Ash Vardanian 的 [UTF-8 SIMD search](https://ashvardanian.com/posts/search-utf8/) [search page]。两者针对的都是批量文本。
- **评估。** UI 字符串很短；成本在整形和光栅化，不在校验或转码。批量文本真正重要的唯一场景是编辑器（rope + sum tree，PLAN §4.6），而 Zed 的树已经给出 O(log n) 的偏移。ASCII 快速路径（所有字节 < 0x80 → 跳过 bidi/文字脚本拆分，用缓存的 advance 表）比 SIMD 更值，而且只要约 20 行。
- **改做这些。** 以 `(font id, size, features, text hash)` 为键的字形 run 缓存；换行区间缓存（点子 4）；超过 N 个字形的段落在主线程之外整形（已在计划中）。
- **结论。** 跳过文本 SIMD；采用 ASCII 快速路径 + 缓存。

---

## 值得借鉴

- Slate 的四个脏类别和 **Volatile** 逃生口；避免按时间相位触发的 retainer。
- Chromium 属性树：实例引用树节点，于是动画只改节点而不动几何。
- Salsa/Incremental 的**早期截断**；React Compiler 按输入版本记忆化的思路；comemo 的记录约束命中。
- Clay 的扁平 arena + 连续子树；ImGui 每帧一个共享的顶点/索引缓冲区。
- 「最新者胜」用三重缓冲，有序命令用字节编码的 SPSC 环（该环同时也是回放日志）。
- 把计数分配器当单元测试；「把帧 arena 放进 `El` 的生命周期」。
- 依赖项用 `debug = false`；macOS 上用 `unpacked` 的 split-debuginfo。

## 应当避免

- 通用的响应式依赖图（Salsa/Adapton/AttributeGraph）：与热补丁后的状态存活相冲突；改用版本戳。
- 按定时器做 retainer/离屏缓存（「render on phase」）：唯一实测出来的陷阱（50.9 ms，比不缓存还差）。
- 在 macOS 的 unwinding 和 arm64 ABI 落地之前，不在 Apple 上用 Cranelift。
- dev profile 里用 `split-debuginfo = "packed"`（每次编辑多 16 s）。
- 用 SIMD 做文本校验/转码；在计数器证明有必要之前用 SIMD 做命中测试。
- 在已发布的 crate 够用时手写无锁结构；Mach-O 上的 BOLT。

## 对 Rune 的建议（按优先级排序）

1. **属性树场景 + GPU 求值的弹簧轨道**（点子 1）：唯一能让「动画不花 CPU」字面成立的点子；尽早做 spike，并带一个 CPU 参考求值器。
2. **脏类别 + 早期截断 + 精确计数器**（点子 2、3）：用数字为「静止时零工作」把关。
3. **把帧 arena 放进 `El` 的类型 + 计数分配器**（点子 7）：事后改代价高昂的签名决策；在视图 API 发布前决定。
4. **命令通道 = 字节 SPSC 环 + 三重缓冲，并经 loom 测试**（点子 5），兼作回放日志。
5. **两行 Cargo profile + 已测量的编译基线**（点子 10），然后做热补丁加固（点子 11）。

**被否决的方案：** Salsa/SwiftUI 式的图（状态与补丁冲突）；按相位的 Slate retainer（实测回退）；Apple 上的 Cranelift（unwinding、ABI）；文本 SIMD（瓶颈找错了）；现在就做损伤历史追踪（只影响功耗，且未测量）。

## 开放问题

- wgpu 的 Metal 后端是否提供了不经 staging 拷贝、原地写入实例数据的路径？（读 wgpu-hal。）
- 边缘动画的圆角矩形及其文本能否表示成属性树节点，还是点子 1 只需要按实例的边缘轨道？（在弹簧场景目录里做原型。）
- mold 的 Mach-O 链接器在 macOS 27 上是否已可用于生产（README 列出了 `macho/`）？只有当链接时间在真实的 Rune 工作区里成为问题时才有意义，而 nushell 的数据表明不会。
- 真实的 Rune 编译数字：基线 `cargo check`、dev 构建，以及拆分 crate 之后的补丁耗时。
- 对智能体可信的热补丁，只靠 model 上的布局哈希守卫够吗，还是需要完整的状态迁移钩子？
- 测量「静止但有小变化时仍整个 pass 重画」的能耗（而非帧时间），以决定点子 9 是否值得构建。
