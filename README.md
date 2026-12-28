# MobileCraft

Local-first MCP (Model Context Protocol) server and CLI for Android and iOS automation, diagnostics, UI verification, and network observability.

> This repository hosts **compiled release binaries and checksums only**. No source code is stored here.

## Installation

### Homebrew (macOS / Linux)

```bash
brew tap NaN-127/tap
brew trust nan-127/tap
brew install mobilecraft
mobilecraft --version
```

### Direct Release Downloads

Download the archive for your platform from [Releases](https://github.com/NaN-127/mobilecraft-dist/releases):

| Platform | Architecture | Archive |
| --- | --- | --- |
| macOS (Apple Silicon) | `arm64` | `mobilecraft_<version>_darwin_arm64.tar.gz` |
| macOS (Intel) | `amd64` | `mobilecraft_<version>_darwin_amd64.tar.gz` |
| Linux | `amd64` | `mobilecraft_<version>_linux_amd64.tar.gz` |
| Linux | `arm64` | `mobilecraft_<version>_linux_arm64.tar.gz` |
| Windows | `amd64` | `mobilecraft_<version>_windows_amd64.zip` |

Verify downloads against `checksums.txt` (SHA256) attached to each release.

## Quick Usage

```bash
mobilecraft doctor
mobilecraft devices
mobilecraft serve --enable-ui-actions
```

## License

Apache License 2.0 (included as `LICENSE` and `NOTICE` in every release archive).
