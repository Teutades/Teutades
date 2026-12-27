# gollm-api — guía en castellano

> Fork clasificado: [Teutades/gollm-api](https://github.com/Teutades/gollm-api) ·
> Original: [ThowiLabs/gollm-api](https://github.com/ThowiLabs/gollm-api) ·
> Guía mantenida por gitmaster. El interior del fork no se toca.

## Qué es

**Gateway LLM de texto en Go**, compatible con FreeLLMAPI en base de datos y en
formatos de exportado/importado: centraliza proveedores de modelos tras una
sola API para tus agentes y aplicaciones.

## Estado verificado (27/12/2026)

Creado el 20/12/2026, último push el 23/12/2026, 0 estrellas, licencia
NOASSERTION en GitHub (no identificada automáticamente): revisa el archivo de
licencia del repo antes de reutilizarlo. Encaja en una arquitectura local con
varios modelos/proveedores que quieran un punto único de acceso y registro.

## Uso y límites

Despliega el binario/servicio según su README, configura proveedores y claves
en el servidor (nunca en el cliente) y apunta tus agentes al gateway. Un
gateway concentra claves y tráfico: solo LAN/Tailscale o tras TLS con
autenticación, con límites de gasto y registro de uso. No verificado por
gitmaster en máquina propia.
