# Minecraft Legacy Launcher

A lightweight, offline **Windows GUI launcher** (Rust + egui, no console window)
for classic **Minecraft: Windows 10 Edition / Bedrock** versions `0.14.0.1` – `1.1.5`.

All 13 `.appx` images are embedded into a single executable at build time, so the
launcher works completely offline with no external files next to it. Installation
uses `Add-AppxPackage -Path` with the original Microsoft-signed packages —
**Developer Mode is not required** (on Windows 10 before 2004, only "Sideload apps"
needs to be enabled).

## Features
- Single self-contained `.exe` with all 13 classic `.appx` images (~1.4 GiB).
- Build-time catalog (`build.rs`): filename → version, size, SHA-256 and
  `AppxManifest.xml` identity; runtime verifies SHA-256 before installing.
- **Versions** tab: search, filter, Installed / Not installed status,
  Install / Launch / Uninstall, progress bar, cancel, errors shown in-window.
- **Profile** tab: current Windows/Xbox account, sign-in / add account / switch user /
  sign out of Windows, PNG skin picker with `LocalState` installation and backups.
- Clean English UI, Cyrillic-capable system font loading (Segoe UI).
- `modloader.rs` — clean trait/registry stub for a future Lua mod loader.
- NSIS setup installer: English UI, launcher folder + game data folder choice,
  desktop shortcut checkbox, Start Menu shortcuts, uninstaller.

## Releases
Download `Minecraft-Legacy-Launcher-Setup.exe` from the Releases page and run it.
All you need is a Microsoft account that owns Minecraft for Windows 10, signed in
to Windows (Xbox Live identity comes from the Windows account broker, not from a
third-party launcher token).

## Building from source
1. Place the `.appx` images in the **repository root** (next to this README):
   ```
   Minecraft-0.14.0.1.Appx
   Minecraft-0.14.2.1.Appx
   Minecraft-0.15.0.0.Appx
   Minecraft-0.15.4.1.Appx
   Minecraft-0.15.6.0.Appx
   Minecraft-0.15.7.1.Appx
   Minecraft-0.15.8.0.Appx
   Minecraft-0.15.9.0.Appx
   Minecraft-0.15.10.0.Appx
   Minecraft-0.16.0.5.Appx
   Minecraft-0.16.1.0.Appx
   Minecraft-1.0.0.16.Appx
   Minecraft-1.1.5.0.Appx
   ```
   They are intentionally `.gitignore`d (GitHub's file limit is 100 MB; these
   images total ~1.4 GiB). `build.rs` scans the root and embeds every found
   `Minecraft-<version>.Appx`. To embed only a subset, set
   `EMBED_APPX_VERSIONS="1.1.5.0,0.14.0.1"`.
2. Requirements: Rust stable (MSVC toolchain), Windows 10/11 x64, NSIS 3.x
   (`winget install NSIS.NSIS`).
3. Build:
   ```powershell
   cd launcher
   cargo build --release --offline
   makensis installer.nsi
   ```
   Output: `launcher\Minecraft-Legacy-Launcher-Setup.exe`.

## UWP notes / limitations
- Xbox Live identity is provided by the Windows account broker; a Win32 launcher
  cannot inject an arbitrary Xbox token into the UWP game. Sign in to Windows with
  the Microsoft account that owns the license.
- All versions share `Microsoft.MinecraftUWP_8wekyb3d8bbwe`, so only one version
  is registered at a time; installing another replaces it. Worlds are preserved in
  `%LOCALAPPDATA%\Packages\Microsoft.MinecraftUWP_8wekyb3d8bbwe\LocalState`.
- Windows installs the UWP client into `C:\Program Files\WindowsApps` — that path
  cannot be customized. The installer's "Game data folder" controls launcher data,
  temporary packages and skin backups.
- Local skins apply on next game launch (close the game first); Xbox Live cloud
  skins may take precedence online and are changed at minecraft.net / in-game.

## License
GPL-3.0 — see [LICENSE](LICENSE). Based on architectural patterns from
`rust-launcher` (16Launcher) by 16steyy.
