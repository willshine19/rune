# 24. 参考渲染器与差分测试

> 本文为 [24-reference-renderer.md](24-reference-renderer.md) 的中文翻译，内容以英文原文为准。

读者：接下来要改动 Rune 渲染器的智能体。修改容差或着色器公式之前，请先运行下面的命令。

`crates/rune-ref` 在 CPU 上对 Rune 当前的 instance 流求值，并以此检查生产环境的 wgpu 渲染器。第一批语料发现了一个字形采样的 bug：插值得到的屏幕坐标选中了相邻的图集列。修复前，它的单图元回归用例相差最多 83 个通道级。修复后，实测的单图元误差最多为 1 级；合成场景在 Metal、AMD DX12 和 WARP 上达到 2，在 NVIDIA 的 DX12 上达到 3。门限允许每通道 2（NVIDIA 在 DX12 下的多次绘制合成为 3），并且**零离群像素**。

## 判定基准对 Rune 实际发布的公式求值

标量求值器实现了这项工作开始时存在的五种 instance 类型：

| Kind | 参考行为 |
|---|---|
| 0 | 逐角圆角矩形 SDF、被限幅的胶囊半径、柔和度，以及铺在填充之上的内嵌边框（统一或逐边），边框按其 alpha 遮住填充，然后再乘不透明度（`params[3]`） |
| 1 | Evan Wallace 的阴影公式、着色器的 erf 近似和四个 y 采样 |
| 2 | R8 字形纹素加载、缩放后的双线性足迹、覆盖率指数；`params[0]` 让 quad 绕其中心旋转，并在字形自己的坐标系中做双线性采样 |
| 3 | 带扩散、偏移以及 sigma .3 处锐利/模糊分支的内阴影；方角采用精确的像素面积 |
| 4 | 带圆角矩形覆盖率的垂直预乘线性渐变 |

每种类型都使用着色器中四条独立的柔和裁剪斜坡。扩展后的 quad 边界也包含在内，因为 GPU 无法在其三角形之外着色。轮廓和胶囊已经被降级为圆角矩形 instance。位置以设备像素为单位。对这五种类型，平移、正的字形缩放和字形旋转是当前 instance ABI 所支持的变换。生成器让字形旋转保持为零：在任意角度下，旋转后的边缘可能落在离像素中心不到光栅化器亚像素精度的位置。`rotated_glyphs` 覆盖四分之一圈的旋转，其边缘始终离像素中心半个像素。任意仿射变换、路径渲染、分组不透明度和背景模糊不在这个判定基准（oracle）的覆盖范围内。

在发布前的 rebase 期间，main 加入了矢量线段/三角形类型 5 和 6（`d666064`）。这些新类型会被本判定基准的校验器拒绝，目前也不会被生成；扩展独立的公式和语料是后续工作。

`vello_cpu` 曾被考虑过，PLAN §6c 要求如此。它基于路径面积的覆盖率会引入第二套抗锯齿定义，而它的圆角盒模糊也不一定与 Rune 的四采样近似一致。直接求值器对我们的 WGSL 来说是更贴近的判定基准。Vello 仍然是未来路径渲染器的好候选。CPU 实现是独立的代码，不是从着色器生成的。这能抓出实现漂移；但它无法证明共享的数学模型在视觉上是正确的，也无法证明四采样的阴影近似了真正的高斯。

CPU 通路使用严格的标量 Rust f32 运算、固定的循环顺序、不使用 `mul_add`，并固定 `libm = 0.2.16` 且启用 `force-soft-floats` 来做 sqrt/exp/pow/round/floor。即使工作区中的其他依赖启用了它默认的 `arch` feature，该 feature 也会关闭 libm 的架构捷径。门禁脚本还会传入 `-C llvm-args=-fp-contract=off`；不要启用 fast-math。每次混合都会解码上一个 sRGB RGBA8 像素，应用预乘 source-over，再量化回 sRGB RGBA8。Alpha 保持线性。清除值也会被量化。`goldens.json` 中的十六个 BLAKE3 哈希固定了规范语料。跨架构的字节一致仍然需要 Linux 上的运行；这是设计目标，不是实测证据。这十六个哈希在 arm64 的 debug 和优化 release 构建中一致；release 检查显式关闭了 FMA 收缩。以 CPU 为目标的 Clippy 在拒绝警告的情况下通过。CLI 回归重放报告节点 4（`generated/3`）位于 13,34，GPU 最大差值为 1，没有离群点。

仅 CPU 的构建不依赖 Rune/wgpu/窗口/字体。`--features gpu` 会加入一个逐字段的适配器，对接 **Rune 真实的 Renderer**，包括它的着色器、混合状态、图集上传和 sRGB Offscreen 读回。`Primitive::from_instance` 接受真实发出的 instance，并附带 node/source 旁路信息。JSON 场景中冻结的图集字节让重放不受后续字体/整形器变化的影响。

## 一个生成器驱动所有检查

`generate::scene` 解码一个由有界 32 字节记录组成的向量。每条记录控制类型、几何、逐角半径、颜色/alpha、边框、柔和度/sigma、裁剪/渐隐、内阴影偏移和字形缩放。文本用例加入真实的 Parley/内嵌 Inter 的 run 并冻结它们的图集；这些用例检查的是采样，不是整形是否正确。合成的图集纹素带有保护空间，这样测试就不依赖于未定义的越界 GPU 纹理加载。`generate::seeded` 提供稳定的 SplitMix64 语料。

整体结构沿用了 Vello 的 `cpu_gpu_differential` 目标 [1]：结构化的有界输入、两个持久的渲染器实现、逐通道比较，以及保存下来的重放用例。Rune 使用 proptest 而不是 cargo-fuzz。Proptest 会收缩向量及其字段、持久化失败的种子，并把最终最小化的 GPU 失败写入 `crates/rune-ref/failures/minimized.json`。`RUNE_REF_FAILURES` 可以覆盖该输出目录，以便工作节点收集产物。把已经弄清的用例移到 `regressions/`；测试会重放那里的每个 JSON。

CPU 的蜕变测试要求以下情形的字节完全一致：整数平移、不透明度为零的恒等、整个视口的裁剪恒等，以及不相交裁剪分组的重排。GPU 运行同样的四个关系。平移/整个裁剪允许 2 级；透明叠加和不相交顺序要求完全相等。比较从不使用可能掩盖错误边缘的图像平均值。

### Apple M4 Pro / Metal 上的实测预算

Rust 1.99.0，运行在 Apple M4 Pro 构建节点上；没有窗口也没有屏幕捕获。一次成功的语料运行包含 128 个生成场景 × 8 个隔离图元、128 个合成场景，以及 16 个固定字体的文本场景。

| 图元 | 实测最大通道差值 | 门限 |
|---|---:|---:|
| 圆角矩形 / 边框 / 胶囊 | 1 | 2 |
| 外阴影 | 1 | 2 |
| 字形，包括缩放后的合成图集 | 1 | 2 |
| 内阴影 | 1 | 2 |
| 垂直渐变 | 1 | 2 |
| 八图元合成 | 2 | 2 |

不允许任何离群点。一个 LSB 覆盖 RGBA8 编码边界处的舍入；第二个覆盖累积的混合/编码舍入。这是基于有界语料的经验预算，不是定理，也不是跨厂商的认证。WGSL 允许 FMA 融合与重新结合 [2]，sRGB 转换精度还会增加另一个依赖后端的舍入步骤。千万不要为了掩盖较大的几何/纹素不匹配而放宽上限。

### Windows / D3D12 上的实测预算

| 适配器（DX12） | 单图元 | 多次绘制合成 | 门限（单图元 / 合成） |
|---|---:|---:|---:|
| AMD Radeon Graphics | 1 | 2 | 2 / 2 |
| Microsoft Basic Render Driver (WARP) | 0–1 | 2 | 2 / 2 |
| NVIDIA GeForce (DX12) | 1 | 3 | 2 / 3 |

Direct3D 11.3 Functional Specification §17.5 允许定点渲染目标混合采用输出格式的精度（8 位）。在 NVIDIA 的 DX12 上，ROP 会在混合进 `Rgba8UnormSrgb` 之前，先把线性片元输出预量化为 8 位 sRGB（alpha 为 8 位 UNORM），所以四到五次重叠的半透明绘制相对 CPU 判定基准可能累积 3 LSB，而单次绘制仍在 2 LSB 以内。因此 `rune_ref::gpu::composite_tolerance` 只在适配器是 DX12 下的 NVIDIA（厂商 `0x10DE`，`Backend::Dx12`）时对合成允许 3，其他情况一律保持 2（每次单次绘制也是 2）。NVIDIA 在 Vulkan 下尚未测量，在测量之前保持 2。

同样通过的还有：128 个 GPU proptest 场景、128 个 CPU 蜕变用例、32 个 GPU 蜕变场景，以及保存下来的字形回归。分配门限在 30 个已预热的 CPU 参考帧和 Rune 已有的 30 帧流式运行时测试上通过。这些不包括场景构建、整形/提交以及 GPU/驱动的分配。

## 字形回归修复了一处不连续

`regressions/glyph-texel-boundary.json` 来自种子 15、图元 4。它的字形从 x=10.5 开始。在像素中心 x=13.5 处，预期的局部坐标是 3，但三角形插值可能产生略小于 3 的值。随后 `floor` 会加载第 2 列。修复前，有 231 个像素超过 2 级的上限，最大差值为 83。

现在字形分支用片元的 `@builtin(position).xy` 做纹素查找，它就是光栅化器的像素中心。最近邻和双线性字形采样都用它。其他图元的公式和裁剪插值保持不变。保存的用例和完整语料都通过。没有改写任何现有的 PNG golden。按小数位置放置的字形，可能会有意地改变旧查找选错纹素的位置；现有的整个应用范围的快照等价性在这一轮中没有测量。

启动调试期间对测试工具所做的修正：避免把哨兵值 NO_CLIP 边界平移到超出重放校验器的坐标限制；允许 Rune 实际的 2048² 图集，而不是 README 中历史上的 1024² 大小。两者都不是生产着色器的失败。第一次编译还抓到了生成器初始化中对可变数组的借用。这些都在上述成功运行之前得到了修正。

## 有差异的像素会指出最后一个贡献者

`Frame::new(width, height, true)` 会启用图元索引缓冲区。正的源 alpha 会记录最后一个有贡献的图元，所以透明绘制不会抹掉来源。`Frame::blame` 把它解析为节点 ID 和源 key（可能是应用提供的 file:line 字符串）。差异 JSON 包含第一个离群点的 x/y、期望/实际 RGBA、节点和源。这是对最上层贡献者的归咎，并不是说最上层节点导致了半透明叠加下的每一处误差。

```sh
cargo run -p rune-ref --features gpu -- \
  --scene crates/rune-ref/regressions/glyph-texel-boundary.json --diff --blame 13,34
```

`--seed N --save scene.json` 会创建一个重放文件。不带 `--diff` 时，CLI 不需要 GPU，并打印精确的 BLAKE3 哈希。无效的场景几何/图集数据会在上传之前被拒绝。可选的来源缓冲区只分配一次；重复渲染不会再分配。

## 精确的门限是脚本，Linux 指令数测量尚待进行

```sh
sh scripts/check-reference.sh --gpu
```

它会运行精确的 CPU 哈希/蜕变属性、两个分配门限、GPU 差分模糊测试和保存下来的回归。不带 `--gpu` 的常规命令仍会运行生产运行时的分配器测试，但不会初始化 wgpu。

`benches/instructions.rs` 使用 gungraun 0.20.0 [3,4] 来统计一个固定的、已预热的参考帧的指令数。场景/帧的分配与销毁位于被测函数之外。`scripts/check-reference-instructions.sh save` 会记录一个命名基线；`check` 会比较候选版本，**指令数增加超过 +0.5%** 时失败。它会检查 Rust/Valgrind/runner 的版本清单，并拒绝缺少基线标记的情况。请在同一台 Linux 工作节点上，用同一个 Cargo target 目录运行两个版本。先安装匹配的 `gungraun-runner --version 0.20.0` 和 Valgrind。

撰写本文时没有可用的 Linux 工作节点，所以指令数和仅限 Linux 的基准测试都没有执行过。不声称任何指令数或性能改进。这些脚本已就绪，可在任何 Linux runner 上使用。第一次 Linux 运行必须验证基准测试并保存它的基线。

## 来源与剩余的验证

1. [Vello fuzz README](https://github.com/linebender/vello/blob/main/fuzz/README.md)。它的默认值允许每通道 2 和 4 个离群像素；Rune 有意允许零个离群像素。
2. [WGSL floating-point evaluation](https://www.w3.org/TR/WGSL/#floating-point-evaluation) 以及 research/14 §3，涉及 FMA/重新结合与容差策略。
3. [Gungraun regression guide](https://github.com/gungraun/gungraun/blob/main/docs/src/regressions.md)。0.20 版使用 `Callgrind::soft_limits`。
4. [Gungraun baselines](https://github.com/gungraun/gungraun/blob/main/docs/src/cli_and_env/baselines.md)。
5. Rune 的 `shader.wgsl` 和 `render.rs`；research/12 和 /14；PLAN 原则 7 和 §6c。

每个 Renderer 调用方都把目标尺寸作为视口提供，所以片元位置具有所需的坐标。静态字形已按像素对齐，这让它们的纹素选择保持不变。非 Linux 的工作区基准测试会干净地跳过；指令门限脚本仍然拒绝在非 Linux 上执行。

剩余工作：Linux 上的指令数执行、x86/arm 的 CPU 哈希比较、Vulkan 预算测量（包括 Vulkan 下的 NVIDIA）、更广泛的应用快照比较，以及新的矢量类型。
