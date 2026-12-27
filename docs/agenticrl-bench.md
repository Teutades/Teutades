# AgenticRL-Bench — guía en castellano

> Fork clasificado: [Teutades/agenticrl-bench](https://github.com/Teutades/agenticrl-bench) ·
> Original: [eigent-ai/agenticrl-bench](https://github.com/eigent-ai/agenticrl-bench) ·
> Guía mantenida por gitmaster. El interior del fork no se toca, para no romper
> su sincronización con el original.

## Qué es

AgenticRL-Bench, de Eigent AI, es un **benchmark de ingeniería de RL agéntico
real**: no mide si un agente responde preguntas, sino si puede hacer el trabajo
que hay detrás de entrenar agentes con aprendizaje por refuerzo. Es decir,
seleccionar datos y recetas, desarrollar algoritmos, depurar infraestructura,
monitorizar ejecuciones y evaluar resultados.

La diferencia con un benchmark de juguete es el origen de las tareas: son
**incidentes reales de ejecuciones de RL propias**, reconstruidos sobre los
frameworks reales del stack —Miles, slime, verl, SGLang, Megatron y Harbor—.
Ejemplos que cita el proyecto: una evaluación de despliegue que borró la mejora
de RL, un flag del motor de rollouts que frenó el aprendizaje mientras el panel
de discrepancias mejoraba, o una actualización de cliente que dejó de enviar el
razonamiento previo en cada petición sin avisar.

## Las 22 tareas

Son **22 tareas en formato Harbor: 19 verificables y 3 abiertas**, repartidas en
8 áreas del stack de RL agéntico (datos y entornos, harness, infraestructura RL,
algoritmos, recetas de entrenamiento, monitorización y diagnóstico, evaluación
y transferencia de capacidad), divididas a su vez en 45 subdirecciones.

- **Verificables (19):** cada agente tiene 3 intentos por tarea, en modo
  headless y de una sola pasada, con un presupuesto de **8 horas** por intento.
  La caja del agente va de **CPU** a **1-2 H100** según la tarea. Según la
  publicación, **11 de las 19 no las resuelve ningún agente** y el mejor
  pass@1 ronda el **14 %** (intentos resueltos sobre 57: 19 tareas × 3
  intentos). Es la cifra del propio proyecto, no una medición independiente.
- **Abiertas (3):** cada una da al agente una caja de **4×H200 durante
  10-16 horas**, con una configuración GRPO funcionando sobre Miles, y abre
  exactamente una palanca: los datos de entrenamiento (seleccionar y reparar
  tareas de un pool de 7.234 y entrenar Qwen3.5-4B), el algoritmo (38 tareas
  donde GRPO plano no da gradiente) o los sistemas (acelerar un paso síncrono
  de GRPO en GLM-4.7-Flash). Una caja separada califica lo que el agente
  entrega.

El repositorio incluye además los **logs completos de siete agentes frontera**
en todos los intentos publicados, con la salida cruda y la calificación del
verificador. Para quien monta agentes, esos logs valen casi tanto como las
tareas: se ve dónde se atasca un agente de verdad, no solo su nota.

## Contaminación: el canary

El README lleva un aviso importante: los datos del benchmark **nunca deben
aparecer en corpus de entrenamiento**, con un GUID canary para detectarlo
(`23b9868b-e108-49c0-88c9-2b855d6089e4`). Si entrenas o ajustas modelos, excluye
este repositorio y sus espejos de tus datos: en cuanto las tareas entren en el
entrenamiento, el benchmark deja de medir ingeniería y pasa a medir memoria.

## Licencia: sin declarar

Comprobado el 27/12/2026: el repositorio **no declara licencia** (la API de
GitHub devuelve `license: null` y no hay archivo LICENSE en la raíz). Sin
licencia no hay permiso expreso de uso, copia o redistribución más allá de lo
que GitHub permite al hacer fork dentro de la propia plataforma. Trátalo como
material de estudio y evaluación interna; antes de reutilizar tareas, logs o
verificadores en un producto o publicación propia, pide permiso a Eigent AI.

## Requisitos y cómo se ejecuta

No es una herramienta de portátil: reproducir los resultados publicados exige
infraestructura seria.

- Las tareas se ejecutan con **Harbor 0.23.0** mediante `run/run.sh`, que lo
  instala en el primer uso; por defecto corre sobre **Modal** (todas las
  ejecuciones publicadas usaron Modal; también probaron Daytona).
- Hace falta la **clave API del agente** que quieras evaluar y, según la tarea,
  de CPU a 2 H100 en las verificables y 4 H200 en las abiertas, con presupuestos
  de 8 a 16 horas por intento. El coste real está en el cómputo y en las
  llamadas al modelo, no en el software.
- La solución de referencia de una tarea se puede lanzar sin agente para
  comprobar que el entorno y el verificador funcionan antes de gastar en
  intentos.

En un laboratorio sin H100/H200 solo encajan las tareas de CPU, y aun así con
presupuestos de horas y clave de un agente frontera. Su valor práctico aquí es
otro: estudiar el diseño de tareas, los verificadores y los logs para construir
evaluaciones propias de agentes con el mismo rigor (incidente real, entorno
real, verificador que no se puede engañar con texto bonito).

## Encaje y límites

- **Para qué sirve:** medir si un agente de programación puede mantener y
  mejorar un stack de RL agéntico, y aprender de los fallos registrados.
- **Qué no es:** no es un framework de entrenamiento ni una librería; es el
  examen, no el curso. Para entrenar están Miles, slime o verl, que son los
  frameworks sobre los que se reconstruyen los incidentes.
- **Cifras con dueño:** el ~14 % de pass@1 y el «11 de 19 sin resolver» son
  resultados del propio proyecto con su método (3 intentos, 8 horas, una sola
  pasada). Cambiar el presupuesto o el harness cambia la nota; compáralo solo
  en igualdad de condiciones.
- **Sin licencia declarada:** ver arriba. Fork de estudio sí; reutilización
  fuera de GitHub, con permiso.

## Enlaces

- Original: https://github.com/eigent-ai/agenticrl-bench
- Fork clasificado: https://github.com/Teutades/agenticrl-bench
- Web del proyecto: https://agenticrl-bench.env-lab.ai/
