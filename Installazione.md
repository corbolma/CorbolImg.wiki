**Italiano** · [English](Installation)

# Installazione

## Requisiti
- Windows 10 o Windows 11
- .NET Framework 4.x (già incluso in Windows)
- **Non servono permessi di amministratore**

## Installare
1. Scarica `AppImg-Setup-X.Y.Z.exe` dalla pagina [Releases](https://github.com/corbolma/AppImg/releases/latest).
2. Avvialo. Se Windows mostra *"Windows ha protetto il PC"*, clicca **Ulteriori informazioni → Esegui comunque** (vedi [[Domande frequenti|Domande-frequenti]]).
3. Scegli le opzioni:
   - **Proponi AppImg in "Apri con" per le immagini** (consigliato): AppImg compare nel menu *Apri con* e in *Impostazioni → App predefinite*
   - **Aggiungi AppImg al menu "Invia a" di Esplora file**: per convertire al volo le immagini selezionate
   - **Crea un collegamento sul desktop**
   - **Avvia AppImg al termine**
4. Clicca **Installa**.

AppImg viene installata in `%LOCALAPPDATA%\Programs\AppImg` e compare nel menu Start.

## Aprire le immagini con AppImg (doppio clic)
Windows non permette ai programmi di diventare predefiniti da soli: la scelta spetta a te.

- Al termine dell'installazione rispondi **Sì**: si apre *Impostazioni → App predefinite → AppImg*, dove scegli AppImg per i tipi di file che vuoi (per esempio `.jpg`, `.png`, `.heic`).
- Oppure, in un secondo momento, dal menu **⋯ → Imposta come visualizzatore predefinito...**
- Oppure tasto destro su un'immagine → **Apri con → Scegli un'altra app → AppImg**, con *Sempre*.

## Aggiornare
Il modo più semplice è dal menu **⋯ → Controlla aggiornamenti**: AppImg cerca la nuova versione su GitHub, scarica l'installer, ne verifica l'impronta SHA-256 e lo avvia.

In alternativa scarica il nuovo installer e avvialo. Il pulsante indica cosa succederà:

| Pulsante | Significato |
|---|---|
| **Installa** | AppImg non è installata |
| **Aggiorna** | è installata una versione più vecchia |
| **Reinstalla** | è già installata la stessa versione |
| **Installa comunque** | è installata una versione **più recente**: attenzione, tornerai indietro |

L'installer chiude AppImg se è aperta, sostituisce i file e **mantiene le impostazioni** e le scelte fatte (Apri con, Invia a, collegamento sul desktop).

## Disinstallare
**Impostazioni → App → App installate → AppImg → Disinstalla**.

Vengono rimossi il programma, i collegamenti (menu Start, desktop, Invia a), la registrazione in *Apri con* / *App predefinite*, le impostazioni e Real-ESRGAN, se era stato scaricato per la [[Griglia IA|Griglia-IA]]. Le tue immagini non vengono toccate.
