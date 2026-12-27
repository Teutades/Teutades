# Toolathlon-Gym — guía en castellano

> Fork clasificado: [Teutades/toolathlon_gym](https://github.com/Teutades/toolathlon_gym) ·
> Original: [eigent-ai/toolathlon_gym](https://github.com/eigent-ai/toolathlon_gym) ·
> Guía mantenida por gitmaster. El interior del fork no se toca, para no romper
> su sincronización con el original.

## Qué es

Toolathlon-Gym es un **entorno de entrenamiento y evaluación de agentes en uso
real de herramientas** (Apache-2.0): **503 tareas multiherramienta**, **25
servidores MCP** y una base de datos PostgreSQL local con datos simulados, sin
necesidad de APIs externas en tiempo de ejecución. Extiende la infraestructura
de Toolathlon (HKUST-NLP) con el mismo formato de tarea y evaluación, a mayor
escala y diversidad.

Cada tarea pide un objetivo completo de principio a fin —por ejemplo, sacar
datos de una base empresarial simulada, producir un informe en hoja de cálculo,
agendar un evento y enviar un correo de resumen— usando un conjunto fijo de
servidores MCP como herramientas. Todo es automático: un script prepara el
estado inicial, el agente ejecuta y otro script comprueba la salida contra la
referencia. Sin jueces humanos ni servicios vivos que cambien con el tiempo.

## Qué pone a prueba

Planificación en varios pasos con herramientas heterogéneas, lectura y
escritura de formatos estructurados, sincronización entre sistemas y tareas
largas con presupuesto de pasos fijo (100 por defecto). Incluye un agente de
ejemplo construido con CAMEL-AI para correr las tareas.

## Cómo se ejecuta

Requisitos: Docker y Docker Compose.

1. Construir la imagen del agente y levantar PostgreSQL 15 (se inicializa solo
   desde `db/init.sql.gz` en el primer arranque).
2. Cada tarea corre en su propio contenedor efímero, creado y destruido por
   tarea; hay script para ejecutar en paralelo con aislamiento completo.
3. Se configura el modelo por variables de entorno (plataforma compatible con
   OpenAI, nombre, clave y URL), así que encaja con un endpoint local tipo
   Ollama/vLLM además de con proveedores en la nube.
4. La salida queda en `dumps/`: trayectoria completa de la conversación y logs
   por turno.

## Encaje y límites

Es el complemento práctico de [AgenticRL-Bench](agenticrl-bench.md): allí el
examen es ingeniería de RL con H100/H200; aquí el examen es uso de herramientas
MCP y corre en local con Docker, así que sí es viable en un laboratorio
corriente para evaluar agentes propios o modelos locales antes de ponerlos a
trabajar. Ojo con dos cosas: las tareas y la base simulada son datos de
benchmark (no los metas en corpus de entrenamiento si quieres que la medición
siga valiendo) y el agente de ejemplo necesita un modelo con buen uso de
herramientas; un modelo local pequeño puede suspender por capacidad, no por
fallo del entorno.

Licencia Apache-2.0 verificada en el repositorio.

## Enlaces

- Original: https://github.com/eigent-ai/toolathlon_gym
- Fork clasificado: https://github.com/Teutades/toolathlon_gym
- Organización: https://github.com/eigent-ai
