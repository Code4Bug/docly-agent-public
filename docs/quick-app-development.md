# Docly 快应用开发规范

## 1. 定义

快应用是运行在 Docly Agent 内的静态 Web 应用，使用独立 `webview`、独立存储分区和受限 `window.docly` API。

快应用不直接访问 Node、Electron、文件系统或系统 IPC。

## 2. 目录

工作区快应用：

```text
<workspace>/.agent/docly-apps/<app-id>/
```

全局快应用：

```text
~/.docly-agent/docly-apps/<app-id>/
```

开发中的快应用位于：

```text
<workspace>/.agent/docly-apps/.drafts/<app-id>/
~/.docly-agent/docly-apps/.drafts/<app-id>/
```

草稿目录至少包含：

```text
manifest.json
task.json
index.html
app.js
styles.css
```

只有通过校验并发布后，才会移动到正式 `docly-apps/<app-id>/` 目录。

V1 不安装依赖、不启动 dev server、不执行构建。

## 3. manifest

```json
{
  "manifestVersion": 1,
  "id": "weekly-report",
  "name": "项目周报",
  "version": "0.1.0",
  "apiVersion": 1,
  "entry": "index.html",
  "description": "读取当前工作区并生成周报",
  "tags": ["office", "productivity"],
  "permissions": [
    "workspace.read",
    "editor.open",
    "ui.notify"
  ]
}
```

约束：

- `id` 必须与目录名一致
- `id` 只能包含小写字母、数字和连字符
- `entry` 必须是应用目录内的 HTML 相对路径
- `tags` 可多选，当前支持 `office`、`game`、`health`、`learning`、`productivity`、`lifestyle`、`finance`、`tools`、`creative`、`other`
- 权限必须在宿主支持的权限列表内
- 权限由用户首次打开时授权，应用不能自行授权
- 草稿 manifest 不得新增创建请求未允许的权限

## 4. 宿主 API

preload 会注入：

```js
window.docly.invoke(method, params)
window.docly.on(eventName, listener)
```

### host.getContext

```js
const context = await window.docly.invoke("host.getContext");
```

返回：

```json
{
  "app": {
    "scope": "workspace",
    "id": "weekly-report",
    "name": "项目周报",
    "version": "0.1.0"
  },
  "workspace": {
    "id": "a1b2c3d4e5f6",
    "name": "docly-agent"
  },
  "theme": "dark"
}
```

### workspace.list

需要权限：`workspace.read`

```js
const entries = await window.docly.invoke("workspace.list", {
  path: "",
  depth: 1
});
```

返回项：

```json
{
  "name": "README.md",
  "path": "README.md",
  "kind": "file",
  "size": 1024
}
```

### workspace.readText

需要权限：`workspace.read`

```js
const file = await window.docly.invoke("workspace.readText", {
  path: "README.md",
  maxBytes: 200000
});
```

返回：

```json
{
  "text": "...",
  "truncated": false,
  "size": 1024
}
```

只允许读取当前工作区内文件，单次最多 1 MB。该接口只接受文本内容，二进制文件请使用 `workspace.readBinary`。

### workspace.readBinary

需要权限：`workspace.read`

按原始字节读取当前工作区文件，返回 base64 编码。宿主不判断文件类型，也不解析 DXF、DWG 等内容，后续解析和渲染由快应用自行完成。

```js
const file = await window.docly.invoke("workspace.readBinary", {
  path: "drawing.dwg",
  maxBytes: 10000000
});

const binary = atob(file.dataBase64);
const bytes = new Uint8Array(binary.length);
for (let index = 0; index < binary.length; index += 1) {
  bytes[index] = binary.charCodeAt(index);
}
```

返回：

```json
{
  "dataBase64": "...",
  "truncated": false,
  "size": 294574
}
```

路径仍限制在当前工作区内，单次最多读取 10 MB。超过上限时返回前 `maxBytes` 字节，并将 `truncated` 设为 `true`。

### editor.open

需要权限：`editor.open`

```js
await window.docly.invoke("editor.open", { path: "README.md" });
```

### ui.notify

需要权限：`ui.notify`

```js
await window.docly.invoke("ui.notify", {
  message: "已生成周报",
  level: "success"
});
```

## 5. 事件

当前支持：

```js
window.docly.on("visibility.changed", (event) => {
  console.log(event.visible);
});
```

页面从激活转为后台时，应暂停轮询、动画和高频任务。

## 6. 安全规则

- 禁止远程脚本和远程样式
- 禁止 `connect-src` 外部网络请求；仅允许加载应用目录内的同源资源
- 允许加载应用目录内的 WebAssembly（WASM）；Emscripten/embind 运行时需要 `unsafe-eval`，但 Node、文件系统和外部网络仍被禁用
- 不启用 Worker
- 禁止导航到应用 origin 外
- 禁止 `window.open`
- 禁止读取工作区外路径
- 禁止伪造其他应用的 appRef
- 禁止自行新增 manifest 权限
- 快应用不能用 `localStorage` 代替需要跨设备恢复的业务数据

## 7. Agent 工具

Agent 的完整发布流程：

1. `quick_app_create`：创建 `.drafts/<app-id>/` 草稿，需要用户审批
2. `file_read`、`file_write`：修改草稿源码
3. `quick_app_validate`：校验 manifest、入口、权限、大小、路径和远程资源
4. `quick_app_publish`：再次校验并原子移动到正式目录，需要用户审批
5. `quick_app_discard`：删除未发布草稿，需要用户审批
6. `quick_app_delete`：删除已发布快应用，需要用户审批
7. `quick_app_list`：同时列出正式应用与草稿

正式快应用删除时不会直接永久删除源码，而是移动到：

```text
<workspace>/.agent/docly-apps/.trash/
~/.docly-agent/docly-apps/.trash/
```

同时会清理该快应用的权限授权记录。

全局目录 `~/.docly-agent/docly-apps` 已加入 Agent 可访问范围，但写入仍需要审批。

## 8. 开发方式

1. 在“快应用”侧栏点击“+”
2. 选择分类标签，可多选
3. 选择“工作区”或“全局”
4. 选择允许的权限
5. 选择“空白创建”或“交给 Agent”
6. “空白创建”会立即校验并发布骨架
7. “交给 Agent”会保留草稿，Agent 完成校验与发布后才进入正式列表
8. 草稿和正式应用卡片会展示标签，并可通过标签按钮修改
9. 草稿卡片支持校验、发布、Agent 修改和删除
10. 正式应用卡片支持打开、分享、导出、查看源码、作用域迁移和软删除

## 9. 导入导出

正式快应用可以导出为单个 `.doclyapp` 文件。该文件是 JSON 包，包含应用目录内的源码和 `manifest.json`，不包含权限授权、缓存或工作区数据。

- “导出”可选择保存位置
- “分享”在 macOS 打开系统分享菜单；其他平台生成分享包并在文件管理器中定位
- “导入”可选择导入到全局或当前工作区
- 导入时会重新校验 manifest、入口、路径、文件数量、总大小和远程资源
- 包内路径必须是应用目录内的相对路径，不允许路径穿越、符号链接或跨平台非法文件名
- 权限授权不会随包导入，首次打开时仍需用户确认
- 目标位置已有相同 ID 时自动追加序号（如 `weekly-report-2`）并同步改写 manifest

## 10. 作用域迁移

- 工作区快应用可升级为全局快应用，之后可在所有工作区使用
- 全局快应用可迁移到当前工作区，之后仅在该工作区显示
- 迁移会移动应用目录并保留 ID、manifest 和当前工作区的权限授权
- 目标作用域存在相同 ID 的应用或草稿时迁移会中止，不会覆盖已有内容
- 快应用的本地存储与缓存属于原作用域，不会随目录迁移
