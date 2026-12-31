# MobileCraft

**Give your AI coding agent hands and eyes on real Android & iOS devices.**

MobileCraft is a blazing-fast, local-first **MCP server** and **CLI** for mobile app automation, video session replays, automated QR/barcode testing, crash diagnostics, and live network debugging — packaged as a single portable binary with zero runtime dependencies.

> Works with **Claude Code**, **Cursor**, **Kiro IDE**, **Windsurf**, **VS Code**, **Antigravity**, and **Claude Desktop** — whether you're vibecoding a Flutter prototype or shipping production native Android/iOS apps.

---

## Why MobileCraft?

- **Fast & Token-Efficient** — Native on-device semantic UI inspection (~130 ms), universal action-aware refresh, automatic `screen_context` on screen transitions, and batched `ui_execute` / `app_feature` flows so your AI agent spends fewer tokens and finishes in seconds.
- **Muscle-Memory Replay (`app_feature` & `mobilecraft ui`)** — Automatically learns screen action catalogs, 2-layer action points (semantic selector + screen-gated normalized `(rx, ry)` fallback), and named multi-step flows inside a bounded fire-and-forget temp cache (24h TTL, 4 MiB cap, zero PII/auto secret redaction) with `if_visible:` branching, `--var` parameterization, `--auto-nav`, and divergence handoff.
- **Zero-Setup Single Binary** — One native Go binary. No Python virtualenvs, no Node/Appium server stacks, no cloud accounts required.
- **Session Recorder & Video Replay** — Opt-in `MOBILECRAFT_RECORD=full` captures `video.mp4`, every action, UI snapshots, automatic secret masking, and a shareable single-file `replay.html`.
- **Automated QR & Barcode Testing** — Decode/generate QR & Code128 codes, inject scans onto devices (`broadcast`, `gallery`, `deeplink`), and run multi-scenario suites without pointing a physical camera.
- **Real Observability Built In** — Passive monitoring mode, unified redacted Android/iOS logs (`android_logs`, `ios_logs`), API latency percentiles, crash/ANR capture, and PID-isolated network inspection alongside UI actions.
- **Flutter, Compose & Native Ready** — Preserves Jetpack Compose semantics, actionable-candidate disambiguation, Flutter `EditText` hints/input, and explicit action outcomes (`dispatched`, `verified`, `screen_changed`, `failed`).

---

## Install in 10 Seconds

### Homebrew (macOS & Linux — Recommended)

```bash
brew tap NaN-127/tap
brew trust nan-127/tap
brew install mobilecraft
mobilecraft --version
```

Upgrade anytime:

```bash
brew update && brew upgrade mobilecraft
```

### Direct Binary Download (macOS, Linux, Windows)

Grab the latest archive from **[Releases](https://github.com/NaN-127/mobilecraft-dist/releases/latest)**:

| OS | Architecture | Archive |
| --- | --- | --- |
| macOS (Apple Silicon) | `arm64` | `mobilecraft_<version>_darwin_arm64.tar.gz` |
| macOS (Intel) | `amd64` | `mobilecraft_<version>_darwin_amd64.tar.gz` |
| Linux | `amd64` | `mobilecraft_<version>_linux_amd64.tar.gz` |
| Linux | `arm64` | `mobilecraft_<version>_linux_arm64.tar.gz` |
| Windows | `amd64` | `mobilecraft_<version>_windows_amd64.zip` |

<details>
<summary>Verify checksum & install manually (macOS / Linux / Windows)</summary>

**macOS / Linux:**
```bash
shasum -a 256 -c checksums.txt --ignore-missing   # or sha256sum on Linux
tar -xzf mobilecraft_<version>_<os>_<arch>.tar.gz
chmod +x mobilecraft
sudo mv mobilecraft /usr/local/bin/mobilecraft
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\mobilecraft_<version>_windows_amd64.zip -Algorithm SHA256
Expand-Archive .\mobilecraft_<version>_windows_amd64.zip -DestinationPath "$env:LOCALAPPDATA\mobilecraft"
# Add "$env:LOCALAPPDATA\mobilecraft" to your User PATH, then open a new terminal.
```

</details>

### Prerequisites

- **Android**: Android Platform Tools (`adb` on `PATH` or `ANDROID_HOME` set) + a USB-debugging phone or running emulator.
- **iOS** *(macOS)*: Xcode with `xcrun simctl`.

---

## Connect to Your AI IDE (MCP Setup)

MobileCraft runs over **stdio** (`mobilecraft serve --enable-ui-actions` for full automation, or `mobilecraft serve` for read-only inspection).

> **Tip:** If a GUI IDE can't find `mobilecraft` on `PATH`, replace `"mobilecraft"` with the full path from `which mobilecraft` (e.g. `/opt/homebrew/bin/mobilecraft`) or `where.exe mobilecraft` on Windows, then reload your IDE.

### Kiro IDE
- **Global**: `~/.kiro/settings/mcp.json` · **Workspace**: `.kiro/settings/mcp.json` *(or Kiro Panel → MCP Servers → Open MCP Config)*

```json
{
  "mcpServers": {
    "mobilecraft": {
      "command": "mobilecraft",
      "args": ["serve", "--enable-ui-actions"],
      "disabled": false,
      "autoApprove": []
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

### Claude Code (CLI)
```bash
claude mcp add mobilecraft -- mobilecraft serve --enable-ui-actions
```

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

### VS Code
- **Workspace**: `.vscode/mcp.json` · **User**: Settings → MCP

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

### Antigravity
- Open **Manage MCP servers** (or `~/.gemini/config/mcp_config.json`):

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

### Windsurf
- **Config**: `~/.codeium/windsurf/mcp_config.json`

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

#### Optional: Enable Automatic Video Session Recording
Add an `env` block to any MCP config above to automatically record every AI test session (`video.mp4` + `replay.html`):

```json
"env": {
  "MOBILECRAFT_RECORD": "full",
  "MOBILECRAFT_RECORD_DIR": "/path/to/sessions"
}
```

---

## Quick Start (CLI)

```bash
# Verify Android/iOS toolchains and connected devices
mobilecraft doctor
mobilecraft devices --plain

# Inspect live screen hierarchy or take screenshots
mobilecraft android hierarchy --serial <SERIAL> --plain
mobilecraft android screenshot --serial <SERIAL> --output screen.png

# Interactive stateful UI automation & muscle-memory replay
mobilecraft ui open --device <SERIAL> --app <PACKAGE>
mobilecraft ui inspect
mobilecraft ui fire --step "Field=Value" --step "if_visible:tap:Skip" --step "tap:Submit" --save my_flow --expect "Success"
mobilecraft ui run --feature my_flow --var "Field=Other value" --auto-nav
mobilecraft ui map
mobilecraft ui close

# View & replay recorded AI testing sessions
mobilecraft session list
mobilecraft session replay <SESSION_ID>

# Generate, decode, inject, and test QR / barcode flows
mobilecraft scan generate --payload "TEST-QR-001" --format qr --output /tmp/code.png
mobilecraft scan decode /tmp/code.png --json
mobilecraft scan inject --device <SERIAL> --strategy broadcast --image /tmp/code.png
```

---

## MCP Tools at a Glance

| Category | Tools |
| --- | --- |
| **Discovery & Health** | `device_list`, `doctor`, `capabilities` |
| **UI Inspection & Sessions** | `ui_inspect`, `ui_find`, `ui_changes`, `ui_wait`, `ui_screenshot`, `ui_session_open`, `ui_session_status`, `ui_session_close` |
| **UI Automation** *(`--enable-ui-actions`)* | `ui_act`, `ui_scroll_to`, `ui_execute`, `app_navigate`, `app_feature` |
| **QR & Barcode Testing** | `scan_decode`, `scan_generate`, `scan_inject`, `scan_run_suite` |
| **Network & Monitoring** | `network_start`, `network_query`, `network_details`, `network_wait`, `network_assert`, `network_stop`, `monitor_start`, `monitor_stop`, `monitor_compile_journey` |
| **Diagnostics & Frameworks** | `android_crashes`, `android_logs`, `ios_crashes`, `ios_logs`, `app_context`, `app_memory`, `framework_capabilities`, `framework_inspect`, `framework_test` |

---

## Troubleshooting

| Issue | Fix |
| --- | --- |
| `spawn mobilecraft ENOENT` | Use the full path from `which mobilecraft` (e.g. `/opt/homebrew/bin/mobilecraft`). |
| Untrusted Homebrew tap | Run `brew trust nan-127/tap` before `brew install mobilecraft`. |
| `adb` not found / unauthorized | Run `mobilecraft doctor --platform android` and accept USB debugging on the phone. |
| UI action tools missing | Add `"--enable-ui-actions"` to `args` in your MCP config and restart the IDE. |
| `session_busy` | Another client holds Android UiAutomation — call `ui_session_close` or wait 2 minutes. |

---

## License

Apache License 2.0 (bundled as `LICENSE` and `NOTICE` in every release archive).
