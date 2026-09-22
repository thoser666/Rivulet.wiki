# Guía de grabación

[English](Aufnahme-Anleitung) · [Deutsch](Aufnahme-Anleitung-de) · [Español](Aufnahme-Anleitung-es) · [Idiomas](Languages)

## Elegir la fuente

En la sección **Record** están disponibles, según la plataforma, captura de
monitor, ventana, región y de juego. Con fuentes de ventana, la lista puede
actualizarse con **Refresh**. Revisa siempre la vista previa en vivo antes de
empezar.

## Calidad

Elige un preset como 1080p60, 1080p30 o 720p30, o configura códec, resolución,
FPS y bitrate en **Settings**.

## Audio

En el **Mixer** selecciona audio del sistema y micrófono, revisa los niveles y
ajusta el volumen. Los filtros que falten se muestran como aviso, no se
descartan en silencio.

Con una **pista VOD** activa en los ajustes de Stream, la grabación local
obtiene una tercera pista de audio independiente mientras el directo se
mantiene limpio - útil para música que puede permanecer en la grabación pero
no transmitirse. El cambio se aplica a partir del próximo inicio de sesión.
Detalles: [Streaming](Streaming-es).

## Overlay y Replay

El overlay de temporizador/FPS muestra el tiempo de grabación y la tasa de
fotogramas actual. El Replay Buffer conserva los últimos segundos y los guarda
con el botón de la GUI o F12 como MP4 independiente.

## Control remoto mediante Stream Deck

Rivulet habla **OBS WebSocket v5**: el mismo protocolo que los plugins de OBS
del ecosistema Stream Deck. Un plugin que hable obs-websocket v5 (p. ej.
"OBS Tools" de BarRaider) se conecta directamente: en Rivulet activa
**Remote control** en **Settings → OBS WebSocket (Stream Deck)**, anota el
puerto `4455` (por defecto) y define opcionalmente una contraseña; en el
plugin introduce el host `127.0.0.1`, el mismo puerto y la contraseña,
versión de protocolo 5. Cambiar escenas, iniciar/detener/pausar la grabación,
iniciar/detener la emisión, silenciar, guardar/activar el búfer de replay y
el modo estudio funcionan de inmediato; los iconos de los botones siguen los
eventos incluso cuando cambias el estado en la ventana de Rivulet. El servidor escucha solo en esta máquina. Los plugins
oficiales "OBS Studio" de Elgato son plugins internos de OBS y no usan
obs-websocket. Detalles: la documentación versionada de
[obs-websocket](https://github.com/thoser666/Rivulet/blob/develop/docs/obs-websocket.md)
y la página del wiki [Stream Deck](Stream-Deck-es).

## Diagnóstico de errores

Con una vista previa en negro o congelada, actualiza primero la fuente y
revisa los permisos. Después consulta el log del día; no publiques rutas
privadas ni claves.

Last reviewed: 2026-09-22

