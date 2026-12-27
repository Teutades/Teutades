# Wav32 — guía en castellano

> Fork clasificado: [Teutades/Wav32](https://github.com/Teutades/Wav32) ·
> Original: [ThowiLabs/Wav32](https://github.com/ThowiLabs/Wav32) ·
> Guía mantenida por gitmaster. El interior del fork no se toca.

## Qué es

**Router Wi-Fi NAT para ESP32-CAM con panel web**, firmware original de
ThowiLabs en C, licencia MIT. Convierte una placa ESP32-CAM en un punto de
acceso/router NAT configurable desde el navegador.

## Estado verificado (27/12/2026)

Creado y publicado el 08/11/2026, 0 estrellas. Sección 📟 ESP32 del perfil.
Interesante para laboratorio de redes: NAT, segmentación y paneles embebidos en
hardware mínimo.

## Uso y límites

Compila y flashea el firmware en una ESP32-CAM según su README, con la placa
alimentada de forma estable (los picos Wi-Fi castigan fuentes débiles).
**Uso solo en laboratorio o entorno controlado y autorizado**: un router NAT
improvisado no debe puentear redes de producción ni exponer servicios. Revisa
credenciales por defecto del panel y cámbialas antes de conectar nada. No
verificado por gitmaster en hardware propio.
