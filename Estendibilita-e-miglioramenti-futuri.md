# Estendibilità e miglioramenti futuri

Per bilanciare un boss esistente si modificano i suoi valori nel catalogo. Ad esempio, l’attributo `danno` di `speciale` cambia la potenza della mossa annunciata e `dopo` cambia il numero di risposte normali che precedono la carica. All’avvio il catalogo verifica che ogni tappa abbia esattamente un boss e che i valori richiesti siano validi.

Una quarta arena richiede una voce in `Tappa`, l’aggiornamento di `successiva()` e della condizione di ultima tappa in `DuelloGoldrake`, un boss nel catalogo, le relative immagini e la loro associazione in `Arena`. Si devono aggiornare anche i testi della guida e del finale. Il riepilogo itera sulle tappe definite nell’enum. Se cambia il significato dei dati salvati, occorre aggiornare la versione del formato e il caricamento.

Una terza tecnica premio richiede una voce in `TecnicaPremio`. La schermata della scelta costruisce una scheda per ogni voce dell’enum. Le descrizioni e la disposizione delle schede vanno adattate alla nuova tecnica e la guida va aggiornata.

La logica del duello non dipende da Swing, quindi un’altra interfaccia può invocare le stesse operazioni e presentare i risultati a modo suo. Un eventuale client web richiederebbe un servizio che esponga tali operazioni e gestisca le sessioni. La versione attuale usa file locali e mantiene una partita in memoria per ogni finestra. Un servizio condiviso richiederebbe anche una strategia per gestire richieste concorrenti e un archivio per utente.

## Nuove implementazioni dei contratti

Una mossa con comportamento diverso può implementare `Mossa` e venire usata dal motore `Combattimento`. Per renderla selezionabile nella campagna vanno aggiornate anche la disponibilità in `DuelloGoldrake` e la presentazione dei comandi. Un personaggio con regole aggiuntive può implementare `Personaggio`, rispettando i vincoli di vita ed energia.

Un archivio diverso implementa `ArchivioPartita` e viene passato al costruttore di `SessionePartita`. Una vista alternativa implementa `VistaGioco` e inoltra le azioni ad `AzioniGioco`. Questo separa i contratti dal formato XML e dai componenti Swing.

## Sviluppi futuri

La campagna attuale comprende tre tappe e un singolo slot di salvataggio. Possibili sviluppi includono nuove arene, più tecniche, più slot di salvataggio, la registrazione della campagna completata e una selezione libera dei duelli. La versione corrente mantiene il finale e il riepilogo nella sessione aperta.

---

[Torna alla pagina iniziale](Home) · [Repository del progetto](https://github.com/Saverio-Santinelli/goldrake-rpg)
