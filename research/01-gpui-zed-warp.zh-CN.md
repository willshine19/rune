# 01 — GPUI、Zed 的文本与渲染架构，以及 Warp 的 UI 框架（`warpui`）

> 本文为 [01-gpui-zed-warp.md](01-gpui-zed-warp.md) 的中文翻译，内容以英文原文为准。

**直接查阅的来源：**
- `kitlangton/gpui`（`gpui 0.2.2` + Kit 的提交 `2582af8`，"Fix Metal display link fallback and rendering quality"）
- `zed-industries/zed`（`5447804`，2026 年 10 月）——`crates/gpui`、`crates/gpui_apple`、`crates/gpui_macos`、`crates/gpui_ios`、`crates/gpui_linux`、`crates/gpui_windows`、`crates/gpui_wgpu`、`crates/gpui_web`、`crates/sum_tree`、`crates/rope`、`crates/text`、`crates/multi_buffer`、`crates/editor`
- `warpdotdev/warp`（`f8a9c71`，2026 年 10 月）——`crates/warpui_core`（MIT）、`crates/warpui`（MIT），以及 ["How Warp Works"](https://www.warp.dev/blog/how-warp-works)
- 一个私有的 Mac 启动器应用，引用为 `launcher/`（`docs/motion.md`、`docs/glass.md`、`docs/perf-log.md`、`docs/raycast-research.md`、`src/native_ui.rs`）
- `scrawl`（`src/native/pill/{mod.rs,model.rs,atlas.rs,pill.metal}`、`scrawl/perf/start-latency.md`）

---

## 摘要

1. **GPUI 已经成长为一个 17.4 万行代码的多 crate 平台引擎（Zed `5447804` 中 `gpui*` 共 13 个 crate），而 `gpui 0.2.2` 时只有约 9.7 万行。** 从 `0.2.2` 到 2026 年 10 月，Zed 把 GPUI 拆成了 `gpui`（101,878 行）、`gpui_apple`（5,351 行，共享 Metal + CoreText）、`gpui_macos`（9,711 行）、`gpui_ios`（3,684 行）、`gpui_linux`（16,934 行）、`gpui_windows`（14,798 行）、`gpui_wgpu`（7,969 行，取代 `blade-graphics`，驱动 Linux 与 Web）以及 `gpui_web`（7,866 行，WASM + WebGPU/WebGL2 + Canvas2D 回退）。
2. **GPUI 的渲染器是一个扁平的 7 种图元批处理器（`Shadow`、`Quad`、`Underline`、`MonochromeSprite`、`SubpixelSprite`、`PolychromeSprite`、`Path`、`Surface`），由一棵 4 叉空间 R 树（`BoundsTree`）排序。** 它把图元打包进单个 64 KB 对齐的 `InstanceBuffer`（`crates/gpui_apple/src/metal_renderer.rs:58-77`），并通过 `BoundsTree<Bounds<ScaledPixels>>`（`crates/gpui/src/bounds_tree.rs:14-18`，`MAX_CHILDREN = 4`）跨 `DrawOrder` 合并互不重叠的绘制批次，典型编辑器帧的 GPU 编码/渲染耗时约为 0.2–0.8 ms。
3. **GPUI 渲染上最大的弱点是整窗重绘、缺少离屏图层/滤镜合成，以及同步的窗口缩放屏障。** GPUI 每个脏帧都会清除并重绘整个窗口 drawable（`MTLLoadAction::Clear`，没有脏矩形裁剪式损伤）。它的 `AnyView::cached` 机制（`crates/gpui/src/view.rs:258-312`、`crates/gpui/src/window.rs:4014-4123`）只通过回放 `Scene` 片段（`Scene::replay`，`crates/gpui/src/scene.rs:208-274`）跳过 *CPU* 上的布局/prepaint/绘制。更糟的是，`Path` 批次会在*每个*路径批次上清除并解析一张全视口 4x MSAA 中间纹理（`crates/gpui_apple/src/metal_renderer.rs:1100-1215`），而实时缩放窗口时会设置 `presentsWithTransaction = true`，并在主线程上调用 `command_buffer.waitUntilScheduled()`（`crates/gpui_apple/src/metal_renderer.rs:845-853`）。
4. **Kit 的 `kitlangton/gpui`（`2582af8`）四项修复中，有两项在上游 Zed（`5447804`）里仍然缺失。** 上游 Zed 现在已包含基于感知亮度的字形膨胀（`glyph_dilation_for_color`，`crates/gpui_apple/src/text_system.rs:265-274, 510-516`）和三角分布蓝噪声渐变抖色（dithering）（`gradient_color`，`crates/gpui_apple/src/shaders.metal:326-331`）。但上游 Zed **仍然**没有在 `shadow_fragment`（`crates/gpui_apple/src/shaders.metal:472-502`）中对高斯阴影做抖色，在 `use_display_p3` 为 false 时仍然不给 `CAMetalLayer` 配置色彩空间（`crates/gpui_apple/src/metal_renderer.rs:321-334`），也仍然没有 `crates/gpui_macos/src/display_link.rs:28-56` 里的 `CVDisplayLinkCreateWithCGDisplay` 回退（会在无头或休眠的 Mac Studio 显示器上导致 `kCVReturnInvalidDisplay = -6661` 的 panic/失败）。
5. **GPUI 的三阶段 `Element` 管线（`request_layout` → `prepaint` → `paint`）加 `EntityMap` 租借（lease）模型，对静态/编辑器类 UI 很顺手，但对编排式动效和嵌套状态很脆弱。** 实体在 `update` 期间会从 `SecondaryMap<EntityId, Box<dyn Any>>` 中租借出来放到栈上（`crates/gpui/src/app/entity_map.rs:138-233`），只要某个观察者、事件回调或 AppKit 代理重入了正在更新的实体，就会在运行时触发 `double_lease_panic` 崩溃。
6. **Zed 的文本引擎（`sum_tree` → `rope` → `text` → `multi_buffer` → `editor::display_map`）是同类最佳，并且与 GPUI 干净解耦。** `SumTree<T>`（`crates/sum_tree/src/sum_tree.rs:18`，`TREE_BASE = 6`，每个节点 12 项）加上 `Chunk`（`crates/rope/src/chunk.rs:9-33`，128 字节的 `ArrayString`，带有分别用于 `chars`、`chars_utf16`、`newlines`、`tabs` 的四个 `u128` 位图），借助硬件 `popcnt`/`tzcnt` 在 UTF-8 字节、UTF-16 码元和 `Point(row, col)` 之间做 $O(\log N)$ 查找；`LineLayoutCache`（`crates/gpui/src/text_system/line_layout.rs:458-560`）再加上零分配的 `shape_line_by_hash`（`crates/gpui/src/text_system.rs:689-720`）。
7. **上游 GPUI 新增了 `spring.rs`、`hot_reload.rs`（`subsecond`）、`AccessKit`（`window/a11y.rs`）、`gpui_ios` 和 `gpui_web`，但动画仍然只是闭包包装。** 即便有了 `SpringAnimation`（`crates/gpui/src/spring.rs:1-214`），GPUI 的动画仍是在每个 tick 的 `request_layout` 里克隆并重建被包裹的元素子树（`crates/gpui/src/elements/animation.rs:208-246`）：被打断重定向时不保留速度，没有主线程之外的合成器，也没有仅更新 GPU 属性的快速路径。
8. **启动器和 Scrawl 都在 GPUI 上撞到了硬性的架构墙，并用原生 AppKit/Core Animation/Metal surface 取代了 GPUI 窗口。** 启动器的 GPUI 形变存在 6 个结构性视觉缺陷（`launcher/docs/motion.md:20-75`）、11–18 ms 的字形/emoji 冷启动卡顿（`launcher/docs/perf-log.md:72-97`），以及 641 µs 的 `SyncList` 重新测量，于是它把面板迁到了由 `WindowServer` 合成的 `CASpringAnimation` + SwiftUI 面板上（`launcher/src/native_ui.rs`）。Scrawl 把 GPUI 的 `HudPillWindow` 换成了 440 行的三 pass 原生 `CAMetalLayer` + `NSGlassEffectView` 渲染器（`scrawl/src/native/pill/mod.rs:1-31`），以获得离屏模糊/发光 pass、亚毫秒级冷启动（隐藏初始化 `0.08 ms`，对比急切初始化 `6.93 ms`）以及零空闲 CPU。
9. **Warp 的 `warpui`（`warpdotdev/warp` 中的 `crates/warpui_core` + `crates/warpui`，MIT 许可）是 GPUI v1 的直系兄弟——2021 年与 Nathan Sobo 共同设计的。** Warp 保留了保留式的 `Presenter` + Flutter 风格 `SizeConstraint` 的 `Element` 树，同时加入了 GPUI 没有的两项值得注意的创新：基于线程本地存储的自动依赖追踪 `Tracked<T>`（`crates/warpui_core/src/core/autotracking/mod.rs:1-200`，不再需要手写 `cx.notify()`），以及 GUI + Ratatui TUI 双呈现器（`crates/warpui_core/src/presenter/tui.rs:1-150`）。不过，它的渲染管线（3 个着色器、没有淘汰机制的货架 next-fit 图集、没有子像素抗锯齿、没有离屏滤镜 pass）能力不如 GPUI。
10. **对 Rune 的建议：不要 fork GPUI（或 `warpui`）；构建一套全新的模块化架构，同时借用 `sum_tree`/`rope`、`BoundsTree` 批处理、`etagere` + `LineLayoutCache`，以及 `kitlangton/gpui`（`2582af8`）的着色器/文本改进。** fork GPUI 会把 Rune 锁进一个 17.4 万行的单体 `App`/`Window` 上帝对象里：要修复借用重入、实现保留式合成器图层、可打断的弹簧动画重定向、离屏滤镜图、损伤追踪渲染，最终还是得重写核心。

---

## 1. GPUI 渲染器（`gpui`、`gpui_apple`、`gpui_wgpu`、`gpui_windows`）

### 1.1 场景表示与批处理（`crates/gpui/src/scene.rs`、`bounds_tree.rs`）

每一帧，GPUI 的绘制阶段都会填充一个扁平的 `Scene` 结构体（`crates/gpui/src/scene.rs:34-46`）：

```rust
pub struct Scene {
    pub(crate) shadows: Vec<Shadow>,
    pub(crate) quads: Vec<Quad>,
    pub(crate) paths: Vec<Path<ScaledPixels>>,
    pub(crate) underlines: Vec<Underline>,
    pub(crate) monochrome_sprites: Vec<MonochromeSprite>,
    pub(crate) subpixel_sprites: Vec<SubpixelSprite>,
    pub(crate) polychrome_sprites: Vec<PolychromeSprite>,
    pub(crate) surfaces: Vec<PaintSurface>,
    layer_stack: Vec<DrawOrder>,
    bounds_tree: BoundsTree<Bounds<ScaledPixels>>,
}
```

- **通过 `BoundsTree` 做空间 `DrawOrder` 分配：** 如果分配单调递增的 z 索引，那么只要父节点先画一个 quad、再画文本、再画另一个兄弟 quad，批处理就会被打断。GPUI 不这么做，而是在 `Scene::insert_primitive` 中查询 `bounds_tree.insert(bounds)`（`crates/gpui/src/scene.rs:171-206`）。`BoundsTree`（`crates/gpui/src/bounds_tree.rs:14-18`）是一棵自定义的 4 叉 R 树（`MAX_CHILDREN: usize = 4`），每个节点存放其后代中最大的 `u32` 顺序值。查询这棵树，找出场景中已有的、与当前图元*空间相交*的图元的最高 `DrawOrder`，并分配 `max_overlapping_order + 1`。因此，同类且互不重叠的图元会得到相同的 `DrawOrder`（或排在相邻位置）。
- **完成与 `PrimitiveBatch` 迭代器：** 在 `Window::draw` 末尾，`Scene::finish()`（`crates/gpui/src/scene.rs:283-292`）用 `.sort_unstable()` 按 `(draw_order, id)` 对全部 7 个图元向量排序。在 `present()` 期间，`Scene::batches()`（`crates/gpui/src/scene.rs:299-415`）运行一个 7 路归并迭代器，把相邻的同类图元（精灵还要求同一个 `AtlasTextureId`）合并成单个 `PrimitiveBatch` 实例化绘制调用。
- **坐标空间：** 布局使用逻辑 `Pixels(f32)`，场景图元以 `ScaledPixels(f32)`（`Pixels * scale_factor`）存储，图集/光栅化坐标使用整数 `DevicePixels(i32)`（`crates/gpui/src/scene.rs:10-25`）。

### 1.2 Metal 后端（`crates/gpui_apple/src/metal_renderer.rs`、`shaders.metal`）

在 macOS 和 iOS 上，`MetalRenderer`（`crates/gpui_apple/src/metal_renderer.rs:226-265`）渲染到一个 `CAMetalLayer`：
- **单缓冲区实例化：** 所有每帧实例数据（`Quad`、`Shadow`、`Underline`、`MonochromeSprite`、`SubpixelSprite`、`PolychromeSprite`、`PathRasterizationVertex`、`PathSprite`）都以 bump 方式写入同一个共享的 `InstanceBuffer`（`crates/gpui_apple/src/metal_renderer.rs:58-77`，默认容量 `2 * 1024 * 1024` 字节 = 2 MB，可动态增长），子分配按 64 KB 对齐（`align = 64 * 1024`）。如果缓冲区在帧中途溢出，`draw()` 返回 `false`，把 `instance_buffer_size` 翻倍，并重试命令缓冲区的编码（`crates/gpui_apple/src/metal_renderer.rs:483-509`）。
- **三缓冲池：** `InstanceBufferPool`（`crates/gpui_apple/src/metal_renderer.rs:79-121`）持有 `max_buffers_in_flight = 3`（`CAMetalLayer.maximumDrawableCount = 3`），并在 `MTLCommandBuffer` 的完成处理块中把缓冲区归还到池里（`crates/gpui_apple/src/metal_renderer.rs:835-843`）。
- **8 个渲染管线状态：**
  1. `quads`（`quad_vertex` / `quad_fragment`，`crates/gpui_apple/src/shaders.metal:333-444`）：带每角圆角半径（`Corners<ScaledPixels>`）和每边边框宽度（`Edges<ScaledPixels>`）的 SDF 圆角矩形，支持虚线/实线边框抗锯齿，以及纯色/线性渐变背景填充（`BackgroundTag::Solid | LinearGradient | PatternSlash`）。
  2. `shadows`（`shadow_vertex` / `shadow_fragment`，`crates/gpui_apple/src/shaders.metal:446-502`）：对 SDF 圆角盒做解析式 4 步高斯积分（X 方向用 `erf` 近似，Y 方向用 4 采样求积）。
  3. `underlines`（`underline_vertex` / `underline_fragment`，`crates/gpui_apple/src/shaders.metal:551-621`）：直线或正弦波（`wavy`）下划线。
  4. `monochrome_sprites`（`monochrome_sprite_vertex` / `monochrome_sprite_fragment`，`crates/gpui_apple/src/shaders.metal:623-702`）：从 `MetalAtlas` 采样 `R8Unorm` 字形/SVG 遮罩，支持 2x2 `TransformationMatrix`（用于旋转的 SVG），输出预乘的 `HSLA -> linear/sRGB RGBA`。
  5. `subpixel_sprites`（`subpixel_sprite_vertex` / `subpixel_sprite_fragment`，`crates/gpui_apple/src/shaders.metal:704-777`）：使用双源混合（`color(0), index(0)` 与 `color(0), index(1)`）和 `Source1Color` 混合因子来做 LCD 子像素文本抗锯齿。（注：在 `gpui_apple` 的 macOS 上默认禁用，那里更倾向于灰度 + 亮度膨胀；Windows/Linux 上使用。）
  6. `polychrome_sprites`（`polychrome_sprite_vertex` / `polychrome_sprite_fragment`，`crates/gpui_apple/src/shaders.metal:779-858`）：`BGRA8Unorm` 图集图块（彩色 emoji、位图图像），带 SDF 圆角裁剪、灰度滤镜和不透明度。
  7. `paths_rasterization` + `paths`（`path_rasterization_vertex`/`fragment` 与 `path_vertex`/`fragment`，`crates/gpui_apple/src/shaders.metal:504-549`）：任意矢量路径（`PathBuilder`，`crates/gpui/src/path_builder.rs:1-250`）。填充路径使用 Lyon（`lyon::tessellation::FillTessellator`）或 Loop-Blinn 二次曲线 UV 坐标（`PathVertex` 中的 `st_position`）；描边路径使用 `lyon::tessellation::StrokeTessellator`。
  8. `surfaces`（`surface_vertex` / `surface_fragment`，`crates/gpui_apple/src/shaders.metal:860-910`）：经硬件解码的 `CVPixelBuffer`（`kCVPixelFormatType_420YpCbCr8BiPlanarFullRange`），通过 `CVMetalTextureCache` 做 YCbCr 到 RGB 的视频 surface。

### 1.3 GPUI 渲染器中的严重瓶颈

1. **路径渲染为每个路径批次分配并清除一张全视口 4x MSAA 纹理：** 见 `MetalRenderer::draw_paths_to_intermediate`（`crates/gpui_apple/src/metal_renderer.rs:1100-1215`）。每当 `Scene::batches()` 产出一个 `PrimitiveBatch::Paths`（如果包围盒重叠，它无法跨过中间的 `Quad` 或 `MonochromeSprite` 合并），GPUI 就会结束主 `MTLRenderCommandEncoder`，在一张**全窗口**的 `path_sample_count = 4` MSAA 纹理 + 解析纹理上开始新的渲染 pass（对整个视口做 `MTLLoadAction::Clear`，而不只是路径的包围盒！），渲染路径三角形，结束编码器，再用 `MTLLoadAction::Load` 开启一个*新的*主 `MTLRenderCommandEncoder`，通过 `path_sprite` 把解析后的纹理 blit 上去。一帧里有 N 个交错的路径图层，就会触发 $2N + 1$ 次整个渲染 pass 切换和 $N$ 次全窗口 4x MSAA 清除。
2. **没有离屏图层栈、背景滤镜或分组不透明度：** `window.with_element_opacity(opacity, ...)`（`crates/gpui/src/window.rs:1249`）只是在 CPU 绘制时把 `element_opacity` 乘进每个 quad/sprite 的颜色里。半透明容器内相互重叠的子元素会彼此透出（经典的 alpha 合成缺陷），而不是作为一个整体合成。完全不支持离屏高斯模糊、毛玻璃（vibrancy）或着色器后处理 pass——这就是 Scrawl 为了实现发光/模糊的 HUD 药丸不得不绕过 GPUI 的原因（`scrawl/src/native/pill/mod.rs:1-31`）。
3. **每帧整窗重绘与 `Scene::replay` 的局限：** GPUI 在 GPU 层面没有脏矩形裁剪/损伤追踪；`draw()` 总是对整个 `CAMetalDrawable` 执行 `MTLLoadAction::Clear`。`Entity::cached`（`crates/gpui/src/view.rs:258`）+ `Scene::replay`（`crates/gpui/src/scene.rs:208-274`）会把上一帧的 `Quad`/`MonochromeSprite` 结构体从 `rendered_frame.scene` 复制到 `next_frame.scene`，并在 CPU 上把每个图元重新插入 `BoundsTree`。只要窗口里*任何*动画走了一个 tick，整个窗口的 `Scene` 都会被重新排序、重新上传到 `InstanceBuffer`，并由 GPU 重新渲染。
4. **缩放期间同步的 `presentsWithTransaction` 停顿：** 窗口缩放期间（`crates/gpui_macos/src/window.rs:3320-3341`），GPUI 会设置 `renderer.set_presents_with_transaction(true)`，这会在主线程上强制执行 `command_buffer.commit(); command_buffer.wait_until_scheduled(); drawable.present();`（`crates/gpui_apple/src/metal_renderer.rs:845-853`）。

### 1.4 跨平台渲染器（`gpui_wgpu`、`gpui_windows`）

- **`gpui_wgpu`（`crates/gpui_wgpu/src/wgpu_renderer.rs:1-250`）：** 在 `gpui 0.2.2` 中，Linux 使用 `blade-graphics`。到 2026 年 10 月（`5447804`），Zed 已用 `gpui_wgpu`（7,969 行）取代 `blade-graphics`，它现在同时驱动 `gpui_linux`（通过 Vulkan/GL 的 Wayland + X11）和 `gpui_web`（WebGPU + WebGL2 回退）。它用 WGSL（`crates/gpui_wgpu/src/shaders.wgsl`）实现了完全相同的 7 种图元管线，在适配器支持时使用双源混合（`wgpu::Features::DUAL_SOURCE_BLENDING`，`crates/gpui_wgpu/src/wgpu_renderer.rs:150-166`），在 WebGL2/不配合的驱动上回退到单源 alpha 混合。
- **`gpui_windows`（`crates/gpui_windows/src/directx_renderer.rs:1-200`）：** 使用原生 Direct3D 11（`ID3D11Device`、`IDXGISwapChain1`），并绑定到 `IDCompositionDevice` / `IDCompositionVisual`（`DirectComposition`），以支持透明/亚克力窗口和低延迟的 flip 模型呈现，路径使用 4x MSAA 中间纹理（`PATH_MULTISAMPLE_COUNT = 4`，第 29 行），HLSL 着色器在构建时编译。

### 1.5 纹理图集（`crates/gpui_apple/src/metal_atlas.rs` 中的 `etagere`）

`MetalAtlas`（`crates/gpui_apple/src/metal_atlas.rs:1-250`）封装了 `etagere::BucketedAtlasAllocator`：
- 按 `AtlasTextureKind` 分别维护纹理列表：
  - `Monochrome` → `MTLPixelFormatR8Unorm`（字形、经光栅化的 `resvg` SVG）
  - `Subpixel` → `MTLPixelFormatBGRA8Unorm`
  - `Polychrome` → `MTLPixelFormatBGRA8Unorm`（彩色 emoji、图像）
- 起始页大小：Monochrome/Subpixel 为 **1024×1024**，Polychrome 为 **2048×2048**（`crates/gpui_apple/src/metal_atlas.rs:138-145`），`etagere` 填满后会动态分配更多 `MTLTexture` 页。
- 上传由 CPU 同步完成，写入 `MTLStorageModeManaged`（Intel）或 `MTLStorageModeShared`（Apple Silicon 统一内存），通过 `replaceRegion_mipmapLevel_withBytes_bytesPerRow`（`crates/gpui_apple/src/metal_atlas.rs:265-285`）。

### 1.6 逐项差异分析：`kitlangton/gpui`（`2582af8`）与上游 Zed（`5447804`）

在 `kitlangton/gpui` 中，提交 `2582af8`（"Fix Metal display link fallback and rendering quality"，改动 4 个文件，+127/-16 行）修复了 `gpui 0.2.2` 中四个具体的生产环境 bug：

| `kitlangton/gpui`（`2582af8`）中的修复 | 在 `kitlangton/gpui` 中的实现方式 | 在上游 Zed（`5447804`，2026 年 10 月）中的状态 |
|---|---|---|
| **1. `CVDisplayLink` 回退（`src/platform/mac/display_link.rs:25-60`）** | 当 `CVDisplayLinkCreateWithCGDisplay(display_id, ...)` 因 `kCVReturnInvalidDisplay`（`-6661`，常见于无头/休眠显示器或虚拟显示器）失败时，回退到 `CVDisplayLinkCreateWithActiveCGDisplays`，并尽力调用 `CVDisplayLinkSetCurrentCGDisplay`。 | **上游 Zed 中缺失。** `crates/gpui_macos/src/display_link.rs:28-56` 仍然调用 `CVDisplayLinkCreateWithCGDisplay`，并在 `CVReturn` 非零时立即返回 `Err`！更糟的是，`crates/gpui_macos/src/window.rs:839-845` 在 `!occlusionState.contains(NSWindowOcclusionStateVisible)` 时会跳过启动 display link，但 `WindowFrameSource` 只有在被遮挡时才使用 60 Hz 的 `dispatch_source_create(DISPATCH_source_type_timer)` 回退（`display_link.rs:240-310`）。 |
| **2. 显式的 `sRGB` `CAMetalLayer` 色彩空间（`src/platform/mac/metal_renderer.rs:257-263`）** | 在 `CAMetalLayer` 上设置 `layer.set_colorspace(CGColorSpaceCreateWithName(kCGColorSpaceSRGB))`，让 macOS WindowServer 在确定的 sRGB 色彩空间中合成 `BGRA8Unorm`，而不是未标记的设备 RGB。 | **上游 Zed 中部分缺失。** `crates/gpui_apple/src/metal_renderer.rs:321-334` 只在 `use_display_p3()` 为 true（`colorspace` 设置 =P3）时设置 `kCGColorSpaceDisplayP3`，为 false 时设置 `null()`，导致默认的 sRGB 窗口没有色彩空间标记！ |
| **3. 渐变 + 阴影抖色（`src/platform/mac/shaders.metal:326-331, 495-503`）** | 加入交错渐变噪声 `dither_noise(position)`（`fract(52.9829189 * fract(dot(position, float2(0.06711056, 0.00583715))))`）和三角分布 PDF `(n1 + n2 - 1.0) / 255.0`，同时作用于线性渐变（`gradient_color`）**和** `shadow_fragment`（按 `min(alpha * 2.0, 1.0)` 缩放），消除深色玻璃/阴影上的 8 位马赫带。 | **上游 Zed 中只合并了一半。** `crates/gpui_apple/src/shaders.metal:326-331` 有完全相同的 `gradient_color` 三角抖色，**但 `shadow_fragment`（`crates/gpui_apple/src/shaders.metal:472-502`）没有任何抖色**，所以在 8 位 `BGRA8Unorm` 下，细微的深色投影仍然会出现色带。 |
| **4. 感知亮度字形膨胀（`src/platform/mac/text_system.rs:274-305, 514-525`）** | 把恒定的黑底白字 CoreGraphics 字形光栅化（`set_gray_fill_color(0.0, 1.0)`）替换为 5 个离散的膨胀等级（`0..=4`），以 `RenderGlyphParams::dilation` 为键，依据感知亮度 `(0.2126*R + 0.7152*G + 0.0722*B).sqrt()` 选择，并调用 `cx.set_should_smooth_fonts(true)` + `cx.set_gray_fill_color(luminance, 1.0)`，让深色背景上的浅色文字获得 macOS 原生的笔画加粗效果。 | **上游 Zed 中已合并。** 原样存在于 `crates/gpui_apple/src/text_system.rs:265-274, 510-516`（`glyph_dilation_for_color`，`params.dilation as f64 * 0.25`）。 |

---

## 2. Element / View / Entity 模型（`crates/gpui/src/{app.rs,view.rs,element.rs,window.rs}`）

### 2.1 所有权与 `EntityMap` 租借模型（`crates/gpui/src/app/entity_map.rs`）

GPUI 通过让 `App` 成为所有有状态模型和视图的唯一所有者，来解决 Rust 的单一所有者图问题（`crates/gpui/src/_ownership_and_data_flow.rs:1-40`）：
- `EntityMap`（`crates/gpui/src/app/entity_map.rs:56-60`）存放 `entities: SecondaryMap<EntityId, Box<dyn Any>>`，以及 `ref_counts: Arc<RwLock<EntityRefCounts>>`（一个 `SlotMap<EntityId, AtomicUsize>`）。
- `Entity<T>` 是一个轻量句柄（`EntityId` + `Weak<RwLock<EntityRefCounts>>` + `PhantomData<T>`），在 `Clone`/`Drop` 时增减原子引用计数，并把引用计数为零的 ID 推入 `dropped_entity_ids`（`crates/gpui/src/app/entity_map.rs:190-209`）。
- **`entity.update(cx, |this, cx| ...)` 的工作方式：** `EntityMap::lease`（`crates/gpui/src/app/entity_map.rs:138-167, 219-227`）会把 `Box<dyn Any>` 从 `self.entities` 中**物理移除**（`self.entities.remove(entity_id)`），放到调用栈上的一个 `Lease<T>` 里，用 `(&mut T, &mut Context<T>)` 运行闭包，然后在 `end_lease` 中重新插入（`self.entities.insert(entity_id, entity)`）。
- **重入陷阱（`double_lease_panic`）：** 由于 `lease` 把 `Box<dyn Any>` 从 `SecondaryMap` 中移除，只要在 `update` 闭包还在调用栈上时，*任何*对同一个 `Entity<T>` 的 `.read(cx)` 或 `.update(cx)` 都会取到 `None`，并在运行时 panic（`crates/gpui/src/app/entity_map.rs:230-233`）：
  ```rust
  panic!("cannot {operation} {entity_type} while it is already being updated")
  ```
  `Context::notify()` 和 `Context::emit()` 会把副作用排入 `App::pending_effects`（`VecDeque<Effect>`），并且只在最外层的 `App::update` 结束时才循环冲刷；但同步回调（例如窗口激活/外观回调、焦点监听器，或者收到 `&mut App` 又同时持有 `Entity<Self>` 的辅助方法）经常会触发这个 panic。请注意 `crates/gpui/src/window.rs:1992-2000`：Zed 自己就不得不在 `on_appearance_changed` 里于 `foreground_executor` 上派生一个异步任务，专门用来避开同步的 App 借用 panic！

### 2.2 视图（`Render`）、组件（`RenderOnce`）与三阶段 `Element` 管线

在 GPUI 中（`crates/gpui/src/view.rs:197-247`、`crates/gpui/src/element.rs:1-520`）：
- **有状态视图（`impl Render for MyView`）：** 在 `Entity<MyView>` 中持有持久状态。调用 `cx.notify()` 会在 `window.dirty_views` 中把该 `EntityId` 标记为脏（`crates/gpui/src/window.rs:2265-2275`）。
- **无状态组件（`#[derive(IntoElement)] impl RenderOnce for MyButton`）：** 每帧按值消费（`fn render(self, window: &mut Window, cx: &mut App) -> impl IntoElement`）。
- **三阶段 `Element` trait（`crates/gpui/src/element.rs:50-145`）：**
  1. **`request_layout(&mut self, global_id, inspector_id, window, cx) -> (LayoutId, Self::RequestLayoutState)`：** 构建 Taffy 布局树（`TaffyLayoutEngine`，`crates/gpui/src/taffy.rs:31-107`，它封装了 `taffy::TaffyTree`，带 `taffy.disable_rounding()`，并在 `compute_layout` 中自行做像素对齐）。视图在这个阶段调用 `Render::render`（如果有缓存，则在 `prepaint` 期间调用）。
  2. **`prepaint(&mut self, global_id, inspector_id, bounds, request_layout, window, cx) -> Self::PrepaintState`：** 在 Taffy 于根节点完成 `compute_layout` **之后**运行（`crates/gpui/src/window.rs:3721-3728`）。此时每个元素都已知道自己解析后的 `Bounds<Pixels>`。元素在这里注册 `Hitbox`（`window.insert_hitbox`），把 `DispatchNode` 推入 `DispatchTree` 以便键盘/动作路由，在屏幕阅读器处于活动状态时构建 `AccessKit` 节点（`crates/gpui/src/element.rs:428-463`），并对文本行做整形。
  3. **`paint(&mut self, global_id, inspector_id, bounds, request_layout, prepaint, window, cx)`：** 在 `self.mouse_hit_test = self.next_frame.hit_test(self.mouse_position)`（`crates/gpui/src/window.rs:3758`）之后运行。由于命中测试发生在 `prepaint` 与 `paint` *之间*，元素可以在 `paint` 期间查询 `hitbox.is_hovered(window)`，在同一帧里输出悬停颜色/光标，不会有 1 帧的滞后！元素把图元推入 `window.next_frame.scene`，并注册鼠标监听器（`window.on_mouse_event`）。
- **`ElementArena`（`crates/gpui/src/arena.rs`、`window.rs:395-476`）：** `AnyElement` 盒子以 bump 方式分配进每个 `App` 一份的 `Arena`（在 `window.draw(cx)` 末尾通过 `arena_clear_needed.clear(cx)` 清空，`crates/gpui/src/window.rs:1910-1912`），所以每帧构造成千上万个 `Div`/`Svg`/`Canvas` 元素不会碰到系统分配器。
- **跨帧元素状态（`GlobalElementId`）：** 带显式 `.id(...)` 的元素会压入 `window.element_id_stack`（`ElementIdStack`，`crates/gpui/src/window.rs:1023`），形成按路径哈希的 `GlobalElementId`（`crates/gpui/src/element.rs:250-285`）。`window.with_element_state::<S, _>(global_id, ...)` 把状态从 `rendered_frame.element_states`（`FxHashMap<(GlobalElementId, TypeId), ElementStateBox>`）移动到 `next_frame.element_states`（`crates/gpui/src/window.rs:1203-1210`）。帧结束时，未被访问的状态会被自动丢弃（即时模式 GC）。
- **视图缓存（`Entity::cached`，`crates/gpui/src/view.rs:258, 484-643`）：** 仅限选择启用（`entity.cached(style)`），并且要求调用方提供明确的 `StyleRefinement`，因为 GPUI 会在 `request_layout` 期间跳过对 `Render::render` 的调用！在 `prepaint_view`（`view.rs:546-561`）里，如果 `bounds`、`content_mask` 和 `text_style` 与上一帧一致，且 `!window.dirty_views.contains(&entity_id)`，GPUI 会调用 `window.reuse_prepaint` 和 `window.reuse_paint`（`crates/gpui/src/window.rs:4014-4123`），把 hitbox、鼠标监听器、分发树节点、行布局和 `Scene` 图元从 `rendered_frame` 以切片方式克隆进 `next_frame`。**痛点：** 注意 `window.rs:3463-3500` 和 `3893-3900` 的注释——由于 `reuse_prepaint`/`reuse_paint` 依赖指向扁平 `Frame` 向量的脆弱索引区间（`Range<PrepaintStateIndex>`、`Range<PaintIndex>`），任何会移动向量索引的修改（例如嵌套的 `deferred_draws`，或对 `input_handlers` 执行 `.pop()`）都会破坏缓存的子树并触发 panic！

### 2.3 焦点、动作与快捷键分发（`crates/gpui/src/key_dispatch.rs`）

- **`FocusHandle` 与 `FocusId`（`crates/gpui/src/window.rs:543-726`）：** 由 `App::focus_handles` 持有的带引用计数的 slotmap 键。在 `prepaint` 期间，`.track_focus(&focus_handle)` 会把一个 `FocusId` 挂到 `DispatchTree` 中当前的 `DispatchNode` 上（`crates/gpui/src/key_dispatch.rs:220-224`）。
- **`DispatchTree` 与 `KeyContext`（`crates/gpui/src/key_dispatch.rs:71-250`）：** 每帧都会构建一棵与元素层级对应的 `DispatchNode` 树。每个节点可以持有 `KeyContext`（例如 `"Editor && mode == full"`）、`focus_id`、`key_listeners` 和 `action_listeners`（`TypeId` → 闭包）。
- **捕获与冒泡阶段：** 键击到达时，`DispatchTree::dispatch_key` 计算从根 `DispatchNode` 到获得焦点的 `FocusId` 的 `focus_path`，按从最深上下文到根的顺序，把单键或多键和弦序列（`"cmd-k left"`）与 `Keymap` 匹配，然后分发得到的 `Action`（`Capture` 阶段自上而下，再进入 `Bubble` 阶段自下而上）。

---

## 3. 文本与布局系统（`crates/gpui/src/text_system.rs`、`sum_tree`、`rope`、`text`、`multi_buffer`）

### 3.1 平台文本整形与光栅化后端

GPUI 把平台文本整形抽象在 `PlatformTextSystem` 之后（`crates/gpui/src/platform.rs`）：
1. **macOS 与 iOS（`AppleTextSystem`，`crates/gpui_apple/src/text_system.rs:1-749`）：**
   - 用 `font-kit` 做字体加载/度量，用 Apple **CoreText**（`CTLine::new_with_attributed_string`，`crates/gpui_apple/src/text_system.rs:540-636`）做整形。
   - **跨语法 run 打断连字的技巧（`crates/gpui_apple/src/text_system.rs:567-579`）：** CoreText 一次整形整个 `CFAttributedString`，如果相邻语法 token 的属性相同，它就会跨 token 形成连字。因此 GPUI 在相邻的 `FontRun` 上交替使用 `px(f32::from(font_size).next_up())`（1 ULP 的浮点增量！）（`break_ligature = !break_ligature`），让 CoreText 在 token 边界处断开连字（例如光标或选区把 `!=` 分开时）。
   - **子像素定位与膨胀（`crates/gpui_apple/src/text_system.rs:480-537`）：** 把字形光栅化进 8 位灰度 `CGContext`（彩色 emoji 则用 32 位 RGBA 预乘，再换成直通 alpha 的 BGRA），取 `SUBPIXEL_VARIANTS_X = 4, SUBPIXEL_VARIANTS_Y = 1`（`crates/gpui/src/text_system.rs:49-52`），把字形原点偏移 `subpixel_variant / 4.0` 个设备像素，并应用 5 级亮度膨胀（`0.0..=1.0` 的灰度填充色，配合 `set_should_smooth_fonts(true)`）。
2. **Linux 与 Web（`CosmicTextSystem`，`crates/gpui_wgpu/src/cosmic_text_system.rs:1-200`）：**
   - 用 `cosmic-text`（`FontSystem`、`ShapeLine`、`ShapeBuffer`——底层使用 `rustybuzz` / HarfBuzz）做整形，用 `swash`（`ScaleContext`）做带子像素定位的字形/emoji 光栅化。
   - 在 `gpui_web`（`crates/gpui_web/src/text_system.rs:1-200`）中，`WebTextSystem` 封装了 `CosmicTextSystem`（加载内嵌字体），并增加了一个 **Canvas2D 回退**（`CanvasFontFallback`）：用系统字体，通过浏览器原生的 `<canvas>` 2D 上下文来测量并光栅化缺失的 CJK/emoji 字形！
3. **Windows（`DirectWriteTextSystem`，`crates/gpui_windows/src/direct_write.rs:1-200`）：**
   - 用 `IDWriteFactory5`、`IDWriteTextAnalyzer1` 和 `IDWriteFontFallback` 做整形，用带 gamma/对比度表的 ClearType 子像素渲染（`DirectXRenderer::get_font_info`，`directx_renderer.rs:32-37`），并用专门的 Direct3D 11 着色器 pass（`ShaderModule::EmojiRasterization`，`direct_write.rs:63-165`）把分层的 COLRv0/COLRv1/DirectWrite 彩色字形光栅化进图集。

### 3.2 `LineLayoutCache` 与零分配哈希查找（`crates/gpui/src/text_system/line_layout.rs:458-560`）

- `LineLayoutCache` 维护两张 `FrameCache` 映射（`previous_frame` 和 `current_frame`）。每条整形后的文本行先在 `current_frame` 中查找；未命中时检查 `previous_frame`，找到就把 `Arc<LineLayout>` 移入 `current_frame`，仍未命中则调用 `platform_text_system.layout_line(...)`。在 `finish_frame()` 时，`previous_frame` 被替换为 `current_frame`，于是刚绘制的这一帧里没用到的行布局会被自动淘汰。
- **`shape_line_by_hash`（`crates/gpui/src/text_system.rs:689-720`）：** 近期加入 Zed，使编辑器能对 rope chunk + `FontRun` 做哈希并命中 `lines_by_hash`，*无需*每帧为每个可见行分配一个连续的 `SharedString`。

### 3.3 Zed 的 Rope、`SumTree`、CRDT `Buffer`、`MultiBuffer` 与 `DisplayMap`

Zed 的文本架构是一座由不可变、持久化、`Arc` 共享的 B+ 树层层叠起来的塔（`crates/sum_tree/src/sum_tree.rs:1-200`）：

```
[ DisplayMap ]      ← Highlighting + BlockMap (diagnostics/creases)
      ↑
[ WrapMap ]         ← Soft-wrapping transforms (SumTree<WrapTransform>)
      ↑
[ TabMap ]          ← Hard-tab expansion transforms
      ↑
[ FoldMap ]         ← Code folding transforms (SumTree<FoldTransform>)
      ↑
[ InlayMap ]        ← LSP inlay hints injected without mutating buffer
      ↑
[ MultiBuffer ]     ← Excerpts from 1..N buffers (SumTree<Excerpt>) — powers project search & split diffs
      ↑
[ text::Buffer ]    ← CRDT operation log, Lamport anchors, UndoMap, SumTree<Fragment>
      ↑
[ rope::Rope ]      ← SumTree<Chunk> (128-byte ArrayString + 4x u128 bitmaps)
```

1. **`SumTree<T: Item>`（`crates/sum_tree/src/sum_tree.rs:18`）：** 一棵写时复制的 B+ 树（`Arc<Node<T>>`），`TREE_BASE = 6`（每个节点最多 $2 \times 6 = 12$ 个子指针或叶子项）。每个内部节点为每个子节点缓存一个 `Summary`（带 `zero()` 和 `add_summary()` 的幺半群）。一棵 `SumTree` 可以沿**任何由 `S` 派生的 `Dimension<'a, S>`** 以 $O(\log_{12} N)$ 的时间索引和二分查找（`cursor.seek(&target, Bias::Left)`），并以 $O(1)$ 的代价克隆（`Arc::clone`）交给后台线程！
2. **`rope::Rope` 与 `Chunk`（`crates/rope/src/{rope.rs,chunk.rs}`）：**
   - `Rope` 就是 `SumTree<Chunk>`（`crates/rope/src/rope.rs:26-28`）。
   - 每个叶子 `Chunk`（`crates/rope/src/chunk.rs:9-33`）持有一个内联的 `ArrayString<128, u8>`（`MAX_BASE = 128`，`MIN_BASE = 64`），外加**四个 `u128` 位图**（128 字节 chunk 中每个字节占 1 位！）：
     - `chars: u128`——当且仅当 `text[i]` 是 UTF-8 码点起始字节时，第 $i$ 位为 1。
     - `chars_utf16: u128`——每个 UTF-8 起始字节对应的第 $i$ 位为 1，*另外*对于 4 字节的 UTF-8 序列（$\ge 240$，占 2 个 UTF-16 码元），第 $i+1$ 位也为 1。因此 `(chars_utf16 & mask).count_ones()` 一条 CPU 指令就能得到准确的 UTF-16 偏移！
     - `newlines: u128`——当且仅当 `text[i] == b'\n'` 时，第 $i$ 位为 1。
     - `tabs: u128`——当且仅当 `text[i] == b'\t'` 时，第 $i$ 位为 1。
   - 每个节点汇总出 `TextSummary { len: usize, chars: usize, len_utf16: OffsetUtf16, lines: Point, first_line_chars: u32, last_line_chars: u32, last_line_len_utf16: u32, longest_row: u32, longest_row_chars: u32 }`。在字节偏移、`Point(row, column)` 和 LSP 的 `PointUtf16(row, utf16_col)` 之间转换时，会沿 `SumTree` 下降到 128 字节的 `Chunk`，然后用位掩码 + `count_ones()`（`popcnt`）/ `leading_zeros()`（`lzcnt`）——不需要线性扫描字节。
3. **`text::Buffer` 与 `Anchor`（`crates/text/src/{text.rs,anchor.rs}`）：**
   - 实现了一个基于操作的 CRDT（`BufferSnapshot`，`crates/text/src/text.rs:113-124`），底层是 `visible_text: Rope`、`deleted_text: Rope`、`fragments: SumTree<Fragment>` 和 `insertions: SumTree<InsertionFragment>`。
   - `Anchor`（`Lamport` 时间戳 + 插入片段内的偏移 + `Bias`）能在任意并发的本地和远程编辑中存活，并通过 `fragments` 以 $O(\log N)$ 解析回字节/`Point` 偏移。
4. **`multi_buffer::MultiBuffer`（`crates/multi_buffer/src/multi_buffer.rs:74-93`）：**
   - 要么呈现单个 `Buffer`（`singleton: true`），要么呈现一棵 `SumTree<Excerpt>`，把多个 `Buffer` 的片段拼接进同一个统一坐标空间（`MultiBufferRow`、`MultiBufferPoint`、`Anchor`）。Zed 的每个编辑器视图——单文件、多缓冲区的项目搜索结果、内联 git diff 块、分栏 diff——渲染的都是 `MultiBuffer`。
5. **`editor::DisplayMap`（`crates/editor/src/display_map.rs:1-145`）：**
   - 一条 5 层管线（`InlayMap` → `FoldMap` → `TabMap` → `WrapMap` → `BlockMap`），每层都是一棵 `SumTree<Transform>`，带 `TransformSummary { input: TextSummary, output: TextSummary }`。它们通过 `Patch<T>`（`Edit<InputDim>` → `Edit<OutputDim>`）增量同步，使软换行（行超过阈值时，`WrapMap` 在后台线程异步运行）、代码折叠、inlay 提示以及内联的诊断/AI 块都无需修改底层的 `MultiBuffer`。

### 3.4 IME 与无障碍集成

- **macOS `NSTextInputClient`（`crates/gpui_macos/src/window.rs:236-270, 3368-3587`）：** 通过在 `GPUIView` 上注册 Objective-C 运行时类来实现，把 `insertText:replacementRange:`、`setMarkedText:selectedRange:replacementRange:`、`unmarkText`、`firstRectForCharacterRange:actualRange:` 和 `characterIndexForPoint:` 转发给当前元素的 `PlatformInputHandler`（在 `paint` 期间通过 `window.handle_input(&focus_handle, handler, cx)` 注册）。
- **iOS `UITextInput`（`crates/gpui_ios/src/ios/text_input.rs:129-200`）：** 通过一个隐藏的响应者 `GPUITextInputView` 实现，它继承 `UIView`，并带有自定义的 `GPUITextPosition`、`GPUITextRange` 和 `GPUITextSelectionRect` 类。
- **Web `ImeMirror`（`crates/gpui_web/src/window.rs:57, 70-86`）：** 把一个隐藏的 DOM `<textarea>`（`ImeMirror`）与 canvas 光标同步。
- **无障碍（`crates/gpui/src/window/a11y.rs`、`crates/gpui/src/_accessibility.rs`）：** 近期新增了 `AccessKit` 集成（`accesskit::TreeUpdate` 仅在 `window.a11y.is_active()` 为 true 时才在 `prepaint` 期间惰性构建，`crates/gpui/src/window.rs:3691-3694, 3790-3815`，使用 `GlobalElementId::accesskit_node_id()`，`crates/gpui/src/element.rs:253-255, 428-463`）。

---

## 4. 动画、平台层、热重载与真实世界的失败模式

### 4.1 动画架构（`crates/gpui/src/elements/animation.rs`、`spring.rs`）

- **在 `gpui 0.2.2`（`kitlangton/gpui`）中：** 只有基于时间的 `Animation { duration, oneshot, easing: Rc<dyn Fn(f32) -> f32> }`（`ease_in_out`、`cubic_bezier`、`pulsating_between`、`bounce`）。
- **在 Zed `5447804`（`crates/gpui/src/spring.rs:1-214`）中：** 上游 Zed 加入了解析式的欠阻尼/临界阻尼/过阻尼谐振子求解器（`SpringConfig { stiffness, damping, mass }`，预设 `SpringConfig::snappy()` = 刚度 400 / 阻尼 30，`bouncy()` = 300 / 15，`smooth()` = 200 / 25）以及 `SpringAnimation<T: Interpolatable>`（`f32`、`Pixels`、`Point<Pixels>`、`Size<Pixels>`、`Hsla`）。
- **GPUI 的动画模型为什么在根本上仍然受限：**
  1. **每个 tick 都做即时模式的子树克隆：** 见 `AnimationElement::request_layout`（`crates/gpui/src/elements/animation.rs:208-246`）和 `SpringElement::request_layout`（`crates/gpui/src/spring.rs:410-465`）。动画处于活动状态的每一帧，GPUI 都会克隆底层元素（`self.element.clone()`），调用用户的动画闭包 `animator(element, delta)`，安排 `window.request_animation_frame()`，然后跑完整的 **Taffy `request_layout` → `prepaint` → `paint` → 全窗口 `Scene` 排序 → GPU 清除并重绘**。
  2. **重定向时不保留速度：** `SpringAnimation`（`crates/gpui/src/spring.rs:165-195`）根据 `(from, to, start: Instant)` 以解析方式计算位置，初始速度为零（$\dot{x}(0) = 0$）。如果 `to` 在飞行途中改变（可打断的 UI 交互），重置弹簧会丢掉当前速度 $\dot{x}(t)$，而不是做积分，或者用非零 $v_0$ 求解初值问题。
  3. **受限于主线程：** 由于动画通过 `next_frame_callbacks` 在 `Window::draw` 内运行（`crates/gpui/src/window.rs:1878-1887`），主线程上任何卡顿（哪怕是 120 Hz ProMotion 显示器上的 8.4 ms）都会让窗口里所有动画一起掉帧。

### 4.2 启动器和 Scrawl 为什么不得不绕过 GPUI

Kit 自己的生产应用（启动器和 `scrawl`）提供了 GPUI 在哪里失效的最具体的实证：

#### 案例 A：启动器（`launcher/docs/{motion.md,perf-log.md}`）

启动器最初用 GPUI（`kitlangton/gpui`）构建面板和紧凑药丸的形变，并撞上了两堵墙：
1. **六个结构性的动效/合成缺陷（`launcher/docs/motion.md:20-75`）：**
   - *两个相互竞争的坐标空间：* 通过 AppKit 移动/缩放 `NSWindow`（`window.resize()`），同时在 GPUI 的 `Scene` 里渲染内部药丸，造成了 1 帧的不同步（"两个系统在争夺同一批像素"）。
   - *折叠时左上角锚点跳变：* 从展开的 680×424 窗口切换到紧凑的 100×36 药丸时，药丸会在 `NSWindow::setFrame:` 生效前，在 `(0,0)`（大窗口的左上角）渲染 1–2 帧。
   - *内容生硬弹出与背景突变：* 由于 GPUI 无法把两个保留的视图快照当作带独立缩放/模糊变换的离屏纹理做交叉淡化，搜索栏和结果列表在 1 帧内突然弹出（`Frame 12 → Frame 13`），背景 alpha 也发生突变（`0.95 → 0.30`）。
   - *启动器中的修复：* 启动器把 GPUI 形变和启动器面板替换为原生 AppKit/SwiftUI（`launcher/src/native_ui.rs:1-99`），使用单个 `NSGlassEffectView` / `CAMetalLayer`，由 `WindowServer` 中的 `CASpringAnimation` 以锁定的 120 Hz 驱动，每帧没有任何 Rust/CPU 参与。
2. **实测的 GPUI CPU 帧耗时与冷字形尖峰（`launcher/docs/perf-log.md:1-145`）：**
   - 稳态下 GPUI `Window::draw` 的 CPU 帧耗时（有缓存）：优化前 **2.65 ms**；去掉每行 `SyncList` 重新测量（对第 0 行重新测量，白费 **641 µs/帧**）和 `TextInput` 重新布局（**266 µs/帧**）后为 **1.46 ms**。
   - **冷字形/emoji 光栅化尖峰：** 在 GPUI 中打开 Emoji 网格会造成 **11.1–18.4 ms** 的帧尖峰（是 120 Hz 8.33 ms 预算的 2.2 倍），因为 `AppleTextSystem::rasterize_glyph`（`crates/gpui_apple/src/text_system.rs:435-537`）会同步分配一个 `CGContext`，在 CPU 主线程上渲染 `CTFont` 字形，并在 `paint` 期间上传到 `MetalAtlas`。
   - **内存占用：** 即使是带 `MetalRenderer`（3 个 2 MB `InstanceBuffer` + `MetalAtlas` 页 + 字体缓存）的空闲 GPUI 窗口，启动时也占用 **78.8 MB RSS**（`launcher/docs/perf-log.md:135`）。

#### 案例 B：Scrawl（`scrawl/src/native/pill/mod.rs`、`scrawl/perf/start-latency.md`）

Scrawl 的 HUD 药丸需要一个液态玻璃胶囊（`NSGlassEffectView`）、一个离屏高斯模糊的波形发光（`glow_a`、`glow_b` 中间 `RGBA8Unorm` 纹理）以及 120 Hz 弹簧动画：
- GPUI 的 `Scene` 无法表达多 pass 离屏模糊（`Pass 1: Clear glow_a` → `Pass 2: H-blur glow_a -> glow_b` → `Pass 3: Composite V-blurred glow_b + SDF shapes + R8 atlas text onto drawable`，`scrawl/src/native/pill/mod.rs:11-23`）。
- Scrawl 把 GPUI 的 `HudPillWindow` 替换为一个 440 行的原生 `NSPanel` + `CAMetalLayer` + `CVDisplayLink` 模块（`scrawl/src/native/pill/{mod.rs,model.rs,atlas.rs,pill.metal}`）。
- **实测的启动收益（`scrawl/perf/start-latency.md:26-35`）：** 把 `NSPanel`/`CAMetalLayer`/管线的创建推迟到药丸显示时，使 `HudPillHandle::spawn()` 的冷启动延迟从 **6.93 ms** 降到 **0.08 ms**（降低 **86×**），并且空闲时 display link 完全停止（`CVDisplayLinkStop`），**CPU/GPU 占用为 0%**。

### 4.3 移动端（`gpui_ios`）、Web（`gpui_web`）、热重载（`subsecond`）与编译时间

- **`gpui_ios`（`crates/gpui_ios/src/ios/{window.rs,text_input.rs}`，3,684 行）：** 使用 `objc2-ui-kit`（`UIWindow`、`UIViewController`、带 `CAMetalLayer` 的 `GPUIMetalView`、`CADisplayLink`、`UIPanGestureRecognizer`、用于返回滑动的 `UIScreenEdgePanGestureRecognizer`，以及实现 `UITextInput` 的 `GPUITextInputView`）。仍处于早期：`crates/gpui/src/interactive.rs:114-117` 中的 `TouchEvent` 明确注明 *"Dispatch contract (core implementation pending)"*。
- **`gpui_web`（`crates/gpui_web/src/{window.rs,text_system.rs}`，7,866 行）：** 在 WASM 中于全幅 `<canvas>` 上运行 GPUI，使用 `gpui_wgpu`（`WebGPU` 或 `WebGL2`）、`ResizeObserver`、`requestAnimationFrame`、`ImeMirror` 以及 `WebTextSystem`（`CosmicTextSystem` + 用于系统 CJK/emoji 字体的 `<canvas>` 2D 回退）。
- **热重载（`crates/gpui/src/hot_reload.rs:1-82`、`crates/gpui/src/view.rs:344-352`）：** 在 `--cfg gpui_hot_reload` 激活时编译。集成了 Dioxus 的 **`subsecond`** 二进制热补丁 crate（`dx serve --hot-patch`）。每次 `ViewElement` 渲染都会经过 `subsecond::HotFn::current(render_view_impl::<V>).call((view, window, cx))`（`crates/gpui/src/view.rs:351`），当 `subsecond` 应用一个跳转表补丁时，`hot_reload::register` 会把所有窗口里的所有视图标记为脏，并调用 `window.refresh()`。
- **编译时间与依赖体量：** `gpui` + 各平台 crate 合计 **174,157 行**，并引入沉重的传递依赖（`taffy`、`lyon`、`resvg`/`usvg`、`etagere`、`cosmic-text`/`swash`/`fontdb`、`font-kit`、`accesskit`、`wgpu`/`naga`、`objc2-*`/`windows`、`blade-macros`）。在 Apple Silicon M 系列 Max/Ultra 上，`gpui` 的全新构建约需 25–45 秒，没有 `subsecond` 或 `lld`/`wild` 的增量链接需要 2–6 秒。

---

## 5. Warp 的 UI 框架（`warpui_core` + `warpui`）

### 5.1 与 GPUI 的共同谱系及开源状态

在 Warp 2021 年 7 月的工程博文（["How Warp Works"](https://www.warp.dev/blog/how-warp-works)）中，Warp 解释说，他们与 **Nathan Sobo**（在他离开去联合创办 Zed 之前）合作，在 Metal 和 `SumTree` 之上构建了一个受 Flutter 启发的 Rust UI 框架。截至 2026 年，`warpdotdev/warp`（`f8a9c71`）已在 GitHub 上开源：终端应用采用 AGPL-3.0，而 **`crates/warpui_core`（91,602 行）和 `crates/warpui`（38,862 行）采用 MIT 许可**（`crates/warpui_core/Cargo.toml:7`、`crates/warpui/Cargo.toml:7`）。

把 `warpui_core` 与 `gpui` 并排研读可以看出，**`warpui` 是 GPUI v1 的演化兄弟**：
- 两者都有 `App` / `AppContext`、`EntityId`、`ViewHandle<V>` / `ModelHandle<M>`、`Action`、分层的 `Keymap` 上下文匹配、`Scene` 和 `sum_tree`。
- Zed 把 GPUI v1 重写成了 GPUI v2（用 Taffy flexbox 取代 Flutter 约束，并用三阶段、arena 分配的即时/保留式元素取代保留式的 `Box<dyn Element>` 树），而 Warp 则保留并演化了原有的 `Presenter` 架构。

### 5.2 `warpui` 与 GPUI v2 的区别

1. **每个 View 一份保留式 `Box<dyn Element>`（`Presenter`，`crates/warpui_core/src/presenter.rs:28-37, 318-381`）：**
   - `Presenter` 持有 `rendered_views: EntityIdMap<Box<dyn Element>>`。
   - 当某个视图失效时，`Presenter::invalidate` **只**对失效的 `view_id` 调用 `app.render_view(window_id, view_id)`，并替换它们在 `rendered_views` 中的 `Box<dyn Element>`（`presenter.rs:318-331`）。未变化的子视图通过 `ChildView<T>`（`presenter.rs:282-287`）嵌入，永远不会重新运行 `View::render`！
   - 布局是单趟的 Flutter 风格盒约束（`Element::layout(&mut self, constraint: SizeConstraint, ctx: &mut LayoutContext, app: &AppContext) -> Vector2F`，`crates/warpui_core/src/elements/gui/mod.rs:109-115`），之后是 `after_layout` 和 `paint`。
2. **基于线程本地存储的自动依赖追踪（`Tracked<T>`，`crates/warpui_core/src/core/autotracking/mod.rs:1-200`）：**
   - 不像 GPUI（忘记写 `cx.observe(&model, ...)` 或 `cx.notify()` 是 UI 过期 bug 的常见来源），`warpui_core` 提供了 `Tracked<T>`。
   - 在 `View::render` 期间，`autotracking::render_view` 会设置线程本地的 `CACHE.rendering_view = Some(View { window_id, view_id })`（`autotracking/mod.rs:174-192`）。
   - 通过 `Deref` 读取 `Tracked<T>` 会自动在一张双向 `HashMap` 中记录 `(View, TrackedId)`。通过 `DerefMut` 修改 `Tracked<T>` 会自动把所有依赖它的 `View` 推入 `CACHE.invalidations`，`App` 会把它和手动的 `ctx.notify()` 调用一起取走处理！
3. **3 种图元的渲染器（`Rect`、`Image`/`Icon`、`Glyph`）+ `rstar::RTree` 命中图（`crates/warpui_core/src/scene.rs:29-123`）：**
   - `warpui` **没有**矢量路径细分器（`lyon`），也**没有**单独的阴影或下划线管线。取而代之的是，`Rect`（`crates/warpui/src/platform/mac/rendering/metal/shaders/shaders.metal:9-43, 117-200`）在**单个 uber 片段着色器**（`rect_fragment_shader`）里计算投影（4 步高斯 `erf`）、每角圆角半径、每边实线/虚线边框和线性渐变！
   - 图标和 SVG 通过 `resvg` 一次性光栅化进 `TextureCache`，并通过 `image_fragment_shader` 绘制。
   - 字形（`glyph_fragment_shader`）支持水平 alpha 渐隐（`GlyphFade::Horizontal { start, end }`，`scene.rs:78-83`），使溢出的终端/标签页文本能在着色器里平滑淡出，无需额外的遮罩层。
   - `Scene` 中的每个 `Layer` 都会构建一棵由不透明命中矩形组成的 `rstar::RTree<Rectangle>`（`scene.rs:31`），这样 `EventContext::is_covered(point)` 和 `visible_rect(origin, size)` 就能在事件分发期间测试 z 层遮挡（`presenter.rs:246-258`）。
   - **弱点：** `warpui` 的字形图集（`crates/warpui/src/rendering/atlas/allocator.rs:13-55`）是一个朴素的货架 next-fit 分配器（`ATLAS_SIZE = 1024`），**完全没有淘汰机制**——`GlyphConfig` 变化时会清空所有纹理（`glyph_cache.rs:80-86`），否则就会无休止地分配新的 1024×1024 `MTLTexture`。
4. **GUI + Ratatui TUI 双运行时（`crates/warpui_core/src/presenter/tui.rs:1-150`）：**
   - 通过 `--features tui`（`ratatui = "0.30"`）启用。让完全相同的 `App`、`Model`、`EntityId`、`Action` 和 `Keymap` 核心既能渲染到 GPU 窗口（`Presenter` → `Scene`），也能渲染到终端屏幕（`TuiPresenter` → `TuiFrame` 单元格缓冲区）。
5. **平台划分：**
   - macOS 使用自定义的 AppKit + 原生 Metal（`crates/warpui/src/platform/mac/rendering/metal/renderer.rs:1-200`），Warp 的遥测报告**平均重绘耗时 1.9 ms（4K 下 >144 FPS）**。
   - Linux、Windows 和 WASM 使用 `winit` + `wgpu` + `cosmic-text`/`swash`（`crates/warpui/src/windowing/winit/` 和 `crates/warpui/src/rendering/wgpu/renderer.rs:1-145`）。

---

## 6. 该借鉴什么，该避免什么

### 借鉴（附确切的文件出处）

1. **Zed 的 `sum_tree` + `rope`（带 4 个 `u128` 位图的 `Chunk`）：**
   - *来源：* `zed:crates/sum_tree/src/sum_tree.rs:18-200` 和 `zed:crates/rope/src/{rope.rs,chunk.rs:9-102}`。
   - *原因：* 自成一体（`sum_tree` + `rope` 合计 7,765 行），不依赖 GPUI，$O(1)$ 克隆（`Arc`），跨字节/字符/UTF-16/`Point(row, col)` 的 $O(\log_{12} N)$ 多维查找，并在 128 字节叶子 chunk 内使用硬件加速的 `popcnt`/`tzcnt`。可以直接使用，或原样 vendored 进来，用于 Rune 的文本缓冲区和虚拟化列表的高度前缀和。
2. **用 `BoundsTree` 做空间 Z 序分配以实现实例化批处理：**
   - *来源：* `zed:crates/gpui/src/bounds_tree.rs:14-180` 和 `zed:crates/gpui/src/scene.rs:171-206`。
   - *原因：* 一棵约 200 行的 4 叉 R 树，给每个图元分配 `max_overlapping_order + 1`，而不是用一个全局计数器。这把画家算法式的树（例如 100 个列表行，每行画一个背景 quad + 图标 + 文本）变成 3 次实例化 GPU 绘制调用，而不是 300 次。
3. **Kit 的 GPUI fork（`kitlangton/gpui`）（`2582af8`）的渲染与 DisplayLink 修复：**
   - *来源：* `kitlangton/gpui` 提交 `2582af8`：
     - 在渐变**和**高斯投影中都使用三角分布蓝噪声抖色（`src/platform/mac/shaders.metal:326-331, 495-503`）。
     - 由感知亮度驱动的 5 级 CoreText 字形膨胀（`src/platform/mac/text_system.rs:274-305, 514-525`）。
     - 在 `CAMetalLayer` 上显式标记 `kCGColorSpaceSRGB`（或 `kCGColorSpaceExtendedSRGB` / `DisplayP3`）（`src/platform/mac/metal_renderer.rs:257-263`）。
     - `CVDisplayLinkCreateWithCGDisplay` → `CVDisplayLinkCreateWithActiveCGDisplays` 回退（`src/platform/mac/display_link.rs:25-60`），加上空闲时完全停止（`scrawl/src/native/pill/mod.rs:310-340`）。
4. **两代 `LineLayoutCache` + `shape_line_by_hash` + 打断连字的 ULP 技巧：**
   - *来源：* `zed:crates/gpui/src/text_system/line_layout.rs:458-560`、`zed:crates/gpui/src/text_system.rs:689-720`、`zed:crates/gpui_apple/src/text_system.rs:567-579`。
   - *原因：* 交换 `current_frame` 和 `previous_frame` 两张 `FxHashMap`，就能零开销地跨帧保留布局，并自动淘汰屏幕外的行，无需 LRU 记账；而 `px(font_size.next_up())` 则能干净地在语法/选区边界处打断 CoreText 连字。
5. **在 `prepaint`（布局已解析）和 `paint` 之间做命中测试：**
   - *来源：* `zed:crates/gpui/src/window.rs:3728-3765`。
   - *原因：* 在布局/hitbox 注册之后、`paint` 之前立即运行 `hit_test(mouse_position)`，意味着即使布局在光标下方发生偏移，悬停状态和光标也始终是 0 帧滞后的准确状态。
6. **Warp 的 `Tracked<T>` 自动依赖追踪与 `GlyphFade`：**
   - *来源：* `warp:crates/warpui_core/src/core/autotracking/mod.rs:1-200` 和 `warp:crates/warpui_core/src/scene.rs:78-89`。
   - *原因：* `render` 期间自动读取追踪，消除了忘记 `cx.notify()` / `cx.observe()` 的 bug；着色器层面的水平 `GlyphFade` 用平滑渐变裁掉溢出的文本，不增加任何绘制调用或遮罩纹理开销。
7. **在视图边界处挂接 Dioxus `subsecond` 跳转表热补丁：**
   - *来源：* `zed:crates/gpui/src/hot_reload.rs:1-82` 和 `zed:crates/gpui/src/view.rs:344-352`。
   - *原因：* 用 `subsecond::HotFn::current(...)` 包住视图渲染函数，即可在保留 `App`/实体实时状态的同时，实现亚秒级的 Rust UI 热重载。

### 避免（附具体理由）

1. **避免 GPUI 对每个 `Path` 批次做全视口 4x MSAA 中间 pass：**
   - *位置：* `zed:crates/gpui_apple/src/metal_renderer.rs:1100-1215`。
   - *原因：* 在每个交错的路径批次上清除并解析一张全窗口 4x MSAA 纹理，会破坏 tile 内存带宽。要么通过解析式 SDF / Vello / slug 风格的计算着色器渲染矢量形状，要么把 MSAA 解析裁剪到该批次 `Bounds` 的紧致并集。
2. **避免 GPUI 的 `EntityMap` 租借时移除模式，除非做细粒度的状态拆分：**
   - *位置：* `zed:crates/gpui/src/app/entity_map.rs:138-233`。
   - *原因：* 把整个视图/模型从 `SecondaryMap` 中租借出去，只要嵌套回调、观察者或操作系统代理同步触发，就必然会导致运行时 `double_lease_panic` 崩溃。细粒度的响应式 signal/atom 或拆分的状态单元可以避免整视图租借 panic。
3. **避免通过重建元素子树来做动画（`AnimationElement` / `SpringElement`）：**
   - *位置：* `zed:crates/gpui/src/elements/animation.rs:208-246` 和 `zed:crates/gpui/src/spring.rs:410-465`。
   - *原因：* 每个 120 Hz tick 都克隆元素子树、重新跑 Taffy 布局和整窗 CPU/GPU 绘制，既浪费 CPU，又阻止了合成器层面的变换/不透明度/滤镜动画。弹簧在重定向时也必须保留速度 $(\dot{x}_0 \ne 0)$。
4. **避免缺少离屏合成器图层 / 滤镜 pass：**
   - *位置：* `zed:crates/gpui/src/scene.rs:34-46`。
   - *原因：* 没有离屏图层目标（带分组不透明度、变换矩阵、裁剪遮罩、高斯模糊和混合模式的 `RenderLayer`），就无法构建 Scrawl 级别的玻璃形变、交叉溶解的视图过渡或发光 pass，除非退回到原生的 `CAMetalLayer` / `CALayer`。
5. **避免脆弱的基于向量切片索引的缓存（`reuse_prepaint` / `reuse_paint`）：**
   - *位置：* `zed:crates/gpui/src/window.rs:4003-4123` 和 `zed:crates/gpui/src/view.rs:540-642`。
   - *原因：* 通过在全局每帧向量中记录 `(start_idx..end_idx)` 切片来缓存视图，一旦延迟绘制或输入处理器移动了索引就会失效，而且仍然迫使 CPU 每帧复制图元并重建 `BoundsTree`。应该直接保留每个视图的显示列表（`RenderNode` / `Layer`）！
6. **避免在没有预热/异步暂存的情况下，于主线程同步光栅化字形/emoji：**
   - *位置：* `zed:crates/gpui_apple/src/text_system.rs:435-537`（`launcher/docs/perf-log.md:72-97`）。
   - *原因：* 冷启动的 CoreText/CGContext 对 50 多个 emoji 做光栅化，会让主线程停顿 **11–18 ms**，远远超出 120 Hz 的 8.33 ms 预算。

---

## 7. 对 Rune 的建议

### 明确结论：重新构建（模块化 crate 架构）——不要 fork GPUI 或 `warpui`

**Rune 不应该 fork GPUI（无论是 `gpui 0.2.2` 还是 Zed HEAD `5447804`），也不应该 fork `warpui`。** 相反，Rune 应该**构建一套全新的分层 UI 与渲染引擎**，同时直接 vendored/改造 Zed 独立的文本 crate（`sum_tree`、`rope`），并移植约 1,500 行经过验证的底层算法（`BoundsTree`、`etagere` 图集 + `LineLayoutCache`，以及 `kitlangton/gpui` `2582af8` 的着色器/文本改进）。

#### 为什么重新开始优于 fork GPUI

1. **迫使启动器和 Scrawl 离开 GPUI 的四堵架构墙，在 GPUI 核心中是承重结构：**
   - 在 GPUI 中，`Window`（`crates/gpui/src/window.rs`，9,979 行）+ `App`（`crates/gpui/src/app.rs`）+ `Scene`（`crates/gpui/src/scene.rs`）围绕一个**单趟、扁平向量、整窗清除**的帧循环紧密耦合。
   - 要加入**保留式合成器图层**（分组不透明度、2D/3D 图层变换、像 Scrawl 三 pass HUD 药丸那样的离屏模糊/发光渲染 pass，以及像启动器形变那样的视图交叉淡化过渡）、**损伤追踪的局部重绘**、**保留速度的可重定向弹簧**，以及**重入借用时不会 panic 的细粒度响应式状态**，就需要替换 `Scene`、`MetalRenderer::draw`、`ViewElementState`、`AnimationElement` 和 `EntityMap`——也就是重写 GPUI 的核心，同时还要和 174,157 行 Zed 专属的耦合代码搏斗。
2. **为 Rune 不需要的功能付出巨大的复杂度和编译时间税：**
   - 上游 GPUI 有 17.4 万行（并且为满足 Zed 特定的 IDE 需求而快速增长）。维护 GPUI 的 fork（`kitlangton/gpui` 已经证明了这一点）意味着要么冻结在旧快照（`0.2.2`，失去 `gpui_wgpu`、`gpui_ios`、`gpui_web`、`AccessKit`、`subsecond`），要么每月针对数千个 Zed 内部提交做 rebase。
3. **Zed 中杠杆最高的部分本来就小而且可分离：**
   - `sum_tree`（3,327 行）+ `rope`（4,438 行）**完全不**依赖 `gpui`。
   - `BoundsTree` 是 240 行；`MetalAtlas`（`etagere`）是 405 行；`shaders.metal`（含 `2582af8` 的修复）是 910 行；`LineLayoutCache` 约 300 行。你可以用 **不到 10,000 行**把 GPUI 最好的工程成果引入 Rune，而不必继承那 165,000 行的包袱。

### 被否决的备选方案及原因

1. **被否决的方案 1：fork `kitlangton/gpui`（`gpui 0.2.2` + `2582af8`）**
   - *否决原因：* `gpui 0.2.2` 是一个 9.7 万行的单体 crate，冻结在 Zed 的 `gpui_apple`/`gpui_wgpu`/`gpui_ios`/`gpui_web`/`AccessKit`/`subsecond` 工作之前。它仍然存在 11–18 ms 的 emoji 冷启动卡顿、78.8 MB 的空闲 RSS、`double_lease_panic` 重入问题、缺少离屏 pass，以及整窗重绘——这些正是迫使启动器和 Scrawl 去写原生 SwiftUI/Metal 逃生口的原因。
2. **被否决的方案 2：把上游 Zed 的 `gpui`（`5447804`）作为 Git 依赖或 rebase 的 fork 来跟踪**
   - *否决原因：* 上游 `gpui` 并不是作为稳定的独立产品发布的——它的 API 每周都在为 Zed 而变动，仍然缺少 Kit `2582af8` 的两项修复（阴影抖色和 `CVDisplayLink` 回退），并且它扁平的 `Scene` + `InstanceBuffer` 架构依然无法做离屏模糊/发光 pass、合成器驱动的形变，或局部损伤渲染。
3. **被否决的方案 3：fork Warp 的 `warpui_core` + `warpui`（`f8a9c71`，MIT）**
   - *否决原因：* 虽然是 MIT 许可，也有不错的想法（`Tracked<T>`、3 个着色器的简洁性、Ratatui TUI 后端），但 `warpui` 是 130,464 行 2021 年代的 GPUI-v1 架构：自定义的 Flutter 风格布局（没有 CSS Grid/Taffy），朴素且没有淘汰机制的货架 next-fit 字形图集，没有子像素抗锯齿或亮度字形膨胀，而且与 Warp 专有的遥测/资源紧密耦合。

---

## 8. Rune 设计的开放问题

1. **合成器图层混合方案 vs. 纯 GPU 场景：** Rune 的窗口合成器应该在窗口级的玻璃/形变 surface 上使用原生 `CALayer` / `CAMetalLayer` 子图层（就像启动器和 Scrawl 在 macOS 上通过 `NSGlassEffectView` + `WindowServer` `CASpringAnimation` 所证明的那样），同时在每个 surface 内部运行多 pass 的 GPU 场景图；还是应该在所有平台上自行实现多 pass 离屏图层合成器？
2. **矢量路径渲染策略：** 既然 GPUI 的 Lyon + 4x MSAA 全窗口中间 pass 是一个主要瓶颈，而 `warpui` 干脆跳过了任意路径，Rune 应该把 UI 图元限制在解析式 SDF + `resvg` 精灵缓存上，还是采用基于 tile 的 GPU 路径光栅化器？
3. **响应式状态模型：** Rune 应该采用 `warpui` 风格的自动读取追踪（`Tracked<T>` / 细粒度 signal），使视图永远不需要手动 `cx.notify()`，也不会在重入读取时遇到 `double_lease_panic`；还是保留显式的实体句柄，并配以拆分的读/写 arena？
4. **文本缓冲区的范围：** Rune 是否只需要 `sum_tree` + `rope` + 单缓冲区的撤销/锚点（约 1 万行），还是对于代码编辑器级别的视图，还需要 Zed 完整的 `multi_buffer` + 5 层 `DisplayMap`（`InlayMap` → `FoldMap` → `TabMap` → `WrapMap` → `BlockMap`）？
