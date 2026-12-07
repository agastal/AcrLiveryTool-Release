# Novità

## [0.11.0] - 2026-12-07

Dipingere dietro i fari supplementari da notte.

### Novità
- **Vista → Fari supplementari da notte**: i fari montati per le prove notturne, davanti al paraurti o al cofano,
  all'avvio sono nascosti, così puoi dipingere le parti dietro; accendili dal menu per vederli. La scelta viene
  ricordata, i fanali dell'auto restano sempre, e l'icona della livrea esportata mostra comunque i fari da notte.

## [0.10.2] - 2026-11-27

Progetti con tante grafiche: molta meno memoria video, molto più veloci e niente più perso.

### Novità
- **File → Esci** (Alt+F4): chiude l'app, chiedendo prima di salvare le modifiche.

### Modifiche
- Immagini, testi e forme occupano molta meno memoria video: un progetto con 67 livelli è passato da circa 4,2 GB a
  meno di 1 GB, e l'editor è diventato circa dieci volte più veloce. I progetti con pochi livelli funzionano come prima.
- **File → Apri…** con un progetto fatto per un'altra auto passa da solo a quell'auto e lo apre (prima restava
  sull'auto in uso e solo una riga nella barra di stato diceva perché non si era aperto niente).

### Correzioni
- Con tanti livelli, le schede video con meno memoria non riuscivano a tenerli tutti: alcuni livelli restavano vuoti
  senza nessun avviso, e salvando venivano scritti vuoti. Ora non succede quasi più, e se la memoria video finisce
  comunque l'app lo dice e **Salva** chiede un file nuovo invece di sovrascrivere quello aperto.

## [0.10.1] - 2026-11-27

I progetti si riaprono di nuovo per intero.

### Correzioni
- **File → Apri…**: se un livello del progetto non si poteva leggere (per esempio un'immagine SVG con
  un'intestazione lunga), l'apertura si fermava lì e mancavano tutti i livelli successivi, che risalvando andavano
  persi. Ora tutti gli altri livelli si aprono; un livello illeggibile resta nell'elenco, vuoto, conserva la sua
  immagine nel progetto e la barra di stato lo indica.
- Le immagini SVG di un progetto vengono riconosciute anche con commenti o metadati lunghi prima del disegno. I
  progetti salvati con le versioni precedenti si riaprono per intero: le grafiche erano già tutte nel file.

## [0.10.0] - 2026-11-23

Forme che disegni e puoi sempre modificare, il retino a puntini e una simmetria che specchia davvero.

### Novità
- Strumento **Forma** (S): disegna una figura sull'auto con punti d'angolo e curvi; quando la chiudi diventa un
  livello a sé. Selezionala di nuovo quando vuoi per trascinarne punti e maniglie o cambiarne **Colore** e
  **Riempimento**: **Pieno**, **Retino a puntini** (**Passo**, **Puntini**, **Sfumatura** e **Direzione**: i puntini
  rimpiccioliscono attraverso la forma), **Carbonio**, **Gesso** o **Spruzzo**. **Nuova forma** (Esc) ne comincia
  un'altra; **Vista della forma** rimette la vista da cui l'hai disegnata. Le forme si salvano nei progetti.
- Pennello **Retino a puntini** (punta **Retino**): dipinge a puntini, più piccoli verso il bordo morbido del
  pennello; **Grana** è la distanza tra i puntini. Anche **Riempi col colore del pennello** riempie a puntini.

### Modifiche
- **Anche sull'altro lato (simmetria)**: sull'altro lato un'immagine ora è davvero speculare (una freccia punta in
  avanti su entrambi i fianchi). Il testo resta leggibile; per un'immagine con una scritta spunta **Sull'altro lato
  leggibile (non speculare)**. Nei progetti salvati prima, le immagini con la simmetria ora appaiono speculari
  sull'altro lato.
- Con **Simmetria sinistra/destra** anche i timbri sull'altro lato sono speculari.
- La **Penna** dello strumento **Parti** disegna bordi morbidi invece che a scalini.

## [0.9.1] - 2026-11-20

Immagini e testi che si trovano cliccandoli sull'auto, e il lunotto della Xsara.

### Novità
- Strumento **Sposta**: un clic su un'immagine o un testo dell'auto ne seleziona il livello, evidenziato
  nell'elenco dei livelli, e trascinando lo sposti da dove l'hai preso. Comodo quando lo stesso adesivo è
  sull'auto tante volte.

### Correzioni
- **Citroën Xsara WRC**: il pennello, la gomma e le immagini ora arrivano sul lunotto (**Vetri**); prima il vetro
  davanti li fermava. I vetri laterali della Xsara nel gioco non hanno banner.

## [0.9.0] - 2026-11-20

Le due Lancia Delta S4 di Assetto Corsa Rally 0.7, e due modi nuovi per scegliere dove si vede un livello.

### Novità
- **Lancia Delta S4** (Gruppo B) e **Lancia Delta S4 Evo 2** (Gruppo S), le auto arrivate con l'aggiornamento 0.7
  del gioco, con la loro livrea e i template ufficiali, banner sui vetri compreso. Se hai già preparato le auto,
  scegli **Prepara di nuovo le auto dal gioco…** nell'elenco delle auto (con il gioco aggiornato alla 0.7) per averle.
- Strumento **Parti**, modo **Penna**: disegna un percorso chiuso sopra l'auto, con punti d'angolo e curvi, e il
  livello selezionato si vede (**Mostra dentro**, Invio) o si nasconde (**Nascondi dentro**, Maiusc+Invio) lì dentro.
  **Solo le superfici visibili** prende solo ciò che vedi; **Anche l'altro lato** lo ripete specchiato.
- Strumento **Parti**, modo **Colore**: clicca un colore dell'auto e il livello selezionato si vede dove i livelli
  sotto hanno quel colore (Maiusc+clic lì lo nasconde); **Tolleranza** dice quanto deve essere vicino.

## [0.8.0] - 2026-10-19

Fibra di carbonio, loghi SVG, e immagini che si ridimensionano e ruotano direttamente sull'auto.

### Novità
- Pennello **Fibra di carbonio** (e punta **Carbonio**): dipinge una trama di fibra di carbonio nel colore del
  pennello (grigio scuro per il carbonio classico); **Grana** regola la larghezza di un filo. Con la punta Carbonio,
  **Riempi col colore del pennello** riempie il livello di carbonio: con lo strumento **Parti**, un cofano in carbonio
  in due clic.
- File **SVG** per **+ Immagine**, **+ Texture** e i timbri del pennello (**Carica…**): i loghi restano nitidi a
  qualsiasi dimensione, e i progetti conservano l'SVG stesso.
- Strumento **Sposta**: **Maiusc** + trascina sull'auto ridimensiona l'immagine o il testo selezionato, **Ctrl** +
  trascina lo ruota (premendo anche Maiusc, a passi di 15°). Ognuno è un passo di **Annulla**.

## [0.7.1] - 2026-10-19

Si dipingono cofano e portiere di Polo, Škoda e 206.

### Modifiche
- Durante la preparazione delle auto dal gioco (**Prepara le auto dal gioco**) una rotellina e la clessidra
  mostrano che il lavoro è in corso.

### Correzioni
- Sulla **Volkswagen Polo GTI R5**, sulla **Škoda Fabia RS Rally2** e sulla **Peugeot 206 WRC** pennello, gomma e
  sfumatura ora dipingono cofano, portiere e parafanghi (prima il colore finiva altrove o da nessuna parte). Anche
  lo strumento **Parti** li seleziona correttamente. Non serve preparare di nuovo le auto.

## [0.7.0] - 2026-10-18

Testo curvo, un pennello che si vede e niente più lavoro perso.

### Novità
- Il testo si può curvare come in Illustrator: nel livello di testo, **Curvatura** (**Arco**, **Arcata**,
  **Rigonfiamento**, **Bandiera**) e **Piega**, da -100% a 100% (in negativo piega dall'altra parte).
- Il pennello e la gomma mostrano un cerchio sotto il puntatore, largo quanto il **Raggio** (due con la **Simmetria
  sinistra/destra**); sopra l'auto prende il posto del puntatore del mouse.
- **Modifiche non salvate**: prima di chiudere la finestra, iniziare un progetto **Nuovo**, aprirne un altro o
  cambiare auto, l'app chiede se **Salvarle**.

### Modifiche
- Il suggerimento su mouse e viste compare solo con lo strumento **Vista**; quello sulla linea dritta con
  **Maiusc + clic** ora è sotto le impostazioni del pennello.

### Correzioni
- Spostando uno slider (per esempio il **Raggio**) il valore non va più a capo spostando tutto il pannello.

## [0.6.0] - 2026-10-17

Linee dritte e sfumature.

### Novità
- Strumento **Sfumatura** (G): trascina sull'auto da dove comincia a dove finisce, e il livello di pittura
  selezionato si riempie dal colore **Da** al colore **A**, o **Fino a trasparente**. **Lineare** o **Radiale**, con
  la sua **Opacità** e la **Simmetria sinistra/destra**; mentre trascini la vedi sull'auto. Sulla maschera del
  livello, fa sfumare via il livello.
- Linee dritte: col pennello o la gomma, **Maiusc + clic** traccia una linea dritta dalla fine dell'ultimo tratto;
  tieni premuto per vedere la linea mentre la sposti.

## [0.5.1] - 2026-10-17

Il banner sui vetri della Lancia Delta HF Integrale Evo.

### Correzioni
- Lancia Delta HF Integrale Evo: il banner sui vetri si può dipingere. **Vetri** non mostrava niente su cui
  dipingere; ora pennello, testi e immagini vanno sul parabrezza e il banner viene esportato con la livrea.

## [0.5.0] - 2026-10-17

Pennelli pronti, pressione della penna, uno strumento per dipingere parte per parte, e le livree gestite dall'app.

### Novità
- *File → Gestisci le livree nel gioco…*: le livree di ogni auto con icona, data e dimensione, e quante delle 25
  sono attive. Apri la cartella di una livrea, disattivala e riattivala (il gioco la ignora finché è disattivata),
  o spostala nel Cestino.
- Strumento **Parti** (P): clic su una parte dell'auto (cofano, una portiera, un paraurti…) per mostrare solo lì
  il livello selezionato, Maiusc+clic per nasconderla. *Parte intera* la prende tutta, *Anche l'altro lato* anche
  la parte speculare.
- Dieci pennelli pronti nel menu *Pennello*, ognuno con un'anteprima: tondo duro, tondo morbido, spruzzo, gesso, setole,
  pennarello, pennino calligrafico, schizzi, puntinato e stelle. Colore, raggio e opacità che hai scelto restano.
- Con una tavoletta grafica, *Il raggio segue la pressione della penna*, fino a un *Raggio minimo* a scelta.
- Un menu *Vista*: *Vista UV* (U), e le viste davanti, lato e sopra. I tasti 1, 3, 7 (con Ctrl il lato opposto)
  e Alt + trascinamento girano l'auto su di esse.

### Modifiche
- Dipingere è molto più veloce sui portatili con due schede grafiche: l'app ora usa quella dedicata.
- *Carrozzeria* / *Vetri* ed *Esporta nel gioco…* sono nella barra in alto; gli strumenti sono icone, con il
  nome passandoci sopra con il mouse.
- Dopo un'esportazione, *Esporta* resta spento finché non cambi il nome o la casella degli adesivi, così una
  livrea non si scrive due volte per sbaglio.
- Una nuova icona dell'app.

## [0.4.0] - 2026-10-16

Un aspetto nuovo, la cartella del gioco si può scegliere a mano e la finestra si apre dove l'avevi lasciata.

### Novità
- *Preparare le auto* mostra la cartella del gioco da cui legge, e *Scegli la cartella del gioco…* ne sceglie
  un'altra, per esempio quando il gioco non si trova nelle tue librerie di Steam. L'app ricorda la scelta.
- La finestra si apre dove l'avevi lasciata, con la stessa dimensione, e massimizzata se lo era.

### Modifiche
- Un nuovo colore arancione per i pulsanti attivi e gli slider.
- I pulsanti dei livelli sono icone: + Pittura, + Testo, + Immagine, + Texture, Duplica ed Elimina. Il loro
  nome compare passandoci sopra con il mouse.

## [0.3.0] - 2026-10-15

Il pulsante di esportazione passa nella barra laterale, e l'app indica dove correre con la tua livrea.

### Novità
- *App → ACRK Challenge: gare e classifiche…* apre l'invito di ACRK Challenge nel browser, nella lingua
  dell'app: sfide settimanali e classifiche per i piloti di Assetto Corsa Rally.
- Dopo un'esportazione, la finestra di esportazione propone di portare la livrea in gara lì.

### Modifiche
- *Esporta nel gioco…* ora è l'ultimo pulsante della barra laterale, sotto il base coat, invece di un
  pulsante nella barra in alto. *File → Esporta nel gioco…* e Ctrl+E funzionano come prima.

## [0.2.0] - 2026-10-15

La prima versione pubblica: un editor 3D di livree per tutte le auto di Assetto Corsa Rally.

### Novità
- Tutte le 18 auto del gioco, preparate dalla tua installazione al primo avvio, ognuna con la sua livrea come
  punto di partenza e il template UV ufficiale come guida.
- Livelli con maschere, modi di fusione e rugosità, metallo e clear coat propri.
- Pennelli che dipingono in 3D, a cavallo dei pannelli senza cuciture: tondo, spruzzo e timbri, con simmetria
  sinistra/destra.
- Immagini e testi posati sull'auto, anche specchiati sull'altro lato.
- Annulla e ripeti; file di progetto (`.acrlivery`).
- *Esporta* scrive la livrea nella cartella delle livree del gioco; il colore del base coat è scritto come lo
  legge il gioco.
- Menu in una barra in alto (File, Modifica, App); l'interfaccia in italiano, inglese, francese, tedesco e
  spagnolo (la lingua di sistema, altrimenti l'inglese; si cambia dal menu App).
- Aggiornamenti da questo repository, controllati all'avvio e ogni giorno, installati con un clic; l'app
  installa solo un setup di cui può verificare la firma.
