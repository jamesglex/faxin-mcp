# 法信检索 MCP 2.0.0

通过本地 stdio 接入法信的 30 个工具。支持法信大纲、法条及释义关联、期刊与图书阅读、引文追踪和证据核对。请使用已获授权的账号，并在专用 Chrome 窗口自行登录。

## 选择安装包

| 使用环境 | 下载安装包 | 安装与使用 |
| --- | --- | --- |
| macOS · Codex、WorkBuddy 等 | [macOS 2.0.0](https://github.com/jamesglex/faxin-mcp/releases/download/v2.0.0/faxin-mcp-2.0.0.zip) | [多客户端接入](docs/macos/多客户端接入.md) · [工具和阅读指南](docs/macos/README.md) |
| Windows x64 · WorkBuddy | [Windows 2.0.0](https://github.com/jamesglex/faxin-mcp/releases/download/v2.0.0/faxin-mcp-workbuddy-windows-x64-2.0.0.zip) | [安装及回退](docs/windows/README.md) |

[版本发布页](https://github.com/jamesglex/faxin-mcp/releases/tag/v2.0.0) · [下载全套指南](https://github.com/jamesglex/faxin-mcp/releases/download/v2.0.0/faxin-mcp-guides-2.0.0.zip) · [SHA-256 校验清单](SHA256SUMS)

请从发布页选择对应系统的 ZIP。页面自动生成的 Source code 压缩包仅含仓库文档和示例。两个安装包都含有对应版本的程序源码。

### 首次使用

- **macOS** 请在固定目录解压。Codex 用户可运行 `install.command`。单独使用 WorkBuddy 时，按多客户端指南准备依赖并用 `client_config.py` 生成本机配置。
- **Windows** 请先安装桌面版 Google Chrome。保存任务并退出 WorkBuddy，完整解压后运行 `01-Install.cmd`。用 `02-Check.cmd` 自检，按需用 `03-Login.cmd` 登录。
- **在客户端验收** 请新建任务，调用 `faxin_catalog` 核对版本和工具，检查 `faxin_access_status` 与 `faxin_device_session`，再用 `faxin_status` 确认登录。具体文献能否阅读全文取决于官网授权。

## 文档与配置

- [多台电脑使用同一账号](docs/macos/多机使用.md) · [Windows 共享目录设置](docs/windows/README.md)。默认只在本机协调，配置多机保护前请避免同时使用同一账号。
- [macOS 验收记录](docs/macos/验收记录.md) · [Windows 交付核验](docs/windows/验收记录.md)。Windows 版已完成跨平台离线测试，仍需在 Windows 实机验证 WorkBuddy 和网站登录。
- [macOS 配置示例](examples/macos-stdio.example.json) · [Windows 配置示例](examples/windows-workbuddy.example.json)。示例路径须替换，Windows 可用 `07-Export.cmd` 生成本机 JSON。
- OCR 可能误识条号、数字或分栏，请核对原页。遇验证码、访问过频或授权提示时停止操作，由本人处理。请勿上传浏览器资料、配置备份或网站凭据。
