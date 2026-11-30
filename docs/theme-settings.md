# 主题设置

外观配置新增 `themeMode` 字段，用于控制应用界面主题。

## 可选值

- `light`：始终使用浅色主题。
- `dark`：始终使用深色主题。
- `system`：跟随操作系统外观，系统主题变化时实时切换。旧配置缺少该字段时回退到此值。

## 行为规则

- 顶部栏设置按钮左侧提供浅色、深色、跟随系统三档主题控制。
- “设置 > 外观”提供同一组主题控制，与顶部栏共用 `AppearanceSettings.themeMode` 状态，任一入口切换后另一入口立即同步。
- 主题切换立即生效，不需要重启应用。
- `system` 模式监听 `prefers-color-scheme`，系统外观变化时同步更新应用主题。
- Electron 原生主题通过 `nativeTheme.themeSource` 同步，覆盖标题栏、菜单等原生界面。
- 应用界面通过根节点 `.dark` class 和 CSS 变量切换颜色；Monaco 编辑器在 `vs` / `vs-dark` 之间同步。
- 配置由 `electron/settings/viewSettings.ts` 归一化后写入 `~/.docly-agent/docly-agent-config.json`。
