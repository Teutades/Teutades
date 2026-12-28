# CLI-Anything: que tu agente maneje GIMP, Blender u OBS sin integración previa

> Guía en castellano de [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) (fork: [Teutades/CLI-Anything](https://github.com/Teutades/CLI-Anything)). Licencia Apache-2.0, Python. Verificado en GitHub el 28/12/2026: unas 76.000 estrellas, creado el 8/03/2026, último push el 20/11/2026. Es del laboratorio de inteligencia de datos de la Universidad de Hong Kong (HKUDS), los de LightRAG.

## Qué es

La idea: el software de hoy está hecho para humanos que hacen clic; el usuario de mañana es un agente. En vez de enseñar al agente a pulsar menús de GIMP desde capturas, CLI-Anything le pone delante una **interfaz de comandos** (`cli-anything-gimp`, `cli-anything-blender`…) con salida JSON y REPL, construida sobre el backend real del programa. No reimplementa la aplicación: la llama.

Son dos piezas en un repo:

- **El generador:** un plugin/skill para agentes de programación (Claude Code, Codex, OpenCode, Cursor, Hermes, OpenClaw…) que analiza el código fuente de un programa y genera su CLI en siete fases: analizar, diseñar, implementar, planificar tests, escribir tests, documentar y publicar.
- **CLI-Hub:** el catálogo de CLI ya hechas. Con `pip install cli-anything-hub` instalas la que necesites con un comando.

```text
Programa gráfico ──► análisis de su código ──► CLI generada (JSON + tests)
                                                    │
Agente (Claude Code…) ── comandos de texto ─────────┘──► programa real
```

## Lo verificado frente a lo que dice el reel

El reel (N/IA, 26/12/2026) afirma: más de 70.000 estrellas, más de 70 programas listos, demostrado en 18 programas reales y que Claude puede manejar «casi cualquier programa» aunque no tenga integración.

Verificado:

- **Estrellas:** sí, unas 76.000 el 28/12/2026.
- **Programas listos:** el registro lista **79 CLI propias + 24 de terceros** según la documentación consultada en diciembre de 2026: GIMP, Inkscape, Krita, Blender, FreeCAD, LibreOffice, Audacity, OBS Studio, Kdenlive, Shotcut, draw.io, Obsidian, n8n, Ollama, ComfyUI, QGIS, Godot y más.
- **El programa tiene que estar instalado:** correcto, y es el matiz clave. La CLI envuelve la aplicación real; sin GIMP instalado, `cli-anything-gimp` no hace nada.
- **«Casi cualquier programa»:** matizable. El generador necesita el **código fuente** para mapear funciones a comandos, así que funciona mejor con software abierto o con API/scripting (Blender con bpy, GIMP con Script-Fu, OBS por websocket, LibreOffice headless). Con un programa cerrado sin API no hay magia.
- **Calidad desigual:** el proyecto declara más de 2.400 tests, pero hay harnesses donde el paso de render no llega a llamar de verdad a la aplicación. Revisa cada CLI antes de fiarte en producción.

## Arranque rápido

Requiere Python 3.10+ y la aplicación destino instalada.

Usar una CLI ya hecha:

```bash
pip install cli-anything-hub
cli-hub list
cli-hub install gimp
cli-hub launch gimp
```

Generar la CLI de un programa que no está en el catálogo, desde Claude Code:

```text
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
/cli-anything ./ruta-al-codigo-del-programa
```

También hay skill para que el propio agente busque en el catálogo e instale lo que necesite:

```bash
npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y
```

## Seguridad

- Cada CLI ejecuta el programa real con tus permisos: un agente con CLI de LibreOffice o de n8n puede tocar tus documentos y flujos. Empieza en laboratorio o con copias, y aprueba solo comandos que entiendas.
- Instalar desde el catálogo es instalar código de terceros: revisa el harness antes de usarlo con datos serios.
- El generador necesita un modelo fuerte para producir una CLI decente; con modelos pequeños la calidad cae.

## Encaje en tu stack

Encaja directo con tu arquitectura local: Hermes/OpenCode como operador y n8n tienen CLI en el catálogo, y generar CLI para tus propias herramientas es justo el patrón «agente con herramientas acotadas» que ya aplicas. Para el curso es un ejemplo redondo de por qué una interfaz de texto estructurada gana a manejar pantallas. Licencia Apache-2.0: uso libre incluso comercial, conservando avisos.
