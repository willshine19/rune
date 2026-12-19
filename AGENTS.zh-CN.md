<!-- tallow -->
# Rune

> 本文为 [AGENTS.md](AGENTS.md) 的中文翻译，内容以英文原文为准。

一个 Rust GPU UI 框架（`rune-gpu`、`rune-window`），用于构建在 Mac、Windows、Linux、web、iOS 和 Android 上，以 120 Hz 运行、手感如同 iOS 上 SwiftUI 的应用。视图就是普通的 Rust 代码。应用固定（pin）`dev` 的修订版本。

## 布局

- 核心 crate：`crates/rune`：布局、运行时、渲染器、窗口、浮层、开发工具。`crates/rune-core`：基础原语（颜色、token、主题、形状、状态机、时钟、任务、被追踪的读取、增长、live value、latest-wins 请求、标记、目录、偏好设置；不含 GPU 或窗口）。`crates/rune-paint`：已解析的 128 字节设备像素 `Instance` ABI、由 WGSL 派生的 `shader_consts`、`LayerSpec`、淡入淡出/裁剪圆角半径打包、边界，以及点平移表（不含 GPU、运行时或窗口）。`crates/rune-present`：独立的呈现引擎（`InlinePresenter` 和原生 `ThreadedPresenter`）、保留式图层合成桥接，以及帧节奏状态机（不含 GPU 或窗口）。`crates/rune-gpu`：GPU 适配器选择、后端分发、设备错误日志和原生 Apple Metal 后端。`crates/rune-image`：内容寻址的图像解码、线性光 mip、像素缓冲区、SVG/AVIF 编解码器、操作系统应用图标和放置数学。`crates/rune-spell`：平台拼写检查（Windows `ISpellChecker`、macOS `NSSpellChecker`、Linux 和 web 的 Hunspell）。`crates/rune-media-surface`：零拷贝原生 surface（IOSurface、D3D 共享纹理、Linux dmabuf、AHardwareBuffer、web 外部纹理）、带引用计数的视频帧句柄，以及有理数时间原语。`crates/rune-media-av`：视频和音频播放、调色、远程流式传输、缩略图、语音和音频录制。`crates/rune-text`：文本整形、布局、字体发现、字形光栅化和图标。`crates/rune-cpu-boot`：软件 CPU 光栅化器，用于首帧启动、无 GPU 回退、常驻 CPU 浮层和同步子树捕获（不含 GPU、渲染、运行时或窗口）。`crates/rune-edit`：文本编辑模型（`TextEdit`、按键和修饰键、IME 组合输入、撤销历史、富文本及其 HTML 形式）。`crates/rune-transfer`：跨平台剪贴板和拖出（drag-out）载荷的编解码器及操作系统字节传输。`crates/rune-preview`：静态优先的 story 预览包 schema、HTML/SVG 净化器、确定性渲染器、视口 diff 引擎和投递状态机（不含 GPU、窗口或 Rune 依赖）。`crates/rune-motion`：弹簧动画和过渡。`crates/rune-justify`：基于已测量宽度的整体适配（total-fit）段落断行和词间距（Knuth–Plass 风格）。
- 分层：`rune-alloc`、`rune-taffy`、`rune-justify`、`rune-preview` 和 `procwatch` 没有 Rune 依赖；`rune-motion` 仅依赖 `rune-alloc`（零依赖的 `#![no_std]` + `alloc` 辅助 crate）；`rune-core` 依赖 `rune-alloc` 和 `rune-motion`；`rune-paint` 依赖 `rune-core` 和 `rune-motion`；`rune-present` 依赖 `procwatch`、`rune-core`、`rune-motion` 和 `rune-paint`；`rune-gpu` 依赖 `rune-core`（并负责 GPU 健康轮询和直接 CPU 写入钩子）；`rune-staging` 依赖 `rune-gpu`；`rune-a11y`、`rune-image` 和 `rune-spell` 依赖 `rune-core`；`rune-text` 依赖 `procwatch`、`rune-core`、`rune-image`、`rune-justify` 和 `rune-motion`；`rune-cpu-boot` 依赖 `procwatch`、`rune-core`、`rune-image`、`rune-paint` 和 `rune-text`；`rune-edit` 依赖 `rune-core` 和 `rune-text`；`rune-transfer` 依赖 `rune-core`、`rune-edit` 和 `rune-image`；`rune-media-surface` 依赖 `rune-core`、`rune-gpu`、`rune-image` 和 `rune-staging`；`rune-media-av` 依赖 `rune-core`、`rune-gpu`、`rune-image`、`rune-media-surface` 和 `rune-staging`；`crates/rune` 依赖以上所有 crate（包括 `procwatch`），并重新导出它们的公开 API，因此应用只需依赖 `rune`。`rune` 之上是 `rune-headless`、`rune-kit-core`（另依赖 `rune-headless`、`rune-motion`、`procwatch`，以及可选的 `studio`、`rune-highlights`、`rune-mermaid`）、`rune-kit`（`rune-kit-core` 之上的兼容外观层，`studio` 始终启用）、`rune-mermaid`（另依赖 `procwatch`）、`rune-knobs`、`rune-embed`、`rune-perf-monitor`（`rune`、`rune-perf`、`procwatch`）、`rune-psychoscript`（可选依赖 `rune`）和 `rune-ref`（可选依赖 `rune`、`rune-fx`、`rune-gpu`）；与其并列的有 `rune-cli`（`rune-preview`）、`rune-i18n`（`rune-core`）、`rune-fx`（`rune-gpu`、`rune-motion`、`rune-staging`）、`rune-light`（`rune-gpu`、`rune-staging`）、`rune-mac`（`rune-notify`）和 `rune-perf`（`procwatch`）。
- 配套 crate：`crates/rune-kit`：组件。`crates/rune-mermaid`：17 种 Mermaid 图类型（流程图、时序图、状态图、类图、ER 图、甘特图、饼图、思维导图、时间线、用户旅程、git 图、象限图、XY 图表、桑基图、块图、需求图和 C4）。`crates/rune-i18n`：由 JSON 生成的消息目录、CLDR 复数和数字、系统语言。`crates/rune-fx`、`crates/rune-light`：特效。`crates/rune-ref`：参考渲染器。`crates/rune-register`：用于场景、story 和 knob 的分布式注册 slice。`crates/procwatch`：应用自身的内存和 CPU（占用、计数分配器、gauge、警告、回环 JSON）；仅依赖 libc，没有 Rune 依赖。
- `examples/`：应用和实验。`themes/`：主题。`site/`：文档站点（见 `site/README.md`）。
- `crates/rune-window`：第一方跨平台窗口后端（Win32、macOS AppKit、Linux Wayland/X11、Web、iOS、Android）；取代了 vendored 的 `winit`。
- `crates/rune-gpu`：第一方直连 GPU 后端（Metal、DX12、Vulkan、WebGPU、Noop）以及零依赖的 `#![forbid(unsafe_code)]` WGSL 编译器；不再有任何 vendored 包（`0 / 13`）。
- `ARCHITECTURE.md`：Rune 当前的工作方式（crate 分层、单线程帧流程、状态归属、宿主、渲染器）。`docs/api-index.md`：自动生成的、扁平且便于 grep 的公开 `El`、`Cx`、`Tx`、`App` 和 `AppSpec` 方法索引（包括宏生成的 builder）——猜测之前先在这里查方法（`rg <name> docs/api-index.md`）。`docs/memory.md`：按子系统划分的内存与运行时不变量。`docs/rust-best-practices.md`：系统级 Rust 的代码生成、布局、分配、算法、并发、I/O 和 provenance 规则。`PLAN.md`：方向和里程碑。`research/`：决策背后的笔记。`demo/`：文档中展示的图片。

## 命令

- `cargo test -p rune -p rune-mermaid -p rune-kit --features rune-kit/markdown,rune-kit/mermaid`
- `cargo check --workspace --all-targets`
- `bash scripts/check-local.sh` 运行可选的本地检查（文件大小、文件夹结构、公开仓库卫生、`cargo clippy --lib --bins`；支持 `--wasm`、`--hot`、`--features`、`--all`、`--tests`）。
- `.cargo/config.toml` 中的 Cargo 别名：`cargo lint`、`cargo lint-all`、`cargo check-wasm`、`cargo check-webgl`、`cargo check-hot`、`cargo check-gpu-tests`、`cargo check-win-material`、`cargo check-linux-noop`、`cargo test-fast`，以及 `cargo test-quick`（`test-quick` profile）。
- 工作区范围的命令（`cargo check --workspace --all-targets`、`cargo test --workspace`、`cargo lint-all`、`scripts/check-local.sh --all`）还会构建 `crates/rune-psychoscript` 和 `examples/psychoscript-panel`（纯 Rust，无需 C++ 编译器或 WASI SDK）；默认成员的命令（`cargo check`、`cargo test`、`cargo lint`、`scripts/check-local.sh`）和按包的命令（`-p rune ...`、`cargo test-fast`）只检查核心默认成员。
- Web 检查：`cargo check-wasm` 和 `cargo check-webgl`（或 `scripts/check-local.sh --wasm`）在日常开发中把警告当作警告。
- 严格 Web 检查：`cargo lint-wasm` 和 `cargo lint-webgl`（或 `scripts/check-local.sh --strict`）在 `rune` 中拒绝警告。
- 统计 GPU 工作量或需要 wgpu no-op 后端的测试放在 feature 之后，因此普通构建不会编译这些后端：添加 `--features rune/test-gpu-counters,rune-gpu/test-gpu-counters`（在 Linux 上还要加 `rune/test-gpu-noop`）来运行它们。`rune-ref`、`rune-i18n` 和 `rune-psychoscript` 不是默认成员：用 `-p` 测试它们。
- 在没有 GPU 的 Linux 主机上（例如没有 Vulkan 的容器），通过 `RUNE_ALLOW_NO_GPU=1 cargo test -p rune -p rune-mermaid -p rune-kit --features rune-kit/markdown,rune-kit/mermaid,rune/test-gpu-noop --no-fail-fast` 显式选择跳过真实 GPU 测试，并在 wgpu 的 no-op 后端上运行非像素的 GPU 测试（默认不设置，这样在有 GPU 的主机上缺少适配器时仍会失败）。
- 测试在 debug 下运行。`--release` 会剥离符号并禁用增量编译。基准测试使用 `--profile perf`（保留符号以便性能分析）；运行时基准脚本会拒绝其他构建。
- CI 的 macOS 测试（`.github/workflows/macos-tests.yml`）按计划和 `workflow_dispatch` 运行，不在每个 pull request 或 push 时运行：这是所有者在 2026-11-12 的决定。不要把那些触发器加回去；当某个变更需要时，手动运行该 workflow。

## 变更

- 在 `dev` 上工作。`production` 部署站点。
- `dev` 只允许 fast-forward：永远不要 force-push 或改写它。应用固定了它的修订版本，改写会让每个应用在干净 fetch 时构建失败。
- 对任何可能改变应用输出或破坏其构建的变更，添加 `changelog/unreleased/<YYYY-MM-DD>-<slug>.md`，只含一个顶层条目，风格与 `CHANGELOG.md` 的条目一致。`scripts/changelog-fold` 会把它们折叠进 `## dev`。
- 在 `El`、`Cx`、`Tx`、`App` 或 `AppSpec` 上添加或修改公开方法时，用 `python3 scripts/gen-api-index.py` 重新生成 `docs/api-index.md`（用 `python3 scripts/gen-api-index.py --check` 校验）。
- 保持 Rust 文件的非测试代码少于 800 行（不含 `#[cfg(test)]` 代码）；1,500 行是硬上限。目的是阻止上帝文件和编辑冲突，而不是去切分一个作为整体读起来很顺的文件。超过上限的旧文件列在 `scripts/file-size-exceptions.txt` 中，其上限只降不升。运行 `scripts/file-size.sh` 检查。
- 按能力组织文件夹：`x.rs` 或 `x/` 旁边有两个或更多 `x_*.rs`（或单独有三个或更多 `x_*.rs`）意味着应把它们移入 `x/`；文件夹超过 40 个源文件会警告，超过 60 个则报错（测试不计入；`examples/`、`benches/` 和 `bin/` 被跳过）。`scripts/folder-shape.sh` 在 `scripts/file-size.sh` 内运行；旧的违规项列在 `scripts/folder-shape-exceptions.txt` 中，其上限只降不升。
- 把测试放在同级的 `tests.rs` 或 `*_tests.rs` 中，并让任何测试文件或模块保持在 1,000 行以内。
- 在向超过上限的文件添加内容之前，先把你所改动的区域移到它自己的模块中，并放在单独的 PR 里。
- 一个功能自己拥有其状态、键和注册项，这样只需一行就能接入。新的运行时状态放进所属子系统的结构体，而不是扁平的 `Runtime` 字段。
- 在 `lib.rs` 中，`mod` 和 `pub use` 列表保持每行一项、按字母排序。
- 应用以字面量方式构造这些类型，所以添加 pub 字段会破坏它们：`AppSpec`、`Env`、`PaletteSeed`、`TextStyle`、`RunOptions`、`ScrollSpec`、`Span`、`ByteFrame`、`SurfaceDraw`、`LayerSpec`、`WindowSpec<S>`。改为添加 builder 方法。可扩展的配置输入（`WindowOptions`、`OverlaySpec<T>`）是 `#[non_exhaustive]` 的，内部字段为 `pub(crate)`（保留现有 `pub` 字段用于读取/修改），并通过 `WindowOptions::default()` / 预设或 `OverlaySpec::new(...)` 加 builder 方法来构造。

## 状态

- 带有模式或阶段的行为（悬停延迟、拖拽、IME 组合输入、滚动模式、请求与重试）是显式状态机：一个 `enum State`，其变体只携带在该变体下有效的数据；以及一个 `fn step(state: &mut State, event: Event) -> Effects<Effect>`（`rune::machine`），它返回副作用而不是直接执行。不要用一堆布尔值、`Option` 和时间戳的组合来编码模式。
- 定时器就是事件：带定时的变体把它的 `Attempt` 和到期时间存放在 `Tx::clock`/运行时时钟上，调用方把它的副作用转成 `Tx::wake_at`，然后 `poll`（或运行时的帧）把定时器送回 `step`。如果某个应答所对应的 attempt 已不再被该状态持有，则它不会改变任何东西。

## 性能

应用侧的规则见 `crates/rune/README.md` 中的「Launching fast」和「Launch fast」文档页。在示例和 Rune 自身中：

- 把耗时的工作（网络、索引、状态项）从 `on_ready` 启动，也就是首帧之后。用 `tx.instant()` 落地启动后不久到达的状态，这样第一秒内画面保持静止。
- `poll` 仅在可见状态改变时返回 true，循环在其工作结束时停止请求帧。空闲窗口什么都不绘制。
- 用 `Cx::layout_size` 或 `Cx::layout_with` 读取尺寸，而不是读取整个 rect，这样滚动就不会每帧重建视图。只移动 live value（滚动、缩放、变换）的处理器调用 `Tx::live_only()`。
- 只构建已挂载的行：用 `virtual_rows`，行内容在其闭包内构建；很少变化的行用 `memo`。
- 对每个缓存都同时限制条目数和字节数，字节数按解码后的像素计，而不是编码后的大小。
- 数字取自 `--profile perf`。用成对、交替的运行并按中位数比较，保留离群值，并说明无头数字遗漏了什么（GPU 上传、呈现）。
- 动效变更要通过 `scripts/motion-audit`，并把它的场景加进去。在 Rune 中修复发现的问题，而不是放行它。
- 帧循环中不做文件 I/O：在帧、输入或动画期间，永远不要在 UI 线程上读取、stat、写入、同步或重命名文件。在 Windows 上，每次 open 和 `MoveFileExW` 重命名都会运行杀毒软件的过滤回调，并可能因共享冲突而失败。
- 不做后台重写抖动：诊断和日志（`rune-perf`、trace）保持一个打开的句柄，并在事故发生时或关闭时写入摘要，空闲时绝不使用重复定时器。
- 让持久化 API 不含 `std::fs` 和 `PathBuf`，这样 `wasm32` 目标可以用浏览器存储作为后备。
- 保住提交、绘制和交互的快速路径：在 `memo_reused` 区间之间传递 `TreeScanSummary`，在普通 → 提升浮层的边界处，于 `close_layers(None)` 之前关闭 `PaintKeep`（`keep_close(None)`），只标脏活动/前一个链接节点（`mark_links_dirty`），让 `InteractionStamp` 以 `hit_geom_gen` + `nodes_gen` + `hover_paused`（绝不用 `build_gen`）以及 `text_rows_stamp` + `text_fill_gen` 为键，并在测量输入未变时跳过 `report_layout`/`report_drawn`/`report_visible`（见 `docs/memory.md`）。
- 保持 `VirtualList`（`LeafGens` 双射、`SelectBudget::PinnedFirst` + `PinnedFill::Deferred` 仅在 `committing` 时更新）和 `RetainedRegion` 隔离子树布局（在 `end_commit()` 之前调用 `touch_kept_layouts()`）不被破坏；在捕获的 `rune-kit` Markdown 链接回调上传入显式的 `*_key` memo 键，并让实时流式代码围栏经由 `Highlighter::highlight_streaming`（见 `docs/memory.md`）。

## 像素稳定性

让文本、图标和方框在分数缩放（`1.1×`、`1.25×`、`1.333×`、`1.5×`、`1.667×`、`1.75×`、`1.8×`、`2.0×`）下不出现 ±1 设备像素的抖动：

- **绝不要把连续的弹簧状态喂给视口全局的 `SnapPhase`：** `SnapPhase` 会取消由滚动补偿的同步布局重排；当视口没有溢出（`exact <= 0.0`）或滚动没有跟踪 `row_dy` 时，只要 `commit_gen` 和 `drawn` 保持不变，`SnapPhase` 就不得改变（由 `runtime/scroll/drawn.rs` 中的 `debug_assert!` 守护）。
- **绝不要在像素稳定性测试中跳过动画的中间帧：** 针对 `SnapPhase`、`pixel_snap`、`scroll_pose` 和 `fold_glide` 的测试必须在**每一帧**（展开、折叠、跨越边界和快速反转）断言静止元素的 rect 和字形稳定，并使用 `set_paint_keep_strict(true)`，而不仅仅是比较稳定前后。
- **保持 `motion_gate` 的 `pixel-jitter` 规则无告警：** `motion_gate::check` 把未吸附的 `exact_px` 与已绘制的 `box_px` 和 `KIND_GLYPH` quad 比较，并标记任何位移 `>= 0.25` 设备像素的静止元素。在 Rune 中修复发现的问题，而不是压制它们。
- **互相抵消的偏移对必须退出 `offset_delta_px`：** 内部的滚轮（reel），如果其子元素带有大小相等、方向相反的布局偏移（如 `RollingText`），必须调用 `El::pixel_snap_offset(false)`，这样分数步长就不会让滚动的子元素相对于未滚动的兄弟元素偏移 ±1 设备像素。
- **运行 Pixel Stability Torture Matrix**（`cargo test-quick -p rune --test pixel_stability`、`cargo test-quick -p rune --lib motion_gate_pixel_jitter_rule_catches_stationary_glyph_and_box_shifts` 和 `cargo test -p rune-kit-core --lib rolled_digits_keep_identical_baseline_at_fractional_scales`），凡是改动 `pixel_snap`、`scroll_pose`、`scroll/drawn`、`paint/build`、`paint/content/text` 或 `RollingText` 时都要运行。

## 内存

按子系统划分的深层不变量（结构体上限、缓存、字体、GPU 后端、运行时、kit 和遥测）见 `docs/memory.md`。每次变更都要做到：

- **结构体打包与 `Cold<T>` / `Rare` 装箱：** 保持热结构体的 `size_of` 锁为绿（`El == 160 B`、`Node == 144 B`、`Visual == 32 B`、`CompactStyle == 48 B`、`RetainedSlot == 144 B`、`NodeCold <= 160 B`、`TextSpec == 112 B`、`TextCold <= 96 B`、`Instance == 128 B`、`GlyphQuad == 56 B`、`Tx <= 400 B`、`Inh <= 96 B`），把少用字段移入两级 `Cold<*Rare>` 盒子，并始终用 `get_mut_if_some()` 守护重置、脱敏和 `Drop`，这样清除一个不存在的 rare 块时就不会为了释放而先分配。
- **零分配热路径与线程卫生：** 共享 `NodePath(Option<Rc<str>>)`（为空时零分配），通过 `TextFlags::SELECTABLE_CURSOR` 合成可选择的光标，而不是分配 `Rc<Handlers>`（保留 `!t.selectable` 的跳过检查），绝不在持有操作系统堆锁（`HeapLock`/`HeapWalk`）时在 Rust 堆上分配，并把延迟的原生任务调度到 `task::spawn_after` 上，而不是把 8 MiB 的线程池线程停放在 `sleep` 中。
- **三级回收节奏（`crates/rune/src/window/state/rest.rs`）：** 遵守 `TrimUnused`（持续活跃绘制 30 s——软回收、把安静的 `Uploads` 从 `Shadow -> Hashes` 降级、保留热切换缓存、`ShaderModule`、DX12 `shader_cache` 和 `VkPipelineCache`）、`GiveBackUnused`（空闲 10 s / 低内存 1 s——驱逐冷缓存、刷新/释放 `wgpu::PipelineCache`、运行 `App::on_rest`、收缩交换/暂存缓冲区），以及 `GiveBackAll` / `release_hidden`（丢弃 GPU 目标和 CPU 后备存储，同时保留 ID、焦点、滚动和定时器）。在无窗口启动（`opens_at_launch()`）时跳过 `prewarm_gpu()`，让 `MemoCache` 的 `has_pixels` 与 `has_surface` 保持分离，并限制 `rune-staging` 的 normal/oversized 环。
- **文本与字体（`rune-text`）：** 在锁之外通过 `blobs::load_blob` + `register_fonts(blob, None)` + `FamilyAliases` 对磁盘系统字体做 mmap。复用第一方的 `BrokenParagraph` 缓冲区（原地 `rebreak_into`、`TrackedEngineScratch` 的 4 次提交静默重置），在对 `text_epoch` 做快照之前调用 `sync_external_fonts()`，在跳过保留文本的提交期间，**在 `end_commit()` 之前**调用 `touch_kept_layouts()`（绝不能在 `end_commit()` 与 `rest()` 之间），并保持 `AtlasBacking::Gpu` / 非 Apple 的 `OutlineBacking::Gpu`。
- **GPU 通用：** 让 `GpuMemoryPolicy::MemoryUsage` 默认的 `GpuOnly` 块保持在 `4..8 MiB`，把 `"last frame"` 的部分损坏区域分配推迟到连续 2 个部分帧之后，在空闲的 `give_back()`/`clear_for_park()` 和启动后稳定（settle）时丢弃 `wgpu::ShaderModule`（在活跃的 `trim_unused()` 期间保持它们为热，并且绝不在 `take_pinned()`/`wait_pinned()` 内部丢弃，否则会迫使启动时的 `effect_warm` 重新编译 uber shader），在互斥锁之外丢弃 GPU/COM 句柄，并在 `Drop` 时先于 `wgpu::Device` 汇合（join）后台编译器/缓存工作线程。
- **Metal（Apple Silicon）：** 在稳定帧上避免 `MTLBlitCommandEncoder`——它会保留一块未映射的约 42–135 MiB AGX blit 池（在 `RUNE_GPU_LOG=1` 下为每个 blit 打上 `reason: &'static str` 标签；把恢复/拷贝路由到 `textureLoad`）。在真实的 Apple Silicon 上（不是 `Apple Paravirtual`），对被采样的纹理和 `R8Unorm` Windfoil 图集使用 `MTLStorageMode::Shared`（`replaceRegion`），同时保持颜色渲染目标为 `Private`，并让 `Renderer::outline_texture` 不带 `COPY_SRC`；在所有刷新率（包括 60 Hz）下，保持 macOS 主窗口为 3 个 drawable（`desired_maximum_frame_latency = 2`，在启动时通过 `LaunchDrawables` 限制为 2）——绝不要把 60 Hz 主窗口默认设为 2 个 drawable（会让 `nextDrawable()` 停顿 11–14 ms 而降到 30 Hz；见 `docs/memory.md`；辅助窗口仍保留显式的 `.frame_latency(1)`）——并设置 `framebufferOnly = true`（AFBC），再按 SDR（4 B/px）与 HDR（8 B/px）缩放图层预算。
- **DX12（Windows）：** 保持主机可见缓冲区（`CpuToGpu`/`GpuToCpu`）为 committed（不经 `gpu-allocator`），把采样器堆限制在 2,048，在空闲的 `give_back()`/`clear_for_park()` 和启动后稳定时清除 `dx12::Device::shader_cache`（在活跃的 `trim_unused()` 期间保持其为热），惰性地打开 `ID3D12GraphicsCommandList`（NVIDIA 即使对空列表，每次 `Reset()` 也要收取约 192 KiB），在 NVIDIA（`0x10DE`）上保持 `AllocatorTrimState` 禁用，并且绝不对未触碰过的 WDDM 影子区间执行 `ReadProcessMemory`。
- **Vulkan（Linux/Android）：** 仅当支持 Vulkan 1.1+ 或 `VK_KHR_dedicated_allocation` 时，才为 `>= 256 KiB` 的主机可见缓冲区使用专用分配（保持远低于 `maxMemoryAllocationCount`，防止 `gpu-allocator` 反向扫描导致 slab 被钉住），在收缩时重建膨胀的 `TRANSIENT` 命令池，默认跳过 Linux 专有 NVIDIA（`0x10DE`）的 `VkPipelineCache`（约 12.4 MiB 的冗余映射），并且仅在 `give_back()`/`clear_for_park()` 时释放 `wgpu::PipelineCache`。
- **遥测（`Gauge::heap` 与 `MemoryDomain`）：** 用 `procwatch::Gauge::heap` + `Lease` 上报 Rust 堆的引擎缓存（绝不对 Rust 堆字节使用 `Gauge::new`——`Gauge::new` 用于外部/堆外内存，会使 `Snapshot::unaccounted()` 失真），只统计 Rust 堆，对共享的 `Arc`/`Rc` 只去重计一次，保持滚动/焦点为 `O(1)`，用 `procwatch::gauges_enabled()` 把遍历/全局断言关起来，并保持 `MemoryDomain`（`GpuLogical` 与 `CpuHeap`）严格分离，`residency_tracking_enabled` 默认关闭。
- **合并前的内存与性能检查：** 运行 `scripts/file-size.sh`、`cargo check-wasm`，以及你所改动的 crate 或后端相关的 `size_of` / `Gauge::heap` / 子系统测试；核实 `Cold<T>` 的 `get_mut_if_some()` 守护、`trim_unused()`/`rest()`/工作线程汇合的拆除流程，以及被改动子系统在 `docs/memory.md` 中的不变量。

## Rust 最佳实践

完整的模式、边界情况以及前后对比示例见 [`docs/rust-best-practices.md`](docs/rust-best-practices.md)。在日常 Rust 代码中：

- **代码生成与外提（outlining）：** 把泛型的公开 builder（`impl Into<...>`、`AsRef<...>`）委托给非泛型的 `*_inner` 函数，擦除带分块缓冲的 I/O sink（`&mut dyn Read`/`Write`），用 `#[cold] #[inline(never)]` 外提慢路径/错误路径，对大的冷子 future 使用 `Box::pin`，并在索引/不变量辅助函数上添加 `#[track_caller]`。
- **布局、所有权与集合：** 对冷的 `*Error` 载荷和倾斜的 `enum` 变体装箱，并配以 `#[cfg(target_pointer_width = "64")]` 的 `size_of` 锁；把不可变的尾部冻结为 `Box<str>`/`Box<[T]>`/`Arc<str>`/`Arc<[T]>`；通过 `clone_from`/`clone_into`（配合 `shrink_to` 迟滞）和 `mem::take` 复用容量；把可选索引打包进 `Option<NonZeroU32>`；使用 `_else` 惰性组合子、`Vec::retain`，并用 `VecDeque::pop_front` 代替 `Vec::remove(0)`。
- **字符串、UTF-8 与 Serde：** 在热点导出器中绕开 `format!`（`push_str` + `Display` 适配器；使用 `write!(...).ok()`，绝不用 `let _ = write!`），添加 `is_ascii()` / `eq_ignore_ascii_case` 快速路径同时保持 Unicode 一致，对干净的单次扫描输入返回 `Cow::Borrowed`，用 `split_once`/迭代器而不是 `.split().collect::<Vec<_>>()`，并通过 `serde_json::to_writer` + `BufWriter`（`flush()?`）和 `T::deserialize(&val)` 流式处理 JSON。
- **算法与数据平面：** 用占优的子切片和 `chunks_exact` 消除内层边界检查，分批有界地排空通道，把循环不变的 `if` 提到 `for` 循环之上，在可信的内部键上使用 `FxHashMap` + 单次探测的 `entry`（+ 1 槽前置缓存），仅在确定性的全序键上优先使用 `sort_unstable*` / `select_nth_unstable*`，用 `x * x` 替换 `powi(2)`/`powf(2.0)`，用 `[u8; 256]` 查找表替换字节分支链，并把不可变的启动标志缓存在 `LazyLock`/`OnceLock` 中（绝不用被测试修改的环境变量）。
- **并发与文件系统 I/O：** 在 `match`/`if let`/`while let` 之前，把 `.lock()`/`.read()`/`.write()` 的提取绑定在独立的 `let` 中，在锁之外释放已退役的分配并执行 I/O，用 Reserve-First / 展开安全（unwind-safe）的守卫隔离热点原子变量（`#[repr(align(64))]`），使用 `DirEntry::file_type()`，并在打开不受信任的文件时避免 TOCTOU 竞争（Unix 上用 `O_NOFOLLOW | O_NONBLOCK`，Windows 上用 `FILE_FLAG_OPEN_REPARSE_POINT`）。
- **Unsafe 与严格 provenance：** 用 `.addr()`、`with_addr`、`ptr::without_provenance*`、`ptr::with_exposed_provenance*` 以及 `ptr::from_ref`/`from_mut` 取代 `as` 的指针-整数转换；用 `&raw const`/`&raw mut` 投影未初始化/有别名的字段；向 FFI 传递整个切片的 `.as_ptr()`（绝不用 `&slice[i]`），对字节流使用 `read_unaligned`，并优先使用带类型的 `objc2` 绑定而不是原始 `msg_send!`。让 Win32 `lParam` 缓冲区保持原始（`ptr::with_exposed_provenance{,_mut}` 加上原始的 place 读写）；CI 的 `win32-lparam-casts` 任务会对 `platform/win32/`、`window/win32/` 和 `platform/ime/` 的生产文件运行 `node scripts/check-win32-lparam-casts.mjs`。

## 本仓库是公开的

推送的所有内容都会永久留在公开历史中。提交之前，运行 `git diff --cached | rg -n '/Users/|/private/var/|\.ts\.net|ses_[A-Za-z0-9]{20}'`，并确保以下内容不出现在其中：

- 密钥、令牌和凭据文件的内容；
- 主目录和临时路径、机器名和 tailnet 主机名。写仓库相对路径，并在测试中使用 `host.example.ts.net`；
- 会话 ID、聊天或 Slack 链接，以及来自私有会话、聊天或通话的引用；
- 与队友的计划、观点或内部讨论挂钩的队友姓名，以及私有仓库或分支；
- 对内部指南和规则的引用或出处。按代码本身的方式说明它做什么、为什么这么做；
- 智能体交接笔记（`REVIEW-TO-PARENT.md` 及类似文件）、原始证据、日志和基准测试转储；
- 没有任何东西链接到的生成视频和条带图。提交文档所展示的静态图。
