<p align="center">
  <img width="600" height="300" alt="762492968-eff90d6e-c049-41f2-afdd-8775cea0f901" src="https://github.com/user-attachments/assets/847aa43a-477a-4124-8a7f-68b1990cac48" />
</p>

# YouTube Music Desktop

Standalone Windows desktop wrapper for YouTube Music built with Electron 35, featuring tray mode, synced lyrics, built-in adblock + AdGuard extension, title cleaner, and Discord Rich Presence.

## Install Modes
- Standard Install (YouTubeMusic-Setup.exe / YouTubeMusic-Setup.msi): Per-user Windows installation with shortcuts and uninstaller support.
- Portable Mode (YouTubeMusic-Portable.zip): Self-contained build. When portable.flag is placed next to the app files, userData (login session & settings) stays in a local UserData folder instead of %APPDATA%\yt-music-custom.

## Silent / CLI Flags (Installer)
- /install — Standard installation
- /portable — Portable installation
- /uninstall — Remove installation
- /silent — Run without interactive prompts

## Run From Source
1. Install dependencies: npm install
2. Start the app: npm start

## Screenshots

| Preview | Settings |
| :---: | :---: |
| <img width="2492" height="1420" alt="image" src="https://github.com/user-attachments/assets/982be7b8-4331-402a-b1c1-2f8cb94c4369" /> | <img width="506" height="753" alt="image" src="https://github.com/user-attachments/assets/bc71f330-0ded-4f3d-a561-4399a28b9ddc" /> |

## Downloads
See the Releases tab (v1.0.0) for YouTubeMusic-Setup.exe, YouTubeMusic-Setup.msi, and YouTubeMusic-Portable.zip.
