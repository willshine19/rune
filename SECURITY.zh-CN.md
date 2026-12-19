# 安全策略

> 本文为 [SECURITY.md](SECURITY.md) 的中文翻译，内容以英文原文为准。

## 重要

由于数量庞大且信噪比低，我们不接受 AI 生成的安全报告，也不接受自动化扫描器直接倾倒的报告。提交 AI 生成或自动化扫描器倾倒的报告将被自动移出本项目。

## 受支持的版本

Rune 仍处于预发布阶段。下游应用固定到仅允许快进（fast-forward-only）的 `dev` 分支上的提交，该分支永远不会被改写。

| 分支 / 目标 | 是否支持 | 说明 |
| --- | --- | --- |
| `dev`（`HEAD`） | 是 | 安全修复在 `dev` `HEAD` 上验证并合入。 |
| 较旧的 `dev` 提交 | 否 | 报告前请先在 `dev` `HEAD` 上重新验证；下游应用会升级其固定的修订版。 |

## 威胁模型与范围

Rune 是客户端 Rust GPU UI 框架（`crates/rune*`）及开发者 CLI（`crates/rune-cli`）。它运行在宿主应用的进程权限边界之内，而不是多租户沙箱。

### 范围内

- **内存安全与健全性（soundness）：** Rune crate（`crates/rune*`）或 vendored 补丁（`vendor/*.patch`）中的未定义行为、越界内存访问或健全性漏洞。
- **不受信任的输入、资源限制与更新验证：** `rune-image`、`rune-preview`、`rune-edit`、`rune-transfer` 和 `rune-update` 中，对不受信任输入的边界或资源限制绕过（`ImageLimits`、`SvgLimits`、wire frame 上限），或解析器 / 清理器（sanitizer）绕过（Ed25519 签名验证、`tar_zst` 路径穿越防护、二进制 delta 边界和 Authenticode 验证）。
- **检查套接字隔离：** `--inspect-socket` 逃出其可选启用的调试 / 工具开关，或绕过其仅限回环地址的绑定约束。
- **CLI 解析与打包：** `rune-cli` 中的命令注入，或清单、XML/plist、归档文件路径穿越漏洞。

### 范围外

| 类别 | 不在范围内的原因 |
| --- | --- |
| 来自本地回环的、可选启用的 `--inspect-socket` 访问 | 开发者或测试工具显式启用调试套接字时，本地回环访问是预期行为。 |
| 本地环境与配置篡改 | 对 `Cargo.toml`、`rune.toml`、环境变量或本地文件有写权限的用户，本就与宿主处于同一权限边界。 |
| 下游应用逻辑 | 由宿主应用代码、自定义处理器或第三方集成引起的漏洞，属于下游项目。 |
| 无法触达的上游 crate 公告 | 无法通过 Rune 已编译的特性或代码路径触达的依赖公告，不属于 Rune 的漏洞。 |

# 报告安全问题

**切勿在公开的 GitHub issue、pull request 或讨论中发布漏洞细节。**

### 首选渠道

请发送邮件至 **[security@anoma.ly](mailto:security@anoma.ly)**，并提供以下信息：

1. **受影响位置：** crate 名称及 `file:line` 引用。
2. **提交 SHA：** 你复现该问题时所用的 `dev` 提交 SHA。
3. **最小化的洁净室（clean-room）复现：** 仅限纯文本步骤或最小代码片段 —— **不要附带二进制文件或压缩包**。
4. **影响概述：** 跨越了哪条安全边界，以及攻击者能达成什么。

### 备用渠道

在仓库启用后，你也可以通过 [GitHub Private Vulnerability Reporting](https://github.com/anomalyco/rune/security/advisories/new) 提交报告。

### 响应时间线

我们的目标是在 **6 个工作日**内首次确认收到，随后在分诊、验证以及修复合入 `dev` 的过程中，协同同步状态更新。
