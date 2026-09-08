# Linux

[English](Linux) · [Deutsch](Linux-de) · [Español](Linux-es) · [Idiomas](Languages)

## Captura

En Wayland se necesitan permisos de portal y PipeWire. En X11 deben existir
un servidor X y las dependencias de captura. Para el listado de ventanas, la
ruta de CI usa `xdotool`; los entornos de escritorio locales pueden diferir.

## Audio y GStreamer

Comprueba que los plugins de GStreamer necesarios estén instalados. Los
filtros de audio opcionales no disponibles se muestran en la GUI y no
impiden necesariamente la grabación.

## Logs

Los logs diarios están en el directorio de datos del usuario bajo
`Rivulet/logs/`.
