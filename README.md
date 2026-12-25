<p align="center">
  <img src="docs/readme/hero.svg" width="100%" alt="Quaderno Appunti: note a mano per iPhone e iPad">
</p>

<p align="center">
  <img src="docs/readme/ticker.svg" width="100%" alt="SwiftUI · iPhone · iPad · Apple Pencil · PencilKit · PDF · iCloud Drive · ricerca nella scrittura">
</p>

<p align="center">
  <a href="https://github.com/TheBlackSide243/quaderno-appunti-ios/releases/latest"><img alt="Quaderno%20Appunti" src="https://img.shields.io/github/v/release/TheBlackSide243/quaderno-appunti-ios?style=flat-square&label=Quaderno%20Appunti&labelColor=0b0c18&color=FDE047"></a>
  <img alt="iPhone e iPad iOS 17+" src="https://img.shields.io/badge/iPhone%20e%20iPad-iOS%2017%2B-FDE047?style=flat-square&labelColor=0b0c18&logo=apple&logoColor=white">
  <img alt="Apple Pencil PencilKit" src="https://img.shields.io/badge/Apple%20Pencil-PencilKit-FDE047?style=flat-square&labelColor=0b0c18">
  <img alt="Italiano e inglese" src="https://img.shields.io/badge/lingue-IT%20%7C%20EN-FDE047?style=flat-square&labelColor=0b0c18">
</p>

<p align="center">
  <a href="https://testflight.apple.com/join/xCueWxv3"><img src="docs/readme/btn-testflight.svg" width="270" alt="TestFlight"></a>
  <a href="https://github.com/TheBlackSide243/quaderno-appunti-ios/releases/latest"><img src="docs/readme/btn-download.svg" width="270" alt="Download .ipa"></a>
</p>

App per iPhone e iPad (SwiftUI, iOS 17+) per prendere appunti a mano, nello stile dei quaderni
digitali: Apple Pencil o dito, quaderni con copertina, PDF da annotare e ricerca nella scrittura.

## Schermate

**iPhone**

<p>
  <img src="docs/screenshots/iphone-library.jpg" width="200" alt="Libreria su iPhone">
  <img src="docs/screenshots/iphone-editor.jpg" width="200" alt="Quaderno a righe con la barra strumenti">
  <img src="docs/screenshots/iphone-shapes.jpg" width="200" alt="Strumento Forme">
  <img src="docs/screenshots/iphone-new.jpg" width="200" alt="Nuovo quaderno">
  <img src="docs/screenshots/iphone-search.jpg" width="200" alt="Ricerca negli appunti">
  <img src="docs/screenshots/iphone-intro.jpg" width="200" alt="Introduzione al primo avvio">
</p>

**iPad**

| | |
|---|---|
| <img src="docs/screenshots/ipad-library.jpg" alt="Libreria su iPad"> | <img src="docs/screenshots/ipad-editor.jpg" alt="Appunti di fisica"> |
| Libreria: cartelle, copertine, prima pagina come copertina | Scrittura, evidenziatore, testo e disegni |
| <img src="docs/screenshots/ipad-pdf.jpg" alt="PDF annotato"> | <img src="docs/screenshots/ipad-math.jpg" alt="Grafico su carta a quadretti"> |
| PDF evidenziato e annotato | Carta a quadretti, grafico e area sotto la curva |
| <img src="docs/screenshots/ipad-shapes.jpg" alt="Forme: rettangoli, ellissi, frecce e linee"> | <img src="docs/screenshots/ipad-ocr.jpg" alt="Testo riconosciuto di una pagina"> |
| Forme: rettangoli, ellissi, frecce e linee | Testo riconosciuto della pagina, da copiare |
| <img src="docs/screenshots/ipad-new.jpg" alt="Nuovo quaderno su iPad"> | <img src="docs/screenshots/ipad-settings.jpg" alt="Impostazioni e iCloud Drive"> |
| Nuovo quaderno: copertina, carta e modelli | Impostazioni: salvataggio su iCloud Drive |

**iPhone Duo (chiuso)**

<p>
  <img src="docs/screenshots/duo-library.jpg" width="200" alt="Libreria sull'iPhone Duo chiuso">
  <img src="docs/screenshots/duo-editor.jpg" width="200" alt="Quaderno sull'iPhone Duo chiuso">
  <img src="docs/screenshots/duo-pdf.jpg" width="200" alt="PDF annotato sull'iPhone Duo chiuso">
  <img src="docs/screenshots/duo-shapes.jpg" width="200" alt="Forme sull'iPhone Duo chiuso">
</p>

<sub>Schermate dal simulatore iOS con quaderni d'esempio (la scrittura a mano è finta).</sub>

## Cosa fa

- **Libreria** a griglia o a elenco, ordinata per data, nome o tipo; cartelle, preferiti e un
  menu sotto ogni quaderno (rinomina, copertina, sposta, etichette, duplica, esporta, elimina).
  **Etichette** (Scuola, Lavoro…) con i pulsanti sopra lo scaffale per vedere solo quelle.
  I quaderni eliminati restano 30 giorni nel **cestino** (Impostazioni → Cestino).
- **Copertine** classiche (semplici, con elastico o con etichetta) e illustrate (onde, mosaico,
  pois, marmo, foglie, montagne, notte stellata, terrazzo, aurora), in 13 colori, oppure la prima
  pagina.
- **Pagine** bianche, a puntini, a quadretti, a righe, a righe strette, Cornell, elenco con
  caselle o pentagramma; carta bianca, avorio, gialla o grigia; A4 verticale/orizzontale,
  Lettera o quadrato. Griglia delle pagine per saltare, duplicare, spostare o eliminare;
  **segnalibri** per ritrovare subito le pagine importanti, **collegamenti** da un riquadro o
  una foto a un'altra pagina e una **pagina indice** con l'elenco delle pagine, ogni riga un
  collegamento.
- **Barra strumenti** sempre in vista: penna, matita, evidenziatore, gomma (tratto intero,
  piccola, grande), **forme** (linea, freccia, rettangolo, ellisse), lazo, mano per spostare
  testi e foto, **puntatore laser**, righello; tre spessori e tre colori per strumento più un colore a scelta,
  ricordati tra un quaderno e l'altro. Zoom a due dita, annulla/ripeti. Si cambia pagina anche
  tirando oltre la fine del foglio. Su iPad si può scrivere solo con la Pencil e scorrere col
  dito; il doppio tocco sulla Pencil passa alla gomma e torna indietro.
- **PDF**: importa un PDF come nuovo quaderno (anche con "Apri con" dall'app File) o aggiungine
  le pagine a un quaderno esistente, e scrivici sopra. Un quaderno si crea anche da foto o
  **scansionando un documento** con la fotocamera.
- **Da GoodNotes**: un file `.goodnotes` (aperto con "Condividi" o dall'app File, oppure con
  + → Importa da GoodNotes) diventa un quaderno con pagine, carta, scrittura, evidenziatore,
  forme, foto e riquadri di testo.
- **Studio**: **nastro adesivo** da mettere su date, definizioni o risposte e da scoprire con un
  tocco; **flashcard** fatte con un riquadro sulla domanda e uno sulla risposta, da ripassare con
  la ripetizione dilazionata (Di nuovo, Difficile, Bene, Facile); **presentazione** con la sola
  pagina a tutto schermo e il puntatore laser.
- **Forme perfette**: una linea, un rettangolo, un triangolo o un cerchio disegnati a mano diventano
  puliti tenendo ferma la penna un attimo alla fine. **Testo dalla scrittura**: un riquadro su una
  parte scritta a mano la trasforma in testo, da correggere, copiare o mettere al posto della scrittura.
- **Adesivi**: un album con 22 adesivi pronti e quelli che crei tu con un riquadro su qualsiasi
  parte della pagina, con lo sfondo trasparente. **Lavagna infinita**: una sola pagina che si
  allarga mentre scrivi vicino ai bordi. Su iPad un quaderno si apre anche in una **finestra**
  sua, per tenerne due affiancati.
- **Livelli** in ogni pagina, da aggiungere, nascondere, rinominare e riordinare. **Documenti di
  testo** scritti con la tastiera, con stili, grassetto, elenchi, elenchi da spuntare e colori,
  da esportare in PDF, RTF o testo semplice.
- **Assistente** con Apple Intelligence sul dispositivo (iOS 26): riassunti della pagina o del
  quaderno, quiz da aggiungere alle flashcard e risposte alle domande sugli appunti, con le
  pagine citate. **Controllo dell'ortografia** della scrittura a mano: le parole sconosciute si
  sottolineano e si correggono con un tocco.
- **Quaderni condivisi** con altre persone attraverso una cartella condivisa di iCloud Drive,
  aggiornati ogni pochi secondi. **Agende** dell'anno con i mesi e le settimane collegati tra loro.
- **Blocco con Face ID** per tutta l'app o per un solo quaderno; **penne nuove** (stilografica, tratto
  uniforme, pastello, acquerello); **carta scura** nera o blu notte per scrivere la sera; **carte
  personalizzate** da una foto o dalle pagine di un PDF; con l'**Apple Pencil Pro** una stretta apre una
  tavolozza rapida vicino alla punta; **Comandi Rapidi** e Siri per creare, aprire e ripassare.
- **Finestra di zoom** per scrivere in grande in una striscia in basso, che avanza da sola sulla
  riga; **lazo** che sposta, ingrandisce, ruota, ricolora, duplica e copia la scrittura scelta;
  **rivedi la lezione**: la scrittura ricompare mentre ascolti la registrazione; **versioni
  precedenti** di ogni pagina da ripristinare; **statistiche di studio** con i giorni di fila e un
  **timer di studio** di 25 minuti con le pause.
- **Quaderni condivisi unificati tratto per tratto**: se due persone scrivono sulla stessa pagina
  restano i tratti e i riquadri di entrambe (prima vinceva l'ultimo salvataggio). **Widget** per la
  schermata Home e la schermata di blocco: quaderno nuovo, ultimo quaderno, ripasso e ricerca a un tocco.
- **Spessori a scelta** per penna, matita, evidenziatore, gomma e forme: i tre spessori della barra
  si cambiano toccando di nuovo quello in uso, con un cursore e dodici misure pronte.
- **Copia della libreria** in un solo file (Impostazioni → Copia della libreria), da tenere in File o su
  un computer e da cui rimettere i quaderni che mancano; **scorciatoie da tastiera** su iPad (⌘Z, ⌘1–⌘9
  per gli strumenti, ⌘← ⌘→ per le pagine, ⌘F…); **anteprima della Pencil** sugli iPad che la sentono
  sopra lo schermo; **velocità di ascolto** delle registrazioni da 0,75× a 2×; **più pagine insieme**
  nella griglia, da segnare, duplicare, spostare, condividere in PDF o eliminare.
- **Testo e foto** sulla pagina: riquadri di testo (dimensione, grassetto, colore) e immagini,
  da trascinare e ridimensionare; **Incolla** mette sulla pagina il testo o l'immagine copiati.
- **Ricerca** nei titoli, nella scrittura a mano (riconosciuta sul dispositivo con Vision, in
  italiano e inglese), nei riquadri di testo e nel testo dei PDF, in tutta la libreria o solo
  nel quaderno aperto. **Testo riconosciuto** mostra il testo di una pagina, da copiare.
- **Registrazione audio** mentre scrivi, anche a schermo bloccato: toccando una parola scritta
  si sente cosa si diceva in quel momento.
- **Spotlight**: quaderni e testo delle pagine (anche scritto a mano) nella ricerca dell'iPhone.
- **Esporta** il quaderno o una pagina in PDF, o la pagina come immagine, da condividere,
  stampare o salvare in File.
- **Introduzione** in cinque schede al primo avvio, da rivedere quando si vuole dalle
  Impostazioni o dal "?" della libreria.
- In **italiano** e in **inglese**, secondo la lingua del dispositivo.

## Sincronizzazione con iCloud Drive

In *Impostazioni → Sincronizzazione con iCloud Drive* si sceglie una cartella (per esempio una
nuova cartella «Quaderno Appunti» in iCloud Drive), e la stessa cartella sugli altri iPhone e
iPad. L'app sincronizza quando si apre, dopo aver chiuso un quaderno e quando va in secondo
piano, oppure con *Sincronizza adesso*. Ogni file segue la sua copia più recente (due dispositivi
possono scrivere pagine diverse dello stesso quaderno), i quaderni eliminati spariscono anche
dagli altri dispositivi e il quaderno aperto nell'editor non viene mai sostituito mentre si scrive.

La sincronizzazione iCloud automatica di Apple richiede un account sviluppatore a pagamento e
non funziona con le app installate con Feather o Sideloadly; una cartella scelta in File invece
funziona sempre. I quaderni restano comunque anche sul dispositivo, in
*File → Sul mio iPhone → Quaderno Appunti → Quaderni*.

## Installare

- **TestFlight**: [link di invito](https://testflight.apple.com/join/xCueWxv3). Apri il link dall'iPhone o dall'iPad, installa TestFlight se non ce l'hai e tocca *Accetta*: l'app si aggiorna da sola.
- **Feather / AltStore / Sideloadly**: `Quaderno-Appunti-<versione>-unsigned.ipa` nelle [release](../../releases), oppure la sorgente Feather
  `https://raw.githubusercontent.com/TheBlackSide243/feather-repo/main/apps.json`.

## Compilare

Nessun Mac necessario: `.github/workflows/ipa.yml` genera il progetto con XcodeGen e produce
`Quaderno-Appunti-<versione>-unsigned.ipa` (artefatto `appunti-ipa`), da installare con Feather,
Sideloadly o AltStore. Nuova versione: aumentare `MARKETING_VERSION` in `project.yml`.

`.github/workflows/testflight.yml` carica la stessa versione su TestFlight (identificativo
`win.shadowbyte.appunti`) a ogni release `v…`, firmandola con la chiave API di App Store Connect
salvata nei secret del repository.

Le schermate qui sopra le fa `.github/workflows/screenshots.yml` (avvio manuale): compila per il
simulatore e lancia `scripts/screenshots.sh`, che apre l'app con `-demo -screen <nome>` su un
iPhone e un iPad con dei quaderni d'esempio.

<p align="center"><img src="docs/readme/footer.svg" width="100%" alt=""></p>

<p align="center">
  <sub>Le altre mie app: <a href="https://github.com/TheBlackSide243"><b>github.com/TheBlackSide243</b></a> · <a href="https://link.tbsgaming.win">link.tbsgaming.win</a></sub>
</p>
