# MobileCraft

A fast, local-first **MCP (Model Context Protocol) server** and **CLI** for Android and iOS device discovery, environment diagnostics, semantic UI automation, and network observability.

> This repository hosts **official prebuilt release binaries and SHA256 checksums** for MobileCraft.

---

## Highlights

- **Single portable binary** — no runtime dependencies, Python/Node environments, or repo checkout required.
- **CLI + MCP in one tool** — run commands directly in your terminal or connect AI clients over stdio (`mobilecraft serve`).
- **Jetpack Compose & Android 16 ready** — preserves `clickable`, `checkable`, `checked`, `focusable`, `selected`, `effective_enabled`, and `inferred_label` for empty `EditText` fields, with `--plain` compact trees and `--pretty` JSON.
- **Explicit action outcomes** — separates input dispatch from verification (`dispatched`, `verified`, `verification_timeout`, `screen_changed`, `failed`) with per-step latency metrics.
- **Network observability** — capture, query, wait for, and assert HTTP transactions alongside UI actions.
- **Monitoring Mode (v0.2.0)** — passive read-only sessions (`light` / `standard` / `deep`) capturing network, crashes/ANRs, screens, delta `gfxinfo` frame jank, PID-aware PSS memory, background state, device health, and privacy-safe notifications — with non-causal incident correlation, baseline regression diffing, and journey assertions.
- **Android Security & Lifecycle (v0.2.0)** — passive `dumpsys package` security warnings, opt-in `log_secret_exposure` scanning (pattern names only), screenshot crop/diff, and guarded app lifecycle controls (`clear --confirm`).

---

## Prerequisites

- **Android** (macOS, Linux, Windows): Android Platform Tools (`adb` on `PATH`, or `ANDROID_HOME` / `ANDROID_SDK_ROOT` / `MOBILECRAFT_ADB` set) and a connected device with USB debugging enabled or a running emulator.
- **iOS** (macOS only): Xcode with `xcrun simctl` (and optional `devicectl`).

---

## Installation

### Homebrew (macOS & Linux — Recommended)

```bash
brew tap NaN-127/tap
brew trust nan-127/tap
brew install mobilecraft
mobilecraft --version
```

Upgrade / uninstall:

```bash
brew update && brew upgrade mobilecraft
# Uninstall:
brew uninstall mobilecraft && brew untap NaN-127/tap
```

### Direct Binary Download (Windows, macOS, Linux)

Download the latest archive from **[Releases](https://github.com/NaN-127/mobilecraft-dist/releases/latest)**:

| OS | Architecture | Archive |
| --- | --- | --- |
| macOS (Apple Silicon) | `arm64` | `mobilecraft_<version>_darwin_arm64.tar.gz` |
| macOS (Intel) | `amd64` | `mobilecraft_<version>_darwin_amd64.tar.gz` |
| Linux | `amd64` | `mobilecraft_<version>_linux_amd64.tar.gz` |
| Linux | `arm64` | `mobilecraft_<version>_linux_arm64.tar.gz` |
| Windows | `amd64` | `mobilecraft_<version>_windows_amd64.zip` |

#### macOS / Linux

```bash
shasum -a 256 -c checksums.txt --ignore-missing   # macOS (or sha256sum on Linux)
tar -xzf mobilecraft_<version>_<os>_<arch>.tar.gz
chmod +x mobilecraft
sudo mv mobilecraft /usr/local/bin/mobilecraft
mobilecraft --version
```

#### Windows (PowerShell)

```powershell
Get-FileHash .\mobilecraft_<version>_windows_amd64.zip -Algorithm SHA256
Expand-Archive .\mobilecraft_<version>_windows_amd64.zip -DestinationPath "$env:LOCALAPPDATA\mobilecraft"
# Add "$env:LOCALAPPDATA\mobilecraft" to your User PATH, then open a new terminal:
mobilecraft --version
```

---

## Quick Start (CLI)

```bash
# 1. Check host, Android, and iOS tooling
mobilecraft doctor

# 2. List connected devices and simulators
mobilecraft devices --plain

# 3. Check available capabilities on this machine
mobilecraft capabilities --plain

# 4. Inspect an Android screen (compact plain tree or JSON)
mobilecraft android hierarchy --serial <SERIAL> --plain
mobilecraft android hierarchy --serial <SERIAL> --pretty

# 5. Run Android inspection, security, screenshots & UI actions
mobilecraft android foreground --serial <SERIAL> --plain
mobilecraft android app-info --serial <SERIAL> --package com.example.app --plain
mobilecraft android security --serial <SERIAL> --package com.example.app --plain
mobilecraft android startup --serial <SERIAL> --component com.example.app/.MainActivity --plain
mobilecraft android app <launch|stop|restart|deeplink|grant|revoke|clear> --serial <SERIAL> --package com.example.app [--confirm]
mobilecraft android screenshot --serial <SERIAL> --output screen.png
mobilecraft android screenshot-crop --input screen.png --output crop.png --bounds 0,0,540,600
mobilecraft android screenshot-diff --before a.png --after b.png --tolerance 8 --json
mobilecraft android tap --serial <SERIAL> --x 540 --y 1200 --plain
mobilecraft android type --serial <SERIAL> --text "hello" --plain
mobilecraft android swipe --serial <SERIAL> --x1 540 --y1 1600 --x2 540 --y2 600 --plain
mobilecraft android back --serial <SERIAL> --plain

# 6. Monitor an app flow, diff builds & assert journeys (v0.2.0)
mobilecraft monitor record --serial <SERIAL> --package com.example.app --goal "Checkout" --profile deep --format both
mobilecraft monitor diff --baseline base/bundle.json --candidate cand/bundle.json --max-jank-delta 5 --max-latency-ratio 2.0
mobilecraft monitor journey --bundle bundle.json --assert-no-crash --assert-no-anr --max-api-failures 0 --json
```

---

## MCP Client Setup

MobileCraft runs as a **stdio MCP server**:

- **Read-only mode (default)**: `mobilecraft serve`
- **With UI automation enabled**: `mobilecraft serve --enable-ui-actions`

> Restart your AI client after updating its MCP configuration. If a GUI client cannot find `mobilecraft`, replace `"mobilecraft"` with the full path from `which mobilecraft` (macOS/Linux) or `where.exe mobilecraft` (Windows).

### Claude Desktop

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "mobilecraft": {
      "command": "mobilecraft",
      "args": ["serve", "--enable-ui-actions"]
    }
  }
}
```

### Cursor

- **Global**: `~/.cursor/mcp.json` · **Project**: `.cursor/mcp.json`

```json
{
  "mcpServers": {
    "mobilecraft": {
      "command": "mobilecraft",
      "args": ["serve", "--enable-ui-actions"]
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "mobilecraft": {
      "type": "stdio",
      "command": "mobilecraft",
      "args": ["serve", "--enable-ui-actions"]
    }
  }
}
```

### Antigravity (`~/.gemini/antigravity/mcp_config.json`)

```json
{
  "mcpServers": {
    "mobilecraft": {
      "command": "mobilecraft",
      "args": ["serve", "--enable-ui-actions"]
    }
  }
}
```

---

## MCP Tools & Prompts Overview (v0.2.0 — 38 tools, 4 prompts)

| Category | Tools |
| --- | --- |
| **Discovery & Diagnostics** | `device_list`, `doctor`, `capabilities` |
| **Monitoring Mode** | `monitor_start` (`profile`, `enable_secret_scan`, `flutter_vm_endpoint`), `monitor_mark`, `monitor_status`, `monitor_snapshot`, `monitor_stop` (`summary_only`), `monitor_diff`, `monitor_journey`, `monitor_compile_journey` |
| **Android Inspection & Security** | `android_ui_hierarchy`, `android_screenshot`, `android_foreground_app`, `android_app_info`, `android_security_scan`, `android_crashes`, `android_app_lifecycle` *(requires `--enable-ui-actions`; `clear` requires `confirm: true`)* |
| **iOS Diagnostics** | `ios_crashes` *(macOS simulator `.ips` reports)* |
| **UI Inspection & Sessions** | `ui_inspect`, `ui_find`, `ui_changes`, `ui_wait`, `ui_screenshot`, `ui_session_open`, `ui_session_status`, `ui_session_close` |
| **UI Actions** *(requires `--enable-ui-actions`)* | `ui_act`, `ui_scroll_to`, `ui_execute`, `app_navigate` |
| **Network Observability** | `network_start`, `network_query`, `network_details`, `network_wait`, `network_assert`, `network_stop` |
| **App Intelligence & Frameworks** | `app_context`, `app_memory`, `framework_capabilities`, `framework_inspect`, `framework_test`, `framework_dev` |

**Workflow prompts:** `monitoring`, `investigate_crash`, `investigate_api`, `regression_check`.

> **Honest scope:** Live iOS `os_log` streaming and RN/Expo/WebView CDP WebSocket transports are not yet wired (parsers only). Flutter VM Service attachment applies to loopback debug builds only. Notification monitoring records aggregate counts and channel metadata only (never titles, bodies, or ticker text).

---

## Troubleshooting

- **`spawn mobilecraft ENOENT`**: GUI apps often don't inherit your shell `PATH`. Use the absolute path from `which mobilecraft` (e.g. `/opt/homebrew/bin/mobilecraft`).
- **Untrusted tap error in Homebrew**: Run `brew trust nan-127/tap` before `brew install mobilecraft`.
- **`adb` not found / device offline**: Run `mobilecraft doctor --platform android` and confirm `adb devices -l` lists your device as `device` (not `unauthorized`).
- **`session_busy`**: Only one automation client can hold Android UiAutomation at a time. Call `ui_session_close` in the owning client or wait for the 2-minute idle timeout.
- **UI action tools missing in MCP**: Add `"--enable-ui-actions"` to `args` in your MCP config and restart the client.

---

## License

Apache License 2.0 (bundled as `LICENSE` and `NOTICE` in every release archive).
