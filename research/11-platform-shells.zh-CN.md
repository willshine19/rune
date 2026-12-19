# 11 — 平台外壳与平台顺序

> 本文为 [11-platform-shells.md](11-platform-shells.md) 的中文翻译，内容以英文原文为准。

针对 **Rune**（暂定名）的调研。Rune 是一个面向 macOS、iOS、Web、Windows、Linux 和 Android 的实验性 Rust UI 与动画框架。调研时间为 2026 年 10 月，对照的本地检出包括 `winit`（`0.31.0-beta.3`）、Zed 的 `gpui`（`gpui_macos`、`gpui_ios`、`gpui_web`、`gpui_windows`、`gpui_linux`）、`makepad`、`flutter/engine`，以及 Kit 的生产应用（`scrawl`、`hex`、一个私有的 Mac 启动器和一个私有的 iOS 客户端）。

---

## 摘要

- **在窄的 `Platform` / `PlatformWindow` trait 之后，为每个平台写薄外壳（`rune-macos`、`rune-ios`、`rune-web` 等），不要基于 `winit` 构建。** 在 `winit` `0.31.0-beta.3` 中，macOS 实时缩放不会让 `CAMetalLayer` 的呈现与 AppKit 的 `CATransaction` 同步；macOS 的 `NSTextInputClient` 读不到文档上下文（`selectedRange` 返回 `NSNotFound`，`attributedSubstringForProposedRange` 返回 `None`）；iOS（`winit-uikit`）只实现了 `UIKeyInput` 而不是 `UITextInput`，导致自动更正、日语/中文 IME、听写、Scribble 和选区手柄全部失效。
- **每个平台的外壳比 `winit` 更小，却做得多得多。** Zed 的 `gpui_macos`（9,711 LOC）、`gpui_ios`（3,561 LOC）和 `gpui_web`（6,994 LOC）与 `winit-appkit`（8,667 LOC）、`winit-uikit`（3,471 LOC）和 `winit-web`（7,794 LOC）体量相当，却包含完整的 `NSTextInputClient` / `UITextInput` / 隐藏 `<textarea>` IME 桥接、原生菜单、剪贴板、拖放，以及 `presentsWithTransaction` 缩放同步。
- **macOS 26 / iOS 26 的 Liquid Glass 需要在透明 `CAMetalLayer` 的后方或周围放置原生背景视图（`NSGlassEffectView` / `UIVisualEffectView` / `GlassEffectContainer`）。** Apple 私有的 `CASDFElementLayer` + `CABackdropLayer` 管线会采样窗口后方实时的桌面/壁纸缓冲区，客户端的 Metal 着色器读不到这些内容。Scrawl 的 pill（`scrawl/src/native/pill/mod.rs:447-453, 1111-1147`）验证了这个确切的模式：在透明 `CAMetalLayer`（`presentsWithTransaction = true`）之下放一个 `NSGlassEffectView`，两者在同一个 `CATransaction::begin() ... commit()` 内一起更新。
- **120 Hz ProMotion 在 macOS 和 iOS 上都需要显式固定帧率。** 在 macOS 14+ 上，`NSView.displayLinkWithTarget:selector:` 返回的 `CADisplayLink` 会自适应地降到 30 Hz（33.9 ms），除非把 `setPreferredFrameRateRange:` 固定为 `CAFrameRateRange { minimum: 120.0, maximum: 120.0, preferred: 120.0 }`（`makepad/.../macos_app.rs:1458-1482`）。如果使用 `CVDisplayLink`，要为每个 `CGDirectDisplayID` 保留永不销毁的实例（`gpui_macos/src/display_link.rs:1-86`），以避免 CoreVideo 销毁时的段错误。在 iOS 上，要把 `CADisplayLink.preferredFrameRateRange = CAFrameRateRangeMake(80, 120, 120)` 与 `Info.plist` 中的 `CADisableMinimumFrameDurationOnPhone = YES` 搭配使用。
- **在现有 SwiftUI/UIKit 应用（iOS 客户端、`hex`）中渐进式接入是一等需求。** Rune 在 Apple 平台上必须支持两种模式：**全窗口外壳**（Full-Window Shell，Rune 拥有 `NSApplication`/`UIApplication`）和**嵌入式视图**（Embedded View，`RuneMetalView: UIView` / `NSView` 包装进 `UIViewRepresentable` / `NSViewRepresentable`，共享进程内唯一的 `MTLDevice` 和 `MTLCommandQueue`）。
- **Rune 窗口内的原生视图嵌入应使用有 Z 序的底层/上层槽位（`NSGlassEffectView` / `WKWebView` / `AVPlayerLayer` / `MKMapView`），而不是通用的交错切片。** Flutter 的 `FlutterPlatformViewsController.mm` 对每个交错的平台视图都需要 `EmbedderViewSlice` 图片录制、`OverlayLayerPool` 分配和 `FlutterTouchInterceptingView` 手势延迟缓冲。把嵌入的原生视图限定为背景底层（玻璃材质、视频、地图）或顶部上层（sheet、popover、检查器），就能省掉中间的 GPU 渲染目标。
- **2026 年的 Web 已普遍支持 WebGPU（包括 macOS/iOS 上的 Safari 26），但 `EditContext` 仍只有 Chromium 支持。** Web 文本输入应借用 `gpui_web` 的滑动窗口隐藏 `<textarea>`（`gpui_web/src/ime_mirror.rs:1-198`，选区两侧各 512 个 UTF-16 码元，每帧合并一次写入），再加一个屏幕外的 DOM 无障碍镜像（`accesskit_web` 的做法）。
- **严格按平台顺序交付：（1）macOS → （2）iOS + SwiftUI/UIKit 宿主视图 → （3）Web（WASM + WebGPU）→ （4）Windows → （5）Linux（Wayland 优先）→ （6）Android。** macOS 和 iOS 共享约 40% 的平台代码（`gpui_apple`：Metal、CoreText、CoreAnimation、`dispatch2`、`objc2`），并覆盖 Kit 的全部近期应用（`scrawl`、`hex`、启动器和 iOS 客户端），而 Web 对交互式文档、playground 和可分享的演示来说是必需的。

---

## 1. `winit` 与自有平台外壳与 SDL3

### 代码体量的现实核对（2026 年 10 月实测）

| 代码库 | macOS | iOS | Apple 共享 | Web | Windows | Linux | Android | 合计 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`winit` `0.31.0-beta.3`**（`winit-core`：7,799） | 8,667 | 3,471 | — | 7,794 | 12,864 | 21,669（WL 9,897 + X11 11,772） | 1,885 | **64,149 LOC** |
| **Zed `gpui`**（`platform.rs`：1,731） | 9,711 | 3,561 | 3,865 | 6,994 | 13,187 | 16,422（WL + X11 + Portals） | — | **55,471 LOC** |

`winit` 并不比专为 GUI 打造的外壳小，反而更大：它要兼顾游戏引擎、旧版 OS 和各种原始窗口句柄的排列组合，却恰恰缺少 UI 工具包需要的原语（菜单、剪贴板、拖放、系统对话框、原生背景视图，以及感知文档的 IME）。

### `winit`（`0.31.0-beta.3`）在哪些地方满足不了高品质 UI 框架

1. **macOS IME（`NSTextInputClient`）是无状态的，对依赖上下文的输入来说是坏的：**在 `winit/winit-appkit/src/view.rs:344-414` 中：
   - `selectedRange`（`lines 384-387`）无条件返回 `NSRange { location: NSNotFound, length: 0 }`，并带有 `// TODO` 注释。
   - `attributedSubstringForProposedRange`（`lines 344-351`）无条件返回 `None`（`// TODO`）。
   - `insertText:replacementRange:`（`lines 285-310`）忽略 `_replacement_range`（`// TODO: Implement replacement_range`）。
   - 没有 `selectedRange` 和 `attributedSubstringForProposedRange`，macOS 的行内预测文本、长按重音字符、日语/中文重新转换以及 Emoji 替换（`Ctrl+Cmd+Space` 替换一个词）都会失败，或插入到错误的偏移处。
   - 对比 `gpui_macos/src/window.rs:2125-2258`，它把 `selectedRange`、`markedRange`、`attributedSubstringForProposedRange`、`insertText:replacementRange:`、`setMarkedText:selectedRange:replacementRange:` 和 `firstRectForCharacterRange:` 直接路由到获得焦点的控件的 `PlatformInputHandler`。

2. **iOS（`winit-uikit`）完全没有 `UITextInput` 实现：**在 `winit/winit-uikit/src/view.rs:94-156` 中，`WinitView` 只实现了最小的 `UIKeyInput` 协议（`hasText`、`insertText:`、`deleteBackward`），而 `insertText:`（`lines 102-135`）循环遍历 `.chars()` 来合成伪造的 `WindowEvent::KeyboardInput` 按下/抬起事件。
   - 因为没有实现 `UITextInput`（`textInRange:`、`replaceRange:withText:`、`selectedTextRange`、`markedTextRange`、`setMarkedText:selectedRange:`、`tokenizer`），iOS 会禁用多阶段 CJK IME 组合输入、自动更正的替换区间、行内预测文本、听写、Scribble（Apple Pencil）以及原生放大镜/选区拖动手柄。
   - 对比 `gpui_ios/src/ios/text_input.rs:1-1180`，它在 `GPUITextInputView` 上用 Rust 实现了全部 30 多个 `UITextInput` 选择器，并用带代数戳的 `GPUITextPosition` / `GPUITextRange` 对象，保证 UIKit 的异步文本系统查询在应用状态变化后不会应用过期的范围。

3. **macOS 实时缩放卡顿与 `RunLoop` 重入：**在 macOS 上交互式拖动窗口边缘时，AppKit 会在 `-[NSWindow _resizeWithEvent:]` 内部以 `NSEventTrackingRunLoopMode` 运行一个模态嵌套 run loop。
   - `winit-appkit`（`observer.rs`）用 `CFRunLoop` 的 before-waiting/after-waiting 观察者来合成 `RedrawRequested`，这会与 AppKit 同步的 `CATransaction` 缩放过程冲突，除非视图实现了 `displayLayer:` 并设置 `CAMetalLayer.presentsWithTransaction = true`。
   - 在 `gpui_macos/src/window.rs:2260-2285` 中，内容视图实现了 `wantsUpdateLayer -> YES` 和 `displayLayer:`。在 `displayLayer:` 期间，GPUI 会停止它的 display link，把 `metal_layer.set_presents_with_transaction(true)`（`gpui_macos/src/metal_renderer.rs:297-300`）打开，按新的 `bounds` 和 `backingScaleFactor` 同步渲染，调用 `command_buffer.waitUntilScheduled()`，调用 `drawable.present()`，并在 display link 恢复时把 `presentsWithTransaction = false` 还原（`window.rs:2058-2075`）。窗口边框和 Metal 内容在同一次 WindowServer 提交中一起缩放，没有橡皮筋效应，也没有黑边。

4. **嵌入式视图模式（`UIViewRepresentable` / `NSViewRepresentable`）：**`winit` 假定自己拥有 `UIApplicationMain`（`winit-uikit/src/event_loop.rs`），或拥有 `NSApplication` 的激活策略和委托（`winit-appkit`）。在 iOS 客户端或 `hex` 现有的 SwiftUI 页面里嵌入单个 Rune canvas，在 `winit` 里既别扭又不受支持；而一个薄的 `RuneHostView`（`UIView` / `NSView`）能与 `rune-ios` / `rune-macos` 共享 90% 的窗口/输入/渲染代码，又不必拥有 `UIApplication`。

5. **SDL3（`sdl3-sys`）：**SDL3 相比 SDL2 改进了 GPU 和高 DPI API，并增加了用于实时缩放回调的 `SDL_AddEventWatch`，但它仍是一个 C 语言的游戏运行时：缺少原生 macOS `NSGlassEffectView` / `NSPanel` 毛玻璃集成、iOS 上感知完整文档上下文的 `UITextInput`、原生 macOS `NSMenu` 响应者链校验，以及 Web 无障碍树，还会给每个目标平台增加一个 C 构建依赖。

---

## 2. macOS 深入（`rune-macos`）

### 窗口管理（`NSWindow`、`NSPanel`、红绿灯按钮、全屏、键盘焦点状态）
- **标准窗口与浮动工具窗口：**`rune-macos` 支持两类窗口（`gpui_macos/src/window.rs:197-205`）：
  - `GPUIWindow: NSWindow`，用于标准的文档/应用窗口。
  - `GPUIPanel: NSPanel`，用于浮动浮层、HUD、pill 和启动器（`NSWindowStyleMaskNonactivatingPanel`，`collectionBehavior = CanJoinAllSpaces | FullScreenAuxiliary`，`level = NSFloatingWindowLevel` 或 `NSPopUpMenuWindowLevel`（`101`））。
- **非激活的键盘输入与冷启动预热：**
  - 在 Scrawl（`scrawl/src/native/pill/mod.rs:342-358`）和启动器（`launcher/native/Launcher.swift:26-44`）中，都要继承 `NSPanel` 并重写 `canBecomeKeyWindow -> YES` 和 `canBecomeMainWindow -> NO`。这样浮动启动器或录音 pill 就能处理键入以及 Escape/快捷键，而不会抢走用户最前台应用的活动状态。
  - **冷启动预热：** 首次启动时，`NSPanel` + Metal/SwiftUI 着色器编译可能造成 1 帧的闪烁。启动器（`launcher/native/Launcher.swift:566-578`）的解法是在启动时设置 `panel.alphaValue = 0`，调用 `orderFrontRegardless()` + `layoutIfNeeded()`，然后 `orderOut(nil)` 并把 `alphaValue = 1` 还原。
- **红绿灯按钮与标题栏集成：**
  - 使用 `NSWindowStyleMaskTitled | NSWindowStyleMaskFullSizeContentView`，并设置 `titlebarAppearsTransparent = YES` 和 `titleVisibility = NSWindowTitleHidden`。
  - 在 `NSWindow`/`NSPanel` 子类中重写 `layout`，或检查 `standardWindowButton:`（`NSWindowCloseButton`、`NSWindowMiniaturizeButton`、`NSWindowZoomButton`），把红绿灯按钮放到自定义边距处（`gpui_macos/src/window.rs:780-865`），并把 `WindowControls` 几何信息上报给 Rune 的布局引擎，让应用工具栏自动在红绿灯按钮周围留出空白（进入原生全屏时通过 `windowWillEnterFullScreen:` / `windowDidExitFullScreen:` 把这个空白缩到 `0`）。
  - 支持原生的标题栏双击（`AppleMiniaturizeOnDoubleClick` / `performMiniaturize:` / `zoom:`），以及在拖动工具栏空白区域时使用 `window.performWindowDragWithEvent:`。

### Liquid Glass（macOS 26 上的 `NSGlassEffectView`）+ `CAMetalLayer` 合成

Apple 的 macOS 26（`Tahoe`）引入了 `NSGlassEffectView`（以及用于让相邻玻璃元素像变形球一样融合的 `NSGlassEffectContainerView`）。
- **为什么纯 Metal 着色器无法复现原生 Liquid Glass：**在 WindowServer 内部，`NSGlassEffectView` 会构建一棵包含 `SDFLayer` + `CABackdropLayer` + `CASDFElementLayer` 的图层树。WindowServer 会先把你的 `NSWindow` *后方*实时的桌面壁纸和窗口合成进这个 `CABackdropLayer`，加上色散折射和高光边缘照明，然后才合成你窗口自己的图层。客户端进程的 `CAMetalLayer` 若没有 ScreenCaptureKit 权限，读不到窗口后方的像素，而且有 1 帧延迟。
- **Scrawl 如何让 `NSGlassEffectView` + `CAMetalLayer` 同步合成（`scrawl/src/native/pill/mod.rs`）：**
  1. **视图层级（`lines 422-455, 644-675`）：**`panel.contentView`（`FlippedRootView`，`wantsLayer = YES`）包含：
     - **底层：** `NSGlassEffectView`（`setStyle: 0` 为 Regular，`1` 为 Clear；`setCornerRadius: h * 0.5`；`setTintColor: NSColor(srgb: 0.04, 0.04, 0.06, 0.25)`）。
     - **上层：** `PillInteractiveView`（`wantsLayer = YES`），承载一个 `CAMetalLayer`（`opaque = NO`，`pixelFormat = MTLPixelFormatBGRA8Unorm`，`framebufferOnly = YES`，`presentsWithTransaction = YES`）。
  2. **关键的 AppKit 初始化怪癖（`lines 447-453`）：**必须在 `glass_view` 未隐藏（`alphaValue = 0.0`）时，在主线程上调用一次 `window.displayIfNeeded()`，这样 AppKit 才会执行第一次 `updateLayer` 并构建内部的 `SDFLayer` + `CABackdropLayer` + `CASDFElementLayer` 树。如果 `glass_view` 一开始就是 `isHidden = YES`，AppKit 会推迟到第一个可见帧才构建背景图层，造成一次没有折射的突兀弹出。
  3. **零延迟的同步形变（`lines 1111-1147`）：**当 pill 以 120 Hz 改变大小、位置或圆角半径时，如果在 Metal 帧之外更新 `NSGlassEffectView`，玻璃胶囊与其内部由 GPU 渲染的波形/控件之间会出现 1 帧撕裂。Scrawl 把两者包在同一个显式的 `CATransaction` 里来消除它：
     ```rust
     CATransaction::begin();
     CATransaction::setDisableActions(true);
     // 1. Update NSGlassEffectView frame, cornerRadius, alphaValue + layoutSubtreeIfNeeded()
     self.sync_glass_view(glass_rect, corner_radius, glass_alpha, ...);
     // 2. Encode Metal render pass into CAMetalDrawable (with clearColor = 0,0,0,0)
     // ...
     cmd.commit();
     cmd.wait_until_scheduled();
     drawable.present(); // Because presentsWithTransaction = true, waits for CATransaction::commit()
     CATransaction::commit();
     ```
  4. **macOS 14–15 上的回退：** 干净地回退到 `NSVisualEffectView`（`material = HUDWindow` 或 `UnderWindowBackground`，`blendingMode = BehindWindow`，`state = Active`），并配合 `CAShapeLayer` 蒙版。

### macOS 上的帧节奏与 ProMotion（120 Hz）

macOS 上有两套 display link API，在我们的参考代码库里各发现了一个尖锐的坑：
1. **`NSView.displayLinkWithTarget:selector:`（`CADisplayLink`，macOS 14+）：**Makepad 使用它（`makepad/platform/src/os/apple/macos/macos_app.rs:1458-1482`）。
   - **坑：** 在 ProMotion 的 MacBook Pro 上，macOS 的 `CADisplayLink` 默认使用自适应帧节奏，当它没检测到原生 CoreAnimation 图层动画时，会降到 **30 Hz（33.9 ms）**！
   - **修复（`macos_app.rs:1464-1474`）：** 查询 `window.screen.maximumFramesPerSecond`（ProMotion 上为 120），然后立刻调用：
     ```rust
     let rate = max_fps as f32;
     let range = CAFrameRateRange { minimum: rate, maximum: rate, preferred: rate };
     let _: () = msg_send![display_link, setPreferredFrameRateRange: range];
     ```
2. **`CVDisplayLink`（CoreVideo）：**GPUI 使用它（`gpui_macos/src/display_link.rs:1-86`）。
   - **坑：** 窗口关闭或切换显示器时停止并释放 `CVDisplayLink`，会与 CoreVideo 的高优先级后台线程产生竞争，在 `CVDisplayLink::runIOThread` 内部造成偶发的段错误（`ZED-7XR`，Zed PR `#32116`）。
   - **修复（`display_link.rs:16-75`）：** 维护一个进程全局的 `Mutex<BTreeMap<CGDirectDisplayID, ImmortalDisplayLink>>`，每个显示器 ID 最多创建一个 `CVDisplayLink`，永不销毁，并通过该显示器上活动窗口的引用计数来调用 `CVDisplayLinkStart` / `CVDisplayLinkStop`。
- **对 Rune 的建议：** 要求 macOS 14+，使用 `NSWindow`/`NSView.displayLinkWithTarget:selector:`（`CADisplayLink`），它直接跑在主 run loop 上，没有跨线程派发的延迟；在动画或手势活跃期间，把 `preferredFrameRateRange` 固定为 `(80.0, max_fps, max_fps)`。

### 指针、触控板惯性、手势阶段与 Force Touch
- **`NSTrackingArea`：** 安装带有 `NSTrackingMouseMoved | NSTrackingActiveAlways | NSTrackingInVisibleRect | NSTrackingMouseEnteredAndExited` 的 `NSTrackingArea`（`gpui_macos/src/window.rs:640-655`），这样即使悬停在浮动面板或未获得焦点的窗口上，光标变化和悬停状态也能正常工作。
- **滚动阶段（`phase` 与 `momentumPhase`）：**macOS 的 `NSEventTypeScrollWheel` 带有两个不同的 `NSEventPhase` 位掩码：
  - `event.phase`：手指在触控板上的实际接触（`Began`、`Changed`、`Stationary`、`Ended`、`Cancelled`，或两指在移动前停在触控板上时的 `MayBegin`）。
  - `event.momentumPhase`：手指抬起后由 macOS 合成的惯性滚动事件（`Began`、`Changed`、`Ended`）。
  - **关键细节：** 用户在 Mac 触控板上甩动滚动视图后再把两指放回触控板，AppKit 会发送 `event.phase == NSEventPhaseMayBegin`（以及上一个 `momentumPhase` 的 `Ended`）。Rune 必须同时暴露 `phase` 和 `momentum_phase`，以及 `hasPreciseScrollingDeltas`（`scrollingDeltaX`/`Y` 是以点为单位，带刻度的鼠标滚轮则是行刻度），这样自定义的弹簧/滚动物理才能在手指落下时立刻打断惯性。
- **Magnify、Rotate、SmartMagnify 与 Force Touch：**
  - 转发 `magnifyWithEvent:`（`event.magnification`、`event.phase`）、`rotateWithEvent:`（`event.rotation`）、`smartMagnifyWithEvent:`（双指双击缩放）和 `pressureChangeWithEvent:`（`event.pressure` 取值 `0.0..=1.0`，`event.stage` 的 `1` = 点按，`2` = 重按 / Force Touch），并在拖动滑块或吸附对齐参考线时用 `NSHapticFeedbackManager::defaultPerformer().performFeedbackPattern:performanceTime:` 提供触觉定位反馈。

### 菜单、菜单栏扩展、剪贴板、拖放与服务
- **菜单与响应者链：** 构建真正的 `NSMenu` / `NSMenuItem` 树（`gpui_macos/src/menu.rs`），把它们接到一个 action 选择器上，由该选择器针对 Rune 获得焦点的响应者链调用 `validateMenuItem:`。这样 macOS 原生的 Help 菜单搜索、原生快捷键学习和原生上下文菜单（`NSMenu::popUpContextMenu:withEvent:forView:`）都不费力气就能得到。
- **菜单栏扩展（`NSStatusItem`）：** 在 `rune-macos` 上提供一等的 `StatusItem` API（`NSStatusBar::systemStatusBar().statusItemWithLength(NSVariableStatusItemLength)`），既能显示原生 `NSMenu`，也能把无边框的 `NSPanel` popover 锚定在状态栏按钮的 `window.frame` 下方。
- **剪贴板（`NSPasteboard`）与拖放（`NSDraggingDestination` / `NSDraggingSource`）：**注册 `NSPasteboardTypeString`、`NSPasteboardTypeFileURL`、`NSPasteboardTypePNG`、`NSPasteboardTypeTIFF` 和自定义 UTI 类型（`window.registerForDraggedTypes:`）。实现 `draggingEntered:`、`draggingUpdated:`、`draggingExited:` 和 `performDragOperation:`（`gpui_macos/src/window.rs:2338-2435`），把外部文件/图片/文本的拖入转换成带光标坐标的 `PlatformInput::FileDrop` 事件。
- **服务与 Quick Look：** 转发 macOS 服务用的 `validRequestorForSendType:returnType:`，以及 `acceptsPreviewPanelControl:` / `beginPreviewPanelControl:`（`QLPreviewPanel`，如 `launcher/native/Launcher.swift:46-75`），这样在文件项上按空格就能打开原生 Quick Look。

---

## 3. iOS 深入（`rune-ios`）

### 生命周期（`UIApplication`、`UIScene`）、`CAMetalLayer` 与 120 Hz ProMotion
- **`UIScene` 生命周期：** 现代 iOS（以及 iOS 26+）要求基于 scene 的生命周期（`UIWindowSceneDelegate`），而不是传统的 `UIApplicationDelegate.window`（`gpui_ios/src/ios/application.rs:145-315`）。
- **`CAMetalLayer` 承载：** 继承 `UIView`（`RuneMetalView`），并重写 `+ (Class)layerClass` 返回 `[CAMetalLayer class]`（`gpui_ios/src/ios/window.rs:84-98`）。设置 `view.contentScaleFactor = UIScreen.mainScreen.nativeScale`（或 `windowScene.screen.nativeScale`），并在 `layoutSubviews` 中更新 `metalLayer.drawableSize`，让旋转以及 iPad 的台前调度 / 分屏缩放保持同步。
- **iPhone 与 iPad 上的 120 Hz ProMotion：**需要两个条件，缺一个就会把应用锁在 60 Hz：
  1. `Info.plist` **必须**包含 `<key>CADisableMinimumFrameDurationOnPhone</key><true/>`。没有这个键，iPhone Pro 的屏幕会忽略第三方 Metal 视图中 `CADisplayLink` 高于 60 Hz 的请求。
  2. 在 `CADisplayLink` 实例上，动画/滚动期间调用 `setPreferredFrameRateRange:` 并传入 `CAFrameRateRangeMake(80.0, 120.0, 120.0)`，scene 空闲时暂停（`setPaused:YES`）（`gpui_ios/src/ios/application.rs:331-340` 目前漏掉了 `setPreferredFrameRateRange:`，留下了 ProMotion 缺口，Rune 里应该修掉）。
- **同心圆角半径（iOS 26）：** 使用 `UICornerConfiguration::containerConcentricRadius()`（`gpui_ios/src/ios/window.rs:391-425`）读取硬件屏幕边框的圆角半径，让贴边的 sheet 和卡片与物理屏幕的曲率一致。

### 安全区、键盘避让与交互式键盘收起
- **安全区：** 在根 `UIView` 上观察 `safeAreaInsetsDidChange`，并把以逻辑点为单位的 `WindowInsets { top, left, bottom, right }` 送入 Rune 的布局根（`gpui_ios/src/ios/window.rs:342-389`）。
- **键盘避让与交互式帧跟踪：**订阅 `UIKeyboardWillChangeFrameNotification` / `UIKeyboardDidChangeFrameNotification`（`gpui_ios/src/ios/window.rs:285-338`），把 `UIKeyboardFrameEndUserInfoKey` 转换到视图的坐标空间（`convertRect:fromCoordinateSpace:`），并读取 `UIKeyboardAnimationDurationUserInfoKey` 和 `UIKeyboardAnimationCurveUserInfoKey`（曲线 `7` 是 Apple 私有的 CASpringAnimation 曲线）。
  - **iOS 16+ / iOS 26 上更好的做法：** 给 `view.keyboardLayoutGuide.followsUndockedKeyboard = YES`（`UIKeyboardLayoutGuide` / `UITrackingLayoutGuide`）附加约束或观察，它会在交互式滚动收起手势（`UIScrollViewKeyboardDismissModeInteractive`）期间*逐帧*跟踪键盘的 frame。

### 文本输入（`UITextInput`）、选区手柄、听写与 Scribble
- **不要**使用 `UIKeyInput`。以 `gpui_ios/src/ios/text_input.rs` 为蓝本：
  - 直接在 Metal 宿主视图（或专用的响应者子视图）上实现 `UITextInput` + `UITextInputTraits`。
  - 给自定义的 `UITextPosition` 和 `UITextRange` Objective-C 子类打上单调递增的 `session_token: u64`（`text_input.rs:42-198`），只要底层 Rust 文本缓冲区在 UIKit 不知情的情况下发生变化，它就递增。UIKit 查询的任何过期范围都返回 `nil`，而不是在 UTF-16/UTF-8 切片越界时 panic。
  - 在从 Rust 一侧修改选区或文本之前，用 `[inputDelegate selectionWillChange:self]` / `[inputDelegate selectionDidChange:self]` 或 `textWillChange:` / `textDidChange:` 把这次修改括起来。
  - 实现 `firstRectForRange:` 和 `selectionRectsForRange:` 并返回 `UITextSelectionRect` 对象，这样 iOS 就能在 Rune 的 GPU 文本引擎所渲染字形的精确边界处，绘制原生浮动的自动更正气泡、放大镜 Loupe、听写光晕和 Apple Pencil Scribble 预览。

### 滚动物理与手势识别器：原生还是自定义
- **滚动物理（`UIScrollView` 与自定义）：**iOS 用户会立刻注意到不原生的滚动减速或橡皮筋效果。与其为每个可滚动列表都嵌入隐藏的 `UIScrollView`，不如在 Rust 中复刻 Apple 精确的滚动解析方程：
  - **减速：** 指数衰减，`UIScrollViewDecelerationRateNormal = 0.998` 每毫秒（`v(t) = v_0 * 0.998^t`，停止阈值 `|v| < 0.05 pt/ms`）。
  - **过度滚动的橡皮筋：** `offset = (1.0 - (1.0 / ((distance * 0.55 / dimension) + 1.0))) * dimension`（常数 `c = 0.55`），在松手或撞到边界时过渡为临界阻尼弹簧（`ζ = 1.0`，响应时间 `~0.45s`）。
- **手势消歧（`UIGestureRecognizer` 互操作）：**
  - 在根视图上安装 `UIScreenEdgePanGestureRecognizer`（`edges = UIRectEdgeLeft`）（`gpui_ios/src/ios/window.rs:248-275`），让系统/导航的返回滑动手势能自然工作。
  - 当 Rune 被承载在 UIKit/SwiftUI 的 `NavigationStack` 或 `UIScrollView` 内部时，在 `RuneMetalView` 的触摸转发识别器上实现 `UIGestureRecognizerDelegate`（`gestureRecognizerShouldBegin:` 和 `gestureRecognizer:shouldRecognizeSimultaneouslyWithGestureRecognizer:`），让 Rune 认领水平拖动（例如拖动时间线或轮播），同时让垂直拖动或左边缘的返回滑动穿透到父级 SwiftUI/UIKit 容器。

### 触觉反馈与动态字体
- **触觉反馈：** 把 `UIImpactFeedbackGenerator`（`Light`、`Medium`、`Heavy`、`Soft`、`Rigid`）、`UISelectionFeedbackGenerator` 和 `UINotificationFeedbackGenerator` 封装在零分配的 `PlatformWindow::trigger_haptic(HapticPattern)` 方法之后，另外用 `CHHapticEngine`（CoreHaptics）提供与弹簧速度同步的连续纹理/瞬态曲线。
- **动态字体：** 读取 `UITraitCollection.currentTraitCollection.preferredContentSizeCategory` 并观察 `UIContentSizeCategoryDidChangeNotification`（`registerForTraitChanges:@[UITraitPreferredContentSizeCategory.self]`）。把用户的动态字体缩放系数（`UIFontMetrics.defaultMetrics.scaledValueForValue:`）暴露给 Rune 的样式系统。

### 平台视图嵌入与双向承载（在 iOS 客户端 / Hex 中渐进式接入）

#### 现有框架如何嵌入原生视图（及其代价）
- **Flutter（`FlutterPlatformViewsController.mm:46-210`、`FlutterPlatformViews_Internal.h:23-160`）：**使用混合合成（Hybrid Composition）。当 Dart 控件树把一个原生 `UIView`（`WKWebView`、`MKMapView`）放在两个 Flutter 控件之间时：
  1. 光栅线程会围绕平台视图切分显示列表（`EmbedderViewSlice`），把背景控件渲染到基础 `CAMetalLayer`，把前景控件渲染到池化的 `FlutterOverlayView`（`OverlayLayerPool`），后者被分配为 `UIView` 之上额外的整屏 `CAMetalLayer`。
  2. 平台视图上的每个裁剪路径都需要一个 `FlutterClippingMaskView`（`UIView.maskView`），这会强制一次屏幕外的 CoreAnimation alpha 蒙版 pass。
  3. 每次触摸都要经过 `FlutterTouchInterceptingView`，它在主线程上缓冲 `UITouch` 序列，直到 Dart UI 线程通过一次异步跳转回复它的手势竞技场是赢了还是输了。
- **Compose Multiplatform（`UIKitView` / `UIKitViewController`）：**把原生 `UIView` 放进一个在 `layoutSubviews` 中同步的上层/底层 `UIView` 容器，使用底层时会在 Skia/Metal canvas 上打一个透明的洞（`BlendMode.Clear`）。
- **React Native（Fabric）：**每个组件*本身就是*一个 `UIView`，所以嵌入没有成本，代价是没有统一的自定义 GPU canvas，且有主线程 `UIView` 布局开销。

#### Rune 的双向策略
1. **在 SwiftUI / UIKit 中承载 Rune（`RuneHostView`，iOS 客户端和 `hex` 的首要任务）：**
   - 提供 C-ABI / Swift 包封装（`RuneKit`），暴露 `RuneUIView: UIView` 和 `RuneView: UIViewRepresentable`（macOS 上是 `RuneNSView`）。
   - **共享 GPU 上下文：** 现有 SwiftUI 应用中的多个 `RuneUIView` 实例（例如 `hex` 里的动画语音球，iOS 客户端里的流式代码/diff canvas 或 canvas 图表）在 Rust 里共享同一个单例 `WgpuContext` / `MTLDevice` / `MTLCommandQueue` 和字形图集，而每个 `RuneUIView` 拥有一个轻量的 `CAMetalLayer` surface，并共用同一个 `CADisplayLink`。
   - **固有尺寸与透明背景：** `RuneUIView` 设置 `isOpaque = NO`、`layer.opaque = NO`，并支持由 Rune 的布局 pass 驱动的 `sizeThatFits:` / `intrinsicContentSize`，这样 SwiftUI 的 `ScrollView` 或 `VStack` 就能自然地给 Rune 组件定尺寸。
2. **在 Rune 内嵌入原生视图（底层 / 上层槽位）：**
   - 不采用 Flutter 那种任意 N 层的 `EmbedderViewSlice` 交错，而是每个 Rune 窗口支持两个显式的原生视图槽位：
     - **底层槽位**（位于透明 `CAMetalLayer` 之后，由 Rune 在其 Metal pass 中打出一个 alpha 为 0 的镂空矩形 + 圆角半径）：用于 `NSGlassEffectView` / `UIVisualEffectView`（Liquid Glass）、`AVPlayerLayer`（零拷贝硬件视频）和 `MKMapView`。
     - **上层槽位**（位于 `CAMetalLayer` 之上的子 `UIView`/`NSView`，在 `CATransaction` 内同步）：用于 `WKWebView`、`PHPickerViewController`、`PKCanvasView`，或原生 sheet/popover。
   - 因为 Rust 运行在主 UI 线程上（不像 Flutter 有独立的 Dart UI / Raster 线程），触摸路由和 `CATransaction` 帧同步**在同一线程上同步完成**，没有 `FlutterTouchInterceptingView` 的缓冲延迟。

### iOS 26 上的 Liquid Glass

如 `ios-client/OpenCode/Glass.swift:1-59` 和 `ios-client/docs/native-ui-guidance.md:11-34` 所述：
- iOS 26 引入了 `GlassEffectContainer`、SwiftUI 中的 `.glassEffect(glass.interactive(), in: shape)`，以及 UIKit 中 `UIVisualEffectView` 的 `UIGlassEffect` / `UIGlassContainerEffect`。
- 当 Rune 在 iOS 客户端内以**嵌入式视图**模式运行时，SwiftUI 工具栏和浮动的输入框 pill 使用原生的 `OpenCodeGlassContainer` / `.openCodeGlass(in:)`，而 Rune 渲染内容 surface 或交互式可视化。
- 当 Rune 在 iOS 26 上拥有整个窗口时，`rune-ios` 可以在透明 `CAMetalLayer` 之后的**底层槽位**中实例化 `UIVisualEffectView(effect: UIGlassEffect.regular)`，使用与 Scrawl 的 macOS pill 完全相同的、由 `CATransaction` 同步的架构。

### Rust 到 iOS 的构建与部署体验

考察自 `hex/ios/project.yml` 和 `ios-client/project.yml`：
- **做正经的 iOS 工作时，避免 `cargo-mobile2` 和 `dx bundle`：** 它们生成的模板 Xcode 工程很脆弱，一旦应用加入 Share Extension（`OpenCodeShare`）、自定义键盘扩展（`HEXKeyboard`）、App Group 或 Xcode Cloud（`ci_scripts/ci_post_clone.sh`）就会坏掉。
- **推荐的流水线（`XcodeGen` + `cargo` staticlib/XCFramework + `xcrun devicectl`）：**
  1. 在 `project.yml` 中声明式地定义 Xcode 工程（`XcodeGen`，`hex` 和 iOS 客户端都在用）。
  2. 把 Rust 编译为面向 `aarch64-apple-ios`（真机）和 `aarch64-apple-ios-sim`（模拟器）的 `staticlib`（`librune_app.a`），并配上头文件/Swift 桥接（Rust 拥有 `main` 时用 `objc2`，Swift 拥有 `@main` 时用 `uniffi` / `@_cdecl` C-ABI）。
  3. 模拟器迭代：`cargo build --target aarch64-apple-ios-sim` → `xcodebuild` → `xcrun simctl install booted ... && xcrun simctl launch booted ...`。
  4. 真机 iPhone 的 ProMotion 测试：`xcrun devicectl device install app --device <id> <App.app>` + `xcrun devicectl device process launch --device <id> --console <bundle-id>`，可以在 5 秒以内完成增量部署，并通过 USB-C 或 Wi-Fi 实时回传 stdout/stderr。

---

## 4. Web 深入（`rune-web`）

### 2026 年的 WebGPU
- **浏览器支持：** 截至 2026 年（包括 macOS 26 和 iOS 26 上的 **Safari 26**、Chrome 113+、Edge 113+ 和 Firefox 141+），WebGPU（`navigator.gpu`）在所有主流桌面和移动浏览器中默认启用。
- **回退：** 保留 `wgpu` 的 WebGL2 后端作为编译期/运行时回退（`Backends::BROWSER_WEBGPU | Backends::GL`），仅用于老旧的企业/Linux 浏览器，或没有 WebGPU 适配器的无头测试环境。
- **高 DPI canvas 尺寸（`ResizeObserver` 的 `devicePixelContentBoxSize`）：**如 `gpui_web/src/window.rs:161-163, 455-510` 所实现的，附加一个带 `{ box: "device-pixel-content-box" }` 的 `ResizeObserver`（在不支持 `devicePixelContentBoxSize` 的浏览器上回退到 `contentRect * window.devicePixelRatio`）。这样能避免在小数浏览器缩放比（如 110%、125%）下 1 像素舍入造成的模糊。

### Canvas 与 DOM 混合，以及原生滚动手感
- 把 UI 渲染到铺满视口的 `<canvas tabindex="-1" style="touch-action: none; user-select: none;">` 中（`gpui_web/src/window.rs:114-135`）。
- **Web 上的触控板与鼠标滚轮：** 浏览器的 `WheelEvent` 不直接暴露 macOS 的 `phase` / `momentumPhase`。区分触控板和离散鼠标滚轮的办法是：`event.deltaMode == WheelEvent.DOM_DELTA_PIXEL` 加上小数/高频的增量，对应 `DOM_DELTA_LINE`；并通过 `event.ctrlKey == true` 的 `wheel` 事件检测捏合缩放（浏览器对触控板双指捏合采用的标准约定）。

### Web 上的文本输入：隐藏 `<textarea>` 滑动镜像与 `EditContext`
- **2026 年 `EditContext` 的现状：** W3C 的 `EditContext` API 已在 Chromium（Chrome/Edge 121+）中发布，能把 IME 组合输入与 DOM 干净地解耦。但是 **Safari 26（WebKit）和 Firefox 仍不支持 `EditContext`**，这意味着任何生产环境的 Web 外壳都必须维护一个隐藏的 DOM 输入元素。
- **正确的架构：借用 `gpui_web/src/ime_mirror.rs`（`lines 1-198`）：**
  - 天真地使用一个空的隐藏 `<input>` 会破坏移动端软键盘（iOS Safari、Android Gboard），因为退格、滑行输入和自动更正在发出编辑之前都会检查光标周围的文本。
  - `gpui_web` 的 `ImeMirror` 创建一个固定 `1px × 1px`、`opacity: 0`、`font-size: 16px` 的 `<textarea>`（使用 `16px` 是为了避免移动端 Safari/Chrome 在聚焦时自动缩放视口；使用 `<textarea>` 而不是 `<input>` 是为了避免浏览器悄悄去掉 `\n`）。
  - 在触摸设备上（`matchMedia("(pointer: coarse)")`），它会设置 `inputmode="none"`，直到用户在可编辑控件上完成一次点按（不是滚动平移！）（`window.rs:81-86`、`ime_mirror.rs:119-123`）。
  - 它镜像当前选区前后各 `CONTEXT_CHARS = 512` 个 UTF-16 码元的滑动窗口（`ime_mirror.rs:40-48`），并把对 `<textarea>` 的写入每个事件循环轮次最多合并为一次（`schedule_sync`），因为每次写 `textarea.value` 都会重启浏览器的 IME 连接。

### Web 上的无障碍（DOM 镜像 / AccessKit）
- 原始的 `<canvas>` 对 VoiceOver、NVDA 和浏览器的页内查找都是不可见的。
- 把 Rune 的 `accesskit::TreeUpdate` 同步到一棵视觉隐藏（`opacity: 0; pointer-events: none; position: absolute`）、覆盖在 canvas 之上的 ARIA DOM 子树（使用 `accesskit_web` 或一个轻量的语义 DOM 投影器），这样屏幕阅读器、Tab 导航和移动端无障碍手势才能高亮出控件精确的边界框。

### WASM 二进制体积、启动与线程（`SharedArrayBuffer` / COOP-COEP）
- **Web 上默认单线程：** 要求 `SharedArrayBuffer`（用于 WASM pthreads / `rayon`）会迫使每个宿主页面都提供 `Cross-Origin-Opener-Policy: same-origin` 和 `Cross-Origin-Embedder-Policy: require-corp` 响应头。这些响应头会让 Rune 演示无法嵌入文档站点、GitHub Pages、iframe 或第三方博客。
  - **规则：** Rune 在 `wasm32-unknown-unknown` 上的核心布局、动画和渲染管线**必须在浏览器主线程上干净地运行，不依赖 `SharedArrayBuffer`**（`ForegroundExecutor` + `BackgroundExecutor` 以浏览器微任务 / `postMessage` / 通过消息传递的可选 Web Worker 为后盾，如 `gpui_web/src/dispatcher.rs`）。
- **二进制体积预算：** 去掉调试符号，用 `opt-level = "z"` 或 `"s"` + `lto = "fat"` + `wasm-opt -Oz` 编译，并以动态流式加载字体，而不是把几 MB 的 `.ttf` 嵌进 `.wasm`。首次加载的目标是 **Brotli 压缩后的 `.wasm` < 1.5 MB**。

---

## 5. Windows、Linux 与 Android

### Windows（`rune-windows`）

以 `gpui_windows`（13,187 LOC）为依据：
- **窗口与合成（`DirectComposition`）：**创建一个 Win32 `HWND`（`WS_EX_NOREDIRECTIONBITMAP`），配合 `IDCompositionDevice` / `IDCompositionTarget` / `IDCompositionVisual`（`gpui_windows/src/directx_renderer.rs:118-135`）。DirectComposition 加上 flip 模型交换链（`DXGI_SWAP_EFFECT_FLIP_SEQUENTIAL`、`DXGI_ALPHA_MODE_PREMULTIPLIED`）可以实现逐像素透明、Windows 11 的 Mica/Acrylic 背景（`DwmSetWindowAttribute` 搭配 `DWMWA_SYSTEMBACKDROP_TYPE`）以及流畅的缩放。
- **VSync 与帧节奏（`vsync.rs:1-85`）：**通过 `DwmGetCompositionTimingInfo`（`qpcRefreshPeriod`）查询显示器的刷新周期，并在专用的 VSync 线程上等待 `DwmFlush()`。正如 `gpui_windows/src/vsync.rs:45-58` 所指出的，当显示器休眠或被遮挡时，`DwmFlush()` 会立即返回（< 1 ms）；要检测 `elapsed < 1ms` 并回退到 `sleep(interval)`，这样应用就不会以 10,000 FPS 空转。
- **精确触摸板手势（`DirectManipulation`）：**在 Windows 上**不要**只依赖传统的 `WM_MOUSEWHEEL` / `WM_MOUSEHWHEEL`，它们没有手势阶段（`Began`/`Ended`），也没有触控板捏合缩放。借用 `gpui_windows/src/direct_manipulation.rs:1-160`：在 `HWND` 上创建 `IDirectManipulationManager` + `IDirectManipulationViewport`，并在 `pointer_type == PT_TOUCHPAD` 时于 `WM_POINTERHITTEST` 中调用 `viewport.SetContact(pointer_id)`。这样可以得到平滑的像素级精确平移、惯性和捏合缩放回调，并带有显式的手势阶段。
- **文本与 IME：** 用 DirectWrite（`IDWriteFactory5`）处理系统字体回退以及 ClearType/灰度对比度参数（`directx_renderer.rs:32-37`），并用 `ImmAssociateContextEx` / `ImmSetCandidateWindow`（`IMM32` + TSF 兼容）定位候选词窗口。
- **GPU 后端：** 在 DX12 上使用 `wgpu`（或在 Rune 的渲染器 trait 之后用直接的 DX11/DX12 后端），确保 `DXGI_ERROR_DEVICE_REMOVED` / `DEVICE_RESET` 会触发图集清空和强制整帧重绘（`gpui_windows/src/window.rs:68-75`）。

### Linux（`rune-linux`）

以 `gpui_linux`（16,422 LOC）为依据：
- **Wayland 优先，X11 回退：**事件循环基于 `calloop` 构建（`gpui_linux/src/linux/wayland/window.rs:10`）。通过 `wayland-client` + `wayland-protocols` 原生面向 Wayland：
  - `xdg_wm_base` / `xdg_toplevel` / `xdg_popup` 用于窗口和弹出层。
  - `wp_fractional_scale_v1` + `wp_viewporter`（`window.rs:21, 28`）用于清晰的原生小数缩放（125%、150%、175%），没有 XWayland 的模糊。
  - `wl_surface::frame` 回调（`pending_frame_callback`，`window.rs:136`）用于由合成器驱动的、逐显示器的 VSync。
  - `zwp_text_input_v3` 用于 IME 组合输入和候选词矩形定位（`set_cursor_rectangle`）。
  - `zxdg_toplevel_decoration_v1` 用于协商服务端与客户端的窗口装饰（`CSD`/`SSD`），另加 `zwlr_layer_surface_v1`（`wlr-layer-shell`），让 Rune 能构建 Linux 的状态栏、启动器和通知。
- **XDG 桌面 Portal（`ashpd`）：**借用 `gpui_linux/src/linux/xdg_desktop_portal.rs:1-150`：把 `ashpd` 的 D-Bus 监听器接入 `calloop`，以响应式地跟踪深色/浅色 `ColorScheme`、光标主题/大小、标题栏按钮布局，以及原生沙箱文件选择器（`org.freedesktop.portal.FileChooser`）和屏幕共享。

### Android（`rune-android`）
- **`GameActivity` / 自定义 `Activity` + `SurfaceView` 与 `TextureView`：**
  - 全屏 Rune 应用应使用一个轻量的 Kotlin `Activity` 承载 `SurfaceView`（它有自己的硬件合成器图层，避免额外的 GPU 纹理拷贝），并与 `Choreographer.getInstance().postFrameCallback` 同步以获得 120 Hz VSync。
  - 当 Rune 嵌入到滚动的 Jetpack Compose / Android `View` 层级中时，使用 `TextureView`（或带 `setZOrderMediaOverlay` 的 `SurfaceView`），让它参与视图裁剪和 alpha 过渡。
- **IME（`InputConnection`）与无障碍（`AccessibilityNodeProvider`）：**
  - Android 软键盘（Gboard、三星键盘）通过 `View.onCreateInputConnection(EditorInfo)` 通信，该方法返回一个有状态的 `BaseInputConnection`（`setComposingText`、`commitText`、`deleteSurroundingText`、`getExtractedText`）。纯原生的 `NativeActivity` 不通过 JNI 调用 Java/Kotlin `View` 就无法实现 `InputConnection`。
  - 配一个约 300 行的 Kotlin 宿主视图（`RuneSurfaceView.kt`），实现 `onCreateInputConnection` 和 `AccessibilityNodeProvider`（桥接到 `accesskit`），并通过 JNI 调用 `rune-android`。

---

## 6. 平台手感：用原生还是 Rune 自己的

| 关注点 | 使用 OS 原生 | 在 Rune 中构建（按平台调校） | 原因 |
|---|---|---|---|
| **滚动物理** | — | **Rune 自己的**，按平台参数化（`MacTrackpad`、`iOSMomentum`、`DesktopWheel`） | 提供确定性的 120 Hz 弹簧打断、程序化的滚动到元素和跨视图协同动画，同时匹配 iOS 的 `0.998` 减速 + `0.55` 橡皮筋数学，以及 macOS `NSEventPhase` 的惯性交接。 |
| **文本选区交互** | **OS IME 与移动端弹出工具条**（`UITextInput` / `UIMenuController` / `UIEditMenuInteraction`） | **Rune 渲染选区高亮、光标和桌面端手柄** | 在 iOS 上，从 `UITextInput` 返回 `selectionRectsForRange:`，就能让 UIKit 渲染原生放大镜和复制/粘贴/翻译胶囊，而 Rune 以 120 Hz 渲染字形和选区 quad。 |
| **上下文菜单** | **macOS**（`NSMenu`）**和 iOS**（`UIEditMenuInteraction` / `UIContextMenuInteraction`）**用 OS 原生**；Web/Win/Linux（或需要自定义富预览时）**用 Rune 自定义** | 按菜单配置 | macOS 用户期望原生 `NSMenu` 的半透明、贴屏幕边缘翻转和服务集成；富应用专属的命令面板使用 Rune 自己的浮层。 |
| **焦点环与键盘导航** | 遵循 OS 设置（`NSApplication.fullKeyboardAccessEnabled`、`UIAccessibilityIsReduceMotionEnabled`、Windows 高对比度） | **Rune 自己的焦点图与带动画的焦点环** | 只有 Rune 知道控件的几何和弹簧过渡；焦点环的粗细、颜色（`accentColor`）和 Tab 遍历规则会适配当前平台的惯例。 |
| **文件对话框、分享面板、权限** | **始终用 OS 原生**（`NSOpenPanel`/`NSSavePanel`、`UIActivityViewController`/`PHPickerViewController`、XDG FileChooser Portal、Web `<input type="file">`） | 绝不自定义 | 安全沙箱（TCC、App Sandbox、Wayland Portal、浏览器安全）要求使用原生 OS 选择器。 |

---

## 7. 借鉴与规避清单

### 借鉴
1. **Scrawl 由 `CATransaction` 同步的 `NSGlassEffectView` + `CAMetalLayer` 管线**（`scrawl/src/native/pill/mod.rs:447-453, 644-675, 1111-1147`）：`presentsWithTransaction = true`，在 `alphaValue = 0.0` 时先做一次 `window.displayIfNeeded()`，让 AppKit 构建出 `SDFLayer` + `CABackdropLayer`，再用 `CATransaction::begin() ... cmd.wait_until_scheduled(); drawable.present(); CATransaction::commit()` 实现零延迟的玻璃形变。
2. **启动器的非激活 `NSPanel` + 冷启动预热 + Quick Look 响应者链**（`launcher/native/Launcher.swift:26-75, 566-578`）：`canBecomeKey = true`、`canBecomeMain = false`、启动时一次不可见的预热 pass，以及 `QLPreviewPanel` 控制权转发。
3. **Makepad 在 macOS 14+ 上用 `CADisplayLink` 固定 120 Hz ProMotion**（`makepad/platform/src/os/apple/macos/macos_app.rs:1458-1482`）：把 `setPreferredFrameRateRange:` 固定为 `window.screen.maximumFramesPerSecond`，让 macOS 永远不会把自定义 GPU 视图限制到 30 Hz。
4. **GPUI 在 macOS 上用 `displayLayer:` 做的同步实时缩放流程**（`gpui_macos/src/window.rs:2058-2075, 2260-2285`）：在 `displayLayer:` 期间暂停 display link，打开 `presentsWithTransaction = true`，按新尺寸渲染，并在 AppKit 的缩放事务内提交。
5. **GPUI 在 iOS 上的 `GPUITextInputView`**（`gpui_ios/src/ios/text_input.rs:42-350`）：用 Rust 完整实现 `UITextInput`，带 `session_token` 戳记的 `UITextPosition`/`UITextRange`，以及延迟的 `reconcileTextInput`。
6. **GPUI Web 的 `ImeMirror` 滑动窗口隐藏 `<textarea>`**（`gpui_web/src/ime_mirror.rs:1-198`）：围绕选区的 512 个 UTF-16 码元上下文窗口、`font-size: 16px`、触摸屏上点按完成前保持 `inputmode="none"`，以及每帧单次写入的合并。
7. **GPUI Windows 的 `DirectManipulationHandler` 与 VSync 睡眠回退**（`gpui_windows/src/direct_manipulation.rs:1-160`、`vsync.rs:41-60`）：Windows 上原生的精确触摸板滚动/捏合阶段，以及对遮挡安全的 `DwmFlush()` 帧节奏。
8. **GPUI Linux 的 `calloop` + Wayland 小数缩放 + `ashpd` portal 流**（`gpui_linux/src/linux/wayland/window.rs`、`xdg_desktop_portal.rs`）：Wayland 协议与 D-Bus 桌面设置在事件循环中的干净集成。

### 规避
1. **避免把 `winit` 当作依赖。** 绕开它在 iOS 上缺失的 `UITextInput`、在 macOS 上不完整的 `NSTextInputClient`、缺少 `presentsWithTransaction` 缩放同步，以及无法作为轻量 `UIViewRepresentable` 挂载的问题，所花的力气比直接用 `objc2` / `web-sys` / `windows` / `wayland-client` 写薄外壳还多。
2. **避免在窗口关闭时销毁 `CVDisplayLink`**（`gpui_macos/src/display_link.rs:16-30`）；优先使用 macOS 14+ 的 `NSView.displayLinkWithTarget:selector:`（`CADisplayLink`），或逐显示器永不销毁的 `CVDisplayLink`。
3. **避免 Flutter 式的通用 N 层 `EmbedderViewSlice` 平台视图切片。** 分配中间的整屏 `CAMetalLayer`，并跨线程缓冲触摸事件（`FlutterPlatformViewsController.mm`），会增加内存、GPU 带宽和输入延迟。改用主线程上显式的底层与上层视图槽位。
4. **避免在 Web 上要求 `SharedArrayBuffer`（COOP/COEP 响应头）。** 它会让 Rune canvas 在没有自定义服务器响应头的情况下无法嵌入文档、博客和普通网页。
5. **避免用 `cargo-mobile2` 或 `dx bundle` 管理 iOS 工程。** 使用 `XcodeGen`（`project.yml`）+ `cargo` staticlib/XCFramework 脚本，让应用扩展（`OpenCodeShare`、`HEXKeyboard`）、entitlements 和 Xcode Cloud 像普通 Xcode 工程一样继续工作。

---

## 8. 对 Rune 的建议

### 8.1 自有薄外壳与 `winit`

**决定：编写 Rune 自己的薄平台外壳（`rune-platform-*`）。**
- **否决的备选方案（`winit` `0.31`）：** 否决的原因是，文本输入（`UITextInput` / `NSTextInputClient`）、实时缩放的事务同步（`presentsWithTransaction`）、原生材质（`NSGlassEffectView` / `UIGlassEffect`）以及 `UIViewRepresentable` / `NSViewRepresentable` 嵌入，都是架构上的承重墙，不是可以事后外挂的插件。
- **否决的备选方案（`SDL3`）：** 否决的原因是，它引入了庞大的 C 依赖，却没有解决 Apple/Web 原生文本输入、无障碍或 SwiftUI/UIKit 视图承载的问题。

### 8.2 外壳 API 表面（Rust trait）

让 `rune-core` 与平台外壳之间的边界保持窄：`rune_core::platform` 中大约 5 个 trait（以更干净、更精简的 `gpui/src/platform.rs` 为模型）：

```rust
pub trait Platform: 'static {
    fn run(&self, on_Ready: Box<dyn FnOnce(&mut AppContext)>);
    fn dispatcher(&self) -> Arc<dyn PlatformDispatcher>;
    fn open_window(&self, options: WindowOptions) -> anyhow::Result<Box<dyn PlatformWindow>>;
    fn displays(&self) -> Vec<Rc<dyn PlatformDisplay>>;
    fn clipboard(&self) -> &dyn PlatformClipboard;
    fn set_menus(&self, menus: Vec<Menu>, keymap: &Keymap);
}

pub trait PlatformWindow: 'static {
    fn bounds(&self) -> Bounds<LogicalPixels>;
    fn scale_factor(&self) -> f32;
    fn safe_area_insets(&self) -> Edges<LogicalPixels>;
    fn appearance(&self) -> WindowAppearance;
    fn request_frame(&self, FrameRequest); // ActiveAnimation (120Hz) vs SingleFrame
    fn draw(&mut self, scene: &Scene, glass_underlays: &[GlassRegion], native_overlays: &[NativeOverlay]);
    fn set_input_handler(&mut self, handler: Option<PlatformInputHandler>);
    fn set_cursor(&mut self, cursor: CursorStyle);
    fn trigger_haptic(&self, pattern: HapticPattern);
    fn update_accessibility_tree(&mut self, update: accesskit::TreeUpdate);
    // Callbacks registered by rune-core:
    fn on_frame(&mut self, cb: Box<dyn FnMut(FrameInfo)>);
    fn on_input(&mut self, cb: Box<dyn FnMut(PlatformInput) -> EventResult>);
    fn on_resize(&mut self, cb: Box<dyn FnMut(Size<LogicalPixels>, f32, Edges<LogicalPixels>)>);
}

pub trait PlatformTextInput {
    fn text_for_range(&mut self, range_utf16: Range<usize>, adjusted: &mut Option<Range<usize>>) -> Option<String>;
    fn selected_range(&mut self, ignore_marked: bool) -> Option<SelectionUtf16>;
    fn marked_range(&self) -> Option<Range<usize>>;
    fn replace_text_in_range(&mut self, range_utf16: Option<Range<usize>>, text: &str);
    fn replace_and_mark_text_in_range(&mut self, range_utf16: Option<Range<usize>>, new_text: &str, selected_utf16: Option<Range<usize>>);
    fn unmark_text(&mut self);
    fn bounds_for_range(&mut self, range_utf16: Range<usize>) -> Option<Bounds<LogicalPixels>>;
    fn character_index_for_point(&mut self, point: Point<LogicalPixels>) -> Option<usize>;
}
```
注意 `draw(&mut self, scene: &Scene, glass_underlays: &[GlassRegion], native_overlays: &[NativeOverlay])`：把原生玻璃/底层区域与 GPU 的 `Scene` 一起传入，能让 `rune-macos` 和 `rune-ios` 在与 Metal drawable 呈现**同一个 `CATransaction`** 内，同步 `NSGlassEffectView` / `UIVisualEffectView` 的 frame 和圆角半径（`scrawl/src/native/pill/mod.rs:1111-1147`）。

### 8.3 原生视图嵌入策略

支持两种互补的机制：
1. **Rune 嵌入原生（`RuneHostView`）：** 每个平台外壳都暴露一个构造函数，用来包装已有的原生视图（`UIView`、`NSView`、`<canvas>`、`HWND`、`SurfaceView`），而不是创建顶层 OS 窗口。在 iOS 和 macOS 上，提供一个薄的 Swift 包装（`RuneView: UIViewRepresentable` / `NSViewRepresentable`），让 iOS 客户端、`hex`、`scrawl` 和启动器今天就能把一个 120 Hz 的 Rune 视图放进任意 SwiftUI 页面，并共享一个进程级的 `MTLDevice` 和 `CADisplayLink`。
2. **原生嵌入 Rune（底层与上层槽位）：** 在 Rune 窗口内，支持声明式的 `NativeUnderlay`（用于 Metal pass 透明镂空之后的 `NSGlassEffectView` / `UIGlassEffect`、`AVPlayerLayer`、`MKMapView`）和 `NativeOverlay`（用于 Metal 图层之上的 `WKWebView`、系统选择器和 popover），在主线程上于 `CATransaction` 内同步。

### 8.4 平台顺序与工作量估算

| 优先级 | 平台外壳 | 估算规模 | 估算工作量 | 为何是这个顺序 |
|---:|---|---:|---:|---|
| **1** | **macOS（`rune-macos` + `rune-apple`）** | 约 4,500 LOC（`macos`）+ 约 2,000 LOC（`apple` 共享） | **2–3 周** | 本地编译/调试周期最快；直接为 `scrawl` 和启动器提供动力；建立与 iOS 共享的 `objc2` + `CAMetalLayer` + `CATransaction` + `NSGlassEffectView` + CoreText 基础。 |
| **2** | **iOS（`rune-ios` + `RuneKit` Swift 宿主）** | 约 3,000 LOC Rust + 约 400 LOC Swift | **2 周** | 复用 `rune-apple`（CoreText、Metal/wgpu、`dispatch2`、`objc2`）；可以在 iPhone 上验证 120 Hz ProMotion 的触摸/弹簧，并通过 `RuneView: UIViewRepresentable` 立即渐进式接入 iOS 客户端和 `hex`。 |
| **3** | **Web（`rune-web`，WASM + WebGPU）** | 约 3,500 LOC | **2 周** | Safari 26 + Chrome/Firefox/Edge 现在都支持 WebGPU；对交互式文档、动效 playground 和通过 Tailscale 或网页分享的零安装演示至关重要。 |
| **4** | **Windows（`rune-windows`）** | 约 6,500 LOC | **3–4 周** | macOS 之外最大的桌面用户群；`gpui_windows` 为 DirectComposition、`DwmFlush` VSync 和 `DirectManipulation` 触控板手势提供了完整蓝图。 |
| **5** | **Linux（`rune-linux`，Wayland 优先）** | 约 6,000 LOC（Wayland + `ashpd` portal） | **3 周** | 聚焦 Wayland（`xdg-shell`、`wp-fractional-scale-v1`、`text-input-v3`、`wlr-layer-shell`、`ashpd`）；推迟原生 X11，除非 XWayland 被证明满足不了特定用户。 |
| **6** | **Android（`rune-android`）** | 约 2,500 LOC Rust + 约 400 LOC Kotlin | **2–3 周** | 对 Kit 应用来说是最低的近期优先级；架构需求（JNI `InputConnection` + `Choreographer` + `SurfaceView`/`TextureView`）已经被第 1–3 步设计的 `PlatformWindow` 和 `PlatformTextInput` trait 容纳。 |

---

## 9. 开放问题

1. **macOS 26 / iOS 26 上多个 `NSGlassEffectView` 实例与 `NSGlassEffectContainerView`：** 当 Rune 窗口包含多个会形变并融合的浮动玻璃 pill（变形球效果）时，`GlassRegion` 是否应该把它们归入同一个 `NSGlassEffectContainerView` / `UIGlassContainerEffect` 底层？WindowServer 在 120 Hz 下最多能同时合成多少个玻璃区域，背景带宽才会开始丢帧？
2. **Swift 6.2 `@MainActor` 与 `RuneKit` 的互操作：** 在 iOS 客户端（`SWIFT_DEFAULT_ACTOR_ISOLATION: MainActor`）里，怎样用最干净、零样板的 Swift 宏或 `@MainActor` 包装，让 TCA 的 reducer/视图能驱动 `RuneView` 的状态属性，而不必跨 FFI 拷贝大缓冲区？
3. **Web 的 `EditContext` 渐进增强：** `rune-web` 是应该在 `window.EditContext !== undefined` 时使用 Chromium 的 `EditContext` API，并在 Safari/Firefox 上回退到 `ImeMirror`（`<textarea>`），还是在 Web 上统一使用 `ImeMirror`，以避免维护两套浏览器 IME 代码路径？
4. **Linux X11 支持：** 在 2026–2027 年，Wayland + XWayland 是否足以满足 Rune 的 Linux 目标，从而省下约 6,000 LOC 的旧式 X11/XCB/XIM 代码（`gpui_linux/src/linux/x11`），还是目标 Linux 用户仍然需要原生 X11 后端？
