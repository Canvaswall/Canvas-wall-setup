# 🎵 CanvasWall

**Bring your music to life.**

CanvasWall turns your desktop into a living music experience using animated Spotify Canvas videos, album artwork, and synchronized lyrics.

---

## 📋 Requirements

Before installing CanvasWall, make sure you have all three of the following:

### 1. Lively Wallpaper (GitHub Version)
Download and install Lively Wallpaper from its official GitHub repository.

https://github.com/rocksdanister/lively

### 2. Python 3.11 or Later
Python is required to run CanvasWall.

Download Python here:

https://www.python.org/downloads/

Make sure Python is added to PATH during installation.

### 3. Inno Setup
Inno Setup is required for the build process.

Download it here:

https://jrsoftware.org/inno-setup/downloads

---

## 📦 Installation

Once all three requirements are installed:

1. Download the CanvasWall project files.
2. Extract the ZIP folder anywhere on your computer. The folder can be placed wherever you prefer.
3. Open the extracted folder.
4. Locate `build.bat`.
5. Open PowerShell as Administrator in the extracted folder.
6. Run the following command:

```powershell
.\build.bat
```

7. Wait for the build process to finish.

**Important:** Only run the build script if you trust the source and have reviewed what it does.

---

## 🚀 Launching CanvasWall

After the build process finishes:

1. Return to the extracted CanvasWall folder.
2. Locate the main Python application script.
3. Open the script to launch CanvasWall.
4. A setup window will appear.

### Account Connection

CanvasWall needs Spotify authorization to retrieve supported music information, artwork, Canvas videos, and lyrics.

**Security note:** The public release should use Spotify's official OAuth authorization flow. Never share your private Spotify session cookies or `sp_dc` token with an application or website. (this is a private application that doesn't store data all of it stays with you only)

Complete the secure authorization process when prompted, then save your settings and close the setup window.

---

## 🖥️ Setting Up Your Wallpaper

Once CanvasWall is running:

1. Open CanvasWall. (main.py)
2. The command prompt will provide a webpage URL.
3. Copy the URL.
4. Open Lively Wallpaper.
5. Select the option to add a new wallpaper.
6. Paste the URL into Lively Wallpaper.
7. Apply the wallpaper.

Your CanvasWall webpage should now appear as your live desktop wallpaper.

---

## ⚙️ Application Controls

CanvasWall runs in the Windows system tray.

To access the settings:

1. Find the CanvasWall icon in the system tray (near the Windows clock).
2. Right-click the icon.
3. Use the available settings.

You can currently control:

- **Canvas Videos:** Turn animated Canvas videos on or off.
- **Lyrics:** Turn synchronized lyrics on or off.

### Coming Soon
- Hide/show command panel.
- Additional customization settings.
- More performance options.

---

## 💚 Support Development

CanvasWall is free to use.

If you enjoy CanvasWall and want to support its development, consider making an optional donation.

Your support helps with bug fixes, improvements, and future features.

Thank you for supporting CanvasWall!

---

**Made with 💚 for music lovers.**
