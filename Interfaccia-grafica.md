# Interfaccia grafica

## Menu e guida

Il menu principale permette di avviare una nuova partita, caricare il salvataggio, consultare la guida e uscire. Quando uno scontro è in memoria, **Torna al duello** lo riprende. **Come si gioca** apre il manuale del pilota, organizzato in capitoli su mosse, boss, campagna e salvataggi.

## Schermata del duello

In alto sono visibili la tappa, i punti vita dei combattenti e l’energia di Goldrake. L’arena mostra uno sfondo e un avversario diversi nella valle, in città e sulla Luna. La cronaca descrive le mosse e le risposte dei boss. I pulsanti permettono di attaccare, mettersi in Guardia e gestire la partita.

Ogni boss prepara una mossa speciale e la annuncia con un messaggio. **Guardia** dimezza il danno in arrivo, arrotondato per eccesso, e recupera fino a 10 punti di energia. Un’azione rifiutata per energia insufficiente conserva il turno.

## Scelta della tecnica e progressione

Dopo la vittoria nella valle, **Scegli tecnica** apre due schede nella stessa finestra. Raggio Antigravità costa 10 energia e infligge 18 danni. Tuono Spaziale costa 30 energia e infligge 45 danni. La scelta avvia e salva la tappa in città. La tecnica rimane disponibile fino alla fine della campagna.

Dopo la vittoria in città, **Prossimo duello** apre la tappa lunare. Dopo una sconfitta, **Riprova duello** ricomincia la stessa tappa. Ogni nuovo duello ripristina vita ed energia.

## Finale e statistiche

La vittoria sulla Luna apre la schermata **La Terra è salva**. **Statistiche della campagna** mostra una scheda per ogni duello vinto, con danni effettivi inflitti e subiti e conteggi di Maglio, Alabarda, tecnica premio e Guardia. Da questa schermata si può tornare al finale e poi al menu.

## Organizzazione tecnica

L’interfaccia usa Swing. `GoldrakeMain` è il punto di avvio; `DuelloGrafico`, nel package `controller`, riceve i comandi tramite `AzioniGioco` e aggiorna la vista tramite `VistaGioco`. `FinestraGioco` implementa tale vista e `PannelloDuello` compone `StatoDuello`, `ComandiDuello`, `CronacaDuello` e `Arena`. `SceltaTecnica` presenta la ricompensa e `SessionePartita` gestisce partita corrente e progressi non salvati. `CardLayout` alterna le schermate nella stessa finestra e `SwingUtilities.invokeLater` crea la finestra sul thread degli eventi. `PulsanteArcade` disegna i pulsanti con lo stile del gioco. `Arena` gestisce sfondi e sprite.

Un salvataggio o un caricamento riuscito azzera lo stato dei progressi da salvare. Prima di uscire o sostituire una partita modificata, una finestra chiede conferma. Un errore di lettura del salvataggio viene mostrato conservando il duello già aperto.

## Domande comuni

**Che differenza c’è tra Torna al duello e Carica salvataggio?** Il primo riapre il duello in memoria. Il secondo legge dal disco lo stato registrato l’ultima volta.

**Perché la Guardia è utile quando il boss annuncia un attacco?** Riduce il danno in arrivo e recupera fino a 10 punti di energia. Richiede un turno.

---

[Torna alla pagina iniziale](Home) · [Repository del progetto](https://github.com/Saverio-Santinelli/goldrake-rpg)
