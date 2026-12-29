# Blood Browser — navegador headless sin Chromium para scraping y agentes IA

Guía de gitmaster, 29/12/2026. Origen: reel de Facebook de 100xEngineers (28/12/2026).

- Fork: https://github.com/Teutades/blood-browser
- Original: https://github.com/context-dot-dev/blood-browser
- Web del proyecto: https://bloodbrowser.context.dev

## Qué es

Blood Browser es un navegador headless escrito desde cero en el lenguaje Blood por Context.dev, pensado para scraping y automatización. No lleva Chromium dentro: HTML, CSS, layout, texto, pintura y JavaScript son motor propio. Entrega HTML tras ejecutar el JavaScript de la página, Markdown, texto, enlaces, tablas, capturas, PDF o JSON con la forma que se pida. Habla CDP y WebDriver, así que conserva scripts de Playwright, Puppeteer y Selenium, e incluye servidor MCP para agentes como Claude Code, Codex o Cursor.

## Verificado frente a lo afirmado en el reel

- **Estrellas**: el reel dice «más de 3.000»; comprobado el 29/12/2026 el original marca 4.881 estrellas y 364 forks. Creado el 25/12/2026: tiene cuatro días.
- **933 páginas en menos de 4 segundos con 29 MB frente a Chrome con más de 14 segundos y 1 GB**: es el benchmark del propio proyecto contra chrome-headless-shell 151, con scripts públicos. El propio README admite que la ventaja es mayor en páginas ligeras, que en sitios pesados se estrecha y que Chrome gana en algunos casos. No es un benchmark independiente.
- **26 MB en un fichero y gratuito**: confirmado en el README; licencia MIT.
- **Sin código con Claude Code**: confirmado que hay plugin y servidor MCP integrados.
- **Límites que el reel sí avisa**: los sitios pesados tardan más y los que bloquean bots lo bloquean también; el proyecto se identifica y no se oculta.

## Instalación

Con Node, sin instalar nada:

```bash
npx -y @context-dot-dev/blood-browser html example.com
```

Docker:

```bash
docker run --rm ghcr.io/context-dot-dev/blood-browser html example.com
```

Linux x64 con AVX2 o Arm64 con Armv8.2, glibc 2.28 o superior; macOS Apple silicon; Windows x64 con AVX2. Raspberry Pi 4 no está soportada por el binario publicado. Revisar siempre el instalador antes de ejecutarlo; nada de `curl | sh` a ciegas en producción.

## Riesgos y límites

- **Sin auditoría de seguridad**: el propio proyecto lo dice. Su criptografía y TLS no están auditados. No abrir páginas no confiables en una máquina con secretos, sesiones o acceso al NAS.
- **Proyecto de cuatro días** con 436 issues abiertas el 29/12/2026: la API y el comportamiento cambiarán rápido, y el renderizado aún difiere de Chrome en layout y detalle en muchas páginas.
- Sin audio ni vídeo. Aplicaciones web muy pesadas pueden ir lentas.
- Scraping responsable: respetar términos de cada sitio, robots y límites de ritmo; que una herramienta lo permita no lo hace autorizado.

## Encaje con el stack de Sistemas127

Encaja como pieza de laboratorio para la IA local: un navegador ligero con MCP para que el modelo lea páginas y devuelva Markdown limpio sin cargar Chromium en la VM, y para automatizaciones de n8n que necesiten JavaScript. La VM web tiene AVX2, así que el binario Linux x64 debería funcionar. Condiciones: contenedor aislado sin secretos ni NAS, solo lectura de páginas públicas con orden expresa, como el resto de herramientas de la IA local, y primero prueba en laboratorio comparando contra Chromium en las páginas reales de trabajo antes de sustituir nada.

## Licencia

MIT. Fuentes y ficheros de terceros conservan sus propios términos.
