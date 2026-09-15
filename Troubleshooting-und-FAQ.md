# Troubleshooting und FAQ

[English](Troubleshooting-und-FAQ) · [Deutsch](Troubleshooting-und-FAQ-de) · [Español](Troubleshooting-und-FAQ-es) · [Languages](Languages)

## Die Vorschau ist leer

Quelle aktualisieren, Berechtigungen prüfen und sicherstellen, dass Monitor
oder Fenster sichtbar ist. Unter Linux Wayland-Portal/PipeWire, unter Windows
Bildschirmaufnahme und unter macOS Bildschirmaufnahme-Berechtigung prüfen.

## Es wird keine MP4 angelegt

Aufnahme einige Sekunden laufen lassen, anschließend stoppen und den Ausgabeort
prüfen. Bei einem No-Frame-Fehler die GUI-Meldung und die heutige Logdatei
prüfen. Hardware-Encoding testweise deaktivieren.

## Streaming verbindet nicht

Ingest-URL, Plattform und Key prüfen. Für Plattform-Presets `rtmps://`
verwenden. Bei SRT/RIST zunächst Plugin-Verfügbarkeit und Receiver-Modus
prüfen.

## Update meldet `msiexec` Code 3010

Das ist kein Fehler: Die MSI-Installation war erfolgreich, Windows empfiehlt
lediglich einen Neustart. Details stehen in der [Update-Dokumentation](https://github.com/thoser666/Rivulet/blob/develop/docs/update-troubleshooting.md).

## Wo liegen die Logs?

- Windows: `%LOCALAPPDATA%\\Rivulet\\logs\\`
- Linux: `$XDG_DATA_HOME/Rivulet/logs/`
- macOS: systemüblicher Datenordner unter `Rivulet/logs/`

Crash-Blöcke beginnen mit `===== RIVULET CRASH =====`.

## Fehler melden

Version, Betriebssystem, reproduzierbare Schritte und anonymisierte Logs
beifügen. Stream-Keys, Tokens, private Pfade und persönliche Fenster-Titel
vorher entfernen (Chat-Tokens liegen im System-Tresor und sind in Logs
ohnehin nicht enthalten).
