# Cinco herramientas gratis que sustituyen servicios de pago

> Guía en castellano de las cinco herramientas del reel: fotos, multimedia, sincronización, contraseñas y vídeo, todas de código abierto y autoalojables.

| Herramienta | Sustituye a | Original | Fork |
|---|---|---|---|
| Immich | Google Fotos | [immich-app/immich](https://github.com/immich-app/immich) | [Teutades/immich](https://github.com/Teutades/immich) |
| Jellyfin | Netflix/Plex de pago | [jellyfin/jellyfin](https://github.com/jellyfin/jellyfin) | [Teutades/jellyfin](https://github.com/Teutades/jellyfin) |
| Syncthing | Dropbox/Drive | [syncthing/syncthing](https://github.com/syncthing/syncthing) | [Teutades/syncthing](https://github.com/Teutades/syncthing) |
| KeePassXC | Gestor de contraseñas de pago | [keepassxreboot/keepassxc](https://github.com/keepassxreboot/keepassxc) | pendiente por límite de GitHub |
| HandBrake | Compresores de vídeo de pago | [HandBrake/HandBrake](https://github.com/HandBrake/HandBrake) | pendiente por límite de GitHub |

## Cada una en una frase

- **Immich:** tu propio Google Fotos en casa, con copia automática desde el móvil, álbumes y reconocimiento facial local. Se despliega con Docker Compose; ojo, es copia de seguridad solo si además respaldas el servidor.
- **Jellyfin:** servidor multimedia para tus películas, series y música, con clientes para tele, móvil y web, sin cuentas ni suscripciones.
- **Syncthing:** carpetas iguales en móvil y ordenador, sincronización continua y cifrada entre tus dispositivos, sin pasar por la nube de nadie.
- **KeePassXC:** caja fuerte de contraseñas cifrada en un archivo tuyo, con generador, TOTP y autocompletado en el navegador. La clave maestra es la única llave: no la pierdas.
- **HandBrake:** transcodifica y comprime vídeos enormes con presets sensatos, ideal antes de subir grabaciones de clase o archivarlas.

## Encaje en casa y en el laboratorio

```text
Móvil ──Syncthing──► Ordenador ──► Immich (fotos) · Jellyfin (vídeo)
   │                                     │
   └──── KeePassXC (claves) ──── HandBrake (comprime antes de archivar)
```

En la VM de Sistemas127 encajan como servicios internos tras el proxy, solo LAN/Tailscale, con copia diaria: Immich y Jellyfin para la familia, Syncthing para documentos del curso y KeePassXC como gestor sin nube. Regla de oro: autoalojar no es respaldar; la copia 3-2-1 sigue siendo obligatoria.
