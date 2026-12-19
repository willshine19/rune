# 18. Desktop 时间线动效：DOM 分支学到了什么

> 本文为 [18-desktop-timeline-motion.md](18-desktop-timeline-motion.md) 的中文翻译，内容以英文原文为准。

范围：OpenCode Desktop 会话时间线所在的 `timeline-motion` 分支（PR #57224，head `39eb86d`），服务于会话页面的 Rune 重建。写于 2026-10-22。除非标注为*实测*（该分支的 `.jank` 测试工具）或*代码中尚无*，所有常量均来自源码。裸文件名都位于 `packages/app/src/session/timeline/` 之下。

## 摘要

- 一个弹簧动画 `timeline.growth`，时长 0.32 s、bounce 为 0（`row-growth.ts:6-14 @ 39eb86d`），驱动行的增长、间隙的闭合、Working 的滑动和发送飞行。弹簧是解析式的，重新调参时保持速度（`packages/ui/src/motion/spring.ts:59-91 @ 39eb86d`），但每帧的像素上限使增长依赖帧率。
- 流式边缘仍是一个待定的决策，而“回来时落在底部”*代码中尚无*。

## 1. 流式边缘与逐词显现

四种边缘在同一张表里（`row-growth.ts:31-40 @ 39eb86d`）：

| 边缘 | 遮罩上限 | 下限 | 每帧收缩 | 追赶 | 时长 × | 裁剪 |
|---|---|---|---|---|---|---|
| Feather | 28 px | 18 px | 1.8 px | 1 | 1 | 是 |
| Fast Feather | 12 px | 6 px | 4 px | 2.4 | 0.55 | 是 |
| No Mask, Word Fade | 0 | 0 | 28 px | 1 | 1 | 否 |

遮罩的目标值是 `min(max, max(floor, 1.5 × leftToGrow))`，每帧最多增长 5 px（`row-growth.ts:311-317 @ 39eb86d`）。它的渐变在高度的 0.62 处不透明度为 72%，在 0.28 处为 28%，并取整到整像素，以免未变化的遮罩被重写（`row-growth.ts:586-597 @ 39eb86d`）。

“15 px 遮罩、40 px 拖尾”这两个数字是*实测*均值：Feather 的遮罩为 15.3 px，内容比已显示的高度领先 39.5 px；Fast Feather 为 5.7 和 19.8；No Mask 为 0 和 37.2；Word Fade 为 0 和 34.7。

单词以 180 ms 的 ease-out 淡入（`packages/session-ui/src/components/markdown.css:54-56 @ 39eb86d`）；No Mask 关闭淡入，Word Fade 把它改为 360 ms（`markdown.css:470-480 @ 39eb86d`）。单词之间的错开为 20 ms，积压增多时缩小到 5.5 ms（`packages/session-ui/src/components/markdown-solid.tsx:22-33 @ 39eb86d`）。

按节奏显示的文本，对不足 512 个字符的积压一次全部显示，更大的积压则每 24 ms 分块显示，并对齐到单词或标点边界（`packages/session-ui/src/message/message-content.tsx:118-222 @ 39eb86d`）。实时行还会压住末尾最多 24 个字符的不完整单词（`packages/session-ui/src/timeline/session-timeline-row.tsx:80-95 @ 39eb86d`）。

## 2. 行增长

增长中的行共用一个弹簧，其步长是在它们之间分配的预算（`row-growth.ts:163-339 @ 39eb86d`）。每帧的取量有上限（`row-growth.ts:222-239 @ 39eb86d`）：从 1.875 px 开始，每帧最多以 2.2× 爬升，上限为 11.5 px，长距离时升到 16 px，携带 Working 时为 7.5 px。流式行在接近目标时进一步放慢（36 px 内为 `(0.085 × rem + 0.65) × catchUp`）。

只有爬升部分随 `dt` 缩放，而 `dt` 被钳制在 1/30 s（`row-growth.ts:356 @ 39eb86d`），所以 16 px 的上限是按帧计的。一个 457 px 的气泡在无头 30 fps 下约需 1.5 s，在 60 fps 下约需 0.5 s（*实测*）。朝更近的目标弯折的增长会落在那里，而不会过冲（`row-growth.ts:177-178 @ 39eb86d`）。

增长的汇合在 `settle` 中完成：行调整大小时不做 TanStack 的逐行滚动修正，然后用一次 `pinEnd` 写入守住末端（`virtualizer.tsx:483-540 @ 39eb86d`）。输入框或被移除的行释放出的空间保留在最后一行之下，在 120 ms 没有增长之后，按同一个弹簧闭合（`row-growth.ts:359-366 @ 39eb86d`）。流式行绝不会缩到比它已显示的内容更小（`virtualizer.tsx:709-719 @ 39eb86d`）。

## 3. 发送飞行

在 `send-flight.ts @ 39eb86d` 中，只克隆输入框的可见行，并用 `clip-path` 裁剪（第 38-58 行）。气泡挂载时，一个克隆在 `growthSpring` 上飞行，`dt` 上限为 1/60（第 189 行）。测量阶段每帧都重新读取实时气泡的矩形，因此随着前面的气泡落定，飞行会重新定向（第 175-180 行）。克隆按宽度等比缩放，并通过从输入框已滚动到的位置起的 `clip-path` inset 显现其高度（第 200-209 行）。如果两者的换行相差超过 2 px（第 166 行），输入框文本在 p = 0.25 时消失，克隆在 p = 0.1-0.4 之间淡入；否则它们分别在 0.4 和 0.5 时完成（第 210-213 行）。

## 4. Working 尾行

Working 是活跃轮次末尾自己的一个 36 px `Activity` 行（`message-timeline.tsx:229-250 @ 39eb86d`），位于 82 px 的预留尾部之内（`virtualizer.tsx:50-52 @ 39eb86d`）。轮次结束时，它用 0.34 s 交接：模糊到 6 px 并缩放到 0.5，同时复制按钮从缩放 0.6 变清晰（`row-growth.ts:53-102 @ 39eb86d`、`virtualizer.tsx:937-995 @ 39eb86d`）。

## 5. Steer 提升

以前，准入会增加一个 24 px 的 “Steering” 标签并移动 Working。现在客户端会预测此刻发出的 steer 将得到的状态（`packages/client/src/solid/data.ts:294-305,1491-1494 @ 39eb86d`），刚发出的气泡就位于准入将会放置它的地方（`controller.tsx:89-114 @ 39eb86d`）。提升时，Working 在增长弹簧上滑动，它留下的间隙按比例缩小（`virtualizer.tsx:775-847 @ 39eb86d`）。滑动途中缩小的行会加入滑动，除非它已经越过 75%（`virtualizer.tsx:736-752 @ 39eb86d`）。

## 6. 宽度变化的缓动

`holdLandingWidth` 在侧边面板开始移动时就给行最终落定的宽度，让文本只换一次行（`packages/app/src/shell/panel-motion.ts:151-200 @ 39eb86d`）。高度要等宽度稳定 120 ms 后才变化，然后增长中的行缓动到新高度；在 400 ms 内，流式行可以缩小（`virtualizer.tsx:672-693 @ 39eb86d`）。

## 7. Pretext 的子行测量

行在可能的情况下用 `@chenglou/pretext` 测量。流式输出时，会测量最后一行的填充程度（`packages/session-ui/src/timeline/text-layout.ts:156-170 @ 39eb86d`），目标高度最多滞后 0.52（一行）或 0.82 个行高，随着该行被填满而减少，并取整到 1/64（`packages/session-ui/src/timeline/markdown-layout.ts:168-180 @ 39eb86d`）。新一行的高度随它被填满而到来。被跟随的行使用这个 `streamHeight`（`virtualizer.tsx:466 @ 39eb86d`）。

## 8. 1/64 px 网格

高度和偏移被取整到 1/64 px（`row-growth.ts:16 @ 39eb86d`、`virtualizer.tsx:46-48 @ 39eb86d`）。Chromium 把 `scrollTop` 取整到整像素，所以 `writeScroll` 写入向下取整的值，把余量画成一个 `translate`，并把提交推迟到增长稳定下来之后（`virtualizer.tsx:569-636 @ 39eb86d`）。亚像素反转的次数从 3163 降到了 0（PR 正文）。

## 9. 跟随与回来

跟随需要：已固定在底部、已完成冷挂载、没有触摸、也没有减弱动效（`virtualizer.tsx:769-771 @ 39eb86d`）。失去跟随时，每一次增长都直接落定（`virtualizer.tsx:1137-1145 @ 39eb86d`）。冷打开保持隐藏，直到字体加载完成且底部已固定（`virtualizer.tsx:1421-1445 @ 39eb86d`）。

较新的需求*代码中尚无*：回到某个会话、标签页或窗口时，首帧就绘制底部，没有动画滚动，离开期间到达的内容不再流式或增长，也不记住位置。在可见且处于跟随状态时，距离超过大约一个视口的目标应当直接切换而不是滑动。如今，后台标签页会暂停 rAF，回来的第一帧把 `dt` 钳制到 0.1 s（`packages/ui/src/motion/loop.ts:61 @ 39eb86d`），增长又把它钳制到 1/30，积压按每帧上限做动画。按节奏显示的文本不会一次刷出。

## DOM 里最难的是什么

- **读与写。** 每帧的工作都经过 `frameLoop.addMeasured`，它会在任何写入之前运行所有读取（`loop.ts:68-99,136 @ 39eb86d`）。写入之后多出一次游离的矩形读取，就会强制布局。
- **每帧的上限。** 无头的 30 fps 看起来比 60 fps 慢约 2 倍。
- **动画中途的重排**，用落定宽度和宽度保持来处理。
- **未知的高度。** TanStack 不缓存与其估计值相等的测量结果，这曾造成循环（`virtualizer.tsx:1069-1070 @ 39eb86d`）；pretext 避免了 DOM 测量。
- **主线程停顿。** SSE 现在在 rAF 上刷新（提交 `31c63cef78`）；打开会话时仍有约 170 ms 的渲染任务。
- **遮罩与 clip-path。** 写入已取整并去重；绘制开销从未测量。

## Rune 应当保证什么

1. 弹簧按时间求值，速度上限按每秒计，这样 30 fps 和 120 Hz 给出相同的曲线。
2. 重新定向时保持位置和速度（`spring.ts:85-86 @ 39eb86d`）。
3. 同步的文本测量，包括最后一行的填充程度。
4. 先测量阶段、后修改阶段，由 API 强制保证。
5. 小数滚动偏移和只换行一次的宽度动画。
6. 不出现一帧消失；离开的节点原地淡出。
7. 全局的减弱动效模式，保留 0.11-0.2 s 的不透明度淡入淡出。
8. 用于恢复的 settle-all，在首帧之前让每个轨道落定，并刷出按节奏显示的文本。
