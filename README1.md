# Nilesoft Shell — Custom Background Image Mod

A custom build of [Nilesoft Shell](https://github.com) that adds support for rendering custom background images (`.png`, `.jpg`, `.bmp`) directly inside the Windows 11/10 context menu using GDI+ with rounded corners and automatic aspect-ratio scaling (`Cover`).

## Preview

![Context Menu Preview](screenshots/preview.png)

## Features
- **Custom Background Image:** Set any local image as your context menu background via `theme.nss`.
- **Rounded Corners & Cover Scaling:** Automatically clips the image to match `border.radius` and scales without stretching.

## How to Use

1. Download the pre-compiled **`shell.dll`** from the [Releases](../../releases) page.
2. Unregister your existing Nilesoft Shell and restart `explorer.exe`:
   ```cmd
   shell.exe -unregister
   taskkill /f /im explorer.exe
   ```
3. Replace the original `shell.dll` in your Nilesoft Shell installation folder with the downloaded one, then register again:
   ```cmd
   shell.exe -register
   start explorer.exe
   ```
4. Open `imports/theme.nss` and add the `image` property inside `background` (use double backslashes `\\` for paths):
   ```nss
   theme
   {
       name="modern"
       dark=true
       background
       {
           color=#000000
           opacity=0
           effect=2
           image="C:\(\path\to\your_image.\)png"
       }
   }
   ```
5. Hold **Ctrl + Right-Click** on the desktop to reload the theme.

## Credits
Based on the original [Nilesoft Shell](https://github.com) by **moudey**.
