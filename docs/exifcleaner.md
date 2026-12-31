# ExifCleaner: limpiar metadatos antes de compartir

Guía en castellano a partir de un reel de GitHub Projects del 19/10/2026. Autoría de la guía: gitmaster.

## Qué afirma el reel

Que puedes arrastrar archivos o carpetas a una aplicación de escritorio para eliminar metadatos identificativos de fotos, vídeos y PDF, y expandir cada archivo para ver una comparativa antes/después de lo eliminado.

## Lo verificado

- El proyecto original es [szTheory/exifcleaner](https://github.com/szTheory/exifcleaner), creado el 5/12/2019, con licencia **MIT** y 2.993 estrellas y 184 forks al verificarlo el 1/1/2027.
- La última versión publicada al verificarlo era **v4.8.0**, del 10/11/2026, con descargas para macOS, Windows y Linux y fichero `SHASUMS256.txt`.
- Es una aplicación de escritorio Electron/React/TypeScript que usa ExifTool en modo permanente para procesar lotes con rapidez.
- Acepta una lista cerrada y probada de formatos: 22 extensiones de imagen, 7 de medios y PDF. No es todo el catálogo de ExifTool.
- Permite arrastrar archivos o carpetas completas, conservar orientación y marcas de tiempo, guardar como copia, quitar atributos extendidos de macOS e inspeccionar el antes/después.
- El proyecto declara que no hace actualizaciones automáticas ni tráfico de red y que no tiene telemetría. Es una afirmación del propio proyecto; no se ha auditado el binario en esta guía.

## Instalación segura

1. Descarga solo desde las [releases oficiales](https://github.com/szTheory/exifcleaner/releases/latest).
2. En macOS 13 o posterior elige `arm64` para Apple Silicon o la compilación Intel según tu equipo. En Windows 10 o posterior, la versión portable es la recomendada por el proyecto. En Linux hay AppImage, `.deb` y `.rpm` para 64 bits.
3. Verifica el SHA-256 contra `SHASUMS256.txt` antes de abrirlo.
4. Las compilaciones **no están firmadas**, así que macOS y Windows avisarán la primera vez. No aceptes ese aviso en copias descargadas de terceros: firma ausente más origen dudoso es mala combinación.
5. Trabaja primero con copias y activa «guardar como copia» hasta comprobar el resultado.

## Uso recomendado

1. Copia los originales a una carpeta de trabajo.
2. Arrastra la carpeta o los archivos a ExifCleaner.
3. Revisa la comparativa antes/después de cada archivo, sobre todo GPS, autor, dispositivo, fechas y comentarios.
4. Comparte solo la copia limpia y conserva el original privado si necesitas trazabilidad.

## Límites que el reel no cuenta

- **PDF:** ExifTool hace una actualización reversible; los metadatos originales pueden seguir recuperables dentro del archivo. No uses ExifCleaner como borrado seguro de metadatos PDF.
- **TIFF y AVIF:** puede quedar parte de los metadatos; hay investigaciones abiertas en el proyecto.
- **RAF:** la operación se rechaza y el original queda intacto porque no se puede garantizar un resultado seguro.
- **MKV:** no está soportado para escritura de metadatos.
- **RAW:** quitar todos los metadatos puede eliminar datos propietarios necesarios para revelar bien la imagen.
- Limpiar metadatos no anonimiza el contenido: caras, matrículas, pantallas, documentos y lugares reconocibles siguen visibles, y una copia anterior puede seguir circulando.

## Riesgos y licencia

La licencia MIT permite usar, copiar y modificar el código conservando el aviso de licencia. El riesgo práctico no es la licencia, sino confiar en un binario sin firmar descargado de cualquier sitio y dar por borrado lo que en PDF o algunos formatos solo queda oculto o parcial. Para trabajos sensibles, verifica la salida con ExifTool de forma independiente y, en PDF, usa una herramienta que reescriba el documento de verdad o genera un PDF nuevo desde el contenido limpio.

## Encaje

Encaja muy bien antes de publicar fotos de alumnos, instalaciones, clientes o laboratorio, y como práctica de privacidad: el alumnado ve qué cuenta una foto sin decirlo. Para automatizar en servidor o en la web, mejor ExifTool directamente en un proceso controlado que una aplicación Electron de escritorio.
