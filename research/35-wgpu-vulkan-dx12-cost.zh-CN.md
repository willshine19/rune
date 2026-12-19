# 35. wgpu 在 Vulkan 和 DX12 上给 Rune 一帧带来的开销

> 本文为 [35-wgpu-vulkan-dx12-cost.md](35-wgpu-vulkan-dx12-cost.md) 的中文翻译，内容以英文原文为准。

读者：正在判断 Rune 是否应该像 [34](34-own-gpu-plan.zh-CN.md) 对 Metal 所做的决定那样，自己掌控 Vulkan 和 DX12 后端的人。问题：在 Linux（Vulkan）和 Windows（DX12）上，与直接用原生 API 写的同一帧相比，`wgpu` 30.0.1 每帧的开销是多少？上游的跳过呈现（present-skip）补丁又已经去掉了其中多少？

**答案：原生后端每个窗口帧大约能省 7 万条指令和 0.06 到 0.09 ms 的 CPU，不到 120 Hz 一帧的 1.1%。** present-skip 补丁拿走了大约四分之一的指令，在 Vulkan 上还拿走了一半以上的时间，因为它去掉了整整一次 `vkQueueSubmit`。在 Rune 自身工作占主导的普通窗口帧里，`wgpu` 和驱动大约占渲染器指令的 10%。这支持了 [34](34-own-gpu-plan.zh-CN.md)：在 Vulkan 和 DX12 上继续用 `wgpu`，并把补丁合入上游。一个 15 到 20 kLOC 的后端，每帧换来的收益不到 0.1 ms。

所有数字都来自软件驱动（Mesa lavapipe，以及 Wine 下构建在它之上的 vkd3d），所以下面的驱动指令数和所有时间都只对软件驱动成立。API 调用次数，以及花在 `wgpu`、`wgpu-core` 和 `wgpu-hal` 里的指令数，不依赖于 GPU。

## 环境

- 8 vCPU AMD EPYC 9554P（Zen 4）虚拟机，Ubuntu 24.04，无 GPU。Mesa 25.2.8 lavapipe（Vulkan 1.4），Xvfb 无 vsync，所以帧不限速运行。
- DX12：同样的探针二进制交叉编译到 `x86_64-pc-windows-gnu`，在 Wine 9.0 下运行，其 `d3d12.dll` 是 lavapipe 之上的 vkd3d。每个 D3D12 调用都被翻译成 Vulkan，所以 DX12 的指令数包含翻译开销。
- `wgpu` 30.0.1，启用 `vulkan` 和 `dx12`，与 Rune 在非 Apple 平台上的构建一致。“Patched”加上了 `research/overlay-cpu/wgpu-core-present-skip.patch`。
- 工作负载：
  - `overlay_hud_cost`（[30](30-overlay-gpu-cost.zh-CN.md)）：Rune 真实的浮层。它的合成器在一个 pass 中清除一个 360×80 的 drawable，每帧 `OVERLAY_WRITES=0` 或 `1` 次队列写入。
  - `research/gpu-floor`（从该目录构建，在工作区之外）：
    - `wgpu_frame`：同一帧经由裸 `wgpu`（acquire、`create_view`、N 次 256 字节的 `Queue::write_buffer`、一个清除 pass、提交、呈现）。
    - `vk_floor`（ash）和 `dx12_floor`（`windows`）：各自 API 允许的最少调用数的同一帧。`UPLOAD=mapped` 把 uniform 写入持久映射的环形缓冲区，不需要任何 API 调用。`UPLOAD=copy` 则先暂存，再录制一次拷贝和一个屏障，这是独立 GPU 所需要的。
  - `upload_bench`（steady 和 scroll）：无头的、窗口大小的渲染器帧（`Renderer::prepare`、`draw`、`submit`，无 surface），用来代表普通窗口。
- 每帧指令数只针对绘制线程。lavapipe 在它自己的线程上光栅化，在真实硬件上这部分工作属于 GPU，所以这些线程没有计入。
  - Callgrind 只在帧函数内部采集，即 Rune 的 `Compositor::render` 或 Rune 渲染器的调用。随后 `research/gpu-floor/cgsplit.py` 按 crate 和库拆分计数，把 `std` 和分配器的代码记到其调用者名下。
  - `perf_event` 指令计数器和 `CLOCK_THREAD_CPUTIME_ID` 给出用户态、内核态和 CPU 时间的数字：5 轮交替、每轮 4,000 帧的中位数。
- 屏障的分类，在 Vulkan 上用带日志的 `wgpu-hal` 构建（`research/gpu-floor/wgpu-hal-log-barriers.patch`），在 DX12 上用 vkd3d 的跟踪日志。

## Vulkan，每帧

| HUD 帧，0 次写入（1 次写入） | wgpu 现状 | wgpu 打补丁后 | 原生下限 |
| --- | ---: | ---: | ---: |
| `vkQueueSubmit` | 2 (2) | 1 (1) | 1 (1) |
| 开始并结束的命令缓冲区 | 5 (6) | 4 (5) | 1 (1) |
| `vkResetCommandPool` | 2 (3) | 1 (2) | 1 (1) |
| `vkCmdPipelineBarrier` 调用 | 4 (5) | 2 (3) | 0 (拷贝：1) |
| 屏障（其中空操作） | 4, 2 (6, 3) | 2, 0 (4, 1) | 0 (拷贝：1, 0) |
| 创建并销毁的图像视图 | 2 (2) | 2 (2) | 0 |
| 创建并销毁的 framebuffer | 1 (1) | 1 (1) | 0 |
| 创建、绑定、销毁的缓冲区 | 0 (1) | 0 (1) | 0 |
| 主机信号量或栅栏调用 | 2 (2) | 2 (2) | 2 (2) |
| 堆分配，`wgpu` crate | 81 (91) | 60 (70) | 0 |
| 堆分配（驱动） | 57 (67) | 44 (54) | 29 (29；拷贝 37) |
| kinstructions，`wgpu` + `wgpu-core` + `wgpu-hal` | 53.7 (62.3) | 43.0 (50.0) | 0 (探针 0.2) |
| kinstructions，驱动（软件） | 34.1 (38.3) | 26.4 (30.6) | 16.9 (17.0；拷贝 19.2) |
| kinstructions，线程合计（callgrind） | 88.5 (101.3) | 70.0 (81.3) | 17.1 (17.2；拷贝 19.5) |
| kinstructions，用户态 + 内核态（`perf`） | 106.6 (119.0) | 81.3 (92.1) | 30.5 (30.8；拷贝 33.7) |
| 线程 CPU，µs（虚拟机，软件驱动） | 126 (133) | 89 (92) | 67 (70；拷贝 74) |

`wgpu` 一侧的 53.7 kinstructions 的拆分：`wgpu-core` 36.8，`wgpu-hal` 14.5，`wgpu` 2.4。在 Rune 的浮层中，按入口点划分的包含式开销（包括驱动时间）：`Queue::submit` 32.4，`Queue::present` 27.2（打补丁后 8.2），`CommandEncoder::finish` 16.5，`get_current_texture` 7.3，`create_view` 3.3，`begin_render_pass` 2.3。

floor 去掉了什么，以及为什么每个调用都是可以避免的：

- **第二次提交。** `Queue::present` 会提交一个只含 PRESENT→PRESENT 屏障的 `PendingWrites` 命令缓冲区，因为 Vulkan 的有序纹理用法只有 `INCLUSIVE`（`wgpu-hal/src/vulkan/adapter.rs:3247`）。因此 `skip_barrier` 会保留该屏障（`wgpu-core/src/track/mod.rs:341-345`），而 `vulkan/command.rs:220,268` 只有在列表为空时才跳过 `vkCmdPipelineBarrier`。补丁去掉了这次提交。
- **两个 PRESENT→PRESENT 图像屏障。** 两者既不改变布局（两侧都是 `PRESENT_SRC_KHR`），也不排序任何东西，所以都是空操作。
- **三个空的命令缓冲区。** `Transit`、`Pre Pass` 和 `Present` 各自要付出一对 `vkBeginCommandBuffer`/`vkEndCommandBuffer`。真正重要的两个屏障，UNDEFINED→COLOR_ATTACHMENT 和 COLOR_ATTACHMENT→PRESENT_SRC，搭在其中两个里。floor 通过渲染 pass 的 `initialLayout` 和 `finalLayout` 免费得到这两次转换，外加一个依赖 acquire 信号量的外部子 pass 依赖（`vk_floor.rs`）。
- **每帧两个图像视图和一个 framebuffer。** `get_current_texture` 为 surface 纹理构建一个清除视图（`wgpu-core/src/present.rs:210-223`），应用自己的 `create_view` 构建第二个。framebuffer 缓存位于命令编码器中，并在每次 `reset_all` 时被清空（`vulkan/command.rs:184-187`），所以该帧视图对应的 framebuffer 每帧都会重建。floor 则是每个交换链图像只创建一次视图和 framebuffer。
- **有写入时：** 每次 `Queue::write_buffer` 都会通过 `gpu-allocator` 创建、绑定并销毁一个暂存 `VkBuffer`，并向 `PendingWrites`（被重置的第三个命令缓冲区）录制一次拷贝。它的 MAP_WRITE→COPY_SRC 屏障是空操作，因为 `vkQueueSubmit` 本来就会让主机写入可见（Vulkan 规范，“Host Write Ordering Guarantees”）。COPY_DST→COPY_DST 保证这次写入排在上一帧对同一缓冲区的拷贝之后，是必需的。floor 写入映射的环形缓冲区。在独立 GPU 上，它录制一次 `vkCmdCopyBuffer` 和一个缓冲区屏障，开销为 2.3 kinstructions。

Rune 真实的浮层与探针一致：每帧 105.3 kinstructions，其中 Rune 占 9.9，`wgpu` 一侧 51.5，驱动 39.8，窗口系统 4.1。有一次写入时是 116.7（`wgpu` 58.9，驱动 43.7）。打补丁后，这两个数字降为 84.5 和 97.9。

## DX12，每帧

通过 vkd3d 跟踪，统计两次呈现之间的数据。线程数字针对整个 Wine 栈。

| HUD 帧，0 次写入（1 次写入） | wgpu 现状 | wgpu 打补丁后 | 原生下限 |
| --- | ---: | ---: | ---: |
| `ExecuteCommandLists` | 2 (2) | 1 (1) | 1 (1) |
| 重置并关闭的命令列表 | 5 (6) | 4 (5) | 1 (1) |
| 命令分配器重置 | 2 (3) | 1 (2) | 1 (1) |
| `ResourceBarrier` 调用，转换 | 2, 2 (3, 3) | 2, 2 (3, 3) | 2, 2 (拷贝：2, 3) |
| 空操作转换 | 0 (1) | 0 (1) | 0 |
| 帧栅栏上的 `Signal` | 2 | 1 | 1 |
| `CreateRenderTargetView` | 2 | 2 | 0 |
| placed 资源，每次写入的 `Map`/`Unmap` | 0 (1) | 0 (1) | 0 |
| kinstructions，用户态 + 内核态（`perf`） | 160.4 (200.7) | 137.9 (176.1) | 41.4 (41.7；拷贝 44.4) |
| 线程 CPU，µs（Wine + vkd3d + lavapipe） | 130 (146) | 128 (133) | 61 (61；拷贝 64) |

- DX12 已经处在屏障的下限上。`transition_textures` 会丢弃状态相同的转换（`wgpu-hal/src/dx12/command.rs:514-516`），所以 PRESENT→PRESENT 永远到不了 API，而且 DX12 会对 COLOR_TARGET 和 DEPTH_STENCIL_WRITE 排序（`dx12/adapter.rs:1397-1400`）。两个 PRESENT↔RENDER_TARGET 转换对交换链缓冲区是必需的，所以 floor 也有它们。
- 唯一的空操作是写入暂存缓冲区上的 COMMON→COPY_SOURCE：缓冲区会从 COMMON 隐式提升，而且上传堆的资源本来就保持在 GENERIC_READ。
- 剩下的与 Vulkan 上形状相同：第二次 `ExecuteCommandLists` 及其 `Signal`（`dx12/mod.rs:1799-1802`）、四对多余的命令列表 Reset/Close、每帧写入的两个 RTV，以及每次写入一个 placed 暂存资源。
- DX12 上没有测每个 crate 的拆分，因为 callgrind 无法在 Wine 下跟踪 Windows 二进制。`wgpu-core` 在两个后端上是同一份代码，所以它的约 37 kinstructions 同样适用。119 kinstructions 差距中的其余部分，是 `wgpu-hal` 的 dx12 代码，加上 vkd3d 翻译它多出的调用，而真实的 Windows 不需要付出后者。请把 DX12 的差距当作上界。
- 探针使用 `wgpu` 默认的 HWND 交换链。Rune 使用 `DxgiFromVisual`，它只在交换链的创建方式上不同，每帧的调用与上面一致。

## 普通窗口帧

`upload_bench` 测的是没有 surface 的渲染器帧：`prepare`，一个带一次绘制的 pass，以及提交。

| 每帧 kinstructions（Vulkan，callgrind） | 稳态 | 滚动 |
| --- | ---: | ---: |
| Rune (`prepare`, `draw`) | 426.1 | 554.1 |
| `wgpu` + `wgpu-core` + `wgpu-hal` | 36.8 | 37.1 |
| 驱动（软件） | 11.8 | 12.3 |
| 合计 | 474.7 | 603.5 |
| 不带 valgrind 的 `cpu_us` | 56.9 | 72.1 |

每帧：1 次 `vkQueueSubmit`、4 个命令缓冲区、3 个屏障、1 次拷贝、1 次绘制，以及 `wgpu` crate 中的 83 次堆分配。原生后端大致会保留驱动那一部分，再加上自己的几 kinstructions，所以能省约 35 kinstructions，占该帧的 6% 到 7%。窗口还要付出 HUD 上测到的 surface 开销（acquire、视图、呈现，以及目前的第二次提交），所以普通窗口能省的大约是 HUD 的数字再加几 µs。

## 预计节省

120 Hz 的一帧是 8.33 ms。“Measured”指虚拟机上软件驱动的 CPU 时间。“Projected”假设 `wgpu` 一侧和多余的 API 调用在桌面核心上以每 ns 2 到 4 条指令运行。

| 后端，HUD 帧 | 现状 → 原生 | 打补丁后 → 原生 | 现状 → 打补丁后 |
| --- | ---: | ---: | ---: |
| Vulkan，kinstructions（callgrind） | −71（有写入时 −84） | −53 (−64) | −18.5 (−20) |
| Vulkan，实测 | −0.059 ms, 0.71% (−0.063, 0.76%) | −0.022 ms, 0.27% | −0.037 ms, 0.45% |
| Vulkan，真机推算 | −0.02 到 −0.04 ms，0.2% 到 0.5% | −0.015 到 −0.03 ms | −0.005 到 −0.01 ms，外加一次提交的内核时间 |
| DX12，kinstructions（`perf`，含 vkd3d） | −119 (−159) | −96 (−134) | −23 (−25) |
| DX12，Wine 下实测 | −0.070 ms, 0.83% (−0.085, 1.0%) | −0.067 ms, 0.81% (−0.072) | ~0（有写入时 −0.013） |
| 普通窗口，kinstructions | ≈ HUD 数字 + 35 | ≈ HUD 数字 + 35 | 同 HUD |

作为参照，[30](30-overlay-gpu-cost.zh-CN.md) 测得 Rune 与手写 Metal 之间每帧有 705 kinstructions 的差距（全进程范围）。这里 Vulkan 的差距在指令数上小约 10 倍。Metal 差距的很大一部分是每个命令缓冲区的驱动工作，而 lavapipe 大多把它交给自己的线程，所以真实的 Vulkan 和 DX12 驱动每多一次提交的开销，可能比这些数字显示的更高。

## 付费硬件能确认什么

- 在 NVIDIA、AMD 和 Intel 驱动上，每多一次 `vkQueueSubmit`/`ExecuteCommandLists`、每个空命令缓冲区、每帧的视图和 framebuffer、以及暂存缓冲区的真实开销。真实的提交会进入内核，而 lavapipe 的不会。这是预测中最大的未知数。
- 用微软运行时而不是 vkd3d 的 DX12，以及 Rune 的 `DxgiFromVisual` 交换链在 DWM 下配合真实的 vsync 和帧延迟等待。
- 最便宜的选项：us-east-1 的一台 AWS `g4dn.xlarge`（NVIDIA T4），Linux 上 $0.526/h，Windows 上约 $0.71/h（含许可证），或竞价约 $0.30/h。各跑一小时，按需约 $1.25，就能跑完这里的所有探针。
- 一个免费的中间步骤是在 WARP 上跑一个 `windows-latest` GitHub Actions 任务，WARP 是微软在软件光栅化器之上的运行时。推送工作流文件需要带 `workflow` 范围的令牌，所以这里没有尝试。

## 比后端更便宜的做法

1. 把 `wgpu-core-present-skip.patch` 合入上游（每帧少一次提交、两个空操作屏障、一个命令缓冲区和 20 次分配，对所有后端都成立）。
2. 在 `wgpu-hal` 的 Vulkan 中，让 framebuffer 缓存跨越 `reset_all` 保留，或者使用 imageless framebuffer，并像 DX12 那样跳过布局相同的图像屏障。
3. 在 `wgpu-core` 中，对同一个交换链图像，跨帧复用 surface 纹理的清除视图。
4. 在 Rune 中，继续通过自己的暂存环形缓冲区写入，而不是用 `Queue::write_buffer`，后者在 Vulkan 上每次调用创建一个暂存缓冲区，在 DX12 上每次调用创建一个 placed 资源。

## 复现

在装有 Mesa lavapipe 和 X 服务器（`DISPLAY`）的 Linux 上，从 `research/gpu-floor` 运行：

```sh
cargo build --release
WRITES=0 ./target/release/wgpu_frame      # BACKEND=vulkan|dx12
WRITES=0 ./target/release/vk_floor        # UPLOAD=mapped|copy
cargo build --release --target x86_64-pc-windows-gnu
BACKEND=dx12 WINE_PERF=1 wine64 target/x86_64-pc-windows-gnu/release/wgpu_frame.exe
WINE_PERF=1 wine64 target/x86_64-pc-windows-gnu/release/dx12_floor.exe
```

对于打了补丁的行，加上 `--config 'patch.crates-io.wgpu-core.path="<wgpu-core 30.0.1 with the present-skip patch>"'`。每帧的 Callgrind：`valgrind --tool=callgrind --collect-atstart=no '--toggle-collect=*Draw>::frame' --separate-threads=yes ...`，然后 `cgsplit.py <main-thread profile> --frames N`。
