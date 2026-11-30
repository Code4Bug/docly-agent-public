# App 关联存储管理

设置页的“存储”分类用于统计和清理 docly-agent 产生的本地数据。

## 统计口径

- 网页浏览器：`~/.docly-agent/cache/Partitions/docly-agent-browser/`，包含网页 HTTP Cache、Code Cache、Service Worker、Cache Storage、站点数据等。
- 应用运行缓存：`~/.docly-agent/cache/` 中除网页浏览器分区外的 Electron/Chromium 数据。
- 配置与其他：App 数据目录中不属于缓存的配置与窗口状态。
- 旧版遗留数据：`~/.agent-editor/` 以及 macOS 下旧名称对应的 Application Support 目录会在首次启动时纳入统计，可单独清理。

工作区会话保存在 `<workspace>/.agent/conversations/`，不属于全局应用存储，因此不纳入此页统计。

统计由 `electron/storageUsage.ts` 递归扫描本地目录得到。网页和缓存运行期间文件数量、字节数可能实时变化，因此界面数据允许存在少量波动。

应用存储默认设置 10 GB 软上限，可在存储页调整为 1–1024 GB。达到当前上限的 90% 时显示预警，达到或超过当前上限时显示超限提示。该上限用于容量监控与清理提醒，不会直接中断当前任务或阻断写入。

进入预警或超限状态后，状态栏右侧会显示存储状态和“清理指引”按钮，可直接打开存储设置页处理缓存。

## 管理规则

- “打开数据目录”打开 `~/.docly-agent/`。
- “清理缓存”通过 Electron Session API 清理 HTTP Cache、Code Cache、Shared Dictionary、Service Worker 和 Cache Storage，不删除 Cookie、LocalStorage、IndexedDB、会话记录或配置。
- “清理旧版遗留数据”只删除旧版 Application Support 目录，不触碰当前 `~/.docly-agent/`。
- 清理按钮采用二次点击确认，避免误操作。
- “容量上限”可设置 1–1024 GB，保存后立即按新上限更新容量条、预警比例和状态栏提示。
- 存储管理接口由 `electron/storageIpc.ts` 注册，只向渲染进程暴露统计、上限设置、缓存清理、旧版清理和打开数据目录五个动作。
