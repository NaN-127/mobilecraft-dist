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

# 5. Run Android UI actions from the CLI
mobilecraft android tap --serial <SERIAL> --x 540 --y 1200 --plain
mobilecraft android type --serial <SERIAL> --text "hello" --plain
mobilecraft android swipe --serial <SERIAL> --x1 540 --y1 1600 --x2 540 --y2 600 --plain
mobilecraft android back --serial <SERIAL> --plain
mobilecraft android launch --serial <SERIAL> --app com.example.app --plain
mobilecraft android screenshot --serial <SERIAL> --output screen.png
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

## MCP Tools Overview

| Category | Tools |
| --- | --- |
| **Discovery & Diagnostics** | `device_list`, `doctor`, `capabilities` |
| **UI Inspection & Sessions** | `ui_inspect`, `ui_find`, `ui_changes`, `ui_wait`, `ui_screenshot`, `ui_session_open`, `ui_session_status`, `ui_session_close` |
| **UI Actions** *(requires `--enable-ui-actions`)* | `ui_act`, `ui_scroll_to`, `ui_execute`, `app_navigate` |
| **Network Observability** | `network_start`, `network_query`, `network_details`, `network_wait`, `network_assert`, `network_stop` |
| **App Intelligence & Frameworks** | `app_context`, `app_memory`, `framework_capabilities`, `framework_inspect`, `framework_test`, `framework_dev` |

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
