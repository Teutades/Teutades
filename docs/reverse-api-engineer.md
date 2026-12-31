# Reverse API Engineer (rae): convertir una web sin API en un cliente tipado

Guía en castellano de gitmaster, verificada el 31/12/2026 contra el repositorio
original y su documentación oficial.

- Original: [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
- Fork clasificado: [Teutades/reverse-api-engineer](https://github.com/Teutades/reverse-api-engineer)
- Licencia: MIT. Documentación oficial: https://reverseapi.dev/docs/

## Qué es

Reverse API Engineer (`rae`) automatiza el ritual de DevTools que conoce quien ha
raspado una web: abrir la pestaña de red, encontrar la llamada XHR que devuelve el
JSON que quieres, copiarla como cURL y convertirla poco a poco en un script.

El flujo tiene dos trabajos separables:

1. **Captura**: tú navegas la web o un agente lo hace por ti, y el tráfico queda
   grabado en un fichero HAR con las peticiones que el frontal hace a su servidor.
2. **Ingeniería**: el modelo lee esa grabación, escribe un cliente tipado contra
   esos mismos endpoints internos y comprueba que funciona.

No crea una API alojada: entrega **código cliente que ejecutas tú**, en Python
(por defecto), JavaScript, TypeScript, Go, Java, C#, PHP, Ruby, C o PowerShell.
Para Python, JavaScript y TypeScript puede generar además una CLI o un servidor
MCP por sitio, para conectarlo a tu agente y preguntarle en lenguaje natural.

## Lo que afirma el reel frente a lo verificado

El reel (Zero Code AI, 24/12/2026) dice: ha acabado con las APIs de pago,
convierte casi cualquier web en API propia, el agente navega solo, escribe la API
en Python, JavaScript y ocho lenguajes más, se conecta a Claude, si cambia el
diseño sigue funcionando porque no lee la pantalla, sirve para precios, empleo,
coches o catálogos, las webs muy protegidas pueden bloquearlo y el programa es
gratis pero trabaja con tu plan de Claude.

Verificado en el repositorio el 31/12/2026:

- Original de `kalil0321`, creado el 23/12/2025, licencia MIT, Python,
  **17.201 estrellas y 1.586 forks**. Activo: último empuje el 28/12/2026 y
  versión **v0.20.0** ese mismo día.
- Los diez lenguajes de salida constan en la documentación oficial, igual que la
  CLI y el servidor MCP opcionales por sitio.
- No solo Claude: admite Claude (por defecto), OpenCode, Codex, Cursor, Copilot,
  Hermes y Antigravity, y **Ollama local a través de OpenCode**, con modelos con
  llamada a herramientas y al menos 65.536 tokens de contexto.
- Gratis es la herramienta. Cada ejecución consume tu agente: plan de Claude,
  clave API o el proveedor que configures. Solo es coste cero con modelo local,
  y ahí manda tu hardware.
- «Si cambia el diseño sigue funcionando» es cierto solo a medias: no lee la
  pantalla, pero si la web cambia sus endpoints internos, el cliente se rompe y
  hay que regenerarlo. La v0.20.0 añade comprobaciones de cambios del sitio y
  presupuesto por ejecución, señal de que el problema existe.
- «Casi cualquier web» tampoco: solo funciona donde el frontal llama a endpoints
  capturables por el navegador. La detección agresiva de bots puede bloquear la
  captura o exigir interacción manual, como el propio reel admite.

## Instalación y uso

Requiere Python 3.11 o posterior. Sistemas soportados: Linux y macOS Apple
silicon; Windows 64 bits es «best effort» sin garantía. Mac Intel y Windows de
32 bits no están soportados.

```sh
uv tool install reverse-api-engineer   # o: pip install reverse-api-engineer
reverse-api-engineer
```

- Modo manual: necesitas Google Chrome instalado y navegas tú.
- Modo agente: Node.js 20.19 o posterior con npm; con `--headless` no abre ventana.
- Agente por defecto: Claude, con tu sesión de Claude Code o `ANTHROPIC_API_KEY`.
  El resto se elige en `/settings`.
- Skill para tu agente de código: `npx skills add kalil0321/reverse-api-engineer`,
  para pedirle la conversión en una frase desde Claude Code, Codex, Cursor u OpenCode.
- Los datos viven en `~/.reverse-api` (grabaciones HAR, clientes generados,
  configuración). El comando `purge` borra grabaciones y conversaciones guardadas.

## Riesgos: leer antes de ejecutar

- **Legal y condiciones de uso**: muchas webs prohíben el acceso automatizado o
  la ingeniería inversa de sus endpoints privados en sus términos. La herramienta
  no lo comprueba por ti. Si la web ofrece API oficial, úsala. Vigilar precios de
  la competencia o catálogos de proveedores puede chocar con esos términos y,
  según el caso, con la normativa de bases de datos: es tu responsabilidad.
- **Credenciales en la grabación**: un HAR contiene cookies y cabeceras de sesión.
  `rae` oculta las credenciales reconocidas al modelo por defecto y guarda las
  capturadas en un `.env` junto al cliente, no en el código, pero la grabación en
  disco sigue siendo sensible: trátala como una contraseña y purga al terminar.
- **Código generado que se ejecuta en local**: el cliente lo escribe un modelo y
  se prueba en tu máquina. Léelo antes de ejecutarlo o de conectarlo a un agente,
  igual que cualquier skill o script de terceros.
- **Coste y límites**: cada ejecución consume tokens de tu plan o clave; la
  v0.20.0 permite presupuesto por ejecución, úsalo. Y respeta los límites de
  velocidad de la web destino: un cliente que martillea un endpoint interno es
  la forma más rápida de que te bloqueen la IP o la cuenta.
- **Sandbox opcional**: `--sandbox` limita el acceso del agente mientras construye
  y prueba el cliente (Claude u OpenCode; en Linux necesita `bubblewrap` y
  `socat`). Úsalo con sitios y grabaciones que no sean tuyos.

## Encaje con mi stack

Encaja muy bien como pieza de laboratorio y docente:

- Para el comercio de proximidad: vigilar precios y catálogos de proveedores sin
  API oficial es justo el caso de uso, siempre revisando términos y con
  aprobación humana antes de actuar sobre los datos.
- Con OpenCode y Ollama local puede trabajar sin nube, asumiendo la lentitud de
  la CPU y el contexto mínimo de 65.536 tokens que exige.
- El cliente generado puede alimentar n8n o un servidor MCP propio, con la
  disciplina de siempre: determinista donde se pueda, LLM solo cuando aporta y
  credenciales fuera del código.
- Como ejemplo docente es de primera: enseña que «sin API» no significa «sin
  datos», que el frontal ya habla con un servidor y que esa conversación se
  puede leer, con sus límites legales y técnicos.

No lo usaría contra webs con datos personales, cuentas de terceros ni servicios
que prohíban expresamente el acceso automatizado.
