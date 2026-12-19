# 将 Electron 应用迁移到 Rune

> 本文为 [ELECTRON.md](ELECTRON.md) 的中文翻译，内容以英文原文为准。

把 Electron 桌面应用移植到 Rune，需要替换两层：浏览器 UI 和 Electron 主进程（`app`、`BrowserWindow`、`Menu`、`Tray`、`Notification`、`dialog`、`clipboard`、`shell`、`globalShortcut`、`powerMonitor`、`safeStorage`）。

Rune 直接用 Rust 覆盖了 Electron 主进程的大部分能力。可以从 [`examples/electron-port`](examples/electron-port) 入手，这是一个可运行的桌面应用，把共享状态多窗口编辑、窗口几何恢复、原生菜单、上下文菜单、托盘项、后台通知、深度链接、未保存更改提示和任务栏徽标串在了一起。

## 一个进程取代主进程 + 渲染进程

Electron 把应用拆成一个 Node 主进程和一个或多个 Chromium 渲染进程，二者通过 `ipcMain`、`ipcRenderer`、`contextBridge` 和 preload 脚本相连。

Rune 只运行一个原生进程：

- **直接修改状态取代 IPC：** UI 事件处理函数（`El::on_press`、`El::on_edit`、`App::on_key`、`MenuItem`、`Tx::popup_menu`、`App::on_open_url`）在 UI 线程上以 `&mut S` 和 `&mut Tx` 运行。没有序列化边界、preload 脚本或通道注册表。
- **共享状态多窗口：** 用 [`App::shared_window`](crates/rune/src/app.rs) 注册次级窗口（或使用 [`SharedWindowSpec<S>`](crates/rune/src/window/spec/shared.rs)，通过 [`Tx::open_shared_window`](crates/rune/src/el/tx/window.rs) / [`AppHandle::open_shared_window`](crates/rune/src/app/handle.rs) 动态打开）。在任意窗口中修改 `S`，会自动把所有同级窗口标记为脏，并唤醒它们绘制下一帧。读取 `Cx::window_key()` / `Tx::window_key()`（或 `App::turn_scope_with_key`）即可区分各窗口自己的视图状态。
- **独立状态多窗口：** 当各窗口拥有不同的状态类型时（例如主笔记窗口和悬浮启动器面板），使用 [`rune::run_windows`](crates/rune-devtools/src/tooling.rs)、[`App::window`](crates/rune/src/app.rs) 或 [`rune::open_window`](crates/rune/src/window/spec/erased.rs)，并通过 `AppHandle<T>::update` 在窗口之间通信。
- **后台工作在不阻塞帧的前提下到达 UI：** 文件系统 I/O、网络请求、凭据存储调用和耗时的启动工作都要放在 UI 线程之外。从 [`App::on_ready`](crates/rune/src/app/hooks.rs)（第 1 帧之后）开始启动后置工作，在 [`rune::task::spawn`](crates/rune-core/src/task.rs)（异步请求的 latest-wins 语义用 [`rune::Latest`](crates/rune/src/lib.rs)）上运行任务，再用 [`AppHandle::update`](crates/rune/src/app/handle.rs) 或 `AppHandle::update_if` 把状态更新推回来。用 `tx.instant()` 落地启动初期的数据，让启动过程保持静止。对于不应触发 `view` 重建的 60–120 Hz 数据流，直接写入 `Live<T>` 或 `LiveText`。

### Electron IPC 与 Rune 后台任务对比

Electron（`preload.js` + `main.js`）：

```js
// Renderer
const text = await window.api.readFile(path);

// Main
ipcMain.handle('fs:read', async (_event, path) => fs.promises.readFile(path, 'utf8'));
```

Rune（单进程，无 IPC 桥）：

```rust,ignore
// Inside a UI handler (`&mut State`, `&mut Tx`)
let handle = state.app_handle.clone();
if let Err(err) = rune::task::spawn("read file", move || {
    let result = std::fs::read_to_string(&path);
    handle.update(move |s, _| {
        s.apply_loaded_file(path, result);
    });
}) {
    eprintln!("read task failed: {err}");
}
```

## Electron 到 Rune 的功能对照表

已对照 Rune `dev` 验证。每个 `partial` 或 `missing` 行都注明了平台限制和跟踪 issue（或范围）。

| Electron API | Rune API | 状态 | 说明、平台限制与示例 |
| --- | --- | --- | --- |
| `BrowserWindow`，多窗口 | [`App::shared_window`](crates/rune/src/app.rs)、[`SharedWindowSpec`](crates/rune/src/window/spec/shared.rs)、[`Tx::open_shared_window`](crates/rune/src/el/tx/window.rs)、[`rune::run_windows`](crates/rune-devtools/src/tooling.rs)、[`rune::open_window`](crates/rune/src/window/spec/erased.rs) | exists | 每个窗口可共享状态，也可使用独立状态。示例：[`electron-port`](examples/electron-port)、[`launcher`](examples/launcher)。 |
| 无边框窗口、`titleBarOverlay`、`trafficLightPosition` | [`App::titlebar`](crates/rune/src/app/options.rs)、[`Titlebar`](crates/rune/src/window/titlebar.rs)、`Cx::chrome_insets`、`El::window_drag`、`El::window_resize`、`WindowOptions::borderless`、`WindowBackdrop` | exists | 自定义标题栏保留 Windows 的缩放边缘、Aero Snap 和贴靠布局。注意：在 Windows 上，`App::titlebar` / 无边框窗口不会挂载 Win32 菜单栏。示例：[`settings`](examples/settings)、[`launcher`](examples/launcher)。 |
| 窗口位置、大小与状态持久化 | [`App::on_placement`](crates/rune/src/window/placement.rs)、[`App::window_placement`](crates/rune/src/window/placement.rs)、[`SharedWindowSpec::on_placement`](crates/rune/src/window/spec/shared.rs)、[`WindowHandle::placement`](crates/rune/src/window/handle.rs)、`MacWindowOptions::restorable_state`、[`App::on_window_geometry`](crates/rune/src/window/geometry.rs) | exists | macOS 上使用逻辑点；Windows/X11 上使用物理桌面像素 + `restore` 矩形；Wayland 上使用逻辑尺寸（位置由合成器管理）。通过 `rune::prefs::Prefs` 在 UI 线程之外持久化。示例：[`electron-port`](examples/electron-port)。 |
| `window-all-closed`、`before-quit`、`will-quit`、`app.quit`、`app.relaunch` | [`App::keep_running`](crates/rune/src/app/run.rs)、[`App::windowless`](crates/rune/src/app/run.rs)、`App::release_gpu_when_closed`、[`App::on_quit_request`](crates/rune/src/app/quit_request.rs)、`App::on_quit_request_with_reason`、[`App::on_quit`](crates/rune/src/app/hooks.rs)、[`App::on_quit_cleanup`](crates/rune/src/app/quit_request.rs)、`App::on_reopen`、`Tx::quit`、`Tx::relaunch` | exists | `on_quit_request` 拦截 macOS 的退出（⌘Q、Dock、注销/关机）；Windows/Linux 上逐窗口的关闭使用 `on_close_request`。示例：[`electron-port`](examples/electron-port)、[`background`](examples/background)、[`launcher`](examples/launcher)。 |
| `close` + `preventDefault()`、`setDocumentEdited`、`setRepresentedFilename` | [`App::on_close_request`](crates/rune/src/app/hooks.rs) → `CloseResponse`、[`SharedWindowSpec::on_close_request`](crates/rune/src/window/spec/shared.rs)、[`Tx::set_document_edited`](crates/rune/src/el/tx/window.rs)、[`Tx::set_represented_file`](crates/rune/src/el/tx/window.rs)、`MacWindowOptions::represented_file` | exists | `set_document_edited` 和 `set_represented_file` 驱动 macOS 标题栏的代理图标和未保存圆点（非 macOS 上为空操作）。示例：[`electron-port`](examples/electron-port)、[`launcher`](examples/launcher)。 |
| `Menu.setApplicationMenu`、快捷键（accelerator）、角色（role） | [`MenuItem`](crates/rune/src/native_menu/mod.rs)、[`App::menu_item`](crates/rune/src/native_menu/mod.rs)、[`AppHandle::set_menu`](crates/rune/src/native_menu/mod.rs)、`Shortcut`、`AboutPanel` | partial | 原生菜单可用于 macOS 和采用系统标准装饰的 Windows 窗口（`!borderless && App::titlebar` 未设置）。Linux 和 web 返回 `MenuError::Unsupported`；可搭配 `AppSpec::on_key` 实现跨平台快捷键。Linux 原生菜单跟踪于 [#5273](https://github.com/anomalyco/rune/issues/5273)。示例：[`electron-port`](examples/electron-port)、[`settings`](examples/settings)。 |
| `Menu.popup`（上下文菜单） | [`Tx::popup_menu`](crates/rune/src/popup_menu/mod.rs)、`PopupMenu`、`PopupItem`、[`El::on_secondary_press`](crates/rune/src/el/handlers.rs)、`popup_menu_supported`、`App::on_field_menu` | partial | macOS（`NSMenu`）和 Windows（`TrackPopupMenuEx`）上为原生菜单。在 Linux 和 web 上，`popup_menu_supported()` 为 `false`，回调收到 `None`，应用可据此渲染窗口内菜单。无头脚本用 `menu-pick` / `menu-cancel` 应答。示例：[`electron-port`](examples/electron-port)、[`kit-gallery`](examples/kit-gallery)。 |
| `Tray` | [`Tray::new`](crates/rune/src/tray.rs)、`TraySpec`、`TrayItem::action` / `check` / `submenu`、`TrayIcon`、`TrayEvent` | exists | macOS `NSStatusItem`，Windows `Shell_NotifyIcon`，Linux StatusNotifierItem + `com.canonical.dbusmenu`（`dbus` feature；GNOME 需要扩展）。在主线程上构造（例如在 `App::on_ready` 内）。示例：[`electron-port`](examples/electron-port)、[`background`](examples/background)。 |
| `Notification` | [`rune_notify::register`](crates/rune-notify/src/lib.rs) / `adopt`、`Notification`、`rune_notify::post`、`on_click`、`request_permission`、`click_from_url`、`remove` | exists | macOS 需要打包好的 `.app`（`UNUserNotificationCenter`）；Windows 在 `AppUserModelID` 下使用 Toast 通知；Linux 使用 XDG Notification portal（Flatpak）或 `org.freedesktop.Notifications`。示例：[`electron-port`](examples/electron-port)。 |
| `setAsDefaultProtocolClient`、`open-url`、`second-instance` | [`rune::url_schemes`](crates/rune-shell/src/open_url/instance.rs)、[`rune::single_instance`](crates/rune-shell/src/open_url/instance.rs)、`rune::release_instance`、[`App::on_open_url`](crates/rune/src/app/hooks.rs)、[`AppHandle::register_url_scheme`](crates/rune/src/open_url/scheme.rs) | partial | 桌面端支持接收链接和单实例转发。运行时声明（`register_url_scheme`）适用于已打包的 macOS 12+ 和 Windows `HKCU`，在 Linux 和未打包的 macOS 上返回 `UrlSchemeError::Unsupported`。Linux 运行时声明跟踪于 [#5273](https://github.com/anomalyco/rune/issues/5273)。示例：[`electron-port`](examples/electron-port)。 |
| 文件关联、`open-file` | [`App::on_open_files`](crates/rune/src/app/hooks.rs)、[`rune bundle --file-type`](crates/rune-cli/README.md) | partial | macOS（`'odoc'`）和 Linux（`file://` 参数 / D-Bus `Open`）支持接收操作系统打开的文件；`rune bundle` 会在 macOS `Info.plist`（`CFBundleDocumentTypes` 和 `UTExportedTypeDeclarations`）、Windows MSIX `AppxManifest.xml` 和 Linux `.desktop`（`MimeType` + `update-desktop-database` 钩子）中声明文档类型。Windows 的 `open-file` 转发仍跟踪于 [#5273](https://github.com/anomalyco/rune/issues/5273)。示例：[`drop-files`](examples/drop-files)。 |
| `app.dock.setBadge`、`setBadgeCount`、`win.setProgressBar`、`flashFrame`、`dock.bounce` | [`Taskbar`](crates/rune/src/taskbar.rs)、`TaskbarProgress`、[`WindowHandle::set_taskbar`](crates/rune/src/window/handle.rs)、[`WindowHandle::flash`](crates/rune/src/window/handle.rs) | partial | 计数徽标和注意/闪烁在 macOS、Windows 和 Linux（`com.canonical.Unity.LauncherEntry`）上均可用。`TaskbarProgress` 在 Windows 和 Linux 上渲染，尚不支持 macOS Dock（跟踪于 [#5273](https://github.com/anomalyco/rune/issues/5273)）。示例：[`electron-port`](examples/electron-port)。 |
| `app.setJumpList`、`setUserTasks` | [`rune::jump_list`](crates/rune/src/jump_list.rs)（`JumpList`、`JumpItem`、`rune::set_jump_list`） | exists | Windows 任务栏 Jump List 和 macOS Dock 菜单；Linux 的启动器动作静态写在 `.desktop` 中。 |
| `globalShortcut` | [`App::global_shortcut`](crates/rune/src/shortcuts/mod.rs)、`global_shortcut_named`、`global_shortcut_hold`、`Shortcut` | exists | macOS、Windows、Linux X11，以及 Wayland GlobalShortcuts portal。示例：[`launcher`](examples/launcher)。 |
| `clipboard` | [`Tx::copy`](crates/rune/src/clipboard/tx.rs)、`Tx::copy_rich`、`Tx::copy_then`、`ClipboardContent`、`SecretCopy`、`App::on_clipboard_change`（由 [`rune-transfer`](crates/rune-transfer/src/lib.rs) 支撑） | exists | 纯文本、HTML、RTF、图片、文件、会过期的仅本地机密，以及可选启用的剪贴板变更通知。示例：[`rich-clipboard`](examples/rich-clipboard)。 |
| 文件拖入、`webContents.startDrag` | [`El::on_drop_files`](crates/rune/src/el/drop.rs)、`El::accepts_drag`、[`El::drag_out`](crates/rune/src/el/handlers.rs)、`DragItem`、`PromisedFile`（[`rune-transfer`](crates/rune-transfer/src/lib.rs)） | exists | 在 macOS、Windows、Wayland 和 X11 上支持拖入，以及向外拖出文件 / MIME / 延迟交付（promised）内容。示例：[`drop-files`](examples/drop-files)、[`drag-out`](examples/drag-out)。 |
| `dialog.showOpenDialog`、`showSaveDialog`、`showMessageBox` | [`Tx::open_file`](crates/rune/src/file_dialog.rs)、`Tx::open_files`、`Tx::open_folder`、`Tx::save_file`、`Tx::pick_file`、`FileDialogOptions`（`native-file-dialog` feature）、[`MessageDialog`](crates/rune/src/message_dialog.rs) | exists | 在 macOS、Windows、Linux XDG portal、web、iOS 和 Android 上提供非阻塞的文件选择器；模态系统警告框通过 `MessageDialog` 实现。示例：[`electron-port`](examples/electron-port)、[`drop-files`](examples/drop-files)。 |
| `shell.openExternal`、`openPath`、`showItemInFolder` | [`Tx::open_url`](crates/rune/src/el/tx/window.rs)、[`Tx::open_path`](crates/rune/src/open_path.rs)、[`Tx::reveal_path`](crates/rune/src/open_path.rs)、`rune::open_path`、`rune::reveal_path` | exists | `open_url` 会校验 `http:`、`https:` 和 `mailto:` 协议；打开路径在 UI 线程之外执行。示例：[`drop-files`](examples/drop-files)。 |
| `nativeTheme` | `ColorScheme`、`App::color_scheme`、`Tx::set_color_scheme`、[`Cx::system_dark`](crates/rune/src/runtime/cx.rs)、`Cx::accent` | exists | 跟随操作系统外观，或按应用 / 窗口覆盖。示例：[`settings`](examples/settings)。 |
| `powerMonitor`、`powerSaveBlocker` | [`App::on_power`](crates/rune/src/app/hooks.rs)、`PowerEvent`、[`App::keep_awake`](crates/rune/src/app/options.rs)、`WindowHandle::set_keep_awake` | exists | 报告挂起/唤醒以及会话锁定/解锁事件；阻止显示器/系统空闲休眠。 |
| `setLoginItemSettings`、`safeStorage` / keytar | [`rune::login_item`](crates/rune/src/login_item.rs)（`login_item_status`、`set_login_item`）、[`rune::credentials`](crates/rune/src/credentials.rs)（`Credentials::system`） | exists | macOS `SMAppService` / Keychain，Windows `Run` 注册表 / Credential Manager，Linux XDG autostart / Secret Service（`dbus`）。始终在 UI 线程之外调用。示例：[`settings`](examples/settings)。 |
| `webContents.print` | [`rune::print`](crates/rune/src/print.rs)（`PrintJob`、`print_pdf`、`print_pixels`、`print_pages`、`encode_pages_to_pdf`） | exists | macOS、Windows、Linux（XDG Print portal / `lp`）和 web 上的原生打印对话框，另内置多页 PDF 1.4 编码。 |
| IPC（`ipcMain`、`ipcRenderer`、`contextBridge`） | 单进程：`&mut S`、[`AppHandle::update`](crates/rune/src/app/handle.rs) / `update_if` / `wake`、`Latest`、`rune::task::spawn` | by design | 没有主进程/渲染进程划分，也没有序列化层。 |
| Preload 脚本、Node API | Rust `std` 和各类 crate | n/a | 直接调用 Rust 库；阻塞式 I/O 要放在 UI 线程之外。 |
| `<webview>`、`WebContentsView` | [`El::native_view`](crates/rune/src/native_view/mod.rs)、`NativeView` | partial | 在 Rune 的布局中承载应用自有的 `NSView`（macOS）、`UIView`（iOS）或 `HWND`（Windows）；webview（`WKWebView`、WebView2）和 JS 桥由应用自带。暂无 Linux 后端，也没有内置的 webview 示例；跟踪于 [#412](https://github.com/anomalyco/rune/issues/412)。 |
| `crashReporter` | [`App::recover_panics`](crates/rune/src/app/hooks.rs)、`App::recover_panics_with`、`App::on_panic` | partial | 捕获视图/处理函数内的 Rust unwind panic 并显示恢复视图。原生崩溃捕获（信号、SEH、minidump、上传）未内置；可集成 Rust 崩溃上报器（如 Sentry / `crash-handler`），或跟踪 [#5273](https://github.com/anomalyco/rune/issues/5273)。 |
| `autoUpdater` | [`rune-update`](crates/rune-update/src/lib.rs)（`UpdateEngine`、`UpdaterService`、`StaticJsonFeed`、`GitHubReleasesFeed`、`ElectronYamlFeed`、`packaging`）、[`rune::handoff`](crates/rune/src/handoff/mod.rs)、[`App::on_quit_request_with_reason`](crates/rune/src/app/quit_request.rs) | exists | 跨操作系统的原子自更新器（macOS `.app` APFS CoW + kqueue/posix_spawn，Windows TxF/plain/thin-launcher + Authenticode，Linux AppImage/Unpacked 重叠交接），Ed25519 清单签名、双魔数二进制增量，以及重启前针对未保存文档的退出确认。示例：[`electron-port`](examples/electron-port)。下游使用方验证跟踪于 [#6142](https://github.com/anomalyco/rune/issues/6142)。 |
| `electron-builder` / Forge（打包、签名、公证、安装器） | [`rune bundle`](crates/rune-cli/README.md)（`--format`、`--sign-identity`、`--notarize`、`--sign`、`[bundle]`、`[package.metadata.rune.bundle]`） | exists | 为 macOS（`.app`、`.app.zip`、`.dmg`、`Info.plist`、hardened-runtime `codesign`、`notarytool` + `stapler`）、Windows（便携目录、`.zip`、MSIX `AppxManifest.xml`、`signtool`）和 Linux（FHS 目录、`.tar.gz`、纯 Rust `.deb`、`.desktop`、AppImage）构建确定性的已签名桌面包，并生成 `<stem>.bundle.json` SHA-256/BLAKE3 回执。 |

## 打包，以及哪些功能需要应用包

大多数桌面 API（多窗口、位置恢复、原生菜单、上下文菜单、托盘图标、文件对话框、剪贴板、拖放、全局快捷键、电源事件、任务栏徽标）直接通过 `cargo run` 即可运行。少数操作系统功能需要平台打包或注册：

- **macOS（`.app` 包 + `Info.plist`）：** `rune-notify`（`UNUserNotificationCenter`）、`AppHandle::register_url_scheme`、`CFBundleURLTypes` 自定义 URL scheme、`CFBundleDocumentTypes` 文件关联以及 `SMAppService` 登录项，都需要已签名的 `.app` 包。运行 `rune bundle`（配合 `--scheme`、`--file-type`、`--usage`、`--sign-identity`、`--notarize`）来组装、签名和公证 `.app` / `.app.zip` / `.dmg` 包；为加快 macOS 本地迭代，`scripts/mac-app` 还可以把重新构建的二进制原地换进 `.app` 包。
- **Windows（`AppUserModelID` + 注册表/安装器）：** 开发期间，`rune_notify::register` 会自动写入按用户的 `HKCU\Software\Classes\AppUserModelId\<id>` 以及可选的激活 URL scheme 条目；`rune bundle` 可打包便携目录、`.zip` 压缩包以及带协议/文件类型关联的已签名 MSIX（`AppxManifest.xml` + `makeappx` + `signtool`）包。已打包的安装器应在启动时调用 `rune_notify::adopt`，并在从 `*-setup.exe` 安装器启动时去掉 `__COMPAT_LAYER`。
- **Linux（`.desktop` 条目 + D-Bus）：** 启动器徽标（`com.canonical.Unity.LauncherEntry`）、桌面通知、文件关联（`%U`）、URL scheme（`x-scheme-handler/<scheme>`）以及 `DBusActivatable` 单实例激活，都要求存在与 `rune::set_app_id` 匹配的 `<app-id>.desktop`；`rune bundle` 会在 FHS 目录、`.tar.gz`、纯 Rust `.deb` 包（带 `update-desktop-database` 钩子）和 AppImage 包中生成防注入的 `<app-id>.desktop` 条目。

## 内存与启动占用

脱离 Electron 后，Chromium 浏览器进程、GPU/工具辅助进程和 V8 isolate 都不再需要：Rune 应用以单个原生二进制发布，只运行一个进程。

以下是在 Windows 11 上测得的私有工作集，来自 [`examples/hello-floor`](examples/hello-floor/README.md)（一个带文本的窗口，8 秒后读取）：

| 配置 | Intel Iris Xe | NVIDIA RTX 3080 Ti | 说明 |
| --- | --: | --: | --- |
| `RUNE_CPU_FIRST=only`（`CpuFirst::Only`） | **9.5 MB** | **9.7 MB** | 仅 CPU 绘制器；不创建 D3D12 设备。 |
| 默认 GPU 窗口（Direct3D 12） | **22.2 MB** | **69.6 MB** | 不带框架的裸 D3D12 帧占用 5.4 MB（Intel）/ 60.2 MB（RTX）；Rune 自身占用约 9.4–16.8 MB。 |

让迁移后的桌面应用保持快速、精简的关键手段（参见[快速启动](crates/rune/README.md#launching-fast)）：

- **快速首帧：** 在 macOS 上，于 `main` 开头调用 `rune::prewarm_gpu()`。在 Windows 和 Linux 上，不透明窗口默认使用 `CpuFirst::Auto`，立即在 CPU 上绘制第 1 帧，同时在后台初始化 GPU。
- **推迟非视觉工作：** 把安装托盘图标（`Tray::new`）、读取登录项状态、加载持久化文件和启动后台轮询都放到 `App::on_ready`（第 1 帧之后）中，而不是阻塞 `main`。
- **托盘应用的零 GPU 空闲：** 把 `App::keep_running()` 与 `App::release_gpu_when_closed()` 搭配使用，这样当应用在托盘中空闲、所有窗口都已关闭时，会释放 GPU 设备和 surface，直到重新打开。
- **自动空闲回收：** 空闲的 Rune 窗口不绘制任何帧，并在静置 10 秒后自动释放多余的布局、图片和 GPU 目标。

## #5273 和 #412 中跟踪的后续事项

与完整的 Electron 工具链相比，剩余差距跟踪在 [#5273](https://github.com/anomalyco/rune/issues/5273)（原生崩溃转储、Linux 原生菜单和运行时 URL scheme 声明，以及 macOS Dock 进度条）、[#6142](https://github.com/anomalyco/rune/issues/6142)（下游 `rune-update` 上线验证）和 [#412](https://github.com/anomalyco/rune/issues/412)（Linux `native_view` 以及内嵌 webview 示例）中。
