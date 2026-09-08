# Getting Started

[English](Getting-Started) · [Deutsch](Getting-Started-de) · [Español](Getting-Started-es) · [Idiomas](Languages)

## Instalación

Descarga el paquete adecuado desde las [Releases](https://github.com/thoser666/Rivulet/releases):

- Windows: `.msi`
- Linux: `.AppImage`
- macOS: `.dmg`

Instálalo con los permisos normales del sistema operativo e inicia Rivulet.
La referencia completa está en la [guía de usuario](https://github.com/thoser666/Rivulet/blob/develop/docs/user-guide.md).

## Permisos

- **Windows:** permite la grabación de pantalla y, si es necesario, el acceso al micrófono.
- **Linux/Wayland:** confirma el acceso al portal y a PipeWire.
- **Linux/X11:** asegúrate de que un servidor X y las dependencias de captura estén disponibles.
- **macOS:** concede grabación de pantalla y micrófono en los ajustes del sistema.

## Primera grabación

1. Abre **Record**.
2. Selecciona monitor o ventana.
3. Revisa la vista previa en vivo.
4. Haz clic en **Start Recording**.
5. Detén tras unos segundos y comprueba el archivo MP4.

Si no llegan fotogramas, Rivulet muestra el error en la GUI y finaliza la
grabación tras el timeout configurado.
