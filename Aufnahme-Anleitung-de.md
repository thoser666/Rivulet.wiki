# Aufnahme-Anleitung

[English](Aufnahme-Anleitung) · **Deutsch** · [Español](Aufnahme-Anleitung-es) · [Startseite](Home-de)

## Quelle auswählen

Öffne **Record** und wähle Monitor, Fenster oder Region. Nutze die Live-Vorschau
und den manuellen Refresh, um das richtige Ziel zu bestätigen.

## Aufnahme

Klicke **Start Recording**. Timer und FPS werden in der Oberfläche angezeigt.
Klicke **Stop Recording** und prüfe den konfigurierten Ausgabeordner.

## VOD-Track

In den Stream-Einstellungen lässt sich ein **VOD-Track** aktivieren: Die
lokale Aufnahme erhält eine dritte, separate Audiospur, während der
Live-Stream sauber bleibt. Aktiv ist die Spur nur, wenn beide Optionen
(VOD-Track aktivieren und "VOD-Track in die Aufzeichnungsdatei aufnehmen")
gesetzt sind; die Änderung greift ab dem nächsten Sitzungsstart. Details:
[Streaming](Streaming-de).

## Fernsteuerung per Stream Deck

Rivulet spricht **OBS WebSocket v5** - dasselbe Protokoll wie die OBS-Plugins
des Stream-Deck-Oekosystems. Ein Plugin, das obs-websocket v5 spricht (z. B.
„OBS Tools“ von BarRaider), verbindet sich direkt: In Rivulet unter
**Settings → OBS WebSocket (Stream Deck)** den **Remote control** aktivieren,
Port `4455` (Standard) und optional ein Passwort setzen; im Plugin Host
`127.0.0.1`, denselben Port und das Passwort eintragen, Protokollversion 5.
Szenen wechseln, Aufnahme Start/Stopp/Pause, Stream Start/Stopp, Mute,
Replay-Puffer speichern/umschalten und Studio-Modus funktionieren sofort;
Knopf-Icons folgen den Events auch bei Aenderungen im Rivulet-Fenster. Der Server lauscht nur auf diesem Rechner. Die offiziellen
„OBS Studio“-Plugins von Elgato sind interne OBS-Plugins und nutzen
obs-websocket nicht. Details: die versionierte
[obs-websocket-Doku](https://github.com/thoser666/Rivulet/blob/develop/docs/obs-websocket.md)
und die Wiki-Seite [Stream Deck](Stream-Deck-de).

## Fehlerbehebung

Bei einer leeren Vorschau Berechtigungen, sichtbare Fenster und den aktuellen
Logeintrag prüfen. Siehe auch die [Update- und Diagnose-Doku](https://github.com/thoser666/Rivulet/blob/develop/docs/user-guide.md).

Last reviewed: 2026-09-22
