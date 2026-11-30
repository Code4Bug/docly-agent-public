# 桌面自动化

> 状态：桌面自动化相关能力暂时不迭代。当前版本不注册 `desktop` 工具层，模型无法通过工具搜索或加载调用 `desktop_*`；UI 入口默认隐藏。以下内容仅记录已有底层实现与历史设计，恢复计划另行说明。

## 范围

第一阶段只支持 macOS，通过系统 `System Events` / Accessibility 读取其他应用的窗口和控件，并发送鼠标、键盘和滚动操作。Windows、Linux 当前返回“不支持”。

历史上桌面能力按 `desktop` 工具层懒加载，只有主 Agent 可以接管窗口。当前暂停迭代后，底层工具仍保留在代码库中，但不会注册到 Agent。

桌面动作采用“后台优先”策略。读取控件、`AXPress`、`AXConfirm`、`AXOpen`、`AXIncrement`、`AXDecrement`、`AXShowMenu`、`AXValue` 和 `AXScrollAction` 通常不需要目标窗口位于前台；真实鼠标点击和系统按键仍然需要前台焦点。

## 桌面应用面板与画面标签

右侧边栏新增“桌面”页，提供：

- 列表只展示用户主动添加的桌面应用和当前已打开的桌面画面。
- 点击右上角 `+` 从当前运行中的窗口里勾选并添加应用。
- 桌面目录支持多级嵌套、重命名和删除。
- 支持应用拖动排序、跨目录移动、拖到目录标题加入目录、拖到空白区域移出目录。
- 支持目录拖动排序、拖动到其他目录形成子目录、拖到空白区域提升为根目录。
- 通过上下文菜单打开画面、激活应用窗口、复制窗口 ID、从列表移除、关闭和移动到分组。
- 单击直接打开并切换到对应镜像标签页，`Enter` 打开，`Delete` 关闭画面，`Cmd/Ctrl+G` 新建分组。镜像标签页工具栏提供独立的“跳转到原应用”按钮，右键菜单也可激活外部应用窗口。运行中应用只在点击 `+` 时读取一次。

Agent 调用 `desktop_acquire_window` 接管窗口时，会自动生成对应的桌面标签页。桌面标签页与浏览器标签页保持一致的工具栏层级，包含应用地址栏、同步状态、分辨率、加载进度、刷新按钮和更多操作菜单；更多菜单支持激活窗口、适应窗口/实际大小、复制窗口 ID 和重新连接画面。`Cmd/Ctrl+R` 刷新，`Enter` 激活窗口。

标签页使用低分辨率 JPEG 连续同步目标窗口画面。macOS 会缓存窗口截图源 ID，后续帧直接按窗口 ID 调用系统 `screencapture`，只有在缓存失效时才重新通过 Electron 枚举窗口。上一帧完成后短暂延迟即请求下一帧。

Agent 执行点击、输入、按键或滚动时，会通过一个透明、鼠标穿透的置顶覆盖窗口，在目标应用原窗口上绘制自动化光标。点击和输入使用目标控件中心，坐标点击使用传入坐标；覆盖窗口跟随目标窗口边界，不会移动真实系统鼠标。坐标点击会校验窗口边界，控件没有有效坐标时不会降级到 `(0,0)`。窗口顺序或位置变化时会拒绝继续操作，要求重新列出窗口。

## 历史 Agent 使用流程

1. `desktop_status`：检查平台和辅助功能状态。
2. `desktop_list_windows`：获取 `windowId`。
3. `desktop_acquire_window`：申请接管窗口并选择前台策略，需要用户审批。
4. `desktop_observe`：读取控件树、可执行动作和 `snapshotId`。
5. 优先使用 `desktop_invoke` 执行 AX Action，或使用 `desktop_click`、`desktop_type`、`desktop_scroll` 的后台路径。
6. 后台路径返回 `FOREGROUND_REQUIRED` 时，根据租约策略停止或请求前台降级；只有通过单次审批或接管时的 `allowForeground` 明确批准后才调用 `desktop_press_key`、坐标点击等前台操作。
7. 动作后重新 `desktop_observe` 验证，结束时调用 `desktop_release_window`。
8. 需要视觉兜底时调用 `desktop_capture`，再把返回路径传给 `vision_recognize`。

`desktop_activate_window` 不属于标准流程。它会把目标窗口切到前台并需要单独审批，但不会改变已有租约的前台策略；需要后续前台动作时，应重新接管同一窗口并选择 `askBeforeForeground` 或 `allowForeground`。

## 前台策略

| 策略 | 行为 |
|---|---|
| `backgroundOnly` | 默认值。只执行后台 AX 路径；需要前台时返回 `FOREGROUND_REQUIRED`，窗口保持不变 |
| `askBeforeForeground` | 先尝试后台路径；确实需要前台时按动作请求用户审批，批准后才切换前台并重试 |
| `allowForeground` | 先尝试后台路径；失败后自动切换前台并执行坐标点击或键盘操作 |

同一 Agent 重新调用 `desktop_acquire_window` 接管相同窗口时，可以更新前台策略，但仍会经过接管审批。

## 工具

| 工具 | 作用 |
|---|---|
| `desktop_status` | 查询平台、权限和当前租约 |
| `desktop_list_windows` | 列出窗口 |
| `desktop_observe` | 读取无障碍控件树 |
| `desktop_capture` | 截取已接管窗口 |
| `desktop_acquire_window` | 接管窗口，需要审批 |
| `desktop_release_window` | 释放窗口 |
| `desktop_activate_window` | 激活窗口，需要审批；不会改变前台策略 |
| `desktop_launch_app` | 启动应用，需要审批 |
| `desktop_click` | 点击控件或坐标 |
| `desktop_invoke` | 执行快照控件支持的白名单 AX Action |
| `desktop_type` | 向控件输入文字 |
| `desktop_press_key` | 发送按键或组合键 |
| `desktop_scroll` | 滚动快照指定的可滚动控件 |

## 权限

macOS 需要：

- 辅助功能：读取控件树、发送输入。
- 自动化：允许 Docly Agent 控制 System Events。
- 屏幕录制：仅在 `desktop_capture` 截取窗口时需要。

如果权限缺失，应在“系统设置 > 隐私与安全性”中手动授权，然后重启应用。

## 安全边界

- 同一时间只允许一个主 Agent 接管一个桌面窗口。
- 接管窗口和启动应用需要用户审批。
- 默认租约为 `backgroundOnly`，动作不会静默把目标窗口切到前台。
- 前台降级必须来自 `askBeforeForeground` 的单次审批，或用户明确选择 `allowForeground`。
- 动作必须使用当前有效 `snapshotId`，动作完成后旧快照自动失效。
- `desktop_invoke` 只允许执行控件树中实际存在且属于白名单的 AX Action。
- 密码框、钥匙串、系统设置、权限弹窗和支付确认禁止自动操作。
- 系统设置、钥匙串和密码管理应用禁止接管或自动启动。
- 坐标点击只作为无障碍控件不可用时的兜底。
- 窗口截图写入 Agent 临时目录下的 `desktop-captures/`。
- 全局紧急停止快捷键为 `Cmd/Ctrl+Shift+.`，触发后立即释放当前桌面窗口租约。

## 当前限制

- `desktop_press_key` 始终需要前台焦点；`backgroundOnly` 下会返回 `FOREGROUND_REQUIRED`。
- `desktop_scroll` 必须指定 `snapshotId + ref`，使用 AXScrollAction 或 PageUp/PageDown/方向键模拟，不提供像素级滚轮事件。
- 双击、右键、坐标点击和拖拽等真实鼠标事件通常需要前台窗口。
- 最小化或隐藏窗口可能卸载无障碍控件树，此时无法保证后台操作。
- 拖拽、右键、悬停和精确定位尚未实现。
- 窗口 ID 由进程 ID 和 System Events 窗口顺序组成；窗口重排后需要重新调用 `desktop_list_windows`。
- Electron、Canvas、游戏等无障碍支持较差的应用需要依赖截图和后续视觉坐标能力。
