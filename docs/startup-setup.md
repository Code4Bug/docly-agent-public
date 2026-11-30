# 启动设置与全局命令

首次启动 Docly Agent 会显示全屏分步蒙层，依次配置：

- 默认工作区、系统上下文和 Windows 终端 Shell
- Node.js 与 Python 运行环境扫描与选择
- 基础模型连接配置；已有模型时显示已设置状态
- 是否开启长期记忆与梦境生成
- 浅色、深色或跟随系统主题
- 全局命令 `da` 的启用状态

完成或跳过引导后，下次启动不再自动显示；之后可从“设置 > 启动”再次修改。`onboardingCompleted` 和 `globalCommandEnabled` 保存在 `~/.docly-agent/docly-agent-config.json` 的 `startup` 字段。

## Node.js 与 Python 运行环境

启动引导会扫描 PATH、登录 Shell、常见系统安装目录和版本管理器，列出当前机器可用的 Node.js、Python 可执行文件。

- Node.js 默认使用应用内置运行时，不需要系统安装；也可以切换到本机或第三方 Node.js。
- Python 默认自动选择第一个兼容环境；Office 文档工具需要 Python 3.9 或更高版本。
- 支持手动选择可执行文件绝对路径，适合 nvm、pyenv、Conda、venv 等环境。
- 自定义路径保存前会重新验证，选择结果保存在 `system.runtimes`。
- 运行时配置只影响 Docly 启动的插件、脚本、自定义工具和终端子进程，不会修改系统全局 PATH。
- 修改运行时后 Office 插件会自动重启；Python 不可用只会影响 Office 工具，不阻塞应用主功能。

## 全局命令

启用后，应用会创建：

- macOS / Linux：`~/.docly-agent/bin/da`
- Windows：`~/.docly-agent/bin/da.cmd`

macOS / Linux 会把 `~/.docly-agent/bin` 写入当前 shell 的启动配置；若存在 `~/.local/bin`，同时安装一份受 Docly 管理的 `da` 副本。Windows 会安装 CMD 入口 `da.cmd`、更新当前用户 PATH，并在 Windows PowerShell 5.1 profile 中安装 `da` 函数，避免 PowerShell 策略或权限导致 `.cmd` 无法执行。新开终端后生效；当前终端找不到命令时可执行 `source ~/.zshrc`，Windows 则需重开 CMD/PowerShell。

用法：

```bash
# 将当前目录添加为工作区并打开
da

# 当前目录、显式当前目录或显式绝对路径
da
da .
da ./
da /absolute/path/to/project
```

目标目录不存在时会先创建，再添加为工作区并打开。

命令通过单实例转发给已运行的应用；应用未启动时会先启动，再打开目标工作区。

`da` 包装脚本会按运行形态选择正确启动目标：

- 开发态：Electron 可执行文件 + 当前项目目录
- macOS：`.app` 内部应用可执行文件
- Windows：安装后的 `.exe`
- Linux AppImage：`APPIMAGE` 指向的镜像文件
- Linux 安装版：安装后的应用可执行文件

应用启动时若检测到全局命令已启用，会自动重写脚本，避免升级或切换开发/安装环境后仍指向旧路径。
