# HarmonyOS PC Dev Skill

给 Codex 等支持 Agent Skills 的工具使用。入口是 [SKILL.md](SKILL.md)，只按实际执行环境加载一条路线：

- [外部开发主机](references/host-development.md)：用 macOS、Windows 或 Linux 构建、签名并部署到鸿蒙 PC。
- [鸿蒙 PC 本机](references/on-device-ssh-hdc.md)：应用或 agent 通过本机开发终端的 SSH 入口运行 HDC，再用无线调试连接同一台鸿蒙 PC。
- [公共验收手册](references/verify-deployment.md)：需要安装、启动或排查时才读。

使用时把仓库目录作为 `harmony-pc-dev` 放入 agent 的 skills 目录，或直接让 agent 从 `SKILL.md` 开始。例：“用 `$harmony-pc-dev` 在我的鸿蒙 PC 验证这个 HAP，只做覆盖安装。”

经验来自 CruxBot 真机测试：Mac → 鸿蒙 PC 无线安装，Linux 构建，以及 HiShell 本机 SSH → HDC → 同机安装并重启。Windows 指引依据华为 SDK 文档，不代表这次重新在 Windows 上实测。本文不依赖 CruxBot，也不包含任何实际设备地址、凭据或原始聊天记录。
