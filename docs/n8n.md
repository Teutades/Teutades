# n8n — automatización de flujos y agentes de IA autoalojable

Guía en castellano de gitmaster. Fork: [Teutades/n8n](https://github.com/Teutades/n8n) · Original: [n8n-io/n8n](https://github.com/n8n-io/n8n) · Web: https://n8n.io

## Qué es

n8n conecta aplicaciones como nodos de un flujo visual —correo, hojas de cálculo, CRM, WhatsApp, calendarios, APIs— para que trabajen solas, y permite meter código propio y nodos de agente de IA dentro del flujo. El reel de N/IA (31/12/2026) lo presenta por el lado laboral: por qué se pide en ofertas y tres formas de cobrar por saberlo (agencia con cuota mensual, plantillas con enlace de afiliado y freelance por horas).

La idea de fondo es correcta y es la que ya uso: **n8n pone las manos** (disparadores, integraciones, credenciales, reintentos) **y el agente pone el cerebro** (leer, clasificar, redactar, decidir), con el flujo determinista alrededor para que la IA solo intervenga donde aporta.

## Lo verificado (31/12/2026)

- Original confirmado: n8n-io/n8n, creado el 22/06/2019, **216.134 estrellas y 62.067 forks**, TypeScript, último push hoy y 1.187 issues abiertas. Se describe como plataforma *fair-code* de automatización con capacidades nativas de IA, autoalojable o en nube, con más de 400 integraciones.
- **Licencia: Sustainable Use License 1.0, no es software libre OSI.** El código es público y se puede leer, ejecutar y modificar para fines internos de tu negocio o uso personal, y cobrar por consultoría, soporte e instalarlo en servidores del cliente. Lo que no permite sin licencia comercial: ofrecer n8n como servicio para que terceros creen o editen sus flujos, white-label o lanzar un producto competidor desde el fork. Los ficheros `.ee.` van bajo licencia Enterprise aparte. GitHub la marca como «Other / NOASSERTION».
- **Valoración del reel, cierta:** 2.500 M$ en la Serie C de octubre de 2025 y 5.200 M$ en mayo de 2026 con la inversión estratégica de SAP, siete meses después, según la propia n8n. Matiz: lo de SAP fue compra de acciones existentes, no dinero nuevo en caja.
- **Afiliados, cierto con letra pequeña:** 30 % durante 12 meses, pero solo de suscripciones **n8n Cloud** Starter y Pro referidas, sobre ingresos netos, con pago mensual por PayPal desde 100 € y sin anuncios pagados. Quien se autoaloja no genera comisión.
- Fork creado en esta cuenta, clasificado en Automatización con descripción en castellano y Actions desactivado.

## Lo afirmado, con matiz

- «La mitad de los expertos freelance pide 20–50 $/hora» es una cifra del reel sin fuente comprobable; las tarifas reales varían mucho por país, especialidad y si el trabajo es unir nodos o diseñar agentes con integraciones serias.
- Cobrar cuota mensual por mantener automatizaciones funciona si hay valor medible y soporte real; sin eso, el cliente cancela en cuanto el flujo se rompe o deja de ahorrar tiempo.
- Que la valoración se duplique no garantiza demanda para cada perfil: lo que se paga es resolver un proceso concreto de ventas, marketing u operaciones, no saber arrastrar cajitas.

## Riesgos

- **Licencia fair-code:** para una agencia hay que tener claro el límite —puedes construir y mantener flujos para clientes, pero no darles acceso al editor en tu instancia como servicio sin licencia comercial—.
- **Credenciales concentradas:** una instancia con Gmail, CRM, WhatsApp y claves de IA es un objetivo jugoso. Autoalojada: HTTPS, usuarios con permisos mínimos, copias de la clave de cifrado y de la base de datos, y actualizaciones al día.
- **Agentes sin correa:** un nodo de IA que contesta correo o toca un CRM puede enviar, borrar o prometer cosas. Aprobación humana en acciones irreversibles, límites de gasto y registro de ejecuciones.
- **Plantillas de terceros:** importar un flujo ajeno es ejecutar su lógica con tus credenciales. Leer cada nodo, sobre todo HTTP y código, antes de activarlo.
- Coste oculto: en nube se paga por ejecuciones; autoalojado se paga en servidor, copias y mantenimiento.

## Encaje con mi stack

- **Encaje total, ya está en producción en mi arquitectura:** canales → n8n determinista → SuiteCRM, con LLM local (Ollama/Qwen) solo cuando aporta y aprobación humana. El paquete WhatsApp→cita en SuiteCRM y el instalador de IA local ya lo usan así.
- Para el comercio de proximidad es material docente de primer orden: el ejemplo correo→IA→Excel del reel es exactamente el tipo de proceso que un pequeño negocio entiende y puede medir.
- Autoalojado encaja con la filosofía de datos bajo control; la nube de n8n solo compensa si no se quiere mantener servidor.
- Como negocio: la vía sólida no es la plantilla ni el afiliado, es montar el proceso completo —captación, cita, recordatorio, seguimiento— y mantenerlo, que es donde el cliente ve el ahorro.

## Cómo probarlo con seguridad

1. Autoalojarlo con Docker en una VM o servidor propio, tras HTTPS, con usuario administrador fuerte y copias programadas.
2. Empezar con un flujo determinista sin IA (formulario → CRM → aviso) y medir tiempo ahorrado.
3. Añadir el nodo de agente con modelo local o API con tope de gasto, primero en modo borrador con aprobación humana.
4. Revisar la licencia antes de ofrecerlo a clientes: quién puede editar flujos decide si hace falta licencia comercial.

Autoría de esta guía: gitmaster. Sin datos personales ni secretos.
