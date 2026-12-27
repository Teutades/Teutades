# ARTEX: pentesting autónomo con IA que guarda las pruebas

> Guía en castellano de [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) (fork: [Teutades/ARTEX](https://github.com/Teutades/ARTEX)). Licencia AGPL-3.0, Go con interfaz Next.js embebida. Verificado en GitHub el 27/12/2026: unas 55.000 estrellas, activo el mismo día. Es la continuación comunitaria de Autumn-27/ARTEX, cuyo repo original ya no es público.

## Qué es

ARTEX es una plataforma **autoalojada** de pentesting multiagente guiada por LLM. No es un chat pegado a un escáner: un **planificador** descompone el objetivo en intenciones, los **workers** las ejecutan con herramientas reales (Kali, Bash, HTTP) y todo se escribe en **dos grafos enlazados**: el de activos (qué existe: dominios, subdominios, IP, servicios, endpoints) y el de exploración de cada tarea (qué se intentó, qué produjo y por qué). Cada hallazgo puede llevar pegada la petición y respuesta HTTP exactas que lo prueban.

```text
Objetivo ──► planificador ──► intenciones ──► workers con herramientas reales
                ▲                                    │
                │                                    ▼
        grafo de exploración ◄── hechos/hallazgos ── grafo de activos
                                     │
                          hallazgo + tráfico que lo prueba
```

## Lo que lo distingue

- **Evidencia, no charla:** proxy MITM grabador y extensión de navegador capturan el tráfico real; un hallazgo solo pasa a «verificado» con prueba y citas literales de la respuesta. Incluye retest automático de vulnerabilidades e informes exportables.
- **Autonomía con frenos:** aprobaciones humanas por llamada a herramienta (reglas por texto, regex o prefijo argv), puertas de alcance y de objetivo, presupuestos de tokens y turnos, gobernador de ruido contra el objetivo y encuadre anti prompt-injection sobre la salida de las herramientas.
- **Independiente del modelo:** un solo binario Go con la UI embebida, PostgreSQL, y tu endpoint Anthropic/OpenAI-compatible o un **Ollama local**. Rotación multi-proveedor de workers.
- **Seguridad propia:** secretos cifrados en reposo con AES-256-GCM, token de instalación de un solo uso, UI en 127.0.0.1 por defecto, límite de intentos de login y releases con SHA-256, SBOM y atestaciones de procedencia.

## Arranque rápido

Requiere Docker. Ojo al detalle que avisa el propio proyecto: hay que construir también las imágenes `artex-worker` y `artex-egress-proxy`, o la primera tarea falla.

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env   # POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN y, si quieres, clave LLM
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
# Panel en http://localhost:8787 ; token inicial: docker compose logs artex | grep "Setup token"
```

En Docker Desktop (Windows/macOS) hay que añadir el overlay `docker-compose.desktop.yml` para que el aislamiento de agentes se mantenga. También hay imágenes multi-arch en `ghcr.io/baarai/artex`.

## Reglas de seguridad, sin excepciones

ARTEX **ataca de verdad** con herramientas reales y agentes autónomos. Por tanto:

- Solo contra sistemas propios o con **autorización explícita y por escrito**; bug bounty solo dentro del alcance y reglas publicados del programa. Sin permiso, es delito.
- Empieza en laboratorio aislado, con el alcance bien acotado, aprobaciones humanas activas y presupuestos bajos; el modo turbo aprueba solo, déjalo para cuando domines la herramienta.
- La extensión de captura puede grabar sesiones y credenciales: captura solo la pestaña objetivo y para al terminar.
- El navegador compartido tiene limitaciones conocidas de sandbox en Linux que el propio README detalla: abre solo páginas que puedas exponer al contenedor.

## Encaje en tu laboratorio

Encaja como pentester autónomo autoalojado junto a Shannon (caja blanca sobre código) y HexStrike (MCP de herramientas): ARTEX aporta el bucle planificador/workers con grafos y evidencia ligada al tráfico, y puede correr con Ollama local sin mandar datos fuera. Licencia AGPL-3.0: si lo modificas y lo ofreces por red, debes publicar el código completo.
