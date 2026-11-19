# Persistenza dei dati

Il catalogo `personaggi.xml` è una risorsa del progetto e contiene le statistiche iniziali, i contrattacchi e le mosse speciali. `CatalogoPersonaggi` usa JAXP e DOM per leggere l’albero del documento.

La partita si salva nella cartella utente, in `.goldrake-rpg/partita.xml`, mediante `Properties` in formato XML. Il file conserva la versione del formato, la tappa, la vita di entrambi i combattenti, l’energia di Goldrake, l’eventuale tecnica scelta e la fase del boss. La fase permette di ripristinare anche un attacco già annunciato. La versione 5 aggiunge i danni e i conteggi delle azioni per tappa. Il riepilogo segnala eventuali conteggi parziali quando si riparte da un salvataggio precedente all’introduzione delle statistiche. La scrittura passa per un file temporaneo, nella stessa cartella, che sostituisce quello precedente con uno spostamento atomico. Il caricamento controlla i valori e può leggere anche `partita.properties`, il file usato dalla prima versione. Un errore di lettura viene mostrato nell’interfaccia e lascia disponibile la partita già in memoria.

Le versioni 1–4 restano leggibili. La versione 1 riparte dal duello lunare, la versione 2 introduce la tappa, la versione 3 la tecnica premio e la versione 4 la fase del boss. Le statistiche mancanti nei file precedenti vengono indicate come assenti o parziali.

Il salvataggio è disponibile durante un turno di Goldrake con entrambi i combattenti ancora in piedi. La scelta della tecnica dopo la valle salva automaticamente l’inizio della tappa in città. Il riepilogo raccoglie i tentativi vinti e il danno effettivo fino ai punti vita rimasti al bersaglio. Riprovare una tappa azzera i contatori del tentativo perso. La schermata finale e il riepilogo restano consultabili nella sessione corrente.

---

[Torna alla pagina iniziale](Home) · [Repository del progetto](https://github.com/Saverio-Santinelli/goldrake-rpg)
