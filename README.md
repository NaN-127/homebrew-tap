# MobileCraft Homebrew Tap

Official Homebrew tap for **MobileCraft** — a local-first MCP server and CLI for Android and iOS automation, diagnostics, and network observability.

Prebuilt binaries are downloaded from [`NaN-127/mobilecraft-dist`](https://github.com/NaN-127/mobilecraft-dist/releases).

## Installation

```bash
brew tap NaN-127/tap
brew trust nan-127/tap
brew install mobilecraft
mobilecraft --version
```

## Upgrade

```bash
brew update
brew upgrade mobilecraft
```

## Uninstall

```bash
brew uninstall mobilecraft
brew untap NaN-127/tap
```

## Supported Platforms

- macOS `arm64` (Apple Silicon)
- macOS `amd64` (Intel)
- Linux `arm64`
- Linux `amd64`

## Troubleshooting

- **Untrusted tap error**: Run `brew trust nan-127/tap` (required by newer Homebrew versions for third-party taps).
- **Checksum mismatch**: Run `brew update && brew reinstall mobilecraft`.
- **Android tooling**: Run `mobilecraft doctor` after installation to verify `adb` / `ANDROID_HOME` setup.
