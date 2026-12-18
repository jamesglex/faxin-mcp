# 法信 MCP 2.0.0 · Windows 版 WorkBuddy

本包面向运行桌面版 WorkBuddy 的 Windows 10/11 x64 电脑。使用当前 Windows 用户的权限安装。请准备桌面版 Google Chrome，使用标准安装位置。包内自带 Python、Playwright 驱动、简体中文 OCR 和锁定的依赖，无需另外安装 Python、Node.js 或开发工具。请保留约 1 GB 空间用于解压、安装和浏览器数据。

## 三步开始

1. 在 Windows 上先完成 WorkBuddy 的首次启动，保存任务并正常退出。将 ZIP **全部解压** 到本地短路径，例如 `C:\Tools\Faxin`。不要在压缩包预览窗口内运行脚本。请用平时运行 WorkBuddy 的账号操作。
2. 双击 **01-Install.cmd**。先校验文件、运行本机驱动与 OCR、在两个本地 MCP 会话中核验全部 30 个工具，再备份和合并配置。初次解压可能需要几分钟。提示已写入或已配置后重开 WorkBuddy。安装程序不会强制退出应用、修改系统代理或自动登录。
3. 在 WorkBuddy 的“专家·技能·连接器 → 连接器”查看并启用 `faxin`，在新任务中执行下面的验收指令。需要登录时，在法信专用 Chrome 窗口由本人完成。也可先双击 **03-Login.cmd** 打开专用窗口。

> 请仅调用 faxin_catalog、faxin_access_status 和 faxin_device_session 查询版本、本机访问状态与多机占用。若本机可以访问，请调用 faxin_status。若提示登录，请调用 faxin_login，等我在专用 Chrome 完成后再核验。遇到验证或访问过频就停止，不要重试。

验收时应看到版本 `2.0.0`、构建标识 `windows-x64-workbuddy-1`。离线自检通过、WorkBuddy 发现工具、法信确认登录和目标文献开放全文是四项独立结果。登录成功对应 `authenticated`。如果只看到旧工具，请先保存任务，完全退出后重开 WorkBuddy 并新建任务，检查是否有禁用项或项目级同名配置。

## 安装、替换和撤回

| 入口 | 行为 |
| --- | --- |
| 01-Install.cmd | 仅新增或识别相同的本地 faxin。不会自动覆盖另一个启动命令。 |
| 02-Check.cmd | 离线核验文件、OCR、驱动、30 个工具及默认配置指向，不提交法信检索。 |
| 03-Login.cmd | 本人需要登录时打开专用 Chrome。 |
| 04-Rollback.cmd | 退出 WorkBuddy 后运行，输入 UNDO。只恢复本次安装前的 faxin。若该项有后续修改会停止。 |
| 05-Replace.cmd | 仅在明确切换已有同名本地服务时使用。退出 WorkBuddy，输入 REPLACE，备份后替换。旧环境变量、工作目录、自动批准清单不沿用，保留已有启停和超时设置。 |
| 06-Device.cmd | 可选。配置多台电脑协调使用同一账号的共享目录。 |
| 07-Export.cmd | 安装程序并导出本机绝对路径 JSON，保留 WorkBuddy 配置原状。 |
| 08-Status.cmd | 访问官网个人中心核验登录状态，结果只显示状态。 |

- 默认用户配置为 `%USERPROFILE%\.workbuddy\mcp.json`。按标准 UTF-8 JSON 合并 `mcpServers.faxin`，保留其他条目。首次没有配置时从空配置开始，撤回后保留空配置。已有的非标准 JSON、远程同名项、链接或冲突文件会停止写入。
- 原配置备份保存在同一目录的 `.mcp.json.faxin-*.bak`。可能包含其他服务密钥，请仅在本机保管，不要上传。回退保留本地程序、专用浏览器目录和备份。
- 程序安装至 `%LOCALAPPDATA%\FaxinMCP\workbuddy-2.0.0-r1`，专用资料保存在 `%LOCALAPPDATA%\FaxinMCP\state`。请勿把 state、备份或浏览器资料复制到另一台电脑。
- 使用自定义路径或客户端未自动识别时，运行 **07-Export.cmd**。在连接器页右上角选“自定义连接器”，按客户端的 MCP 配置入口导入或合并 `%LOCALAPPDATA%\FaxinMCP\workbuddy-faxin.json`。若界面只接受单个服务，用文件中 `mcpServers.faxin` 对象，并将名称设为 `faxin`。不要整份覆盖其他连接器。导出文件仅适用于生成它的电脑和用户。
- 若单位策略禁止运行随包程序，请联系管理员核对包来源和校验值。安装包未做整包代码签名。不要关闭终端防护或绕过组织策略。

## 账号与资料

- 同一 Windows 用户的多个客户端各自使用 stdio，通过本机命名管道连接同一个专用 Chrome 工作进程。它们共享登录现场、研究标签和访问预算。请只接入可信客户端。研究记录保存在进程内，服务退出后失效。
- 登录、扫码、验证码、付费和下载需由本人在网站完成。账号授权范围由法信决定。访问间隔、重复检索限制和过频暂停是客户端保护措施，不保证网站不会触发验证。不要向 Agent 发送密码、验证码或 Cookie。
- `faxin_browser_link` 可给有内置浏览器的 Agent 提供净化后的官网入口。内置浏览器使用自己的登录状态，不参与 MCP 的访问预算和多机锁。
- Windows 和 Mac 默认各自运行，`local_only` 无法检测另一台电脑。建议先在原电脑停止检索、退出官网，再切换电脑。需要协调时，两端均要配置指向**同一个实时 SMB 共享子目录**的路径。不得使用同步盘。示例为 `\\NAS\Legal\FaxinLock`，Mac 挂载同一共享后可对应 `/Volumes/Legal/FaxinLock`。
- 变更多机设置前先退出各客户端的法信服务并等待后台进程结束。Windows 运行 **06-Device.cmd**，输入完整共享子目录路径，停用时输入 OFF。Mac 按原版说明配置。通过 `faxin_device_session` 先查看状态，经本人明确确认后再占用。切换前在原电脑退出官网、关闭专用窗口、确认释放。锁不会自动抢占或强制注销另一台电脑，未接入的客户端和人工登录仍可能产生冲突。

## 检索与阅读验收

先选一个账号已获授权的样本，逐项验证。大纲和法条研究可从 `faxin_search` 选“法信大纲”，经 `faxin_outline`、`faxin_article_research` 绑定条文，再用 `faxin_related_materials` 逐库找释义、期刊、图书。用 `faxin_evidence_map` 检查哪些材料已有正文证据。

对期刊或图书命中调用 `faxin_open_reader`。图书可以先看 `faxin_book_toc`，再用 `faxin_read` 按节或按页阅读。扫描页使用单页本地 Tesseract 简体中文 OCR。识别可能误读条号、数字和双栏顺序，引用前请核对原页。遇到官网页面变化用 `faxin_diagnose` 检查，结构异常不能据此认定没有检索结果。

## 交付核验和来源

本包按 Windows x64 组装，开发环境为 macOS。已对 Windows 原生依赖做静态检查，并使用隔离环境测试协议、配置、样页与 OCR。目标机上的 Windows 命名管道、NTFS 权限、实际 WorkBuddy 工具发现、法信在线授权及跨机 SMB 互斥仍须分别验收。首次配置前会在目标机执行本地自检。

按 [WorkBuddy 官方连接器指南](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Connector) 的自定义连接器方式接入。配置字段参见其链接的 [MCP 格式说明](https://www.codebuddy.cn/docs/ide/User-guide/MCP)。用户路径参考 [WorkBuddy Windows 接入示例](https://toolport.app/clients/workbuddy/)，以本机客户端实际打开的配置为准。安装程序只写 WorkBuddy 的用户文件，其他 IDE、项目目录和原 Mac 配置均保持原状。

随包采用 [Python 3.13.14 Windows 嵌入版](https://www.python.org/downloads/release/python-31314/) 和 [Tesseract 简体中文模型](https://github.com/tesseract-ocr/tessdata_fast/tree/87416418657359cb625c412a48b6e1d6d41c29bd)。运行依赖见 source/uv.lock，各组件许可见 runtime/LICENSE.txt、app/tessdata/LICENSE、packages.zip 内的包元数据和 Playwright 许可文件。
