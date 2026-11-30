# 桌面应用界面读取与操作：三大平台原生无障碍接口对比

> 用途：为 Agent 实现"读取界面树 → 编号 → diff → 按编号操作"提供原生能力参考。

## 1. 总览

| 项目 | macOS | Windows | Linux |
|---|---|---|---|
| 技术名称 | Accessibility API（AXUIElement） | UI Automation（UIA） | AT-SPI2 |
| 通信方式 | 进程间 Mach/XPC（框架封装） | COM 跨进程调用 | D-Bus（`org.a11y.atspi.*`） |
| 原生库 | `ApplicationServices` → HIServices | `UIAutomationCore.dll` | `libatspi`（`at-spi2-core`） |
| 头文件 | `AXUIElement.h` 等 | `UIAutomationClient.h` | `atspi/atspi.h` |
| 原生语言 | C / Objective-C / Swift | C++（COM）/ C# | C（GObject） |
| 老接口 | 无 | MSAA / `IAccessible` | ATK（应用侧，桥接到 AT-SPI） |

## 2. 核心概念对照

| 概念 | macOS | Windows | Linux（AT-SPI2） |
|---|---|---|---|
| 入口 / 根节点 | `AXUIElementCreateApplication(pid)`、`AXUIElementCreateSystemWide()` | `GetRootElement()`、`ElementFromHandle(hwnd)` | `atspi_get_desktop(0)`，其子节点为各应用 |
| 角色 | `AXRole` | `ControlType` | `AtspiRole`（`ATSPI_ROLE_*`） |
| 名称 | `AXTitle` / `AXDescription` | `Name` | `atspi_accessible_get_name` |
| 稳定标识 | `AXIdentifier` | `AutomationId` | `atspi_accessible_get_accessible_id`（并非所有工具包都提供） |
| 子节点 | `AXChildren` | `TreeWalker` / `FindAll` | `atspi_accessible_get_child_count` + `get_child_at_index` |
| 状态 | `AXEnabled`、`AXFocused` 等属性 | `IsEnabled`、`HasKeyboardFocus` | `AtspiStateSet`（`ATSPI_STATE_ENABLED`、`FOCUSED`、`SHOWING` 等） |
| 位置大小 | `AXPosition`、`AXSize` | `BoundingRectangle` | `atspi_component_get_extents` |
| 点击 | `kAXPressAction` | `InvokePattern::Invoke` | `atspi_action_do_action`（Action 接口） |
| 写入文本 | `AXUIElementSetAttributeValue(AXValue)` | `ValuePattern::SetValue` | `atspi_editable_text_set_text_contents` |
| 读取文本 | `AXValue` / `AXSelectedText` | `TextPattern` / `ValuePattern` | `atspi_text_get_text`（Text 接口） |
| 焦点元素 | 对 SystemWide 读 `AXFocusedUIElement` | `GetFocusedElement` | 无直接 API，监听 `object:state-changed:focused` 事件获得 |
| 坐标命中 | `AXUIElementCopyElementAtPosition` | `ElementFromPoint` | `atspi_component_get_accessible_at_point` |
| 变化监听 | `AXObserver` | `Add*EventHandler` | `AtspiEventListener` |

## 3. 各平台原生函数详表

### 3.1 macOS

| 功能 | 函数 / 常量 |
|---|---|
| 检查授权 | `AXIsProcessTrusted()`、`AXIsProcessTrustedWithOptions()`（`kAXTrustedCheckOptionPrompt`） |
| 读属性 | `AXUIElementCopyAttributeValue`、`AXUIElementCopyAttributeNames`、`AXUIElementCopyMultipleAttributeValues`（批量，更快） |
| 常用属性 | `kAXChildrenAttribute`、`kAXRoleAttribute`、`kAXTitleAttribute`、`kAXValueAttribute`、`kAXHelpAttribute`、`kAXEnabledAttribute`、`kAXFocusedAttribute`、`kAXPositionAttribute`、`kAXSizeAttribute` |
| 执行操作 | `AXUIElementPerformAction`、`AXUIElementCopyActionNames` |
| 写值 | `AXUIElementSetAttributeValue` |
| 监听 | `AXObserverCreate`、`AXObserverAddNotification`、`AXObserverGetRunLoopSource` |
| 常用通知 | `kAXValueChangedNotification`、`kAXFocusedUIElementChangedNotification`、`kAXCreatedNotification`、`kAXUIElementDestroyedNotification` |

### 3.2 Windows

| 功能 | 接口 |
|---|---|
| 创建对象 | `CoCreateInstance(CLSID_CUIAutomation)` → `IUIAutomation`（新版有 `IUIAutomation2` ~ `IUIAutomation6`） |
| 遍历树 | `IUIAutomationTreeWalker`（`ControlViewWalker`、`ContentViewWalker`、`RawViewWalker`），或 `FindFirst` / `FindAll` + `CreatePropertyCondition` |
| 批量取属性 | `IUIAutomationCacheRequest`、`FindAllBuildCache`、`BuildUpdatedCache` |
| 常用属性 | `CurrentName`、`CurrentControlType`、`CurrentAutomationId`、`CurrentClassName`、`CurrentIsEnabled`、`CurrentHasKeyboardFocus`、`CurrentBoundingRectangle`、`GetRuntimeId` |
| 执行操作 | `GetCurrentPattern(UIA_xxxPatternId)`：`InvokePattern`、`ValuePattern`、`TogglePattern`、`SelectionItemPattern`、`ExpandCollapsePattern`、`ScrollPattern`、`TextPattern`、`WindowPattern` |
| 监听 | `AddAutomationEventHandler`、`AddPropertyChangedEventHandler`、`AddStructureChangedEventHandler`、`AddFocusChangedEventHandler` |

### 3.3 Linux（AT-SPI2）

| 功能 | 函数 / 接口 |
|---|---|
| 初始化 | `atspi_init()` |
| 根节点 | `atspi_get_desktop_count()`、`atspi_get_desktop(0)` |
| 遍历树 | `atspi_accessible_get_child_count`、`atspi_accessible_get_child_at_index`、`atspi_accessible_get_parent` |
| 常用属性 | `atspi_accessible_get_name`、`atspi_accessible_get_role`、`atspi_accessible_get_role_name`、`atspi_accessible_get_description`、`atspi_accessible_get_attributes`、`atspi_accessible_get_state_set` |
| 位置大小 | `atspi_component_get_extents`（Component 接口） |
| 执行操作 | `atspi_accessible_get_action_iface` → `atspi_action_get_n_actions`、`atspi_action_do_action` |
| 文本 | `atspi_accessible_get_text_iface` → `atspi_text_get_text`；`atspi_accessible_get_editable_text_iface` → `atspi_editable_text_set_text_contents` |
| 其他接口 | Value、Selection、Table、Image、Document 等 |
| 监听 | `atspi_event_listener_new`、`atspi_event_listener_register`（如 `object:state-changed:focused`、`object:text-changed`、`window:activate`）、`atspi_event_main` |
| 底层 | D-Bus 服务 `org.a11y.Bus` 取得无障碍总线地址，应用注册到 `org.a11y.atspi.Registry` |

## 4. 权限与启用条件

| 项目 | macOS | Windows | Linux |
|---|---|---|---|
| 是否需要授权 | 需要：系统设置 → 隐私与安全性 → 辅助功能 | 不需要 | 不需要（同一用户会话内） |
| 特殊限制 | 沙盒应用无法使用 | UIPI：目标是管理员窗口时自己也要提权 | 需要运行 `at-spi-bus-launcher` 与 `at-spi2-registryd`；桌面环境通常已带 |
| 开启全局无障碍 | 无需 | 无需 | GNOME：`gsettings set org.gnome.desktop.interface toolkit-accessibility true` |
| Qt 应用 | 无需 | 无需 | 设置 `QT_LINUX_ACCESSIBILITY_ALWAYS_ON=1`，并安装 `qt*-accessibility` 桥接 |
| Electron / Chromium | 对应用元素设置 `AXManualAccessibility = true` | 启动参数 `--force-renderer-accessibility` | 同样用 `--force-renderer-accessibility`，或检测到读屏时自动开启 |

## 5. 配套的原生能力

| 能力 | macOS | Windows | Linux |
|---|---|---|---|
| 截图 | ScreenCaptureKit、`CGWindowListCreateImage`（旧） | `Windows.Graphics.Capture`、`PrintWindow`、`BitBlt` | X11：`XGetImage` / XShm；Wayland：`xdg-desktop-portal` Screenshot / ScreenCast + PipeWire |
| 模拟鼠标键盘 | `CGEventCreateMouseEvent`、`CGEventCreateKeyboardEvent`、`CGEventPost` | `SendInput` | X11：XTest（`XTestFakeKeyEvent`）；Wayland：`libei` / portal RemoteDesktop，或内核 `uinput`（需权限） |
| 窗口管理 | `CGWindowListCopyWindowInfo` | `EnumWindows`、`GetForegroundWindow` | X11：EWMH / `libwnck`；Wayland：由合成器决定，通用接口很有限 |

## 6. 主要坑与局限

| 平台 | 注意点 |
|---|---|
| macOS | 授权需用户手动勾选；应用更新或换签名后授权可能失效；Web 内容树需要手动开启 |
| Windows | 跨进程 COM 调用慢，大树必须用 `CacheRequest` 并限制深度；管理员窗口受 UIPI 限制；自绘界面信息少 |
| Linux | 各工具包（GTK、Qt、Electron、Java Swing 等）暴露质量参差不齐；**Wayland 下坐标命中、全局截图、模拟输入都受安全模型限制**，需要走 portal；没有统一的"当前焦点元素"查询 |
| 通用 | 游戏、Canvas、Flutter 等自绘界面几乎没有树信息，需要截图 + 视觉模型兜底 |

## 7. 实现 Agent 界面读取的通用流程

1. **取根节点**：按平台入口获取目标应用或窗口。
2. **递归遍历**：批量读取角色、名称、值、状态、位置，限制深度与节点数。
3. **分配编号**：在遍历时递增分配 ID，并保存 ID 到原生元素引用的映射。
4. **生成 diff**：用稳定键（`路径 + 角色 + 标识`）对比上一次快照，新增或变化用 `+` 标记，删除只汇总 ID 范围。
5. **执行操作**：Agent 返回 ID，按映射找到元素，调用 Press / Invoke / `do_action` 或写值接口。
6. **订阅变化**：用 Observer / EventHandler / EventListener 触发增量刷新，避免全量重扫。
7. **兜底**：树信息不足时，截图并交给视觉模型。

## 8. 调试工具

| 平台 | 工具 |
|---|---|
| macOS | Accessibility Inspector（Xcode 自带） |
| Windows | Accessibility Insights for Windows、`Inspect.exe`（Windows SDK）、UISpy（老） |
| Linux | Accerciser、`dogtail`、`gnome-accessibility` 相关工具 |

## 9. 常用封装库（非原生，供参考）

| 平台 | 库 |
|---|---|
| macOS | `pyobjc`（`ApplicationServices`）、`atomacos` |
| Windows | `pywinauto`（`uia` backend）、`uiautomation`、FlaUI（.NET）、Rust `uiautomation` crate |
| Linux | `pyatspi` / `gi.repository.Atspi`、`dogtail`、Rust `atspi` crate |
