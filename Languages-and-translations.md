[Italiano](Lingue-e-traduzioni) · **English**

# Languages and translations

CorbolImg is available in **Italian** and **English**, and more languages can be added with a simple text file.

## Switching language
Menu **⋯ → Lingua / Language**:

| Item | Effect |
|---|---|
| *Automatic (Windows language)* | default: uses the Windows language if CorbolImg knows it, otherwise English |
| *Italiano*, *English*, ... | forces a language, regardless of Windows |

The change is immediate, with no restart, and applies to all open windows (viewer, converter and AI grid).
The *Lingua / Language* item always shows its name in both languages, so you can find it even if the interface is in a language you don't understand.

The choice is saved in `%APPDATA%\CorbolImg\settings.txt` (`lang=auto`, `lang=it`, `lang=en`, ...). **Setup and uninstall** use the language chosen in the app too; on the first install they use the Windows language.

Numbers and dates (e.g. `1.6 MB`, `11/5/2026`) follow the Windows regional settings, not the chosen language.

## Adding a language
CorbolImg is open source (MIT license): translations are welcome, and **no programming is needed**.

1. In the repository, copy [`lang/_template.txt`](https://github.com/corbolma/CorbolImg/blob/main/lang/_template.txt) to `lang/<code>.txt`, using the Windows language code: `de.txt` (German), `fr.txt` (French), `es.txt` (Spanish), `pt-BR.txt` (Brazilian Portuguese)...
2. On the first line write the language name in the language itself: `language = Deutsch`
3. Write each translation after ` = `:
   ```
   Save as = Speichern unter
   Convert all images in the folder ({0})... = Alle Bilder im Ordner konvertieren ({0})...
   ```
4. Check it with `lang-check.ps1`, build with `build.bat` and try it from the *Lingua / Language* menu.
5. Open a **pull request** with the new file.

Rules:
- the text on the left (English) is the key and **must not be changed**;
- keep the `{0}`, `{1}` placeholders and line breaks written as `\n`;
- an empty or missing line is shown in English;
- lines starting with `#` are comments; save the file as **UTF-8**;
- short texts must stay short (column headers, toolbar buttons).

## Keeping translations up to date
When texts are added or changed in the code, `lang-check.ps1`:
- regenerates `lang/_template.txt` with all the sentences to translate;
- lists, for each language, the **missing** sentences (`missing`), the **obsolete** ones no longer used (`obsolete`) and wrong **placeholders** (`placeholder`, in which case it exits with an error).

```bat
powershell -ExecutionPolicy Bypass -File lang-check.ps1
```

For those changing the code: every new visible text is written with `L.T("italiano", "english")`, or `L.F("Converti tutte le immagini della cartella ({0})...", "Convert all images in the folder ({0})...", n)` if it has variable parts. Never build sentences out of pieces (`"Convert " + n + " images"`): they could not be translated.

See also [lang/README.md](https://github.com/corbolma/CorbolImg/blob/main/lang/README.md).
