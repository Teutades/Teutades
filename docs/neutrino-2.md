# Neutrino-2: razonamiento local de 26,4B en 4,8 GB

Guía en castellano sobre el modelo del reel de V-System del 26/12/2026. Autoría: gitmaster.

## Qué es

Neutrino-2 es una versión comprimida por Fermion Research de Inkling-2-Mini, modelo de razonamiento con arquitectura en bucle de Thinking Machines Lab. No es un modelo entrenado desde cero: es una cuantización extrema, por debajo de 2 bits por peso, con kernels propios.

- Pesos en Hugging Face: FermionResearch/Neutrino-2, creado el 23/12/2026.
- Tamaño: 4,80 GB para GPU NVIDIA y 4,84 GB para Apple silicon, frente a 19,53 GB de la publicación oficial y 52,14 GB en 16 bits. La compresión «11 veces» del reel se mide contra los 16 bits; contra la publicación oficial son unas 4 veces.
- Contexto: 131.072 tokens, con compresión de caché KV propia (Fermion-KV).
- Instalación: `pip install -U fermion-research`, después `fermion doctor`, `fermion chat neutrino-2` o `fermion serve neutrino-2` para una API local compatible con OpenAI en 127.0.0.1.
- Plataformas: Mac con Apple silicon y macOS 26 o posterior, y GPU NVIDIA Turing o posterior en Linux y Windows. Linux o Windows solo con CPU no están soportados para este modelo en esta versión.
- Agente Collider: interfaz de agente de código abierto Apache-2.0 en github.com/fermionresearch/collider, compatible también con otros servidores locales compatibles con OpenAI.

## Lo afirmado frente a lo verificado

El reel afirma 98,8 % de precisión conservada y más de 100 tokens/s en un MacBook Air básico de 16 GB. Las cifras existen en el material de Fermion, con matices:

- El 98,8 % es la media de 9 benchmarks propios (86,97 % frente a 88,01 % del original, 11.689 prompts). En GPQA-Diamond la caída es de casi 7 puntos, del 85,6 % al 78,8 %. No hay replicación independiente publicada ni pruebas de repositorio tipo SWE-bench.
- Los 102,1 tokens/s son en un MacBook Air M5 de 16 GB, en salida estructurada y con decodificación especulativa; la base sin ella es 44,4 tokens/s y la media en matemáticas, unos 80,5.
- Los 6,3 GB de RAM con contexto completo son medición del fabricante en ese equipo.
- Usuarios han reportado bucles de repetición en sesiones de agente, pese a que Fermion no detectó ninguno en su evaluación.

## Licencia

Los pesos no son software libre: Fermion Community License 1.1. Gratis para uso personal, investigación y educación, y para organizaciones con menos de 1 millón de dólares de ingresos y de financiación; por encima, licencia comercial. Prohíbe usar pesos, salidas o activaciones para entrenar otros modelos no derivados. El modelo base es Apache-2.0 y Collider también, pero el runtime de Neutrino-2 es cerrado y el formato de pesos es propietario: no carga en Ollama, llama.cpp ni LM Studio.

## Riesgos

- Runtime cerrado instalado por pip: código compilado sin auditar ejecutándose con tus permisos y acceso a tu código. Instalar en entorno desechable y revisar antes de darle proyectos reales.
- Agente con herramientas y MCP: sin aprobación humana puede repetir llamadas o tocar ficheros en bucle. Limitar permisos, copias previas y parada manual.
- Licencia con tope comercial y prohibición de destilación: no encaja como base libre para alumnado ni para producto.
- Sin soporte CPU x86: no sirve en un servidor sin GPU.

## Encaje

Como idea, encaja con la IA local privada: razonamiento fuerte sin nube y API local compatible con OpenAI para agentes. Como pieza de un stack propio en CPU, hoy no: exige Apple silicon o GPU NVIDIA y runtime cerrado. Para docencia es un buen ejemplo de compresión extrema y de leer la letra pequeña: tamaño, benchmark medio y velocidad máxima no cuentan toda la historia.
