# Facet — Releases

**One app, every identity.**

Official compiled installers for **Facet**, the cross-platform multi-account desktop app launcher for **macOS**, **Windows 11**, and **Linux**.

> This repository distributes **compiled installers only** — zero source code is stored here.
> Visit the product site at **[facet-desktop.pages.dev](https://facet-desktop.pages.dev)**.

---

## Launch Film (0:38 · Voiced)

[![Watch the Facet launch film](https://sachinselvaraju.tech/assets/shots/facet.webp)](https://sachinselvaraju.tech/assets/video/facet-launch.mp4)

**[▶ Watch the voiced launch film](https://sachinselvaraju.tech/assets/video/facet-launch.mp4)** · **[Visit facet-desktop.pages.dev](https://facet-desktop.pages.dev)**

---

## Download Latest Version

| Platform | Installer | Notes |
|:--|:--|:--|
| **Linux (Ubuntu 24.04 / 26.04)** | [Latest `.deb`](https://github.com/sachindots/multispace-releases/releases/latest) | Install with `sudo dpkg -i Facet_*.deb` |
| **macOS (Apple Silicon & Intel)** | [Latest Release](https://github.com/sachindots/multispace-releases/releases/latest) | `.dmg` built automatically via CI matrix |
| **Windows 11** | [Latest Release](https://github.com/sachindots/multispace-releases/releases/latest) | `.msi` / `.exe` built automatically via CI matrix |

---

## Verify Integrity (SHA-256)

Every versioned release includes a `SHA256SUMS.txt` file:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## Pricing

- **Facet Free:** Up to **3 isolated spaces** across any desktop app — free forever, no login required.
- **Facet Pro:** Unlimited isolated spaces, Named Session Profiles, OS shortcut export, and offline Ed25519-signed license verification. See [facet-desktop.pages.dev/#pricing](https://facet-desktop.pages.dev/#pricing).

## Supported Apps

Works with **any desktop app** — Google Antigravity (`~/.gemini`), Claude Desktop, ChatGPT, Cursor, VS Code, Slack, Discord, Notion, Figma, Telegram, Chrome, Brave, Obsidian, or any custom executable.
