# Kaggle: GPU gratis desde el navegador — manual completo

> Autoría: gitmaster. Manual original en castellano, escrito el 1 de enero de 2027 a partir de un reel de Blackdarketing (29/12/2026) y verificado contra la documentación de Kaggle y crónicas citadas al final. Kaggle es un servicio cerrado de Google, no un repositorio de código en GitHub: no hay original que bifurcar, así que este manual es la pieza que queda en GitHub.

## 1. Qué es, en una frase

Kaggle es la plataforma de ciencia de datos de Google: notebooks tipo Jupyter que corren en sus servidores, con dos tarjetas gráficas NVIDIA T4 gratis unas 30 horas a la semana, para probar modelos abiertos, transcribir audio o mover datos sin que tu portátil se entere.

## 2. Esquema mental

```text
EL REEL: «Google te presta un ordenador potente, gratis»
  cuenta → verifica teléfono → notebook → elige gráfica
  unas 30 horas a la semana
                    │
                    ▼
LO VERIFICADO (1/1/2027)
  GPU única: T4 x2 (2 × 16 GB), P100 retirada el 15/9/2026
  Cuota: ~30 h GPU/semana, reinicia sábado 00:00 UTC
  Sesión máx. 12 h · 4 núcleos CPU · 29 GB RAM
  Disco guardado: 20 GB en /kaggle/working
  TPU v5e-8 aparte: ~20 h/semana, sesiones de 9 h
                    │
                    ▼
LA CUENTA QUE IMPORTA
  Gratis y con límites publicados, mejor que Colab gratis en eso
  Pero: cola posible, sesión efímera y datos en nube de Google
  Para experimentar sí; para producción o datos sensibles, no
```

La idea que hay que quedarse: Kaggle no te presta «un ordenador», te presta tiempo de GPU en sesiones desechables. Todo lo que no guardes en `/kaggle/working` desaparece al cerrar, y la cuota semanal es el reloj que manda.

## 3. El reel frente a lo verificado

| Lo que dice el reel | Lo verificado el 1/1/2027 |
|---|---|
| «Se llama Kaggle, es de Google, enciendes una tarjeta gráfica en sus servidores» | Correcto. Kaggle es de Google desde 2017. La gráfica actual es **GPU T4 x2**: dos NVIDIA T4 de 16 GB cada una, dos tarjetas separadas, no una de 32 GB; tu código debe repartir el trabajo para usar ambas. La P100 se retiró el 15/9/2026 y los notebooks que la pedían pasaron solos a T4 x2. |
| «Cuatro pasos: cuenta, verificar teléfono, abrir notebook, elegir gráfica» | Correcto, y el teléfono no es un trámite menor: sin verificación por SMS no hay GPU ni interruptor de internet en el notebook. La TPU pide además verificación de identidad. |
| «Tienes unas 30 horas a la semana» | Correcto: cuota de **30 horas GPU por semana o más según demanda**, reinicia el sábado a las 00:00 UTC. Una hora en T4 x2 consume una hora de cuota, aunque uses dos tarjetas. Sesión máxima de 12 horas (9 en TPU). |
| «Para probar modelos abiertos, transcribir horas de audio o mover montones de datos» | Correcto con matices: en 16 GB por tarjeta caben modelos abiertos cuantizados medianos y Whisper va sobrado; «montones de datos» chocan con 20 GB de disco guardado y 29 GB de RAM. |
| «Aunque tu portátil tenga diez años» | Correcto: todo corre en su nube y el navegador solo muestra el notebook. Lo que sí necesitas es conexión estable para subir datos y descargar resultados. |

## 4. Ficha técnica verificada

- **GPU:** NVIDIA Tesla T4 x2, 16 GB GDDR6 por tarjeta. Única opción GPU gratuita desde el 15/9/2026.
- **Cuota GPU:** ~30 h/semana, a veces más según demanda; reinicio sábado 00:00 UTC. Se consulta en los ajustes de la cuenta y en el editor.
- **TPU:** v5e-8, ~20 h/semana, sesiones de hasta 9 h, verificación de identidad aparte.
- **CPU/RAM:** 4 núcleos y 29 GB de RAM en sesión GPU; 30 GB en sesión solo CPU.
- **Disco:** 20 GB guardados por versión en `/kaggle/working`; el resto es espacio temporal que se borra al terminar la sesión.
- **Sesión:** máximo 12 h en CPU/GPU. La sesión interactiva se corta por inactividad (la documentación dice 20 minutos; la página de consejos GPU habla de 60: no dejes la pestaña abierta quemando cuota).
- **Ejecución en segundo plano:** «Save & Run All» ejecuta el notebook entero con la pestaña cerrada y guarda una versión con código, registros y salidas. También hay reejecución programada diaria, semanal o mensual.
- **Internet:** interruptor en las opciones de sesión, requiere teléfono verificado. Algunas competiciones exigen internet apagado al entregar.
- **Precio:** 0 €, sin plan de pago de Kaggle. Enlazar una suscripción de Colab Pro/Pro+ añade 15/30 h GPU semanales en promoción experimental, sin consumir unidades de Colab.

## 5. Implantación paso a paso

1. Crea la cuenta en kaggle.com (con Google o correo).
2. Verifica el teléfono en Settings: sin esto no aparecen ni la GPU ni el interruptor de internet.
3. Crea un notebook nuevo (Create → Notebook).
4. En las opciones de sesión (panel derecho), elige acelerador **GPU T4 x2** y activa internet solo si lo necesitas.
5. Primera celda de comprobación:

```python
import torch
print(torch.cuda.device_count(), torch.cuda.get_device_name(0))
!nvidia-smi
```

6. Trabaja guardando todo resultado en `/kaggle/working`. Lo que quede fuera se pierde.
7. Para trabajos largos, deja el notebook listo y pulsa **Save & Run All**: corre en segundo plano hasta 12 h y la versión guardada conserva salidas y registros.
8. Descarga los resultados desde la pestaña de salida de la versión, o súbelos como dataset privado para reutilizarlos en la siguiente sesión.

## 6. Ejemplos listos para copiar

**Transcribir audio con Whisper en GPU:**

```python
!pip install -q faster-whisper
from faster_whisper import WhisperModel
modelo = WhisperModel("large-v3", device="cuda", compute_type="float16")
segmentos, info = modelo.transcribe("/kaggle/input/audio/clase.mp3", language="es")
with open("/kaggle/working/transcripcion.txt", "w") as f:
    for s in segmentos:
        f.write(f"[{s.start:7.1f}] {s.text}\n")
print("idioma:", info.language)
```

**Probar un modelo abierto cuantizado** (cabe en una T4 de 16 GB):

```python
!pip install -q transformers bitsandbytes accelerate
from transformers import pipeline
pipe = pipeline("text-generation", model="Qwen/Qwen2.5-7B-Instruct",
                device_map="auto", load_in_4bit=True)
print(pipe("Explica qué es un cortafuegos en dos frases.", max_new_tokens=120))
```

**Entrenar sin quemar cuota:** desarrolla y depura en sesión CPU (sin cuota GPU), y pasa a GPU solo para la ejecución completa con Save & Run All. Cada hora de pestaña abierta con GPU encendida cuenta, trabajes o no.

## 7. Método de trabajo que no pierde nada

```text
CPU para preparar ──► GPU para ejecutar ──► /kaggle/working para guardar
      │                      │                        │
  depura gratis        Save & Run All          descarga o dataset
  sin cuota            pestaña cerrada         privado reutilizable
```

- **Checkpoints siempre:** en entrenamientos largos guarda el estado cada cierto tiempo en `/kaggle/working`; si la sesión muere a las 12 h, reanudas desde el último checkpoint en la siguiente.
- **Datos como dataset:** sube tus datos una vez como dataset privado y móntalos en cada notebook, en vez de subirlos en cada sesión.
- **Presupuesto semanal:** 30 h dan para, por ejemplo, tres ejecuciones de 8 h y margen de pruebas. Planifica la semana antes de encender la GPU, no después.
- **Versiones:** cada Save & Run All deja una versión reproducible con el entorno exacto; úsalas como historial, igual que commits.

## 8. Kaggle frente a Colab y frente a tu stack local

| | Kaggle gratis | Colab gratis | Tu VM local (CPU) |
|---|---|---|---|
| GPU | 2 × T4 16 GB, garantizada al encender | 1 × T4 típica, no garantizada | Ninguna |
| Cuota | ~30 h/semana publicada | No publicada, fluctuante | Sin cuota, manda tu CPU |
| Sesión | 12 h, segundo plano incluido | Hasta 12 h, se corta por inactividad | Permanente |
| RAM | 29 GB | ~12 GB | ~61 GB |
| Datos | Nube de Google | Nube de Google | Tu casa, tu NAS |
| Precio | 0 € | 0 € | Electricidad |

Encaje: Kaggle es el laboratorio con GPU que tu VM web no tiene. Sirve para probar modelos que en CPU tardan minutos por respuesta, transcribir lotes de audio del curso o entrenar algo pequeño, y traer el resultado a casa. Lo que no debe salir de casa —datos de alumnado, clientes, documentos del NAS— no va a Kaggle: para eso sigue tu Ollama local, lento pero soberano.

## 9. Seguridad, privacidad y letra pequeña

- **Todo viaja a Google:** código, datos y resultados corren en sus servidores. Nada de datos personales de alumnado o clientes, credenciales ni documentos sensibles. RGPD: es un encargado más, sin contrato contigo como usuario gratuito.
- **Notebooks públicos por defecto al compartir:** revisa la visibilidad antes de publicar; un notebook privado con datos de ejemplo reales sigue siendo nube ajena.
- **Claves:** nunca pegues tokens en celdas que luego compartas; usa los secretos de Kaggle (Add-ons → Secrets) y rota cualquier clave que haya salido en una versión pública.
- **Cola:** en diciembre de 2026 se reportaron colas de GPU de miles de personas y esperas largas. La cuota es semanal, pero el arranque no siempre es inmediato.
- **Caducidad del hardware:** Google Cloud deja de dar soporte a sus T4 el 1/8/2027; Kaggle no ha anunciado sustituta a 1/1/2027. Lo que hoy es T4 x2 mañana puede cambiar, como pasó con la P100.
- **Uso aceptable:** nada de minado, ataques ni servicios permanentes disfrazados de notebook; la cuenta y la cuota se pierden.

## 10. Prueba de 7 días con criterio de parada

1. Día 1: cuenta, teléfono verificado, notebook de comprobación con `nvidia-smi`.
2. Día 2: transcribe una hora de audio real con el ejemplo de Whisper y mide el tiempo.
3. Día 3: prueba un modelo abierto cuantizado que en tu VM va lento y compara segundos por respuesta.
4. Día 4: un entrenamiento o proceso por lotes con Save & Run All y checkpoint.
5. Días 5-7: repite lo que te haya ahorrado más tiempo y anota horas de cuota consumidas.

Criterio de parada: si en una semana no te ha ahorrado al menos dos horas frente a tu CPU local, o la cola te hace perder más tiempo del que ganas, Kaggle queda como recurso ocasional y no como pieza de tu flujo.

## Fuentes

- Documentación de Kaggle Notebooks y página de uso eficiente de GPU (cuota, sesiones, disco), leídas a través de las crónicas siguientes.
- Fastero, «Kaggle GPU: Two T4s, About 30 Hours a Week, and the P100 Is Gone» y «Kaggle Notebooks Free GPU», actualizados el 26/12/2026 con reverificación del 25/12/2026.
- Medium, «Kaggle's Free GPUs for AI Experiments: What You Actually Get», 6/11/2026.
- Comparativas Colab frente a Kaggle de axiomi.si y tensorcore.si, noviembre-diciembre de 2026.
- Reel de Blackdarketing, 29/12/2026: la afirmación de partida, no una fuente.
