<img src="src/main/resources/it/italiandudes/project_real_estate/resources/image/logo/main.png" alt="Logo" width="140">

# ProjectRealEstate
L'applicazione richiede Java 21.
NOTA: Per hostare una partita bisogna aver configurato il firewall del computer host (se attivo) con la porta TCP da usare, ed eventualmente aprire la medesima porta TCP anche sul router, se i giocatori sono fuori dalla rete locale.

# Sviluppo
Il motore di gioco (pacchetto `game`) non conosce né finestre né rete: riceve un `Command` e produce dei `GameEvent`.
Per far giocare solo i bot, senza aprire nessuna finestra, e vedere quanto dura una mappa e quali proprietà sono troppo forti:
```
java -jar ProjectRealEstate-<versione>.jar --simulate [partite] [giocatori] [EASY|MEDIUM|HARD] [file della mappa]
```
Per i test: `gradlew test`. Con `gradlew test -Dfuzz.games=<n> -Dfuzz.seed=<n>` si cambia quante partite casuali giocare, e da quale partire.

# Licenze di terze parti
I font Fredoka e Jersey 25 sono distribuiti con licenza SIL Open Font License 1.1 (vedi `OFL.txt` e `Jersey25-OFL.txt` accanto ai font).
