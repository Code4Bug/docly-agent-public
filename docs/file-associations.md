# 文件格式关联

“设置 > 文件关联”控制从文件树、拖拽、打开文件菜单、对话文件引用和 `document_open` 工具打开文件时使用的应用。

## 可选打开方式

- `Docly`：进入 Docly 独立运行时，适用于 Office、PDF、OFD、图片或需要 Docly 能力的文档。
- `Monaco`：进入文本编辑器，按扩展名启用语法高亮。
- `系统默认应用`：通过 Electron `shell.openPath` 交给操作系统打开，不创建编辑标签页。

## 默认值

默认规则与改造前硬编码保持一致：

- `.doc`、`.docx`、`.wps`、`.xls`、`.xlsx`、`.ppt`、`.pptx`、`.ppsx`、`.pptm`、`.potx`、`.pdf`、`.ofd`、`.png`、`.jpg`、`.jpeg` 使用 Docly。
- `.md`、`.markdown`、`.txt`、`.csv` 使用 Monaco。
- 未列出的扩展名使用 Monaco。

## 行为规则

- 修改后自动保存到 `~/.docly-agent/docly-agent-config.json` 的 `fileAssociations` 字段。
- 文件关联只影响之后打开的文件；已打开且未关闭的标签不会被强制迁移到另一个编辑器。
- 工作区恢复标签时会重新检查当前关联；已改为“系统默认应用”的旧标签不会恢复为编辑标签。
- “其他扩展名”规则是兜底规则，不覆盖上方明确列出的格式。
