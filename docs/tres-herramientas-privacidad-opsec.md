# Tres herramientas de privacidad y OPSEC

Guía en castellano a partir de un reel de @ohmyh4ck con tres proyectos de código abierto para proteger datos, ubicación y conexiones.

```text
Te quitan el portátil ──► USBKill ──► apagado inmediato + disco cifrado
Te cuelan un rastreador ► AirGuard ─► aviso, mapa y pitido para encontrarlo
Una app espía su red ───► Vopono ───► burbuja de red con VPN solo para ella
```

## 1. USBKill: botón del pánico por USB

- Original: [hephaest0s/usbkill](https://github.com/hephaest0s/usbkill).
- Qué hace: vigila los puertos USB en Linux y, si cambia el dispositivo esperado —por ejemplo, retiras tu USB—, apaga el ordenador al instante. Es un interruptor antiforense pensado para portátiles con disco cifrado: apagado, el cifrado vuelve a proteger los datos.
- Uso orientativo: clonar el repositorio, configurar qué cambio dispara la acción y probarlo primero con una acción inocua antes del apagado real.

Avisos: un apagado brusco puede corromper trabajo sin guardar y no protege si el disco no está cifrado o si el atacante ya copió la memoria. Pruébalo en una máquina de laboratorio y define qué pasa con falsos positivos: un hub que se desconecta no debería tumbar una clase.

## 2. AirGuard: detectar rastreadores Bluetooth

- Original: [seemoo-lab/AirGuard](https://github.com/seemoo-lab/AirGuard), Apache-2.0.
- Qué hace: app para Android e iOS que escanea rastreadores Bluetooth cercanos tipo AirTag, SmartTag o Chipolo; si un dispositivo desconocido te acompaña entre lugares, avisa, muestra dónde se detectó y puede hacerlo pitar para localizarlo. El análisis se hace en el propio móvil.
- Uso: instalar desde la tienda o F-Droid según plataforma, conceder permisos de Bluetooth/ubicación que pida el sistema y revisar el historial de detecciones.

Avisos: en un tren o una oficina habrá rastreadores ajenos legítimos; lo relevante es que el mismo dispositivo te siga entre sitios. Si encuentras uno desconocido en tus cosas, no lo destruyas: documenta, aléjate de tu casa y valora avisar a la policía.

## 3. Vopono: VPN por aplicación en Linux

- Original: [jamesmcm/vopono](https://github.com/jamesmcm/vopono), GPL-3.0.
- Qué hace: ejecuta una aplicación dentro de un espacio de nombres de red temporal con su propio túnel VPN (WireGuard u OpenVPN), mientras el resto del sistema sale por la conexión normal. Ejemplo del reel: Firefox saliendo por un servidor VPN de Noruega y todo lo demás como siempre.
- Uso orientativo:

```bash
vopono exec --provider wireguard --server norway firefox
```

La sintaxis exacta depende del proveedor y de cómo importes la configuración; sigue la documentación del proyecto. Comprueba fugas de DNS e IPv6 dentro de la burbuja antes de confiar en ella, y recuerda que una VPN cambia quién ve tu tráfico, no te hace anónimo.

## Encaje en el laboratorio y el aula

Tres lecciones OPSEC muy visuales: seguridad física y cifrado en reposo, privacidad de ubicación frente a rastreadores y segmentación de red por aplicación. En clase se pueden demostrar sin riesgo: USBKill en una VM o portátil de prácticas, AirGuard buscando un rastreador propio y Vopono comparando la IP pública dentro y fuera de la burbuja.

## Estado de los forks

Los forks de `hephaest0s/usbkill`, `seemoo-lab/AirGuard` y `jamesmcm/vopono` quedaron pendientes el 25/12/2026 por el límite secundario de creación de GitHub, anotados para la reanudación nocturna en serie, clasificados en Ciberseguridad/Utilidades con descripción y topics en castellano.
