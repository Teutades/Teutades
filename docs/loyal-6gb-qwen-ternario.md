# Loyal 6GB: un Qwen 27B ternario en 6,16 GB

Guía en castellano a partir de un reel de @noticiasde.ia sobre **Loyal 6GB**, una versión comprimida de Qwen3.8-27B publicada por LoyalAI en Hugging Face.

- Modelo: [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb), Apache-2.0 según su ficha.
- No es un repositorio de GitHub: el modelo vive en Hugging Face. El código que sí está en GitHub es el runtime que necesita, [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp).

## Qué promete

```text
Qwen3.8-27B a 16 bits ──► 53,8 GB ──► no cabe en una gráfica de 8 GB
        │ pesos ternarios {-1, 0, +1}
        ▼
Loyal 6GB (GGUF) ───────► 6,16 GB ──► cabe en 8 GB de VRAM, justo
```

- 26,90 mil millones de parámetros, contexto declarado de 262.144 tokens.
- Casi todos los pesos del decodificador se guardan como **-1, 0 o +1** (formato ternario TQ1_0, 5,13 GB); la cabeza de salida va en Q3_K y los embeddings en Q2_K.
- Archivo único `loyal-6gb.gguf` de 6.163.839.520 bytes, con tokenizer y plantilla de chat.
- Es el **primer checkpoint** y sigue en entrenamiento: espera cambios.

## La letra pequeña

1. **No va en Ollama tal cual** ni en un llama.cpp sin parchear. Los pesos ternarios están en una base rotada y el runtime debe aplicar la transformación inversa al cargar.
2. El repositorio del modelo incluye `runtime/llama-cpp-base-commit.txt` y `runtime/llama-cpp-explicit-post.patch`: hay que compilar llama.cpp en ese commit con ese parche.
3. Los benchmarks que empata o gana al original en seguir instrucciones y usar herramientas son **pruebas del propio fabricante**. Falta verificación independiente; trátalos como afirmación comercial, no como hecho.
4. Que el archivo pese 6,16 GB no significa que sobre memoria: quedan KV cache, contexto y buffers. Con contexto largo, una gráfica de 8 GB se llena; empieza con contexto corto.

## Cómo probarlo

```bash
hf download LoyalAI/loyal-6gb --local-dir loyal-6gb
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
git checkout $(cat ../loyal-6gb/runtime/llama-cpp-base-commit.txt)
git apply ../loyal-6gb/runtime/llama-cpp-explicit-post.patch
cmake -B build -DGGML_CUDA=ON && cmake --build build -j --target llama-server
./build/bin/llama-server \
  --model ../loyal-6gb/loyal-6gb.gguf \
  --gpu-layers 99 \
  --ctx-size 8192 \
  --jinja
```

Sin GPU NVIDIA, compila sin CUDA y asume velocidad de CPU: un 27B, aunque pese 6 GB, sigue calculando como un 27B. Verifica el hash del GGUF publicado en el repositorio antes de ejecutarlo, como con cualquier modelo descargado.

## Encaje en IA local

Interesa como candidato para asistente local con herramientas en hardware modesto y para comparar contra Qwen en Ollama en las mismas tareas: seguir instrucciones, llamadas a herramientas, castellano y velocidad real. Hasta que el parche llegue a llama.cpp principal o a Ollama, es un runtime aparte que mantener, no un modelo más de la librería.

## Estado del fork

El modelo no tiene GitHub que bifurcar. El fork de `ggml-org/llama.cpp` quedó pendiente el 25/12/2026 por el límite secundario de creación de GitHub, anotado para la reanudación nocturna en serie, clasificado en Inteligencia artificial con descripción y topics en castellano.
