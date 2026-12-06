# pspDeck

**pspDeck** is a custom PlayStation Portable (PSP) homebrew launcher inspired by the Steam Deck / SteamOS Big Picture interface. Built in C with `glib2d`, it combines a smooth horizontal cover carousel, dynamic hero backgrounds, UI sound effects, and a dedicated kernel module (`khelper.prx`) to launch both homebrew apps and PSP game backups directly from the Memory Stick.

---

## Features

- **SteamOS-Inspired UI:** Smooth animated carousel with glowing active selection, dynamic hero backgrounds, top status bar (real-time clock & battery indicator), and a slide-out side menu.
- **Full Game & Homebrew Support:** Scans and launches `.ISO`, `.CSO`, and `.ZSO` games (`ms0:/ISO`, `ef0:/ISO`) as well as homebrew `EBOOT.PBP` apps (`ms0:/PSP/GAME`, `ef0:/PSP/GAME`).
- **Kernel-Level ISO Launching:** Uses a custom kernel helper module (`khelper.prx`) loaded via `kuBridge` (`kuKernelLoadModule`) to register UMD paths (`sctrlSESetUmdFile`) and boot backups cleanly on CFW.
- **Automatic Artwork Caching:** Extracts `ICON0.PNG` and `PIC1.PNG` directly from your ISOs and PBPs into a local `cache/` folder, with full support for custom `covers/` and `heroes/` PNG overrides.
- **Multi-Language Support:** Switch on the fly between **English**, **Spanish**, and **Russian (Translit)** from the side menu.
- **Quick System Settings:** Toggle CPU clock speed (**333 MHz / 222 MHz**), suspend the console, or exit back to the XMB. Preferences are saved automatically to `config.cfg`.
- **Audio & Boot Animation:** Supports custom boot splash (`boot.png`) and 16-bit PCM `.wav` UI sound effects.

---

## Requirements

- **Hardware:** Any PSP model (1000, 2000, 3000, Go, or Street).
- **Firmware:** Active Custom Firmware (CFW) on **6.20, 6.60, or 6.61** (PRO, PROMOD, ME/LME, or ARK-4). *Does not work on Official Firmware (OFW).*
- **Storage:** At least 5–10 MB of free space for `config.cfg` and the extracted `cache/` thumbnails.

---

## Installation

1. Download or compile `EBOOT.PBP` and `khelper.prx`.
2. Copy the `pspDeck` folder to `ms0:/PSP/GAME/pspDeck/` (or `ef0:/PSP/GAME/pspDeck/` on PSP Go).
3. Make sure your directory structure looks like this:

```text
ms0:/PSP/GAME/pspDeck/
├── EBOOT.PBP          # Main launcher executable
├── khelper.prx        # Required kernel module for ISO/CSO booting
├── assets/
│   ├── boot.png       # Boot splash screen
│   ├── bg.png         # Base background
│   ├── steam.png      # Top-right logo icon
│   ├── default.png    # Fallback cover image
│   ├── boot.wav       # Startup sound (16-bit PCM WAV)
│   ├── nav.wav        # Navigation sound
│   ├── tab.wav        # Tab switch sound
│   └── launch.wav     # Game launch sound
├── covers/            # (Optional) Custom cover PNGs named after your game file
└── heroes/            # (Optional) Custom hero background PNGs named after your game file



Note: Both EBOOT.PBP and khelper.prx must be in the same folder. Without khelper.prx, homebrew apps will work, but .ISO/.CSO games will fail to boot.

CONTROLS

Button Action
D-Pad Left / Right Browse library
L / R Triggers Switch category tabs (ALL / GAMES / APPS)
Cross (X) / START Launch selected game or app
SELECT Open / Close SteamOS side menu
D-Pad Up / Down Navigate side menu options
Circle (O) Close side menu

Disclaimer
This project is an independent homebrew launcher created for educational and customization purposes. It is not affiliated with, endorsed by, or connected to Valve Corporation or Sony Interactive Entertainment
