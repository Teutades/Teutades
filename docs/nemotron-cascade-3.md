# Nemotron-Labs Cascade-3 30B-A3B: MoE híbrido de NVIDIA para agentes

Guía en castellano a partir de una publicación de Facebook del 20/12/2026 sobre **NVIDIA Nemotron-Labs Cascade-3 30B-A3B**, un modelo abierto orientado a agentes de programación y uso de herramientas.

- Modelo: [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B), publicado en Hugging Face el 18/12/2026.
- **No hay repositorio GitHub original del modelo que bifurcar**: vive en Hugging Face. Por eso esta guía no inventa un fork; el código de inferencia que sí está en GitHub es el de los runtimes que lo ejecutan, como [vllm-project/vllm](https://github.com/vllm-project/vllm) y [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp).

## Qué es

```text
31.577.937.344 parámetros totales (MoE)
        │ solo ~3.000 millones activos por token
        ▼
52 capas híbridas Nemotron-H
  23 Mamba (SSM) + 23 MoE + 6 atención
        │
        ▼
contexto de 1.048.576 tokens, pensado para agentes
```

- Arquitectura **híbrida Nemotron-H**: mezcla capas Mamba (modelo de espacio de estados), capas MoE (mezcla de expertos) y unas pocas capas de atención. La idea es contexto muy largo sin pagar el coste cuadrático de la atención en todas las capas.
- **MoE 30B-A3B**: unos 31.600 millones de parámetros totales, pero solo unos 3.000 millones activos por token. Ojo con la trampa habitual: el coste de cálculo por token es el de un modelo de ~3B, pero **la memoria necesaria es la de los 31,6B completos**, porque todos los expertos tienen que estar cargados.
- Contexto declarado de **1.048.576 tokens** (1M). Que el modelo lo admita no significa que tu máquina pueda pagarlo: la caché y el estado crecen con el contexto usado, así que en la práctica se trabaja con mucho menos.
- Licencia **OpenMDW 1.1** según la ficha del modelo. Es una licencia abierta de NVIDIA para modelos; revísala antes de cualquier uso comercial, no es Apache ni MIT.
- Pesos originales en **BF16, unos 63,2 GB**. Eso ya descarta la mayoría de gráficas de consumo sin cuantizar.

## Benchmarks: lo verificado y lo afirmado

Conviene separar las dos capas, porque la publicación mezclaba cifras:

| Cifra | Fuente | Estado |
|---|---|---|
| Terminal-Bench 2.1: **85,3** | NVIDIA, en la ficha del modelo | Autodeclarado por NVIDIA |
| SWE-bench Verified: **75,7** | NVIDIA, en la ficha del modelo | Autodeclarado por NVIDIA |
| SWE Pro V2: **95,3** | La publicación de Facebook | Afirmación de la publicación, sin verificar |
| «Supera a Claude Opus» (84,6 en Terminal-Bench según la imagen) | La publicación de Facebook | Afirmación de la publicación, sin verificar |

- Todas las cifras disponibles son **autodeclaradas por NVIDIA** o afirmaciones de la publicación. A fecha de esta guía **no constan mediciones independientes** que las confirmen.
- Los benchmarks de agentes dependen mucho del arnés (harness), los reintentos y el presupuesto de tokens. Comparar un 85,3 propio contra un 84,6 ajeno sin el mismo arnés no demuestra superioridad.
- Trátalo como un modelo prometedor para agentes, no como «mejor que Claude Opus» hasta que haya pruebas de terceros reproducibles.

## Cómo ejecutarlo

### Vía oficial: vLLM

- Requiere **vLLM >= 0,25,1** según la ficha.
- Pensado para GPU con memoria suficiente para los 63,2 GB en BF16, o cuantizado. En CPU no es su terreno.
- Compatible, según NVIDIA, con arneses de agente como **mini-swe-agent, Claude Code, OpenCode y OpenHands**: se sirve como endpoint compatible y el agente lo usa como modelo.

### Vía local: cuantizaciones GGUF de la comunidad

- Existen cuantizaciones GGUF hechas por la comunidad: **Q4_K_M ~24,7 GB**, **Q3/IQ3 ~19 GB** y **Q8_0 ~33,6 GB**.
- Necesitan un **llama.cpp reciente con soporte de la arquitectura `nemotron_h`**; una versión antigua no reconocerá el modelo.
- **No consta en el catálogo de Ollama** a 21/12/2026. Hasta que entre, es descarga manual del GGUF y llama.cpp (o un frontend que lo use), no un `ollama pull`.
- Las cuantizaciones de la comunidad no son de NVIDIA: verifica el hash publicado y la procedencia antes de ejecutarlas, como con cualquier modelo descargado. La pérdida de calidad frente a BF16 no está medida de forma independiente.

```bash
# Esquema orientativo con llama.cpp reciente (soporte nemotron_h)
./build/bin/llama-server \
  --model nemotron-cascade-3-30b-a3b-q4_k_m.gguf \
  --ctx-size 16384 \
  --jinja
```

Empieza con contexto corto (16K) y sube solo si la memoria lo permite: el 1M de contexto es un máximo teórico, no un ajuste de arranque.

## Encaje en IA local

- **VM web con 61 GiB de RAM y CPU sin GPU**: el Q4_K_M (~24,7 GB) cabe en RAM, pero competiría con los modelos ya cargados y la velocidad en CPU sería baja para trabajo de agente con muchas llamadas a herramientas. Viable como prueba puntual, no como modelo residente.
- **Laboratorio con i7 y más de 64 GB de RAM**: ahí sí encaja una prueba seria del Q4_K_M o incluso el Q8_0, midiendo velocidad real, castellano, llamadas a herramientas y comportamiento con OpenCode antes de pensar en producción.
- Su interés real es el perfil **agente de programación local con contexto largo**. Si las cifras de NVIDIA se confirman con mediciones independientes, sería candidato a operador interno en red local; hoy es un modelo para evaluar, no para fiarle trabajo sin supervisión.

## Estado del fork

No hay fork: el modelo no tiene repositorio GitHub original, vive en Hugging Face. No se crea un fork sustituto de vLLM o llama.cpp por esta publicación; esta guía queda enlazada desde la sección de Inteligencia artificial del índice del perfil.
