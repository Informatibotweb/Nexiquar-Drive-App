# Nexiquar Drive — app nativa

App **nativa** (niente browser, niente WebView) per Android, Linux, Windows e macOS.
Stesso backend del sito NexiCloud Drive: account Nexiquar, indice fissato nel
canale Telegram del bot Nexiquar Cloud, file cifrati AES-256-GCM (nexqenc-v1)
prima di lasciare il dispositivo. I file caricati dall'app si vedono sul sito
e viceversa.

## Funzioni
- **Nuove icone estensioni liquid glass** (v1.8.4): create da zero per
  video, audio, immagini, archivi ZIP/RAR, testo TXT/MD, codice,
  eseguibili EXE/APK/DEB, ISO, font, modelli 3D ed EPUB, più cartella
  e file generico; Word/Excel/PowerPoint/PDF usano i loghi app
  NexiOffice senza nero. Stessa mappa su sito Drive, Android e desktop.
- **Loghi definitivi senza nero + icone Foto liquid glass** (v1.8.3):
  icone file Word/Excel/PowerPoint/PDF = loghi NexiOffice definitivi
  senza sfondo nero (squircle liquid glass, angoli trasparenti);
  cartella/immagine/video/archivio rifatte dalle Foto_liquid_glass di
  Mattia senza nero (anello fotocamera crema, zip argento su viola
  vivido, cartella su squircle arancione), Android e desktop.
- **Icona liquid glass per ogni formato** (v1.8.0): aggiunte le icone
  mancanti audio, testo, codice e file generico, coerenti con quelle di
  Mattia (cartella, immagine, PDF, video, archivio, Word, Excel,
  PowerPoint). Mappa unica estensione/MIME -> icona nel core
  (`Preview.icona`), usata da Android e desktop e identica su
  drive.html (nexicloud.netlify.app): ogni file mostra la sua icona in
  elenco, griglia e anteprima, niente più glifi disegnati.
- **Liquid Glass senza linea nera + desktop vetro vero** (v1.7.0): Android
  rimossi stroke scuro quasi opaco (alpha sostituita da setAlpha) e ombre
  elevation dure sotto capsule chevron, cerchio ..., ricerca e tab bar;
  superfici traslucide con rim speculare bianco, rifrazione ciano/viola
  sottile e ombre chiarissime 0-2dp. Linux/desktop Finder chiaro con
  backdrop pastello sfocato in cache campionato alla posizione reale,
  rifrazione ai bordi, specular highlight, pill sidebar/segmented in
  vetro che scorrono, menu e dialoghi in vetro sullo snapshot sfocato
  della finestra, animazioni solo in transizione per PC deboli.
- **Icona Android liquid glass intera** (v1.6.3): adaptive icon rifatta
  come chiesto da Mattia — foreground con l'intero artwork inviato
  scalato a 66dp nella safe zone del canvas 108dp (bordo arrotondato,
  riflessi e spessore vetro non tagliati dalla maschera), background
  viola originale con gradiente e riflessi continui fino al bordo della
  maschera Xiaomi/HyperOS invece del viola piatto che toglieva l'effetto
  liquid glass ai bordi. Fallback legacy full-bleed senza cornice bianca.
- **Icone file liquid glass visibili** (v1.6.2): fix Android — in v1.6.1
  le icone fornite da Mattia erano nel pacchetto ma `IconTile.onDraw`
  non chiamava il loader e mostrava ancora i vecchi glifi in
  Recenti/Preferiti/Sfoglia/anteprima. Ora cartelle, immagini, PDF,
  video, archivi ZIP, Word, Excel e PowerPoint usano davvero le sue
  icone (Android + desktop); audio/testo/altro mantengono il glifo.
- **Icona full-bleed + UI Finder/Files rifinita** (v1.6.0): Android usa
  un'adaptive icon vera con fondo viola #1F0E20 campionato dall'artwork di
  Mattia e la sua nuvola originale grande nella maschera (niente cornice
  bianca su HyperOS), fallback legacy full-bleed. Desktop rifatto sulle
  misure Finder (sidebar 202px #ECECEC, toolbar 52px, traffic lights,
  griglia/elenco/path/status/inspector); Android sulle misure Files iOS
  (margini 20dp, Sfoglia 34 bold, ricerca 38dp, righe 44dp, tab capsula).
- **Nuovo logo** (v1.5.1): nuvola bianca 3D su viola scuro, più bella e
  studiata, scelta da Mattia, ovunque (Android launcher/login, Linux menu,
  Windows .ico, macOS .icns).
- **Grafica Finder/Files chiara** (v1.5.0): desktop come Finder macOS
  (sidebar grigia Preferiti/Posizioni, toolbar con chevron e toggle
  icone/elenco, griglia icone con pill blu di selezione, path bar e
  status bar); Android come Files iOS (Sfoglia, ricerca a capsula con
  dettatura, sezioni Posizioni/Tag a card bianche, tab bar flottante a
  capsula Recenti/Preferiti/Sfoglia, Recenti e Sul telefono veri).
  Icona di Mattia mantenuta ovunque.
- **Nuova icona** (v1.4.1): nuvola bianca su viola scuro scelta da Mattia,
  su Android (launcher e login), Linux (menu), Windows (.ico) e macOS (.icns).
- Login e registrazione account Nexiquar (stessi del sito)
- Lista file/cartelle, navigazione cartelle, ricerca, preferiti, cestino
- Upload cifrato (max 50 MB/file, limite Telegram), download decifrato (max 20 MB)
- Nuova cartella, rinomina, cestina/ripristina/elimina definitivo
- Desktop: trascina-e-rilascia per caricare; Android: selettore file, salva in Download
- **Android stile iOS Liquid Glass** (v1.4.0): titolo grande, lista raggruppata
  in un pannello vetro con icone file disegnate (niente emoji), tab bar
  flottante a capsula con pillola che scivola a molla, pulsante + circolare,
  anteprima a foglio che sale dal basso e si chiude trascinando giù, swipe
  sulle righe (sinistra opzioni, destra preferito), pull-to-refresh,
  transizioni cartelle/tab con spring smorzata, pillola di stato flottante.
  Blur reale RenderEffect API 31+ dietro tab bar/pannelli, rim speculare e
  rifrazione ai bordi. Include il fix Linux v1.3.1.
- **Fix Linux** (v1.3.1): permessi corretti nel .deb/tar.gz, icona di sistema e voce menu visibile all'utente normale; launcher risolve i symlink.
- **Vero Liquid Glass** (v1.3.0): vetro trasparente con blur reale dello
  sfondo aurora dietro le superfici (Android API 31+ RenderEffect, fallback
  frosted sotto; desktop blur campionato con cache), rifrazione/lente ai
  bordi, bordi luminosi speculari, riflessi diagonali, ombre morbide,
  animazioni elastiche (spring al tocco, shine, transizioni fluide),
  dialoghi di vetro con blur dietro la finestra, nuovo logo nuvola di
  vetro. Aurora animata lenta con auto-degrado su hardware debole.
- **Anteprima al clic sul file** (v1.2.0): immagini, testo/codice, PDF
  (Android: pagine vere con PdfRenderer; desktop: testo estratto), audio
  (Android: player in-app; desktop: WAV/AIFF in-app, altri formati con il
  lettore di sistema), video (Android: player in-app; desktop: lettore di
  sistema), documenti Office/OpenDocument come testo estratto, archivi ZIP
  come elenco. Dalla preview si può scaricare il file.
- **Pulsante ⬆ Aggiorna app** (login e schermata Drive, Android e desktop):
  controlla l'ultima release di `Informatibotweb/Nexiquar-Drive-App` su GitHub,
  scarica solo il pacchetto della propria piattaforma da github.com e lo
  verifica (dimensione + SHA-256 da digest GitHub e/o SHA256SUMS.txt) prima
  di installare. Android apre l'installer di sistema (chiede il consenso
  "installa app sconosciute" se serve); Linux .deb apre l'installer del
  sistema, tar.gz/Windows/macOS si auto-sostituiscono e riavviano l'app.

## Architettura
- `core/` — Java condiviso: client Telegram, JSON, cifratura PBKDF2/AES-GCM
  identica a drive.html (master key wrappata per account inclusa)
- `desktop/` — UI nativa Swing (Linux/Windows/macOS, runtime Temurin incluso)
- `android/` — UI nativa Android (Activity, nessun WebView)
- `tests/` — test offline con fake Telegram in-memory (22 controlli) + test updater
- `tools/build.py` — build completa di tutti i pacchetti in `dist/`

## Build
```sh
python3 tools/genera-config.py   # Config.java dal backend esistente
python3 tools/build.py           # APK + Linux tar.gz/.deb + Windows zip + macOS .app zip
```

## Note oneste
- Il token del bot è lo stesso già presente nel codice pubblico del sito
  (drive.html): l'app non aggiunge esposizione nuova, ma la rotazione del
  token + proxy server-side restano consigliate.
- Pacchetti desktop non firmati con certificati a pagamento: Windows/macOS
  possono mostrare l'avviso "app non riconosciuta" al primo avvio.
- APK firmato con chiave di rilascio locale generata in build/.
