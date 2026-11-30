# Docly-Agent

基于 Vite + React + TypeScript + Electron 的桌面智能文档编辑器。界面采用 Tailwind CSS + shadcn/ui 组件模式，默认三栏布局为：

- 默认左栏：工作区切换、文档问答、会话历史、模型选择与 Agent 执行轨迹
- 中栏：文件、浏览器和终端共用的多标签编辑区
- 默认右栏：文件/Git、浏览器、终端和受管服务面板，可按需折叠
- “服务”面板可手动启动本地静态预览并切换到工作区下的相对目录，HTML 标签页右键也可直接打开浏览器预览
- 可在“设置 > 外观 > 界面布局”中整体互换工作区与文件、浏览器、终端、服务侧边栏的左右位置

文件按“设置 > 文件关联”进入 Docly、Monaco 或系统默认应用，网页使用 Electron webview。设置、模型和运行环境通过右侧抽屉统一管理。

> 桌面自动化相关能力暂时不迭代：底层实现暂时保留，但 UI 入口默认隐藏，且不注册为 Agent 工具。

## 已实现能力

### Agent Loop

- OpenAI-compatible Chat Completions / Responses API，可按模型嗅探能力并切换调用方式
- 默认最多 40 轮模型/工具循环，可在“设置 > 系统”中调整上限
- 每轮监控上下文规模，优先展示服务端返回的 prompt tokens，缺失时使用本地估算
- 工具调用事件实时展示
- 内置 `chart_render` 可在会话流中渲染折线图、柱状图/条形图、饼图/环形图和雷达图
- 内置 `smart_form` 可结合当前上下文生成文本框、多行补充、单选和多选组合表单；表单永久保留在对话流中但不进入模型上下文，发布后当前轮次结束，用户提交或直接输入后开启下一轮
- `docly-options` 由后台模型异步生成：输入区空闲 10 秒后以弱化样式显示在对应助手回复的会话流中，可点击执行，并可在“设置 > 系统”中关闭自动生成
- 问答流中识别当前工作区文件并高亮，点击可直接打开预览或编辑器标签
- 支持停止正在运行的 Agent
- 主 Agent 可通过 `subagent_run` 向隔离上下文的子 Agent 发布任务，并接收执行结果回调
- 主 Agent 与子 Agent 可通过 `agent_list`、`agent_send`、`agent_receive`、`agent_ask` 互相发送消息和请求回复
- 当前文档 HTML 作为上下文附加到任务
- 工具失败结果回传给模型继续修正
- 左侧展示最近会话，点击可恢复消息与可重试轮次
- 支持多个会话同时运行；切换历史或新建会话时，后台任务继续执行
- Agent 启动的 dev server、watch 任务通过受管服务登记，“服务”面板可持续查看日志、在浏览器快速访问、暂停或重新启动进程，并管理暂停后的记录
- 输入框支持 `/new [内容]`：新建会话，并可直接把命令后的内容作为首条消息发送
- 每个会话独立保存消息、审批、暂停状态、上下文用量和 Subagent 轨迹

### 记忆与梦境

- “设置 > 记忆与梦境”可分别开启记忆与梦境，默认关闭
- 记忆开启后，每轮推理结束会延迟提炼候选记忆，先写入临时碎片队列，再由统一处理器定时合并进长期记忆
- 项目记忆写入 `<workspace>/.agent/memorys/`，全局记忆写入应用家目录的 `memories/`
- 每个作用域的 `index.json` 只存标题、主题、标签和时间等索引信息，完整正文存放在 `details/<id>.json`
- 索引保留一个 `index.json.bak` 轮换备份；碎片存放在 `fragments/`，处理完成后自动删除
- 落盘前会参考现有记忆的主题键、标题和内容做查重合并，同主题只保留一条完整主题档案
- 开启记忆后会把有限条数的全局与项目摘要注入 Agent 上下文，完整内容可通过 `memory` 工具检索
- 梦境开启后，应用在无 Agent 任务运行时关联历史会话与记忆，每天最多生成一份短梦境，写入应用家目录的 `dream/YYYY-MM-DD.json`
- 梦境文件仅保留最近 30 天；后台模型调用可能产生费用，均只使用当前已配置模型

### 视觉与图表

- “设置 > 系统 > 视觉模型”可指定专用 VL 模型；留空时回退到当前 Agent 模型
- 模型嗅探会使用测试图片确认视觉能力，而不是只依赖模型名称或供应商声明
- `vision_recognize` 可识别本地图片或 base64 data URL，适用于验证码、截图、票据、图表、界面元素和图片文字
- `browser_capture` 返回的截图路径可直接传给 `vision_recognize` 做后续分析
- 图表通过 `chart_render` 以结构化数据生成，不写入文档文件，适合趋势、对比、占比和多维评分

### 快捷键

**全局**

- `Cmd/Ctrl + K`：打开右侧命令面板
- `Cmd/Ctrl + ,`：打开设置
- `Cmd/Ctrl + W`：关闭当前标签页
- `Cmd/Ctrl + Shift + W`：关闭窗口
- `Esc`：按当前状态退出。设置/命令面板优先关闭；Agent 运行中第一次暂停、第二次停止；文件树聚焦时清除文件夹高亮；问答输入框聚焦时失去焦点

**文件**

- `Cmd/Ctrl + N`：在当前选中的文件夹中新建文件
- `Cmd/Ctrl + O`：打开文件夹并选择文件载入编辑器
- `Cmd/Ctrl + S`：保存当前文档
- `Cmd/Ctrl + P`：打印当前激活的文件或网页标签页
- `Cmd/Ctrl + Backspace`：删除当前文件或选中的侧边栏项
- `Cmd/Ctrl + R`：刷新当前内容
- `Cmd/Ctrl + Shift + R`：从磁盘重新载入当前文档

**工作区与窗口**

- `Cmd/Ctrl + Shift + O`：打开工作区
- `Cmd/Ctrl + B`：显示文件树
- `Cmd/Ctrl + Alt + R`：刷新文件树
- `Cmd/Ctrl + Shift + B`：新建浏览器窗口
- `Cmd/Ctrl + Shift + T`：新建命令行窗口

**智能体**

- `Cmd/Ctrl + L`：聚焦文档问答输入框
- `Cmd/Ctrl + Enter`：运行问答；运行中暂停；暂停后继续
- `Cmd/Ctrl + Shift + N`：新建会话

### 模型管理

- 新增、编辑、删除模型配置
- Base URL、模型标识、Temperature、Max Tokens
- 自动嗅探 Chat Completions / Responses API、思考级别和视觉能力
- 思考级别支持四档切换（低、中、高、极高），并可按调用方式分别检测
- 支持供应商模型列表同步、接口调用方式切换和运行时回退
- API Key 在 `safeStorage` 可用时加密保存；不可用时回退到当前用户配置文件
- 连接测试与延迟展示
- 支持为应用内网络请求配置代理

### Skills

- Skill 存储在应用家目录的 `skills/<skill-id>/SKILL.md`，支持动态扫描和热更新
- 设置 > 技能可直接新建、编辑、删除、启用、停用、刷新和打开技能目录
- 输入框开头输入 `/` 可快速选择已启用技能或系统工具；系统工具使用 `/<name>`
- 用户消息中的 `/skill-id` 会在问答流中显示为技能中文名高亮标签
- 定时任务可绑定 Skill，到点自动加载技能正文；绑定不会影响该 Skill 的普通直接调用
- 定时任务可开启应用启动后运行，每次启动完成自动执行一次且不改变原定计划
- 固定间隔任务支持秒级配置，最低 1 秒，例如 `everySeconds: 10`
- 定时任务支持全局/项目作用域，以及 Agent 会话或固定脚本两种执行类型
- 输入 `@` 选择工作区文件，输入 `#` 选择工作区目录
- 所有启用技能的元信息加入模型上下文；仅本次调用技能的完整正文按需注入
- 内置 `read_skill` 工具可直接读取技能元信息和完整正文，无需通过文件工具访问 `SKILL.md`
- 内置 `create_skill`、`update_skill`、`delete_skill` 工具可在用户审批后创建、更新和删除技能
- 格式与边界见 `docs/skills.md`

### 界面配置

- 首次启动显示全屏分步引导，依次配置工作区、Node.js/Python 运行环境、模型连接（已有模型时提示已设置）、记忆与梦境、明暗主题和全局命令 `da`
- 配置使用右侧滑抽屉，包含模型、网络、角色、记忆与梦境、技能、工具与插件、Git、安全、存储、外观、启动、文件关联和系统分区
- 支持浅色、深色和跟随系统三档主题；系统主题变化时实时同步
- 可调整对话正文、思考过程、问答输入区、编辑器信息栏和工作区文件树字号
- 思考信息默认折叠，可在“设置 > 外观 > 思考过程”中开关思考模式
- 字号修改自动保存到应用家目录，并在下次启动时恢复
- 文件关联可按格式选择 Docly、Monaco 或系统默认应用；默认行为与原有扩展名硬编码一致
- 启用全局命令后，可在终端运行 `da [目录]`，将当前或指定目录加入工作区并自动打开应用；详见 [docs/startup-setup.md](docs/startup-setup.md)

### 工作区管理

- 工作区顶部可在已添加的工作区之间切换
- 通过“+”新增工作区；已知工作区列表持久化保存
- 每个工作区独立恢复打开的标签页、活动标签和文件树折叠状态

### Git

- 文件侧边栏可切换到“Git”，查看暂存、未暂存、冲突和未跟踪文件
- 支持单文件或全部暂存、取消暂存、查看 diff，以及二次确认后撤销改动
- 提交历史支持分页加载、查看提交文件 diff、切换或新建分支，以及 revert / reset / restore 历史操作
- Commit message 可由当前模型结合当前工作区变更生成，`Cmd/Ctrl + Enter` 可直接提交
- Monaco 编辑器显示新增、修改和删除行的 Git gutter 标记

### 内置工具

- `file_read`：读取工作区文本文件
- `file_write`：在工作区创建或覆盖文本文件，每次写入都需要人工审批
- `apply_patch`：使用精确上下文修改 UTF-8 文本文件，支持多文件原子事务、新增、删除和移动；二进制及非 UTF-8 文件会被拒绝
- `file_list`：递归浏览工作区文件
- `read_skill`：按技能 ID 读取元信息和完整正文，不经过文件工具
- `create_skill`：在应用家目录的 `skills/` 下创建新技能，执行前需要审批
- `update_skill`：更新已有技能的元数据或正文，未提供字段保持不变，执行前需要审批
- `delete_skill`：永久删除技能目录及其中的全部文件，执行前需要审批
- `new_session`：常驻工具，创建新会话并可发送首条消息；不受工具层懒加载影响
- `session_list`：常驻工具，查看当前工作区各会话的运行状态、消息数和是否可终止
- `session_terminate`：常驻工具，按 `sessionId` 终止指定会话当前正在执行的 Agent 任务，保留会话历史
- `compress`：常驻工具，手动压缩上下文；上下文超过可配置阈值时自动触发，默认 75%
- `smart_form`：常驻工具，根据上下文生成结构化表单并结束当前轮次；表单卡片可回看但不参与上下文，支持 text、textarea、radio、checkbox 字段混排
- `document_open`：按路径打开文档到编辑区，效果与文件树点击一致
- `browser_open`：在编辑区新建浏览器标签页，用隔离的 Electron webview 打开指定 http/https 网址，并返回稳定 `tabId`
- `browser_read`：按 `tabId` 读取指定浏览器标签页，将页面正文转换为 Markdown 返回给 Agent
- `browser_tabs`：列出所有浏览器标签页的 `tabId`、URL、标题和加载状态，用于多浏览器定向操作
- `browser_acquire_tab`：按 `tabId` 独占接管浏览器标签页；接管期间 tab 会显示当前 Agent，其他 Agent 不能同时接管
- `browser_release_tab`：释放当前 Agent 对浏览器标签页的接管；Agent 运行结束或取消时也会自动释放
- `browser_switch_tab`：按稳定 `tabId` 切换当前活动浏览器标签页
- `browser_close_tab`：按 `tabId` 关闭指定浏览器标签页
- `browser_close_all_tabs`：一次关闭全部浏览器标签页，不影响文件标签
- `browser_snapshot`：按 `tabId` 读取目标页面的可见交互元素，返回稳定 CSS selector、文本、value、checked/disabled 状态和滚动位置
- `browser_action`：按 `tabId` 对指定浏览器标签页执行原生鼠标点击、双击、右键、悬停、拖拽、滚动、缩放、文本输入、按键、下拉选择、聚焦、导航、前进后退、刷新和等待；结果包含应用前后台、目标激活和页面可见性状态
- `browser_click`、`browser_scroll`、`browser_zoom`、`browser_type`、`browser_press`、`browser_hover`、`browser_drag`、`browser_select`、`browser_navigate`、`browser_wait`：面向常见浏览器动作的语义化快捷工具，模型可优先直接调用
- `browser_capture`：按 `tabId` 截图；目标标签无需激活，应用窗口可以在后台；仅当窗口被最小化/隐藏、页面不可见或 webview 未挂载（如 `about:blank`）时拒绝截图
- `web_search`：使用隐藏的 Electron 浏览器完成网页搜索或加载指定 URL，等待页面渲染后将内容转换为 Markdown 返回
- `tab_list`：列出全部编辑器标签页及 `tabId`、类型、标题、路径/URL、激活状态和未保存状态
- `tab_read`：按 `tabId` 或当前激活标签读取文件、浏览器、终端、diff、快应用和桌面标签；桌面标签返回窗口元数据
- `tab_close`：按 `tabId` 或当前激活标签关闭任意标签；未保存文件必须先经过用户审批，终端关闭时同步清理进程
- `active_tab_read`：兼容旧调用，行为等同省略 `tabId` 的 `tab_read`
- `subagent_run`：向子 Agent 发布独立任务并等待结果回调；子 Agent 不继承主对话上下文，也不能继续派生
- `agent_list`、`agent_send`、`agent_receive`、`agent_ask`：查询、发送、接收或阻塞请求其他 Agent 消息
- `memory`、`dream`：检索、保存、修正、删除和恢复记忆，或生成、查看、删除梦境；写操作需要审批
- `terminal_open`、`terminal_activate`、`terminal_list`、`terminal_read`、`terminal_send`：管理交互式终端；发送命令前需要审批
- `service_start`、`service_list`、`service_read`、`service_stop`：启动、查询、读取日志和停止受管常驻服务；启动与停止需要审批
- `vision_recognize`：调用视觉模型识别本地图片或 data URL
- `chart_render`：在会话流中渲染图表，不生成文件
- `tool_search`、`tool_load`、`tool_unload`：按工具层搜索、加载和卸载懒加载工具
- `script_exec`：在工作区运行 shell 脚本，每次执行都需要人工审批

### Docly Office MCP 插件

默认加载当前项目内置副本：

```text
开发态：plugins/docly-office-toolkit/mcp/server.mjs
打包后：<app resources>/docly-office-toolkit/mcp/server.mjs
```

插件运行时会监听 `mcp/`、`lib/`、`python/` 和 `package.json` 的变化。文件更新后会自动重启 MCP 子进程，不需要重启 Electron；也可以在“设置 > 工具”中点击“重新加载”手动触发。

通用插件接入与开发规范见 [`docs/agent-plugin-development-spec.md`](./docs/agent-plugin-development-spec.md)。

常驻服务登记、进程树回收和遗留进程处理见 [`docs/services.md`](./docs/services.md)。

主/子 Agent 的命令发布、结果回调和生命周期规则见 [`docs/subagent-design.md`](./docs/subagent-design.md)。

插件提供 12 个工具：

```text
docx_create
docx_edit
docx_inspect
docx_template
xlsx_create
xlsx_edit
xlsx_inspect
pptx_create
pptx_inspect
office_query
office_validate
office_delete
```

所有会修改 Office 文件的插件工具在执行前都需要人工审批。

### Docly 编辑器

开发或构建默认使用本地 `docly-editor/dist-standalone`；该目录被 Git 忽略。从 Docly 原项目更新本地产物并重建 CI ZIP：

```bash
npm run update:docly
```

干净检出后可直接从仓库 ZIP 还原：

```bash
npm run extract:build-assets
```

需要指向其他 standalone 目录时设置：

```text
$DOCLY_STANDALONE_DIR
```

Vite 开发服务器直接映射该目录的 `/docly/*` 资源；生产构建时自动复制到 `dist/docly`。Docly 运行在独立 iframe 中，避免 Vue 全局样式与 React/Tailwind 样式冲突。

主进程会监听当前已打开文档的磁盘变化。Agent 通过 `file_write`、Office MCP 工具或 `script_exec` 修改当前文件后，渲染进程会自动重新读取并刷新 Docly 预览，无需手动点击“重载”。

### 多标签编辑区

文件、浏览器和终端共用同一标签栏：

- 文件树点击文件会在新标签中打开；已打开文件会直接切换到现有标签
- 浏览器标签由 Agent 调用 `browser_open` 创建，可同时打开多个网址，同一 URL 也可打开多个独立标签
- 切换标签不会丢失未保存文件内容；关闭脏文件时会先确认，确认关闭后未保存改动会失效
- 个别站点在 webview 中显示异常时，可在浏览器标签右上角改用系统浏览器打开

### Monaco 文件编辑器

工作区内的非 Office 文件可直接从文件侧边栏打开：

- `.md`、`.txt`、`.csv` 以及常见源码和配置文件由 Monaco 加载
- 根据文件扩展名自动启用语法高亮、代码折叠、查找替换等编辑器能力
- 支持编辑后通过顶部“保存”按钮或 `Cmd/Ctrl + S` 写回原文件
- 文本按 UTF-8 读写，单个文件上限 20 MB
- 二进制文件会给出明确提示，避免把图片、压缩包等内容误当文本渲染

默认仍由 Docly 处理 Office/PDF/OFD/图片，由 Monaco 处理 Markdown、文本和 CSV；具体格式可在“设置 > 文件关联”中调整，也可改为交给系统默认应用打开。

## 目录结构

```text
docly-agent/
├── build-assets/           # 本地与 GitHub Actions 共用的 ZIP 构建资产
├── docly-editor/           # Docly 编辑器产物，由 update:docly 同步
├── electron/
│   ├── agent/              # Agent Loop、OpenAI client、工具注册
│   ├── desktop/            # 桌面自动化底层实现（暂停迭代）
│   ├── documents/          # 文档监听与生命周期
│   ├── git/                # Git 状态、历史、分支与提交
│   ├── logging/            # 日志与进程诊断
│   ├── memory/             # 记忆、梦境与后台调度
│   ├── plugin/             # MCP stdio client
│   ├── runtime/            # Node.js / Python 运行环境解析
│   ├── services/           # 受管常驻服务、进程组与日志生命周期
│   ├── settings/           # 模型与工作区配置
│   ├── skills/             # Skill 扫描、存储与热更新
│   ├── tools/              # 文件、浏览器、终端、视觉与路径安全
│   ├── ipc.ts              # IPC handlers
│   ├── main.ts             # Electron 主进程
│   └── preload.ts          # contextBridge API
├── plugins/
│   └── docly-office-toolkit/ # 内置 Office MCP 插件运行时
├── public/
│   └── docly-frame.html    # 隔离的 Docly Vue 运行时
├── shared/
│   └── contracts.ts        # 主进程与渲染进程共享契约
├── src/
│   ├── components/chat/    # 左侧问答区
│   ├── components/editor/  # Docly、Monaco、浏览器和终端宿主
│   ├── components/git/     # Git 变更、历史与提交界面
│   ├── components/layout/  # 右侧文件、浏览器、终端和服务面板
│   ├── components/settings/# 模型与工具设置
│   └── components/ui/      # shadcn 风格基础组件
├── tests/                  # Vitest 与集成测试
├── docs/                   # 功能与架构文档
└── README.md
```

## 安装与运行

安装依赖后启动开发环境：

```bash
# 1. 安装依赖
npm install

# 2. 启动开发环境
npm run dev
```

生产构建：

```bash
npm run build
```

三端桌面打包：

```bash
# macOS arm64，本地未签名包
npm run package:mac:arm64

# macOS x64，本地未签名包
npm run package:mac:x64

# Windows x64
npm run package:win

# Linux x64
npm run package:linux
```

完整目标矩阵、构建前置依赖和签名说明见 [docs/packaging.md](docs/packaging.md)。

推送与 `package.json` 版本一致的 `v*` tag 会触发 GitHub Actions 三端自动打包，并将产物发布到 [Code4Bug/docly-agent-public](https://github.com/Code4Bug/docly-agent-public/releases)；应用内更新检测也从该仓库读取。macOS 下载并校验 DMG 后打开安装包，Windows/Linux 使用自动安装，详见该文档。

### macOS 安装说明

本地构建的 macOS 包未签名。将 `Docly Agent.app` 拖入 `/Applications` 后，需要在终端执行以下命令清除隔离属性，否则系统可能提示应用已损坏或无法打开：

```bash
xattr -cr "/Applications/Docly Agent.app"
```

若提示权限不足，请在命令前加 `sudo`：

```bash
sudo xattr -cr "/Applications/Docly Agent.app"
```

## 环境变量

默认路径已写入代码。需要覆盖时，在启动命令前导出环境变量：

```bash
export DOCLY_STANDALONE_DIR=/absolute/path/to/dist-standalone
export DOCLY_OFFICE_PLUGIN=/absolute/path/to/docly-office-toolkit/mcp/server.mjs
export DOCLY_NODE_BIN=/absolute/path/to/node

npm run dev
```

说明：

- `DOCLY_STANDALONE_DIR` 在 Vite 开发/构建阶段读取；默认值为 `docly-editor/dist-standalone`。
- `DOCLY_OFFICE_PLUGIN` 和 `DOCLY_NODE_BIN` 由 Electron 主进程读取；`DOCLY_NODE_BIN` 用于调试时覆盖运行时配置。常规情况下请在“设置 > 启动 > Node.js 与 Python”中选择内置 Node 或第三方环境。
- 从 Finder 启动打包应用时不会继承 shell 环境变量；默认路径仍然生效。
- 打包应用通过 Electron 内置 Node 运行时启动 Office 插件，不要求系统安装 Node。

## 模型配置示例

OpenAI：

```text
Base URL: https://api.openai.com/v1
Model: gpt-4.1-mini
```

兼容网关：

```text
Base URL: http://127.0.0.1:8080/v1
Model: your-model-name
```

系统会按模型能力选择或回退到 `/chat/completions`、`/responses`。如果填写的地址已经以对应接口路径结尾，则不会重复追加。

## 数据与安全

- 开发态应用家目录为 `~/.docly-agent-dev`，打包态为 `~/.docly-agent`
- 全局模型、API Key、外观配置和最近工作区指针保存在 `<APP_HOME>/docly-agent-config.json`
- Skill 文件保存在 `<APP_HOME>/skills/`，启停状态保存在 `<APP_HOME>/docly-agent-config.json`
- 安全围栏目录保存在 `<APP_HOME>/docly-agent-config.json`，可在设置中选择、增加和删除
- 当前工作区的已打开标签、激活标签和审批策略保存在 `<workspace>/.agent/workspace.json`
- 右侧面板折叠状态与拖拽宽度保存在 `<APP_HOME>/docly-agent-config.json`
- 当前工作区的会话元数据保存在 `<workspace>/.agent/conversations/metadata.json`，包含当前会话 ID 和历史会话摘要
- 当前工作区的每个会话独立保存在 `<workspace>/.agent/conversations/sessions/<sessionId>.json`
- 工作区内旧版 `current.json` / `history.json` 会一次性迁移到独立会话文件，原文件保留不删除
- 窗口尺寸、位置和最大化状态保存在 `<APP_HOME>/window-state.json`
- 按日分片的运行日志保存在 `<APP_HOME>/logs/`，默认保留 7 天
- Electron 浏览器缓存保存在 `<APP_HOME>/cache`，编辑区浏览器使用固定持久化分区 `cache/Partitions/docly-agent-browser/`，登录状态会跨重启保留
- 工作区默认是 `Documents/docly-agent`
- Office 插件和脚本只能访问工作区或用户明确打开的文档所在目录
- Agent 工具只允许访问工作区、临时目录、当前文档目录和设置中的安全围栏目录
- `file_write`、`script_exec` 与 Office 修改工具通过主进程发起审批请求
- 浏览器工具只允许 `http://` / `https://`，网页在隔离的 Electron webview 中加载
- `web_search` 使用独立隐藏窗口加载页面，禁用 Node.js 集成、脚本弹窗和权限请求；支持 `search` 与 `page` 两种模式
- `web_search` 的 search 模式优先使用 DuckDuckGo HTML，加载失败或无结构化结果时回退到 Bing
- `web_search` 默认等待主文档加载完成后再等待 800ms 以容纳前端异步渲染，可通过 `waitMs` 调整为 0-5000ms
- `browser_read` 默认返回最多 60,000 字符 Markdown，可按需将上限提高到 200,000
- `tab_read` 默认返回最多 60,000 字符，可按需将上限提高到 200,000
- 桌面自动化相关能力暂时不迭代：底层实现和 IPC 暂时保留，但 UI 入口默认隐藏，且不注册为 Agent 工具；详见 `docs/desktop-automation.md`
- Renderer 启用 `contextIsolation`，关闭 `nodeIntegration`
- 文件保存限制在 200 MB 以内

## 开发校验

提交变更前可执行以下检查：

```bash
# TypeScript 类型检查
npm run typecheck

# 单元与集成测试
npm test

# 完整生产构建
npm run build
```

## 文档导航

- Agent 工具分层与懒加载：[docs/tool-layers.md](docs/tool-layers.md)
- 定时任务与固定脚本：[docs/scheduled-tasks.md](docs/scheduled-tasks.md)
- 智能表单协议与示例：[docs/smart-forms.md](docs/smart-forms.md)
- 上下文压缩：[docs/context-compression.md](docs/context-compression.md)
- 模型连接与接口嗅探：[docs/model-connections.md](docs/model-connections.md)
- 记忆架构：[docs/memory-architecture.md](docs/memory-architecture.md)
- 插件开发规范：[docs/agent-plugin-development-spec.md](docs/agent-plugin-development-spec.md)
- Subagent 通讯设计：[docs/subagent-design.md](docs/subagent-design.md)
- 桌面自动化（暂停迭代）：[docs/desktop-automation.md](docs/desktop-automation.md)
- 三端桌面打包：[docs/packaging.md](docs/packaging.md)
