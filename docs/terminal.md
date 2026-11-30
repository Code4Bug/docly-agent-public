# 终端

## 使用入口

1. 点击右侧边栏的“终端”Tab。
2. 点击“终端窗口”标题右侧的 `+` 新建 shell 会话。
3. 新终端会作为编辑器标签页打开，并同步出现在右侧终端窗口列表。

## 实现边界

- 前端使用 `@xterm/xterm` 渲染 ANSI 输出并处理键盘输入。
- Electron 主进程通过 `terminal:create`、`terminal:write`、`terminal:close` IPC 管理 shell 子进程。
- Windows 使用 `node-pty` + ConPTY 创建终端，默认 Shell 为 PowerShell，可在“设置 → 系统 → 终端 Shell”切换为 `cmd`；修改仅影响之后新建的终端。
- 非 Windows 平台优先通过系统自带 `/usr/bin/expect` 创建伪终端，保证提示符、回显和交互输入正常；缺少 `expect` 时回退为普通 shell 管道。
- 新建终端默认使用当前工作区作为 `cwd`；没有工作区时使用用户目录。
- 终端标签会随工作区视图状态恢复，但恢复后启动的是新的 shell 会话，历史进程不会保留。
- 主进程会保留每个存活终端最近 200000 个字符的输出，供 Agent 工具读取。
- 关闭终端标签页或应用时会清理终端进程组；需要长期运行并可查询日志的进程应使用 `service_*`，不要依赖终端中的后台运算符。

## Agent 工具

- `terminal_open`：在当前工作区打开新的终端标签页，等待 shell 会话就绪后返回 `terminalId`。
- `terminal_activate`：按 `terminalId` 激活已有终端标签页，并切换到右侧终端列表。
- `terminal_list`：列出仍存活的终端会话，返回 `terminalId`、标题、工作目录、shell、PID 和已捕获输出字符数。
- `terminal_read`：读取终端最近输出并移除 ANSI 控制序列。只有一个终端时可省略 `terminalId`，默认返回末尾 30000 字符。
- `terminal_send`：向已有终端写入命令并按回车，不会创建新终端。发送前需要用户审批，发送后应调用 `terminal_read` 查看结果。
- 终端会话只在对应终端标签页存在时可用；标签关闭后，Agent 工具无法再访问该会话。
