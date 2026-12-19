# 第三方声明（Third-Party Notices）

> 本文为 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 的中文翻译，内容以英文原文为准。

Rune 包含下列第三方资源和库。为满足署名与再分发合规要求，已保留原始版权声明和许可证文本。`crates/rune/assets/`、`crates/rune-text/assets/`、`themes/` 和 `www/public/fonts/` 下内置的字体，以及 `crates/rune-highlights/vendor/` 下内置的语法文件，均在对应资源旁附带各自的许可证文件。

---

## 1. KaTeX 数学字体（`crates/rune-kit-core/assets/math/katex-fonts.pack.deflate`，`rune-kit-core` / `rune-kit` 的 `math` 特性）

内置自 `ratex-katex-fonts 0.1.16`（来源：KaTeX，`https://github.com/KaTeX/KaTeX`）。原文声明及完整的 SIL Open Font License 1.1 文本随附于 `crates/rune-kit-core/assets/math/FONT_NOTICE.txt` 和 `crates/rune-kit-core/assets/math/OFL.txt`。

- **KaTeX Fonts**（20 个 TrueType 字体，保留字体名（Reserved Font Names）为 `KaTeX_*`：`KaTeX_AMS-Regular`、`KaTeX_Caligraphic-Bold`、`KaTeX_Caligraphic-Regular`、`KaTeX_Fraktur-Bold`、`KaTeX_Fraktur-Regular`、`KaTeX_Main-Bold`、`KaTeX_Main-BoldItalic`、`KaTeX_Main-Italic`、`KaTeX_Main-Regular`、`KaTeX_Math-BoldItalic`、`KaTeX_Math-Italic`、`KaTeX_SansSerif-Bold`、`KaTeX_SansSerif-Italic`、`KaTeX_SansSerif-Regular`、`KaTeX_Script-Regular`、`KaTeX_Size1-Regular`、`KaTeX_Size2-Regular`、`KaTeX_Size3-Regular`、`KaTeX_Size4-Regular`、`KaTeX_Typewriter-Regular`）
  - 许可证：**SIL Open Font License, Version 1.1**（`crates/rune-kit-core/assets/math/OFL.txt`）
  - Copyright (c) 2009–2010 Design Science, Inc.
  - Copyright (c) 2014–2018 Khan Academy (KaTeX)

---

## 2. 沙箱化 LaTeX 行间数学排版器（`crates/rune-kit-core/assets/math/ratex-math.wasm.deflate`，`rune-kit-core` / `rune-kit` 的 `math` 特性）

由 `tools/ratex-math-wasm/` 可复现构建（`scripts/build-math-wasm.sh`）：

- **RaTeX**（`ratex-parser`、`ratex-layout`、`ratex-types`、`ratex-font`、`ratex-lexer` `0.1.16`，`https://github.com/erweixin/RaTeX`）—— **MIT License**
- **unicode-normalization**（`0.1.26`，编译进 `ratex-math.wasm`，`https://github.com/unicode-rs/unicode-normalization`）—— **(MIT OR Apache-2.0) AND Unicode-3.0**
- **wasmi**（`wasmi`、`wasmi_core`、`wasmi_ir`、`wasmi_collections` `1.1.0`，原生宿主解释器，`https://github.com/wasmi-labs/wasmi`）—— **MIT OR Apache-2.0**

---

## 3. Chromium Windows 光标位图（`crates/rune/src/input/cursor/*.png`）

18 张 PNG 光标图像，源自 Chromium 的 Windows 光标资源（`https://chromium.googlesource.com/chromium/src` 中的 `ui/resources/cursors/*.cur`，声明于 `ui/resources/ui_unscaled_resources.grd`）。每个 32×32 的 1 位 `.cur` 位图通过逐像素加倍（2× 最近邻）转换为 64×64 的 RGBA PNG，并在 `crates/rune/src/input/cursor.rs` 中保留其原始热点：

- **`Cursor::Cell`（Windows）** —— `cell.png`，来自 `ui/resources/cursors/cell.cur`，热点 `[7, 7]`（于 #582 添加）
- **鼠标中键自动滚动平移光标（Windows 和 Linux，`crates/rune/src/runtime/input/autoscroll.rs`）** —— 11 个文件（`pan_east.png`、`pan_west.png`、`pan_north.png`、`pan_south.png`、`pan_north_east.png`、`pan_north_west.png`、`pan_south_east.png`、`pan_south_west.png`、`pan_middle.png`、`pan_middle_horizontal.png`、`pan_middle_vertical.png`），来自 `ui/resources/cursors/pan_*.cur`，热点 `[16, 16]`（于 #874 添加）
- **`Cursor::Grab`、`Cursor::Grabbing`、`Cursor::ZoomIn`、`Cursor::ZoomOut`（Windows）** —— `grab.png`（`hand_grab.cur`，热点 `[13, 13]`）、`grabbing.png`（`hand_grabbing.cur`，热点 `[13, 13]`）、`zoom_in.png`（`zoom_in.cur`，热点 `[6, 6]`）、`zoom_out.png`（`zoom_out.cur`，热点 `[6, 6]`）（于 #2123 添加）
- **`Cursor::Alias`、`Cursor::Copy`（Windows）** —— `alias.png`（`aliasb.cur`，热点 `[7, 4]`）、`copy.png`（`copy.cur`，热点 `[7, 4]`）（于 #2379 添加）

`ui/resources/cursors/` 没有单独的许可证文件；这些资源适用 Chromium 根目录的 `LICENSE`（**BSD 3-Clause License**）：

```text
Copyright 2015 The Chromium Authors

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * Neither the name of Google LLC nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

## 4. 最小化 Win32 FFI 绑定（`crates/rune-win32/`）

`crates/rune-win32/` 下的 Win32 FFI 声明、结构体/联合体布局、常量、`core` 基础类型以及内部 `raw-dylib` 导入宏，均派生自 Microsoft 的 `windows-rs` 工作区（`https://github.com/microsoft/windows-rs`）：

- **`windows-sys` `0.61.2`** —— **MIT License**（采用 `MIT OR Apache-2.0` 双重许可；此处按 MIT 使用）
- **`windows-link` `0.2.1`** —— **MIT License**（采用 `MIT OR Apache-2.0` 双重许可；此处按 MIT 使用）

上游原文声明随附于 `crates/rune-win32/LICENSE-MIT`：

```text
MIT License

Copyright (c) Microsoft Corporation.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE
```
