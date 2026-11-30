# 运行时记忆架构

## 数据流

```text
Agent 轮次结束
  → 异步提炼候选主题
  → 写入 fragments/<fragment-id>.json
  → 统一记忆处理器定时扫描 / 入队后唤醒
  → 读取现有 index.json 与明细
  → 按 targetId / topicKey / 标题查重
  → 模型汇总为独立主题档案
  → 先写明细，再原子切换 index.json
  → 删除已处理碎片
```

碎片只保存已提炼的候选记忆，不保存完整会话。整个流程复用 Electron 主进程、文件系统和当前模型客户端，不引入数据库或外部队列。

## 文件布局

```text
<workspace>/.agent/memorys/
  index.json
  index.json.bak
  details/
    <memory-id>.json
  fragments/
    <fragment-id>.json
    <fragment-id>.json.processing

~/.docly-agent/memories/
  index.json
  index.json.bak
  details/
    <memory-id>.json
  fragments/
    <fragment-id>.json
    <fragment-id>.json.processing
```

`index.json` 是长期记忆的元数据入口，`details/<id>.json` 保存完整正文。碎片由多个异步任务并发写入，每个碎片使用独立 UUID 文件名，不竞争索引或明细文件。

## 主题记忆

每条长期记忆包含：

- `id`：稳定记录 ID
- `scope`：`project` 或 `global`
- `topicKey`：稳定主题键，同一主题只能对应一条记录
- `title`：用户可读标题
- `content`：体系化主题正文
- `tags`：检索标签
- `revision` / `previousContent`：修改历史与恢复依据

正文建议使用固定结构：

```text
结论：
适用范围：
关键约束：
执行方式：
未决项：
```

没有内容的栏目可以省略。不同主题不能为了减少数量而强行合并。

## 处理器约束

- 单实例、串行处理，避免多个处理器同时写长期记忆
- 每次最多处理一批碎片，默认 8 个
- 无碎片且无需存量归并时不调用模型
- 先读取现有记忆，再执行新增或合并
- 同一 `topicKey` 只保留一条记录
- 成功提交索引和明细后才删除碎片
- `appliedFragmentIds` 保证崩溃恢复后不会重复应用同一碎片
- `.processing` 文件超时后自动恢复为待处理状态
- 旧版记忆迁移后 `consolidationVersion=0`，处理器会执行一次存量主题归并；被合并的旧条目通过 `removeMemoryIds` 清理

## 持久化安全

- 明细先写入独立文件，索引最后通过临时文件和原子重命名切换
- 写入前轮换 `index.json.bak`
- 索引损坏时优先读取 `index.json.bak`
- 索引和备份都不可用时停止写入，不把损坏状态当作空记忆覆盖
- 旧版全量 `index.json`、`memory.json`、`metadata.json`、`items/` 在首次读取时自动迁移，迁移成功后清理旧文件

## 上下文注入

默认最多注入 12 条摘要，其中全局记忆优先保留，项目记忆按当前用户消息的词面相关性和更新时间排序。注入时只发送标题和作用域摘要，正文最多截取 240 字；完整内容通过 `memory` 工具查询。
