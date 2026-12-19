# 23. 文本光栅化质量与动效

> 本文为 [23-text-quality.md](23-text-quality.md) 的中文翻译，内容以英文原文为准。

这是 [`PLAN.md`](../PLAN.zh-CN.md) 中的 spike S5，记录 CoreText 位图基准（oracle）以及 [`demo/text/`](../demo/text/README.md) 中的校准图表。

*当前实现说明：* Rune 已用 CoreGraphics 字形管线的直接移植取代了下文测量的最初 swash 加粗近似（macOS 和 Mac 上的浏览器默认 `FontSmoothing::On` / `ApplePipeline::SMOOTHED`），其他平台默认使用 GPU 填充的轮廓方框覆盖率（`FontSmoothing::WindfoilChromium`）；参见 [`crates/rune-text/src/raster/coretext_match.rs`](../crates/rune-text/src/raster/coretext_match.rs)。

## 基准与指标

`crates/rune/examples/text_quality.rs` 以 1× 和 2× 渲染 Inter Regular 与系统 SF，字号为 11、12、13、15 和 24 pt（`#181818` 底 `#eeeeee`，以及其反色），涵盖正文、UI 标签、数字、易混字母、连字和水平笔画探针。它导出精确的 Parley 字形 ID、四分之一像素的 x 位置以及像素对齐的基线，使 `scripts/coretext-quality.swift` 能把完全相同的已定位字形绘制到启用字体平滑的 sRGB CoreGraphics 位图中，从而把**光栅化与混合权重**同文本整形、断行隔离开。

`scripts/text-quality.py` 对按墨迹边界裁剪的行计算高斯 SSIM（σ = 1.5）、相对墨迹权重误差、归一化墨迹 MAE 以及相位扫描下的亮度变化（`demo/text/metrics.json`、`demo/text/performance.json`）。

## S5 校准结果 vs 未校准基线（Apple M5 Max）

数值为 11–24 pt 范围内行裁剪的均值（`before` = 未校准的 swash 覆盖率；`after` = 居中的轮廓膨胀 + 随极性与缩放变化的亮度曲线）：

| 字体与模式 | SSIM（前 → 后） | 平均绝对字重误差（前 → 后） | 显示墨迹相位 CV（前 → 后） |
|---|---|---|---|
| Inter 深色，1× | .9716 → .9807 | 7.46% → 6.46% | 0.714% → 0.207% |
| Inter 深色，2× | .9825 → .9855 | 11.93% → 6.32% | 0.466% → 0.142% |
| Inter 浅色，1× | .9586 → .9827 | 30.14% → 4.04% | 1.543% → 0.990% |
| Inter 浅色，2× | .9683 → .9908 | 22.84% → 3.46% | 0.434% → 0.271% |
| SF 深色，1× | .9496 → .9482 | 8.10% → 6.20% | 0.502% → 0.233% |
| SF 深色，2× | .9773 → .9794 | 12.42% → 7.13% | 0.222% → 0.132% |
| SF 浅色，1× | .9234 → .9501 | 30.69% → 2.68% | 2.155% → 1.652% |
| SF 浅色，2× | .9630 → .9867 | 23.87% → 2.80% | 1.209% → 0.752% |

## 带入 `rune-text` 的结论

- **四分之一像素 x 相位 + 整像素基线 + 解析式稳定：** 普通文本使用精确的纹素加载（双线性过滤仅用于缩放飞行快照），静止/平移时使用四个子像素 x 相位，并采用 `rune-motion` 精确的解析式稳定时间，因此静止的文本不分配也不写入任何图集纹素。
- **与 CoreGraphics 对齐需要 CoreGraphics 自己的管线：** 五档亮度分桶或统一的 swash 加粗，只能近似 Apple 随 ppem 变化的子像素量化和亮度轮廓膨胀，这促成了在 `crates/rune-text/src/raster/macos/` 中完整移植 `ApplePipeline`，以及在 `crates/rune-text/src/outline/` 中实现 GPU 轮廓覆盖率。
