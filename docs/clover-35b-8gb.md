# Clover 35B-A3B con solo 8 GB de VRAM

> Guía en castellano del reel de @rickbjia. Repositorio original: [RicardoBertran/clover-35b-guia-8gb](https://github.com/RicardoBertran/clover-35b-guia-8gb) (MIT), con instalación paso a paso, configuración y prompts. Fork pendiente por el límite secundario de creación de GitHub del 25/12/2026.

## Qué anuncia

Un modelo MoE de 35.000 millones de parámetros con 3.000 millones activos por token (A3B) ejecutándose en una RTX 5060 Laptop de 8 GB de VRAM apoyándose en la RAM del sistema, a más de 30 tokens por segundo según la prueba del reel. Lo probaron escribiendo una historia con instrucciones concretas y como agente creando y guardando un videojuego Pong en el ordenador, con errores incluidos y mostrados.

```text
35B totales ──MoE──► 3B activos/token ──► cabe en 8 GB VRAM + RAM
                                            │
                              llama.cpp / GGUF ──► >30 tok/s (según el reel)
```

## Por qué encaja

- **IA local sin gráfica grande:** la misma filosofía del instalador IA local —modelo según hardware—, llevada a un MoE grande en portátil modesto.
- **Laboratorio:** portátiles i7 con más de 64 GB de RAM son candidatos ideales para descargar capas a RAM; en la máquina SuiteCRM sin GPU el cuello de botella será la CPU, no la memoria.
- **Aula:** ejemplo perfecto de cuantización GGUF, MoE y offload a RAM frente a «hace falta una gráfica enorme».

## Cautelas

- Cifras del reel, no verificadas en nuestro hardware: velocidad y calidad dependen de cuantización, contexto y cuánto se descargue a RAM.
- Un agente que escribe archivos en tu ordenador exige permisos acotados y carpeta de trabajo desechable, igual que con OpenCode.
- Revisar licencia del modelo Clover y origen de los pesos antes de uso comercial; la guía del repo es MIT, el modelo puede no serlo.
