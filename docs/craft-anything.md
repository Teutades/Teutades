# Craft Anything: reconstruir una web desde un enlace con un agente

> Guía en castellano de gitmaster, 01/01/2027. Fork: [Teutades/craft-anything](https://github.com/Teutades/craft-anything) · Original: [storytold/craft-anything](https://github.com/storytold/craft-anything)

## Qué afirma el reel

Poshan Pandey (06/12/2026) le da a Claude Code la URL de su propio proyecto, AskReplicas, y le pide reconstruir la página principal en React. Craft Anything captura el original a tres anchos de pantalla, mide tipografía y espaciados, compara la reconstrucción con el original y devuelve las diferencias para que el agente las corrija.

## Lo verificado

- Original `storytold/craft-anything`, creado el 31/10/2026, **57.860 estrellas y 11.240 forks** al verificarlo el 01/01/2027, activo ese mismo día. Última versión estable **v0.8.0** del 31/12/2026, con nocturnas diarias.
- Licencia **doble MIT / Apache-2.0** (`LICENSE-MIT` y `LICENSE-APACHE` en el repo; la API de GitHub solo muestra Apache-2.0).
- No es un plugin de Claude Code: es aplicación de escritorio, CLI y servidor MCP en Rust puro, con **320 herramientas**, cada una comando de CLI y herramienta MCP. Claude Code es el constructor principal: ejecuta tu propio `claude` sin modificar, con tu sesión y tu cuota; Craft Anything no toca tu cuenta.
- Bucle en cuatro pasos: estudiar el original (web, app de escritorio o móvil, juego o ficheros), construir un proyecto nuevo en la pila que pidas, comprobar contra el original —páginas a tres anchos— y refinar hasta acercarse.
- Modo por defecto **clean room**: trabaja solo con lo visible para un visitante (capturas, texto visible, diseño medido, colores, fuentes y espaciados). Existe modo profundo para software propio.
- Instalación: instaladores en releases o desde código con Rust 1.97 o superior y FFmpeg; en Debian/Ubuntu la app de escritorio pide bibliotecas gráficas del sistema. `craft-anything-cli doctor` comprueba instalación, agentes y motores; `craft-anything-cli setup` lo registra en las apps de agentes; `craft-anything-cli mcp` sirve las herramientas a cualquier cliente MCP.
- El propio proyecto se declara **alfa temprana**: espera «cerca», no un clon perfecto a la primera.

## Matices y riesgos

- **Derechos**: el README pide usarlo en software propio o que tengas permiso de examinar, declara que nunca salta DRM, inicios de sesión ni anti-trampas, y ordena al agente no copiar logotipos, fotos ni textos sin confirmar derechos. Reconstruir la web de un tercero para publicarla tal cual sigue siendo copiar su diseño y contenidos: clean room reduce el riesgo técnico, no concede licencia.
- **Coste**: el motor es abierto, pero construir consume la cuota de tu plan de Claude Code (o del agente que uses) en cada ronda de refinado. «Gratis» es el programa, no el agente.
- **Manos del agente**: instalar dependencias y ejecutar el proyecto generado es código corriendo en tu máquina con tus permisos. Proyecto desechable, sin credenciales de producción, y revisar comandos antes de aprobarlos.
- **Fidelidad**: la comparación visual a tres anchos es la parte más sólida; el comportamiento de apps y juegos está menos probado. Una página parecida no es la aplicación: sin backend, datos ni lógica, es una maqueta editable.
- El reel mezcla publicidad de DevSwarm al final; eso es otro producto, no parte de Craft Anything.

## Encaje

- Para Sistemas127: reconstruir y modernizar páginas propias o de clientes con permiso, con comparación visual automática frente al original, y como banco de pruebas de MCP con 320 herramientas.
- Para docencia: ejemplo completo de ingeniería inversa clean room, bucle estudiar-construir-comprobar y límites legales de copiar una interfaz, ideal para comercio de proximidad que quiere rehacer su web sin perder su identidad.
- No sustituye tu arquitectura determinista: es una herramienta de taller para agentes, no un proceso auditable de producción.

## Uso mínimo

```sh
git clone https://github.com/storytold/craft-anything
cd craft-anything
cargo install --path apps/craft-anything-cli
craft-anything-cli doctor
craft-anything-cli setup
craft-anything-cli rebuild https://example.com "Recreate this website"
```

Empieza con una web tuya, modo clean room, y revisa el informe de diferencias antes de dar por buena la reconstrucción.
