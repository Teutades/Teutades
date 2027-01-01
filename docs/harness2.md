# Harness²: mejorar el sistema que rodea al modelo sin reentrenarlo

> Guía en castellano de gitmaster. Proyecto original: [google-research/harness2](https://github.com/google-research/harness2). Fork clasificado pendiente: GitHub aplicó su límite secundario de creación al intentarlo el 01/01/2027; se creará en la siguiente tanda lenta.

## Qué es

Un *harness* es todo el sistema que rodea a un modelo para que actúe como agente: prompts, herramientas, memoria, skills, orquestación y guardarraíles. **Harness²**, de Google Research, es un marco para optimizar ese sistema de forma recursiva manteniendo fijos los pesos del modelo, pensado para tareas que no se vieron al diseñar el harness.

```text
tarea nueva
   │
   ▼
harness inicial ──► agente ejecuta
   │                     │
   │              editor propone cambios
   │              (Propose)
   │                     ▼
   │              candidatos se prueban
   │              en la misma tarea (Probe)
   │                     ▼
   └── se compone el harness refinado
       desde el contraste entre ejecuciones
       (Compose), sin respuesta correcta
       de referencia
   │
   ▼
las lecciones con evidencia quedan en un
«harness de mejora» persistente para la
siguiente tarea
```

Dos niveles de recursión: el de tarea refina el harness de ejecución con el ciclo Propose–Probe–Compose, y el de harnessing actualiza el harness de mejora persistente con los harnesses adoptados y las lecciones apoyadas en evidencia. Los componentes editables son ocho: prompt de sistema, guardarraíles, memoria, guía de herramientas, subagentes, skills, scripts y plugins.

## Lo que afirma el reel frente a lo verificado

El reel (Manifest Repo Daily, 28/12/2026) dice que Harness², de Google Research, mejora el sistema alrededor del modelo —prompts, herramientas, memoria y orquestación— sin reentrenar pesos, gratuito y de código abierto bajo Apache 2.0, con unas 33.900 estrellas.

Verificado el 01/01/2027 en el repositorio original:

- Original [google-research/harness2](https://github.com/google-research/harness2), creado el 06/10/2026, licencia **Apache-2.0**, **34.402 estrellas y 3.363 forks** al comprobarlo, Python, último push el 02/11/2026 y 253 issues abiertos.
- La afirmación central es real: los pesos quedan fijos y lo que se optimiza es el harness. Hay artículo en arXiv (2610.14224) y web del proyecto.
- Resultados que declara el propio proyecto: en tres benchmarks profesionales y cuatro configuraciones modelo-harness, un solo paso de Harness² mejora a GLM-5 y Gemini 3.5 Flash sobre sus harnesses base, con ganancias de hasta 11,5 puntos en WorkBuddy-Bench, 4,5 en JobBench y 11,8 puntos porcentuales en la tasa de aprobado parcial de LAB. Son cifras del equipo autor sobre sus benchmarks, no medición independiente.
- Soporta recursión paralela y secuencial, ejecutores OpenCode y Codex, y tres benchmarks: JobBench (trabajo profesional), LAB (trabajo jurídico) y WorkBuddy-Bench (oficina, web y código).
- La demo local corre ambos modos de recursión con editores deterministas y ejecuciones Python reales, sin credenciales de modelo. Los benchmarks con modelo sí cuestan API: el ejemplo oficial usa Vertex AI y Google Cloud.

Matices que el reel no cuenta:

- **Es investigación, no producto.** El propio repositorio avisa: no es un producto de Google con soporte oficial ni elegible para su programa de recompensas de vulnerabilidades. Último push en noviembre y cientos de issues abiertos: trátalo como código de artículo.
- **«Sin reentrenar» no significa «gratis».** Cada paso Propose–Probe–Compose multiplica ejecuciones del agente; con modelo en la nube eso es factura de API, y el presupuesto de recursión `--k` es literalmente cuántas veces pagas por refinar.
- **Sin respuesta de referencia, el contraste manda.** Componer desde diferencias de comportamiento sin ground truth puede consolidar lo que *parece* funcionar en esa tarea; las lecciones persistentes hay que revisarlas antes de fiar el siguiente trabajo a ellas.
- **Acceso web sin restringir por defecto.** El README lo dice claro: el acceso de red del ejecutor es ilimitado y Codex corre con su sandbox desactivado. En benchmarks eso además puede contaminar la evaluación si el agente lee las rúbricas públicas; en producción es una superficie de exfiltración e inyección.
- **Licencias de terceros aparte.** Apache-2.0 cubre el proyecto; el código de `third_party/`, los benchmarks y los conjuntos de datos conservan sus licencias.

## Instalación y uso

Requiere Linux, Python 3.12 y uv. La demo local no necesita credenciales:

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

Para benchmarks con modelo hacen falta Node.js 20+, Google Cloud CLI y las dependencias de cada benchmark (LAB pide Pandoc y Poppler; WorkBuddy-Bench, Docker), además de configurar proyecto y modelos de Vertex AI en `.env`. Empieza con una selección pequeña de tareas y `--dry-run` para previsualizar sin llamadas al modelo, porque las ejecuciones reales incurren en coste de API. Antes de evaluar, configura las restricciones de red que documenta el proyecto.

## Riesgos

- **Ejecutor con manos y red abierta.** OpenCode o Codex ejecutan código y herramientas; con sandbox desactivado y red ilimitada, un documento o una web con instrucciones inyectadas puede convertir el refinamiento en exfiltración. VM o contenedor desechable, credenciales mínimas y red restringida.
- **Auto-mejora sin auditoría.** El harness de mejora persistente acumula lecciones entre tareas: si una lección mala o envenenada entra, guía refinamientos futuros. Revisa los artefactos de `runs/` —harnesses adoptados y notas de reflexión— antes de reutilizarlos.
- **Coste y deriva.** Más recursión, más llamadas y más varianza; sin fijar semilla, modelo y subconjunto, los resultados no son comparables entre ejecuciones.
- **Datos que viajan.** Con Vertex AI u otro proveedor, tareas, documentos y ejecuciones salen de tu máquina. Para material sensible, la demo local o un ejecutor con modelo local son la única vía en casa, y no es el camino que el proyecto documenta de serie.
- **Licencia Apache-2.0:** uso comercial permitido con aviso y sin garantía; benchmarks y datos con sus propias condiciones.

## Encaje

Encaja como idea y como laboratorio con una arquitectura de agentes propios: la lección útil es que gran parte de la calidad de un agente vive fuera del modelo —prompt, herramientas, memoria, skills y guardarraíles— y eso se puede medir y refinar con evidencia en vez de a ojo. Para docencia es material de primera sobre ingeniería de contexto y evaluación sin respuesta de referencia. Para producción o alumnado, hoy no: es código de investigación con red abierta y coste por recursión; lo aprovechable es el método Propose–Probe–Compose aplicado a mano sobre tu propio harness, con aprobación humana y registro de qué cambio mejoró qué.
