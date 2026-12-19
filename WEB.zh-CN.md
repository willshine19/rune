# 在浏览器中运行 Rune 应用

> 本文为 [WEB.md](WEB.md) 的中文翻译，内容以英文原文为准。

Rune 的实验性 Web 目标通过 WebGPU（或 WebGL2）把应用渲染到一块 canvas 上，该 canvas 标记为 `data-rune-canvas`；全窗口页面会先显示一块 CPU canvas（见
[启动时的两块 canvas](#启动时的两块-canvas)）。它使用与原生相同的 Rust
视图、布局、字形图集和着色器。GPU 初始化是异步的；运行时
留在浏览器主线程上，只在有待处理的工作时才请求帧。

## 构建示例

安装 wasm 目标、Python 3.11 或更新版本，以及 Cargo.lock 中指定版本的 wasm-bindgen CLI：

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.129 --locked
scripts/web-build.sh web-hello --out target/web
```

通过 HTTPS 提供整个输出文件夹，包括 `snippets/`。开发时用 `localhost` 上的本地 HTTP 服务器也可以。宿主必须以 `application/wasm` 提供 `.wasm`。
不需要应用服务器、SharedArrayBuffer、COOP 或 COEP 标头。
发布构建会按文件的 SHA-256 对每个 `snippets/<crate>-<sha256>/` 文件夹做内容寻址，并把 16 位十六进制的 `?v=<sha256>` 查询字符串写入生成的 `index.html`（`--dual-gpu` 下还有 `loader.js`），这样 `index.html` 一刷新，CDN 和浏览器缓存就会拿到更新后的 JS、Wasm 和
`wasm-bindgen` snippets。
`--opt` 会额外运行已安装的 `wasm-opt -Oz`；默认构建不需要它。
`--size` 选择更慢、体积更小的发布预设（`CARGO_PROFILE_RELEASE_OPT_LEVEL=z`、
`CARGO_PROFILE_RELEASE_LTO=fat`、`CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1`、
`CARGO_PROFILE_RELEASE_PANIC=abort`），并在 `PATH` 上有 `wasm-opt` 时运行 `wasm-opt -Oz`
（默认构建保持不变，每个 `CARGO_PROFILE_RELEASE_*` 变量仍可在环境中覆盖）。
发布构建会丢弃 wasm 的函数名段，因此 panic 的堆栈显示的是偏移量而不是 Rust 名称；`--names` 为性能分析保留该段，`--dev` 构建则始终保留。
`--size-report`（或 `--report`，以及用于机器可读输出的 `--report-json`）会在临时副本上保留函数名段，同时仍然剥离随产物发布的 `app_bg.wasm`，然后
打印原始、gzip 和 Brotli 体积、各段明细、各 crate 的代码字节数以及最大的函数（安装了 `twiggy` 时还会附带 `twiggy top`/`dominators`）。不带 `--size-report` 时，
脚本会打印原始和 gzip 后的 wasm 体积。要得到对应的传输体积，请在静态宿主上配置 gzip 或 Brotli。

```text
usage: web-build.sh PACKAGE [--example NAME] [--features LIST] [--no-default-features] [--out DIR] [--opt] [--size] [--size-report|--report] [--report-json] [--dev] [--watch] [--no-html] [--names] [--dual-gpu] [--webgl-feature FEATURE]
```

脚本使用工具链自带的 cargo（`rustup which cargo`），而不是 `PATH` 上可能在另一台机器上构建的 `cargo` 包装器，并且在构建后本地 target 文件夹里没有 wasm 时报错退出。设置 `CARGO` 可指定 cargo 可执行文件。

该示例是一个可滚动的消息列表，底部依次是输入框、Send 和 Copy。它的标题
会打开一个外部链接。刷新会重置内存中的消息。

## 编辑与重载

`--dev` 追求构建速度而非体积：使用不带调试信息的 debug 配置，依赖（包括 Rune）为 opt-level 1，你的包不做优化，并放在独立的 `web-dev` target 文件夹中，
因此不会重建发布缓存。它会跳过 `--opt`。wasm 大约是发布体积的两倍；不要发布它。在 `web-hello` 上，改动一行大约 2 秒重建完成，而发布构建需要 12 秒。

`--watch` 会在工作区成员中的文件变化时重新构建（轮询，无需额外工具），
每次构建成功后页面会自动重载。在第二个终端中提供该文件夹：

```sh
scripts/web-build.sh web-hello --dev --watch
python3 -m http.server 8000 -d target/web   # then open http://localhost:8000
```

WebGPU 在 `localhost` 的纯 HTTP 下可用；从其他机器访问时页面需要 HTTPS。在
watch 模式下，脚本会写出 `reload.js`，它轮询同一文件夹中的 `.stamp`，并在构建改变它时重载；生成的页面还会在每次重载时动态为 `app.js` 和
`app_bg.wasm` 加缓存破坏参数（非 watch 构建则改为写入确定性的 16 位十六进制 SHA-256 `?v=` 哈希）。构建失败时页面保持原样。每次构建都会把文件暂存在 `.next` 中，
再重命名到位，并清理过期的、由构建管理的产物，同时保留自定义文件
（如没有标记的 `index.html`、`favicon.ico` 或 `_headers`），因此在构建中途加载的页面
拿到的是同一次构建的 `app.js` 和 `app_bg.wasm`。重载会重置应用状态，除非应用通过 `App::dev_state(save, restore)` 选择保留，它会借助 `sessionStorage` 在 `--dev --watch`
重载之间携带不透明字节（在发布构建中为空操作）。

## 双 WebGPU + WebGL2 构建（`--dual-gpu`）

启用 WebGL2（`rune/webgl`）会把 wgpu 的 GLES 后端和 naga 加入 wasm 二进制。为了在保持 WebGPU 下载体积精简的同时仍能覆盖只支持 WebGL2 的浏览器，请传入 `--dual-gpu`（或其别名
`--split-webgl`）：

```sh
scripts/web-build.sh web-hello --dual-gpu --out target/web
```

`--dual-gpu` 会在输出文件夹中构建两个 wasm 变体：

- `app.js` + `app_bg.wasm`：主要的仅 WebGPU 构建（不带 `webgl`）。
- `app-webgl.js` + `app-webgl_bg.wasm`：WebGL2 回退构建，若 `Cargo.toml` 中声明了该 crate 自己的
  `webgl` feature 就用它编译，否则用 `rune/webgl`（可用
  `--webgl-feature NAME` 覆盖）。
- `loader.js`：一个很小的 ES 模块，在获取任何 wasm 之前先探测 `navigator.gpu && await navigator.gpu.requestAdapter()`。支持 WebGPU 的浏览器只下载 `app.js` + `app_bg.wasm`；没有可用 WebGPU 适配器的浏览器只下载 `app-webgl.js` + `app-webgl_bg.wasm`。构建
  输出会把各变体的 16 位十六进制 SHA-256 哈希写入 `loader.js`（`index.html` 导入
  `./loader.js?v=<sha256>`），因此 `bootRune()` 会分别为所选的 JS 和 Wasm 做缓存破坏。
  在页面 URL 后追加 `?renderer=webgl`（或 `?renderer=webgpu`）可在测试时强制使用某个变体。

自定义的 `--no-html` 页面可以直接复用生成的 loader（传入 `{ cacheBust }` 可
覆盖写入的哈希，传入 `{ versions: null }` 可禁用查询字符串）：

```js
import { bootRune } from './loader.js';
await bootRune();
```

### 浏览器基线与不受支持的浏览器

在探测 `navigator.gpu` 或获取任何 JS/Wasm 包之前，`bootRune()` 会调用
`checkWasmSupport()`，验证 `WebAssembly` 是否可用，确认一个 8 字节的最小模块
能通过验证并完成实例化，并对每个必需的 WebAssembly feature 运行最小探测。

- **默认 feature 基线：** `mutable-globals`、`sign-ext`、`nontrapping-float-to-int`、
  `multivalue`、`bulk-memory` 和 `reference-types`（对应 Chrome/Edge 96+、Firefox 79+ 以及
  Safari/iOS Safari 15.0+）。`scripts/web-build.sh` 还会扫描每个 `wasm-bindgen` 处理前的 `.wasm`
  的 `target_features` 自定义段，查找额外的可选 feature（`extended-const`、`simd128`、
  `relaxed-simd`、`tail-call`、`exception-handling`、`atomics` → `threads`，以及
  `wide-arithmetic`），把合并后的列表记录在 `assets.json`（`wasm_features`）中，并写入
  `loader.js`。
- **内容安全策略（Content Security Policy）：** 提供 CSP 标头的站点必须包含 `script-src
  'wasm-unsafe-eval'`。如果浏览器阻止编译这个 8 字节的探测模块，检查会报告
  `reason: 'csp-blocked'` 和 `unsupported: ['wasm-unsafe-eval']`，而不会下载应用。
- **处理不受支持的浏览器：** 传入 `onUnsupported(unsupported, result)` 来渲染回退
  UI 而不是抛出异常（加上 `throwOnUnsupported: true` 仍会以 `WasmUnsupportedError` 拒绝），
  或者直接调用 `checkWasmSupport()`：

```js
import { bootRune, checkWasmSupport } from './loader.js';

const support = await checkWasmSupport();
if (!support.supported) {
    console.warn(support.reason, support.unsupported);
}

await bootRune({
    onUnsupported(missing, result) {
        document.querySelector('#status').textContent = result.error.message;
    },
});
```

## 代码拆分与懒加载（`--split`）

首帧不需要的大型功能（检查器、设置对话框、图表或
Markdown 编辑器）可以放在 `#[rune::split]` 边界之后，这样浏览器启动时只下载
初始的 `app_bg.wasm`，功能块按需获取：

```sh
scripts/web-build.sh web-split --split --out target/web-split
# Verify determinism, stripped ceilings, symbol ownership, and planted-leak rejection:
node scripts/check-web-split.mjs
```

`--split` 是仅限发布的构建，它会运行 `rune split`，分别优化 `app_bg.wasm` 和每个功能块，把 `split-manifest.json` 写入 `chunk-loader.js`，并暴露
`window.__runeSplitLoad`、`window.__runeSplitPrefetch` 和 `window.__runeSplitChunks`，
使各功能块共享 `main` 的线性内存、间接函数表和栈指针，而不重复
`wasm-bindgen` 胶水代码。

### 用 `rune::split::slot` 接入拆分入口

把 `#[rune::split("inspector")]` 与 `rune::split::slot` 配合使用，这样截止时间、有界重试、
占位渲染以及对过期构建的快速失败处理都会接入 `LazyView`：

```rust,ignore
use rune::lazy::LazyView;
use rune::split::{SplitError, SplitSlot, prefetch_idle, slot};

#[rune::split("inspector")]
async fn load_inspector() -> InspectorRegistry {
    InspectorRegistry::new()
}

struct AppState {
    inspector: SplitSlot<InspectorRegistry>,
}

fn setup(s: &mut AppState, waker: rune::Waker) {
    s.inspector.set_waker(waker);
    prefetch_idle(); // warm manifest chunks during browser idle slices
}

fn poll(s: &mut AppState, _now: f64, tx: &mut rune::Tx) -> bool {
    s.inspector.poll(tx)
}
```

- `SplitSlot<T>` 默认每次尝试的截止时间为 15 秒，对瞬时错误（`SplitError::Fetch`、`SplitError::Compile`、`SplitError::Timeout`）自动做 2 次指数退避重试。
  `SplitError::Stale`（部署的 `build_id` 不匹配）会立即跳过重试，以便 UI 可以
  提示用户重新加载页面。
- `SplitSlot<T>` 可解引用为 `LazySlot<T, SplitError>`，因此 `LazyView::new(&s.inspector)` 和
  `lazy_el(&s.inspector, ...)` 可以直接接受 `&s.inspector`，无需包装胶水代码。
- 首次打开时调用 `s.inspector.load(tx)`，在错误卡片中调用 `s.inspector.retry(tx)`，
  调用 `s.inspector.reset(tx)` 可丢弃任何进行中的 future 并取消其定时器。

### 基于清单的预取（`prefetch` 和 `prefetch_idle`）

- `rune::split::prefetch("inspector")` 会提前开始获取并编译单个逻辑功能块
  （例如在悬停或路由准备时），而不运行任何 `#[rune::split]` 函数体。
  如果预取进行中用户打开了该功能，前台调用会并入同一次
  获取；加载完成后，首次打开直接从缓存提供。
- `rune::split::prefetch_idle()` 读取 `window.__runeSplitChunks()`，并在每个
  浏览器空闲片段（`requestIdleCallback`，回退到 `setTimeout(..., 50)`）中消化一个清单功能块，跳过
  已在加载或已加载的功能块。
- `rune::split::manifest_chunks()`、`rune::split::chunk_state(name)` 和
  `rune::split::is_chunk_loaded(name)` 暴露当前功能块的就绪状态；在原生目标上，预取
  调用是安全的空操作，非空功能块会立即报告为已加载。

### 拆分功能的注册表模式

两种模式可以让 `main` 与沉重的功能代码解耦：

- **应用自有注册表（推荐）：** `#[rune::split]` 入口构造并返回一个
  功能结构体（如 `InspectorRegistry`，见 `crates/rune/examples/split_lazy.rs`），直接存放在应用状态里的
  `SplitSlot<InspectorRegistry>` 中。每个窗口或无头
  `Runtime` 测试都完全隔离，没有共享全局变量。
- **进程级注册表：** 当拆分功能块要在每个页面中一次性注册共享的编解码器、语法高亮语法或
  格式处理器时，调用一个 `#[rune::split]` 初始化函数，它会填充应用定义的
  `OnceLock` / `RefCell` 注册表，并把 `SplitSlot<()>` 解析为 `LazyState::Ready(())`。
## 你自己的页面

只有在没有 `index.html`，或现有的 `index.html` 仍带有
`generated by rune web-build.sh` 注释时，脚本才会写入 `index.html`，因此你自己的页面（比如用了 `App::canvas_id` 和
`fit_content_height`）会被保留。删除那行注释即可保留你对生成页面的修改。`--no-html` 永远不会写入 `index.html`。要在 watch 模式下重载你自己的页面，开发期间添加
`<script src="reload.js"></script>`。

## 给应用一个 wasm 入口

添加一个 `cdylib` 目标和一个仅用于 wasm 的 wasm-bindgen 依赖：

```toml
[lib]
crate-type = ["cdylib", "rlib"]

[target.'cfg(target_arch = "wasm32")'.dependencies]
wasm-bindgen = "0.2"
```

导出一个调用常规 Rune 入口的 start 函数：

```rust,ignore
#[cfg_attr(target_arch = "wasm32", wasm_bindgen::prelude::wasm_bindgen(start))]
pub fn start() {
    rune::run(AppSpec::new("My app", (390.0, 760.0), State::default, view));
}
```

在你应用的工作区中运行 `path/to/rune/scripts/web-build.sh your-package`。脚本
会选择唯一的 cdylib；没有 cdylib 时选择唯一的二进制。`--example NAME` 选择某个 Cargo
示例。`--features LIST` 和 `--no-default-features` 按 cargo 的原样传给应用的构建，
因此应用可以为 Web 关掉浏览器做不到的功能。在 wasm 上要禁用 Rune 的 `hot` 和
`native-file-dialog` feature。你应用里的原生文件系统、进程和线程依赖
也要放到目标条件之后。
传给 Rune 的截止时间请使用 `rune::time::Instant`；在原生平台上它就是 `std::time::Instant`。

## PsychoScript 脚本

用 `rune-psychoscript` 承载 JavaScript 的应用可以直接构建为 `wasm32-unknown-unknown`，
不需要 C/C++ 工具链或 WASI SDK：`psychoscript` 是纯 Rust，因此页面的加载方式
和其他 Rune Web 应用一样。

```sh
scripts/web-build.sh psychoscript-panel --out target/web-psychoscript
node examples/psychoscript-panel/web-proof.mjs target/web-psychoscript target/web-psychoscript-proof
```

## 挂载到页面中

默认情况下，Rune 会追加自己的 canvas、覆盖视口并阻止 body 滚动。
`App::canvas_id("id")` 则改为挂载到页面上已有的 `<canvas id="id">`：

```rust,ignore
// Inline in an article, as tall as its content; the page keeps scrolling.
App::new(spec).canvas_id("chart").fit_content_height().try_run()?;
// Full screen inside a single-page app's route, which owns the canvas.
App::new(spec).canvas_id("route-canvas").full_viewport().try_run()?;
```

内嵌时，canvas 与其父元素同宽，高度为 `AppSpec::size` 的高度（除非 CSS 设置了
高度），或在使用 `fit_content_height` 时与内容同高（此时垂直滚轮和触摸平移
会滚动页面）；安全区边距为零，标题也不会改动 `document.title`。使用
`full_viewport` 时，canvas 与 Rune 自己的一样固定在可视视口上，因此带有
`transform` 或 `filter` 的祖先元素会成为它的包含块；请把它挂载到这类元素之外。

`AppHandle::quit` 会在路由消失时卸载应用：循环停止，GPU 设备被销毁，Rune 的监听器从页面上摘除，它修改过的 body 样式和标题也会恢复。
Rune 会移除自己创建的 canvas；传入的 canvas 会保留，其自身的样式和属性
会恢复，由页面自行移除。同一页面一次只运行一个应用。在另一个应用正在
退出时启动的应用，会等前一个走完后再挂载，因此路由可以在同一个 tick 内切换应用：

```rust,ignore
let handle = app.handle();           // keep it with the route
App::new(spec).canvas_id("route-canvas").full_viewport().try_run()?; // after handle.quit()
```

### 页面生命周期与未保存的编辑

- **在 `pagehide` 时同步刷新（`App::on_quit`）：** 注册 `App::on_quit(|state, tx| ...)`，在浏览器触发 `pagehide`（关闭标签页、重新加载、离开页面或进入前进/后退缓存）或应用以编程方式退出（`Tx::quit` / `AppHandle::quit`）时，同步持久化草稿（例如写入 `localStorage` 或调用 `navigator.sendBeacon`）。Rune 会防止在一次隐藏或退出周期内重复触发（包括 `pagehide` + 旧版 `unload` 回退），并在页面从 bfcache 返回（`pageshow` 且 `persisted === true`）时自动重新装载该钩子。与 `App::on_visibility(false)`（标签页已在后台时会去重）不同，关闭一个隐藏的标签页时 `App::on_quit` 仍会运行。
- **可选的离开站点确认（`Tx::set_confirm_leave` / `App::confirm_leave`）：** 只在应用持有未保存的编辑时调用 `tx.set_confirm_leave(true)`（或用 `App::confirm_leave(true)` 设置初始值），保存后用 `tx.set_confirm_leave(false)` 清除。只有当至少一个存活的应用或岛屿（island）的 `confirm_leave == true` 时，Rune 才会挂上浏览器的 `beforeunload` 监听器（`event.preventDefault(); event.returnValue = ""`），并在干净或已卸载时立即摘除，使干净的标签页保持完整的浏览器 bfcache 资格。

### 同一页面上的多个岛屿

单个 Rune 应用也可以在同一个 DOM 页面上绘制到多个 `<canvas>` 元素中，共享
一个 winit 事件循环和（在 WebGPU 上）一个 GPU 设备，同时让每个 canvas 的监听器、
`ResizeObserver`、焦点/IME 代理和 `[data-rune-a11y]` 镜像保持相互隔离：

- **共享状态（`S`）：** 调用 `app.web_island("board", board_view)`（或 `app.web_island_with(WebIsland::new(...))`，或动态调用 `handle.mount_web_island(...)`）。在任一岛屿中修改 `S`——或通过 `AppHandle::update`——会自动使共享 `S` 的同级岛屿失效并安排重绘。
- **独立状态：** 把 `WindowSpec::new("board", board_spec).canvas_id("board")` 传给 `app.window(...)`，调用 `rune::web::mount_island("board", App::new(board_spec))`，或另外启动一个内嵌的 `App::new(board_spec).canvas_id("board").try_run()?`。
- **干净卸载：** 调用 `IslandHandle::unmount()` 释放该岛屿的 DOM 监听器、`ResizeObserver`、canvas surface、借用的 canvas 属性和 `[data-rune-a11y]` 镜像，而不影响同级岛屿。

### 从 JavaScript 和 React 承载岛屿

在把现有的 React 或 Web 页面逐步迁移到 Rune 时，可在启动时注册具名的 Rust 岛屿，并直接从 JavaScript 驱动它们，无需应用专属的 `wasm_bindgen` 包装器，`rune` 中也不需要 `serde` 依赖：

- **在 Rust 中注册：** 调用 `rune::web::register_json_island`（配合任何 `fn(&str) -> Result<P, String>` 解析器，如 `rune_json` 或你应用自己的 `serde_json`）、`rune::web::register_value_island`（直接解码为 `rune_json::Value`），或用 `rune::web::register_island` 处理自定义的 `JsMountedIsland` 生命周期。
- **从 JS 挂载：** `mount_rune_island(element, name, propsJson)` 接受一个容器 `HTMLElement`（Rune 会创建一个 `100% × 100%` 的子 `<canvas>` 并在卸载时移除，推荐用于 React `<StrictMode>`）或一个现有的 `<canvas>`（卸载时保留）。挂载的岛屿默认 `preserve_host_focus(true)`，不会从宿主页面抢走焦点；省略或空白的 `propsJson` 默认为 `"{}"`。
- **更新与卸载：** 调用 `handle.update(propsJson)` 推送新的 props（通过 `AppHandle::update_island` 入队；无效 JSON 会同步拒绝），调用 `handle.unmount()` 拆除岛屿、其监听器、`ResizeObserver` 以及任何由 Rune 拥有的 `<canvas>`。`unmount()` 是幂等的，丢弃该 handle 也会卸载它。
- **向外发事件：** 把 `IslandHost` 克隆进状态，调用 `host.emit(eventType, detailJson)` 或 `host.emit_value(eventType, &value)`，即可在 `element` 上派发一个冒泡、composed、可取消的 `CustomEvent`。

完整的 Rust + React 包装器（`RuneIsland.tsx` 和 `App.tsx`）见 [`examples/web-react-island`](examples/web-react-island)。

## 启动时的两块 canvas

全窗口页面处于 CPU 渲染器时会持有两个 `<canvas>` 元素：应用的 canvas，
标记为 `data-rune-canvas`，负责接收输入，在 GPU 绘制之前保持透明；以及插在它前面的
一个 2D canvas，标记为 `data-rune-cpu` 和 `aria-hidden="true"`，用于显示
CPU 帧，不接收输入。GPU 的帧上屏之后，CPU canvas 就会被移除。
使用 `CpuFirst::Only`，或 WebGPU 和 WebGL2
都启动失败时，它会在页面的整个生命周期内保留。在 `CpuFirst::Auto` 下，软件/回退的 WebGPU 和 WebGL2 适配器（如 SwiftShader 或
`llvmpipe`）会被拒绝，使页面停留在更快的 CPU canvas 上。在 `GpuLossPolicy::Recover` 下，
WebGPU 设备丢失会触发有界的重新获取（每 5 分钟窗口内 3 次丢失）：全窗口
`CpuFirst` 页面在恢复期间在 CPU canvas 上绘制，恢复后再交还给 GPU，而
`CpuFirst::Off`、`App::web_document` 和内嵌的 `App::canvas_id` 页面会原地暂停，直到
恢复或次数耗尽。当页面永久退出 GPU 回退或耗尽恢复机会（初始
异步失败、着色器被拒绝、交接超时或设备丢失恢复次数耗尽）时，Rune 会调用
`App::on_gpu_fallback`，并在 `canvas[data-rune-canvas]` 上派发一个冒泡、可取消的 `runegpufallback` `CustomEvent`
（`detail: { stage, reason }`）。遇到致命的 GPU 故障时，Rune 还会输出到
`console.error` 并挂载一个 `<pre data-rune-error>` 浮层，除非宿主已处理该
回退（`event.preventDefault()`、在 `runegpufallback` / `on_gpu_fallback` 期间移除或隐藏先前可见的 canvas 或其
容器、调用 `AppHandle::quit()` /
`IslandHandle::unmount()`，或在 `web_document` 上提供 `--html` 的 `[data-rune-static]`）。
`CpuFirst::Off`、`GpuLossPolicy::Terminal`（永不回退到 CPU）、
`App::web_document` 以及内嵌的 `App::canvas_id` 页面启动时没有 CPU canvas。
这两个属性是稳定的钩子：用 `canvas[data-rune-canvas]`
（或 `canvas:not([data-rune-cpu])`）选中应用的 canvas，在启动的每个阶段它都恰好匹配一个元素。
通过 `App::canvas_id` 传入的 canvas 在应用运行期间带有 `data-rune-canvas`，并在
`AppHandle::quit` 之后失去它。

```js
const canvas = page.locator('canvas[data-rune-canvas]'); // not `canvas`: strict mode sees two
await canvas.click();
```

## `wasm32` 上的 panic（`runepanic`）

启动期间（`App::run`、`App::try_run` 和 `rune::web::mount_island`），Rune 会安装一个
带重入保护的 panic 钩子，它会串联此前通过 `std::panic::set_hook` 安装的任何
处理器，并把 panic 和堆栈跟踪输出到 `console.error`。

### 岛屿归属与拆除（`panic = "abort"`）

在默认的 `wasm32-unknown-unknown`（`panic = "abort"`）下，panic 会使 WebAssembly 实例陷入 trap，
并停止共享该模块的所有岛屿。在 trap 生效之前，Rune 的 panic 钩子会：

1. **先断开所有观察者和监听器。** 在派发 `runepanic` 之前，Rune 会运行
   与 `rune::web::shutdown()` 相同的幂等拆除：摘除 JS 输入桥、
   视口和字体监视器、延迟的剪贴板图像定时器、页面生命周期/位置/网络/开发状态
   监听器、WebGPU/WebGL 监视、活动的 `WasmWorker`、待处理的定时器/rAF 回调，以及所有
   `winit` 按 canvas 的 `ResizeObserver`、`IntersectionObserver`、`MediaQueryList` 和 DOM 事件
   监听器，然后取消配置 WebGPU canvas 并销毁自有/共享的 GPU 设备。在 `runepanic` 之前运行
   清理，可保证即使宿主监听器同步调用 `releaseInstance()`，也不会残留失效的回调。
2. **确定归属的岛屿并派发 `runepanic`。** 活动岛屿的 RAII 守卫会跟踪是哪个
   canvas 的视图、输入处理器、定时器/空闲钩子或帧正在运行。`runepanic` 作为冒泡、可取消的 DOM `CustomEvent` 派发，其 `detail: { message, location, phase, island }`，
   直接发到发生 panic 的岛屿的 `<canvas>` 上（该 canvas 还会获得 `data-rune-panic-source="true"`）。
   对于不属于任何岛屿的 panic——例如 `AppHandle::update` 闭包——`detail.island` 为
   `null`，`runepanic` 改在 `window` 上派发，而不是指向主 canvas。所有
   已停止的 canvas 都会获得 `data-rune-panicked="true"`（如果尚未挂载任何 canvas，则设在 `document.documentElement` 上），随后运行任何可达的 `App::on_panic` 回调。

```js
window.addEventListener('runepanic', (event) => {
  const { message, location, phase, island } = event.detail;
  console.error(
    `Rune panicked in ${phase}${island ? ` (island #${island})` : ''}${location ? ` at ${location}` : ''}: ${message}`,
  );
  document.getElementById('reload-banner').hidden = false;
});
```

### 按岛屿隔离（`panic = "unwind"`）

使用 nightly 的 `wasm32` 展开构建时（`-Cpanic=unwind -Ctarget-feature=+exception-handling`，
并配合 `-Zbuild-std=std,panic_unwind`），`App::recover_panics(true)`（以及 `App::recover_panics_with`
/ `App::on_panic`）会传播到共享状态的同级 `WebIsland`，并在
视图、提交、布局、绘制和输入分发中按岛屿捕获 panic。当调用栈上有活动的恢复作用域时，
Rune 的 Web panic 钩子会输出堆栈跟踪并转发给串联的钩子，而不会
把模块标记为已死，也不会拆除同级岛屿。

### 原地重启发生 panic 的实例

要从 abort 模式的 panic 中干净恢复而不重新加载整个页面：

1. **异步编译一次。** 在页面加载时使用 `WebAssembly.compileStreaming(fetch('./app_bg.wasm'))`，
   并在多次重启之间复用编译好的 `WebAssembly.Module`（对超过 8 MB 的二进制，同步的
   `new WebAssembly.Module(bytes)` 在 Chromium 主线程上会失败）。
2. **释放已死的胶水模块。** `scripts/web-build.sh` 会把 `export function releaseInstance()`
   追加到生成的 `app.js`（以及 `app-webgl.js`），它会清除模块作用域中的 `wasm` / `wasmInstance`
   / `wasmModule` / 缓存的内存视图，并让 `FinalizationRegistry` 回调变为空操作，
   这样已死的实例及其线性内存就可以被垃圾回收。
3. **挂载全新的 canvas 和全新的胶水副本。** 用
   全新的 `<canvas>` 节点替换发生 panic 的 `<canvas>` 元素（HTML 会把 canvas 永久锁定在其第一个渲染上下文上），并
   动态 `import()` 一份带缓存破坏参数的全新胶水副本（`./app.js?restart=${Date.now()}`）。
4. **避免顶层 `await` 持有旧的导出。** 从 `async function` 中启动，而不是在
   `<script type="module">` 里使用顶层 `await`：V8 会保留已完成的顶层 await
   模块的生成器，其寄存器可能让上一次 `init()` 的结果及其
   `WebAssembly.Memory` 一直存活。

```js
const compiledModule = await WebAssembly.compileStreaming(fetch('./app_bg.wasm'));
let glue = null;

async function boot(ids) {
  const next = await import(`./app.js?boot=${Date.now()}`);
  await next.default({ module_or_path: compiledModule });
  glue = next;
}

window.addEventListener('runepanic', () => {
  // Defer releaseInstance() onto a microtask so the Rust panic hook finishes chained hooks and
  // any reachable App::on_panic callback before the dead glue's module references are cleared.
  queueMicrotask(async () => {
    const dead = glue;
    glue = null;
    dead?.releaseInstance();
    for (const id of ['island', 'second']) {
      const fresh = document.createElement('canvas');
      fresh.id = id;
      document.getElementById(id)?.replaceWith(fresh);
    }
    await boot(['island', 'second']);
  });
});
```

## 整个网页

`App::web_document()` 让应用成为页面本身，适用于营销站点、文档或文章。
根节点按其自然高度布局，由浏览器滚动文档，因此触控板
惯性滚动、滚动条、Page Down、空格键、页内查找、锚点和前进/后退都是
浏览器自带的行为。canvas 固定在视口上，只绘制页面当前滚动到的那一段；
滚动只移动这一段，不会重建任何东西。

在 canvas 之上，Rune 维护着场景的 DOM 镜像：地标和语义容器
（`main`、`region`、`navigation`、`banner`、`contentinfo`、`complementary`、`article`、
`figure`、`list`、`listitem`、`description-list`、`term`、`definition`、`listbox`、`dialog`、`alertdialog`、`tablist`、`tabpanel`、
`radiogroup`、`menu`、`menubar`、`tree`、`treegrid`、`toolbar`、`table`、`grid`、
`rowgroup`、`row`、`cell`、`gridcell`、`columnheader`、`rowheader`、`form`、`search`、
`status`、`alert`、`log`）、带级别的标题、段落、链接、图片，以及控件
（按钮、`checkbox`、`switch`、`radio`、`tab`、`option`、`menuitem`、`menuitemcheckbox`、
`menuitemradio`、`treeitem`、`combobox`、`progressbar`、`slider`、`spinbutton`、`scrollbar`），各自位于
对应元素所在的位置。状态和值会投射为 WAI-ARIA 属性（`aria-disabled`，不使用
HTML 的 `disabled`，以便禁用的控件仍可被发现，另有 `aria-busy`、`aria-expanded`、
`aria-selected`、`aria-checked`、`aria-pressed`、`aria-level`、`aria-posinset`/`aria-setsize`、
`aria-live`、`aria-description`，以及 `aria-valuemin`/`aria-valuemax`/`aria-valuenow`/`aria-valuetext`），
`[data-rune-a11y]` 镜像根节点会根据场景根节点解析出的方向带上 `dir="rtl"` 或 `dir="ltr"`
（只有当镜像后代解析出的方向与其镜像父节点不同时，才在该后代上设置 `dir`），
在设置了当前 `rune::text::set_language` 标签时带上 `lang`，并把文本对齐投射为逻辑 CSS `text-align: start`/`end`。
在应用模式下，键盘焦点会镜像到 canvas 的 `aria-activedescendant` 焦点代理上，
并带有相同的角色、名称、范围和状态。键（key）会变成元素 id，因此
`#views` 会滚动到键为 `views` 的元素。它的文本是透明的但真实存在，因此浏览器
可以选择和复制它，屏幕阅读器、爬虫和链接预览也能读取它。带有
`El::href(url)` 的元素是一个 `<a href>`：中键点击、Cmd 点击和“复制链接”都可用，普通点击
会在同一标签页中打开。Tab 键会遍历镜像中的链接和按钮；按下一个已启用的
控件会运行该元素的处理器。页面用 `--rune-selection` 和
`--rune-focus` 给选区和焦点环着色，并用 `--rune-sans` 和 `--rune-mono` 设置镜像的字体，请让它们与
应用绘制所用的字体保持一致。

### 浏览器页面翻译

在全窗口、嵌入岛屿和文档模式下，`[data-rune-a11y]` 镜像根节点创建时都带有 `translate="no"` 和 `class="notranslate"`。宿主元素（`<html>` 和 `<canvas>`）不做
改动，因此嵌入岛屿之外的周边内容仍可翻译，后续的
镜像补丁也不会覆盖 `translate`。浏览器的页面翻译器会改写 DOM 文本节点（通常
把它们包进 `<font>` 元素），这只会改变透明的镜像，而
canvas 仍然绘制原始字符串——使屏幕阅读器输出与可见像素产生分歧，并
让 DOM 选择和复制的偏移量失去同步，直到下一次提交更新该节点。把
被改动的镜像文本回灌到 Rune 的布局树是不受支持的，因为注入内联包装元素
和调整词序会破坏按字节范围的样式、内联链接范围、`El::uncopied` 以及虚拟化
行。请用 `rune-i18n` 和 `Cx::system_languages()`（它跟踪
`navigator.languages` 和 `languagechange`）本地化应用 UI，并对
用户撰写的内容使用显式的应用级翻译操作，以保持布局和 canvas 渲染的确定性。

### 静态首帧

`--html out.html` 会在没有 GPU 的情况下布局应用，让入场动效落定，并把
场景写成 HTML 和 CSS：每个元素的布局样式、绘制和文本，使用与
镜像相同的标签。浏览器在 wasm 到达之前就会绘制该页面，没有 WebGPU
（或关闭了脚本）的读者仍能得到一个可读的页面：

```sh
cargo run -p site -- --html dist/index.html --html-widths 360,640,1000 --html-template index.html
```

`--html-widths` 中的每个宽度都会重新布局一次页面；最窄的作为基础，每个更宽的
宽度在有差异之处追加一个 `@media (min-width)` 块，因此布局在所取
宽度之间保持成立。`--html-template` 会填充带有你的 meta 标签的页面中的 `<!-- rune:css -->` 和
`<!-- rune:body -->`。当 Rune 的首帧上屏后，它会在 `web_document` 和全窗口模式下
移除导出的元素（`[data-rune-static]`），保持该区块仍位于
窗口顶部原来的位置，把焦点从带有匹配
`id` 的静态元素移到实时的无障碍镜像（或 canvas），并派发一个冒泡的 `runepresent`
事件。

对于针对特定用户的回访首帧（已登录的仪表盘或上次打开的文档），
可在运行时捕获当前已布局的帧，而不扰动布局、滚动或动画，
使用 `Runtime::snapshot_static_html`、`Tx::snapshot_static_html`（包括在
web `pagehide` 时于 `App::on_quit` 内同步调用）或 `AppHandle::snapshot_static_html`。每个快照
都会强制 HTML/CSS 转义和字节上限（`StaticHtmlOptions::max_bytes`，默认 512 KiB），
并无条件脱敏 `El::secure` 内容（绝不把密码或掩码写入缓存的
HTML），同时把正的文档滚动偏移记录为 `data-rune-scroll-y`。在 `wasm32` 上，
`rune::web::store_static_html`、`load_static_html` 和 `clear_static_html` 会把
自包含的 `StaticHtmlSnapshot::to_fragment` 字符串持久化到 `localStorage`。当图像的
像素来自 `ImageCache::url` 或 `ImageCache::file` 时，会导出为 `<img>`；形状会变成内联 SVG。

对于 grid 布局，导出器会输出 `display: grid`、`grid-template-columns`（单个轨道，以及固定数量、`auto-fill` 或 `auto-fit` 的
`repeat()`，使用 `px`、`%`、`fr`、`auto`、
`min-content`、`max-content`、`fit-content` 或 `minmax()`）、子元素以数字 `line`、`line / line`、`line / span` 或 `span` 形式的 `grid-column` 和 `grid-row`
放置（涵盖
`El::equal_columns`、`El::auto_fit_columns`、`El::auto_fill_columns`、`El::grid_columns`、
`El::grid_place` 和 `El::grid_cell`），以及 `row-gap`、`column-gap`、`align-items`、
`align-self`、`align-content` 和 `justify-content`。其他 grid 属性不会导出：
`grid-template-rows`、`grid-template-areas`、`grid-auto-rows`、`grid-auto-columns`、
`grid-auto-flow`、`justify-items`、`justify-self`、具名网格线、其他放置形式
（如以结束位置锚定的 `auto / line`、`auto / span` 或 `span / line`），以及包含
不受支持的尺寸函数（如 `calc`）的列轨道列表，或空的 `repeat()`（它会省略
`grid-template-columns`）。由着色器绘制的效果（`rune-fx`、材质）不会导出；请给
这类元素设置一个填充色来代替它。

## 图像

`ImageCache::url` 会获取图像并让浏览器用自己的编解码器解码
（在主线程之外，对动画 GIF、WebP 和 APNG 在可用时使用 WebCodecs `ImageDecoder`，
否则使用 `createImageBitmap`），因此 WebP、AVIF 以及 Chrome 能读的其他格式
都可用，并按 EXIF 方向转正。像素经由与
`ImageCache::rgba` 相同的 mip 路径落地，缓存的 waker 会绘制该帧。`ImageCache::file` 在
web 上做同样的事，把它的路径当作相对于页面的 URL，因此同一个调用在两种构建中都能加载打包的资源：

```rust,ignore
let logo = cache.file("assets/logo.webp", 48.0, env.scale); // disk on native, fetched on web
let avatar = cache.url(&user.avatar_url, 32.0, env.scale);  // size and scale matter for SVG only
```

在实现了 `ImageDecoder` 的浏览器（Chrome、Edge 和 Firefox）中，动画 GIF、动画 WebP 和浏览器解码的 APNG（`ImageCache::load`、`load_with_limits`、
`load_mime`、`url` 和 `file`）会通过 WebCodecs `ImageDecoder` 解码每一帧，共用
原生动画播放器的计时、循环
次数以及 256 MiB / `ImageLimits` 的即时帧预算；超出该预算的动画会回退为
仅显示首帧的静态图。在 `ImageDecoder` 不可用的环境（如 Safari）中，GIF、动画
WebP 以及 `url`/`file` 的 APNG 会通过 `createImageBitmap` 回退为首帧（在启用
默认 `png` feature 时，`ImageCache::load` 在所有平台上仍会用 Rust 解码 APNG）。
动画 AVIF（`avis`）和动画 JPEG XL 在 Web 上显示首帧。

SVG（按 `Content-Type` 或 `.svg`/`.svgz` 路径判断）会由 Rune 的渲染器按
所请求的尺寸光栅化，同时在 `Image::intrinsic_size` 上保留文档的 CSS 像素尺寸。
用 Rust 解码的 PNG、APNG 和以 PNG 为底的 ICNS 字节，会在降采样和 mip 生成之前
把内嵌的 RGB ICC 配置文件转换为 sRGB，与浏览器对经由 `ImageDecoder` 和
`createImageBitmap` 解码的格式所做的色彩管理一致。
`ImageCache::load_scaled(bytes, size_pt, scale)` 会把解码出的栅格降采样到适合 `size_pt × scale`
像素（不放大；除非设置了 `ImageLimits::with_stream_animations_over`，否则只取首帧），
再在主线程分片中构建 mip，并直接按该尺寸光栅化 SVG。
任一边超过 8192 像素的图像会在读取像素之前被拒绝，失败的请求或
没有 CORS 标头的跨源图像会解析为 `Image::error`。

对于不带 `Access-Control-Allow-Origin` 提供的跨源栅格 URL，请使用可选的
`El::web_image(url)` 或 `El::web_image_fit(url, fit)`。在 Web 上，Rune 会逐帧把可见的
`web_image` 元素同步到一个仅用于显示的 `<img>` 层（`[data-rune-web-images]`，
`pointer-events: none`，没有 `crossOrigin` 属性），并裁剪到外层的滚动视口和
圆角裁剪区域，不会读取像素，也不会绕过浏览器的 CORS 规则。元素自身的 `fill`
和 `border` 仍留在其后方和周围的 canvas 上；由于 DOM 层位于
canvas 之上，canvas 绘制的浮层、弹出层和着色器无法合成到它上面（对于需要完整 GPU
分层的同源或启用 CORS 的图像，请继续使用
`ImageCache::url` + `El::pixels`）。

系统 `Cursor` 变体会映射到对应的 CSS `cursor` 关键字（包括 `ew-resize`、
`ns-resize`、`nwse-resize`、`nesw-resize`、`n-resize`、`e-resize`、`s-resize`、
`w-resize`、`alias`、`copy`、`wait` 和 `all-scroll`）。`Cursor::Image` 会把 canvas 的 CSS
`cursor` 设为 2x 的 PNG（`image-set(url(blob:…) 2x)`），由浏览器解码它，
并在任何显示器上按其以点为单位的尺寸绘制。

## 字体与浏览器输入

Web 包含子集化的 Inter Regular、Medium 和 SemiBold，外加 IBM Plex Mono Regular（`embedded-fonts` feature，它会启用 `embedded-sans` 和 `embedded-mono`）。要保留内置的 Inter 而省略 `IBMPlexMono-Regular.ttf`（约 152 KiB），可以用 `default-features = false` 和 `features = ["embedded-sans", "web-browser"]` 构建（或使用它的别名 `embedded-inter`；请保持启用 `web-browser`，这样浏览器的 `ui-monospace` 会通过浏览器的平台字体解析，而不是回退到等比的 Inter），适用于你自备等宽字体或依赖浏览器的 `ui-monospace` 的情况；或者启用 `features = ["embedded-mono", "web-browser"]` 来打包 IBM Plex Mono 而不带 Inter。这里
没有系统字体发现。`App::font_url("fonts/brand.ttf")` 会在 GPU 设置的同时、首帧之前获取一个 TrueType、OpenType 或
WOFF2 字体，并把它加入 `AppSpec::fonts`（WOFF2 在 Web 上会在有界的大小限制下
解码）；
在原生平台上则从磁盘读取同一路径。让页面的 `@font-face` 指向同一个文件，这样
浏览器只下载一次，并用 `default-features = false` 构建以去掉内置字体。
把 `AppSpec::fonts` 设为静态字体字节，并把 `AppSpec::families` 设为你的 sans/mono 字体族
名称，用于品牌化、额外的字重、emoji 以及默认字体之外的文字。
例如，把 `include_bytes!("assets/NotoColorEmoji.ttf")` 和你的应用所需的 CJK 字体
并入 `rune_theme_opencode::FONTS` 的静态切片，再把合并后的切片赋给
`spec.fonts`。在 `spec.families` 中保留主题的 sans/mono 字体族名称。
内置或已获取字体未覆盖的字形（如 emoji、CJK 和其他文字）会回落
到浏览器绘制的平台字体（`"Rune Platform"`），在离屏 2D canvas 上使用解析后的
CSS 字体族栈绘制，而不会触发字体下载。

内置的 Inter 被裁剪为拉丁、希腊和西里尔文本（Latin-1、Latin Extended-A、现代
希腊文、西里尔文、标点、箭头和 Mac 的按键符号），体积不到原来的一半。首帧
出现后，应用会从 `app.js` 旁边获取完整字体 `Inter-Regular.ttf`、`Inter-Medium.ttf` 和
`Inter-SemiBold.ttf`；`scripts/web-build.sh` 会把它们复制到那里。裁剪版覆盖的文本
在前后绘制结果相同；其他文本（越南语、多调希腊文、俄语之外的西里尔文，
乌克兰语、白俄罗斯语、塞尔维亚语、马其顿语和保加利亚语除外）在它们到达之前会用回退
字体或方框绘制，而在没有提供它们的宿主上会一直如此，并伴有控制台警告。

### 应用自有字体的首帧子集化

自带品牌字体或 UI 字体的应用可以采用同样的“先裁剪后完整”模式，而不是
用 `include_bytes!` 嵌入完整字体文件：

1. 在 `Cargo.toml` 中禁用 Rune 的内置字体（`default-features = false`，或省略
   `embedded-fonts` / `embedded-sans`（`embedded-inter`）/ `embedded-mono`），这样 Inter 和 IBM Plex Mono 就不会被打包进 wasm。
2. 把每个首帧字体裁剪到启动时需要的文字（例如使用 HarfBuzz 的
   `hb-subset`，保留 `--layout-features='*' --layout-scripts='*' --name-IDs='*' --name-languages='*' --no-hinting`，
   并压缩为 WOFF2），使被覆盖的字形保持完全相同的字体族名称、度量和字距调整。
3. 在 `index.html` 中预加载首帧子集，让浏览器与
   `app_bg.wasm` 并行获取它：

   ```html
   <link rel="preload" as="font" type="font/woff2" href="fonts/brand-first.woff2" crossorigin>
   ```

4. 用 `App::font_url` 注册小的子集（在第 1 帧之前与 GPU 设置一同等待），
   并用 `App::font_url_later` 注册同一字体族的完整字体（在第 1 帧之后获取，
   并就地替换相同字体族、宽度、样式和字重的先前字体）：

   ```rust
   App::new(spec)
       .font_url("fonts/brand-first.woff2")
       .font_url_later("fonts/brand-full.woff2")
   ```

### 按需获取字体

对于大多数会话从不渲染的次要字体族、粗体展示字重或文字回退（如 CJK 或 emoji），
请按需注册字体，而不是在启动时或第 1 帧之后获取：

- `App::font_url_on_demand("Brand Display", "fonts/display.woff2")`（或通过
  `rune::web::register_lazy_font` 动态注册）会保持空闲，直到某个已整形的文本段引用 `"Brand Display"`。
- `App::font_url_for("fonts/noto-cjk.woff2", &[0x4E00..=0x9FFF])`（或
  `rune::web::register_lazy_font_for`）会保持空闲，直到某个已整形的文本段包含这些范围内、
  且没有任何已加载 SFNT 字体覆盖的码点，与 CSS 的 `unicode-range` 一样。
- `App::font_url_on_demand_with(LazyFont::for_family(...).with_weight_range(600.0..=900.0).with_italic(false).with_unicode_ranges(...))`
  （或 `rune::web::register_lazy_font_with`）可添加可选的字重、斜体和 Unicode 范围
  谓词。带有 `unicode_ranges` 的条目会累加注册，这样同一字体族的分片子集
  可以共存，而不会替换先前的分片。
- 当应用已知某个字体即将绘制时，`rune::web::font_url_now("fonts/terminal.woff2")` 会立即启动一次性获取。

每个 URL 最多获取一次：获取进行中时并发或重复的整形运行
会被去重，成功的加载会解码 TTF/OTF/WOFF2，通过 `add_font` 注册，推进
`rune::text::font_epoch()`，并唤醒活动窗口，使文本无缝升级；失败或
损坏的下载只记录一次日志并锁定，不会循环重试。

### wasm 构建中的 ICU 与 Unicode 数据

Rune 的 `wasm32` 文本管线无条件链接以下编译好的 Unicode 数据 crate
（通过自有的 `rune-text`；它们不能通过 feature 关掉，因为布局、双向文本、
文字回退、emoji 路由和换行都依赖它们）：

- **`icu_properties`（`compiled_data` / `icu_properties_data`）**：`BidiClass`
  （`Direction::Auto`）、`Script` 和 `ScriptWithExtensions`（文字回退路由和
  词典文字检测）、`GeneralCategory` 和 `EastAsianWidth`（空白和
  等宽单元格宽度）、`LineBreak`、`WordBreak`，以及 `ExtendedPictographic` /
  `EmojiPresentation`（emoji 路由）。
- **`icu_segmenter`（`compiled_data` / `icu_segmenter_data`，仅规则表）**：UAX #14
  换行和 UAX #29 非复杂文字分词规则表。约 3.8 MB 的 ICU4X
  复杂文字词典（由 `rune-text/segmenter-dictionaries` 启用的中文、日文、泰文、老挝文、高棉文和缅甸文的分词与换行
  词典）在 `wasm32` 上**不会**被链接；
  Rune 改为把这些文字委托给浏览器的 `Intl.Segmenter`。
- **`icu_normalizer`（`compiled_data` / `icu_normalizer_data`）**：
  `rune-text` 自有整形器和双向分析器使用的 Unicode 归一化表。

这些非词典表合计只占 wasm 的一小部分（原始大小约 100–250 KB，
取决于 LTO/DCE，压缩后更小），而内嵌字体（`embedded-fonts`，或单独的 `embedded-sans` / `embedded-inter` 和 `embedded-mono`）和
可选编解码器（`png`、`svg`、`web-video`）才是传输体积的主要部分，可以用
`default-features = false` 去掉。选用独立 `rune-i18n` crate 的应用还会额外引入
`icu_decimal`、`icu_list`、`icu_locale` 和 `icu_plurals` 的数据，用于区域设置格式化。

在 Mac 的浏览器中，文本使用 macOS 字体平滑（`FontSmoothing::On`）绘制，与 Safari、
Chrome 和 Firefox 在那里绘制页面自身文本的方式一致；在其他地方（包括 iPhone 和 iPad）则不使用。
`App::font_smoothing` 可以在两种情况下设置它。

Rust 会向隐藏的 textarea 提供选区两侧各最多 512 个 UTF-16 单元，并按选中范围扩展，同时跳过未变化的镜像。浏览器输入事件提供替换内容；Rune 会校验镜像的
上下文，并在编辑之前把相对窗口的 UTF-16 位置转换为 UTF-8 边界。
组合输入（composition）期间镜像保持稳定，直到提交，并替换正在组合的词的范围。
移动端的 `beforeinput` 换行遵循 Rune 的 Enter 规则：提交，或在多行字段中用 Shift/Alt+Enter 换行。完成的触摸点按会同步聚焦编辑器；
拖动平移则改为滚动，带有惯性和阻尼的边缘回弹。在 iOS Safari 上，隐藏的输入框
保持透明（`opacity: 0`），这样 WebKit 会抑制它原生的选择手柄、呼出菜单栏
和聚焦时的缩放（WebKit r238146）；按设计，长按字段会显示 Rune 自己的
剪切/复制/粘贴/全选菜单，而不是原生 iOS 的呼出菜单栏。如果 iOS 隐藏了
软键盘，但隐藏的输入框仍是 `document.activeElement`（例如使用
硬件键盘或 iPad 的键盘收起键），该字段保持聚焦并像原生 iOS 文本框一样继续绘制
光标，再次点按它会重新呼出键盘。

安全字段使用 `<input type="password">`，带 `autocomplete="current-password"`，并禁用
自动更正、自动大写和拼写检查。每次输入后它都会被清空；
模型中的机密绝不会镜像到 DOM 中。单个字素的 `insertText` 事件会在
光标处追加，而没有 `inputType` 的事件、`insertReplacementText`、多字素的
`insertText`，或元素匹配 `:autofill`/`:-webkit-autofill` 时的任何输入，
会替换字段的整个值（为空时包括清空它）。离开字段会把焦点交还给 canvas，使
快捷键和 Tab 继续生效。连续的指针移动、指针锁定的移动（`El::pointer_lock`）和滚轮事件会等待 rAF。

`El::pointer_lock` 使用 W3C Pointer Lock API：在元素上的主键按下会在 `pointerdown` 用户手势内
同步请求普通的 `canvas.requestPointerLock()`，这样
第一次点击绝不依赖异步重试；一旦 `pointerlockchange` 确认锁定，
它会在支持时就地升级为 `{ unadjustedMovement: true }`（缓存
`NotSupportedError`，使普通锁定保持完好，后续的锁定会跳过升级）。`Cx::pointer_locked()` 会一直为 `false`，直到
`pointerlockchange` 确认 `document.pointerLockElement === canvas`。锁定期间，相对
增量来自 `PointerEvent.movementX`/`movementY`，单位为 CSS 像素（逻辑点，与
`Cx::zoom` 无关），并合并为每个动画帧一次处理器调用。浏览器触发的退出
（Escape、切换标签页或 `document.exitPointerLock()`）和拒绝（缺少手势、Chrome 的
Escape 后冷却期、文档未聚焦或 `pointerlockerror`）会干净地回到未锁定状态
（`Cx::pointer_locked() == false`），使下一次点击可以再次捕获。在浏览器中打开
`web-hello?pointer-lock-proof` 即可试用。

`Tx::copy` 和 `Tx::request_paste` 使用浏览器剪贴板。请在用户输入
处理器中调用它们：权限和瞬时激活规则仍然适用。原生的粘贴事件
无需异步剪贴板读取即可工作。机密复制请求会报告失败，因为
浏览器无法承诺排除在原生剪贴板历史之外，也无法承诺有条件的定时清除。
`rune::clipboard::revision()` 在 Web 上返回 `None`，因为浏览器不提供剪贴板
变更计数器。

对于桌面和 Web 两端通用的拖放区，请附加 `El::on_drop_file_handles`（配合
`El::accepts_extensions`、`El::on_drop_hover`、`El::on_drop_move`、`El::on_drop_rejected_file_handles`、
`El::drop_feedback` 和 `Tx::drop_point`）。在 Web 上，canvas 的 `dragenter`/`dragover`/`dragleave`/`drop`
事件会对 `on_drop_file_handles` 目标做命中测试，无论文本框是否处于聚焦状态，都会交付
带有 `name()`、`extension()`、`mime()`、`size()`、异步 `read()` 和 `js_file()` 的
`FileHandle` 值。
由于浏览器在 `drop` 之前会隐藏被拖入的文件名，带有 `accepts_extensions` 的目标
会在 `dragover` 期间乐观接受，并在放下时按文件名过滤；经命中测试的
放置目标优先于聚焦文本框的文件粘贴，只有在
没有放置目标认领该放置时才回退为粘贴。（`El::on_drop_files` 仍仅限桌面，因为浏览器不暴露
文件系统路径。）

粘贴到聚焦的 Rune 文本框中的文件——或在 Rune 文本框拥有
键盘、且没有 `on_drop_file_handles` 目标认领该放置时拖放到 canvas 上的文件——会以 `ClipboardContent::web_files` 的形式到达该
字段的 `on_input_paste`（或根节点的 `on_paste_content`）：最多
`rune::clipboard::MAX_WEB_FILES` 个浏览器 `File` 句柄，带有名称、类型和大小，没有路径，
也没有读取任何字节。`WebFile::read(max)` 读取应用接收的那些文件，`WebFile::js_file`
把 `File` 本身交给页面 JavaScript（比如用于上传）。只要其 `WebFile` 的任何
克隆还存活，页面就会保留一个句柄，最后一个被丢弃时才释放它；Rust 没有
从事件中取走的句柄会在事件返回时被释放。有些文件会以两种形式出现：粘贴或拖放的
PNG 同时也是 `content.image()`，而第一个被拖入的文件的内容在它是文本（或无类型）文件且不超过 1 MiB 时，
也会作为 `content.text()`；更大的文件则只以句柄形式到达。
密码字段不接收文件，没有钩子的字段仍然只接收文本，因此仅携带文件或图像的粘贴或
拖放在那里不会产生任何变化。

`rune::web::open_url` 接受 HTTP(S) 和邮件链接，并以 `noopener,noreferrer` 打开一个标签页。（`Tx::open_path` 和 `Tx::reveal_path` 仅限桌面，在 Web 上返回 `OpenPathError::Unsupported`。）
请在用户输入处理器中调用它：没有点击或按键处于活动状态时它会返回错误，
因为那时浏览器会拦截该标签页。以其他方式被拦截的标签页（站点的弹窗设置）无法
察觉，因为浏览器不会为 `noopener` 标签页返回窗口，所以 `Tx::open_url_then`
对此报告 `Ok(())`；在这一点重要时，请在按钮旁边显示可复制的链接。
`Tx::open_url_same_tab`（或 `rune::web::open_url_same_tab`）
会改为替换当前页面，并接受相对于页面的链接（`/notes/42`）。单页
应用可以用 `App::same_tab_router` 自行路由这些链接：它会收到页面所在源上每个链接的绝对 URL，
并在已处理时返回 true；否则，以及对于其他源，
浏览器会用 `location.assign` 加载该链接。

要在应用端不写 JavaScript 的情况下实现完整的浏览器历史路由：
- **`Cx::current_url()`**（在视图之外，比如 `App::init` 内，则用 **`rune::web::current_url()`**）会在启动时读取 `window.location.href` 以支持深度链接，并在 `popstate`、`hashchange`、`Tx::push_url` 和 `Tx::replace_url` 之间保持同步。它变化时，视图和 memo 会自动重建。
- **`App::on_url_change`** 在用户通过后退或前进（`popstate`）导航，或更改 URL 片段（`hashchange`）时运行，会对同一 URL 的 `popstate` + `hashchange` 重复触发去重，并在拆除时移除这两个监听器。
- **`Tx::push_url`** 和 **`Tx::replace_url`**（或 `rune::web::push_url` / `rune::web::replace_url`）会安全地调用 `history.pushState` / `history.replaceState`（拒绝非 HTTP 协议，并干净地捕获跨源 `SecurityError`），并更新 `Cx::current_url()`，而不会重新触发 `App::on_url_change`。在实际的原生窗口上它们是安全的空操作；无头的 `Runtime` 测试可以用 `Runtime::current_url`、`Runtime::set_current_url`、`Runtime::notify_url_change` 和 `Runtime::take_history_requests` 检查它们。

```rust,ignore
App::new(spec)
    .on_url_change(|s, url, tx| {
        s.route = Route::parse(url);
        tx.instant();
    })
    .same_tab_router(|href| router.push(href)); // optional: intercept Tx::open_url_same_tab

// In a view (reads startup deep link on frame 1 and stays in sync on Back/Forward):
let route = cx.current_url().map(Route::parse).unwrap_or_default();

// In a handler (updates address bar and Cx::current_url() without reloading):
tx.push_url("/notes/42")?;
tx.replace_url("/notes/42?tab=edit")?;
```
 `Cx::safe_area()` 以点为单位返回上/右/下/左边距（桌面上为零；iOS 和 Android 报告真实的边距）。请在全 canvas 背景内部应用它们。当 `visualViewport` 因
屏幕键盘而缩小时，全窗口 canvas 会保持其布局视口大小；Rune 会滚动外层的垂直滚动视口（`follow_caret`），并用 `translate3d` 把
仍被遮挡的聚焦字段移到可见区域。请保留生成页面的
`viewport-fit=cover` meta 标签和 textarea 的 16 px 字号。

## HTTP 请求（fetch）

Rune 不自带 HTTP 客户端。在 Web 上，应用调用浏览器的 `fetch` API（通过
`web_sys` 或某个 wasm HTTP crate），并把解析后的结果送回 UI 线程。目前有两种模式
可用：

### 所有浏览器：`spawn_local` 和 `AppHandle::update`

适用于每个能运行 WebGPU 的浏览器（不需要 JSPI）。在调用
`app.run()` 之前取得 `App::handle()`，把克隆传给 `App::init`（用于用户触发的请求）和 `App::on_ready`（在首帧呈现之后
启动初始获取），在
`wasm_bindgen_futures::spawn_local` 中运行 `fetch`，并用
`AppHandle::update` 或 `AppHandle::update_if` 在 UI 线程上写入解析后的结果：

```rust,ignore
let app = App::new(spec);
let handle = app.handle();
let init_handle = handle.clone();
let ready_handle = handle.clone();
app.init(move || State::new(init_handle))
    .on_ready(move |_| {
        ready_handle.update(|s, tx| {
            tx.instant();
            start_fetch(s, true);
        });
    })
    .run();
```

在状态中记录请求序号，当较旧的响应在较新的请求之后才完成时，让 `AppHandle::update_if` 返回 `false`，这样过期的结果会被丢弃而不重绘。
当落地的结果在启动后立即到达时，请调用 `tx.instant()`，使第一秒
保持静止。在原生平台上，用 `rune::task::spawn` + `AppHandle::update`，
或用 `rune::Latest` 调用任何阻塞式 Rust HTTP crate，与同一份状态和视图配对。完整的
跨目标示例见 `examples/fetch`（`scripts/web-build.sh fetch --out target/web-fetch`）。

### JSPI 纤程：`rune::task` 和 `Latest`

要在原生和支持 WebAssembly JS Promise Integration 的
Chromium 系浏览器（137+，`wasm-bindgen` 0.2.129）之间共享同步的 `Latest` 或 `rune::task::spawn` 请求代码，
请导出一个 `#[wasm_bindgen(jspi)]` 入口点，并在
`app.run()` 之前调用 `rune::task::start_runners()`：

```rust,ignore
#[cfg(target_arch = "wasm32")]
#[wasm_bindgen::prelude::wasm_bindgen(jspi)]
pub fn start() {
    rune::task::start_runners();
    run_app();
}
```

`start_runners()` 会启动四个 JSPI 纤程，以 8 ms 的时间片运行排队的 `rune::task::spawn` 和 `Latest` 工作。
在任务工作内部，发起请求之前先检查 `rune::task::can_wait()`，并用 `rune::task::wait(&promise)` 在 `js_sys::Promise` 上挂起当前纤程；该纤程等待期间，帧、输入
和其他纤程继续运行。没有调用 `start_runners()` 时（此时任务
工作在主线程的 8 ms 定时器时间片上运行，而不是纤程），或在任务工作之外（如在
`view`、处理器或 `poll` 中），`can_wait()` 返回 `false`，`wait` 返回 `None`。由于
`#[wasm_bindgen(jspi)]` 和 `wait` 需要浏览器支持 WebAssembly JSPI，面向
所有浏览器的应用应跳过 `#[wasm_bindgen(jspi)]` 和 `start_runners()`，改用上面的 `spawn_local` +
`AppHandle::update` 模式。

## 媒体播放

默认的 `web-video` feature 会启用 `Player::url`、`Player::request` 和 `Player::audio`。
`El::video` 在 WebGPU 或 WebGL2 上绘制解码后的视频。音频播放不需要视图，也不需要
GPU。浏览器可能要求一次点击或按键才能开始有声播放。

请使用同源 URL，或允许匿名 CORS 的宿主。HTML 媒体元素无法发送
自定义 HTTP 标头。如果你使用 `MediaRequest::header`，播放器会报告 `PlayerState::Failed`。

要省略浏览器媒体后端和视频着色器，请设置 `default-features = false`，且不要
添加 `web-video`。

## 范围与验证

默认情况下该目标需要 WebGPU；启用可选的 `webgl` feature 可以在
WebGPU 不可用时回退到 WebGL2（用 `--html` 生成的页面在两者都不可用时仍然可读）。`open_window`、
`App::window`（不带 `canvas_id`）以及 `App::overlay` / `AppHandle::overlay` 会作为
canvas 内窗口和浮层合成在主 canvas 之上（在 CPU 2D 和 WebGPU/WebGL2 上都是如此），支持 z 序、
点击聚焦、可拖动的标题栏、边缘调整大小手柄、关闭按钮，以及 `WindowHandle`
的位置/关闭支持。它没有原生菜单、拖出、底层的 `AudioOutput`、`Recorder`、`Thumbnails`、
内置的 HTTP 客户端（见 [HTTP 请求（fetch）](#http-请求fetch)）或热补丁。
浏览器通知（`rune-notify`）在安全的 `Window` 上下文中使用 `Notification` API
（`permission`、`request_permission`、`post`、`remove`，以及让窗口获得焦点的 `on_click`），
而 `rune::taskbar::set_app_badge` 在受支持的环境中调用 `navigator.setAppBadge` / `clearAppBadge`
（否则返回 `AppBadgeError::Unsupported`）。
原生配置类型保持源码兼容，但它们的桌面宿主路径在
wasm 上不会被使用。不受支持的窗口请求会在控制台中警告；Show/Open 会被忽略。
全窗口应用默认从 CPU 2D canvas 启动，再交接给 WebGPU/WebGL2（`CpuFirst::Auto`）；`App::cpu_first(CpuFirst::Only)` 让全窗口页面留在 CPU canvas 上，不请求 WebGPU 或 WebGL2，`App::cpu_first(CpuFirst::Off)` 直接从 GPU 启动，而 `globalThis.RUNE_CPU_FIRST`（`"0"`/`"off"`、`"only"`、`"auto"`）无需重新构建即可覆盖 `App::cpu_first`（`App::web_document` 和内嵌的 `App::canvas_id` 页面总是从 GPU 启动；关于此期间页面的 DOM，见 [启动时的两块 canvas](#启动时的两块-canvas)）。
文档标题跟随 `AppSpec::title`，隐藏的标签页报告 `is_visible() == false`，
`App::on_frame_drawn` 在每个已绘制的 CPU 或 GPU 帧之后于浏览器主线程上运行
（对未变化或被跳过的帧从不运行），与桌面窗口一致；`App::on_frame_encoded` 会把
这些帧中的每一帧报告为 `Drawn`。

功能性验证使用无头 Chromium 和 Playwright：

```sh
node scripts/web-smoke.mjs target/web target/web-proof
```

你自己的测试应使用 `canvas[data-rune-canvas]` 来定位应用（见
[启动时的两块 canvas](#启动时的两块-canvas)）。
请先安装 Playwright 及其 Chromium 浏览器。`PLAYWRIGHT_MODULE` 和 `CHROMIUM_PATH`
可以选择现有的安装。`WEB_ENGINE=webkit` 会尝试已安装的 Playwright WebKit，
并报告它是否有 WebGPU 适配器。该验证会检查 GPU 错误、空闲时的 rAF 请求
和提交、触摸
聚焦与惯性、Unicode 编辑、很长的滑动上下文、预测性替换、
组合输入、选择、粘贴、复制出的模型文本、链接隔离、主题和视口调整大小。
在 Chromium 中，它还会在应用启动之后安装 Playwright 的假时钟，并检查
触摸快速滑动是等待 `clock.runFor`，而不是按真实时间完成：Rune 在每一帧读取页面的
当前 `performance.now()`，因此截图捕获可以逐帧推进它。
`?input-proof` 测试夹具增加了密码输入、Tab/Escape 焦点、移动端 Enter、重新组合、
同一字段的焦点稳定性、连续输入合并以及可见性回归检查。
它的移动端 DPR 检查会走 Safari 风格的 CSS 尺寸回退，因为 Chromium 的设备
模拟不会缩放 `devicePixelContentBoxSize`。这不是真正的 iPhone 键盘、
听写、自动更正或 Safari WebGPU 测试；这些仍需要在设备上验证。

### 用 Playwright 驱动镜像

在应用模式下，`[data-rune-a11y]` 镜像默认是点击穿透的（`pointer-events: none`），因此
`canvas[data-rune-canvas]` 仍是指针输入、光标、拖动、选择和
上下文菜单的唯一所有者。要让现有的 Playwright 套件在不改动的情况下使用标准的 `click()`、`dblclick()`、
`click({ button: 'right' })`、`hover()`、`check()`、`fill()`、`inputValue()` 和 `toHaveValue()`
可操作性检查，请在 wasm 加载之前选择启用（无需重新构建应用），或通过
`App::web_automation(true)`：

```js
await page.addInitScript(() => {
  globalThis.RUNE_AUTOMATION = true;
});
```

启用 `RUNE_AUTOMATION` 时（除 `"0"`、`"false"` 或 `"off"` 之外的任何真值），
镜像的控件会在其布局矩形上暴露 `pointer-events: auto`，把指针和
次键事件转发给 `canvas[data-rune-canvas]` 而不会重复触发 `a11y_press`，并
把镜像的文本框渲染为带同步值的 `<input>` / `<textarea>` 元素（安全的
密码字段保持其 DOM 值为空），同时提供直接替换值的路径，使 `fill()`、
`inputValue()` 和 `toHaveValue()` 即使在未聚焦的字段上也能工作。

不使用 `RUNE_AUTOMATION` 运行时，针对镜像的读取类断言（`toBeVisible()`、
`toHaveText()`、`getByRole()`、无障碍名称、`aria-*` 状态和 `getByTestId()`）可以
直接使用，而交互则通过 `click({ force: true })` 或
`dispatchEvent('click')` 绕过 canvas 命中测试，并先聚焦控件、再用
`page.keyboard.type(...)` 输入文本。

该外壳遵循 PLAN 中以 winit 优先的做法，保留 winit 0.30 的 rAF 和 ResizeObserver
实现。与 research/11 提出的自定义外壳不同，它是在 winit 旁边增加一个感知文档的
textarea，而不是替换 winit。这也推迟了 PLAN 所提议的、在文本输入落地时切换
到自有外壳的计划。该研究中的 EditContext 仍是后续工作。
