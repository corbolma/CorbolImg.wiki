**Italiano** · [English](User-guide)

# Guida utente

CorbolImg si apre come **visualizzatore**: con un doppio clic su un'immagine (se l'hai scelta come app predefinita), da *Apri con*, trascinando un file sulla finestra, con **Apri** (Ctrl+O) o incollando un'immagine dagli appunti (Ctrl+V).

## Scorrere le immagini
Quando apri un'immagine, CorbolImg carica anche le altre della stessa cartella:

- frecce **← →**, **PagSu / PagGiù**, **Spazio**, i **tasti laterali del mouse** o le frecce che compaiono ai lati della finestra
- **Home / Fine** per la prima e l'ultima
- la barra in basso mostra la posizione (es. *2 / 6*), le dimensioni, il peso, il formato e lo zoom

Le immagini vicine vengono preparate in anticipo, così il passaggio è immediato.

## Zoom e spostamento
- **rotellina** del mouse: zoom attorno al punto indicato
- **+ / −**: zoom; **0**: adatta alla finestra; **1**: dimensioni reali (100%)
- **doppio clic**: passa da *adatta* a 100% e viceversa
- **trascina** con il mouse per spostarti nelle immagini più grandi della finestra

## Rotazione, schermo intero, presentazione
- **R** ruota a destra, **Shift+R** a sinistra. La rotazione serve a guardare l'immagine: per salvarla ruotata usa **Salva come** (vedi [[Convertitore]]).
- **F11** o **F**: schermo intero; **Esc** per uscire
- **F5**: presentazione a schermo intero, un'immagine ogni 4 secondi

Le foto del telefono vengono mostrate dritte secondo l'orientamento EXIF, le GIF animate vengono riprodotte e la trasparenza compare su uno sfondo a scacchi.

## Pannello informazioni
Si apre e si chiude con **I** o con il pulsante ⓘ. Mostra:

- nome, cartella (clic per aprirla in Esplora file), formato, dimensioni in pixel e megapixel, peso, data di modifica
- se presenti nei metadati: **data dello scatto**, **fotocamera**, **esposizione** (diaframma, tempo, ISO, focale), software
- **posizione GPS**, con un link che apre la mappa su OpenStreetMap

## Tasti
| Tasto | Azione | Tasto | Azione |
|---|---|---|---|
| ← → · PagSu PagGiù · Spazio | immagine precedente / successiva | Ctrl+O | apri |
| Home · Fine | prima / ultima | Ctrl+S | salva come |
| + − · rotellina | zoom | Ctrl+E | converti |
| 0 · 1 | adatta · dimensioni reali | Ctrl+C | copia |
| R · Shift+R | ruota a destra / sinistra | Canc | sposta nel Cestino |
| F11 · F · Esc | schermo intero | I | informazioni |
| F5 | presentazione | Ctrl+W | chiudi |
| G | [[Griglia IA|Griglia-IA]] | Ctrl+V | incolla |
| Ctrl+N | [[Crea con l'IA|Crea-con-IA]] | Ctrl+M | [[modifica con l'IA|Crea-con-IA#modificare-una-foto]] |
| Ctrl+P | stampa | | |

**Ctrl+C** copia l'immagine negli appunti: puoi incollarla in un altro programma oppure, come file, in Esplora file. **Canc** sposta il file nel **Cestino**, da dove si può recuperare.

## Stampare
Il pulsante con la **stampante** nella barra in alto, **Ctrl+P**, **⋯ → Stampa...** o il tasto destro → *Stampa...* stampano l'immagine mostrata, comprese le rotazioni non ancora salvate. Prima si sceglie la stampante nella finestra di Windows (anche *Microsoft Print to PDF* per farne un PDF).
- La pagina è **orizzontale o verticale come l'immagine**, con mezzo pollice di margine, e l'immagine è **centrata**.
- Esce alle **dimensioni reali** indicate dal file (i suoi DPI) se ci sta; se è più grande viene **ridotta fino a riempire la pagina**. Le immagini piccole non vengono ingrandite, così non si sgranano.

## Incollare dagli appunti
**Ctrl+V** (o **Incolla** nel menu ⋯ e nel menu del tasto destro) apre quello che hai copiato:
- un'**immagine copiata da un programma**: cattura dello schermo (Win+Shift+S), immagine copiata dal browser, da Paint, da Word...;
- **file copiati** in Esplora file (Ctrl+C): si aprono come se li avessi scelti con Apri.

L'immagine incollata si apre come **file temporaneo** (PNG, con l'eventuale trasparenza). Per tenerla usa **Salva come** (Ctrl+S), che propone la cartella *Immagini*; da lì puoi anche convertirla o aprirla nella [[Griglia IA|Griglia-IA]]. Le immagini incollate e non salvate vengono **cancellate dopo 7 giorni**. Se ne incolli più di una, con ← → passi dall'una all'altra.

Il **tasto destro** sull'immagine apre un menu con Salva come, Converti, Griglia IA, Modifica con l'IA, Crea un'immagine con l'IA, Copia, Incolla, Stampa, Mostra in Esplora file, Ruota, Sposta nel Cestino, Informazioni e Schermo intero.

## Menu ⋯
Il menu resta aperto mentre sposti il mouse: si chiude scegliendo una voce, cliccando di nuovo **⋯** o altrove, con **Esc** o passando a un'altra applicazione. Lo stesso vale per i menu di **Converti** e **Crea**.

| Voce | Cosa fa |
|---|---|
| **Mostra in Esplora file** | apre la cartella con il file selezionato |
| **Copia** | come Ctrl+C |
| **Incolla** | come Ctrl+V |
| **Stampa...** | come Ctrl+P; vedi [Stampare](#stampare) |
| **Presentazione** | come F5 |
| **Imposta come visualizzatore predefinito...** | apre *Impostazioni → App predefinite → CorbolImg* |
| **Lingua / Language** | automatica (lingua di Windows), italiano, inglese o un'altra lingua inclusa |
| **Benvenuto...** | la presentazione del primo avvio: visualizzatore, convertitore, Griglia IA alla *Blade Runner*, Crea e Modifica con l'IA |
| **Guida (wiki)** | apre questa wiki, nella lingua dell'app |
| **Controlla aggiornamenti** | cerca una nuova versione su GitHub; vedi [[Installazione]] |
| **Controlla automaticamente (una volta al giorno)** | spento di default |
| **Pagina del progetto (GitHub)** | apre il sito del progetto |
| **Informazioni su CorbolImg** | versione, autore, licenza |

## Impostazioni
CorbolImg ricorda la dimensione delle finestre, il pannello informazioni aperto o chiuso, la lingua e le ultime scelte del convertitore. Sono salvate in `%APPDATA%\CorbolImg\settings.txt`.

## Memoria (tutte le app Corbol)
*Dalla 1.15.1.* Nelle impostazioni dell'assistente la casella **Ricorda le risposte e riusale senza richiederle all'IA** accende o spegne la memoria. È una sola per tutte le app e tutti i servizi, ed è accesa all'inizio.

Per ora la usa soltanto la scheda Lisp di **CorbolPrompt**, con `(know "domanda")`: CorbolImg non salva e non riusa risposte. Le risposte restano su questo PC, in file leggibili (`%LOCALAPPDATA%\Corbol\brain`); password e chiavi riconosciute non si salvano. Spegnerla non cancella niente. Vedi [la memoria](https://github.com/corbolma/CorbolPrompt/wiki/Lisp#la-memoria) nella wiki di CorbolPrompt.
