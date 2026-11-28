<h1 align="center">Leica Fotos Desktop 2026 - Wireless Tethering and RAW Workflow on Windows 10/11</h1>

<p align="center"><i>A desktop transfer and browsing client for Leica camera owners who shoot tethered over Wi-Fi or USB. This page documents the connection protocols, storage layout, keyboard map, CLI switches, and Windows-specific fixes that administrators and power users ask about most.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-23a5d5?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Leica Fotos Desktop 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://thembaghosh.github.io/leica-fotos-desktop-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#protocol-comparison">Protocol Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Leica Fotos Desktop 2026 is the Windows companion for Leica cameras that expose a Wi-Fi access point or USB mass-storage/PTP interface. It pulls DNG, JPG, and MP4 assets onto local disk, indexes them into a catalog, and provides non-destructive exposure and crop edits before export.

### What It Does

Connects to a camera over the camera's own Wi-Fi hotspot or a USB cable, then imports a live view stream or pulls a card's contents into a dated folder. The catalog indexes EXIF, GPS, and lens metadata so you can filter by body, lens, or capture window.

### Who It Is For

Studio shooters who need tethered preview on a Windows workstation, event photographers dumping cards at a laptop, and admins provisioning shared machines where the transfer destination and update channel must be pinned.

### What Ships in the Build

The installer bundles the main desktop UI, a background transfer service, a `leicafotos-cli` helper binary, and a signed USB/PTP driver stub for supported bodies. No separate .NET or runtime download is required.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | Dual-core 2.4 GHz | Quad-core 3.0 GHz or better |
| RAM | 8 GB | 16 GB |
| GPU / display | DirectX 11, 1366x768 | DirectX 12, 1920x1080 calibrated |
| Storage | 4 GB free for app, plus card capacity | SSD with 2x card capacity free |
| Camera link | USB 2.0 PTP | 5 GHz Wi-Fi (camera AP) or USB 3.0 |

## Key Features

* **Wi-Fi tethering** , streams live view and pushes captures to disk over the camera's own access point.
* **USB PTP import** , reads card contents through PTP or mass storage without removing the card.
* **DNG-aware catalog** , indexes raw, JPEG, and video in one library with EXIF and GPS filters.
* **Non-destructive edits** , stores exposure, contrast, and crop as sidecar instructions until export.
* **Batch export** , renders selections to JPEG, TIFF, or DNG with embedded or sidecar metadata.
* **Watch folders** , monitors a destination folder and auto-imports files dropped by other tools.
* **Hotspot auto-reconnect** , rejoins a known camera SSID after sleep or network changes.
* **Update channel pinning** , locks the client to stable or LTS builds for managed fleets.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Leica\FotosDesktop\settings.json` | Per-user UI, connection, and export preferences |
| `%LOCALAPPDATA%\Leica\FotosDesktop\catalog.db` | SQLite catalog with asset and edit index |
| `%APPDATA%\Leica\FotosDesktop\profiles\` | Saved camera profiles and Wi-Fi credentials |
| `%PROGRAMDATA%\Leica\FotosDesktop\policy.json` | Machine-wide policy overrides for managed hosts |
| `%PROGRAMDATA%\Leica\FotosDesktop\logs\` | Transfer service and CLI diagnostic logs |
| `%USERPROFILE%\Pictures\Leica Fotos\` | Default import destination (date-stamped subfolders) |

| Setting | Default | Notes |
|---------|---------|-------|
| Import destination | `%USERPROFILE%\Pictures\Leica Fotos` | Change per profile; watch folders inherit it |
| Auto-start on login | Off | Registers a startup task for the transfer service |
| Update channel | Stable | Options: Stable, LTS, Beta |
| Telemetry | Off | Anonymous crash and usage stats only |
| Log level | Info | Raise to Debug for transfer diagnostics |
| Wi-Fi auto-reconnect | On | Rejoins last camera SSID after resume |
| USB transfer mode | PTP | Switch to Mass Storage for legacy bodies |
| Preview cache size | 2 GB | Bounded on-disk thumbnail cache |

## Protocol Comparison

| Link mode | Typical throughput | Latency to preview | Live view | When to pick |
|-----------|--------------------|--------------------|-----------|--------------|
| Camera Wi-Fi (5 GHz) | 40-90 MB/s | 300-600 ms | Yes | Untethered shooting, remote preview |
| Camera Wi-Fi (2.4 GHz) | 8-20 MB/s | 800-1500 ms | Yes (reduced) | Legacy bodies, longer range |
| USB 3.0 PTP | 150-300 MB/s | 80-150 ms | Yes | Studio tethering, card dumps |
| USB 2.0 PTP | 25-40 MB/s | 200-400 ms | Limited | Older bodies, cable-only setups |
| Mass Storage (USB) | 100-250 MB/s | N/A | No | Offline card offload without catalog preview |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Import from connected camera | `Ctrl+I` |
| Open import destination folder | `Ctrl+Shift+O` |
| Toggle live view panel | `Ctrl+L` |
| Flag selected asset as pick | `P` |
| Reject selected asset | `X` |
| Rate selected asset (1 to 5) | `1` through `5` |
| Export selection | `Ctrl+E` |
| Open selected in external editor | `Ctrl+Shift+E` |
| Fit image to window | `Ctrl+0` |
| Global import from tray | `Ctrl+Alt+I` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--import` | `<path>` | Import a folder or drive into the catalog |
| `--camera` | `<name-or-ssid>` | Target a saved camera profile by name |
| `--mode` | `wifi` \| `usb` \| `mass` | Force the transfer link mode |
| `--dest` | `<folder>` | Override the import destination for this run |
| `--export` | `<selection>` | Export catalog selection to JPEG/TIFF/DNG |
| `--watch` | `<folder>` | Add a watch folder and start the service |
| `--log-level` | `error` \| `info` \| `debug` | Set CLI and service log verbosity |
| `--headless` | none | Run import/export without opening the UI |

```bash
leicafotos-cli --import "D:\DCIM\100LEICA" --dest "%USERPROFILE%\Pictures\Leica Fotos\2026-05-01" --log-level debug
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success, all assets imported or exported |
| 2 | Partial success, some files skipped |
| 3 | Camera not found or connection timeout |
| 4 | Destination not writable |
| 5 | Catalog locked by another instance |

## Troubleshooting

### Camera SSID not visible in Wi-Fi list

Windows hides the camera's hotspot because the adapter prefers known networks or the band is unsupported.

1. Open the camera's Wi-Fi menu and confirm the access point is enabled.
2. In Windows Settings, forget stale Leica SSIDs, then rescan.
3. Set the adapter to prefer 5 GHz or disable 2.4 GHz-only power saving.
4. In the app, use `Connect > Manual SSID` and enter the credentials from `%APPDATA%\Leica\FotosDesktop\profiles\`.
5. Restart the transfer service from Services (`LeicaFotosSvc`) and retest.

### USB import stalls at 0 percent

The PTP driver stub is not binding, often after a Windows update or a hub change.

1. Disconnect the camera and remove any unpowered USB hub from the chain.
2. In Device Manager, confirm the camera appears under Portable Devices without a warning icon.
3. Switch the app's USB transfer mode to Mass Storage for older bodies.
4. Reinstall the signed driver stub from the installer's `drivers\` folder.
5. Retry with `leicafotos-cli --mode usb --import <drive>` to isolate the UI.

### Catalog opens empty after moving the Pictures folder

Relocating the import destination leaves the catalog pointing at old absolute paths.

1. Close the app and back up `%LOCALAPPDATA%\Leica\FotosDesktop\catalog.db`.
2. Reopen the app and set the new destination under Preferences > Storage.
3. Run `Catalog > Relink Missing Files` and point it at the new root.
4. Trigger `--watch <newfolder>` so future drops are auto-indexed.
5. Confirm entries resolve by opening a thumbnail.

### Live view lags or drops on Wi-Fi

Throughput is being consumed by background sync or a congested channel.

1. Switch the camera AP to a 5 GHz channel with less overlap.
2. Pause OneDrive or backup sync during the session.
3. Lower live view resolution in Preferences > Live View.
4. Raise log level to Debug and check `%PROGRAMDATA%\Leica\FotosDesktop\logs\` for retries.
5. If lag persists, switch to USB PTP for preview.

## FAQ

### Does Wi-Fi tethering support raw DNG live preview or only JPEG?

Live view streams a preview rendition; the DNG is transferred at full quality when the capture is confirmed. Preview settings let you pick a smaller JPEG rendition to reduce bandwidth while keeping the DNG intact on import.

### Can I run two cameras into one catalog at the same time?

Yes, but only one camera may hold the Wi-Fi link while a second connects over USB. Both feeds write into the same catalog with per-body EXIF tags, so you can filter by camera body afterward.

### How do I keep the client on a fixed version across a studio fleet?

Set the update channel to LTS in `%PROGRAMDATA%\Leica\FotosDesktop\policy.json` and disable auto-start of the updater task. The app honors the machine-wide policy over per-user settings, so each workstation stays pinned.

## Notes

Leica, Leica Fotos, and associated camera model names are trademarks of Leica Camera AG. Leica Fotos Desktop 2026 is distributed by Leica; this page documents its Windows behavior for administrators and power users. Feature availability varies by camera body and firmware.