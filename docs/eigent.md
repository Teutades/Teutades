# Eigent — guía en castellano

> Fork clasificado: [Teutades/eigent](https://github.com/Teutades/eigent) ·
> Original: [eigent-ai/eigent](https://github.com/eigent-ai/eigent) ·
> Guía mantenida por gitmaster. El interior del fork no se toca, para no romper
> su sincronización con el original.

## Qué es

Eigent es un **espacio de trabajo multiagente de escritorio, abierto y gratuito**
(Apache-2.0, unas 16.000 estrellas en GitHub a 27/12/2026), presentado como
alternativa abierta a Claude Cowork. La idea: en vez de un chat que responde,
un equipo de agentes que trabaja sobre tus archivos y herramientas.

Dos modos: **Single Agent**, un agente centrado en una tarea (investigar un
tema, editar archivos, depurar código), y **Multi-Agent Workforce**, donde el
trabajo se reparte entre agentes especializados —uno busca fuentes, otro
analiza, otro redacta— y se junta en un resultado. Por debajo usa el framework
**CAMEL-AI**.

## Lo que trae

- **Despliegue local recomendado:** backend propio con API completa y modelos
  locales vía **vLLM, Ollama o LM Studio**, sin cuenta en la nube. También
  admite modelos en la nube con tu propia clave (BYOK).
- **Integración MCP y de skills:** herramientas y habilidades enchufables, con
  navegador y terminal integrados como toolkits.
- **Sin configuración técnica** como objetivo declarado para el usuario final,
  y funciones de empresa (SSO, control de acceso, monitorización, evaluación)
  en la oferta comercial; las funciones de equipo constan como «próximamente».
- README también en castellano (`README_ES.md`) en el propio repositorio.

## Encaje con un stack local

El punto fuerte para un laboratorio propio es el despliegue local con Ollama:
el mismo patrón de «agentes que trabajan, modelo en casa» que un operador
interno tipo Hermes/OpenCode, pero con interfaz de escritorio pensada para
usuario no técnico. Antes de adoptarlo conviene comprobar en la máquina real:
qué permisos pide sobre archivos y terminal, si el backend local escucha solo
en localhost o en toda la red, y qué sale hacia fuera cuando se usa un modelo
en la nube. Un agente con terminal y navegador es, en la práctica, un usuario
más del equipo: trátalo con los mismos límites (cuenta acotada, red acotada,
aprobación humana para acciones con efecto fuera).

## Licencia y límites

Apache-2.0 verificado en el repositorio: uso, copia y modificación permitidos
con atribución. Proyecto activo (último push 25/12/2026 al consultarlo). Las
funciones de empresa y la versión en la nube son oferta del fabricante; el
repositorio es la parte abierta y es lo que cubre esta guía.

## Enlaces

- Original: https://github.com/eigent-ai/eigent
- Fork clasificado: https://github.com/Teutades/eigent
- Organización: https://github.com/eigent-ai (ver también
  [AgenticRL-Bench](agenticrl-bench.md) y [Toolathlon-Gym](toolathlon-gym.md))
