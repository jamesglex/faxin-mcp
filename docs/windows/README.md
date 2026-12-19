# 法信 MCP 3.0.0 · Windows 版 WorkBuddy

适用于 Windows 10/11 x64 桌面版 WorkBuddy。安装包自带 Python 3.13、Playwright 驱动、简体中文 OCR 和所需依赖。另请准备按标准位置安装的桌面版 Google Chrome，并为解压、安装和浏览器数据预留约 1 GB 空间。

**首次安装用 01-Install.cmd。已有同名本地服务，从 2.0 升级用 05-Replace.cmd。** 登录后调用 `faxin_status`，专用 Chrome 会尝试隐藏窗口，沿用当前标签和登录会话。无需向 Agent 发送密码、验证码或 Cookie。

## 安装或升级

1. 使用平时运行 WorkBuddy 的 Windows 账号，先完成 WorkBuddy 的首次启动。如果正在使用旧版法信，请先保存研究结果，确认其他对话不再需要法信，再关闭专用 Chrome 并退出所有连接旧版法信的客户端。旧版工作进程可能需要一段时间才会退出。安装程序不会强制结束进程。
2. 把 ZIP **完整解压到新的本地短路径**，例如 `C:\Tools\Faxin3`。不要覆盖旧版解压目录，也不要在 ZIP 预览中运行脚本。
3. 在解压后的文件夹内按下表选择入口。安装程序会检查文件、驱动和 OCR，分别在两个本机 MCP 会话中核对 30 个工具、版本、构建标识及新版窗口控制参数。通过后才会备份并修改默认配置。
4. 重新打开 WorkBuddy，在“专家·技能·连接器 → 连接器”中查看并启用 `faxin`，新建任务执行下方验收指令。若 WorkBuddy 使用其他配置文件，可改用 **07-Export.cmd**。

| 使用场景 | 操作 |
| --- | --- |
| 首次添加服务 | 双击 **01-Install.cmd**。已有相同启动命令时不重复写入，已有不同命令时停止。 |
| 已有 2.0 或其他本地 stdio 版 faxin | 双击 **05-Replace.cmd**，核对后输入 `REPLACE`。保留原启停和超时设置，移除旧启动参数、工作目录、环境变量和自动批准清单。 |
| 只检查安装情况 | **02-Check.cmd** 检查本机组件、工具和默认配置指向，不提交法信检索。 |
| 本人登录 | **03-Login.cmd** 在需要登录时显示专用 Chrome。完成登录后运行 **08-Status.cmd** 或在 WorkBuddy 调用 `faxin_status`。如果官网已确认登录，程序会核实后台状态。 |
| 核对登录和后台状态 | **08-Status.cmd** 访问法信个人中心核实登录，登录成功后另查本机窗口状态。未确认隐藏时会提示。 |
| 回退本次安装或升级 | 退出相关客户端后运行 **04-Rollback.cmd**，输入 `UNDO`。只回退本次写入的 `faxin`，保留其他工具。若该项后来有修改则停止。 |
| 设置多台电脑协调使用同一账号 | **06-Device.cmd**，按下方“多机共用账号”说明操作。 |
| 只生成本机配置 | **07-Export.cmd** 安装本机程序并导出独立 JSON，保持 WorkBuddy 配置原状。 |

## 在 WorkBuddy 中验收

可将这段指令粘贴到新任务中。

> 请调用 faxin_catalog、faxin_access_status 和 faxin_device_session，核对版本、访问状态与多机占用。本机可用时调用 faxin_status。需要登录就调用 faxin_login，等我本人在专用 Chrome 完成登录后再用 faxin_status 核验。确认登录后调用 faxin_handoff，action 设为“状态”，报告当前窗口是否已转入后台。遇到验证或过频提示就停止，不要自动重试。

预期 `faxin_catalog` 返回版本 `3.0.0` 和构建标识 `windows-x64-workbuddy-2`。2.0 和 3.0 都有 30 个工具，升级验收请同时看版本号。若仍为旧版，请确认客户端已完全退出后重开，并排查项目级同名服务或禁用设置。离线自检、客户端实际发现工具、官网确认登录、窗口隐藏与特定文献全文权限需要分别核实。

### 窗口控制

访问法信入口发生连接错误时，服务会尝试显示专用 Chrome，便于本人检查。若看到 `ERR_CONNECTION_RESET`，说明浏览器连接被重置，登录状态和文献权限均未核实。请勿连续重试。待官网可用后调用 `faxin_status()` 复核。

| 操作 | 预期行为 |
| --- | --- |
| `faxin_status()` | 访问法信核验登录。返回 `authenticated` 表示已确认登录，并尝试隐藏同一专用 Chrome 窗口。 |
| `faxin_handoff(action="状态")` | 只读检查当前专用窗口。返回字段 `window` 可为 `background`（已隐藏）、`visible`（未隐藏）、`closed`（已关闭）或 `unknown`（无法核实）。 |
| `faxin_handoff(action="显示")` | 恢复专用窗口供本人检查。可传 `tab` 指定当前服务中的标签。 |
| `faxin_handoff(action="后台")` | 手动操作完毕后再把专用窗口转入后台。若刚完成登录，先调用 `faxin_status` 核实。 |

后台检索沿用同一浏览器会话，不关闭标签、不导出 Cookie，也不会迁移到 WorkBuddy 内置浏览器。手动操作期间 MCP 会暂停检索，恢复后台后再继续。若窗口控制失败或状态为 `unknown`，请查看提示并人工核对，不要重复提交检索。需要登录、验证、扫码、付费或下载时由本人完成，遇到访问过频请停止。隐藏窗口不能绕过网站限制，也不能保证关闭客户端后浏览器仍长期运行。

## 文件位置与回退

- 安装目录为 `%LOCALAPPDATA%\FaxinMCP\workbuddy-3.0.0-r1`。升级保留旧版程序，两版沿用同一用户的 `%LOCALAPPDATA%\FaxinMCP\state`。请勿同时运行两个版本。版本切换涉及工作进程重启，内存中的研究编号、标签引用不会跨进程保留，登录是否持续以法信再次核验为准。
- 默认配置为 `%USERPROFILE%\.workbuddy\mcp.json`。程序只合并标准 UTF-8 JSON 中的 `mcpServers.faxin`。首次无文件时从空配置开始，回退后保留空配置。格式异常、远程同名项、链接或确认期间发生变化的配置会停止写入。
- 升级前的备份在配置文件同目录，名称形如 `.mcp.json.faxin-*.bak`。备份可能含其他连接器密钥，请仅在本机保管。使用新版的 **04-Rollback.cmd** 恢复旧版指向前，请保留旧版安装目录。手动导入的连接器由本人在 WorkBuddy 中恢复。
- 本版独立导出为 `%LOCALAPPDATA%\FaxinMCP\workbuddy-faxin-3.0.0.json`。旧版的 `workbuddy-faxin.json` 保留原样。若新版同名导出文件内容不同，请先备份并移走该文件。需要手动配置时，在连接器页选择自定义连接器，导入或合并本版 JSON。若只接受单个服务，请用 `mcpServers.faxin` 对象，名称设为 `faxin`。旧版条目应切换到新命令，避免重复接入。不要整份覆盖其他连接器。
- 本包未做整包代码签名。可比对 ZIP 随附的 SHA-256 校验文件。若单位策略阻止运行，请联系管理员核对包来源和校验值，不要关闭终端防护。

## 多机共用账号

- 同一 Windows 用户的多个客户端各用一个 stdio 连接，通过本机命名管道共享同一工作进程、专用浏览器、研究标签和访问预算。仅接入可信客户端。内置浏览器可使用 `faxin_browser_link` 取得官网入口，其登录、访问预算及多机保护均与本服务独立。
- 默认模式 `local_only` 无法发现另一台电脑。建议先在原电脑停止检索并退出法信，再切换电脑。请勿复制登录资料、备份或 `state` 目录到其他机器。
- 如需多机互斥，各端应指向**同一个实时 SMB 共享子目录**。Windows 可用 `\\NAS\Legal\FaxinLock` 或映射网络驱动器下的专用子目录，Mac 可用对应的 `/Volumes/Legal/FaxinLock`。不能使用同步盘。
- 退出各客户端并等待服务结束后，Windows 运行 **06-Device.cmd**，输入完整共享子目录路径，停用时输入 `OFF`。Mac 按对应版本说明配置。先用 `faxin_device_session` 查看状态，经本人确认后再占用。切换前在原电脑显示专用窗口、退出官网、关闭专用窗口并确认释放。服务不会抢占其他设备或远程注销账号。未接入的程序及人工登录仍可能造成冲突。

## 检索与阅读

先选账号具备权限的样本。用 `faxin_search` 选择“法信大纲”，通过 `faxin_outline` 和 `faxin_article_research` 关联条文，再用 `faxin_related_materials` 逐库找释义、期刊或图书。用 `faxin_evidence_map` 检查正文证据和缺口。

对期刊或图书命中调用 `faxin_open_reader`，图书可先查 `faxin_book_toc`，再用 `faxin_read` 按节或按页阅读。扫描页使用本机 Tesseract OCR，引用前应核对原页条号、数字和双栏顺序。网页结构异常时用 `faxin_diagnose` 检查，不能据此认定无结果。

## 适用范围和组件

开发环境为 macOS。Windows x64 依赖经过静态检查，安装程序会在目标机执行本地自检。Windows 命名管道、用户权限、专用 Chrome 窗口隐藏与恢复、WorkBuddy 实际调用、法信在线授权和跨机 SMB 互斥仍需实机验收。

连接器设置可参阅 [WorkBuddy 官方连接器指南](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Connector) 和 [MCP 格式说明](https://www.codebuddy.cn/docs/ide/User-guide/MCP)。若客户端实际使用的配置位置不同，请采用上文的导出方式。

随包采用 [Python 3.13.14 Windows 嵌入版](https://www.python.org/downloads/release/python-31314/) 和 [Tesseract 简体中文模型](https://github.com/tesseract-ocr/tessdata_fast/tree/87416418657359cb625c412a48b6e1d6d41c29bd)。版本见 `source/uv.lock`，许可见 `runtime/LICENSE.txt`、`app/tessdata/LICENSE`、`packages.zip` 内的包元数据和 Playwright 许可文件。
