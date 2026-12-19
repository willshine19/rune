# 滚动帧 CPU

> 本文为 [29-scroll-frame-cpu.md](29-scroll-frame-cpu.md) 的中文翻译，内容以英文原文为准。

测试场景：1,000 行普通列表、一份很长的 Markdown 文档、40 个粘性侧边栏分段，以及一个每 12 帧新增一行的 1,000 行增长时间线。每个场景在虚拟 120 Hz 下驱动 480 个滚轮增量，中途反向，指针始终位于其中。

指标：从滚轮分发到绘制列表构建完成的线程 CPU 中位数；不含 GPU 提交。一次预热，加九组交替的前后对比。构建说明见 `scripts/bench-ui.py`；运行命令为 `python3 scripts/bench-ui.py --frame-cpu --scroll --out target/scroll --runs 9`。

保留的改动：跳过未变化的默认悬停目标，并按样式限制交互查找。“改进”为成对比值的中位数；CPU 列为中位数，单位毫秒。

| Fixture | Before | After | Improvement |
| --- | ---: | ---: | ---: |
| Plain list | 0.401 | 0.306 | 22.1% |
| Markdown | 0.187 | 0.177 | 4.30% |
| Sticky sidebar | 0.333 | 0.276 | 18.9% |
| Growth timeline | 0.473 | 0.416 | 13.2% |

后续提案：
- 保留滚动子树的几何信息，并保守地裁剪分支。
- 只提交并测量发生变化的增长行，保留带键的行结构。
- 为悬停/按下候选建立索引，而不是每帧对所有节点扫描两遍。
