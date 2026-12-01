[Italiano](Griglia-IA) · **English**

# AI grid

*Since CorbolImg 1.2.0; dictation since 1.3.0.*

The **AI grid** divides the image like a chessboard and lets you **enhance with artificial intelligence** one tile at a time, save it on its own or **zoom** into it by dividing it again. You can do it with the buttons or by asking the **assistant** in plain words.

> 🔍 **Like in *Blade Runner*:** *"Zoom into B3. Enhance. Track right. Enhance again. Give me a hard copy."* You can say it just like that, by voice too: see [[Like in Blade Runner|AI-grid#like-in-blade-runner]].

![The AI grid: the assistant divided the photo 3×3, enhanced the helmet tile with AI and zoomed into it](https://raw.githubusercontent.com/corbolma/CorbolImg/main/docs/griglia.jpg)
*Request to the assistant: "zoom with AI on the helmet visor, there's a reflection" (Italian interface). Photo: NASA, Apollo 11 (AS11-40-5903), public domain.*

Open it from the viewer with the **AI grid** button, the **G** key or the right-click menu (**AI grid...**). It works on the image shown, with the rotation already applied. It does not work with animated GIFs.

## The chessboard
**Columns** are letters (A, B, C... left to right) and **rows** are numbers (1, 2, 3... top to bottom): every tile has a name, like in Battleship. **A1** is top left.

Choose **Columns** and **Rows** at the top right: up to 26 columns and 50 rows, 8 × 8 to start with. Changing the grid discards the tiles already enhanced on that board (CorbolImg asks for confirmation).

Click a tile to select it: its name, size in pixels and a preview appear on the right. Enhanced tiles carry an orange **AI** label.

## Enhance with AI
The **Enhance with AI** button (**E** key) enlarges the selected tile with [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN), a neural network that **reconstructs detail** (edges, textures, lettering) instead of just stretching pixels.

| Model | When to use it |
|---|---|
| **Photo (more detail)** | photographs; the most accurate |
| **Drawings and graphics** | illustrations, comics, anime, logos, screenshots |
| **Fast** | when you need a quick result or the PC is slow |

**Enlargement**: ×2, ×3 or ×4. The result can be at most 80 megapixels: for a large tile choose ×2, or subdivide it and enhance the smaller tiles.

Real-ESRGAN runs **on your PC** and uses the graphics card through Vulkan: integrated Intel and AMD graphics with up-to-date drivers work too. Images never leave the computer. A tile of a few hundred pixels takes a few seconds; **Cancel** (or Esc) stops it.

### First use
Real-ESRGAN is not included in the installer. On the first enhancement CorbolImg asks for permission and downloads it from the **official GitHub release** (about 45 MB, once). It checks the file's SHA-256, keeps only the program and the models and puts them in `%LOCALAPPDATA%\CorbolImg\realesrgan`. Uninstalling CorbolImg removes it.

## Save tile
**Save tile...** (Ctrl+S) saves only the selected tile: the **enhanced version** if there is one, otherwise the original. The suggested name tells where it comes from:

| Name | Meaning |
|---|---|
| `photo_F3.png` | tile F3, not enhanced |
| `photo_F3_x4.png` | tile F3 enhanced ×4 |
| `photo_F3-B2_x2.png` | tile B2 inside F3, enhanced ×2 |

Formats: the same as *Save as* (see [[Supported formats|Supported-formats]]).

## Subdivide tile (zoom)
**Subdivide tile**, **double-click** or **Enter** open the tile as a **new chessboard** with the same grid: if the tile was enhanced you work on the enhanced version, so every level adds detail. You can keep going as far as you like: F3 → B2 → C1...

The top bar shows where you are, for example **F3 › B2 (AI ×4) · 1760×1760**. **Back** (Backspace) returns to the previous level, **Whole image** to the first.

## The assistant
In the **Assistant** panel write what you want to do and press **Enter** or **Ask**. The assistant looks at the chessboard, decides the steps and has CorbolImg carry them out. For example:

- *enhance F3 and save it as JPEG*
- *divide into 4×4 and zoom with AI on B2*
- *find the number plate and make it readable*
- *zoom on the eye, then divide that tile into 3×3 and save the middle one*
- *go back to the whole image and save D5 without enhancing it*

The panel shows the reply and the actions carried out (▸ Enhance C2 ×2, ▸ Subdivide C2, ▸ Saved: ...). On the next request the assistant knows how it went, so you can carry on in plain words: *now do the same with D4*. **Stop** interrupts it.

Tiles saved by the assistant go to the **folder of the original image** (if it cannot write there, to *Pictures*), with a new name that never overwrites anything.

### Commands to zoom in and enhance a tile
The **Commands** link next to *Settings* (or typing **?**, *help* or *commands* in the box) lists in the assistant panel what you can ask, without calling the AI. You don't need the exact words: the assistant understands your own phrasing too.

| Ask | What happens |
|---|---|
| *zoom into C4* | opens the tile, which becomes a new board you can divide again |
| *enhance C4* (*×2*, *×3*, *×4*, *with the drawing model*) | Real-ESRGAN enlarges it and rebuilds the detail |
| *zoom with AI into C4* | enhances it and then opens it, to go even deeper |
| *divide into 4×4*, *2×2 grid* | changes the board of the current level |
| *find the plate and make it readable*, *zoom on the face* | if the assistant sees the image, it picks the tiles itself |
| *sharpen*, *remove the noise*, *auto levels* | edits for dull, blurry or grainy photos |
| *go back*, *whole image*, *save C4 as PNG* | moves between levels and saves |

### Like in Blade Runner
In the film **Blade Runner** (Ridley Scott, 1982) Rick Deckard examines a photograph with the **Esper** machine by giving spoken orders: he zooms in, moves around, zooms in again, until he finds what he is looking for in a reflection and asks for a hard copy. In the AI grid you can do the same, by voice too with [dictation](#dictating-the-request):

| Say | What happens |
|---|---|
| *enhance* | enhances the selected tile and goes into it |
| *track right* (left, up and down too) | moves to the next tile |
| *center in on the window* | selects the tile with what you name |
| *pull back* | back to the previous level |
| *stop* | the assistant stops |
| *give me a hard copy* | saves the tile |

Try: *"Zoom into B3. Enhance. Track right. Enhance again. Stop. Give me a hard copy."* Deckard's numbers work too (*enhance 224 to 176*): the assistant keeps going from the selected tile.

Unlike in the film, the AI rebuilds **plausible** detail but cannot reveal what is not in the photo: an unreadable plate is still a guess after enhancing.

### Dictating the request
The **Dictate** button below the request opens **Windows voice typing** (the same as Win+H): speak, the text appears in the box, then press **Ask**. Pressing **Win+H** while typing in the box works too.

### Buttons below the request
*Since CorbolImg 1.11.1, as in CorbolPrompt.*

| Button | What it does |
|---|---|
| **Dictate** | Windows voice typing (Win+H) |
| **Recent** | the last questions asked (in the [[Create|Create-with-AI]] pad too), to pick up with a click; at the bottom *Clear the question history*. **↑/↓** in the box browse the same questions |
| **New chat** | the assistant forgets the conversation; the chessboard and the enhanced tiles stay |
| **Ask** · **Stop** | sends the request; while the assistant works it becomes *Stop* |

While you wait for the answer, **Writing… 12 s · Claude Code** appears above the box; when the answer arrives and CorbolImg runs the actions (for example a Real-ESRGAN enhancement) it becomes **Working…**.

Recognition is done by Windows, not by CorbolImg, which does not access the microphone. If Windows says voice typing is not available, turn on *Settings → Privacy & security → Speech → **Online speech recognition***.

### Which assistant
Choose it with **Settings** in the Assistant panel.

| Service | What you need |
|---|---|
| **Claude Code** (default) | [Claude Code](https://claude.com/claude-code) installed and a Claude subscription; no key. You can pick the model (opus, sonnet, haiku) or leave the default |
| **Claude** (Anthropic API) | an API key from the [Anthropic console](https://console.anthropic.com/) |
| **OpenAI-compatible** | address, key and name of a model **that can see images**: OpenAI, OpenRouter, or Ollama or LM Studio on your PC |

Keys are stored in `settings.txt`, encrypted with Windows DPAPI: only your user on this PC can read them.

#### Several Claude Code accounts
If you have two subscriptions on two different accounts, the **Account** row below the model chooses which login Claude Code runs with in CorbolImg (since version 1.8.0):
- **Default**: the account you logged in with in Claude Code, the same as in the terminal;
- **Add...**: type a name (e.g. `work`); CorbolImg creates the folder `%USERPROFILE%\.claude-work` and opens Claude Code in a window: log in with the other account and close the window. When you reopen the list the email appears;
- **Log in again...**: reopens Claude Code on the chosen account to log in again or switch user (type `/login`). If the browser signs in with the wrong account, sign out of claude.ai or open the link in a private window.

Each account is a Claude Code configuration folder (`CLAUDE_CONFIG_DIR` variable, set only for CorbolImg's `claude -p`): the folders are shared with the other Corbol apps and each app remembers its own choice. The email of the account in use is shown in the *Account* menu, in the service description in the Assistant pane and in the "is thinking..." line; if you are not logged in it says "not logged in". The email is not sent to the assistant.

### What the assistant receives
- the text you write;
- the current situation: file name, level, grid, selected tile, tiles already enhanced, outcome of the previous actions;
- if **Show the assistant the grid** is on (it is by default), a **reduced** image (at most 1280 pixels) with the grid and tile names, to find what you describe. Without it, the assistant only understands tile names (*enhance F3*).

The original image and the enhanced tiles are **never** sent: enhancement always happens on your PC.

## AI grid keys
| Key | Action |
|---|---|
| ← → ↑ ↓ | move the selection |
| Enter · double-click | subdivide the tile (zoom) |
| Backspace | back |
| E | enhance with AI |
| Ctrl+S | save tile |
| Win+H · Dictate | dictate the request to the assistant |
| ↑ · ↓ in the request | previous questions |
| Esc | cancel the operation in progress |
| Ctrl+W | close the window |

## Troubleshooting
**Real-ESRGAN produced no result**: you need a graphics card with **Vulkan** drivers. Update the graphics drivers (Intel, AMD or NVIDIA) from Windows Update or the manufacturer's site.

**Tile too large**: the result would exceed 80 megapixels. Choose a smaller enlargement, increase columns and rows, or subdivide the tile.

**Claude Code closed without replying**: open a terminal, type `claude` and log in; then try again. If you use an account other than the default one, press *Log in again...* in Settings.

**The Real-ESRGAN download fails**: it needs access to `github.com` and `objects.githubusercontent.com`. Alternatively download [realesrgan-ncnn-vulkan-20220424-windows.zip](https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.2.5.0) manually and extract `realesrgan-ncnn-vulkan.exe`, the DLLs and the `models` folder into `%LOCALAPPDATA%\CorbolImg\realesrgan`.
