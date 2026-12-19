# 15 · 动效、感知与手感：Rune 可以利用的研究与技巧

> 本文为 [15-research-motion-perception.md](15-research-motion-perception.md) 的中文翻译，内容以英文原文为准。

范围：流畅度/抖动（judder）感知、帧时间方差、高刷新率下的运动模糊、直接操作延迟、弹簧动画与缓动、可打断性、Apple/Google 的流畅界面研究、运动中文字的清晰度、布局动画、速度估计、滚动物理，以及自动化的流畅度指标。写于 2026-10-21，面向 Rune（[PLAN §4.9, tenet 7, §6b](../PLAN.zh-CN.md)）。

**来源质量图例。** *[read]* = 本次会话中我打开了来源/论文页面。*[recall]* = 凭记忆回忆演讲/论文/源码；写入规范之前需要核对引用。无法核实的数字标为 *(est.)*。全文用到的 Rune 差异化优势：解析式弹簧动画（任意时刻精确的 x 和 v）、拥有每一个呈现值的渲染线程、确定性时钟，以及能够维护快速路径 + 参考路径配对的智能体。

## 摘要

1. **在呈现时刻采样，而不是在「现在」。** 帧时间*方差*比平均 fps 更重要，而有了解析式 track，解药是免费的：把每个 track 都在显示器的*目标呈现时间戳*上求值。这样一帧迟到时显示的是正确的位置，而不是速度上的卡顿。（NVIDIA/UCSB：12 ms 的帧时间波动会明显降低感知流畅度，4 ms 则几乎没有影响。[read]）
2. **流畅度指标 = 像素误差，而不是帧数。** 抖动的可见度是 `velocity × timing error`，单位 px/arcmin。Rune 可以逐帧、逐节点精确计算 `|rendered_pos − ideal_pos(t_present)|`，外加 Apple 的卡顿时间比（hitch-time ratio）。没有任何其他工具包能如此精确地给流畅度打分，因为没有哪个同时拥有理想值和呈现值。
3. **在渲染线程上对输入做晚锁存（late-latch）。** 拖动时，低至约 1–10 ms 的直接操作延迟就能被察觉（Ng/Jota，Microsoft Research [recall]）。在编码前的最后一刻采样指针，像 Android 那样重采样到呈现时刻，并外推 ≤ 约 8 ms。
4. **速度：采用 Android 的 impulse 估计器**，外加一个 LSQ2 参考实现，100 ms 时间窗和 40 ms 的「已停止」规则。用录制的手势语料对两者做差分测试，并根据松手后的预测误差来调整选择。
5. **运动中的文字是一项策略，不是一个开关**：运动时垂直对齐 + 灰度 ¼ px 水平相位，精确的解析式稳定时间，然后在静止时做低于 ¼ px 的对齐。用智能体可运行的相位扫描测试台来验证。
6. **布局动画用呈现 rect 上的 rect 空间 FLIP**，绝不做缩放校正（Rune 的 edge track 已经避免了这一点），并把*字形/单词级 FLIP* 用于文本重排，作为一个有特色的 spike。
7. **效果弹簧 ≠ 空间弹簧**（Material 3 Expressive）：opacity/颜色/模糊通道绝不过冲。
8. **滚动/甩动是解析式的**：`x(t)` 有闭式解（iOS 0.998/ms、Android 样条），因此与帧率无关且可重设目标；预测落点并把速度交给弹簧动画来做吸附。
9. **合成运动模糊：120 Hz 下跳过**；为甩动保留一个由速度门控的 spike，因为 Rune 精确地知道 `v`。
10. **弹簧动画与缓动的感知基准真值很薄弱**；以 Kit 的盲测 A/B 选择器（Bradley–Terry）为裁判，并把它内置到 `mk tune` 中。

---

## 发现

### 1. 按呈现时刻采样与帧节奏  — **立即采用**
- **来源：** NVIDIA Research，Klein/Spjut/Boudaoud/Kim，"Variable Frame Timing Affects Perception of Smoothness in First-Person Gaming"，IEEE CoG 2024（[page](https://research.nvidia.com/publication/2024-08_variable-frame-timing-affects-perception-smoothness-first-person-gaming)、[arXiv](https://arxiv.org/abs/2306.01691)）[read]。Android FrameTimeline 按*预测呈现时间与实际呈现时间之差*对卡顿分类，即使节奏平稳也会把 BufferStuffing 标为延迟状态（[Perfetto](https://perfetto.dev/docs/data-sources/frametimeline)）[read]。
- **它说明了什么：** 在 30–240 Hz 附近 ±4–12 ms 的帧时间波动；12 ms 会降低感知流畅度，4 ms 的影响减弱。仅凭平均 fps 无法预测。120 Hz 的周期是 8.33 ms，所以*一次*丢 vsync 就已经落在「明显糟糕」的区间。实际推论：在 120 Hz 下错过半个周期的一帧很要紧，在 60 Hz 下同样的绝对误差占比更小。
- **Rune 的用法：** 在 Apple 上，把 `CAMetalDisplayLink`/`CADisplayLink` 的 `targetTimestamp` / `targetPresentationTimestamp` 用作所有 track 的采样时刻 `t_present`；在其他平台使用合成器预测的呈现时间（Android Choreographer vsync id/`AChoreographer` 帧时间、Wayland presentation-time、DXGI `GetFrameStatistics`、WebGPU：`rAF` 时间戳 + 一个周期）。绝不用 `Instant::now()`。一次卡顿会变成一帧*时间上*的缺口，而几何仍然正确，而不是速度不连续。使用 `wgpu` 的 `desired_maximum_frame_latency = 1`（2 = stuffing）。
- **成本/风险：** 低；每个平台一次性接线。风险：不暴露预测值的平台（Web）。回退：上一帧时间戳 + 一个周期。
- **结论：** 立即采用。这是杠杆最高的一项：其他所有指标都以它为前提。

### 2. 帧 trace 能算出、且与感知流畅度相符的指标  — **立即采用**

Rune 每帧记录：`t_target`、`t_actual_present`（操作系统有报告时）、`t_sample`，以及每个动画节点的 `x_rendered`、`x_ideal(t_actual)`（由 track 精确得出）、`v`。由此（全部可以用注入合成延迟的假时钟在无头模式下计算）：

| 指标 | 定义 | 为什么相关 |
|---|---|---|
| **卡顿时间比（hitch time ratio）** | Σ(超出预期的呈现间隔) ÷ 动画时长，ms/s | Apple 自己的指标：WWDC20 "Eliminate animation hitches with XCTest" 和 WWDC21 "Detect and diagnose hitches" 使用的阈值约为 < 5 ms/s 良好、5–10 警告、> 10 严重 [recall]。用作 CI 门禁的形态。 |
| **节奏偏差（cadence deviation）** | `present_interval − period` 的 σ 与最大值，以周期为单位 | 上面的 NVIDIA 结论：看方差，不看均值。 |
| **位置误差，px（position error）** | 每个节点每帧的 `|x_rendered − x_ideal(t_actual)|`；报告 p99 和最大值 | 抖动可见度 ≈ `v · Δt`（px）；阈值用设备的 ppi 和观看距离换算成 arcmin（iPhone ≈ 460 ppi @ 35 cm ⇒ 1 px ≈ 0.55 arcmin，低于视力极限，但运动超视力更精细）。 |
| **视觉加加速度（visual jerk）** | 在*已呈现*帧上的呈现位置三阶差分，按峰值速度归一化 | 能捕获 hit-time 指标漏掉的速度突变（例如重设目标的 bug）。即动效 linter 的「velocity snap」规则，做到精确。 |
| **重设目标时的速度连续性（velocity continuity at retarget）** | 每个分段边界处的 `|v_after − v_before|`（应为 0，至多差一个浮点 eps） | 在解析式 track 中是精确的；打断类 bug 会立刻暴露。 |
| **输入到光子延迟（虚拟，input-to-photon）** | 每个由触摸驱动的帧的 `t_present − t_input_hw` | 延迟预算；逐帧报告；在专用硬件上跟踪趋势。 |
| **Scroll Jank v4 风格（Scroll Jank v4-style）** | Chrome 在输入/帧之间逐帧统计的滚动卡顿（[blog, 2023](https://blog.google/chromium/smoother-scrolling-how-we-halved-scroll-jank-in-chrome-on-android/)；[Chromium post](https://blog.chromium.org/2023/08/smoothing-out-scrolling-experience-in.html)） | 通过保证输入到帧的交付一致，把滚动卡顿减半 [read headline]。照抄*定义*，不照抄代码。 |

- Android 的 **JankStats / FrameMetrics / FrameTimeline** 提供了一套词汇（「deadline missed」「buffer stuffing」「prediction error」），Rune 的卡顿归因应当复用：把每次卡顿归到某个阶段（视图、布局、形状、编码、GPU），正如 PLAN §6b 已经说的。
- **智能体技巧：** 由于时钟是假的，让每个场景都跑一遍*抖动模糊测试*（注入 σ 为 0/4/12 ms 的呈现间隔噪声，每 N 帧丢 1 帧），并断言位置误差保持 ≤ ε。这就证明了「时间正确的采样」对每个动画属性都成立，而手写动画系统没人敢这样宣称。
- **结论：** 立即采用；它基本上是对 Rune 本来就计划输出的 trace 做算术。

### 3. 直接操作延迟、晚锁存、重采样、预测  — **立即采用（晚锁存 + 重采样），spike（预测）**
- **来源：** Ng, Lepinski, Wigdor, Sanders, Dietz，"Designing for Low-Latency Direct-Touch Input"，UIST 2012；Jota, Ng, Dietz, Wigdor，"How Fast is Fast Enough?" CHI 2013（[PDF](https://www.tactuallabs.com/papers/howFastIsFastEnoughCHI13.pdf)）[recall；这里无法提取该 PDF]。我记得的要点：拖动跟踪上的差异在个位数毫秒就能被察觉（用户能分辨约 1 ms 与 10 ms），点按容忍度更高（几十毫秒），而性能在约 10–25 ms 时会明显下降。*引用确切数字前需要核实。*
- **Android 输入重采样**（读自 AOSP `InputConsumer.cpp` [read]）：采样时刻是 `frame_time − RESAMPLE_LATENCY (5 ms)`；若有两个事件则在其间插值；否则仅当事件间隔 ≥ `RESAMPLE_MIN_DELTA (2 ms)` 时外推，间隔 > `RESAMPLE_MAX_DELTA (20 ms)` 视为过于陈旧，外推量上限为 `min(delta/2, RESAMPLE_MAX_PREDICTION = 8 ms)`。这些是调好的常量，Rune 可以直接作为起点。
- **Android MotionPredictor / AndroidX `motionprediction`：** 基于 Kalman 的指针预测器，预测量取决于「速度与卡顿」（[AndroidX source](https://android.googlesource.com/platform/frameworks/support/+/57cb7c62c62fe4c95643d4777db) ，Kalman `SinglePointerPredictor`）[read search result]。iOS：`UIEvent.predictedTouches` 和 `coalescedTouches`（UIKit）[recall]。Chrome：输入重采样 + 滚动预测滤波器 [recall]。
- **Rune 的用法：** (a) 渲染线程读取原始指针事件（硬件时间戳），并*在编码前一刻采样最新位置*，而不是读取应用线程的状态；(b) 按 AOSP 规则重采样到 `t_present − ~5 ms`；(c) 合并的事件以全速率进入速度估计器（见 §4）；(d) 可选：Kalman/线性外推，上限 8 ms，*仅用于被拖动的对象*，真实样本到达时做无突变的混合；除非实测更好，否则绝不用于用户手指下的滚动内容。
- **成本/风险：** (a–c) 低，且符合 PLAN §4.9「拖动在渲染线程上 1:1 应用」。(d) 方向反转时的预测过冲；用录制手势语料上的位置误差指标来把关；默认关闭。
- **结论：** a–c 立即采用；d 做 spike。

### 4. 手势速度估计  — **立即采用**
- **来源：** Android `VelocityTracker` 的 impulse 策略（[AOSP `VelocityTracker.cpp`](https://android.googlesource.com/platform/frameworks/native/+/refs/heads/main/libs/input/VelocityTracker.cpp)）[read]。该文件记录了一个物理模型：把触摸视为一个物体，其在松手时的动能等于手指所做的总功；每段 `v_final = sqrt(2·Σ(Δv·|v|))`，符号由 `|v|` 处理，因此制动会减去能量；初始条件的选择（v₀ = 0 与已在运动 → ½v₁² 起点）有明确说明。使用约 100 ms 的历史窗口；`ASSUME_POINTER_STOPPED_TIME = 40 ms` 表示松手前停顿会得到约 0 的速度 [read]。旧的默认是 LSQ2（在窗口上做二阶最小二乘），现在是备选策略；Flutter 的 tracker 是多项式 LSQ，窗口和停止规则类似 [recall]。
- **为什么重要：** 速度交接就是「松手手感」（Apple 的核心规则：沿用手指的速度继续）。LSQ 在端点处噪声大（它拟合的是窗口中段），impulse 对抖动鲁棒且无振铃。
- **Rune 的用法：** 两种都实现（参考 = f64 的 LSQ2，快速 = 环形缓冲区上的 impulse），使用硬件时间戳，纳入合并的样本，应用 40 ms 停止规则，并把值钳到平台的最大甩动速度。**智能体技巧：** 用 trace 记录器录一份真实手势的语料（Kit 的 iPhone + Mac 触控板）；对每个估计器打分，看 `x(t_release) + ∫v` 对*手指若没抬起的接下来 30–50 ms* 预测得多好（用在随机点截断的手势）；通过最小化该误差来选择/调整常量。其他地方的惯例是固定的手调常量；离线拟合对智能体来说很便宜。
- **成本/风险：** 极小。风险：macOS 上触控板的惯性是由 OS 生成的（§8），所以这用于触摸和指针拖动。
- **结论：** 立即采用。

### 5. 弹簧动画、重设目标、投影，效果 vs 空间（Apple 与 Material）  — **立即采用**
- **WWDC18 "Designing Fluid Interfaces"**（session 803，Karunamuni/Alonso）[recall]：以响应/阻尼比代替时长；无需等待即可打断和改向；流畅的手势从不等待上一个动画；用滚动减速率做惯性投影 `dest = x + v·rate/(1−rate)`；橡皮筋 `f(x) = (1 − 1/(x·c/d + 1))·d`（c ≈ 0.55）；把手势的速度交给弹簧动画。WWDC23 "Animate with springs" 引入了 duration+bounce 以及 `.smooth/.snappy/.bouncy`：Rune 的参数化已经与之吻合。
- **Material 3 Expressive（2025）** [recall；核对 [m3.material.io motion](https://m3.material.io/styles/motion/overview/specs)]：弹簧 token 分两族，**空间**（位置、尺寸、旋转；可过冲）和**效果**（颜色、opacity；绝不过冲），各有 fast/default/slow。直接支持 Kit 的「bounce 默认为 0」，并避免 opacity > 1 或负 alpha 的故障。
- **感知证据薄弱：** 我没有找到任何受控研究表明弹簧动画优于缓动曲线；理由在于物理连续性（保持速度、可打断）以及动画原则的传统。Chevalier 等，"Animations 25 Years Later"（AVI 2016）[recall] 是综述。因此把「弹簧动画手感更好」当作设计理由，具体数值交给 Kit 的盲测 A/B 选择器（Bradley–Terry）来定。
- **Rune 的用法：** 为每个 track 加 `class: Spatial | Effect`；Effect track 钳制在起点/目标的 [min,max] 内，即使要求了 bounce 也使用临界阻尼解；稳定规则 = 满足 `|x−target|<ε_px and |v|<ε_v` 的解析时间（几何的 ε_px = 1/64 px，按 Kit 的对齐规则；opacity 为 1/256），然后精确对齐并停掉时钟（静止时零开销）。只有当加性动画行为（UIKit/CA 的重设目标语义）与精确的分段重设目标一致时才接受它；对随机重设目标序列做差分测试。
- **结论：** 立即采用。

### 6. 把可打断性作为可测试的性质  — **立即采用**
- 对解析式分段，重设目标 `(x, v)` 是精确的。测试生成器：随机事件脚本（在随机时刻重设目标、随机弹簧类别），断言 (i) `x` 连续，(ii) `v` 连续，(iii) 稳定时没有多余的突跳，(iv) `x` 受物理包络约束。这就是动效 linter 的「reversal / velocity snap / stop-dead」一族，但检查的是*每个被模糊测试脚本的每一帧*，而不是录制的片段。
- **分层打断（Apple 的「先暂停再改向」）：** 抓住正在运行的动画的手势必须读取*已呈现*的值和速度（而不是模型状态），暂停 track，1:1 驱动，然后以手指的速度重新开始。Rune 的呈现树设计天然就能做到。
- **结论：** 立即采用（成本低，搭 §5 的便车）。

### 7. 让运动中的文字保持清晰  — **立即采用策略，spike 测试台**

**事实：** macOS 在 Mojave（10.14，2018）取消了 LCD 子像素文字抗锯齿，所以 Apple 的文字是灰度的，可以安全重采样 [recall]。层内的 Core Animation 文字会被光栅化成纹理，因此小数平移就是*双线性重采样*（稳定但偏软）；Chrome 会尽可能把合成层的光栅平移对齐到整数，否则文字会发糊 [recall]。GPUI/Zed 把字形光栅化进图集，水平子像素相位量化为少数几档（x 方向 4 档；y 方向的档数需核对 `crates/gpui/src/platform.rs`）[recall]；Rune 借用了这段代码（[01](01-gpui-zed-warp.zh-CN.md)）。

**策略提议**（诀窍在于让它*由解析式 track 来驱动状态*）：
1. **Y 对齐，X 不对齐：** 只要文字没有在垂直方向平移，就把基线对齐到整数设备像素；x 保持 ¼ px 相位（非 Retina 为 8 档）。这样笔画粗细恒定，只有水平相位在变。
2. **快速运动时（> 约 0.5–1 设备 px/帧）：** 允许精确的小数位置（灰度抗锯齿，无 hinting）。眼睛追踪本来就会让笔画变糊，图集相位量化也看不出来。
3. **稳定中（弹簧尾部）：** 尾部会在亚像素相位里爬行很久，这就是看得见的「闪烁/爬行」。因为 Rune 知道 `|x−target|<ε` 的解析时间 `t_end`，所以**就在那里结束 track**（文字 ε = ¼ px；Kit 的 1/64 px 规则适用于形状边缘）并对齐。最后 ¼ px 的突跳看不出来，300 ms 的爬行则会被看出来。也可以尝试只在速度低于阈值之后才量化文字的*相位*。
4. **绝不混用：** 文字与其容器共用一个 track，这样标签与其药丸形背景之间没有相对的亚像素漂移（Kit 关于两条边都对齐的规则）。
5. **待验证的假设：** 在线性覆盖、不做 gamma/对比度调整、无 hinting 的情况下，每个字形的总墨量与相位无关（盒式滤波保持面积），所以亮度闪烁来自非线性的文字对比度/gamma 和图集量化，而不是抗锯齿本身。一个测试台对每个字号/字重渲染 64 个相位的「lHEx」，并报告每个字形墨量和每条笔画宽度的方差；用 CI 把关。智能体可以在 CPU 参考渲染器上几秒钟做完。
- **Vernier 提醒：** 即使在 460 ppi 下，运动*超视力*（≈ 5–10 arcsec）也会让慢速时 1 px 的步进可见，所以「运动时取整到设备像素」并不安全；因此运动时用小数 x，静止时对齐。
- **结论：** 立即采用该策略（它只是对现有部件的配置）；对相位扫描测试台做 spike。

### 8. 滚动物理  — **立即采用，解析式**
- **iOS：** `UIScrollView.DecelerationRate.normal = 0.998` 每毫秒；闭式 `x(t) = x0 + v0·(r^t − 1)/ln r`，停止时间在 `|v|<ε` 处；橡皮筋 `c = 0.55`（[WWDC18 803](https://developer.apple.com/videos/play/wwdc2018/803/)）[recall]。Android：`OverScroller` 样条甩动（摩擦力 ≈ 0.015，拐点 0.35）以及 Compose 的 `splineBasedDecay` [recall]。两者对*时间*都是解析式的，所以甩动与帧率无关且可精确重设目标：非常适合 track。
- **吸附/定位技巧（Apple）：** 用衰减投影出落点，根据*投影*选择吸附目标，然后运行一个从当前 `(x, v)` 到该目标的弹簧动画；用户会觉得「它知道我要去哪」。
- **macOS 触控板：** 惯性阶段以事件形式从 OS 到达（[PLAN §4.9](../PLAN.zh-CN.md)）；不要重新模拟。按 §3 的规则重采样，仅对编程式滚动和非 Apple 平台保留自己的衰减。
- **结论：** 立即采用；实现为另一种 track 类型 `Decay{v0, rate}`，使用相同的重设目标/呈现 API。

### 9. 高刷新率下 UI 的运动模糊  — **默认跳过；为甩动做 spike**
- **物理：** 在保持型显示器上，感知到的模糊 ≈ 追踪速度 × 持续时间；1 ms ⇒ 每 1000 px/s 对应 1 px（[Blur Busters](https://blurbusters.com/blur-busters-law-amazing-journey-to-future-1000hz-displays-with-blurfree-sample-and-hold/) [recall]）。120 Hz 的保持模糊是 60 Hz 的一半，每帧位移也减半，因此频闪/「幻象阵列」式的步进在中等速度下消失。
- **UI 需要合成模糊吗？** Apple 的 UI 对普通运动不使用它 [recall]。当每帧位移超过大约 4–8 px *(est.)* 时它才有帮助，例如猛烈甩动一个文本列表；而 Kit 的规则已经禁止对常驻元素使用模糊（3–4 px 的失焦模糊只用于原地进入/退出）。方向性的快门模糊与失焦模糊是两回事，但 Kit 应当决定它是否冲突。
- **Rune 的优势：** 速度是精确的，所以模糊长度 `= v · shutter`（180° ≈ 半帧）计算起来毫无成本。实现为沿 `x(t_present ± shutter/2)` 对某个层/精灵做 N 次实例化采样（解析式，无速度缓冲区，无重投影），仅在 `|v|·period > threshold` 时应用；形态与 FLIP 插值相同，只是在时间上。
- **成本/风险：** 层的填充量 ×N；文字可读性；与 Kit 的清晰度规则冲突。**结论：** 静止和常规速度下跳过，作为仅限甩动的效果（可选启用的 token）做 spike，并用盲测 A/B 检验。

### 10. 布局动画：FLIP、Motion 投影、共享元素  — **采用 rect 空间 FLIP；对文本重排 FLIP 做 spike**
- **已有成果：** FLIP（Paul Lewis，2015：First-Last-Invert-Play）[recall]；Motion/Framer Motion 的布局投影（Matt Perry）：投影树测量新旧盒子，对变换差量做动画，并对子元素、border-radius 和 box-shadow 做**缩放校正**，使缩放不会让它们变形（[Motion layout docs](https://motion.dev/docs/react-layout-animations)；内部原理见 Perry 的 "Inside Framer Motion's layout animations"）[recall]；SwiftUI 的 `matchedGeometryEffect`；Compose 的 `SharedTransitionLayout`（1.7，2024）；CSS View Transitions（浏览器给新旧状态做快照并让一对快照互相变形）[recall]。
- **Rune 为什么不同：** FLIP 和投影之所以存在，是因为 DOM 布局昂贵，而变换是唯一便宜的可动画属性。Rune 只对最终几何做一次布局，并对每个节点的*边*做动画（PLAN §4.9），按呈现尺寸绘制，所以没有什么需要缩放校正。保持这一点。Motion 中值得借鉴的另外两点：
  1. **把呈现的 rect 读作「first」**，而不是上一次的目标，这样打断布局动画时会从当前位置继续（Motion 称之为 latest-snapshot；与 Kit 的重设目标规则一致）。
  2. **共享元素位移用单一进度**（Kit 规则 12）：每个元素用一个值在源→目标 rect 之间插值；绝不分别用弹簧驱动相机和元素。
- **Spike：用于文本重排的单词/字形级 FLIP。** 容器改变尺寸、段落重新换行时，SwiftUI/CSS 会让行突然对齐。因为文本内容是稳定的，每个字符簇都有完美的标识（它的字符索引）。Parley 给出新旧字符簇的 rect，因此每个单词的 track 在 rect 空间里从旧位置运行到新位置，可见裁剪之外的字形通过软遮罩淡出。手工做不现实（到处是标识记账）；用生成的逐 run track 表则很简单。据我所知没有主流先例，所以这是手感上的差异化。风险：单词在飞行途中互相穿越（单调路径规则：行按阅读顺序重排，所以通常没问题）、长文本上的开销（按可见行数/单词数封顶）、移动过程中的连字/整形（移动 *run*，不移动字形）。
- **结论：** rect 空间 FLIP 采用（已在计划中）；文本重排 FLIP 做 spike。

### 11. 脏/空闲的正确性与显示节奏细节  — **立即采用**
- ProMotion/VRR：运动期间请求显示器的最大速率，所有 track 稳定后降到空闲且零唤醒（PLAN §6b）。`CAMetalDisplayLink`（iOS 17 / macOS 14）提供目标呈现时间戳和延迟偏好 [recall]。用 OS 来定节奏，绝不用基于 sleep 的循环：Kit 自己的 HUD 经验（不要每帧调整窗口大小、`TimelineView` 空闲暂停）适用。
- **结论：** 立即采用（成本低，已在计划中）。

### 12. 通过比较自动调节手感  — **以后再说**

Kit 的选择器（带 Bradley–Terry 停止规则的盲测 A/B）可以推广：让智能体为一个交互扫描 3–5 个时长/bounce 取值，请 Kit 用 ← / → 选择，并更新预设 JSON。这样每个参数只需 10 次比较，就把 *Kit 的感知*放进循环，取代对弹簧动画与缓动的猜测。成本：`mk tune` 中的 UI。结论：以后再说，等预设存在之后。

---

## 借鉴
- Android `InputConsumer` 重采样常量（5 / 2 / 20 / 8 ms），以及带 100 ms 窗口和 40 ms 停止规则的 `VelocityTracker` impulse 模型。
- Apple 的 hitch-time-ratio 阈值（5 / 10 ms/s），以及提交 vs 渲染的卡顿拆分。
- Perfetto FrameTimeline 的卡顿分类（deadline missed、buffer stuffing、prediction error）。
- Chrome 对滚动卡顿的「输入到帧交付一致」框架。
- M3 Expressive 的空间 vs 效果弹簧类别。
- Motion 的「把呈现 rect 测量为 First」，用于被打断的布局动画。
- WWDC18 用于吸附和甩动的「先投影再弹簧」模式。

## 避免
- 用挂钟「现在」或帧数/累积 dt 来对动画采样（误差会累积并掩盖卡顿）。
- 通过缩放子元素来伪造尺寸动画（会让文字、圆角、阴影变形）。
- 慢速运动时把文字取整到整数设备像素（爬行），或之后永远保持小数位置（闪烁、发糊）。
- 默认对滚动内容做预测（方向反转时过冲，手感「发飘」）。
- 在没有核对原始 PDF 的情况下引用 1 ms / 10 ms 的延迟数字（这里没读到）。
- 对常驻元素使用合成运动模糊（违反 Kit 的规则 11/常驻元素）。
- 把平均 fps 或「没有丢帧」当作流畅度门禁。

## 对 Rune 的建议
1. 先构建按呈现时刻采样和 trace 字段（§1、§2）；其他一切都以它们为度量基准。
2. 把输入放到渲染线程上，做晚锁存和 Android 式重采样（§3）；加入 impulse + LSQ2 估计器以及手势语料测试台（§4）。
3. 加入 track 类别（Spatial/Effect/Decay）、解析式稳定时间，以及经过模糊测试的打断测试（§5、§6、§8）。
4. 把文字策略编码为默认值，外加相位扫描测试台（§7）。
5. Spike，按顺序：文本重排 FLIP（§10）、仅限甩动的模糊（§9）、带上限的拖动预测（§3d）、`mk tune` 中的 A/B 选择器（§12）。

**被否决的：** CA 式的加性动画模型（等价于精确重设目标，但更难推理和 lint）；平均 fps 门禁；Motion 式的变换/缩放校正投影（解决的是 Rune 没有的 DOM 问题）；常开的运动模糊（与 Kit 的规则冲突，在 120 Hz 下收益很小）；依赖 OS 合成器对文字做对齐。

## 开放问题
- Ng/Jota 中确切的毫秒数字（用抓取工具读不了 PDF；在本地运行 `pdftotext` 或直接阅读）。
- 在 macOS ProMotion 上，`maximumDrawableCount = 2` 与 3 相比，Metal/wgpu 会增加多少显示延迟？`presentAfterMinimumDuration`/`CAMetalDisplayLink` 能消除它吗？需要专用硬件上的 spike（不是开发者桌上的显示器）。
- GPUI 字形图集在 x 和 y 上的子像素相位数（复用前先读 `platform.rs`）。
- iOS 是否向 UIKit 主线程交付之外的 Rust 渲染线程暴露足够多的触摸样本时间戳（合并的触摸通过主 run loop 到达）；见 [11](11-platform-shells.zh-CN.md)。
- Apple 的 hitch 阈值和 Material 3 Expressive 的弹簧 token 是凭记忆回忆的，没有重新阅读；成为策略之前需要确认。
- 考虑到规则 11 和「常驻元素绝不模糊」规则，Kit 到底需要方向性（快门）模糊吗？
