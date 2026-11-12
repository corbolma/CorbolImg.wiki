[Italiano](Distribuzione-aziendale) · **English**

# Enterprise deployment

AppImg installs **per user**, without administrator rights. It must therefore run in the user's context (logon script, Intune "User context", etc.), not as SYSTEM.

## Commands
| Operation | Command | Exit code |
|---|---|---|
| Silent install / update | `AppImg-Setup-X.Y.Z.exe /silent` | 0 = ok, 3 = skipped (a newer version is installed), 2 = error |
| Force a downgrade | `AppImg-Setup-X.Y.Z.exe /silent /force` | 0 = ok |
| Silent uninstall | `"%LOCALAPPDATA%\Programs\AppImg\Uninstall.exe" /uninstall /silent` | 0 = ok |

In silent mode:
- *Open with* and *Send to* are turned on at the first install and kept as they are on updates;
- the desktop shortcut is not created (if it already exists, it is kept);
- AppImg is **not** launched at the end.

## Default app
The installer registers AppImg as an available viewer (*Open with*, *Default apps*) but does **not** make it the default: Windows only allows the user to do that. To set it on many PCs use the default associations XML file (group policy *Set a default associations configuration file*, or `Dism /Import-DefaultAppAssociations`) with the ProgID `AppImg.Image`, for example:
```xml
<Association Identifier=".jpg" ProgId="AppImg.Image" ApplicationName="AppImg" />
```

## What gets written
| Item | Path |
|---|---|
| Program | `%LOCALAPPDATA%\Programs\AppImg\AppImg.exe`, `Uninstall.exe` |
| Start menu | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\AppImg.lnk` |
| Send to | `%APPDATA%\Microsoft\Windows\SendTo\AppImg.lnk` (runs `AppImg.exe /convert`) |
| File type | `HKCU\Software\Classes\AppImg.Image`, `HKCU\Software\Classes\Applications\AppImg.exe` |
| Open with | value `AppImg.Image` in `HKCU\Software\Classes\<extension>\OpenWithProgids` |
| Default apps | `HKCU\Software\AppImg\Capabilities`, `HKCU\Software\RegisteredApplications\AppImg` |
| Installed apps | `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\AppImg` |
| Settings | `%APPDATA%\AppImg\settings.txt` (the assistant's API keys are encrypted with DPAPI) |
| Real-ESRGAN (only if used) | `%LOCALAPPDATA%\AppImg\realesrgan` (downloaded the first time the [[AI grid|AI-grid]] is used) |

Uninstalling removes all of these.

## Language
AppImg and the installer follow the Windows language (Italian, English or another included language; otherwise English). To force a language write `lang=it` or `lang=en` in `%APPDATA%\AppImg\settings.txt` before installing: both the installer and the app use it. See [[Languages and translations|Languages-and-translations]].

## Detecting the installed version
```powershell
(Get-Item "$env:LOCALAPPDATA\Programs\AppImg\AppImg.exe").VersionInfo.FileVersion
# or
(Get-ItemProperty HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\AppImg).DisplayVersion
```

## Network
AppImg makes no network traffic, except:
- **updates** (only on request or with the automatic check turned on): HTTPS to `api.github.com`; the installer download comes from `github.com` / `objects.githubusercontent.com`;
- the GPS location **map**: opens OpenStreetMap in the browser, only if the user clicks the link;
- **Real-ESRGAN** (AI grid): one-time download, after confirmation, from `github.com` / `objects.githubusercontent.com`; then it runs locally on the GPU (Vulkan);
- the AI grid **assistant**, only if the user uses it: Claude Code (the installed `claude` program), `api.anthropic.com` or the configured OpenAI-compatible address. It gets the request text and, unless `ai.sendImage=0` is set in `settings.txt`, a reduced view of the grid.

Dictation in the AI grid is Windows voice typing (Win+H): AppImg does not access the microphone; speech recognition follows the Windows settings.

To manage updates centrally leave the automatic check off (the default, `autoUpdate=0` in `settings.txt`) and deploy new versions with `/silent`.

## Codecs
Reading HEIC, WebP, AVIF and RAW needs the Microsoft Store extensions (see [[Supported formats|Supported-formats]]); in a company they can be deployed with Intune or with `winget`.
