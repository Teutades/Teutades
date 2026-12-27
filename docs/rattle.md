# Rattle — guía en castellano

> Fork clasificado: [Teutades/rattle](https://github.com/Teutades/rattle) ·
> Original: [anthropics/rattle](https://github.com/anthropics/rattle) ·
> Guía mantenida por gitmaster. El interior del fork no se toca, para no romper
> su sincronización con el original.

## Qué es

Rattle es un **lenguaje de programación tipo Rust con tipos dependientes y
contratos `requires`/`ensures` demostrados formalmente** en AnTT hasta los
bytes x86-64 de Linux. Publicado por Anthropic el 17/12/2026 como *research
preview* (Apache 2.0), incluye el compilador, AnTT, un modelo formal de
x86/Linux y dos Agent Skills para trabajar con agentes de IA.

La idea: escribes el contrato de lo que tu código debe cumplir y el sistema lo
demuestra hasta el binario, en vez de confiar solo en tests.

## Lo verificado frente a lo que afirma el reel

Verificado en el proyecto:

- Apache 2.0, research preview **sin mantenimiento ni contribuciones**, sin
  auditoría de seguridad y **no apto para producción**.
- Solo **x86-64 Linux sin glibc**; frontend sin verificar y agujeros conocidos.
- La prueba cubre **solo lo que el contrato dice**: un contrato débil demuestra
  poco, aunque la demostración sea perfecta.

Objetivos de diseño, no mediciones finales: builds debug 10× más rápidas que
Rust e incrementales por debajo de 100 ms; un zlib verificado ~1,5× libdeflate
en un benchmark preliminar de la propia Anthropic.

Afirmación del reel **sin verificar** en el repositorio: un motor 3D «Bob» de
~1 MB y 265× Blender con una décima parte de texto. Hasta confirmarlo en el
repo o en una fuente de Anthropic, trátalo como reclamo del vídeo, no como dato.

## Uso y límites

Pensado para experimentar con verificación formal asistida por agentes en
x86-64 Linux: clona el original, sigue su README y prueba los ejemplos con las
Agent Skills incluidas. No lo uses en producción ni como garantía de seguridad
de un sistema real: sin auditoría, con agujeros conocidos y prueba limitada al
contrato escrito. Su valor hoy es de laboratorio y aprendizaje: cómo se diseña
un lenguaje donde el agente escribe y el demostrador comprueba.
