# my-yt: YouTube autoalojado, cronológico y sin algoritmo

Guía en castellano a partir de un reel de GitHub Projects del 7/11/2026. Autoría de la guía: gitmaster.

## Qué afirma el reel

«YouTube, pero autoalojado y cronológico»: ver tus suscripciones en un feed limpio, saltar los patrocinios automáticamente con SponsorBlock y resumir vídeos con un modelo de IA local.

## Lo verificado

- El proyecto original es [christian-fei/my-yt](https://github.com/christian-fei/my-yt), creado el 8/2/2025, con licencia **Unlicense** (dominio público) y 1.160 estrellas y 93 forks al verificarlo el 1/1/2027. Último push del original: 18/10/2026.
- Es una aplicación Node.js mínima, sin frameworks de cliente ni de servidor y con una sola dependencia (`nano-spawn`), que usa `yt-dlp` por detrás. La persistencia son ficheros JSON en disco: copia de seguridad y traslado triviales.
- Añades canales en ajustes y cada 30 minutos (configurable) raspa sus vídeos nuevos **sin clave API de YouTube** y los muestra en orden cronológico. Sin relacionados, sin comentarios y sin miniaturas clickbait (usa las neutras `mq2`).
- El modelo no es streaming desde Google: **descargas el vídeo** y lo ves en local, también sin conexión, en los dispositivos de tu red doméstica. Soporta Chromecast, picture-in-picture, reproducción en segundo plano, subtítulos WebVTT y marcadores con notas.
- Elimina los segmentos de patrocinio con SponsorBlock y transcodifica a h264 para compatibilidad (sobre todo iOS); la transcodificación se puede desactivar en ajustes si la CPU sufre.
- El resumen con IA es opcional y agnóstico: modelo local (Ollama o LM Studio) o proveedor alojado (OpenAI, Anthropic), con variables `AI_MODEL`, `AI_HOST`, `AI_ENDPOINT` y `AI_APIKEY`. El resumen se genera desde la transcripción/subtítulos del vídeo.

## Instalación

Con Docker, la vía recomendada para un servidor casero:

```bash
docker run -d -p 3000:3000 -v $HOME/my-yt-data:/app/data christianfei/my-yt:latest
```

O clonando el repositorio y con `docker compose up --build -d`. Sin Docker necesitas Node.js, `yt-dlp` y `ffmpeg` instalados, `npm i` y `npm start`; la aplicación escucha en `http://localhost:3000`.

Para resumir con tu Ollama local, apunta `AI_HOST` a su endpoint compatible con OpenAI y `AI_MODEL` al modelo que quieras; sin esas variables, simplemente no hay resúmenes y el resto funciona igual.

## Límites que el reel no cuenta

- **Descargar ocupa disco y CPU.** Cada vídeo que ves queda guardado y la transcodificación a h264 en CPU sin GPU puede tardar; hay ajustes de calidad y limpieza, pero la biblioteca crece si no la podas.
- **Depende de yt-dlp.** Cuando YouTube cambia algo, la descarga o el raspado pueden romperse hasta que yt-dlp se actualiza. Es el precio de no usar la API oficial.
- **El resumen lee la transcripción, no ve el vídeo.** Sin subtítulos no hay resumen, y lo visual (gráficos, demos, texto en pantalla) se pierde. Con proveedor en la nube, la transcripción sale de tu casa; con Ollama local, no.
- **SponsorBlock es colaborativo:** si nadie ha marcado los patrocinios de un vídeo, no se saltan.
- No hay cuentas de usuario ni permisos pensados para exponerlo a internet: es una aplicación de red doméstica. Si la publicas, ponla detrás de tu proxy con autenticación o VPN, como cualquier servicio casero.

## Riesgos y licencia

La Unlicense pone el código en dominio público: usarlo, copiarlo y modificarlo sin condiciones. El riesgo no es la licencia del programa, sino el contenido: descargar vídeos puede chocar con las condiciones de uso de YouTube y los derechos de cada creador, así que uso personal y privado, nada de redistribuir lo descargado. Y ojo con la imagen Docker de terceros: constrúyela desde el repositorio si el servidor importa.

## Encaje

Encaja muy bien con una casa con NAS y servidor propio: suscripciones de formación y divulgación en orden cronológico, sin algoritmo, vídeos descargados que la IA local puede resumir y transcribir con Ollama, y material docente de primera sobre atención, algoritmos de recomendación y soberanía digital para el comercio de proximidad. Para alumnado, como ejemplo de servicio autoalojado sencillo de auditar: una dependencia, JSON en disco y código que se lee entero.
