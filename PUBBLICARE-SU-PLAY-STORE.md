# Come pubblicare Scopa all'Asso su Google Play

Il gioco è già pronto come **app web installabile** (PWA). Per il Play Store si "impacchetta" in un'app Android senza riscriverla.

## 1. Crea l'account sviluppatore (una volta sola)
1. Vai su https://play.google.com/console e accedi con il tuo account Google.
2. Scegli **account personale**, compila i dati e paga la quota una tantum.
3. Google ti chiederà di verificare identità e telefono: può richiedere qualche giorno.

> ⚠️ Con un **account personale nuovo**, prima di pubblicare per tutti Google richiede un **test chiuso con almeno 12 tester per 14 giorni di fila**. Prepara 12 amici con un telefono Android che installino l'app dal link di test e la tengano installata per 2 settimane.

## 2. Crea il pacchetto Android con PWABuilder (gratis)
1. Vai su https://www.pwabuilder.com
2. Incolla l'indirizzo: `https://paololombardox-hue.github.io/Scopa-all-asso/` e premi **Start**.
3. Premi **Package for stores** → **Android** → **Generate Package**. Nelle opzioni:
   - **Package ID**: `io.github.paololombardoxhue.scopaallasso`
   - **App name**: `Scopa all'Asso` · **Short name**: `Scopa all'Asso`
   - **Display mode**: Standalone · **Orientation**: Portrait
   - **Signing key**: *Create new* (inserisci il tuo nome; scegli una password e **conservala**)
4. Scarica lo **ZIP**. Dentro trovi:
   - il file **`.aab`** da caricare su Play Console;
   - il file **`signing.keystore`** e **`signing-key-info.txt`**: **conservali al sicuro** (servono per ogni aggiornamento);
   - il file **`assetlinks.json`**.

## 3. Togli la barra del browser (Digital Asset Links)
Perché l'app si apra a schermo intero senza la barra dell'indirizzo, Google deve trovare il file `assetlinks.json` all'indirizzo
`https://paololombardox-hue.github.io/.well-known/assetlinks.json`.
Per farlo serve un secondo repository GitHub pubblico chiamato esattamente **`paololombardox-hue.github.io`**.
Crealo (anche vuoto) e mandami il file `assetlinks.json` di PWABuilder: lo carico io nella posizione giusta.
Dopo il primo caricamento su Play Console, in **Integrità app → Firma app** copia anche l'impronta **SHA-256** della chiave di Google e mandamela: va aggiunta allo stesso file.

## 4. Crea l'app su Play Console
1. **Crea app** → nome `Scopa all'Asso`, lingua Italiano, **Gioco**, **Gratuita**.
2. Compila la **scheda dello Store** con i testi e le immagini della cartella `store/` (vedi `store/SCHEDA-PLAY-STORE.md`).
3. Compila le sezioni **Contenuti dell'app** con le risposte già pronte in `store/SCHEDA-PLAY-STORE.md`:
   norme sulla privacy, accesso all'app, annunci (No), classificazione dei contenuti, pubblico di destinazione (18+), sicurezza dei dati, eliminazione account.
4. **Test → Test chiuso** → crea una versione, carica il file `.aab`, aggiungi le email dei 12 tester e invia per la revisione.
5. Quando il test è approvato, manda il link ai tester. Dopo 14 giorni continuativi chiedi l'**accesso alla produzione** e pubblica.

## 5. Aggiornamenti
Il gioco si aggiorna da solo: ogni modifica al sito arriva anche nell'app, senza ricaricare niente su Play Store.
Serve un nuovo `.aab` solo se cambiano nome, icona o impostazioni dell'app (usa sempre la stessa chiave di firma).
