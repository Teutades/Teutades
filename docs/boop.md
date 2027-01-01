# Boop: bandeja de notificaciones autoalojada para desarrolladores

Guía en castellano a partir de un reel de AI Agent News del 17/10/2026, de la serie «Open Source Projects You Should Know». Autoría de la guía: gitmaster.

## Qué muestra el reel

El reel presenta Boop como un servidor Go de código abierto, autoalojado, con SQLite, interfaz web integrada e integración con una app de iOS: algo ocurre en una de tus aplicaciones y Boop te avisa en el teléfono, sin servicio alojado de terceros de por medio.

## Lo verificado

- El proyecto original es [chrisgreg/boop](https://github.com/chrisgreg/boop), creado el 28/8/2026, con licencia **MIT**, escrito en Go y con 1.317 estrellas y 92 forks al verificarlo el 1/1/2027.
- La última versión es la **v1.3.0**, del 30/8/2026, y ese es también el último push del repositorio: el proyecto nació y llegó a la 1.3.0 en dos días y desde entonces no consta actividad nueva. Es un proyecto muy joven y hoy dormido; trátalo como tal.
- Arquitectura mínima de verdad: **un binario Go, un fichero SQLite y un contenedor Docker**. Sin relé alojado, sin sistema de cuentas y sin telemetría, según el proyecto.
- Tus aplicaciones envían eventos con `POST /api/v1/events` y una clave de API por proyecto. El servidor redacta claves sensibles conocidas, guarda el evento en SQLite y empuja la notificación directamente a **APNs**, el servicio push de Apple, con tu propia clave `.p8`. El push solo lleva título, cuerpo e identificador; la app de iOS descarga el detalle completo de tu servidor con su credencial de dispositivo.
- La interfaz web va integrada en el binario (Svelte) y gestiona proyectos y dispositivos, con emparejamiento del teléfono por código QR de un solo uso.
- Funciones que el reel no cuenta: niveles de evento (`info`, `success`, `warning`, `error`, `critical`), hasta tres botones de acción con URL en la notificación, agrupación por huella (`fingerprint`) para ver «×47» en vez de 47 filas, reglas de silencio para guardar sin empujar, retención configurable (90 días por defecto) y copia del evento en Markdown lista para pegar a un agente.
- Integraciones: clientes para Elixir, Node.js y Laravel en repositorios aparte, `curl` como cliente de primera clase y compatibilidad con el protocolo de ingesta de **Sentry**: cualquier SDK de servidor de Sentry puede reportar a Boop cambiando el DSN. Además expone un endpoint **MCP de solo lectura** para que un agente consulte qué errores hubo anoche, sin LLM dentro de Boop.

```text
Tus apps / scripts / n8n ──POST evento + clave──▶ Boop (Go + SQLite)
                                                       │ push directo
                                                       ▼
                                              APNs (Apple) ──▶ iPhone
                                                       ▲
                              detalle completo ────────┘ (la app lo pide a tu servidor)
```

## Instalación

Con Docker, la vía recomendada:

```bash
git clone https://github.com/chrisgreg/boop && cd boop
cp .env.example .env          # opcional: BOOP_BASE_URL y valores APNS_*
mkdir -p data && chown 1000:1000 data   # solo Linux; el contenedor corre como uid 1000
docker compose up -d --build
```

La primera visita a `http://localhost:8080` abre un asistente: comprobación del servidor, APNs, emparejamiento, primer proyecto y notificación de prueba. Sin credenciales APNs los eventos se guardan y se ven en la web, pero no hay push.

Sin Docker, cada release trae binarios estáticos para Linux, macOS y Windows (amd64 y arm64) con la web integrada:

```bash
BOOP_DATABASE_PATH=./boop.db ./boop     # escucha en :8080
```

Enviar un evento es un `curl`:

```bash
curl https://boop.example.com/api/v1/events \
  -H "Authorization: Bearer $BOOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Copia completada", "level": "success"}'
```

## El peaje de Apple, que el reel no cuenta

- **Solo iPhone, y con iOS 26.** No hay cliente Android ni Web Push hoy; es la petición abierta más repetida del proyecto. Si tu teléfono es Android, Boop no te avisa de nada.
- **La app no está en la App Store:** la compilas y firmas tú con Xcode en un Mac, con tu equipo de desarrollo y el mismo identificador de paquete que pongas en `APNS_BUNDLE_ID`.
- **Hace falta cuenta de Apple Developer** para crear el identificador con Push Notifications y la clave APNs `.p8`, que solo se puede descargar una vez. Es el coste y el trámite que el «autoalojado y gratis» del reel omite: el programa es MIT y gratuito, la puerta de Apple no.
- El push viaja por la infraestructura de Apple sí o sí: «sin terceros» significa sin relé del autor, no sin APNs. El título y el cuerpo pasan por Apple; el detalle completo queda en tu servidor.

## Seguridad: lo que hay que cerrar antes de exponerlo

- **Sin `BOOP_ADMIN_USER` y `BOOP_ADMIN_PASSWORD`, la administración queda abierta**: cualquiera que llegue a la web gestiona proyectos y dispositivos, y la API de lectura y el MCP también quedan abiertos si no pones token. El propio proyecto avisa de dejarlo así solo tras tu proxy, Tailscale o VPN. Si lo publicas con dominio y HTTPS, credenciales de administración y `BOOP_MCP_TOKEN` son obligatorios, no opcionales.
- Las claves de proyecto solo pueden crear eventos y las de dispositivo solo leer y gestionar su dispositivo; en la base de datos solo se guardan hashes SHA-256. Bien diseñado, pero la clave de proyecto es un secreto de escritura: en el DSN tipo Sentry va donde iría una clave pública, y aquí **no** es pública. Nunca en código de navegador ni en repositorios.
- La clave `.p8` de APNs es un secreto de servidor: móntala como secreto, cópiala aparte de la base de datos y no la metas en el `.env` que compartas.
- La redacción automática cubre claves conocidas (`password`, `token`, `api_key`, `cookie`…), pero es por nombre de clave: un secreto dentro de un texto libre o con otro nombre se guarda tal cual. No mandes datos personales ni credenciales en el cuerpo del evento.
- Copia de seguridad: el fichero SQLite con `.backup` de `sqlite3` para una copia consistente en caliente, más la `.p8` por separado. Sin copia, la bandeja entera es un solo fichero.

## Límites que el reel no cuenta

- **No detecta que tu servidor ha muerto**: si la máquina que corre Boop cae, no hay quien empuje el aviso. Para vigilar el vigilante hace falta un watchdog externo.
- Agrupar no silencia: cada ocurrencia se guarda **y se empuja**; para parar el ruido hay que crear una regla de silencio.
- Proyecto de una semana de desarrollo en agosto de 2026 y sin actividad desde entonces: sin auditoría, con la superficie de un servidor expuesto a internet y un cliente iOS que mantienes tú. Para producción crítica, primero una temporada en laboratorio.
- El cliente de escritorio nativo está solo planificado; hoy, web e iOS.

## Riesgos y licencia

Licencia MIT: usar, copiar y modificar con aviso de copyright. El riesgo no es la licencia, es la exposición: un endpoint público que acepta eventos y guarda contexto de errores es un objetivo, y su valor depende de que cierres la administración, protejas las claves y mantengas el servidor actualizado aunque el proyecto duerma.

## Encaje

La idea encaja de lleno con una arquitectura propia y auditable: n8n, Wazuh, copias de seguridad y trabajos programados mandando un evento HTTP a tu servidor en vez de depender de un servicio de notificaciones ajeno, y el MCP de solo lectura permite preguntarle a un agente qué falló anoche sin darle manos. Como material docente es excelente: un binario, un fichero, un endpoint y la lección de que «autoalojado» no elimina al tercero cuando el tercero es la puerta del teléfono.

Pero hoy, para un teléfono Android, no sirve: sin cliente Android ni Web Push, la pieza que falta es justo la que avisa. Queda como referencia de diseño y candidato si el proyecto despierta y añade Android; mientras tanto, para avisos propios al móvil encajan mejor las alternativas autoalojadas con cliente Android, y Boop se queda en el laboratorio o para quien viva en iPhone.
