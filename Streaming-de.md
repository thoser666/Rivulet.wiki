# Streaming

[English](Streaming) · **Deutsch** · [Español](Streaming-es) · [Startseite](Home-de)

Rivulet unterstützt RTMPS-Ziele für Twitch, YouTube, Kick und benutzerdefinierte
Server. Wähle im **Stream**-Bereich ein Preset, trage die Ingest-URL ein und
speichere den Stream-Key ausschließlich in der Anwendung.

- Verwende nach Möglichkeit `rtmps://`.
- Starte zunächst einen privaten oder nicht gelisteten Teststream.
- Bei Verbindungsproblemen URL, Key, Firewall und Plattformstatus prüfen.
- SRT/RIST und WHIP sind separate technische Pfade; ihre Voraussetzungen stehen
  in der [versionierten Streaming-Doku](https://github.com/thoser666/Rivulet/blob/develop/docs/m3-streaming-quality-gate.md).

Stream-Keys niemals in Wiki-Seiten, Screenshots oder öffentlichen Logs teilen.

## Chat & Alerts

Der Stream-Bereich hostet das **kombinierte Chat-Dock** (linke Spalte). Es
verwaltet je ein Konto pro Plattform - Twitch, Kick, YouTube - und zeigt die
Nachrichten aller verbundenen Plattformen in derselben Liste an, jede Zeile
mit Badge (`[Twitch]`, `[Kick]`, `[YouTube]`). Ein Senden geht an alle
sendefähigen Konten gleichzeitig; abgelehnte Ziele werden namentlich
gemeldet, nichts scheitert still. Antworten werden zur Plattform der
ursprünglichen Nachricht geroutet.

**Tokens bleiben draußen**: Der eingegebene Token wandert direkt in den
Betriebssystem-Tresor (Windows-Anmeldeinformationsverwaltung, Kernel-keyutils
unter Linux, macOS-Schlüsselbund). Kontenliste und Konfigurationsdatei
enthalten nur Plattform und Kanal - der Token wird beim Verbinden aus dem
Tresor gelesen. Wird ein Konto entfernt, verschwindet auch sein
Tresor-Eintrag.

**Stream-Info-Editor**: Das Dock bietet zusätzlich einen gemeinsamen
Entwurf für **Titel** und **Spiel/Kategorie** mit einem
Übernehmen-Button je Plattform plus **Auf alle anwenden**. Jede Anwendung
läuft im Hintergrund und meldet ein ehrliches Ergebnis pro Plattform
(Twitch über die Helix-Kanalaktualisierung inkl. Game-Lookup, Kick über
den Public-Channels-Endpunkt inkl. Category-Lookup, YouTube-Titel über die
Data API) - ein Fehler auf einer Plattform blockiert die anderen nie. Tokens
werden nur beim Übernehmen aus dem Tresor gelesen.

Erfasste Engagement-Events (Follows, Abos, Spenden, Raids) erscheinen in
derselben Liste und zusätzlich im **kombinierten Alerts-Dock** neben dem
Chat - eine gemeinsame Live-Liste für alle Plattformen. Details: die
versionierte
[Chat-Dock-Doku](https://github.com/thoser666/Rivulet/blob/develop/docs/twitch-chat.md)
und die
[Alerts-Ingest-Doku](https://github.com/thoser666/Rivulet/blob/develop/docs/alerts-ingest.md).

## VOD-Track (urheberrechts-sichere Aufnahme-Audio)

Der **Stream**-Bereich bietet einen aufklappbaren Abschnitt **VOD-Track**.
Aktiviere **VOD-Track aktivieren (dritte Audiospur in der lokalen Aufnahme)**
und **VOD-Track in die Aufzeichnungsdatei aufnehmen**, um der lokalen
Aufnahme eine separate Audio-Branch zu geben, während der Live-Stream sauber
bleibt - nützlich für Musik, die in der Aufnahme bleiben darf, aber nicht
gestreamt werden darf. Die Aufnahme-Branch existiert nur, wenn beide Optionen
aktiviert sind; die Änderung greift ab dem nächsten Sitzungsstart.

Solange der Track aktiv ist, trägt die FLV-Streaming-Mux-Stufe einen
passenden `Rivulet-ivod`-Marker im onMetaData, damit nachgelagerte Tools die
markierte Sitzung erkennen. Details: die versionierte
[M3-Streaming-Quality-Gate-Doku](https://github.com/thoser666/Rivulet/blob/develop/docs/m3-streaming-quality-gate.md).

Last reviewed: 2026-09-18
Verwandt: [Discord-Setup](Discord-Setup-de) — Rich-Presence-Status mit den im
Installationsordner mitgelieferten `discord/`-Dateien.
