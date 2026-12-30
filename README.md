# timebench

timebench erfasst Projektzeit, Arbeitszeit und Urlaub in einer App. Dieses Repository enthält die
Installer der Desktop-App und die Kommandozeile. Mehr über das Produkt steht auf
[timebench.io](https://timebench.io/).

![Der Timer der Desktop-App mit laufender Zeit und dem Kalender der Woche](docs/desktop.png)

## Download

Die aktuellen Dateien liegen im [neuesten Release](https://github.com/rocketbase-io/tmbnch-releases/releases/latest).
Ältere Versionen findest du unter [Releases](https://github.com/rocketbase-io/tmbnch-releases/releases).

| System                              | Datei                              | Hinweis                                         |
| ----------------------------------- | ---------------------------------- | ----------------------------------------------- |
| macOS, Apple Silicon (M1 und neuer) | `tmbnch-<version>-arm64.dmg`       | Signiert und von Apple notarisiert              |
| macOS, Intel                        | `tmbnch-<version>-x64.dmg`         | Signiert und von Apple notarisiert              |
| Windows 10 und 11, 64 Bit           | `tmbnch-<version>-x64.exe`         | Signiert, installiert ohne Administratorrechte  |
| Debian, Ubuntu                      | `tmbnch-<version>-amd64.deb`       | `sudo apt install ./tmbnch-<version>-amd64.deb` |
| Andere Linux-Distributionen         | `tmbnch-<version>-x86_64.AppImage` | Braucht `xprop`, `xwininfo` und FUSE 2          |
| Kommandozeile und MCP-Server        | `tmbnch-cli-<version>.mjs`         | Eine Datei, braucht Node 22 oder neuer          |

Wer schon mit timebench arbeitet, findet dieselben Dateien in der Web-App unter **Get the apps**,
samt Installationshinweisen für das eigene System.

## Erster Start

1. Die App öffnet ihre Einstellungen. Trag die Adresse deines timebench-Servers ein, also die, die
   du auch im Browser öffnest.
2. Klick auf **Sign in**. Der Browser fragt nach einer Bestätigung und gibt die Anmeldung an die
   App zurück.
3. Das Timer-Fenster ist die App. Du erreichst es über das Symbol in der Menüleiste oder im Tray
   und über das Tastenkürzel `Ctrl+Alt+Shift+T`, auf dem Mac `Cmd+Alt+T`.

Die Desktop-App braucht einen timebench-Server. Ohne Zugang zu einem Server lässt sie sich
installieren, aber nicht nutzen.

## Was die App macht

- **Timer und Kalender.** Starte und stoppe Zeiten, trag Einträge nach und verschiebe sie im
  Kalender.
- **Der Tracker schreibt mit.** Die App merkt sich, welches Programm und welches Fenster vorn war,
  und schlägt dir daraus offene Stunden zum Buchen vor.
- **Du entscheidest, was gebucht wird.** Was der Tracker sieht, bleibt auf deinem Rechner. Zum
  Server gehen nur die Einträge, die du selbst buchst.
- **Aktualisiert sich selbst.** Die App lädt eine neue Version von deinem Server und installiert
  sie erst, wenn du auf **Restart** klickst.

![Die Zeiterfassung in der Web-App mit den Einträgen einer Woche](docs/web.png)

## Lizenz

timebench ist proprietäre Software der rocketbase.io software productions GmbH. Alle Rechte
vorbehalten. Die Dateien in diesem Repository sind für die Nutzung mit einem lizenzierten
timebench-Server bestimmt.

[Website](https://timebench.io/) · [Kontakt](https://timebench.io/kontakt/) ·
[Datenschutz](https://timebench.io/datenschutz/) · [Impressum](https://timebench.io/impressum/)
