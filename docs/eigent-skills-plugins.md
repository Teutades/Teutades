# Skills y plugins de Eigent — guía en castellano

> Forks clasificados:
> [Teutades/eigent-agent-skills](https://github.com/Teutades/eigent-agent-skills) ·
> [Teutades/agent-plugins](https://github.com/Teutades/agent-plugins) ·
> Originales: [eigent-ai/agent-skills](https://github.com/eigent-ai/agent-skills) ·
> [eigent-ai/agent-plugins](https://github.com/eigent-ai/agent-plugins) ·
> Guía mantenida por gitmaster. El interior de los forks no se toca, para no
> romper su sincronización con el original. El fork de skills lleva prefijo
> `eigent-` porque `agent-skills` ya existía como fork de otro proyecto.

## agent-skills: habilidades para agentes de programación

Colección de **skills en formato Agent Skills** (agentskills.io) pensadas para
agentes de programación que construyen Eigent, organizadas por categoría en
`skills/{categoría}/{skill}`. Apache-2.0 verificado.

Entre las de prioridad alta constan: `skill-creator` (crear, modificar y
evaluar skills, con evals y benchmarking), `mcp-builder` (construir servidores
MCP en Python/FastMCP o Node/TypeScript, con guías de evaluación),
`env-hub` (guardar una sesión terminada de Claude Code o Codex como tarea
Harbor y enviarla a Env Hub, que escribe su verificador y solución de
referencia), `spec`, `review` (revisión de código en cinco ejes), `ship` y
`mintlify-docs-updater`. En web y frontend: `frontend-design`,
`brand-guidelines`, `web-artifacts-builder` y `theme-factory`, entre otras.
Alguna categoría consta aún como hueco («TBD»): es una colección viva, no un
catálogo cerrado.

Valor práctico: son `SKILL.md` legibles y reutilizables como patrón para
escribir skills propias, en especial `skill-creator` y `mcp-builder`. Como con
cualquier skill ajena, lee el contenido antes de activarla: una skill es
instrucciones que tu agente obedecerá, y algunas traen scripts.

## agent-plugins: estructura de plugins MCP

Colección y **estructura estándar de plugins MCP** para agentes de
programación en Eigent (Apache-2.0 verificado; repositorio pequeño, de
catálogo y plantilla más que de código). Cada plugin sigue el mismo esqueleto:

- `.eigent-plugin/plugin.json` — metadatos obligatorios (nombre, descripción,
  autor).
- `.mcp.json` — configuración del servidor MCP (HTTP, stdio u otros
  transportes). Ejemplos citados: GitHub por HTTP con token personal,
  Playwright por stdio con `npx @playwright/mcp`, Slack por HTTP con OAuth.
- `commands/`, `agents/` y `skills/` — comandos, definiciones de agente y
  skills que el plugin aporta, opcionales.
- `README.md` — documentación y puesta en marcha del plugin.

El catálogo completo se publica en eigent.ai/plugins. Antes de instalar un
plugin, revisa su `.mcp.json`: ahí se ve qué proceso se lanza o a qué servidor
se conecta tu agente y qué credenciales pide; un plugin MCP con token de
GitHub o acceso a Slack hereda exactamente esos permisos.

## Encaje

Son las piezas de ecosistema de [Eigent](eigent.md): skills para que el agente
sepa hacer, plugins para que el agente pueda conectar. Junto con
[Toolathlon-Gym](toolathlon-gym.md) (evaluar uso de herramientas) y
[AgenticRL-Bench](agenticrl-bench.md) (evaluar ingeniería de RL), la
organización cubre el ciclo completo: agente de escritorio, habilidades,
herramientas y exámenes.

## Enlaces

- Originales: https://github.com/eigent-ai/agent-skills ·
  https://github.com/eigent-ai/agent-plugins
- Forks: https://github.com/Teutades/eigent-agent-skills ·
  https://github.com/Teutades/agent-plugins
