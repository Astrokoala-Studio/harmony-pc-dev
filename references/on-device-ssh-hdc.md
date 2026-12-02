# Route B: Debug a HarmonyOS PC from the Same PC

## Separate the three endpoints

1. **SSH entry point:** the app or agent connects to HiShell or another authorized development terminal on the same PC. Use the configured loopback port, user, SSH key, and verified host fingerprint. Do not expose the listener to the LAN. A tool may fall back to the application sandbox: check its receipt and use `pwd`, `id`, and `command -v hdc` to verify where it ran. A sandbox `Permission denied` alone does not prove a binary is incompatible.
2. **HDC server:** the HDC client inside that terminal uses `-s 127.0.0.1:<hdc-server-port>` to select a local server. Reuse a configured server or choose an unused loopback port for an isolated one. Keep `-s` consistent across commands.
3. **Wireless debugging target:** the HDC server connects to the **same physical PC**. CruxBot used `127.0.0.1:<current-wireless-debug-port>` with wireless debugging enabled. Read the current port from Developer options; it is not the SSH or HDC server port. Use loopback only if the device permits it and the target identity is verified. If it fails, check normal authorization and the device's displayed endpoint, or use Route A. Do not bypass security controls.

## Establish and verify the connection

- Skip SSH if already inside an authorized terminal that can run HDC. Otherwise use a loopback-only SSH listener. For first-time setup, verify the host fingerprint from a trusted local source and add only the client **public** key to the configured `AuthorizedKeysFile`. Do not copy private keys or disable host-key checks.
- From the app or agent's on-device execution context: `ssh -o BatchMode=yes -o StrictHostKeyChecking=yes -p "$SSH_PORT" "$SSH_USER@127.0.0.1"`. Running that command on an external Mac points to the Mac instead. If the SSH session lacks HDC in its non-interactive `PATH`, use the verified SDK executable in that terminal. If there is no authorized SSH entry, use normal setup or switch to Route A; do not scan for ports.
- In the terminal, set the current port for each role before running these read-only device checks. The tested SDK supported `start`; consult `hdc -h` if the installed version differs. A new local HDC identity can still require approval on the device.

```sh
HDC="$(command -v hdc)"             # Or use the verified SDK executable.
HDC_SERVER="127.0.0.1:${HDC_SERVER_PORT:?set HDC service port}"
SELF_TARGET="127.0.0.1:${WIFI_DEBUG_PORT:?set current device debug port}"
"$HDC" -s "$HDC_SERVER" start
"$HDC" -s "$HDC_SERVER" tconn "$SELF_TARGET"
"$HDC" -s "$HDC_SERVER" list targets -v
"$HDC" -s "$HDC_SERVER" -t "$SELF_TARGET" shell echo hdc-ready
"$HDC" -s "$HDC_SERVER" -t "$SELF_TARGET" shell bm dump -n "$BUNDLE"
```

For screenshots, logs, launch, or an in-place install, keep both `-s "$HDC_SERVER"` and `-t "$SELF_TARGET"` and follow [Deployment verification](verify-deployment.md). The input HAP must be readable in the **SSH development terminal**. App sandbox paths, HiShell paths, and device shell paths are not interchangeable. A document-provider HOME may let you create a directory but not write a file in it. Test a real write in an authorized terminal-private staging directory, and verify the transferred HAP's SHA-256.

## When the app replaces itself

Ordinary inspection or updating a different app does not need a background handoff. If the app being replaced owns the agent or its SSH request, stage and verify the signed HAP **before** stopping the app. Use the project's existing updater, or a development-terminal job that survives the app and SSH channel and keeps its own log. Read the install receipt and installed version, relaunch, and then verify the new process and preserved data/pairing. A manual restart does not prove unattended updates work. Clean up only the files and forwards created for the task.

The CruxBot path was verified with HiShell, a dedicated loopback HDC server, wireless self-connection, and a signed in-place update. Recheck the read-only connection on other models or OS versions rather than assuming the same setup. See [Huawei HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/).
