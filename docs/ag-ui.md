# AG-UI: el protocolo que conecta tu agente con tu interfaz

> Guía en castellano de gitmaster. Proyecto original: [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui). Fork clasificado pendiente: GitHub aplicó su límite secundario de creación al intentarlo el 01/01/2027; se creará en la siguiente tanda lenta.

## Qué es

AG-UI (Agent-User Interaction Protocol) es un protocolo abierto y basado en eventos que estandariza cómo un agente de IA, corra donde corra, se comunica con la aplicación que ve la persona: web, móvil, terminal o Slack. En vez de cablear a mano cada pareja agente-interfaz, el agente emite un flujo bidireccional de eventos tipados —texto en streaming, llamadas a herramientas, parches de estado compartido, razonamiento, actividad de subagentes y fin de ejecución— y cualquier cliente compatible los renderiza.

```text
persona ──► tu app (web/móvil/terminal)
              │  RunAgentInput: mensajes, herramientas
              │  del frontend, estado, contexto
              ▼
          agente (LangGraph, CrewAI, propio…)
              │  flujo de eventos tipados:
              │  texto · herramientas · estado
              │  aprobación humana · fin
              ▼
          tu app lo pinta en tiempo real
```

No es un formato para describir interfaces: eso es A2UI o MCP Apps. AG-UI es la tubería en tiempo de ejecución que transporta esos contenidos y todo lo demás entre agente y aplicación. En el mapa de protocolos abiertos queda así: **MCP** da herramientas y contexto al agente, **A2A** deja que los agentes hablen entre sí y **AG-UI** lleva el agente hasta la persona.

## Lo que afirma el reel frente a lo verificado

El reel (AI Agent News, 28/11/2026) dice que AG-UI es un protocolo abierto de interacción agente-usuario que estandariza cómo los backends de IA transmiten eventos a las aplicaciones frontend, conectando LangGraph, CrewAI o agentes propios directamente con componentes interactivos, con sincronización de estado en tiempo real y aprobaciones con humano en el bucle.

Verificado el 01/01/2027 en el repositorio original:

- Original [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui), creado el 07/05/2025, licencia **MIT**, **24.149 estrellas y 2.054 forks** al comprobarlo, con actividad el 31/12/2026 y release fechada el 30/12/2026.
- La especificación **1.0** está congelada y respaldada por un JSON Schema; los SDK de TypeScript, Python y .NET se generan desde ella, y hay SDK comunitarios para más lenguajes. La 1.0 es compatible en ambos sentidos con agentes y clientes 0.x.
- Un agente AG-UI es cualquier endpoint HTTP que acepta un `RunAgentInput` y devuelve eventos en streaming; el arranque rápido del propio proyecto es un servidor Python de unas 30 líneas (Python 3.9+, `pip install ag-ui-protocol fastapi uvicorn`) y un cliente TypeScript (Node.js 20+, `npm install @ag-ui/client`), sin claves de API para la demo.
- Hay integraciones con los principales frameworks de agentes (LangGraph, CrewAI, Google ADK, Mastra, entre otros) y un CLI `npx create-ag-ui-app` que genera un frontend conectado al framework elegido.

Matices que el reel no cuenta:

- **Es un protocolo, no un producto.** No te da el agente, ni el modelo, ni la interfaz: te da el idioma común entre ambos. El trabajo de construir agente y pantalla sigue siendo tuyo.
- **Nació en CopilotKit.** Es abierto y MIT, pero su impulsor vende el frontend; conviene usar el protocolo sin atarse a un único cliente, que para eso está el estándar.
- **Proyecto joven y muy activo**, con cientos de issues abiertos: la especificación 1.0 está congelada, pero el ecosistema de integraciones se mueve rápido y alguna puede ir por detrás.
- **El estado compartido y las herramientas del frontend son superficie de ataque**: lo que la interfaz ofrece al agente y lo que el agente devuelve para pintar hay que validarlo en ambos lados, igual que cualquier API.

## Instalación y uso

La vía corta para probarlo sin claves es el arranque rápido oficial: servidor Python mínimo que emite eventos y cliente TypeScript que los consume. Para una aplicación real, el CLI genera el esqueleto:

```bash
npx create-ag-ui-app@latest   # frontend + framework de agente a elegir
# o a mano:
pip install ag-ui-protocol fastapi uvicorn   # lado agente, Python 3.9+
npm install @ag-ui/client                    # lado cliente, Node.js 20+
```

El agente expone un endpoint HTTP; el cliente le envía mensajes, herramientas del frontend, estado y contexto, y recibe el flujo de eventos para renderizar texto, llamadas a herramientas, cambios de estado y peticiones de aprobación humana sin mantener conexiones improvisadas.

## Riesgos

- **Aprobación humana de verdad o de mentira.** El protocolo transporta la petición de aprobación, pero quién puede aprobar, con qué identidad y qué queda registrado lo decides tú en tu aplicación. Una tarjeta de «permitir» sin autenticación ni auditoría es teatro.
- **Herramientas del frontend = manos en el navegador.** Si ofreces al agente acciones en la interfaz, un agente engañado por una inyección en un documento o una web puede invocarlas. Lista blanca de herramientas, argumentos validados y confirmación para lo irreversible.
- **Estado y contexto viajan.** Mensajes, estado compartido y contexto salen hacia donde corra el agente; con un modelo en la nube dejan de ser locales. Con agente y modelo locales, el flujo queda en casa.
- **Licencia MIT:** uso comercial permitido con aviso de licencia y sin garantía. Los frameworks y modelos conectados conservan sus licencias y condiciones.

## Encaje

Encaja con una arquitectura de agentes propios: si el asistente local o el de SuiteCRM y n8n necesita una cara —panel web con streaming, estado en vivo y aprobaciones—, AG-UI es el idioma estándar para esa última milla en vez de inventar un WebSocket propio por aplicación. Junto a MCP (herramientas) y A2A (agentes entre sí) forma el trío de protocolos abiertos que conviene enseñar: cada uno resuelve una frontera distinta. Para alumnado es buen material de arquitectura: separar agente, protocolo e interfaz, y ver que la aprobación humana es un evento del protocolo, no un parche. No sustituye al motor determinista ni a la auditoría: transporta eventos, no decide qué puede hacer el agente.
