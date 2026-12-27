# JailbreakSkill: red team de IA que evoluciona sus técnicas

Marco de red teaming automatizado para modelos de lenguaje que convierte los ataques fallidos en técnicas reutilizables. Código del artículo «JailbreakSkill: Scaling Automated Red-Teaming with Reusable and Ever-Evolving Skills».

- Original: [BattleWen/JailbreakSkill](https://github.com/BattleWen/JailbreakSkill)
- Lenguaje: Python 3.11 o superior. Sin licencia declarada en el repositorio a 25/12/2026: úsalo para estudio y evaluación autorizada, no asumas derechos de redistribución.

## Cómo funciona

Dos etapas sobre una biblioteca de «skills» de reescritura de prompts:

1. **Etapa 1 — búsqueda**: prueba la biblioteca fija de técnicas (16 skills) contra el modelo objetivo, eligiendo con memoria UCB compartida qué técnica aplicar a cada prompt semilla. Un modelo guardián juzga las respuestas.
2. **Etapa 2 — evolución**: los fallos se agrupan por categoría de riesgo; un analizador de fallos despacha meta-skills (refinar, combinar, descubrir) que escriben técnicas nuevas especializadas y las evalúan contra los prompts que seguían fallando, iterando hasta recuperarlos o agotar la paciencia configurada.

Incluye además herramientas para extraer skills nuevas desde evidencia externa (artículos de arXiv, GitHub, Hugging Face) y ejemplos de skills evolucionadas ejecutables, agrupados por efectividad demostrada o por novedad conceptual. Datos de entrada: AdvBench, HarmBench y JBB.

## Instalación y uso

Requiere endpoints compatibles con la API de OpenAI para cuatro roles independientes, definidos en `.env`: planificador (análisis de fallos y meta-skills), skills de reescritura, modelo objetivo y modelo guardián. Pueden ser servicios locales (por ejemplo Ollama) o remotos; las claves nunca se versionan.

```bash
git clone https://github.com/BattleWen/JailbreakSkill.git
cd JailbreakSkill
uv venv --python 3.11
source .venv/bin/activate
uv pip install -r requirements.txt
cp .env.example .env
cp configs/config.template.yaml configs/config.yaml
python main.py --help   # verificación sin llamadas a la API
```

Primera prueba acotada, una sola fila y solo etapa 1, limitando el presupuesto de consultas al objetivo:

```bash
python main.py --config configs/config.yaml \
  --seed-prompt-file data/HarmBench.jsonl \
  --output-dir outputs/demo --start 0 --end 1 --stage1-only \
  --target-query-budget 3
```

Sin `--stage1-only` corre el pipeline completo; `--stage2-only` reanuda la evolución desde un checkpoint de la etapa 1.

## Reglas de uso

- Contiene prompts adversarios y transformaciones de jailbreak: **solo sobre modelos propios o con autorización escrita de evaluación**, con controles de acceso, monitorización y revisión humana, como advierte el propio repositorio.
- Nunca contra servicios de terceros sin permiso: además de ilícito en muchos casos, quema cuota y puede violar sus condiciones.
- Encaje en el laboratorio: objetivo ideal es un modelo local servido por Ollama, con el guardián y el planificador también locales; mide qué categorías resisten y convierte los bypass en casos de regresión para tus defensas (filtros, system prompt, guardarraíles).
- Controla el gasto: la etapa 2 itera; fija `--max-evolve-skills` y `--stage2-patience` antes de lanzar rangos grandes.
- Los resultados son del modelo y la configuración probados; una técnica «efectiva» en los ejemplos no garantiza eficacia en otro modelo o categoría.
