[Italiano](Installazione) · **English**

# Installation

## Requirements
- Windows 10 or Windows 11
- .NET Framework 4.x (already part of Windows)
- **No administrator rights needed**

## Install
1. Download `AppImg-Setup-X.Y.Z.exe` from the [Releases](https://github.com/corbolma/AppImg/releases/latest) page.
2. Run it. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway** (see [[FAQ]]).
3. Choose the options:
   - **Offer AppImg in "Open with" for images** (recommended): AppImg appears in the *Open with* menu and in *Settings → Default apps*
   - **Add AppImg to the File Explorer "Send to" menu**: to convert the selected images on the fly
   - **Create a desktop shortcut**
   - **Launch AppImg when finished**
4. Click **Install**.

AppImg is installed in `%LOCALAPPDATA%\Programs\AppImg` and appears in the Start menu.

## Open images with AppImg (double-click)
Windows does not let programs make themselves the default: the choice is yours.

- At the end of setup answer **Yes**: *Settings → Default apps → AppImg* opens, where you pick AppImg for the file types you want (for example `.jpg`, `.png`, `.heic`).
- Or later, from menu **⋯ → Set as default image viewer...**
- Or right-click an image → **Open with → Choose another app → AppImg**, with *Always*.

## Update
The easiest way is menu **⋯ → Check for updates**: AppImg looks for the new version on GitHub, downloads the installer, verifies its SHA-256 fingerprint and runs it.

Alternatively download the new installer and run it. The button tells you what will happen:

| Button | Meaning |
|---|---|
| **Install** | AppImg is not installed |
| **Update** | an older version is installed |
| **Reinstall** | the same version is already installed |
| **Install anyway** | a **newer** version is installed: careful, you will go back |

The installer closes AppImg if it is open, replaces the files and **keeps the settings** and the choices you made (Open with, Send to, desktop shortcut).

## Uninstall
**Settings → Apps → Installed apps → AppImg → Uninstall**.

This removes the program, the shortcuts (Start menu, desktop, Send to), the *Open with* / *Default apps* registration, the settings and Real-ESRGAN, if it was downloaded for the [[AI grid|AI-grid]]. Your images are not touched.
