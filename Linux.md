# Linux

[English](Linux) · [Deutsch](Linux-de) · [Español](Linux-es) · [Languages](Languages)

## Capture

Unter Wayland werden Portal- und PipeWire-Berechtigungen benötigt. Unter X11
müssen X-Server und Capture-Abhängigkeiten vorhanden sein. Für die
Fensterauflistung verwendet der CI-Pfad `xdotool`; lokale Desktop-Umgebungen
können sich davon unterscheiden.

## Audio und GStreamer

Prüfe, ob die benötigten GStreamer-Plugins installiert sind. Nicht verfügbare
optionale Audiofilter werden in der GUI gemeldet und verhindern nicht
zwangsläufig die Aufnahme.

## Logs

Die Tageslogs liegen im Benutzer-Datenverzeichnis unter `Rivulet/logs/`.
