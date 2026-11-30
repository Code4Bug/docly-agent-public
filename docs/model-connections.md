# 模型连接与接口嗅探

## 配置粒度

一个模型配置对应一个具体模型，连接能力绑定以下字段组合：

- `baseUrl`
- `model`

能力结果保存为 `capabilities.chatCompletions`、`capabilities.responses` 与 `capabilities.reasoningEfforts`。不能只按供应商缓存，因为同一供应商的不同模型可能支持不同接口与思考级别。

当 `baseUrl` 或 `model` 发生变化时，旧能力会自动失效，必须重新嗅探。仅修改名称、Temperature、Max Tokens 等非连接字段不会清除能力。

## 配置流程

1. 填写 Base URL 与 API Key。
2. 同步供应商模型列表。
3. 从列表选择一个具体模型，或手动填写模型标识。
4. 点击“嗅探当前模型”，分别测试 `/chat/completions` 与 `/responses`，并检测各接口是否接受思考级别参数。
5. 保存配置，接口与思考级别嗅探结果随该模型配置一起持久化。

## 嗅探规则

- 两个接口都成功：同时记录两种能力，运行时优先使用 Responses。
- 仅一个接口成功：只记录成功能力，另一个接口不参与调用。
- HTTP 404、405、501：视为接口不支持，标记为已跳过，不展示为连接失败。
- 两个接口都不可用：该配置不进入可用模型列表，需检查 Base URL、模型标识或凭据。

## 思考级别

- 支持四档：低、中、高、极高，对应 OpenAI-compatible 的 `low`、`medium`、`high`、`xhigh`。
- Responses 使用 `reasoning.effort`，Chat Completions 使用 `reasoning_effort`。
- 嗅探会分别记录两种调用方式实际接受的档位；界面只展示当前调用方式可用的档位。
- 未嗅探到思考级别能力时不发送相关字段，避免影响普通模型。
- 重新嗅探或切换调用方式后，不可用的当前档位会自动回退到中档；中档也不可用时回退到最低可用档。

## 推理方式选择

- 每个模型独立保存 `apiMode`，可在“设置 > 模型”的模型卡片或详情中切换。
- 只展示该模型已嗅探支持的方式；两个接口都可用时，默认仍优先 Responses。
- 用户显式选择 Chat Completions 后，运行时直接调用 `/chat/completions`，不会先调用 Responses。
- 重新嗅探后若当前方式不再受支持，会自动回退到剩余的可用方式。

## 运行时回退

若当前选择为 Responses，但实际请求返回 404、405 或 501，且该模型已确认支持 Chat Completions，客户端会回退到 Chat Completions。其他错误不会静默回退，避免掩盖鉴权、限流或服务端故障。
