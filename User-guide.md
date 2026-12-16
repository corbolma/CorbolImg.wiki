[Italiano](Guida-utente) · **English**

# User guide

CorbolImg opens as a **viewer**: double-click an image (if you chose it as the default app), use *Open with*, drag a file onto the window, use **Open** (Ctrl+O) or paste an image from the clipboard (Ctrl+V).

## Browsing images
When you open an image, CorbolImg also loads the others in the same folder:

- **← →** arrows, **Page Up / Page Down**, **Space**, the **mouse side buttons** or the arrows that appear at the sides of the window
- **Home / End** for the first and last one
- the bottom bar shows the position (e.g. *2 / 6*), dimensions, file size, format and zoom

Nearby images are prepared in advance, so switching is instant.

## Zoom and panning
- mouse **wheel**: zoom around the pointer
- **+ / −**: zoom; **0**: fit to window; **1**: actual size (100%)
- **double-click**: switches between *fit* and 100%
- **drag** with the mouse to move around images larger than the window

## Rotation, full screen, slideshow
- **R** rotates right, **Shift+R** left. Rotation is for viewing: to save the image rotated use **Save as** (see [[Converter]]).
- **F11** or **F**: full screen; **Esc** to exit
- **F5**: full-screen slideshow, one image every 4 seconds

Phone photos are shown upright according to their EXIF orientation, animated GIFs play and transparency is shown on a checkerboard.

## Information panel
Open and close it with **I** or the ⓘ button. It shows:

- name, folder (click to open it in File Explorer), format, dimensions in pixels and megapixels, file size, modification date
- if present in the metadata: **date taken**, **camera**, **exposure** (aperture, shutter, ISO, focal length), software
- **GPS location**, with a link that opens the map on OpenStreetMap

## Keys
| Key | Action | Key | Action |
|---|---|---|---|
| ← → · PgUp PgDn · Space | previous / next image | Ctrl+O | open |
| Home · End | first / last | Ctrl+S | save as |
| + − · wheel | zoom | Ctrl+E | convert |
| 0 · 1 | fit · actual size | Ctrl+C | copy |
| R · Shift+R | rotate right / left | Del | move to Recycle Bin |
| F11 · F · Esc | full screen | I | information |
| F5 | slideshow | Ctrl+W | close |
| G | [[AI grid|AI-grid]] | Ctrl+V | paste |
| Ctrl+N | [[Create with AI|Create-with-AI]] | Ctrl+M | [[edit with AI|Create-with-AI#editing-a-photo]] |
| Ctrl+P | print | | |

**Ctrl+C** copies the image to the clipboard: you can paste it into another program or, as a file, into File Explorer. **Del** moves the file to the **Recycle Bin**, where it can be restored.

## Printing
The **printer** button in the top bar, **Ctrl+P**, **⋯ → Print...** or right click → *Print...* print the image shown, including unsaved rotations. First you choose the printer in the Windows dialog (also *Microsoft Print to PDF* to make a PDF).
- The page is **landscape or portrait like the image**, with a half-inch margin, and the image is **centered**.
- It prints at the **actual size** given by the file (its DPI) if it fits; if it is larger it is **shrunk to fill the page**. Small images are not enlarged, so they don't get blurry.

## Pasting from the clipboard
**Ctrl+V** (or **Paste** in the ⋯ menu and the right-click menu) opens what you copied:
- an **image copied in a program**: a screenshot (Win+Shift+S), an image copied from the browser, Paint, Word...;
- **files copied** in File Explorer (Ctrl+C): they open as if you had chosen them with Open.

The pasted image opens as a **temporary file** (PNG, keeping any transparency). To keep it use **Save as** (Ctrl+S), which suggests the *Pictures* folder; you can also convert it or open it in the [[AI grid|AI-grid]]. Pasted images you don't save are **deleted after 7 days**. If you paste more than one, ← → moves between them.

**Right-clicking** the image opens a menu with Save as, Convert, AI grid, Edit with AI, Create an image with AI, Copy, Paste, Print, Show in File Explorer, Rotate, Move to Recycle Bin, Information and Full screen.

## ⋯ menu
The menu stays open while you move the mouse: it closes when you choose an item, click **⋯** again or elsewhere, press **Esc** or switch to another application. The same goes for the **Convert** and **Create** menus.

| Item | What it does |
|---|---|
| **Show in File Explorer** | opens the folder with the file selected |
| **Copy** | same as Ctrl+C |
| **Paste** | same as Ctrl+V |
| **Print...** | same as Ctrl+P; see [Printing](#printing) |
| **Slideshow** | same as F5 |
| **Set as default image viewer...** | opens *Settings → Default apps → CorbolImg* |
| **Lingua / Language** | automatic (Windows language), Italian, English or another included language |
| **Welcome tour...** | the first-start tour: viewer, converter, the *Blade Runner*-style AI grid, Create and Edit with AI |
| **Guide (wiki)** | opens this wiki, in the app language |
| **Check for updates** | looks for a new version on GitHub; see [[Installation]] |
| **Check automatically (once a day)** | off by default |
| **Project page (GitHub)** | opens the project site |
| **About CorbolImg** | version, author, license |

## Settings
CorbolImg remembers window sizes, whether the information panel is open, the language and your last converter choices. They are saved in `%APPDATA%\CorbolImg\settings.txt`.

## Memory (all Corbol apps)
*Since 1.15.1.* In the assistant settings the box **Remember the answers and reuse them without asking the AI again** turns the memory on or off. There is one switch for all the apps and services, and it is on at first.

For now only **CorbolPrompt**'s Lisp tab uses it, with `(know "question")`: CorbolImg neither saves nor reuses answers. The answers stay on this PC, in readable files (`%LOCALAPPDATA%\Corbol\brain`); recognized passwords and keys are not saved. Turning it off deletes nothing. See [the memory](https://github.com/corbolma/CorbolPrompt/wiki/Lisp-guide#the-memory) in CorbolPrompt's wiki.
