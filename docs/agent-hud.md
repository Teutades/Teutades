# Agent HUD: sesiones, cuotas y aprobaciones de agentes en un solo panel

Guía en castellano a partir de un reel de GitHub Projects del 27/12/2026 sobre proyectos de código abierto que conviene conocer. Autoría de la guía: gitmaster.

## Qué afirma el reel

El reel presenta Agent HUD como un HUD abierto que muestra el estado y las cuotas de todos tus agentes de código en un solo sitio, para aprobar peticiones desde cualquier lugar. Dice que cubre Claude Code, Codex y 25 agentes más en escritorio, teléfono y reloj.

## Lo verificado

- El proyecto original es [jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open), creado el 22/10/2026, con licencia **Apache-2.0**, 2.553 estrellas y 247 forks al verificarlo el 1/1/2027. Última versión al verificarlo: **v0.7.27**, del 31/12/2026, con actividad ese mismo día. Es Rust con Tauri 2 y una interfaz React.
- La matriz oficial lista 27 clientes. Solo cuatro lo hacen todo —cuota, estado en vivo, aprobaciones, preguntas, respuestas, vuelta en un clic y mensajes entre agentes—: **Claude Code, Codex, Antigravity y DeepSeek Harness**. En el resto la cobertura es parcial: por ejemplo, OpenCode y Hermes muestran tokens, sesiones y cuota, pero no aprobaciones; Cursor no permite responder desde el HUD. «25 más» no significa «25 con todo».
- El panel de escritorio vive en el borde de la pantalla o en la muesca del MacBook: color por agente según su cuota más usada, amarillo desde el 70 % y rojo desde el 90 %, con cuotas, reinicios, saldos y tokens de las últimas 24 horas al pasar el ratón. También sirve una mesa de trabajo web desde tu propio ordenador, con sesiones por proyecto, plan, diferencias de ficheros y línea de tiempo.
- Plataformas: macOS 14 o posterior, Windows 10/11 x64 y Linux x86_64 en vista previa (`.deb` o AppImage). En móvil, iPhone y Apple Watch desde la App Store y Android 8.0 o posterior como APK beta firmado con actualizaciones manuales.
- En la misma red local o por Tailscale, ver sesiones y uso, leer conversaciones, aprobar y enviar mensajes es gratuito. Para llegar desde internet hace falta **Agent HUD Remote**, un asiento de pago por ordenador, con relé del autor o iCloud. La licencia Apache-2.0 cubre el motor local, el HUD de escritorio, el servidor MCP y el protocolo de red local; la mesa web, el emparejamiento y Remote vienen en la versión de escritorio distribuida.
- Trae servidor MCP propio: un agente puede delegar una tarea en una sesión existente o abrir una nueva en una carpeta permitida, y el destinatario trabaja con sus propios permisos. También hay extensiones de Chrome para ChatGPT, Gemini y Meta Muse, plugins locales y suscripciones de eventos por comando o webhook.
- Instalación: `brew install --cask jazzenchen/tap/agent-hud` en Mac con Homebrew, o `npx @agenthud/install` con Node.js 20 o posterior en Mac, Windows y Linux. Los paquetes de Windows y Linux **no están firmados**; el propio proyecto pide verificarlos contra `SHA256SUMS` de la misma release. Una sola instalación por ordenador, porque al arrancar registra *hooks* con la ruta del ejecutable en marcha.

## Instalación prudente

1. Descarga solo desde las [releases oficiales](https://github.com/jazzenchen/agent-hud-open/releases) y verifica el SHA-256 contra `SHA256SUMS` antes de ejecutar nada, sobre todo en Windows y Linux, donde el instalador no lleva firma.
2. Empieza en un equipo o cuenta de prueba, con un solo agente y un proyecto desechable. Revisa en Ajustes → Agentes qué clientes detecta y qué *hooks* propone instalar antes de aceptarlos.
3. Deja el acceso de red local apagado hasta necesitarlo. Si lo activas, que sea en red de confianza o por Tailscale, autorizando cada navegador y dispositivo por separado y comparando el código de seis dígitos.
4. Prueba el ciclo completo: que una petición de permiso aparece, que puedes denegarla, y que al cerrar Agent HUD el agente no queda bloqueado esperando.
5. No actives de entrada el emparejamiento entre ordenadores, las extensiones de Chrome ni Remote. Añade una capacidad cada vez y revisa qué lee y a dónde va.

## Riesgos y límites que el reel no cuenta

- **Es una superficie de aprobación remota.** Aprobar desde el teléfono o el reloj es cómodo y peligroso: un toque distraído autoriza comandos, ediciones o accesos reales en tu ordenador. Lee el comando y el directorio antes de permitir, igual que en el terminal.
- **Lee mucho contexto.** Sesiones, conversaciones, diferencias de ficheros, cuotas y saldos pasan por el panel y, si emparejas dispositivos, por tu red. Con Remote, parte del tráfico usa el relé del autor o iCloud: «código abierto» no significa «todo queda en casa» en ese modo. La mesa web local se sirve por HTTP, así que solo en red de confianza.
- **Integraciones con letra pequeña.** Antigravity tiene dos vías: su CLI `agy`, recomendada, y su servidor de lenguaje interno, que Google ha dicho que las aplicaciones de terceros no deberían llamar y cuyo uso puede suspender el acceso a Antigravity. Quédate con `agy`. Codex exige revisar y confiar su *hook*; DeepSeek Harness necesita el plugin de Agent HUD para aprobaciones; varias cuotas solo aparecen tras iniciar sesión en la web del proveedor dentro de la propia ventana de Agent HUD.
- **Proyecto muy joven y rápido.** Nació el 22/10/2026 y en poco más de dos meses lleva 54 versiones y más de 2.000 commits. Esa velocidad trae funciones y también cambios de comportamiento; Linux sigue en vista previa y Android en beta con APK manual.
- **Coste y dependencia.** El núcleo local es gratuito, pero Remote es suscripción por ordenador y las cuotas que muestra son de tus planes con cada proveedor: Agent HUD no regala tokens, solo los vigila. Las estimaciones de coste dependen de precios y registros disponibles; la factura manda.
- **Licencia:** Apache-2.0 para el repositorio, con su concesión de patentes. Los agentes, modelos y servicios que vigila mantienen sus propias licencias y términos; bifurcar el HUD no da derechos sobre ellos.

## Encaje

Encaja como panel de guardia para quien trabaja con varios agentes de código a la vez y pierde tiempo saltando entre terminales para ver quién espera, cuánta cuota queda y qué hay que aprobar. Frente a Coucou, que vive en la muesca y aprueba, Agent HUD añade cuotas, saldos, estadísticas de tokens y delegación entre agentes por MCP, a cambio de una superficie mayor que vigilar. Como ejemplo docente es bueno para enseñar *hooks*, aprobación humana, MCP y la diferencia entre interfaz, agente y modelo. Para un servidor Linux sin escritorio o para la IA local en CPU no aporta el motor: solo vigila y aprueba, y en Linux aún es vista previa. En alumnado, equipo controlado, proyecto desechable, sin Remote ni emparejamientos hasta entender qué recoge y qué puede autorizar un toque en el móvil.
