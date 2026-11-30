# 持久化数据布局

## 判定规则

- 跨工作区共享、属于用户或机器级配置的数据放在 `~/.docly-agent`。
- 与某个项目语义、文件路径或对话上下文绑定的数据放在 `<workspace>/.agent`。
- 可以重新生成且不属于业务事实的数据只放缓存，不进入工作区。

## 全局目录 `~/.docly-agent`

| 数据 | 文件 | 原因 |
| --- | --- | --- |
| 模型配置、API Key | `docly-agent-config.json` | 同一用户在多个工作区复用 |
| 外观设置 | `docly-agent-config.json` | 应用级 UI 偏好 |
| 文件格式关联 | `docly-agent-config.json` | 跨工作区共享的打开方式偏好 |
| 安全围栏目录 | `docly-agent-config.json` | 跨工作区共享的 Agent 可访问目录 |
| Skill 启停状态 | `docly-agent-config.json` | 跨工作区共享的用户能力配置 |
| Skill 定义文件 | `skills/<skill-id>/SKILL.md` | 跨工作区复用的 Agent 指令包 |
| 左右面板折叠状态与拖拽宽度 | `docly-agent-config.json` | 跨工作区共享的面板布局 |
| 最近打开的工作区路径 | `docly-agent-config.json` | 启动时需要先定位工作区 |
| 启动引导与全局命令状态 | `docly-agent-config.json` | 控制首次引导和 `da` 命令入口 |
| 窗口位置、尺寸、最大化 | `window-state.json` | 与具体工作区无关 |
| 当前选择的模型 | `cache/Local Storage` | 模型集合是全局配置，选择结果跨工作区复用 |
| Electron/浏览器缓存、Cookie、WebStorage | `cache/` | 可重建的运行时缓存 |
| 编辑区浏览器登录态 | `cache/Partitions/docly-agent-browser/` | 固定持久化分区；Cookie、LocalStorage 跨重启复用 |
| 全局记忆索引 | `memories/index.json` | 只存标题、主题、标签和时间，跨工作区共享 |
| 全局记忆明细 | `memories/details/<id>.json` | 每条主题记忆的完整正文与上一版 |
| 全局索引备份 | `memories/index.json.bak` | 索引写入前的固定轮换备份 |
| 全局记忆碎片 | `memories/fragments/*.json` | 异步处理队列，处理完成后删除 |
| 受管服务登记 | `managed-services.json` | 跨工作区记录 Agent 启动的常驻进程、PID 与启动时间签名 |

## 工作区目录 `<workspace>/.agent`

| 数据 | 文件 | 原因 |
| --- | --- | --- |
| 已打开文件/网页标签 | `workspace.json` | 属于该工作区的编辑现场 |
| 钉住的浏览器地址 | `workspace.json` | 关闭标签后仍可快速重新打开，且随工作区恢复 |
| 激活标签 | `workspace.json` | 下次打开该工作区时恢复 |
| 工作区审批策略 | `workspace.json` | 风险策略应跟随项目 |
| 本地预览相对目录 | `workspace.json` | 每个工作区分别记住上次使用的静态预览目录 |
| 当前激活会话 | `conversations/metadata.json` | 记录下次默认打开的会话 ID，对话上下文与项目绑定 |
| 会话历史摘要 | `conversations/metadata.json` | 保存历史会话摘要，避免不同项目的对话互相污染 |
| 会话快照 | `conversations/sessions/<sessionId>.json` | 每个会话独立保存，便于恢复、删除和清理 |
| 项目记忆索引 | `memorys/index.json` | 按工作区隔离，只存主题元数据 |
| 项目记忆明细 | `memorys/details/<id>.json` | 每条项目主题记忆的完整正文与上一版 |
| 项目索引备份 | `memorys/index.json.bak` | 索引写入前的固定轮换备份 |
| 项目记忆碎片 | `memorys/fragments/*.json` | 异步提炼阶段的临时队列，处理后删除 |

## 约定

- 标签只保存文件路径或网页 URL，不保存文件内容；恢复时重新读取源文件。
- 文件或网页已失效时跳过对应标签，不影响其他标签恢复。
- `.agent` 目录内自动写入 `.gitignore`，默认不进入版本控制。
- 全局路径保存最近工作区指针和跨工作区共享的面板布局；项目内编辑现场不写回全局配置。
- 已编辑但未保存的文件内容、运行中的 Agent 状态不做持久化。
- 会话运行状态仅存在于当前应用进程；消息、审批结果和 Subagent 轨迹按会话持续写入历史。切换会话不会取消其他会话中的 Agent loop。
- 记忆碎片是临时文件，不是长期业务数据；统一处理器会在模型合并成功并提交索引/明细后删除碎片。
- 写入顺序固定为：先写 `details/`，再原子切换 `index.json`，最后清理孤儿明细。
- 长期记忆写入必须经过碎片队列；后台提炼任务不得直接修改索引或明细文件。
