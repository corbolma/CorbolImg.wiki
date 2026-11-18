[Italiano](Convertitore) · **English**

# Converter

CorbolImg converts images in two ways.

## Save as (a single image)
**Ctrl+S** or the **Save as** button saves the open image in another format, **with the rotation applied**. You pick the format from the file type in the save dialog.

## Convert (several images at once)
**Ctrl+E** or the **Convert** button opens the converter window. From the arrow next to the button you can choose:

- **Convert this image...**
- **Convert all images in the folder...**
- **Open the converter** (empty)

From **File Explorer**: select the images → right-click → **Send to → CorbolImg** (on Windows 11: *Show more options → Send to*). The converter opens with the selected files already in it.

In the window you can add more images with **+ Images**, **+ Folder**, by dragging them in or by pasting them with **Ctrl+V** (files copied in File Explorer, or an image copied from another program: files converted from a pasted image go to *Pictures* unless you choose another folder); **Remove** and **Clear list** take entries out.

![The converter](https://raw.githubusercontent.com/corbolma/CorbolImg/main/docs/convertitore.png)
*The converter (Italian interface).*

### Options
| Option | Meaning |
|---|---|
| **Convert to** | output format (see [[Supported formats|Supported-formats]]) |
| **Quality** | for JPEG, JPEG XR and PDF: lower = smaller files |
| **Dimensions** | leave the images as they are or shrink them: see [Downscaling](#downscaling) |
| **Save to** | in the same folder as the original, or in a folder of your choice |
| **Overwrite existing files** | if off and the file already exists, `photo (1).jpg`, `photo (2).jpg`... is created |
| **Open the folder when done** | opens File Explorer on the destination folder |

### Downscaling
The **Dimensions** menu offers four choices:

| Choice | What it does | Example with a 4032 × 3024 photo |
|---|---|---|
| **Original size** | no downscaling | 4032 × 3024 |
| **Shrink the long side to** *N* px | the longer side does not exceed *N* | 2048 → 2048 × 1536 |
| **Shrink to fit within** *W* × *H* px | the image fits a box *W* wide and *H* high | 1920 × 1080 → 1440 × 1080 |
| **Shrink by percentage to** *N* % | both sides are multiplied by *N* % (1 to 99) | 50% → 2016 × 1512 |

With **Shrink to fit within** the **Keep aspect ratio** box appears (on by default):

- **checked**: width and height are linked. Changing one side changes the other too, with the proportions of the selected image (or the first in the list), and each image fits the box **without being distorted**;
- **unchecked**: the two fields are independent and the image is resized to **exactly** that width and height, even if it gets distorted.

In every mode smaller images are **never enlarged**. Below the preview you see the final size of the selected image (e.g. *Shrunk to 1440 × 1080 px*). Each mode remembers its own values.

### Estimated size
While you change format, quality or downscaling, the **Estimated** column shows how big each converted file will be, and at the bottom the **estimated total** appears next to the current one (e.g. *≈ 711 KB, now 6.4 MB, −89%*). Below the preview there is also the comparison for the selected image.

The estimate is not a formula: CorbolImg **actually encodes** each image in memory with the chosen settings, so the value matches the file you will get.

### During and after the conversion
The **Status** column shows, for each file, the name and size of the file created, or the error. At the bottom you see the number of images converted and the time taken.

## Good to know
- **The original is never modified.** *Overwrite* only concerns an already existing destination file, never the source.
- **Transparency** is kept in the formats that support it (PNG, WebP, TIFF, GIF, JPEG XR, ICO); in the others it becomes white.
- **Metadata** (EXIF, GPS location, camera) is **not** copied to converted files: handy for sharing photos without the location.
- **ICO** creates an icon with several sizes, from 16 to 256 px (non-square images are centred).
- **PDF** creates one single-page PDF **per image** (not a single document).
- For **animated GIFs** and multi-page TIFFs the first frame is converted.
