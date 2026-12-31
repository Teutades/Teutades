# find-skills — la skill que encuentra las demás

Guía en castellano de **find-skills** y del CLI `npx skills` de Vercel Labs, a partir del reel de N/IA I Automatización e IA del 30/12/2026.

- Original: [vercel-labs/skills](https://github.com/vercel-labs/skills) — «The open agent skills tool - npx skills».
- Fork clasificado: [Teutades/skills-vercel](https://github.com/Teutades/skills-vercel) (el nombre `skills` ya lo ocupaba el fork de anthropics/skills).
- Directorio: [skills.sh](https://skills.sh).

## Lo que afirma el reel

- Hay una skill que busca las demás: le dices qué quieres hacer y mira instalaciones y autor entre más de 1,7 millones de skills.
- Es la skill más instalada del directorio, con casi cinco millones de instalaciones.
- Se instala con un solo comando.

## Lo verificado en el repositorio (31/12/2026)

- El proyecto es **vercel-labs/skills**, licencia **MIT**, TypeScript, 45.939 estrellas, activo (último push el 29/12/2026), versión 1.13.1 del CLI.
- El repositorio es el **CLI** `npx skills` (buscar, instalar, comprobar y actualizar skills) y trae dentro una única skill, `skills/find-skills/SKILL.md`, que enseña al agente a usar ese CLI.
- La skill manda comprobar antes de recomendar: más de 1.000 instalaciones como preferencia, desconfiar de menos de 100; autor oficial o conocido; repositorio con más de 100 estrellas; y auditorías de seguridad y código fuente en skills.sh.
- La skill prohíbe instalar o actualizar sin confirmación expresa del usuario y prohíbe pasar `-y` para saltarse las preguntas. Actualizar una skill sustituye las ediciones locales.
- Las cifras de 1,7 millones de skills y casi cinco millones de instalaciones son del reel y de skills.sh; no constan en el repositorio.

## Requisitos e instalación

- Node.js **22.20 o superior** (declarado en el `package.json` del original).
- Un agente con terminal que soporte skills: Claude Code, Codex, OpenCode, Cursor y decenas más.

```bash
npx skills add vercel-labs/skills --skill find-skills -g -a claude-code
```

Sin `-y`: que pregunte y confirmes tú el alcance. Para buscar sin instalar:

```bash
npx skills find <palabra clave>
```

## Riesgos

- Una skill son instrucciones, y a veces scripts, que el agente seguirá con tus permisos: instalar una equivale a instalar un programa. Lee su `SKILL.md` y su repositorio antes de usarla en serio.
- El directorio es abierto: cualquiera puede publicar. Instalaciones y estrellas son señales, no garantías; mira autor y auditorías en la ficha de skills.sh.
- El CLI recoge telemetría de uso; se puede desactivar con `DISABLE_TELEMETRY=1` o `DO_NOT_TRACK=1`.
- Cada skill instalada tiene su propia licencia, la de su autor: mírala antes de usarla en trabajo de empresa o con alumnado.

## Encaje

Encaja como buscador previo para OpenCode/Hermes y como ejemplo docente de cómo se descubre y se audita una skill antes de instalarla. No sustituye el criterio propio: para la IA local y el alumnado, mejor skills pocas, leídas y de autor conocido que instalar a ciegas lo más descargado.
