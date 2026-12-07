# Istruzioni: Endstep replay player

Apri: https://ancientgeardev.github.io/endstep-replay-player/

## 1. Ricostruire il video da un file `.esreplay.gz` (tablet, telefono, PC)

1. Scarica da Endstep.cc il file `.esreplay.gz` e trascinalo nella pagina (o usa il selettore file).
2. Imposta le opzioni di export:
   - **Formato**: MP4 o WebM. **Risoluzione**: 720p-4K. **Qualità**. **FPS**: 24, 30 o 60.
   - **Velocità**: 1x-8x.
   - **Comprimi i tempi morti** (oltre N s): taglia le attese lunghe.
   - **Velocità massima** (attiva di default): l'anteprima resta ferma durante l'export e tutta la potenza va al video.
3. Premi **Crea video**, poi **Salva video**.

Cosa si vede nel video:
- Immagini delle carte e dei token da Scryfall (se sei offline: carte testuali).
- Animazioni; i testi dentro il video sono in inglese.
- Pila ed effetti nella corsia laterale destra, dall'alto in basso, così non coprono il campo.
- Ogni carta nuova che entra compare in anteprima a lato per un momento.
- Il combattimento si svolge sul campo.

Note:
- Il video si calcola fotogramma per fotogramma, più veloce del tempo reale. Usa l'encoder hardware se disponibile, altrimenti quello software; in caso di problemi passa automaticamente al ripiego.
- Lo schermo resta acceso durante l'export. Se la pagina va in background o lo schermo si spegne, l'export va in **pausa** e riprende al ritorno (limite dei browser): su telefono/tablet lascia la pagina in primo piano.
- Sotto la barra c'è la riga di **diagnostica** (encoder hardware/software, fotogrammi/s, "x tempo reale"). Se l'export è lento, copiala (testo selezionabile) e inviala.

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
