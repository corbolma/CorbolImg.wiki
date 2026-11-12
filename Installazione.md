**Italiano** · [English](Installation)

# Installazione

## Requisiti
- Windows 10 o Windows 11
- .NET Framework 4.x (già incluso in Windows)
- **Non servono permessi di amministratore**

## Installare
1. Scarica `CorbolImg-Setup-X.Y.Z.exe` dalla pagina [Releases](https://github.com/corbolma/CorbolImg/releases/latest).
2. Avvialo. Se Windows mostra *"Windows ha protetto il PC"*, clicca **Ulteriori informazioni → Esegui comunque** (vedi [[Domande frequenti|Domande-frequenti]]).
3. Scegli le opzioni:
   - **Proponi CorbolImg in "Apri con" per le immagini** (consigliato): CorbolImg compare nel menu *Apri con* e in *Impostazioni → App predefinite*
   - **Aggiungi CorbolImg al menu "Invia a" di Esplora file**: per convertire al volo le immagini selezionate
   - **Crea un collegamento sul desktop**
   - **Avvia CorbolImg al termine**
4. Clicca **Installa**.

CorbolImg viene installata in `%LOCALAPPDATA%\Programs\CorbolImg` e compare nel menu Start.

## Aprire le immagini con CorbolImg (doppio clic)
Windows non permette ai programmi di diventare predefiniti da soli: la scelta spetta a te.

- Al termine dell'installazione rispondi **Sì**: si apre *Impostazioni → App predefinite → CorbolImg*, dove scegli CorbolImg per i tipi di file che vuoi (per esempio `.jpg`, `.png`, `.heic`).
- Oppure, in un secondo momento, dal menu **⋯ → Imposta come visualizzatore predefinito...**
- Oppure tasto destro su un'immagine → **Apri con → Scegli un'altra app → CorbolImg**, con *Sempre*.

## Aggiornare
Il modo più semplice è dal menu **⋯ → Controlla aggiornamenti**: CorbolImg cerca la nuova versione su GitHub, scarica l'installer, ne verifica l'impronta SHA-256 e lo avvia.

In alternativa scarica il nuovo installer e avvialo. Il pulsante indica cosa succederà:

| Pulsante | Significato |
|---|---|
| **Installa** | CorbolImg non è installata |
| **Aggiorna** | è installata una versione più vecchia |
| **Reinstalla** | è già installata la stessa versione |
| **Installa comunque** | è installata una versione **più recente**: attenzione, tornerai indietro |

L'installer chiude CorbolImg se è aperta, sostituisce i file e **mantiene le impostazioni** e le scelte fatte (Apri con, Invia a, collegamento sul desktop).

## Passaggio da AppImg a CorbolImg
Fino alla versione 1.3.0 l'app si chiamava **AppImg**. Per passare al nome nuovo basta aggiornare come al solito (dal menu di AppImg, oppure avviando l'installer di CorbolImg). L'installer:
- chiude AppImg e sposta impostazioni e Real-ESRGAN scaricato nelle cartelle nuove (`%APPDATA%\CorbolImg`, `%LOCALAPPDATA%\CorbolImg`);
- toglie la vecchia installazione: cartella del programma, collegamenti, *Invia a → AppImg*, voce in *App installate*;
- mantiene le scelte fatte: *Invia a*, registrazione come visualizzatore (*Apri con*, *App predefinite*), collegamento sul desktop;
- se avevi scelto AppImg come app predefinita per le immagini, la scelta resta e apre CorbolImg;
- fa aprire CorbolImg all'icona fissata sulla barra delle applicazioni.

Le chiavi API dell'assistente restano valide. Se l'icona fissata mostra ancora il nome AppImg, toglila e fissa di nuovo CorbolImg dal menu Start.

## Disinstallare
**Impostazioni → App → App installate → CorbolImg → Disinstalla**.

Vengono rimossi il programma, i collegamenti (menu Start, desktop, Invia a), la registrazione in *Apri con* / *App predefinite*, le impostazioni e Real-ESRGAN, se era stato scaricato per la [[Griglia IA|Griglia-IA]]. Le tue immagini non vengono toccate.
