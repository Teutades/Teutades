# GleamOS — escritorio Linux ligero estilo cristal líquido

Fork: https://github.com/Teutades/gleam-os · Original: https://github.com/Spidermonkey1234/gleam-os

## Qué es
Escritorio Linux sobre Debian 13 (Trixie) y Wayland nativo, shell Cutefish con estética «liquid glass» tipo macOS y atajos tipo Windows. Capas de compatibilidad bajo demanda: Wine para .EXE/.MSI, Waydroid para .APK, Darling en vista previa para .DMG, Flatpak/APT/AppImage para Linux.

## Verificado (29/12/2026)
- Repositorio creado el 19/12/2026: proyecto de 10 días. 667 estrellas, 67 forks, 36 issues abiertas, MIT, activo a diario, releases muy seguidas (v1.2.3 el 26/12 a v1.2.7 el 29/12 según prensa).
- Base Debian 13 + Wayland + Cutefish confirmada por terceros que lo probaron en VM.
- ISO amd64 de unos 1,85 GB, modo live desde USB e instalador.
- Integración en Sistemas127: zona privada /gleamos solo webmaster con esta ficha; no se ejecuta en la VM web.

## Afirmado por el proyecto/reel, no verificado de forma independiente
- 350 MB de RAM en reposo y «12x más ligero que Windows 11»: medición del propio proyecto en VM de 2 GB.
- «0 MB en reposo» de las capas: dormidas hasta abrir una app; al abrirla consumen lo suyo.
- Doble clic y funciona todo: Wine/Waydroid/Darling tienen límites conocidos; Darling es experimental y macOS es vista previa.
- Actualizador OTA con SHA-256 + Ed25519 y vuelta atrás: declarado, sin auditoría independiente.

## Riesgos
- Distribución de 10 días, equipo pequeño, sin años de campo: no para producción ni datos importantes.
- ISO y actualizaciones desde GitHub de un autor nuevo: verificar hash/firma y probar primero en VM o equipo de laboratorio desechable.
- Ejecutar .EXE/.APK de cualquier origen con doble clic amplía la superficie de malware.
- Marca e iconos tipo macOS/Windows: posible fricción de propiedad intelectual a futuro.

## Encaje
Interesante para revivir portátiles viejos del laboratorio y para alumnado que viene de Windows. En Sistemas127 queda como ficha privada webmaster; la prueba real, en VM separada o equipo viejo, nunca en la VM web.
