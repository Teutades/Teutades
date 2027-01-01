# App Privacy Policy Generator: políticas de privacidad y términos para tus apps

Guía en castellano a partir de un reel de GitHub Projects del 20/10/2026. Autoría de la guía: gitmaster.

## Qué afirma el reel

Una aplicación web gratuita y de código abierto para generar políticas de privacidad y términos y condiciones para aplicaciones Android, iOS, KaiOS y web.

## Lo verificado

- El proyecto original es [nisrulz/app-privacy-policy-generator](https://github.com/nisrulz/app-privacy-policy-generator), creado el 21/2/2017, con licencia **AGPL-3.0** y 5.042 estrellas y 501 forks al verificarlo el 1/1/2027. Último push del original: 17/12/2026, con la versión **6.0.0** publicada ese mismo día.
- Es un asistente web de 9 pasos: eliges plataforma (Android, iOS, KaiOS, web o combinaciones), declaras qué datos recoge la aplicación y qué servicios de terceros usa, y genera la política de privacidad o los términos y condiciones adaptados a esas respuestas.
- Tres estilos de texto: **Simple**, **No Tracking** (sin rastreo; salta los pasos de datos y servicios) y **GDPR** (pensado para el Reglamento General de Protección de Datos europeo).
- Permite ajustar la edad de consentimiento, la divulgación de uso de IA, el rastreo de ubicación y los campos de datos personales identificables.
- El resultado se exporta como vista previa, **HTML** o **Markdown**, para copiarlo o descargarlo y publicarlo donde la tienda o la web lo pidan. Funciona también sin conexión como PWA.
- Según su documentación de seguridad, el generador corre en el navegador: las respuestas del asistente no se envían a un servidor y las guardadas caducan a las 24 horas.
- La versión alojada oficial está en `app-privacy-policy-generator.nisrulz.com`. Para ejecutarlo en local desde el código hace falta Go (el `go.mod` actual pide Go 1.27.3) y los objetivos `make format`, `make check` y `make serve`.
- El proyecto acepta solo correcciones de errores; las funciones nuevas se proponen antes por incidencia. Es mantenimiento sostenible declarado, no abandono: la 6.0.0 es de diciembre de 2026.

## Límites que el reel no cuenta

- **Solo genera en inglés y alemán.** En el árbol del repositorio hay dos locales, `en.json` y `de.json`: no hay castellano. Para una app dirigida a España tendrás que traducir el documento generado y adaptarlo, no basta con pegarlo tal cual.
- **Es una plantilla, no un abogado.** El propio proyecto dice que el resultado son plantillas y que deben revisarse para tu aplicación y tu jurisdicción. La opción «GDPR» no garantiza cumplir el RGPD ni la LOPDGDD española: faltan por comprobar, según el caso, responsable y encargado del tratamiento, bases jurídicas, plazos de conservación, derechos y cómo ejercerlos, transferencias internacionales, cookies y consentimiento, y la información específica que exijan Google Play (Data Safety) y Apple (etiquetas de privacidad), que deben coincidir con lo que la política declara.
- **El generador no sabe lo que tu app hace de verdad.** Solo escribe lo que tú declaras en el asistente. Si un SDK de analítica, publicidad o errores recoge datos y no lo marcas, la política saldrá incompleta aunque se vea profesional. Antes de generar, inventario real de SDK y permisos; después, contraste con las fichas de las tiendas.
- **Edad de consentimiento y menores:** el asistente valida edades entre 13 y 18, pero la edad aplicable y las obligaciones con menores dependen del país y del tipo de servicio; en España no lo dejes al valor por defecto sin comprobarlo.
- **Divulgación de IA:** marcar la casilla no sustituye las obligaciones de transparencia que puedan aplicar a tu caso concreto; es un párrafo en la política, no el cumplimiento entero.

## Riesgos y licencia

La aplicación es AGPL-3.0: puedes usarla, estudiarla y modificarla, pero si ofreces una versión modificada a terceros por red, debes publicar su código fuente bajo la misma licencia. Usar la web oficial para generar tu documento no te impone esa obligación sobre tu app; autoalojar una copia modificada como servicio, sí. El documento generado es tuyo para publicar, pero su exactitud legal es tu responsabilidad.

En privacidad, el diseño es bueno: respuestas en el navegador y sin subida al servidor según su documentación. Aun así, si vas a introducir datos de una empresa cliente, la vía prudente es ejecutarlo en local o en tu propio servidor, como con cualquier herramienta que toca información de terceros.

## Encaje

Encaja muy bien como punto de partida para apps y webs de alumnado y de comercio de proximidad: borrador estructurado en minutos, exportable a HTML o Markdown para publicar en Sistemas127 o en la web del negocio, y ejemplo docente perfecto de la diferencia entre «tener una política» y «cumplir la normativa». Para producción en España: generar, traducir, adaptar a RGPD/LOPDGDD y a las fichas de las tiendas, y revisión legal si la app trata datos sensibles, de menores o a gran escala.
