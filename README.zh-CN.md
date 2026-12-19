# Rune

> 本文为 [README.md](README.md) 的中文翻译，内容以英文原文为准。

一个原生 GPU 渲染的 Rust UI 框架，支持 macOS、Windows、Linux、iOS、Android 和 Web，自带渲染器、文本、布局和弹簧动画（springs）。

每个应用都可以无头（headless）运行，因此智能体（agent）可以渲染成 PNG、导出元素树，并用脚本化输入驱动应用。

<p align="center">
  <a href="demo/rune.mp4">
    <img src="demo/rune-poster.png" alt="运行中的 Rune：真实应用、rune-kit 组件与 GPU 特效" width="100%">
  </a>
</p>

<p align="center">
  <img src="demo/opencode/session-top.png" alt="用 Rune 构建的编程智能体应用" width="100%">
</p>

<p align="center">
  <img src="demo/light/chat.png" alt="带光照效果的聊天界面" width="49%">
  <img src="demo/kit/diff-split-dark.png" alt="左右分栏 diff 组件" width="49%">
</p>
<p align="center">
  <img src="demo/fx/liquid-metal.png" alt="液态金属特效" width="49%">
  <img src="demo/settings-dark.png" alt="设置窗口" width="49%">
</p>

```rust
fn view(s: &State, _: &mut Cx<State>) -> El {
    let t = tok::theme(true);
    let label = text(if s.on { "Lights on" } else { "Lights off" })
        .font(type_::TITLE).color(t.text);
    let knob = el().key("knob").size(18.0, 18.0).radius(9.0).fill(t.knob)
        .absolute(if s.on { 18.0 } else { 2.0 }, 2.0);
    let switch = el().key("switch").role("switch").label("Lights").checked(s.on)
        .focusable(true).size(38.0, 22.0).radius(11.0)
        .fill(if s.on { tok::accent(0, true) } else { t.control_off })
        .motion(motion::SNAPPY)
        .on_press(|s: &mut State| s.on = !s.on)
        .child(knob);
    col().w_full().h_full().center().gap(16.0).fill(t.bg).child(label).child(switch)
}
```

## 配合你的智能体使用

把这个仓库交给你的编码智能体。让它从 [`examples/hello`](examples/hello)、[示例索引](examples/README.md)和 [`crates/rune/README.md`](crates/rune/README.md) 入手，然后通过渲染 PNG 和检查元素树，以无头方式自行验证成果。

> 用 Rune（github.com/anomalyco/rune）帮我做一个 <thing>。从 examples/hello 开始，并以无头方式检查你的成果。

## 添加依赖

```toml
[dependencies]
rune = { git = "https://github.com/anomalyco/rune", rev = "<dev rev>" }
```

Rune 仍处于预发布阶段。请固定到 `dev` 的某个 rev；`dev` 永远不会被改写。Rune 不含任何 vendored crate，
下游工作区也不需要 `[patch.crates-io]` 条目。详见
[依赖 Rune](crates/rune/README.md#depending-on-rune)。如需从内部镜像构建或在无网络环境构建，请参阅
[使用镜像或无网络环境](crates/rune/README.md#from-a-mirror-or-without-network)；每一行
Rune 依赖都必须使用相同的 URL 和相同的 `rev`，
[`scripts/check_rune_pins.py`](scripts/check_rune_pins.py) 会在每次升级时检查这一点。

在 Windows 上，MSVC 工具链（`x86_64-pc-windows-msvc`，rustup 的默认值）只需要 rustup 提示安装的
Visual Studio C++ 构建工具。GNU 工具链（`x86_64-pc-windows-gnu`）还需要
MinGW-w64 的 binutils 位于 `PATH` 中：`windows-link` 通过 `raw-dylib` 导入，rustc 在 GNU 目标上用 `dlltool` 生成这些导入库，
而 rustup 的 `rust-mingw` 自带的 `dlltool` 因缺少它未附带的 `as` 而无法运行
（[rust-lang/rust#140704](https://github.com/rust-lang/rust/issues/140704)）。
请安装 [MSYS2](https://www.msys2.org)，运行 `pacman -S mingw-w64-ucrt-x86_64-binutils`，并把
`C:\msys64\ucrt64\bin` 加入 `PATH`（或使用 `RUSTFLAGS=-Cdlltool=C:\msys64\ucrt64\bin\dlltool.exe` 构建）。

### crates.io 上的开发构建

固定到 `dev` 的 git 修订版（如上）仍是受支持的使用方式。维护者使用
`scripts/publish-crates.sh --version <ver> --rev <rev>` 在 `rune-ui` 名下暂存、验证并发布
由 30 个 crate 组成的 `0.0.0-dev.N` 开发快照（含 `[lib] name = "rune"`、
18 个 `rune-ui-*` 内部 crate、5 个 vendored 分支，以及 6 个公开的配套 crate：
`rune-ui-register` / `rune_register`、`rune-ui-highlights` / `rune_highlights`、
`rune-ui-headless` / `rune_headless`、`rune-ui-mermaid` / `rune_mermaid`、
`rune-ui-kit-core` / `rune_kit_core` 和 `rune-ui-kit` / `rune_kit`）（默认为 dry run；`--publish --wait`
按依赖顺序上传，且不修改已提交的清单）。`rune-ui` 及其配套 crate 的使用者不需要 `[patch.crates-io]` 条目。

### CLI（`rune`）

安装跨平台 CLI（`crates/rune-cli`），即可创建新项目脚手架、验证 Rune 的 pin、运行带保护的热重载 / 监视并重启开发循环，并构建已签名的桌面安装包，全程无需 Bash 或 Python：

```sh
cargo install --git https://github.com/anomalyco/rune --rev <dev rev> rune-cli
rune new my-app
cd my-app
rune dev
rune bundle
```

关于 `rune new`、`rune dev`、`rune bundle`、`rune check`、`rune doctor` 以及 `rune.toml` / `[package.metadata.rune.*]` 选项，请参阅 [`crates/rune-cli/README.md`](crates/rune-cli/README.md)。

[文档](crates/rune/README.md) · [从 React 迁移](REACT.zh-CN.md) · [从 Electron 迁移](ELECTRON.zh-CN.md) · [CLI](crates/rune-cli/README.md) · [组件](crates/rune-kit/README.md) · [在线组件库](https://anoma.ly/rune/components/) · [示例](examples) · [更新日志](CHANGELOG.md)

## 参与贡献

我们不接受 pull request。请让你的智能体[提交 issue](https://github.com/anomalyco/rune/issues)
描述 bug 或想法，我们的智能体通常能很快处理。

如需私下报告安全漏洞，请参阅 [SECURITY.md](SECURITY.zh-CN.md) —— 请勿公开提交 issue。

MIT 许可，© Anomaly。Rune 内置的第三方资源见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.zh-CN.md)。
