# Benvenuti nella Wiki di Goldrake RPG

## Descrizione

Goldrake RPG è un gioco di ruolo a turni ambientato nell’universo di UFO Robot Goldrake. Il giocatore pilota Goldrake e affronta tre avversari di Vega, dalla valle montana alla città notturna, fino alla base lunare.

Ogni scontro richiede di gestire punti vita ed energia, scegliere tra Maglio Perforante, Alabarda Spaziale e Guardia e riconoscere gli avvisi delle mosse speciali dei boss. Dopo la prima vittoria si sceglie una tecnica premio che accompagna Goldrake nelle tappe successive. Al termine della campagna si possono consultare i danni inflitti, quelli subiti e il conteggio delle azioni nei tre duelli vinti.

Le regole sono illustrate nella guida **Come si gioca**, disponibile dal menu principale del gioco.

## Funzionalità implementate

- Campagna di tre duelli, con arena e boss diversi per ogni tappa.
- Combattimenti a turni con punti vita, energia e controllo della sconfitta.
- Maglio Perforante e Alabarda Spaziale come attacchi iniziali.
- Guardia per recuperare energia e ridurre il danno in arrivo.
- Una mossa speciale per ciascun boss, annunciata un turno prima.
- Scelta tra Raggio Antigravità e Tuono Spaziale dopo la vittoria nella valle.
- Nuovo tentativo della stessa tappa dopo una sconfitta.
- Salvataggio e caricamento XML, compatibili con i formati precedenti.
- Catalogo XML con caratteristiche e attacchi dei personaggi.
- Menu principale, guida a capitoli e conferma sui progressi non salvati.
- Schermata finale e statistiche dei tre combattimenti.
- Interfaccia grafica Swing con sprite e sfondi illustrati.
- Modalità da terminale per il singolo duello lunare.

## Informazioni sul progetto

| Aspetto | Scelta adottata |
| --- | --- |
| Linguaggio | Java 25 |
| Organizzazione | Sottopackage `model`, `controller`, `view` e `persistence` |
| Interfaccia grafica | Swing |
| Compilazione e avvio | Gradle Wrapper |
| Dati e salvataggi | XML |
| Ambiente di sviluppo | IntelliJ IDEA |
| Controllo di versione | Git e GitHub |
| Package di riferimento | `it.unicam.cs.mpgc.rpg129548` |
| Autore | Saverio Santinelli, matricola 129548 |

## Indice della Wiki

- [Requisiti e avvio](Requisiti-e-avvio)
- [Architettura e responsabilità](Architettura-e-responsabilita)
- [Principi SOLID e Clean Code](Principi-SOLID-e-Clean-Code)
- [Persistenza dei dati](Persistenza-dei-dati)
- [Interfaccia grafica](Interfaccia-grafica)
- [Estendibilità e miglioramenti futuri](Estendibilita-e-miglioramenti-futuri)
- [Problemi, soluzioni e verifiche](Problemi-soluzioni-e-verifiche)
- [Uso dell’intelligenza artificiale](Uso-dell-IA)
