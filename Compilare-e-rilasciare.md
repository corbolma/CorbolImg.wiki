**Italiano** · [English](Building-and-releasing)

# Compilare e rilasciare

Non serve Visual Studio né l'SDK .NET: si usa il compilatore C# di .NET Framework 4.x incluso in Windows (`csc.exe`). Il codice è quindi in **C# 5** (niente `$"..."`, `?.`, `=>` nei membri, `nameof`). Le immagini si leggono e scrivono con WIC tramite WPF (`PresentationCore`, `WindowsBase`), l'interfaccia è in WinForms.

## File
| File | Contenuto |
|---|---|
| `CorbolImg.cs` | avvio, impostazioni, controllo aggiornamenti, finestra Informazioni |
| `Viewer.cs` | il visualizzatore |
| `Converter.cs` | la finestra del convertitore |
| `Grid.cs` | la Griglia IA: scacchiera, riquadri, zoom, esecuzione delle azioni dell'assistente, dettatura |
| `Ai.cs` | assistente: Claude Code, API Claude, compatibile OpenAI, impostazioni e chiavi (DPAPI) |
| `Esrgan.cs` | download (con SHA-256) ed esecuzione di Real-ESRGAN ncnn-vulkan |
| `Imaging.cs` | lettura/scrittura delle immagini (WIC), metadati EXIF, ICO e PDF |
| `Setup.cs` | l'installer, che contiene `CorbolImg.exe` come risorsa |
| `Version.cs` | versione, autore e indirizzo del repository, condivisi da app e installer |
| `OldApp.cs` | passaggio dal nome precedente (AppImg): sposta i dati e toglie la vecchia installazione |
| `Lang.cs` | lingua dell'interfaccia (`L.T`, `L.F`), condiviso da app e installer |
| `lang\*.txt` | traduzioni in altre lingue, incorporate automaticamente dalla build; vedi [[Lingue e traduzioni|Lingue-e-traduzioni]] |
| `lang-check.ps1` | rigenera `lang\_template.txt` e controlla le traduzioni |
| `make-icon.ps1` | genera `corbolimg.ico` e `icon-preview.png` |
| `build.bat` | compila `CorbolImg.exe` |
| `build-installer.bat` | compila app + installer in `dist\CorbolImg-Setup-X.Y.Z.exe` |
| `bump-version.ps1` | aggiorna la versione in `Version.cs` |

## Compilare
```bat
build.bat
build-installer.bat
```
Chiudi CorbolImg prima di compilare, altrimenti l'exe è bloccato.

`build.bat` compila solo `CorbolImg.exe` (per lo sviluppo). `build-installer.bat` aggiorna la versione se richiesto, lancia `build.bat` e poi compila l'installer, che contiene `CorbolImg.exe`.

Ogni testo visibile va scritto con `L.T("italiano", "english")` (o `L.F(...)` con segnaposto `{0}`); dopo aver aggiunto o cambiato testi, lancia `lang-check.ps1`.

## Nuova versione
```bat
build-installer.bat patch     :: 1.0.0 -> 1.0.1
build-installer.bat minor     :: 1.0.0 -> 1.1.0
build-installer.bat 2.0.0     :: versione esplicita
```

## Pubblicare una release
```bat
git commit -am "CorbolImg 1.0.1: ..."
git tag v1.0.1
git push --follow-tags
gh release create v1.0.1 dist\CorbolImg-Setup-1.0.1.exe --title "CorbolImg 1.0.1" --notes-file note.md
```

Le note della release **devono** contenere la riga con l'impronta dell'installer, che il controllo aggiornamenti usa per verificare il download:
```
SHA-256: `<hash in minuscolo>`
```
L'hash si calcola con `(Get-FileHash dist\CorbolImg-Setup-1.0.1.exe).Hash.ToLower()`. Senza questa riga, o con un hash diverso, l'aggiornamento dall'app viene rifiutato.

## Comandi dell'app
| Argomento | Effetto |
|---|---|
| *(nessuno)* | apre il visualizzatore vuoto |
| `file` o `cartella` | apre il visualizzatore su quella immagine e scorre le altre della cartella |
| `file1 file2 ...` | apre il visualizzatore solo con le immagini indicate (le cartelle vengono espanse) |
| `/convert [file o cartelle ...]` | apre il convertitore con i file indicati (usato da *Invia a*) |

## Comandi dell'installer
| Argomento | Effetto |
|---|---|
| `/silent` | installazione o aggiornamento senza finestre |
| `/silent /force` | consente di tornare a una versione più vecchia |
| `/uninstall [/silent]` | disinstallazione (si usa con `Uninstall.exe`) |

Vedi anche [[Distribuzione aziendale|Distribuzione-aziendale]].

## Statistiche
Il workflow `.github/workflows/stats.yml` salva ogni notte nel ramo `stats` i contatori dei download delle release; con il secret `TRAFFIC_TOKEN` (token con permesso *Administration: read* sul repository) salva anche visite e clone.
