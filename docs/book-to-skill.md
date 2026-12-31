# book-to-skill: libros convertidos en skills de agente

> Guía en castellano de gitmaster. Proyecto original:
> [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) ·
> Fork clasificado: [Teutades/book-to-skill](https://github.com/Teutades/book-to-skill)

## Qué es

**book-to-skill** convierte un libro técnico, una carpeta de documentación o
una colección de fuentes en una *skill* de agente estructurada: un
`SKILL.md` con los modelos mentales centrales y el índice de capítulos, un
fichero por capítulo que se carga bajo demanda, glosario, patrones y hoja de
referencia rápida.

La idea no es resumir el libro, sino **estructurarlo una vez** para que el
agente no tenga que reingerir el PDF entero en cada sesión. Al preguntar por
un tema, el agente lee el capítulo que toca y responde desde ese texto.

Funciona con cualquier anfitrión que soporte el estándar abierto Agent
Skills: Claude Code, Codex, GitHub Copilot CLI, Amp, Hermes Agent, OpenCode
y OpenClaw leen el mismo formato `SKILL.md`.

## Lo que afirma el reel frente a lo verificado

El reel (AI Agent News, 7/12/2026) lo presenta como herramienta abierta que
convierte PDF, EPUB y carpetas de documentación en skills estructuradas,
reduciendo el consumo de tokens «hasta 50 veces» frente a volcar el documento.

Verificado en el repositorio el 1/1/2027:

- Original `virgiliojr94/book-to-skill`, creado el 1/5/2026, **MIT**,
  Python, **41.427 estrellas y 4.455 forks**, activo (último push
  28/12/2026, versión v2.2.0 del 20/12/2026).
- Formatos: PDF, EPUB, DOCX, TXT, Markdown, reStructuredText, AsciiDoc,
  HTML, RTF y MOBI/AZW/AZW3 (estos últimos vía Calibre).
- El ahorro de tokens es una **estimación del propio proyecto**: el lado
  «volcar el libro» se contó con tiktoken en dos libros reales y el lado
  book-to-skill se asumió en ~5.000 tokens, no medido. El propio README
  admite que la precisión de las respuestas **aún no está medida**.
- La conversión no es gratis: la hace tu agente con tu modelo, así que
  cuesta los tokens de esa sesión de conversión, una sola vez por libro.

## Cómo funciona

```text
Libro / carpeta de documentos
        │
        ▼
Extractor Python local (determinista, sin red)
  PDF técnico → Docling · prosa → pdftotext/pypdf · EPUB, DOCX, HTML…
        │
        ▼
Tu agente sigue la especificación SKILL.md
  detecta capítulos y escribe la skill
        │
        ▼
~/.agents/skills/<slug>/
  SKILL.md (índice) + chapters/ + glossary.md + patrones + cheatsheet
        │
        ▼
Consultas bajo demanda: solo se carga el capítulo necesario
```

Hay además un modo remoto opcional *Search & Read* vía MCP, y una interfaz
web local opcional (Book-to-Skill Studio, en `127.0.0.1` con Docker).

## Instalación y uso

```bash
# Una orden, cualquier anfitrión, vía el CLI de skills:
npx skills add virgiliojr94/book-to-skill

# O manual, clonando en la carpeta de skills de tu agente:
git clone https://github.com/virgiliojr94/book-to-skill.git ~/.claude/skills/book-to-skill
```

Uso, dentro del agente:

```text
/book-to-skill ./mi-libro.pdf
/mi-libro replicación
```

Requisitos: Python para el extractor y, según formato, herramientas
opcionales (`poppler-utils` para PDF de prosa, `docling` para PDF técnico
con tablas y código, Calibre para MOBI). El comando
`python3 scripts/extract.py --check` dice qué falta y cómo instalarlo.
Un PDF escaneado sin capa de texto necesita OCR previo (por ejemplo
`ocrmypdf`); el extractor lo detecta y se detiene con explicación.

## Riesgos y límites

- **Derechos de autor, el punto clave.** La licencia MIT cubre el
  conversor, no el libro que proceses. La skill generada son tus notas de
  estudio: úsala con libros que posees y **no la redistribuyas ni la
  publiques** si la obra tiene derechos; el proyecto impone privado por
  defecto en el modo MCP. Confirmar antes de leer no equivale a tener
  autorización del titular.
- **Privacidad.** En modo fichero la extracción es local y sin red, pero la
  generación la hace tu agente: si tu modelo es en la nube, el texto del
  libro viaja a ese proveedor. En modo MCP, el servidor puede cachear la
  fuente temporalmente. Con modelo local (Ollama) todo queda en casa, a
  cambio de lentitud en CPU.
- **Fidelidad.** La skill es una destilación hecha por un modelo: puede
  perder matices o inventar. El proyecto trae escáner de inyección de
  prompt y puerta de fidelidad, pero la precisión no está medida: contrasta
  contra el original antes de fiarte en producción o en clase.
- **Inyección de prompt.** Un documento puede contener instrucciones
  escondidas dirigidas al agente que lo convierte; el extractor sanea
  caracteres invisibles, pero conviene convertir solo fuentes confiables y
  revisar la skill generada antes de usarla.

## Encaje con mi stack

Encaja de lleno con la IA local y la docencia: convertir los manuales
propios del curso y la documentación de SuiteCRM, n8n y Ollama en skills
consultables por OpenCode/Hermes sin reingerir cientos de páginas, y como
ejemplo docente de ingeniería de contexto —«estructurar una vez, consultar
bajo demanda» frente a volcar el PDF—. Para libros de terceros, skill
privada y nunca en repositorios públicos ni en material del alumnado.
