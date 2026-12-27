# DeskBox: ordena el escritorio de Windows con widgets nativos

**Proyecto:** [Tianyu199509/DeskBox](https://github.com/Tianyu199509/DeskBox) · **Web:** https://deskbox.fun · **Licencia:** GPL-3.0 (doble licencia comercial desde la 1.6.0)

DeskBox es un organizador de escritorio gratuito y de código abierto para Windows 10/11, alternativa abierta a Stardock Fences. Añade una capa ligera de widgets con aspecto nativo de Windows 11 (WinUI 3) sin sustituir el Explorador y sin mover tus archivos a una base de datos propietaria: detrás de cada caja hay una carpeta real.

## Qué hace

- **Cajas de archivos sobre carpetas reales**: crea cajas gestionadas o mapea una carpeta existente sin moverla; vista de iconos o lista, menús contextuales nativos, arrastrar y soltar como en el Explorador.
- **Agrupación y ordenación**: apila archivos parecidos, agrupa varias cajas en un mismo sitio con pestañas y ordena el escritorio acumulado; las descargas nuevas se pueden clasificar solas.
- **Widgets integrados**: tareas, notas rápidas, reproductor de música local, clima, reloj/calendario/cuenta atrás e historial del portapapeles.
- **Buscador global** del escritorio (archivos, notas, tareas, historial y aplicaciones).
- **Widgets personalizados declarativos**: se definen con un `manifest.json` y se renderizan con controles nativos WinUI 3, sin WebView permanente; incluye creación asistida por IA en un sandbox QuickJS con puente MCP.
- **Local y sin telemetría**: funciona en local, no recoge telemetría.

## Requisitos e instalación

- Windows 10 versión 2004 (build 19041) o posterior, o Windows 11 (22H2+ recomendado), en x64 o ARM64.
- Descarga el instalador de tu arquitectura desde las *Releases* del repositorio o desde deskbox.fun y verifica el archivo `.sha256` que lo acompaña antes de ejecutarlo. Los instaladores oficiales recientes van firmados (Authenticode).
- Tecnología: C#, WinUI 3, .NET 10 Native AOT, Windows App SDK y capa nativa Rust para la integración con el shell.

## Avisos

- Es un proyecto de un solo desarrollador, muy activo (unas 11.900 estrellas en diciembre de 2026); las contribuciones externas por pull request están temporalmente pausadas.
- Al ser una utilidad que toca el escritorio y los archivos, pruébala primero en una máquina de laboratorio o con copia de seguridad de las carpetas que mapees, y descarga solo desde el repositorio oficial o deskbox.fun.
