# 定时任务

## 类型

定时任务分为两类：

- `agent`：到点后创建新 Agent 会话，执行 `prompt`，可绑定 Skill。
- `script`：由 Electron 主进程直接执行固定脚本，不进入 Agent Loop，不消耗模型调用。

所有任务都必须指定 `scope`：

- `global`：全局任务。脚本存放在应用家目录的 `scripts/`。
- `project`：项目任务。脚本存放在创建时工作区的 `.agent/scripts/`，任务会记录该工作区路径。

旧版本没有 `scope` 的任务在读取时迁移为 `global`。

## 脚本目录

生产环境：

```text
~/.docly-agent/scripts/
```

项目环境：

```text
<workspace>/.agent/scripts/
```

开发态使用独立的开发应用家目录，因此全局脚本位于 `~/.docly-agent-dev/scripts/`。

## 创建脚本任务

```text
scheduled_task
action: create
title: 每10秒写测试文件
taskType: script
scope: global
scriptName: schedule_test_writer
scriptContent: printf '%s\n' "test" >> "$HOME/Downloads/schedule_test.txt"
scheduleType: interval
everySeconds: 10
```

规则：

- `scriptName` 只能是文件名，不允许路径分隔符；省略扩展名时，macOS/Linux 自动补 `.sh`，Windows 自动补 `.ps1`。
- 提供 `scriptContent` 时写入或覆盖脚本；省略时绑定已经存在的脚本。
- 脚本创建需要用户审批。
- 脚本任务按配置的工作目录执行：全局任务使用全局脚本目录，项目任务使用项目工作区根目录。
- 默认单次执行超时为 5 分钟，同一任务的上一轮尚未结束时不会重叠执行。
- 删除定时任务不会自动删除脚本文件。

## 固定间隔

固定间隔使用 `everySeconds`，最低 1 秒。旧配置中的 `everyMinutes` 会自动换算为秒。调度器每秒检查一次到期任务。
