# zerolang — agentes que escriben código máquina

Guía en castellano de gitmaster. Fork: [Teutades/zerolang](https://github.com/Teutades/zerolang) · Original: [vercel-labs/zerolang](https://github.com/vercel-labs/zerolang) · Web: https://zerolang.ai

## Qué es

zerolang es un experimento de Vercel Labs (la empresa detrás de Next.js): en vez de que un agente de IA escriba Python, JavaScript o Rust y un compilador lo traduzca, el agente escribe directamente los bytes de código máquina —x86-64, AArch64 o WebAssembly— en hexadecimal. La persona describe qué debe hacer el programa en `intent.md`, en lenguaje natural, y la herramienta `zero` verifica los bytes antes de ejecutarlos. No hay lenguaje fuente, ni compilador, ni ensamblador, ni enlazador en el bucle.

## Lo verificado (29/12/2026)

- Original confirmado: vercel-labs/zerolang, creado el 15/05/2026, **6.139 estrellas y 388 forks**, licencia **Apache-2.0**, activo a diario (push el mismo 29/12).
- Nació en mayo como lenguaje experimental pensado para agentes y **pivotó a mediados de diciembre** al diseño actual de código máquina verificado. La versión v0.20.0 salió el 28/12/2026; hay releases casi diarias.
- La verificación existe: dos decodificadores independientes comparan los límites de instrucción y un verificador estático *fail-closed* rechaza saltos, accesos a memoria o llamadas al sistema no aprobadas. Hay pruebas matemáticas experimentales con solver SMT (`--experimental=prove`).
- Ejemplos pequeños reales: un `yes` de 352 bytes y un servidor HTTP/1.1 de unos 6 KB con llamadas al sistema comprobadas.

## Lo afirmado, con matiz

- «Los lenguajes de programación tienen los días contados» es el titular del reel, no un hecho: el propio proyecto se define como experimento, no estable, y los comandos experimentales pueden cambiar sin aviso.
- Que el humano «no lea ni una línea» es la dirección que propone, no la práctica hoy: se revisa el `intent.md` y los informes de verificación. Sin revisión humana del intent, nadie garantiza que el programa haga lo que se quería.
- Los programas actuales son pequeños y acotados (imágenes limitadas, entradas limitadas en las rutinas hoja). No sustituye hoy a un compilador para software grande.

## Riesgos

- **Ejecutar código máquina escrito por un agente no es sandbox por defecto**: el propio proyecto avisa de que un binario ejecutado directamente en el host no está aislado; lo no confiable va en el invitado aislado. Nunca en producción ni junto a secretos, NAS o cuentas.
- Instalador típico `curl | sh`: descargar, leer y fijar versión con checksums antes de ejecutar.
- Proyecto joven y cambiante: fijar versión exacta si se prueba; no depender de su estabilidad.
- Verificar bytes no es verificar intención: un programa puede pasar la verificación y hacer otra cosa distinta de lo pedido si el intent y las pruebas son flojos.

## Encaje con mi stack

- Pieza de laboratorio y docencia muy interesante: enseña qué hay debajo del compilador y cómo verificar a nivel de instrucción, en la línea de entender por qué funciona algo.
- Con IA local: un modelo pequeño en CPU difícilmente escribirá código máquina fiable hoy; encaja mejor como experimento con agentes potentes y objetivos desechables, en VM o contenedor aislado, nunca en la VM web.
- Para el aula: ejemplo perfecto de la profecía «del texto al sistema»: el humano define intención y criterio, el agente implementa y la máquina verifica.

## Cómo probarlo con seguridad

1. VM o contenedor desechable sin credenciales ni red sensible.
2. Descargar el binario de la release fijada, comprobar `CHECKSUMS.txt`, no ejecutar el instalador a ciegas.
3. Empezar por los ejemplos del repo y leer el `intent.md` antes de ejecutar nada.
4. Ejecutar solo en el invitado aislado y revisar el informe de verificación.

Autoría de esta guía: gitmaster. Sin datos personales ni secretos.
