# DeepSeek Harness (dsh): el arnés de agente donde todo es un plugin

Guía en castellano de gitmaster, verificada el 31/12/2026 contra el repositorio oficial.

- Original: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)
- Fork clasificado: [Teutades/deepseek-harness](https://github.com/Teutades/deepseek-harness)
- Licencia: MIT. Documentación oficial: https://deepseek-harness.github.io/deepseek-harness/

## Qué es

DeepSeek Harness (`dsh`) es el arnés de agente oficial y abierto de DeepSeek AI: el
programa que convierte un modelo de lenguaje en un agente que lee y edita ficheros,
ejecuta comandos y usa herramientas. Su idea central es literal: **todo es un plugin**.
Modelos, herramientas, skills, sesiones, sandbox, almacenamiento, bucles de agente,
programación de tareas e interfaz son piezas intercambiables sobre el marco Cordis,
sin un núcleo privilegiado.

No es «otro Claude Code»: es la fábrica con la que montar tu propio agente, con
interfaz web local como superficie principal.

## Lo que afirma el reel frente a lo verificado

El reel (Aprende Inteligencia Artificial, 31/12/2026) dice: oficial, gratis, código
abierto MIT, unas 300.000 estrellas, corre en tu ordenador, eliges la IA que lleva
dentro (DeepSeek, Claude, GPT o un modelo local gratis) y le pides la web entera de
tu negocio en español.

Verificado en el repositorio el 31/12/2026:

- Oficial de la organización `deepseek-ai`, creado el 13/08/2026, licencia MIT,
  TypeScript, **303.372 estrellas y 38.247 forks**. El reel se quedó corto.
- Activo: último empuje el 29/12/2026 y versión `dsh-v0.4.1-alpha.1` ese mismo día.
  Todas las versiones publicadas son previas (alpha/rc).
- Es **developer preview**: el README avisa en mayúsculas de que habrá cambios que
  rompen compatibilidad.
- Gratis es el programa. El modelo se paga aparte si usas API (DeepSeek, Claude,
  GPT…); solo es coste cero de uso con un modelo local en tu máquina, y ahí manda
  tu hardware: en CPU sin GPU un modelo capaz de programar va lento.
- «Sin límites» no consta: los límites los ponen el proveedor del modelo, su
  contexto y tu equipo.

## Instalación y uso

Con Node.js instalado, la vía rápida oficial:

```sh
npx @deepseek-ai/dsh web
```

Arranca la interfaz web en `http://127.0.0.1:3080` y la abre en el navegador.
Con `--no-open` no abre navegador, útil por SSH.

Desde el código fuente:

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

Después se configura el proveedor/modelo en la propia interfaz o en los perfiles
YAML de plugins, según la guía oficial enlazada arriba.

## Riesgos: leer antes de ejecutar

El propio proyecto publica `SAFETY.md` y es claro:

- Software experimental **sin auditoría de seguridad**, no listo para producción.
- Puede ejecutar código y comandos generados por el modelo, cargar plugins de
  terceros y acceder a red, procesos, credenciales y ficheros que le expongas.
- Sandbox, aprobaciones y permisos reducen el riesgo, **no garantizan aislamiento**.
- Recomendación oficial: mínimos privilegios, máquina virtual o contenedor
  desechable, copias de seguridad y revisar plugins y comandos antes de permitirlos.

Reglas prácticas:

1. Nunca en la máquina de producción ni con credenciales reales a la vista.
2. Plugins de terceros: leer el código antes; un plugin es código con tus permisos.
3. Claves API solo en el entorno de la VM de laboratorio, nunca en el repo.
4. Revisar cada cambio de ficheros antes de aceptarlo, como con cualquier agente.

## Licencia

MIT: uso personal y comercial permitido conservando el aviso de copyright.
Dependencias de terceros con sus licencias en `THIRD_PARTY_NOTICES.md`.

## Encaje con un stack local y docente

- Como laboratorio de «arnés frente a modelo» es de primera: se ve cómo herramientas,
  permisos y bucle son plugins, no magia del modelo.
- Frente a OpenCode/Hermes, más maduros para trabajar hoy, dsh interesa para
  desmontar y montar el agente a medida.
- Con modelo local vía Ollama puede encajar en una VM desechable, asumiendo la
  lentitud en CPU; para alumnado, primero en laboratorio aislado y con aprobación
  humana de cada comando, nunca con datos reales.
