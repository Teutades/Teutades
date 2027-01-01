# Anything: buscar por lo que dice el archivo, no por su nombre

Guía en castellano a partir de una publicación del grupo «OPENCLAW , CLAUDE , CURSOR EN ESPAÑOL» del 29/12/2026. Autoría de la guía: gitmaster.

## Qué afirma la publicación

Una herramienta gratuita y de código abierto que encuentra archivos por su contenido interior, no solo por el nombre: búsqueda instantánea en PDF, Word, Excel, PowerPoint y código, OCR en imágenes y escaneados, filtros avanzados y procesamiento local sin nube, para Windows, Linux y macOS.

## Lo verificado

- El original es [prash-p/anything](https://github.com/prash-p/anything), licencia **MIT**, **452 estrellas** al verificarlo el 1/1/2027, escrito en Rust y con actividad ese mismo día.
- Fork en esta cuenta: [Teutades/anything](https://github.com/Teutades/anything), clasificado en Utilidades con descripción y topics en castellano y Actions apagado.
- La descripción del repositorio confirma búsqueda de escritorio por nombre y contenido de texto, PDF y Office; el OCR y el alcance exacto de formatos dependen de la versión, a comprobar en su README antes de prometerlos.

## Matices y riesgos

- Indexar todo el disco significa construir una base con el contenido de tus documentos: protégela como los documentos mismos y excluye carpetas sensibles.
- «Instantáneo» llega tras la primera indexación, que en discos grandes tarda y consume CPU y espacio.
- Proyecto joven y pequeño: revisa releases y firma antes de instalar binarios; compilar desde el código es la vía prudente.

## Encaje

Muy útil en un NAS o puesto docente con miles de PDF de cursos: encontrar «el examen que hablaba de VLAN» sin recordar el nombre. Complementa, no sustituye, a una base de conocimiento con embeddings.
