**Italiano** · [English](Enterprise-deployment)

# Distribuzione aziendale

CorbolImg si installa **per utente**, senza permessi di amministratore. Va quindi eseguita nel contesto dell'utente (script di logon, Intune "User context", ecc.), non come SYSTEM.

## Comandi
| Operazione | Comando | Exit code |
|---|---|---|
| Installazione / aggiornamento silenzioso | `CorbolImg-Setup-X.Y.Z.exe /silent` | 0 = ok, 3 = saltata (installata una versione più recente), 2 = errore |
| Forzare un downgrade | `CorbolImg-Setup-X.Y.Z.exe /silent /force` | 0 = ok |
| Disinstallazione silenziosa | `"%LOCALAPPDATA%\Programs\CorbolImg\Uninstall.exe" /uninstall /silent` | 0 = ok |

In modalità silenziosa:
- *Apri con* e *Invia a* vengono attivati alla prima installazione e mantenuti come sono negli aggiornamenti;
- il collegamento sul desktop non viene creato (se esiste già, viene mantenuto);
- se è installata **AppImg** (il nome precedente, fino alla 1.3.0) viene sostituita da CorbolImg, mantenendo dati e scelte: vedi [[Installazione|Installazione#passaggio-da-appimg-a-corbolimg]];
- CorbolImg **non** viene avviata al termine.

## App predefinita
L'installer registra CorbolImg come visualizzatore disponibile (*Apri con*, *App predefinite*) ma **non** la imposta come predefinita: Windows lo consente solo all'utente. Per impostarla su molti PC si usa il file XML delle associazioni predefinite (criterio di gruppo *Imposta un file di configurazione delle associazioni predefinite*, o `Dism /Import-DefaultAppAssociations`) con il ProgID `AppImg.Image` (rimasto dal nome precedente, così resta valida l'app predefinita già scelta), ad esempio:
```xml
<Association Identifier=".jpg" ProgId="AppImg.Image" ApplicationName="CorbolImg" />
```

## Cosa viene scritto
| Elemento | Percorso |
|---|---|
| Programma | `%LOCALAPPDATA%\Programs\CorbolImg\CorbolImg.exe`, `Uninstall.exe` |
| Menu Start | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\CorbolImg.lnk` |
| Invia a | `%APPDATA%\Microsoft\Windows\SendTo\CorbolImg.lnk` (avvia `CorbolImg.exe /convert`) |
| Tipo di file | `HKCU\Software\Classes\AppImg.Image`, `HKCU\Software\Classes\Applications\CorbolImg.exe` |
| Apri con | valore `AppImg.Image` in `HKCU\Software\Classes\<estensione>\OpenWithProgids` |
| App predefinite | `HKCU\Software\CorbolImg\Capabilities`, `HKCU\Software\RegisteredApplications\CorbolImg` |
| App installate | `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\CorbolImg` |
| Impostazioni | `%APPDATA%\CorbolImg\settings.txt` (le chiavi API dell'assistente sono cifrate con DPAPI) |
| Real-ESRGAN (solo se usato) | `%LOCALAPPDATA%\CorbolImg\realesrgan` (scaricato al primo uso della [[Griglia IA|Griglia-IA]]) |

La disinstallazione rimuove tutti questi elementi.

## Lingua
CorbolImg e l'installer seguono la lingua di Windows (italiano, inglese o un'altra lingua inclusa; altrimenti inglese). Per imporre una lingua scrivi `lang=it` o `lang=en` in `%APPDATA%\CorbolImg\settings.txt` prima dell'installazione: la usano sia l'installer sia l'app. Vedi [[Lingue e traduzioni|Lingue-e-traduzioni]].

## Rilevare la versione installata
```powershell
(Get-Item "$env:LOCALAPPDATA\Programs\CorbolImg\CorbolImg.exe").VersionInfo.FileVersion
# oppure
(Get-ItemProperty HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\CorbolImg).DisplayVersion
```

## Rete
CorbolImg non fa traffico di rete, salvo:
- **aggiornamenti** (solo su richiesta o con il controllo automatico attivo): HTTPS verso `api.github.com`; il download dell'installer arriva da `github.com` / `objects.githubusercontent.com`;
- **mappa** della posizione GPS: apre OpenStreetMap nel browser, solo se l'utente clicca il link;
- **Real-ESRGAN** (Griglia IA): download unico, dopo conferma, da `github.com` / `objects.githubusercontent.com`; poi gira in locale sulla GPU (Vulkan);
- **assistente** della Griglia IA, solo se l'utente lo usa: Claude Code (il programma `claude` installato), `api.anthropic.com` oppure l'indirizzo compatibile OpenAI configurato. Riceve il testo della richiesta e, salvo `ai.sendImage=0` in `settings.txt`, una vista ridotta della scacchiera.

La dettatura della Griglia IA è quella vocale di Windows (Win+H): CorbolImg non accede al microfono, il riconoscimento segue le impostazioni di Windows.

Per gestire gli aggiornamenti centralmente lascia spento il controllo automatico (è il default, `autoUpdate=0` in `settings.txt`) e distribuisci le nuove versioni con `/silent`.

## Codec
Per leggere HEIC, WebP, AVIF e RAW servono le estensioni del Microsoft Store (vedi [[Formati supportati|Formati-supportati]]); in azienda si possono distribuire con Intune o con il Microsoft Store for Business / `winget`.
