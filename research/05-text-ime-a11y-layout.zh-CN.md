# 05 — 文本、IME、无障碍与布局

> 本文为 [05-text-ime-a11y-layout.md](05-text-ime-a11y-layout.md) 的中文翻译，内容以英文原文为准。

*调研日期：2026-10-21*

## 摘要

- **纯 Rust 的文本整形与字体解析在 2026 年已可用于生产（`harfrust` + `skrifa` + `fontique`）。** Google Fonts 的 `harfrust`（`v0.14.0`，2026 年 10 月）已与 HarfBuzz 14.5.1 对齐，直接以零拷贝方式使用 `fontations`/`read-fonts` 的字体表（`ShaperData` + `ShaperInstance`），比 `rustybuzz` 快 10–15%，同时支持可变字体的变体坐标、AAT（`morx`/`kerx`/`trak`）以及 shape plan。搭配 `skrifa`（`v0.42.0`）负责 TrueType/CFF hinting 与 COLRv1，再搭配 `fontique`（`v0.8.0`）负责字体枚举与按文字/语言环境的字体回退。
- **在 Apple 平台保留系统字体度量（`CTFont`），跨平台的文本整形与断行则使用 `harfrust` + `parley`。** 在 macOS 和 iOS 上，系统 UI 字体（`SF Pro`、`SF Compact`、`.AppleSystemUIFont`）依赖光学字号（`opsz`）追踪表（`trak`）以及系统特有的 ascent/descent 规则。双向文本段落布局、混合行内片段以及光标/选区几何使用 `parley`（`v0.12.0`，基于 `parley_engine` + `fontique` + `harfrust` + `skrifa` + `icu4x`），再叠加 GPUI 的两级「未换行 / 已换行」`LineLayoutCache`（`zed/crates/gpui/src/text_system/line_layout.rs:523-698`），这样容器尺寸变化时只需重新计算换行边界，无需重新整形。
- **按亮度量化的字形膨胀，可在不引入亚像素 LCD 色边的前提下解决 Apple 显示器上浅色字深色底的细字问题。** 亚像素 LCD 渲染与透明图层和 GPU 变换不兼容。因此借鉴 Kit 的 GPUI fork（`kitlangton/gpui`）的亮度字形膨胀（`kitlangton/gpui/src/platform/mac/text_system.rs:42-81, 470-564`，commit `2582af8ad0`）：把文字颜色的相对亮度（$0.2126R + 0.7152G + 0.0722B$）量化成 5 个缓存桶（`0..=4`），给 `raster_bounds` 四周各补 `1px`，当 `AppleFontSmoothing != 0` 时用 `set_should_smooth_fonts(true)` 在对应灰度填充下光栅化，并配合线性空间（`sRGB` 帧缓冲）的 alpha 混合。
- **弹簧动画变换的每一帧都不要重新光栅化带 hinting 的字形。** Vello 的 `glifo`（`vello/glifo/src/glyph.rs:1702-1731`）把统一的变换缩放折进 `draw_font_size` 并对 `size.to_bits()` 做哈希，导致字形图集被反复冲刷，并让 120 Hz 弹簧动画的每一帧都出现笔画 hinting 跳变。变换进行期间，应把字形锁定为无 hinting / 线性度量的轮廓，按目标缩放（或按倍频阶梯缩放）光栅化，再用双线性采样；或者把大号 / 主视觉动画文本（`> 28px` 或显式标记）升级为 Rive 风格的逐字形矢量路径（`rive-runtime/src/text/text.cpp:544-592`）。
- **所有文本编辑都用统一的、基于 `SumTree` 的 rope + display map，从单行输入框到数 MB 的缓冲区皆然。** Zed 的并发 B+ 树 `SumTree`（`zed/crates/sum_tree/src/sum_tree.rs`，`TREE_BASE = 6`）以 $O(\log N)$ 时间维护 UTF-8 字节、UTF-16 码元（Apple/Windows/Web 的 IME 都要求）、UTF-32 字符、换行符和软换行显示行，并通过零拷贝的 `Arc` 快照提供读取。
- **桌面端与 iOS 直接实现原生平台 IME 协议，Web 上采用滑动窗口 `<textarea>` + `EditContext` 的混合方案。** 直接实现 `NSTextInputClient`（macOS）、`UITextInput` + `UIEditMenuInteraction` 子类（iOS，借鉴 GPUI 在 `gpui_ios/src/ios/text_input.rs:197-318` 中的延迟 `reconcileTextInput`）、`ITfThreadMgr`/`ImmGetCompositionStringW`（Windows）以及 `zwp_text_input_v3`（Wayland），可避免隐藏原生控件带来的状态失步，同时保留标记文本、候选窗锚定、听写与 Apple Writing Tools。
- **AccessKit（`v0.24` / 2026）是跨平台无障碍的明确赢家，同时可作为 Rune 的智能体检查器树。** AccessKit 现已覆盖 macOS（`accesskit_macos`）、Windows（`accesskit_windows`）、Linux AT-SPI（`accesskit_unix`）、Android（`accesskit_android`）和 iOS（`accesskit_ios`，`accesskit/adapters/ios/src/node.rs`）。每帧构建一份保留式 `accesskit::TreeUpdate`，就能让 VoiceOver/TalkBack/NVDA 与 AI 测试/自动化智能体（`cua-driver`）共用同一棵规范的语义树，包含角色、边界、取值以及确定性的 `ActionRequest` 分发。
- **采用双路径布局架构：通用 Flexbox/CSS Grid UI 用 `Taffy`（`v0.9.x`），虚拟化列表用 `SumTree` 索引的高度缓存，并提供一等公民的布局插值钩子。** `Taffy` 优化充分（M1 Pro 上 1,000 个节点 1.6 ms，Yoga 为 1.5 ms；10 万个 Twitter feed 节点 59 ms 对 84 ms），且符合 LLM 写起来很顺手的 CSS 心智模型；而 `Pretext` + `SumTree` 前缀和高度则消除了 SwiftUI `sizeThatFits` 的 106.4 ms 瓶颈（一项私有的 iOS 布局基准测试），把 500 段落的尺寸变化处理降到 2.6 ms。

---

## 1. 文本整形与字体

### 1.1 `harfrust` 对比 `rustybuzz` 与系统整形器（CoreText / DirectWrite）

| 维度 | `harfrust`（`v0.14.0`，2026 年 10 月） | `rustybuzz`（`v0.20.x`） | CoreText（`CTLine`/`CTTypesetter`） | DirectWrite（`IDWriteTextAnalyzer`） |
|---|---|---|---|---|
| **HarfBuzz 对齐程度** | HarfBuzz 14.5.1（`harfrust/CHANGELOG.md:9`） | 落后 HarfBuzz 约 6–12 个月 | Apple AAT + OpenType 引擎 | Microsoft OpenType 引擎 |
| **字体表后端** | 原生 `read-fonts`（`fontations`），通过 `ShaperData` 零拷贝 | 内置 `ttf-parser` | `CGFont` / `CTFont` | `IDWriteFontFace` |
| **性能** | 比 `rustybuzz` 快约 10–15%；缓存可复用的 `ShaperData` 与 `ShaperInstance` | CPU 上很快，但每个 face 都要重新解析字体表 | 快，但每个 run 有 Objective-C/CF 分配开销 | 快，有 COM 调用开销 |
| **Apple `trak` / AAT（`morx`、`kerx`）** | 支持（`harfrust` 移植了 HarfBuzz 的 AAT 表） | 部分支持 AAT | 参考实现（包括光学字号 `opsz` 追踪） | 不支持 AAT `morx` |
| **跨平台确定性** | 所有系统上字形 ID 与字宽 100% 一致 | 所有系统上 100% 一致 | 仅限 Apple | 仅限 Windows |

**源码调研结论：**
- **`harfrust` 已在 Linebender 与 Servo 生态中取代 `rustybuzz`。** `harfrust` 最初由 Simon Cozens 与 Behdad Esfahbod 发起（`harfrust/CHANGELOG.md:201-215`），现在直接由 HarfBuzz 组织维护，Behdad Esfahbod 和 Chad Brokaw 在持续移植 HarfBuzz 的算法改进（`harfrust/CHANGELOG.md:7-55`）。
- **预解析的字体表缓存（`ShaperData`）与变体实例缓存（`ShaperInstance`）：** 在 `harfrust/src/hb/ot_shaper.rs` 和 `parley/parley/src/shape.rs:146-172` 中，`ShaperData::new(&font_ref)` 一次性预先校验字体表，`ShaperInstance::from_variations(&font_ref, coords)` 则缓存变体轴坐标查找与 feature 存储。整形一个 run 时复用线程局部的 `harfrust::UnicodeBuffer`（`parley/parley/src/shape.rs:424-449`），每个 run 零堆分配。
- **Apple 上 CoreText 与 `harfrust` 的取舍：** GPUI 目前在 macOS 和 iOS 上直接调用 `CTTypesetterCreateWithAttributedString` 与 `CTLineGetGlyphRuns`（`zed/crates/gpui_apple/src/text_system.rs:477-568`）。CoreText 会自动对 `.AppleSystemUIFont`（`SF Pro`）应用 Apple 未公开的光学追踪，但每个文本 run 都要分配 `CFAttributedString` 和 `CFDictionary`，会带来可测量的 CPU 开销：在一项私有的 iOS 布局基准测试中，对 500 个聊天段落做冷启动 `CTFramesetter` 测量耗时 **17.8 ms**（35.5 µs/条），而 SwiftUI `Text.sizeThatFits` 耗时 **106.4 ms**（212.9 µs/条）。

### 1.2 字体加载、解析、hinting 与回退（`fontations`/`skrifa`、`swash`、`fontique`）

- **`fontations`（`read-fonts` + `skrifa` v0.42.0）对比 `swash`：**
  - Google 的 `fontations` 工作区（`skrifa` + `read-fonts`）现已是标准的 Rust 字体栈，被 Chrome（Chromium 中取代 FreeType）、Parley、Vello（`glifo`）和 Bevy 使用。
  - `skrifa`（`fontations/skrifa/src/outline/mod.rs:1-148`）提供完整的 TrueType 字节码解释器、CFF/CFF2 hint 引擎，以及源自 FreeType 的拉丁/CJK **autohinter**（`HintingOptions { engine: Engine::AutoFallback, target: Target::Smooth { mode: SmoothMode::Lcd | Normal, symmetric_rendering: true, preserve_linear_metrics: false } }`）。
  - `swash` 上游实际上已不再维护；Parley 在 `v0.4.0` 中彻底移除了 `swash`（`parley/CHANGELOG.md:191-215`），改用 `harfrust` + `skrifa`。
- **用于系统字体发现与回退的 `fontique`（`v0.8.0`）：**
  - `fontique`（在 `parley/fontique` 内维护）负责跨平台的系统字体集合（macOS/iOS 用 `CoreText`，Windows 用 `DirectWrite`，Linux 用 `fontconfig`，`Android` 用 XML/NDK 字体配置），以及应用注册的内存字体（`register_fonts`）。
  - 整形时（`parley/parley/src/shape.rs:212-345`），`fontique` 按 `icu_properties::CodePointMapData::<Script>` 切分文本，先查询字体族列表，仅对 `.notdef`（`glyph_id == 0`）子簇才回退到 `font_ctx.collection.fallback_families(FallbackKey::new(script, locale))`，并在回退字体间保持可变字体的变体坐标。

### 1.3 可变字体、OpenType 特性与 Emoji

- **可变字体（`wght`、`opsz`、`wdth`、`slnt`、自定义轴）：** `skrifa::MetadataProvider::axes()` 把用户给出的轴标签解析为归一化的 `F2Dot14` 设计空间坐标，同一份坐标会同时用于 `harfrust::ShaperInstance`（处理 `GPOS`/`GSUB` 特性变体与 `HVAR`/`MVAR` 字宽）和 `skrifa::outline::OutlineGlyphCollection`（处理 `gvar`/`CFF2` 插值的字形轮廓）。
- **OpenType 特性：** `harfrust::Feature` 支持任意 4 字节 OpenType 标签（`liga`、`calt`、`dlig`、`tnum`、`onum`、`zero`、`ss01`–`ss20`、`cv01`–`cv99`、`kern`），并可按字节范围限定作用域（`parley/parley/src/shape.rs:178-206`）。
- **Emoji（`COLRv0`/`COLRv1`、`sbix`、`CBDT`/`CBLC`）：**
  - Apple Color Emoji 使用 **`sbix`**（按每个 strike 的 ppem 嵌入 PNG 条带）。
  - Google Noto Color Emoji（Android/Linux/Web）使用 **`COLRv1`**（带线性/径向/扫描渐变、混合模式和 `VARC` 可变复合的矢量绘制图）或 **`CBDT`/`CBLC`**（嵌入的 PNG 位图）。
  - Windows 的 Segoe UI Emoji 使用 **`COLRv0`/`COLRv1`**。
  - Vello 的 `glifo`（`vello/glifo/src/glyph.rs:289-424` 与 `vello/glifo/src/colr.rs`）按优先级依次检查字形表：`skrifa::color::ColorGlyphCollection`（`COLRv0`/`COLRv1`）-> `sbix`/`CBDT` 位图 strike（`image::load_from_memory_with_format(..., ImageFormat::Png)`）-> 普通单色轮廓。

---

## 2. 文本布局

### 2.1 `parley` 对比 `cosmic-text` 与 GPUI 的文本系统

| 引擎 | 整形 / 双向文本 / 断行栈 | 优势 | 劣势 |
|---|---|---|---|
| **`parley`（`v0.12.0`，2026 年 10 月）** | `harfrust` + `skrifa` + `fontique` + `icu4x`（`icu_segmenter`、`parley_bidi`） | `parley_engine`（核心布局）与 `fontique` 分层清晰；支持行内盒（`InlineBox`）、首行缩进（`IndentOptions`）、簇/光标几何、`Alignment::Justify`，`LayoutContext` 预热后零分配。 | 没有开箱即用的跨帧「未换行 / 已换行」行缓存（需要宿主 UI 自行缓存 `Layout`）。 |
| **`cosmic-text`** | `rustybuzz` + `swash` + `fontdb` + `unicode-bidi` | 在 System76 COSMIC 中久经考验；带基础的整形缓存（`ShapeLine` 对 `LayoutLine`）。 | 停留在已过时的 `swash`/`rustybuzz`；行内盒与贴近 CSS 的排版模型都不如 `parley`。 |
| **GPUI（`gpui` + `gpui_apple` / `gpui_wgpu`）** | 平台 `LineWrapper` + `layout_line`（Apple 用 `CoreText`，Windows 用 `DirectWrite`，Linux/Web 用 `cosmic-text`） | 一流的两级 `LineLayoutCache`（`line_layout.rs:523-698`），带按帧纪元淘汰与批量 `reuse_layouts`。 | 各系统各自整形，导致跨平台的断行与字体回退存在细微差异；用手写的边界换行器（`LineWrapper::wrap_line`）而非完整的 UAX #14。 |

### 2.2 双向文本、混合行内片段与断行

- **双向布局（UAX #9）：** `parley` 使用 `parley_bidi`（`parley/CHANGELOG.md:27`）按段落解析嵌入层级，并在断行*之后*按每个换行行重排视觉 run（UAX #9 第 3.4 节的要求），确保在 RTL/LTR/数字混排的 run 中，命中测试（`Cursor::from_point`）与选区矩形（`Selection::geometry_with`）仍然准确。
- **断行（UAX #14）与连字符断词：** `parley` 使用 `icu_segmenter::LineSegmenter` 获取区分语言环境的 UAX #14 断行机会（处理 CJK 的避头尾规则、泰文词典断词，以及紧急情况下的 `WordBreakStrength::BreakAll` / `KeepAll`）。
- **行内盒（药丸标签、徽标、图标、行内代码）：** `parley::LayoutBuilder::push_inline_box(InlineBox { id, index, width, height })`（`parley/parley/src/layout.rs`）作为一个原子簇，直接参与断行、基线对齐与光标导航——这对带 `@mention` 药丸标签、文件芯片和行内状态徽标的聊天 UI 至关重要。

### 2.3 截断、省略号，以及 SwiftUI/TextKit 2 的柔和渐隐遮罩

- **为什么朴素实现的省略号（`…`）布局开销很大：** 每次尺寸变化都要整形省略号字符串并重新整形被截断的行尾，这需要改动字形流。GPUI（`zed/crates/gpui/src/text_system/line_wrapper.rs`）对每个字体/字号只测量一次省略号宽度，并在簇边界处截断；SwiftUI/TextKit 2（`NSTextLayoutManager`）则同时支持字形替换式省略号和视觉渐隐遮罩。
- **用柔和渐隐遮罩代替 `…`：** 在现代的流式聊天与卡片 UI（以及带动画的标签容器）中，宽度变化或 token 流入时，硬替换 `…` 字形会造成刺眼的字符跳变。改为渲染完整整形后的行，裁剪到容器矩形，并在末尾 `16–24px` 上叠加一层**水平 alpha 渐变遮罩**（在线性 alpha 空间，感知 LTR/RTL 方向），则**宽度动画期间无需任何重新整形**，字形永远不会跳变，也能清晰地提示内容溢出。Rune 应同时支持 `Overflow::Ellipsis`（在 `max_lines` 上用缓存的省略号簇替换）和 `Overflow::FadeMask { tail_px: f32 }`（在文本 quad 图元里由着色器计算边缘渐变）。

### 2.4 跨帧缓存已整形的行（Zed 的 `LineLayoutCache` 与 `Pretext`）

- **Zed 的两级 `LineLayoutCache`（`zed/crates/gpui/src/text_system/line_layout.rs:523-698`）：**
  1. **未换行层（`lines`）：** 以 `(SharedString, font_size: Pixels, SmallVec<[FontRun; 1]>, force_width: Option<Pixels>)` 为键。存放 `Arc<LineLayout>`，其中包含已整形的字形位置和 UTF-8 索引。
  2. **已换行层（`wrapped_lines`）：** 以 `(SharedString, font_size, runs, wrap_width: Option<Pixels>)` 为键。当 `wrap_width` 变化时（例如拖动分栏或旋转手机），`layout_wrapped_line`（`line_layout.rs:639-644`）命中缓存的 `unwrapped_layout`，仅在已整形的字宽上运行 `compute_wrap_boundaries`。
  3. **双帧纪元淘汰 + 批量复用：** `LineLayoutCache` 持有 `current_frame` 与 `previous_frame` 两个哈希表（`FxHashMap`）。不需要重新布局的视图调用 `reuse_layouts(range: Range<LineLayoutIndex>)`（`line_layout.rs:523-566`），按索引切片把用到的条目从 `previous_frame` 搬到 `current_frame`，甚至无需对键做哈希。在 `finish_frame()`（`line_layout.rs:586-600`）中两个表交换，`previous_frame` 里陈旧的条目被丢弃。
- **`Pretext` 验证（一项私有的 iOS 布局基准测试）：**
  - 在 iOS 上对 500 条混合 markdown/代码的聊天消息，视口宽度变化后重新测量高度：SwiftUI `sizeThatFits` 耗时 **106.44 ms**，冷启动 `CTFramesetter` 耗时 **17.75 ms**，带缓存的 `CTFramesetter` frame 耗时 **2.60 ms**，Pretext 预先分段的字宽表耗时 **0.23 ms**（比 SwiftUI `sizeThatFits` 快 **462 倍**，不过 Pretext 朴素的空白折叠与 TextKit 2 的连字符断词/字距调整相比有 29% 的高度偏差）。改用未换行 `LineLayout` 缓存中的**精确字形 run 字宽**，可获得 Pretext 级别的尺寸变化处理速度（**500 个段落 < 1 ms**），且**高度偏差为 0%**。

---

## 3. 字形渲染

### 3.1 字形图集（灰度 vs 亚像素抗锯齿）与 GPU 矢量轮廓

| 技术 | 10–16pt 下的清晰度（2x Retina / 1x 低 DPI） | 内存与带宽 | 任意 2D/3D / 弹簧缩放的开销 | 对 Rune 的结论 |
|---|---|---|---|---|
| **灰度蒙版图集 + 亮度膨胀（`kitlangton/gpui`）** | 在 2x Retina 和 1x 上都很出色（`skrifa` hinting + 5 级亮度膨胀） | 低（`R8Unorm` 1 字节/像素；emoji 用 `RGBA8` 4 字节/像素） | 固定缩放下很快；若按缩放帧重新光栅化则冲刷图集 | **UI 文本的主路径** |
| **亚像素 LCD 图集（`RGB` ClearType/FreeType LCD）** | 在 1x 非 Retina 的水平 RGB 面板上最锐利 | 图集内存 3–4 倍；需要双源混合（`blend_src1`） | 在旋转、缩放、非 RGB 子像素排列（OLED）或非预乘合成下失效 | **避免使用**（macOS 自 Mojave 起已废弃，在 OLED/移动端/旋转图层上会出错） |
| **SDF / MSDF 图集** | 在 11–14pt 的 UI 字号下较差（圆角、CJK/汉字笔画粗细失真） | 中等（离线生成，或逐字形的生成器很慢） | 无限缩放都很平滑 | **UI 文本避免使用** |
| **Slug（Lengyel 的 GPU Bezier 求值）** | 任意缩放下都是精确的无 hinting 轮廓 | 紧凑的曲线/分带纹理 | 缩放/3D 下完全没有图集冲刷；每个覆盖像素的片元着色器 ALU 更高；11–13pt 下没有笔画 hinting | 可选的主视觉/3D/canvas 文本路径（专利已于 2026 年进入公有领域 / 开源，或通过 `glifo`/Vello compute 实现） |
| **Vello / `glifo` 的 CPU 缓存图集（`vello/glifo/src/glyph.rs`）** | 良好（`skrifa` hinting 过的轮廓经 `vello_common::kurbo` 的条带生成器光栅化到货架式打包的 `AtlasPage`） | 低（`PlainMask` + `Color` 图集） | 目前把变换的 `t_d` 吸收进 `draw_font_size`（`glyph.rs:1702-1731`），缩放动画时冲刷缓存 | 借鉴 `glifo` 的 `skrifa` + `COLRv1` + `sbix` 管线，并**修复**其变换缩放的键行为 |
| **Rive 直接矢量路径（`rive-runtime/src/text/text.cpp:544-592`）** | 由 GPU 路径渲染器细分/光栅化的精确无 hinting 矢量曲线 | 零字形图集 | 原生的逐字形 `TextModifierGroup` 仿射变换，以及 120 Hz 的可变字体轴关键帧动画 | **用于主视觉 / 动画 / 路径扭曲文本（`TextRenderMode::Vector`）** |

### 3.2 macOS 字体平滑、笔画加深，以及 Kit 的 GPUI fork（`kitlangton/gpui`）的亮度字形膨胀

**为什么朴素 GPU 渲染器里的文字在 macOS 上显得「太细」或「发灰」：**
1. **伽马混合误差：** 直接在非线性的 sRGB 空间混合线性覆盖率蒙版 $\alpha$，即在 sRGB 中计算 $C_{\text{out}} = \alpha C_{\text{fg}} + (1 - \alpha) C_{\text{bg}}$，会让中间调变暗，使深色底上的浅色文字比浅色底上的深色文字少掉约 20–30% 的感知笔画粗细。
2. **仅 alpha 上下文中 CoreGraphics 的 `AppleFontSmoothing` 行为：** 把字形光栅化到单通道的 `kCGImageAlphaOnly` 位图（`gpui_apple/src/text_system.rs:429-434`）时，调用 `CGContextSetShouldSmoothFonts(cx, true)` 会让 CoreGraphics 应用**笔画加深（合成加粗/膨胀）**——但 CoreGraphics 是按 `CGContext` 中当前填充色的*亮度*来调节膨胀强度的！如果 GPU 渲染器只用固定的白色（`1.0`）或黑色（`0.0`）填充色把字形一次性光栅化进仅 alpha 的图集，那么要么浅底深字显得过粗，要么深底浅字显得过细。

**Kit 的 GPUI fork（`kitlangton/gpui`）的亮度字形膨胀如何工作（`kitlangton/gpui/src/platform/mac/text_system.rs`，commit `2582af8ad0`）：**
- **5 桶相对亮度量化（`text_system.rs:42-69`）：**
  ```rust
  pub(crate) const GLYPH_DILATION_LEVELS: u8 = 5;

  pub(crate) fn glyph_dilation_for_color(color: Hsla) -> u8 {
      if !font_smoothing_enabled() {
          return 0;
      }
      let rgba = color.to_rgb();
      let luminance = 0.2126 * rgba.r + 0.7152 * rgba.g + 0.0722 * rgba.b;
      (luminance * (GLYPH_DILATION_LEVELS - 1) as f32)
          .round()
          .clamp(0.0, (GLYPH_DILATION_LEVELS - 1) as f32) as u8
  }
  ```
- **系统默认值检测（`text_system.rs:71-81`）：** 通过 `OnceLock` 只读取一次 macOS 的 `NSUserDefaults::standardUserDefaults().integerForKey("AppleFontSmoothing")`；值 `!= 0` 时启用（与 macOS 默认值 `2` 一致）。
- **缓存键与边界补边（`text_system.rs:470-499`）：** `RenderGlyphParams` 包含 `dilation: u8`（`0..=4`）。当 `font_smoothing_enabled()` 为真时，`raster_bounds` 在四边各补 `1px`（`origin - (1, 1)`、`size + (2, 2)`），让膨胀后的字形笔画不会在图集瓦片边界被裁掉。
- **光栅化（`text_system.rs:537-564`）：** 在 `rasterize_glyph` 内，当 `params.dilation > 0` 时：
  ```rust
  let luminance = params.dilation as f64 / (GLYPH_DILATION_LEVELS - 1) as f64;
  cx.set_should_smooth_fonts(true);
  cx.set_gray_fill_color(luminance, 1.0);
  ```
  这会向 CoreGraphics 提供精确的、以 25% 为步长的灰度亮度（`0.0, 0.25, 0.50, 0.75, 1.0`），在浅色和深色主题下都产生地道的 macOS 笔画粗细，同时把图集增长限制在当前前景亮度桶的数量以内（每个主题通常是 2 个桶：主文本 + 弱化文本）。
- **`skrifa`/FreeType 上的跨平台等价做法（`Windows`/`Linux`/`Android`）：** 在非 Apple 平台上使用 `skrifa` + CPU/GPU 轮廓光栅化时，在轮廓空间应用 FreeType/Adobe CFF 的**笔画加深**（`darken_x = 0.025 * ppem`，并按前景与背景的亮度对比度调节），或在字形片元着色器里做线性空间的覆盖率伽马调整（$\alpha' = \alpha^{1.0 / \gamma_{\text{contrast}}}$）。

### 3.3 为什么 SDF / MSDF 不适合小号 UI 文本

- **单通道 SDF** 无法保留尖锐的转角（只有一个距离值，在与光栅网格不同的缩放下重建时每个转角都会变圆），使 `11–14pt` 无衬线字体的笔画（`I`、`l`、`m`、`n`）看起来模糊或呈团块状。
- **多通道 SDF（MSDF）** 通过在 R/G/B 通道中编码到两条边线段的有符号距离并取 `median(r, g, b)`，保留了由两条边形成的尖锐转角。但是：
  1. 每个纹素内有 >2 条边汇聚的复杂字形（常见于 `11–14pt` 的 CJK 表意文字、`@`、`%`、`&` 以及衬线连接处），除非 MSDF 纹素分辨率很高（每个字形 `32x32` 到 `64x64`），否则会出现**伪边缘瑕疵（尖刺和缺口）**。2.对新遇到的 CJK/Unicode 字形按需在 CPU 上生成 MSDF，比扫描线覆盖率光栅化**慢 10–30 倍**。
  3. MSDF 作用于无 hinting 的轮廓，在 1x/2x 显示器上的 `10–15pt` 下会丢失与像素网格对齐的笔画。

### 3.4 亚像素定位（`4` 个水平 × `1` 个垂直相位）

- 没有亚像素定位时，把字形原点吸附到整数设备像素会造成字间距不均（缓慢滚动或调整字距时出现「跳舞的字母」）。
- GPUI（`zed/crates/gpui/src/text_system.rs`，Retina 上 `SUBPIXEL_VARIANTS_X = 4, SUBPIXEL_VARIANTS_Y = 1`）和 Vello 的 `glifo`（`vello/glifo/src/glyph.rs:437-465`，`SubpixelAxis::Four` = `0.0, 0.25, 0.5, 0.75`）都把设备像素 X 坐标的小数部分量化为 **4 个水平亚像素相位**（`u8` `0..=3`）和 **1 个垂直相位**（因为水平文本的基线在垂直方向上对齐到整行）。
- **来自 `glifo/src/glyph.rs:444-465` 的重要优化：** 当字号超过阈值（`OPTICAL_SIZE_THRESHOLD` 约为 `24–32px` 设备像素）时，亚像素相位量化降为 `SubpixelAxis::Two` 或 `One`（整数像素吸附），避免大标题上图集膨胀，因为 `0.25px` 的偏移在那里无法察觉。

### 3.5 弹簧变换下的动画文本（为什么文字会抖动，以及 Apple / Figma / Rive 如何解决）

**朴素图集渲染器（包括 Vello `glifo`）中的 bug：**
- 在 `vello/glifo/src/glyph.rs:1702-1731`（`GlyphScaleProperties::new`）中，当绘制变换带有统一或轴对齐的缩放（`t_a`、`t_d`）时，`glifo` 会把 `t_d` 直接折进 `draw_font_size = font_size * t_d`，并以 `size: draw_font_size.to_bits()`（`u32`，`glyph.rs:480-523`）作为字形缓存的键。
- 在 120 Hz 的弹簧缩放动画（例如 `scale: 0.92 -> 1.02 -> 1.00`）中，`draw_font_size` 在 500 ms 内会取到 60 多种不同的 `f32` 位模式。更糟的是，如果启用了 hinting 或整数字宽取整，笔画会在像素列之间跳动（「游动 / 抖动的字母」），字形图集在每一帧都被冲刷。

**生产级引擎如何解决动画文本：**
1. **Apple CoreAnimation / SwiftUI（`CATextLayer`、`.drawingGroup()`、`NSStringDrawingOptions`）：**
   - 对于标准的图层变换（`scaleEffect`、模态弹簧入场），CoreAnimation 把文本图层缓存在其**目标（`1.0x`）contentsScale**（或最高倍频缩放）下，并在 GPU 合成器中以双线性纹理过滤 + 线性度量字宽来施加弹簧变换（`CTFontCreateWithFontDescriptor` 搭配 `kCTFontLinearMetricsAttribute` / 亚像素定位）。
   - 对于 SwiftUI 的 `matchedGeometryEffect` / 可变字体过渡，Apple 在两张预光栅化的缩放快照之间插值，或切换为无 hinting、亚像素定位的轮廓（`preserve_linear_metrics: true`）。
2. **Figma（WebGL / WebGPU canvas 渲染器）：**
   - Figma 在某个离散缩放级别静止时通过缓存的字形纹理渲染文本；在连续缩放/弹簧动画期间，要么从字形图集中采样最近的更高二次幂 mip 倍频并使用线性度量，要么在 GPU 上渲染矢量字形网格。
3. **Rive（`rive-runtime/src/text/text.cpp:544-592`、`text_modifier_group.cpp`）：**
   - Rive 从不对场景文本使用位图字形图集。每个整形后的字形轮廓都被提取为归一化 em 空间中无 hinting 的 `RawPath`（`rive-runtime/src/text/text.cpp:544-592`），由 Rive 的 GPU 矢量渲染器（PLS / atomic feathering）在逐字形的 `Mat2D` 变换下直接渲染（`TextModifierGroup::transformGlyph` 支持逐字符的不透明度、旋转、缩放、位置，以及 120 Hz 的可变字体轴关键帧动画，全程无需图集重新光栅化）。

**Rune 对动画文本的混合规则：**
- **静态与滚动的 UI 文本（`<= 28pt`，没有进行中的缩放/旋转动画）：** 带 hinting（1x 上 `skrifa` 用 `preserve_linear_metrics: false`，$\ge 2\text{x}$ Retina 上用无 hinting/轻 hinting 的 `preserve_linear_metrics: true`）+ 4 倍水平亚像素相位 + 图集中的 5 级亮度膨胀。
- **处于进行中的缩放/旋转弹簧变换内的文本：** 自动把文本图元切换为**与变换无关的图集采样**：以 `ceil_octave(max_expected_scale) * font_size` 为字号、`preserve_linear_metrics: true` 光栅化一次，并使用小数的 GPU quad 位置（变换期间**不要**把字形 quad 吸附到整数设备像素！），采样时用双线性过滤 + 轻度锐化。
- **主视觉 / 动感排版（`> 28pt`，或显式的 `.textRenderMode(.vector)` / 逐字形 `TextModifier`）：** 绕过位图图集，把无 hinting 的 `skrifa` 轮廓直接送入 Rune 的 GPU 矢量路径管线（Vello/Slug 风格的曲线求值），实现 Rive 级别的逐字符弹簧编排以及可变字体的字重/字宽动画，且没有任何图集流量。

---

## 4. 文本编辑（从单行输入到富代码/散文编辑器）

### 4.1 选区、光标、双向光标移动与 affinity

- **选区表示：** 每个选区都是有序或有方向的一对 `Selection { start: usize, end: usize, reversed: bool, goal_column: Option<f32> }`（UTF-8 字节偏移），并附带 `Affinity::{Upstream, Downstream}`（`parley/parley/src/cursor.rs`）。
- **为什么 `Affinity` 必不可少：** 在软换行边界处，字节偏移 $k$ 对应**两个不同的屏幕位置**：第 $i$ 行的末尾（`Affinity::Upstream`）和第 $i+1$ 行的开头（`Affinity::Downstream`）。同样，在 LTR/RTL 双向边界处，一个字节偏移会对应分裂光标的两个视觉 X 位置。`parley::Cursor` 直接编码 `(index: usize, affinity: Affinity)`，并通过 `Cursor::geometry(&layout, size)` 计算视觉几何。
- **字素与单词导航（UAX #29）：**
  - 左/右方向键按**扩展字素簇**（`icu_segmenter::GraphemeClusterSegmenter` 或 `unicode-segmentation`）移动，因此多码点 emoji（家庭 ZWJ 序列 `👨‍👩‍👧‍👦`、肤色修饰符、旗帜对）和组合符号都能被正确移动和删除（`Backspace` 对 `Delete`）。
  - Option+左/右（macOS）/ Ctrl+左/右（Windows/Linux）与双击选词使用 UAX #29 的单词边界，并通过字符类别表（`Alphanumeric`、`Punctuation`、`Whitespace`，以及代码输入框可配置的 `word_characters`，如 `_` 或 `$`）定制。
  - 三击选中逻辑段落（加修饰键则选视觉行），拖动时通过锚定最初的单词/行范围，按单词（双击拖动）或按行（三击拖动）扩展选区（`gpui_ios/src/ios/text_input.rs` / `zed/crates/editor`）。

### 4.2 缓冲区数据结构：rope 对比 Zed 的 `SumTree`

| 数据结构 | 每节点内存 | 并发快照 | 多坐标索引（UTF-8、UTF-16、行、显示换行） | 使用者 |
|---|---|---|---|---|
| **`String` / 间隙缓冲区** | 连续的 `Vec<u8>` | 需要完整克隆 | UTF-16 或行号需要 $O(N)$ 扫描 | 朴素的单行输入框 |
| **`ropey`** | UTF-8 块组成的 B 树 | 写时复制（`Arc`） | UTF-8、字符、行；后来加入了 UTF-16 转换，但没有自定义的汇总维度 | Helix、cosmic-text |
| **Zed `SumTree` + `Rope`（`zed/crates/sum_tree/src/sum_tree.rs`、`zed/crates/rope`）** | 基于 `Arc` 的 B+ 树（`TREE_BASE = 6`，每节点最多 12 个子节点） | $O(1)$ 无锁 `Clone` | 任意 `Summary` trait + 多个同时存在的 `Dimension` 类型（`usize` 字节、`Point`、`PointUtf16`、`OffsetUtf16`、`Chars`） | Zed（`Buffer`、`DisplayMap`、`WrapMap`、`FoldMap`、`BlockMap`） |

**为什么 Rune 应借鉴 Zed 的 `SumTree` + `Rope` 模式（`zed/crates/sum_tree/src/sum_tree.rs:1-140`）：**
- `SumTree<T>` 的每个节点都存储聚合后的 `T::Summary`。对 `Rope::Chunk` 来说，`TextSummary` 记录 `len: usize`（UTF-8）、`len_utf16: OffsetUtf16`、`lines: Point`（行/列）、`first_line_chars`、`last_line_chars` 和 `longest_row`。
- **UTF-8 字节偏移**（Rust/`harfrust`/`parley` 使用）与 **UTF-16 码元偏移**（macOS `NSRange`、iOS `UITextPosition`、Windows `ImmGetCompositionStringW` 以及 Web `EditContext`/`HTMLTextAreaElement` 强制要求）之间的转换，只需一次 $O(\log N)$ 的 B+ 树遍历（`rope.offset_to_offset_utf16(byte_offset)`），消除了含大量 emoji 的输入中 UTF-16 代理对崩溃这一头号来源！
- 更妙的是，**完全相同的 `SumTree` crate** 既驱动文本缓冲区，也驱动**虚拟化列表的前缀和高度**（第 7 节）。

### 4.3 撤销/重做分组、`DefaultKeyBinding.dict` 与系统文本服务

- **撤销/重做的事务分组：** 把 `300 ms` 打字窗口内连续的字符插入（遇到空白/换行、粘贴、光标跳转或退格切换时中断）合并为一个撤销事务，记录 `(transaction_id, timestamp, selection_before, selection_after, Vec<Edit>)`。
- **GPUI 中 macOS `DefaultKeyBinding.dict` 的 bug 及修复方法：**
  - 在 `zed/crates/gpui_macos/src/window.rs:3513-3531` 中，GPUI 把 `doCommandBySelector:` 实现为：
    ```rust
    // We ignore which selector it asks us to do because the user may have
    // bound the shortcut to something else.
    extern "C" fn do_command_by_selector(this: &Object, _: Sel, _: Sel) { ... }
    ```
    由于 GPUI 丢弃了 `selector: Sel` 参数，只是把 `keystroke_for_do_command` 重放进自己的键位映射，因此 `~/Library/KeyBindings/DefaultKeyBinding.dict` 中的任何用户自定义绑定（例如把某个组合键映射为 `deleteWordBackward:`、`moveToBeginningOfParagraph:`、`yank:`、`setMark:`、`swapWithMark:` 或多个 selector 组成的数组）都会被忽略！
  - **Rune 的修复方法：** 先检查应用的键位映射是否显式绑定了原始按键。如果没有（或者 `NSTextInputContext` 根据 `DefaultKeyBinding.dict` 合成了一个或多个 `NSStandardKeyBindingResponding` selector），就把实际的 `Sel`（`insertNewline:`、`deleteBackward:`、`deleteWordBackward:`、`moveWordForward:`、`moveToBeginningOfLine:`、`transpose:`、`yank:` 等）分发给当前获得焦点的文本输入处理器。
- **拼写检查、自动更正、听写与 Apple Writing Tools（macOS 15+ / iOS 18+）：**
  - **拼写检查与自动更正：** 在 macOS 上，对每个被编辑的段落在后台工作线程中异步查询 `NSSpellChecker.sharedSpellChecker`（`checkSpellingOfString:startingAt:language:wrap:inSpellDocumentWithTag:wordCount:`），并把波浪线/点线下划线渲染为文本装饰层；在 iOS 上，`UITextInputTraits.spellCheckingType` 与 `autocorrectionType` 由 `UITextInteraction` 原生驱动。
  - **听写：** 在 macOS（`NSTextInputClient`）和 iOS（`UITextInput`）上，系统听写都通过 `setMarkedText:selectedRange:replacementRange:` 流式传入暂定的转写结果，并通过 `insertText:replacementRange:` 提交（iOS 上另有 `insertDictationResult:`）。
  - **Apple Writing Tools（macOS 15+ / iOS 18+）：** 遵循 `NSWritingToolsCoordinatorDelegate`（macOS）或 `UIWritingToolsCoordinatorDelegate` / `UITextInput`（iOS），即可让 Apple Intelligence 的 Writing Tools 读取上下文范围、为校对/改写高亮做动画，并在内置撤销支持下应用替换。

---

## 5. 各平台的 IME（输入法编辑器）

### 5.1 六个平台的架构矩阵

| 平台 | 原生协议 / API | 坐标单位 | 组合输入 / 标记文本 | 候选窗定位 | 上下文 / 协调策略 |
|---|---|---|---|---|---|
| **macOS** | `NSView` 上的 `NSTextInputClient` + `NSTextInputContext`（`gpui_macos/src/window.rs:236-298, 2700-2780, 3368-3532`） | UTF-16 `NSRange` | `setMarkedText:selectedRange:replacementRange:`；`unmarkText` | `firstRectForCharacterRange:actualRange:`（屏幕坐标，原点在左下角！） | 在 `handleEvent:` 期间同步查询 `InputHandler` |
| **iOS** | 自定义 `UIView <UITextInput, UIKeyInput>` + `UITextInteraction` + `UIEditMenuInteraction`（`gpui_ios/src/ios/text_input.rs:197-1150`；`FlutterTextInputPlugin.mm:180-1100`） | 包装 UTF-16 索引的抽象 `UITextPosition` | `setMarkedText:selectedRange:`；`unmarkText` | `firstRectForRange:` + `caretRectForPosition:` + `selectionRectsForRange:` | **延迟合并的 `reconcileTextInput`**（`dispatch_async` 到主队列），避免 UIKit 反馈循环 |
| **Android** | `View.onCreateInputConnection` -> `BaseInputConnection` + `InputMethodManager` | UTF-16 `Editable` / 偏移 | `setComposingText`、`setComposingRegion`、`finishComposingText` | `CursorAnchorInfo.Builder`（`setInsertionMarkerLocation`、`addCharacterBounds`） | 通过 `imm.updateSelection` + `imm.updateCursorAnchorInfo` 推送状态 |
| **Web（2026）** | 主方案：**滑动窗口的隐藏 `<textarea>`**（`gpui_web/src/ime_mirror.rs:1-450`，`CONTEXT_CHARS = 512`），并在 Chromium/Edge 上渐进增强为 **`EditContext` API** | UTF-16 DOM 偏移 | `compositionstart`、`compositionupdate`、`compositionend`、`beforeinput`（`insertFromComposition`） | 用 CSS 把 `<textarea>` 定位在 `bounds_for_range`（`ime_mirror.rs:412-448`）处，或用 `EditContext.updateCharacterBounds` | 每帧之后同步一个滑动的 1,024 字符窗口 |
| **Windows** | `WM_IME_STARTCOMPOSITION`、`WM_IME_COMPOSITION`（`ImmGetCompositionStringW`，配合 `GCS_COMPSTR`、`GCS_COMPATTR`、`GCS_CURSORPOS`、`GCS_RESULTSTR`）+ TSF（`ITfThreadMgr` / `ITfContext`）（`gpui_windows/src/events.rs:654-790, 1710-1760`） | UTF-16（`WCHAR` 切片） | 带子句属性的组合输入（`ATTR_TARGET_CONVERTED`、`ATTR_CONVERTED`、`ATTR_INPUT`） | `ImmSetCompositionWindow` + `ImmSetCandidateWindow`（`CFS_CANDIDATEPOS`） | 每个窗口的 `ImmAssociateContextEx`，仅在文本输入获得焦点时启用 |
| **Linux（Wayland / X11）** | Wayland：`zwp_text_input_v3`（`gpui_linux/src/linux/wayland/client.rs:2278-2354`）；X11：XIM（`XIC`） | UTF-8 字节偏移 | `Event::PreeditString { text, cursor_begin, cursor_end }`，缓冲到 `Event::Done { serial }` 才应用 | `set_cursor_rectangle(x, y, width, height)` + 带序号跟踪的 `commit()` | 事务式的 `PreeditString` + `CommitString`，在 `Done` 时原子应用 |

### 5.2 深入发现与各平台的细微陷阱

1. **macOS 按键路由顺序（`gpui_macos/src/window.rs:2700-2748`）：**
   - 如果在 `[inputContext handleEvent: native_event]` *之前*先运行应用的快捷键，多按键绑定（如 Vim 的 `jj` 或和弦快捷键）会拦截本应交给日/中/韩 IME 的按键（把 `ji` 变成 `jい` 而不是 `じ`），或吞掉死键（`Option+e` -> `é`）。
   - 反过来，如果在没有文本输入获得焦点时也先把*所有*按键发给 `inputContext`，macOS 会发出提示音或吞掉快捷键。
   - **规则：** 当且仅当满足以下之一时，才先把按键事件发给 `inputContext`：(a) `hasMarkedText()` 为真（`is_composing`），或 (b) 在 IME 输入源激活、且获得焦点的视图接受文本输入时，按下了不带 `Ctrl`/`Cmd`/`Fn` 的可打印按键（`is_ime_printable_key`），或 (c) 它是死键（`key_char.is_none()`）。
2. **iOS 直接实现 `UITextInput` 对比隐藏的 `UITextField`（`gpui_ios/src/ios/text_input.rs` 与 `FlutterTextInputPlugin.mm`）：**
   - **为什么隐藏的 `UITextField` / `UITextView` 行不通：** 隐藏的原生文本框有自己内部的 TextKit 布局和手势识别器；它的选区手柄、放大镜、Scribble（Apple Pencil）以及浮动触控板光标（在 iOS 键盘上按住空格键）都无法与自定义渲染的 GPU 文本行对齐。
   - **GPUI 和 Flutter 如何直接解决 iOS `UITextInput`：**
     - 创建一个专用的 `UIView` 子类（`gpui_ios/src/ios/text_input.rs:197-318` 中的 `GPUITextInputView`，`FlutterTextInputPlugin.mm:400-1100` 中的 `FlutterTextInputView`），遵循 `UITextInput` 和 `UIKeyInput`。
     - 附加 `UITextInteraction::editableInteraction()`（`text_input.rs:285-295`）和 `UIEditMenuInteraction`，让 UIKit 利用 `firstRectForRange:`、`caretRectForPosition:` 和 `selectionRectsForRange:` 返回的几何信息，直接在 GPU canvas 之上渲染**原生 iOS 选区手柄、双击/长按放大镜、浮动键盘触控板光标（`beginFloatingCursorAtPoint:` / `updateFloatingCursorAtPoint:` / `endFloatingCursor`）、Scribble 以及剪切/拷贝/粘贴/自动填充的呼出菜单**！
     - **关键的防重入技巧（`gpui_ios/src/ios/text_input.rs:212-238, 1080-1145`）：** 在 UIKit 回调内同步调用 `[inputDelegate textWillChange:]` / `[inputDelegate selectionDidChange:]`，会导致 UIKit 的 `UITextInteraction` 与自动更正引擎带着过期状态重入 `UITextInput` 方法。GPUI 设置了一个 `in_input_callback: BOOL` 实例变量，并通过 `dispatch_async_f(dispatch_get_main_queue(), ...)` 调度一次合并后的 `reconcileTextInput`，只有当模型状态确实与 UIKit 已知状态不一致时，才通知 `inputDelegate`（`selectionWillChange`/`selectionDidChange`/`textWillChange`/`textDidChange`）。
     - **Flutter 针对 iOS 17+ `UITextInteraction` 的变通做法（`FlutterTextInputPlugin.mm:260-285`）：** 在 iOS 17+ 上，键盘听写 / 触控板模式激活时，`UITextInteraction` 要求响应者链中存在一个视图；让 `GPUITextInputView` 留在视图层级中（不带任何可视子图层）即可满足 UIKit 的响应者检查。
3. **2026 年的 Web IME：隐藏的滑动窗口 `<textarea>` + `EditContext`（`gpui_web/src/ime_mirror.rs:1-450`）：**
   - **2026 年 `EditContext` 的现状：** W3C `EditContext` 已在 Chromium/Edge 中发布（`Chrome 121+`），能直接提供 `textupdate`、`characterboundsupdate` 和 `textformatupdate`（日文子句下划线的粗细/样式），且没有 DOM 变更带来的副作用。然而，**2026 年 Safari（WebKit）和 Firefox 在移动端/桌面端仍然缺少完整的 `EditContext` 支持**。
   - **为什么 GPUI 的 `ImeMirror`（`gpui_web/src/ime_mirror.rs:1-130`）到处都能用：** 它不会把整个 100 KB 的文档镜像进隐藏的 `<textarea>`（那会冻结移动端 Safari），`ImeMirror` 只镜像**选区前后各 `CONTEXT_CHARS = 512` 个字符的滑动窗口**（`ime_mirror.rs:23`），跟踪 `window_start_utf16` 与 `composition_start_utf16`，并把 `1px` 的透明 `<textarea>` 直接定位在光标的 `bounds_for_range`（`ime_mirror.rs:412-448`）处，使系统候选弹窗和 macOS 的 emoji 选择器（`Ctrl+Cmd+Space`）锚定到光标所在的精确像素。
4. **Windows 子句下划线属性（`gpui_windows/src/events.rs:713-785, 1738-1760`）：**
   - Windows 上的日文和中文 IME 会把一次进行中的组合输入拆成多个子句，其中一个子句是**当前转换目标**（`ATTR_TARGET_CONVERTED` / `ATTR_TARGET_NOTCONVERTED`，用粗线或高亮下划线渲染），相邻子句则是 `ATTR_CONVERTED`（细线/点线下划线）。必须同时查询 `ImmGetCompositionStringW(ctx, GCS_COMPATTR, ...)` 和 `GCS_CURSORPOS`，用户才能看出左/右方向键正在重新转换哪个子句。
5. **Linux Wayland `zwp_text_input_v3` 的序号与 Vim 模式怪癖（`gpui_linux/src/linux/wayland/client.rs:2278-2354`）：**
   - Wayland 的 `zwp_text_input_v3` 先把 `PreeditString` 和 `CommitString` 作为待处理状态发送，随后跟一个 `Event::Done { serial }`。如果之前处于组合输入状态，而 `Done` 到达时 `ime_pre_edit == None`，客户端必须清除标记文本（`client.rs:2346-2350`）。
   - 另见 `client.rs:2306-2320`：IBus 会拦截 `a` 或 `b` 这样的单个 ASCII 按键，并以 `CommitString("a")` 而非 `wl_keyboard::Key` 的形式发送，这会破坏模态键位绑定，除非把非组合状态下的单字节 ASCII 提交路由到 `KeyDown`。

---

## 6. 无障碍（a11y）与智能体检查

### 6.1 2026 年的 AccessKit（`accesskit` v0.24+）

对 `accesskit/` 的检查确认，AccessKit 现已为**全部五个原生目标**提供第一方平台适配器：
- **macOS（`accesskit_macos`）：** 把 `accesskit::Node` 映射为 `NSAccessibilityElement` 子类（`accesskit/adapters/macos/src/node.rs:36-210`），并发出 `NSAccessibilityFocusedUIElementChangedNotification`、`NSAccessibilityValueChangedNotification` 和 `NSAccessibilityLayoutChangedNotification`。
- **iOS（`accesskit_ios`）：** 实现于 `accesskit/adapters/ios/src/node.rs:1-515`（`v0.4.0`），把 `accesskit::Node` 映射为 `UIAccessibilityElement`，包含 `UIAccessibilityTraits`（`Button`、`Header`、`Adjustable`、`UpdatesFrequently`、`Selected`、`NotEnabled`）、`accessibilityFrame`（经 `UIAccessibilityConvertFrameToScreenCoordinates` 转换）、`accessibilityActivate`、`accessibilityIncrement`/`Decrement` 以及 `accessibilityScroll:`。
- **Android（`accesskit_android`）：** 实现于 `accesskit/adapters/android/`（`v0.6.0`），为 TalkBack 桥接到 Android 的 `AccessibilityNodeProvider`（`AccessibilityNodeInfo` 虚拟视图层级）。
- **Windows（`accesskit_windows`）：** 为 Narrator、NVDA 和 JAWS 实现 UI Automation（`IRawElementProviderSimple`、`ITextProvider`、`IValueProvider`、`IScrollItemProvider`）。
- **Linux（`accesskit_unix`）：** 为 Orca 通过 D-Bus（`zbus`）实现 AT-SPI2。

### 6.2 角色、动作、实时区域、焦点与文本导航

- **核心原语（`accesskit/accesskit/src/lib.rs`）：**
  - `NodeId(NonZeroU64)`：每个语义节点稳定的 64 位标识符。
  - `Role`（`lib.rs:62-284`）：180 多种 WAI-ARIA / 原生角色（`Button`、`TextInput`、`MultilineTextInput`、`Switch`、`Slider`、`List`、`ListItem`、`Dialog`、`Tab`、`TabPanel`、`ScrollView`、`TextRun` 等）。
  - `Action`（`lib.rs:289-350`）：`Click`、`Focus`、`Blur`、`Increment`、`Decrement`、`ReplaceSelectedText`、`SetValue`、`SetTextSelection`、`ScrollIntoView`、`ScrollToPoint`、`SetScrollOffset`、`Expand`、`Collapse`、`ShowContextMenu`、`CustomAction`。
  - `Live`（`lib.rs:584`）：`Off`、`Polite`、`Assertive`（在 iOS 上映射为 `UIAccessibilityPostNotification(UIAccessibilityAnnouncementNotification, ...)`，在 macOS 上映射为 `NSAccessibilityAnnouncementRequestedNotification`）。
  - **字符级文本导航（`Role::TextRun`）：** 对于多行文本输入和可选择的文本，AccessKit 把每个换行后的视觉行表示为一个子 `Role::TextRun` 节点，携带 `character_lengths: Box<[u8]>`、`character_positions: Box<[f32]>`、`character_widths: Box<[f32]>` 和 `word_starts: Box<[u8]>`。AccessKit 把它直接转换成 macOS 的 `accessibilityFrameForRange:`、Windows 的 `ITextRangeProvider` 以及 iOS 的文本选区导航，无需任何平台特有的文本胶水代码！

### 6.3 Flutter 如何映射 `SemanticsNode`，以及 iOS VoiceOver 需要什么

- 在 Flutter 中（`flutter/engine/src/flutter/shell/platform/darwin/ios/framework/Source/SemanticsObject.h` 与 `SemanticsObject.mm`），每个 `SemanticsNode` 都会变成一个 `SemanticsObject : UIAccessibilityElement`（对子节点则是 `SemanticsObjectContainer`）。
- **自绘 GPU 框架容易漏掉的、iOS VoiceOver 的关键要求：**
  1. **双指 Z 形擦拭（「Escape」手势）：** iOS VoiceOver 用户用两根手指画一个「Z」来关闭模态、弹出导航栈或收起 sheet。`accesskit_ios`（`accesskit/adapters/ios/src/node.rs`）和 Rune 的根容器必须实现 `accessibilityPerformEscape`，并把它映射为当前模态或导航路由上的关闭/返回动作。
  2. **模态兄弟节点屏蔽（`accessibilityViewIsModal`）：** 当对话框、sheet 或弹出层打开时，设置 `Node::set_modal(true)`（在 iOS 上映射为 `accessibilityViewIsModal = YES`）可防止 VoiceOver 的滑动导航在遮罩后面的背景视图间循环。
  3. **滑动即滚动（`accessibilityScroll:` 与 `Action::ScrollIntoView`）：** 当 VoiceOver 滑过虚拟化列表最后一个可见行时，列表必须在视口上下各保留**一屏的屏幕外语义节点缓冲**，并通过推进虚拟滚动偏移、发出 `UIAccessibilityLayoutChangedNotification` 来处理 `Action::ScrollIntoView` + `accessibilityScroll:`。
  4. **转子自定义动作（`UIAccessibilityCustomAction`）：** 列表行上的滑动操作（例如归档、删除、置顶）必须在该行的 `accesskit::Node` 上注册为 `CustomAction`，这样 VoiceOver 用户才能通过竖向滑动转子来触发它们。

### 6.4 无障碍树是否应兼作智能体检查器树？

**是——毫无疑问。**
- Kit 现有的自动化工具（`cua-driver`、macOS 辅助功能检查器、智能体验证脚本）本来就是通过对无障碍树做快照、绑定稳定的元素 token、读取边界/标签/取值，并调用语义动作（`Click`、`SetValue`、`ScrollIntoView`）来工作的。
- 让 `accesskit::TreeUpdate` 成为**一等公民的帧输出**（为脏子树增量构建，或在系统屏幕阅读器未启用时也能通过本地 Unix socket / WebSocket / MCP 调试端点按需序列化），Rune 就能得到：
  1. **所有平台上零成本的智能体可驱动性**（包括无头 Linux CI、iOS 模拟器、Android 模拟器和 Web），只需一套 JSON/二进制的 `TreeUpdate` schema。
  2. **内置的 a11y 约束：** 如果 AI 智能体在验证脚本里看不到或点不了某个按钮，视障的 VoiceOver 用户同样用不了它。
  3. **轻量扩展：** 增加一个以 `accesskit::NodeId` 为键的可选旁路表 `InspectorMetadata`，存放仅供智能体使用的诊断信息（组件源码 `file:line`、测试 ID、计算样式/弹簧状态、布局约束），而不污染系统无障碍桥接。

---

## 7. 布局

### 7.1 布局模型的对比评估

| 维度 | **Taffy（`v0.9.x`，Flexbox + CSS Grid）** | **SwiftUI 提议 / 尺寸协商** | **Flutter 约束向下、尺寸向上（`BoxConstraints`）** | **Clay（Nic Barker 的 C 微型布局库）** | **Morphorm（Subform / Vizir 单位）** |
|---|---|---|---|---|---|
| **心智模型** | CSS Flexbox 与 CSS Grid（`Style` 结构体） | 父级提议 `(w?, h?)` -> 子级选定尺寸 -> 父级放置子级 | 父级传入 `(min_w..max_w, min_h..max_h)` -> 子级返回 `Size` | 单头文件的即时模式 `Sizing::Fixed`、`Grow`、`Percent`、`Fit` | 约束单位（`Pixels`、`Percentage`、`Stretch`、`Auto`） |
| **每棵树的遍历次数** | 1–3 遍（Flex 固有尺寸测量 + flex 解算；以 `(known_dimensions, available_space)` 为键缓存） | 1–3 次提议（`nil` 理想、`0` 最小、`.infinity` 最大、具体宽度） | 严格 $O(N)$ 单遍（`IntrinsicWidth`/`Height` 除外） | 严格 3 遍线性数组遍历（对扁平 arena 做 BFS/DFS） | 2 遍（向上固有尺寸、向下拉伸） |
| **智能体可写性（LLM 准确率）** | **最高：** 每个 LLM 的预训练数据里都有数百万个 Tailwind/CSS Flexbox/Grid 示例 | 高（SwiftUI 修饰符），但 `.frame(maxWidth: .infinity)` + `layoutPriority` 的坑很常见 | 中高（在无约束的 `ScrollView` 里用 `Expanded`/`Flexible` 会在运行时 panic！） | 适合简单的行/列；没有 CSS Grid 或基线换行 | 训练语料少；`Units::Stretch` 规则不熟悉 |
| **100 万行虚拟化列表性能** | 不得实例化 100 万个 Taffy 节点；需搭配虚拟视口 + `SumTree` 高度索引 | `LazyVStack` 在高度不定时吃力（`sizeThatFits` = 500 行 106.4 ms） | `SliverList` 很快，但需要自定义 sliver 协议 | 基于 arena（可见的约 100 个节点约 15 µs），无内置虚拟化 | 需要外部虚拟化 |
| **布局动画（FLIP / 共享元素）** | 输出静态的 `Layout { location, size }`；需要框架层面对上一帧矩形做差分 | 一等公民（`matchedGeometryEffect`、`Layout` 协议的可动画属性） | 手动（`AnimatedSize`、`Hero` 浮层控件） | 即时模式的矩形输出；按 ID 插值 `(x, y, w, h)` 很容易 | 静态矩形输出 |

### 7.2 实测与引用的基准测试数据

1. **Apple M1 Pro 上的 Taffy（`v0.9.2`）对比 Yoga（`v3.2.1`）（`taffy/README.md:94-114`，Criterion 基准测试）：**
   - **1,000 个节点（深层级）：** Taffy **1.60 ms** 对 Yoga **1.50 ms**（约 1.6 µs/节点）。
   - **10,000 个节点（深层级）：** Taffy **17.5 ms** 对 Yoga **16.2 ms**。
   - **10,000 个节点（12 层超深层级）：** Taffy **24.6 ms** 对 Yoga **36.2 ms**（**Taffy 快 32%**，得益于 `taffy/src/tree/cache.rs` 中 9 槽的 `Cache` 避免了指数级的重复测量）。
   - **100,000 个节点（2 层宽层级）：** Taffy **98.9 ms** 对 Yoga **191.5 ms**（**Taffy 快 48%**）。
   - **Twitter feed 基准测试（`yoga/taffy` 真实场景卡片）：**
     - 1,500 个节点：Taffy **626 µs** 对 Yoga **950 µs**（**快 1.52 倍**）。
     - 15,000 个节点：Taffy **6.40 ms** 对 Yoga **11.17 ms**（**快 1.75 倍**）。
     - 100,000 个节点：Taffy **59.17 ms** 对 Yoga **84.42 ms**（**快 1.43 倍**）。
2. **GPUI 对 Taffy 的集成（`zed/crates/gpui/src/taffy.rs:1-315`）：**
   - GPUI 把 `TaffyTree<NodeContext>` 包装进 `TaffyLayoutEngine`，使用 `FxHashMap<GlobalElementId, NodeId>` 和两帧标记-清除（`computed_layouts: FxHashSet<NodeId>`），让未变化的子树跨帧保留其 Taffy 节点和测量缓存，而不是每帧都从头重建 Taffy arena。
3. **布局内部的文本测量（一项私有的 iOS 布局基准测试）：**
   - 在任何真实 UI 中，**80–90% 的布局耗时都花在叶子节点的 `measure_function`（文本整形与换行）里，而不是 Flexbox 求解器本身。**
   - 在 iOS 上测量 500 个聊天段落：
     - SwiftUI `sizeThatFits`：**106.44 ms**（212.88 µs/项）——超出 9 个 120 Hz 帧（8.33 ms 预算）。
     - 冷启动 CoreText `CTFramesetter`：**17.75 ms**（35.51 µs/项）。
     - 复用 `CTFramesetter` 的高度：**2.60 ms**（5.19 µs/项）。
     - 预先计算的断点宽度表（`Pretext`）：**0.23 ms**（0.45 µs/项）。

### 7.3 Rune 如何解决三个棘手的布局场景

1. **智能体可写性：**
   - 提供由 `taffy` 支撑、**与 Tailwind/Flexbox/Grid 对齐的构建器方法**（`flex()`、`flex_col()`、`items_center()`、`justify_between()`、`gap(px(8.))`、`grid_cols(3)`），**外加**符合人体工学的 SwiftUI 风格简写（`hstack()`、`vstack()`、`zstack()`、`spacer()`），它们编译后都落到完全相同的 `taffy::Style`。智能体永远不会遇到 Flutter 那个可怕的 *"RenderFlex children have non-zero flex but incoming height constraints are unbounded"* 崩溃，因为 Taffy 会把自动尺寸容器内的 `flex-grow` 优雅地解析为内容尺寸。
2. **100 万行、行高不定的虚拟化列表：**
   - 永远不要把屏幕外的行插入 `TaffyTree`。
   - 把 100 万行的列表状态存进 **`SumTree<ListItemSummary>`**（`zed/crates/sum_tree/src/sum_tree.rs`），其中每个条目的 summary 存储 `(count: usize, height: f32, is_measured: bool)`：
     - 未测量的条目以快速估算的高度初始化（或用 `LineLayoutCache` 中未换行的宽度 / 容器换行宽度来估算）。
     - 把滚动像素偏移 $y \in [0, 50,000,000]$ 映射到第一个可见行的索引，只需一次 **$O(\log N)$ 的 `SumTree` seek（100 万个条目约 200 纳秒）**。
     - 每帧只通过 `Taffy` 布局可见视口内的行加上额外缓冲行（约 20–40 行）（< 0.15 ms）。向上滚动时若某行的实测高度与估算不同，就相对于第一个可见条目的上边缘来锚定滚动位置，使视口永远不会跳动。
3. **布局动画（弹簧驱动的边界与共享元素 `layout_id`）：**
   - 为什么在原生 Flexbox 中布局动画很痛苦：Taffy 每帧输出的是离散的 `(location, size)` 矩形。
   - **Rune 的解决方案：** 给任意元素附加可选的 `.layout_id(id)` / `.animate_layout(Spring)`。`Taffy` 在窗口空间中算出目标布局矩形 $R_{\text{target}} = (x, y, w, h)$ 之后，Rune 的布局动画 pass 会把 $R_{\text{target}}$ 与该 `ElementId` 上一帧渲染的矩形 $R_{\text{prev}}$ 做比较：
     - **位置差（$\Delta x, \Delta y$）：** 在元素的 GPU 变换矩阵上驱动 2D 弹簧偏移（零重新布局开销！）。
     - **尺寸差（$\Delta w, \Delta h$）：** 在元素渲染的裁剪/背景边界上驱动 2D 弹簧，同时让文本子元素保持锚定（或使用 `Overflow::FadeMask`），这样在容器尺寸弹簧动画的每个中间帧里，文本都不会重新换行！

---

## 8. 该借鉴什么 / 该避免什么

### 该借鉴什么

1. **Kit 的 GPUI fork（`kitlangton/gpui`）的 5 级亮度字形膨胀（`kitlangton/gpui/src/platform/mac/text_system.rs:42-81, 470-564`，commit `2582af8ad0`）：** 把文本前景亮度量化为 5 个桶（`0..=4`），给字形边界补 `1px`，并让 `AppleFontSmoothing` / 笔画加深按该亮度缩放地光栅化，使深底浅字与浅底深字在视觉上粗细一致。
2. **GPUI 的两级 `LineLayoutCache`（`zed/crates/gpui/src/text_system/line_layout.rs:523-698`）：** 用两帧纪元交换和按索引范围的 `reuse_layouts`，把缓存的未换行 `LineLayout`（整形）与 `WrappedLineLayout`（换行边界）分开。调整窗口或分栏尺寸只会在缓存的字形字宽上重新计算断行，永远不会重新运行 HarfRust/CoreText 整形。
3. **Zed 的 `SumTree`（`zed/crates/sum_tree/src/sum_tree.rs`）：** 用同一棵久经考验的并发 B+ 树，既做文本 rope（以 $O(\log N)$ 同时提供 UTF-8、UTF-16、行/列和软换行坐标），也做 100 万行虚拟化列表的高度索引。
4. **Parley `v0.12.0`（`parley` + `fontique` + `harfrust` + `skrifa` + `icu4x`）：** 使用 Parley 的整形/双向文本/分段管线（`parley/parley/src/shape.rs`、`layout.rs`、`cursor.rs`）来完成 UAX #9 双向重排、UAX #14 断行、`InlineBox` 布局，以及感知 `Affinity` 的光标/选区几何。
5. **Vello `glifo` 的 `COLRv1` + `sbix` + `skrifa` 字形提取器（`vello/glifo/src/glyph.rs:289-465`、`colr.rs`）：** 借鉴 `glifo` 的优先级瀑布（`COLRv0/v1` 矢量绘制树 -> `sbix`/`CBDT` PNG 位图 -> `skrifa` hinting 轮廓）以及按字号自适应的亚像素量化（正文字号用 `SubpixelAxis::Four`，大字号用 `One`）。
6. **GPUI iOS 的 `GPUITextInputView` + 延迟的 `reconcileTextInput`（`zed/crates/gpui_ios/src/ios/text_input.rs:197-318, 1080-1145`）与 Flutter 的 `UIEditMenuInteraction` / 浮动光标（`FlutterTextInputPlugin.mm:400-950`）：** 直接遵循 `UITextInput`，配合 `UITextInteraction` 与合并到主队列的委托协调，就能得到原生 iOS 的选区手柄、放大镜、Scribble、听写和空格键触控板光标，且没有重入 bug。
7. **GPUI Web 的 512 字符滑动窗口 `ImeMirror`（`zed/crates/gpui_web/src/ime_mirror.rs:1-130, 412-448`）：** 把隐藏 `<textarea>` 的同步范围限制在选区前后 $\pm 512$ 个字符内，并把它定位在精确的光标矩形处，检测到 Chromium 时再加上 `EditContext` 作为快速路径。
8. **覆盖全部 5 个平台的 AccessKit（`v0.24+`）（`accesskit/adapters/{macos,ios,android,windows,unix}`）：** 输出一份 `accesskit::TreeUpdate`，同时驱动 VoiceOver（macOS/iOS）、TalkBack（Android）、UIA（Windows）、AT-SPI（Linux）以及 Rune 的 AI 智能体检查器。

### 该避免什么

1. **避免把连续的弹簧缩放变换吸收进字形图集缓存的键（`vello/glifo/src/glyph.rs:1702-1731`）：** 在 120 Hz 缩放动画期间对 `draw_font_size.to_bits()` 做哈希，会让每个字形光栅化出 60 多种瞬态字号，冲刷图集并造成笔画 hinting 抖动。
2. **避免忽略 macOS `doCommandBySelector:` 中的 `Sel` 参数（`zed/crates/gpui_macos/src/window.rs:3515`）：** 丢掉 Cocoa selector 会破坏自定义的 `~/Library/KeyBindings/DefaultKeyBinding.dict` 绑定以及标准的 Cocoa 文本移动/kill-ring 命令。
3. **避免对 UI 正文（`10–16pt`）使用 SDF / MSDF：** MSDF 会让复杂的 CJK/符号转角变圆或出现尖刺，缺少笔画 hinting，而且为动态 Unicode 回退按需生成时 CPU 开销很慢。
4. **避免使用亚像素 LCD（`RGB`）字形图集：** 与图层不透明度、旋转、弹簧缩放、OLED 子像素排列以及现代 macOS/移动端合成器都不兼容。
5. **避免在移动端/桌面端 IME 中使用隐藏的原生 `UITextField` / `NSTextView` 浮层：** 它们会让选区手柄失步，破坏自定义行高/行内药丸标签，并与自定义的滚动物理相冲突。
6. **避免只用各系统自带的文本整形器作为唯一的布局引擎：** 完全依赖 Apple 上的 CoreText 和 Windows 上的 DirectWrite，会造成跨平台的换行差异以及 `CFAttributedString` 的分配开销（冷启动时 500 个段落 17.8 ms，而带缓存的 `harfrust` + `LineLayoutCache` 不到 1 ms）。
7. **避免把屏幕外的虚拟化列表条目放进 `TaffyTree`，或在宽度动画期间重新整形文本：** 屏幕外的行用 `SumTree` 高度前缀和，宽度动画期间用 `Overflow::FadeMask` 或缓存的未换行字形字宽。

---

## 9. 对 Rune 的决定性建议

### 9.1 架构决策与被否决的替代方案

| 子领域 | Rune 的决定 | 被否决的替代方案及原因 |
|---|---|---|
| **1. 文本整形与字体** | **`harfrust`（`0.14`）+ `skrifa`（`0.42`）+ `fontique`（`0.8`）**，在 Apple 上加一层薄薄的平台桥接，用来读取 `.AppleSystemUIFont`（`SF Pro`）的 `trak` 光学追踪表。 | **否决 `rustybuzz` + `swash`：** `swash` 已无人维护；`rustybuzz` 慢 10–15%，且重复解析 `ttf-parser` 的字体表。<br>**否决只用 CoreText/DirectWrite 整形：** 每个 run 都要分配系统对象，且各平台的换行结果不一致。 |
| **2. 文本布局** | 用 **GPUI 的两级 `LineLayoutCache`**（把未换行的已整形 run 与换行边界分开）包住 **`parley`（`0.12`）**，并在 `Overflow::Ellipsis` 之外提供一等公民的 **`Overflow::FadeMask`** 着色器裁剪。 | **否决 `cosmic-text`：** 绑定 `rustybuzz`/`swash`，缺少 `InlineBox` 布局。<br>**否决朴素的 `Pretext` 空白字宽表：** 对带连字符断词/字距调整的散文有 29% 的高度偏差（`opencode-ios-pretext-layout`）；缓存精确的 `LineLayout` 字形字宽能达到同样的亚毫秒级尺寸变化处理速度，且偏差为 0%。 |
| **3. 字形渲染** | **两级混合：**<br>• **第 1 级（UI 文本 `<= 28pt`）：** 灰度 `R8Unorm`（`COLRv1`/`sbix` emoji 用 `RGBA8`）的货架式打包图集，配合 `skrifa` hinting、4 倍 X 方向亚像素相位，以及 **5 级亮度字形膨胀（`kitlangton/gpui`）**。<br>• **第 2 级（动画 / 主视觉文本）：** 对被缩放的 UI 容器，用与变换无关的线性度量倍频采样；对主视觉/逐字符动画文本（`> 28pt` 或 `.textRenderMode(.vector)`），用**直接的 GPU 矢量路径（`skrifa` 轮廓 -> Vello/Slug）**。 | **否决 SDF/MSDF：** 在 CJK 和 `11–14pt` UI 文本上有瑕疵。<br>**否决 LCD 亚像素抗锯齿：** 会破坏透明度与变换。<br>**否决每帧按 `draw_font_size` 光栅化图集（`glifo` 默认做法）：** 弹簧缩放时冲刷图集。 |
| **4. 文本编辑** | **基于 Zed 的 `SumTree` + `Rope` 的单一统一 `TextBuffer`**，同时支持 `<Input>` 和数 MB 的 `<Editor>`、UAX #29 字素/单词移动（`icu_segmenter`）、感知 `Affinity` 的双向光标、300 ms 的撤销合并，以及 macOS `DefaultKeyBinding.dict` 的 selector 分发。 | **否决 `<Input>` 用 `String`、`<Editor>` 用 `ropey` 的分立方案：** 维护两套光标/IME/UTF-16/撤销栈，会让代理对和 IME 相关 bug 的面积翻倍。 |
| **5. 平台 IME** | **各系统直接使用原生协议：** `NSTextInputClient`（macOS）、`UITextInput` + `UITextInteraction` + 延迟的 `reconcileTextInput`（iOS）、`InputConnection` + `CursorAnchorInfo`（Android）、`ImmGetCompositionStringW`/TSF（Windows）、`zwp_text_input_v3`（Wayland），以及 **512 字符滑动窗口 `<textarea>` + `EditContext`**（Web）。 | **否决隐藏的 `UITextField`/`NSTextField`：** 在自绘 GPU 文本上会破坏原生 iOS 放大镜/手柄/Scribble 的对齐。<br>**否决 Web 上只用 `EditContext`：** 2026 年 Safari/iOS WebKit 和 Firefox 都不支持。 |
| **6. 无障碍与智能体树** | **覆盖全部 5 个原生平台的 `accesskit`（`v0.24+`）**，把每帧的 `accesskit::TreeUpdate` + `InspectorMetadata` 直接作为 Rune 的 **AI 智能体检查器与自动化树**对外暴露。 | **否决自研的各系统无障碍桥接：** 要重复写成千上万行 ObjC/JNI/COM 胶水代码。<br>**否决为智能体另建 DOM/检查器树：** 会与真实屏幕阅读器的语义产生偏离。 |
| **7. 布局** | **`taffy`（`0.9.x`，增量保留式树）+ 用于列表的 `SumTree` 前缀和高度虚拟化器 + 内置的 FLIP/弹簧布局矩形插值。** | **否决只用 Flutter `BoxConstraints`：** 对 LLM 不友好（`ScrollView` 里用 `Expanded` 会在运行时崩溃），且没有 CSS Grid。<br>**否决 `Clay` / `Morphorm`：** 没有 CSS Grid，LLM 预训练中也不够熟悉。 |

### 9.2 推荐的 Rust crate 依赖

```toml
[dependencies]
# Text Shaping, Fonts, Bidi & Segmentation
harfrust = "0.14"
skrifa = { version = "0.42", features = ["std", "autohint_shaping"] }
read-fonts = "0.37"
fontique = "0.8"
parley = "0.12"
icu_segmenter = "2.0"
icu_properties = "2.0"

# Buffer & Virtualized List Indexing
sum_tree = { path = "crates/sum_tree" } # Forked/extracted from zed/crates/sum_tree
rope = { path = "crates/rope" }         # Forked/extracted from zed/crates/rope

# Layout
taffy = { version = "0.9", features = ["flexbox", "grid", "taffy_tree"] }
etagere = "0.2"                         # Shelf-packing allocator for glyph & emoji atlases

# Accessibility (Core + Platform Adapters)
accesskit = "0.24"
[target.'cfg(target_os = "macos")'.dependencies]
accesskit_macos = "0.24"
[target.'cfg(target_os = "ios")'.dependencies]
accesskit_ios = "0.4"
[target.'cfg(target_os = "windows")'.dependencies]
accesskit_windows = "0.31"
[target.'cfg(target_os = "linux")'.dependencies]
accesskit_unix = "0.20"
[target.'cfg(target_os = "android")'.dependencies]
accesskit_android = "0.6"
```

### 9.3 风险排名

1. **风险 #1（高）：iOS 17/18/19 上 `UITextInput` + `UITextInteraction` 的边界情况（Scribble、浮动触控板光标、自动填充、听写、外接键盘）。**
   - *原因：* UIKit 的 `UITextInteraction` 在自动更正和触控板手势期间，会对 `UITextInput` 发起未公开的同步重入调用。
   - *缓解措施：* 原样移植 `GPUITextInputView`（`zed/crates/gpui_ios/src/ios/text_input.rs`）及其延迟的 `reconcileTextInput` 状态机，再加上 Flutter 的 `beginFloatingCursorAtPoint:`（`FlutterTextInputPlugin.mm:780-845`），并通过 `fieldwork-prove` 在真实的 iOS 模拟器上测试。
2. **风险 #2（高）：从 CoreText 迁移到 `harfrust` + `skrifa` 时，跨平台笔画粗细与 Apple `.AppleSystemUIFont`（`SF Pro`）的光学保真度。**
   - *原因：* 如果 macOS/iOS 上的文字比原生 SwiftUI/AppKit 细 5%、更宽，或字距不同，用户会立刻察觉。
   - *缓解措施：* 在 Apple 平台的 `harfrust` 中应用 `SF Pro` 的 `trak` 表光学追踪；Apple 上同时支持 CoreGraphics 的 `rasterize_glyph`（带来自 `kitlangton/gpui` 的 5 级亮度膨胀），Windows/Linux/Android/Web 上则用 `skrifa` + 笔画加深膨胀。
3. **风险 #3（中高）：120 Hz 弹簧布局过渡期间的动画文本抖动与重新换行卡顿。**
   - *原因：* 朴素的布局弹簧会在每个中间宽度上重新换行文本，并把字形重新吸附到设备像素网格上，造成肉眼可见的 1px 爬行和行重排跳变。
   - *缓解措施：* 在渲染器中强制两条不变式：(a) 弹簧变换进行期间，关闭整数像素网格吸附，并把字形图集查找锁定为目标倍频缩放下无 hinting、线性度量的轮廓；(b) 宽度动画过渡期间，把换行宽度冻结在目标宽度（或使用 `Overflow::FadeMask`），除非显式选择启用实时重排。
4. **风险 #4（中）：动态流式 markdown/聊天行的虚拟化列表滚动锚点跳动。**
   - *原因：* 视口上方未测量的条目解析出的高度与估算不同时，朴素的 scroll-top 偏移会明显跳动。
   - *缓解措施：* 在 `SumTree<ListItemSummary>` 中把滚动状态锚定为 `(anchor_item_id, pixel_offset_within_item)`，而不是原始的全局 `scroll_top` 像素浮点数。
5. **风险 #5（中低）：AccessKit iOS（`accesskit_ios`）在复杂自定义手势和虚拟化列表上的成熟度。**
   - *原因：* `accesskit_ios`（`v0.4.0`）是最新的 AccessKit 适配器，`accessibilityScroll:` 和屏幕外缓冲节点需要宿主配合。
   - *缓解措施：* 在虚拟化列表中保留一个视口大小的语义预渲染缓冲，并把 `Action::ScrollIntoView` + `accessibilityPerformEscape` 直接接入 Rune 的滚动与导航原语。

---

## 10. 开放问题（需要原型或基准测试）

1. **macOS/iOS 上 `skrifa` + CPU/GPU 笔画加深对比 CoreGraphics `CGContext` 字形光栅化：** `skrifa`（`Target::Smooth`，配合我们着色器/轮廓膨胀器里自定义的 5 级亮度膨胀）能否在 2x Retina 的 `11–15pt` `SF Pro` 上与 CoreGraphics 的 `CTFontDrawGlyphs` + `AppleFontSmoothing` 做到逐像素一致，从而让我们在 Apple 上彻底丢掉 `CGContext` 字形光栅化？还是应该在 Apple 上保留 `CGContext` 光栅化，作为一个 `AppleGlyphRasterizer` 后端？*（需要一个在 5 个亮度级别下做并排逐像素对比的原型。）*
2. **主视觉矢量文本的阈值（`28pt` 对 `36pt`）及其在移动端的 GPU 开销：** 在 120 Hz 的 iPhone 16 Pro 上，直接通过 Vello/Slug 的 GPU 路径管线渲染无 hinting 的 `skrifa` 轮廓，字号到多大时，帧耗时与内存带宽才能追平或优于字形图集？*（需要在 iOS 真机上做 GPU 帧耗时基准测试。）*
3. **Samsung Keyboard 与 Gboard 上 Android `InputConnection` 批量编辑行为的差异：** Samsung Keyboard 会跨单词边界发出激进的 `beginBatchEdit` / `setComposingRegion` 序列，与 Gboard 不同。*（需要针对我们 `SumTree` 的 UTF-16 偏移映射做一个小型 Android IME 测试夹具。）*
