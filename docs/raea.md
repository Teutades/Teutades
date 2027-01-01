# Raea: vídeos, gráficos en movimiento, 3D y juegos escritos por tu agente y renderizados en tu GPU

Guía en castellano de gitmaster, verificada el 1/1/2027.

- Original: [shinyobjectz/raea](https://github.com/shinyobjectz/raea)
- Fork clasificado: **pendiente** — GitHub aplicó su límite secundario de
  creación («submitted too quickly») al intentarlo el 1/1/2027 y se verificó
  después que `Teutades/raea` aún no existe. Entra en la siguiente tanda
  lenta, clasificado en Inteligencia artificial con descripción y topics en
  castellano y Actions apagado.
- Licencia: FSL-1.1-ALv2 (Functional Source License), no código abierto OSI
- Última versión verificada: v0.3.1, del 30/12/2026

## Qué afirma el reel

Que tu IA puede escribir vídeos y juegos que se renderizan en tu propia GPU:
Raea convierte React y TypeScript en gráficos en movimiento, 3D y juegos
interactivos, y hasta detecta texto recortado, fotogramas congelados y
problemas de audio antes de que nadie lo vea.

## Qué está verificado

El original es shinyobjectz/raea, creado el 18/10/2026, con 9.561 estrellas
y 686 forks al verificarlo, activo el 31/12/2026. Es «Render Anything»: el
agente edita y tú dices qué cambiar. Una escena es un fichero TypeScript que
mezcla texto, metraje, sonido y 3D, y el mismo corte genera todas las
versiones —aperturas, duraciones y formatos 9:16, 1:1…— compartiendo las
partes repetidas, que es de donde sale su velocidad en campañas. Trae
`raea serve` para revisar versiones en el navegador y comentar sobre la
imagen, corte por palabras transcritas con subtítulos que siguen al corte,
juegos jugables en ventana, páginas web que reproducen la escena, servidor
MCP para Claude Code y Codex, y trazado de rayos opcional con sombras y
reflejos reales. Gratis y sin cuenta; macOS Apple Silicon, Linux x86_64 y
Windows 10/11.

## Matices que el reel no cuenta

- **Ya no es React.** El reel es de noviembre de 2026, época de la 0.2. La
  0.3, reescrita desde cero, usa **Solid y Three.js** y **no puede ejecutar
  proyectos de la 0.2 o anteriores**, que estaban en React. El instalador
  sustituye la versión vieja y deja tus proyectos intactos, pero esos
  proyectos dejan de renderizar hasta migrarlos.
- **«Código abierto» con asterisco.** La licencia es FSL-1.1-ALv2: puedes
  usarlo para casi todo, incluido trabajo profesional, pero no para ofrecer
  un producto o servicio comercial que compita con Raea; cada versión pasa a
  Apache 2.0 a los dos años. Para vídeos de clientes y del curso, uso
  permitido; para montar un «Render Anything» propio como servicio, no.
- **Tu GPU manda.** El render sin navegador va en tu GPU; en Mac y Linux con
  gráficos Intel el vídeo se queda en GPU de principio a fin, y en el resto
  pasa por FFmpeg y tarda más. En un servidor solo CPU, como la VM web, el
  render será lento: esto es herramienta de puesto con GPU, no de servidor.
- **La detección de fallos es afirmación del reel.** El repositorio trae
  comprobaciones de duración y una skill de trabajo para el agente, pero no
  se verificó un detector de texto recortado o fotogramas congelados como
  función cerrada; trátalo como revisión asistida por el agente, no como
  garantía automática.
- **Instalación por tubería.** El método oficial es `curl … | sh` (y
  `irm … | iex` en Windows): descargar el instalador, leerlo y ejecutarlo
  después es la forma prudente, como con cualquier script remoto.
- Proyecto muy joven y de ritmo rápido —0.3 reescrita a finales de diciembre,
  con funciones de la 0.2 aún ausentes, como la app de escritorio o la línea
  de tiempo de arrastrar y soltar—: espera cambios e incompatibilidades.

## Instalación

macOS Apple Silicon y Linux x86_64:

```sh
curl -fsSL https://raea.io/install | sh
```

Windows 10/11, en PowerShell:

```powershell
irm https://raea.io/install.ps1 | iex
```

En Linux hacen falta FFmpeg y sonido del sistema
(`sudo apt install ffmpeg libasound2t64 libpipewire-0.3-0`). Para trabajar
sobre el código: Bun y FFmpeg, `bun install` y `bun run check`. Con agente
MCP: `claude mcp add raea -- raea mcp` o el equivalente de Codex.

## Riesgos y límites

- Es un agente con manos sobre tus ficheros de proyecto: trabajar en carpeta
  propia, con copia o git, y revisar antes de publicar o enviar; aprobar,
  compartir y enviar quedan en manos de la persona, como dice el propio
  proyecto.
- Los derechos del metraje, la música y las fuentes que metas en la escena
  son tuyos de comprobar; que el render sea local no licencia el contenido.
- La nube de equipos del autor es opcional y de pago por acceso; en local no
  hace falta cuenta.

## Encaje

Alternativa seria a HyperFrames y Remotion para vídeos de clase y de
comercio de proximidad cuando hay GPU: un fichero por escena, versiones por
formato sin rehacer el corte y revisión comentada sobre la imagen, muy en la
línea de «el agente edita, la persona aprueba». Para alumnado, en equipo con
GPU y proyecto desechable; para la VM CPU, no. Y ojo a la licencia si algún
día se ofrece como servicio a terceros.
