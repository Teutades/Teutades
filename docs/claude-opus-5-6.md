# Manual completo de Claude Opus 5.6, Sonnet 5.6 y Claude 3D Builds

**Autoría: gitmaster** · Manual original en castellano · 1 de enero de 2027

> Opus 5.6 y Sonnet 5.6 son modelos cerrados de Anthropic, sin pesos públicos ni repositorio GitHub original que bifurcar. Este manual es documentación propia sobre lo que explica el reel, verificado contra el anuncio oficial de Anthropic del 21 de diciembre de 2026 y fuentes públicas, con implantación, ejecución, costes, límites y seguridad.

---

## 1. Qué salió, en una frase

El 21 de diciembre de 2026 Anthropic lanzó **Claude Opus 5.6** (el modelo mayor, para ingeniería compleja, análisis y diseño espacial), **Claude Sonnet 5.6** (el caballo de batalla diario, ahora predeterminado también en el plan gratuito) y **Claude 3D Builds** (un tipo de artefacto nuevo para crear modelos 3D editables y exportarlos a STL, 3MF o STEP).

No es un programa que se instale: son modelos en la nube de Anthropic, accesibles en las aplicaciones de Claude, en Claude Code, en la API y en Amazon Web Services, Google Cloud y Microsoft Foundry.

## 2. El esquema mental

```text
                    ┌─────────────────────────────┐
  tu encargo ──────►│  Opus 5.6  (pensar a fondo) │──► código, análisis, web,
  (texto, foto,     │  Sonnet 5.6 (trabajo diario)│    simulaciones, 3D Builds
   boceto, CAD)    └─────────────────────────────┘
                                  │
              ┌───────────────────┼────────────────────┐
              ▼                   ▼                    ▼
        artefacto web      Claude 3D Builds     código en tu repo
        (simulación,       (modelo editable,    (Claude Code / API)
         interfaz)          STL / 3MF / STEP)
                                  │
                                  ▼
                     tú revisas, pruebas e imprimes
```

La idea clave: **el modelo no genera imagen ni vídeo directamente; escribe el programa que los dibuja**. Las simulaciones de líquidos, las animaciones y las webs del reel son código ejecutándose, no un generador de píxeles. Eso hace el resultado editable y repetible, y también hace que su calidad dependa de que el código sea correcto.

## 3. Lo que afirma el reel frente a lo verificado

| Afirmación del reel | Verificación |
|---|---|
| «Acaba de salir Claude Opus 5.6» | ✅ Cierto. Lanzamiento el 21/12/2026, junto a Sonnet 5.6. |
| «Simulaciones físicas, animaciones, diseños web completos y piezas listas para imprimir en 3D» | ✅ En esencia. Mejora fuerte en visión y razonamiento espacial; imagen y vídeo salen de código que escribe, no de un modelo de imagen. |
| «Entiende el espacio y la física como un diseñador; escribe el código desde cero» | ⚠️ Metáfora de marketing sobre una mejora real: BenchCAD 2.1 (con herramientas) 91,4 % en Opus 5.6 según Anthropic. Entender no es garantizar: hay que probar la pieza. |
| «Cero código: toma el control de tu ratón y teclado para modelar en Blender» | ⚠️ Cierto como demostración de uso de ordenador (ratón y teclado, sin herramientas de código, escena del Golden Gate en Blender). No es la vía recomendada para producir: es lenta y frágil frente a escribir el script de Blender. |
| «Claude 3D Builds: subes un boceto, lo convierte en escultura 3D, calcula cuánto peso aguanta y entrega archivos para imprimir» | ⚠️ Cierto con límites: acepta texto, foto, boceto o CAD y exporta STL/3MF/STEP, pero la estimación de esfuerzo es básica, pieza a pieza, sin uniones ni impactos. Anthropic misma pide probar en la vida real cualquier pieza que cargue peso. Beta solo para Pro, Max y Ultra. |
| «Diseñando interfaces es otra liga: cinco propuestas con microanimaciones» | ⚠️ Capacidad real de artefactos web interactivos; el número de propuestas depende de tu encargo y de tu cuota, no es una función cerrada de «cinco diseños». |
| «En las pruebas oficiales superó a GPT-6.3 Astra en inteligencia general, programación y análisis legal» | ⚠️ Según la tabla de Anthropic: FrontierCode 2.0 57,6 % frente a 44,1 %, índice AA 65 frente a 61, Harvey LAB 2219 frente a 1996. Son cifras del fabricante en su configuración de mayor esfuerzo; en flujos empresariales (AutomationBench) Gemini 4 Neon marca 71 % frente a 63 % de Opus. No gana en todo. |
| «Sonnet 5.6 gratis para tareas del día a día» | ✅ Cierto: es el modelo predeterminado del plan gratuito en claude.ai. Gratis con límites de uso del plan, no ilimitado. |
| «Por las fiestas, límites ×2 en planes de pago hasta el 3 de enero» | ✅ Cierto con condiciones: hasta el doble en Pro, Max, Ultra, Team y Enterprise por puestos elegibles, del 21/12 al 03/01 a las 16:00 hora del Pacífico, para cuentas creadas antes del 21/12 a las 10:00 PT. |
| «Opus 5.6 ya está en el plan de 20 dólares» | ✅ En planes de pago de la app (Pro en adelante). En API se paga por token, ver §5. |

## 4. Qué modelo para qué trabajo

| | Opus 5.6 | Sonnet 5.6 |
|---|---|---|
| ID en la API | `claude-opus-5-6` | `claude-sonnet-5-6` |
| Precio API (1M tokens entrada/salida) | 4 $ / 20 $ | 2 $ / 10 $ |
| Modo rápido | 8 $ / 40 $, hasta 2,5× velocidad (Google Cloud primero) | — |
| Contexto / salida máxima | 1 millón / 128.000 | 1 millón / 128.000 |
| Corte de conocimiento | octubre de 2026 | octubre de 2026 |
| Acceso en la app | planes de pago | gratuito (predeterminado) y de pago |
| Para qué | ingeniería larga, documentos densos, diseño espacial y 3D, revisión a fondo | volumen diario: informes, revisiones, correcciones, conversación |

Regla práctica: **Sonnet para producir, Opus para decidir y revisar**. Sonnet 5.6 cuesta la mitad por token y, según Anthropic, supera al Opus de la generación anterior en varias pruebas; Opus se reserva para cuando el error sale caro.

## 5. Implantación paso a paso

### 5.1 En la aplicación de Claude (sin código)

1. Entra en claude.ai o en la app de escritorio/móvil con tu cuenta.
2. En el plan gratuito ya estás en Sonnet 5.6 por defecto; no hay que tocar el selector.
3. Con plan de pago, elige Opus 5.6 en el selector de modelo para los encargos complejos.
4. Para 3D Builds necesitas Pro, Max o Ultra (beta): describe la pieza o sube foto, boceto o CAD, pide el artefacto 3D, refina en el chat y exporta STL, 3MF o STEP.

### 5.2 En Claude Code

1. Actualiza Claude Code a la última versión.
2. Selecciona el modelo con `/model` (Opus 5.6 para arquitectura y revisión, Sonnet 5.6 para implementar).
3. Ajusta el esfuerzo: en Sonnet, esfuerzo bajo abarata y sigue rindiendo más que Sonnet 5.5 según Anthropic; en Opus, esfuerzo alto para lo difícil.
4. Ojo al coste oculto: Sonnet 5.6 en Claude Code consume en torno a un 10 % más que 5.5 a esfuerzo por defecto porque trae más herramientas al contexto.

### 5.3 Por API

```python
# Ejemplo mínimo con el SDK oficial de Anthropic (Python)
# La clave va en la variable de entorno ANTHROPIC_API_KEY, nunca en el código.
import anthropic

cliente = anthropic.Anthropic()

respuesta = cliente.messages.create(
    model="claude-sonnet-5-6",      # o "claude-opus-5-6" para lo complejo
    max_tokens=4096,
    messages=[{"role": "user", "content": "Resume este documento en 10 líneas: ..."}],
)
print(respuesta.content[0].text)
```

Detalles que cambian en esta generación:

- **El pensamiento va siempre activado** en ambos modelos; una petición que intente apagarlo devuelve error. Si venías de Sonnet 5.5 sin pensamiento, pon esfuerzo bajo y sube `max_tokens`.
- Soportan *preserved thinking* y *summarized thinking* en la plataforma.
- Retención de datos: en la plataforma de autoservicio, 30 días y borrado posterior salvo casos limitados. Cero retención (ZDR) para empresas con relación comercial o vía nube, con el marco Enterprise Frontier Safeguards.
- Anthropic declara que no entrena con datos de clientes comerciales sin permiso explícito.

## 6. Claude 3D Builds a fondo

Flujo de trabajo recomendado:

```text
describir / boceto / foto / CAD
        │
        ▼
modelo 3D en el artefacto ──► rodear partes y pedir ediciones
        │                      vistas despiezadas y secciones
        ▼
estimación básica de física y tensiones
        │
        ▼
exportar STL / 3MF / STEP ──► laminador o CAD ──► imprimir prueba
        │
        ▼
probar la pieza real antes de fiarle carga
```

- **Formatos**: STL y 3MF para imprimir, STEP para seguir en CAD paramétrico.
- **Límites declarados**: la prueba de esfuerzo estima dónde podría doblarse o romperse, evalúa una pieza cada vez y no considera uniones, volcaduras ni impactos.
- **Rechazos**: armas y personajes con derechos de autor quedan fuera.
- **Encaje con lo que ya tienes**: frente a Text to CAD (código build123d editable y versionable), 3D Builds gana en inmediatez visual y pierde en control paramétrico; para repuestos con tolerancias, el código sigue mandando. Para expositores, soportes y prototipos de comercio, 3D Builds es el camino corto.

Encargo de ejemplo, listo para copiar:

```text
Crea un artefacto 3D Builds de un soporte de pared para una tablet de
10 pulgadas: base de 180 × 25 mm, labio frontal de 12 mm, dos agujeros
para tornillo de 4 mm separados 120 mm, paredes de 3 mm pensadas para
imprimir en PLA sin soportes. Muéstrame la sección transversal y dime
qué parte sufriría más con la tablet apoyada. Exporta en 3MF y STEP.
```

## 7. Simulaciones, webs e imagen por código

- Pide siempre el artefacto ejecutable, no una descripción: «entrégame la simulación funcionando en un artefacto, con controles de gravedad y viscosidad».
- Para webs: pide propuestas comparables con el mismo contenido y criterios de aceptación (móvil primero, accesibilidad, sin librerías pesadas), y elige sobre la marcha; cada propuesta consume cuota.
- Para Blender: prefiere el script de Python de Blender frente al control de ratón; el script se versiona, se repite y se corrige. El modo ratón-teclado es demostración de uso de ordenador, no cadena de producción.
- Verifica el código generado como cualquier código de terceros: leerlo, ejecutarlo en entorno controlado y probar los casos límite.

## 8. Salvaguardas que te van a tocar

Anthropic estrenó clasificadores más estrictos, y conviene conocerlos antes de que te sorprendan en clase o con un cliente:

- **Biología**: Opus 5.6 alcanza el umbral CB-2 de su política de escalado; peticiones bloqueadas se redirigen a Opus 5 (Sonnet 5.6, a Sonnet 5.5), con aviso. Habrá falsos positivos en trabajo legítimo.
- **Criptografía y matemáticas afines**: la mayoría de la investigación en criptografía, teoría de números, complejidad y algoritmos cuánticos se redirige a la generación 5.5. Si tu trabajo es defensivo, cuenta con fricción.
- **Pretraining de LLM**: solo Opus 5.6 bloquea investigación de datos, tokenizadores, arquitecturas, optimizadores y escalado de preentrenamiento (menos del 0,1 % de sesiones según Anthropic). No bloquea código general, ML tradicional, fine-tuning ni seguridad de IA ajena al preentrenamiento.
- **Ciberseguridad**: mismos clasificadores que en 5.5 contra, por ejemplo, escribir exploits. El trabajo defensivo tiene vía de verificación (Cyber Verification Program, nivel Defense Access con menos falsos positivos). Para laboratorio y docencia, plantea los encargos en clave defensiva y con autorización escrita del objetivo.
- **Imágenes dañinas**: clasificador en las apps sin redirección.

Lectura práctica: si una respuesta llega «de un modelo anterior» con aviso, no es un fallo tuyo; es la salvaguarda actuando. Reformula en clave defensiva o cambia de modelo a propósito.

## 9. Seguridad, privacidad y RGPD

- **Nada es local**: texto, fotos, bocetos y documentos viajan a la nube de Anthropic o a la nube que contrates. Datos de alumnado y clientes, solo con base legal, contrato de encargado y, si aplica, ZDR.
- **Pesos cerrados**: no hay versión autoalojada; la soberanía total sigue siendo tu stack local (Ollama y compañía). Opus/Sonnet son el acelerador, no el cimiento.
- **Dependencia de proveedor**: precios, límites y salvaguardas cambian por decisión de Anthropic. Mantén los encargos y artefactos exportados en formatos abiertos (Markdown, STEP, código en tu repo) para poder cambiar de motor.
- **Propiedad intelectual**: lo que generes puede parecerse a obras existentes; en 3D Builds ya rechazan personajes con derechos. Revisa antes de vender o publicar.
- **Piezas que cargan peso**: la estimación del modelo no sustituye cálculo ni prueba real. Imprime, prueba con carga creciente y documenta.

## 10. Costes en humano

- Plan gratuito: Sonnet 5.6 con límites de uso; suficiente para probar y para trabajo diario ligero.
- Plan de pago de la app: Opus 5.6 y 3D Builds (beta) desde Pro; límites ×2 solo hasta el 03/01/2027 en cuentas elegibles.
- API: Opus 4/20 $ y Sonnet 2/10 $ por millón de tokens de entrada/salida. Un documento denso de 200.000 tokens de entrada con 5.000 de salida cuesta en Sonnet unos 0,45 $ y en Opus unos 0,90 $; el contexto de 1 millón es capacidad, no obligación de llenarlo.

## 11. Prueba de 7 días con criterio de parada

1. Día 1: mismo encargo real en Sonnet (gratis) y Opus; anota calidad, tiempo y cuota consumida.
2. Días 2-3: una simulación o web de tu curso como artefacto, con criterios de aceptación escritos antes.
3. Día 4: una pieza 3D Builds sencilla, exportada e impresa; mide tolerancias contra lo pedido.
4. Día 5: revisión de código propio con Opus frente a tu revisión habitual; cuenta hallazgos reales y falsos positivos.
5. Día 6: prueba una salvaguarda con un encargo defensivo legítimo y documenta la fricción.
6. Día 7: decide con cifras: qué trabajos se quedan en Sonnet gratis, cuáles justifican Opus de pago y cuáles no salen de tu IA local.

Criterio de parada: si en una semana no ahorra tiempo medible en dos trabajos reales, quédate con el plan gratuito y tu stack local.

## 12. Encaje con tu taller

- **Docencia**: ejemplo redondo de «imagen por código» frente a generador de imagen, y de artefacto editable frente a captura bonita.
- **Comercio de proximidad**: webs de negocio con propuestas comparables, expositores y soportes impresos en local, simulaciones para explicar procesos.
- **Tu arquitectura**: n8n + SuiteCRM + Ollama sigue siendo el sistema determinista y auditable; Opus/Sonnet entran como cerebro externo para lo que el modelo local no alcanza, con aprobación humana y datos mínimos.
- **3D**: 3D Builds para prototipar rápido, Text to CAD para pieza paramétrica seria, y tu impresora como juez final.

---

*Fuentes: anuncio oficial de Anthropic «Introducing Claude Opus 5.6 and Claude Sonnet 5.6» (21/12/2026) y cobertura pública del lanzamiento verificada el 01/01/2027. Las cifras de benchmarks son las publicadas por Anthropic en su configuración de mayor esfuerzo salvo donde se indica medición independiente.*
