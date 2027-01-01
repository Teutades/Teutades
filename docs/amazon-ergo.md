# Amazon Ergo, el modelo de pesos abiertos de Amazon — manual completo

> Autoría: gitmaster. Manual original en castellano, escrito el 1 de enero de 2027 a partir de un reel de El Dato Tech (3/12/2026) y verificado contra fuentes de AWS y crónicas citadas al final. Ergo vive como pesos descargables en Hugging Face y como servicio en Amazon Bedrock, no como repositorio de código en GitHub: no hay original que bifurcar, así que este manual es la pieza que queda en GitHub.

## 1. Qué es, en una frase

Amazon Ergo es el primer modelo de pesos abiertos de Amazon: un gigante de mezcla de expertos pensado para programar y para agentes de larga duración, que puedes descargar gratis y ejecutar en tu infraestructura o consumir en Amazon Bedrock a 1 dólar por millón de tokens de entrada.

## 2. Esquema mental

```text
EL REEL: «Amazon suelta a su bestia»
  1,1 billones de parámetros · 1 millón de tokens de contexto
  supera a la competencia en código · 400+ tok/s en chips Amazon
  gratis de descargar y usar en tus proyectos
                    │
                    ▼
LO VERIFICADO (1/1/2027)
  MoE: 1,1 billones totales, 55.000 millones activos por token (5 %)
  Contexto 1 millón · salida 128.000 · solo texto
  Pesos en Hugging Face: 626 GB (MXFP4) a 2,22 TB (BF16)
  Bedrock: 1 $ entrada / 3 $ salida por millón, Trainium3
  Licencia propia Amazon, no Apache ni MIT
                    │
                    ▼
LA CUENTA QUE IMPORTA
  Gratis el modelo ≠ gratis ejecutarlo
  Descargarlo pide clúster de GPU; en Bedrock pagas por token
  Para una VM en CPU o un portátil: no cabe, ni de lejos
```

La idea que hay que quedarse: Ergo es la jugada de Amazon en la guerra de 2027, regalar el modelo para vender el cómputo donde corre, Bedrock sobre sus chips Trainium. El modelo es de verdad y la licencia permite uso comercial, pero «descargable» no significa «ejecutable en casa»: la descarga más pequeña ocupa 626 GB.

## 3. El reel frente a lo verificado

| Lo que dice el reel | Lo verificado el 1/1/2027 |
|---|---|
| «Presentado el 1 de diciembre en AWS re:Invent en Las Vegas, su primer modelo de pesos abiertos» | Correcto. Presentado el 1/12/2026 en re:Invent, desarrollado por Amazon Frontier Model Research, para programación y agentes empresariales de larga duración. |
| «1,1 billones de parámetros, 55.000 millones activos por token, memoria de 1 millón de tokens» | Correcto. Mezcla de expertos (MoE) con 256 expertos por capa, 8 activos más uno compartido; contexto de 1 millón de tokens y salida máxima de 128.000. Solo texto, sin imagen ni audio. |
| «74,2 % en DeepSWE, primero entre los modelos abiertos de Estados Unidos» | Es la cifra publicada por Amazon. Ergo encabeza los siete benchmarks de código que reporta entre pesos abiertos de EE. UU., pero son mediciones del fabricante, no una tabla independiente. |
| «Más de 400 tokens por segundo en los chips Trainium3» | Correcto en Bedrock, según AWS, con un modo Turbo en vista previa limitada que promete 2.200 tok/s. Esa velocidad es en su nube y su silicio, no en tu hardware. |
| «1 dólar por millón de tokens de entrada y cualquiera puede descargarlo gratis, modificarlo y usarlo en productos comerciales» | A medias, y ahí está el asterisco: en Bedrock son 1 $ de entrada y 3 $ de salida por millón (caché 0,03 $ lectura). Los pesos son gratis bajo licencia propia de Amazon, con uso comercial permitido, pero la descarga menor pesa 626 GB y ejecutarla pide un clúster. |

## 4. Ficha técnica verificada

- **Arquitectura:** transformer MoE de 64 capas, 1,1 billones de parámetros totales, 55.000 millones activos por token.
- **Contexto:** 1 millón de tokens de entrada, 128.000 de salida. Corte de conocimiento: junio de 2026.
- **Modalidad:** solo texto. Nada de visión ni audio.
- **Pesos:** en Hugging Face, cuenta Amazon-FMR, en tres precisiones: MXFP4 (626 GB), MXFP8 (1,17 TB) y BF16 (2,22 TB). Soporte de vLLM y SGLang desde el primer día; ajuste fino con recetas en SageMaker AI.
- **Servicio:** Amazon Bedrock, identificador `amazon.ergo-1.0`, solo inferencia entre regiones (perfil Global o US Geo, este último un 10 % más caro). También dentro de Kiro, la herramienta de programación de Amazon.
- **Precio Bedrock:** 1 $/millón entrada, 3 $/millón salida, 0,03 $ lectura de caché y 1,25 $ escritura. Con retención cero de datos e indemnización de propiedad intelectual de AWS sobre las salidas, solo en Bedrock.
- **Licencia:** Amazon Ergo Open-Weights License, propia, no Apache 2.0 ni MIT. Permite descargar, ejecutar, ajustar, modificar, redistribuir y uso comercial, sujeta a la política de uso aceptable. Excepción: quien lo ofrezca como servicio de modelos a terceros (Model-as-a-Service) facturando más de 20 millones de dólares al año necesita acuerdo escrito aparte. No se publican datos de entrenamiento ni código de entrenamiento: pesos abiertos, no código abierto.

## 5. Las dos vías de uso

### Vía A: Bedrock, pagar por token

La vía realista para casi todo el mundo. Creas cuenta AWS, activas el modelo en Bedrock y lo llamas por API (Responses, Chat Completions, Converse o InvokeModel) con el perfil de inferencia entre regiones. Pagas por lo que consumes y AWS pone los Trainium3. Ojo con la residencia de datos: no hay inferencia limitada a una región europea, el perfil Global puede procesar fuera del EEE, así que nada de datos personales de clientes o alumnado sin revisar el RGPD y el contrato de encargado de tratamiento.

Coste en humano: una tarea de agente que consuma 2 millones de tokens de entrada y 200.000 de salida cuesta unos 2,6 $. Barato por tarea, pero un agente en bucle sin tope puede quemar cientos de dólares en una noche: pon presupuesto y alarmas de facturación antes de soltarlo.

### Vía B: pesos propios, pagar el clúster

Descargas de Hugging Face y sirves con vLLM o SGLang. La cuenta honesta: 626 GB de pesos en la precisión menor piden varias GPU de gama alta con memoria suficiente para pesos más caché KV de un contexto de 1 millón; hablamos de un servidor de decenas de miles de euros o de alquilar GPU por horas. A cambio: datos que no salen de tu casa, sin coste por token y ajuste fino con tus datos. Es la vía de empresas con clúster NVIDIA propio o requisitos estrictos de residencia, no la de un laboratorio doméstico.

## 6. Implantación paso a paso (Bedrock)

1. Cuenta AWS con facturación y alarma de presupuesto puesta antes de nada.
2. En la consola de Bedrock, solicitar acceso al modelo Ergo y anotar el perfil de inferencia entre regiones que usarás.
3. Crear credenciales IAM acotadas solo a invocar ese modelo, nunca la cuenta raíz ni claves en el código.
4. Probar con una llamada corta y medir tokens y latencia reales antes de conectar ningún agente.
5. Conectar tu agente (Kiro u otro compatible con la API) con tope de gasto por tarea y registro de cada llamada.
6. Revisar dónde se procesan los datos y dejar por escrito qué puede viajar a Bedrock y qué no.

## 7. Encargos de ejemplo para probarlo

- «Lee este repositorio, encuentra por qué falla la suite de tests y propón el parche mínimo con su explicación, sin tocar nada todavía.»
- «Migra este módulo a la nueva versión de la biblioteca, tarea a tarea, parando a pedirme aprobación antes de cada cambio de API pública.»
- «Resume estos 40 documentos en una tabla con fuente por fila y marca lo que no puedas verificar.»

## 8. Seguridad y límites que el reel no cuenta

- **Pesos abiertos no es código abierto:** sin datos ni código de entrenamiento, y licencia propia con la cláusula de los 20 millones para servicios de modelos. Lee la licencia entera antes de montar un producto encima.
- **Benchmarks del fabricante:** el 74,2 % en DeepSWE y el primer puesto entre abiertos de EE. UU. son cifras de Amazon. Hasta que haya medición independiente, trátalas como afirmación, no como hecho.
- **Solo texto:** si tu flujo necesita ver capturas o documentos escaneados, Ergo no es la pieza; toca OCR o un modelo de visión delante.
- **Contexto gigante, coste gigante:** 1 millón de tokens caben, pero cada llamada los factura. La caché ayuda si repites prefijo; si no, el contexto largo es la forma más rápida de quemar presupuesto.
- **Agente con manos:** conectado a terminal y repositorio, Ergo ejecuta con tus permisos. Rama separada, aprobación humana en cambios y nada de credenciales de producción en su alcance.
- **Residencia de datos:** sin inferencia en región europea en Bedrock a fecha de este manual, el RGPD manda: datos personales fuera salvo contrato y evaluación que lo cubran.

## 9. Encaje con un stack local y soberano

Para una IA local en CPU con Ollama, Ergo no encaja como modelo residente: no cabe. Encaja como **escalón de nube barato para código** cuando el modelo local se queda corto en una tarea larga de programación, siempre con datos no sensibles y tope de gasto. La arquitectura sana: lo diario y privado en local, Ergo en Bedrock para el trabajo pesado de código sin datos de clientes, y los pesos propios solo el día que haya clúster GPU que los merezca. Como ejemplo docente es redondo: explica MoE, por qué activos no es totales, y por qué «gratis» en IA suele significar que el negocio está en otra capa.

## 10. Prueba de 7 días con criterio de parada

1. Día 1: cuenta, presupuesto con alarma y primera llamada medida.
2. Días 2-3: dos tareas reales de código acotadas, comparando resultado y coste contra tu modelo habitual.
3. Días 4-5: una tarea larga de agente con aprobación por pasos y registro de gasto.
4. Día 6: revisión de licencia y de residencia de datos por escrito.
5. Día 7: decisión. Si no gana en calidad por euro en tus tareas, o el coste se descontrola sin topes, se apaga y se queda el stack local.

## 11. Fuentes

- Reel de El Dato Tech, 3/12/2026 (la afirmación de partida).
- AWS Builder Center, «Amazon Ergo: el modelo open-weights de AWS para agentes de código», 21/12/2026.
- AWS Builder Center, «Amazon Ergo-1.0: un modelo de código con pesos abiertos y también en Bedrock», 17/12/2026, actualizado el 31/12/2026.
- Crónicas de diciembre de 2026 sobre el lanzamiento en re:Invent, tamaños de descarga y licencia, contrastadas entre sí.

Precios y condiciones a 1/1/2027; verificar en AWS antes de contratar, porque cambian.
