# Principi SOLID e Clean Code

## Responsabilità singola

`DuelloGrafico` coordina i comandi senza costruire componenti Swing o leggere file. `SessionePartita` conserva lo stato della sessione e delega la persistenza. `FinestraGioco` presenta le schermate; stato, comandi, cronaca e scelta della tecnica hanno componenti dedicati. Nel modello `Combattente` tutela i propri invarianti, `Combattimento` alterna i turni e `DuelloGoldrake` applica le regole della campagna.

## Apertura alle estensioni

`Combattimento` usa i contratti `Personaggio` e `Mossa`, quindi può ricevere nuove implementazioni senza cambiare la gestione dei turni. Le mosse a danno fisso restano istanze di `Attacco`, evitando una classe per ogni nome. I dati dei boss si modificano nel catalogo XML. Una nuova tappa richiede comunque l'aggiornamento dell'enum e della progressione: l'estendibilità non elimina ogni modifica al codice.

## Sostituibilità

Le implementazioni devono rispettare i vincoli delle interfacce, per esempio non cambiare lo stato quando un attacco è rifiutato per energia insufficiente. I test esercitano il motore anche con un personaggio e una mossa alternativi. `ArchivioPartita` e `VistaGioco` permettono di sostituire file e finestra con implementazioni di prova nei test del controller.

## Interfacce mirate

- `Personaggio`: stato e operazioni del partecipante.
- `Mossa`: descrizione ed esecuzione di un attacco.
- `ArchivioPartita`: salvataggio e caricamento.
- `AzioniGioco`: richieste dell'utente al controller.
- `VistaGioco`: operazioni di presentazione richieste dal controller.

Callback `Runnable` e `Consumer<TecnicaPremio>` collegano la navigazione locale e la selezione della ricompensa. Le interfacce vengono usate come tipi delle dipendenze: non sono semplici dichiarazioni inutilizzate.

## Inversione delle dipendenze

Il costruttore di `DuelloGrafico` riceve una sessione e una `VistaGioco`. Il costruttore di `SessionePartita` riceve `ConfigurazioneDuelli` e `ArchivioPartita`. Le implementazioni reali vengono collegate durante l'avvio; i test possono fornirne altre senza aprire finestre o scrivere nella cartella personale. Il modello continua a non conoscere Swing né il formato XML.

## Pulizia e verifiche

I nomi seguono il dominio e le classi espongono operazioni coerenti con il proprio compito. I controlli iniziali e i ritorni anticipati evitano annidamenti inutili. I record raccolgono configurazione, risultati e statistiche. La cronaca e i componenti del duello hanno classi dedicate anziché essere campi di un unico controller.

`./gradlew test` verifica campagne con entrambe le ricompense, avanzamento e sconfitta, salvataggi e vecchio formato Properties, errori di archiviazione, conferme per abbandonare i progressi e apertura del finale. Le classi di prova implementano gli stessi contratti usati nell'applicazione.

[Consulta gli esempi di estensione](Estendibilita-e-miglioramenti-futuri)

---

[Torna alla pagina iniziale](Home) · [Repository del progetto](https://github.com/Saverio-Santinelli/goldrake-rpg)
