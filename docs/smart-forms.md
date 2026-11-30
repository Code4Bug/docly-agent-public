# 智能表单

`smart_form` 是常驻内置工具。Agent 在任务信息不足、方案选择会影响后续执行，或需要用户一次性补充多个细节时，根据当前对话和工作区上下文生成表单。

## 行为

1. Agent 调用 `smart_form`，提交表单标题、说明和字段定义。
2. 工具立即返回 `waiting_for_user`，当前 Agent 轮次结束，不阻塞后续操作。
3. 表单作为独立消息永久保留在对话流中，并记录 `waiting`、`submitted`、`cancelled` 状态。表单卡片本身不会进入模型上下文。
4. 用户提交后，表单转为只读并记录答案；系统把答案整理成一条新的用户消息，开启下一轮 Agent。
5. 用户也可直接在聊天输入框发送内容。此时表单转为 `cancelled`，原输入作为新的用户消息开启下一轮。
6. 用户点击取消时只更新表单状态，不开启新轮次。未完成的表单在应用重启后仍可从历史中查看和继续填写。

## 字段

| type | 用途 | 返回值 |
|---|---|---|
| `text` | 短文本，例如名称、日期、数量 | `string` |
| `textarea` | 长文本，例如“其他补充” | `string` |
| `radio` | 互斥单选 | `string` |
| `checkbox` | 多选 | `string[]` |

每个字段支持 `id`、`label`、`description`、`placeholder`、`required` 和 `options`。`radio`、`checkbox` 必须提供至少两个不同选项；表单最多 12 个字段。

## 示例

```json
{
  "title": "补充合同审查要求",
  "description": "以下信息会直接影响审查范围和输出格式。",
  "fields": [
    {
      "id": "stance",
      "type": "radio",
      "label": "审查立场",
      "required": true,
      "options": ["甲方", "乙方", "中立审查"]
    },
    {
      "id": "checks",
      "type": "checkbox",
      "label": "重点检查项",
      "options": ["付款条款", "违约责任", "知识产权", "争议解决"]
    },
    {
      "id": "notes",
      "type": "textarea",
      "label": "其他补充",
      "placeholder": "填写特殊背景、红线要求或需要保留的条款"
    }
  ]
}
```

表单发布时工具返回：

```json
{
  "ok": true,
  "status": "waiting_for_user",
  "title": "补充合同审查要求",
  "message": "表单已展示，当前轮次结束，等待用户提交或直接输入。"
}
```

用户提交后产生的下一条用户消息示例：

```text
已提交智能表单「补充合同审查要求」：
- 审查立场：乙方
- 重点检查项：付款条款、违约责任
- 其他补充：不要调整第 8 条的管辖约定
```
