# 32. 布局与文本引擎：结论与 spike 测量

> 本文为 [32-engine-plan.md](32-engine-plan.md) 的中文翻译，内容以英文原文为准。

承接 [`31-layout-text-cost.md`](31-layout-text-cost.zh-CN.md)；后续的运行时收益记录在 [`37-what-to-own-next.md`](37-what-to-own-next.zh-CN.md) 和 [`38-view-rerun-and-commit-cost.md`](38-view-rerun-and-commit-cost.zh-CN.md) 中。

## 结论

1. **保留 Taffy，自己掌控紧凑的样式存储（`crates/rune-taffy`）：** Taffy 求解器本身在 5,283 个节点的设置页提交（`stack`）上只需 **0.058 ms**，在 50 KB Markdown 整篇宽度变化导致缓存未命中的情形（`md-resize`）下只需 **0.71 ms**。此前 Taffy 的采样占比来自展平过程中对大型 `taffy::Style` 结构的克隆与比较，由 `rune-taffy::CompactStyle` 和稠密的 `LayoutStore` 槽位表解决，而不是替换 flexbox/grid 求解器。
2. **保留 Parley，按整形和按段落做缓存：** 除冷启动整形外，Parley 只占帧 CPU 的 0.4–20%；在单个 50 KB `TextEdit` 中输入耗时 15.5 ms 的情形里，83% 花在 HarfRust 对未改动段落做的 OpenType 整形上。宽度变化时重新断行已缓存的 run（[`28-resize-rewrap.md`](28-resize-rewrap.zh-CN.md)），以及 `memo` / `Markdown::render` 的子树缓存，消除了缩放窗口和提交时的重复整形。

## Spike Q1：堆叠按 `\n` 切分的 `parley::Layout` 片段（`research/engine-spike/paragraph_stack.rs`）

在 384 次运行中测试（全部 `rewrap_tests` 用例 + RTL/阿拉伯文 + pill + 块缩进，1× 和 2×，四种宽度）：

| 叠加规则 | 逐位一致的运行（≤ 1e-3 px） |
|---|---:|
| 各段落布局独立，顶部坐标相加 | 264 / 384 |
| + 把整篇文本的基础 bidi 方向传给每个段落 | 318 / 384 |
| + 行顶坐标按未取整的累计值取整，无限宽度对齐到最宽的段落 | **384 / 384** |

在 2× 下，于 50 KB（695 个段落）笔记中间输入 1 个字符（480 次按键）：

| 模式 | CPU 中位数 | CPU p95 | Parley 存活堆 |
|---|---:|---:|---:|
| 整篇笔记单个布局 | 15.2 ms | 16.7 ms | 5.39 MB |
| 增量逐段落布局 | **0.10 ms** | **0.14 ms** | **4.03 MB**（过期缓存按布局堆计费） |

## Spike Q2：自定义 `parley_engine` 词形缓存 vs Parley 段落整形

在三个真实文件的前约 50 KB 上测量（各 20 轮冷启动，2×，1392 px）：

| 输入 | Token 数 | 去重后 | 命中率 | Parley | 单词缓存 + `Analyzer` | 加速比 |
|---|---:|---:|---:|---:|---:|---:|
| `PLAN.md` | 7,480 | 3,136 | 58.1% | 14.36 ms | 9.21 ms | **1.56×** |
| `CHANGELOG.md` | 7,231 | 2,980 | 58.8% | 14.20 ms | 9.73 ms | **1.46×** |
| `runtime.rs` | 6,252 | 2,661 | 57.4% | 6.30 ms | 4.02 ms | **1.57×** |

**结论：否决自定义词缓存断行。** 真实的散文和代码在 50 KB 内只有约 58% 的词是重复的（冷启动收益 1.46–1.57×，计入 `Analyzer` 的 bidi/断行分析后低于 2× 的门槛），同时还会损失跨空格字距调整以及与 UAX #14 的一致性。
