[Italiano](Formati-supportati) · **English**

# Supported formats

CorbolImg uses the **Windows codecs** (WIC): it reads everything Windows can decode. Some formats are built in, others are added with free Microsoft Store extensions.

## Formats it reads

| Format | Extensions | What you need |
|---|---|---|
| JPEG | `.jpg` `.jpeg` `.jpe` `.jfif` | built into Windows |
| PNG | `.png` | built in |
| GIF (animated too) | `.gif` | built in |
| BMP | `.bmp` `.dib` | built in |
| TIFF | `.tif` `.tiff` | built in |
| Icons | `.ico` | built in |
| JPEG XR | `.jxr` `.wdp` `.hdp` | built in |
| **HEIC / HEIF** (iPhone photos) | `.heic` `.heif` | *HEIF Image Extensions* + *HEVC Video Extensions* |
| **WebP** | `.webp` | *WebP Image Extensions* (often already present) |
| **AVIF** | `.avif` | *AV1 Video Extension* |
| **JPEG XL** | `.jxl` | *JPEG XL* extension (recent Windows 11) |
| Camera **RAW** | `.dng` `.cr2` `.cr3` `.nef` `.nrw` `.arw` `.srf` `.sr2` `.orf` `.rw2` `.raf` `.pef` `.srw` `.erf` `.kdc` `.mrw` `.3fr` `.rwl` `.iiq` | *Raw Image Extension* |

Install the extensions from the **Microsoft Store** by searching for their name. After installing them, close and reopen CorbolImg.
A format not listed here opens too, if a WIC codec that supports it is installed on the PC.

## Formats it saves

| Format | Adjustable quality | Transparency | Notes |
|---|---|---|---|
| PNG | – | yes | lossless |
| JPEG | yes | no (white background) | the most compatible for photos |
| WebP | – | yes | only if the WebP encoder is installed |
| HEIC | – | no (white background) | only if the HEIF encoder is installed |
| TIFF | – | yes | lossless |
| BMP | – | no (white background) | uncompressed, large files |
| GIF | – | yes | up to 256 colours |
| JPEG XR | yes | yes | |
| ICO | – | yes | icon with sizes from 16 to 256 px |
| PDF | yes | no (white background) | one single-page PDF per image |

**WebP** and **HEIC** appear in the *Convert to* list only if CorbolImg checks that the encoder is installed and works: on many PCs they are available for reading only.

Metadata (EXIF, GPS) is not copied to saved files. See also [[Converter]].
