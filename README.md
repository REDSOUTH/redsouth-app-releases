# REDSOUTH App — Releases

Official binary releases and installers for **REDSOUTH App**, a modern Minecraft launcher built by **REDSOUTH Studio** with Tauri v2, React, TypeScript, and Rust.

> This repository hosts compiled releases and installers for Windows, macOS, and Linux.

---

## Download

Go to the [**Releases**](https://github.com/REDSOUTH/redsouth-app-releases/releases/latest) page and download the package for your system:

### Windows (x64)
- **Installer (`.exe`)**: `*-setup.exe` *(Recommended)*
- **MSI Installer (`.msi`)**: `*.msi`
- **Portable (`.zip`)**: `*_windows-portable.zip` (extract and run `REDSOUTH App.exe`, no installation required)

> **Note:** On first launch, Windows SmartScreen may show a warning because the executable is not yet code-signed. Click **More info → Run anyway** to proceed.

### macOS (Apple Silicon & Intel)
- **Disk Image (`.dmg`)**: `*.dmg` (open the `.dmg` and drag **REDSOUTH App** into your **Applications** folder)
- **App Bundle (`.app.tar.gz`)**: `*.app.tar.gz` (extract and move **REDSOUTH App.app** to **Applications**)

> **Note:** Because the app is not yet notarized with an Apple Developer certificate, macOS Gatekeeper may block it on first launch. To open it:
> - **Option 1 (Terminal):** Run `xattr -cr "/Applications/REDSOUTH App.app"` and then open it normally.
> - **Option 2 (System Settings):** Try opening it once, then go to **System Settings → Privacy & Security** and click **Open Anyway**.

### Linux (x64)
- **AppImage**: `*.AppImage` (`chmod +x *.AppImage` and run)
- **Debian / Ubuntu**: `*.deb`
- **Fedora / RHEL**: `*.rpm`
- **Portable (`.zip`)**: `*_linux-portable.zip`

---

## Features

- **Multi-Loader Support**: Vanilla, Fabric, Quilt, Forge (legacy & modern), and NeoForge with automatic Java runtime management (Temurin / custom Java).
- **Shared Game Files**: Stores Minecraft assets, libraries, and natives in a common shared directory across instances to save disk space (configurable globally and per instance).
- **Accounts**: Microsoft, **REDSOUTH Account** (with `authlib-injector`, ranks, MODPKG integration, and LOBBY support), and Local/Offline profiles (with optional official username collision check).
- **First-Launch Setup & Migration**: Guided initial setup with language selection, account/Java configuration, and automatic one-time import from legacy **ONE Launcher** installations.
- **Skins (Wardrobe)**: Interactive 3D skin & cape viewer (`skin3d`), local per-account skin library, and direct syncing for Microsoft and REDSOUTH accounts.
- **Instance Customization & Content**: 200 built-in Minecraft block icons with gradient backgrounds or custom PC images, plus Modrinth & CurseForge browsing, hash verification, and safe mod migration when changing Minecraft versions or loaders.
- **Multi-Language UI**: Available in English, Español, Português, Français, and Deutsch.
- **Discord Rich Presence**: Optional launcher and in-game status integration.

---

## Reporting Issues

If you encounter a bug or crash during the Beta, please open an [Issue](https://github.com/REDSOUTH/redsouth-app-releases/issues) in this repository and attach your launcher logs from:
- **Windows**: `%APPDATA%\eu.redsouth.app\logs\`
- **macOS**: `~/Library/Application Support/eu.redsouth.app/logs/`
- **Linux**: `~/.local/share/eu.redsouth.app/logs/`

---

## Credits & Acknowledgments

- **Isometric Mini Blocks** by [7eventy7](https://github.com/7eventy7/isometric-mini-blocks) — [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- **LightyLauncherLib** by [Hamadi](https://github.com/Lighty-Launcher/LightyLauncherLib) — MIT License
- **authlib-injector** by [yushijinhun](https://github.com/yushijinhun/authlib-injector)
- **skin3d** & **Three.js**
- **Tauri**, **React**, **Tailwind CSS**, **Radix UI**, **Lucide Icons**

*Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.*
