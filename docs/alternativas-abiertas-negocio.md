# Nueve alternativas de código abierto para tu negocio

> Guía en castellano de gitmaster. Reel de Creando Imperios con IA (26/11/2026): nueve aplicaciones de pago con alternativa abierta en GitHub. Verificado el 01/01/2027 contra cada repositorio original.

## La idea, y su matiz principal

El reel acierta en lo esencial y también dice la parte incómoda: código abierto significa que puedes ver y modificar el programa, no que el coste sea cero. Instalar en tu servidor, respaldar, actualizar y pagar los datos o la generación que consumas queda de tu lado. Su consejo práctico es bueno: exporta tus datos y prueba una semana en paralelo antes de mover al equipo.

## Las nueve, verificadas

| En vez de | Alternativa abierta | Original | Licencia | Estrellas* | El coste que queda |
|:--|:--|:--|:--|--:|:--|
| Higgsfield (imagen y vídeo IA) | Open Generative AI | [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) | MIT | 40.972 | La generación en la nube va por Muapi.ai con tu clave y pago por uso; local solo en escritorio y con límites de hardware |
| ElevenLabs (clonar voces) | VoiceStudio | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | AGPL-3.0 | 138.851 | Local de verdad, pero la licencia de la app no cubre los pesos: el modelo por defecto es no comercial |
| Semrush (SEO) | OpenSEO | [every-app/open-seo](https://github.com/every-app/open-seo) | MIT | 31.864 | Los datos SEO se pagan por consulta a DataForSEO con tu clave; sin clave no hay datos |
| Notion (notas y documentos) | AppFlowy | [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | AGPL-3.0 | 81.138 | Autoalojar la sincronización en equipo o usar su nube; la IA integrada puede ir a proveedor externo |
| Wispr Flow (dictado) | OpenWhispr | [OpenWhispr/openwhispr](https://github.com/OpenWhispr/openwhispr) | MIT | 14.515 | Dictado local gratis y sin cuenta; su nube es de pago y los modelos locales piden equipo decente |
| Asana (proyectos) | OpenProject | [opf/openproject](https://github.com/opf/openproject) | GPL-3.0 | 18.691 | Servidor propio con mantenimiento, o su nube de pago; algunas funciones son de la edición comercial |
| Calendly (citas) | Cal.diy | [calcom/cal.diy](https://github.com/calcom/cal.diy) | MIT | 51.198 | Solo autoalojado, sin versión gestionada, y el propio proyecto lo recomienda para uso personal no productivo |
| Intercom (atención al cliente) | Chatwoot | [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) | MIT, salvo `enterprise/` | 42.159 | Servidor, correo saliente y canales bien configurados; lo de `enterprise/` tiene licencia propia |
| Loom (grabar pantalla) | Cap | [CapSoftware/Cap](https://github.com/CapSoftware/Cap) | AGPL-3.0, crates de cámara MIT | 27.377 | Almacenamiento de vídeos y ancho de banda si compartes enlaces; su nube es de pago |

\* Estrellas al verificarlo el 01/01/2027. Todos los originales estaban activos en la última semana de 2026.

## Lo que el reel no cuenta

- **«Gratis» se divide en tres:** programa gratis con datos de pago (OpenSEO), programa gratis con generación de pago (Open Generative AI) y programa gratis que te alojas tú (OpenProject, Cal.diy, Chatwoot). Solo VoiceStudio y OpenWhispr en modo local son coste cero de verdad, y a cambio consumen tu CPU.
- **Cal.diy no es Cal.com.** En abril de 2026 Cal.com cerró su producto comercial y el repositorio público pasó a ser Cal.diy, edición comunitaria MIT sin equipos, organizaciones ni SSO. Sirve para enlaces de reserva personales; para producción con clientes, el propio README avisa de que es bajo tu riesgo.
- **Licencias con letra pequeña:** Chatwoot es MIT excepto su carpeta `enterprise/`; Cap es AGPL-3.0 excepto sus crates de cámara, MIT; VoiceStudio es AGPL-3.0 pero los pesos del modelo por defecto son no comerciales. Antes de vender un servicio encima, lee la licencia exacta de la parte que uses.
- **Datos personales:** Chatwoot guarda conversaciones de clientes, Cal.diy reservas con nombres y correos y OpenProject datos de equipo. Autoalojar traslada a ti la copia de seguridad, las actualizaciones de seguridad y el cumplimiento RGPD/LOPDGDD.
- **Migración:** exporta antes de cancelar la suscripción y comprueba que el formato de salida entra en la alternativa. Una semana en paralelo, como dice el reel, es la prueba que separa el ahorro real del titular.

## Estado en esta cuenta

- Ya existían clasificados en castellano: [VoiceStudio](https://github.com/Teutades/VoiceStudio) y [AppFlowy](https://github.com/Teutades/AppFlowy).
- **Forks pendientes:** Open-Generative-AI, open-seo, openwhispr, openproject, cal.diy, chatwoot y Cap. El 01/01/2027 GitHub aplicó su límite secundario de creación («submitted too quickly») en el primer intento y se paró en seco, sin reintentar. Entran en la siguiente tanda lenta, clasificados en castellano con Actions apagado. Esta guía se publica antes que los forks y lo dice, para no dar por hecho lo que aún no existe.

## Encaje con un stack propio

Para comercio de proximidad y pyme, el orden sensato de prueba es: OpenWhispr y VoiceStudio en local (sin servidor), AppFlowy para notas del equipo, Chatwoot y Cal.diy en tu servidor si ya lo mantienes, y OpenSEO solo si el SEO paga su consumo de datos. OpenProject encaja donde Asana o Jira pesan demasiado, y Cap sustituye a Loom para tutoriales internos si el almacenamiento es tuyo. La regla del reel, bien aplicada: antes de renovar una suscripción, busca su versión abierta y calcula el coste total, no solo la licencia.
