# 12. Rune 的渲染调研与技巧（2D/UI GPU 渲染，2023-2026）

> 本文为 [12-research-rendering.md](12-research-rendering.md) 的中文翻译，内容以英文原文为准。

范围：解析式抗锯齿与覆盖率、稀疏条带（sparse strips）、Slug、Rive 羽化、模糊与背景（backdrop）、玻璃透镜、SDF 形状、GPU 驱动的 UI、Apple TBDR、损伤追踪、HDR、抖色（dithering）、色彩。写于 2026-10-21。来源是通过搜索摘要获取的，（凡引用之处）也有真实源码；标有 *（凭记忆）* 或 *（估算）* 的条目没有重新核实。这里没有构建或测量过任何东西。

## 摘要

- **PLAN §4.3 的原语清单大部分已经是对的。** 调研主要是确认它并打磨细节。没有任何发现说「要改架构」。
- **最大的新发现：**（1）`vello_cpu` 是一个快速、SIMD、多线程的 CPU 渲染器，所以它可以免费充当原则 7 所要求的*参考渲染器*。（2）Rive 的*矢量羽化*是对任意路径做的解析式高斯模糊，它的「模糊永远不超过 16 px，需要更大就放大」规则同样适用于 Rune 的 backdrop。（3）*在顶点着色器里*求值闭式弹簧，是只有「渲染线程拥有动画」的设计才能用的技巧。
- **背景模糊：** Jimenez 的 13 tap 下采样 / 9 tap tent 上采样金字塔依然是正确的工具（2014 年的方案，至今仍然适用）。新的问题在时间维度：动画中的模糊半径必须连续，所以要在金字塔层级之间混合。
- **应用内玻璃：** 开源的「liquid glass」着色器（WebGL、Metal gist、一个 GPUI 分支）用的是同一套配方：SDF 高度场、法线、折射偏移、色散、菲涅耳/高光、一份模糊后的副本。*在已有 backdrop 副本的前提下*它很便宜。副本才是昂贵的部分，所以要用 scissor 把它裁到玻璃边界。
- **Slug：** 专利已于 2026-03-17 捐献给公有领域；MIT 许可的参考着色器现在包含动态膨胀（dilation），并去掉了分带（band-split）和超采样的复杂性。适合做缩放动画的文本和图标。
- **跳过或推迟：** GPU 驱动的间接渲染（UI 场景太小）、局部呈现（影响功耗，不影响手感；Metal 不提供 buffer age）、HDR UI、用 Apple tile shader 做模糊（tile 看不到邻居）。
- 精确计数的性能门禁（原则 7）适用于下面的每一项技术：它们都是可计数的（tap 数、pass 数、实例数、字节数）。

## 按优先级排序的点子

### 1. 用 `vello_cpu` 作为 CPU 参考渲染器（用 `vello_gpu` 作为复杂矢量通道）— **立即采用 / spike**

- 来源：[Stampfl thesis, ETH, Oct 2025](https://ethz.ch/content/dam/ethz/special-interest/infk/inst-pls/plf-dam/documents/StudentProjects/MasterTheses/2025-Laurenz-Thesis.pdf)；[Vello ARCHITECTURE.md](https://cdn.jsdelivr.net/gh/linebender/vello@main/ARCHITECTURE.md)；[Linebender Jul 2025](https://linebender.org/blog/tmil-19/)、[Oct 2025](https://linebender.org/blog/tmil-22/)；[sparse-strips v0.0.8](https://github.com/linebender/vello/releases/tag/sparse-strips-v0.0.8)；[benchmarks](https://laurenzv.github.io/vello_chart/)。
- 它是什么：路径被展平、分箱到 tile，并变成游程编码的「稀疏条带」（只在边缘保留覆盖率，实心区段紧凑存储）。一条 CPU 管线（`vello_common`）同时供给 `vello_cpu`（通过 `fearless_simd` 使用 NEON/SSE4.2/WASM 的 SIMD，可选多线程）和 `vello_gpu`（普通的顶点/片段着色器，wgpu 和 WebGL2，不用 compute）。基于 compute 的 Vello 被移到了 `research/`，与 PLAN 一致。实测（M1 Pro，Blend2D 测试框架，初步结果）：vello_cpu 在许多测试里仅次于 Blend2D，经常胜过 Skia 和 Cairo，几何越大优势越明显。它已经支持模糊圆角矩形的 paint、不透明度图层、非隔离混合，以及包括模糊在内的早期图像滤镜。
- Rune 的用法：（a）原则 7 / §6b「每个平台上像素一致」所说的**参考路径**：把同一份场景描述经 vello_cpu 渲染，再与 GPU 通道做 diff（每个原语单独设容差）。（b）为没有 GPU 的机器（CI、Linux 机器）上的智能体提供确定性的无头通道。（c）把 `vello_gpu` 作为图标/插画用的 `SparseStrips` 原语。API 明确不稳定；锁定一个版本并加一层封装。
- 成本/风险：alpha 质量、API 变动频繁、MSRV 上调。CPU 的抗锯齿与 GPU 的解析式抗锯齿略有差异，所以 diff 容差必须按原语校准，不能是零。结论：现在采用 vello_cpu 作为判定基准（oracle）；对 vello_gpu 做 spike。

### 2. 在顶点着色器里求值解析式弹簧 — **spike** *（我自己的点子；没有出处）*

- Rune 已经在用闭式弹簧（position、velocity、target、t0、omega、zeta）。把这几个浮点数作为实例数据上传，并用每帧的 `time` uniform 在顶点着色器里求值 `x(t)`。只要有东西在动画，应用线程什么都不用做，渲染线程只重写那个 uniform。实例缓冲区变成保留式的，只在重定向目标或树变化时才重写，而不是每帧重建。
- 收益：每个动画节点每帧的 CPU 开销为零（500 行滑动的列表和 1 行的开销一样）；采样时间是显示链接（display link）的目标时间戳，所以晚到的帧仍然落在正确的姿态上；同一个函数的 GPU 与 CPU 两份实现，构成完美的差分测试（在两边渲染同一个 `t`）。
- 注意事项：命中测试、裁剪表、文本位置和布局子节点也需要 CPU 上的值（同一个函数，只在被查询时才惰性运行，例如输入时）。Float32 与 f64 的漂移：相对于 t0 定义弹簧，使 `t - t0` 很小。喂给其他计算的属性（阴影偏移取决于位置）需要着色器对每个实例求值多个弹簧；在实例结构体的布局里为每个实例预留固定数量的轨道（例如 4 个）。
- 结论：spike，在 1k 个动画节点下测量 encode 的 CPU 时间，对比每帧重建实例的基线。

### 3. 金字塔式 backdrop 模糊（Jimenez 双滤波），半径连续 — **立即采用**

- 来源：[Jimenez, SIGGRAPH 2014](https://www.iryoku.com/next-generation-post-processing-in-call-of-duty-advanced-warfare/)；[three.js port with numbers](https://tobis.vision/notes/three-js-bloom-jimenez-dual-filter)（声称比原装 bloom 快 9 倍；半径 22 的高斯在单层上是 86 个 tap，而金字塔上是 9 个）；[WGSL downsample with Karis average](https://docs.rs/crate/myth_render/latest/source/src/pipeline/shaders/entry/post_process/bloom/downsample.wgsl)。Dual Kawase（ARM，SIGGRAPH 2015）是更便宜的 5 tap 近亲，*（凭记忆）*。
- 机制：13 tap 下采样（权重 0.125/0.0625/0.03125，和为 1），3x3 tent 上采样并加到更精细的层级，Karis 亮度加权只用于第一层，以抑制闪点。大范围的模糊来自金字塔的深度，而不是核的宽度。
- 用在 Rune 的 `Backdrop` 原语上：（a）把所有操作都 scissor 到玻璃边界的并集加上模糊边距；（b）根据请求的 sigma 选择金字塔深度；（c）**小数半径**：按小数部分对相邻的两个金字塔层级做交叉淡化，使动画中的半径永远不会跳变（这是 Kit 动效规则的真正风险：半径弹簧不能在整数层级之间突然跳变）；（d）把金字塔存成 rgba16f 或 rg11b10，以避免色带，并在最终合成时抖色（见点子 9）；（e）底层场景不变时缓存模糊后的金字塔（静态内容之上的玻璃只花一次合成）。
- Rive 的规则是个有用的孪生：[`draw.cpp`](https://github.com/rive-app/rive-runtime/blob/f4e896a4/renderer/src/draw.cpp) 在渲染比例下永远不渲染宽于 16 px 的模糊；它渲染得更小再放大。金字塔是同样的思路。
- 成本/风险：低。下采样再上采样可能把玻璃边缘漏进模糊；预乘 alpha，并在合成时使用玻璃蒙版（three.js 的 liquid-glass 仓库正是出于这个原因在第一遍就做预乘）。
- 峰值 alpha 提升（Scrawl）与此正交，可以在模糊之后叠加。

### 4. Liquid glass 风格的透镜，作为应用内材质 — **spike**

- 来源（都是类 MIT 许可、体量小）：[liquid-glass-js `webgl.ts`](https://github.com/Amir-Abushanab/liquid-glass-js/blob/main/packages/core/src/webgl.ts)（SDF 蒙版、烘焙的位移贴图 RG、高光 B、色散、自适应高光：深色上叠加、亮色上相乘，外加向中灰靠拢的 vibrancy 以保证可读性）；[liquid-glass-studio](https://github.com/iyinchao/liquid-glass-studio/)（折射、色散、菲涅耳、超椭圆形状、**平滑并集的 blob 合并**、弹簧驱动的形状动画、WebGL2 和 WebGPU）；[Metal gist](https://gist.github.com/destefanis/b69545e63b38eb91a13c7c5d330d1345)；[GPUI fork PR adding BlurRect and LensRect primitives](https://github.com/df49b9cd/zed/pull/1)（Apr 2026，显示 GPUI 里有同样形态的原语）。
- Rune 会怎么做：在 `UberQuad` 上加一个 `Lens` 材质：计算 SDF，由距离导出高度剖面（smoothstep 或 erf 的边缘衰减），法线 = 高度的梯度，折射后的采样偏移 = 法线 * 强度，在三个偏移处采样 backdrop 以实现色散，与模糊后的金字塔混合得到磨砂效果，再加上菲涅耳和高光边缘。对于圆角矩形和超椭圆，高度及其梯度对每个像素都有闭式解，所以那些仓库里烘焙的位移贴图是不必要的，形状可以每帧都做动画（无需重新生成贴图）。
- 真正的成本是 backdrop 的拷贝（渲染 pass 中断，见点子 7）。只对玻璃边界加上位移边距做 scissor 拷贝；有多块玻璃形状时，把它们的并集矩形一次拷贝完。
- 「自适应高光 + vibrancy」这个技巧对 §6b 的「真实对比度」很重要：它是可读性的控制手段，对比度检查器可以验证它。
- 这是 PLAN §4.4 所述限制（「Rune 画不出 Liquid Glass」）在应用内的回答：系统自己的着色器够不着，但一个像样的透镜够得着，而且它在 Web/Windows/Linux 上也能工作，这是原生 underlay 永远做不到的。
- 风险：它不会与 Apple 的完全一致；这是 Kit 的设计决策。结论：用一个主打元素做 spike，与 `NSGlassEffectView` 并排对比。

### 5. 用 Slug 处理缩放动画的文本和图标 — **spike**（已在计划中；有新事实）

- 来源：[A Decade of Slug](https://terathon.com/blog/decade-slug.html)（专利 #10,373,352 于 2026-03-17 捐献给公有领域）、[reference shaders, MIT/Apache](https://github.com/EricLengyel/Slug)、JCGT 2017 论文、[dilation write-up](https://terathon.com/blog/glyph-dilation.html)。
- 新事实：2026 年的像素着色器是「a significant upgrade」；顶点着色器有**动态膨胀**（在视口空间里把包围多边形按每个顶点向外扩张半个像素，使用 MVP 和视口，所以没有浪费的 padding，在透视或缩放下也不会缺边缘像素）；自适应超采样和分带优化被移除（更简单）。曲线和分带数据存放在纹理里（固定 4096 宽）；每个像素在两个方向上求解二次方程的根。
- Rune 的用法：处在缩放弹簧下的文本或图标（标题从 0.9 增长到 1.0）会在每个尺寸上重新光栅化字形图集条目，造成跳变；Slug 没有图集。搭配基于覆盖率的字重提升（它们的 `SLUG_WEIGHT` sqrt），避免深色底上的浅色文字变细。正文在 1x 下仍用图集（每像素更便宜）。
- 成本/风险：片段开销比图集采样高；只支持二次曲线轮廓（TrueType 原生，CFF 的三次曲线需要转换）；没有 hinting。用每个场景的 Slug 像素计数器来把关。结论：等字形图集能用之后再做 spike。

### 6. Rive 式的解析式羽化，用于柔和形状 — **以后 / 现在先偷一个技巧**

- 来源：[Rive blog (Apr 2025)](https://rive.app/blog/how-rive-reinvented-feathering-for-the-vectorian-era)、[intro (Feb 2025)](https://rive.app/blog/introducing-vector-feathering)、[renderer source: `draw.cpp`, `tessellate.glsl`](https://github.com/rive-app/rive-runtime/blob/5360c834/renderer/src/shaders/tessellate.glsl)、[Khronos slides](https://www.khronos.org/assets/uploads/developers/presentations/Rive.pdf)。
- 它做了什么：把一像素宽的抗锯齿斜坡拓宽成所选宽度的高斯 CDF 斜坡（`erf`），由同样的覆盖率三角形以过程化方式计算。一张一维查找纹理保存 CDF 及其反函数。在拐角处，积分对每个片段用约四个采样完成；在曲面细分器里，曲率通过压平曲线控制点来减弱羽化（`dimming = 1 - curvature/pi`）。没有离屏模糊 pass，与分辨率无关，在弱 GPU 上也便宜。大半径会回退到图集路径：先渲染得小，再放大。
- Rune 的用法：任意路径（图标、blob）的自由形态柔和辉光与内/外阴影，无需离屏 pass。对圆角矩形，Levien 的闭式解（点子 8）更简单且精确；羽化只对非矩形路径才有意义。它需要自己的曲面细分器，使用带符号绕数的三角形（Rive 的覆盖率方案），而 Rune 没有；在那之前，务实的路线是 `vello_cpu` 的模糊滤镜或离屏模糊。
- 现在就偷：（1）CDF 一维纹理技巧，适用于任何斜坡（它替代着色器里的 `erf` 近似）；（2）「设计工具的模糊 = 2 个 sigma 宽」的约定（羽化半径 = 数量 * 标准差个数 / 2），这样能与 Figma 一类的数字对上。
- 结论：以后，前提是 Rune 有了自己的路径曲面细分器。

### 7. Apple TBDR 的纪律（framebuffer fetch、memoryless、load/store）— **以后，只针对 Metal 后端**

- 来源：[WWDC20 Harness Apple GPUs](https://developer.apple.com/videos/play/wwdc2020/10602/)、[WWDC21 image processing on Apple silicon](https://developer.apple.com/videos/play/wwdc2021/10153/)、[Metal 2 on A11: imageblocks](https://developer.apple.com/videos/play/tech-talks/603/) 和[tile shading](https://developer.apple.com/videos/play/tech-talks/604/)、[Tailor your apps for TBDR](https://developer.apple.com/documentation/metal/tailor-your-apps-for-apple-gpus-and-tile-based-deferred-rendering)。
- 关键事实：alpha 混合在 tile 内存里执行，目标在每个 pass 里只写一次；可编程混合让片段可以读取 tile 当前的颜色（合并多 pass 效果，无需中间存储）；memoryless 纹理只存在于 tile 内存里（load 必须是 `DontCare`/`Clear`，store 必须是 `DontCare`，不能采样，不能 blit 或 compute）；`LoadActionDontCare`/`Clear` 避免读取将被覆盖的内容。
- Rune 的用法：（a）通过 framebuffer fetch，在一个 pass 里完成**分组不透明度**和非平凡的混合模式（multiply、screen、plus-lighter），避免离屏图层（与 PLAN §4.2 一致）。（b）凡是整帧都会被重画的地方，一律用 `DontCare` 的 load。（c）UI 不需要 MSAA（解析式抗锯齿），所以 memoryless MSAA 不是一个可用的杠杆。
- 局限：backdrop *采样*（模糊、透镜）要读取相邻像素，tile 内存提供不了；tile shader 只能看到自己的 tile。所以玻璃仍然需要一次 pass 中断（store，再 load）以及点子 4 里的那份拷贝。Raster order group（Rive 在 D3D11/Metal 上也用）会让重叠的片段串行化；Rive 用它来做精确的路径混合，而 Rune 的 uber-quad 通道不需要这个。
- wgpu：**我没能确认** wgpu 支持任何 framebuffer-fetch 或 pixel-local-storage *（按不支持处理）*；这是计划里保留原生 Metal HAL 作为后续优化的一个具体理由。结论：以后，仅当实测的离屏图层成本有此需要时才做。

### 8. 闭式的模糊圆角矩形、内阴影与 squircle — **立即采用**

- 来源：[Levien, blurred rounded rects](https://raphlinus.github.io/graphics/2020/04/21/blurred-rounded-rects.html)（圆角矩形距离场、有效半径 `sqrt(rc^2 + 1.25 rb^2)`、一维 erf 截面、使用倒数平方根的 `erf7`）；[Evan Wallace, fast rounded-rect shadows](https://madebyevan.com/shaders/fast-rounded-rectangle-shadows/)（两个 erf 方框的乘积；CC0 代码）；[Vello's implementation, #665](https://github.com/linebender/vello/pull/665)以及仍在进行的内阴影工作（[#1374](https://github.com/linebender/vello/issues/1374)、[#1718](https://github.com/linebender/vello/pull/1718)）和 [#1724](https://github.com/linebender/vello/pull/1724)（减少 `powf` 调用）。
- Rune 的用法：`UberQuad` 已经计划做解析式高斯阴影（PLAN §4.3）。以 Levien 的公式为基础，针对每个半径和 sigma，与数值积分的结果（CPU 参考）做差分测试，并按 Vello 的设计把内阴影做成 `1 - blurred`。同一个场还给出「没有硬裁剪边缘」规则所需的逐边柔和渐变边缘，因为模糊的圆角矩形恰好就是一个柔和的蒙版。
- **Squircle（连续圆角）：** iOS 风格的圆角不是圆；Figma 的「corner smoothing」参数是常见的参照，超椭圆是便宜的替身 *（凭记忆）*。隐式形状没有精确的距离，所以用 `f / |grad f|` 作为抗锯齿距离（在边缘附近有效，离得远就不对；没关系，因为只有边缘带会被着色）。针对高分辨率 CPU 光栅化器测试抗锯齿斜坡的误差。
- **用于形状变形的平滑并集：** 对少数几个 SDF 做多项式 `smin`（Quilez），可以得到 liquid-glass-studio 里看到的 metaball 式融合；对两个 SDF 做 lerp 是廉价的形状变形。为每个 `Blob` 原语固定操作数的最大个数（4），让着色器保持无分支。这就是 Rune 在非 Apple 平台上不借助 SwiftUI 也能做出启动器玻璃变形的方式。
- 成本/风险：低；主要风险是在非均匀缩放和旋转下的抗锯齿宽度：要从 Jacobian（`fwidth` 或显式的逆变换）推导像素覆盖范围，而不是用标量缩放。增加一个旋转/斜切的场景。

### 9. 抖色与感知色彩 — **立即采用**

- 来源：Jimenez 的交错梯度噪声（与点子 3 是同一场 CoD 演讲；逐像素哈希便宜，时间上表现好）；Christoph Peters 的免费蓝噪声纹理 *（凭记忆，没有抓取链接）*；Ottosson 关于 Oklab 与色域裁剪的文章 *（凭记忆）*；PLAN §4.3 已经引用了 Kit 的 GPUI 分支（`kitlangton/gpui`）的抖色修复。
- Rune 的用法：如计划所说，渐变在 Oklab（色相渐变用 OKLCH）里插值，并在 Display P3 的线性光下混合；然后在最终写入时抖色一次，用三角形 PDF 噪声，幅度约 +/-1 LSB，使用平铺的蓝噪声纹理或 IGN。渐变、阴影、backdrop 输出和视频共用同一个函数。
- 值得编码成测试的两个陷阱：（1）**噪声游动**：固定在屏幕空间的图案叠在滚动内容上，会相对内容闪烁；滚动图层要用内容局部坐标（静态 UI 则可以接受）。永远不要每帧让噪声动起来（会破坏「静止时零开销」和快照确定性）；种子必须是像素坐标的纯函数。（2）**模糊 backdrop 中的色带**：对 8 位内容做模糊，再经金字塔上采样会出现色带；在最后一次上采样之后抖色，并让中间结果保持 16 位。
- 这样确定性的 golden 图像仍能保持稳定，因为抖色是确定性的，并且在 CPU 与 GPU 通道上相同。

### 10. 损伤追踪 / 局部重绘 — **目前跳过；设计好钩子**

- 来源：[Flutter Impeller partial repaint, issue #124526](https://github.com/flutter/flutter/issues/124526) 和[PR #40959](https://github.com/flutter/engine/pull/40959)；[Flutter damage-rect discussion](https://github.com/flutter/flutter/issues/33939)（Metal 没有 buffer-age API；通过纹理标识来跟踪你拿到的是 2-3 个 drawable 中的哪一个）；[Slint's Metal surface keeping per-drawable ages](https://github.com/slint-ui/slint/blob/507b650e/internal/renderers/skia/metal_surface.rs)；[EGL_KHR_partial_update](https://registry.khronos.org/EGL/extensions/KHR/EGL_KHR_partial_update.txt)。
- 发现：Metal 的 drawable 不会被保留，所以局部重绘意味着自己保留一张完整帧纹理，并把受损区域 blit 进 drawable（Impeller 在 iPhone 13 上测得 blit 约 0.5 us，只在损伤超过 70 % 时绕过局部重绘；我会把这个数字当作 encode 时间而不是 GPU 时间）*（估算）*；drawable 的 age 可能漂移，所以要按每个 drawable 单独跟踪。
- 对 Rune：收益是电池和发热，不是手感；有动画的帧通常会损伤窗口的大部分或一大块玻璃区域，而静止时 Rune 什么都不提交。结论：跳过。在场景里保留每帧的损伤矩形（便宜：变化实例边界的并集），这样计数器就能显示一帧*本可以*跳过多少；如果性能剖析中出现 Scrawl 或启动器空闲动画的功耗问题，再回头看。

### 11. GPU 驱动的 UI（间接绘制、bindless、compute 剔除）— **跳过**

- 一个 UI 帧是一个 pass，里面有一两个实例化绘制，几千个实例（PLAN §4.3）。CPU 的 encode 成本已经很小；间接命令缓冲区或 compute 剔除要在有几万个不同绘制时才划算 *（通用知识）*。值得拿来用的是那些便宜的部分：bindless 风格的纹理数组或单张图集以避免重新绑定，以及只在变化时写一次的实例缓冲区（点子 2）。Compute 剔除只对超大的滚动列表有用，而那里在有序 arena 上做 CPU 范围查询更简单，也能精确测试。

### 12. HDR / EDR UI — **以后**

- *（凭记忆，未重新抓取。）* 在 Apple 上，`CAMetalLayer.wantsExtendedDynamicRangeContent` 加上 `rgba16Float` 的扩展线性 Display P3 图层，可以获得高于 1.0 的余量，并且这个余量是按屏幕查询的，随亮度变化。对 Rune 来说，这意味着 HDR 视频/照片和镜面高光可以超过 SDF 的白色。代价是帧的带宽翻倍。保持管线与格式无关且是线性的（已在计划中），这样 EDR 就是一个开关，而不是重写；外框（chrome）保持 SDR。结论：以后。

## 值得借鉴

- 用 `vello_cpu` 作为参考和无头渲染器；用 Vello 的模糊圆角矩形代码作为解析式阴影的 CPU 判定基准。
- Levien 的 `erf7` + 有效半径公式；Evan Wallace 的 erf 方框乘积（CC0）。
- Jimenez 的 13 tap/tent 金字塔，加 Karis 第一层；小数层级交叉淡化（对 Rune 是新东西）。
- Rive：16 px 的模糊上限再放大；CDF 查找纹理；「2 sigma = 设计稿模糊量」的约定。
- Liquid-glass 配方：SDF 高度、基于法线的折射、逐通道色散、自适应高光、向中灰靠拢的 vibrancy、用于合并形状的多项式平滑并集。
- Slug 的动态膨胀和 MIT 参考着色器；用 sqrt 覆盖率调整视觉字重。
- 如果将来加局部重绘，用 Slint/Impeller 的按 drawable 跟踪 age 的做法。
- TBDR 的 load/store 纪律，以及 framebuffer fetch 的分组不透明度（Metal 后端）。

## 应当避免

- 为玻璃预先烘焙位移贴图：闭式 SDF 是精确的，而且可以做动画。
- 对 backdrop 使用大核的高斯卷积，或全分辨率的可分离 pass。
- 对 UI 原语使用 MSAA（解析式抗锯齿更便宜，也是确定性的）。
- 每帧变化的动画抖色噪声（破坏确定性和静止时零开销）。
- 把基于 compute shader 的 Vello 作为依赖（已移到 `research/`；需要 compute，内存占用大）。
- 为 UI 级别的绘制数量上间接/bindless 引擎。
- 假定 wgpu 暴露了 framebuffer fetch。
- 把 Apple 的 tile shader 当作模糊工具（tile 无法读取邻居）。

## 对 Rune 的建议

1. 现在采用：闭式的模糊圆角矩形和内阴影（点子 8）、带小数半径的金字塔 backdrop（3）、Oklab + 确定性抖色（9）、把 `vello_cpu` 作为参考渲染器（1）。
2. 接着做 spike，每项都带精确计数器和差分测试：顶点着色器里的弹簧（2）、玻璃透镜（4）、用于动画文本的 Slug（5）、`vello_gpu` 通道（1）。
3. 以后：羽化（需要曲面细分器）、framebuffer-fetch 的分组不透明度（需要原生 Metal）、HDR。
4. 跳过：GPU 驱动的绘制、局部呈现、MSAA。

被否决的方案：基于 compute 的 Vello（兼容性、内存）；SDF/MSDF 文本（拐角圆化、图集跳变，专利失效后 Slug 取代了它）；全分辨率可分离高斯（成本、色带）；为所有玻璃都包一层 SwiftUI/CA（够不到 Web、Windows、Linux）。

## 开放问题

- 当玻璃同时在移动时，小数金字塔交叉淡化在薄模糊与厚模糊的过渡处看起来如何？需要在确定性测试框架里加一个场景，再配合动效 linter。
- 顶点着色器弹簧路径能否在重定向目标的连发（拖动）中保持住而不需要每帧重写实例？在 1k 个动画节点下测量 encode 时间。
- Metal 上的 wgpu 能否跳过 drawable 的初始清除，改用以 `IOSurface` 为后备的纹理，经由 CALayer contents 呈现（保留式，对损伤友好）？未验证。
- Apple 真正的玻璃很可能是另一种材质模型（不是简单的透镜）；对非 Apple 平台，在 Apple 上保留原生 underlay 的前提下，「足够接近」对 Kit 来说可以接受吗？
- Slug 只支持二次曲线的限制：Rune 的字体（SF、CFF 字体）是否需要离线的三次转二次步骤？在 iPhone 级别的 GPU 上，120 Hz 时的片段开销是多少？
- 滚动内容上的抖色噪声游动：局部坐标抖色与屏幕空间抖色；需要一次视觉测试。
