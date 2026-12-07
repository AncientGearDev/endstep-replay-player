# Istruzioni: Endstep replay player

Apri: https://ancientgeardev.github.io/endstep-replay-player/

## 1. Ricostruire il video da un file `.esreplay.gz` (tablet, telefono, PC)

1. Scarica da Endstep.cc il file `.esreplay.gz` e trascinalo nella pagina (o usa il selettore file).
2. Imposta le opzioni di export:
   - **Formato**: MP4 (H.264, predefinito) o WebM (VP9); compaiono anche **MP4 (H.265/HEVC)**, **MP4 (AV1)** e **WebM (AV1)** solo se il browser li sa codificare. HEVC dà file circa 30-40% più piccoli dell'H.264 a pari qualità (si apre su quasi tutti i telefoni, iPhone, Windows/Mac recenti, non in tutti i browser); AV1 circa 40-50% più piccoli (si apre su telefoni/PC recenti e YouTube) ma la codifica può essere lenta se c'è solo l'encoder software. **Risoluzione**: 720p-4K. **Qualità** (a qualità costante: il peso del file dipende dal contenuto e dal dispositivo, non è un valore fisso). **FPS**: 24, 30 o 60.
   - **Velocità**: 1x-8x.
   - **Comprimi i tempi morti** (oltre N s): taglia le attese lunghe.
   - **Velocità massima** (attiva di default): l'anteprima resta ferma durante l'export e tutta la potenza va al video.
3. Finché le immagini delle carte si scaricano compare «Attesa caricamento carte N/M…» con barra di avanzamento sull'anteprima e accanto al pulsante, e **Crea video** resta disattivato (l'anteprima si può comunque scorrere). Se le immagini non si possono caricare, il pulsante si attiva e il video avrà carte testuali.
4. Premi **Crea video**, poi **Salva video**.

Cosa si vede nel video:
- Immagini delle carte e dei token da Scryfall (se sei offline: carte testuali).
- Animazioni; i testi dentro il video sono in inglese.
- Pila ed effetti nella corsia laterale destra, dall'alto in basso, così non coprono il campo.
- Ogni carta nuova che entra compare in anteprima a lato per un momento.
- Il combattimento si svolge sul campo.

Note:
- Il video si calcola fotogramma per fotogramma, più veloce del tempo reale. Usa l'encoder hardware se disponibile, altrimenti quello software; in caso di problemi passa automaticamente al ripiego.
- Lo schermo resta acceso durante l'export. Se la pagina va in background o lo schermo si spegne, l'export va in **pausa** e riprende al ritorno (limite dei browser): su telefono/tablet lascia la pagina in primo piano.
- **Qualità costante**: se l'encoder lo supporta, ogni fotogramma è codificato con un quantizzatore fisso (Bassa 34, Media 29, Alta 25, Massima 21 in H.264), quindi la qualità è uguale ovunque e il peso del file dipende dal contenuto (tavolo quasi fermo = file leggero). Se l'encoder (spesso quello hardware) non la supporta si usa un **bitrate variabile** con target ridotto (Bassa 0.03, Media 0.05, Alta 0.09, Massima 0.16 bit per pixel); lì encoder diversi possono dare file di peso molto diverso a parità di impostazioni. L'hardware ha comunque la precedenza sul software.
- **Worker completi (disegno + codifica in parallelo)**: con «Velocità massima» attiva, ogni Worker disegna con OffscreenCanvas (stesso codice di disegno del thread principale, immagini carte come ImageBitmap) **e** codifica interi blocchi di 2 s; il thread principale assegna solo i blocchi e li unisce in ordine. Si parte con 2 worker e se ne aggiunge uno alla volta (fino a min(core, 8), e comunque entro un budget di memoria) finché il throughput totale cresce di oltre l'8% in ~3 s; altrimenti l'ultimo viene tolto e si riprova più tardi. Errori (sessioni encoder hardware esaurite, memoria, avcC diverso) riducono solo il pool. All'avvio il primo worker disegna 4 fotogrammi di prova che devono coincidere col thread principale (PSNR ≥ 40 dB, di norma pixel identici); se non coincidono, o se non c'è OffscreenCanvas/Worker, si usa il percorso precedente (disegno sul thread principale + encoder paralleli). La diagnostica mostra «worker completi N (disegno+codifica)», storia del pool, throughput e «x tempo reale». Con i worker completi l'esportazione prosegue anche con la scheda in secondo piano.
- **Encoder paralleli adattivi**: il video è diviso in blocchi di 2 s, ognuno con keyframe, e un pool di encoder (Worker) li codifica in parallelo; i blocchi vengono uniti nel file sempre in ordine. Si parte con 1 encoder; se l'encoder è il collo di bottiglia (attesa encoder > 30%) ne viene aggiunto uno (fino a core o 8) e lo si tiene solo se il throughput cresce di almeno l'8%, altrimenti viene tolto e si riprova più tardi (ogni 20 s circa, con pause crescenti). Un encoder che fallisce, non si avvia o produce un avcC diverso viene escluso e il suo blocco rifatto da un altro: il file non risulta mai rotto. In caso di errori più gravi si passa ai ripiego (worker singolo, percorso semplice, poi altra modalità/encoder).
- **Gara hardware/software**: tutti i blocchi di un file devono avere la stessa configurazione dell'encoder, quindi hardware e software non si possono mischiare. Se il dispositivo ha entrambi, all'inizio dell'export il player li prova per ~4 s ciascuno (hardware con 1-2 worker, software con min(core-1, 6) worker) su blocchi reali, poi continua con il più veloce (a parità vince l'hardware); i blocchi dell'altro vengono scartati e ricodificati. La diagnostica mostra «gara: hardware X fps vs software Y fps → scelto ...». Se l'encoder hardware è saturo e restano core liberi, lo segnala nella diagnostica (nota informativa).
- Sotto la barra c'è la riga di **diagnostica**: modalità (hardware/software), **encoder attivi N (max provati M)** e storia del pool (es. "1→2→3 (3 tenuto), 4 tolto: nessun guadagno"), **modo di qualità** ("qualità costante Q=.." oppure "bitrate variabile X Mbit/s target"), **bitrate reale** medio finora e finale (Mbit/s), throughput in fotogrammi/s, "x tempo reale", tempi di disegno e **attesa encoder** (percentuale alta = il limite è l'encoder del dispositivo, di solito il collo di bottiglia sui telefoni). Se l'export è lento o il file ha un peso strano, copiala (testo selezionabile) e inviala.

## 2. Registrare la scheda Endstep (solo PC, Chrome/Edge)

Serve per avere un video identico al replay originale su Endstep.

1. Apri il replay su endstep.cc in un'altra scheda e scegli la velocità.
2. Nel player, sezione **Registra scheda Endstep**: scegli risoluzione, FPS, qualità e le opzioni:
   - **Avvio automatico quando il replay parte** (default on): dopo la condivisione resta "In attesa che il replay parta..." e registra dal primo cambiamento dell'immagine.
   - **Stop automatico dopo N s senza cambiamenti** (default on, N=20): ferma e salva.
   - **Taglia le pause più lunghe di N s** (default on, N=3): se l'immagine resta ferma per N s la registrazione va in pausa e riprende al cambiamento; il file resta continuo.
3. Premi **Avvia registrazione**, scegli la scheda di Endstep nel popup (audio facoltativo), poi premi play sul replay.
4. Puoi **ferma e salva** a mano in qualsiasi momento; anche "Interrompi condivisione" del browser ferma e salva.

Limiti:
- Registra in tempo reale (a 4x un replay di 27 min dura ~7 min).
- La scheda del player può stare in secondo piano, ma **non ridurre a icona** la finestra di Endstep (su alcuni sistemi gli aggiornamenti si fermano).
- Il player vede solo il video catturato, non la pagina: le pause sono rilevate dai cambiamenti dell'immagine (piccoli cambi come il cursore lampeggiante sono ignorati). Una scena lenta ma non ferma non viene tagliata.
- L'analisi usa un Web Worker (Chrome 94+); altrimenti il fallback sul thread principale può essere più lento in secondo piano (lo stato lo indica).
- Il formato dipende dal browser (MP4 se supportato, altrimenti WebM).
