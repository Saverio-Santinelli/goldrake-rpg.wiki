# Goldrake RPG

Goldrake RPG è un gioco di ruolo a turni in Java 25. La campagna attraversa la valle montana, la città notturna e la base lunare di Vega. Ogni boss ha un attacco normale e una mossa speciale annunciata un turno prima. Goldrake può attaccare o usare Guardia per ridurre il danno e recuperare energia. Dopo la prima vittoria si sceglie una tecnica che resta disponibile nelle tappe successive. Il menu offre una nuova partita, il caricamento e un briefing. La modalità da terminale permette di giocare il duello lunare.

## Indice

- [Requisiti del gioco](#requisiti-del-gioco)
- [Come eseguire il progetto](#come-eseguire-il-progetto)
- [Responsabilità delle classi](#responsabilità-delle-classi)
- [Scelte progettuali](#scelte-progettuali)
- [Dal comando del giocatore al risultato](#dal-comando-del-giocatore-al-risultato)
- [Dati e persistenza](#dati-e-persistenza)
- [Estensioni](#estensioni)
- [Verifiche e limiti della versione](#verifiche-e-limiti-della-versione)
- [Domande comuni](#domande-comuni)
- [Dichiarazione di uso dell’intelligenza artificiale](#dichiarazione-di-uso-dellintelligenza-artificiale)

## Requisiti del gioco

Una nuova partita parte dalla valle montana. Il giocatore sceglie la mossa del turno e riceve un avviso quando il boss prepara il suo attacco speciale. Dopo la vittoria nella valle sceglie tra Raggio Antigravità e Tuono Spaziale. La scelta avvia la tappa in città e salva la partita. In caso di sconfitta il giocatore può riprovare la stessa tappa. Dopo la vittoria sulla Luna compare la schermata finale, da cui si possono consultare i danni inflitti, quelli subiti e il numero di utilizzi di ciascuna mossa e della Guardia per ogni duello. Durante un turno di Goldrake si può salvare e poi riprendere lo scontro anche dopo aver chiuso il gioco.

## Come eseguire il progetto

### Prerequisiti

- JDK 25 (LTS).
- Git per clonare il repository.
- Una connessione a Internet per il primo download di Gradle e delle eventuali dipendenze.

Il progetto include il **Gradle Wrapper**, che scarica e usa la versione di Gradle prevista dal progetto.

### Avvio rapido

Su macOS o Linux

```bash
git clone https://github.com/Saverio-Santinelli/goldrake-rpg.git
cd goldrake-rpg
./gradlew build
./gradlew run
```

Su Windows PowerShell

```powershell
git clone https://github.com/Saverio-Santinelli/goldrake-rpg.git
cd goldrake-rpg
.\gradlew.bat build
.\gradlew.bat run
```

Il comando `run` apre il menu principale del gioco. Per il duello da terminale si usa `./gradlew -q runConsole`, oppure `.\gradlew.bat -q runConsole` su Windows.

## Responsabilità delle classi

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

## Scelte progettuali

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

`Combattimento` gestisce due partecipanti e l’alternanza dei turni. `DuelloGoldrake` compone queste regole con quelle specifiche della campagna. Questo permette di riutilizzare lo stesso modello nella finestra e nel terminale.

Le responsabilità sono distribuite secondo il principio di responsabilità singola. I parser leggono i file, il modello applica le regole e i componenti Swing disegnano le schermate. `DuelloGrafico` coordina anche le azioni e la navigazione, concentrando in un punto i collegamenti tra modello e componenti grafici.

La configurazione viene passata al costruttore del modello. In questo modo il modello dipende da dati Java già validati e può essere creato da un catalogo diverso, da codice o da una verifica automatica. Le mosse dei boss e i loro valori si possono cambiare nel catalogo. L’ordine delle tre tappe e le due tecniche premio sono definiti dagli enum Java e richiedono una modifica del codice quando si amplia la campagna.

La collaborazione avviene soprattutto per composizione. `EsitoTurno`, `StatisticheDuello` e i profili sono record che trasferiscono risultati e configurazione. I componenti dell’interfaccia ricevono callback `Runnable` o `Consumer<String>` per comunicare le azioni e gli errori. Il progetto usa le interfacce della libreria Java e non introduce interfacce di dominio dedicate.

## Dal comando del giocatore al risultato

L’applicazione crea la finestra sul thread degli eventi Swing con `SwingUtilities.invokeLater`. `CardLayout` alterna menu, briefing, duello, scelta della tecnica, finale e riepilogo nella stessa finestra. I pulsanti invocano le azioni e poi l’interfaccia aggiorna ciò che mostra.

Quando premi **Guardia**, `DuelloGrafico` passa il comando a `DuelloGoldrake`. Quest’ultimo ricarica l’energia, fa avanzare il turno tramite `Combattimento` e calcola la risposta del boss. La finestra visualizza i valori aggiornati e scrive l’esito nella cronaca. `DuelloConsole` può chiedere la stessa azione e mostrare il risultato senza dipendere da Swing.

La finestra tiene traccia delle modifiche dopo un turno o un passaggio di tappa. Un salvataggio o un caricamento riuscito azzera questo stato. Uscire o sostituire una partita con modifiche in memoria richiede conferma. Tornare al menu conserva il duello aperto.

## Dati e persistenza

Il catalogo `personaggi.xml` è una risorsa del progetto e contiene le statistiche iniziali, i contrattacchi e le mosse speciali. `CatalogoPersonaggi` usa JAXP e DOM per leggere l’albero del documento.

La partita si salva nella cartella utente, in `.goldrake-rpg/partita.xml`, mediante `Properties` in formato XML. Il file conserva la versione del formato, la tappa, la vita di entrambi i combattenti, l’energia di Goldrake, l’eventuale tecnica scelta e la fase del boss. La fase permette di ripristinare anche un attacco già annunciato. La versione 5 aggiunge i danni e i conteggi delle azioni per tappa. Il riepilogo segnala eventuali conteggi parziali quando si riparte da un salvataggio precedente all’introduzione delle statistiche. La scrittura passa per un file temporaneo, nella stessa cartella, che sostituisce quello precedente con uno spostamento atomico. Il caricamento controlla i valori e può leggere anche `partita.properties`, il file usato dalla prima versione. Un errore di lettura viene mostrato nell’interfaccia e lascia disponibile la partita già in memoria.

Le versioni 1–4 restano leggibili. La versione 1 riparte dal duello lunare, la versione 2 introduce la tappa, la versione 3 la tecnica premio e la versione 4 la fase del boss. Le statistiche mancanti nei file precedenti vengono indicate come assenti o parziali.

Il salvataggio è disponibile durante un turno di Goldrake con entrambi i combattenti ancora in piedi. La scelta della tecnica dopo la valle salva automaticamente l’inizio della tappa in città. Il riepilogo raccoglie i tentativi vinti e il danno effettivo fino ai punti vita rimasti al bersaglio. Riprovare una tappa azzera i contatori del tentativo perso. La schermata finale e il riepilogo restano consultabili nella sessione corrente.

## Estensioni

Per bilanciare un boss esistente si modificano i suoi valori nel catalogo. Ad esempio, l’attributo `danno` di `speciale` cambia la potenza della mossa annunciata e `dopo` cambia il numero di risposte normali che precedono la carica. All’avvio il catalogo verifica che ogni tappa abbia esattamente un boss e che i valori richiesti siano validi.

Una quarta arena richiede una voce in `Tappa`, l’aggiornamento di `successiva()` e della condizione di ultima tappa in `DuelloGoldrake`, un boss nel catalogo, le relative immagini e la loro associazione in `Arena`. Si devono aggiornare anche i testi della guida e del finale. Il riepilogo itera sulle tappe definite nell’enum. Se cambia il significato dei dati salvati, occorre aggiornare la versione del formato e il caricamento.

Una terza tecnica premio richiede una voce in `TecnicaPremio`. La schermata della scelta costruisce una scheda per ogni voce dell’enum. Le descrizioni e la disposizione delle schede vanno adattate alla nuova tecnica e la guida va aggiornata.

La logica del duello non dipende da Swing, quindi un’altra interfaccia può invocare le stesse operazioni e presentare i risultati a modo suo. Un eventuale client web richiederebbe un servizio che esponga tali operazioni e gestisca le sessioni. La versione attuale usa file locali e mantiene una partita in memoria per ogni finestra. Un servizio condiviso richiederebbe anche una strategia per gestire richieste concorrenti e un archivio per utente.

## Verifiche e limiti della versione

Il 19 novembre 2026 è stata eseguita una compilazione pulita con Gradle e Java 25 su macOS. Una verifica temporanea ha eseguito 353 controlli su campagne complete con entrambe le tecniche premio, alternanza delle tappe, attacchi speciali e Guardia, salvataggio e caricamento di stato e statistiche, energia insufficiente, sconfitta e nuovo tentativo. Sono state controllate anche la lettura dei formati 1–4 e del precedente file Properties, oltre al rifiuto di un XML corrotto. I file usati per queste prove sono stati creati in cartelle temporanee.

Il repository non contiene una suite di test JUnit. La verifica temporanea è stata eseguita separatamente. Le prove grafiche completano il controllo del modello verificando la navigazione e la leggibilità delle schermate. La compilazione e l’avvio su Windows e Linux richiedono una verifica su tali sistemi.

La versione corrente offre una campagna locale di tre duelli e un singolo slot di salvataggio. Il finale completato viene mantenuto nella sessione aperta. Una versione futura potrebbe aggiungere più slot, la registrazione della campagna completata e una selezione libera delle arene.

## Domande comuni

**Che differenza c’è tra Torna al duello e Carica salvataggio?** Il primo riapre il duello in memoria. Il secondo legge dal disco lo stato registrato l’ultima volta.

**Perché la Guardia è utile quando il boss annuncia un attacco?** Riduce il danno in arrivo e recupera fino a 10 punti di energia. Richiede un turno.

## Dichiarazione di uso dell’intelligenza artificiale

Durante la realizzazione del progetto è stato utilizzato ChatGPT come strumento di supporto allo sviluppo e alla revisione. Il contributo personale dell’autore ha riguardato la scelta del tema e delle funzionalità, la valutazione delle proposte e dell’interfaccia e le prove manuali del gioco. ChatGPT ha fornito spiegazioni, proposte di implementazione e assistenza nella scrittura e nella revisione di parti del codice. Le soluzioni sono state adattate alle esigenze di Goldrake RPG e verificate durante lo sviluppo.

In particolare, ChatGPT è stato utilizzato per approfondire e svolgere queste attività.

- Approfondire aspetti teorici e pratici di Java e Swing e configurare Java 25, Gradle, IntelliJ IDEA e Git.
- Confrontare alternative di progettazione e organizzazione del codice, condividendo le regole dei duelli tra interfaccia grafica e terminale.
- Preparare e rivedere parti del combattimento, dell’interfaccia, del catalogo dei personaggi e della persistenza XML.
- Analizzare errori di compilazione e problemi incontrati durante lo sviluppo ed eseguire verifiche del gioco e dei salvataggi.
- Generare o modificare sprite e sfondi delle arene e del menu attraverso gli strumenti di generazione di immagini di ChatGPT.
- Preparare e rivedere la documentazione del progetto.

L’intervento sul codice ha incluso le regole dei turni, la Guardia, gli attacchi annunciati dei boss, la scelta della tecnica, le schermate Swing, il salvataggio XML e il riepilogo delle statistiche. L’assistenza alla documentazione ha riguardato README, Wiki e guida interna.

Le prove manuali svolte dall’autore hanno accompagnato lo sviluppo con controlli dei risultati nel terminale e nell’interfaccia grafica. L’assistente ha inoltre preparato ed eseguito verifiche tecniche della compilazione, della campagna e della compatibilità dei salvataggi. Queste verifiche hanno usato cartelle temporanee dedicate.
