---
name: harmony-pc-dev
description: "开发、构建、签名和验收 HarmonyOS PC 应用；依据实际执行环境选择 Mac/Windows/Linux 外部开发主机，或鸿蒙 PC 内通过本机 SSH 进入开发终端再使用 HDC 无线自连。适用于 HAP 安装、覆盖更新、ArkWeb 真机调试和 HDC 掉线诊断；不用于手机、电视或生产发布。"
---

# HarmonyOS PC 开发与真机调试

先识别实际执行命令的位置和要操作的目标，不根据聊天客户端、目录名或 `uname` 单独判断。HarmonyOS 的开发终端或容器可能也把自己报成 Linux。先询问执行器的设备身份，结合 `command -v hdc`（Windows: `Get-Command hdc.exe`）、工作区和已经授权的连接信息判断。

- 工具运行在另一台 Mac、Windows 或 Linux 主机：只读[外部开发主机](references/host-development.md)。
- 工具运行在目标鸿蒙 PC 上，当前是应用沙盒或需要进入同机的开发终端：只读[鸿蒙 PC 本机 SSH 与 HDC](references/on-device-ssh-hdc.md)。已处于授权开发终端时跳过 SSH。
- 执行器是云端/容器且没有目标的授权通路：先完成源码、构建或包检查，切换到授权主机再做真机。不要把云机的 localhost 当鸿蒙 PC。
- 目标不清时先做无副作用检查；仍不能区分多台设备，就只问缺失的目标信息，不猜端口或安装到默认目标。

安装或排查时再读[公共验收手册](references/verify-deployment.md)。无论路线，分别确认权限、包标识、签名和目标；不默认卸载、清数据、重签换证书或改设备上的网络设置。最后分别报告构建、签名、安装、启动和指定功能验收到哪一步，不用模拟器、服务器在线或一条成功日志替代真机结果。
