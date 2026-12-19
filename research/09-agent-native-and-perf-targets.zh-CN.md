# Rune 的智能体原生工具与性能目标

> 本文为 [09-agent-native-and-perf-targets.md](09-agent-native-and-perf-targets.md) 的中文翻译，内容以英文原文为准。

调研日期：2026-10-21。读者：Kit 与 Rune 架构团队。本报告支撑两项决策：首批工具接口怎么定，以及哪些工作负载应当用来定义“快”。下文所有 Rune 接口与预算都是提案，不是已实现的功能，也不是实测结果。

## 摘要

- 把场景运行器、检查器协议、时钟和 trace schema 作为框架最初架构的一部分。等应用已经存在再补，确定性验证会难得多。
- 给智能体稳定的语义 ID、小而精的树查询、计算后的几何信息、呈现值、源码位置和结构化错误。只有截图，说明不了是哪个约束、状态更新或动画导致了失败。
- 正确性用确定性的离屏渲染，性能用专用设备。虚拟时间可以证明弹簧动画的连续性，却证明不了 GPU 是否按时呈现了各帧。
- 复用 Scrawl 的 motion-trace JSONL 格式、Scrawl 的具名场景 lab、布局 linter 的不变量检查，以及 knobs 的远程参数描述符。内部另留一份更丰富的 trace，免得兼容格式束缚渲染器。
- 已发布的启动、内存和体积对比，只有附上测量边界才有用。一个被广泛引用的工具包基准测试测的是容器内存而非进程 RSS，其依赖体积是 Docker 镜像的增量。
- 目前对小型 Rust 应用的测量显示，GPUI、egui、Iced、Slint 和 Tauri 的 strip 后可执行文件大致在 4–14 MiB 之间。这些都是在同一台 Mac 上的小型待办应用，不是通用的 hello-world 基线。
- 初期 Mac 目标定为：全新进程首次呈现 p95 ≤200 ms，空闲 hello 应用进程 RSS ≤50 MiB，strip 后的 arm64 hello 可执行文件 ≤5 MiB。这些是拟定的工程预算，并不表示每个平台现在都能达到。
- 在 120 Hz 下，用一个定义明确的工作负载对照 8.333 ms 的呈现时机来把关。先从 1,000 个低成本动画 quad、一个单独规定的特效场景和一百万行虚拟化行开始。含糊的“动画图层数量”不是有用的基准测试。
- 物理输入到光子（input-to-photon）在专用夹具上测，事件到呈现（event-to-presentation）在常规设备 CI 里测。两个指标分开放。已发布的延迟排名会随合成器配置、刷新率和测量方法而变。
- <300 ms 的重载目标起步应覆盖保留状态的 UI、样式、资源和调参编辑。普通的 Rust 代码改动需要自己的重新构建预算和明确的状态迁移行为。

## A. 构建智能体可检查、可回放的接口

### A1. 确定性需要一份完整的执行契约

Playwright 明确警告，截图会因 OS、浏览器版本、硬件、电源设置和无头模式而不同。它的截图断言会先等到两张截图一致再比较，但这只是稳定化的启发式做法，并不保证确定性。其默认感知阈值是 0.2。[Playwright visual comparisons](https://playwright.dev/docs/test-snapshots)

Flutter 的 golden 匹配器记录了默认的 Ahem 测试字体，并警告字体在不同平台和 Flutter 版本间可能渲染不同。Point-Free 的 Swift 快照库同样要求图像参考对比使用同一个模拟器。这些都是固定渲染环境、并在像素之外保留语义快照的理由。[Flutter goldens](https://api.flutter.dev/flutter/flutter_test/matchesGoldenFile.html)、[Swift SnapshotTesting](https://github.com/pointfreeco/swift-snapshot-testing)

**拟定契约：** 每个回放产物都记录框架修订、场景修订、渲染器/后端、OS 镜像、GPU/驱动、逻辑视口、像素缩放、输出色彩空间、字体与资源的哈希、区域设置、文本方向、种子、时钟策略和夹具版本。字体回退要显式固定。字体不可用时应让夹具失败，而不是悄悄改变换行。

这些输入通过注入的服务来控制：

| 输入 | 确定性场景中的行为 | 真实设备上的行为 |
|---|---|---|
| 单调时钟、定时器、动画 tick | 一个手动推进的时钟 | 宿主的单调时间，并记录显示截止时间 |
| 墙钟、随机值、ID | 固定的墙钟 epoch 与带种子的生成器 | 真实服务；适用时记录种子 |
| 网络、文件、权限、剪贴板 | 具名的夹具响应与有序的完成事件 | 平台集成测试套件 |
| 异步完成 | 回放调度器释放已记录的完成事件 | 普通执行器；记录事件顺序 |
| 字体与图像 | 固定的字节；显式的解码/上传就绪 | 同样的资源，真实的上传耗时 |
| 窗口与环境 | 固定的尺寸、缩放、外观、边距、区域设置 | 物理显示器与当前设备配置 |
| 输入 | 带时间戳的事件，经过正常的命中测试/派发 | OS 投递的事件与真实的触摸/HID 夹具 |

“空闲”必须表示所请求帧相关的待处理工作都已完成，不能表示“无限等待所有任务”，因为应用里可能有轮询、光标和永不停止的动画。暴露带有限期的 `settle`，并附上剩余工作的诊断列表。另外暴露一个精确时间点的渲染，它有意允许动画仍在进行。

使用两条像素通道：

1. **规范正确性：** 固定的离屏后端与环境；可重复时用精确哈希。失败时保存期望图、实际图、差异图、语义树和布局树。
2. **平台保真度：** 真实的 Metal/WebGPU/其他后端，基线单独设键。只允许有明确理由的区域容差，并带有变化像素数和边缘限制。字体或平台的变化需要单独审查基线。

Skia Gold 的已接受图像哈希与配置维度是一个有用的模型。它既支持多张已接受的精确图像，也支持模糊/Sobel 匹配。宽松的模糊阈值会掩盖真实的损坏，所以不应作为对不确定性测试的默认应对。[Chromium GPU pixel tests with Gold](https://chromium.googlesource.com/chromium/src/+/main/docs/gpu/gpu_pixel_testing_with_gold.md)

软件渲染器（如果 Rune 有的话）会是有用的规范通道，但不能替代对实际发布的 GPU 渲染器的测试。在评估维护成本之前，不要为了拿到截图就承诺做第二个渲染器。

### A2. 检查器既要回答形状，也要回答原因

几个现有工具各提供了互补的部分：

| 系统 | 有用的机制 | 局限或教训 |
|---|---|---|
| Flutter Inspector | 创建位置、widget/渲染对象检查、约束与布局探查 | Rune 既需要逻辑所有权，也需要渲染/布局对象，不能假装一棵树就能解释一切 |
| Dart VM service | 基于 WebSocket 的带版本 JSON-RPC 2.0、订阅、对象 ID、服务扩展 | 要把 ID 的生命周期、版本协商和流丢失明确下来 |
| Chrome DevTools Protocol | DOM 快照、计算后的 CSS、完整的无障碍树、输入派发、动画控制、虚拟时间 | 取一个自洽的子集；实现整个 Web 协议会引入无关的语义 |
| React DevTools | 紧凑的树操作消息与属性的按需检查 | 避免每帧序列化每个节点的每个属性 |
| SwiftUI/Xcode | SwiftUI/UIKit 混合层级检查；失效诊断 | `_printChanges` 只用于调试，是尽力而为的解释，不是稳定的机器协议 |
| Dioxus devtools | 用文件/行/列/下标构成的源码 key；打补丁前检查构建/PID | 有用的补丁来源信息；不要把它的传输层误当成完整的几何检查器 |

来源：[Flutter Inspector](https://docs.flutter.dev/tools/devtools/inspector)、[Dart VM service specification](https://raw.githubusercontent.com/dart-lang/sdk/main/runtime/vm/service/service.md)、[CDP schema](https://raw.githubusercontent.com/ChromeDevTools/devtools-protocol/master/json/browser_protocol.json)、[React DevTools architecture](https://github.com/facebook/react/blob/main/packages/react-devtools/OVERVIEW.md)、[SwiftUI performance](https://developer.apple.com/videos/play/wwdc2023/10160/)、[Xcode hierarchy debugging](https://developer.apple.com/videos/play/wwdc2019/412/)、[Dioxus devtools source](https://raw.githubusercontent.com/DioxusLabs/dioxus/main/packages/devtools/src/lib.rs)。

**拟定节点记录：** 应用定义的稳定 key、限定于某一代的运行时 ID、角色/名称/状态、逻辑父节点、布局父节点、渲染父节点、源码位置、模型/布局/呈现边界、有效裁剪、变换、不透明度、z 序、是否可参与命中测试、焦点、所属状态依赖、最近一次失效原因，以及进行中的动画。计算开销大的属性应按需延迟请求。

坐标系要显式区分：逻辑点与设备像素；局部、窗口与屏幕边界；变换前与变换后；几何与可见的被裁剪几何。模型矩形可能是对的，而它的呈现矩形却发生跳变，或有效不透明度变成了零。

为智能体实际会问的问题加上查询：

- 这个节点为什么不可见、点不到、被裁剪，或跑出了父节点？
- 是哪一组约束决定了它的宽度，又是哪个祖先提供了这个约束？
- 是什么让这棵子树失效，随后又跑了多少次布局/绘制 pass？
- 哪个节点收到了这次输入，预期的节点为什么在命中测试中落选？
- 是哪次状态读取让这个组件保持订阅，最后一次写入又是什么？
- 哪个动画拥有这个呈现属性，它重定向时发生了什么？

常规自动化使用无障碍的角色/名称/状态查询。Playwright 的 ARIA 快照展示了一份有用的语义契约可以多么紧凑。对重复或无名的对象保留显式的测试 ID，对虚拟化集合保留稳定的条目 key。不要把数组下标当作列表标识。[Playwright ARIA snapshots](https://playwright.dev/docs/aria-snapshots)

### A3. 一个小型的带版本协议，可同时服务 CLI 和可视化检查器

下面的 API 是拟定的设计草图，并不描述现有的 Rune 工具。使用 JSON-RPC 2.0，配合生成的 Rust 类型和 JSON Schema；对派生出的场景运行器暴露 stdio，对运行中的开发应用暴露需显式启用的本地 socket/WebSocket。正常的发布构建里不带任何监听中的检查器。

| 域 | 初始方法 | 重要语义 |
|---|---|---|
| Session | `hello`, `capabilities`, `subscribe` | 协议/schema 版本、构建 ID、场景 epoch、支持的操作 |
| Scene | `list`, `load`, `reset`, `settle` | 具名夹具、带种子的重置、有界的完成、重置时开启新 epoch |
| Tree | `query`, `snapshot`, `inspect`, `explain` | 角色/key 选择器、深度限制、按需属性、失效原因 |
| Input | `pointer`, `key`, `text`, `scroll`, `touch` | 时间戳、指针标识、坐标空间、已派发/已处理的帧 ID |
| Clock | `pause`, `advance`, `seek`, `setRate` | 单调推进；向后 seek 是重置并重放，而不是反向运算物理 |
| Capture | `image`, `semantics`, `layout` | 在同一个帧 ID 上捕获这三者；显式的 GPU 完成/回读 |
| Animation | `list`, `inspect`, `retarget` | 位置、速度、目标、duration/bounce、生命周期、属性所有权 |
| Trace | `start`, `stop`, `status` | 所选通道、有界缓冲区、丢弃事件计数、捕获开销 |
| Tune | `list`, `set`, `setBatch`, `reset` | 带类型的描述符、原子的批量修订、已应用的帧 ID |

请求示例与精简后的响应：

```json
{"jsonrpc":"2.0","id":17,"method":"Tree.inspect","params":{"selector":{"key":"composer.send"},"epoch":4,"fields":["source","layout","presentation","hitTest"]}}
```

```json
{"jsonrpc":"2.0","id":17,"result":{"epoch":4,"frame":73,"node":"4:208","key":"composer.send","source":{"file":"src/composer.rs","line":82},"layout":{"space":"window-points","rect":[280,640,44,44]},"presentation":{"rect":[280,648,44,44],"opacity":1},"hitTest":{"eligible":false,"reason":"covered","by":"4:219"}}}
```

节点 ID 在节点被移除或 epoch 变化时失效。过期的选择会返回结构化的 `StaleNode` 错误，带上观察到的与当前的 epoch；它绝不能解析到新复用的分配上。变更请求带上预期的场景/构建修订。流式记录带序列号，以便客户端在出现缺口后请求新的快照。大体积的捕获返回产物句柄，而不是把几 MB 的 PNG 数据嵌进树消息里。

CLI 是同一协议的薄客户端：

```sh
# Proposed commands, not runnable today.
rune scene list --json
rune scene run composer/send --seed 7 --clock manual --headless --out run/
rune inspect --key composer.send --fields layout,presentation,source --json
rune input pointer --phase down --x 300 --y 660 --at-ms 200
rune clock advance --ms 8.333333
rune capture --frame current --image --layout --semantics --out frame/
rune trace stop --formats native,motion-trace,perfetto --out run/
```

stdout 输出稳定的机器可读内容，诊断信息走 stderr，退出状态要有意义，请求要有界。`text` 注入应与物理按键事件和 IME 组合输入分开，免得智能体因为直接改了模型就误称覆盖了键盘/IME。语义激活对功能测试有用，但它既不会走到指针路由，也无法确定延迟。

### A4. 具名场景应当用假的外部服务回放真实的 UI

Scrawl 已有一个很好的本地范例：`scrawl lab pill <scene>` 用假装的录音回放具名的胶囊状态，没有麦克风/采集/摄取的副作用。该 lab 支持时间缩放和逐帧 motion trace；调参值在 250 ms 内重载。这比一堆静止组件的陈列强得多，因为它驱动的是应用实际使用的过渡序列。[Scrawl's AGENTS.md](https://github.com/kitlangton/scrawl/blob/main/AGENTS.md)，实现在 `scrawl/src/ui/lab.rs` 和 `scrawl/src/ui/motion.rs`。

Rune 应让每个功能在自己的实现旁边注册场景。场景提供初始状态、夹具服务、稳定 key 和输入脚本。相关时要包含空/加载中/错误状态、长文本、大字号设置、从右到左的布局、键盘外观、打断、快速重复输入、调整大小，以及进入后台/恢复。

拟定的场景清单：

```json
{
  "schema": 1,
  "scene": "composer/send-interrupted",
  "seed": 7,
  "viewport": {"width": 390, "height": 844, "scale": 3},
  "environment": {"locale": "en-US", "appearance": "dark"},
  "fixtures": {"messages": "two-short", "send": "complete-at-800ms"},
  "steps": [
    {"atMs": 0, "input": {"activateKey": "composer.send"}},
    {"atMs": 90, "input": {"activateKey": "composer.cancel"}},
    {"atMs": 120, "capture": ["image", "layout", "semantics"]},
    {"atMs": 500, "assert": {"key": "composer.send", "visible": true}}
  ]
}
```

这个功能性示例用的是语义激活；同级的指针/触摸场景应验证命中测试和手势取消。所有操作都经过与应用相同的派发与动画机制。假的传输层完成一次发送，而不是换成另一套呈现实现。

要记录足够的输入和服务完成数据，才能重放一次失败。仅靠种子随机值，并不能让并发任务调度可复现。对于确定性测试，重放有序的外部完成事件；要检测真实世界的竞态，则另跑调度/模糊测试。

### A5. 时间控制必须保留动画语义

所有弹簧动画、延迟、过渡、手势速度计算和动画生命周期的决策，都应读取同一个注入的单调时钟。墙钟时间和网络截止时间要分开。暂停应冻结动画，但不能意外地让检查器也失去响应。

要在精确时间点、在规则的 60/120 Hz 采样间隔下、以及在不规则间隔下测试过渡。在多个时间点重定向，同时保持当前位置和速度。测试取消、用相同 key 移除再重新插入，以及减弱动效。验证生命周期事件只发生一次，且退出的 surface 会一直保留到它的视觉贡献结束。

不要靠简单地把每个弹簧参数都乘一个系数，或只放慢一部分计时器而不放慢另一部分来实现时间缩放。应推进共享的模拟时钟，并同时报告模拟时间和墙钟时间。要定义动画采用解析求值还是积分，并在整个回放中保持该定义。大幅度的时间跳变必须有明确的事件处理行为。

CDP 的 `Emulation.setVirtualTimePolicy` 以及 `Animation.seekAnimations`/`setPaused`/`setPlaybackRate`，说明了把调度控制和动画控制分开的价值。Rune 同时掌握这两者，因此可以提供更一致的时钟。[CDP schema](https://raw.githubusercontent.com/ChromeDevTools/devtools-protocol/master/json/browser_protocol.json)

### A6. 复用 Kit 的 trace 工具，同时不破坏计时测量

#### Scrawl 的 motion-trace JSONL 是最初的交换格式

当前的写入器有一个头部，包含 `type`、`launch`、`width`、`height`、`hz`、`scale`、`wall`，以及可选的 `platform`、`clock`、`units`、`sampleHz`。帧记录用到的字段包括 `t`、`n`、`sc`、`ct`、`m`、`e`、`g`、`cm`、`c`、`cg`、`tx`、`tf`、`k`、`bg`、`s` 和 `ev`。`t` 的单位是毫秒；`ct` 的单位是秒。元数据条目形如 `{id,cls,nm,view,host,ax,pv}`，几何条目以 `[id,x,y,w,h,opacity,radius,flags]` 开头，后面可以跟可见矩形的值。写入器把几何值舍入到 0.01，把不透明度舍入到 0.001。来源：内部动效 linter 的写入器、运行发现逻辑和 README。

一个重要的兼容性细节：虚拟扫描有意使用 `hz:60` 和 `sc:60*dt`。因此 120 Hz 的虚拟采样用的是 `sc:0.5`，采样频率另行表示。不要在适配器里设 `hz:120`，从而悄悄改变动效 linter 的归一化假设。要对照真实的写入器输出和解析器夹具来验证适配器。

导出稳定的节点 ID、呈现矩形、有效不透明度、可见裁剪、标量通道和过渡事件。在受支持时包含模糊、遮罩进度、弹簧位置/速度，以及所有权/门控的通道。Rune 原生 trace 里保留完整精度的值，因为舍入后的 motion-trace 几何不适合某些数值连续性检查。

#### 内部布局 linter 提供了有用的失败模型

内部布局 linter 会报告共线的差一点没对齐、裁剪、溢出和图标偏离中心。它的候选修复模式一次只应用一个改动、重新测量，并拒绝会破坏此前已满足的不变量的改动。它的作用域隔离避免把某个变换后的设备舞台内部坐标与无关的页面外壳相比较。（布局 linter 的 README。）

对 Rune 来说，要暴露几何信息，让等价的规则可以直接在布局快照上运行。返回带符号的差值、节点 key、相关祖先、源码位置和被违反的不变量。不要自动“修复”刻意的不对称。让场景自行声明对齐组、允许的重叠、有意的溢出和点击目标约束。

#### 动效检查器提供呈现层面的证据

一份私有 iOS 客户端的工具文档是从 Git 历史（修订 `632aea45`）里找回来的，因为当前检出里已经没有它。其中动效检查器的文档描述了对呈现几何、不透明度、变换、模糊、遮罩、Core Animation 弹簧、源码位置和可调 key 的捕获。它报告每帧约 0.8–2 ms 的捕获开销，序列化推迟到捕获停止之后。这些是历史上的工具观察，并非 Rune 的开销目标。

据报告，该工具抓到过的失败包括重复的形变 surface、不透明度交接时的空隙、图层过早回收、几何跳变和叠加的模糊过度绘制。这些情形都应成为 Rune 中具名的回归场景。连续性检查除了矩形，还需要属性所有权和生命周期数据；否则，一次有意的退出看起来会像瞬移，而缺失的 surface 可能直接从采样集中消失。

#### Knobs 提供调参接口

Knobs 的远程描述符协议支持带类型的值、带 `{duration,bounce}` 的弹簧描述符、单个与批量的设置器，以及不回显的入站同步。通过 `Tune.*` 暴露同样的描述符词汇；确认已应用的修订/帧，让智能体知道哪次捕获包含了它的改动。让调参 key 与源码声明和活动动画 ID 保持关联。（[knobs README](https://github.com/kitlangton/knobs#readme)，远程控制一节。）

#### 把正确性捕获与性能捕获分开

内部动效 linter 警告说，遍历所有图层可能每帧增加数毫秒，display-link 探测抓不到渲染服务器/GPU 的延迟，而模拟器上的卡顿（hitch）结果只具相对意义。一个 2 ms 的观察者会吃掉 120 Hz 预算的 24%。（动效 linter 的 README。）

提供三种模式：

| 模式 | 数据 | 用途 |
|---|---|---|
| 完整确定性 | 每个节点/属性、精确状态、输入，按需截图 | 正确性与解释；不做速度结论 |
| 低开销实时 | CPU span、GPU 时间戳、帧 ID、呈现反馈、计数器、所选动画 | 性能门槛；记录开销和丢弃的数据 |
| 聚焦诊断 | 所选子树/图层与可选截图 | 解释一次已知的卡顿；与低开销运行对比 |

在平台提供的范围内，记录输入到达 → 派发 → 状态变更 → 布局 → 绘制编码 → 提交 → GPU 执行 → 实际呈现。要保留时钟域和校准不确定性。GPU 完成不等于呈现，显示回调也不能证明所提交的帧确实可见。

详细时间线首选 Perfetto TrackEvent protobuf；可选地导出 Chrome trace JSON 以便轻松查看。Chrome JSON 有嵌套限制，并不是不受约束的事件格式。Tracy 是一款有用的可选实时性能剖析器，可剖析 CPU/GPU/分配/锁，但应集成它的客户端，而不要承诺一个凭空设想的通用 `.tracy` 导出器。[Perfetto formats](https://perfetto.dev/docs/getting-started/other-formats)、[conversion guidance](https://perfetto.dev/docs/getting-started/converting)、[Tracy](https://github.com/wolfpld/tracy)

### A7. Rust API 应让智能体的常见错误难以写出

Zed 自己的贡献者指南记录了这些问题：在嵌套闭包里错误地借用上下文、嵌套更新导致 panic、任务/订阅被丢弃、变更后漏了通知，以及误用测试时钟。这些都是成熟 Rust UI 代码库里的具体失败模式。Dioxus 则记录了 signal 借用跨越 `await` 时的运行时借用 panic，以及所有者已被释放的句柄。[Zed contributor rules](https://raw.githubusercontent.com/zed-industries/zed/main/.rules)、[Dioxus signals](https://dioxuslabs.com/learn/0.7/essentials/basics/signals/)

| 失败模式 | Rune 的拟定对策 |
|---|---|
| 状态变化后没有重绘 | 更新在带类型的事务内自动失效；暴露依赖图 |
| 运行时借用跨 `await` 持有 | 异步任务 API 接收拥有所有权的输入快照并返回一条消息；UI 变更留在 UI 执行器上 |
| 实体的重入式变更 | 把更新排入队列，或返回带有两处调用点的结构化诊断；避免隐藏的嵌套借用 |
| 任务/订阅被丢弃 | 显式的、以所有者为作用域的任务和订阅，取消原因可见，并可选地有意分离 |
| 组件移除后的过期回调 | 带代数检查的弱引用目标；取消与所有者的生命周期绑定 |
| 列表重排导致状态或动效被重置 | 有状态的虚拟化必须提供稳定的条目 key；重复 key 诊断 |
| 布局依赖隐藏的上下文 | 具名约束和计算得出的来源信息可通过检查器获得 |
| 把模型边界误当成可见边界 | 在类型和协议中把模型/布局/呈现/可见几何分开 |
| 对热重载的错误假设 | 能力报告说明哪些编辑会打补丁、迁移或重启；补丁失败时保留旧的可运行应用 |
| 示例使用了不同的框架版本 | 带版本的文档、能编译的小示例、生成的 API schema、指向已安装版本的诊断链接 |

宁可用小而明确的操作和带类型的 ID，也不要让层层泛型的 builder 类型出现在每条错误信息里。引擎的复杂性要藏在模块后面。一条有用的编译器/运行时错误应指明操作、预期的所有者/线程/epoch、实际值、源码位置和可能的修复办法。别让智能体为了发现一个已过期的节点，去逆向一份 200 行的泛型不匹配报错。

2026 年的生态实验提供了更多针对智能体的观察：智能体不得不去查阅 vendored 的源码，因为示例/文档与已安装的版本对不上；一个受 feature 门控的 Iced 计时器给出了没用的缺少函数的报错；webview 的拖拽默认行为吞掉了本该收到的事件；GPUI 示例只能手写一个受限的文本输入，没有 IME/选区/剪贴板。这些是有记录的实现经验，不是对 LLM 成功率的对照研究。在把智能体写代码视为已解决之前，Rune 应当提供完整的标准文本输入路径和与版本匹配的可执行示例。[Interactive experiment and caveats](https://github.com/GoldStrikeArch/rust-gui-desktop-ecosystem-state/blob/main/report/11-interactive-results.md)

Dioxus 把 RSX/字面量/资源的热重载与 Rust 热补丁以及需要重新构建的改动区分开来。Rune 也应同样明确。“热重载”不能暗示在 <300 ms 内就能处理任意的 Rust 类型布局变更。[Dioxus hot reload](https://dioxuslabs.com/learn/0.7/essentials/ui/hotreload/)

## B. 已发布的测量支撑预算，而不支撑通用排名

### B1. 证据标签与测量边界

这些表格区分了**可复现来源的测量**（已发布的测试工具或原始结果）、**已报告的观察**（有具体配置但复现不完整）、**讲者的说法**和**拟定目标**。来源已发布并不意味着本次调研独立重跑过该基准测试。本报告没有构建任何框架，也没有运行设备上的基准测试。

以下边界要分开：

- 全新进程、缓存冷启动与安装后首次启动。
- 应用入口、窗口创建、首次 GPU 提交、首次呈现和可交互就绪。
- 单进程 RSS、整个应用/进程树 RSS、物理 footprint、GPU 分配和容器内存。
- strip 后的可执行文件、资源、应用包、压缩后的下载包、安装后的运行时，以及系统提供的依赖。
- 软件的事件到屏幕采样、软件的事件到呈现，与物理的输入到光子。
- 平均 fps、CPU 帧耗时、GPU 耗时和错过的呈现时机。

### B2. 启动结果涵盖不同的工作负载和时钟

| 来源与状态 | 工作负载/配置 | 已发布的结果 | 它能说明什么 |
|---|---|---|---|
| Zed 2026 年 3 月的用户测量 | Zed 0.226.5，M2 Pro，macOS 15.5；启动到首帧的日志 | 新窗口/无预热均值 258 ±78 ms；恢复 273 ±51；预热 225 ±18；干净配置/预热 221 ±14 | 一个完整的编辑器可以在数百毫秒内报告首帧。有报告称偶尔出现 1–2 s 的冷启动，但未量化 |
| 2026 年 9 月的 GPUI 讨论，可信度较弱的报告 | M4 Max，5K/144 Hz，10 万行，15 个全新进程 | 中位数/p95：GPUI 152.5/159.6 ms；egui 158.1/165.2；Slint 190.2/252.4；AppKit 155.1/165.8 | 说明小型应用约 200 ms 的预算是可行的；没有链接的原始测试工具，不是缓存冷启动，也不是 hello-world |
| Kalbertodt 2023，可复现的对比 | Ubuntu 20.04，X11/Nvidia，60 Hz 下的 OBS | Tauri ≈380 ms；Iced ≈230 ms；egui ≈280 ms | 较早的、基于屏幕的小型应用观察，依赖平台且按帧量化 |
| IronOxidizer 的原始结果与测试工具 | 容器化的 Linux 工具包样例；五次启动 | Iced 99 ms；egui 175 ms；Tauri 470 ms；Electron 717 ms | 启动测的是容器启动后图像趋于稳定的时间，不是通用的启动到首次呈现指标 |
| Jacob Ras 2023 应用对比 | 猫图应用，iPhone 12 mini，AppLaunch 测量 | SwiftUI 1.441 s；Flutter 1.608 s | 一个具体的移动应用对比；不是 hello-world，也不能与桌面日志直接比较 |

来源：[Zed launch measurements](https://github.com/zed-industries/zed/discussions/51187)、[September GPUI report](https://github.com/zed-industries/zed/discussions/63832)、[2023 Rust GUI comparison](https://lukaskalbertodt.github.io/2023/02/03/tauri-iced-egui-performance-comparison.html)、[IronOxidizer results](https://raw.githubusercontent.com/IronOxidizer/gui-toolkit-benchmarks/main/utils/result.json)、[IronOxidizer harness](https://raw.githubusercontent.com/IronOxidizer/gui-toolkit-benchmarks/main/utils/benchmark.py)、[Flutter/native/KMP app and measurements](https://github.com/jacobras/flutter-vs-native-vs-kmp)。

最后一个来源还报告了 Pixel 4a 上 Android 的中位数：Flutter 634.2 ms，原生 413.1 ms。要留意移动 OS 的启动策略；Mac 上的进程启动目标，不应变成一个没有解释的 iPhone 冷启动承诺。

### B3. 有二进制体积数据；缺少可比的 hello-world 空闲 RSS

2026 年 7 月一项由 AI 辅助的生态研究，发布了在 M4 Pro/24 GiB、macOS 26.5.2、rustc 1.96.1 上对完全相同的小型待办应用的原始测量。这些是披露了做法的有用实验，但独立验证不如有人维护的基准测试套件。下面的换算以 1 MiB = 1,048,576 字节计。[Method/results](https://github.com/GoldStrikeArch/rust-gui-desktop-ecosystem-state/blob/main/report/10-empirical-results.md)、[raw CSV](https://raw.githubusercontent.com/GoldStrikeArch/rust-gui-desktop-ecosystem-state/main/measurements/results-iter1.csv)

| 框架 | strip 后的可执行文件，精确字节数 | MiB | 全量 / 增量构建，秒 | 单独测得的活跃仪表盘最大 RSS |
|---|---:|---:|---:|---:|
| GPUI | 4,467,704 | 4.26 | 56 / 1 | 79 MiB |
| egui | 11,054,344 | 10.54 | 27 / 1 | 109 MiB |
| Iced | 8,885,624 | 8.47 | 22 / 2 | 95 MiB |
| Slint | 13,873,752 | 13.23 | 42 / 4 | 95 MiB |
| Tauri | 6,682,264 | 6.37 | 36 / 10 | 211 MiB，含辅助进程 |

版本分别为 GPUI 0.2.2、egui/eframe 0.35.0、Iced 0.14.0、Slint 1.17.1 和 Tauri 2.11.5。特别是，已发布的 GPUI crate 并不代表 Zed 当前 main 分支上的每一处改动。各 profile 使用框架默认值并配合 `strip -Sx`，而不是完全相同的自定义 LTO 设置。

RSS 一列是在一个不同工作负载（10 Hz 的仪表盘）上、对 30 秒采样取的最大值。该报告明确说明没有保留受控的空闲数据集；webview 辅助进程的归属也只是尽力而为。不要把这些称作空闲 hello-world 数字。构建缓存的 registry 是热的但 target 是干净的；改动一个源文件后的增量测量，并不能证明一次有意义的语义编辑的代价。[Interactive results](https://github.com/GoldStrikeArch/rust-gui-desktop-ecosystem-state/blob/main/report/11-interactive-results.md)

其他被要求对比的框架和较早的对比数据：

| 框架/来源 | 可得的测量 | 为什么它填不上 hello-world 空闲 RSS 的空白 |
|---|---|---|
| Electron，IronOxidizer | 容器内存 192,814 KiB；源码/可执行文件字段 1 KiB；依赖镜像增量 1,327,205 KiB | 那个 1 KiB 的条目不是一个实际发布的 Electron 应用。Docker 镜像增量不是运行时分发体积 |
| Iced，同一测试工具 | 容器内存 47,397 KiB；可执行文件 4,496 KiB | 容器内存包含的不只是进程 RSS |
| egui，同一测试工具 | 容器内存 52,100 KiB；可执行文件 10,597 KiB | 同样的限制；版本/平台与 Mac 表不同 |
| Tauri，同一测试工具 | 容器内存 109,117 KiB；可执行文件 4,918 KiB | 同样的限制，包括 WebKit/运行时的核算 |
| SwiftUI，Jacob Ras 2023 | 经过 thinning 的 iOS 应用 1.7 MB | 真实的猫图应用；系统的 SwiftUI 依赖不随包捆绑 |
| Flutter，同一应用 | 经过 thinning 的 iOS 应用 17.9 MB | 同一应用/平台的对比有意义，但不是纯框架体积 |
| Makepad，2022 年演讲 | 桌面 ZIP ≈1 MB；Web Brotli ≈500 KB；UI 构建 ≈1 ms | 讲者对某个特定演示的说法；ZIP 不是可执行文件体积，构建耗时也不是启动到呈现 |
| Makepad，2025 年 Linux/Nvidia issue | 用户报告空的 release 窗口约 300 MB，且空闲时有 CPU 活动 | 是 bug 报告，不是当前基线；2026 年 9 月关闭时报告了空闲问题的修复和字体的惰性加载 |

来源：[IronOxidizer raw data](https://raw.githubusercontent.com/IronOxidizer/gui-toolkit-benchmarks/main/utils/result.json)、[measurement code](https://raw.githubusercontent.com/IronOxidizer/gui-toolkit-benchmarks/main/utils/benchmark.py)、[SwiftUI/Flutter comparison](https://github.com/jacobras/flutter-vs-native-vs-kmp)、[Makepad talk](https://gitnation.com/contents/makepad-leveraging-rust-wasm-webgl-to-build-amazing-cross-platform-applications)、[Makepad issue #787](https://github.com/makepad/makepad/issues/787)。

IronOxidizer 来源中的关键表达式是 `container.stats()["memory_stats"]["usage"]`。把这个字段改标成 RSS，会造成错误的对比。目前的证据不足以给出 GPUI、egui、Iced、Slint、Tauri、Electron、SwiftUI、Flutter 和 Makepad 在同一设备上、完整且最新的 hello-world 空闲 RSS 排名。

### B4. 输入延迟高度依赖测量方式

Typometer 注入 OS 键盘事件并对像素采样。它测的是一段有用的软件路径，但不包含物理输入设备和显示器扫描输出。摄像机或光电二极管覆盖的则是另一段区间。[Typometer implementation and method](https://github.com/pavelfatin/typometer)

根据 matklad 发布的 CSV 重新计算，每种条件 200 个样本，p95 取最近秩法：

| 应用 / 条件 | 均值 | p95 |
|---|---:|---:|
| VS Code，合成器关闭 | 17.80 ms | 31.22 ms |
| Sublime Text 3，合成器关闭 | 7.04 ms | 8.01 ms |
| VS Code，合成器开启 | 36.97 ms | 49.56 ms |
| Sublime Text 3，合成器开启 | 22.57 ms | 25.77 ms |

[Raw historical CSV](https://gist.githubusercontent.com/matklad/cf9080a2e6c600d05f12263b24e4b12e/raw/data.csv)。这些是较早的软件测量，不是当前的 macOS 或物理输入基准测试。合成器带来的差异大到足以淹没许多框架层面的改进。

其他证据：

- 一项 2022 年的 VS Code 延迟实验报告，在 Windows/60 Hz 下的 Typometer 均值：拟议的 VS Code 构建 17.6 ms，Sublime 34.2 ms，关闭 vsync 的 Electron textarea 16.7 ms。作者讨论了与刷新率相关的下限，最终放弃了这项改动，因为更早的 DOM 更新并不会让浏览器更早渲染。这说明了为什么“Electron 总是有 X ms 延迟”这种说法站不住脚。[VS Code PR #164192](https://github.com/microsoft/vscode/pull/164192)
- 一份说服力较弱的 2026 年用户报告给出 M2 Pro 上的均值：Zed 26.3 ms，Sublime 25.9 ms，VS Code 20.6 ms，p95 分别为 36.8/33.5/31.7 ms。没有原始测试工具，所以只能用作反驳预设排名的反面证据。[User report](https://news.ycombinator.com/item?id=47959402)
- 历史上的 240 fps 摄像机测试报告，VS Code 在 Windows Dell XPS 13 上为 116.7 ms，在 Ubuntu 上为 95.8 ms。240 fps 的摄像机会把观察量化到约 4.17 ms。这些数字不能直接与 Typometer 的数字比较。[Is It Snappy](https://isitsnappy.com/)
- 2025 年 6 月的一个 Flutter issue 在 iPad M3 Pro 上使用 FSR、光电二极管和以 44.1 kHz 采样的 Bela。它报告基础 Swift 均值 67.8 ms（n=151），基础 Flutter 77.2 ms（n=209）。操作语义和应用/网络行为都有影响；这不是适用于所有 iPhone 的框架常数。[Physical touch benchmark](https://github.com/flutter/flutter/issues/170735)
- 近期一个 Flutter 触摸投递的 issue 报告，平滑处理使大约 99% 的数据包延迟了一个 vsync，同时 120 Hz 下的投递离散度约为 0.18–0.21 ms。投递抖动不等于端到端的触摸延迟。[Flutter touch scheduling](https://github.com/flutter/flutter/issues/191199)

**结论：** Rune 合理的目标是输入到达之后额外的调度延迟尽可能小，并在同一设备上与等价的原生控件对照做物理验证。不要仅仅因为渲染能在一个 120 Hz 帧内完成，就承诺物理触摸到光子 <8.33 ms。

### B5. “120 fps”需要确切的场景和实际的呈现数据

不存在站得住脚的通用动画图层数。一千个不透明的平移矩形、一千个重新整形的文本 run 和一千个大面积模糊 surface，是截然不同的 GPU 和 CPU 工作负载。要报告表面积、重叠、裁剪、特效、文本整形、分辨率、缩放，以及每帧有多少内容在变化。

Robius 2024 年 5 月的基准测试为一个重阴影的 iOS 演示提供了源码和 xctrace 脚本。在运行 iOS 17.3 的 iPhone 12/13 上，它报告 Makepad 为 60 fps，而 Flutter/SwiftUI 约为 45 fps。这些都是 60 Hz 设备，且该演示捆绑的字体约 40 MB。它是关于特效工作负载的有用证据，但既不能证明 120 Hz 的承载能力，也不能证明应用体积可以做到最小。[Robius benchmark](https://robius.rs/blog/performance-benchmarking-ios/)

题为“SwiftUI Scroll Performance: The 120FPS Challenge”的文章，其主要测试实际上是在 iPhone 15 Pro 的低电量模式下以 60 Hz 进行的。它的观察有用，但仅凭标题并不是 120 Hz 的测量。[Article and methodology](https://blog.jacobstechtavern.com/p/swiftui-scroll-performance-the-120fps)

在 120 Hz 下，标称间隔是 8.333 ms。帧内工作必须给合成器和 OS 留出余量。要测量观察到的呈现节奏和请求的显示速率，因为 ProMotion 会改变刷新率。仅凭 CPU 回调的节奏，无法判断屏幕是否显示了重复帧。

### B6. 只有显式的虚拟化，才能做到一百万行

LazyLayoutKit 报告了一个百万条目瀑布流的工作负载，运行于 iPhone 14 Pro/A16/iOS 26.5.2 的 Release 构建：实体化 54 个条目、120 fps、p99 帧间隔 8.34 ms，在一次 20 秒的录制中查询耗时约 2 μs。它还报告超过 16.7 ms 的帧数为零。仅凭后一个阈值会漏掉许多 120 Hz 的截止期失败；应使用 p99 和原始呈现证据，而不要把 >16.7 ms 当作 120 Hz 的判据。[LazyLayoutKit](https://github.com/Dave861/LazyLayoutKit)

同一个库还报告了一个密集时间线：p99 为 33–38 ms，17–31% 的帧超过 16.7 ms；在 A16 上，对 10 万个文本条目做第一遍测量约需 3.115 秒。这点很坦诚：已知尺寸的算术，与任意文本的首遍测量，是两个不同的问题。

2026 年 Rust 生态研究中 10 万行的数据网格，在各实现中过滤耗时大约 1.5–6.1 ms，但其中一个实现只实体化了 20 个 Slint 行。无论行数还是过滤耗时，都不能证明百万行的 120 Hz 滚动。[Data-grid results](https://github.com/GoldStrikeArch/rust-gui-desktop-ecosystem-state/blob/main/report/16-data-grid-results.md)

Rune 应当分别对定高的算术索引、带缓存测量值的变高，以及此前未见过的换行文本做基准测试。要求实体化节点数有界、按条目 key 稳定保持焦点/选区、估算值变化时滚动锚定正确，以及跳到末尾时工作量有界。要测试在视口上方插入和删除，而不只是在不可变的行上稳定滚动。

### B7. 大文件处理主要是数据模型和调度问题

Zed 的报告包括：100–300 MB 的日志文件要数秒才能打开，Windows 上一个 43 MB 的 JSON 文件会卡住 30–40 秒。这些是针对具体工作负载的用户观察，不是受控的框架对比。[Large log discussion](https://github.com/zed-industries/zed/discussions/52549)、[JSON stall report](https://github.com/zed-industries/zed/discussions/45861)

一个更有力的一手来源是 Zed 在 2026 年 8 月的改动：把 1 MB 的块直接流式写入它的 rope。对于 Ryzen 5950X/Windows 11 上一个 729 MB 的 SQL 文件，该 PR 报告峰值内存降低约 25%，CPU 降低 28%。发布说明确认这项改动已经上线。[Zed PR #62748](https://github.com/zed-industries/zed/pull/62748)、[Zed 1.17.2](https://zed.dev/releases/stable/1.17.2)

另一份 gpui-component 的报告称，500 MB 文本占用了 3.2–5 GB。那个编辑器组件的存储/分词行为，不应归咎于 GPUI 的渲染器或 Zed。[gpui-component issue #2566](https://github.com/longbridge/gpui-component/issues/2566)

对 Rune 来说，渲染器的约定是：工作量与视口成正比、增量失效、可取消，以及缓存有界。一个 100 MB 编辑器演示还需要流式的文本存储、推迟的语法处理和长行策略。要把演示的文件打开预算与渲染器的帧预算分开。

## C. 拟定目标与自动化测量

### C1. 在把数字称为门槛之前，先固定参考设备

拟定的验证级别是一台配 16 GiB 且已确认 120 Hz 显示模式的 M2 Pro Mac，以及一台 iPhone 14 Pro/A16。这些选择是参考级别，并不表示正好有这些设备可用。要在基准测试清单里固定实际的设备、OS、工具链、渲染器、电源模式、热状态、视口和缩放。如果测试硬件不同，就建立新的基线，而不是给它的结果换个标签。

Mac 参考视口：渲染类工作负载使用 2× 缩放下的 1280×800 逻辑点。iPhone：原生全屏视口/缩放，明确记录。使用没有检查器树遍历或视频录制的 Release 构建。字体和图像资源保持固定。规范的离屏通道在固定的构建工作机上运行；物理验证在专用设备上运行，绝不用开发者桌上的显示器。

以下各表中所有数值都是**拟定的初始预算**。在成为发布承诺之前，它们需要先有首个实现和基线。跨框架的证据支持它们的数量级，但不保证 Rune 能够达到。

### C2. 启动、footprint 与开发预算

| 指标 / 确切的工作负载 | 拟定目标 | 自动化测量 |
|---|---|---|
| Mac hello 应用，全新进程，缓存已预热 | 首次呈现 p50 ≤150 ms，p95 ≤200 ms；可交互 p95 ≤250 ms | 外部启动器为进程创建打时间戳；关联首次实际呈现与成功的输入确认；30 次启动 |
| Mac 重启后的首次启动，已安装 | 在 5 次计划的验证运行中，每次首次呈现 ≤500 ms | 专门的重启流程；保留每个样本。安装器/隔离的首次运行另行处理；5 个样本不足以确定 p95 |
| iPhone hello 应用，应用已终止后的启动 | OS 报告的启动 p95 ≤800 ms；应用入口到首次呈现 p95 ≤250 ms | XCTest/Instruments 加应用 signpost，30 次启动；两个边界都要报告 |
| Mac hello 应用空闲 | 稳定 10 s 后进程树 RSS ≤50 MiB；GPU 分配单独报告 | 在 30 s 内对 RSS 采样，包含辅助进程；有条件时也保留物理 footprint |
| iPhone hello 应用空闲 | 稳定后物理 footprint ≤40 MiB | 设备内存指标；明确 GPU/资源的核算；不要把 footprint 标成 RSS |
| Mac hello 可执行文件 | strip 后的 arm64 ≤5 MiB；已安装的应用/资源 ≤10 MiB | 分别记录可执行文件字节数、应用包字节数、资源、调试符号；列出系统库依赖 |
| iPhone hello 应用体积 | 经过 thinning 的已安装应用 ≤10 MiB，不含可选的内容包 | 发布工作机上的归档/导出体积报告；下载体积另列 |
| 没有周期性应用工作的稳定 UI | 10 s 采样期间，框架动画 tick 和 GPU 提交均为零 | 禁用启动/光标/动画后读取内部计数器；进程 CPU 作为次要的、有噪声的指标报告 |
| 样式/布局/资源/调参重载，Mac 与 USB 连接的 iPhone | 保存文件到呈现 p95 ≤300 ms；状态保留 | 至少 30 次有意义的编辑；为保存、补丁、设备接收、应用、呈现打时间戳；断言状态/焦点/滚动的连续性 |
| 小型示例应用中普通的 Rust 函数体编辑 | 预热后的增量编译/链接/重启 p95 ≤2 s | 编辑一个被使用的函数体，而不只是 `touch`；保留编译器/缓存/链接器版本；明确不在 <300 ms 补丁承诺的范围内 |
| 示例应用全量构建，依赖已缓存 | 在指定的构建工作机上 ≤60 s | 固定作业并发度和缓存状态；这是开发者成本预算，不是运行时基准测试 |

5 MiB 的可执行文件和 200 ms 的首次呈现目标，接近已发布的 GPUI 小型应用区间。空闲内存预算则是在证据空白下刻意设定的目标。移动端的启动与 footprint 预算在参考 iPhone 上实测之前都是暂定的。框架可以在体积与着色器、字体、无障碍或平台支持之间做取舍；可选的内容包不得掩盖 hello 工作负载所需的依赖。

### C3. 帧、列表、文本与延迟预算

对下面每个 120 Hz 场景，在声明的预热之后至少运行 60 秒，并重复五次。目标是 CPU 的 UI 工作 p95 ≤4 ms、GPU 工作 p95 ≤4 ms，同时另行要求错过的呈现时机 <0.1%，且没有由应用造成的 >25 ms 卡顿。CPU 和 GPU 的耗时可能重叠；无论它们的总和还是各自的百分位数，都不能确定呈现结果。要报告完整的间隔直方图和最差的一帧。

| 工作负载 | 定义的内容 | 拟定的附加目标 |
|---|---|---|
| 低成本动画 | 1,000 个 24×24 pt 的圆角 quad，由弹簧独立驱动平移/不透明度，无模糊/阴影/文本重新整形；固定的重叠种子 | 在两台参考设备上都满足 120 Hz 预算；重定向开销单独报告 |
| 特效动画 | 12 张互相重叠的 160×100 pt 卡片，16 pt 模糊半径，渐变边缘遮罩和阴影，固定最多 3 层重叠 | 满足同样的预算；公布确切的特效实现和分辨率。不要外推到 1,000 个模糊图层 |
| 文本/控件场景 | 100 个可见文本行，固定字体和混合 Unicode，选区/光标，固定的工具栏；滚动时不重新整形未变化的 run | 字形预热后满足帧预算；冷字形/上传的测量单独公布 |
| 一百万个定高行 | 生成的数据，32 pt 行高，稳定的 key，有界的预渲染范围（overscan）；快速滑动、反向、跳到末尾、在视口上方变更 | 实体化节点数 O(视口 + overscan)，参考视口内 ≤200 行；列表 CPU p95 ≤1 ms；数据源接入后 ≤100 ms 内首个视口可用 |
| 一百万个变高行 | 缓存的高度，加上对未见过的换行文本行的估算；固定的文本语料 | 稳态下列表 CPU p95 ≤2 ms；不对百万行做急切整形；滚动锚点修正有界；冷测量的开销单独报告 |
| 100 MB 纯文本编辑器演示，Mac | 本地 UTF-8 文件，普通行，语法/搜索推迟 | 文件系统缓存已预热时，首个可用视口 p95 ≤250 ms；完整索引 ≤2 s；增量峰值内存 ≤2.5× 文件字节数加上实测的空编辑器基线 |
| 病态文本 | 100 MB 的单行；格式错误的输入；超长的字素序列 | 保持响应且可取消；报告明确的截断/分块策略；绝不声称适用普通行的耗时 |
| 软件输入到呈现 | 从 OS 事件到达，到某个已标识的变化像素区域被呈现 | 在 120 Hz 下 p95 ≤16.7 ms；派发到提交 p95 ≤4 ms；输入相位随机化，至少 1,000 个样本 |
| 物理键盘到光子，Mac | 专用 HID 触发器和光电二极管，等价的最小文本控件 | 暂定 p95 ≤35 ms；在同一夹具上与原生 AppKit 对比；两种分布都保留 |
| 物理触摸到光子，iPhone | 带插桩的触摸执行器/力触发器和光电二极管；按下时的视觉响应 | 暂定 p95 ≤80 ms，且比等价的原生按下控件最多高出一个 120 Hz 间隔；不要混入抬起操作的耗时 |

物理预算有意比一个帧间隔宽松，因为它们包含了硬件和 OS 的投递。它们是有雄心的验证目标，不是对所有 iPhone 推导出来的结论。拖拽跟随、按下反馈和按钮激活要分别测量。一个在松开时才激活的按钮，可能只因为测试包含了手指停留时间，就显得“更慢”。

统计错过的帧时，要依据显示器的实际速率和平台的呈现反馈推断预期的时机，并给出有文档说明的时间戳容差。不要把每个超过 8.333000 ms 的间隔都叫作错过：时钟量化和刷新率变化是有影响的。反过来，>16.7 ms 的阈值又会漏掉 120 Hz 下单个时机的失败。要记录速率变化，并区分系统降频的显示器与未能交付所请求帧的应用。

### C4. 使用分层的 CI 排期

| 时机 | 门槛 | 产物 |
|---|---|---|
| 每次相关改动 | 确定性场景回放、语义/布局断言、选定的像素 golden、弹簧连续性/生命周期检查 | 场景清单、哈希、输入日志、树差异、motion trace、图像差异 |
| 在专用硬件上，每次渲染器/状态/调度器改动 | 已定义的动画/列表场景；启动的预热进程样本；软件延迟；低开销 trace | 原始样本、分布、呈现时间线、CPU/GPU 计数器、机器清单 |
| 每晚或定期的验证 | 移动端启动、缓存冷启动/重启后启动、物理输入延迟、长时间运行的内存/缓存增长 | 夹具校准、原始传感器数据、全部启动样本、内存时间线 |
| 发布 | 二进制/应用包体积、跨平台渲染检查、无障碍与 IME/设备集成 | 体积明细、平台基线元数据、设备报告 |

绝对预算和成对的基线回归都要用。初始的回归策略：当退化超过 10%，且同时超过该指标特有的噪声下限（例如帧内工作 0.5 ms、启动 10 ms、内存 2 MiB）时报警。这些阈值是策略提案，必须通过反复的基线运行来校准。要在同一台工作机/设备上比较，并尽可能让基线与候选运行交错进行。避免对很小的数值使用统一的百分比门槛。

不采用“重试到变绿”的嘈杂策略：保留第一次失败，检查热状态和后台条件，只在说明理由的情况下重跑。保存样本数、p50/p95/p99、最差值以及置信度/变异性，而不是一个平均分。要分别校准开启与关闭插桩的情形，并报告丢弃的事件。拟定的低开销 trace 预算是观察者开销 p95 <0.2 ms/帧，用成对运行测得。完整树的捕获不做这样的性能承诺。

物理延迟需要硬件。常规 CI 可以自动检查事件到呈现，但没有传感器夹具，就不能诚实地声称做了输入到光子。高速摄像机可以提供偶尔的外部核对，但要说明帧量化；若要自动化地重复取样，校准过的光电二极管/HID 或触摸设备更好。

## 值得借鉴

- Flutter 的与源码关联的布局检查，以及逻辑与渲染概念的分离。
- Dart VM service 的带版本 RPC 与订阅，CDP 显式的输入/时间控制，以及 React DevTools 紧凑的更新与按需的属性读取。
- Playwright 基于角色的选择与可读的语义快照，与像素搭配使用，而不是用它们取代像素。
- Skia Gold 以环境为键的已接受图像，以及显式的基线审查。
- Scrawl 具名且无副作用的场景 lab，以及一个可缩放的动画时钟。
- 动效检查器的呈现属性、属性所有权、源码/可调参数链接，以及延迟序列化。
- 动效 linter 的格式/规则，布局 linter 的感知作用域的不变量，以及 knobs 的 duration/bounce 调参描述符。
- LazyLayoutKit 的有界实体化，以及它公开了性能会退化的工作负载。
- Zed 的流式大文件处理方式，以及把加载、存储和渲染工作清晰分开。

## 应当避免

- 依赖随意 sleep、系统字体回退、网络时序或未指明的 GPU/OS 配置的像素测试。
- 只有截图的“智能体 API”、把指针坐标作为唯一选择器，或每帧都倾倒一份完整的树。
- 在可见的呈现位于别处时，却去读目标/模型值的动画测试。
- 把放慢的/虚拟的动效当作卡顿基准测试，或把显示回调当作已显示的帧来计数。
- 不加限定的“120 fps”“冷启动”“空闲内存”或“二进制体积”说法。
- 把进程退出、编译成功或零发现的 motion trace 当作可见 surface 存在的证明。
- 要求每次变更后都得记得去通知、在异步工作期间持有运行时借用，或悄悄丢弃任务的 API。
- 在没有被证明可行的编译器/运行时策略的情况下，承诺在 <300 ms 内实现任意 Rust 热重载。

## 对 Rune 的建议

在扩充控件目录之前，先构建一个小型的端到端纵向切片：一个文本框与发送/取消的形变、一个虚拟化列表，以及上面两个动画工作负载。给这个切片稳定的标识、注入的时钟、夹具服务、语义/布局/呈现快照、与源码关联的查询，以及一个 motion-trace 适配器。离屏测试与真实的 Mac/iPhone 应用使用同一批注册的场景。

让场景状态、交互派发、布局、呈现和后端提交，在明确的边界上可被观察。这既支持智能体，也能暴露运行时开销发生在哪里。等帧 ID 和时钟变得一致之后，再加入完整的 Perfetto/性能插桩；否则 trace 会暗示出它们并不具备的精度。

优先做 <300 ms、保留状态的 UI 补丁路径，而不是通用的 Rust 热补丁。要尽早在已连接的 iPhone 上验证实际的编辑到呈现，因为序列化、传输、着色器/资源上传和保留的状态都计入这份预算。对不支持的编辑要保留一条清晰的重新构建路径。

被否决的备选方案：

| 备选方案 | 起初否决的理由 |
|---|---|
| 只靠围绕普通应用的截图自动化作为唯一的测试接口 | 无法可靠地控制时间、设定状态种子、解释失败，也看不到不可见/正在退出的 surface |
| 实现整个 CDP | 无关的 Web 兼容面太大；一个小型的生成式协议就能暴露 Rune 的实际模型 |
| 只有供人使用的可视化检查器 | 智能体需要可查询、有界、结构化的操作；GUI 可以作为同一协议的客户端 |
| 始终开启完整的图层 trace | 观察者开销可能吃掉 8.333 ms 帧预算中相当大的一部分 |
| 把启动、内存和 fps 合成一个“框架分数” | 掩盖了工作负载的边界，使回归难以诊断 |
| 为本报告强制新建框架构建 | 已发布的原始体积数据已经回答了大致的量级；没有匹配的基准测试设计就新建构建，只会增加成本而得不到可比的证据 |
| 一个跨平台的像素哈希 | 平台的文本和 GPU 差异会让它变得脆弱，或迫使容差宽到足以漏掉缺陷 |

## 开放问题

1. 哪台确切的 Mac 和 iPhone 可以一直专用于性能验证，实验室又能强制实施哪些显示/电源/热控制？
2. 首个渲染器能否在固定的工作机上产出可重复的离屏 GPU 像素，还是需要为一部分图元准备一条小型的参考光栅化路径？
3. UI 补丁的边界是什么：编译后的场景描述、数据驱动的视图层、动态代码，还是别的表示？这决定了 <300 ms 的承诺包含什么。
4. 哪些平台提供可靠的呈现反馈，又必须在别处报告怎样的代理指标和不确定性？
5. 在开发期间，能保留多少源码/依赖的来源信息，同时不增加每帧分配或失效的开销？
6. 百万行和 100 MB 编辑器这两个工作负载，应作为框架示例发布，还是放进单独的基准测试应用？渲染器不应继承编辑器数据模型的所有职责。
7. 哪个确切的特效场景最能代表 Scrawl 和启动器的玻璃形变，包括模糊采样和柔和遮罩？暂定的 12 卡片基准测试必须被这个真实的工作负载取代或补充。
8. 内部动效 linter 的使用方是否需要为 Rune 的变换/遮罩/速度数据扩展 schema，还是它现有的标量通道不用改动就能承载首个适配器？

## 调研范围与可复现性说明

本报告查看了本地的源码/文档，涉及内部的动效与布局 linter、Scrawl、knobs，以及一个私有 iOS 客户端的历史动效工具；阅读了一手的协议/工具文档；考察了已发布的基准测试结果和测量代码；并重新计算了所引用的 Typometer CSV 的统计量。它没有独立复现外部的性能测量，没有运行发布体积的构建，没有打开 GUI 窗口，也没有对桌面显示器做基准测试。没有消耗可选的构建时间。

指向 `main` 的仓库链接是可变的。在把某个外部数字用作发布门槛之前，要固定它的源码修订，并把测试工具、资源、原始数据和机器清单保留在基准测试产物里。本报告中的本地相对链接指向同级的检出；那份历史上的 iOS 文档需要上面给出的 Git 修订。
