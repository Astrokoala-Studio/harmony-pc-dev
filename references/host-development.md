# Route A: Develop and Debug from macOS, Windows, or Linux

## Locate the toolchain and build

- Use the project's build instructions, `build-profile.json5`, lockfiles, and target SDK/API. Prefer the existing build entry point (Hvigor, DevEco CLI, or a project wrapper). The host OS does not determine the target SDK.
- **macOS:** use the installed DevEco HarmonyOS SDK. A common HDC path is `/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony/toolchains/hdc`. Check project requirements for the JDK, Node, and native cross-compilation toolchain. Do not bundle Mac-native libraries in a Harmony ARM64 HAP.
- **Windows:** locate the DevEco SDK's `toolchains\hdc.exe` with `Get-Command hdc.exe` or the known SDK location. In PowerShell use `& $Hdc ...` and pass paths as individual arguments. Confirm which USB and wireless transports the device and SDK support.
- **Linux:** useful for headless builds and CI. Confirm the Huawei command-line tools support the host architecture and build for the target ABI. The build, signing, and installation hosts may be different; verify SHA-256 when transferring the HAP. Keep signing keys on the authorized signer.
- Skip building for an existing signed artifact. Native code, manifest, and permission changes require a new HAP. A web-only change can ship independently only if the app already has a trusted update path. Desktop browser preview does not validate ArkWeb, native windows, or the native bridge.

## Connect and install

1. Read the current wireless debugging `IP:port` from Developer options on the **target**. If using USB, confirm device support and select the authorized serial from HDC. Authorization is specific to the HDC identity: approval on a Mac does not authorize another host.
2. Supply the confirmed SDK executable, target, and app identifiers. Run `tconn` for wireless only. In PowerShell, a targeted check is `& $Hdc -t $Target shell echo hdc-ready`.

```bash
"$HDC" tconn "$TARGET"
"$HDC" list targets -v
"$HDC" -t "$TARGET" shell echo hdc-ready
"$HDC" -t "$TARGET" shell bm dump -n "$BUNDLE"
```

3. Check the package and signature in [Deployment verification](verify-deployment.md). Once installation is authorized and will not interrupt active work, install to that explicit target.

```bash
"$HDC" -t "$TARGET" install -r "$SIGNED_HAP"
"$HDC" -t "$TARGET" shell bm dump -n "$BUNDLE"
"$HDC" -t "$TARGET" shell aa start -b "$BUNDLE" -a "$ABILITY"
```

Read the bundle, module, and Ability names from the project manifest. Follow the project's packaging instructions for multi-module apps; do not assume a single entry HAP is complete. A connection message does not prove a targeted shell works. If a transfer times out, reconnect and check what was installed before retrying. Do not fall back to uninstalling.

Reference: [Huawei HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/).
