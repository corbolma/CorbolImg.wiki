**Italiano** · [English](AI-grid)

# Griglia IA

*Da CorbolImg 1.2.0; dettatura da 1.3.0.*

La **Griglia IA** divide l'immagine come una scacchiera e permette di **migliorare con l'intelligenza artificiale** un riquadro alla volta, salvarlo da solo o **zoomare** dentro di lui dividendolo di nuovo. Si può fare con i pulsanti oppure chiedendolo a parole all'**assistente**.

> 🔍 **Come in *Blade Runner*:** *«Zooma su B3. Migliora. Spostati a destra. Migliora ancora. Dammi una copia.»* Si può dire così, anche a voce: vedi [[Come in Blade Runner|Griglia-IA#come-in-blade-runner]].

![La Griglia IA: l'assistente ha diviso la foto in 3×3, migliorato con l'IA il riquadro del casco e ci è entrato](https://raw.githubusercontent.com/corbolma/CorbolImg/main/docs/griglia.jpg)
*Richiesta all'assistente: «zooma con l'IA sul visore del casco, si vede un riflesso». Foto: NASA, Apollo 11 (AS11-40-5903), pubblico dominio.*

Si apre dal visualizzatore con il pulsante **Griglia IA**, con il tasto **G** o dal menu del tasto destro (**Griglia IA...**). Lavora sull'immagine mostrata, con la rotazione già applicata. Non funziona con le GIF animate.

## La scacchiera
Le **colonne** sono lettere (A, B, C... da sinistra a destra) e le **righe** numeri (1, 2, 3... dall'alto in basso): ogni riquadro ha un nome, come a battaglia navale. **A1** è in alto a sinistra.

**Colonne** e **Righe** si scelgono in alto a destra: fino a 26 colonne e 50 righe, 8 × 8 all'inizio. Cambiando la griglia si perdono i riquadri già migliorati di quella scacchiera (CorbolImg chiede conferma).

Clicca un riquadro per selezionarlo: a destra compaiono il nome, le dimensioni in pixel e l'anteprima. I riquadri migliorati hanno l'etichetta arancione **IA**.

## Migliora con IA
Il pulsante **Migliora con IA** (tasto **E**) ingrandisce il riquadro selezionato con [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN), una rete neurale che **ricostruisce i dettagli** (bordi, trame, scritte) invece di limitarsi a stirare i pixel.

| Modello | Quando usarlo |
|---|---|
| **Foto (più dettagli)** | fotografie; è il più accurato |
| **Disegni e grafica** | illustrazioni, fumetti, anime, loghi, schermate |
| **Veloce** | quando serve un risultato rapido o il PC è lento |

**Ingrandimento**: ×2, ×3 o ×4. Il risultato può arrivare al massimo a 80 megapixel: per un riquadro grande scegli ×2, oppure suddividilo e migliora i riquadri più piccoli.

Real-ESRGAN gira **sul PC** e usa la scheda video tramite Vulkan: vanno bene anche le grafiche integrate Intel e AMD con i driver aggiornati. Le immagini non escono dal computer. Un riquadro di qualche centinaio di pixel richiede pochi secondi; **Annulla** (o Esc) interrompe.

### Primo utilizzo
Real-ESRGAN non è incluso nell'installer. Al primo miglioramento CorbolImg chiede il permesso e lo scarica dalla **release ufficiale su GitHub** (circa 45 MB, una volta sola). Controlla lo SHA-256 del file, tiene solo il programma e i modelli e li mette in `%LOCALAPPDATA%\CorbolImg\realesrgan`. La disinstallazione di CorbolImg lo rimuove.

## Salva riquadro
**Salva riquadro...** (Ctrl+S) salva solo il riquadro selezionato: la **versione migliorata**, se c'è, altrimenti l'originale. Il nome proposto dice da dove viene:

| Nome | Significato |
|---|---|
| `foto_F3.png` | riquadro F3, non migliorato |
| `foto_F3_x4.png` | riquadro F3 migliorato ×4 |
| `foto_F3-B2_x2.png` | riquadro B2 dentro F3, migliorato ×2 |

Formati: gli stessi di *Salva come* (vedi [[Formati supportati|Formati-supportati]]).

## Suddividi riquadro (zoom)
**Suddividi riquadro**, il **doppio clic** o **Invio** aprono il riquadro come una **nuova scacchiera**, con la stessa griglia: se il riquadro era migliorato si lavora sulla versione migliorata, quindi ogni livello aggiunge dettaglio. Si può continuare quanto si vuole: F3 → B2 → C1...

In alto si vede dove sei, ad esempio **F3 › B2 (IA ×4) · 1760×1760**. **Indietro** (Backspace) torna al livello precedente, **Immagine intera** al primo.

## L'assistente
Nel riquadro **Assistente** scrivi cosa vuoi fare e premi **Invio** o **Chiedi**. L'assistente guarda la scacchiera, decide i passi e li fa eseguire a CorbolImg. Per esempio:

- *migliora F3 e salvalo in JPEG*
- *dividi in 4×4 e zooma con l'IA su B2*
- *trova la targa e rendila leggibile*
- *zooma sull'occhio, poi dividi quel riquadro in 3×3 e salva quello centrale*
- *torna all'immagine intera e salva D5 senza migliorarlo*

Nel riquadro compaiono la risposta e le azioni eseguite (▸ Migliora C2 ×2, ▸ Suddivide C2, ▸ Salvato: ...). Alla richiesta successiva l'assistente sa com'è andata, quindi puoi continuare a parole: *ora fai lo stesso con D4*. **Stop** interrompe.

### Comandi per ingrandire e migliorare un riquadro
Il link **Comandi** accanto a *Impostazioni* (oppure scrivere **?**, *aiuto* o *comandi* nella casella) mostra nel riquadro dell'assistente l'elenco di cosa puoi chiedere, senza interpellare l'IA. Non serve usare le parole esatte: l'assistente capisce anche frasi tue.

| Chiedi | Cosa succede |
|---|---|
| *zooma su C4* | apre il riquadro, che diventa una nuova scacchiera da suddividere ancora |
| *migliora C4* (*×2*, *×3*, *×4*, *con il modello disegni*) | Real-ESRGAN lo ingrandisce e ricostruisce i dettagli |
| *zooma con l'IA su C4* | lo migliora e poi lo apre, per scendere ancora più in profondità |
| *dividi in 4×4*, *griglia 2×2* | cambia la scacchiera del livello attuale |
| *trova la targa e rendila leggibile*, *zooma sul volto* | se l'assistente vede l'immagine, sceglie lui i riquadri |
| *più nitido*, *togli il rumore*, *livelli automatici* | ritocchi per foto spente, sfocate o granulose |
| *torna indietro*, *immagine intera*, *salva C4 in PNG* | si muove fra i livelli e salva |

### Come in Blade Runner
Nel film **Blade Runner** (Ridley Scott, 1982) Rick Deckard esamina una fotografia con la macchina **Esper** dando ordini a voce: ingrandisce, si sposta, ingrandisce ancora, finché in un riflesso trova quello che cerca e ne chiede una copia stampata. Nella Griglia IA puoi fare lo stesso, anche a voce con la [dettatura](#dettare-la-richiesta):

| Deckard | Nella Griglia IA | Cosa succede |
|---|---|---|
| *enhance* | *migliora* | migliora il riquadro selezionato e ci entra |
| *track right* | *spostati a destra* (anche sinistra, su, giù) | passa al riquadro accanto |
| *center in* | *centra sulla finestra* | seleziona il riquadro con quello che nomini |
| *pull back* | *tira indietro* | torna al livello precedente |
| *stop* | *stop* | l'assistente si ferma |
| *give me a hard copy* | *dammi una copia* | salva il riquadro |

Prova: *«Zooma su B3. Migliora. Spostati a destra. Migliora ancora. Stop. Dammi una copia.»* L'assistente capisce anche i comandi in inglese, numeri compresi (*enhance 224 to 176*).

A differenza del film, l'IA ricostruisce dettagli **plausibili** ma non può far comparire quello che nella foto non c'è: una targa illeggibile, dopo il miglioramento, resta un'ipotesi.

### Dettare la richiesta
Il pulsante **Detta** sotto la richiesta apre la **dettatura vocale di Windows** (la stessa di Win+H): parla, il testo compare nella casella, poi premi **Chiedi**. Funziona anche premendo **Win+H** mentre scrivi nella casella.

### Pulsanti sotto la richiesta
*Da CorbolImg 1.11.1, come in CorbolPrompt.*

| Pulsante | Cosa fa |
|---|---|
| **Detta** | dettatura vocale di Windows (Win+H) |
| **Recenti** | le ultime domande fatte (anche nel pad [[Crea|Crea-con-IA]]), da riprendere con un clic; in fondo *Cancella la cronologia delle domande*. Le stesse domande si sfogliano con **↑/↓** nella casella |
| **Nuova chat** | l'assistente dimentica la conversazione; la scacchiera e i riquadri migliorati restano |
| **Chiedi** · **Ferma** | invia la richiesta; mentre l'assistente lavora diventa *Ferma* |

Mentre aspetti la risposta, sopra la casella compare **Sta scrivendo… 12 s · Claude Code**; quando la risposta arriva e CorbolImg esegue le azioni (per esempio un miglioramento con Real-ESRGAN) diventa **Sta lavorando…**.

Il riconoscimento lo fa Windows, non CorbolImg, che non accede al microfono. Se Windows dice che la dettatura non è disponibile, attiva *Impostazioni → Privacy e sicurezza → Riconoscimento vocale → **Riconoscimento vocale online***.

I riquadri salvati dall'assistente vanno nella **cartella dell'immagine originale** (se non si può scrivere lì, in *Immagini*), con un nome nuovo che non sovrascrive nulla.

### Quale assistente
Si sceglie con **Impostazioni** nel riquadro Assistente.

| Servizio | Cosa serve |
|---|---|
| **Claude Code** (predefinito) | [Claude Code](https://claude.com/claude-code) installato e un abbonamento Claude; nessuna chiave. Il modello si può scegliere (opus, sonnet, haiku) o lasciare quello predefinito |
| **Claude** (API Anthropic) | una chiave API dalla [console Anthropic](https://console.anthropic.com/) |
| **Compatibile OpenAI** | indirizzo, chiave e nome di un modello **che vede le immagini**: OpenAI, OpenRouter, oppure Ollama o LM Studio sul PC |

Le chiavi sono salvate in `settings.txt` cifrate con DPAPI di Windows: le legge solo il tuo utente su questo PC.

#### Più account Claude Code
Se hai due abbonamenti con due utenze diverse, la riga **Account** sotto il modello sceglie con quale login gira Claude Code in CorbolImg (dalla versione 1.8.0):
- **Predefinito**: l'account con cui hai fatto il login in Claude Code, lo stesso del terminale;
- **Aggiungi...**: scrivi un nome (es. `lavoro`); CorbolImg crea la cartella `%USERPROFILE%\.claude-lavoro` e apre Claude Code in una finestra: fai il login con l'altra utenza e chiudi la finestra. Riaprendo l'elenco compare l'email;
- **Accedi di nuovo...**: riapre Claude Code sull'account scelto per rifare il login o cambiare utenza (scrivi `/login`). Se il browser entra con l'account sbagliato, esci da claude.ai o apri il link in una finestra in incognito.

Ogni account è una cartella di configurazione di Claude Code (variabile `CLAUDE_CONFIG_DIR`, impostata solo per il `claude -p` di CorbolImg): le cartelle sono condivise con le altre app Corbol e ogni app ricorda la sua scelta. L'email dell'account in uso si vede nel menu *Account*, nella descrizione del servizio nel riquadro Assistente e nella riga "sta pensando..."; se il login non è fatto c'è scritto "login non fatto". L'email non viene mandata all'assistente.

### Cosa riceve l'assistente
- il testo che scrivi;
- la situazione attuale: nome del file, livello, griglia, riquadro selezionato, riquadri già migliorati, esito delle azioni precedenti;
- se l'opzione **Mostra all'assistente la scacchiera** è attiva (lo è di default), un'immagine **ridotta** (al massimo 1280 pixel) con la griglia e i nomi dei riquadri, per trovare quello che descrivi. Senza, l'assistente capisce solo i nomi dei riquadri (*migliora F3*).

L'immagine originale e i riquadri migliorati **non** vengono mai inviati: il miglioramento avviene sempre sul PC.

## Tasti della Griglia IA
| Tasto | Azione |
|---|---|
| ← → ↑ ↓ | sposta la selezione |
| Invio · doppio clic | suddividi il riquadro (zoom) |
| Backspace | indietro |
| E | migliora con IA |
| Ctrl+S | salva riquadro |
| Win+H · Detta | detta la richiesta all'assistente |
| ↑ · ↓ nella richiesta | domande già fatte |
| Esc | annulla l'operazione in corso |
| Ctrl+W | chiudi la finestra |

## Problemi
**Real-ESRGAN non ha prodotto il risultato**: serve una scheda video con driver **Vulkan**. Aggiorna i driver della scheda video (Intel, AMD o NVIDIA) da Windows Update o dal sito del produttore.

**Riquadro troppo grande**: il risultato supererebbe 80 megapixel. Scegli un ingrandimento minore, aumenta colonne e righe, oppure suddividi il riquadro.

**Claude Code si è chiuso senza rispondere**: apri un terminale, scrivi `claude` e fai il login; poi riprova. Se usi un account diverso dal predefinito, premi *Accedi di nuovo...* nelle Impostazioni.

**Il download di Real-ESRGAN non riesce**: serve l'accesso a `github.com` e `objects.githubusercontent.com`. In alternativa scarica a mano [realesrgan-ncnn-vulkan-20220424-windows.zip](https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.2.5.0) ed estrai `realesrgan-ncnn-vulkan.exe`, le DLL e la cartella `models` in `%LOCALAPPDATA%\CorbolImg\realesrgan`.
