# VXLauncher

[Русская версия](README.md)

A lightweight companion launcher for **Roblox** on Windows: starts the client, applies FastFlag performance tweaks, unlocks the frame rate and customizes fonts, cursors and colors.

![VXLauncher modifications screen](docs/mods-tweaks.png)

## Features

- **Automatic client discovery** — saved path, registry, running processes and standard folders.
- **8 performance tweaks**: No Textures, Prefer Direct3D 11, Minimal Lighting & Shadows, Disable Post-Processing, Disable Grass, High Priority, Disable MSAA, Clear Cache.
- **FPS Unlocker** — Default / 120 / 144 / 240 / 360 / 999.
- **Custom Roblox fonts** with preview.
- **6 color themes** plus a custom HEX color.
- **Custom mouse cursors**.
- **PLAY BUTTON** — intercepts `roblox-player:` links from the browser and opens the game through the launcher.
- **Single instance** — launching it again focuses the existing window.
- **Server toast** — city, country and ISP from the Roblox log.
- **Live console**, CPU/RAM meters and a free-memory button.
- **crash.log** next to the settings when something goes wrong.

## Requirements

- Windows 10 or 11, x64.
- Roblox client installed.
- The release `VXLauncher.exe` is self-contained and does not need .NET Runtime.
- Building from source requires the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

## Install

1. Download `VXLauncher-v1.0-win-x64.zip` from [Releases](../../releases).
2. Extract it to a permanent folder.
3. Run `VXLauncher.exe`.

The binary is not code-signed, so SmartScreen may warn you: "More info" → "Run anyway".

## Build

```powershell
dotnet publish VXLauncher/VXLauncher.csproj -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:EnableCompressionInSingleFile=true -o publish
```

The result is `publish\VXLauncher.exe`. The same steps run in GitHub Actions when a `v*` tag is pushed, and the archive is attached to the release.

## Data

Everything lives in `%APPDATA%\VXLauncher`:

- `settings.json` — enabled tweaks, client path, theme, font, cursor, FPS;
- `CustomFonts\` — added fonts;
- `Cursors\` — added cursors;
- `crash.log` — unhandled error report.

Delete the folder to reset settings; delete the exe to remove the app.

## How it works

- Tweaks and FPS are written as FastFlags into `ClientAppSettings.json` inside the Roblox version folder. Changed files are backed up on first use and restored when a tweak is turned off.
- `PLAY BUTTON` temporarily replaces the `roblox-player:` protocol handler in `HKCU\Software\Classes` and restores the previous one when disabled.
- The server region comes from the Roblox log and is resolved through the public `ip-api.com` service.

## Disclaimer

- Unofficial project, not affiliated with Roblox Corporation.
- Client modifications, FastFlags and third-party launchers may violate the Roblox Terms of Use and can lead to an account ban. Use at your own risk.
- The app requests no administrator rights and installs nothing beyond the settings above and the temporary protocol handler switch.

## License

[MIT](LICENSE)
