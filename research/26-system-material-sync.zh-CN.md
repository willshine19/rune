# 26. 原生材质与 Metal 帧同步

> 本文为 [26-system-material-sync.md](26-system-material-sync.md) 的中文翻译，内容以英文原文为准。

读者：下一个要改动 `system_material/macos.rs`、macOS 上的帧节奏或呈现路径的智能体。改动任何一处之前，先重新运行下面的实验。

`El::system_material` 会在透明窗口的 CAMetalLayer 后面放一个 `NSGlassEffectView`（macOS 26+）或一个 `NSVisualEffectView` 弹出层，并在与该帧 drawable 相同的 `CATransaction` 中设置它的 frame、圆角半径和 alpha（`presentsWithTransaction`）。本文记录这样做换来了什么、代价是什么，以及仍然制约它的一件事。

## 测量方法

`examples/glass-card` 配合 `GLASS_CARD_PATTERN=black`，让一张卡片飞过黑色窗口，并在卡片边缘画一圈 2 px 的洋红色边框。在黑色背景上，玻璃显示为平坦的深灰色，因此每帧有两条边缘：Rune 的（洋红）和原生视图的（灰）。在一台配 120 Hz 显示器、运行 macOS 27 的 MacBook Pro 上，以 120 fps（ScreenCaptureKit，1x）录屏。对于卡片移动至少 2 px 的每一帧，脚本沿穿过卡片的行和列，测量灰色超出洋红边缘多远，或洋红边缘内部露出多少黑色。左边缘和上边缘远离渐隐的文字和按钮，因此统计这两条边。节奏来自卡片窗口的 `GLASS_CARD_TRACE` 轨迹，即以显示周期为单位的相邻提交间隔。

## 结果

| 路径 | 玻璃边缘偏差超过 4 px 的移动帧 | 与上一帧相隔一个周期的帧 |
|---|---|---|
| Glass，同步（默认） | 26 of 1421 (1.8%) | 70% |
| Glass，同步，主线程每帧忙 8 ms | 0 of 325 | 约 60 Hz（单是这个忙循环就要 8 ms） |
| 弹出层（`legacy`），同步 | 2 of 538 (0.4%) | 98% |
| Glass，`unsynced`（视图在呈现之前提交） | 178 of 605 (29%) | 78% |
| 回退填充（`off`） | n/a | 99% |

七次同步 Glass 运行中，移动帧的偏差比例在 0 到 4% 之间，集中在少数几次飞行里。

- **同步后的玻璃从不滞后。** 每一次偏差都是玻璃领先一帧：Rune 的内容显示第 N 帧，玻璃却已在 N+1。以卡片的速度，这相当于 10 到 14 px。未同步时，大约三分之一的移动帧都有同样的一帧间隔。
- **忙碌的主线程不会破坏同步。** 它对视图和 drawable 的延迟是相同的，因为两者等待的是同一个 transaction。
- **移动玻璃代价很高。** `NSGlassEffectView` 在每一帧或每次改变半径时都会运行一个 SwiftUI 图：`layoutSubtreeIfNeeded` 每帧耗时 0.8 到 2 ms（半径大小没有影响）。跳过这个调用只是把成本挪到 transaction 提交里。弹出层视图的成本约为 0.2 ms。
- **让 Glass 掉到 120 Hz 以下的是这笔成本，而不是 transaction。** 使用回退填充时，一帧约需 0.5 ms CPU，使用 Glass 时约 3.2 ms（中位数）。显示链接会拒绝距上次呈现不到半个周期的 tick（`display_link.rs` 中的 `permits`），因此任何超过 4.2 ms 的帧都会让下一帧被跳过。在一次轨迹中，超过这条线的 219 帧里有 192 帧之后紧跟着一次跳帧。跳帧会让 CPU 降频，进而使下一次玻璃布局更慢。

## 让 Glass 达到 120 Hz（未落地）

两个实验（用环境变量控制，之后已移除）展示了需要做什么：

| 节奏变化 | 最后一帧之后一个周期内的帧 | 玻璃边缘偏差超过 4 px |
|---|---|---|
| 去掉半周期检查 | 97% | 11 of 313 (3.5%) |
| 从上一帧的开始而非其呈现时刻测量半周期 | 98.5% | 97 of 555 (17%) |
| 以帧开始为准，并在呈现前等待 GPU | 99% | 11 of 703 (1.6%) |

在没有 GPU 等待的情况下全速运行，偏差会多得多。wgpu 的 `presentsWithTransaction` 路径只等到命令缓冲区被调度（`waitUntilScheduled`），因此 drawable 可能在渲染完成之前就加入了 transaction。随后 WindowServer 应用这些视图，并继续把上一个 drawable 显示一帧。在呈现之前等待 GPU（`device.poll(Wait)`）可以弥合其中大部分差距。使用原有的节奏器时，Glass 约运行在 80 fps；此时等待对偏差没有明显影响（两次运行分别为 0 帧和 21 帧），还把节奏降到了 62%。

节奏改动会影响每个应用的帧时序，所以应当单独作为一次改动。现有的节奏器测试（`late_frames_and_idle_restarts_cannot_catch_up_in_a_burst`）在一种情形下预期基于呈现的检查：回调在一次提前呈现 2 ms 之后到达。

## 实现注意事项

- `presentsWithTransaction` 是在 wgpu 获取 drawable 时读取的，因此第一个发现有材质的帧会被丢弃，并在标志设置后重绘一次。
- AppKit 在玻璃视图首个可见帧时构建它的背景层，所以视图要创建后以零 alpha 停放，而不是隐藏。隐藏的视图在显示时会有一帧未折射的画面。
- 宿主视图是翻转的，并且在 `hitTest:` 中返回 nil，因此 winit 的视图能收到所有事件。AppKit 可能重排子图层，所以每帧都要检查 Metal 图层是否仍在宿主图层之上。
