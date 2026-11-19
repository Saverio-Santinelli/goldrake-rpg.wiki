# Requisiti e avvio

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

---

[Torna alla pagina iniziale](Home) · [Repository del progetto](https://github.com/Saverio-Santinelli/goldrake-rpg)
