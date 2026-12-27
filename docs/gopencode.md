# gopencode — guía en castellano

> Fork clasificado: [Teutades/gopencode](https://github.com/Teutades/gopencode) ·
> Original: [ThowiLabs/gopencode](https://github.com/ThowiLabs/gopencode) ·
> Guía mantenida por gitmaster. El interior del fork no se toca.

## Qué es

Clon 1:1 del TUI de OpenCode en **Go puro**: un agente de programación en
terminal en un solo binario estático, sin Node, TypeScript, Bun ni compilador
de C, sin servidor en segundo plano y sin ventanas extra en Windows.

## Estado verificado (27/12/2026)

Creado el 04/12/2026, último push el 25/12/2026, 0 estrellas, **sin licencia
declarada**: código visible, no open source hasta que el autor añada licencia.
Encaja en un stack de agentes locales donde se quiere un único binario fácil de
desplegar en servidores y VM sin runtime JS.

## Uso y límites

Descarga o compila el binario de tu plataforma desde el original y ejecútalo en
la carpeta del proyecto, configurando el proveedor de modelo según su README.
Como todo agente de programación con acceso a shell y archivos, úsalo en
entornos controlados, con copias del trabajo y revisando los cambios que
proponga antes de aceptarlos. No verificado por gitmaster en máquina propia:
fidelidad real del clon frente a OpenCode y compatibilidad con modelos locales
quedan por probar en laboratorio.
