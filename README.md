# BlinkDesk — Official Update Channel & Release Packages

This repository hosts **official compiled release packages, signed update manifests, verification keys, and checksums** for **BlinkDesk**.

> **Notice:** Source code is proprietary and is **not** hosted in this repository. All core managed assemblies are protected with ConfuserEx (anti-tamper IL encryption, dynamic constant encryption, control-flow obfuscation, reference proxy, and symbol renaming).

## Release Artifacts (`v1.0.1`, Build `10002`)

- `packages/BlinkDesk-1.0.1-win-x64.zip` — Windows 11 x64 Client Suite (`BlinkDesk.exe` 통합 GUI, `BlinkDesk.Host.exe`, `BlinkDesk.Viewer.exe`, `BlinkDesk.Updater.exe`, `BlinkDesk.Service.exe`, `BlinkDesk.Core.dll`)
- `packages/BlinkDesk-Broker-1.0.1-win-x64.zip` — Windows Server Broker & Ops Deployment Package (`BlinkDesk.Broker.exe`, `BlinkDesk.Ops.exe`, DB SQL migrations, TURN template)
- `channels/stable/win-x64/latest.json` — ECDSA-P256 signed update metadata (TUF-style anti-rollback manifest)
- `channels/preview/win-x64/latest.json` — Preview channel signed update metadata
- `keys/release-root.pub` — Public verification key for manifest signatures
- `SHA256SUMS.txt` — SHA-256 package checksums

## Verification

```powershell
Get-FileHash .\packages\BlinkDesk-1.0.1-win-x64.zip -Algorithm SHA256
```