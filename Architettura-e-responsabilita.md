# Architettura e responsabilità

I tre sottopackage si trovano sotto `it.unicam.cs.mpgc.rpg129548`. `model` contiene le regole, `view` presenta il gioco e `persistence` gestisce i file. All’avvio l’interfaccia carica il catalogo tramite `CatalogoPersonaggi` e consegna al modello una `ConfigurazioneDuelli`. Il modello può quindi gestire e far avanzare la partita senza conoscere Swing o il formato XML.

| Classe | Responsabilità |
| --- | --- |
| `Combattente` | Mantiene nome, punti vita ed energia, applicando i limiti durante danni, spesa e ricarica. |
| `Attacco` | Rappresenta nome, danno e costo di una mossa. Verifica che possa essere eseguita prima di consumare energia e infliggere danno. |
| `Combattimento` | Gestisce il turno dei due combattenti e la fine dello scontro. |
| `DuelloGoldrake` | Applica le regole della campagna, coordina le mosse di Goldrake, la risposta del boss, la Guardia e il passaggio di tappa. |
| `DuelloGoldrake.EsitoTurno` | Comunica alla vista se l’azione è stata eseguita e quale eventuale contrattacco ha usato il boss. |
| `Tappa` e `TecnicaPremio` | Definiscono l’ordine delle arene e le tecniche disponibili dopo la prima vittoria. |
| `ConfigurazioneDuelli` | Contiene i profili iniziali di Goldrake e dei boss. Viene riutilizzata al cambio di tappa e al caricamento. |
| `ConfigurazioneDuelli.Profilo`, `.Avversario` e `.AttaccoSpeciale` | Rappresentano rispettivamente le caratteristiche iniziali di un combattente, la configurazione del boss e i dati della sua mossa annunciata. |
| `StatisticheDuello` | Raccoglie i danni effettivi e i conteggi delle azioni di una tappa. Indica se il conteggio copre l’intero duello. |
| `CatalogoPersonaggi` | Legge dal catalogo XML profili e mosse dei boss, che usa per fornire i dati iniziali di ogni duello. |
| `SalvataggioPartita` | Scrive e rilegge lo stato della partita, gestendo le versioni precedenti del salvataggio. |
| `DuelloGrafico` e `DuelloConsole` | Acquisiscono le mosse dell’utente e mostrano i risultati. Entrambe usano la logica di `DuelloGoldrake`. |
| `MenuPrincipale`, `Briefing`, `Arena`, `PulsanteArcade` | Componenti Swing per il menu, le istruzioni, le illustrazioni dei duelli e i pulsanti. |
| `FinaleCampagna` e `RiepilogoCampagna` | Mostrano rispettivamente la vittoria finale e il dettaglio delle statistiche per ciascuna tappa. |

La separazione delle responsabilità si vede quando cambia un dato o una regola. Il danno di un boss si modifica in `personaggi.xml`, la formula della Guardia in `DuelloGoldrake` e l’aspetto di un pulsante in `PulsanteArcade`. `Combattente` tutela i propri invarianti, per esempio impedendo che i punti vita scendano sotto zero. `Arena.Scena` raccoglie le due immagini di una scena e `Briefing.Capitolo` raccoglie i testi di una voce della guida. Sono record privati usati dai rispettivi componenti grafici.

## Collaborazione tra le classi

```mermaid
flowchart LR
    UI[Interfaccia Swing o console] --> Modello[DuelloGoldrake]
    Modello --> Turni[Combattimento]
    Turni --> Mosse[Attacco]
    Mosse --> Stato[Combattente]
    UI --> Catalogo[CatalogoPersonaggi]
    Catalogo --> Config[ConfigurazioneDuelli]
    Modello --> Config
    UI --> Archivio[SalvataggioPartita]
    Archivio --> Modello
```

`Combattimento` gestisce due partecipanti e l’alternanza dei turni. `DuelloGoldrake` compone queste regole con quelle specifiche della campagna. Lo stesso modello viene usato nella finestra e nel terminale.

## Dal comando del giocatore al risultato

L’applicazione crea la finestra sul thread degli eventi Swing con `SwingUtilities.invokeLater`. `CardLayout` alterna menu, briefing, duello, scelta della tecnica, finale e riepilogo nella stessa finestra. I pulsanti invocano le azioni e poi l’interfaccia aggiorna ciò che mostra.

Quando premi **Guardia**, `DuelloGrafico` passa il comando a `DuelloGoldrake`. Quest’ultimo ricarica l’energia, fa avanzare il turno tramite `Combattimento` e calcola la risposta del boss. La finestra visualizza i valori aggiornati e scrive l’esito nella cronaca. `DuelloConsole` può chiedere la stessa azione e mostrare il risultato senza dipendere da Swing.

La finestra tiene traccia delle modifiche dopo un turno o un passaggio di tappa. Un salvataggio o un caricamento riuscito azzera questo stato. Uscire o sostituire una partita con modifiche in memoria richiede conferma. Tornare al menu conserva il duello aperto.

---

[Torna alla pagina iniziale](Home) · [Repository del progetto](https://github.com/Saverio-Santinelli/goldrake-rpg)
