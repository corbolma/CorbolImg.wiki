**Italiano** · [English](Supported-formats)

# Formati supportati

CorbolImg usa i **codec di Windows** (WIC): legge tutto quello che Windows sa decodificare. Alcuni formati sono già inclusi, altri si aggiungono con estensioni gratuite del Microsoft Store.

## Formati letti

| Formato | Estensioni | Cosa serve |
|---|---|---|
| JPEG | `.jpg` `.jpeg` `.jpe` `.jfif` | incluso in Windows |
| PNG | `.png` | incluso |
| GIF (anche animate) | `.gif` | incluso |
| BMP | `.bmp` `.dib` | incluso |
| TIFF | `.tif` `.tiff` | incluso |
| Icone | `.ico` | incluso |
| JPEG XR | `.jxr` `.wdp` `.hdp` | incluso |
| **HEIC / HEIF** (foto di iPhone) | `.heic` `.heif` | *Estensioni immagine HEIF* + *Estensioni video HEVC* |
| **WebP** | `.webp` | *Estensioni immagine WebP* (spesso già presente) |
| **AVIF** | `.avif` | *Estensione video AV1* |
| **JPEG XL** | `.jxl` | estensione *JPEG XL* (Windows 11 recenti) |
| **RAW** delle fotocamere | `.dng` `.cr2` `.cr3` `.nef` `.nrw` `.arw` `.srf` `.sr2` `.orf` `.rw2` `.raf` `.pef` `.srw` `.erf` `.kdc` `.mrw` `.3fr` `.rwl` `.iiq` | *Raw Image Extension* |

Le estensioni si installano dal **Microsoft Store** cercandone il nome. Dopo averle installate, chiudi e riapri CorbolImg.
Anche un formato non elencato si apre, se sul PC è installato un codec WIC che lo supporta.

## Formati salvati

| Formato | Qualità regolabile | Trasparenza | Note |
|---|---|---|---|
| PNG | – | sì | senza perdita |
| JPEG | sì | no (fondo bianco) | il più compatibile per le foto |
| WebP | – | sì | solo se è installato l'encoder WebP |
| HEIC | – | no (fondo bianco) | solo se è installato l'encoder HEIF |
| TIFF | – | sì | senza perdita |
| BMP | – | no (fondo bianco) | non compresso, file grandi |
| GIF | – | sì | massimo 256 colori |
| JPEG XR | sì | sì | |
| ICO | – | sì | icona con dimensioni da 16 a 256 px |
| PDF | sì | no (fondo bianco) | un PDF di una pagina per ogni immagine |

**WebP** e **HEIC** compaiono nell'elenco *Converti in* solo se CorbolImg verifica che l'encoder è installato e funziona: su molti PC sono disponibili solo in lettura.

I metadati (EXIF, GPS) non vengono copiati nei file salvati. Vedi anche [[Convertitore]].
