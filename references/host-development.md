# 路线 A：Mac / Windows / Linux 开发并调试鸿蒙 PC

## 找工具和构建

- 以目标 SDK/API、项目的 `build-profile.json5`、锁文件和构建说明为准。用项目已经验证的 hvigor/DevEco CLI 或脚本；不要凭 host OS 猜 SDK 和构建入口。
- macOS：用 DevEco Studio 已安装的 HarmonyOS SDK；常见 HDC 路径是 `/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony/toolchains/hdc`。先查项目所需 JDK、Node 和原生交叉编译链。别把 Mac 原生库放进 Harmony ARM64 的 HAP。
- Windows：使用 DevEco SDK 的 `toolchains\hdc.exe`，先用 `Get-Command hdc.exe` 或在已知 SDK 目录定位，PowerShell 使用 `& $Hdc ...`，路径含空格时仍以独立参数传入。支持的 USB/无线方式由设备和 SDK 决定。
- Linux：常用于无头/CI 构建。先确认 Huawei Command Line Tools/SDK 支持当前 host/arch，构建脚本匹配目标 ABI；不强行用 DevEco GUI。构建机不必是签名/安装机，传已选定的 HAP 并核对 SHA-256。将签名私钥保留在批准的签名机，不随包转移。
- 已有签名包则跳过构建。修改 native/manifest/权限后需要重建 HAP；Web 资源能否独立热更取决于项目是否已有可信发布通道，桌面浏览器预览不等于 ArkWeb、窗口或原生桥验收。

## 连接与安装

1. 看目标鸿蒙 PC 的开发者选项中实际显示的无线调试 `IP:端口`；设备明确支持 USB 时，也可用授权后列出的 USB 序列号。授权与发起 HDC 的主机/身份有关；Mac 已授权不代表 Windows、Linux 也授权。
2. 下例变量由本轮已确认的 SDK、设备和正在测试的包提供。无线执行 `tconn`；USB 不执行。PowerShell 可等价写成 `& $Hdc -t $Target shell echo hdc-ready`。

```bash
"$HDC" tconn "$TARGET"
"$HDC" list targets -v
"$HDC" -t "$TARGET" shell echo hdc-ready
"$HDC" -t "$TARGET" shell bm dump -n "$BUNDLE"
```

3. 按[公共验收手册](verify-deployment.md)确认签名和包版本。已获安装授权，且不影响活跃任务时，用明确目标执行：

```bash
"$HDC" -t "$TARGET" install -r "$SIGNED_HAP"
"$HDC" -t "$TARGET" shell bm dump -n "$BUNDLE"
"$HDC" -t "$TARGET" shell aa start -b "$BUNDLE" -a "$ABILITY"
```

模块名、Ability 和 bundle 从项目清单确认；多模块或分包按项目部署说明，不把单个 entry 包当完整应用。连接提示与真正可运行的 `shell` 是两个检查。掉线先刷新当前 endpoint，若传输超时先查包是否已经到机；不要直接卸载重来。

参考：[华为 HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)。
