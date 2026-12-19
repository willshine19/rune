# 浮层 GPU 开销：Rune vs 手写 Metal

> 本文为 [30-overlay-gpu-cost.md](30-overlay-gpu-cost.md) 的中文翻译，内容以英文原文为准。

测试场景：`crates/rune/examples/overlay_hud_cost.rs`，一个 360×80 的浮层，其合成器在 120 Hz 下以一个 render pass 清空 drawable，Rune 视图为空。对照物是 `research/overlay-cpu/metal_hud.swift`，同一个面板由 CVDisplayLink 回调手动清空，每帧一个命令缓冲区。

指标：整个进程每帧的已退役指令数（`proc_pid_rusage`），因为测试用 Mac 会在快、慢两种 CPU 模式之间切换，这会使 CPU 时间相差 2 倍，但不影响指令数。CPU 百分比来自慢速模式下的成对运行。运行交替进行（3 或 4 轮），每次在真实窗口上先预热 2 s，再运行 8 到 10 s。

## 每帧

| | Rune | 打了 wgpu 补丁的 Rune | Metal |
| --- | ---: | ---: | ---: |
| 提交的命令缓冲区数 | 6 | 2 | 1 |
| 完成回调数 | 2 | 1 | 0 |
| Render encoder、present 数 | 1, 1 | 1, 1 | 1, 1 |
| 堆分配次数 | 65.1 | 55.1 | – |
| Kinstructions | ~1,555 | ~1,118 | ~850 |
| 进程 CPU | ~19.5% | ~16.0% | ~11.2% |

Rune 每帧只提交一次，而且没有写入时，它的暂存区既不提交也不回收任何东西。这六个命令缓冲区都来自 wgpu：

1. `(wgpu internal) Transit`：wgpu-core 为所提交的命令缓冲区准备的屏障缓冲区。在 Metal 上为空。
2. `(wgpu internal) Pre Pass`：该 pass 的屏障。在 Metal 上为空。
3. render pass。
4. 在 `Queue::submit` 时把 surface 纹理转换到 PRESENT，由此获得 fence 信号和一个完成回调。在 Metal 上为空。
5. `Queue::present` → `prepare_surface_texture_for_present` 再次提交，带有第二个信号和回调。这是一个 PRESENT→PRESENT 屏障：没有任何后端把 PRESENT 列入可以跳过屏障的用法。
6. wgpu-hal 的 present，从它自己的命令缓冲区呈现 drawable。

wgpu 30.0.1 是最新发布版本，wgpu 的 main 分支代码相同，所以升级没有帮助。两个小补丁有帮助（`research/overlay-cpu/*.patch`，基于 30.0.1）：

- `wgpu-core-present-skip.patch`：当纹理不需要清空，并且每个待处理的转换都来自 PRESENT 时，不提交直接返回。这影响所有后端：Vulkan 同样把 PRESENT 排除在其有序用法之外。
- `wgpu-hal-metal-lazy-command-buffer.patch`：Metal 命令编码器在首次使用时才创建它的 MTLCommandBuffer，所以什么都没记录的编码不会提交任何东西。提交时的信号发在最后一个非空缓冲区上。这是一个原型。发往上游之前，`raw_command_buffer()` 应当为 `as_hal` 的调用方创建缓冲区，严格事件同步的等待值应当在 `begin_encoding` 时读取。

让 Metal HUD 做 wgpu 所做的事之后，差距就在于每个命令缓冲区的驱动工作：

| Metal HUD 形态 | Kinstructions |
| --- | ---: |
| 1 个命令缓冲区，在其上 present | ~848 |
| 从它自己的命令缓冲区 present，1 个回调（打补丁后的形态） | ~929 |
| 2 个额外的空缓冲区，拆分的 present，1 个回调 | ~1,105 |
| 4 个额外的空缓冲区，拆分的 present，2 个回调（wgpu 的形态） | ~1,213 |

## 按线程（8 s，两个进程同时运行，ms）

| | 驱动与派发线程 | 呈现线程 | 主线程 | Display link | 合计 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Rune，打补丁后 | 650 | 205 | 183 | 21 | 1,059 |
| Metal | 468 | – | 3 | 296 | 767 |

- 驱动线程：`_submitAvailableCommandBuffers`（271 ms）、完成通知（约 100 ms）、drawable 的 present（约 50 ms）。这部分开销随命令缓冲区和回调的数量增长。
- Present 线程：wgpu-hal 进入 Metal 134 ms（提交、present），wgpu-core 43 ms，Rune 约 1 ms。
- 主线程，独立的 10 s 性能剖析，已打补丁：
  - `acquire` 154 ms，其中 `nextDrawable` 125 ms。Metal 的显示链接在 `nextDrawable` 上花费相同。
  - Rune 自己的工作约 105 ms：`frame::step` 46（`step_motion` 34，空视图的 `build` 23）、`about_to_wait` 22（指针观察 7）、`render_frame` 18、`submit_and_present` 11（交接的发送 9）、`PresentWorker::wait` 5、遮挡检查 3。
  - wgpu 对 surface 纹理调用 `create_view` 为 10 ms。
- 应用自己的工作（Metal 在其显示链接上完成的那部分）不在这些运行里。

## 写入

写入缓冲区的一帧要多花约 310 kinstructions，无论用的是 `Queue::write_buffer` 还是 `Frame::write_buffer`。两种方式下，wgpu-core 都会在它自己的命令缓冲区里记录这次拷贝（`PendingWrites`，或位于 pass 之前的编码器自己的缓冲区），并带一个 blit encoder。

| 每帧写入 | Queue | `Frame::write_buffer` |
| --- | ---: | ---: |
| 0 | ~1,558 | – |
| 1 | ~1,863 | ~1,881 |
| 4 | ~1,966 | ~1,918 |

无论有多少次写入共用同一块暂存区，暂存区每帧只映射一次其分块，因此每多一次写入约花 12 kinstructions，而队列写入约为 35。

## Rune 自己的帧

每项改动都叠加在前一项之上。该测试程序还会打印主线程的指令数（`thread_selfcounts`），把 Rune 的份额与驱动线程区分开。数值为 6 轮交替运行的中位数，每轮 10 s，无写入，使用未打补丁的 wgpu：

| 构建 | 主线程 kinstructions | 主线程 µs | 进程 kinstructions | 呈现线程 ms/s |
| --- | ---: | ---: | ---: | ---: |
| 改前 | 161.9 | 149 | 1,395 | 17.0 |
| 在等待 present 线程之前先认领显示链接的帧 | 153.3 | 134 | 1,398 | 16.4 |
| 没人读取时跳过指针采样 | 148.3 | 127 | 1,388 | 15.5 |
| 每一轮只读取一次遮挡状态 | 144.2 | 118 | 1,384 | 15.3 |
| 只有合成器在动画时，不去动静止的运行时 | 139.2 | 102 | 1,371 | 14.9 |
| 没有暂存任何东西时跳过暂存 | 140.8 | 109 | 1,375 | 13.7 |

- 主线程的指令数少了 13%。进程总量的变化与多次运行之间的波动相当（±50 kinstructions），因为驱动线程占其中的主要部分。
- 对主线程做的一次 Time Profiler 运行发现，一旦运行时进入静止，`frame_step` 和 `step_motion`（之前 117 个样本中占 14 个）就消失了。剩下的是 `acquire`，主要是 `nextDrawable`。
- 分配次数维持在每帧 65.1：它们来自 wgpu 和 Metal，而不是 Rune。

## 用 immediates 写入

要求 `Features::IMMEDIATES` 的合成器会得到适配器的 immediate 大小（Metal 上为 4 KB），因此可以把一帧的 uniform 交给 `RenderPass::set_immediates`，而不是写入缓冲区。每帧三次写入，轮次同上：

| 路径 | 进程 kinstructions | 主线程 kinstructions | 分配次数 | 命令缓冲区、blit 编码器 |
| --- | ---: | ---: | ---: | ---: |
| `Queue::write_buffer`，改前 | 1,708 | 277 | 82.1 | 7, 1 |
| `Queue::write_buffer`，改后 | 1,696 | 258 | 82.1 | 7, 1 |
| `Frame::write_buffer`，改前 | 1,679 | 166 | 85.1 | 7, 1 |
| `Frame::write_buffer`，改后 | 1,650 | 144 | 85.2 | 7, 1 |
| Immediates | 1,405 | 148 | 71.1 | 6, 0 |

Immediates 的开销与没有写入的帧相当：没有拷贝，也就没有为它准备的命令缓冲区和 blit encoder。我们没有试过在 `MAPPABLE_PRIMARY_BUFFERS` 内存中使用 uniform 环形缓冲区。它同样能省掉拷贝，但每个在途帧都需要自己的 fence，而且并非所有后端都支持。

## 还剩什么

- 发布 wgpu 的修复。Rune 工作区里的 `[patch]` 影响不到固定 Rune 版本的应用。对 wgpu 分支的 git 依赖可以，但每个自己引用 `wgpu` 的应用都得跟进。把两个补丁都提交上游才是干净的路线。
- 不改 wgpu 的话，Rune 可以直接从 CAMetalLayer 获取 drawable，用 `create_texture_from_hal` 包装每个纹理，并在该帧的命令缓冲区之后用它自己的命令缓冲区 present。这样可以去掉第 4 到 6 个缓冲区和一个回调，按 Metal HUD 的度量，约省 110 kinstructions 的驱动工作，外加 wgpu-core 的 present 路径。代价是 Rune 在 macOS 上绕过了 wgpu 的 surface。
- Rune 的主线程现在约占进程指令数的 10%，其中大部分是 `acquire`。其余开销来自 wgpu 的命令缓冲区和 Metal 的驱动线程。
