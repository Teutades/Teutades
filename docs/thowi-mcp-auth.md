# thowi-mcp-auth — guía en castellano

> Fork clasificado: [Teutades/thowi-mcp-auth](https://github.com/Teutades/thowi-mcp-auth) ·
> Original: [ThowiLabs/thowi-mcp-auth](https://github.com/ThowiLabs/thowi-mcp-auth) ·
> Guía mantenida por gitmaster. El interior del fork no se toca.

## Qué es

**OAuth 2 en servidor para servidores MCP, en Go puro** (licencia AGPL-3.0):
la pieza de autenticación para exponer herramientas MCP a agentes de IA con
control de acceso, sin arrastrar un framework pesado.

## Estado verificado (27/12/2026)

Creado y publicado el 29/11/2026, 0 estrellas. Proyecto pequeño y reciente del
mismo autor que ThowiShell; encaja como complemento si se construye un servidor
MCP propio en Go para una arquitectura local de agentes.

## Uso y límites

Se integra como biblioteca/servicio en tu servidor MCP siguiendo su README;
revisa qué flujos OAuth implementa y cómo guarda tokens antes de exponer nada.
La AGPL-3.0 obliga a publicar el código fuente de versiones modificadas que se
ofrezcan como servicio en red. No verificado por gitmaster: conformidad OAuth
completa ni auditoría de seguridad; trátalo como pieza de laboratorio hasta
revisar el código.
