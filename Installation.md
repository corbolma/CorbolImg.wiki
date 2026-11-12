[Italiano](Installazione) · **English**

# Installation

## Requirements
- Windows 10 or Windows 11
- .NET Framework 4.x (already part of Windows)
- **No administrator rights needed**

## Install
1. Download `CorbolImg-Setup-X.Y.Z.exe` from the [Releases](https://github.com/corbolma/CorbolImg/releases/latest) page.
2. Run it. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway** (see [[FAQ]]).
3. Choose the options:
   - **Offer CorbolImg in "Open with" for images** (recommended): CorbolImg appears in the *Open with* menu and in *Settings → Default apps*
   - **Add CorbolImg to the File Explorer "Send to" menu**: to convert the selected images on the fly
   - **Create a desktop shortcut**
   - **Launch CorbolImg when finished**
4. Click **Install**.

CorbolImg is installed in `%LOCALAPPDATA%\Programs\CorbolImg` and appears in the Start menu.

## Open images with CorbolImg (double-click)
Windows does not let programs make themselves the default: the choice is yours.

- At the end of setup answer **Yes**: *Settings → Default apps → CorbolImg* opens, where you pick CorbolImg for the file types you want (for example `.jpg`, `.png`, `.heic`).
- Or later, from menu **⋯ → Set as default image viewer...**
- Or right-click an image → **Open with → Choose another app → CorbolImg**, with *Always*.

## Update
The easiest way is menu **⋯ → Check for updates**: CorbolImg looks for the new version on GitHub, downloads the installer, verifies its SHA-256 fingerprint and runs it.

Alternatively download the new installer and run it. The button tells you what will happen:

| Button | Meaning |
|---|---|
| **Install** | CorbolImg is not installed |
| **Update** | an older version is installed |
| **Reinstall** | the same version is already installed |
| **Install anyway** | a **newer** version is installed: careful, you will go back |

The installer closes CorbolImg if it is open, replaces the files and **keeps the settings** and the choices you made (Open with, Send to, desktop shortcut).

## Moving from AppImg to CorbolImg
Up to version 1.3.0 the app was called **AppImg**. To move to the new name just update as usual (from the AppImg menu, or by running the CorbolImg installer). The installer:
- closes AppImg and moves settings and the downloaded Real-ESRGAN to the new folders (`%APPDATA%\CorbolImg`, `%LOCALAPPDATA%\CorbolImg`);
- removes the old installation: program folder, shortcuts, *Send to → AppImg*, entry in *Installed apps*;
- keeps your choices: *Send to*, registration as a viewer (*Open with*, *Default apps*), desktop shortcut;
- if you had chosen AppImg as the default app for images, that choice stays and opens CorbolImg;
- makes the icon pinned to the taskbar open CorbolImg.

The assistant's API keys stay valid. If the pinned icon still shows the name AppImg, unpin it and pin CorbolImg again from the Start menu.

## Uninstall
**Settings → Apps → Installed apps → CorbolImg → Uninstall**.

This removes the program, the shortcuts (Start menu, desktop, Send to), the *Open with* / *Default apps* registration, the settings and Real-ESRGAN, if it was downloaded for the [[AI grid|AI-grid]]. Your images are not touched.
