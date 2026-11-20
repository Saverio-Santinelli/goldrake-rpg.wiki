# Problemi, soluzioni e verifiche

## Problemi affrontati

| Situazione | Soluzione adottata |
| --- | --- |
| Riutilizzare il combattimento nella finestra e nel terminale | Le due interfacce usano le operazioni di `DuelloGoldrake`. |
| Nome o valori iniziali non validi | Costruttori e parser controllano i parametri prima di creare il modello. |
| Energia insufficiente per un attacco | L’azione viene rifiutata e il turno resta disponibile. |
| Boss già sconfitto | Il combattimento termina e l’interfaccia disabilita le mosse. |
| Attacco speciale poco prevedibile | Un avviso anticipa la mossa e la Guardia permette di ridurne il danno. |
| Scelta della tecnica aperta in una finestra separata | Le due schede vengono mostrate nella finestra principale con `CardLayout`. |
| Rischio di perdere progressi in memoria | Conferma prima di uscire, iniziare una partita o caricare con modifiche non salvate. |
| Salvataggi creati da versioni precedenti | Un campo versione guida il caricamento dei formati 1–5 e del precedente file Properties. |
| Statistiche mancanti nei vecchi salvataggi | Il riepilogo indica i conteggi assenti o parziali. |
| Errore durante la scrittura del file | Il nuovo salvataggio viene prima scritto in un file temporaneo nella stessa cartella. |

## Verifiche e limiti della versione

Il 19 novembre 2026 è stata eseguita una compilazione pulita con Gradle e Java 25 su macOS. Una verifica temporanea ha eseguito 353 controlli su campagne complete con entrambe le tecniche premio, alternanza delle tappe, attacchi speciali e Guardia, salvataggio e caricamento di stato e statistiche, energia insufficiente, sconfitta e nuovo tentativo. Sono state controllate anche la lettura dei formati 1–4 e del precedente file Properties, oltre al rifiuto di un XML corrotto. I file usati per queste prove sono stati creati in cartelle temporanee.

Il repository non contiene una suite di test JUnit. La verifica temporanea è stata eseguita separatamente. Le prove grafiche completano il controllo del modello verificando la navigazione e la leggibilità delle schermate. La compilazione e l’avvio su Windows e Linux richiedono una verifica su tali sistemi.

La versione corrente offre una campagna locale di tre duelli e un singolo slot di salvataggio. Il finale completato viene mantenuto nella sessione aperta. Una versione futura potrebbe aggiungere più slot, la registrazione della campagna completata e una selezione libera delle arene.


## Verifiche del refactoring dei controller

Il task Gradle `test` esegue test JUnit ripetibili su motore, sessione e controller, incluse le dipendenze alternative di `Personaggio`, `Mossa`, `ArchivioPartita` e `VistaGioco`. I test non usano il salvataggio personale del giocatore.

---

[Torna alla pagina iniziale](Home) · [Repository del progetto](https://github.com/Saverio-Santinelli/goldrake-rpg)
