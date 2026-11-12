[Italiano](Compilare-e-rilasciare) · **English**

# Building and releasing

You need neither Visual Studio nor the .NET SDK: the build uses the .NET Framework 4.x C# compiler that ships with Windows (`csc.exe`). The code is therefore **C# 5** (no `$"..."`, `?.`, expression-bodied members, `nameof`). Images are read and written with WIC through WPF (`PresentationCore`, `WindowsBase`); the interface is WinForms.

## Files
| File | Contents |
|---|---|
| `CorbolImg.cs` | startup, settings, update check, About window |
| `Viewer.cs` | the viewer |
| `Converter.cs` | the converter window |
| `Grid.cs` | the AI grid: chessboard, tiles, zoom, running the assistant's actions, dictation |
| `Ai.cs` | assistant: Claude Code, Claude API, OpenAI-compatible, settings and keys (DPAPI) |
| `Esrgan.cs` | download (with SHA-256) and execution of Real-ESRGAN ncnn-vulkan |
| `Imaging.cs` | reading/writing images (WIC), EXIF metadata, ICO and PDF |
| `Setup.cs` | the installer, which carries `CorbolImg.exe` as a resource |
| `Version.cs` | version, author and repository address, shared by app and installer |
| `OldApp.cs` | move from the former name (AppImg): moves the data and removes the old installation |
| `Lang.cs` | interface language (`L.T`, `L.F`), shared by app and installer |
| `lang\*.txt` | translations into other languages, embedded automatically by the build; see [[Languages and translations|Languages-and-translations]] |
| `lang-check.ps1` | regenerates `lang\_template.txt` and checks the translations |
| `make-icon.ps1` | generates `corbolimg.ico` and `icon-preview.png` |
| `build.bat` | builds `CorbolImg.exe` |
| `build-installer.bat` | builds app + installer into `dist\CorbolImg-Setup-X.Y.Z.exe` |
| `bump-version.ps1` | updates the version in `Version.cs` |

## Build
```bat
build.bat
build-installer.bat
```
Close CorbolImg before building, otherwise the exe is locked.

`build.bat` only builds `CorbolImg.exe` (for development). `build-installer.bat` optionally bumps the version, runs `build.bat` and then builds the installer, which embeds `CorbolImg.exe`.

Every visible text is written with `L.T("italiano", "english")` (or `L.F(...)` with `{0}` placeholders); after adding or changing texts, run `lang-check.ps1`.

## New version
```bat
build-installer.bat patch     :: 1.0.0 -> 1.0.1
build-installer.bat minor     :: 1.0.0 -> 1.1.0
build-installer.bat 2.0.0     :: explicit version
```

## Publishing a release
```bat
git commit -am "CorbolImg 1.0.1: ..."
git tag v1.0.1
git push --follow-tags
gh release create v1.0.1 dist\CorbolImg-Setup-1.0.1.exe --title "CorbolImg 1.0.1" --notes-file notes.md
```

The release notes **must** contain the line with the installer fingerprint, which the update check uses to verify the download:
```
SHA-256: `<lowercase hash>`
```
Compute the hash with `(Get-FileHash dist\CorbolImg-Setup-1.0.1.exe).Hash.ToLower()`. Without this line, or with a different hash, updating from the app is refused.

## App command line
| Argument | Effect |
|---|---|
| *(none)* | opens the empty viewer |
| `file` or `folder` | opens the viewer on that image and browses the others in the folder |
| `file1 file2 ...` | opens the viewer with only the given images (folders are expanded) |
| `/convert [files or folders ...]` | opens the converter with the given files (used by *Send to*) |

## Installer command line
| Argument | Effect |
|---|---|
| `/silent` | install or update without windows |
| `/silent /force` | allows going back to an older version |
| `/uninstall [/silent]` | uninstall (used with `Uninstall.exe`) |

See also [[Enterprise deployment|Enterprise-deployment]].

## Statistics
The `.github/workflows/stats.yml` workflow saves the release download counters to the `stats` branch every night; with the `TRAFFIC_TOKEN` secret (a token with *Administration: read* permission on the repository) it also saves views and clones.
