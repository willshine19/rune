# 34. 原生 Apple Metal 后端（`crates/rune-gpu/src/metal/`）

> 本文为 [34-own-gpu-plan.md](34-own-gpu-plan.md) 的中文翻译，内容以英文原文为准。

承接 [`30-overlay-gpu-cost.md`](30-overlay-gpu-cost.zh-CN.md) 和 [`35-wgpu-vulkan-dx12-cost.md`](35-wgpu-vulkan-dx12-cost.zh-CN.md)。已落地于 [`crates/rune-gpu/src/metal/`](../crates/rune-gpu/src/metal/mod.rs)，由默认开启的 `metal-backend` Cargo feature 控制（macOS 默认启用；可通过 `App::gpu_backend(GpuBackend::Wgpu)` 或 `RUNE_GPU_BACKEND=wgpu` 退出）。

## 决策

**在 Apple 平台（`macOS` 和 `iOS`）通过 `wgpu::custom` 自己掌控一个轻薄的原生 Metal 后端；在 Windows、Linux、Android 和 Web 上继续使用 `wgpu`。**

- 把 `objc2-metal` 接入 `wgpu::custom`，可在 `Renderer`、`Compositor`、`rune-fx` 和 `rune-light` 之间保留 `wgpu::Device`、`Queue`、`CommandEncoder` 和 `TextureView`（在 `crates/rune/examples/metal_dispatch.rs` 中测得分发开销约为每帧 3.3–3.8 kinstr）。
- 每帧用一个 `MTLCommandBuffer` 编码所有 blit、compute 和 render pass，直接呈现 `CAMetalDrawable`（对 `NSGlassEffectView` 则同步 `presentsWithTransaction`），通过 `MTLSharedEvent` 回收共享上传环形缓冲区且不使用任何 `RcBlock` 完成回调，并零拷贝导入 `CVPixelBuffer` 视频。

## 浮层 HUD 的 CPU 与分配（120 Hz M2 Max 显示器，`--profile perf`）

| 后端 | Kinstr（`WRITES=0` / `1`） | 进程 CPU（`0` / `1`） | 每帧分配次数 | 命令缓冲区 | 完成回调 |
|---|---:|---:|---:|---:|---:|
| Stock `wgpu` 30.0.1 | 1,395 / 1,668 | 9.4% / 10.9% | 65.1 / 73.1 | 6 / 7 | 2 / 2 |
| Patched `wgpu` (`research/overlay-cpu/`) | 1,037 / 1,384 | 7.5% / 10.1% | 55.1 / 64.1 | 2 / 3 | 1 / 1 |
| **Rune 原生 Metal** | **894 / 897** | **6.7% / 6.6%** | **7.1 / 7.1** | **1 / 1** | **0 / 0** |
| 原始 `metal_hud.swift` 基线 | 808 / – | 6.3% / – | – | 1 | 0 |

把每帧 uniform 写入 `MTLStorageModeShared` 内存，在原生 Metal 上只增加 3 kinstr，而 `wgpu` 的暂存 blit 加额外命令缓冲区则增加 347 kinstr。

## 预编译 `.metallib` 包与惰性的 `rune-fx` 管线

`scripts/precompile-metal-shaders.sh` 把所有内置管线预编译进 `builtin_native*.metallib`（macOS、iOS、iOS 模拟器），以 WGSL + 布局 + 覆盖项为键，见 `crates/rune-gpu/src/metal/builtin.rs`；`rune-fx` 在首次绘制时并行惰性编译各效果族（`crates/rune-fx/examples/first_glow.rs`）：

| 工作负载 | 冷启动前 | 冷启动后 | 热启动前 | 热启动后 |
|---|---:|---:|---:|---:|
| 图层模糊（macOS） | 727 ms | 45 ms | 1.6 ms | 0.2 ms |
| 背景模糊 + 合成（macOS） | 394 ms | 29 ms | 2.2 ms | 0.7 ms |
| `FxRenderer::new` → 首个辉光像素（M4 Pro） | 1,799 ms | 70.9 ms | 7.9 ms | 6.2 ms |
| 全部内置管线，iOS 模拟器 | 6,631 ms | 440 ms | 102 ms | 18 ms |

*考虑过但放弃：* 在运行时随包分发或写入 `MTLBinaryArchive`，只有在 macOS 自身的着色器缓存为冷时才省下约 75 ms，却会让热启动变差（加载多出 5.2 ms），而且离线生成的多管线归档不具确定性。

## 内存对等：原生 Metal vs `wgpu`

成对交替的 `--profile perf` 运行显示，在按显示器节奏的窗口中内存相当（空闲占用 33 MB 对 34 MB；滚动时 74 MB 对 68 MB）。在不限速的无头基准测试中出现的巨大差距（约 1,650 次提交/秒时，Metal 为 325 MB，`wgpu` 为 1,956 MB），完全来自 `wgpu` 允许 2,048 个命令缓冲区排队在途，而 Metal 的上限是 64 个命令缓冲区。
