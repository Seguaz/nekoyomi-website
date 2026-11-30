---
title: Libreria
titleTemplate: Domande frequenti
description: Domande frequenti sulla libreria.
---

# Libreria {#library}
Domande frequenti sulla libreria.

## Perché l'aggiornamento globale salta alcune voci? {#why-is-global-update-skipping-entries}
Per impostazione predefinita, l'app salta l'aggiornamento delle voci che soddisfano i seguenti criteri:

* Hanno episodi non visti/capitoli non letti
* Non sono state iniziate
* Hanno lo stato "**Completato**"
* Non dovrebbero ancora avere nuovi capitoli

Queste regole valgono solo per gli aggiornamenti automatici, non per un aggiornamento che avvii tu.

Questa strategia evita un carico inutile, che potrebbe spingere le fonti ad adottare misure contro **Nekoyomi**.
Per gestire le voci che si aggiornano raramente o mai, valuta di usare le categorie ed escluderle dagli aggiornamenti.

Ti consigliamo di usare le impostazioni predefinite e di dare la precedenza agli episodi non visti da guardare e ai capitoli non letti da leggere.

Se vuoi disattivare la notifica sugli elementi saltati, puoi farlo in <nav to="advanced"> e poi in **Gestisci le notifiche** (richiede Android 8 o successivi).

## Perché ricevo avvisi sugli aggiornamenti e i download di massa? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Un carico eccessivo sui server può spingere le fonti ad adottare misure contro **Nekoyomi**. Consulta la domanda precedente per maggiori dettagli. Controlli degli aggiornamenti e download molto lunghi possono inoltre incidere sulla durata della batteria del dispositivo.

Per ridurre questi problemi:

* Usa le categorie per suddividere la tua libreria ("Sto guardando", "Da guardare", "Completati", ecc.).
* Aggiorna solo la categoria "Sto guardando" andando in <nav to="library">, poi tocca **Categorie** sotto **Aggiornamenti globali** (o **Categorie dei romanzi** per i romanzi).
* Se l'avviso persiste, crea una nuova categoria per le voci aggiornate raramente (come le serie mensili o quelle in pausa) e imposta gli aggiornamenti globali sulla categoria "Sto guardando", aggiornata più spesso.

## Perché gli aggiornamenti della libreria non funzionano? {#why-aren-t-library-updates-working}
Alcune interfacce Android (ad es. **MIUI**) risparmiano batteria in modo aggressivo e possono chiudere le app in background.

Escludi **Nekoyomi** dal risparmio energetico andando in <nav to="advanced"> e toccando **Disattiva ottimizzazione batteria**.

Se non funziona, consulta [Don't Kill My App](https://dontkillmyapp.com/) per sapere come disattivare le opzioni di risparmio energetico specifiche del tuo dispositivo.

## Come posso vedere il numero di episodi/capitoli scaricati? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Puoi attivare i badge andando in <nav to="main_library">, poi in **Filtro** e toccando la scheda **Visualizzazione**.
Poi, in fondo, seleziona **Badge dei download**.

## Come raggruppo più voci in un'unica serie? {#how-do-i-group-several-entries-into-one-series}
Tieni premute le voci che vuoi raggruppare, tocca **Raggruppa in serie** e dai un nome alla serie.
La serie diventa una cartella con un badge che indica il numero di voci. Toccala per vederne le voci.

Dal menu <nav to="overflow"> della cartella (o tenendola premuta) puoi rinominarla, impostare una copertina personalizzata o un collage 2×2, oppure separarne le voci.

## Come raggruppo la libreria per fonte, stato o tag? {#how-do-i-group-my-library-by-source-status-or-tag}
Vai in <nav to="main_library">, apri **Filtro** e seleziona la scheda **Raggruppa**.
Puoi raggruppare per fonte, stato, lingua, tag o stato di tracciamento. Le tue categorie non vengono modificate.

## Come filtro la libreria per tag? {#how-do-i-filter-my-library-by-tags}
Vai in <nav to="main_library">, apri **Filtro** ed espandi la sezione **Tag**.
Tocca un tag una volta per mostrare solo le voci che lo hanno, e toccalo di nuovo per nascondere invece quelle voci. Premi **Reimposta** per azzerarli tutti.

## Come tengo le voci in cima a una categoria? {#how-do-i-keep-entries-at-the-top-of-a-category}
Tieni premute le voci e tocca **Fissa**.
Le voci fissate restano sempre sopra il resto della loro categoria e mostrano un badge a forma di puntina.

## Come vedo quante volte ho guardato o letto qualcosa? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Ogni volta che finisci un episodio o un capitolo, viene conteggiato, comprese le nuove visioni e riletture.
Quando il conteggio supera uno, compare come `×N` nell'elenco degli episodi o dei capitoli.

Puoi anche ordinare la libreria per **Volte guardato** o **Volte letto**.

## Posso mostrare episodi o capitoli in una griglia? {#can-i-show-episodes-or-chapters-as-a-grid}
Sì. In una voce, apri il menu **Filtro** dell'elenco degli episodi o dei capitoli, vai alla scheda **Visualizzazione** e attiva **Vista a griglia (2 colonne)**.

## Ogni quanto può aggiornarsi automaticamente la libreria? {#how-often-can-the-library-update-automatically}
In <nav to="library">, imposta **Aggiornamenti automatici** sotto **Aggiornamenti globali**.
L'intervallo più breve è ogni 12 ore, per evitare di sovraccaricare le fonti.

## Posso scegliere a che ora si aggiorna la libreria? {#can-i-choose-what-time-the-library-updates}
Sì. In <nav to="library">, imposta **Aggiorna a un orario specifico** sotto **Aggiornamenti globali**.
È disponibile per gli intervalli di aggiornamento giornalieri o più lunghi.

## Posso sincronizzare più dispositivi? {#can-i-sync-between-multiple-devices}
**Nekoyomi** non può sincronizzare i dati tra dispositivi.
Usa le sue funzioni di [backup e ripristino](/docs/guides/backups), compresi i [backup automatici](/docs/guides/backups#enabling-automatic-backups), per trasferire il database delle serie e i contenuti su un altro dispositivo.

## Come posso ignorare gli episodi duplicati? {#how-can-i-ignore-duplicate-episodes}
Hai a che fare con serie tradotte da più gruppi, che producono uscite di episodi duplicate?

Aggiungi ai segnalibri o segna come visti gli episodi indesiderati, poi apri il menu **Filtro**, assicurati di essere nella scheda **Filtro**, quindi tocca due volte **Segnalibri** o tocca una volta **Non visti**.

In questo modo gli episodi nei segnalibri o già visti vengono nascosti e puoi saltarli mentre guardi.
Assicurati che [Salta episodi filtrati](/docs/guides/reader-settings#skip-filtered-chapters) sia attivo in <nav to="reader"> nella sezione **Guardando**.

In alternativa, migra a una fonte senza duplicati.
Consulta la [guida alla migrazione](/docs/guides/source-migration) per istruzioni dettagliate.

## Perché alcune miniature delle copertine sono danneggiate o vuote? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Se le miniature delle copertine appaiono danneggiate, vuote o rotte, probabilmente il download non è stato completato. Puoi risolvere aggiornando le copertine dalle impostazioni.

Aggiorna le copertine in <nav to="advanced">, poi tocca **Aggiorna le copertine della libreria**.

## Perché alcuni episodi sono stati segnati come non visti? {#why-have-some-episodes-been-marked-as-unwatched}
Se alcuni episodi di una serie vengono segnati come non visti senza che tu abbia fatto nulla, potrebbe dipendere da URL cambiati.
**Nekoyomi** rileva queste modifiche e considera gli episodi come nuovi.

## Come metto in pausa la cronologia di visione? {#how-do-i-pause-watching-history}
Attiva la **Modalità incognito** da <nav to="incognito-mode">.
Mentre è attiva, viene mostrata una notifica. Tocca **Disabilita modalità incognito** nella notifica per disattivarla.

## Posso eliminare automaticamente la cronologia vecchia? {#can-i-delete-old-history-automatically}
Sì. In <nav to="data-and-storage">, imposta **Elimina automaticamente la cronologia più vecchia di** sul periodo che preferisci.
La cronologia di lettura e di visione più vecchia di quel periodo viene rimossa automaticamente.

## Come leggo solo gli episodi scaricati? {#how-do-i-only-read-downloaded-episodes}
Attiva **Solo scaricati** da <nav to="downloaded-only">.

## Perché non riesco a disattivare il filtro Scaricati? {#why-can-t-i-disable-the-downloaded-filter}
Disattiva **Solo scaricati** da <nav to="downloaded-only">.
