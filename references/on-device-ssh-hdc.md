# 路线 B：在鸿蒙 PC 上 SSH 到本机，再用 HDC 操作自己

## 区分三层

1. **SSH 入口**：应用/agent → 同一台 PC 上的 HiShell 或其他已授权的开发终端。SSH 用本机 loopback 和该终端实际配置的端口、公钥及主机指纹；不将监听器公开到局域网。应用沙盒里的命令有时会回退到本地执行，用 `pwd`、`id`、`command -v hdc` 和工具回执确认真的在开发终端。返回 `Permission denied` 不等于编译架构错误，先分清执行域。
2. **HDC 服务**：开发终端中的 HDC 客户端与服务通信。用 `-s 127.0.0.1:<HDC服务端口>` 固定所用服务。优先用已有配置；需隔离时选空闲的 loopback 端口，并贯穿所有命令。
3. **无线调试目标**：HDC 服务 → 同一物理 PC 的调试端。CruxBot 实测是在设备上开启无线调试，再由本机服务 `tconn` 到 `127.0.0.1:<当前无线调试端口>`。端口从开发者选项读取，不是 SSH 或 HDC 服务端口。只有设备确实允许 loopback 且目标身份一致时才用该地址；不通时先检查开发者开关、授权和实际监听地址，必要时用设置显示的设备地址或转路线 A。不得提权、绕过授权或修改安全配置来凑通。

## 开通与只读验证

- 如果 agent 已在可执行 HDC 的开发终端内，跳过 SSH。否则，先确认同机 SSH 服务已按本机开发工具方式启动，只面向 loopback。用已验证的主机公钥指纹；首配时从可信本机界面核对，公钥加到服务实际配置的 `AuthorizedKeysFile`，不要复制私钥或关闭主机校验。以下任选正确的起点，不要在外部机器把 SSH hostname 改成外部机器自己的 loopback。
- 在应用/agent 的本机执行侧：`ssh -o BatchMode=yes -o StrictHostKeyChecking=yes -p "$SSH_PORT" "$SSH_USER@127.0.0.1"`。能登录但找不到 HDC 时，在终端内检查非交互 `PATH`，必要时设置已安装 SDK 的绝对路径。没有已授权入口时，经设置正常开通或转路线 A，不盲扫端口。
- 在开发终端里用下面的命令。 `HDC_SERVER_PORT` 和 `WIFI_DEBUG_PORT` 是本轮已核对、**不同角色**的端口。历史测试使用的 SDK 支持 `start`；若当前 SDK 不同，先看 `hdc -h`。新的本机 HDC 身份也可能弹授权，需要用户在设备上正常允许。

```sh
HDC="$(command -v hdc)"             # 或替换成此终端验证过的 SDK 路径
HDC_SERVER="127.0.0.1:${HDC_SERVER_PORT:?set HDC service port}"
SELF_TARGET="127.0.0.1:${WIFI_DEBUG_PORT:?set current device debug port}"
"$HDC" -s "$HDC_SERVER" start
"$HDC" -s "$HDC_SERVER" tconn "$SELF_TARGET"
"$HDC" -s "$HDC_SERVER" list targets -v
"$HDC" -s "$HDC_SERVER" -t "$SELF_TARGET" shell echo hdc-ready
"$HDC" -s "$HDC_SERVER" -t "$SELF_TARGET" shell bm dump -n "$BUNDLE"
```

如果要看界面/日志、启动指定 Ability 或覆盖安装，始终保留 `-s "$HDC_SERVER" -t "$SELF_TARGET"`，再按[公共验收手册](verify-deployment.md)执行。HAP 输入路径必须对 **SSH 后的开发终端**可读；应用沙盒、HiShell 与 HDC 目标 shell 的路径不一定相同。共享 HOME/文档提供器可能允许建目录却不能写文件，用批准的开发终端私有暂存目录实际做一次文件写入检查；传包后对比 SHA-256。

## 应用要更新自己时

普通诊断或另一个应用的安装不需要后台接力。只有被更新的 app 同时持有 agent 或 SSH 请求，停止 app 会中断当前会话，才应先把已验签、校验哈希的 HAP 放进开发终端可读的临时位置。使用该项目已有的安装器，或让独立于 app 的开发终端任务持有安装过程和日志；不能只在 app 的命令里先停自己再赌后续命令执行。等待新的本地安装回执，回读安装版本，再拉起并验证新进程及原数据/配对。手工重启只能证明重启结果，不足以证明无人值守更新。只清理本次生成的临时包、日志或转发，不动用户已有配置。

实测边界：CruxBot 使用过本机 HiShell SSH、独立 loopback HDC 服务、无线调试自连、签名 HAP 暂存和覆盖更新。能否在其他型号/系统版本复用，要重新做当前设备的只读连接检查。参考：[华为 HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)。
