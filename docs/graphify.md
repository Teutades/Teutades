# Graphify: un mapa del proyecto para que el agente no lea archivo a archivo

Guía en castellano de gitmaster, verificada el 1/1/2027.

- Original: [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)
- Fork clasificado: [Teutades/graphify](https://github.com/Teutades/graphify)
- Licencia: Apache-2.0
- Última versión verificada: v0.9.139, del 30/12/2026

## Qué afirma el reel

Que un plan de Claude de 20 dólares puede rendir como el de 100 con una
herramienta gratuita: en vez de que Claude Code revise los archivos uno a uno
al abrir cada sesión, Graphify lee el proyecto una vez, dibuja un mapa y el
agente consulta el mapa primero. Pone un ejemplo famoso de más de 902.000
tokens reducidos a unos 2.000 por respuesta, y dice que también funciona con
Codex.

## Qué está verificado

El original es Graphify-Labs/graphify, creado el 3/4/2026, con 167.565
estrellas y 16.175 forks al verificarlo, activo el 30/12/2026. Convierte un
proyecto —código, documentación, esquemas SQL, configuración y PDF— en un
grafo de conocimiento consultable, sin almacén de vectores ni embeddings: es un
grafo que se recorre, con cada conexión explicada y etiquetada según sea
extraída del código o inferida por el modelo.

El punto fuerte es real: **el código se mapea en local con tree-sitter, de
forma determinista, sin LLM y sin que nada salga de tu máquina**, así que esa
parte cuesta cero tokens. La documentación, los PDF, las imágenes y el vídeo
sí pasan por el modelo de tu asistente o por una clave API configurada, y eso
sí consume. El proyecto declara no tener telemetría ni analítica; las
consultas se registran en un fichero local de tu propio equipo.

Soporta Claude Code, Cursor, Codex, Gemini CLI y otros asistentes. Genera en
`graphify-out/` un `graph.html` navegable, un `GRAPH_REPORT.md` con lo
destacado y un `graph.json` que es lo que el agente consulta con
`graphify query`, `graphify path` y `graphify explain`.

## Matices que el reel no cuenta

- **El «902.000 a 2.000» es cifra del ejemplo del reel, no una medición
  independiente.** El ahorro real depende de cuánto contexto de arranque ya
  cargue tu agente y de cuántas idas y vueltas evite el mapa; en proyectos
  pequeños que el agente puede leer enteros, el mapa aporta poco.
- **Gratis es el mapeo de código.** Documentos y medios consumen tokens de tu
  plan o de tu clave, y el grafo hay que refrescarlo cuando el código cambia
  (`graphify update .`, esa parte sin coste de API).
- **El paquete de PyPI se llama `graphifyy`, con doble y.** Otros paquetes
  parecidos no son oficiales: instalar el nombre equivocado es el riesgo
  clásico de typosquatting.
- **Instalar registra una skill y un hook en tu asistente** que le empujan a
  consultar el grafo antes de leer archivos. Revisa qué escribe en tu
  configuración global; la instalación por proyecto deja el cambio dentro del
  repositorio y a la vista.
- **El grafo es una foto, no la verdad.** Si queda desactualizado, el agente
  puede responder con el mapa viejo; contrastar contra el código sigue siendo
  necesario en lo importante.
- Proyecto joven y de ritmo muy rápido, con miles de incidencias abiertas:
  espera cambios frecuentes entre versiones.

## Instalación

Necesita Python 3.11.5–3.14 y uv (o pipx):

```bash
uv tool install graphifyy   # ojo: doble y
graphify install            # registra la skill en Claude Code
```

Para otro asistente se nombra explícitamente, por ejemplo
`graphify cursor install` o la variante de Codex que documenta el proyecto.
Después, dentro del proyecto, `/graphify .` construye el mapa y
`graphify update .` lo refresca tras los cambios.

## Riesgos y límites

- No metas en el grafo secretos ni documentación sensible sin pensar: el
  `graph.json` y el informe pueden acabar versionados en el repositorio si no
  los excluyes, y la parte documental viaja al proveedor de tu modelo.
- Con backend local (Ollama) la parte semántica también queda en casa; con
  clave de un proveedor, los documentos van a ese proveedor.
- Un hook que redirige lecturas es código que se ejecuta en tu flujo de
  trabajo: leerlo antes de fiarte, como cualquier skill.

## Encaje

De lleno con agentes de código sobre proyectos grandes y con la docencia:
ejemplo claro de ingeniería de contexto —mapa consultable frente a volcar
archivos— y complemento de book-to-skill, que hace lo mismo con libros. Para
la arquitectura local, el mapeo de código sin nube encaja; la parte documental
solo con modelo local si el material es sensible.
