# PM Skills: mercado de skills de gestión de producto para agentes

Guía en castellano a partir de un reel de AI Agent News del 17/11/2026, de la serie «Open Source Projects You Should Know». Autoría de la guía: gitmaster.

## Qué muestra el reel

El reel presenta **pm-skills** como un proyecto de código abierto que deberías conocer: un mercado de skills, comandos y plugins de gestión de producto (*product management*) para asistentes de IA, del descubrimiento a la estrategia, la ejecución, el lanzamiento y el crecimiento.

## Lo verificado

- El proyecto original es [phuryn/pm-skills](https://github.com/phuryn/pm-skills), creado el 1/3/2026, con licencia **MIT** y **29.150 estrellas y 2.914 forks** al verificarlo el 1/1/2027.
- La última versión es la **v2.3.0**, del 8/11/2026, y ese es también el último push del repositorio al verificarlo.
- El propio README cifra el contenido en **72 skills de gestión de producto y 42 flujos encadenados en 9 plugins**. La descripción del repositorio habla de «100+» sumando skills, comandos y plugins: no son cien skills, es la suma de piezas.
- Está diseñado para **Claude Code y Claude Cowork**; las skills son compatibles con otros asistentes y el mismo mercado se instala de forma nativa en **Codex CLI**. Para Gemini CLI, OpenCode, Cursor y Kiro se copian las carpetas de skills y solo funcionan las skills, sin los comandos.
- Los 9 plugins: descubrimiento de producto (13 skills, 5 comandos), estrategia (12 y 5), ejecución (18 y 11: PRD, OKR, hojas de ruta, sprints, retrospectivas), investigación de mercado (8 y 3), análisis de datos (3 y 3: SQL, cohortes, tests A/B), salida al mercado (6 y 3), marketing y crecimiento (5 y 2), caja de herramientas (4 y 5: currículum, NDA, política de privacidad, corrección) y `pm-ai-shipping`, que ya se mudó a otro repositorio del autor y aquí solo deja carteles de dónde fue cada pieza.
- Cada skill codifica un marco conocido de gestión de producto —descubrimiento continuo, supuestos, priorización, estrategia— y guía paso a paso. Los comandos encadenan skills: por ejemplo, `/discover` enlaza ideación, supuestos, priorización y diseño de experimentos. Tras cada comando, el flujo sugiere el siguiente paso.
- No es un programa que se ejecute solo: son instrucciones y marcos en Markdown que el agente carga cuando son relevantes. El «motor» es tu asistente, con su coste y sus límites.

```text
Idea o problema
      │
      ▼
/discover ──▶ /strategy ──▶ /write-prd ──▶ /plan-launch ──▶ /north-star
descubrir     estrategia     especificar    lanzar          medir
      └──────── skills que el agente carga bajo demanda ────────┘
```

## Instalación

En Claude Code, añadiendo el mercado e instalando los plugins que quieras:

```bash
claude plugin marketplace add phuryn/pm-skills
claude plugin install pm-toolkit@pm-skills
claude plugin install pm-product-strategy@pm-skills
claude plugin install pm-product-discovery@pm-skills
claude plugin install pm-market-research@pm-skills
claude plugin install pm-data-analytics@pm-skills
claude plugin install pm-marketing-growth@pm-skills
claude plugin install pm-go-to-market@pm-skills
claude plugin install pm-execution@pm-skills
```

En Codex CLI es el mismo mercado, sin conversión:

```bash
codex plugin marketplace add phuryn/pm-skills
codex plugin add pm-product-discovery@pm-skills
# …y el resto de plugins que necesites
```

Matiz de Codex que el reel no cuenta: las skills se instalan y se invocan por nombre, pero los comandos `/discover`, `/strategy` y demás **no funcionan como comandos** en Codex; hay que pedir el flujo en lenguaje natural, paso a paso. En Claude Cowork se instala desde la interfaz, añadiendo el mercado `phuryn/pm-skills` desde GitHub.

Instala plugins enteros, no skills sueltas: un flujo suele apoyarse en varias skills que vienen juntas.

## Riesgos y límites que el reel no cuenta

- **Las skills son instrucciones con los permisos de tu agente.** Instalar un plugin es darle a tu asistente un guion nuevo; lee lo que instalas, sobre todo si el agente puede leer ficheros, ejecutar comandos o enviar correo. La licencia MIT cubre el texto, no lo que tu agente haga con él.
- **No es IA local por sí mismo.** Con Claude o Codex en la nube, lo que le des —entrevistas a clientes, cifras, estrategia— viaja a ese proveedor. Para datos sensibles, las mismas carpetas de skills pueden copiarse a un agente local, pero la calidad del resultado dependerá del modelo local.
- **Estructura no es criterio.** Los marcos ordenan el trabajo, pero no validan que la idea, el mercado o las cifras sean reales: un PRD impecable puede describir un producto que nadie quiere. Las salidas de precio, tamaño de mercado o análisis de competencia hay que contrastarlas con datos propios.
- **Parte legal con pinzas:** la caja de herramientas redacta NDA y políticas de privacidad. Son borradores, no asesoramiento jurídico; para España hay que adaptarlos a RGPD y LOPDGDD y revisarlos antes de usarlos.
- **En inglés:** skills, comandos y ejemplos están en inglés; puedes pedir la salida en castellano, pero los marcos y términos vienen del mundo anglosajón de producto.
- **Coste en tokens:** 72 skills cargadas bajo demanda son contexto que se paga en cada conversación donde el agente las activa. Instala solo los plugins que uses.
- El plugin de envío de código con IA ya no vive aquí: quien lo busque en este repositorio encontrará solo el aviso de mudanza al otro proyecto del autor.

## Encaje

- Para el **comercio de proximidad y la pyme**, es material docente de primera sobre cómo se estructura una decisión de producto con IA: descubrimiento, propuesta de valor, precios, lanzamiento y métrica norte, con flujos ya encadenados que el alumnado puede ejecutar y criticar.
- Para **Sistemas127 y tus proyectos**, encaja como capa de método encima de tu agente: antes de construir una función, `/discover` y `/write-prd` obligan a escribir supuestos y especificación; el red team de estrategia somete el plan a examen antes de gastar horas.
- Con tu **IA local**, las skills en Markdown son portables a OpenCode y agentes locales sin nube; la comparación honesta es cuánto rinde el marco con un modelo local frente a uno en la nube.
- No sustituye tu arquitectura determinista: esto es método para decidir qué construir, no el sistema que lo ejecuta ni lo audita.

## Licencia

MIT: usar, copiar, modificar y redistribuir con aviso de copyright. Los marcos citados pertenecen a sus autores; la colección los resume y los convierte en instrucciones, no reproduce sus libros.
