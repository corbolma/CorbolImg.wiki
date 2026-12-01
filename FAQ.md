[Italiano](Domande-frequenti) · **English**

# FAQ

### Windows says "Windows protected your PC"
That is SmartScreen: it appears because the installer is **not code-signed** (a signing certificate costs money). Click **More info → Run anyway**.
You can check that the file is the original one by comparing the SHA-256 hash listed in the [release](https://github.com/corbolma/CorbolImg/releases) notes:
```powershell
Get-FileHash .\CorbolImg-Setup-X.Y.Z.exe -Algorithm SHA256
```

### Double-clicking still opens images in Photos
Windows does not let programs make themselves the default. Menu **⋯ → Set as default image viewer...** opens *Settings → Default apps → CorbolImg*: pick CorbolImg for each file type you want (`.jpg`, `.png`, `.heic`...). See [[Installation]].

### CorbolImg does not appear in "Open with"
During setup the **Offer CorbolImg in "Open with" for images** box was unchecked. Run the installer again, check it and click **Reinstall**.

### HEIC (iPhone), WebP, AVIF or RAW photos won't open
The Windows codec is missing. Install the extension listed in [[Supported formats|Supported-formats]] from the Microsoft Store (HEIC needs both *HEIF Image Extensions* and *HEVC Video Extensions*), then reopen CorbolImg.

### There is no WebP or HEIC in the converter
On many PCs the WebP and HEIF codecs can **read** but not **write**. CorbolImg only shows these formats if the encoder is present and works. Use JPEG (photos) or PNG (graphics, transparency) instead.

### I can't find "Send to → CorbolImg" on Windows 11
On Windows 11 *Send to* is in the full menu: right-click → **Show more options** (or **Shift+F10**) → **Send to → CorbolImg**. If it is not there, reinstall CorbolImg with **Add CorbolImg to the File Explorer "Send to" menu** checked.

### The converted file lost the GPS location and camera data
That is intended: CorbolImg does not copy metadata to converted files, so you can share photos without personal information. The original stays intact.

### I converted but can't find the files
With **Save to → Same folder as the original** the files are next to the originals, with the new extension; if a file with the same name already existed, `(1)`, `(2)`... is added. Turn on **Open the folder when done** to see them right away. The **Status** column shows the name of each file created.

### I deleted an image by mistake
**Del** moves the file to the **Recycle Bin**: open it from the desktop and choose *Restore*.

### I pasted an image: where did it go?
An image pasted with **Ctrl+V** from another program is a temporary file in `%LOCALAPPDATA%\CorbolImg\Appunti` and is deleted after 7 days. To keep it, open it and use **Save as** (Ctrl+S). See [[User guide|User-guide]].

### How do I update CorbolImg?
Menu **⋯ → Check for updates**. If there is a new version, CorbolImg downloads the installer from the [Releases](https://github.com/corbolma/CorbolImg/releases) page, checks that its SHA-256 matches the one published in the release notes and runs it: the installer closes CorbolImg, updates it and keeps the settings. With **Check automatically** the check runs once a day and, if there is something new, a notice appears in the window and *Update to CorbolImg X.Y.Z...* appears at the top of the ⋯ menu.

### I used to have AppImg: where did it go?
AppImg was renamed CorbolImg in version 1.4.0. Updating AppImg installs CorbolImg, keeping all settings: see [[Moving from AppImg to CorbolImg|Installation#moving-from-appimg-to-corbolimg]].

### Does CorbolImg send my images anywhere?
No. CorbolImg works on your PC and collects no data. The only connections are: the update check to `api.github.com`, when you ask for it or if you turn on the automatic one; the Real-ESRGAN download from GitHub, once and after you confirm; in the [[AI grid|AI-grid]], the requests to the assistant you chose, which gets the text you write and a reduced view of the grid (this can be turned off); likewise in the [[Create|Create-with-AI]] pad it gets the text, the scene it is drawing and the reduced image. Tile enhancement always happens on your PC. The GPS location link opens OpenStreetMap only if you click it. Dictation (🎤) is Windows' own: CorbolImg does not use the microphone.

### The AI grid says Real-ESRGAN produced no result
Real-ESRGAN uses the graphics card through Vulkan: update your graphics drivers (Intel, AMD or NVIDIA). See [[AI grid|AI-grid#troubleshooting]].

### Can I use the assistant without an API key?
Yes, with **Claude Code** installed and a Claude subscription: it is the default service. Alternatively the Claude API or an OpenAI-compatible service, local ones too (Ollama, LM Studio), with a model that can see images. See [[AI grid|AI-grid#which-assistant]].

### I have two Claude subscriptions on different accounts: can I choose which one to use?
Yes: in **Settings**, under Claude Code, the **Account** row chooses the login. *Add...* creates a second account and opens Claude Code to log in; *Log in again...* redoes the login of the chosen account. The email of the account in use is shown in the list. See [[AI grid|AI-grid#several-claude-code-accounts]].
