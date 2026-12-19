# 法信检索 MCP 3.0.0

**本人在专用 Chrome 登录，检索和阅读在同一浏览器会话的后台运行。** 服务保留 30 个工具，支持法信大纲、法条与释义关联、期刊和图书阅读、证据定位。文献全文以法信账号实际授权为准。

## 安装与升级

| 使用环境 | 下载 | 指南 |
| --- | --- | --- |
| macOS · Codex、WorkBuddy 等本地 stdio 客户端 | [macOS 3.0.0](https://github.com/jamesglex/faxin-mcp/releases/download/v3.0.0/faxin-mcp-3.0.0.zip) | [安装、升级和回退](docs/macos/多客户端接入.md) · [工具和阅读](docs/macos/README.md) |
| Windows 10/11 x64 · WorkBuddy | [Windows 3.0.0](https://github.com/jamesglex/faxin-mcp/releases/download/v3.0.0/faxin-mcp-workbuddy-windows-x64-3.0.0.zip) | [安装、升级和回退](docs/windows/README.md) |

[3.0.0 发布页](https://github.com/jamesglex/faxin-mcp/releases/tag/v3.0.0) · [全套指南和配置示例](https://github.com/jamesglex/faxin-mcp/releases/download/v3.0.0/faxin-mcp-guides-3.0.0.zip) · [三个 ZIP 的 SHA-256 校验值](https://github.com/jamesglex/faxin-mcp/releases/download/v3.0.0/SHA256SUMS) · [保留的 2.0.0 版本](https://github.com/jamesglex/faxin-mcp/releases/tag/v2.0.0)

请下载对应平台的安装包，其中包含程序源码。GitHub 自动生成的 Source code 附件仅含文档、示例和校验清单。两个平台都需桌面版 Google Chrome。

- **首次安装** 在 Mac 上首次接入 Codex 可运行 `zsh install.command`，WorkBuddy 请按多客户端指南生成本机配置。在 Windows 上先退出 WorkBuddy，完整解压后运行 `01-Install.cmd` 和 `02-Check.cmd`。
- **从 2.0.0 升级** 先保存研究结果、备份配置，结束旧版专用浏览器和相关客户端的法信连接。工作进程退出后，原有标签编号和临时研究记录会失效。保留旧目录，解压到新目录，避免同时运行两版。Mac 请按指南切换启动路径。Windows 已有同名服务时用 `05-Replace.cmd`，核对后输入 `REPLACE`。

## 确认后台检索

1. 在客户端新任务调用 `faxin_catalog()`。应返回 `version="3.0.0"` 和 `window_mode="background"`。2.0.0 也有 30 个工具，升级时请核对版本号。
2. 用 `faxin_access_status()` 和 `faxin_device_session()` 检查访问与占用情况。本机可用时调用 `faxin_status()`。如需登录，请在专用 Chrome 自行登录，再调用 `faxin_status()`。Windows 也可用 `03-Login.cmd` 和 `08-Status.cmd`。
3. 确认 `status="authenticated"` 且 `window="background"` 后开始检索。用 `faxin_handoff(action="状态")` 可在本机核实当前窗口状态。需要核对原页时用 `action="显示"`，查看结束后用 `action="后台"`。人工操作期间暂停自动检索。

冷启动或网站打开新窗口时，专用 Chrome 可能短暂显示。遇到登录失效、验证、访问过频或无法确认窗口状态时，请停止操作并核对提示，避免重复提交。可用 `faxin_browser_link` 取得适合在 Agent 内置浏览器复核的官网链接。内置浏览器独立登录，MCP 不向其转移登录凭据。

## 文档与配置

- [多台电脑使用同一账号](docs/macos/多机使用.md) · [Windows 共享目录设置](docs/windows/README.md)。默认只在本机协调，多机使用请依次切换。请勿上传浏览器资料、配置备份、密码或验证码。
- [macOS 验收记录](docs/macos/验收记录.md) · [Windows 交付核验](docs/windows/验收记录.md)。Windows 版已做跨平台离线测试，仍需在 Windows 实机核验窗口控制和 WorkBuddy 接入。
- [macOS 配置示例](examples/macos-stdio.example.json) · [Windows 配置示例](examples/windows-workbuddy.example.json)。请按本机实际安装路径和原服务名配置。Windows 可运行 `07-Export.cmd` 生成本机 JSON。
