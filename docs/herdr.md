# Herdr: el runtime donde viven tus agentes de código

> Guía en castellano de gitmaster. Proyecto original: [herdrdev/herdr](https://github.com/herdrdev/herdr). Fork clasificado: [Teutades/herdr](https://github.com/Teutades/herdr).

## Qué es

Herdr es un multiplexor de terminal en Rust pensado para agentes de código, no para shells sueltas. Un servidor en segundo plano es dueño de los terminales; tú te conectas con un cliente TUI, te desconectas y los agentes siguen trabajando. Cada panel se marca como trabajando, bloqueado o en reposo, para que no tengas que ir terminal a terminal buscando cuál te está esperando.

```text
tú ──► cliente TUI ──► servidor Herdr ──┬─► Claude Code
                                        ├─► Codex / OpenCode / Grok
                                        ├─► máquinas SSH guardadas
                                        └─► API socket: los agentes se
                                            crean paneles y se hablan
```

No sustituye a tus agentes ni los envuelve: es dueño de los terminales donde corren, igual que tmux, pero sabiendo qué es un agente y en qué estado está.

## Lo que afirma el reel frente a lo verificado

El reel (Pinoyfreecoder, 8/11/2026) dice que Herdr reúne en un solo espacio varios agentes de código —Claude Code, Codex, Cursor, OpenCode, Grok—, con sesiones persistentes aunque cierres el cliente o pierdas SSH, supervisión de estados, varias máquinas locales y SSH en una ventana, comunicación entre agentes, teclado estilo tmux y ratón, y sistema de plugins. Añade que está hecho en Rust, sin Electron, con licencia Apache-2.0.

Verificado el 01/01/2027 en el repositorio original:

- Original [herdrdev/herdr](https://github.com/herdrdev/herdr), creado el 27/03/2026, Rust, licencia **Apache-2.0**, **57.067 estrellas y 4.581 forks** al comprobarlo.
- Última versión estable **v0.9.5** del 14/10/2026, con binarios para Linux y macOS en x86_64 y aarch64 y Windows x86_64. Hay además una build preview del 05/12/2026, marcada como preversión, y el último push fue ese mismo día: proyecto activo, pero la estable tiene ya dos meses y medio.
- El README confirma lo esencial del reel: desconectar sin parar el trabajo, varias máquinas en una ventana, paneles marcados trabajando/bloqueado/en reposo, CLI y API socket para que los agentes creen paneles, se envíen prompts y esperen a que otro quede bloqueado de verdad, teclado y ratón de primera clase, plugins y un solo binario Rust sin Electron.

Matices que el reel no cuenta:

- **Persistente no es inmortal.** Si el servidor o la máquina se reinician, Herdr restaura la disposición guardada y puede reanudar sesiones de agentes compatibles, pero los procesos originales no sobreviven. Lo que sobrevive es cerrar el cliente o perder SSH, no un reinicio.
- **Detectar «bloqueado» es heurística.** Saber si un agente trabaja, espera o está en reposo depende de integraciones y de leer su pantalla; una interfaz nueva o cambiada puede leerse mal y marcar en reposo a un agente que te espera, o al revés.
- **Windows va por detrás.** El propio README enlaza una ruta beta para Windows con protección de endpoint; donde Herdr está en casa es en Linux y macOS.
- **Los plugins ejecutan código tuyo o de terceros** dentro de tu espacio de trabajo. Un plugin del marketplace es código que corre con tus permisos: leerlo antes de instalarlo, como cualquier skill.

## Instalación y uso

La vía oficial es el instalador de herdr.dev, Homebrew, mise o los binarios de las releases. Antes de ejecutar un script descargado, la disciplina de siempre: descargarlo, leerlo y luego ejecutarlo; o bajar el binario de la release oficial y comprobarlo.

```bash
# binario de la release oficial, o brew install herdr / mise use -g herdr
herdr            # arranca donde vive el trabajo
# dentro: lanza tus agentes, parte paneles
# ctrl+b q       # desconecta sin parar nada
herdr            # reconecta y todo sigue donde estaba
```

Para compilar desde el código hace falta Rust: clonar el repositorio y `cargo build --release`.

## Riesgos

- **Es una superficie de orquestación con manos.** La API socket deja que un agente cree paneles, escriba prompts en otros agentes y espere resultados. Eso multiplica tanto la coordinación como el daño de una inyección de instrucciones: un agente engañado por una web o un documento puede poner a trabajar a los demás. Agentes con permisos mínimos, aprobación humana en los bloqueos y nada de credenciales de producción en los paneles.
- **El servidor guarda tus sesiones.** Quien acceda a tu cuenta o a tu socket accede a terminales vivos con agentes ya autenticados. Socket solo local, máquinas SSH con clave y sin exponer el servidor a internet.
- **Varias máquinas, un solo punto de fallo.** Reunir local y SSH en una ventana es cómodo, pero un compromiso del puesto de control alcanza a todas las máquinas guardadas. Separar credenciales por máquina y no guardar la de producción junto a las de laboratorio.
- **Licencia Apache-2.0:** uso comercial permitido, con aviso de licencia y sin garantía. Los agentes que corren dentro conservan sus propias licencias y condiciones; Herdr no te da derechos sobre ellos.

## Encaje

Encaja de lleno con un taller de agentes: varios agentes de código en paralelo en la VM o en el puesto, sesiones que sobreviven a cerrar el portátil o perder SSH, y una sola mirada para ver quién trabaja y quién espera aprobación. Frente a tmux, aporta el estado semántico del agente y la API para que se coordinen; frente a paneles gráficos de aprobación, vive en el terminal y no necesita nube. Para alumnado es buen material de orquestación multiagente con aprobación humana, siempre en laboratorio y con agentes sin credenciales reales. No es motor de IA ni sustituye a la arquitectura determinista con n8n y SuiteCRM: es la sala de máquinas donde los agentes de código viven mientras trabajan.
