# 06 — 状态/响应式模型，以及作为一等原语的动画

> 本文为 [06-reactivity-animation.md](06-reactivity-animation.md) 的中文翻译，内容以英文原文为准。

调研智能体笔记，2026-10-21。来源随文标注。Kit 自身的代码用 `repo/path:line` 标注。标有 *est.* 的数字是估算值，不是实测。

## 摘要

- **状态方案：由纯视图函数重建的、带 key 的保留式树，配 GPUI 风格的 model 和 Xilem 风格的 handler。** 应用状态存放在 store 持有的带类型 `Model<T>` 中。视图是普通的 `fn(&mut Cx, ..) -> El`。通过 `cx.read` 读取 model 会订阅该视图作用域。handler 运行时拿到 `&mut T`，并在帧与帧之间排队执行，所以不会有 `RefCell` 重入，也没有会被忘记的 `cx.notify()`。输出是类型擦除的 `El` 树，按 key 做 diff。细粒度 signal、GPUI 的每帧重新渲染和即时模式都不作为*主要*模型（见下面的建议）。
- **动画从来不是状态。** 动画值从不经过视图函数。视图只声明*目标*。diff 发现目标变了，就向**渲染线程**发送 `Animate{prop, target, spring}`。该线程持有已呈现的树、属性轨道、滚动物理和拖拽绑定。当一个值在动画时，主线程做的工作是**零**：不重跑视图，不做布局，不做 diff。SwiftUI（attribute graph）、Core Animation（render server）、Compose（延迟到绘制阶段的读取）和 Motion（绕过 React 的 `MotionValue`）都采用了同样的拆分。
- **每个属性都是分段解析轨道。** 一个分段是 `{t0, x0, v0, target, curve}`，可以在任意绝对时间采样位置*和*速度。重定向 = 在提交的呈现时间采样 `(x, v)`，再从那里开始一个新分段。这是 psychopomp 模型（`psychopomp/crates/psychopomp/src/timeline.rs:143-337`）的推广。它解决了 launcher 的一个问题：Core Animation 无法报告速度（`launcher/src/macos.rs:2735-2777` 只能根据高度猜测“动画进行中”，再回退到解析模型）。
- **弹簧动画是 `Spring::new(duration, bounce)`，ω = 2π/duration，ζ = 1 − bounce**（bounce < 0 时为 1/(1+bounce)）。这与 SwiftUI、Flutter 的 `withDurationAndBounce`、knob、私有 iOS 客户端以及 Kit 生成的预设完全一致。每个弹簧都是一对具名 token（进入/退出），从 Kit 的动效预设加载，渲染线程会实时重新解析 token，所以调参会重新定向已在进行中的弹簧动画。
- **布局动画位于布局与提交之间。** 布局只在目标状态下运行一次。对每个框架发生变化的节点，运行时在父级空间中对**边**（左、右、上、下）做动画，每个轴一个弹簧。静止的边没有轨道，因此不会晃动。给 X 轴更快的弹簧，宽度就会领先。刚性位移保持刚性。背景、边框、阴影和玻璃都是按呈现尺寸绘制的参数化形状，所以没有 FLIP 缩放变形。
- **呈现（presence）与标识内置于运行时。** 移除带 key 的节点会把它移到 `Exiting{gen}`。默认情况下它离开布局流（`popLayout`），播放退出动画，且仅在不透明度轨道*稳定在 0* 之后才卸载。如果同一个 key 先回来，节点会从当前所在位置复活。这就是 PresenceGate 的代数保护（`PresenceGate.swift:12-69`）应用到每个节点上。
- **Kit 的规则变成默认值，而不是靠自觉。** 直接操作立即生效。首次挂载时不做任何动画。减弱动效由运行时按属性类别应用。两条边在渲染线程上都吸附到 1/64 设备像素。每个裁剪默认都是软边；硬裁剪是显式的退出选项，并由检查器报告。持久项从不模糊。
- **一个时钟，支持时间缩放和手动步进。** 虚拟时间是 `base + (host − anchor) × scale`，缩放变化时重新锚定（`scrawl/src/ui/motion.rs:17-53`）。轨道在帧的**目标呈现时间戳**处采样。测试使用 `Clock::Manual{hz}`，当数学运算使用确定性的 `libm` 时，输出的帧逐位一致。
- **渲染线程原生写出动效 trace**，使用 Scrawl 的 JSONL 格式（`scrawl/src/ui/motion.rs:563-788`）：元素元组 `[id,x,y,w,h,a,r,flags,(vis)]`，加上精确的标志位和意图位（动效 linter 的 `src/analyze.ts:41-43`）。运行时*知道*哪些变化是有意为之，所以内部动效 linter 不必再去推断。关闭时，trace 没有任何开销。

---

## 第 1 部分 — 状态与响应式

### 1.1 评判标准（来自任务说明与任务本身）

| 标准 | 对 Rune 的意义 |
| --- | --- |
| 一个值在动画时的每帧 CPU | 120 Hz 意味着 8.33 ms 的预算。动画不能取决于视图树有多复杂。 |
| 百万行列表 | 无限软件类应用：日志、对话记录、邮件。 |
| 智能体可写性 | 数据流显式、静默失败模式少、报错清晰、编译快。 |
| 热重载时的状态保留 | 通过代码补丁，在 300 ms 内从编辑到像素，同时保留状态。 |
| 借用检查器的人体工学 | 生命周期与它们较劲时，智能体会放弃，或者转而使用 `Rc<RefCell>`。 |
| 测试确定性 | 无头渲染、golden 帧、golden 动效 trace。 |

### 1.2 对比的模型

**Fine-grained signals: SolidJS, Leptos `reactive_graph`, Sycamore, Floem.** 组件只运行一次，并构建由 signal、memo 和 effect 组成的图。写入一个 signal 只会重新运行读取了它的 effect。Rust 实现把 signal 放在 arena 里并发放 `Copy` 句柄，从而去掉了生命周期。Floem 的 `RwSignal` 只是一个 `Id` 加上 phantom 类型（`floem/reactive/src/signal.rs:223-228`），Leptos 0.7 则改用 arena 分配的 `Copy` signal（[reactive_graph docs](https://docs.rs/reactive_graph)）。
- *One value animating:* 开销极小：只运行一个 effect 并设置一个属性。不过在原生 Rust 渲染器中，属性写入仍会在主线程上触发一次样式、布局和绘制 pass（Floem 通过它的样式 pass 做动画；`floem/src/animate/mod.rs`、`easing.rs:208`）。
- *1M rows:* 带 key 的 `<For>` 在每次变化时都要对整个数据源做 diff（O(n)），而且每行一个 signal 会消耗内存（每个约 100 B 或更多，*est.*，合计约 100 MB）。你仍然需要虚拟化；signal 图在这里帮不上忙。
- *Agents:* 静默失败模式。在跟踪作用域之外读取 signal 会得到过时的 UI，而且没有报错。effect 可能形成环，批处理内的顺序很微妙，已销毁的 signal 会在之后 panic，`move ||` 闭包无处不在。
- *Hot reload:* **四者中最差。** 状态被捕获在只运行一次的组件体所创建的闭包里。给该组件体打补丁意味着重新运行它，而这会重新创建 signal。Leptos 会热重载 `view!` 模板，但 Rust 逻辑的改动会重置状态（[cargo-leptos](https://github.com/leptos-rs/cargo-leptos)）。Dioxus 0.7 能在 [Subsecond](https://github.com/DioxusLabs/dioxus/tree/main/packages/subsecond) 补丁之间保留状态，恰恰*是因为*它会重新运行组件并把状态存放在 hook 里，也就是保留式模型。
- *Determinism:* 单线程时没问题。

**Retained tree plus diff: React, Xilem, SwiftUI's AttributeGraph, Compose's slot table.** 当输入变化时重新运行视图函数。结果通过结构标识加显式 key 与保留的树做 diff，状态存放在以该标识为 key 的槽位里。
- *One value animating:* 朴素的 React 每帧都会重新渲染组件子树。这就是 framer-motion 用 `MotionValue` 绕过 React 的原因。严肃的系统都把动画从视图层中拿出来。SwiftUI 在 attribute graph 中插值 `Animatable` 属性，而不重新求值 `body`（[WWDC23 Explore SwiftUI animation](https://developer.apple.com/videos/play/wwdc2023/10156/)；图的内部实现见 [Rens Breur's reverse engineering](https://rensbr.eu/blog/swiftui-attribute-graph/)）。Compose 的 `Modifier.graphicsLayer { }` lambda 只在绘制阶段读取状态，所以给它做动画会跳过组合和布局（[Compose phases](https://developer.android.com/develop/ui/compose/phases)）。Compose 的陷阱是：在组合期间读取同一个值，会悄悄地每帧重组。
- *1M rows:* 列表是惰性的（LazyColumn、`List`）就没问题。只有可见行才作为视图存在。
- *Agents:* 四者中最好。`view = f(state)` 显式且可测试。陷阱在于 React 的 hook 规则（基于顺序的标识）和很深的泛型视图类型（Xilem 的 `View<State, Action, Context>` 带 `build/rebuild/teardown`，`xilem/xilem_core/src/view.rs:53-90`），它们会带来漫长的编译和难以阅读的报错。
- *Hot reload:* **四者中最好。** 打补丁之后，重新运行每个视图；因为标识稳定，状态得以保留（React Fast Refresh、Compose Live Edit、SwiftUI previews）。
- *Borrow checker:* Xilem 的 handler 在运行时接收 `&mut State`，在编译期不涉及借用。这是我找到的最好的 Rust 人体工学。

**GPUI: entities plus whole-view render.** `Entity<T>` 存放在 `App` 中。每当视图被通知时，`render(&mut self, window, cx)` 就重建元素树。布局（Taffy）和绘制会对脏视图运行，`AnyView::cached` 复用干净的子树（`zed/crates/gpui/src/view.rs:46,258`）。截至目前，GPUI 有解析式弹簧动画（`crates/gpui/src/spring.rs:13-37`，stiffness/damping/mass），以及按元素 ID 保存位置和速度的 `with_spring`（`elements/animation.rs:119-160`）。但每个动画帧都会调用 `window.request_animation_frame()`，它会**通知当前视图**（`window.rs:2742-2745`；`animation.rs:349`）。于是视图在主线程上每帧都会重新渲染、布局和绘制。
- *Agents:* 忘记 `cx.notify()` 会得到过时的 UI。在实体已处于更新中时再次更新它，会在运行时 panic。每次调用都要带 `window, cx`。
- *Hot reload:* 还算合理。实体状态存放在代码之外，但结构体布局一变，Subsecond 式的补丁就会失效。

**Immediate mode: egui, Clay.** 整个 UI 每帧都重建并重新布局。持久的部分放在以 ID 为 key 的内存里，比如 egui 的 `animate_bool`。
- *One value animating:* 整个 UI 每帧都在主线程上重建，对一个内容丰富的应用大约是 1–3 ms（*est.*），而且没有任何东西可以卸载给合成器。在 120 Hz 显示器上，这会消耗电池。
- *1M rows:* 手动虚拟化就没问题。
- *Agents:* 四者中最简单，状态就是应用结构体，能在热补丁后保留。
- *Gaps:* 布局动画、presence 和 matched geometry 都需要保留式的标识和上一帧的矩形。一旦加上这些，你就重新造出了一棵保留式树。

**Summary table**（✓ 好，~ 好坏参半，✗ 差）：

| | 一个值在动画 | 百万行 | 智能体陷阱 | 热重载状态 | 借用人体工学 | 确定性 |
| --- | --- | --- | --- | --- | --- | --- |
| Signal（Leptos/Floem） | ✓（主线程 effect） | ~ | ✗ 静默的过时读取 | ✗ | ✓ Copy 句柄 | ✓ |
| 保留式 diff（SwiftUI/Compose/Xilem） | ✓ *前提是*动画位于视图之下 | ✓ 惰性 | ✓（hook/泛型除外） | ✓ | ✓ Xilem 式 | ✓ |
| GPUI 实体 + render | ✗ 每帧重新渲染 | ✓（`list` sum tree） | ~ notify/重复借用 | ~ | ~ | ✓ |
| 即时模式（egui/Clay） | ✗ 完全重建 | ✓ 手动 | ✓ | ✓ | ✓ | ✓ |

### 1.3 选择

**保留式、带 key、类型擦除的视图树。按 model 粒度自动跟踪。排队执行的 `&mut` handler。所有动画都在视图层之下，运行在渲染线程上。**

1. **应用状态存放在 `Model<T>` 中**（一个指向 store 的 `Copy` 代际句柄，由应用持有）。store 是热重载的单位：一处就能做快照、序列化和检查。
2. **视图是返回 `El` 的普通函数。** `El` 是类型擦除的构建器（装箱节点，没有很深的泛型），这让编译保持快速，也让智能体看到的报错保持简短。`cx.read(model)` 返回 `&T`，并为当前*视图作用域*（一个组件函数或一个列表行）记录依赖。写入 model 会把它的读取者标记为脏。没有手动通知。
3. **handler 是 `move |state: &mut T, event, tx| ..`**，在下一次构建之前排队并按顺序应用。它们不会在视图构建期间运行，所以不会发生重复借用。`tx` 持有事务：动画选择、来源、额外的 model 更新。
4. **局部状态在作用域内使用显式的字符串 key**：`cx.state("open", || false)`。已否决：hook 顺序（React 的规则，经典的智能体陷阱）和 `#[track_caller]` 位置（Compose 式的位置记忆化；热补丁会让行号偏移并丢失状态）。同一作用域内出现重复 key 会 panic，并在消息中带上作用域路径。
5. **标识是父路径加显式的 `.key(..)`。** 动态子节点（`list`、`for_each`）必须有 key；没有的话，构建会明确失败，并给出消息说明如何修复。
6. **每帧都在变的值绝不会重新运行视图。** 动画、滚动偏移和拖拽偏移是渲染线程轨道或 `Live<f32>` 值（§2.4）。视图只声明目标和绑定；它们从不看到每帧的值。如果视图需要已呈现的几何信息（命中测试、“从当前位置抛出”），`cx.presented(node)` 会给出一个*不被跟踪*的快照。这在设计上消除了 Compose 的“在错误阶段读取”陷阱。
7. **更细的失效以后再做。** `#[derive(Model)]` 可以记录字段级的读取，就像 Swift 的 `@Observable` 那样。model 级跟踪是 v1 的默认，因为它更简单也更诚实。失效过粗时，由智能体拆分 model。

### 1.4 API 草图（智能体会这样写）

```rust
use rune::prelude::*;
use rune::motion; // generated from Kit's motion presets: SNAP, SETTLE, REFLOW, GLIDE, MORPH, ...

#[derive(Model, Default)] // Model = reflect (inspector) + serde (hot-reload migration)
pub struct Mail {
    pub threads: Vec<Thread>, // 1M is fine: only visible rows become views
    pub selected: Option<ThreadId>,
    pub query: String,
}

pub fn app(cx: &mut Cx) -> El {
    let mail = cx.model::<Mail>(); // created once, keyed by type (or cx.model_keyed("inbox"))
    let m = cx.read(mail);         // this scope re-runs when `mail` changes
    col()
        .child(
            search_field(&m.query)
                // direct manipulation: Origin::Direct, so applied instantly (Kit rule 5)
                .on_input(mail, |m, text, _tx| m.query = text),
        )
        .child(thread_list(mail, m.filtered()))
}

fn thread_list(mail: Model<Mail>, rows: impl ListSource<Item = Thread>) -> El {
    list(rows)                              // ListSource: len(), key(i), get(i); no Vec<El>
        .key(|t| t.id)
        .estimated_row_height(56.0)
        .row(move |cx, t| {                 // each row is its own tracked scope, built lazily
            let selected = cx.read(mail).selected == Some(t.id);
            thread_row(mail, t, selected)
        })
        .layout_animation(motion::REFLOW)   // siblings slide into gaps, container resizes on a spring
        .presence(Presence::pop())          // removed rows exit in place, out of flow
}

fn thread_row(mail: Model<Mail>, t: &Thread, selected: bool) -> El {
    let id = t.id;
    row()
        .padding(12)
        .fill(if selected { theme::ACCENT_SOFT } else { theme::CLEAR }) // a target, not a frame value
        .animate(Prop::Fill, motion::SNAP)                              // node default for this prop
        .child(text(&t.subject).weight(if t.unread { 600 } else { 400 })) // overflow: soft right fade
        .on_tap(mail, move |m, _ev, tx| {
            tx.animate(motion::SNAP); // opt in: a tap that selects isn't dragging the thing itself
            m.selected = Some(id);
        })
        .on_key(Key::Backspace, mail, move |m, _ev, tx| {
            tx.animate(motion::REFLOW);
            m.threads.retain(|x| x.id != id); // row exits, siblings slide
        })
}

fn disclosure(cx: &mut Cx, title: &str, body: impl FnOnce(&mut Cx) -> El) -> El {
    let open = cx.state("open", || false); // State<bool>, keyed by scope path + "open"
    col()
        .child(button(title).on_tap(open, |o, _, tx| { tx.animate(motion::SETTLE); *o = !*o; }))
        .child_if(*cx.get(open), body)     // enters and exits through presence, height reflows
        .resize(Resize::Mask { feather: 28.0 })
}
```

远程和同步的变更通过 `app.apply(Origin::Remote, |m: &mut Mail| ...)` 进行。它们的默认行为是*用节点声明的弹簧做动画*，因为 Kit 对撤销、重做和远程变更做动画，而不对用户自己的手势做动画。

### 1.5 百万行列表

- `ListSource` 是一个 trait（`len`、`key(i)`、`get(i)`，以及可选的 `height_hint(i)`）。应用数据留在应用自己的 `Vec`、数据库游标或 rope 里。**每行没有视图，也没有 signal。**
- 高度存放在以行为 key 的 **sum tree** 里（GPUI 的 `list` 也是这么做的）。这让偏移↔索引的查找是 O(log n)，未测量的行使用估计值。测得的高度会通过**滚动锚定**取代估计值：第一个可见行保持它在屏幕上的位置，这对私有 iOS 客户端中的流式对话记录很重要。
- 主线程把可见行加上预渲染区（约 1.5 屏）具现为行作用域，并按 key 做 diff：每次变化是 O(可见行数)，而不是 O(n)。渲染线程在已有内容上滚动（§2.11），并发布偏移，让主线程补充预渲染区。行用完（棋盘格现象）是个难题，见下文。
- 在中间插入或删除会移动索引，但不会移动 key。presence 和布局动画基于 key 工作，所以被删除的行会退出，它可见的邻居会滑动补位。
- 粗略预算（*est.*）：当一次 model 变更触及每个可见行时，60 个可见行 × （视图构建 + diff + 增量布局）在 M 系列上约为 0.3–0.8 ms；在两次预渲染区补充之间，每个滚动帧为 0 ms。

### 1.6 热重载时的状态保留

- **代码补丁，类型不变**（Subsecond 式的跳转表补丁；见热重载调研文档）：store 和每个 `cx.state` 槽位都不受影响。运行时把每个视图作用域标记为脏并重建。diff 按 key 协调，渲染线程的轨道继续运行。如果打过补丁的视图发出了新的目标，它们会**从当前位置和速度重定向**，所以你可以在一个值运动的同时调整它。
- **model 或 state 结构体布局改变：** `#[derive(Model)]` 包含 serde。运行时序列化 store 和带 key 的槽位，换入新代码（或重启进程），再用默认值为新字段反序列化。类型不兼容的局部 `cx.state` 槽位会逐个重置，并记录 key 路径。
- **弹簧或 token 编辑：** token 表是数据（§2.18），所以改它不需要代码补丁。
- 其他方案为何落败：signal 把状态绑定在只运行一次的组件体所创建的闭包上；补丁移动了代码，hook 顺序和 `#[track_caller]` 标识就会失效。

### 1.7 确定性与测试

- 单线程的构建/diff/布局管线。handler 按队列顺序应用。测试构建中使用确定性的 `HashMap` 种子。
- `TestApp` 在测试线程上**同步**运行渲染线程的帧函数，使用 `Clock::Manual{hz: 120}`。每一帧都落在 `n × 1/120 s`。
- 轨道数学运算使用确定性的 `libm`（没有平台上 `exp`/`sin` 的差异），所以 trace 和 PNG 在 macOS 和 Linux CI 上逐位一致。额外开销是每次调用几纳秒（*est.*）。

```rust
#[test]
fn deleting_a_row_slides_siblings_and_exits_in_place() {
    let mut app = TestApp::new(app).size(390, 844).scale(3.0).hz(120);
    app.apply(Origin::Remote, |m: &mut Mail| m.threads = fixtures::threads(5));
    app.settle();                                    // runs until no track is active
    app.focus(key!("thread", 2)).press(Key::Backspace);
    let trace = app.record(|app| app.advance(ms(600))); // motion-trace JSONL, in memory
    trace.assert_clean();                            // pop-in, jump, reversal, fade-cutoff, ...
    assert!(app.node(key!("thread", 2)).is_none());  // unmounted only after its exit settled
    assert_eq!(app.node(key!("thread", 3)).unwrap().frame().y, 2.0 * 56.0);
    insta::assert_binary_snapshot!("after.png", app.png());
}
```

---

## 第 2 部分 — 作为一等原语的动画

### 2.1 Kit 的既有成果及各自的启示

| 来源 | 做了什么 | 对 Rune 的启示 |
| --- | --- | --- |
| knobs `src/core/spring.ts:61-73` | `springMotion({duration,bounce})`：ω = 2π/d，ζ = 1−b（b 小于 0 时为 1/(1+b)） | 标准映射。 |
| knobs `spring.ts:1-2, 33-53` | 固定 480 Hz 子步长的半隐式 Euler，dt 限制在 0.1 s；重定向时保留 `v` | 可用，但无法在任意时刻 *t* 采样。Rune 使用闭式解。 |
| knobs `spring.ts:16-26` | `set(target, delay)`：延迟重定向（级联）；重复设置同一个目标是空操作 | 延迟和空操作规则属于轨道模型。 |
| knobs `spring.ts:84-96` | 把弹簧采样成 CSS `linear()` | Web 后端只在 WAAPI 卸载有帮助的地方，才把轨道烘焙成 `linear()`。 |
| 私有 iOS 客户端 `SpringSolver.swift:86-90, 96-113, 168-200`（在 `origin/main` 上；任务说明里的 `Core/Utilities/Motion.swift` 路径并不存在，且本地 `main` 落后） | 欠阻尼、临界阻尼和过阻尼弹簧的闭式解；`retarget(to:preservingVelocity:)` | Rune 的分段所用的确切数学。速度覆盖 = 手势交接。 |
| 私有 iOS 客户端 `PresenceGate.swift:12-69` | 打开时立即挂载；仅当关闭状态下*最新一代*的完成回调触发时才卸载 | 带代数保护的 presence，在运行时中对每个带 key 的节点生效。 |
| 私有 iOS 客户端 `PresenceGate.swift:71-97` | 进度 ≥ .98 时模糊强制为 0（静止时没有离屏开销），但关闭时**保持到卸载**，这样最后一帧不会闪现清晰画面 | 模糊滤镜在稳定和卸载时挂载与卸下，绝不在过渡中途进行。 |
| 私有 iOS 客户端 `MotionDisplayLink.swift:4-11, 62-73` | 一个 80–120 Hz 的 link；`dt` 和 `now` 取自 `targetTimestamp`，经过 `AnimationTimeScale` | 在预测的呈现时间采样，并通过缩放后的时钟。 |
| 私有 iOS 客户端 `MotionConstants.swift:10-37` | 每个弹簧和淡入淡出都是具名、可实时调整的 token；`reducedFade` .20 s | 用 token 表，不用字面量。 |
| Scrawl `src/ui/motion.rs:17-53` | 一个时钟：`base + elapsed × scale`；改变缩放会重新锚定，让正在运行的时长继续 | 时钟设计，原样照搬。 |
| Scrawl `motion.rs:58-163, 316-360` | `Tune::DEFAULT` 加上在 debug 构建中以 4 Hz 轮询的 `tune.json`；预设；`scrawl tune rust` 打印可粘贴回去的代码 | 实时调参回路；事实来源仍在代码里。 |
| Scrawl `motion.rs:551-788` | 动效 trace JSONL：头部、每帧 `e/m/g/c/cm/ev`、只写变化的部分、`SCRAWL_MOTION_TRACE` | Rune 从渲染线程输出同样的格式。 |
| Scrawl `src/native/pill/model.rs:130-200` | 闭式的临界阻尼步进，**如果会越过目标就吸附到目标** | 防止速度过冲，但这是个速度断崖（动效 linter 的 `stop-dead`）。Rune 默认保持 C¹（开放问题）。 |
| Scrawl `src/ui.rs:82-95` | `Spring::visual(d, b)` 存在一个名为 `response` 的字段里 | 命名漂移：`response` 在 psychopomp 里含义不同。到处都用 `duration`。 |
| launcher `docs/motion.md:41-44` | 胶囊↔面板的变形在 WindowServer（CA）中运行；GPUI 把面板**按最终布局只渲染一次**；CA 驱动裁剪/缩放/模糊 | 只按最终布局渲染一次再加上动画几何，就是 FLIP。它在 120 Hz 下工作，CPU 重新布局为零。 |
| launcher `src/ui/core.rs:2425-2481` | `CaSpringSpec`；速度**按距离归一化**后用于 `CASpringAnimation.initialVelocity` | 速度保持用属性单位；只在 CA 边界处归一化。 |
| launcher `core.rs:2483-2522` | `eval_ca_spring_spec_at`：以解析方式求值 CA 弹簧，使 `CAShapeLayer` 路径保持在 < 0.02 pt 之内 | 如果 Rune 把轨道镜像到 CA（系统玻璃），就必须求值同一个函数。 |
| launcher `core.rs:2604-2705` + `macos.rs:2735-2777` | `compute_ca_interruption_handoff`（由 `src/ui.rs:1461,1695` 调用）：解析得到的呈现状态，仅当通过高度启发式（`h > 34.5 && |h − analytic| < 80`）检测到“动画进行中”时，才用 `presentationLayer` 的值覆盖 | **CA 不暴露速度，而且呈现值存在竞态。** Rune 的渲染线程持有解析轨道，所以 `(x, v)` 始终精确。 |
| Kit 的动效预设（生成的 Rust） | `KitSpring{duration,bounce}`、`omega()/zeta()`；进入/退出成对（`SETTLE` .3/.24、`REFLOW` .4/.32、`MORPH` .3/.16 → .27/.08，……） | token 是成对的。退出弹簧短 10–25%。 |
| psychopomp `crates/psychopomp/src/motion.rs:43-73` | `Spring::sample(initial: MotionState{position,velocity}, target, elapsed)` | 从 `(x0, v0)` 做纯采样。 |
| psychopomp `motion.rs:75-132` | `settling_time`：一个确定性的时间，过了它之后误差*和*速度都保持在阈值以下（ζ < 1 用包络，ζ = 1 用二分法） | 为每个分段预先计算 `settle_at`，这样找出空闲轨道不需要采样，也不需要滞回。 |
| psychopomp `timeline.rs:143-248` | 轨道 = 分段列表（`Set`/`Spring`/`Ease`）；`sample_at` 选取起点 ≤ t 的最后一个分段 | 轨道的数据结构。 |
| psychopomp `timeline.rs:250-337`、`timeline/retarget.rs:62-67, 120-215` | 重定向在其起始时间采样先前状态；`Animate`/`Replay{from}`/`Immediate`；批处理是事务性的；“未改变的 Animate 请求保留其待定的到期时间和现有轨迹” | 重定向语义：事务性提交；再次设置同一个目标是空操作。 |

### 2.2 其他框架

- **SwiftUI。** `withAnimation`/`Transaction` 把动画附加到一次*状态变化*上，这次变化会传播到它触及的每个可动画属性。`Spring(duration:bounce:)` 就是上面的映射（[docs](https://developer.apple.com/documentation/swiftui/spring)）。弹簧会**合并**：重定向保留速度（[WWDC23 Animate with springs](https://developer.apple.com/videos/play/wwdc2023/10158/)）。`CustomAnimation`（iOS 17）暴露了 `animate(value:time:context:)`、`velocity` 和 `shouldMerge`（[docs](https://developer.apple.com/documentation/swiftui/customanimation)）。不合并的动画会与先前的动画并行运行并被组合。`matchedGeometryEffect` 处理共享元素；带 `.blurReplace` 的 `.transition` 覆盖 presence。*可借鉴：* 事务、默认合并的弹簧、把速度作为 API 的一部分。*应避免：* 在主线程上求值的动画。
- **Core Animation。** 一棵模型树和一棵呈现树。隐式动画通过 action 产生，并由 `CATransaction` 批处理。插值在 render server 中跨进程运行（iOS 上是 `backboardd`，macOS 上是 WindowServer），所以主线程的卡顿不会让动效停顿。UIKit 用**叠加式**动画（[WWDC14 #236](https://developer.apple.com/videos/play/wwdc2014/236/)）和 `UIViewPropertyAnimator`（[WWDC16 #216](https://developer.apple.com/videos/play/wwdc2016/216/)）让动画可被打断。`CASpringAnimation(perceptualDuration:bounce:)` 在 iOS 17 中出现（[docs](https://developer.apple.com/documentation/quartzcore/caspringanimation/init(perceptualduration:bounce:))）。*可借鉴：* 脱离主线程的渲染线程、模型/呈现拆分、原子事务。*应避免：* 无法回读速度（上面 launcher 的变通办法）、没有确定性、仅限 Apple。
- **Compose `Animatable`。** `animateTo(target, spec, initialVelocity = velocity)` 会取消正在运行的动画，并从它当前的值和速度继续。`animateDecay` 处理抛掷（[docs](https://developer.android.com/develop/ui/compose/animation/value-based#animatable)）。`graphicsLayer {}` 中的延迟读取会跳过组合和布局。*可借鉴：* 重定向的签名和阶段分离。*应避免：* 把阶段的选择留给作者。
- **Motion（framer-motion）。** `layout` 用 transform 做 FLIP，并对 border-radius、阴影和子节点做*缩放校正*。`layoutId` 处理共享元素，`AnimatePresence mode="popLayout"` 让退出的元素离开布局流，`LayoutGroup` 协调兄弟节点（[layout docs](https://motion.dev/docs/react-layout-animations)）。它在投影树中计算差值，让嵌套元素不会漂移。注意 Motion 的 `visualDuration` = SwiftUI 的 duration / 1.2（Kit 的动效规则）。*可借鉴：* popLayout、layoutId、用投影保持路径笔直。*应避免：* 基于缩放的 FLIP，它会让文字变形并需要校正。Rune 改为参数化地绘制形状。
- **Flutter。** `AnimationController` 在 UI（现在是主）线程上带着 `Simulation`（`SpringSimulation`、`FrictionSimulation`）tick，光栅线程只负责绘制。自 3.29（iOS 和 Android）和 3.35（macOS 和 Windows）起，Dart 运行在平台主线程上，为了同步的平台互操作而放弃了独立的 UI 线程（[breaking change](https://docs.flutter.dev/release/breaking-changes/macos-windows-merged-threads)）。因此只要主线程卡顿，Flutter 的动画就会卡顿。`SpringDescription.withDurationAndBounce` 与 SwiftUI 一致（`flutter/packages/flutter/lib/src/physics/spring_simulation.dart:70-82`）。它的滚动物理是目前最好的开放参考（§2.11）。*可借鉴：* simulation trait、滚动物理、速度跟踪器。*应避免：* 在主线程上求值的动画。
- **Rive。** 带类型输入（bool、number、trigger）的状态机，每个过渡有自己的时长、插值和可打断性，还有混合状态，以及确定性的 `advance(dt)`（`rive-runtime/src/animation/`，例如 `state_machine_instance.cpp`、`blend_state_1d.cpp`）。*可借鉴：* 以（from-phase, to-phase）为 key 的过渡表，这是 Scrawl 式带阶段胶囊的合适形态。Rive 文件以后可以成为一种节点类型。
- **GPUI。** 现在有了弹簧动画（见上），但它们在主线程的 `request_layout` 里求值，这会强制视图每帧重新渲染。*应避免*这种结构。
- **Xilem/Masonry。** `on_anim_frame(elapsed_ns)` 在主线程上作为遍历控件树的 pass 运行（`xilem/masonry_core/src/passes/anim.rs:11-51`）。对简单控件来说没问题，但没有任何东西在线程之外发生。

### 2.3 弹簧数学（规范性）

```
Spring::new(duration d, bounce b):   ω = 2π / d
                                     ζ = 1 − b        (b ≥ 0)
                                     ζ = 1 / (1 + b)  (b < 0)
mass 1, stiffness k = ω², damping c = 2ζω
Δ = x0 − T
ζ < 1:  ωd = ω√(1−ζ²);  x(t) = T + e^{−ζωt} (Δ cos ωd t + (v0 + ζωΔ)/ωd · sin ωd t)
ζ = 1:  x(t) = T + (Δ + (v0 + ωΔ) t) e^{−ωt}
ζ > 1:  r1,2 = −ω(ζ ∓ √(ζ²−1));  c1 = (v0 − r2Δ)/(r1 − r2), c2 = Δ − c1;  x = T + c1 e^{r1 t} + c2 e^{r2 t}
v(t) is the analytic derivative (SpringSolver.swift:168-200).
```

- **单位：** 速度的单位是属性单位每秒（pt/s、opacity/s）。只有在 CA 镜像需要时才做归一化（launcher `core.rs:2441-2454`）。
- **稳定：** 每个分段用 psychopomp 的界（`motion.rs:75-132`）存储 `settle_at = t0 + settling_time(x0, v0, T, ε_pos, ε_vel)`。`ε_pos` 来自属性类别，并设在*吸附量子以下*：几何为 1/128 设备像素，不透明度为 1/512，模糊为 1/64 px。所以最后吸附到 `T` 的那一下是不可见的。过了 `settle_at` 之后，轨道精确返回 `(T, 0)` 并被回收。
- **转换**发生在边界处：psychopomp 的 `SpringPlan::visual` 把 duration 乘以 1.2，而 Motion 除以 1.2（Kit 的动效规则和预设）。Rune 存储 `(duration, bounce)` 并导出 ω 和 ζ。
- **其他曲线**，作为可解析采样的分段类型：
  - `Decay{k}`（抛掷、滚动惯性）：`x = x0 + v0/k · (1 − e^{−kt})`，`v = v0 e^{−kt}`。
  - `Tween{dur, cubic}`（淡入淡出、减弱动效）：速度取自曲线的斜率，与 psychopomp 的 `Ease` 相同。
  - `Rubber{..}`（过度滚动）。
  - `Bound(live, expr)`（渲染线程绑定）。
  - `Fixed`。

### 2.4 运行时架构

```
             platform main thread                                   render thread (one per display)
 ┌──────────────────────────────────────────────┐   commits   ┌────────────────────────────────────────┐
 │ input pump ─┬─ live-binding input ───────────┼────────────▶│ vsync (CAMetalDisplayLink / CVDL / rAF)│
 │             └─ app events → handler queue    │  (SPSC,     │ 1 drain commits with apply_at ≤ T      │
 │ apply handlers (&mut models, tx)             │   lock-free)│ 2 drain forwarded input → Live values   │
 │ rebuild dirty view scopes → El               │             │ 3 step scroll sims & bindings          │
 │ diff by key → node ops                       │             │ 4 sample tracks at target time T       │
 │ incremental layout (target frames)           │             │ 5 world xforms → 2-edge snap → masks   │
 │ layout-animation planner → Animate ops       │             │ 6 encode + submit GPU, present at T    │
 │ text shaping / display lists for changed     │◀────────────┤ 7 publish presented snapshot (triple   │
 │   content only                               │  events     │   buffer); Settled/Exited/Release evts │
 │ build Commit{apply_at, ops}                  │             │ 8 trace frame (if on); sleep if idle   │
 └──────────────────────────────────────────────┘             └────────────────────────────────────────┘
```

**渲染线程上：**
- 对每条轨道采样；
- 滚动位置积分（衰减、橡皮筋、回弹、分页吸附）；
- 1:1 拖拽绑定；
- matched-geometry 的飞行；
- 世界变换；
- 双边吸附；
- 软遮罩和模糊参数；
- 对已记录的显示列表和字形 run 做合成与编码；
- 呈现时序；
- trace 输出。

**不在渲染线程上：**
- 应用逻辑、handler 和视图函数；
- diff；
- 布局；
- 文本整形和断行；
- 决定抛掷的目标（由主线程决定；渲染线程负责衔接，§2.10）；
- 无障碍树；
- 平台调用。

这与 Core Animation 的拆分一致：应用构建模型树，服务端负责插值和合成。

**为什么应用逻辑留在平台主线程上：** 平台互操作（文本输入、无障碍、菜单）是同步的。Flutter 正是为此合并了它的线程。主线程卡顿时动画依然流畅，因为渲染线程继续采样，内容更新只是晚一帧落地。由渲染线程持有的手势，其输入延迟仍取决于主线程能否快速泵送事件。这个泵是个很小的转发器，通过预算与应用工作隔开：重建和布局被时间切片，文本整形是异步的（开放问题 1）。

**数据结构**（渲染线程）：

```rust
#[derive(Copy, Clone)] struct NodeId(u32 /*index*/, u32 /*generation*/);
#[repr(u8)] enum Prop { L, T, R, B, Opacity, Blur, Scale, Rotation, Radius,
                        FillL, FillA, FillB, FillAlpha, MaskFeather, Custom(u8) }

#[derive(Copy, Clone)]
enum Curve {
    Spring { omega: f32, zeta: f32, token: TokenId },
    Decay { k: f32 },
    Tween { dur: f32, cubic: [f32; 4] },
    Rubber { min: f32, max: f32, dim: f32, c: f32 },
    Bound { live: LiveId, expr: ExprId }, // tiny pure expression, not a closure
    Fixed,
}
#[derive(Copy, Clone)]
struct Segment { t0: f64, x0: f32, v0: f32, target: f32, curve: Curve, settle_at: f64 }
struct Track { seg: Segment, pending: Option<(f64 /*due*/, Segment)>, gen: u32 } // knobs-style delay
struct Animator {
    tracks: SlotMap<TrackId, Track>,          // ~48 B each (est.)
    by_prop: HashMap<(NodeId, Prop), TrackId>,
    active: Vec<TrackId>,                     // compacted on settle; a timer wheel on settle_at if large
}
```

颜色通道在 OKLab 中做动画，所以色相变化不会经过灰色。矩形按边做动画（§2.7）。

**提交协议**（主线程 → 渲染线程，在某一帧原子地应用，类似 `CATransaction`）：

```rust
struct Commit { id: u64, apply_at: f64 /* target presentation time */, origin: Origin, ops: Vec<Op> }
enum Op {
    Insert { node: NodeId, parent: NodeId, index: u32, props: PropSet, content: ContentId },
    Remove { node: NodeId, exit: Option<ExitSpec>, gen: u32 },
    Revive { node: NodeId, gen: u32 },
    Set { node: NodeId, prop: Prop, value: f32 },
    Animate { node: NodeId, prop: Prop, target: f32, curve: Curve,
              velocity: Velocity /* Inherit | Override(f32) */, delay: f32 },
    Content { node: NodeId, display_list: Arc<DisplayList> },
    Bind { node: NodeId, prop: Prop, live: LiveId, expr: ExprId },
    Matched { ns: u32, id: u64, incoming: NodeId, mode: MatchMode },
    Clip { node: NodeId, shape: RRect, feather: [f32; 4] },
}
```

`apply_at` 是在提交就绪之后至少再留出一个渲染提前量（≈ 2 ms）的下一个目标呈现时间。一次提交中的每个 op 都在同一帧开始。Kit 的规则“胶囊宽度和文字滚动一起开始”在构造上就成立。

**一个值在动画时的每帧开销**（*est.*，M 系列）：
- 主线程：0；
- 渲染线程：排空队列，加一次闭式采样（~30 ns），更新该子树的世界变换，吸附，以及重新编码场景；
- 场景编码占主导（见渲染器文档），而 10,000 条同时动画的轨道采样起来仍只需约 0.3 ms。

当没有任何活动、没有待处理的提交、没有存活的滚动或绑定时，display link 会暂停：空闲 CPU 为零（Kit 的空闲规则）。

### 2.5 属性如何获得动画（解析顺序）

当 diff 发现某个节点的 `prop` 目标变了，运行时按下面的顺序在 `Set` 与 `Animate` 之间做决定：

1. **事务覆盖。** `tx.instant()` → `Set`。`tx.animate(spring)` 或 `tx.prop(Prop::Opacity, curve)` / `tx.axis(Axis::X, spring)` → 对应的曲线。
2. **来源策略。** `Origin::Direct`（输入、拖拽、方向键选择，以及其他由用户亲手做出的变化）→ `Set`，除非事务选择启用动画。`Origin::Undo | Redo | Remote | System` → 继续第 3 步。（Kit 规则 5。）
3. **节点声明的默认值**，`.animate(Prop::Fill, motion::SNAP)`，或继承来的 `.layout_animation(..)` / `.presence(..)`。
4. **否则 `Set`。** 除非有东西要求，否则什么都不做动画。
5. **首次挂载。** 在某个作用域第一次构建中插入的节点（`Mount::Initial`）始终 `Set`（`initial = false`，Kit 规则 6）。与做动画的父节点一起插入的后代不会自己做动画；它们跟随父节点，这避免了级联。
6. **减弱动效过滤器**（§2.12）最后应用。

弹簧*对*（进入/退出 token）按方向解析。presence 的退出和 `open → closed` 切换（`child_if`、`.open(bool)`）使用 `.exit`；其余一律使用 `.enter`。

### 2.6 重定向

```rust
fn retarget(track: &mut Track, at: f64, target: f32, curve: Curve, vel: Velocity) {
    let (x, v) = track.seg.sample(at);               // exact, analytic
    if target == track.seg.target && curve.same_params(&track.seg.curve) && vel.is_inherit() {
        return;                                      // psychopomp: unchanged Animate keeps trajectory
    }
    let v0 = match vel { Velocity::Inherit => v, Velocity::Override(g) => g };
    track.seg = Segment::new(at, x, v0, target, curve); // recomputes settle_at
    track.gen += 1;
}
```

- **采样后重启，而不是叠加堆栈。** 弹簧是线性 ODE。用同一个弹簧从采样得到的 `(x, v)` 重启，得到的运动与 UIKit 的叠加式动画累加起来的结果*完全一致*，却只为每个属性用一个分段，求值是 O(1)，也没有不断增长的栈。重定向时换用不同的弹簧同样是 C¹（位置和速度连续）。只有加速度会跳变，而这没人看得出来。
- `at` 是提交的 `apply_at`。主线程和渲染线程对它达成一致，所以测试可以预测到确切的那一帧。
- 在轨道存活期间更改 token，会在当前帧把每条使用该 token 的存活轨道，以新的 ω 和 ζ 重定向到同一个目标。因此实时调参是平滑的。
- 中途反向会保留速度。不会弹回起点（Kit 的动效清单）。

### 2.7 与布局引擎配合的布局动画（原生实现的 FLIP）

布局（类 Taffy、增量、带双边取整）**只在目标状态下运行一次**。然后规划器在主线程上运行：

```
for node in layout.changed_nodes():                      // frames in parent space, device-rounded
    old = node.prev_target; new = node.target
    policy = resolve(tx, node)                           // §2.5, gives per-axis springs or Set
    for axis in [X, Y]:
        (e0, e1) = edges(old, axis);  (n0, n1) = edges(new, axis)
        spring = policy.axis_spring(axis)                // "width leads": X faster than Y
        if e0 != n0: Animate(node, axis.start_edge, n0, spring, Inherit)
        if e1 != n1: Animate(node, axis.end_edge,   n1, spring, Inherit)
        // an unchanged edge gets no op at all, so it can't jiggle
```

- **用边，而不是原点加尺寸。** 用不同的弹簧对 `(x, w)` 做动画会移动“锚定”的那条边：当 x 和 w 走不同的曲线时，`x + w` 会漂移。用边轨道的话：
  - 静止的边没有轨道；
  - 刚性位移（两条边以相同的 Δ、相同的弹簧、相等的速度移动）保持刚性，即使跨越重定向也是如此；
  - 双边吸附（§2.13）由此直接得出。
- **默认相对于父级。** 如果子节点相对父级的框架没有变化，它就跟随父节点，自己没有轨道。
- **笔直路径（Kit 规则 12）。** 一次事务给每条布局轨道同样的弹簧和同样的 `t0`。初速度为零时，合成后的屏幕路径是 `start + (end − start)·s(t)`，其中 `s` 是单一形状，所以是一条直线。当这一点无法成立时（不同的弹簧，或带有混合速度的重定向），使用 `.travel(Travel::Screen)`。这时节点的边在**事务公共祖先的空间**中被跟踪，并在采样时用父级的*呈现*变换转换到父级空间，这就是 Motion 的投影思路。matched-geometry 的飞行始终使用屏幕空间。
- **容器缩放时的内容**，通过 `.resize(..)` 按节点选择：
  - `Resize::Shape`（surface 的默认值）：背景、边框、阴影、圆角和玻璃都是参数化图元，每帧按呈现的矩形绘制。这是免费的，也没有任何东西被缩放。
  - `Resize::Mask{feather}`（裁剪容器的默认值）：子节点按目标布局，并通过跟随呈现矩形的软边遮罩揭示出来（OpenCode 的 `TopAnchoredRow`，Kit 的动效模式 #6；launcher 的“静态最终布局渲染”）。
  - `Resize::Scale`：FLIP 缩放，仅用于媒体和缩略图。
  - `Resize::Relayout`：在主线程上用插值后的约束每帧重新运行布局。仅可选启用，用于必须重排的文本。检查器会把它标记为主线程每帧工作。
- **兄弟节点滑入空隙**不需要额外的东西。当被移除的行离开布局流（popLayout）时，兄弟节点的目标变了，所以它们的边会按事务的弹簧（`REFLOW`）做动画。
- **行增长**（流式文本、图片加载）：`.growth(Growth::capped(max_speed, max_accel))` 策略实现了 OpenCode 的 `RowGrowth`/`GrowthRide`（Kit 的动效模式 #5）。它限制每帧的速度，并在追赶爆发时立即截断。

### 2.8 Presence（保持挂载的退出，按 key 识别标识）

主线程的节点阶段是 `Present | Exiting{gen}`。

- **移除。** 当带 key 的子节点从视图输出中消失时，节点的阶段变为 `Exiting{gen+1}`。
  - `Presence::pop()`（列表的默认值）把它在父空间中最后呈现的矩形处移出布局流。兄弟节点重排。
  - `Presence::hold()` 让它保留在布局流中，并用遮罩沿主轴折叠它的槽位。
  - `Op::Remove{exit: ExitSpec, gen}` 按退出弹簧发送退出目标。默认值是 opacity → 0、blur → 4 px、scale → .96，使用 `SETTLE.exit`（.24/0，比进入短 20%）。
- **卸载。** 当节点的退出轨道越过 `settle_at` 时，渲染线程发送 `Exited{node, gen}`。主线程**仅当**节点阶段仍是 `Exiting{gen}` 时才丢弃它。所以不会有任何东西在不透明度 > 0 时卸载。模糊滤镜一直挂到卸载，这样最后一帧不会闪现清晰画面（`PresenceGate.swift:76-79`）。
- **复活。** 如果同一个 key 在退出期间回来，节点会以 `gen+1` 回到 `Present`（迟到的 `Exited` 被忽略）。它的属性从当前值和速度重定向回静止状态，且不会重新挂载。标识得以保留。
- **进入。** 首次挂载之后的插入从 enter-from 属性开始（opacity 0、blur 4、scale .96），并在同一次提交中动画到静止。`.enter_from(anchor)` 让原本藏在另一个元素*后面*的元素，从锚点的呈现矩形之下开始，沿笔直的路径移动，并绘制在它下方（Kit 规则 12）。
- **持久项从不模糊。** 模糊只是进入和退出规格的一部分。因布局而移动的节点没有模糊轨道。校验会把 presence 的缩放钳制到 ≥ .9，并拒绝缩放为 0。
- **嵌套。** 退出中的父节点的子节点跟随父节点的退出，不会各自退出。用 `.exit_independently()` 退出该行为。

### 2.9 共享元素与 matched geometry

- `.matched(ns, id)` — **移动。** 在一次提交中，当带有 `(ns, id)` 的节点 A 离开、带有相同 id 的节点 B 到来时，B 的边从 A 的*呈现屏幕矩形*和速度开始（转换到 B 的空间），并动画到 B 的布局目标。A 立即隐藏。飞行过程中，B 绘制在位于事务公共祖先处的**飞行层**里，所以它不会被它正在离开的滚动容器裁剪。它自己的软遮罩仍然生效（z 序是一个开放问题）。
- `.morph(ns, id)` — **一个形状**（Kit 规则 9、Liquid Glass 的 `matchedGeometry`、Kit 的动效模式 #9）。*surface*（矩形、圆角、填充或玻璃）是单个图元，从 A 的呈现形状插值到 B 的形状。A 的内容带着模糊淡出，跟随该 surface，B 的内容则以较短的提前量淡入。宽度通过 X 轴弹簧领先（launcher 的 morph：`width_vd = 0.78·vd`，`docs/motion.md:47-50`）。
- 在减弱动效下，两者都变成原地 .15–.2 s 的交叉淡化（类似 Apple 的 `.materialize`）。

### 2.10 手势与速度交接

```rust
let offset = cx.live("drawer.y", 0.0);                   // Live<f32>: render-thread owned, keyed
drawer()
    .translate_y(offset)                                  // Bind op: no view re-run while dragging
    .draggable(Axis::Y, offset, Bounds::new(0.0, 640.0).rubber_band())
    .on_release(ui, move |u, fling, tx| {                 // main thread decides the target
        let land = fling.projected_y(Decel::IOS_NORMAL);  // x + v/1000 · r/(1−r)
        u.drawer_open = land < 320.0;
        tx.animate_live(offset, if u.drawer_open { 0.0 } else { 640.0 }, motion::GLIDE)
          .velocity(Velocity::Inherit);                   // keep the live velocity
    })
```

- **拖拽期间**（渲染线程）：指针增量以 1:1 应用到 `Live` 值上。那是用户的手，所以没有弹簧（Kit 规则 5）。唯一的例外是可选启用的 `follow` 弹簧（调色板：ω 34、ζ .86 提前量）。
- **速度估计**使用平台事件的时间戳（而不是到达时间）和合并后的触摸。
  - 默认是对最近 100 ms 和 20 个采样点做最小二乘，把 40 ms 的静默视为已停止（Flutter `velocity_tracker.dart:142-144`）。
  - 在 iOS 上，滚动抛掷使用类似 UIScrollView 的权重，作用于最后三个增量，0.6/0.35/0.05（`velocity_tracker.dart:295-369`）。
  - 在 macOS 上：0.15/0.65/0.2（`velocity_tracker.dart:416-439`，取自 flutter `master`）。
- **释放衔接。** 主线程的决定会晚一两帧到达。所以在释放时，渲染线程立即把 `Live` 值以释放速度延续为 `Decay{k}`。当主线程的 `Animate{velocity: Inherit}` 落地时，它从衰减的精确 `(x, v)` 重定向。结果是 C¹，释放时没有停顿，而这正是 UIKit 靠把一切都放在主线程上来解决的问题。
- **投影。** 使用 `fling.projected(rate)`，配合 [WWDC18 Designing Fluid Interfaces](https://developer.apple.com/videos/play/wwdc2018/803/) 中的 iOS 公式，让目标吸附点尊重用户的动量。

### 2.11 各平台的滚动物理

`ScrollPhysics` trait 为渲染线程产出分段类型。滚动偏移是渲染线程持有的 `Live` 值，主线程拿到偏移快照，用于虚拟化和非阻塞的 `on_scroll` 事件。

| 平台 | 惯性 | 过度滚动 | 备注 |
| --- | --- | --- | --- |
| iOS | `v(t) = v0 · r^(t_ms)`，r = 0.998 normal / 0.99 fast（[UIScrollView.DecelerationRate](https://developer.apple.com/documentation/uikit/uiscrollview/decelerationrate-swift.struct)）；表示为 `Decay{k}`，k = −1000·ln r ≈ 2.002 s⁻¹；Flutter 使用同一个常数，`0.998^1000 ≈ 0.135`（`scroll_simulation.dart:50-56`） | 橡皮筋 `f(x) = (1 − 1/(x·c/d + 1))·d`，c = 0.55，d = 视口尺寸（[Grant Paul, 2012](https://twitter.com/chpwn/status/285540192096497664)，较旧但仍是参考）；在越界处释放 → 回弹，ζ ≈ 1（Flutter 默认约 mass .5、k 100、ζ 1.1，`scroll_physics.dart:434-438`） | 在边缘处交给弹簧，摩擦速度上限为 5000 pt/s（Flutter `maxSpringTransferVelocity`，`scroll_simulation.dart:79-81`）。分页 = 把投影目标吸附到某一页，用继承的速度驱动弹簧。 |
| macOS | **动量由操作系统生成。** 触控板 `NSEvent` 带有 `phase` 和 `momentumPhase`，增量由系统计算，必须 1:1 应用，不能重新模拟 | 当手势或动量越过边缘时，对增量应用弹性公式；动量阶段结束时回弹 | 鼠标滚轮（非精确）的增量：在 `instant`（.1/0）上对行步进做动画。绝不重复应用惯性。 |
| Android | 样条抛掷（`SplineOverScroller`）：减速率 ln(.78)/ln(.9)，拐点 .35，物理系数 ≈ 9.8·39.37·ppi·0.84（Flutter 移植 `scroll_simulation.dart:201-259`） | Android 12+ 的**拉伸** `EdgeEffect`（朝边缘缩放），而不是辉光 | 速度以 px/s 计，与 ppi 相关。 |
| Windows | DirectManipulation 为精确触控板提供惯性 | 钳制，或可选的回弹 | 滚轮 = 在 `instant` 上的离散步进。 |
| Web | macOS 上的滚轮增量*已经包含*操作系统的动量；触摸由浏览器原生处理 | 按宿主操作系统模拟（通过 UA 检测） | 可能时，用原生滚动器承载滚动容器并读取其偏移。 |

每个滚动视口都有软边遮罩：在内容溢出的边缘上默认为 24 pt。遮罩强度是 `min(1, overflow/feather)`，所以是渐入的，不会突然弹出（Kit 规则 11）。遮罩附着在视口上，而不是内容上（Kit 的“边缘移动”规则）。滚动在渲染线程上运行，所以可能出现棋盘格现象。缓解办法是按当前滚动速度确定预渲染区大小，加上占位骨架屏（难题 3）。

### 2.12 减弱动效

运行时按属性类别应用它，所以作者不会忘记：

| 类别 | 在“减弱动效”下 |
| --- | --- |
| 空间类（边、平移、缩放、旋转、布局动画、matched 飞行、程序化滚动） | `Set`（不移动） |
| 不透明度、presence 的进入/退出 | 仅不透明度的 `Tween`，.15–.2 s（token `motion::REDUCED_FADE`；OpenCode `reducedFade` .20，`MotionConstants.swift:33-37`；launcher 75 ms，`docs/motion.md:78`） |
| 模糊 | 0（并且滤镜从不挂载） |
| Morph | 原地交叉淡化 |
| 用户的手（拖拽、抛掷惯性、触控板动量） | 不变：那是用户自己的运动 |
| 持续循环（闪烁、光球） | 保持一个平静的静态姿态，仍能显示状态 |

来源是操作系统设置（`accessibilityReduceMotion`、`prefers-reduced-motion`、Android 动画器缩放）。测试可以覆盖它：`TestApp::reduce_motion(true)`。

### 2.13 双边 1/64 px 吸附

这是渲染线程上的最后一步，以设备像素为单位。对于轴对齐的世界变换，`x0 = grid(left)` 且 `x1 = grid(right)`，宽度则*推导*为 `x1 − x0`，其中 `grid(v) = round(v·64)/64`（Kit 的动效模式 #3；Signal desk v3 `autocomplete.js`）。存在旋转或非均匀缩放时，只吸附平移。

静止时，布局已经用与 Taffy 相同的累计双边模式把两条边取整到设备像素（`taffy/src/compute/mod.rs:381-393`：`size = round(cum + w) − round(cum)`）。所以移动时的 1/64 网格和静止时的像素网格是一致的，节点落地时不会有最后的位移。稳定阈值低于该量子（§2.3）。

### 2.14 处处使用软边遮罩

- **裁剪图元**是 `Clip{shape: RRect, feather: [l, t, r, b]}`，在合成着色器中按 SDF 斜坡求值。每个像素只需几次 ALU 运算。嵌套的裁剪相乘。
- **默认值：**
  - 滚动视口：在溢出的边缘上为 24 pt，渐变过渡（§2.11）；
  - 文本溢出：右边缘 1.5 em 的淡出，绝不用省略号；
  - 裁剪子节点的面板和卡片：在裁剪一侧做 16 pt 的内部淡出；
  - 圆角：抗锯齿的 SDF，所以没有阶梯状锯齿。
- **硬裁剪**需要显式的 `.clip_hard(reason)`。检查器和 trace（`flags.clipped` 加上 `vis` 矩形）让内部动效 linter 能标记未加遮罩的切边。每个裁剪祖先和每个轴都会被检查，与该 skill 的审计规则一致。
- **分组隔离。** 当带遮罩的子树中有相互重叠的半透明子节点时，它会被渲染到离屏层，渲染器可以自动做到这一点（见渲染器文档）。

### 2.15 进入与退出时的模糊和缩放

- **默认值：**
  - 原地整体替换元素：3–4 px 模糊、scale ≈ .96，外加不透明度；
  - 退出缩短 10–25%；
  - 持久的和滑动的内容保持清晰。
- **模糊开销。** 模糊是离屏层上的滤镜（降低分辨率的 dual-Kawase，半径 ≤ 8 px）。当模糊轨道变为非零时挂载，在它*稳定*在 0 时卸下。退出时它保留到卸载。静止的 UI 不承担模糊开销（launcher 在静止时移除 `CAFilter`，`docs/motion.md:43`；`PresenceGate.swift:92-97`）。

### 2.16 一个时钟、时间缩放与确定性步进

```rust
enum ClockSource { Display, Manual { hz: f64 } }
struct Clock { anchor_host: f64, base: f64, scale: f64 }   // τ = base + (host − anchor)·scale
impl Clock {
    fn set_scale(&mut self, s: f64, host_now: f64) {         // re-anchor (scrawl motion.rs:42-53)
        self.base += (host_now - self.anchor_host) * self.scale;
        self.anchor_host = host_now;
        self.scale = s.clamp(0.02, 4.0);
    }
}
```

- **每个**消费者都读取 τ：轨道、滚动模拟、presence 时序、trace 的 `t` 和 `sc`。只有当所有时钟一起缩放时，慢动作才是真实的（Kit 的动效模式 #12）。如果使用了 CA 镜像，它的 `layer.speed` 和 `timeOffset` 会在同一步中重新锚定。
- 帧在 display link 的**目标呈现时间戳**处采样（`CAMetalDisplayLink`/`CADisplayLink.targetTimestamp`；`MotionDisplayLink.swift:62-68`）。轨道采样的是绝对时间，所以卡顿之后动效会落在它该在的位置，这正是 CA 的行为。需要眼动追踪的飞行可以选择启用 dt 钳制（Kit 的动效模式 #1）。
- `Manual{hz}`：`app.advance(ms(500))` 按确切的帧步进，`app.settle()` 运行到没有活动轨道为止，`app.frame()` 步进一帧。

### 2.17 动效 trace

用 `RUNE_MOTION_TRACE=<file>` 打开，与 `SCRAWL_MOTION_TRACE` 一致（`scrawl/src/ui/motion.rs:551-561`）。关闭时开销只是一次 `OnceLock` 读取。在测试中，`app.record(..)` 在内存中返回 trace。渲染线程在第 5 步之后写入，所以 trace 记录的是**确切呈现出来的内容**：吸附之后、遮罩之后。

```jsonc
{"type":"header","launch":"mail","width":1512,"height":982,"hz":120,"scale":2,
 "platform":"rune-macos","units":"pt","clock":"virtual"}
{"t":1234.567,"n":1,"sc":1,
 "ev":["tx#41 Direct tap thread:7 SNAP","retarget thread:3.T REFLOW v=-212.4"],
 "ai":[[12,16,112,358,56,2,400]],                 // intent: [id,x,y,w,h,bits,ms] from Animate ops
 "m":[{"id":12,"cls":"row","nm":"thread:3","host":"list:inbox","pv":4}],
 "e":[[12,16,140.25,358,56,1,8,258]],              // [id,x,y,w,h,alpha,radius,flags,(vis x,y,w,h)]
 "g":[9],                                          // unmounted (only after its exit settled)
 "cm":[{"id":1,"name":"scroll:inbox","kind":"position"}],"c":[[1,840.5]]}
```

- **标志位**使用动效 linter 的位（`analyze.ts:41-43`）：animated 1、ancestorAnimated 2、scrolling 4、clipped 8、filtered 16、occluded 32。意图类别以 `<<8`（自身）和 `<<16`（祖先）打包：position 1、size 2、opacity 4、shape 8、transition 16、reveal 32、contents 64。Rune 根据实际的轨道类型设置它们，所以动效 linter 的“这是有意为之吗？”逻辑拿到的是事实，而不是猜测。
- **事件**带有提交 id、来源、token 名称和重定向速度。通道携带滚动偏移，以及可选的每条轨道的进度。
- **拖动检视（scrubbing）。** 运行时还可以输出一次*扫描*：不运行应用，就在任意 τ 处对一段已记录的提交序列采样。轨道是纯的，这让动效 linter 的 `sweepClock` 原生具备了同样的能力。
- **debug 构建中的进程内不变量。** “在不透明度 > 0 时卸载”在构造上就不可能发生。对于来源不是 Direct 的空间类属性的可见 `Set`（很可能是一次突变），没有理由的 `.clip_hard`，以及持久节点上的模糊，都会触发警告。

### 2.18 实时调参与 token

- `motion::*` 常量是 *token id*，其默认值由 Kit 的动效预设生成（目前是生成的 Rust）。渲染线程通过 `TokenTable` 解析 token。
- debug 构建会监视 `~/.config/<app>/tune.json`（Scrawl 的回路，`motion.rs:316-360`），并通过 WebSocket 接受 knobs 远程控制。变更会重定向存活的轨道（§2.6）。
- `rune tune rust` 打印 token 默认值的可粘贴回去的代码（`scrawl tune rust`，`motion.rs:442-455`）。
- trace 会记录 token 名称，所以一段片段可以与产生它的 knob 对应起来。

### 2.19 公开的动画 API（摘要）

```rust
// springs
Spring::new(0.30, 0.0)                       // duration, bounce
SpringPair { enter: Spring::new(0.30, 0.16), exit: Spring::new(0.27, 0.08) } // motion::MORPH

// transactions (inside handlers)
tx.animate(motion::MORPH).axis(Axis::X, motion::SNAP)   // width leads
  .prop(Prop::Opacity, Curve::fade(0.16)).delay(Prop::Opacity, 0.012);
tx.instant();
tx.animate_live(live, target, spring).velocity(Velocity::Override(v));

// node modifiers
.animate(Prop::Fill, motion::SNAP)
.layout_animation(motion::REFLOW)
.presence(Presence::pop().enter(Fx::fade().blur(4.0).scale(0.96)).exit(Fx::fade().blur(4.0).scale(0.96)))
.enter_from(key!("pile-top"))
.matched(ns, id) / .morph(ns, id)
.travel(Travel::Screen)
.resize(Resize::Mask { feather: 28.0 })
.transitions(phase, |t| t.on(Phase::Recording, Phase::Picker, motion::MORPH)) // Rive-style table
.clip_soft([0.0, 24.0, 0.0, 24.0]) / .clip_hard("video surface owns its edges")

// live values
let v: Live<f32> = cx.live("drawer.y", 0.0);
node.translate_y(v).opacity(v.map(Expr::remap(0.0, 640.0, 1.0, 0.4)));
cx.presented(key!("thread", 3)) -> Option<PresentedRect>  // untracked snapshot
```

---

## 借鉴

- SwiftUI：事务范围的动画、会合并的弹簧、`Spring(duration:bounce:)`。
- Core Animation：脱离主线程的渲染线程、模型/呈现拆分、原子提交。
- Compose：`animateTo(.., initialVelocity = velocity)` 和阶段分离。
- Motion：`popLayout`、`layoutId`、用投影保持路径笔直。
- Flutter：`Simulation` trait、滚动物理常数和速度跟踪器。
- Rive：以（from, to）阶段为 key 的过渡表。
- psychopomp：纯分段轨道、`settling_time`、事务性重定向。
- 私有 iOS 客户端：`PresenceGate` 的代数、模糊门控、通过 `AnimationTimeScale` 的单一 display link。
- Scrawl：时钟、实时调参和 trace 写入器。
- launcher：只按最终布局渲染一次加上动画几何，以及按轴的“宽度领先”弹簧。
- Xilem：接收 `&mut State` 的 handler。
- GPUI：把 `Model` 实体作为热重载单位，以及 `list` 的 sum tree。
- Taffy：双边累计取整。

## 避免

- 在主线程上求值的动画（GPUI 的 `request_animation_frame → notify`、Flutter、egui）。
- 无法回读的速度（CA 的 `presentationLayer` 启发式）。
- 无法在任意 *t* 采样的数值积分器（knobs 的 480 Hz Euler）。
- 热重载重要时，状态放在闭包里的只运行一次的组件（signal）。
- hook 顺序或调用点标识。
- 很深的泛型视图类型（编译时间、报错信息）。
- 任何带文字内容的东西使用基于缩放的 FLIP。
- 临界阻尼弹簧越过目标时把它吸附到目标，这会制造速度断崖。
- 手动 `notify()`。
- `Task.sleep` 式的卸载定时器。
- 硬裁剪和省略号。

## 建议

**Rune 采用：**
- 一棵**由针对 `Model<T>` store 的纯视图函数构建的、带 key 的保留式树**，配 model 级自动跟踪和排队执行的 `&mut` handler；
- **类型擦除的 `El`**，以获得编译速度；
- 局部状态用显式的字符串 key；
- 一个**每个显示器一个专用渲染线程上的动画运行时**：每个属性一条分段解析轨道、以呈现时间 `apply_at` 为准的事务性提交、采样后重启的重定向、基于边的布局动画、带代数保护的 presence、渲染线程上的滚动和拖拽绑定（释放时用衰减衔接）、由运行时强制的减弱动效、双边吸附、默认的软遮罩、一个可缩放或手动的时钟，以及原生的动效 trace。

**已否决的备选方案：**

| 备选方案 | 为什么不选 |
| --- | --- |
| 细粒度 signal 作为主要模型 | 它们的主要优势（廉价的每帧更新）已经由渲染线程轨道提供。它们在热重载上落败，并且有静默过时读取的陷阱。作为一个窄用途的工具保留：`Live<f32>` 实际上就是渲染线程上的 signal。 |
| GPUI 的实体加每帧重新渲染 | 每帧开销随视图复杂度增长；手动 notify；运行时重复借用会 panic。 |
| 即时模式 | 每帧都占用 CPU，没有任何东西可以卸载，而且 presence 或布局动画终究还是要重建一棵保留式树。 |
| 把 Core Animation 作为引擎 | 无法回读速度，仅限 Apple，没有确定性，在 CA 的内容模型里没有用于软遮罩或玻璃的自定义着色器。仅把它保留为系统材质（`NSGlassEffectView`、`CABackdropLayer`）的可选镜像。 |
| 叠加式动画栈 | 对线性弹簧来说等价，但状态更多，也更难追踪。 |
| 默认把应用逻辑放到主线程之外运行 | 与同步的平台 API 冲突（Flutter 的线程合并）。如果输入延迟的测量结果要求，再重新考虑。 |

## 难题

1. **嵌套、独立计时的动画下的笔直路径。** 父子节点使用不同的弹簧，或带着混合速度被重定向，会合成出曲线。`Travel::Screen` 修复了单个节点，但自动选择坐标根，以及在飞行途中重新设定父级，都很微妙（Motion 的投影树大约有 2k 行是有原因的）。
2. **缩放期间的内容。** 遮罩 vs 形状 vs 缩放 vs 每帧重新布局。在尺寸动画期间必须重排的文本，会强制每帧都有主线程工作，所以它需要预算和 lint。
3. **主线程/渲染线程的一致性。**
   - 命中测试必须使用*呈现*的几何：点击一个正在移动的行，应该命中你看到的那一行。
   - 虚拟化在渲染线程滚动的背后运行（快速抛掷时的棋盘格现象、按速度确定预渲染区大小）。
   - 提交延迟是一帧，加上从输入到光子的延迟。
4. **presence 的边界情况。**
   - 退出中的父节点内部的退出。
   - 退出节点与新到达节点的 z 序。
   - 正在滚动的滚动容器内部的退出。
   - 移动到另一个父级下的 key（重新设定父级：它应该移动，而不是退出再进入）。
5. **跨越裁剪和滚动祖先的 matched geometry。** 飞行层应该逃出裁剪（Flutter 的 Hero），还是留在它正经过的 chrome 之下（Kit 的“从后面浮现”）？这大概因过渡而异，需要一个 z 策略 API。
6. **macOS 滚动。** 把操作系统提供的动量与 Rune 的橡皮筋、回弹和渲染线程偏移混合起来，再加上 Web 滚轮增量绝不能被两次施加惯性的规则。
7. **确定性。** 跨平台的浮点运算（确定性的 `libm`）、测试中提交应用与转发输入的顺序，以及让带时间缩放的 CA 镜像保持同步。
8. **让系统材质（Liquid Glass）与 Rune 的 Metal 层保持同步。** 要么把轨道镜像为用相同数学运算求值的 `CASpringAnimation`（launcher 的 `eval_ca_spring_spec_at`），要么在关闭 action 的情况下由渲染线程每帧驱动 CA（Scrawl 的固定 `NSPanel` 加单个 `CATransaction`）。两者都有一帧错位的风险。
9. **大规模下的模糊和遮罩开销。** 每个模糊或隔离的分组都有离屏 pass，以及大列表中许多同时发生的退出（限制并发的模糊层数；超过 N 后降级为仅不透明度）。
10. **bounce 为 0 时速度导致的过冲。** 快速抛掷进入临界阻尼弹簧，在物理上会过冲。那算“bounce”吗？Scrawl 做了钳制，这会造成速度断崖。我的默认做法是允许这种物理行为；可选启用的 `no_overshoot` 会钳制*速度*，而不是位置。
11. **动画进行中的热重载**，当节点标识改变形态时（key 类型变了，列表变成了网格）：在退出/进入与尽力而为的 matched 转移之间做决定。
12. **流式文本**（行保持、增长上限）一半属于布局，一半属于这里。文本布局与增长策略之间的接口，需要与文本文档一起设计。

## 开放问题

1. 应用逻辑放在平台主线程上（默认），还是放在单独的应用线程上、配一个很薄的主线程转发器。在决定之前，先在故意让主线程很忙的情况下，测量渲染线程拖拽的输入到光子延迟。
2. v1 就做字段级读取跟踪（`@Observable` 式的 derive），还是只做 model 级？
3. 渲染器每帧重新编码整个场景（Vello 式），还是缓存图层纹理？这决定了渲染线程的预算。与渲染器文档协调。
4. 把动效 linter 的核心规则移植到 Rust，用于进程内的 `trace.assert_clean()`，还是调用 TS CLI？
5. 列表 presence 的默认值：`pop`（退出播放的同时，兄弟节点立即合拢空隙）还是 `hold`（空隙随着退出的播放而合拢）？Kit 的“兄弟节点滑入空隙”两种都适用。需要盲测 A/B。
6. 确认 Kit 的动效预设中提出的语义 token 名称（`snap`、`settle`、`reflow`、`glide`、`morph`、`pop`、`drift`）。Kit 的动效规则仍把旧调色板当作参考。
7. `Origin::Direct` 是否应包含键盘选择的移动？该 skill 说按键是 1:1 应用的，但在 `SNAP` 上滑动的选择*高亮*常常是想要的。大概是高亮做动画，内容不做。
