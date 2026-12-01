[Italiano](Crea-con-IA) · **English**

# Create with AI

*Since CorbolImg 1.11.0.*

The **Create** pad makes an image **from scratch**: you describe it to the **assistant**, it draws it and you fix it in words, one step at a time. To enhance or retouch an image you already have, use the [[AI grid|AI-grid]] instead.

Open it from the viewer with the **Create** button, with **Ctrl+N** or from the right-click menu (**Create an image with AI...**). The empty window, with no image open, mentions it too.

## How it works
The assistant does not output pixels: it **draws by describing the scene**, that is the canvas and a list of items (rectangles, circles, curves, polygons, stars, text) with colors, gradients, transparency, blur, shadows and rotation. CorbolImg renders it on your PC, shows it to you and sends it back to the assistant with the next request, together with the reduced image, so the assistant **sees the result** and can fix it.

It is great for **posters, logos, icons, greeting cards, covers, banners, backgrounds, diagrams and illustrations** in a flat or layered style. **Realistic photos** are not possible: the assistant says so and offers a stylized version.

## What to ask
Type or dictate (**Dictate** button) in your own words. To start:
- *"a portrait poster with mountains at sunset in a minimal style and the title DOLOMITES"*
- *"a logo for an ice cream shop called North Pole, blue and white"*
- *"a square greeting card that says Merry Christmas with snowflakes"*
- *"a YouTube thumbnail 1280×720 with the title Quick recipes"*

To fix it:
- *"bigger and lower sun"*, *"move the boat to the left"*, *"remove the clouds"*
- *"warmer colors"*, *"background fading from blue to purple"*, *"add a shadow to the text"*
- *"bigger bold text, Georgia font"*, *"undo the last change"*

When you are done: *"save as PNG"*, *"save as SVG"*, *"open it in the AI grid"*.

The **Commands** link (or typing **?**) shows these examples in the assistant panel.

## The top bar
| Command | What it does |
|---|---|
| **New** | starts over with an empty canvas of the same size (can be undone) |
| **Undo** · **Redo** | Ctrl+Z · Ctrl+Y. Everything an assistant answer does is undone in one step |
| **Canvas** | width × height in pixels, 16 to 6000. Changing it does not move the items |
| **Sizes** | Full HD landscape and portrait (stories), square and 4:5 posts, link preview, X header, icon, A4 at 300 dpi, 4K |
| **AI grid** | saves the image as PNG in the *Pictures* folder and opens it in the [[AI grid|AI-grid]] |
| **Save...** | PNG, JPEG, WebP or **SVG** (Ctrl+S) |

## Saving
- **PNG** and **WebP** keep transparency (background "none"); in **JPEG** transparent parts become white.
- **SVG** is vector: it scales up without losing quality and opens in browsers, Inkscape, Illustrator... Text is saved as outlines, so it looks the same even where that font is missing.
- When the assistant saves, the file goes to the **Pictures** folder, named after the image title or *Creation* plus date and time, without overwriting anything.

The last image you were working on is **picked up** the next time you open the pad; **New** starts over.

## Assistant and privacy
It is the same assistant as the AI grid, with the same buttons below the request (**Dictate**, **Recent**, **New chat**, **Ask**/**Stop**, see [[Buttons below the request|AI-grid#buttons-below-the-request]]) and the same **Settings**: Claude Code (default), the Claude API or an OpenAI-compatible service. See [[Which assistant|AI-grid#which-assistant]].

The assistant gets the text you write, the description of the scene it is drawing and, if you leave image sending on in the settings, the reduced image (1280 pixels at most). Rendering happens on your PC.

## Keys
| Key | Action |
|---|---|
| Enter · Shift+Enter | send the request · new line |
| ↑ · ↓ in the request | previous questions |
| Ctrl+Z · Ctrl+Y | undo · redo |
| Ctrl+S | save |
| Esc | stop the assistant |
| Ctrl+W | close |
