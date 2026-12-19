# iOS

> 本文为 [IOS.md](IOS.md) 的中文翻译，内容以英文原文为准。

Rune 通过 UIKit 外壳（`crates/rune/src/platform/ios/`）在 iOS 上原生运行：该外壳在 `rune::embed::LayerHost` 之上承载以 `CAMetalLayer` 为底层的 `RuneView`，并用 `CADisplayLink` 控制帧节奏。

## 架构

- **`RuneView`（`crates/rune/src/platform/ios/view.rs`）**：
  - 动态注册的 `UIView` 子类，其 `+layerClass` 返回 `CAMetalLayer`。
  - 由主 run loop 上的 `CADisplayLink` 控制节奏（在 iOS 15+ 上通过 `CAFrameRateRange` 在 ProMotion 设备上请求 120 Hz），并经由 `crates/rune/src/platform/ios/pacing.rs` 和 `LayerHost::frame_at` 把 `CADisplayLink.targetTimestamp` 转换到 Rune 的帧时钟上。
  - 将多点触控的 `UITouch` 流（`touchesBegan` / `Moved` / `Ended` / `Cancelled`）转发到 `Runtime::touch`。
  - 为 iPhone Mirroring 以及 iPadOS 触控板/鼠标处理间接触控板的连续/离散滚动（带 `allowedScrollTypesMask` 的 `UIPanGestureRecognizer`）、捏合（`UIPinchGestureRecognizer`）和旋转（`UIRotationGestureRecognizer`）（`crates/rune/src/platform/ios/trackpad.rs`、`view/trackpad.rs`），默认启用合成的触控板惯性滚动和边缘弹性回弹（遵循 `App::trackpad_momentum(false)`）。用 `scripts/ios-app` 打包的应用会在 `Info.plist` 中设置 `UIApplicationSupportsIndirectInputEvents = true`。
  - 将 `safeAreaInsetsDidChange`（`UIEdgeInsets` 的 `top, left, bottom, right` 映射为 Rune 的 `[top, right, bottom, left]`）转发到 `Cx::safe_area()`。
  - 提供 `Cx::display_features()`（在当前 iOS 设备上默认为空切片），以及供测试或未来折叠屏硬件 API 使用的 `rune::ios::set_display_features` / `Runtime::set_display_features`。
  - 将 `traitCollectionDidChange:`（`UIUserInterfaceStyle` 和 `preferredContentSizeCategory`）与 `tintColorDidChange`（`UIView.tintColor`）的变化分别同步到 `Cx::system_dark()`、`Cx::system_text_scale()` 和 `Cx::accent()`。
  - 监听 `UIApplication` 的前台/后台/活跃/终止/内存警告通知，以及 `UIAccessibilityReduceMotionStatusDidChangeNotification` 和 `UIContentSizeCategoryDidChangeNotification`，接入 `App::on_visibility`、`App::on_focus`、`App::on_rest`、`App::on_memory_warning`、`App::on_close` 和 `App::on_quit`；在进入后台和收到内存警告时回收缓存/图集，并在 Metal 禁止获取 drawable 之前暂停 `CADisplayLink`。
  - 承载一个透明的 `scrollsToTop` 哨兵 `UIScrollView`，使点击状态栏时，获得焦点的（或主要的）纵向可滚动列表平滑回到顶部（`Runtime::scroll_to_top`）。
- **文本输入与编辑**：
  - `RuneTextInput`（`crates/rune/src/platform/ios/text/`）实现 `UITextInput`、`UIKeyInput` 和 `UITextInputTraits`，由同步的影子文档（`doc.rs`）支撑，支持 `insertText:`、`deleteBackward`、`setMarkedText:`、`unmarkText` 和 `replaceRange:withText:`，以覆盖自动更正、预测栏、听写、浮动光标（`input/navigation.rs`）以及摇一摇/三指撤销（`undo.rs`）。
  - 系统 Writing Tools（`El::writing_tools` / `WritingTools`，`crates/rune/src/platform/ios/text/writing_tools.rs`）：在 `RuneTextInput` 上发布 `writingToolsBehavior` 和 `allowedWritingToolsResultOptions`（对 `.secure()`、`ImePurpose::{Password, Terminal}` 以及非散文类 `InputMode` 自动禁用），在 iOS 18.2+ 上于运行时探测 `UIWritingToolsCoordinator`（保持 iOS 15.0 的部署目标不变），并在 `UIEditMenuInteractionDelegate` 中转发 UIKit 的 Writing Tools `suggestedActions`。
  - 原生选区手柄浮层（`crates/rune/src/platform/ios/field_touch.rs` 中的 `SelectionHandlesOverlay`）以及 `UIEditMenuInteraction` / `UIMenuController`（`edit_menu.rs`，在 `view/selection.rs` 中协调）。
- **剪贴板、拖放与触觉反馈**：
  - `UIPasteboard` 剪贴板后端（`crates/rune-transfer/src/clipboard/ios.rs`），处理纯文本、HTML、RTF、PNG、自定义 MIME 提供项、仅元数据的 iOS 16+ 变更计数/类型检查，以及仅限本地的、会过期的机密内容。
  - 在 `RuneView` 上通过 `UIDragInteraction` 和 `UIDropInteraction` 实现系统拖放（`crates/rune/src/platform/ios/drag_drop.rs` 和 `view/drag_drop.rs`），把外部的文件、照片/图片、经过清理的 URL 和纯文本拖入，经有界的异步 `NSItemProvider` 暂存后路由到 `El::on_drop_files` / `El::on_drop_file_handles` / `El::on_drop_text`，并把 `El::drag_out`（`DragItem`）负载导出到应用之外。
  - `UIFeedbackGenerator` 触觉反馈分发（`crates/rune/src/platform/ios/haptics.rs`，在 `view/step.rs` 中刷新），将语义化的 `Haptic` 变体映射到 `UIImpactFeedbackGenerator`、`UISelectionFeedbackGenerator` 和 `UINotificationFeedbackGenerator`。
- 通过 `UIAccessibilityElement` 向 VoiceOver、Switch Control 和 Voice Control 暴露 Rune 自有的 `rune-a11y` 无障碍树（`crates/rune/src/a11y/ios.rs` + `crates/rune/src/platform/ios/accessibility.rs`），支持 100 ms 滚动节流更新、自定义操作、可调节的增减、三指翻页滚动、退出关闭，以及 `UIAccessibilityPostNotification` 播报。
- **状态机（`crates/rune/src/platform/ios/machine.rs`）**：
  - 纯粹的 `rune::machine` 状态机，涵盖 surface 挂接、零尺寸布局保护、旋转/缩放、前后台往返、空闲时暂停 `CADisplayLink`（静止时 CPU 占用 0%）、基于 `main_queue::on_main_after` 并经 `Attempt` 校验的定时唤醒、安全区/键盘边距、外观变化以及触摸取消。
  - 在所有宿主目标（Windows、Linux、macOS）上都能编译并运行单元测试。
- **入口点**：
  - **独立运行（`rune::run` / `App::run`）**：`crates/rune/src/platform/ios/host.rs` 注册 `RuneIosAppDelegate` 和 `RuneIosSceneDelegate`，并以承载 `RuneView` 的全屏 `UIWindow` 启动 `UIApplicationMain`。
  - **嵌入 UIKit / SwiftUI（`rune::ios::view` / `rune::ios::view_app`）**：返回一个持有所有权的 `UIView *`（`RuneView *`），以及 C FFI 辅助函数（`rune_ios_view_wake`、`rune_ios_view_pause`、`rune_ios_view_resume`、`rune_ios_view_set_keyboard_inset`、`rune_ios_view_destroy`、`rune_ios_open_url`），由 `ios/RuneView/` 下的 Swift package 封装。
- **链接、URL scheme 与文档选择器**：
  - **外发链接**：`Tx::open_url` / `Tx::open_url_then` 校验 `http:`、`https:` 和 `mailto:` URL，并通过 `UIApplication.sharedApplication.openURL:options:completionHandler:` 打开。
  - **传入的 URL scheme 与通用链接**：`RuneIosAppDelegate`（`application:openURL:options:`、`application:continueUserActivity:restorationHandler:`）、`RuneIosSceneDelegate`（`scene:willConnectToSession:options:`、`scene:openURLContexts:`、`scene:continueUserActivity:`）、`[RuneView handleOpenURL:]`、`rune::ios::handle_open_url`、`rune_ios_open_url` 和 `RuneViewHandle.openURL(_:)` 都会把它们送入 `App::on_open_url`。
  - **文档选择器**：`Tx::open_file`、`Tx::open_files`、`Tx::open_folder`、`Tx::save_file`、`Tx::pick_file`、`Tx::pick_files` 和 `Tx::pick_save_file` 会弹出 `UIDocumentPickerViewController`，带有 `UTType` 过滤映射和安全作用域 URL 访问（`startAccessingSecurityScopedResource` / `stopAccessingSecurityScopedResource`）。
- **共享的 Apple 基础设施**：
  - `rune-core::main_queue` 提供 `on_main_after`（`dispatch_after_f`），用于 Apple 目标上的定时主队列唤醒。
  - `rune-text` 共享 CoreFoundation 名称排序（`CFStringCompareWithOptionsAndLocale`）、Apple 系统字体回退表、CoreText UI 字体解析（`System Font`、`.SF UI`、`.SF UI Mono`）、通过 CoreText 级联列表实现的非 PingFang CJK 回退，以及针对 iOS `emjc` `sbix` strike 的 Core Text 彩色 emoji 光栅化。
  - `rune-gpu` 在 macOS 和 iOS 上都暴露 `with_layer` 和 `native`。

## 前置条件

- 装有 Xcode 和 iOS SDK 的 macOS（`xcodebuild`、`codesign`、`xcrun simctl`）。
- Rust iOS 目标：
  ```sh
  rustup target add aarch64-apple-ios aarch64-apple-ios-sim
  # Optional Intel simulator target for --universal-sim:
  rustup target add x86_64-apple-ios-sim
  ```

## 打包独立应用（`scripts/ios-app`）

`scripts/ios-app` 为 iOS 构建 Rune 二进制，并组装 `.app` 包，其中含 `Info.plist`（包含用于 120 Hz ProMotion 的 `CADisableMinimumFrameDurationOnPhone`，以及为 UIKit scene 生命周期引用 `RuneIosSceneDelegate` 的 `UIApplicationSceneManifest`）和 `PrivacyInfo.xcprivacy`；还可按需编译或缩放应用图标（`--icon`）、为包签名（`--sign`），并可选地打包 `.ipa`（`--ipa`）。

在已启动的 iOS 模拟器上构建并启动 `examples/ios-hello`：

```sh
scripts/ios-app examples/ios-hello --target sim --install
```

使用 PNG 图标构建 release 模拟器包和 `.ipa`：

```sh
scripts/ios-app examples/ios-hello \
  --target sim \
  --release \
  --name RuneHello \
  --bundle-id dev.rune.hello \
  --icon path/to/AppIcon-1024.png \
  --ipa
```

为 iOS 真机构建并签名：

```sh
scripts/ios-app examples/ios-hello \
  --target device \
  --release \
  --bundle-id com.example.runehello \
  --sign "Apple Development: Your Name (TEAMID)" \
  --provisioning-profile path/to/dev.mobileprovision \
  --entitlements path/to/entitlements.plist \
  --ipa
```

运行 `scripts/ios-app --help` 查看完整的参数列表（包括 `--binary`、`--info-plist`、`--privacy-manifest`、`--no-sign` 和 `--deployment-target`）。

## 构建 XCFramework（`scripts/ios-lib`）

`scripts/ios-lib` 为 iOS 真机和/或模拟器编译 `staticlib` 类型的 Rune crate，暂存公开的 C 头文件和 `module.modulemap`，并用 `xcodebuild -create-xcframework` 将它们打包。

以 release 模式同时构建真机（`aarch64-apple-ios`）和 Apple Silicon 模拟器（`aarch64-apple-ios-sim`）两个切片：

```sh
scripts/ios-lib examples/ios-hello
# Output: target/ios/RuneView.xcframework
```

直接构建到本地 Swift package 目录中用于模拟器开发（加上 `--universal-sim` 可通过 `lipo` 包含 `x86_64-apple-ios-sim`）：

```sh
scripts/ios-lib examples/ios-hello --target sim --debug --out ios/RuneView
# Output: ios/RuneView/RuneView.xcframework
```

运行 `scripts/ios-lib --help` 查看全部选项（`--target all|sim|device|sim-x86_64`、`--headers`、`--name`、`--features`、`--deployment-target`）。

## 通过 `ios/RuneView` Swift package 嵌入

`ios/RuneView/Package.swift` 提供了一个开箱即用的 Swift package（`RuneView`，iOS 15+），它封装了 `CRuneView`（`Sources/CRuneView/include/RuneView.h`）以及 Rune 所需的 Apple 框架（`UIKit`、`QuartzCore`、`Metal`、`CoreText`、`CoreGraphics`、`CoreFoundation`）。

当 `ios/RuneView/RuneView.xcframework` 存在时（由 `scripts/ios-lib --out ios/RuneView` 生成），`Package.swift` 会自动将其作为 `binaryTarget` 挂接到 iOS 构建中。如果你的 Xcode 工程直接链接自己的 Rust 静态库或 XCFramework，`ios/RuneView` 仍然可以针对 `CRuneView` 编译，`ios/RuneView/` 内无需任何二进制产物。

### 1. 从 Rust 导出 C 视图工厂

将你的 crate 以 `crate-type = ["staticlib", "rlib"]` 编译，并导出一个返回 `rune::ios::view` 或 `rune::ios::view_app` 的 `#[unsafe(no_mangle)]` 构造函数：

```rust,ignore
#[cfg(target_os = "ios")]
#[allow(unsafe_code)]
#[unsafe(no_mangle)]
pub extern "C" fn my_app_create_view() -> *mut std::ffi::c_void {
    rune::ios::view_app(app())
}
```

### 2. 将 `ios/RuneView` 加入 Xcode 工程或 `Package.swift`

添加位于 `ios/RuneView` 的本地 package（在 Xcode 中：**File -> Add Package Dependencies -> Add Local...**），然后把 XCFramework 构建到其中：

```sh
scripts/ios-lib path/to/your-crate --out ios/RuneView
```

在你的桥接头文件中声明应用的工厂函数（或者在运行 `scripts/ios-lib` 时通过 `--headers` 包含它）：

```c
void *my_app_create_view(void);
```

### 3. 嵌入 SwiftUI（`RuneHostView`）

`RuneHostView` 会自动观察 `scenePhase`（在 `.background` 时暂停 Metal 渲染，在 `.active` 时恢复）；其承载的 `RuneView` 直接观察 UIKit 键盘 frame 通知，以驱动 `Cx::keyboard_inset()` 的动画：

```swift
import RuneView
import SwiftUI

struct ContentView: View {
    private let handle = RuneViewHandle()

    var body: some View {
        RuneHostView(factory: { my_app_create_view() }, handle: handle)
            .ignoresSafeArea()
    }
}
```

每当 Swift 更新了与 Rust 共享的状态，就从任意线程调用 `handle.wake()`。

### 4. 嵌入 UIKit（`RuneViewController`）

```swift
import RuneView
import UIKit

let controller = RuneViewController(factory: { my_app_create_view() })
```

`RuneViewController` 在 `viewDidDisappear` 时暂停渲染，在 `viewWillAppear` 时恢复；其承载的 `RuneView` 直接观察 UIKit 键盘 frame 通知，以驱动 `Cx::keyboard_inset()` 的动画。

### 所有权说明

- `rune::ios::view` / `view_app` 返回一个 `+1` 保留的 `RuneView *`（`UIView *`）。
- `RuneHostView` 和 `RuneViewController` 通过 `Unmanaged<UIView>.fromOpaque(raw).takeRetainedValue()` 把这个 `+1` 引用移交给 ARC。当 ARC 释放该视图时，`RuneView` 的 Objective-C `dealloc` 会自动使 `CADisplayLink` 失效并拆除 `LayerHost`。
- 只有未把所有权交给 ARC 的原始非托管 C/Objective-C 调用方，才需要调用 `rune_ios_view_destroy`。

## 保持对移动端友好

- 全屏根视图用 `Cx::safe_area()` 加内边距，并为软键盘预留 `bottom.max(cx.keyboard_inset())`。
- 触摸目标至少保持 44 pt，并为每个键盘快捷键提供触摸路径。
- 仅限桌面的 API（系统托盘、全局快捷键、原生桌面文件对话框）用 `cfg` 隔离。

## 持续集成

`.github/workflows/ios.yml` 在 `macos-15` 上运行，触发条件为：涉及核心 crate（`rune`、`rune-core`、`rune-paint`、`rune-present`、`rune-gpu`、`rune-image`、`rune-text`、`rune-transfer`）、`examples/ios-hello`、`ios/`、`scripts/ios-*` 或 `Cargo.*` 的 pull request 和 `dev` 推送（另有 `workflow_dispatch`）：

- 对各核心 crate 和 `examples/ios-hello` 检查 `aarch64-apple-ios`。
- 在 `ios/RuneView` 中运行 `swift test`。
- 通过 `scripts/ios-lib` 为 `aarch64-apple-ios-sim` 构建 `RuneView.xcframework`，并用 `xcodebuild` 为 `generic/platform=iOS Simulator` 构建 `ios/RuneView`。
- 通过 `scripts/ios-app` 为 `aarch64-apple-ios-sim` 打包 `ios-hello.app` 和 `ios-hello.ipa`。

## 后续工作

- 拖动选区手柄时渲染放大镜视图（`FieldTouchState` 跟踪焦点位置；`SelectionHandlesOverlay` 目前只渲染起止手柄）。
- `UITextInteraction` 和 Genmoji（`NSAdaptiveImageGlyph` 的后续工作记录在 #6136）。
- 分进程的 iPhone 开发模式（Mac 热补丁通过 USB 驱动 iOS 上的 `LayerHost` 播放器）。
- 专用的 `target_os = "tvos"`（Apple TV，Rust Tier-3 目标）后端；针对方向键、Select、Menu 以及 PageUp/PageDown 的 UIKit `UIPress.type` 回退映射（当 `UIPress.key` 为 `nil` 时）已在 `crates/rune/src/platform/ios/{keys.rs,presses.rs}` 中接好。
