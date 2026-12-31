# SC Wrist Companion

[![Latest release](https://img.shields.io/github/v/release/Tzune85/sc-wrist-companion-download?label=Windows%20x64)](https://github.com/Tzune85/sc-wrist-companion-download/releases/latest)

[Italiano](#italiano) · [English](#english) · [Windows releases](https://github.com/Tzune85/sc-wrist-companion-download/releases) · [Support](https://github.com/Tzune85/sc-wrist-companion-download/issues)

## Italiano

SC Wrist Companion porta la telemetria di Star Citizen al polso. Leggi la bussola, verifica il carrello in atterraggio e ricevi avvisi con vibrazione quando il carburante scende in riserva. Il companion Windows legge i dati del gioco e li invia all’app Wear OS sulla rete locale.

### Disponibilità

**[Scarica l’installer per Windows x64](https://github.com/Tzune85/sc-wrist-companion-download/releases/latest)** · [SHA256SUMS](https://github.com/Tzune85/sc-wrist-companion-download/releases/latest/download/SHA256SUMS)

Per vedere i dati al polso serve anche l’app Wear OS, attualmente in **test chiuso su Google Play**. Se hai ricevuto un invito, aderisci al test con l’account Google abilitato e installa l’app sull’orologio.

### Licenza e privacy

SC Wrist Companion è un progetto gratuito, indipendente e non ufficiale. Roberts Space Industries e Cloud Imperium Games non lo approvano né forniscono assistenza.

La [licenza per uso personale gratuito](LICENSE) copre le parti originali delle due app. Il codice sorgente resta privato. I materiali dell’SDK Star Citizen e gli altri componenti di terzi conservano le proprie licenze. Gli [avvisi di terze parti per Windows](THIRD-PARTY-NOTICES.txt) includono la licenza dell’SDK e le modifiche apportate. Dopo l’installazione della 0.8.1 trovi `THIRD-PARTY-NOTICES.txt` nella cartella del programma. La licenza del progetto è disponibile qui prima del download.

Per assistenza e richieste sulla privacy scrivi a [support@tzune.dev](mailto:support@tzune.dev).

Il companion legge la telemetria di Star Citizen in sola lettura e la invia sulla rete locale al Watch abbinato. La passphrase resta sul PC. Se la salvi, Windows la conserva in Gestione credenziali. Versione del gioco e connessione possono causare ritardi o dati mancanti. [Configurazione e limiti](https://tzune.dev/scwristcompanion/it/) · [Informativa privacy e cancellazione dei dati](https://tzune.dev/scwristcompanion/privacy/it/)

### Installazione su Windows

1. Apri l’[ultima release](https://github.com/Tzune85/sc-wrist-companion-download/releases/latest) e scarica dagli allegati (**Assets**) il file `.exe` e `SHA256SUMS` nella stessa cartella.
2. Apri PowerShell in quella cartella ed esegui il comando seguente.

   ```powershell
   Get-FileHash -Path .\SCWristCompanion-Setup-*.exe -Algorithm SHA256 | Format-List Path, Hash
   ```

3. Cerca in `SHA256SUMS` il nome del file che hai scaricato. Se il codice accanto al nome coincide con `Hash`, avvia l’installer e segui le istruzioni. Maiuscole e minuscole sono equivalenti.
4. Dal menu Start apri **SC Wrist Companion**. La guida riporta i nomi dei comandi in inglese.

### Prima di iniziare

- Usa una versione di Star Citizen con **Game Telemetry** disponibile e attiva. Alcune versioni del gioco possono disabilitare il servizio o fornire solo parte dei dati.
- Collega il PC e l’orologio alla stessa rete domestica. Il PC può usare Ethernet. Attiva il Wi-Fi sull’orologio.
- Le prove al polso sono state eseguite su **OnePlus Watch 2R**. Per altri modelli verifica la compatibilità su Google Play.

### Abbinamento con Wear OS

1. Dal Play Store installa **SC Wrist Companion** sul Watch con l’account che ha aderito al test chiuso.
2. Nelle opzioni di Star Citizen apri **Comms, FOIP, VR & Head Tracking**. Attiva **Game Telemetry**, imposta **Local Services Access** su **Local Only** e lascia disattivato **Game Telemetry Actions**.
3. Copia la **Game Telemetry Passphrase**. Sul PC apri **Settings**, incolla la passphrase, premi **Save** e poi **Start Bridge**. Il bridge collega il gioco all’orologio.
4. Sul PC premi **Pair Watch**. Sul Watch tocca **Pair with PC → Find PC**, scegli il computer e inserisci il codice di sei cifre entro tre minuti.
5. Sul Watch tocca **Start Bridge** e consenti le notifiche. Puoi provare il collegamento anche a gioco chiuso. Quando sul PC compare **CONNECTED**, premi **Send Test Alert**. Sul Watch compare **TEST ALERT**. La vibrazione segue le impostazioni di Wear OS e Non disturbare.

### Durante il gioco

Alle sessioni successive avvia il bridge sul PC e sul Watch. Scorri tra le schermate dell’app o attiva **Auto HUD** nelle impostazioni per cambiare vista in base alla situazione. Per disconnettere solo l’orologio, tocca la barra di stato e scegli **Stop Bridge**.

- **OFFLINE** nel menu o durante il caricamento può essere normale. Se il Watch non trova il PC, controlla Wi-Fi, isolamento dei dispositivi sul router e firewall Windows sulla rete privata (TCP 9443 e UDP 5353).
- **N/A** indica un dato mancante. **STALE** indica che gli aggiornamenti sono in ritardo. Se il Watch è connesso ma mancano i dati, entra in gioco e verifica **Game Telemetry** e la passphrase salvata.

### Aggiornamenti e dati locali

Aggiorna il Watch da Google Play e il PC dagli allegati della release. Controlla nelle note quali versioni funzionano insieme. Se usavi una versione di prova, potrebbe essere necessario ripetere l’abbinamento.

Il companion accede alla telemetria in sola lettura e la invia direttamente al Watch abbinato sulla rete locale. Per rimuovere i dati, revoca l’abbinamento in **Manage Devices → Revoke** e cancella i dati dell’app sul Watch. Sul PC chiudi il companion ed elimina `SCWristCompanion/CIG/LIVE` da **Gestione credenziali → Credenziali Windows → Credenziali generiche**. Per azzerare anche identità, abbinamenti e preferenze del PC, elimina la cartella `%AppData%\SCWristCompanion`. Dovrai riabbinare tutti gli orologi.

### Assistenza

[Segnala un problema](https://github.com/Tzune85/sc-wrist-companion-download/issues) indicando modello del Watch, versioni delle due app, versione del gioco e passaggi per riprodurlo. Le segnalazioni sono pubbliche. Oscura passphrase, codici di abbinamento e dati personali nelle schermate.

---

## English

SC Wrist Companion brings Star Citizen telemetry to your wrist. Check your heading, monitor landing gear on approach and get vibration alerts for low fuel. The Windows companion reads game data and sends it to the Wear OS app over your local network.

### Availability

**[Download the Windows x64 installer](https://github.com/Tzune85/sc-wrist-companion-download/releases/latest)** · [SHA256SUMS](https://github.com/Tzune85/sc-wrist-companion-download/releases/latest/download/SHA256SUMS)

To see telemetry on your wrist, you also need the Wear OS app, currently in **closed testing on Google Play**. If invited, join the test with your approved Google account and install the app on your watch.

### Licence and privacy

SC Wrist Companion is a free, independent, unofficial project. Neither Roberts Space Industries nor Cloud Imperium Games endorses or supports it.

The [free personal use licence](LICENSE) covers the original parts of both apps. The source code remains private. The Star Citizen SDK materials and other third-party components retain their own licences. The [Windows third-party notices](THIRD-PARTY-NOTICES.txt) include the SDK licence and a description of the changes. Windows version 0.8.1 installs `THIRD-PARTY-NOTICES.txt` in the application folder. You can read the project licence here before downloading.

For private support and privacy requests, email [support@tzune.dev](mailto:support@tzune.dev).

The companion reads Star Citizen telemetry and sends it over your local network to the paired watch. Your passphrase stays on your PC. If you save it, Windows stores it in Credential Manager. Game builds and connection quality can affect data availability and timing. [Setup and limitations](https://tzune.dev/scwristcompanion/) · [Privacy and data deletion](https://tzune.dev/scwristcompanion/privacy/)

### Windows installation

1. Open the [latest release](https://github.com/Tzune85/sc-wrist-companion-download/releases/latest) and download the `.exe` installer and `SHA256SUMS` from **Assets** to the same folder.
2. Open PowerShell in that folder and run the following command.

   ```powershell
   Get-FileHash -Path .\SCWristCompanion-Setup-*.exe -Algorithm SHA256 | Format-List Path, Hash
   ```

3. Find the downloaded file’s name in `SHA256SUMS`. If the code next to it matches `Hash`, run the installer and follow the prompts. Letter case doesn’t matter.
4. Open **SC Wrist Companion** from the Start menu.

### Before you start

- Use a Star Citizen build with **Game Telemetry** available and enabled. Some builds may disable the service or provide only some readings.
- Connect the PC and watch to the same home network. The PC can use Ethernet. Enable Wi-Fi on the watch.
- We tested the app on a **OnePlus Watch 2R**. For other models, check compatibility on Google Play.

### Pairing with Wear OS

1. Install **SC Wrist Companion** on the watch from Google Play using the account you enrolled in the closed test.
2. In Star Citizen, open **Options → Comms, FOIP, VR & Head Tracking**. Enable **Game Telemetry**, set **Local Services Access** to **Local Only** and leave **Game Telemetry Actions** off.
3. Copy the **Game Telemetry Passphrase**. In the Windows companion, open **Settings**, paste the passphrase, select **Save** and then **Start Bridge**. The bridge connects the game to your watch.
4. Select **Pair Watch** on the PC. On the watch, tap **Pair with PC → Find PC**, select your computer and enter the six-digit code within three minutes.
5. Tap **Start Bridge** on the watch and allow notifications. You can test the connection with the game closed. Once the PC shows **CONNECTED**, select **Send Test Alert** on the PC. The watch displays **TEST ALERT**. Vibration follows your Wear OS and Do Not Disturb settings.

### Playing a session

Next time, start the bridge on the PC and watch. Swipe between dashboards in the app or enable **Auto HUD** in settings to switch views automatically. To disconnect just the watch, tap the status bar and choose **Stop Bridge**.

- **OFFLINE** can be normal in menus or while loading. If the watch can’t find the PC, check Wi-Fi, client isolation on your router and Windows Firewall on your private network (TCP 9443 and UDP 5353).
- **N/A** means a reading is unavailable. **STALE** means updates are overdue. If the watch is connected but readings are missing, enter the game and check **Game Telemetry** and the saved passphrase.

### Updates and local data

Update the watch through Google Play and the PC from the release assets. Check the release notes for compatible versions. If you used a test build, you may need to pair again.

The companion uses read-only access to game telemetry and sends it directly to the paired watch over your local network. To remove your data, revoke pairing in **Manage Devices → Revoke** and clear the app’s storage on the watch. On the PC, exit the companion and remove `SCWristCompanion/CIG/LIVE` from **Credential Manager → Windows Credentials → Generic Credentials**. To reset the PC identity, pairings and preferences, delete the `%AppData%\SCWristCompanion` folder. You’ll need to pair every watch again.

### Support

[Report an issue](https://github.com/Tzune85/sc-wrist-companion-download/issues) with your watch model, both app versions, game build and steps to reproduce the problem. Reports are public. Hide passphrases, pairing codes and personal information in screenshots.
