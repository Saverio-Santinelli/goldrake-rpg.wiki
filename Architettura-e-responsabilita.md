# Architettura e responsabilità

I quattro sottopackage si trovano sotto `it.unicam.cs.mpgc.rpg129548`. Le regole non dipendono da Swing o dalla lettura di file XML.

| Package | Responsabilità |
| --- | --- |
| `model` | Regole, personaggi, mosse, configurazione e statistiche. |
| `controller` | Avvio, comandi dell'utente e gestione della sessione. |
| `view` | Presentazione Swing, schermate e componenti grafici. |
| `persistence` | Catalogo XML e archiviazione della partita. |

## Contratti e implementazioni

| Interfaccia | Implementazione | Responsabilità del contratto |
| --- | --- | --- |
| `Personaggio` | `Combattente` | Stato del partecipante e operazioni su vita ed energia. |
| `Mossa` | `Attacco` | Dati ed esecuzione di un'azione offensiva. |
| `ArchivioPartita` | `SalvataggioPartita` | Salvare e caricare un duello senza imporre un formato al controller. |
| `AzioniGioco` | `DuelloGrafico` | Comandi richiesti dalla vista. |
| `VistaGioco` | `FinestraGioco` | Presentazione dello stato e navigazione richieste dal controller. |

Il motore `Combattimento` lavora con `Personaggio` e `Mossa`: implementazioni alternative possono essere utilizzate senza modificare la gestione dei turni. Gli avversari attuali condividono `Combattente` e differiscono per i dati del catalogo: non servono sottoclassi prive di comportamento aggiuntivo. Analogamente, le mosse a danno fisso sono istanze di `Attacco` con dati diversi.

## Modello e persistenza

| Classe | Responsabilità |
| --- | --- |
| `Combattente` | Mantiene nome, punti vita ed energia, applicandone i limiti. |
| `Attacco` | Verifica i partecipanti e l'energia prima di consumarla e infliggere danno. |
| `Combattimento` | Alterna i turni e riconosce la fine dello scontro. |
| `DuelloGoldrake` | Coordina Guardia, risposte e carica del boss, premi e avanzamento. |
| `ConfigurazioneDuelli` e record annidati | Rappresentano i profili e i dati delle mosse dei boss. |
| `Tappa`, `TecnicaPremio` | Definiscono le tappe e le tecniche selezionabili. |
| `StatisticheDuello` | Raccoglie danni e conteggi delle mosse di un tentativo. |
| `CatalogoPersonaggi` | Legge e valida `personaggi.xml`. |
| `SalvataggioPartita` | Implementa l'archivio XML e la compatibilità dei salvataggi precedenti. |

## Controller

| Classe | Responsabilità |
| --- | --- |
| `GoldrakeMain` | Punto di avvio configurato in Gradle: avvia la grafica oppure il duello lunare da terminale con `--console`. |
| `DuelloGrafico` | Implementa `AzioniGioco`, coordina i comandi e comunica gli esiti alla `VistaGioco`. Ha due collaboratori: sessione e vista. |
| `SessionePartita` | Mantiene il duello corrente e i progressi non salvati; delega salvataggio e caricamento ad `ArchivioPartita`. |

La scelta di una tecnica sostituisce la partita corrente solo se il salvataggio del nuovo duello riesce. Anche un caricamento fallito conserva la sessione precedente.

## Viste

| Classe | Responsabilità |
| --- | --- |
| `FinestraGioco` | Implementa `VistaGioco`, ospita le schermate con `CardLayout` e presenta le conferme. |
| `PannelloDuello` | Compone stato, arena, cronaca e comandi. |
| `StatoDuello` | Mostra indicatori, esito e avviso del boss. |
| `ComandiDuello` | Inoltra le azioni e abilita i pulsanti disponibili. |
| `CronacaDuello` | Presenta i messaggi del combattimento. |
| `SceltaTecnica` | Presenta le schede delle tecniche e inoltra la selezione. |
| `MenuPrincipale`, `Briefing`, `FinaleCampagna`, `RiepilogoCampagna` | Presentano menu, guida, finale e statistiche. |
| `Arena`, `PulsanteArcade`, `StileGioco` | Disegnano l'arena, i pulsanti e definiscono lo stile comune del duello. |
| `Schermata` | Identifica le destinazioni di navigazione. |

```mermaid
flowchart TD
    Avvio[GoldrakeMain] --> Controller[DuelloGrafico]
    Controller --> Sessione[SessionePartita]
    Controller --> Vista[VistaGioco]
    Finestra[FinestraGioco] -. implementa .-> Vista
    Finestra --> Comandi[AzioniGioco]
    Controller -. implementa .-> Comandi
    Sessione --> Modello[DuelloGoldrake]
    Sessione --> Archivio[ArchivioPartita]
    XML[SalvataggioPartita] -. implementa .-> Archivio
    Modello --> Turni[Combattimento]
    Turni --> Mossa[Mossa]
    Turni --> Personaggio[Personaggio]
```

Premendo **Guardia**, la vista invoca `AzioniGioco.usaGuardia()`. `DuelloGrafico` delega a `SessionePartita`, che esegue l'operazione su `DuelloGoldrake` e registra i progressi non salvati. Il controller comunica l'esito alla `VistaGioco`; `FinestraGioco` aggiorna i componenti Swing. La modalità console riutilizza direttamente il medesimo modello.

---

[Torna alla pagina iniziale](Home) · [Repository del progetto](https://github.com/Saverio-Santinelli/goldrake-rpg)
