# 三端桌面打包

项目使用 `electron-builder` 生成 macOS、Windows 和 Linux 安装包。产物统一写入 `release/`。

## 目标矩阵

| 平台 | CPU 架构 | 产物 |
|---|---|---|
| macOS | x64、arm64 | `.dmg`、`.zip` |
| Windows | x64 | NSIS 安装包、`.zip` |
| Linux | x64 | `.AppImage`、`.tar.gz` |

## 构建前依赖

以下内容不会由打包命令自动安装或生成：

1. 已安装项目依赖。
2. `docly-editor/dist-standalone` 或 `DOCLY_STANDALONE_DIR` 指向的 standalone 目录。
3. `plugins/docly-office-toolkit` 目录。

安装后的应用使用 Electron 内置 Node 运行时启动 Office 插件，不要求用户安装系统 Node。

从对应原项目更新本地副本：

```bash
npm run update:docly
npm run update:plugins
```

两个目录都已被 Git 忽略。更新命令会同步本地目录，并重建 `build-assets/` 下的 ZIP；干净检出可直接从 ZIP 还原这两个目录：

```bash
npm run extract:build-assets
```

也可以设置 `DOCLY_STANDALONE_DIR` 临时指向其他 standalone 构建目录。

## 打包命令

在对应操作系统上执行：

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

只构建当前系统：

```bash
npm run package
```

默认打包会关闭 macOS 证书自动发现，避免本地机器存在 Apple Development 证书时逐个文件签名并请求时间戳服务。需要正式签名时执行：

```bash
npm run package:mac:signed
```

签名前必须安装 Developer ID Application 证书；Apple Development 证书只适合本机调试，不适合外部分发。

## GitHub 自动打包与发布

`.github/workflows/release.yml` 在推送 `v*` tag 时自动构建 macOS、Windows 和 Linux 产物，并发布到 `Code4Bug/docly-agent-public` 的 GitHub Release。也可以在 Actions 页面手动触发并填写已存在的 tag。

```bash
git tag v0.1.6
git push github v0.1.6
```

tag 必须与 `package.json` 的 `version` 一致，否则工作流会在打包前失败。发布文件包含安装包、blockmap 和 `latest*.yml` 更新元数据。

强制将 tag 移动到当前 HEAD 并触发自动化构建：

```bash
# 默认使用 package.json 版本，例如 v0.1.6
npm run trigger:github

# 指定 tag
npm run trigger:github -- v0.1.6
```

脚本要求工作区干净。远端 tag 与当前 HEAD 不同时，脚本执行 `git tag -f` 并强推 tag；两者相同时，`push` 不会产生新事件，脚本改用已登录的 `gh workflow run` 或 `GH_TOKEN` 调用 API 强制派发 `workflow_dispatch`。需要更换远端时设置 `GITHUB_REMOTE`。

工作流直接从仓库读取以下 ZIP，不依赖 GitHub Release 附件：

```text
build-assets/docly-standalone.zip
build-assets/docly-office-toolkit.zip
```

`docly-standalone.zip` 内包含 `dist-standalone/` 和版本信息，`docly-office-toolkit.zip` 内包含 `docly-office-toolkit/`。工作流在打包前执行 `npm run extract:build-assets`，将两者还原到忽略目录后执行构建。

单独重建两个 ZIP：

```bash
npm run package:build-assets
```

其余仓库 secrets：

| Secret | 用途 |
|---|---|
| `MAC_CSC_LINK` / `MAC_CSC_KEY_PASSWORD` | Developer ID Application 证书及密码 |
| `WIN_CSC_LINK` / `WIN_CSC_KEY_PASSWORD` | Windows Authenticode 证书及密码 |
| `APPLE_ID` / `APPLE_APP_SPECIFIC_PASSWORD` / `APPLE_TEAM_ID` | Apple notarization 凭证 |
| `PUBLIC_RELEASE_TOKEN` | 对 `Code4Bug/docly-agent-public` 拥有 Contents 写权限的 PAT |

签名 secrets 为空时仍可生成未签名安装包，但不应作为正式更新源。

`GITHUB_TOKEN` 只能写入当前仓库，无法跨仓库发布 Release，因此必须配置 `PUBLIC_RELEASE_TOKEN`。该 PAT 至少需要 `Code4Bug/docly-agent-public` 的 `Contents: Read and write` 权限。

## 自动更新

应用使用 `electron-updater` 读取 `Code4Bug/docly-agent-public` GitHub Release 的 `latest*.yml`，在正式安装版启动 15 秒后自动检测一次，此后每 4 小时检测一次。检测到新版本时只展示信息，不自动消耗流量下载。

“设置 > 关于 > 软件更新”支持：

- 查看当前版本、最新版本、发布时间和 Release Notes。
- 手动检查更新。
- 下载更新并显示百分比、已下载大小和速度。
- macOS 下载完成后打开 DMG 手动覆盖安装；Windows/Linux 下载完成后重启并安装。
- 打开对应的 GitHub Release 页面。

自动更新要求 GitHub Release 可被客户端匿名读取。仓库保持私有时，安装后的客户端无法完成版本检测，除非另行部署带鉴权的更新服务。

macOS 不使用 Squirrel 自动覆盖安装：应用会下载与当前 CPU 架构匹配的 DMG、校验 SHA-512，下载完成后由“打开安装包”按钮打开 DMG，用户将 Docly Agent 拖入 Applications 覆盖安装。该流程不要求 Developer ID，但未签名应用首次安装时仍可能需要执行 `xattr -cr "/Applications/Docly Agent.app"`。Windows/Linux 继续使用 `electron-updater` 自动下载和安装；Windows 正式分发建议使用 Authenticode 签名。

如果旧版 macOS 客户端点击“重启并更新”后出现 `Code signature ... did not pass validation`，说明该客户端仍在调用 Squirrel 自动安装。需要手动安装包含 DMG 手动更新流程的新版本后，后续更新才会使用新流程。

## 平台约束

- macOS 包必须在 macOS 上构建；Windows 和 Linux 无法生成可签名的 macOS 应用。
- Linux AppImage 和 tar.gz 建议在 Linux 上构建，避免依赖宿主机缺失的 Linux 工具链。
- Windows NSIS 建议在 Windows 上构建；跨平台构建不纳入默认验证范围。
- 签名不是本地打包的前置条件。正式分发时，macOS 使用 Developer ID 并完成 notarization；Windows 使用 Authenticode 证书。未配置签名时，只能作为未签名包验证功能。
- macOS 未签名包安装到 `/Applications` 后需要清除隔离属性，否则 Gatekeeper 可能提示应用已损坏或无法打开：`xattr -cr "/Applications/Docly Agent.app"`；权限不足时使用 `sudo xattr -cr "/Applications/Docly Agent.app"`。
- Linux AppImage 下载后需要自行添加执行权限：`chmod +x Docly-Agent-*.AppImage`。

## 产物命名

文件名格式为：

```text
Docly-Agent-<version>-<os>-<arch>.<ext>
```

Windows 构建前会使用 `build/icon.ico`，macOS 使用 `build/icon.icns`，Linux 使用 `build/icon.png`。
