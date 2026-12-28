# Lano Releases

![Lano — Local-First Notes, Tasks & Voice](https://lano-cloud.pages.dev/og-image.png)

Lano is a local-first personal productivity workbench built with Rust, Tauri v2, and SQLite for Windows and Android, combining Markdown notes, Focus 3 daily execution, desktop widgets, bilingual Arabic/English voice memos, and optional zero-knowledge end-to-end encrypted sync.

This public repository is a **zero-source binary mirror**. It hosts signed Windows installers, release-signed Android APKs, updater manifests, and SHA-256 checksums published automatically on every release tag.

- Website: https://lano-cloud.pages.dev
- Downloads & Checksum Guide: https://lano-cloud.pages.dev/download
- Bilingual Changelog (EN / AR): https://lano-cloud.pages.dev/changelog
- Latest Release API: https://lano-sync-relay.obel.workers.dev/v1/releases/latest
- Machine-readable summary: [llms.txt](./llms.txt) | Security policy: [SECURITY.md](./SECURITY.md)

---

## Latest Downloads

| Platform | Artifact | Direct Download | Notes |
| :--- | :--- | :--- | :--- |
| Windows 10/11 (x64) | NSIS Setup (`.exe`) | [Releases Page](https://github.com/belal-waheed/lano-releases/releases/latest) | Recommended per-user installer |
| Windows 10/11 (x64) | MSI Installer (`.msi`) | [Releases Page](https://github.com/belal-waheed/lano-releases/releases/latest) | Enterprise / per-machine alternative |
| Android (arm64 / aarch64) | Signed APK (`.apk`) | [Releases Page](https://github.com/belal-waheed/lano-releases/releases/latest) | Native Kotlin AppWidgets & Share Sheet |
| Verification | Checksums | [SHA256SUMS.txt](https://github.com/belal-waheed/lano-releases/releases/latest/download/SHA256SUMS.txt) | SHA-256 digest manifest |
| Auto-Updater | Tauri Manifest | [latest.json](https://github.com/belal-waheed/lano-releases/releases/latest/download/latest.json) | Signed updater metadata |

---

## Verify SHA-256 Checksum (Windows PowerShell)

```powershell
Get-FileHash .\Lano_<version>_x64-setup.exe -Algorithm SHA256
```

Compare the output hash against the corresponding line in `SHA256SUMS.txt` from the same release tag.

---

## Architecture & Release Topology

```mermaid
flowchart LR
    Tag["Release Tag (vX.Y.Z)"] --> Mirror["lano-releases (Binaries + SHA256SUMS + latest.json)"]
    Mirror --> Web["lano-cloud.pages.dev (Website + /download + /changelog)"]
    Mirror --> Relay["lano-sync-relay (GET /v1/releases/latest)"]
    Mirror --> Desktop["Lano Windows Desktop (Tauri Updater)"]
    Desktop <-->|"Optional XChaCha20-Poly1305 E2EE"| Relay
    Android["Lano Android Companion"] <-->|"Optional XChaCha20-Poly1305 E2EE"| Relay
```

---

## Core Capabilities

| Area | Details |
| :--- | :--- |
| Storage & Search | Local SQLite WAL + FTS5 full-text search, bidirectional Obsidian Vault Mirror (YAML frontmatter + SHA-256 conflict preservation), portable `.zip` archives (`VACUUM INTO` + `PRAGMA integrity_check`), and rolling backups. |
| Daily Execution | Today Cockpit, Focus 3 priority slots, Morning Rollover, Rollover Radar, Weekly Planner with collapsible Inbox drag rail, Weekly Review Run, Pulse mood/energy check-ins, Daily Stream, and unified SQLite notifications. |
| Writing & Knowledge | Live Preview and Reading Mode Markdown editor, KaTeX math, Mermaid diagrams, visual GFM tables, Smart Paste (`Ctrl+Shift+V` raw paste bypass), native Arabic RTL / English LTR bidirectional editing, CSP-safe Templater & Dataview, Smart Views (List, Data Table, Kanban, Gallery), and automatic `Projects/<Project>` note folders. |
| Voice & Quick Capture | Voice Memo Studio (16 kHz mono 16-bit PCM WAV, 48 waveform peaks, non-destructive trim/append, bookmarks, optional BYO Groq/OpenAI Whisper transcription with AR/EN hints) and Capture Spotlight (`Ctrl+Alt+Space`, sub-50ms warm wake, clipboard-safe selection grab preserving text and images). |
| Desktop Widgets v2 | Pomodoro, Tasks, and Sticky Note floating Tauri tool windows with `WorkerW` `Win+D` survival, work-area Edge-Dock (respects right/left/top/bottom taskbars), inline Settings/Link Pickers, and GlazeWM ignore rules. |
| Android Companion | Touch-first Today Cockpit, Overdue Rollover, Weekly Review Insights, Cloud Whisper voice memos, 3 native Kotlin AppWidgets (Today with uncapped open count, Quick Capture, Routines), Share Sheet target, and 4 notification channels with exact `Schedule::At` reminders. |
| Personalization | 4 unified themes across Desktop, Widgets, and Mobile (`Minimal Nord Dark`, `Nordic Daylight`, `Quiet Graphite`, `Warm Paper`), CSS Snippets (`@layer user-snippets`), Multi-Chord Hotkeys, Workspace Presets, and full `Ctrl+F` Settings search. |
| Zero-Knowledge Sync | Opt-in E2EE relay (`Argon2id` 64 MiB `t=3 p=1` -> `HKDF-SHA256`, `XChaCha20-Poly1305` authenticated envelopes, `Loro CRDT` conflict-free note bodies, Sync Quarantine, Install Identity clone guard, 50 MB free encrypted blob quota). |

---

## System Requirements & Privacy

- **Windows:** Windows 10 or Windows 11 (x64). WebView2 runtime included on modern Windows systems.
- **Android:** Android arm64 (`aarch64`).
- **Account:** Not required. Lano works fully offline with zero background telemetry.
- **Source isolation:** Only compiled installers, APKs, checksums, and release metadata are published in this repository.

---

<div dir="rtl" lang="ar">

## نبذة بالعربية — لانو (Lano)

**لانو** بيئة عمل شخصية محلية أولاً مبنية بـ Rust و Tauri v2 و SQLite لأنظمة ويندوز وأندرويد. تجمع بين محرر ماركداون يدعم العربية والإنجليزية تلقائياً، والتنفيذ اليومي عبر Focus 3، وودجات سطح المكتب الثابتة مع `Win+D`، والمذكرات الصوتية، ومزامنة سحابية مشفرة صفرية المعرفة اختيارية.

هذا المستودع العام مخصص فقط للإصدارات التنفيذية الموقعة (Windows `.exe`/`.msi` و Android `.apk`) وملفات التحقق `SHA256SUMS.txt` بدون كود مصدري.

- الموقع الرسمي: https://lano-cloud.pages.dev
- التحميل والتحقق من البصمة: https://lano-cloud.pages.dev/download
- سجل التغييرات بالعربية والإنجليزية: https://lano-cloud.pages.dev/changelog

</div>
