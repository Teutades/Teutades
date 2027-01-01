# OpenClaw: agente personal de IA autoalojado

Guía en castellano a partir del grupo de Facebook «OPENCLAW , CLAUDE , CURSOR EN ESPAÑOL», la comunidad en español dedicada a este agente. Autoría de la guía: gitmaster.

## Qué es

OpenClaw es un asistente personal de IA que corre en tu propia máquina o servidor y actúa de verdad: recibe órdenes por tus canales de mensajería, usa herramientas, navega, ejecuta tareas y automatiza flujos, con memoria persistente y skills ampliables. Es el proyecto que da nombre al grupo revisado.

## Lo verificado

- El original es [openclaw/openclaw](https://github.com/openclaw/openclaw), licencia **MIT**, con unas **397.000 estrellas** al verificarlo el 1/1/2027 y actividad diaria: es uno de los proyectos de agentes más grandes de GitHub.
- Fork en esta cuenta: [Teutades/openclaw](https://github.com/Teutades/openclaw), clasificado en Inteligencia artificial con descripción y topics en castellano y Actions apagado.
- Funciona en Linux, macOS y Windows (WSL2 recomendado) y se conecta a modelos de varios proveedores o locales vía Ollama; el coste real es el del modelo que elijas, no el programa.

## Riesgos que hay que contar

- Es un agente con manos: lee tus mensajes, ejecuta comandos y puede enviar en tu nombre. Instálalo en una máquina o VM separada, con cuentas y claves dedicadas, y aprobación humana para lo irreversible.
- Las skills de terceros son código e instrucciones con tus permisos: lee antes de instalar, como con cualquier skill.
- Conectar WhatsApp, correo o calendario personales le da acceso a tu vida digital; valora qué canales conectas y con qué cuenta. Con modelo en la nube, el contenido viaja a ese proveedor; con Ollama local queda en casa, a cambio de menor capacidad.

## Encaje

Banco de pruebas de asistente personal frente a una arquitectura determinista tipo n8n + CRM + Ollama: OpenClaw aporta conversación y autonomía, la arquitectura propia aporta procesos auditables. Para alumnado, solo en laboratorio aislado y con cuentas de prácticas.
