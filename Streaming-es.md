# Streaming

[English](Streaming) · [Deutsch](Streaming-de) · [Español](Streaming-es) · [Idiomas](Languages)

## Configurar la plataforma

Abre **Stream** y elige Twitch, YouTube, Kick o Custom. Introduce la clave de
stream y usa siempre que sea posible el endpoint de ingesta `rtmps://`
predefinido. La clave se muestra enmascarada en Rivulet y no debe llegar a la
wiki, al repositorio ni a capturas de pantalla.

## Procedimiento de prueba

1. Configura el destino.
2. Elige un preset de calidad.
3. Activa opcionalmente Adaptive Bitrate y Stream Delay.
4. Prueba con un stream privado o sin listar.
5. Observa estado, FPS, cola y latencia.

Se pueden supervisar varios destinos de forma independiente. Un error en un
destino no debería detener los demás.

Relacionado: [Discord-Setup](Discord-Setup-es) — estado de Rich Presence con
los archivos `discord/` incluidos en la carpeta de instalación.

## Protocolos de baja latencia

SRT/RIST y WHIP/WebRTC están en fase de integración. Los diálogos de
configuración y los smoke tests de CI no sustituyen una prueba contra el
receptor productivo o la SFU deseada.
