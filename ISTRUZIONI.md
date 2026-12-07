# Istruzioni: Endstep replay player

Apri: https://ancientgeardev.github.io/endstep-replay-player/

## 1. Ricostruire il video da un file `.esreplay.gz` (tablet, telefono, PC)

1. Scarica da Endstep.cc il file `.esreplay.gz` e trascinalo nella pagina (o usa il selettore file).
2. Imposta le opzioni di export:
   - **Comprimi i tempi morti** (oltre N s): taglia le attese lunghe.
   - **Velocità** 1x/2x/4x/8x, **FPS**, **Risoluzione** (720p-4K), **Qualità**, **Formato** (MP4 H.264 o WebM VP9).
   - **Immagini delle carte** (da Scryfall) e **Velocità massima** (disegna su canvas nascosto, anteprima ridotta).
3. Premi **Crea video**, poi **Salva video**.

Note:
- Il video si calcola fotogramma per fotogramma, più veloce del tempo reale.
- Lo schermo resta acceso da solo. Se cambi app o lo schermo si spegne, l'esportazione va in **pausa** e riprende quando torni nella pagina: su telefono/tablet lascia la pagina in primo piano.
- Se qualcosa non va, copia la riga di **diagnostica** sotto il pulsante (testo selezionabile) e riportala.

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
- Puoi fare altro e lasciare questa scheda in secondo piano, ma **non ridurre a icona** la finestra di Endstep (su alcuni sistemi gli aggiornamenti si fermano).
- Il player vede solo il video catturato, non la pagina: le pause sono rilevate dai cambiamenti dell'immagine (piccoli cambi come il cursore lampeggiante sono ignorati). Una scena lenta ma non ferma non viene tagliata.
- L'analisi usa un Web Worker (Chrome 94+); altrimenti il fallback sul thread principale può essere più lento in secondo piano (lo stato lo indica).
- Il formato dipende dal browser (MP4 se supportato, altrimenti WebM).
