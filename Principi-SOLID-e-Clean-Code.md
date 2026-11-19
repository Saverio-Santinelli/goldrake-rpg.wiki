# Principi SOLID e Clean Code

## Responsabilità singola

`Combattente` conserva lo stato e i suoi limiti, `Combattimento` gestisce i turni e `DuelloGoldrake` coordina le regole specifiche della campagna. `CatalogoPersonaggi` legge il catalogo e `SalvataggioPartita` gestisce i file della partita. I componenti Swing presentano le schermate. `DuelloGrafico` collega i comandi dell’utente al modello e coordina la navigazione.

## Apertura alle estensioni

I valori dei boss e delle loro mosse si modificano in `personaggi.xml`. Questo permette di bilanciare gli avversari usando i dati del catalogo. Aggiungere una tappa o una tecnica premio richiede anche di aggiornare gli enum e i punti del codice che gestiscono la progressione. La pagina sulle estensioni indica gli interventi necessari.

## Sostituibilità ed ereditarietà

I componenti grafici derivano dalle classi Swing, per esempio `JPanel` e `JButton`. Le ridefinizioni di `paintComponent` mantengono il comportamento di base tramite `super.paintComponent` e aggiungono il disegno specifico del gioco. Nel dominio le regole collaborano principalmente per composizione di oggetti.

## Interfacce mirate

Le schermate ricevono callback `Runnable` per azioni come tornare al menu e `Consumer<String>` per mostrare messaggi. Queste interfacce espongono il compito richiesto dal componente. I dati dei risultati passano attraverso record come `EsitoTurno` e `StatisticheDuello`.

## Dipendenze del modello

`DuelloGoldrake` riceve `ConfigurazioneDuelli` nel costruttore. Il modello usa dati Java e funziona indipendentemente da Swing e dal parser XML. Il punto di avvio dell’interfaccia collega il catalogo, il modello e l’archivio. Un futuro archivio remoto potrebbe introdurre un’interfaccia dedicata alle operazioni di salvataggio e caricamento.

## Pulizia e leggibilità

- Nomi coerenti con il dominio, come `Combattente`, `Attacco` e `Tappa`.
- Campi privati e metodi che applicano i limiti di punti vita ed energia.
- Controlli iniziali sui parametri e ritorni anticipati quando un’azione non può essere eseguita.
- Metodi privati per separare la risposta del boss, il caricamento e l’aggiornamento della vista.
- Record per rappresentare configurazione e risultati.
- `EnumMap` per associare dati alle tappe e copie delle mappe per esporre i risultati.
- Documentazione delle responsabilità e dei vincoli dei costruttori principali.

Le operazioni di un turno usano calcoli sui valori dei due combattenti. Il salvataggio scorre le poche tappe della campagna. I dati iniziali e le immagini vengono caricati all’avvio.

[Consulta gli esempi di estensione](Estendibilita-e-miglioramenti-futuri)

---

[Torna alla pagina iniziale](Home) · [Repository del progetto](https://github.com/Saverio-Santinelli/goldrake-rpg)
