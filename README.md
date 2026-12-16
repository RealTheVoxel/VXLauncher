<div align="center">

# ⚡ VXLauncher
**Lightweight, Stealth & FPS-Focused Roblox Bootstrapper for Windows**

[![Version](https://shields.io)](https://github.com)
[![Platform](https://shields.io)](https://github.com)
[![Framework](https://shields.io)](https://microsoft.com)
[![License](https://shields.io)](#%EF%B8%8F-safety--anti-cheat-compliance)

*Built for maximum framerate, low input lag, clean customization, and zero bloat.*

[⬇️ **Download Latest Release (v1.2.1)**](https://github.com) • [🐛 **Report a Bug**](https://github.com)

</div>

---

## 🚀 Overview

**VXLauncher** is a fast, modern, monochrome-styled Roblox launcher and bootstrapper engineered in **C# (.NET 8, WPF)**. Unlike heavy third-party wrappers, VXLauncher requires **zero external runtimes**, automatically reverts all modifications when you exit Roblox (keeping your stock client clean), and packs essential competitive and quality-of-life tools into a sleek dark UI.

---

## ✨ Complete Feature List

### ⚡ FPS & System Performance Booster

| Feature | Description |
| :--- | :--- |
| **Built-in FPS Unlocker** | Unlock framerate caps up to `120`, `144`, `240`, `360`, or `999 FPS` (`DFIntTaskSchedulerTargetFps`) with Read-Only config protection. |
| **Deep No-Textures Mode** | Removes local material and terrain textures while clearing cached textures/shaders before launch for a massive FPS boost. |
| **1ms Windows Timer Resolution** | Locks Windows system timer precision to `1.0 ms` while Roblox is active to reduce input lag and frame-time spikes. |
| **CPU Core 0 Unbind** | Moves `RobloxPlayerBeta.exe` off `CPU Core 0` on 4+ core CPUs so Windows drivers don't cause micro-stutters. |
| **Disable Windows Game DVR** | Safely disables background Xbox Game Bar capture in user registry (`HKCU`) to prevent frame drops. |
| **Smart Background Eco-Mode** | Automatically lowers Roblox priority when minimized/Alt+Tabbed so your PC stays cool and responsive. |
| **Auto-Clean RAM & Temp Cache** | Flushes standby RAM every 5 minutes during gameplay and cleans outdated Roblox temp/shader caches before launch. |

### 📊 Customizable In-Game HUD & Keystrokes (`F10`)
* **Modular Vertical Overlay:** Toggle individual modules including **Real ETW FPS Counter**, **Live Server Ping & Region**, **Session Timer & Clock**, and **CPS Counter (LMB/RMB)**.
* **Live Keystrokes (`WASD + Space`):** Real-time visual key overlay that lights up as you press movement and jump keys.
* **Full Visual Customization:** Adjust background opacity from **`0%` (fully transparent)** to `100%`, pick any corner of your screen, or choose between **Static Colors (HEX)** and **4 Animated RGB / Dynamic Themes** (*Rainbow Wave, Monochrome Pulse, Cyber Crimson, Arctic Breeze*).

### 🌐 Network, Server Finder & Quick Rejoin
* **Auto-Join Lowest Ping Server:** Automatically detects the Place ID when clicking **Play** on the Roblox website, scans active public servers, and connects you to the server with the lowest ping.
* **Recent Servers & Quick Rejoin:** Tracks your recently played servers for 15 minutes and lets you reconnect to the exact same server (`JobId`) safely via authenticated browser launch.
* **Accurate Server Region Overlay:** Non-intrusive toast notification displaying the exact server city, country, and IP when joining a game.
* **Live Regional Ping Tester:** Built-in TCP latency tester checking real-time ping across 5 major Roblox/AWS regions (*Frankfurt, Amsterdam/West EU, US East, US West, Singapore*), plus automatic **DNS Cache Flush** on launch.

### 🛠️ Smart FastFlags Manager
* **Bulk JSON Import:** Paste entire FastFlag packs in JSON format or import `.json` files directly (compatible with Bloxstrap / Fishstrap / Voidstrap packs).
* **Official Roblox Allowlist Check:** Automatically validates every flag against Roblox's official Allowlist, tagging flags as **`[ALLOWED]`** or **`[BLOCKED / IGNORED]`**, plus a one-click **Clear All** button.

### 🎨 Visuals, Discord RPC & Convenience
* **Discord Rich Presence:** Displays your current Roblox game title, creator name, game thumbnail, and live playtime in your Discord profile (with automatic menu detection and an ON/OFF toggle).
* **Custom Fonts (`Aa`) & Crosshairs:** 10 built-in fonts and 6 precision crosshairs, plus full support for importing your own `.ttf`/`.otf` and `.png` files with automatic backups.
* **Smart Anti-AFK (20-Min Kick Bypass):** Detects 14+ minutes of inactivity while playing and sends a safe input pulse to prevent `Error Code 278` disconnects.
* **Stealth Monochrome & Custom Themes:** Sleek black-and-white default UI (`Stealth White`) with instant theme switching (*Crimson Red* + custom HEX accents).
* **System Tray & Auto-Revert:** Minimizes cleanly to the Windows System Tray with quick actions (*Restart Roblox, Free RAM*) and **automatically restores your Roblox client to stock** upon exit.

---

## 📦 Installation & Quick Start

1. Go to the [**Releases**](https://github.com) page and download **`VXLauncher-v1.2.1-win-x64.zip`**.
2. Extract **`VXLauncher.exe`** into any folder on your PC (no `.NET` installation required — fully self-contained single executable).
3. Run **`VXLauncher.exe`**, toggle your preferred tweaks, and click **Launch Roblox** (or click **Play** on the Roblox website).

> **Note on Windows SmartScreen:** Because VXLauncher is an independent open-source project without a paid Microsoft EV code-signing certificate, Windows SmartScreen may show a warning on first launch. Click **"More info"** → **"Run anyway"** to start.

---

## 🛡️ Safety & Anti-Cheat Compliance

VXLauncher is **100% safe** to use on your main Roblox account:
* **Zero Memory Injection:** VXLauncher never reads, hooks, or modifies the memory of `RobloxPlayerBeta.exe`.
* **Official Mechanisms Only:** Uses standard `ClientAppSettings.json` configuration (filtered natively by Roblox's Allowlist), local asset replacement with automatic backups, and standard Windows APIs.
* **Clean Stock Revert:** Automatically removes temporary FastFlags and restores original client files whenever Roblox or VXLauncher closes.

---

## 🛠️ Building from Source

* **Requirements:** Windows 10/11 (x64) & [.NET 8.0 SDK](https://microsoft.com)
* **Build Single-File Release:**
  ```bash
  dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true
  ```

---

<div align="center">
Made with ⚡ by <a href="https://github.com">RealTheVoxel</a>
</div>
