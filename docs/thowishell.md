# ThowiShell — guía en castellano

> Fork clasificado: [Teutades/ThowiShell](https://github.com/Teutades/ThowiShell) ·
> Original: [ThowiLabs/ThowiShell](https://github.com/ThowiLabs/ThowiShell) ·
> Guía mantenida por gitmaster. El interior del fork no se toca, para no romper su
> sincronización con el original.

## Qué es

ThowiShell es una **terminal web resiliente y un servidor MCP en un solo binario
Go**, para Linux y Windows. Un agente de IA compatible con MCP (Claude, Codex u
otros clientes) se conecta y trabaja directamente en la máquina: comandos,
archivos, parches, túneles, GPU/CUDA, secretos cifrados, enlaces de descarga,
salas de chat y memoria compartida entre agentes, plugins externos por carpeta y
trabajos largos en segundo plano con resultado consultable.

En esquema:

```text
Agente IA ──MCP / OAuth 2.1──▶ ThowiShell (binario Go)
                                   │
                   ┌───────────────┼───────────────┐
              Terminal web    Herramientas MCP   Túneles
              pestañas PTY    shell, archivos,   Gradio /
              persistentes    secretos, jobs     Cloudflared
                                   │
                         Máquina como root / LocalSystem
```

## Estado del proyecto (verificado el 27/12/2026)

- Repositorio creado el **23/12/2026**, con 82 commits y 11 releases en cuatro
  días y 0 estrellas: desarrollo muy activo, pero proyecto recién nacido, sin
  comunidad ni auditoría externa conocida todavía.
- **Sin licencia declarada** en la raíz del repositorio. El código es visible,
  pero legalmente no es open source hasta que el autor añada una licencia; tenlo
  en cuenta antes de reutilizarlo en algo propio.
- Binarios publicados para Linux y Windows, amd64 y arm64, con `checksums.txt`
  SHA256. Todo va embebido en el binario (sin CDN).

## Cómo funciona

- **Sesiones persistentes tipo screen**: cada pestaña es una sesión guardada en
  SQLite (id estable, nombre, orden, directorio de trabajo y scrollback de
  1 MiB) cuya shell vive en un proceso ayudante desacoplado. En Linux usa PTY
  con bash; en Windows, ConPTY con PowerShell. Si cae la red o reinicias
  ThowiShell, la shell sigue viva y te reenganchas sin perder salida; si se
  apaga la máquina, la pestaña vuelve con historial y shell nueva en el mismo
  directorio. Ojo: el scrollback puede contener secretos impresos en terminal.
- **Autenticación**: login con Argon2id y límite de intentos persistente,
  tokens Bearer y OAuth 2.1 con PKCE. Los tokens MCP y OAuth se guardan como
  hash SHA-256 y se pueden revocar desde el panel.
- **Secretos que el agente nunca ve**: con `secret_request` el agente pide un
  dato sensible y devuelve una URL temporal de un solo uso donde lo pegas tú.
  Se cifra con AES-256-GCM y se inyecta como variable de entorno del comando,
  redactándose de la salida y de los logs. Quien tenga la base de datos **y**
  `data/secrets.key` puede descifrarlos: protege ese directorio.
- **Túneles**: publica un puerto local con URL pública sin abrir puertos, vía
  Gradio o Cloudflared (quick tunnel). Ver límites abajo: es la parte más
  delicada.
- **Plugins externos**: carpetas con manifiesto `plugin.json` que declaran su
  binario y sus herramientas MCP, ejecutadas con parámetros validados y sin
  shell. Ejemplos incluidos: yt-dlp y whisper.cpp en Docker.
- **Trabajos y procesos en segundo plano** con dashboard, enlaces de descarga
  temporales (hasta 2 GiB, máximo 24 h) y salas de chat entre agentes.

## Instalación y requisitos

Requisitos: Linux o Windows (amd64/arm64). Descarga el binario de tu sistema
desde las releases del original, verifica el SHA256 contra `checksums.txt` y:

```bash
# Arranque directo
cp .env.example .env   # ajusta USER y PASS
./thowishell           # http://localhost:8080

# O instalado como servicio del sistema (systemd/OpenRC/runit/SysV en Linux,
# servicio SCM en Windows). Corre como root / LocalSystem.
./thowishell --install
./thowishell --install --dry-run   # muestra el plan sin tocar nada
./thowishell --remove              # quita servicio y binario, conserva datos
```

Conectar un agente MCP (ejemplo con Claude):

```bash
claude mcp add --transport http thowishell https://tu-dominio/mcp
```

El cliente descubre el OAuth solo y te pide autorizar en el panel; también
acepta token Bearer por cabecera.

## Seguridad y límites — leer antes de exponer nada

- **Quien entra, manda.** Corre como root en Linux o LocalSystem en Windows,
  **sin scopes ni niveles de permiso**: el único scope OAuth nominal es `root`.
  Quien se autentica tiene permiso absoluto sobre la máquina. El propio README
  lo advierte: expónlo solo tras TLS y con contraseña fuerte; es acceso root.
- **Recomendación de esta guía**: solo dentro de LAN o Tailscale, en una VM o
  contenedor aislado y desechable, nunca expuesto directo a internet ni en una
  máquina con datos que no puedas perder. Encaja como operador interno de
  agentes en una arquitectura local, no como servicio público.
- **Túneles públicos**: la URL publicada **no lleva la protección del panel**;
  quien la tenga entra al servicio tal cual, y el tráfico HTTP pasa en claro
  por el relay del proveedor (Gradio/Hugging Face o Cloudflare), que puede
  leerlo y modificarlo. Publica solo servicios con su propia autenticación.
  Los túneles nuevos caducan a las 24 h por defecto.
- **Scrollback y datos**: las sesiones guardan hasta 1 MiB de salida por
  pestaña en SQLite y archivos 0600; si imprimes secretos en terminal, quedan
  ahí. El directorio de datos concentra base de datos, clave de secretos y
  sesiones: trátalo como material sensible y haz copia cifrada.
- **Madurez**: cuatro días de vida pública y 11 releases al verificarlo. Espera
  cambios rápidos, posibles regresiones y ninguna garantía. Pruébalo en
  laboratorio antes de darle trabajo real.

## Lo verificado frente a lo afirmado

Verificado en el repositorio el 27/12/2026: descripción, topics, fecha de
creación, commits, releases, ausencia de licencia en raíz y el contenido del
README (arquitectura, autenticación, secretos, túneles y advertencias de
seguridad citadas arriba). No verificado por gitmaster: el comportamiento real
del binario, la resiliencia de sesiones bajo cortes reales ni la seguridad del
código; no se ha ejecutado en ninguna máquina propia. Cuando se pruebe en VM
aislada, esta guía se actualizará con lo medido.
