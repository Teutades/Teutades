# Universal GPU Unlock: desbloquear los Tensor Cores de tu RTX sin flashear la VBIOS

> Guía en castellano de [BrightRaider/universal-gpu-unlock](https://github.com/BrightRaider/universal-gpu-unlock) (fork: [Teutades/universal-gpu-unlock](https://github.com/Teutades/universal-gpu-unlock)). Licencia GPL-2.0. Verificado en GitHub el 29/12/2026: 208 estrellas, 25 forks, creado el 30/10/2026, activo el mismo día, última versión v3.0.3 (29/12/2026). Proyecto joven y de un solo autor principal: tratarlo como experimental.

## Qué es

NVIDIA limita por firmware la acumulación FP16/BF16→FP32 de los Tensor Cores en las GeForce RTX 20, 30 y 40 (Turing, Ampere y Ada). Universal GPU Unlock levanta ese límite **antes de que arranque Windows**, desde UEFI y solo en RAM: no flashea la VBIOS y un apagado en frío devuelve la tarjeta a su estado de fábrica.

```text
Encendido ──► UEFI: desbloqueo en RAM ──► Windows + driver oficial ──► IA a plena velocidad
Apagado en frío ──► todo vuelve a fábrica
```

En la v3 es una aplicación normal de Windows: un botón, reiniciar, y cada arranque desbloquea solo, sin USB. Sobrevive a la suspensión S3 en RTX 30/40 y puede mantener Secure Boot.

## Lo verificado frente a lo que dice el reel

La publicación de Facebook (28/12/2026) afirma: v3 mucho más fácil, sin USB ni flasheo, sobrevive a la suspensión, Secure Boot activo y mejora real en ComfyUI y en el procesado de prompts de LLM, sin cambio en juegos ni en chat.

Verificado en el repositorio:

- **Existe y es el original**: BrightRaider/universal-gpu-unlock, GPL-2.0, con documentación técnica y versiones frecuentes. No es un clon.
- **Sin flasheo**: correcto según el diseño; el desbloqueo vive en RAM y se pierde al apagar en frío.
- **Secure Boot**: posible, pero puede exigir inscribir un certificado propio en la base `db` de la BIOS. Hay que **añadir**, nunca borrar las claves de Microsoft/OEM.
- **Ganancias**: las cifras del proyecto (FLUX +64 % en RTX 4090, ComfyUI ~45 % en RTX 3060) son medidas del autor y de usuarios en issues, no benchmarks independientes. La mejora es solo en cargas de IA con acumulación FP16/BF16→FP32; juegos y DLSS no cambian.
- **Chat igual**: coherente; la generación token a token suele estar limitada por memoria, el prefill es lo que acelera.

## Riesgos, en claro

- **Arranque**: toca la cadena UEFI. Un fallo puede dejar pantalla negra o Error 43; conviene saber entrar en la BIOS y deshacer la entrada de arranque antes de instalarlo.
- **Anticheat y garantía**: Secure Boot puede seguir activo, pero ningún anticheat garantiza compatibilidad futura, y modificar el comportamiento de la tarjeta puede afectar a la garantía según el fabricante.
- **Consumo y calor**: a plena velocidad la tarjeta consume y calienta más; vigilar temperaturas y límite de potencia.
- **Confianza**: proyecto de dos meses, binarios precompilados. Revisar el código, verificar hashes de la release y no ejecutarlo en la máquina de producción sin probarlo antes en laboratorio.

## Encaje con mi stack

- Mi IA local corre en CPU en la VM web, sin GPU: aquí no aplica.
- Sí encaja en un puesto Windows con RTX 20/30/40 para ComfyUI, SDXL o LLM locales, y como material docente de cómo el firmware limita el hardware que ya has pagado.
- Para Linux el desbloqueo UEFI también actúa antes del sistema, pero la herramienta de instalación es de Windows; en Linux puro valorar las alternativas DKMS citadas por la comunidad.

## Arranque rápido (resumen)

1. Descargar la release v3 de GitHub y verificar su hash.
2. Ejecutar la aplicación y pulsar el desbloqueo; reiniciar una vez.
3. Comprobar con su herramienta de verificación que la tasa tensorial es la plena.
4. Para deshacer: quitar la entrada de arranque instalada y apagar en frío.

Guía mantenida por gitmaster. Fork clasificado en IA local/GPU, con Actions desactivado.
