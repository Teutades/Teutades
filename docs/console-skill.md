# Console Skill: portar tus juegos de PS2 a PC con Claude

Guía en castellano de [console-skill](https://github.com/Teutades/console-skill), fork de [Jakeschincariol/console-skill](https://github.com/Jakeschincariol/console-skill).

## Qué es

Un paquete de **11 skills para Claude** que dividen el trabajo de portar un juego de PlayStation 2 que ya posees a un programa nativo de PC: ingeniería inversa, backend, gráficos, sonido, física, partidas guardadas, mandos, mods, niveles, pruebas y empaquetado para jugar en otros dispositivos.

No es un emulador. El trabajo pesado lo hace **PS2Recomp**, un recompilador estático abierto que traduce el código MIPS del juego a C++ y lo compila como programa nativo. Las skills guían ese proceso por fases y dejan memoria del proyecto para poder parar y retomar.

## Lo verificado frente a lo afirmado

Verificado en GitHub el 31/12/2026: repositorio creado el 22/10/2026, licencia **MIT**, 608 estrellas y 104 forks en el original, herramientas en Python de biblioteca estándar y método adaptado de la skill anterior `hkmodd/ps2-recomp-Agent-SKILL`, también MIT. PS2Recomp es un proyecto separado, con su propia licencia.

Lo que el reel promete hay que matizarlo: no es «pasar el juego y jugar». El propio proyecto avisa de que PS2Recomp es experimental, muchos juegos aún no arrancan, el código gráfico y de unidades vectoriales va lento y partes grandes de la consola siguen como stubs. Un primer arranque puede llevar días y un juego completo, semanas. Los mods descritos en lenguaje natural son código que se añade sin tocar los ficheros originales, pero también dependen de que el port funcione.

## Requisitos e instalación

- Un disco de PS2 **que poseas**, volcado en tu propio ordenador. Nada de ISOs descargadas ni BIOS: el proyecto lo prohíbe expresamente y PS2Recomp no necesita BIOS.
- Claude Code, Python 3.8 o superior y PS2Recomp clonado y compilado (CMake 3.20+ y compilador C++20).
- Instalación como plugin en Claude Code:

```text
/plugin marketplace add Jakeschincariol/console-skill
/plugin install console-skill@console-skill
```

O clonando el repositorio y copiando las skills. Antes de instalar, lee los `SKILL.md`: una skill son instrucciones y a veces scripts que el agente seguirá con tus permisos.

## Riesgos y límites

- **Legal:** solo juegos propios desde tu disco. Nada del juego debe entrar en un repositorio ni en un mod que compartas; el empaquetado está pensado para no incluir ficheros del juego. PlayStation y PS2 son marcas de Sony; el proyecto no está afiliado a Sony.
- **Técnico:** proyecto joven y experimental, sin garantía de port jugable. Reserva una carpeta desechable por juego y no trabajes sobre tu única copia del volcado.
- **Seguridad:** revisa scripts e instalador antes de dárselos a un agente, y no ejecutes skills de resubidas no oficiales.

## Encaje

Como ejemplo docente de ingeniería inversa asistida por IA y de recompilación estática frente a emulación encaja muy bien, y la disciplina de «solo tu disco» es la correcta. Para jugar hoy a PS2 en el PC no es la vía: esto es un proyecto de portado largo, no un emulador listo. En laboratorio, con un juego propio y tiempo, es material excelente para entender por qué funciona.

*Autoría de la guía: gitmaster.*
