# Runwork Desktop

Desktop companion for [Runwork](https://www.runwork.ai), the AI-powered development platform. Monitor your workspace, launch AI agents, and stay in sync from your menu bar.

## Install

### macOS (Homebrew)

```bash
brew install --cask runwork-ai/tap/runwork-desktop
```

### macOS (direct download)

Download the `.dmg` for your architecture from the [latest release](https://github.com/runwork-ai/desktop/releases/latest):

- **Apple Silicon (M1/M2/M3/M4)**: `Runwork_*_aarch64.dmg`
- **Intel**: `Runwork_*_x64.dmg`

### Linux

Download from the [latest release](https://github.com/runwork-ai/desktop/releases/latest):

- **Debian/Ubuntu**: `Runwork_*_amd64.deb`
- **Fedora/RHEL**: `Runwork-*-1.x86_64.rpm`
- **AppImage**: `Runwork_*_amd64.AppImage` (portable, runs on any distribution)

### Windows

Download the `.msi` installer from the [latest release](https://github.com/runwork-ai/desktop/releases/latest).

## Auto-updates

Runwork Desktop checks for updates automatically on launch. When a new version is available, you will be prompted to install and restart. You can also check manually from the system tray menu or Settings.

## What it does

- System tray with workspace status (syncing, connected, errors)
- Launch AI agents (Claude Code, Cursor, Windsurf, Codex, Antigravity) from the menu bar
- Automatic config sync between your workspace and local agent configurations
- Native notifications for workspace events
- Quick access to your web dashboard

## Requirements

- [Runwork CLI](https://github.com/runwork-ai/cli) installed and authenticated
- A Runwork workspace

## Links

- [Runwork Platform](https://www.runwork.ai)
- [CLI Installation](https://github.com/runwork-ai/cli)
- [Documentation](https://docs.runwork.ai)