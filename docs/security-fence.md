# 安全围栏

## 规则

- 安全围栏目录属于跨工作区共享的全局配置，保存在 `~/.docly-agent/docly-agent-config.json` 的 `system.allowedRoots`。
- 设置页“安全围栏”支持选择目录、删除目录和保存；删除使用二次点击确认。
- “始终允许的目录”会同时展示当前工作区、Agent 临时目录和当前文档所在目录的实际绝对路径。
- 当前工作区、Agent 临时目录、当前文档所在目录和全局快应用目录始终自动允许，不写入安全围栏列表。
- 新增或删除目录只有在保存后才会进入后续 Agent 任务。

## 校验链路

1. 设置保存时对目录去空白、转绝对路径并去重。
2. Agent 启动时将工作区、临时目录、当前文档目录和 `allowedRoots` 合并为 `ToolContext.allowedRoots`。
3. `file_read`、`file_write`、`file_list`、`document_open`、`script_exec` 以及 Office 插件工具的路径参数统一通过 `assertPathAllowed` 校验。
4. 路径校验使用最近存在的父目录解析真实路径，阻止通过 `..` 或符号链接逃逸安全围栏。
5. 修改类工具仍遵循原有审批策略，安全围栏只决定路径是否可访问，不替代写入审批。
