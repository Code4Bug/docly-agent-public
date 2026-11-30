# Agent 运行错误提示

`agent:run` 抛出的错误会先在 `src/lib/agentError.ts` 中归一化，再写入对话消息。

## 工具调用上限

当错误信息包含“Agent 已达到 N 轮工具调用上限”时：

- 对话区显示专用错误卡片，不再展示 Electron IPC 错误前缀。
- 卡片说明达到上限的轮数，并提示缩小任务范围或调整设置。
- 提供“打开设置”和“重新执行”操作。
- 状态栏同步显示“任务未完成：已达到 N 轮工具调用上限”。
- 消息保留 `failureKind: "iteration_limit"`，历史会话恢复后仍能识别。

## 其他错误

其他运行错误会去掉 `Error invoking remote method '...': Error:` 前缀，并以通用“任务执行失败”卡片展示。

## 空响应与推理耗尽

当模型没有返回最终文本或工具调用时：

- Agent Loop 会自动提高本次请求的 Max Tokens 并重试一次，上限为 16k。
- 重试提示会要求模型减少重复推理，直接给出最终结果。
- 如果重试后仍为空，错误信息会附带 `finish_reason`、已输出 token 数，并提示“仅返回了推理内容”。
- 这类错误常见于推理模型把输出额度全部消耗在 reasoning 阶段，可通过提高模型 Max Tokens 或缩短子任务范围解决。

## 网络连接失败

- `fetch` 出现 `fetch failed`、连接重置、DNS 失败或 socket 中断时，客户端会自动重试一次。
- 两次都失败时，错误信息会保留底层 `code` 和服务地址，例如 `ECONNRESET`、`ENOTFOUND`。
- UI 会把裸 `fetch failed` 归一化为“模型连接失败”，提示检查网络、代理、DNS 或 Base URL。
