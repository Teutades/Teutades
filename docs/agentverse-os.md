# AgentVerse OS: tu nube personal de agentes de IA

> Guía en castellano del reel de @gitrepo.es. Original: [agentverse-os/AgentVerse-OS](https://github.com/agentverse-os/AgentVerse-OS), Apache-2.0, en alfa. Fork pendiente por el límite secundario de creación de GitHub del 25/12/2026.

## Qué anuncia

Un sistema operativo de nube personal para un desarrollador y sus agentes: se instala con un comando en un servidor Ubuntu y todo se usa desde el navegador —ordenador, tablet o móvil—, así los agentes siguen trabajando aunque cierres el portátil.

- Cada proyecto vive en su propio contenedor de sistema (Incus con Docker dentro), con red, disco y límites propios: un agente no toca el proyecto vecino.
- Seis motores de agentes en una pantalla: Claude Code, Codex, Gemini CLI, pi, Antigravity CLI y Oh My Pi.
- Tienda de 978 aplicaciones autoalojadas (catálogos Runtipi, Coolify y Umbrel fusionados).
- Nada expuesto a internet: acceso solo por Tailscale, con certificados reales.
- Notificaciones al móvil cuando un agente te necesita, respondiendo desde la propia notificación.
- Piezas probadas de terceros: Coder, Incus, Komodo, Caddy y Tailscale; núcleo propio en Rust y Svelte.

## Cautelas

- **Alfa y monousuario:** sin cuentas de usuario todavía; probarlo en una VM desechable, no en la máquina de producción.
- El instalador toca ZFS, Docker, Incus y Tailscale: leerlo antes de ejecutarlo con sudo, como cualquier `curl | bash`.
- Los agentes con shell dentro de contenedores siguen necesitando permisos acotados y revisión humana.

## Encaje

Es, en esencia, la misma idea de la arquitectura local SuiteCRM + n8n + Ollama + OpenCode llevada a escritorio completo en el navegador. Candidato a probar en una VM del laboratorio y comparar: contenedor por proyecto frente a nuestro modelo de servicios systemd y Docker, y su tienda de apps frente a instalar a mano.
