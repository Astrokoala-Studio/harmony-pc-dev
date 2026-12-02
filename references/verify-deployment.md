# 两条路线共用：验包、部署和真机验收

在本文件中，`<targeted-hdc>` 是说明性占位：路线 A 等于 `"$HDC" -t "$TARGET"`，路线 B 等于 `"$HDC" -s "$HDC_SERVER" -t "$SELF_TARGET"`。不要把占位符当 shell 命令执行。可以在当前 shell 用函数封装，避免漏选设备；PowerShell 用参数数组并保持每个参数独立。所有功能/文件/日志命令使用同一明确目标。

1. **检查包**：确认源码修订、bundle、模块、Ability、versionName/versionCode、API/ABI、SHA-256、签名叶证书和目标设备适用的调试 Profile。覆盖升级优先沿用已安装签名身份，先读 `bm dump -n`，再用 SDK 签名验证工具读取新包的叶证书。不要拿根证书指纹与应用指纹比。自动化签名可能刷新证书或 Profile；已有用户数据/配对时不要默认轮换，拿不到匹配材料就停在签名阶段。不要把私钥、证书容器、凭据上传到仓库或复制到目标设备。
2. **安装**：`<targeted-hdc> install -r "$SIGNED_HAP"`，检查实际成功行（常见 `install bundle successfully`）和失败标记（如 `[Fail]`），不要只信进程退出码。需区分传输和安装失败时，可将签名包发到此次独占的 `/data/local/tmp/` 路径，验目标侧哈希，再用 `shell bm install -p … -r`。结束后只清理本次路径。重连/超时后先回读包信息，再决定是否重试，已有数据时不以卸载替代覆盖。
3. **启动**：`<targeted-hdc> shell aa start -b "$BUNDLE" -a "$ABILITY"`。检查启动回执、前台或进程、关键日志。相同版本号重装时，`bm dump` 只能证明包存在，另外查构建标识或本次变更。涉及冷启动时先保护未发送草稿和活跃任务，按需再退出并重启目标 app。
4. **验功能**：走用户实际入口，验证指定行为。UI 用截图或 `uitest dumpLayout` 对照；`uitest screenCap -p /data/local/tmp/<本次文件>.png` 后用 `file recv` 拉回，仅保留相关画面。日志按 app 或本次时间范围筛选。ArkWeb 只对明确启用调试的自有开发构建使用临时本机转发，先验证当前 PID 和目标 socket，应用重启后重新发现，完成后拆除自己创建的转发。不要曝光聊天、通知、凭据或别的 app。
5. **查掉线**：先核对服务和当前设备地址。若当前 SDK 支持 `tconn "$TARGET" -remove`，可仅移除这一条陈旧连接后再连接；路线 B 也要带 `-s`。重新检查 `list targets -v` 与短 `shell` 回执。如果还是 `Unauthorized` 或缺少当前端口，明确告知用户要解锁、打开无线调试或接受授权，不循环探测或重启共享服务。只读阶段能做多少做多少。
6. **写回执**：记录执行在哪、选定目标、版本/摘要、安装与启动的独立回执及实测功能。分别标注外部构建、模拟、日志旁证、设备实测；应用在线不代表特定功能通过。

参考：[华为 HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/) · [华为 UITest](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/uitest-guidelines/)。
