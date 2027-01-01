# Manual completo: vídeos animados con IA sin gastar un peso

Autoría: gitmaster. Verificado el 1 de enero de 2027.

> Estado: el repositorio propio `manual-videos-animados-con-ia`, con el
> manual completo, implantación, ejecución, plantillas, ejemplo y scripts,
> está preparado y pendiente de creación: GitHub aplicó su límite secundario
> de creación en el intento del 1 de enero de 2027. Se creará en la siguiente
> tanda lenta y esta guía pasará a enlazarlo. No se presenta como existente
> hasta verificarlo en destino.

## La idea

Un agente de código (Antigravity, Claude Code o Codex) escribe la animación
como una página HTML; HyperFrames la renderiza fotograma a fotograma con
Chrome sin ventana y FFmpeg la convierte en MP4. La voz sale de Edge TTS, de
un modelo local o de tu propia grabación, y Whisper pone los subtítulos con
tiempos. Una hoja de estilo guardada como regla del proyecto hace que todos
los vídeos compartan paleta, ritmo y subtítulos sin reexplicarlo cada vez.

```text
Guion ─► Voz ─► Subtítulos con tiempos ─┐
Referencias ─► Hoja de estilo ──────────┤
                                        ▼
                          Agente escribe HTML
                                        ▼
                     HyperFrames + FFmpeg ─► MP4 vertical
```

## Lo verificado frente a lo afirmado

- **HyperFrames** (heygen-com/hyperframes): Apache-2.0, 117.627 estrellas al
  verificarlo, render local gratuito sin cuenta, Node.js 22.19+ y FFmpeg.
  Comandos: `init`, `lint`, `check`, `snapshot`, `preview`, `render`.
- **Antigravity**: plan Individual 0 € con cuota semanal de agente que Google
  no publica en cifras; más uso con Google AI Pro (21,99 €/mes en España al
  verificarlo). «Gratis» sí, «ilimitado» no.
- **Whisper / faster-whisper**: MIT, código y pesos, transcripción local sin
  enviar el audio fuera.
- **Edge TTS** (rany2/edge-tts): voces `es-ES-ElviraNeural` y
  `es-ES-AlvaroNeural` gratis y con subtítulos sincronizados, pero es un
  cliente no oficial del servicio de Microsoft: el texto viaja a su nube,
  necesita internet, puede dejar de funcionar y no hay permiso claro de uso
  comercial del audio. Para vídeos que venden: voz propia o local.
- **Referencias**: estudiar ritmo y composición para la hoja de estilo es
  legítimo; reutilizar música, imágenes o textos ajenos, no.

## El flujo en ocho pasos

1. Guion corto: gancho en 2 segundos, una idea por frase, cierre con acción.
   Unas 70 palabras para 30 segundos.
2. Voz con Edge TTS o grabada; escucharla entera antes de animar.
3. Subtítulos con tiempos: los de Edge TTS o faster-whisper en local.
4. Encargo completo al agente: guion, audio, subtítulos, hoja de estilo y
   formato 1080×1920.
5. Revisión sin renderizar: `lint`, `check`, `snapshot`, `preview`.
6. Render `draft` y revisión en el móvil, a tamaño real.
7. Render final en calidad alta.
8. Remate con FFmpeg: volumen a -14 LUFS y miniatura.

## Riesgos

Aprobar instalaciones del agente sin leer (ejecuta con tus permisos), cuota
opaca del plan gratuito, voz en la nube con guiones que no deben salir,
material de terceros sin licencia, etiquetado de contenido generado con IA
que piden las plataformas y datos personales visibles en fotogramas.

## Encaje

Explicar servicios de un negocio pequeño, convertir preguntas frecuentes en
vídeos cortos, material de clase reutilizable y catálogo animado con la
misma plantilla. No sustituye grabar a la persona cuando la confianza la
pone la cara; se combina: gancho en cámara, animación para explicar.
