<div align="center">

<img src="app-icon.png" alt="SideInstaller" width="120" />

# SideInstaller

**Installa SideStore e LiveContainer direttamente sul tuo iPhone. Senza PC.**

[![Install](https://img.shields.io/badge/Install-SideInstaller-2ea44f?style=for-the-badge)](https://sideinstaller.net/)
[![Version](https://img.shields.io/badge/version-2.4.1-2669ed?style=for-the-badge)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-iOS-lightgrey?style=for-the-badge&logo=apple)](#requisiti)
[![License](https://img.shields.io/badge/license-Custom-orange?style=for-the-badge)](LICENSE.md)

🌐 **Language / 语言:** [English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Tiếng Việt](README.vi.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Português](README.pt-BR.md) · [Türkçe](README.tr.md)

</div>

---

> [!CAUTION]
> **Installa SideInstaller solo dalla fonte ufficiale.**
>
> Questo progetto è open source, il che significa che chiunque può fare un fork del codice, inserire un ladro di credenziali che
> carica il tuo Apple ID e la tua password sul proprio server, ricompilarlo e redistribuirlo con lo stesso nome e la stessa icona. Un fork malevolo appare identico alla vera app dall'esterno.
>
> Le **uniche** build che pubblico sono:
> - **Sito web:** https://sideinstaller.net/
> - **Repository:** https://github.com/FrizzleM/SideInstaller
>
> Non installare SideInstaller da nessun altro sito, sorgente AltStore, canale Telegram, server Discord,
> repo di app o mirror, per quanto possa sembrare ufficiale. Anche redistribuire le mie build senza consenso esplicito è vietato
> dalla [licenza](LICENSE.md).
>
> Esiste un sito finto chiamato "sideinstaller.com". Questo sito **non è legittimo** e probabilmente fornisce malware. Assicurati
> di scaricare solo dalle **fonti ufficiali** indicate sopra.

> [!NOTE]
> **Informazioni su questo fork — solo documentazione.** Questo fork esiste soltanto per tradurre e chiarire queste
> istruzioni. Non compila e non distribuisce **alcun binario dell'app**; ogni link di download punta ancora alle fonti
> ufficiali sopra. Il codice sorgente dell'app qui è invariato. Prendi sempre l'app vera da
> https://sideinstaller.net/ — mai da un fork, un mirror o un IPA ricompilato.

---

## Che cos'è

SideStore e LiveContainer sono attualmente il modo migliore per fare sideloading su iOS. Però c'è un grande problema: installarli richiede un PC, che molte persone non hanno. Per questo ho creato SideInstaller, un'app iOS gratuita e open source che li installa direttamente sul tuo iPhone, senza bisogno di un PC.

SideInstaller gestisce l'intera configurazione direttamente sul dispositivo. Si occupa dell'abbinamento, della provisioning e dell'installazione — i passaggi che normalmente ti costringono a collegare un computer e usare strumenti desktop — tutto da una sola app che gira sul telefono stesso. Quando ha finito, ottieni un SideStore e un LiveContainer perfettamente funzionanti, pronti per fare sideloading delle tue app.

Il tutto è pensato per essere semplice. Nessuna configurazione complicata, nessuna riga di comando e nessun bisogno di capire come funziona la macchina sottostante. Ti limiti ad aprire l'app, seguire qualche passaggio e lasciarle fare il resto. Per chiunque abbia sempre voluto fare sideloading senza avere un Mac o un PC, questo elimina il maggiore ostacolo per iniziare.

E siccome è open source, non devi prendere tutto sulla mia parola. Il codice completo è disponibile perché chiunque lo legga, lo verifichi o ci contribuisca, così puoi vedere esattamente cosa gira sul tuo dispositivo.

## Requisiti

- Un iPhone o un iPad con iOS 27+ (iOS 17.4+ con un file di abbinamento creato su un computer; da iOS 26.4, un [file di abbinamento remoto](#ios-264-a-26x-un-file-di-abbinamento-remoto))
- Wi-Fi (solo la prima volta)
- Le tue credenziali Apple (non raccolte)


## Come usarlo

[siboot](https://github.com/FrizzleM/siboot) installa SideInstaller dall'iPhone stesso, firmato con il tuo account Apple: nessun computer e nessun certificato. È un solo comando in a-Shell mini (o a-Shell), con LocalDevVPN collegato. Serve iOS 27 o successivo, Wi-Fi e Developer Mode attivo. Il sito [sideinstaller.net](https://sideinstaller.net/install.html) mostra gli stessi passaggi.

1. **Ottieni le app.** Installa [a-Shell mini](https://apps.apple.com/app/id1543537943) e
   [LocalDevVPN](https://apps.apple.com/app/id6755608044), entrambe gratuite sull'App Store. Anche
   [a-Shell](https://apps.apple.com/app/id1473805438) completa va bene.
2. **Attiva Developer Mode** in Impostazioni › Privacy e sicurezza › Developer Mode, poi riavvia. Non
   c'è ancora? Comparirà quando siboot è pronto ad abbinare, quindi attivala in quel momento.
3. **Esegui siboot.** Collega LocalDevVPN, poi apri a-Shell mini, incolla questo e premi Invio:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh
   ```

   Installa siboot e apre la sua pagina in a-Shell. Tocca **Consenti** quando a-Shell chiede la rete
   locale. Scegli SideInstaller nella scheda Installazione e tocca **Installa**. La prima volta, abbina l'iPhone a se stesso: fai tap su **Start pairing** (una Picture in Picture tiene in esecuzione siboot e mostra il codice), apri
   **Impostazioni › Privacy e sicurezza › Developer Mode**, scorri in fondo, tocca
   **Pair with siboot** e inserisci il codice di sblocco e il codice a 6 cifre. Torna in a-Shell quando
   Impostazioni dice che è abbinato (in seguito le esecuzioni usano l'abbinamento salvato). Poi inserisci l'email, la
   password e il codice di verifica del tuo account Apple. La prima volta, affida il tuo account Apple in **Impostazioni ›
   Generali › VPN e gestione dispositivi**. Tieni a-Shell aperto mentre siboot lavora; in seguito basta digitare
   `siboot` in esso.
4. **Apri SideInstaller.** Con LocalDevVPN collegato, accedi con il tuo account Apple e tocca
   **Installa SideStore** o **Installa SideStore + LiveContainer**.

### Versioni precedenti: certificati enterprise

Prima di iOS 27, oppure se siboot non funziona per te, installa SideInstaller con uno dei certificati enterprise su
[sideinstaller.net/#legacy](https://sideinstaller.net/#legacy) invece, poi continua dal
passaggio 4.

### Link

SideInstaller apre tre tipi di link `sideinstaller://` e chiede prima di agire su ciascuno:

- `sideinstaller://install?url=<percent-encoded https link to an .ipa>` scarica l'IPA come
  .ipa personalizzato e lo installa, per le installazioni con un tocco da un sito web.
- `sideinstaller://pairingFile?data=<base64 pairing file>` importa un file di abbinamento. SideStore ne
  invia uno quando lo chiedi con `sidestore://pairing?urlname=sideinstaller`, ed è quello che fa **Prendilo da SideStore**
  nella scheda File di abbinamento.
- `sideinstaller://certificate?data=<base64 PKCS#12>&password=<password>` fa sì che SideInstaller firmi
  con quel certificato da allora in poi, una volta che Apple lo elenca tra i certificati del tuo Apple ID.
  **Usa SideStore's certificate** (nel popup "Esiste già un certificato" e nella pagina Certificati) chiede a SideStore il
  proprio con
  `sidestore://certificate?callback_template=sideinstaller://certificate?data=$(BASE64_CERT)&password=$(PASSWORD)`
  (codificato in percentuale), così il certificato di un Apple ID gratuito serve entrambe le app. Quella risposta è l'unico
  link che non chiede più nulla: SideStore ha appena chiesto se esportarlo.

Discord e la maggior parte delle app di chat rendono toccabili solo i link `https://`, quindi per pubblicare lì
un link di installazione usa
`https://sideinstaller.net/open.html?url=<percent-encoded https link to an .ipa>`. Quella pagina mostra
da dove viene scaricato l'IPA e lo passa a `sideinstaller://install`, con un pulsante per quando iOS
non apre l'app da solo.

### Shortcuts

Gli strumenti di SideInstaller sono azioni dell'app Comandi Rapidi, quindi una scorciatoia, un'automazione,
il pulsante Azione o Siri possono eseguirle:

- **Spoofing della posizione:** Set Location (un luogo scelto sulla mappa, un indirizzo o una posizione da
  un'altra azione), Set Location to Coordinates, Set Location to Saved Place, Reset Location, Get
  Spoofed Location, Is Location Spoofed, Play GPX Route, Travel to Place (un percorso pianificato su
  OpenStreetMap, percorso a piedi, in bici o in auto al limite di velocità di ogni strada), Stop Route,
  Save Place e Delete Saved Place.
- **App sideloadate:** Get Sideloaded Apps (ognuna con il giorno di scadenza e i giorni rimasti),
  Refresh All Apps e Refresh App.
- **Installazione:** Install App (SideStore, LiveContainer + SideStore, Madeira o AltStore, stabile o
  nightly), Install IPA e Install IPA from URL. Queste aprono SideInstaller, perché un'installazione può
  fermarsi a chiedere qualcosa lì.
- **Abbinamento e il resto:** Get Pairing File, Import Pairing File, Install Pairing File into Apps,
  Show Developer Mode in Settings, Is LocalDevVPN Connected, Connect LocalDevVPN e Get Activity
  Log.

Le altre azioni girano in background, tramite LocalDevVPN come le pagine stesse dell'app, quindi il tunnel
deve essere attivo: connettila prima (l'azione VPN di Comandi Rapidi può farlo) oppure attiva
**Avvia LocalDevVPN quando serve**, e l'azione chiederà di continuare in SideInstaller per collegarla. Una posizione impostata da una
scorciatoia resta impostata fino a Reset Location: SideInstaller continua a girare in background per mantenerla,
come quando ne imposti una dall'app. Siri riconosce "Spoof my location to *saved place* with
SideInstaller", "Reset my location with SideInstaller" e "Refresh my apps with
SideInstaller". I nomi delle azioni sono in inglese; ciò che dicono quando girano è nella lingua di SideInstaller.


## Compatibilità

| iOS | È compatibile? |
| --- | --- |
| 27+ | ✅ Sì |
| 26.4 - 26.7 | ⚠️ Sì, ma serve un [file di abbinamento remoto](#ios-264-a-26x-un-file-di-abbinamento-remoto), e quindi un PC |
| 17.4 - 26.3 | ⚠️ Sì, ma serve un [file di abbinamento](https://docs.sidestore.io/docs/advanced/alternative#pairing), e quindi un PC |
| <17.4 | ❌ No |

### iOS 26.4 a 26.x: un file di abbinamento remoto

Da iOS 26.4, l'iPhone chiude la connessione con i file di abbinamento lockdown (di jitterbugpair,
`pymobiledevice3 lockdown pair` o **Lockdown** di idevice_pair) appena passano da LocalDevVPN, quindi non
possono più essere usati sull'iPhone, per quanto nuovi. Un file di abbinamento remoto (RPPairing) funziona
ancora:

1. Su un Mac, un PC Windows o un computer Linux, apri [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases/latest)
   e collega l'iPhone. Tocca **Trust** se te lo chiede.
2. Seleziona l'iPhone, scegli **Remote pairing**, clicca **Create** e tieni l'iPhone sbloccato fino
   al termine.
3. Clicca **Save to file…** e invia il file all'iPhone con AirDrop, iCloud Drive o un cavo.
4. In SideInstaller, tocca **Importa il file di abbinamento** (oppure **Sostituisci**) e scegliolo.

Un file di abbinamento esportato da [iLoader](https://github.com/nab138/iloader) (**Manage Pairing File** ›
**Export**) contiene entrambi i tipi e funziona ugualmente.


## SideInstaller è sicuro?

SideInstaller è realizzato con attenzione a sicurezza e privacy. L'app è completamente locale e open source, il che significa che
chiunque può ispezionare esattamente cosa fa.

**Le tue credenziali Apple non lasciano mai il dispositivo.** Vengono usate localmente, solo per firmare e installare le
tue app, e non vengono mai trasmesse, registrate o raccolte in alcun modo.

**Nessun server, nessuna analisi, nessun account.** Non viene raccolto nulla e non c'è niente a cui iscriversi.

**Interamente verificabile.** Ogni riga può essere controllata nel codice sorgente.

> [!WARNING]
> Tutto quanto sopra è vero per **questo** repository e per le build pubblicate da qui. **Non** è una
> garanzia che valga per fork, IPA rifirmati o copie trovate altrove: questi possono essere modificati per rubare
> l'Apple ID che inserisci. Se non l'hai presa da
> https://sideinstaller.net/, non affidargli le tue
> credenziali.

## Struttura del progetto

| Percorso | Cosa contiene |
| :-- | :-- |
| `ios-app/` | L'app SwiftUI — interfaccia, motore di installazione, gestione dei certificati, traduzioni |
| `ios-live-activity/` | L'estensione widget che mostra il codice di abbinamento nella Dynamic Island e sulla schermata di blocco |
| `ios-tests/` | I test unitari dell'app (`SideInstallerTests`) |
| `rust-core/` | Il core Rust compilato in `SideInstallerFFI.xcframework` |
| `scripts/` | Script di build, verifica e rilascio |
| `.github/` | Workflow che verificano le pull request, compilano l'IPA non firmata, la pubblicano come release e la passano al firmatario |

Le build firmate e la pagina di installazione si trovano in [FrizzleM/SideInstaller-Signed](https://github.com/FrizzleM/SideInstaller-Signed):
firma l'IPA di ogni release con ogni certificato, allega le IPA firmate a una release propria e
distribuisce [sideinstaller.net](https://sideinstaller.net/). Nessuna IPA viene mai inclusa in nessuno dei due repository.

siboot, che installa SideInstaller [dall'iPhone stesso](#come-usarlo),
si trova in [FrizzleM/siboot](https://github.com/FrizzleM/siboot). Dal 2.0.0 è un programma Python per
a-Shell con il proprio motore, quindi una modifica qui non lo raggiunge. La sua build rootshell, ormai scartata, compilava
le crate vendorizzate di questo repository tramite un submodule fissato a un singolo commit.

## Contribuire

Segnalazioni e pull request sono benvenute. Se stai segnalando un bug, includi la tua versione di iOS, la versione
dell'app e il passaggio in cui si è verificato.

Ogni pull request viene verificata dal workflow `checks`: i test e clippy di Rust, una build per simulatore
con i test unitari dell'app e le traduzioni (una stringa aggiunta all'app deve avere una voce in ogni
`ios-app/*Strings.swift`). Gli stessi controlli girano su un Mac con `scripts/test-rust.sh`,
`scripts/check-ios.sh` (in un clone pulito, perché genera il progetto Xcode) e
`scripts/check_translations.py`.

## Licenza

Vedi [LICENSE.md](LICENSE.md). In breve: puoi leggere, modificare e condividere il **codice sorgente**, con
attribuzione, per scopi non commerciali. Redistribuire le build ufficiali (IPA) o monetizzare il progetto in
qualsiasi forma richiede il permesso scritto.

<div align="center">

**SideInstaller di [FrizzleM](https://github.com/FrizzleM)** · Le traduzioni della documentazione in questo fork sono contributi della comunità; l'app resta © FrizzleM.

</div>
