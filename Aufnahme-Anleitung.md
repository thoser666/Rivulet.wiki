# Aufnahme-Anleitung

[English](Aufnahme-Anleitung) · [Deutsch](Aufnahme-Anleitung-de) · [Español](Aufnahme-Anleitung-es) · [Languages](Languages)

## Quelle wählen

Im Bereich **Record** stehen je nach Plattform Monitor-, Fenster-, Regions- und
Game-Capture zur Verfügung. Bei Fensterquellen kann die Liste mit **Refresh**
aktualisiert werden. Prüfe immer die Live-Vorschau, bevor du startest.

## Qualität

Wähle ein Preset wie 1080p60, 1080p30 oder 720p30 oder konfiguriere Codec,
Auflösung, FPS und Bitrate in **Settings**.

## Audio

Im **Mixer** Systemaudio und Mikrofon auswählen, Pegel prüfen und Lautstärke
anpassen. Fehlende Filter werden als Warnung angezeigt, nicht still verschluckt.

Ist in den Stream-Einstellungen ein **VOD-Track** aktiv, enthält die Aufnahme
zusätzlich eine dritte, separate Audiospur - der Live-Stream bleibt davon
unberührt. Die Änderung greift ab dem nächsten Sitzungsstart. Details:
[Streaming](Streaming).

## Overlay und Replay

Timer/FPS-Overlay zeigt Aufnahmezeit und aktuelle Bildrate. Der Replay Buffer
hält die letzten Sekunden und speichert sie über den GUI-Button oder F12 als
separates MP4.

## Remote control via Stream Deck

Rivulet speaks **OBS WebSocket v5** — the same protocol as the Stream Deck
ecosystem's OBS plugins. A plugin that speaks obs-websocket v5 (e.g. "OBS
Tools" by BarRaider) connects directly: in Rivulet enable **Remote control**
under **Settings → OBS WebSocket (Stream Deck)**, note port `4455` (default)
and optionally set a password; in the plugin enter host `127.0.0.1`, the same
port and the password, protocol version 5. Scene switching, record
start/stop/pause, stream start/stop, mute, replay buffer save/toggle and
studio mode work out of the box; button icons follow the events even when
you change state in the Rivulet window.
The server listens on this machine only. The official Elgato "OBS Studio"
plugins are internal OBS plugins and do not use obs-websocket. Details: the
versioned
[obs-websocket documentation](https://github.com/thoser666/Rivulet/blob/develop/docs/obs-websocket.md)
and the [Stream Deck](Stream-Deck) wiki page.

## Fehlerdiagnose

Bei schwarzer oder stehender Vorschau zuerst Quelle aktualisieren und
Berechtigungen prüfen. Danach heutige Logdatei kontrollieren; keine privaten
Pfade oder Schlüssel veröffentlichen.

Last reviewed: 2026-09-22
