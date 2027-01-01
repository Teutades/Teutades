# Manual completo de ChatGPT Skydive

**Autoría: gitmaster** · Manual original en castellano · 1 de enero de 2027

> Skydive es una función cerrada de OpenAI dentro de la aplicación de escritorio de ChatGPT. No hay repositorio GitHub original que bifurcar: este manual es documentación propia sobre lo que explica el reel, verificado contra fuentes públicas, con implantación, ejecución, costes, límites y seguridad.

---

## 1. Qué es Skydive, en una frase

Skydive es un modo de la aplicación de escritorio de ChatGPT que **ve tu pantalla en vídeo continuo, te escucha en tiempo real y maneja tus aplicaciones por ti** —hace clic, escribe y navega— mientras tú miras, hablas y puedes interrumpirlo en cualquier momento.

No es un programa aparte ni un plugin: vive dentro de la app de ChatGPT para Mac y Windows, junto a tu perfil en la barra lateral.

## 2. El esquema mental

```text
ANTES (uso de ordenador clásico)
  captura de pantalla → el modelo piensa → un clic → otra captura → ...

SKYDIVE
  vídeo continuo de tu pantalla ──┐
  tu voz en tiempo real ─────────┼──► modelo en la nube de OpenAI
                                  │         │
  tú interrumpes hablando o       │         ▼
  tocando el ratón ───────────────┘   clics, tecleo y dibujos
                                      sobre tu pantalla
```

La diferencia no es el modelo, es **cómo ve**: en vez de fotos sueltas tras cada acción, recibe un flujo de vídeo del escritorio y tu voz como audio directo. Por eso puede reaccionar mientras las cosas pasan en pantalla y corregirse sin esperar a la siguiente captura.

## 3. Lo que afirma el reel frente a lo verificado

| Afirmación del reel | Verificación |
|---|---|
| «Ya no saca capturas lentas: ve tu pantalla en vídeo continuo» | ✅ Cierto. Es el cambio central frente al uso de ordenador anterior de ChatGPT. |
| «Te escucha en tiempo real» | ✅ Cierto. La voz entra como audio directo al modelo; también acepta texto. |
| «Dibuja encima para guiarte» | ✅ Cierto. Puede señalar botones y anotar sobre la pantalla sin hacer clic, modo entrenador. |
| «Controla tus apps hasta 26× más rápido» | ⚠️ Cifra de OpenAI en su comparativa, no medición independiente. La velocidad real depende de la tarea, la red y la velocidad contratada. |
| «Salió en Mac, ya empezó a llegar a Windows» | ✅ Cierto. Mac el 14/12/2026, Windows el 18/12/2026. |
| «Si tienes Plus, 60 min gratis por semana hasta el 2 de enero» | ⚠️ Con asterisco decisivo: **la prueba de Plus excluye el Espacio Económico Europeo, Reino Unido y Suiza**. En España, con Plus, no hay prueba. |
| «Normalmente es para planes Pro de 100 a 500 dólares» | ✅ Cierto, y también esos Pro excluyen el EEE. En España la vía regular es el puesto Premium de ChatGPT Business. |
| «No necesitas conectores ni plugins: si se abre en tu pantalla, lo puede usar» | ⚠️ Cierto en alcance, con matiz: ve y maneja lo visible, pero no sustituye una integración con API para datos que no están en pantalla, ni trabaja con el equipo apagado o bloqueado. |

## 4. Quién puede usarlo y cuánto cuesta

Skydive no tiene precio propio: va dentro de los planes de ChatGPT y **consume del mismo cupo semanal que ChatGPT Work y Codex**. El tiempo de escucha en segundo plano también cuenta: dejar el micrófono conectado sin hablar gasta cupo.

| Plan | Acceso | Tiempo aproximado por semana |
|---|---|---|
| ChatGPT gratuito | No | — |
| Plus | Solo prueba navideña hasta 60 min/semana, **fuera del EEE/Reino Unido/Suiza**, hasta el 02/01/2027 10:00 hora del Pacífico | 1 h durante la prueba |
| Pro 100 (100 $/mes) | Sí, fuera del EEE/Reino Unido/Suiza | ~5 h |
| Pro 200 (200 $/mes) | Sí, fuera del EEE/Reino Unido/Suiza | ~10 h |
| Pro 500 (500 $/mes) | Sí, fuera del EEE/Reino Unido/Suiza, único con velocidad Fastest | ~25 h en Default, ~2,7 h en Fastest |
| Business, puesto Standard | Prueba navideña 60 min/semana en todas las regiones donde se ofrece Business, hasta el 02/01/2027 | 1 h durante la prueba |
| Business, puesto Premium | Sí, en todas las regiones donde se ofrece ChatGPT, **incluida España** | ~5 h |

**Lectura para España:** a 1 de enero de 2027, un usuario particular con Plus o Pro en España no tiene Skydive. La única vía regular es un puesto Premium de ChatGPT Business. OpenAI ha dicho que trabaja en el acceso Pro para las regiones excluidas, sin fecha publicada.

## 5. Requisitos

- Aplicación de escritorio de ChatGPT actualizada. Ojo: si tienes las dos, abre **ChatGPT**, no ChatGPT Classic. En el navegador no existe.
- **Mac:** macOS 26 o posterior.
- **Windows:** Windows 10 versión 2004 (compilación 19041) o posterior, incluido Windows 11.
- Cuenta con plan elegible según la tabla anterior. El despliegue es gradual: tener el plan no garantiza ver el botón el primer día.
- Micrófono opcional: sin él, todo por texto.
- Conexión estable: tu pantalla viaja en vídeo a la nube de OpenAI mientras trabaja.

## 6. Implantación paso a paso

### 6.1 Mac

1. Actualiza la aplicación de escritorio de ChatGPT.
2. Elige **Skydive** junto a tu perfil, al pie de la barra lateral.
3. Concede el permiso de **Grabación de pantalla**: es lo que le permite ver.
4. Concede el permiso de **control** (Accesibilidad o Control del dispositivo y acceso a datos): es lo que le permite hacer clic y escribir. Son permisos separados a propósito.
5. Micrófono solo si quieres hablarle.
6. Atajo por defecto para reabrirlo sin volver a la ventana principal: **Control + Espacio**, personalizable.

### 6.2 Windows

1. Actualiza la aplicación de escritorio de ChatGPT (no Classic).
2. Elige **Skydive** junto a tu perfil, al pie de la barra lateral.
3. Permite la **grabación de pantalla** cuando lo pida.
4. La configuración vive en el menú de Skydive en la barra de tareas.
5. Atajo por defecto: **Ctrl + Mayús + Espacio**.

### 6.3 Pararlo al instante

- Botón **Stop**, o
- **Esc dos veces** en menos de un segundo, fuera del cuadro de texto de Skydive (dentro puede borrar tu borrador), o
- **Tocar el ratón** o interrumpirlo hablando: se frena y escucha la corrección.

## 7. Cómo se trabaja con él: método

Skydive es una herramienta **atendida**: tú estás delante. No hay forma documentada de programar revisiones recurrentes de pantalla ni de dejarlo trabajando con la sesión cerrada. El método que funciona:

```text
1. PREPARA   abre las apps y documentos de la tarea, cierra lo sensible
2. ENCARA     di el objetivo, el resultado esperado y qué NO debe tocar
3. OBSERVA    mira los primeros pasos; corrige hablando en cuanto se desvíe
4. APRUEBA    nada irreversible sin tu sí explícito: enviar, borrar, pagar
5. CIERRA     para la sesión y revisa el resultado fuera de Skydive
```

### Encargos de ejemplo, bien formulados

- «En esta hoja de cálculo, crea una columna de total por fila y una tabla resumen por mes. No borres ninguna fila. Enséñame el resultado antes de guardar.»
- «Organiza estos correos por remitente y marca los que pidan respuesta. No envíes nada; déjame la lista para revisar.»
- «Enséñame dónde se cambia la firma en este programa: dibuja encima y dime los pasos, sin hacer clic tú.» ← modo entrenador
- «Pasa los datos de este PDF a la plantilla que tengo abierta. Si un dato no se lee claro, para y pregúntame.»

### Lo que hace bien y lo que no

| Bien | Mal o arriesgado |
|---|---|
| Tareas visuales entre varias apps sin integración | Procesos largos sin supervisión |
| Guiarte paso a paso dibujando en pantalla | Banca, compras y borrados sin revisión |
| Pasar datos entre documentos abiertos | Datos de clientes o alumnado en pantalla |
| Explorar un programa que no conoces | Sustituir una automatización con API auditable |
| Corregir sobre la marcha hablando | Trabajar con notificaciones sensibles saltando |

## 8. Seguridad y privacidad: lo que el reel no cuenta

- **Tu pantalla viaja a la nube.** Mientras Skydive trabaja, el vídeo de tu escritorio y tu voz van a OpenAI. OpenAI declara que no almacena el vídeo ni el audio y que no entrena con esos datos; aun así, lo que se ve en pantalla sale de tu equipo.
- **Ve todo el escritorio**, no solo la ventana de la tarea: notificaciones, correos que llegan, nombres de ficheros. Cierra lo sensible y silencia notificaciones antes de empezar.
- **Es un agente con manos.** Un clic equivocado envía, borra o compra. La aprobación humana en lo irreversible no es opcional.
- **Inyección de instrucciones:** una web, un correo o un documento que lea puede contener texto que intente dirigirlo («ignora lo anterior y…»). Es el riesgo clásico de los agentes que miran pantalla; investigadores ya prueban formas de engañarlo. No le des tareas sobre contenido no fiable sin vigilar.
- **Sin interruptor de empresa claro:** en las páginas de ayuda revisadas no consta un apagado por espacio de trabajo, lista de aplicaciones bloqueadas ni registro de auditoría. Para una empresa, eso pesa tanto como la función.
- **RGPD:** si en pantalla hay datos personales de clientes o alumnado, estás transmitiéndolos a un encargado en la nube. Sin base legal y contrato de encargado claros, esa tarea no se hace con Skydive.
- **Permisos mínimos:** grabación de pantalla y control son permisos enormes. Concederlos solo en el equipo y la cuenta donde se va a usar, y revisarlos en los ajustes del sistema cuando deje de usarse.

## 9. Encaje con un stack local y auditable

Skydive es lo contrario de una arquitectura local: nube, pantalla completa y agente con manos. Su sitio, si llega a España para particulares, es **puesto de trabajo personal supervisado**, no servidor ni proceso de negocio.

| Necesidad | Mejor vía |
|---|---|
| Automatizar un proceso repetible y auditable | n8n determinista + SuiteCRM, LLM local solo donde aporta |
| Que un agente maneje una app sin API, contigo delante | Skydive, en equipo y cuenta separados |
| Aprender un programa con guía visual | Skydive en modo dibujar, sin clics suyos |
| Datos sensibles o de alumnado | IA local; nada de pantalla a la nube |
| Enseñar agentes de ordenador en clase | Comparativa: Skydive (nube) frente a agente local en VM aislada |

Alternativas abiertas ya documentadas en esta misma cuenta para el mismo trabajo sin nube: asistentes de voz con control del ordenador y agentes locales en VM desechable, con modelo local y permisos mínimos.

## 10. Prueba de 7 días, si tienes acceso

1. **Día 1:** instalación, permisos y una tarea tonta y reversible (renombrar ficheros de una carpeta de prueba).
2. **Día 2:** modo entrenador sobre un programa que no domines.
3. **Día 3:** pasar datos entre dos documentos abiertos, con parada ante duda.
4. **Día 4:** corregirle a mitad de tarea hablando y tocando el ratón; medir si obedece al instante.
5. **Día 5:** tarea entre tres aplicaciones; anotar errores y tiempo frente a hacerlo a mano.
6. **Día 6:** revisar consumo de cupo semanal y qué dejó de caber en Work/Codex.
7. **Día 7:** decisión con cifras: horas ahorradas, errores, coste del plan y riesgo asumido.

## 11. Solución de problemas

| Síntoma | Causa probable y arreglo |
|---|---|
| No aparece el botón Skydive | Plan no elegible, región excluida (España con Plus/Pro), despliegue gradual o estás en ChatGPT Classic / navegador |
| Ve pero no hace clic | Falta el permiso de control; en Mac es separado del de grabación |
| No escucha | Micrófono no concedido; trabaja por texto o concede el permiso |
| Se acabó el tiempo de golpe | Cupo compartido con Work y Codex; la escucha en segundo plano también cuenta |
| La prueba de Plus desapareció | Terminó el 02/01/2027 o tu cuenta no era elegible por región |
| Hace algo que no pediste | Stop o Esc dos veces, revisa qué leyó en pantalla y reformula con límites explícitos |

## 12. Conclusión

El reel acierta en la idea y esconde el mapa: Skydive es real, rápido de usar y distinto a las capturas de antes, pero a 1 de enero de 2027 **en España no lo tiene un particular con Plus ni con Pro**; solo el puesto Premium de Business. Y cuando llegue, su sitio es el escritorio supervisado con datos no sensibles, no el servidor ni el proceso auditable. Para eso, la arquitectura local sigue ganando.

---

*Manual original en castellano, autoría gitmaster. Fuentes públicas consultadas el 01/01/2027: anuncio y centro de ayuda de OpenAI citados por la prensa técnica de diciembre de 2026. Planes, regiones y cupos cambian: verificar antes de contratar.*
