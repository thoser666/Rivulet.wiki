# Streaming

[English](Streaming) · [Deutsch](Streaming-de) · [Español](Streaming-es) · [Languages](Languages)

## Plattform einrichten

Öffne **Stream** und wähle Twitch, YouTube, Kick oder Custom. Trage den
Stream-Key ein und verwende nach Möglichkeit den vorgegebenen `rtmps://`-
Ingest-Endpunkt. Der Key wird in Rivulet maskiert und darf nicht ins Wiki,
Repository oder in Screenshots gelangen.

## Testablauf

1. Ziel konfigurieren.
2. Qualitäts-Preset wählen.
3. Optional Adaptive Bitrate und Stream Delay aktivieren.
4. Mit einem privaten oder nicht gelisteten Stream testen.
5. Status, FPS, Queue und Latenz beobachten.

Mehrere Ziele können unabhängig überwacht werden. Ein Fehler bei einem Ziel
sollte andere Ziele nicht stoppen.

Verwandt: [Discord-Setup](Discord-Setup) — Rich-Presence-Status mit den im
Installationsordner mitgelieferten `discord/`-Dateien.

## Low-Latency-Protokolle

SRT/RIST und WHIP/WebRTC befinden sich in der Integrationsphase. Die jeweiligen
Konfigurationsdialoge und CI-Smokes sind kein Ersatz für einen Test gegen den
produktiven Receiver oder die gewünschte SFU.
