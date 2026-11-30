# docly-agent 通用 MCP 插件开发范式

## 1. 目标

本文档定义接入当前 docly-agent 智能体的通用 MCP 插件开发方式，适用于文件处理、数据查询、外部系统集成、脚本工具等任意能力的插件。

目标：

- 插件可以独立开发、测试和打包。
- 宿主只依赖标准 MCP 协议，不感知插件内部业务实现。
- 插件工具能被 Agent 正确发现、调用、审批和展示。
- 插件代码变化后可以热更新，不要求重启 Electron。
- 插件失败时不破坏宿主主流程，并能返回可诊断状态。

## 2. 当前宿主契约

当前 docly-agent 的插件运行方式：

| 项目 | 当前约定 |
|---|---|
| 传输方式 | MCP over stdio |
| 消息格式 | 每行一个 JSON-RPC 2.0 消息 |
| 启动方式 | 宿主使用 Node.js 启动插件入口 |
| 入口文件 | 必须是一个可由 `node <entry>` 执行的 JavaScript 文件 |
| 生命周期 | 懒启动；首次查询状态或调用工具时启动 |
| 初始化超时 | 20 秒 |
| 工具调用超时 | 600 秒 |
| 工具来源 | `tools/list` 返回的工具标记为 `plugin` |
| 插件状态 | 暴露连接状态、路径、版本、工具数量和错误 |
| 热更新 | 监听约定运行目录，自动重启 MCP 子进程 |
| 多插件支持 | 当前宿主按单插件实例建模；多插件需要宿主改造 |
| 依赖安装 | 宿主不自动安装插件依赖 |

宿主不执行插件的 `npm install`、`pip install`、`dev` 或 `build`。插件必须自包含，或在文档中明确声明系统级运行时依赖。

## 3. 推荐目录结构

```text
plugin-root/
├── package.json
├── mcp/
│   └── server.mjs          # MCP stdio 入口
├── lib/
│   ├── tools.mjs           # 工具定义与路由
│   ├── validation.mjs      # 参数校验
│   └── errors.mjs          # 结构化错误
├── python/                 # 可选：Python 运行时
├── skills/                 # 可选：配套 Agent skill
├── README.md
└── .mcp.json               # 可选：外部 MCP 客户端配置
```

约束：

- 入口固定放在 `mcp/server.mjs`，便于宿主、打包和热更新统一处理。
- Node 运行时模块放在 `lib/`。
- Python 运行时模块放在 `python/`。
- `package.json` 用于版本、打包元数据和可选脚本。
- `.git`、`node_modules`、`dist`、`outputs`、测试临时文件和缓存目录不进入应用运行时包。
- 文件名必须表达职责，禁止使用 `utils.mjs`、`helpers.py`、`common2.mjs` 这类模糊命名。

当前热更新监听范围为：

- `mcp/`
- `lib/`
- `python/`
- `package.json`

如果插件新增其他运行时目录，必须同步扩展宿主的监听规则，否则文件变化不会触发热更新。

## 4. MCP 协议要求

### 4.1 启动

宿主执行：

```bash
node /absolute/path/to/plugin-root/mcp/server.mjs
```

工作目录为插件根目录。插件可以使用相对路径访问自身资源，但不得依赖用户随机工作目录。

### 4.2 初始化

必须响应 `initialize`：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": {
      "tools": {
        "listChanged": false
      }
    },
    "serverInfo": {
      "name": "example-plugin",
      "version": "1.0.0"
    }
  }
}
```

要求：

- `serverInfo.name` 稳定且唯一。
- `serverInfo.version` 必须反映实际运行版本。
- 收到 `notifications/initialized` 后不得再要求宿主额外握手。

### 4.3 工具发现

必须响应 `tools/list`：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "example_search",
        "title": "Example Search",
        "description": "Search records. Read-only.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "query": {
              "type": "string"
            }
          },
          "required": ["query"],
          "additionalProperties": false
        },
        "annotations": {
          "readOnlyHint": true,
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false
        }
      }
    ]
  }
}
```

### 4.4 工具调用

宿主发送 `tools/call`：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "example_search",
    "arguments": {
      "query": "keyword"
    }
  }
}
```

成功返回：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"items\":[],\"total\":0}"
      }
    ],
    "isError": false
  }
}
```

失败返回：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"code\":\"invalid_argument\",\"message\":\"query is required\"}"
      }
    ],
    "isError": true
  }
}
```

宿主会优先把第一个 `text` 内容尝试解析为 JSON。插件应返回稳定、可解析的结构化结果；不要返回 ANSI 日志或不可序列化对象。

### 4.5 取消与退出

插件应支持：

- `notifications/cancelled`：取消正在执行的请求。
- `shutdown`：返回空结果。
- `exit` 或 stdin 关闭：释放子进程和临时资源。

## 5. 工具设计规范

### 5.1 命名

- 使用小写 snake_case。
- 名称应包含领域和动作，例如 `file_hash`、`ticket_create`、`database_query`。
- 工具名一旦发布不得随意修改。
- 同一宿主中的插件工具名必须唯一。
- 一个工具只做一件事，不提供 `do_everything` 或 `execute` 这类万能入口。

### 5.2 描述

工具描述必须说明：

- 何时使用。
- 何时不要使用。
- 是否只读。
- 是否会产生副作用。
- 高风险行为需要哪些显式参数。
- 大结果是否会被截断。

### 5.3 Schema

- `inputSchema` 必须是 JSON Schema object。
- 参数类型、必填项、默认值和枚举必须明确。
- 严格模式下建议设置 `additionalProperties: false`。
- schema 不得接受实际实现忽略的字段。
- 不得要求模型传入可从工具名确定的冗余信息。

### 5.4 工具粒度

推荐：

- 查询、检查、校验使用只读工具。
- 创建、修改、删除使用独立写工具。
- 批量操作与单条操作分开。
- 高风险操作提供 `dryRun`。
- 修改操作提供 `backup` 或明确的回滚路径。

不推荐：

- 用同一个工具靠字符串参数切换完全不同的业务领域。
- 在只读工具中产生隐式持久化。
- 在未告知用户的情况下覆盖已有数据。

## 6. 参数、返回与错误

### 6.1 参数

- 参数必须是 JSON object。
- 不信任模型输入，插件内部必须重新校验。
- 路径参数必须解析为绝对路径，并检查 allowlist 或 workspace 边界。
- 外部命令、SQL、URL、模板变量等高风险输入必须做白名单或结构化构造。
- 超时、分页、结果数量必须有上限。

### 6.2 返回

推荐结构：

```json
{
  "ok": true,
  "data": {},
  "warnings": [],
  "metadata": {
    "durationMs": 12
  }
}
```

要求：

- 结果可 JSON 序列化。
- 大结果提供 `truncated`、`total`、`nextCursor` 或分页信息。
- 不返回密钥、Token、完整环境变量或内部堆栈。
- 文件写入类工具返回最终路径和关键统计。

### 6.3 错误

推荐错误码：

- `invalid_argument`
- `invalid_path`
- `not_found`
- `permission_denied`
- `unsupported`
- `timeout`
- `conflict`
- `internal_error`

错误正文应包含：

- 稳定错误码
- 可读消息
- 修复建议
- 不包含敏感信息的必要上下文

## 7. 安全与审批

### 7.1 通用安全要求

- 最小权限。
- 默认拒绝越界路径。
- 默认不覆盖已有文件。
- 默认不永久删除。
- 不自动安装依赖。
- 不把用户输入拼接成 shell 命令。
- 不执行模型生成的任意脚本作为插件内部实现。
- 外部网络访问必须在 README 中明确说明。
- 插件不得自行绕过宿主审批。

### 7.2 审批建议

以下能力建议标记为需要审批：

- 写入或覆盖文件
- 删除文件或远程资源
- 执行脚本或系统命令
- 修改数据库
- 发起真实业务交易
- 上传数据到外部系统

只读查询、检查、校验可以自动执行，但必须保证确实无副作用。

### 7.3 输出边界

插件必须区分：

- 结构校验通过
- 逻辑执行成功
- 外部系统已确认
- 视觉或业务最终效果已验证

不能把未验证的结果描述成已验证。

## 8. 依赖与运行时

- 插件必须在 README 中列出 Node、Python、系统命令和第三方包依赖。
- 宿主不负责安装依赖。
- 运行依赖应尽量少，避免启动时扫描大量目录。
- 子进程必须有超时、stdout/stderr 分离和退出清理。
- stdout 只能输出 MCP 消息；日志写 stderr。
- 临时文件必须在 `finally` 或等价清理路径中删除。
- 不在插件目录写入可导致热更新循环的临时文件。

## 9. 热更新规范

当前宿主支持插件热更新：

- 监听约定运行目录。
- 350ms 去抖后自动重启 MCP 子进程。
- 重新执行 `initialize` 和 `tools/list`。
- 通过 IPC 推送插件状态。
- 设置页可手动重新加载。
- 不需要重启 Electron。

插件开发要求：

- 插件代码应位于 `mcp/`、`lib/`、`python/` 或 `package.json`，确保能触发热更新。
- 不把运行时输出写入上述目录。
- 缓存目录应使用系统临时目录或明确的非监听目录。
- 热更新时旧请求会被拒绝，插件不需要依赖旧进程状态。
- 插件必须支持冷启动，不得依赖上一次进程内存中的状态。
- 持久状态应写入明确的数据文件或外部系统，并在启动时恢复。

## 10. 打包与部署

应用打包时，插件目录应作为额外资源复制到 Electron `resources` 下，而不是只打入 ASAR。

推荐：

```text
<app resources>/
└── <plugin-id>/
    ├── package.json
    ├── mcp/server.mjs
    ├── lib/
    └── python/
```

要求：

- 开发态从项目内插件目录加载。
- 打包态从应用 resources 目录加载。
- 允许通过环境变量覆盖入口路径，便于调试。
- 打包时排除测试、缓存、构建产物和本地配置。
- 插件版本与宿主显示版本必须一致。
- 发布包必须可进行冷启动、工具发现和最小工具调用验证。

## 11. 最小开发流程

1. 创建插件根目录和 `mcp/server.mjs`。
2. 实现 `initialize`、`tools/list`、`tools/call`。
3. 为每个工具定义唯一名称、描述和 JSON Schema。
4. 实现内部参数校验和结构化错误。
5. 明确只读、写入、删除和审批边界。
6. 添加 README，列出依赖、入口、工具和安全说明。
7. 将插件放入宿主监听范围，验证热更新。
8. 执行 MCP 冷启动、工具发现和最小调用测试。
9. 验证打包后的资源路径。
10. 记录已验证项和未验证项。

## 12. 测试与验收

至少验证：

- `initialize` 返回稳定 `serverInfo`
- `tools/list` 返回预期工具数量和 schema
- 未知工具返回标准错误
- 非法参数返回结构化错误
- 只读工具无副作用
- 写工具的成功、拒绝和失败路径
- 取消信号能终止长任务
- stdout 不包含非 MCP 输出
- 进程退出后无残留子进程
- 热更新可重新加载工具列表
- 缓存或输出文件不会触发重载循环

应用侧至少验证：

```bash
node_modules/.bin/tsc --noEmit -p tsconfig.json
node_modules/.bin/tsc --noEmit -p electron/tsconfig.json
git diff --check
```

报告必须区分：

- 已实际执行的验证
- 未执行的验证
- 依赖外部系统或人工确认的结果

## 13. 发布检查清单

- [ ] 插件入口可由 `node` 独立启动
- [ ] MCP 消息严格使用换行分隔 JSON-RPC
- [ ] stdout 只输出协议消息
- [ ] `serverInfo` 版本正确
- [ ] `tools/list` schema 完整
- [ ] 工具名稳定且不冲突
- [ ] 参数在插件内部重新校验
- [ ] 路径和命令执行有边界检查
- [ ] 只读工具无副作用
- [ ] 写操作有审批或显式确认
- [ ] 错误结构稳定
- [ ] 大结果有截断或分页
- [ ] 依赖和权限已写入 README
- [ ] 热更新路径正确
- [ ] 打包资源路径已验证
- [ ] 最小调用和失败路径已测试

## 14. 禁止事项

- 禁止依赖宿主自动安装依赖。
- 禁止在 stdout 输出调试日志。
- 禁止把测试数据、缓存、构建产物打进运行时包。
- 禁止工具 schema 与实现不一致。
- 禁止使用模糊工具名或万能工具。
- 禁止静默覆盖、静默删除或无限制读取。
- 禁止让插件绕过宿主审批。
- 禁止依赖上一次进程内存状态。
- 禁止把未验证结果描述为已验证。
