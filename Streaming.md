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

## Chat & Alerts

The Stream tab hosts the **combined chat dock** (left column). It manages one
account per platform - Twitch, Kick, YouTube - and shows every connected
platform's messages in the same list, each line badged (`[Twitch]`, `[Kick]`,
`[YouTube]`). A broadcast send goes to every capable account at once; rejected
legs are named, nothing fails silently. Threaded replies route back to the
platform of the parent message.

**Tokens stay out of the config**: the token you paste goes straight into the
operating system credential vault (Windows Credential Manager, kernel keyutils
on Linux, macOS Keychain). The account list and the config file only ever hold
platform and channel - the token is read from the vault at connect time.
Remove an account and its vault entry is deleted with it.

Captured engagement events (follows, subs, donations, raids) appear in the
same list and additionally in the **combined alerts dock** beside the chat -
one live list for all platforms. Details: the versioned
[Chat Dock documentation](https://github.com/thoser666/Rivulet/blob/develop/docs/twitch-chat.md)
and [alerts-ingest documentation](https://github.com/thoser666/Rivulet/blob/develop/docs/alerts-ingest.md).

Last reviewed: 2026-09-15
## Low-Latency-Protokolle

SRT/RIST und WHIP/WebRTC befinden sich in der Integrationsphase. Die jeweiligen
Konfigurationsdialoge und CI-Smokes sind kein Ersatz für einen Test gegen den
produktiven Receiver oder die gewünschte SFU.
