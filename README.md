# 🎵 CanvasWall
**Bring your music to life.**

CanvasWall turns your desktop into a living music experience. It shows your album artwork, animated Spotify Canvas videos, official music videos, and synchronized lyrics as a live wallpaper.

## ✨ Features
- 🖼️ **Album artwork** with smooth crossfades between songs
- 🎞️ **Spotify Canvas videos** (optional, needs your Spotify cookie)
- 🎤 **Synchronized lyrics** that slide in beside the artwork
- 🧩 Runs quietly in the system tray, with no command window

## 📋 Requirements
- Windows 10 or 11
- The **Spotify desktop app** for Windows
- **Lively Wallpaper** (free): https://github.com/rocksdanister/lively (the GitHub or Microsoft Store version both work)

## 📦 Installation
1. Download the CanvasWall installer and run it. It installs just for you and doesn't need administrator rights.
2. Windows may warn about an unknown publisher, because the installer isn't code-signed. Choose **More info → Run anyway** if you trust the source.
3. Launch CanvasWall from the Start menu. A settings window opens the first time.

## 🖥️ Setting Up Your Wallpaper
1. In the CanvasWall settings window, click **Save Lively package…**
2. Drag the saved file into the Lively Wallpaper window, or in Lively choose to add a web address and paste the address shown in CanvasWall.
3. Click it in Lively to set it as your wallpaper.
4. Keep CanvasWall running. It feeds the wallpaper with your current song.

Using several monitors? Set Lively's screen layout to **Duplicate**.

## ⚙️ Tray Controls
Right-click the CanvasWall icon near the Windows clock:
- **Lyrics**: show synchronized lyrics. The artwork slides to the right.
- **Canvas videos**: show Spotify's looping Canvas video when a song has one.
- **Music videos**: play the song's official music video instead (hides artwork, Canvas, and lyrics while it plays; if none is found, nothing changes).
- **Settings…**: cookie, YouTube key, Lively connection, timing offsets.
- **Start with Windows**
- **Quit**

## 🔧 Optional Features
**Canvas videos.** In Settings, paste your Spotify `sp_dc` cookie.
1. Log in to open.spotify.com.
2. Press F12 → Application tab (Storage in Firefox) → Cookies → open.spotify.com.
3. Copy the value of `sp_dc` and paste it in CanvasWall's settings.

Without it, you still get artwork and lyrics.
<img width="800" height="450" alt="example" src="https://github.com/user-attachments/assets/dfce405f-e030-4b90-8b13-f4a135112751" />


**Music videos.** In Settings, paste a free YouTube Data API key (instructions are in the settings window). CanvasWall only accepts videos uploaded by the artist's own channel. Lyric videos, live versions, fan uploads, and videos that can't be embedded are skipped. The free daily limit covers about 100 new songs a day. Videos play muted, and sync can drift by a second or two (adjustable in Settings).

## 🔒 Privacy & Security
- Everything runs on your PC. CanvasWall has no servers and no analytics.
- Your cookie and API key are stored encrypted for your Windows account only, and are sent only to Spotify and Google respectively.
- Lyrics are looked up from LRCLIB using the song title and artist.
- **Never share your `sp_dc` cookie with anyone**, including in screenshots or bug reports.
- ⚠️ **Canvas videos use unofficial access to Spotify**, which Spotify's terms don't allow. It's optional, it may stop working at any time, and you use it at your own risk.

## 🛠️ Troubleshooting
- **Wallpaper is black or not updating:** make sure CanvasWall is running and the CanvasWall wallpaper is selected in Lively.
- **Lyrics too early or late:** adjust the lyrics offset in Settings.
- **Something broke:** check `%APPDATA%\SpotifyWallpaper\log.txt`.

## 🧱 Building From Source (developers)
Requires Python 3.11+ (added to PATH) and Inno Setup 6 (https://jrsoftware.org/inno-setup/downloads).
1. Extract the project files.
2. Open PowerShell in the extracted folder (administrator rights aren't needed).
3. Run:

```
.\build.bat
```

The installer is created in `installer_output`. Only run build scripts from sources you trust.

## 🚧 Coming Soon
- Additional customization settings
- More performance options

## 💚 Support Development
CanvasWall is free to use. If you enjoy it, consider making an optional donation. It helps with bug fixes, improvements, and new features. Thank you!

## ℹ️ Disclaimer
CanvasWall isn't affiliated with or endorsed by Spotify, Google/YouTube, or Lively Wallpaper. Credits: Lively Wallpaper, LRCLIB.

*Made with 💚 for music lovers.*
