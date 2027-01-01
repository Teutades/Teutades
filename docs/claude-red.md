# Claude-Red: habilidades de seguridad ofensiva para Claude

Guía en castellano de gitmaster, verificada el 1/1/2027.

- Original: [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red)
- Fork clasificado: [Teutades/Claude-Red](https://github.com/Teutades/Claude-Red)
  — ya existía, con descripción y topics en castellano y Actions apagado;
  verificado idéntico al original en `main` el 1/1/2027.
- Licencia: MIT
- Última versión verificada: v0.3.0, del 30/8/2026; último push del original
  el 17/11/2026.

## Qué afirma el reel

Que alguien ha publicado un repositorio gratuito lleno de habilidades de
seguridad ofensiva para Claude, llamado Claude Red, capaz de ayudar a probar
vulnerabilidades como la inyección SQL con comprobaciones parecidas a las de
equipos profesionales, y que ya supera las ocho mil estrellas.

## Qué está verificado

El original es SnailSploit/Claude-Red, creado el 4/3/2026, con 13.764
estrellas y 2.007 forks al verificarlo hoy: la cifra del reel se ha quedado
corta. Es una biblioteca de ficheros `SKILL.md` para el sistema de skills de
Claude: cada skill carga bajo demanda, cuando la conversación toca su tema,
una metodología estructurada por superficie de ataque. El distintivo del
README anuncia 78 skills en 23 categorías; en el árbol verificado hay 79
ficheros `SKILL.md` repartidos en 23 carpetas: web (16), inalámbrico (14),
infraestructura (7), desarrollo de exploits (6), fuzzing (4),
postexplotación (3) y el resto entre Active Directory, API, autenticación,
CI/CD, contenedores, criptografía, forense, escalada de privilegios,
reconocimiento, ingeniería social, cadena de suministro, utilidades, IA,
nube, IoT, móvil y red. La hoja de ruta apunta a unas 130 skills.

## Matices que el reel no cuenta

- **No es un escáner ni un pentester autónomo.** Son instrucciones en
  Markdown que orientan al modelo; no ejecutan pruebas por sí solas ni
  garantizan que lo que Claude proponga sea correcto, actual o seguro de
  lanzar contra un sistema real. La calidad depende del modelo, del contexto
  y de la revisión humana.
- **«Gratis» es el repositorio, no el uso.** La licencia MIT cubre el texto
  de las skills; usarlas con Claude en la nube cuesta la suscripción o la API
  que corresponda, y el contenido de la sesión viaja a ese proveedor.
- **La licencia no autoriza el objetivo.** MIT permite usar y redistribuir el
  código; atacar un sistema exige autorización de su propietario, alcance
  escrito en un encargo, reglas de un programa de recompensas o laboratorio
  propio. El README cita casos de uso autorizados, pero no trae un aviso
  legal dedicado.
- **Skills son instrucciones con los permisos de tu agente.** Antes de
  instalar la biblioteca entera, leer qué se carga: una skill puede pedir
  ejecutar comandos, y el instalador `install.sh` escribe en tu carpeta de
  skills. Instalar por categoría reduce superficie y contexto.
- **Contenido ofensivo de doble uso.** Hay metodología de evasión de EDR,
  shellcode y abuso de Active Directory: material legítimo para red team y
  formación, y exactamente el que no debe apuntarse a sistemas ajenos ni
  dejarse suelto en equipos de alumnado sin laboratorio aislado.

## Instalación

Sistema de skills de Claude, biblioteca completa:

```sh
git clone https://github.com/SnailSploit/Claude-Red ~/.claude/skills/claude-red
```

Solo algunas categorías, con checkout disperso:

```sh
git clone --filter=blob:none --sparse https://github.com/SnailSploit/Claude-Red
cd Claude-Red && git sparse-checkout set Skills/web Skills/active-directory
```

O con el instalador del repositorio, leyéndolo antes de ejecutarlo:
`./install.sh`, con `--target` para destino y `--category` para una sola
categoría. En Claude Code también se puede cargar una skill suelta como
fichero de sistema, y en Claude.ai pegar su contenido en un proyecto.

## Riesgos y límites

- Solo sistemas propios, laboratorio aislado o encargo con autorización
  escrita y alcance definido; nada de probar credenciales o payloads contra
  terceros.
- Revisar cada comando que el agente proponga antes de ejecutarlo, con
  permisos mínimos y sin credenciales de producción en la sesión.
- No pegar en la nube datos de clientes, capturas con secretos ni resultados
  de un encargo real sin valorar qué sale de casa.
- El repositorio no documenta cómo se validan las skills: contrastar la
  metodología contra fuentes primarias y la documentación de cada
  herramienta antes de fiar un informe a ella.

## Encaje

Material de laboratorio de primera para ciberseguridad y red team: una
metodología por superficie que el agente carga solo cuando toca, útil para
preparar ejercicios, CTF y guiones de práctica con alumnado en red aislada y
objetivos desechables, y como contraste frente a Decepticon y tu arquitectura
con aprobación humana. Para producción o clientes, solo dentro de un encargo
autorizado y con la persona operadora revisando cada paso; la skill orienta,
no firma el informe.
