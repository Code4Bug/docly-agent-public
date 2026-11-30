# MCP 服务管理

## 支持范围

- 设置页“工具与插件 → 远程 MCP 服务”支持添加、编辑、删除、测试和重新加载 MCP 服务。
- 当前支持 Streamable HTTP MCP，配置中的 `type` 可为 `http` 或 `streamable-http`。
- 可直接填写名称、URL、请求头 JSON，也可粘贴标准 `mcpServers` JSON 自动填充。

## 连接流程

1. 向配置的 MCP URL 发送 `initialize` 请求。
2. 记录响应头中的 `Mcp-Session-Id`，发送 `notifications/initialized`。
3. 调用 `tools/list`，支持 `nextCursor` 分页。
4. 调用工具时使用 `tools/call`，返回文本会优先按 JSON 解析。

## 存储与安全

- MCP 服务配置保存在 Electron `userData/docly-agent-config.json`。
- 请求头通过 Electron `safeStorage` 加密；系统不支持加密时回退为明文，但配置文件权限保持 `0600`。
- 设置页只返回请求头名称，不把已保存的请求头值回传到渲染进程。

## 工具命名

远程工具统一注册为：

```text
mcp_<服务名>_<工具名>
```

名称只保留小写字母、数字、下划线和连字符，最长 64 个字符；重名时追加服务 ID 前缀。执行时由 `McpServerManager` 路由回原始工具名，避免不同 MCP 服务之间发生冲突。
