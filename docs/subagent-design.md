# Subagent 通讯设计

## 目标

主 Agent 可以把边界清晰、可独立执行的任务委派给子 Agent，并接收结构化执行结果。子 Agent 使用独立对话上下文，不直接继承主 Agent 的历史消息。

## 通讯链路

1. 主 Agent 调用内置工具 `subagent_run`。
2. `subagent_run` 向 `AgentCoordinator` 发布 `SubagentCommand`：
   - `agentName`：可选，子 Agent 名称。
   - `task`：完整任务命令。
   - `context`：可选补充上下文。
3. `AgentCoordinator` 创建新的 Agent Loop，使用独立 runId 和独立消息列表。
4. 同一轮返回的连续多个 `subagent_run` 调用并行执行；每个子 Agent 内部仍按工具顺序串行执行。
5. 子 Agent 执行完成后，最终文本通过标准 tool result 回传给主 Agent。
6. UI 同时收到 `subagent_start` 和 `subagent_end` 状态回调。

## 独立 Agent 通信层

同一主运行下的主 Agent 和子 Agent 通过独立的 `AgentMessageHub` 通信。通信层只负责寻址、收件箱和唤醒，不读取或改写 Agent 的模型上下文；各 Agent 仍然拥有隔离的历史记录。

1. 主 Agent 使用当前系统设置中的 `agentName` 注册到当前主运行的通信域；每个子 Agent 注册唯一的 `agentId` 和 `agentName`。
2. 主 Agent 和子 Agent 都可以使用 `agent_list` 查询其他可通信 Agent，并用 `agent_send` 发送非阻塞消息。
3. 支持三种通信方向：主 Agent → 子 Agent、子 Agent → 主 Agent、子 Agent → 子 Agent。
4. 目标正在运行时，消息排队到下一次模型调用；目标已经完成时，协调器保留其会话并自动唤醒恢复。
5. 消息进入收件箱时会立即唤醒等待中的 `agent_receive`，不再采用定时轮询。
6. 跨 Agent 主流程默认使用 `agent_send` 发送带 `requestId` 的指令，对方处理后再用 `agent_send + replyTo` 回执。消息总线按目标 Agent 分配单调递增的入站消息序号。
7. 底层保留 `agent_receive`，支持按 `from` 和 `requestId` 定向读取；`waitMs: 0` 只读取当前积压消息。
8. `agent_ask` 是阻塞能力，只适合确认目标空闲且允许短暂同步等待的场景。目标正在运行时不会中断当前回合，因此不能用 `agent_ask` 承担跨 Agent 主流程。

子 Agent 完成一次任务后不会立即销毁，而是进入可恢复的空闲状态，并保留自己的任务、历史消息和模型上下文。收到新消息时，协调器会重新启动该子 Agent 的 Agent Loop，通过 `subagent_resume` 事件通知 UI，并在本回合结束时再次发送 `subagent_end`。

消息、主 Agent 收件箱和恢复会话只存在于当前主运行内存中，不跨主运行、不跨应用重启。主运行结束后统一销毁。

## 执行过程可观测

- 子 Agent 内部的 `status`、`thinking`、`assistant`、`tool_start`、`tool_end` 和 `error` 事件会继续回传主运行。
- 回传事件使用主运行的 `runId`，并附带 `agentId`、`agentName`，前端据此把事件聚合到对应子 Agent。
- 会话流头部的 Subagent 按钮展示当前运行中的子 Agent 数量；点击后从会话流右侧打开抽屉。
- 抽屉按 `agentId` 展示 tab，每个 tab 可查看任务、状态、思考过程、工具参数与结果、Agent 输出以及运行耗时。
- 子 Agent 快照随 `ConversationSnapshot` 一并写入会话历史；恢复历史会话时会重建对应 tabs。
- 旧会话没有 subagent 字段时按空数组兼容；历史中遗留的 `running` 状态在恢复时标记为中断。

## 生命周期规则

- 子 Agent 复用主运行模型配置、工作区、文档上下文、工具能力、审批策略和取消信号。
- 子 Agent 不继承主 Agent 的会话历史，主 Agent 必须把必要背景写入 `task` 或 `context`。
- 子 Agent 不能继续调用 `subagent_run`，避免递归派生。
- 子 Agent 完成不等于销毁；空闲会话保留到主运行结束，收到消息后恢复执行。
- 主 Agent 和子 Agent 共用 `agent_list`、`agent_send`、`agent_receive`、`agent_ask` 工具协议。
- 主 Agent 停止或取消时，子 Agent 同步终止。
- 主 Agent 暂停时，子 Agent 在当前步骤结束后暂停。
- 子 Agent 触发的文件写入、脚本和 Office 修改仍走主运行的审批流程。

## 返回结构

成功执行时，`subagent_run` 返回：

```json
{
  "agentId": "uuid",
  "agentName": "researcher",
  "status": "completed",
  "content": "执行结果",
  "iterations": 2,
  "durationMs": 1200,
  "message": "子 Agent researcher 已完成，并将结果回调给主 Agent。"
}
```

子 Agent 失败时，工具调用以错误结果返回主 Agent，主 Agent 可以根据错误继续重试或调整任务。
