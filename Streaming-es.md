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

## Chat y alertas

La pestaña Stream aloja el **dock de chat combinado** (columna izquierda).
Gestiona una cuenta por plataforma - Twitch, Kick, YouTube - y muestra los
mensajes de todas las plataformas conectadas en la misma lista, cada linea
con su insignia (`[Twitch]`, `[Kick]`, `[YouTube]`). Un envío llega a todas
las cuentas capaces a la vez; los destinos rechazados se nombran, nada
falla en silencio. Las respuestas se dirigen a la plataforma del mensaje
original.

**Los tokens se quedan fuera**: el token introducido va directo a la
bóveda de credenciales del sistema operativo (Administrador de credenciales
de Windows, kernel keyutils en Linux, Llavero de macOS). La lista de cuentas
y el archivo de configuracion solo contienen plataforma y canal - el token
se lee de la bóveda al conectar. Al eliminar una cuenta se borra también su
entrada en la bóveda.

**Editor de informacion del stream**: el dock tambiñn ofrece un borrador
compartido de **titulo** y **juego/categoria** con un botón de aplicar por
plataforma y un botón **Aplicar a todos**. Cada aplicación se ejecuta en
segundo plano y comunica un resultado honesto por plataforma (Twitch vía la
actualización de canal de Helix con búsqueda del juego, Kick vía el
endpoint público de canales con búsqueda de categoria, titulo de YouTube
vía la Data API) - un fallo en una plataforma nunca bloquea a las demás.
Los tokens se leen de la bóveda solo al aplicar.

Los eventos de interacción capturados (follows, subs, donaciones, raids)
aparecen en la misma lista y además en el **dock de alertas combinado**
junto al chat - una lista en vivo para todas las plataformas. Detalles: la
documentacion versionada del
[dock de chat](https://github.com/thoser666/Rivulet/blob/develop/docs/twitch-chat.md)
y de la
[ingesta de alertas](https://github.com/thoser666/Rivulet/blob/develop/docs/alerts-ingest.md).

## Pista VOD (audio de grabación con copyright seguro)

La vista **Stream** ofrece una sección plegable **Pista VOD**. Activa
**VOD-Track aktivieren (dritte Audiospur in der lokalen Aufnahme)** y
**VOD-Track in die Aufzeichnungsdatei aufnehmen** para dar a la grabación
local una rama de audio independiente mientras el directo se mantiene
limpio - útil para música que puede permanecer en la grabación pero no
transmitirse. La rama de grabación solo existe cuando ambas opciones están
activadas, y el cambio se aplica a partir del próximo inicio de sesión.

Mientras la pista está activa, la etapa de mux FLV del directo lleva un
marcador `Rivulet-ivod` en su onMetaData, de modo que las herramientas
posteriores pueden reconocer la sesión marcada. Detalles: la documentación
versionada del
[control de calidad de streaming M3](https://github.com/thoser666/Rivulet/blob/develop/docs/m3-streaming-quality-gate.md).

Last reviewed: 2026-09-18
Relacionado: [Discord-Setup](Discord-Setup-es) — estado de Rich Presence con
los archivos `discord/` incluidos en la carpeta de instalación.

## Protocolos de baja latencia

SRT/RIST y WHIP/WebRTC están en fase de integración. Los diálogos de
configuración y los smoke tests de CI no sustituyen una prueba contra el
receptor productivo o la SFU deseada.
