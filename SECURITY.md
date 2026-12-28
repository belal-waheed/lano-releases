# Security Policy

## Scope

This repository (`belal-waheed/lano-releases`) hosts **compiled release binaries only** (Windows NSIS/MSI installers, Android APKs, `latest.json`, and `SHA256SUMS.txt`). Private source code is kept outside this public mirror.

## Verifying Downloads

Every published release includes a `SHA256SUMS.txt` manifest. Verify downloaded artifacts before installing:

```powershell
Get-FileHash .\Lano_<version>_x64-setup.exe -Algorithm SHA256
```

Windows desktop auto-updates are additionally verified by Tauri's embedded minisign public key against `latest.json`.

## Threat Model & Telemetry

- **Offline by default:** Lano requires no account and performs zero background telemetry.
- **Zero-knowledge optional sync:** When enabled, encryption keys are derived locally with Argon2id (64 MiB, `t=3`, `p=1`) and HKDF-SHA256. Note bodies use Loro CRDTs, and every sync envelope is authenticated and encrypted locally with XChaCha20-Poly1305 before reaching the relay.
- **Relay blindness:** The sync passphrase never leaves your device; only derived keys are stored inside the OS keyring.

## Reporting a Vulnerability

If you discover a security issue in Lano binaries, update signatures, or sync infrastructure, please open a private security advisory through GitHub Security Advisories on this repository instead of posting exploit details publicly.
