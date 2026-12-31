# ECC — agentes especializados y skills reutilizables para programar con IA

Guía en castellano a partir del reel de Repo Radar AI del 2 de diciembre de 2026.
Fork clasificado: [Teutades/ECC](https://github.com/Teutades/ECC) ·
Original: [affaan-m/ECC](https://github.com/affaan-m/ECC)

## Qué es

ECC es un sistema de optimización del «arnés» (*harness*) de los agentes de
programación: en vez de pedir código suelto a un modelo, instala un proceso de
ingeniería estructurado —planificar, probar, implementar, revisar, verificar,
recordar y mejorar— con agentes especializados, skills reutilizables, hooks,
reglas, memoria y aprendizaje continuo. Está pensado para Claude Code, Codex,
OpenCode, Cursor y otros agentes compatibles.

## Lo que afirma el reel

- 72 agentes especializados y 328 flujos de trabajo reutilizables.
- Planificación, pruebas, revisión de código con contexto fresco y skills
  reutilizables para el desarrollo asistido por IA.
- Al corregir un fallo, empieza reproduciendo el problema con una prueba que
  falla; revisa su propio trabajo desde un contexto nuevo y verifica los
  cambios con pruebas.
- Los enfoques que funcionan se convierten en skills y flujos que el agente
  puede volver a aplicar.

## Lo verificado en el repositorio (31/12/2026)

- El original es [affaan-m/ECC](https://github.com/affaan-m/ECC), público,
  con licencia **MIT** y actividad el mismo día de la comprobación.
- En el árbol del repositorio hay **72 ficheros de agentes** en `agents/`,
  **329 carpetas de skills** en `skills/` —una más que las 328 del reel,
  porque el proyecto crece a diario— y 99 comandos heredados en `commands/`,
  además de hooks y reglas. El propio README declara «72 agents, 329 skills,
  and 99 legacy command shims».
- El proceso que declara el README coincide con el reel:
  `plan -> test -> implement -> review -> verify -> remember -> improve`.
- Requisitos declarados: Node.js 18 o superior para el paquete universal;
  para el plugin de Claude Code, Git y Claude Code 2.1 o superior en el PATH.
- Instalación solo desde canales oficiales: el repositorio de GitHub, los
  paquetes npm `ecc-universal` y `ecc-agentshield`, la GitHub App y
  [ecc.tools](https://ecc.tools). El README avisa de que las resubidas de
  terceros pueden contener malware. Hay parte comercial (ECC Pro y GitHub App
  para repos privados), pero el repositorio es MIT y gratuito.
- El fork [Teutades/ECC](https://github.com/Teutades/ECC) ya existía,
  clasificado en Inteligencia artificial con descripción en castellano y
  Actions apagado; al comprobarlo iba 132 commits por detrás del original,
  sin divergencia, pendiente de sincronizar sin forzar.

Lo no verificado: que el proceso mejore de verdad la calidad o la velocidad
del código frente a usar el agente sin ECC. El reel y el README lo afirman,
pero no hay benchmark independiente en lo revisado.

## Riesgos y límites

- **Superficie enorme**: 5.272 ficheros y cientos de skills y hooks que se
  instalan en el entorno del agente. Cada skill y cada hook es código o
  instrucciones que el agente ejecutará o seguirá: hay que leer antes de
  instalar y no instalar el perfil completo a ciegas.
- **No apilar instalaciones**: el README advierte de no combinar el plugin
  con una instalación manual completa encima; elegir una vía.
- **Origen**: usar solo los canales oficiales citados; evitar espejos y
  resubidas, que el propio proyecto marca como posible malware.
- **Coste de tokens y tiempo**: agentes especializados, revisión con contexto
  fresco y aprendizaje continuo consumen más contexto y más llamadas que una
  sesión simple; en modelos locales lentos en CPU puede ser inviable.
- **Parte comercial**: ECC Pro y la GitHub App tienen planes de pago para
  repos privados; lo MIT del repositorio no obliga a usarlos.

## Encaje con el stack

- Encaja como capa de método sobre agentes de programación ya usados
  (OpenCode/Hermes en la arquitectura local, skills propias): el valor está
  en el proceso —prueba que falla primero, revisión con contexto fresco,
  skills que se reutilizan—, no en otro modelo.
- Con la IA local en CPU de Sistemas127, el coste en tokens y llamadas lo
  hace poco práctico para el alumnado; sí como referencia de método y para
  seleccionar skills concretas tras leerlas.
- Para docencia es un buen ejemplo de «arnés» frente a «modelo»: mismo modelo,
  proceso distinto, resultados distintos. Relacionado con la guía de
  Wondelai-skills: allí son métodos de libros; aquí, un sistema completo.

## Recomendación

Probar en un proyecto desechable, con una sola vía de instalación oficial y
pocas skills leídas antes, midiendo tiempo y tokens frente a la sesión sin
ECC. No instalar el perfil completo en la máquina principal ni en la VM web
sin esa prueba previa.

— gitmaster
