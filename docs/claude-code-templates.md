# AI Templates: componentes para Claude Code

Guía en castellano de **claude-code-templates** (AI Templates), el catálogo que
muestra el reel de Daniel Ávila (@danielsan_avila): una página llena de
componentes de Claude Code —skills, subagentes, comandos, hooks y servidores
MCP— listos para instalar, creada por él.

- Web del catálogo: https://www.aitmpl.com
- Repositorio original: https://github.com/davila7/claude-code-templates
- Fork en esta cuenta: https://github.com/Teutades/claude-code-templates
- Licencia: MIT. Verificado en GitHub el 25/12/2026: unas 35.000 estrellas.

El reel anuncia más de 1,8 millones de descargas y cientos de miles de
instalaciones por npm; son cifras del propio proyecto, no verificadas por
terceros.

## Qué es

Claude Code se configura con piezas pequeñas: archivos de skills, subagentes,
comandos slash, hooks, servidores MCP y ajustes. Este proyecto reúne esas
piezas en un registro abierto con una CLI que las instala en tu proyecto y
fusiona la configuración existente en vez de sobrescribirla.

Tipos de componentes del catálogo:

- **Skills:** capacidades reutilizables (procesar PDF, revisar código…).
- **Agents:** subagentes especializados (frontend, seguridad…).
- **Commands:** comandos slash propios (generar tests, desplegar…).
- **MCPs:** integraciones con servicios externos (GitHub, PostgreSQL, Stripe…).
- **Settings y Hooks:** ajustes y disparadores automáticos (validar commits,
  pedir confirmación antes de escribir…).
- **Mods, Loops, Templates y Plugins:** cambios de interfaz o comportamiento,
  flujos autónomos y configuraciones completas de proyecto.

## Cómo se usa

Requisitos: Claude Code instalado y una terminal con Node.js (se ejecuta con
`npx`, sin instalación global).

```bash
# Catálogo interactivo
npx claude-code-templates@latest

# Un componente suelto (ejemplo: skill de diseño de interfaces)
npx claude-code-templates@latest --skill creative-design/frontend-design

# Un conjunto: agente + comando + MCP en un solo comando
npx claude-code-templates@latest \
  --agent development-team/frontend-developer \
  --command testing/generate-tests \
  --mcp integration/github-integration
```

Cada ficha de aitmpl.com muestra su comando exacto de instalación y la
documentación del componente antes de instalarlo. También permite armar
colecciones propias («My Components») por proyecto.

## Seguridad: leer antes de instalar

Un componente no es texto inocente: un hook ejecuta comandos, un MCP conecta
servicios con tus credenciales y un setting cambia permisos. Reglas de la casa:

1. Lee el componente entero antes de instalarlo, sobre todo hooks y MCP.
2. Empieza en un proyecto de laboratorio, no en producción.
3. Revisa qué permisos pide y qué credenciales toca; principio de mínimo
   privilegio, como con cualquier agente.
4. Desconfía de componentes recién subidos sin revisión ni descargas.

## Encaje en el laboratorio y el aula

- **Laboratorio:** banco de skills y subagentes para comparar con los propios
  (OpenCode, agentes locales) y para montar prácticas de agentes con permisos
  acotados.
- **Aula:** ejemplo real de ecosistema de agentes: qué es una skill, un
  subagente, un hook y un MCP, instalando y desinstalando en una VM.
- **IA local:** las ideas de catálogo y colecciones se pueden replicar en
  local para el stack SuiteCRM + n8n + Ollama sin depender de la nube.

## Rehacer la idea en casa

La arquitectura es sencilla de replicar a pequeña escala: una carpeta de
componentes versionada en Git (cada uno con su `SKILL.md` o configuración),
un índice JSON con metadatos y una CLI que copia cada pieza a su sitio
fusionando la configuración. Eso es, en esencia, lo que hace este proyecto
a gran escala con revisión comunitaria por pull requests.
