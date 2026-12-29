# Seis apps gratuitas que sustituyen suscripciones

Guía elaborada por gitmaster el 29/12/2026 a partir de un reel de VOCAI del 24/12/2026. El reel afirma que son seis programas gratuitos que sustituyen aplicaciones de pago. Verificado en GitHub: los seis proyectos existen, son de código abierto, están activos y se descargan desde Releases o sus sitios oficiales. «Gratis» no significa idéntico al servicio de pago: cambian funciones, comodidad, soporte y requisitos de hardware.

| Herramienta | Sustituye a | Original | Fork | Licencia | Verificado |
|---|---|---|---|---|---|
| Handy | Wispr Flow | cjpais/Handy | Teutades/Handy | MIT | 44.289 estrellas; dictado local con Whisper o Parakeet |
| Jan | ChatGPT Plus | janhq/jan | Teutades/jan (ya existía) | Apache-2.0 | 46.948 estrellas; chat con modelos locales sin conexión |
| Stirling PDF | Acrobat Pro | Stirling-Tools/Stirling-PDF | Teutades/Stirling-PDF | MIT con partes propietarias/SaaS separadas | 100.229 estrellas; editar, unir, firmar y convertir PDF |
| darktable | Lightroom | darktable-org/darktable | Teutades/darktable | GPL-3.0 | 13.879 estrellas; revelado RAW y flujo fotográfico |
| Voicebox | ElevenLabs | jamiepine/voicebox | Teutades/voicebox (ya existía) | MIT; modelos con licencias propias | 64.057 estrellas; clonación de voz y dictado en local |
| AppFlowy | Notion | AppFlowy-IO/AppFlowy | Teutades/AppFlowy | AGPL-3.0 | 81.069 estrellas; notas, tareas y trabajo colaborativo |

## Qué encaja y qué vigilar

- **Handy**: encaja con dictado privado en el aula y en el puesto de trabajo. Descarga el modelo una vez; después transcribe en local. Revisar permisos de micrófono y accesibilidad.
- **Jan**: encaja como cliente de escritorio para modelos locales, complementario a Ollama. La calidad depende del modelo y del hardware; no equivale a un modelo frontera en la nube. Si se conectan proveedores externos, los datos salen del equipo.
- **Stirling PDF**: el más autoalojable del grupo y útil para documentos del curso. Ojo con la licencia: el núcleo es MIT, pero los directorios `app/proprietary/` y `app/saas/` tienen licencias propias; no tratar todo el repositorio como MIT sin matices.
- **darktable**: sustituye el revelado RAW, no todo el ecosistema Lightroom ni su nube. Curva de aprendizaje alta.
- **Voicebox**: clonación solo de la voz propia o con autorización expresa. Los modelos TTS tienen licencias separadas; alguno puede ser no comercial. No exponer su API/MCP local a la red sin autenticación.
- **AppFlowy**: alternativa a Notion con control de datos, pero la colaboración completa puede exigir servidor propio y administración. Licencia AGPL-3.0: si se ofrece como servicio modificado, hay obligaciones de publicar el código.

## Descarga segura

Descargar solo desde Releases del repositorio original o el sitio oficial de cada proyecto, verificar la versión y no usar instaladores de terceros. En los forks de Teutades, Actions queda apagado para evitar ruido de workflows heredados.

## Conclusión

El reel acierta en lo esencial: los seis son reales, gratuitos y abiertos. El matiz es que «sustituir» depende del uso: para trabajo local y privado encajan muy bien; para colaboración, soporte y funciones de nube, el servicio de pago sigue teniendo ventaja.
