# 16. 面向智能体的原生 UI 与生成式 UI：Rune 该借鉴什么

> 本文为 [16-research-agent-generative-ui.md](16-research-agent-generative-ui.md) 的中文翻译，内容以英文原文为准。

范围：LLM 在运行时生成 UI、智能体如何感知和操作 UI、节省 token 的 UI 表示、LLM 为 UI 框架生成代码时的失败模式、自验证循环、受设计系统约束的生成。今天是 2026-10-21。每一项都标注了证据质量：**[read]** = 本次会话中我读过一手来源；**[recall]** = 凭记忆回忆论文/文章，本次未重新核实，数字视为近似值。

## 摘要

- 每个严肃的生成式 UI 系统都收敛到同一种形态：**封闭的组件目录、按 id 互相引用的扁平元素列表（邻接表）、独立的数据模型，以及流式的补丁/消息协议。** Google 的 A2UI、Vercel 的 json-render 和 Airbnb 式的服务端驱动 UI 都长这样。Rune 的命令通道（树 diff + 目标 + 文本 run）已经是同样的形态，只是低了一层。把它暴露出来，不要再造第二套系统。
- 存在两种安全模型：**针对受信任目录的声明式数据**（A2UI、json-render：不运行任何代码）和**沙箱化代码**（MCP Apps / OpenAI Apps SDK：锁定 iframe 中的 HTML）。对追求原生手感的渲染器来说，只有声明式才能获得真正的弹簧动画、原生文本和无障碍。代码只在单独的、能力受限的进程（WASM）里运行，那是以后的事。
- 模型现在很擅长这类任务，但在*新框架 API* 上还做不到一次写对。失败证据指向空间/结构性错误（缺元素、尺寸或位置错误）和 Rust 严格的类型/trait 语义。两者用同一个办法解决：一个小而封闭的词汇表、一个约束解码器的 schema，以及一个返回修复建议的校验器。
- 智能体操作 UI 的最佳方式是**语义树加截图**，两者共用元素 id（set-of-marks 风格）。Rune 自己持有这棵树，因此可以输出一种紧凑、id 稳定、可 diff 的文本形式，这是任何 Web 或原生框架都做不到的。
- 最大的突破口不是「LLM 在运行时生成 UI」，而是**「智能体的设计期循环本身是一等产品」：** 场景 → 渲染 → 评审 → 补丁，附带精确的 lint 结果，这样一次写对靠的是循环而不是提示词。

## 发现（大致按对 Rune 的价值排序）

### 1. 目录 + 扁平元素列表 + 数据模型 + 流式消息（A2UI）  → **立即采用（作为 Rune 自己的「Surface」协议，兼容 A2UI）**
- 来源：[A2UI v0.9.1 spec](https://a2ui.org/specification/v0.9.1-a2ui/)、[v1.0 candidate](https://github.com/a2ui-project/a2ui/blob/main/specification/v1_0/docs/a2ui_protocol.md)（2026 年 6 月）、[Google launch post](https://developers.googleblog.com/introducing-a2ui-an-open-project-for-agent-driven-interfaces/)（2025 年 12 月）。**[read]**
- 它做什么：四种消息（`createSurface`、`updateComponents`、`updateDataModel`、`deleteSurface`）。组件是带 `id` 和子 id 引用的扁平列表，因此模型可以按任意顺序输出，客户端渐进渲染（缺失的子节点用占位符）。属性绑定到 JSON-Pointer 数据模型，或绑定到目录中声明的函数（`formatCurrency`、`pluralize`、`required`……）。目录是 JSON Schema 文档，带一个可选的 `instructions` markdown 字段，会喂给模型。用户操作以 `action` 消息回传；`sendDataModel` 会在每次回传时附带 surface 的状态。
- Rune 的用法：把 Rune 的运行时 UI surface 定义成 A2UI 形态（扁平元素、id、数据模型、补丁消息），**以 Rune 设计系统作为目录**（Stack、Text、Button、List、Sheet、Glass……）。把 `updateComponents` 映射到现有的带 key 的 `El` 树 diff 上，这样保持标识的进入/退出和弹簧动画就是现成的：模型用相同 id 重新发送一个 props 有变化的组件，得到的是被重新设定目标的弹簧动画，而不是突然跳变。A2UI 没有动效词汇；Rune 的目录加入 `transition` 和 `layout` token（有名字，来自主题），绝不使用原始时长。
- 成本/风险：低。它是 JSON，而 Rune 本来就需要一条可序列化的通道。风险是规范变动（v0.8→0.9→1.0 在 6 个月里把所有东西都改了名），所以要保留一层适配器，不要把 A2UI 当作内部格式。
- 结论：**立即采用。** 先设计内部线路格式（见 §Recommendations），再做 A2UI 适配器。

### 2. 把解码约束在目录 schema 上（XGrammar 与结构化输出）  → **立即采用**
- 来源：[XGrammar, MLSys'25](https://arxiv.org/abs/2411.15100)：CFG 约束解码最高快 100 倍，端到端服务中开销接近于零。**[read]** 服务商侧的结构化输出（OpenAI/Anthropic/Gemini 的 JSON-schema 模式）**[recall]**。
- 它做什么：模型无法输出未知组件、拼错的 prop，或集合之外的枚举值。语法错误在构造上就降为零。
- Rune 的用法：**从 Rust 组件定义生成**目录的 JSON Schema（单一事实来源，`rune schema` 命令），发布给服务商的结构化输出模式，并让同一份 schema 充当运行时校验器。用按 `component` 区分的 `oneOf`，props 设 `additionalProperties: false`，每个主题 token（间距、颜色角色、弹簧名）都用枚举。保持 schema 小：结构化输出模式会限制 schema 的大小和深度，大的 `oneOf` 联合类型会拖慢编译（估计：组件变体控制在约 50 个以内，深度控制在约 5 层以内）。
- 成本/风险：低。约束解码解决的是语法和词汇，不是布局质量或语义；仍然需要 lint 循环（§6）。
- 结论：**立即采用。**

### 3. 语义树作为智能体的眼睛，id 与截图共用（set-of-marks）  → **立即采用**
- 来源：Set-of-Mark prompting（Yang 等，2023）**[recall]**；UGround（[arXiv 2410.05243](https://arxiv.org/html/2410.05243v3)）：纯视觉定位比此前的模型最高高出 20 个百分点，即纯像素智能体是可行的 **[read snippet]**；[ScreenSpot-Pro](https://www.alphaxiv.org/abs/2504.07981) 表明高分辨率专业 UI 仍是像素定位的薄弱处 **[read snippet]**；一个 2026 年以过程为中心的基准测试评估了 Screenshot、Screenshot+a11y-tree 与 SoM 三种输入（[ACL Findings 2026](https://aclanthology.org/2026.findings-acl.750.pdf)）。OSWorld-Verified 已超过 72.36% 的人类基线；聚合站点列出的领先者约为 85%（[benchlm](https://benchlm.ai/benchmarks/osworld-verified)，数字未经核实，仅供参考）。
- 它做什么：两条通道互为冗余。树提供精确、便宜、可脚本化的目标，但看不到自绘 UI（GPUI/Flutter canvas 这类 GPU UI 的树是空的，这正是智能体被迫退回像素的原因）。截图什么都能看到，但定位不精确，而且每帧要花很多 token。标记（画在截图上的编号框，文本树里用同样的编号）把两者结合起来。
- Rune 的用法：因为无障碍树*就是*渲染树（tenet 3），Rune 可以保证**所有可见的交互节点 100% 在树里，带 rect、role、label、state、源码 `file:line`**，并渲染一张**带标记的截图**（`mk snap --marks`），每个标记 id = 节点 id。智能体说 `tap n17`，而不是坐标。通过检查器注入输入，而不是合成 OS 事件，这样对节点的点击既精确又带时间戳。
- 成本/风险：低；标记浮层是调试通道里的一个绘制 pass。真正的风险是 label 的质量：模型只能使用作者写下的内容，所以要让每个交互控件都必须有 `label`（编译或 lint 报错并附修复建议）。
- 结论：**立即采用。**

### 4. 节省 token 的树文本格式（紧凑、id 稳定、可 diff）  → **立即采用，需度量**
- 来源：浏览器智能体的实践（Playwright MCP 快照、browser-use、Stagehand）都收敛到「把裁剪后的 a11y 树输出为带 ref id 的缩进文本」，而 [the GUI-agents paper list](https://github.com/OSU-NLP-Group/GUI-Agents-Paper-List) 在跟踪把 a11y 树线性化为紧凑形式的工作，因为原始树既昂贵又嘈杂 **[read snippet]**。
- 它做什么：原始 DOM/AX 转储每页高达数万 token；裁剪后的 role+name+ref 大纲大约小 5-20 倍（凭经验估计，本次没有做基准测试）。
- Rune 的用法，一个具体格式：
  ```
  window "Inbox" 390x844
    list key=threads  (scroll y=0/2310)
      row n17 key=thread:42 "Ana: lunch?" [selected] 358x64 @16,120  <ThreadRow src=inbox.rs:88>
        text n18 "Ana" ; text n19 "lunch?" ; button n20 "Archive"
  ```
  规则：只包含语义节点且可见的节点；折叠纯布局包装；id 由 key 派生（跨帧稳定，因此 `tap n17` 在重新渲染后依然有效）；布局 rect 可选（`--rects`）；**diff 模式**只返回自帧 id N 以来变化的节点（通道本来就携带树 diff；把同一份 diff 以文本形式暴露出来）。每个检查器回复都带一个 token 计数器，让大小成为被跟踪的指标。
- 成本/风险：实现很简单；难点在于决定什么算「语义」并保持稳定。为每个场景的文本树加一个 golden 测试：它同时是一个便宜、确定性的 UI 回归测试，比像素测试稳定得多。
- 结论：**立即采用。**

### 5. 自验证循环：渲染、lint、评审、补丁  → **立即采用（这就是产品）**
- 来源：Google 的 Generative UI 论文用**后处理器做错误报告和页面分析**，并指出 JS/CSS/HTML 错误偶尔仍会出现（[arXiv 2604.09577](https://arxiv.org/abs/2604.09577)），另有提示词消融：完整提示词 ELO 1553，最简 1496，去掉「philosophy」后 1451，所以指令比不带示例的简短更重要 **[read]**。DesignBench（[arXiv 2506.06251](https://arxiv.org/abs/2506.06251)）把任务分成生成、编辑和修复，发现各框架有各自的局限，生成任务的失败主要是空间/结构性错误（「元素尺寸错误」「元素缺失」）**[read abstract+snippet]**。Design2Code（484 个真实页面，[Si et al. 2024](https://salt-nlp.github.io/Design2Code/)）：遗漏元素和布局扭曲是主要的视觉失败；文字和颜色容易 **[recall]**。
- 它做什么：失败是*空间和结构性*的，这恰好是精确的布局 lint 不需要视觉模型就能捕获的。模型做视觉评审是第二道，不是第一道。
- Rune 的用法：PLAN §6 的工具已经具备这些。把它做成智能体每次编辑后运行的一条命令：`rune check <scene>` = 编译 + 渲染场景 + 内部布局 linter（溢出、重叠、点击目标 < 44、偏离网格、对比度）+ 对一段脚本化交互运行内部动效 linter + 与 golden 比对树 diff，然后把**发现的问题输出为带源码位置的修复建议**（「`Row`（inbox.rs:88）宽 312 pt，而父级只有 290 pt；设置 `.fill()` 或包进 `Scroll`」）。只有 lint 通过或智能体要求时才返回带标记的截图。一个结构化结果，文本很小，热重载速度（<1 s）。这就是把一次尝试变成数秒内的第二次尝试的方法。
- 成本/风险：工程量中等，但所有部件都已在计划里。风险：发现的问题必须精确；嘈杂的 linter 会教会智能体忽略它。
- 结论：**立即采用。**

### 6. 受设计系统约束的生成（用 token，不用具体值）  → **立即采用**
- 来源：A2UI 目录的 `instructions` + `theme`（[spec](https://a2ui.org/specification/v0.9.1-a2ui/)）；json-render 的 `defineCatalog`（用 Zod 描述 props）和自动生成系统提示词的 `catalog.prompt()`（[repo](https://github.com/vercel-labs/json-render)，18.8k stars，Apache-2.0；带 `@json-render/mcp` 包以及 Ink/RN/Remotion/PDF 渲染器）**[read]**。Google 的论文把「一致的样式」作为一个选项加入（[arXiv 2604.09577 §2.1](https://arxiv.org/html/2604.09577)）**[read]**。
- 它做什么：模型选择 `spacing: "md"`、`color: "text.secondary"`、`motion: "snappy"`，而不是 `13px`、`#8E8E93`、`0.35s ease`。偏离调色板的颜色、偏离网格的间距或未指定的曲线都无从表达。这也使输出自动与应用主题保持一致（tenet 5）。
- Rune 的用法：目录的 prop 类型**只用主题 token 的枚举**，外加少量带单位的数值范围。生成通道里没有原始十六进制颜色、没有原始时长、没有自由形式的样式对象（它们在受信任的应用通道里仍然可用）。从目录生成提示词（`rune prompt` 输出目录 + 规则 + 3 个场景作为 few-shot），这样文档和校验器不会漂移。
- 成本/风险：目录要有足够的表达力，不让模型撞墙；应当规划一个逃生口组件（带受限矢量 DSL 的 `Canvas`），而不是放宽主目录。
- 结论：**立即采用。**

### 7. 生成式 UI 的质量与延迟包络（Google）  → **校准预期；以后再说**
- 来源：[Google Research blog](https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/)（2025 年 11 月）、[paper](https://arxiv.org/abs/2604.09577)。**[read]**
- 数字：LMArena 提示词，人类两两偏好：Generative UI 胜过 markdown 82.8%，胜过排名第一的搜索结果 90%，输给人类专家做的网站（胜率 35-43%，取决于修订版本；论文各版本不一致：v1 写 35.3%，PDF 写 43%）。ELO 约 1736，专家 1800，markdown 1438。能力是*涌现*的：最新的模型生成错误少得多。**生成需要「一两分钟」；流式输出让交互前时间减半。** 输出是一整页 HTML 原样渲染，即自由度最大，没有目录。
- Rune 的用法：两点教训。(a) 延迟是问题所在，所以能在部分输出上渐进渲染的协议（A2UI 的扁平列表 + 占位符规则）是必须的，一两分钟的整页做法不值得照搬。(b) 质量由模型驱动且在提升，所以今天稍嫌过于严格的目录设计，是在赌模型将不需要原始 HTML。规划目录时要让它能增长。
- 结论：对作为聊天 surface 的 Rune，**以后再说**；这项研究主要印证了 #1、#2、#6。

### 8. 沙箱化代码通道：MCP Apps 与 OpenAI Apps SDK  → **渲染上跳过；作为交付管线采用**
- 来源：[SEP-1865 MCP Apps, Stable 2026-01-26](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)；[MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview)；[Microsoft Cowork adoption](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/mcp-apps-support)。**[read]** OpenAI Apps SDK（2025 年 10 月）是同样的模式（工具声明一个 UI 模板、沙箱 iframe、宿主桥接）**[recall]**。
- 它是什么：服务器通过 `_meta.ui.resourceUri` 在工具上声明 `ui://` HTML 资源（`text/html;profile=mcp-app`）；宿主把它们渲染在沙箱化的跨源 iframe 中，CSP 由声明的域名构建（默认：无网络），通过 `postMessage` 走 JSON-RPC，模板与数据分离，由宿主居中调度的工具调用需用户同意。已被 Claude、ChatGPT、VS Code、Cowork 采用。
- 对 Rune 的意义：它是智能体 UI 事实上的**分发渠道**：任何承载 Rune 的产品（OpenCode Desktop）只要想展示第三方智能体 UI，就会被要求支持它。但 iframe 里的 HTML 与原生手感恰好相反：没有共享的弹簧动画、文本、无障碍树或玻璃效果。
- Rune 的用法：(a) **任何不受信任的代码通道都原样借用这套安全模型：** 预先声明的模板、没有环境网络、声明的能力、所有宿主调用都是带用户同意的可审计消息。(b) 提供一个 **Rune 原生 MCP Apps profile**：为 Rune surface（A2UI 形态的 JSON）新增一个 `mimeType`，挂在同样的 `ui://` + `_meta.ui` 关联之后。SEP 为将来的扩展保留了其他内容类型。工具保持不变；支持 Rune profile 的宿主原生渲染，其他宿主回退为文本。
- 成本/风险：规范是 Stable，所以可以放心对接；原生 profile 需要宿主采用，所以先拿 OpenCode Desktop 做 spike。
- 结论：**spike**（原生 profile），**跳过**（在 Rune 内渲染 iframe）。

### 9. 生产环境中的服务端驱动 UI（Airbnb Ghost Platform、Lyft、Shopify）  → **借鉴教训**
- 来源：Airbnb「Ghost Platform」系列（2021）、Lyft Bikes and Scooters SDUI（2022-23）、Shopify Mobile SDUI/「Remote UI」**[全部 recall，早于 2023，未重新获取]**。
- 反复出现的教训：(1) **与客户端一起版本化的 section/组件注册表**，因为旧客户端必须忽略或降级未知组件（预先协商能力，如同 A2UI 的 catalogId + 能力交换）；(2) **布局与数据分离**，这样数据刷新不会重发结构；(3) **动作是封闭集合**（navigate、setState、call tool），绝不是脚本；(4) 失败模式是**逃生口蔓延**：「再加一个 prop」就把 schema 变成一门糟糕的编程语言（json-render 的 `$cond/$state/$computed` 已经显示出这条下坡路）；(5) 可调试性需要 spec 检查器（json-render 自带 devtools：spec 树、状态编辑器、动作日志、流日志）。
- Rune 的用法：按组件用 semver 给目录版本化，连接时通告 `catalogId`+版本，定义降级规则（`unknown → Placeholder with label`）。表达式保持在刻意精简的集合内：bind、cond、template，加一份已注册函数列表；除目录里的 `format*` 函数外没有算术。提供一个 `rune surface` 检查器，把收到的消息与生成的树并排显示。
- 结论：**立即采用**（作为设计约束）。

### 10. Rust 代码生成的失败模式 → 针对它们设计 API  → **立即采用**
- 来源：[Rust-SWE-bench, ICSE 2026](https://arxiv.org/abs/2602.22764)：500 个任务，34 个仓库；最好的 ReAct 智能体最高解决 21.2%；两个被点名的瓶颈是**对整个仓库结构的理解，以及遵守 Rust 严格的类型和 trait 语义**；他们的 RustForger（问题复现 + 元编程追踪）达到 28.6% **[read]**。[Microsoft Research on LLMs fixing Rust compile errors](https://www.microsoft.com/en-us/research/wp-content/uploads/2024/08/paper.pdf)（2024）和 [Fortytwo's Strand-Rust-Coder report](https://huggingface.co/blog/Fortytwo-Network/strand-rust-coder-tech-report) 都报告借用检查器违规是基础模型的主要失败 **[read snippets]**。注意：这些是在 2025 年代模型上做的 issue 解决基准测试；我没有找到任何已发表的研究度量*Rust UI 框架*的一次编译通过率。在 Rune 自己跑出评测（见 §Recommendations：「Rune-Bench」）之前，任何关于 Rune 的数字都视为未度量。
- 这意味着：错误来自 (a) 生命周期和借用，(b) 深层泛型/trait 约束，(c) 记错的 API（训练数据早于 Rune；GPUI/Iced/Xilem 的 API 在变，模型会幻觉出 API）。
- Rune 的用法：视图代码在常见路径上应**不需要生命周期、不需要泛型约束、不需要跨闭包的借用**：用 `Copy` 的 id 和句柄、拥有所有权的值、闭包接收传入的 `&mut Model`、没有需要写出名字的 `impl Trait` 返回值、只有一个具体的 `El` 类型（PLAN 的类型擦除调试模式有帮助）。概念种类比 SwiftUI 更少。提供 `llms.txt`，加上**一个在 CI 中编译的示例目录**，宁要许多小而规范的示例也不要大段文字（模型会照抄示例）。用自定义 `#[diagnostic::on_unimplemented]` 和带修复方法的 `compile_error!` 消息，让编译器错误可操作。
- 结论：**立即采用。**

### 11. 两条通道：受信任的 Rust 应用代码 vs 生成的 surface  → **立即采用（架构）**
- 论点：模型可以在*设计期*写 Rust 应用代码（智能体与编译器在循环中），也可以在运行时输出一个 **surface**（没有编译器）。同一个 Rune 渲染器必须同时服务两者。它们在信任、延迟和表达力上不同：

  | 通道 | 谁来写 | 信任 | 到像素的延迟 | 表达力 |
  |---|---|---|---|---|
  | 应用代码（Rust，热重载） | 编码智能体 + 人 | 完全信任 | 约 300 ms 热补丁 | 一切 |
  | Surface（通道上的 A2UI 形态 JSON） | 运行时的模型，或服务器 | **不受信任**：仅限目录、经过校验、能力受限 | 一个 token 块内出现首个局部 | 目录 + 数据绑定 + 封闭动作 |
  | 插件（未来，WASM） | 第三方 | 沙箱化，声明能力 | 编译期 | 受限 |

- Rune 的用法：surface 通道只是又一个向同一条渲染线程通道供料的*生产者*，与应用侧供料的通道相同。每个 surface 有自己的**带资源预算的子树根**（节点数、文本字节数、图片数、弹簧动画数、深度、布局开销），在提交之前强制执行；超出预算就截断并显示可见的占位符，绝不掉帧（§6b「预算保证不丢帧」在运行时的应用）。
- 结论：**立即采用**（决定通道协议的形状：树的生产者可插拔，id 按生产者加命名空间）。

### 12. 模型生成 surface 的运行时安全  → **立即采用（清单），spike（模糊测试）**
- 威胁：被提示词注入的内容渲染出欺骗性 UI（伪造的系统对话框、伪造的「允许」按钮）、资源耗尽（10^6 个节点）、通过图片 URL 或 `openUrl` 外泄数据、动作伪造、布局期炸弹（深层嵌套、巨大文本）。
- Rune 的用法（全部可强制执行，因为 Rune 掌握着像素）：
  - **来源标识外壳：** 每个 surface 都位于视觉上有区分的容器内，模型无法通过样式去掉它（内嵌玻璃边框，可选的「generated」徽标）；surface 不能画到自己的边界之外，也不能盖到应用外壳上（软遮罩，与 no-hard-clip 同一机制）。
  - **封闭动作集合**，由宿主侧策略把关：对 surface 自身模型做 `setState`、向生产者回传 `emit(action)`、`openUrl` 只能经白名单且需用户手势。任何触及应用或网络的操作都要经过**能力授权**（与 MCP Apps 的 `permissions`/同意同一形态）。
  - 每个 surface 有**资源预算 + 截止时间**，在校验时和每一帧都强制执行；图片加载经宿主代理并带域名白名单（MCP Apps 的 `connectDomains/resourceDomains` 模型）。
  - **先校验再原子提交：** 未通过 schema 或预算的补丁整体拒绝，并以结构化错误回报给模型（模型下一轮修正）。不存在应用了一半的 surface。
  - **来自 surface 的输入是数据，绝不是代码：** 除 §9 中那一小组之外没有表达式语言。
  - 用生成的 surface 对校验器 + 布局做模糊测试（属性测试；PLAN 的场景模糊测试适用）。
- 结论：采用这份清单；尽早对校验器模糊测试器做 **spike**。

### 13. 模型输出的原生手感：动效和布局来自目录，不来自模型  → **立即采用**
- 洞察：不能信任模型去调弹簧参数，也不该让它调。目录为每个组件内置来自主题 token 的进入/退出/布局行为（默认 bounce 为 0，基于时长），标识来自 `id`，因此流式出现一张新卡片、重排列表、或模型重写整个 surface，都能正确地产生动画，而不需要模型编写任何动效。渐进渲染成了一项功能：A2UI 式流式 `updateComponents` 插入的节点会在**文本流式输出的同时通过 presence track 淡入/缩放进入**，同级节点到达时布局会以动画过渡。内部动效 linter 的规则（突现、跳变、重排）在 surface 上同样运行，因此可以**证明**流式 surface 从不跳变。
- 具体风险：流式输出会造成*布局抖动*（内容高度逐 token 增长）。策略：预留空间（按组件默认尺寸给骨架占位符），用标准弹簧应用布局边缘 track，绝不对每个 token 做动画；文本用柔和的尾部遮罩增长，而不是每个 token 都让盒子重排（先例：私有 iOS 客户端的流式文本）。
- 结论：**立即采用**，作为一个测试场景：「以 30 tokens/s 流式输出一个含 40 个组件的 surface，内部动效 linter 必须是干净的。」

### 14. Rune-Bench：我们自己的一次写对评测  → **立即采用（小规模）**
- 原因：没有公开基准测试度量 LLM 对一个新的 Rust UI 框架或目录的一次写对率。最接近的有：DesignBench（React/Vue/Angular 的生成/编辑/修复）、Design2Code、WebGen-Bench（端到端 Web 应用，按 UI 测试的通过率；[recall]）、Sketch2Code。要照搬它们的分类法（生成 / 编辑 / 修复；结构性 vs 视觉性错误）。
- Rune 的用法：30-50 个以场景形式给出的任务（spec + fixture + 参考树/golden）：*根据提示词生成*、*编辑*（「让这一行可点击」）、*修复*（给定 lint 失败）。指标：一次编译通过、一次 lint 干净、与参考的树匹配度、到变绿所需的轮数、消耗的 token。每次 API 变更都对每个模型运行。**这把「智能体不会误用的 API」变成了一个数字**，可以像性能计数一样二分定位。
- 结论：**立即采用**（M1 左右的第 1 周）；成本低，每次 API 决策都能回本。

## 借鉴 / 避免

**借鉴**
- A2UI 的扁平元素列表 + id、独立的数据模型、四消息信封、catalogId 协商、目录 `instructions`。
- json-render 的：目录 → 自动生成提示词；SpecStream（流式 JSON 补丁编译成局部 spec）；devtools 面板（spec 树、状态、动作日志、流日志）。
- MCP Apps 的安全模型：预先声明的模板、严格的默认值、声明的能力、可审计的消息、UI 发起的调用需用户同意；以 `ui://` 关联作为交付载体。
- 浏览器智能体的快照实践：缩进的 role/name/ref 文本，ref id 在一次快照内稳定。
- 用 set-of-marks 浮层做像素 + 树的联合定位。
- Google 的「针对常见问题的后处理器」：在向模型展示错误之前先做自动修复 pass（例如钳制、包进 Scroll、补上缺失的 key）。
- DesignBench 的生成/编辑/修复任务划分，用于评测。

**避免**
- 把运行时的整页原始 HTML/代码生成作为默认做法（一两分钟延迟、没有安全性、没有目录、有 JS 错误）。
- schema 中的通用表达式语言（从 `$cond` 滑向糟糕脚本语言的下坡路）。
- 生成通道里的原始样式值（十六进制颜色、px、时长）。
- 把基于坐标的智能体动作作为主要接口；始终优先使用节点 id。
- 把 A2UI（仍是 0.9 → 1.0 candidate，已经改过一次名）作为内部格式。
- 把仅靠截图的验证作为第一道关：慢、费 token、不精确；先用精确的 lint。
- 依赖提示词文本来教会 API；模型的训练数据里不会有 Rune（不像 SwiftUI/React）。经过编译检查的示例胜过文档。

## 对 Rune 的建议

**视图 API（用于 Rust 应用通道），让模型一次写对**
1. 一种具体的树类型（`El`），只用 builder，不用宏 DSL，签名中不出现生命周期或泛型约束。props 通过一小组固定的可链式调用的修饰符提供，名字在语义吻合时与 SwiftUI 保持一致（模型对 SwiftUI 了解很深；复用其词汇：`Stack`/`HStack`/`VStack`、`.padding`、`.frame`、`.animation`），因为**词汇与训练数据对齐是提高一次写对率最便宜的杠杆**。
2. 公开 API 中的颜色、间距、字体、圆角、动效一律用 token，不用数字（原始数字只能通过显式的 `raw_*` 逃生口，并被 lint 标记）。
3. 动态列表必须显式 `.key()`；交互节点必须有 `label`；编译错误文本要明确说出该写什么。
4. 每个组件都注册一个**目录条目**（名字、由 Rust 类型生成的 props schema、文档字符串、2 个场景）。目录的 JSON Schema、`llms.txt` 的相应章节、检查器可查询的名称，以及生成通道的校验器，都由这唯一的注册表生成。
5. 示例目录在 CI 中编译并运行；`rune check` 作为唯一的反馈命令（上面的 §5）。

**线路协议（命令通道，供应用侧、热重载、测试、智能体、生成的 surface 使用）**
- 消息（A2UI 四条消息的超集）：`surface.create{id, catalog, version, budget}`、`surface.patch{id, ops}`（ops：按 id upsert 元素、移除、重排子节点、设置数据路径）、`surface.delete`，外加只有受信任生产者才能发送的更底层的渲染命令（目标、弹簧动画、文本 run）。
- 元素是扁平表 `{id, kind, props, children[]}`；id 按 `producer/surface/local` 加命名空间；props 引用数据路径或主题 token；校验步骤产生带类型的 `Rejection{path, rule, fix}`，回传给生产者（并进入模型的上下文）。
- 回传的事件：`action{surface, element, name, payload}`、`settled{frame}`、`data{surface, model}`（A2UI 的 `sendDataModel`）。
- 同一条流被录制用于回放（已在计划中），同一条流经检查器 socket 传输，同一条流由 `--agent` 文本视图渲染成紧凑树。一个协议，四个消费者。
- 连接时协商：目录 id + semver、预算上限、支持的动效 token、最大协议版本。

**以原生手感在运行时渲染模型生成的 UI**
- Surface 通道 = 仅限声明式目录，经过校验 + 预算 + 来源标识（§12）；受信任的组件提供弹簧动画、文本、无障碍、玻璃效果。A2UI/MCP Apps 适配器位于边缘：A2UI JSON → surface 补丁；为选择启用的宿主提供 Rune MCP Apps profile。
- 不受信任的代码（以后）：WASM 组件，宿主授予能力，输出 surface 补丁，绝不触碰渲染线程；以 MCP Apps 的同意/CSP 模型为模板。不会早于 M-late。

**被否决的方案**
- *为生成的 UI 嵌入 WebView（MCP Apps iframe）：* 获得普遍兼容性，但丢掉 Rune 存在的全部意义。只有在宿主要求时，才作为一个明确独立的「web card」组件允许。
- *让模型在运行时写 Rust 并编译：* 编译要数秒到数分钟，借用检查器的失败率（Rust-SWE-bench：issue 解决率最高 21%），没有安全的沙箱。仅保留给设计期。
- *把 A2UI 整体采用为唯一格式：* 它的组件模型没有动效、没有布局动画、没有把无障碍 label 设为必填字段，而且正处于变动中。是适配器，不是地基。
- *仅靠截图的智能体操作：* 强模型现在能处理（据聚合站点，OSWorld-Verified 已超过人类基线），但它更贵、更嘈杂，并且丢失了树本来免费提供的状态。

## 工作顺序（建议）
1. 定义组件注册表 → JSON Schema + `llms.txt` + 提示词生成器（条目 2、6、10）。
2. 紧凑树文本 + 带标记的截图 + 检查器中稳定的 id（3、4）。
3. `rune check` 单命令验证循环，输出面向修复的发现（5）。
4. 含 30 个场景的 Rune-Bench v0（14）。
5. Surface 通道：补丁协议、校验器、预算、来源标识外壳、模糊测试器；A2UI 适配器（1、11、12）。
6. 在内部动效 linter 下的流式 surface 动效场景（13）。
7. Spike：在 OpenCode Desktop 中做 Rune MCP Apps profile（8）。以后：WASM 插件通道。

## 开放问题
- Rune 的 API 今天对每个模型的一次编译通过 + lint 干净率是多少？在 Rune-Bench 存在之前未知；设定目标（建议生成 ≥80%、编辑在 2 轮内 ≥90%）并持续跟踪。
- 目录能保持多小（估计 30-50 个组件）才不让模型撞墙，又能多大才不至于损害各服务商约束解码的 schema 编译？
- Surface 通道能否共用完全相同的 `El` diff 路径（渲染线程上零额外工作），还是命名空间/预算需要自己的树？大概率共用；用计数分配器来证明。
- 宿主（OpenCode Desktop、Claude、ChatGPT）对原生 surface 的 MCP Apps profile 有兴趣吗？动手构建之前需要先和 OpenCode 谈一谈。
- 文本树 vs 标记：在 Rune 场景上，哪一个的每 token 智能体成功率更高？需要在 Rune-Bench 上用两种智能体配置做 A/B。
- 本笔记的证据缺口：Set-of-Mark、Design2Code 的细节、WebGen-Bench、Sketch2Code、Airbnb/Lyft/Shopify 的 SDUI 细节，以及 OpenAI Apps SDK 都是 **[recall]**，未重新阅读；OSWorld-Verified 排行榜的数字来自聚合站点，可能有误。对外引用前需重新核实。
