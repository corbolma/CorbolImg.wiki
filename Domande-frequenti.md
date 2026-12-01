**Italiano** · [English](FAQ)

# Domande frequenti

### Windows dice "Windows ha protetto il PC"
È SmartScreen: compare perché l'installer **non è firmato digitalmente** (un certificato di firma ha un costo). Clicca **Ulteriori informazioni → Esegui comunque**.
Puoi verificare che il file sia quello originale confrontando l'hash SHA-256 riportato nelle note della [release](https://github.com/corbolma/CorbolImg/releases):
```powershell
Get-FileHash .\CorbolImg-Setup-X.Y.Z.exe -Algorithm SHA256
```

### Con il doppio clic le immagini si aprono ancora con Foto
Windows non permette ai programmi di diventare predefiniti da soli. Dal menu **⋯ → Imposta come visualizzatore predefinito...** si apre *Impostazioni → App predefinite → CorbolImg*: scegli CorbolImg per ogni tipo di file che vuoi (`.jpg`, `.png`, `.heic`...). Vedi [[Installazione]].

### CorbolImg non compare in "Apri con"
Durante l'installazione era stata tolta la spunta **Proponi CorbolImg in "Apri con" per le immagini**. Riavvia l'installer, rimetti la spunta e clicca **Reinstalla**.

### Le foto HEIC (iPhone), WebP, AVIF o RAW non si aprono
Manca il codec di Windows. Installa dal Microsoft Store l'estensione indicata in [[Formati supportati|Formati-supportati]] (per HEIC servono sia *Estensioni immagine HEIF* sia *Estensioni video HEVC*), poi riapri CorbolImg.

### Nel convertitore non c'è WebP o HEIC
Su molti PC i codec WebP e HEIF sanno **leggere** ma non **scrivere**. CorbolImg mostra questi formati solo se l'encoder è presente e funziona. In alternativa usa JPEG (foto) o PNG (grafica, trasparenza).

### Non trovo "Invia a → CorbolImg" su Windows 11
Su Windows 11 *Invia a* è nel menu completo: tasto destro → **Mostra altre opzioni** (oppure **Shift+F10**) → **Invia a → CorbolImg**. Se non c'è, reinstalla CorbolImg con la spunta **Aggiungi CorbolImg al menu "Invia a"**.

### Il file convertito ha perso la posizione GPS e i dati della fotocamera
È voluto: CorbolImg non copia i metadati nei file convertiti, così puoi condividere le foto senza informazioni personali. L'originale resta intatto.

### Ho convertito ma non trovo i file
Con **Salva in → Stessa cartella dell'originale** i file sono accanto agli originali, con la nuova estensione; se esisteva già un file con lo stesso nome viene aggiunto `(1)`, `(2)`... Attiva **Apri la cartella al termine** per vederli subito. La colonna **Stato** mostra il nome di ogni file creato.

### Ho eliminato un'immagine per errore
**Canc** sposta il file nel **Cestino**: aprilo dal desktop e scegli *Ripristina*.

### Ho incollato un'immagine: dov'è finita?
Un'immagine incollata con **Ctrl+V** da un altro programma è un file temporaneo in `%LOCALAPPDATA%\CorbolImg\Appunti` e viene cancellata dopo 7 giorni. Per tenerla aprila e usa **Salva come** (Ctrl+S). Vedi [[Guida utente|Guida-utente]].

### Come aggiorno CorbolImg?
Menu **⋯ → Controlla aggiornamenti**. Se c'è una versione nuova, CorbolImg scarica l'installer dalla pagina [Releases](https://github.com/corbolma/CorbolImg/releases), controlla che lo SHA-256 sia quello pubblicato nelle note della release e lo avvia: l'installer chiude CorbolImg, la aggiorna e mantiene le impostazioni. Con **Controlla automaticamente** il controllo avviene una volta al giorno e, se c'è una novità, compare un avviso nella finestra e in cima al menu ⋯ la voce *Aggiorna a CorbolImg X.Y.Z...*.

### Avevo AppImg: dov'è finita?
Dalla versione 1.4.0 AppImg si chiama CorbolImg. Aggiornando AppImg si installa CorbolImg, con tutte le impostazioni: vedi [[Passaggio da AppImg a CorbolImg|Installazione#passaggio-da-appimg-a-corbolimg]].

### CorbolImg invia le mie immagini da qualche parte?
No. CorbolImg lavora sul tuo PC e non raccoglie dati. Le connessioni sono solo queste: il controllo degli aggiornamenti verso `api.github.com`, quando lo chiedi o se attivi quello automatico; il download di Real-ESRGAN da GitHub, una volta e dopo la tua conferma; nella [[Griglia IA|Griglia-IA]], le richieste all'assistente che hai scelto, che riceve il testo che scrivi e una vista ridotta della scacchiera (si può disattivare); allo stesso modo nel pad [[Crea|Crea-con-IA]] riceve il testo, la scena che sta disegnando e l'immagine ridotta. Il miglioramento dei riquadri avviene sempre sul PC. Il link della posizione GPS apre OpenStreetMap solo se ci clicchi. La dettatura (🎤) è quella di Windows: CorbolImg non usa il microfono.

### La Griglia IA dice che Real-ESRGAN non ha prodotto il risultato
Real-ESRGAN usa la scheda video tramite Vulkan: aggiorna i driver della scheda video (Intel, AMD o NVIDIA). Vedi [[Griglia IA|Griglia-IA#problemi]].

### Posso usare l'assistente senza chiave API?
Sì, con **Claude Code** installato e un abbonamento Claude: è il servizio predefinito. In alternativa l'API di Claude o un servizio compatibile OpenAI, anche locale (Ollama, LM Studio) con un modello che vede le immagini. Vedi [[Griglia IA|Griglia-IA#quale-assistente]].

### Ho due abbonamenti Claude con utenze diverse: posso scegliere quale usare?
Sì: in **Impostazioni**, sotto Claude Code, la riga **Account** sceglie il login. *Aggiungi...* crea un secondo account e apre Claude Code per il login; *Accedi di nuovo...* rifà il login dell'account scelto. L'email dell'account in uso si vede nell'elenco. Vedi [[Griglia IA|Griglia-IA#più-account-claude-code]].
