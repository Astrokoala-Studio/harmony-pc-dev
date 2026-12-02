# HarmonyOS PC Dev Skill

An Agent Skill for Codex and other agents that support the Agent Skills format. Start with [SKILL.md](SKILL.md). The agent identifies where its commands actually execute and reads only the matching workflow:

- [External development host](references/host-development.md): build, sign, deploy, and debug HarmonyOS PC apps from macOS, Windows, or Linux.
- [On-device self-debugging](references/on-device-ssh-hdc.md): use authenticated local SSH to enter the HarmonyOS PC's development terminal, then connect HDC back to the same PC over wireless debugging.
- [Deployment verification](references/verify-deployment.md): shared checks for installation, launch, and troubleshooting.

Clone this repository as `harmony-pc-dev` in your agent's skills directory, or point the agent directly to `SKILL.md`. Example: “Use `$harmony-pc-dev` to verify this HAP on my HarmonyOS PC. Update in place only.”

Based on CruxBot workflows: wireless installation from a Mac, Linux builds, and verified on-device installation and restart using HiShell, SSH, and HDC. The Windows instructions follow the Huawei SDK documentation and were not independently retested for this skill. No CruxBot installation or personal configuration is required.
