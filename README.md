# Windows 桌面控制 · Muse 技能

让云端 Muse 安全操作你自己的 Windows 电脑：看屏幕、点鼠标、打字、开应用、发消息、跑定时桌面任务。

**做法**：[Agentic Windows MCP](https://github.com/homenewstar/agentic-windows-mcp)（Apache-2.0，锁定 v0.9.10）在本机只绑 127.0.0.1，经 Tailscale Serve 私有网络（非公网）暴露给 Muse 的 custom connector；strict 策略 + 工具白名单分阶段放开（先只读，后点击/输入）；控制时有发光边框，`Ctrl+Alt+Shift+Space` 随时抢回。

包含：
- `SKILL.md` — 完整安装陪装指南、使用要点、安全红线、故障排查、回滚
- `scripts/client.py` — 通用 MCP 客户端（环境变量配置 endpoint/白名单，无任何个人域名与密钥）

与上游项目无隶属关系。升级上游前请重新审计，不要自动更新。
