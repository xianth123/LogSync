# LogSync

面向 macOS 和原生 Windows 的日志同步工具，支持个人 Agent 配置项目和结合日志、代码排障。

当前公开版本：[0.3.1](https://github.com/xianth123/LogSync/releases/tag/v0.3.1)。

| 系统 | 安装包 | 给个人 Agent 的安装提示词 |
| --- | --- | --- |
| macOS | [下载 ZIP](https://github.com/xianth123/LogSync/releases/download/v0.3.1/LogSync-0.3.1-agent-macOS.zip) | [INSTALL_PROMPT.txt](https://github.com/xianth123/LogSync/releases/download/v0.3.1/INSTALL_PROMPT.txt) |
| Windows 原生 | [下载 ZIP](https://github.com/xianth123/LogSync/releases/download/v0.3.1/LogSync-0.3.1-agent-Windows.zip) | [INSTALL_PROMPT_WINDOWS.txt](https://github.com/xianth123/LogSync/releases/download/v0.3.1/INSTALL_PROMPT_WINDOWS.txt) |

下载提示词文本，将整段发给个人 Agent；也可解压 ZIP 后使用包内 INSTALL_PROMPT.txt。Agent 按 AGENT_INSTALL.md 验证并安装程序、MCP、logsync-setup 和 logsync-sync。Codex、Cursor 提供自动注册，其他客户端按实际支持的 MCP/Skill 格式接入。

安装完成后会打开本机界面，让用户先配置自己的项目、环境、模块、服务器、本地代码及日志目录。也可明确要求 Agent 使用 logsync-setup 辅助配置。之后可说“排查某环境某项目的问题”，Agent 会尝试调用 logsync-sync；未指定日期默认今天（UTC+8）。

需要 Python 3.11+，第三方依赖在安装时下载。macOS 的 SSH 同步需要 GNU rsync 3.x；Windows 为原生 Python + SSH/SFTP，无需 WSL。安装包不含真实项目配置、日志或凭据；升级保留既有数据并备份配置。

[SHA256SUMS](https://github.com/xianth123/LogSync/releases/download/v0.3.1/SHA256SUMS) 可校验下载文件；包内 manifest.json 可校验 wheel。

0.3.1 包含跨系统配置、Windows 盘符、Agent 对话配置和定向同步能力。SSH 不校验服务端主机密钥，仍进行密码或私钥认证。

140 项 Python 测试通过；macOS 已完成干净安装及隔离 SSH/SFTP 验证。Windows 真机整套安装尚待验收，安装时必须运行包内 python -m logsync.windows_check。

历史版本保留在 [Releases](https://github.com/xianth123/LogSync/releases)。
