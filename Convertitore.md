**Italiano** · [English](Converter)

# Convertitore

CorbolImg converte le immagini in due modi.

## Salva come (una sola immagine)
**Ctrl+S** o il pulsante **Salva come** salva l'immagine aperta in un altro formato, **con la rotazione applicata**. Il formato si sceglie dal tipo di file nella finestra di salvataggio.

## Converti (più immagini insieme)
**Ctrl+E** o il pulsante **Converti** apre la finestra del convertitore. Dalla freccia accanto al pulsante puoi scegliere:

- **Converti questa immagine...**
- **Converti tutte le immagini della cartella...**
- **Apri il convertitore** (vuoto)

Da **Esplora file**: seleziona le immagini → tasto destro → **Invia a → CorbolImg** (su Windows 11: *Mostra altre opzioni → Invia a*). Il convertitore si apre già con i file selezionati.

Nella finestra puoi aggiungere altre immagini con **+ Immagini**, **+ Cartella**, trascinandole dentro o incollandole con **Ctrl+V** (file copiati in Esplora file, o un'immagine copiata da un altro programma: i file convertiti da un'immagine incollata vanno in *Immagini* se non scegli un'altra cartella); **Rimuovi** e **Svuota elenco** tolgono le voci.

![Il convertitore](https://raw.githubusercontent.com/corbolma/CorbolImg/main/docs/convertitore.png)

### Opzioni
| Opzione | Significato |
|---|---|
| **Converti in** | formato di uscita (vedi [[Formati supportati|Formati-supportati]]) |
| **Qualità** | per JPEG, JPEG XR e PDF: più bassa = file più leggeri |
| **Dimensioni** | lascia le immagini come sono oppure le riduce: vedi [Riduzione](#riduzione) |
| **Salva in** | nella stessa cartella dell'originale, oppure in una cartella a scelta |
| **Sovrascrivi i file esistenti** | se è spento e il file esiste già, viene creato `foto (1).jpg`, `foto (2).jpg`... |
| **Apri la cartella al termine** | apre Esplora file sulla cartella di destinazione |

### Riduzione
Il menu **Dimensioni** offre quattro scelte:

| Scelta | Cosa fa | Esempio con una foto 4032 × 3024 |
|---|---|---|
| **Dimensioni originali** | nessuna riduzione | 4032 × 3024 |
| **Riduci il lato lungo a** *N* px | il lato più lungo non supera *N* | 2048 → 2048 × 1536 |
| **Riduci per stare in** *L* × *A* px | l'immagine entra in un riquadro largo *L* e alto *A* | 1920 × 1080 → 1440 × 1080 |
| **Riduci in percentuale al** *N* % | entrambi i lati vengono moltiplicati per *N* % (da 1 a 99) | 50% → 2016 × 1512 |

Con **Riduci per stare in** compare la casella **Mantieni proporzioni** (attiva di default):

- **selezionata**: larghezza e altezza sono legate. Cambiando un lato cambia anche l'altro, con le proporzioni dell'immagine selezionata (o della prima in elenco), e ogni immagine entra nel riquadro **senza deformarsi**;
- **non selezionata**: i due campi sono indipendenti e l'immagine viene portata **esattamente** a quella larghezza e altezza, anche deformandola.

In tutte le modalità le immagini più piccole **non vengono mai ingrandite**. Sotto l'anteprima compare la dimensione finale dell'immagine selezionata (es. *Ridotta a 1440 × 1080 px*). Ogni modalità ricorda i propri valori.

### Peso previsto
Mentre cambi formato, qualità o riduzione, la colonna **Previsto** mostra quanto peserà ogni file convertito, e in basso compare il **totale previsto** rispetto a quello attuale (es. *≈ 711 KB, ora 6,4 MB, −89%*). Sotto l'anteprima c'è anche il confronto per l'immagine selezionata.

La stima non è una formula: CorbolImg **codifica davvero** ogni immagine in memoria con le impostazioni scelte, quindi il valore coincide con il file che otterrai.

### Durante e dopo la conversione
La colonna **Stato** mostra per ogni file il nome del file creato e il suo peso, oppure l'errore. In basso compaiono il numero di immagini convertite e il tempo impiegato.

## Cose da sapere
- **L'originale non viene mai modificato.** *Sovrascrivi* riguarda solo un file di destinazione già esistente, mai la sorgente.
- La **trasparenza** resta nei formati che la supportano (PNG, WebP, TIFF, GIF, JPEG XR, ICO); negli altri diventa bianca.
- I **metadati** (EXIF, posizione GPS, fotocamera) **non** vengono copiati nei file convertiti: utile per condividere foto senza la posizione.
- **ICO** crea un'icona con più dimensioni, da 16 a 256 px (le immagini non quadrate vengono centrate).
- **PDF** crea un PDF di una pagina **per ogni immagine** (non un unico documento).
- Delle **GIF animate** e dei TIFF con più pagine viene convertito il primo fotogramma.
