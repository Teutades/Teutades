# Qwen3.5-2B de HauhauCS: un modelo multimodal de 2.000 millones de parámetros en 1,27 GB

> Guía original en castellano de **gitmaster**, a partir de una publicación de Facebook del 2/1/2027.
> El modelo vive en Hugging Face, no en GitHub: no hay repositorio que bifurcar. Esta guía documenta dónde vive, qué es de verdad y qué es afirmación sin verificar.

## Qué es

La publicación anuncia «Qwen3.5-2B» en una variante comunitaria llamada **Uncensored HauhauCS Aggressive**: un modelo de pesos abiertos de unos 2.000 millones de parámetros (1,88 mil millones según la cabecera del fichero), denso, multimodal, cuyo fichero cuantizado Q4_K_M ocupa **1,27 GB**. El modelo base es **Qwen/Qwen3.5-2B** de Alibaba, con licencia **Apache-2.0**, arquitectura híbrida (atención lineal Gated DeltaNet combinada con atención completa, en proporción 3:1), 24 capas y contexto entrenado de 262.144 tokens. La variante de HauhauCS es una modificación por ablación (*abliteration*) que retira el comportamiento de rechazo del modelo base, y se distribuye en formato GGUF para inferencia local con llama.cpp u Ollama.

Ojo con la propia publicación: el texto habla del 2B de 1,27 GB, pero la imagen que lo acompaña muestra el **Qwen3.5-4B** de 2,71 GB. Son dos modelos distintos de la misma familia y del mismo autor comunitario; esta guía trata del 2B que nombra el texto.

## Verificado frente a afirmado

**Verificado** en la ficha del modelo y en fuentes independientes:

- El repositorio de pesos es `HauhauCS/Qwen3.5-2B-Uncensored-HauhauCS-Aggressive` en Hugging Face, con cuatro cuantizaciones GGUF: Q4_K_M (1,27 GB), Q6_K (1,56 GB), Q8_0 (2,01 GB) y BF16 (3,78 GB), más el codificador de visión `mmproj` de 0,67 GB, necesario para entrada de imagen.
- La licencia declarada es Apache-2.0, la misma del modelo base.
- El tamaño del fichero no es la memoria necesaria: con contexto de 8K, el Q4_K_M necesita en torno a 2,3 GiB, y unos 2,6 GiB con 32K, sin contar el codificador de visión. En CPU funciona con RAM de sobra en cualquier equipo moderno; la velocidad depende del procesador.
- La arquitectura `qwen35` es reciente: un llama.cpp u Ollama antiguo se negará a cargar el fichero con un error de arquitectura desconocida. Hay que usar una versión actual.
- Una evaluación independiente de la variante (conversión a safetensors, lm-evaluation-harness) midió retención de capacidad cercana al modelo base en MMLU, GSM8K, HellaSwag y WinoGrande, con divergencia KL baja. Es una sola medición de un tercero, no una garantía.

**Afirmado sin verificar:**

- «0/465 rechazos» y «sin pérdida de capacidad» son cifras del propio autor de la variante, con su propio conjunto de pruebas. Nadie independiente ha reproducido ese número exacto.
- «Completamente sin censura» es marketing: retirar rechazos no convierte a un modelo de 2B en fiable, y puede empeorar su comportamiento en otros sentidos (más divagación, menos calibración).
- Que quepa «en el móvil» depende del aparato: 1,27 GB de fichero más memoria de trabajo y el codificador de visión no entran en cualquier teléfono, y la velocidad en un móvil modesto será baja.

## Cómo se prueba en local

Con Ollama actualizado, la etiqueta de Hugging Face resuelve directamente el fichero:

```bash
ollama run hf.co/HauhauCS/Qwen3.5-2B-Uncensored-HauhauCS-Aggressive:Q4_K_M
```

Con llama.cpp reciente, servidor compatible con la API de OpenAI en local:

```bash
llama serve -hf HauhauCS/Qwen3.5-2B-Uncensored-HauhauCS-Aggressive:Q4_K_M -c 8192 --port 8080
```

Para solo texto, añade `--no-mmproj` y te ahorras descargar el codificador de visión. Si descargas el fichero a mano, verifica su integridad antes de ejecutarlo: el SHA-256 publicado para el Q4_K_M es `be3ccca13a9d1bc8b67165ea80bd103cd6151a37ad131183cc7ca388f78d9517`. Un hash distinto significa fichero dañado o fichero diferente: no lo uses.

Para la mayoría de usos, el modelo base oficial **Qwen/Qwen3.5-2B** (también Apache-2.0, con cuantizaciones GGUF de la comunidad) es la opción sensata: misma arquitectura y tamaño, con su comportamiento de seguridad intacto y mejor documentación.

## Riesgos y límites

- **Es una variante con los rechazos retirados.** Eso significa que responderá a peticiones que el modelo base rechaza, incluidas peticiones dañinas. Úsala solo en un entorno de laboratorio propio, sin exponerla a terceros: nada de ponerla en una web pública, en un aula con alumnado ni como asistente de clientes. La responsabilidad de lo que genere y de dónde se despliegue es de quien la despliega.
- **Pesos de un tercero.** Descargar pesos modificados exige confianza en el autor. Verifica el hash, descarga solo desde la cuenta oficial del autor en Hugging Face y desconfía de copias con nombres parecidos: ya circulan varias réplicas bajo otras cuentas.
- **Un 2B es un 2B.** Sirve para tareas ligeras, clasificación, borradores y experimentos en el borde; no esperes la calidad de razonamiento ni la fiabilidad en castellano de los modelos de 9B en adelante. Alucina como todos, y más que los grandes.
- **Contexto largo no es contexto útil.** Los 262K tokens son el máximo entrenado; la memoria crece con el contexto y la calidad se degrada mucho antes de llenarlo.

## Encaje con un laboratorio de IA local

En una VM de IA local con Ollama, un 2B multimodal de 1,27 GB tiene sentido como modelo rápido para tareas menores (resumir, clasificar, describir imágenes sencillas) sin cargar los modelos grandes, y como pieza de enseñanza: cabe en el portátil del alumnado y permite explicar cuantización, GGUF y codificadores de visión con un ejemplo real y pequeño. Para el aula, el modelo base oficial; la variante sin rechazos, solo para estudio comparado en laboratorio cerrado y con criterio.

## Fuentes

- Publicación de Facebook que origina esta guía (2/1/2027).
- Ficha del modelo `HauhauCS/Qwen3.5-2B-Uncensored-HauhauCS-Aggressive` en Hugging Face: cuantizaciones, tamaños y afirmaciones del autor.
- Ficha de cuantizaciones GGUF del modelo base Qwen/Qwen3.5-2B: arquitectura, contexto, licencia y codificador de visión de 668 MB.
- Evaluación independiente de la variante HauhauCS (benchmarks y divergencia KL) publicada en Hugging Face.
- Tabla de tamaños, memoria estimada, comandos y SHA-256 verificados el 11/12/2026 por un índice de ficheros GGUF.
