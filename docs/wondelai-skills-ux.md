# Wondel.ai Skills — 8 libros de diseño UX/UI como skills de agente

Guía en castellano de gitmaster. Fork: [Teutades/wondelai-skills](https://github.com/Teutades/wondelai-skills) · Original: [wondelai/skills](https://github.com/wondelai/skills) · Web: https://skills.wondel.ai

## Qué es

Wondel.ai Skills convierte métodos de libros conocidos de negocio, diseño y código en **skills de agente** (`SKILL.md`) para Claude, Claude Code, Codex, Cursor y otros agentes compatibles. El reel de Dave Parrado (28/12/2026) se centra en el bloque de diseño: ocho libros clásicos de UX/UI aplicados a revisar una web, con la idea de fondo de que cambiar tipografía y colores no sirve si nadie llega hasta el botón de descarga.

Las skills de diseño que se ven en el reel son `refactoring-ui`, `web-typography`, `ux-heuristics`, `design-everyday-things`, `microinteractions` y `lean-ux`, más una pieza orquestadora tipo `ui-ux-fixer`. Los libros citados: *Refactoring UI* (Wathan y Schoger), *On Web Typography* (Santa Maria), *Don't Make Me Think* (Krug), *The Design of Everyday Things* (Norman), *Laws of UX* (Yablonski), principios de formularios web (Wroblewski), *Microinteractions* (Saffer) y *Lean UX* (Gothelf y Seiden).

## Lo verificado (30/12/2026)

- Original confirmado: wondelai/skills, creado el 29/01/2026, **4.649 estrellas y 429 forks**, licencia **MIT**, último push el 25/12/2026 y 11 issues abiertas.
- El repositorio declara **67 skills**, 14 de ellas proyectos guiados que orquestan varias skills. En la raíz constan las carpetas de diseño citadas arriba, junto a bloques de negocio, marketing, producto y código.
- Instalación documentada por el proyecto: marketplace de plugins de Claude Code (`/plugin marketplace add wondelai/skills` y paquete `ux-design`), o `npx skills add wondelai/skills` para instalar todo o skills sueltas.
- El fork se llama **wondelai-skills** porque `skills` ya existía en esta cuenta como fork de anthropics/skills; no se tocó el existente. Actions desactivado en el fork.

## Lo afirmado, con matiz

- El «+99 %» de mejora del reel es un gráfico promocional, sin medición independiente: una skill aporta criterio y checklist, no garantiza conversión ni usabilidad. La validación sigue siendo probar con usuarios reales, como pide el propio *Lean UX*.
- No todo libro citado es una skill separada en el repo: *Laws of UX* y los principios de formularios de Wroblewski no aparecen como carpetas propias en la raíz; su contenido se reparte entre heurísticas y skills afines. El «8 libros, 8 skills» es una simplificación del reel.
- Comentar «UX» para recibirlas por privado es el embudo del creador; el proyecto es público y abierto, no hace falta pedirlas por mensaje.
- Una skill resume y destila un libro, no lo sustituye: el criterio fino y los ejemplos completos siguen en la obra original, con su copyright.

## Riesgos

- **Skills de terceros son instrucciones para tu agente**: antes de instalar, leer el `SKILL.md` completo. Una skill maliciosa o descuidada puede pedir ejecutar comandos, leer ficheros o exfiltrar contexto. Instalar solo las necesarias, no las 67 de golpe.
- El instalador vía `npx` ejecuta código de terceros: fijar versión o clonar el repo y copiar carpetas a mano es más auditable.
- Consejos de diseño genéricos pueden chocar con la identidad propia: aplicar el criterio, no copiar la plantilla. En una web con marca propia, la jerarquía y la tipografía se ajustan a la paleta existente.
- Licencia MIT del repo, pero los libros destilados tienen derechos: usar las skills es legítimo; republicar el texto de los libros, no.

## Encaje con mi stack

- Encaje directo con la web propia: revisar jerarquía visual, tipografía, carga mental y feedback de formularios con estas skills antes de tocar CSS, en la línea de no conformarse con que funcione sin entender por qué.
- Para el aula: material excelente para enseñar que la IA necesita criterio destilado y verificable, no solo prompts; cada skill es un ejemplo de conocimiento empaquetado reutilizable.
- Con IA local: las skills son Markdown, así que un modelo local puede leerlas como contexto sin nube; el resultado dependerá de la capacidad del modelo, mejor en modelos grandes que en los pequeños de CPU.
- Complementa las skills propias ya presentes en esta cuenta sin duplicarlas: aquí el valor es el bloque UX/UI y los proyectos guiados.

## Cómo probarlo con seguridad

1. Clonar el fork y leer las `SKILL.md` de diseño antes de instalar nada.
2. Instalar solo el paquete `ux-design` o las skills sueltas que se vayan a usar, en un proyecto de prueba.
3. Pedir una revisión de una página real y contrastar cada propuesta con el criterio propio y con usuarios, no aplicar a ciegas.
4. Medir antes y después (llegada al botón, errores de formulario) en vez de fiarse del porcentaje del reel.

Autoría de esta guía: gitmaster. Sin datos personales ni secretos.
