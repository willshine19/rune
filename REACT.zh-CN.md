# 将 React 应用迁移到 Rune

> 本文为 [REACT.md](REACT.md) 的中文翻译，内容以英文原文为准。

本指南将 React 的各种模式对应到 Rune 中的等价写法，并指出在逐个界面移植 React 代码库时会悄无声息地出问题的习惯。

如需可运行、可无头测试的并排移植示例，请参阅 [`examples/react-port`](examples/react-port)（`react/App.tsx` 与 `src/lib.rs`、`tests/port.rs` 并列）。若想从 Rune 自身的角度了解它，请参阅 [`crates/rune/README.md`](crates/rune/README.md) 和 [`ARCHITECTURE.zh-CN.md`](ARCHITECTURE.zh-CN.md)。

## 30 秒心智模型

- **一个自有状态 `S`，一个纯视图 `fn(&S, &mut Cx<S>) -> El`。** 组件不持有局部 hook 实例，也没有挂载生命周期；它们就是返回 `El` 的普通 Rust 函数。
- **处理器直接修改 `&mut S`。** `.on_press(|s: &mut S, tx: &mut Tx| ..)` 在帧与帧之间运行，重新运行 `view`，并重新设定弹簧动画的目标。
- **保留的标识挂在 `.key(..)` 上。** 焦点、滚动偏移、文本框状态、出现/消失过渡和弹簧动画轨道，都会跨提交附着在元素的 key 上。
- **静止时零开销。** 悬停/按下样式的绘制无需重建 `view`，并且 `poll` 只有在可见状态确实变化时才能返回 `true`。

## 概念对照表

| React | Rune | 参考位置 |
| --- | --- | --- |
| 组件 + props | 普通的 `fn(&S, &mut Cx<S>) -> El` 或辅助函数 `fn(..) -> El`；没有实例，没有生命周期 | [视图、状态与后台工作](crates/rune/README.md#views-state-and-background-work) |
| `useState` / `useReducer` | 应用状态 `S` 上的字段；处理器接收 `&mut S`（`.on_press(\|s, tx\| ..)`）；reducer 就是由处理器调用的 `fn apply(&mut S, Action, &mut Tx)` | [`el/handlers.rs`](crates/rune/src/el/handlers.rs) |
| `useEffect`、数据获取、定时器 | 用 `App::on_ready` 在第 1 帧之后执行启动工作；`AppSpec::poll`（在帧开始时运行，仅当状态变化时返回 `true`）；用 `rune::Latest<T>` 做 latest-wins 查询；`rune::task::spawn` / `serve`；工作线程中的 `AppHandle::update` / `update_if` | [`tooling.rs`](crates/rune/src/tooling.rs)、[`latest.rs`](crates/rune-core/src/latest.rs)、[`app/handle.rs`](crates/rune/src/app/handle.rs)、[`examples/fetch`](examples/fetch) |
| `useContext` / Provider | 把 `&S`（或 `Theme` / 配置结构体）作为函数参数向下传递；无需订阅任何东西 | [`crates/rune/README.md`](crates/rune/README.md#views-state-and-background-work) |
| 列表项上的 `key` 与虚拟化 | 在每个同级行上使用 `.key(..)`；长的纵向/横向列表用 `El::virtual_rows`，2D canvas用 `El::virtual_items` | [`el/virtual_rows.rs`](crates/rune/src/el/virtual_rows.rs)、[`el/items.rs`](crates/rune/src/el/items.rs) |
| `React.memo` / `useMemo` | 带显式 `Hash` 版本的 `rune::memo(id, version, \|\| El)`，或用 `Tracked<T>` + `region` / `Selector<T>` 实现类似 signal 的被跟踪读取 | [`memo.rs`](crates/rune/src/memo.rs)、[派生数据与响应式区域](crates/rune/README.md#derived-data-and-reactive-regions) |
| `useRef().focus()`、`scrollIntoView` | `Tx::focus(key, ring)`、`Tx::return_focus(key, ring)`、`Tx::scroll_into_view(key)`（以及 `scroll_into_view_in`、`scroll_center`） | [`el/tx/focus.rs`](crates/rune/src/el/tx/focus.rs)、[`el/tx/scroll.rs`](crates/rune/src/el/tx/scroll.rs) |
| Portal、模态框、弹出层、工具提示 | `.modal(click_outside, dismiss)` / `.modal_tx(..)`、`.on_escape(..)`、`.focus_return(trigger)`、`.autofocus()`、`.anchored(key, side, align, gap)` / `.anchored_fit(..)`、`.help(text)` | [`el/focus/modal.rs`](crates/rune/src/el/focus/modal.rs)、[`el/anchor.rs`](crates/rune/src/el/anchor.rs)、[`el/help.rs`](crates/rune/src/el/help.rs) |
| 受控 `<input>` + `onChange` / 提交 | `S` 上的 `TextEdit` 字段、`text_input(&s.field, style)`、`.on_edit(\|s: &mut S\| &mut s.field)`、`.on_input_change(..)`、`.on_submit(..)`；带主题的输入框见 `rune-kit` | [`el/input.rs`](crates/rune/src/el/input.rs)、[`el/text/selection.rs`](crates/rune/src/el/text/selection.rs)、[`crates/rune-kit`](crates/rune-kit/README.md) |
| `onKeyDown`、全局热键 | `.on_key`、`.on_key_preview`、`.key_layer`、`App::on_key_capture`、`AppSpec::on_key` | [`el/focus.rs`](crates/rune/src/el/focus.rs)、[按键路由](crates/rune/README.md#key-routing) |
| CSS / Flexbox / Tailwind | 基于 Taffy Flexbox 和 CSS Grid 的构建器方法（`row()`、`col()`、`grid()`、`.gap()`、`.padding()`、`.grow()`、`.shrink()`）；悬停和按下通过 `.hover(..)` / `.hover_fill(..)` / `.press_fill(..)` 绘制，无需视图提交 | [布局规则](crates/rune/README.md#layout-rules)、[`el/visuals/interaction.rs`](crates/rune/src/el/visuals/interaction.rs) |
| `display: none` | `El::hidden(true)` 隐藏子树但保持其挂载（保留滚动、焦点和输入框状态） | [`el/layout.rs`](crates/rune/src/el/layout.rs) |
| `aria-*`、`role`、`tabIndex`、live region | `.role(..)`、`.label(..)`、作为自动化 ID 的 `.key(..)`、`.focusable(true)`、`.focus_group()`（+ `.focus_follows()`）、`.focus_selected(..)`、`.invalid(..)`、`.described_by(..)`、`Tx::announce(text, LiveRegion::..)` | [`el/a11y.rs`](crates/rune/src/el/a11y.rs)、[`el/focus.rs`](crates/rune/src/el/focus.rs)、[`el/tx/window.rs`](crates/rune/src/el/tx/window.rs) |
| Jest + Testing Library | `Runtime::new(state, view, size, env)` 或 `App::headless_runtime`、`rt.click(key)`、`rt.find(key)`、`rt.key(..)`、`rt.accessibility_json()`、`rt.accessibility_action(..)`、`--snap` / `--tree` | [`runtime.rs`](crates/rune/src/runtime.rs)、[`runtime/api/elements.rs`](crates/rune/src/runtime/api/elements.rs)、[`runtime/api/a11y.rs`](crates/rune/src/runtime/api/a11y.rs) |
| Storybook | `AppSpec::scenes` + `--scene`、`App::playground` + `--playground` | [智能体工具链](crates/rune/README.md#agent-tooling)、[`examples/playground`](examples/playground) |
| 原样使用 JSX（逃生舱） | `rune-psychoscript` 的零构建 JSX/TSX 运行时（`ui.h`、`ui.Fragment`），用于脚本驱动的面板 | [`prelude.js`](crates/rune-psychoscript/src/prelude.js)、[`examples/psychoscript-panel`](examples/psychoscript-panel) |

## 快速对照写法

### 组件、props 与状态（`useState` / `useReducer`）

在 React 中，组件持有局部 hook 槽位，并通过 setter 触发重新渲染。在 Rune 中，状态存放在 `S` 里，事件处理器直接修改 `&mut S`：

```rust
use rune::tok::{self, type_};
use rune::{Cx, El, Tx, col, el, text};

#[derive(Default)]
struct Counter {
    count: i32,
}

fn view(s: &Counter, cx: &mut Cx<Counter>) -> El {
    let t = tok::theme(cx.system_dark());
    col()
        .w_full().h_full().center().gap(12.0).fill(t.bg)
        .child(text(format!("Count: {}", s.count)).font(type_::TITLE).color(t.text))
        .child(
            el().key("increment")
                .role("button")
                .focusable(true)
                .press_on_return()
                .px(14.0).py(8.0).radius(8.0)
                .fill(t.card)
                .hover_fill(t.hover)
                .press_fill(t.press)
                .on_press(|s: &mut Counter, _tx: &mut Tx| s.count += 1)
                .child(text("Add one").font(type_::LABEL).color(t.text)),
        )
}
```

### 数据获取（`useEffect` + abort 标志 -> `App::on_ready` + `Latest<T>` + `poll`）

在 `App::on_ready` 中发起初始请求，这样第 1 帧可以立即绘制（无头 `--snap` 场景也保持确定性）。使用 `rune::Latest<T>`，被取代的请求所返回的过期响应会被自动丢弃：

```rust
use rune::{App, AppSpec, Latest, Tx};

struct State {
    items: Vec<String>,
    loader: Latest<Result<Vec<String>, String>>,
}

fn poll(s: &mut State, _now: f64, tx: &mut Tx) -> bool {
    let Some(result) = s.loader.take() else { return false };
    if let Ok(items) = result {
        s.items = items;
    }
    tx.instant();
    true
}

// Wire once in startup:
// spec.setup = Some(|s: &mut State, waker| s.loader.set_waker(waker));
// spec.poll = Some(poll);
// let app = App::new(spec);
// let handle = app.handle();
// app.on_ready(move |_| handle.update(|s, _| s.loader.request((), |_| Ok(vec![])))).run();
```

### 受控输入、模态框与焦点返回

把每个字段的 `TextEdit` 存放在 `S` 中，用 `text_input(&s.title, style).on_edit(|s: &mut S| &mut s.title)` 绑定它，再让 `.modal_tx(..)` + `.on_escape(..)` + `.focus_return(trigger)` 来管理焦点陷阱、轻触关闭和焦点恢复，无需 ref。完整的带校验的对话框和 live region 播报模式，请参阅 [`examples/react-port/src/lib.rs`](examples/react-port/src/lib.rs)。

## 容易踩坑的 React 习惯

下面每一项，如果从 React 照搬，都会悄无声息地出错或浪费帧预算：

1. **重复的同级 key 默认是被重命名，而不是被拒绝。** 两个带相同 `.key(..)` 的同级元素会被重命名为 `key#dupN` 并给出警告，从而破坏焦点和动画。在测试中启用 `App::strict_keys(true)`（或 `Runtime::strict_keys(true)` / `RUNE_STRICT_KEYS=1`），冲突时会直接 panic。
2. **裸 key 在整个窗口内匹配。** `Tx::focus("save", true)` 和 `Runtime::find("save")` 会解析为窗口中第一个显示的匹配项。当控件在多个面板中重复出现时，请给 key 加作用域（`"modal/save"`、`"item-42"`），或传入 `"parent/child"` 路径。
3. **`memo` 没有 exhaustive-deps 的 lint。** 在 `rune::memo(id, version, || ..)` 中漏掉某个输入，会产生悄无声息的过期子树。请在测试中用 `RUNE_VERIFY_MEMO=1`（或 `rt.verify_memos(MemoVerifyMode::STRICT)`）运行，或者优先使用 `Tracked<T>` + `region` / `Selector<T>`，让读取被自动记录。
4. **被复用的 `memo` 子树保留其旧闭包。** `memo` 内的行处理器必须捕获稳定的 ID（如 `item.id`），绝不能捕获 `Vec` 索引，因为当上方的条目被插入、过滤或删除时索引会移位。
5. **省略一个元素会卸载其保留的状态。** 条件渲染（`s.open.then(|| ..)`）在切换为关闭时会重置滚动偏移、焦点和输入框状态。若需要保持状态存活的 CSS `display: none` 行为，请使用 `El::hidden(true)`。
6. **把悬停状态放在 `S` 里，每次指针移动都会触发提交。** 把 `.on_hover_change` 接到 `S` 中的 bool，会使每次悬停转换都强制进行一次完整的视图提交。请改用 `.hover(..)`、`.hover_fill(..)`、`.hover_border(..)`、`.press_fill(..)` 或 `.hover_group()`，这样视觉反馈无需重建 `view` 即可绘制。
7. **`poll` 始终返回 `true` 会让窗口一直保持唤醒。** 只有可见状态变化时，`AppSpec::poll` 才应返回 `true`。用 `Latest<T>`、`rune::machine::Attempt`，或在 `AppHandle::update_if` 中使用单调递增的请求 ID 来隔离异步回复，使迟到的回复无法覆盖较新的状态。
8. **布局是 Taffy 的 flex/grid，不是浏览器 CSS。**
   - 每个元素默认 `flex-shrink: 0`。
   - 自动高度的 flex 列中，带 `.grow(1.0)` 的滚动容器会塌缩为 `0 pt`，除非某个祖先具有有界高度（`.h(..)` 或 `.h_full()`），并且每个中间列都设置了 `.min_h(0.0)`。
   - 文本不会换行，除非设置了 `.wrap()`。
   - 边框绘制在盒子内部，且不占用布局空间（`0 pt`），除非设置了 `.border_layout()`。
9. **`Cx::window_layout` 会在每个滚动帧重新运行 `view`。** 读取 `cx.window_layout(key)` 会在滚动使该元素移动超过半个点时使视图失效。对于粗粒度的判断，请优先用 `cx.window_layout_with(key, |r| r[1] < 0.0)`；只需要尺寸时则用 `cx.layout_size(key)`。
10. **获得焦点的按钮响应 Space 而不是 Return。** Rune 默认遵循 AppKit：Return 交给 `.default_button()`。移植过来的 Web `<button>` 控件如果期望在获得焦点时按 Return 就能激活，需要加 `.press_on_return()`（主表单操作则用 `.default_button()`）。
11. **获得焦点的文本框会在 `.on_key` 之前消费按键。** 当某个 `TextEdit` 获得焦点时，`.on_key` 会被跳过，以便输入内容到达编辑器。必须在输入时也优先生效的快捷键，应放在 `.on_key_preview(..)` 或 `App::on_key_capture` 中。
12. **Web 构建没有系统字体发现。** 在桌面上通过字体回退渲染的符号字形（`⌘`、`✕`、`▸`、`↻`），在 Web 上会渲染为回退方框，除非把它们打包进 `AppSpec::fonts`（[`WEB.zh-CN.md`](WEB.zh-CN.md#字体与浏览器输入)）。请改为把 UI 图标画成矢量 `Shape`（`canvas(Shape::new().stroke_svg(..))`）或使用打包的 SVG 图标。

## 下一步：阅读并排移植示例

[`examples/react-port`](examples/react-port) 用 React（`react/App.tsx`）和 Rune（`src/lib.rs`）两种方式实现了同一个小型条目收件箱，并附带 Testing Library 风格的无头测试（`tests/port.rs`）和快照场景：

```sh
cargo run -p react-port
cargo run -p react-port -- --scene modal --snap target/react-port-modal.png
cargo test -p react-port
```
