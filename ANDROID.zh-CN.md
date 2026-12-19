# Android

> 本文为 [ANDROID.md](ANDROID.md) 的中文翻译，内容以英文原文为准。

Rune 在 Android 上原生运行，运行时不依赖 `winit` 的事件循环：一个小型 Kotlin 宿主（`dev.rune.RuneActivity` 和 `dev.rune.RuneView`）持有 Android `SurfaceView` 和 `Choreographer`，并通过 JNI 在 `ANativeWindow` 上直接驱动 Rune 的 `LayerHost`。

## 架构

- **Rust 宿主（`crates/rune/src/platform/android/`）**：
  - `machine.rs`：纯生命周期状态机，覆盖 surface 创建、尺寸变化/旋转、`surfaceDestroyed`/`surfaceCreated` 往返、配置变更时的分离/重新附加、`onPause`/`onResume`、Choreographer 调度去重、边距（insets）、深色模式和 Back 导航。
  - `host/`（`mod.rs`、`jni.rs`、`emit.rs`、`selection.rs`）：在 `JNI_OnLoad` 中通过 `RegisterNatives` 绑定的 JNI 桥，在 `App::try_run` 运行时把 `dev.rune.RuneView` 连接到 `AndroidSurface` 和 Activity 内的 `PageStack`。
  - `stack.rs`、`page.rs`（`page/`）：Activity 内的全屏页面栈，支持 `open_window`、`App::window`、`WindowHandle` 路由、Escape 优先的 Back 导航、`on_close_request` 和 `on_close`。
  - `input.rs`、`ime_window.rs`、`editor.rs`：`InputConnection` 按键/IME 转换、UTF-16 段落窗口缓存，以及 `EditorInfo`（`inputType` / `imeOptions`）映射。
  - `selection.rs`、`selection_jni.rs`：原生选区手柄、浮动 `ActionMode` 工具栏、`Magnifier` 和 4 秒光标手柄超时的纯状态机与 JNI 桥。
  - `a11y.rs`（配合 `crates/rune/src/a11y/android/`）：通过 Rune 自有的 `rune-a11y` Android JNI 桥（`jni-sys`）实现 TalkBack `AccessibilityNodeProvider` 和触摸探索悬停。
  - `haptics.rs`：通过 `View.performHapticFeedback` 和 `HapticFeedbackConstants` 分发触觉反馈。
  - `links.rs`：校验传入的 `Intent.ACTION_VIEW` URL，并以严格的 UTF-16 JNI 解码交给 `App::on_open_url`。
  - `logcat.rs`：把 `stdout`、`stderr` 和 Rust panic 转发到 Android logcat，tag 为 `Rune`。
- **嵌入式 surface（`rune::embed::LayerHost`）**：
  - 通过 `LayerHost::from_native_window` 接受 `ANativeWindow *`。
  - 支持 `LayerHost::detach_surface` 和 `LayerHost::attach_native_window`，使 `Runtime<S>`、应用状态和 GPU 设备在 Home/返回导致 surface 销毁后依然存活。
  - 在 uniform buffer 上限为 16 KiB 的适配器（Android GLES）上自动使用 `wgpu::Limits::downlevel_defaults()`，同时支持 Vulkan 和 GLES。
- **Kotlin 宿主（`crates/rune/android/src/main/java/dev/rune/`）**：
  - `RuneActivity`：全屏边到边的 `Activity`，请求 `Window.FEATURE_NO_TITLE` 和 `SOFT_INPUT_ADJUST_NOTHING`；从 manifest meta-data `dev.rune.lib_name` 读取共享库名；在配置变更重建时保留存活的 Rust 运行时（`onRetainNonConfigurationInstance` / `isChangingConfigurations`），同时干净地释放所有已销毁的 `Activity`/`RuneView` 引用；把 `Intent.ACTION_VIEW` 深度链接从 `onCreate`（当 `savedInstanceState == null` 时）和 `onNewIntent`（跳过 `FLAG_ACTIVITY_LAUNCHED_FROM_HISTORY`）转发给 `App::on_open_url`；在 Back 未被处理时把任务根 Activity 移到后台，使状态在从启动器重新进入后得以保留；并为 `RuneView` 启动 Storage Access Framework 文档选择器。
  - `RuneView`：`SurfaceView` + `Choreographer.FrameCallback`，转发 surface 生命周期、配置变更分离/重新附加（`detachForConfigChange` 和 `retainedHostToken` 构造参数）、显示密度、系统栏/显示刘海、软键盘 inset、深色模式、Back 按键、TalkBack `AccessibilityNodeProvider` / 悬停委托、触觉反馈、对外的 `Intent.ACTION_VIEW` 链接启动（`openUrl`）、传入的深度链接分发（`handleViewIntent`、`handleOpenUrl`），以及 Storage Access Framework 文档选取（`onDocumentPick`、`onDocumentPickActivityResult`、`deliverDocumentPick`、`openDocumentFd`）。
  - `RuneInputConnection`：直接实现 `InputConnection`，把 Android 软键盘（composing span、`replaceText`、周边文本查询）桥接到 `RuneView`。
  - `RuneSelectionOverlay`：原生主题的选区手柄 `PopupWindow`（48dp 触摸目标）、浮动 `ActionMode` 工具栏和 `Magnifier`（API 28+）。
  - `RuneClipboard` / `RuneClipboardProvider`：封装 Android 的 `ClipboardManager`，支持纯文本、HTML、敏感密文（`ClipDescription.EXTRA_IS_SENSITIVE`）、变更修订号（`OnPrimaryClipChangedListener`）、通过 `ContentResolver` 粘贴图片，以及通过未导出的 `ContentProvider` 复制图片。
  - `RuneCredentials`：为 `rune::credentials::Credentials::system()` 提供后端，使用不可导出的 `AndroidKeyStore` AES-256-GCM 密钥（每次写入使用全新的随机 96 位 IV，以规范化的 `(service, account)` 作为 GCM AAD）和 `MODE_PRIVATE` 的 `SharedPreferences`（`dev.rune.credentials.v1`）。启用 Android Auto Backup 的应用应排除 `dev.rune.credentials.v1.xml`，因为 Keystore 密钥不会跨设备迁移；无法恢复或被篡改的数据块会干净地以 `CredentialError::Failed` 呈现。
  - `RuneAppWidget`：进程级、不依赖 AndroidX 的桥，用于 `rune::android::{request_widget_update, notify_widget_view_data_changed}`，可从任意 Rust 线程广播显式的 `AppWidgetManager.ACTION_APPWIDGET_UPDATE` intent 并通知集合视图。
  - `RuneMediaPlayer` / `RuneHlsEngine`：不依赖 AndroidX 的硬件视频与音频播放，对渐进式文件/流使用 `MediaExtractor` + `MediaCodec` + `ImageReader` + `AudioTrack`；HLS 播放列表则自动路由到 Android 框架的 `MediaPlayer`（`NuPlayer`）+ 自有 `HandlerThread` 上的 `ImageReader`（`.m3u8` 快速路径，加上 `MediaExtractor` 抛出 `IOException` 时对 HTTP manifest 的有界嗅探），支持直播流、ABR 分辨率切换、元数据探测和静态帧解码，无需 Gradle 或 Media3/AndroidX AAR。
- **文档选择器（`Tx::pick_file`、`Tx::pick_files`、`Tx::pick_save_file`）**：
  - 基于句柄的对话框会启动 `ACTION_OPEN_DOCUMENT`（单选或多选，过滤扩展名映射为 MIME 类型）或 `ACTION_CREATE_DOCUMENT`（带建议文件名）。
  - 选中的 `content://` URI 被包装为 `FileHandle::from_provider`，由 `ContentResolver.openFileDescriptor(..).detachFd()` 支撑，通过 `std::fs::File` 直接流式读写，无需复制到应用缓存。
  - 基于路径的对话框（`open_file`、`open_files`、`save_file`、`open_folder`）会被拒绝并返回 `FileDialogError`。拥有自己 `Activity` 的嵌入宿主设置 `RuneView.onDocumentPick`，并通过 `onDocumentPickActivityResult` 或 `deliverDocumentPick` 交回结果。
- **用户在场/生物识别提示（`Tx::request_user_presence`）**：
  - 不依赖 AndroidX 的宿主辅助类（`RuneUserPresence`），由 `RuneActivity` 自动接线：
    - **API 30+**：当 `allow_device_credential` 为 `true` 时使用 `BiometricPrompt` 并设置 `setAllowedAuthenticators(BIOMETRIC_STRONG | DEVICE_CREDENTIAL)`（省略 `setNegativeButton`，Android 在与设备凭据同时使用时会拒绝它）；否则使用 `BIOMETRIC_STRONG` 加 `setNegativeButton`。
    - **API 29**：允许时使用 `BiometricPrompt` 并设置 `setDeviceCredentialAllowed(true)`（省略 `setNegativeButton`）；否则使用生物识别加 `setNegativeButton`。
    - **API 28**：仅生物识别请求使用 `BiometricPrompt`（带 `setNegativeButton`）；当 `allow_device_credential` 为 `true` 时，通过 `onActivityResult` 使用 `KeyguardManager.createConfirmDeviceCredentialIntent`。
    - **API 26–27**：当 `allow_device_credential` 为 `true` 时使用 `KeyguardManager.createConfirmDeviceCredentialIntent`；仅生物识别请求返回 `UserPresenceError::Unavailable`，而不会静默降级。
  - 进行中的 `BiometricPrompt` 请求在 `onPause()` 和 `onDestroy()` 时取消（API 26–28 上挂起的 `KeyguardManager` activity 结果能在启动系统凭据界面引起的暂停中存活，并在 `onDestroy()` 时取消）。结果在两侧均以请求 id 隔离。
  - 拥有自己 `Activity` 的嵌入宿主设置 `RuneView.onUserPresence`，并通过 `deliverUserPresenceSuccess`、`deliverUserPresenceCancelled`、`deliverUserPresenceUnavailable`、`deliverUserPresenceNotEnrolled`、`deliverUserPresenceLockedOut`、`deliverUserPresenceFailed` 或 `onUserPresenceActivityResult` 交付结果。
- **边距（insets）与 Back**：
  - 硬件系统栏和显示刘海映射到 `Cx::safe_area()`（`[top, right, bottom, left]`，单位 dp）。
  - 软键盘遮挡单独映射到 `Cx::keyboard_inset()`（距底部的 dp），使 `El::on_edge_drag` 区带保持绑定在硬件边框上，而视图可以用 `cx.safe_area()[2].max(cx.keyboard_inset())` 作内边距，获得焦点的文本框会自动滚动到键盘上方。
  - 折叠屏显示特性（`WindowLayoutInfo` / `FoldingFeature`）通过不依赖 AndroidX 的反射辅助类（`RuneDisplayFeatures`，由 `RuneActivity` 在 `onStart`/`onStop` 中启动/停止，支持 Vendor API 1 和 2+）以逻辑 dp 映射到 `Cx::display_features()`。在 `AndroidManifest.xml` 的 `<application>` 内声明 `<uses-library android:name="androidx.window.extensions" android:required="false" />`，使折叠屏设备暴露 window extensions，而非折叠屏设备不受影响（空列表）。嵌入宿主也可以调用 `RuneView.onDisplayFeaturesChanged(packed, density)`。在桌面端，可通过 `RUNE_DISPLAY_FEATURES="fold,vertical,half-opened,400,0,0,800"` 或 `Runtime::set_display_features` 在没有硬件的情况下预览布局。
  - 系统 Back 始终通过一个同步的零 dt 帧路由 `Key::Escape`，并询问运行时该按键是否被消费（`take_key_consumed`）。已消费（关闭模态框/面板、让获得焦点的文本框失焦、取消拖拽，或应用的 `on_key` 返回 `true`）时保持 Activity 打开并安排重绘；未消费（包括按钮等非文本控件保持焦点时）则委托给 Android 退出 Activity。

## 前置条件

- Rust target：
  ```sh
  rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android
  ```
- Android SDK（`ANDROID_HOME`），含一个 platform（`platforms/android-*`）和 build-tools（`aapt2`、`d8`、`zipalign`、`apksigner`）。
- Android NDK（`ANDROID_NDK_LATEST_HOME` 或 `$ANDROID_HOME/ndk/*`）。
- `PATH` 上有 `kotlinc` 和 `keytool`（JDK）。

## 构建并运行 `examples/android-hello`

不使用 Gradle 构建已签名的 debug APK：

```sh
bash scripts/android-run.sh --build-only --abi x86_64
```

在运行中的模拟器或已连接的设备上安装并启动：

```sh
bash scripts/android-run.sh --abi x86_64       # x86_64 emulator
bash scripts/android-run.sh --abi arm64-v8a    # arm64 device or emulator
bash scripts/android-run.sh --abi armeabi-v7a  # 32-bit ARM device (Android TV / Fire TV / Android Go)
adb logcat -s Rune
```

### 32 位 ARM 设备（`armeabi-v7a`）

Rune 支持 32 位 ARM Android target（`armv7-linux-androideabi`，NDK clang wrapper 前缀为 `armv7a-linux-androideabi`），面向 Android TV、Google TV、Fire TV 电视棒和 Android Go 设备，与 64 位 `arm64-v8a` 并存：

```sh
# Single-ABI helper script
bash scripts/android-run.sh --abi armeabi-v7a

# Universal release APK covering both 64-bit and 32-bit ARM devices
rune android build --release --abi arm64-v8a,armeabi-v7a
```

- **32 位 ARM 上可选的 `avif` feature**：在 `target_arch = "arm"` 上省略原生 `rav1d` 解码，因此带 `--features rune/avif` 的构建在 `armv7-linux-androideabi` 上可顺利通过。AVIF 容器探测（`probe_raster` / `probe_raster_with_format`）保持可用，而解码 AVIF 字节则会平稳地得到 `Image::error`。

### 调试符号、APK 体积与可选的紧凑打包（下载体积 vs. 安装体积）

默认情况下——无论 debug 还是 `--release` 构建——`rune android build`/`run` 和 `scripts/android-run.sh` 都会：

- **从 `lib/<abi>/*.so` 的暂存副本中剥离 `.debug_*`（DWARF）段**：打包前通过 NDK 的 `llvm-strip --strip-debug` 完成，主机上未剥离的 `target/<triple>/<profile>/lib<stem>.so` 保持不动，供 `lldb`、`ndk-stack` 和 `llvm-symbolizer` 使用（`.symtab` 和 `.eh_frame` 保持完整；如果 `llvm-strip` 不存在或执行失败，打包时会发出警告并回退到未剥离的 `.so`）。传入 `--keep-debug-symbols`（或 `keep_debug_symbols = true`，与 `--compact` 无关）可直接打包未剥离的 `.so`。
- **以未压缩且 16 KiB 对齐的方式存储 `lib/<abi>/*.so`**（`zipalign -P 16 4`）并运行 `d8`，让 Android 直接从 APK `mmap` 原生代码，安装时不必在设备存储上再解压出一份副本（保持安装后占用更小，并兼容 Android 15+ 的 16 KiB 页大小直接映射）。

| 模式 | APK 打包 | `target/` 中的 `.so`（主机符号化） | 取舍 |
| --- | --- | --- | --- |
| 默认 | 暂存副本 `llvm-strip --strip-debug`，未压缩且 16 KiB 对齐的 `.so`，`d8` | 保持不动（完整符号） | APK 小、安装后占用小；直接从 APK `mmap`；主机端完整符号化 |
| `--compact` | 暂存副本 `llvm-strip --strip-debug`，level-9 deflate 的 `.so` + R8 DEX，`extractNativeLibs="true"` | 保持不动（完整符号） | APK 下载体积最小；Android 在安装时把 `.so` 解压到应用存储 |
| `--keep-debug-symbols` | APK 中是未剥离的 `.so`（在未精简的开发构建上可能增加 ~800+ MiB DWARF） | 保持不动（完整符号） | DWARF 保留在 APK 内；消除 `.so` 过大的构建提示 |

#### 缩减开发构建的 `target/` 磁盘占用与链接时间

在本仓库之外创建的独立应用会继承 Cargo 默认的 `[profile.dev]`（每个依赖都是 `debug = 2`），在暂存阶段剥离之前，可能在 `target/` 中产生约 800+ MiB 未剥离的 `.so`。当未剥离的 `.so` 超过 250 MiB（且未设置 `--keep-debug-symbols`）时，`rune android` 会打印提示，建议采用与本仓库根 `Cargo.toml` 相同的 dev profile 拆分：

```toml
[profile.dev]
debug = "line-tables-only"

[profile.dev.package."*"]
debug = false
```

这会去掉依赖（`rune`、`wgpu`、`harfrust` 等）的 DWARF，缩小 `target/` 并加快链接，同时保留应用 crate 的 `file:line` 表用于主机符号化（`core::panic::Location` 的 panic 文件/行号字符串、`.symtab` 函数名、`debug_assert!` 和 logcat 均不受影响）。

#### 可选的紧凑打包标志

当最小化 APK 下载体积比直接从 APK 映射更重要时，可通过可组合的标志（或 `--compact` 简写）选择启用：

- `--compress-native-libs`（`compress_native_libs = true`）：以最高压缩率（level 9）对 `lib/<abi>/*.so` 和 `classes*.dex` 做 deflate 压缩，并在省略时暂存一份 `AndroidManifest.xml` 副本，在 `<application>` 上加入 `android:extractNativeLibs="true"`。如果 `AndroidManifest.xml` 显式设置了 `android:extractNativeLibs="false"`，打包会报错停止，而不会覆盖你的 manifest 决定。压缩后的库能显著减小 `.apk` 下载体积，但 Android 会在安装时把它们解压到应用存储（用更大的安装后磁盘占用和更长的安装时间，换掉直接从 APK `mmap`）。
- `--minify`（`minify = true`）+ 可重复的 `--proguard-rules <file>`（`proguard_rules = [...]`）：用 R8（来自 `build-tools/lib/d8.jar` 的 `com.android.tools.r8.R8`；若 R8 或 `java` 不可用，则警告并回退到 `d8`）收缩并优化 `classes*.dex`，合并 `aapt2 link --proguard` 生成的 manifest 规则、Rune 自带的 `crates/rune/android/proguard-rules.pro`（为 JNI/回调保留 `dev.rune.**`，并抑制仅编译期的 `org.jetbrains.annotations.**` 警告）以及任何使用方规则。收缩 DEX 不会改变原生库的解压或 `mmap` 行为。
- `--compact`（`compact = true`）：同时启用 `--compress-native-libs` 和 `--minify` 的简写（与 `--keep-debug-symbols` 无关）。
- `--keep-debug-symbols`（`keep_debug_symbols = true`）：跳过暂存阶段的 `llvm-strip --strip-debug`，直接打包未剥离的 `.so`。

```sh
# Cross-platform CLI (`rune android build`)
rune android build --release --abi arm64-v8a --compact
rune android build --release --abi arm64-v8a,armeabi-v7a
rune android build --release --abi arm64-v8a --minify --proguard-rules android/proguard-rules.pro
rune android build --abi arm64-v8a --keep-debug-symbols

# Repo helper script (`scripts/android-run.sh`)
bash scripts/android-run.sh --build-only --release --abi arm64-v8a --compact
```

等价的项目默认值可配置在 `Cargo.toml` 的 `[package.metadata.rune.android]` 下，或 `rune.toml` 的 `[android]` 下：

```toml
[android]
compact = true
# Or enable each tradeoff independently:
# compress_native_libs = true
# minify = true
# keep_debug_symbols = true
proguard_rules = ["android/proguard-rules.pro"]
```

## 编写 Android Rune 应用

把你的 crate 编译为 `cdylib`，并用 `rune::android_main!` 导出入口：

```rust,ignore
use rune::{App, AppSpec, Cx, El, col, text};

fn view(_: &(), cx: &mut Cx<()>) -> El {
    let [top, right, bottom, left] = cx.safe_area();
    let bottom = bottom.max(cx.keyboard_inset());
    col().w_full().h_full().pt(top).pr(right).pb(bottom).pl(left).child(text("Hello"))
}

pub fn start() {
    App::new(AppSpec::new("Hello", (360.0, 800.0), || (), view)).run();
}

rune::android_main!(start);
```

把 `crates/rune/android/src/main/java` 包含进你的 Android 工程，并声明 `dev.rune.RuneActivity`，带上 `android:theme="@android:style/Theme.DeviceDefault.NoActionBar"`（避免起始窗口出现标题栏；`RuneActivity` 同时也会请求 `Window.FEATURE_NO_TITLE`）、`<meta-data android:name="dev.rune.lib_name" android:value="your_crate" />` 和 `android:windowSoftInputMode="adjustNothing"`。

`RuneActivity` 会在 Activity 配置变更重建（旋转、语言区域、`fontScale`、深色模式或多窗口调整大小）时自动保留存活的 Rust 运行时，无需重新运行 `AppSpec::init`，从而保留已打开的页面、滚动偏移、焦点和文本输入，同时释放已销毁的 `Activity` 和 `RuneView`；并把 Android 13+ 按应用设置的 `LocaleManager.getApplicationLocales()`（排在 `Configuration.locales` 之前合并）同步到 `rune::system_languages()`、`rune_i18n::system_languages()` 和 `Cx::locale()`。仍建议在 `<activity>` 声明中加入 `android:configChanges="orientation|screenSize|screenLayout|smallestScreenSize|uiMode|keyboard|keyboardHidden|navigation|density|fontScale|locale|layoutDirection"`，作为避免常见变更时 Activity 重建开销的优化。

### 传入链接（`App::on_open_url` 与 `intent-filter`）

在 Rust 中注册 `App::on_open_url`，并在 `AndroidManifest.xml` 中为 `dev.rune.RuneActivity` 添加 `ACTION_VIEW` `<intent-filter>`（带上 `android:exported="true"` 和 `android:launchMode="singleTask"` 或 `"singleTop"`，使应用运行期间送达的链接路由到 `onNewIntent`，而不是产生重复的 activity）：

```xml
<activity
    android:name="dev.rune.RuneActivity"
    android:exported="true"
    android:launchMode="singleTask"
    android:windowSoftInputMode="adjustNothing">
    <meta-data
        android:name="dev.rune.lib_name"
        android:value="your_crate" />
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="myapp" />
    </intent-filter>
</activity>
```

- **冷启动与旋转**：`RuneActivity.onCreate` 仅在 `savedInstanceState == null` 时转发启动 intent，并在首帧之前交付，因此旋转或重建 activity 不会重放该链接。
- **最近任务（Recents）**：带有 `Intent.FLAG_ACTIVITY_LAUNCHED_FROM_HISTORY` 的 intent 会被忽略，因此从最近任务重新打开应用不会重放过期的深度链接。
- **热启动**：`RuneActivity.onNewIntent` 调用 `setIntent(intent)`，立即交付该 URI（包括对同一 URL 的重复打开），并唤醒下一帧。
- **App Links**：对于已验证的 `https://` 链接，在 `<intent-filter>` 上添加 `android:autoVerify="true"`，并带上 `<data android:scheme="https" android:host="example.com" />`。
- **嵌入宿主**：直接承载 `RuneView` 的 activity 可以调用 `runeView.handleViewIntent(intent)`（在 `savedInstanceState == null` 时的 `onCreate` 中以及 `onNewIntent` 中）或 `runeView.handleOpenUrl(url)`。
- **测试**：`adb shell am start -a android.intent.action.VIEW -d "myapp://callback?code=1"`。

### 传入的分享内容（`App::on_share` 与 `intent-filter`）

在 Rust 中注册 `App::on_share`，并在 `AndroidManifest.xml` 中为 `dev.rune.RuneActivity` 添加 `ACTION_SEND` 和/或 `ACTION_SEND_MULTIPLE` 的 `<intent-filter>` 块（带上 `android:exported="true"` 和 `android:launchMode="singleTask"` 或 `"singleTop"`，使应用运行期间送达的分享路由到 `onNewIntent`）：

```xml
<intent-filter>
    <action android:name="android.intent.action.SEND" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType="text/plain" />
</intent-filter>
<intent-filter>
    <action android:name="android.intent.action.SEND" />
    <action android:name="android.intent.action.SEND_MULTIPLE" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType="image/*" />
</intent-filter>
```

- **载荷**：`App::on_share` 收到一个 `SharedContent`，包含 `text`（`EXTRA_TEXT`）、`subject`（`EXTRA_SUBJECT`）、`html`（`EXTRA_HTML_TEXT`）、`mime`（`Intent.type`）以及 `files: Vec<FileHandle>`（`EXTRA_STREAM` 和 `ClipData` 的 `content://` URI，按顺序去重）。
- **文件**：每个分享的流都以只读 `FileHandle` 的形式到达，由 `ContentResolver.openFileDescriptor(uri, "r")` 支撑（`.name()`、`.mime()` 和 `.size()` 由 `ContentResolver` / `OpenableColumns` 填充，`.writer()` 返回 `io::ErrorKind::Unsupported`）。请异步（`FileHandle::read` / `read_range`）或在工作线程上读取文件，而不要阻塞 UI 线程。
- **冷启动、旋转、最近任务和热启动**：规则与 `App::on_open_url` 完全相同（`onCreate` 中 `savedInstanceState == null`、跳过 `FLAG_ACTIVITY_LAUNCHED_FROM_HISTORY`、通过 `onNewIntent` 交付实时分享）。
- **嵌入宿主**：直接承载 `RuneView` 的 activity 可以在 `onCreate`（当 `savedInstanceState == null` 时）和 `onNewIntent` 中调用 `runeView.handleShareIntent(intent)`。
- **测试**：`adb shell am start -a android.intent.action.SEND -t text/plain --es android.intent.extra.TEXT hi <pkg>/dev.rune.RuneActivity`。

### 主屏幕小组件（`AppWidgetProvider`）

Android 主屏幕小组件以 `RemoteViews` 的形式在启动器进程内渲染，而不是在进程内的 GPU `SurfaceView` 中；启动器广播可能在没有 `Activity` 或 Rune `Runtime` 运行时唤醒你的进程。请把小组件渲染放在应用自有的小型 Kotlin `AppWidgetProvider` 中，通过 `rune.toml` 的 `[android]` 下 `sources = ["android/src"]` 和 `res = "android/res"`（或 `Cargo.toml` 的 `[package.metadata.rune.android]`）随应用一起打包，这样小组件更新在冷广播时不会加载你的 Rust `.so`；再通过 `rune::android::request_widget_update`（集合类小组件还有 `rune::android::notify_widget_view_data_changed`）从 Rust 触发刷新。

1. **在 UI 线程之外写入原子快照并从 Rust 触发刷新**：在 `rune::task::spawn` 内，把 JSON（或其他紧凑快照）写入 `rune::android::files_dir()` 内的临时文件，用 `std::fs::rename` 原子地替换现用快照，并调用 `rune::android::request_widget_update`：

```rust,ignore
#[cfg(target_os = "android")]
fn publish_inbox_widget(unread: u32, headline: String) {
    use std::sync::atomic::{AtomicU64, Ordering};
    static NEXT_TMP: AtomicU64 = AtomicU64::new(1);

    let _ = rune::task::spawn("widget-snapshot", move || {
        let Some(dir) = rune::android::files_dir() else { return };
        let seq = NEXT_TMP.fetch_add(1, Ordering::Relaxed);
        let tmp = dir.join(format!("widget_snapshot.{}.{}.tmp", std::process::id(), seq));
        let dst = dir.join("widget_snapshot.json");
        let payload = serde_json::json!({ "unread": unread, "headline": headline }).to_string();
        if std::fs::write(&tmp, payload).is_ok() && std::fs::rename(&tmp, &dst).is_ok() {
            let _ = rune::android::request_widget_update(".InboxWidgetProvider");
            // For ListView / GridView / StackView widgets, pass the generated R.id.* value:
            // let _ = rune::android::notify_widget_view_data_changed(".InboxWidgetProvider", list_view_id);
        } else {
            let _ = std::fs::remove_file(&tmp);
        }
    });
}
```

2. **在 Kotlin 中不调用 `System.loadLibrary` 读取快照，并把点击深度链接到 `RuneActivity`**：把 provider 放在 `android/src/.../InboxWidgetProvider.kt`，把布局/provider XML 放在 `android/res/layout/widget_inbox.xml` 和 `android/res/xml/inbox_widget_info.xml`：

```kotlin
package com.example.myapp

import android.app.PendingIntent
import android.appwidget.AppWidgetManager
import android.appwidget.AppWidgetProvider
import android.content.Context
import android.content.Intent
import android.net.Uri
import android.widget.RemoteViews
import dev.rune.RuneActivity
import java.io.File
import org.json.JSONObject

class InboxWidgetProvider : AppWidgetProvider() {
    override fun onUpdate(context: Context, manager: AppWidgetManager, appWidgetIds: IntArray) {
        val snapshot = File(context.filesDir, "widget_snapshot.json")
        val json = runCatching { JSONObject(snapshot.readText()) }.getOrNull()
        val unread = json?.optInt("unread", 0) ?: 0
        val headline = json?.optString("headline", "No new messages") ?: "No new messages"

        val openIntent = Intent(Intent.ACTION_VIEW, Uri.parse("myapp://inbox/42"), context, RuneActivity::class.java)
        val pending = PendingIntent.getActivity(
            context,
            0,
            openIntent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
        )

        for (id in appWidgetIds) {
            val views = RemoteViews(context.packageName, R.layout.widget_inbox)
            views.setTextViewText(R.id.widget_unread, unread.toString())
            views.setTextViewText(R.id.widget_headline, headline)
            views.setOnClickPendingIntent(R.id.widget_root, pending)
            manager.updateAppWidget(id, views)
        }
    }
}
```

3. **在 `AndroidManifest.xml` 中注册 `<receiver>`，并在 `App::on_open_url` 中处理点击**：在 `<application>` 内声明 provider，并像 [传入链接](#传入链接appon_open_url-与-intent-filter) 所示，在 `dev.rune.RuneActivity` 上添加匹配的 `<intent-filter>`（例如 `<data android:scheme="myapp" />`）：

```xml
<receiver
    android:name=".InboxWidgetProvider"
    android:exported="false">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
    <meta-data
        android:name="android.appwidget.provider"
        android:resource="@xml/inbox_widget_info" />
</receiver>
```

- **线程安全与空操作行为**：`request_widget_update` 和 `notify_widget_view_data_changed` 使用在 `RuneView` 内于 UI 线程初始化的进程级缓存 `RuneAppWidget` 桥，因此后台的 `rune::task::spawn` 调用绝不会在工作线程上执行 `FindClass`。如果没有已固定的小组件实例、provider 类名无效，或 `RuneView` 尚未初始化，二者都会干净地返回 `false`。
- **无需 AndroidX**：该模式只使用框架的 `android.appwidget.*` API，并可直接配合 `rune android build`（`sources = ["android/src"]`、`res = "android/res"`）使用。

### 剪贴板图片复制（`RuneClipboardProvider`）

纯文本、HTML、敏感密文复制和图片粘贴开箱即用。若还要在 Android 上支持 `Tx::copy_image` 和富图片复制，请在 `AndroidManifest.xml` 的 `<application>` 内声明 `dev.rune.RuneClipboardProvider`（不导出，并启用临时 URI 授权，使只有执行粘贴的应用能读取该图片）：

```xml
<provider
    android:name="dev.rune.RuneClipboardProvider"
    android:authorities="${applicationId}.rune.clipboard"
    android:exported="false"
    android:grantUriPermissions="true" />
```

不使用 Gradle 而直接用 `aapt2` 打包时，请用你的 manifest `package` 名替换 `${applicationId}`（例如 `dev.rune.hello.rune.clipboard`）。省略 `<provider>` 条目的应用在复制图片时会收到 `CopyImageError::Failed`，不会崩溃，也不会修改现有剪贴板。

### 生物识别认证（`USE_BIOMETRIC`）

调用 `Tx::request_user_presence` 的应用应在 `AndroidManifest.xml` 中声明普通权限 `USE_BIOMETRIC`（API 28+ 上 `BiometricPrompt` 需要）：

```xml
<uses-permission android:name="android.permission.USE_BIOMETRIC" />
```

没有该权限时，`BiometricPrompt` 会抛出 `SecurityException`，Rune 将其报告为 `UserPresenceError::Failed`。在桌面端、iOS 和 web 上，`Tx::request_user_presence` 在 v1 中返回 `UserPresenceError::Unavailable`。

### 网络可达性（`ACCESS_NETWORK_STATE`）

读取 `Cx::network_status()` 或订阅 `App::on_network_change` 的应用应在 `AndroidManifest.xml` 中声明普通权限 `ACCESS_NETWORK_STATE`：

```xml
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

没有该权限时，`ConnectivityManager` 查询会因 `SecurityException` 失败，`RuneView` 会让 `Cx::network_status()` 停留在 `NetworkStatus::UNKNOWN`。

### 性能与高刷新率（120 Hz）

- **显示节拍、呈现卸载与刷新率投票**：`RuneView` 通过 `Choreographer.FrameCallback` 严格按需调度帧，并转发 `frameTimeNanos` 延迟，把 Rune 的 `FrameClock` 锚定到 vsync 边沿。在 Vulkan surface 上处理普通帧时，`AndroidSurface` 把 `encoder.finish()`、`queue.submit()` 和 `queue.present()` 交给专用的 `PresentWorker` 线程（尽力提升到接近 `THREAD_PRIORITY_URGENT_DISPLAY` / `THREAD_PRIORITY_DISPLAY`，不会降低继承而来的更高优先级；在下一次 acquire、resize、重新配置或 surface 分离之前先排空），使 Android UI 线程立即回到 Choreographer 和触摸分发，而不会卡在 `vkQueuePresentKHR` 之后。在 Android 11+（API 30+）上，当高于 60 Hz 时，`RuneView` 通过 `Surface.setFrameRate`（`FRAME_RATE_COMPATIBILITY_DEFAULT`，API 31+ 上再加 `CHANGE_FRAME_RATE_ONLY_IF_SEAMLESS`）为当前物理分辨率下活动显示器支持的最高刷新率投票，并在 `onPause` / `surfaceDestroyed` 时清除投票，使 LTPO 面板在后台或空闲时干净地降频。当 Vulkan 交换链声明支持时，`AndroidSurface` 配置 `PresentMode::Mailbox`（否则回退到 `AutoVsync`，绝不使用 `Immediate`）。在 Android 13+（API 33+）上，宿主还会通过 `libandroid.so` 动态打开 ADPF `APerformanceHintSession`，覆盖 UI 线程和 `PresentWorker`（在 API 34+ 上通过 `setThreads` 更新其线程列表，对照当前刷新预算上报每帧 CPU/呈现的合并耗时，并在 API 36+ 上当手势或帧在空闲 `>= 500 ms` 后唤醒时发出 `notifyWorkloadReset(cpu=true, gpu=true)`），同时硬件 Vulkan 把瓦片和浮层 chip 的 span 拆分到无描边的 `PinnedRect` / `PinnedGlyphAtlas` / `PinnedImageFast` 管线上。
- **图片网格**：已解码的预乘 `ImageCache` 图片和带 alpha 着色的蒙版，通过单次硬件双线性 `textureSampleLevel` 采样，并钳制在每个图集槽位自身的纹素中心（`[lo + 0.5, hi + 0.5]`）——无需图集边距，即使在小数设备像素矩形和缩放缩略图上也只有单次采样的开销——并且在 `Rgba8Unorm` 交换链上，`srgb_encode` 对每个过滤后的像素只运行一次（着色蒙版则跳过），而不是每次采样都运行。精确 1:1、设备像素对齐的实例（包括直通 alpha 的 `Pixels`）在 GPU 上传时同样会继续提升为单次采样的 `IMAGE_FLAG_NEAREST`。对于滚动网格中的大照片，请通过 `ImageCache::file_scaled` 按接近渲染像素宽度解码缩略图。
- **过度绘制与圆角**：在全屏滚动期间，避免在全出血的不透明图片后面使用不透明的根或卡片背景填充，并把 `El::radius` 直接放在图片元素上，而不是给每个瓦片包一层 `clip_rounded`。

### 截屏排除（`FLAG_SECURE`）

传入 `App::exclude_from_capture(true)` 或 `WindowSpec::exclude_from_capture(true)`，或在运行时通过 `WindowHandle::set_exclude_from_capture(bool)` 切换，即可在截图、录屏、投屏和最近任务缩略图中隐藏应用内容：

- 在首帧之前于 `RuneView` 内应用（并在 `onAttachedToWindow` 时重新应用），同时通过承载 `Activity` 窗口上的 `Window.addFlags(WindowManager.LayoutParams.FLAG_SECURE)` / `Window.clearFlags(WindowManager.LayoutParams.FLAG_SECURE)` 以及 `RuneView` 上的 `SurfaceView.setSecure(bool)` 实现。
- 运行时切换会更新现用的 `Activity` 窗口并刷新 `SurfaceView` 合成器层，无需重建 `Activity`，也不会丢失 Rust 应用状态。
- 对于叠放的 Activity 内页面（`open_window` / `App::window`），只要有任何可见页面请求截屏排除，`FLAG_SECURE` 就保持生效，直到没有页面请求时才清除。

### 半透明 surface

通过 `App::window_options` 或 `WindowSpec::options` 传入 `WindowOptions::default().transparent(true)`（并让根元素不带不透明填充），即可把逐像素 alpha 合成到 `RuneView` 后面的内容之上：

- `RuneView` 会自动把其 `SurfaceHolder` 格式切换为 `PixelFormat.TRANSLUCENT`（`setSurfaceTranslucent(true)`）。
- Rune 把 surface 清除为透明黑（`[0, 0, 0, 0]`），并配置半透明的交换链合成 alpha 模式（Vulkan 上为 `PreMultiplied`、带直通 alpha 转换的 `PostMultiplied` 或 `Inherit`；GLES 上为预乘的 EGL buffer 合成）。
- 承载的 Android `Window` 也必须允许半透明，其背后的内容才能透出：对于浮层窗口（如 `TYPE_ACCESSIBILITY_OVERLAY`），设置 `WindowManager.LayoutParams.format = PixelFormat.TRANSLUCENT` 和透明窗口背景；对于 `Activity`，使用半透明主题（`android:windowIsTranslucent="true"`、`android:windowBackground="@android:color/transparent"`）。在同一窗口内把 `RuneView` 合成到同级 Android `View` 之上时，请对 `RuneView` 调用 `setZOrderOnTop(true)`（或在另一个 `SurfaceView` 之上时调用 `setZOrderMediaOverlay(true)`）。
- `View.alpha` 会对整个 surface 层统一相乘，并不会启用逐像素的 surface 透明；请让 `View.alpha` 保持 `1.0`，改用 `WindowOptions::transparent`。

### Android TV（D-pad / 遥控器导航与 Leanback）

Rune 把硬件 D-pad 和电视遥控器按键从 `RuneView` 转发到其焦点系统，使同一个二进制可以在手机、平板、Android TV 和 Fire TV 上运行：

- **按键映射**：
  - `KEYCODE_DPAD_UP` / `DOWN` / `LEFT` / `RIGHT` -> `Key::Up` / `Down` / `Left` / `Right`。
  - `KEYCODE_DPAD_CENTER`（Select/OK）、`KEYCODE_ENTER`、`KEYCODE_NUMPAD_ENTER` -> `Key::Enter`。
  - 系统 **Back** -> `Key::Escape`（未消费的 Back 会通过 `RuneActivity` 退出/把任务移到后台）。
  - `KEYCODE_MENU` -> `Key::ContextMenu`。
  - `KEYCODE_MEDIA_*`（Play/Pause、Play、Pause、Stop、Next、Previous、Rewind、Fast-Forward）-> 通过 `App::media_keys(true)` 选择启用时为 `Key::Media(...)`。
- **2D 空间焦点与冷启动**：
  - 在根或网格/货架容器上添加 `.directional_focus()`（`El::directional_focus`），并把卡片/按钮标记为 `.focusable(true)`。
  - 未处理的方向键会把焦点按几何位置移动到最近的可达后代（按主轴距离和正交对齐加权），自动把屏幕外的纵向和横向（`scroll_x`）目标滚动到可见，跳过禁用/隐藏/惰性元素，并保持在激活的模态框内部。获得焦点的 `TextEdit` 输入框、滑块和 `El::focus_group` 控件保持自己的方向键处理。
  - 冷启动时（没有任何元素有焦点），按下任意无修饰键的 D-pad 方向键会自动进入可达的 `directional_focus` 范围——若存在 `El::autofocus()` 后代则聚焦它，否则 `Down`/`Right` 聚焦第一个可聚焦后代，`Up`/`Left` 聚焦最后一个。`RuneActivity` 在启动时调用 `runeView.requestFocus()`，使 D-pad 事件无需先点按就能到达。
  - 启用 `cx.press_on_return()`（或逐控件的 `El::press_on_return()`），使 `KEYCODE_DPAD_CENTER` / `Key::Enter` 对获得焦点的控件触发 `on_press`。
- **可见的焦点样式（与悬停区分）**：
  - 使用 `Cx::focus_ring`、`El::focus_ring` / `focus_ring_radius`、`El::focus_fill` 和 `El::focus_border` 做仅限键盘/遥控器（`:focus-visible`）的样式，或使用 `El::on_focus_change` + `Tx::focus_visible()` 实现自定义的卡片抬升/缩放动画。
  - 在 Android TV（`UI_MODE_TYPE_TELEVISION`）和非触摸设备（没有 `FEATURE_TOUCHSCREEN` 的 `TOUCHSCREEN_NOTOUCH`）上，`RuneView` 会自动报告 `Cx::touch_controls() == false`，使响应式视图可以调整目标尺寸和外围界面（如果之后收到任何触摸事件，则会动态翻转为 `true`）。
- **Leanback manifest 与 banner**：
  - 提供 320x180 px 的 `xhdpi` 横向 banner（`res/drawable-xhdpi/tv_banner.png`），把触摸屏标记为可选，声明 `android.software.leanback`（手机 + 电视共用 APK 用 `required="false"`，仅电视用 `"true"`），并在 `dev.rune.RuneActivity` 上添加 `LEANBACK_LAUNCHER`：

```xml
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<uses-feature android:name="android.software.leanback" android:required="false" />

<application
    android:banner="@drawable/tv_banner"
    android:theme="@android:style/Theme.DeviceDefault.NoActionBar">
    <activity
        android:name="dev.rune.RuneActivity"
        android:exported="true"
        android:windowSoftInputMode="adjustNothing">
        <meta-data android:name="dev.rune.lib_name" android:value="your_crate" />
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
            <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

### 实时检查与自动化（通过 `adb forward` / `iproxy` 使用 `--inspect-socket`）

Rune 在 Android 和 iOS 上提供桌面端 `--inspect-socket`（`rune-inspect` v2 JSON-RPC）的命令词汇（`hello`、`windows`、`tree`、`tree.diff`、`find`、`action`、`input`、`snap`、`capture.save`、`wait`、`clock`、`window.appearance`），使同一套测试脚本可以驱动桌面和真机，而无需系统级输入注入权限。

#### 安全与可选启用规则

- **默认从不启用：** Android 和 iOS 都不会在未显式选择启用时打开监听。
- **仅限 debug / 工具构建：** 在 release 构建中拒绝绑定，除非使用 `--features rune/tooling`（或 `rune/hot`）编译。在 Android 上，`RuneActivity` 和 `RuneView` 在转发 Intent extra 之前还额外要求 `ApplicationInfo.FLAG_DEBUGGABLE`。
- **严格仅限回环：** 监听器只绑定到 `localabstract:<name>`（Android 抽象 Unix socket）、`127.0.0.1:<port>` 或 `[::1]:<port>`。通配地址（`0.0.0.0`、`::`）、局域网/广域网 IP 和主机名都会被拒绝。
- **有界分帧与确定性拆除：** 沿用与桌面端相同的每行 1 MiB 请求上限、客户端/在途预算，以及在分离/销毁时确定性的监听器关闭。

#### Android 工作流（`adb forward`）

1. 用三种方式之一开启这项可选启用的检查（优先级顺序：`App::inspect_socket` > Intent extra > `RUNE_INSPECT_SOCKET`）：
   - **Intent extra（无需改代码，仅限可调试 APK）：**
     ```bash
     adb shell am start -n your.package/dev.rune.RuneActivity \
       --es dev.rune.INSPECT_SOCKET localabstract:rune-inspect
     ```
     （如果你更喜欢回环 TCP，也可以传入 `127.0.0.1:9222`。）
   - **Rust builder API：**
     ```rust
     App::new(spec)
         .inspect_socket("localabstract:rune-inspect")
         .run();
     ```
2. 用 `adb forward` 通过 USB 转发一个本地主机 TCP 端口：
   ```bash
   # Abstract Unix socket (recommended on Android — no network permission needed)
   adb forward tcp:9222 localabstract:rune-inspect

   # Or loopback TCP if you bound 127.0.0.1:9222 on device
   adb forward tcp:9222 tcp:9222
   ```
3. 用标准的 `rune inspect` CLI（或任意以换行分隔的 JSON-RPC 2.0 客户端）驱动运行中的手机：
   ```bash
   rune inspect --socket tcp://127.0.0.1:9222 hello
   rune inspect --socket tcp://127.0.0.1:9222 tree
   rune inspect --socket tcp://127.0.0.1:9222 input --file scenario.json
   rune inspect --socket tcp://127.0.0.1:9222 wait --text "Done" --idle
   rune inspect --socket tcp://127.0.0.1:9222 snap /data/user/0/your.package/cache/screen.png
   ```
4. 完成后移除端口转发：
   ```bash
   adb forward --remove tcp:9222
   ```

#### iOS 工作流（`iproxy` / 模拟器）

iOS 共用同一个 `rune-inspect` v2 协议和 `App::inspect_socket("127.0.0.1:9222")`（或在 debug/工具构建中使用启动环境变量 `RUNE_INSPECT_SOCKET=127.0.0.1:9222`）：

- **iOS 模拟器（共用 macOS 主机回环）：**
  ```bash
  SIMCTL_CHILD_RUNE_INSPECT_SOCKET=127.0.0.1:9222 xcrun simctl launch booted your.bundle.id
  rune inspect --socket tcp://127.0.0.1:9222 tree
  ```
- **通过 USB 连接的 iOS 真机（来自 `libusbmuxd` 的 `iproxy`）：**
  ```bash
  # Launch with RUNE_INSPECT_SOCKET=127.0.0.1:9222 (or App::inspect_socket("127.0.0.1:9222"))
  iproxy 9222 9222
  rune inspect --socket tcp://127.0.0.1:9222 hello
  rune inspect --socket tcp://127.0.0.1:9222 input --file scenario.json
  ```
