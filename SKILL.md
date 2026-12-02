---
name: harmony-pc-dev
description: "Build, sign, install, and debug HarmonyOS PC apps. Select either an external macOS/Windows/Linux host or on-device SSH plus wireless HDC self-debugging. Covers HAP upgrades, ArkWeb checks, and HDC recovery; not for phones, TVs, or production releases. Search keywords: 鸿蒙PC、鸿蒙电脑开发、鸿蒙开发、真机调试、HAP签名、覆盖安装、无线调试、HDC自连、SSH本机调试。"
---

# HarmonyOS PC Development and Debugging

Identify the machine that **executes commands** and the physical target before acting. Do not infer either from the chat client, directory name, or `uname` alone: a HarmonyOS development terminal or container can report Linux. Check the execution environment's device identity, workspace, tool availability (`command -v hdc` or `Get-Command hdc.exe`), and existing authorized connections.

- **External Mac, Windows, or Linux host:** read only [External development host](references/host-development.md).
- **Executing on the target HarmonyOS PC:** read only [On-device SSH and HDC](references/on-device-ssh-hdc.md). Skip SSH if already in an authorized development terminal that can run HDC.
- **Cloud or container without an authorized device connection:** prepare source, build, or package checks there; switch to an authorized host for hardware validation. Its localhost is not the HarmonyOS PC.
- **Ambiguous target:** start with read-only checks. If devices still cannot be distinguished, ask only for the missing target information instead of guessing a port or installing to the default target.

When installing or troubleshooting, also read [Deployment verification](references/verify-deployment.md). Verify authorization, package identity, signature, and device independently. Do not assume permission to uninstall, clear app data, rotate signing material, or change network settings. Report build, signing, install, launch, and feature validation separately; a simulator result, online backend, or success log does not prove the requested behavior on hardware.
