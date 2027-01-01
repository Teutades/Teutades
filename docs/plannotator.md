# Plannotator: anotar el plan del agente antes de que escriba código

Guía en castellano de gitmaster, verificada el 1/1/2027.

- Original: [backnotprop/plannotator](https://github.com/backnotprop/plannotator)
- Fork clasificado: pendiente de la siguiente tanda lenta; GitHub aplicó su
  límite secundario de creación durante la noche y no se reintentó.
- Licencia: doble Apache-2.0 o MIT, a elección.
- Última versión verificada: v0.29.64, del 31/12/2026.

## Qué afirma el reel

Que Plannotator es un espacio de revisión interactivo para mantener a la
persona al mando de los agentes de código: dar forma visualmente a los planes
de implementación, anotar los cambios propuestos y enviar retroalimentación
estructurada al agente con un clic, antes de dejarle escribir código.

## Qué está verificado

El original es backnotprop/plannotator, creado el 28/12/2025, con 17.944
estrellas y 1.342 forks al verificarlo, activo el 31/12/2026. Es una
superficie de revisión local en el navegador para agentes de código: Claude
Code, Codex, Copilot CLI, Gemini CLI, OpenCode, Kiro, Droid, Amp, DeepSeek
Harness, ZCode y Pi, además de bandeja de decisiones para asistentes
personales como Hermes y OpenClaw.

Se enchufa al agente mediante plugins, *hooks* y comandos. Cuando el agente
propone un plan, una decisión o un artefacto HTML, o termina de trabajar, se
abre la interfaz en el navegador: anotas por párrafos o líneas, apruebas o
devuelves, y la respuesta vuelve a la misma sesión como siguiente turno. La
revisión de código cubre cambios locales y PR de GitHub o MR de GitLab, con
Git, GitButler, Jujutsu y Perforce. También anota Markdown, HTML renderizado
y sitios locales en vivo, y trae una bandeja de decisiones para trabajo
multiagente sin mantener sesiones abiertas esperando.

El proyecto declara sin telemetría ni analítica: planes, diferencias,
anotaciones, borradores, historial y configuración quedan en local por
defecto, en `~/.plannotator`. Cada binario publicado lleva SHA256 y
atestaciones SLSA de procedencia, y el instalador puede verificarlas.

## Matices que el reel no cuenta

- **Local no significa sin red.** Cada superficie comprueba en GitHub si hay
  versión nueva al cargar, el instalador descarga el binario de GitHub
  Releases y puede contactar con npm, y anotar una URL puede pasar por Jina
  Reader. Compartir por enlace sube el contenido cifrado y caduca a los 7
  días; quien tenga el enlace completo puede leerlo. Workspaces, el producto
  alojado para equipos, ya no es el modelo local.
- **La IA integrada es opcional y hay que acotarla.** Preguntar a la IA sobre
  lo revisado o lanzar revisiones automáticas manda ese contenido al modelo
  configurado; `PLANNOTATOR_AI=disabled` lo apaga, y compartir se apaga con
  `PLANNOTATOR_SHARE=disabled`.
- **En remoto escucha en todas las interfaces sin login.** Con SSH o
  contenedor usa puerto fijo y cualquiera que alcance ese puerto puede
  usarlo: solo túnel SSH o red de confianza, nunca expuesto tal cual.
- **Instalar escribe en la configuración de tus agentes**: *hooks*, skills y
  comandos por agente detectado. La opción `--minimal` instala solo el
  binario. Revisar qué toca antes de la instalación completa, como con
  cualquier plugin.
- Proyecto de un año con 302 versiones publicadas: ritmo muy rápido, espera
  cambios frecuentes entre versiones. Fijar versión con `--version` si se
  quiere estabilidad.

## Instalación

macOS, Linux o WSL:

```bash
curl -fsSL https://plannotator.ai/install.sh | bash
# solo el binario, sin tocar la configuración de los agentes:
curl -fsSL https://plannotator.ai/install.sh | bash -s -- --minimal
```

En Windows, PowerShell con el instalador `.ps1` oficial. Después queda un
paso por agente: en Claude Code, añadir el marketplace e instalar el plugin;
en OpenCode, declarar el plugin en `opencode.json`; en Codex y Gemini CLI la
revisión de planes queda automática vía *hooks*.

Uso típico: `/plannotator-annotate README.md` anota un fichero,
`/plannotator-review` revisa los cambios sin confirmar y
`/plannotator-last` anota la última respuesta del agente. El modo plan no
necesita comando: al proponer el agente un plan, la revisión se abre sola.

## Riesgos y límites

- Es una superficie de aprobación: aprobar un plan autoriza al agente a
  ejecutarlo. Anotar no sustituye leer; un clic distraído en aprobar es una
  orden real.
- Los planes y diferencias pueden contener secretos o datos de clientes: no
  compartir por enlace sin pensar, y desactivar compartir e IA integrada en
  equipos de alumnado o producción.
- Descargar solo de las releases oficiales y verificar SHA256 o la
  atestación SLSA con `--verify-attestation` antes de fiar el binario.
- No es un agente ni un modelo: no escribe código, vigila y devuelve
  decisiones. La cuota que consume es la del agente conectado.

## Encaje

De lleno con el taller de agentes: es la capa de revisión humana que falta
entre Herdr —donde los agentes viven—, Agent HUD o Coucou —donde se aprueba—
y el código: aquí se anota el plan y la diferencia con contexto, no solo se
pulsa permitir o denegar. Para docencia, ejemplo claro de aprobación humana
con retroalimentación estructurada. Para la arquitectura local, encaja como
revisión previa antes de que un agente toque SuiteCRM, n8n o la web, con
compartir e IA integrada apagados si el material es sensible.
