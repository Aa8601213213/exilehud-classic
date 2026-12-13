# ExileHUD Classic V2.0 — Path of Exile 1 Companion Utility

[![Browse & Download Free (Name Your Own Price) on itch.io](https://img.shields.io/badge/Download_on_itch.io-Free_%2F_Name_Your_Own_Price-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://yjynkiaw.itch.io/exilehud-classic)

> **Official Download (Free / Name Your Own Price on itch.io):** [https://yjynkiaw.itch.io/exilehud-classic](https://yjynkiaw.itch.io/exilehud-classic)  
> Portable Windows build is hosted exclusively on **itch.io** ($0 or optional donation to support development). No GitHub binary attachments.

![ExileHUD Classic Banner](./banner.png)

> **V2.0 Zero-memory PoE1 companion HUD: anti-1c price-fix filter, cluster/corrupted/scarab pricing, Div/hr ledger & offline PoB code decoder.**

![Version 2.0](https://img.shields.io/badge/Release-V2.0%20Hardcore-7c3aed?style=for-the-badge)
![Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078d4?style=for-the-badge)
![Zero Memory Read](https://img.shields.io/badge/Architecture-Zero%20Memory%20%7C%20Zero%20Hooks-2ea44f?style=for-the-badge)

---

## Official V2.0 Download — Free / Name Your Own Price on itch.io)

Get the standalone portable Windows `.exe` (9.05 MB, no installer, no subscription, no Overwolf) directly from the official itch.io store page at the **Free / Name Your Own Price on itch.io

**👉 [https://yjynkiaw.itch.io/exilehud-classic](https://yjynkiaw.itch.io/exilehud-classic)**

*(Note: This GitHub repository is the official English documentation & showcase hub. Official V2.0 builds and devlogs are distributed exclusively on itch.io.)*

---

## What's New in V2.0

- **Anti-1c Price-Fix Filter**: Automatically strips spoofed 1-chaos / price-fixed listings so you see real market median values.
- **Cluster Jewels, Corrupted Implicits & Scarab Pricing**: Specialized evaluation rules for high-variance endgame drops and bulk Scarabs.
- **Live Div/hr Profit Ledger**: Tracks session map runs, drop value, and real-time Divine-per-hour pacing.
- **Offline PoB Code Decoder**: Paste any Path of Building export string to inspect key stats, skills, and gear locally without launching PoB.

---

## Core Features

- **Campaign & Map Timer (`Client.txt` Tail)**: Automatically tracks zone transitions, current area duration, and total maps logged with zero memory reads.
- **Map Mod Danger Radar (`Ctrl+C`)**: Passive clipboard parser flags Rippy mods (Reflect, No Regen, Cannot Leech, Crit Multi) before you open the portal.
- **Trade Whisper Queue & Gateway Latency**: Captures incoming `@From` whispers and monitors regional gateway ping.
- **4K 0-Idle-Redraw Native Win32 HUD**: Ultra-low CPU footprint (~9.1 MB portable `.exe`), no Overwolf, no Electron, no DLL injection.

---

## Quick Hotkeys

| Hotkey | Action |
| :--- | :--- |
| `Ctrl+C` | Hover any rolled map or item in-game to scan dangerous mods or run anti-1c price check |
| `F4` / `F5` | Toggle compact overlay mode / refresh gateway latency & ledger |
| `F7` | Toggle Always-on-Top click-through overlay lock |

---

## Architecture & Anti-Cheat Compliance

Reads only official Path of Exile `Client.txt` logs and passive Windows clipboard text. Zero `ReadProcessMemory`, zero DLL injection, zero automated macros or key-sending — 100% compliant with GGG third-party tool guidelines.

- **4K 0-Idle-Redraw Engine**: Built with a native Win32/Tkinter dirty-flag loop (`4k_idle_redraws=0`) so your GPU and CPU stay dedicated to frame rates.
- **Portable Single-File Build**: Runs directly from any folder with zero registry pollution and zero background updater services.
- **100% Privacy-First**: No account registration, no analytics beacons, no adware.

---

## System Requirements

- **OS**: Windows 10 / Windows 11 (64-bit)
- **Display**: Borderless Windowed mode recommended for Always-on-Top click-through HUD overlays (1080p / 1440p / 4K DPI-aware)
- **Footprint**: ~9.05 MB portable executable, < 35 MB RAM

---

## Support & Releases

All official V2.0 releases, changelogs, and devlogs are published exclusively on itch.io:

- **Store Page & V2.0 Download (Free / Name Your Own Price on itch.io)**: [https://yjynkiaw.itch.io/exilehud-classic](https://yjynkiaw.itch.io/exilehud-classic)
- **Bug Reports / Feature Requests**: Open an issue in this repository.
