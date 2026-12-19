# 08. 用 Subsecond 对独立 Rust 程序做热补丁

> 本文为 [08-spike-hot-patch.md](08-spike-hot-patch.md) 的中文翻译，内容以英文原文为准。

这是 [`PLAN.md`](../PLAN.zh-CN.md) 中的 spike S1。正式集成现已位于 [`crates/rune/src/hot.rs`](../crates/rune/src/hot.rs)，由可选启用的 `hot` feature 控制，由 `rune dev`（`crates/rune-cli`）和 `scripts/rune-dev` 驱动。

## 摘要

- **独立 Rust 程序的热补丁无需 Dioxus UI 即可工作。** 在一台 Apple M2 Max 工作机上，`dioxus_devtools::connect_subsecond()` 加 `subsecond::HotFn::current(f).call(args)` 对一个普通 Rust 循环连续做了十次编辑的热补丁，期间 PID、堆分配和由 `main` 持有的状态都得以保留。
- **延迟：** 保存 → 首次出现新输出，中位数 **989 ms**，p95 **1,150 ms**（范围 712–1,150 ms；保存 → 补丁应用的中位数为 **826 ms**，`dx` 编译/打补丁的中位数为 **687 ms**）；相比之下，增量 `cargo build` 为 **1.85 s**，产物全冷时为 **71.3 s**。
- **`hot.rs` 堵上的分发与状态陷阱：**
  - 单引用闭包捕获（`subsecond::call(|| render(&state))`）在 Subsecond 0.7.10 中会悄悄运行旧代码，因为指针大小的闭包走了 `call_as_ptr` 跳转表查找；显式的 `HotFn::current` 函数指针边界可避免这一点。
  - 缓存的 `Box<dyn Trait>` 对象仍持有旧 vtable，tip crate 的静态变量和线程局部变量会在打补丁时重置，Subsecond 自身也不会拒绝结构体布局或签名的改动。Rune 的编辑守卫把热补丁限制在函数体内，遇到结构体、签名、import、常量、trait 实现或 `setup` 的改动则重启。
- **平台范围：** 受代码签名规则限制，Subsecond 0.7.10 不支持真机 iOS，因此桌面端使用 `hot`，真机 iOS 仍计划采用分进程开发模式（`PLAN.md` §5）。

## 延迟样本（10 次函数体编辑，后台优先级的 M2 Max 工作机）

| 指标 | 中位数 | p95（10 次取最大） | 范围 |
|---|---:|---:|---:|
| `dx` CLI 报告的编译 + 链接 | 686.5 ms | 962.0 ms | 523–962 ms |
| 保存 → 补丁回调已应用 | 825.8 ms | 1,099.7 ms | 663–1,100 ms |
| 保存 → 首次出现已打补丁的输出 | 989.0 ms | 1,150.1 ms | 712–1,150 ms |

## 兼容性矩阵

| Edit | Result |
|---|---|
| 自由函数 / 固有函数体、闭包体、已有的泛型单态化 | 补丁干净利落；`main` 持有的状态得以保留 |
| 状态中缓存的 `Box<dyn Trait>` | 保留旧 vtable；事件处理器必须在补丁之间重建 |
| 修改 `HotFn` 边界签名或给 `AppState` 添加字段 | 不安全 / 被跳转表忽略；被守卫判为**需要重启** |
| tip crate 的 `AtomicU64` 静态变量或 `thread_local!` | 打补丁时重置为初始值；持久状态请放在 `AppSpec::init` 中 |
