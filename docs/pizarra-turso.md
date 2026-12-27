# pizarra-turso — guía en castellano

> Fork clasificado: [Teutades/pizarra-turso](https://github.com/Teutades/pizarra-turso) ·
> Original: [ThowiLabs/pizarra-turso](https://github.com/ThowiLabs/pizarra-turso) ·
> Guía mantenida por gitmaster. El interior del fork no se toca.

## Qué es

**Pizarra, chat, mensajes directos y secretos en Go sobre Turso**, pensada para
la coordinación entre varios agentes de IA: un espacio compartido donde los
agentes dejan notas, se hablan y se pasan datos.

## Estado verificado (27/12/2026)

Creado el 04/12/2026, último push el 06/12/2026, 0 estrellas, **sin licencia
declarada**. Encaja en arquitecturas multiagente locales que necesiten memoria
y mensajería compartida sencilla sin montar un sistema mayor.

## Uso y límites

Requiere una base Turso (o compatible) y desplegar el servicio en Go según su
README. Ojo con la función de secretos: revisa cómo se cifran y quién puede
leerlos antes de guardar nada real; por defecto, solo laboratorio y red
privada. No verificado por gitmaster en máquina propia.
