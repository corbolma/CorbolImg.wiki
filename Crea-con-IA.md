**Italiano** · [English](Create-with-AI)

# Crea con l'IA

*Da CorbolImg 1.11.0.*

Il pad **Crea** fa un'immagine **da zero**: la descrivi all'**assistente**, lui la disegna e tu la correggi a parole, un passo alla volta. Per migliorare o ritoccare un'immagine che hai già c'è invece la [[Griglia IA|Griglia-IA]].

Si apre dal visualizzatore con il pulsante **Crea**, con **Ctrl+N** o dal menu del tasto destro (**Crea un'immagine con l'IA...**). Anche la finestra vuota, senza immagini aperte, lo ricorda.

## Come funziona
L'assistente non produce pixel: **disegna descrivendo la scena**, cioè la tela e un elenco di elementi (rettangoli, cerchi, curve, poligoni, stelle, testo) con colori, sfumature, trasparenze, sfocature, ombre e rotazioni. CorbolImg la disegna sul tuo PC, te la mostra e alla richiesta successiva la rimanda all'assistente insieme all'immagine ridotta, così lui **vede il risultato** e può correggerlo.

Va benissimo per **poster, loghi, icone, biglietti di auguri, copertine, banner, sfondi, schemi e illustrazioni** in stile piatto o a strati. Le **foto realistiche** invece non si possono fare: l'assistente lo dice e propone una versione stilizzata.

## Cosa chiedere
Scrivi o detta (pulsante **Detta**) con parole tue. Per cominciare:
- *«un poster verticale con le montagne al tramonto in stile minimal e il titolo DOLOMITI»*
- *«il logo di una gelateria che si chiama Polo Nord, blu e bianco»*
- *«un biglietto di auguri quadrato con la scritta Buon Natale e dei fiocchi di neve»*
- *«una copertina per YouTube 1280×720 con il titolo Ricette veloci»*

Per correggere:
- *«sole più grande e più in basso»*, *«sposta la barca a sinistra»*, *«togli le nuvole»*
- *«colori più caldi»*, *«sfondo sfumato dal blu al viola»*, *«aggiungi un'ombra al testo»*
- *«testo più grande, in grassetto, font Georgia»*, *«annulla l'ultima modifica»*

Alla fine: *«salva in PNG»*, *«salva in SVG»*, *«aprila nella Griglia IA»*.

Il link **Comandi** (oppure scrivere **?**) mostra questi esempi nel riquadro dell'assistente.

## La barra in alto
| Comando | Cosa fa |
|---|---|
| **Nuova** | ricomincia con una tela vuota delle stesse dimensioni (si può annullare) |
| **Annulla** · **Ripeti** | Ctrl+Z · Ctrl+Y. Tutto ciò che fa una risposta dell'assistente si annulla in un passo |
| **Tela** | larghezza × altezza in pixel, da 16 a 6000. Cambiandola gli elementi non si spostano |
| **Formati** | Full HD orizzontale e verticale (storie), post quadrato e 4:5, anteprima link, copertina X, icona, A4 a 300 dpi, 4K |
| **Griglia IA** | salva l'immagine in PNG nella cartella *Immagini* e la apre nella [[Griglia IA|Griglia-IA]] |
| **Salva...** | PNG, JPEG, WebP o **SVG** (Ctrl+S) |

## Salvare
- **PNG** e **WebP** tengono la trasparenza (sfondo «nessuno»); in **JPEG** le parti trasparenti diventano bianche.
- **SVG** è vettoriale: si ingrandisce senza perdere qualità e si apre con i browser, Inkscape, Illustrator... I testi sono salvati come contorni, quindi appaiono identici anche dove quel font non c'è.
- Quando è l'assistente a salvare, il file va nella cartella **Immagini**, con il titolo dell'immagine o *Creazione* più data e ora, senza sovrascrivere niente.

L'ultima immagine a cui stavi lavorando viene **ripresa** alla prossima apertura del pad; per ricominciare c'è **Nuova**.

## Assistente e privacy
È lo stesso assistente della Griglia IA, con gli stessi pulsanti sotto la richiesta (**Detta**, **Recenti**, **Nuova chat**, **Chiedi**/**Ferma**, vedi [[Pulsanti sotto la richiesta|Griglia-IA#pulsanti-sotto-la-richiesta]]) e le stesse **Impostazioni**: Claude Code (predefinito), API di Claude o un servizio compatibile OpenAI. Vedi [[Quale assistente|Griglia-IA#quale-assistente]].

L'assistente riceve il testo che scrivi, la descrizione della scena che sta disegnando e, se nelle impostazioni lasci attivo l'invio dell'immagine, l'immagine ridotta (al massimo 1280 pixel). Il disegno avviene sul PC.

## Tasti
| Tasto | Azione |
|---|---|
| Invio · Shift+Invio | invia la richiesta · va a capo |
| ↑ · ↓ nella richiesta | domande già fatte |
| Ctrl+Z · Ctrl+Y | annulla · ripeti |
| Ctrl+S | salva |
| Esc | ferma l'assistente |
| Ctrl+W | chiudi |
