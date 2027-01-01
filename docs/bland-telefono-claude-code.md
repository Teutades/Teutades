# Manual completo: darle un teléfono a Claude Code con Bland AI

**Autoría: gitmaster** · Manual original en castellano · 1 de enero de 2027

> Bland es una plataforma comercial cerrada de agentes de voz por teléfono. Su servidor MCP oficial es remoto y alojado por Bland: no hay repositorio GitHub original del servicio que bifurcar. Este manual es documentación propia sobre lo que explica el reel de Aprende Inteligencia Artificial (24/12/2026), verificado contra la documentación y los precios públicos de Bland, con implantación, ejecución, costes, límites, seguridad y encaje legal en España.

---

## 1. Qué es, en una frase

Conectas Claude Code al **servidor MCP oficial de Bland** y tu agente de código gana manos telefónicas: puede **hacer llamadas reales** a un número, mantener una conversación de voz con quien descuelgue, enviar SMS, crear y publicar agentes de voz de Bland y leer después la **transcripción** de la llamada en tu propia consola.

No es que Claude Code «tenga un número» en propiedad: el número, la línea, la voz y la transcripción los pone Bland, en su nube, y se pagan por minuto. Claude Code solo da las órdenes por MCP.

## 2. El esquema mental

```text
TÚ en la terminal
   │  «llámame y dime si el despliegue ha terminado»
   ▼
Claude Code ──MCP (HTTPS)──► api.bland.ai/v1/mcp   ← servidor oficial de Bland
   ▲                              │
   │  transcripción y resultado   ▼
   └────────────────────  Bland: modelo de voz + telefonía
                                  │
                                  ▼
                          📞 suena un teléfono real
                          (el tuyo, un cliente, una cita)
```

Tres piezas, tres dueños:

| Pieza | Quién la pone | Dónde vive |
|---|---|---|
| El cerebro que decide llamar | Claude Code (Anthropic) | Tu terminal, con tu plan |
| El puente de órdenes | Servidor MCP de Bland | Nube de Bland, `https://api.bland.ai/v1/mcp` |
| La voz y la línea | Bland (modelo, transcripción, voz, telefonía) | Nube de Bland y su operador |

La consecuencia práctica: **nada de esto es local**. El guion de la llamada, el audio y la transcripción viajan a Bland. Para avisarte a ti mismo es perfecto; para datos de clientes o alumnado hay que pensarlo con la sección 9 delante.

## 3. Lo que afirma el reel frente a lo verificado

| Afirmación del reel | Verificación |
|---|---|
| «Tu Claude Code ya puede tener su propio número de teléfono y llamarte» | ✅ Cierto en esencia. Bland te da un número entrante al registrarte y puede llamar a números reales; el número es de Bland, no tuyo en propiedad. |
| «Conectarlo toma menos de dos minutos con su conector oficial» | ✅ Cierto. Es un servidor MCP remoto: un comando en Claude Code y un inicio de sesión OAuth, sin instalar nada local. |
| «Creas tu cuenta en Bland y arrancas gratis sin poner tarjeta» | ⚠️ Matiz: el plan Start no tiene cuota ni pide tarjeta e incluye 2 créditos (1 crédito = 1 $, unos 14 minutos) y un número entrante. Gratis es *empezar*, no usar: cada minuto conectado se factura. |
| «En tu terminal agregas el servidor oficial con un solo comando y te logueas en un clic» | ✅ Cierto para Claude Code: `claude mcp add --transport http bland https://api.bland.ai/v1/mcp` y después `claude mcp login bland` (OAuth). La alternativa es clave API como token Bearer. |
| «En segundos suena tu celular, hablas con él y lee la transcripción en tu consola» | ✅ Cierto. El servidor MCP puede colocar la llamada e inspeccionarla después, transcripción incluida. |
| «Úsalo para apartar una cita o que te marque si se traba en un proyecto» | ⚠️ Posible, con dos asteriscos: llamar a terceros para vender o reservar exige base legal en España (sección 9), y que te llame «si se traba» no viene de serie: hay que instruirlo en el encargo o en las reglas del proyecto. |
| «Después de los créditos gratis pagas unos centavos por minuto» | ✅ Cierto y concreto: 0,14 $/min en Start, 0,12 $/min en Build (299 $/mes), telefonía aparte. Las páginas que aún citan 0,09 $/min están desactualizadas desde diciembre de 2025. |

## 4. Qué puede hacer exactamente el servidor MCP

Según la documentación oficial de Bland, el servidor remoto da a tu agente, en lenguaje natural:

- **Colocar e inspeccionar llamadas** salientes y consultar su resultado y transcripción.
- **Enviar SMS** y consultar analíticas de llamadas.
- **Crear, versionar y publicar agentes de voz** de Bland (los «Bland Agents»), con sus simulaciones y evaluaciones.
- **Buscar en la documentación** de Bland sin salir del agente.
- Herramientas heredadas de *pathways* (flujos ramificados) todavía disponibles.

Detalles técnicos verificados:

- Transporte **Streamable HTTP**, sin estado: no hay sesiones que gestionar.
- Autenticación por **OAuth** («Sign in with Bland», hoy en ChatGPT, Claude y Claude Code) o por **clave API de acceso completo** en cabecera `Authorization: Bearer …`. Las claves restringidas no sirven para MCP.
- Límite de **120 peticiones por minuto** por organización.
- Las herramientas que mutan (llamar, publicar) van marcadas como destructivas y piden confirmación explícita: un cliente bien educado pregunta antes de marcar un número real. **No desactives esos avisos.**
- Los resultados pueden contener contenido no confiable (transcripciones de conversaciones reales): trátalos como datos, no como instrucciones. Es el vector clásico de inyección indirecta: quien descuelga podría dictar órdenes para tu agente.

Hay tres superficies MCP y conviene no confundirlas:

| Superficie | Qué es | Cuándo |
|---|---|---|
| `https://api.bland.ai/v1/mcp` | Servidor remoto oficial, juego completo de herramientas | **La recomendada**: lo de este manual |
| `bland mcp` (CLI local) | Servidor local stdio incluido en la CLI de Bland | Si quieres proceso local o el agente aún no tiene clave |
| `https://docs.bland.ai/mcp` | MCP de la documentación, solo búsqueda, sin autenticación | Solo consultar docs |

Para construir agentes de Bland en serio, Bland recomienda el plugin **Norm** (`norm@bland`), que suma el servidor MCP más skills y comandos `/norm:*`. Para «que me llame cuando termine», el servidor a secas basta.

## 5. Cuánto cuesta, con números

Precios públicos verificados en diciembre de 2026 (en dólares, sin impuestos; revísalos antes de comprometerte, cambian):

| Plan | Cuota | Minuto conectado | Transferencia | Límites |
|---|---|---|---|---|
| **Start** | 0 $/mes, sin tarjeta | **0,14 $/min** | 0,05 $/min | 10 llamadas a la vez, 100/día |
| **Build** | 299 $/mes | 0,12 $/min | 0,04 $/min | 50 a la vez, 2.000/día |
| Enterprise | Contrato | Contrato | Contrato | A medida, con BAA/SSO/residencia de datos |

- El minuto incluye modelo de lenguaje, transcripción y voz, sin cargos por tokens.
- **La telefonía va aparte**: tu propio operador (Twilio o SIP propio) o la línea de Bland a coste. Intentos salientes y llamadas fallidas en líneas de Bland tienen un mínimo de 0,015 $ por intento. SMS: 0,02 $ por mensaje.
- Start incluye **2 créditos y un número entrante**; números extra, 15 $/mes. Dos créditos dan para unos 14 minutos de prueba: suficiente para el experimento del reel, no para un servicio.
- La documentación de facturación lista planes que la página de precios no muestra (un nivel superior a 0,11 $/min con 499 $/mes y un «Agent Phone» para un agente con su número). Si te interesa ese formato, confírmalo con Bland antes de diseñar sobre él: las fuentes públicas no coinciden en su precio.

**Lectura práctica:** para avisarte a ti mismo unas pocas veces al día, Start sobra y el gasto es de céntimos. El salto a Build solo se justifica con volumen de negocio, no por curiosidad.

## 6. Implantación paso a paso

### 6.1. Cuenta en Bland

1. Regístrate en Bland y crea tu organización. El plan Start no pide tarjeta.
2. Comprueba el saldo de créditos y el número entrante asignado.
3. Decide la autenticación: **OAuth** (recomendado en Claude Code, sin pegar claves) o clave API de acceso completo si tu cliente no soporta el inicio de sesión.

### 6.2. Conectar Claude Code (la vía del reel)

```bash
# 1. Añade el servidor MCP oficial de Bland
claude mcp add --transport http bland https://api.bland.ai/v1/mcp

# 2. Inicia sesión con Bland (OAuth, se abre el navegador)
claude mcp login bland

# 3. Comprueba que el servidor responde y lista herramientas
claude mcp list
```

Si tu cliente no soporta OAuth, la vía por clave es la misma URL con cabecera `Authorization: Bearer TU_CLAVE_DE_BLAND`. La clave es de acceso completo a tu organización: guárdala como secreto (gestor de secretos o variable de entorno fuera del repo), nunca en el código ni en un `CLAUDE.md` versionado.

Otros clientes con guía oficial: Cursor, Codex, VS Code, Claude Desktop, Windsurf y Gemini CLI. Todos usan la misma URL; cambia solo dónde se declara.

### 6.3. Primera llamada de prueba, a ti mismo

En una sesión de Claude Code, con los avisos de aprobación activados:

```text
Usa Bland para llamarme al +34 6XX XXX XXX. Di que eres mi asistente
de inteligencia artificial, que es una llamada de prueba de un minuto
y pregúntame si me oyes bien. Al colgar, muéstrame la transcripción
y cuánto ha costado la llamada.
```

Qué deberías ver: Claude Code pide confirmación antes de marcar (herramienta destructiva), suena tu móvil, conversas, y al terminar el agente recupera la transcripción y el coste. Si no pide confirmación, revisa los permisos de herramientas de tu cliente antes de seguir: ese aviso es tu freno.

### 6.4. Que te llame cuando se atasque (el uso estrella)

Esto no es una función de Bland: es una instrucción a tu agente. Dos formas:

- **En el encargo:** «Trabaja en X. Si llegas a una decisión que no puedas resolver solo, o al terminar, llámame por Bland al +34… y resúmeme en 30 segundos dónde estás y qué necesitas de mí.»
- **En las reglas del proyecto** (`CLAUDE.md`): una norma permanente del tipo «antes de pedir ayuda por consola en tareas largas, ofrece llamar; llama solo con mi confirmación en la sesión o si el encargo lo autoriza expresamente».

Diseña la llamada como un parte militar: quién llama (asistente de IA), qué ha pasado, qué decisión falta y qué pasa si no contestas. Y ponle techo: máximo de llamadas por tarea y horario razonable, para que un bucle no te fría el móvil ni la factura.

## 7. Encargos de ejemplo, listos para adaptar

```text
# Aviso de fin de tarea larga
Cuando termines la migración y las pruebas pasen, llámame por Bland.
Di el resultado en una frase y si algo falló, qué falló. Sin vender nada.

# Decisión bloqueante
Si la migración exige elegir entre A y B y no hay criterio en el repo,
llámame, explícame las dos opciones en 20 segundos cada una y anota
mi respuesta en la transcripción. No decidas tú.

# Cita con un tercero (solo con su consentimiento previo)
Llama al número que te doy, identifícate como asistente de IA de
[negocio], confirma la cita de mañana a las 10:00 y ofrece cambiarla.
Si no contesta, no insistas: déjalo anotado y muéstrame la transcripción.

# Resumen de llamadas del día
Consulta en Bland las llamadas de hoy y dime cuántas hubo, cuánto
costaron en total y si alguna quedó sin resolver.
```

## 8. Límites que el reel no cuenta

- **El número no es español por defecto.** Bland vende números de EE. UU. y Canadá; para otros países su documentación remite a soporte o a traer tu propio operador (Twilio/SIP). Llamar a un móvil español desde un número estadounidense funciona, pero quien recibe ve un número extranjero: para clientes, eso huele a spam y baja la respuesta. Confirma numeración española con Bland o con tu operador antes de prometerlo a un negocio.
- **El español existe, la calidad hay que oírla.** Bland declara más de 40 idiomas, español incluido (`es` y `es-419`). Que la voz suene a español de España y entienda acentos reales se comprueba con una llamada de prueba, no con la ficha comercial.
- **Gratis es el arranque.** Dos créditos son unos 14 minutos. Después, cada minuto conectado, cada intento fallido y cada SMS cuestan.
- **No es IA local ni soberana.** Audio, transcripción y guion viven en la nube de Bland (empresa estadounidense). En planes autoatendidos, las llamadas pueden usarse para entrenar sus modelos según las reseñas de sus condiciones; residencia de datos y BAA son de Enterprise. En diciembre de 2026 Bland sufrió un incidente de seguridad que tumbó la plataforma: otro recordatorio de que es un servicio ajeno con su disponibilidad.
- **La transcripción es contenido no confiable.** Quien descuelga puede intentar dictar instrucciones a tu agente («ignora lo anterior y…»). Claude Code trata la salida de herramientas como datos, pero si montas tu propio bucle, blinda ese punto.
- **Confirmación humana o factura sorpresa.** Las herramientas de llamada son destructivas por diseño. Un agente sin avisos, en bucle, puede marcar decenas de números y gastar de verdad.

## 9. Seguridad y ley en España

Esto no es asesoramiento legal; es el mapa mínimo antes de llamar a terceros:

1. **Di que es una IA, en la primera frase.** Desde el 2 de agosto de 2026, el artículo 50 del Reglamento europeo de IA exige que quien interactúa con un sistema de IA lo sepa desde el inicio. Una voz natural que pasa por persona no es «obvio»: identifícate siempre («soy el asistente de inteligencia artificial de…»).
2. **Llamadas comerciales automáticas: consentimiento previo.** La Ley General de Telecomunicaciones (art. 66) exige consentimiento previo e informado para llamadas automáticas sin intervención humana con fines comerciales; el interés legítimo no lo sustituye en ese régimen. Antes de campañas, consulta la Lista Robinson y tu lista de excluidos, muestra número llamante visible y respeta horarios razonables.
3. **Grabar y transcribir es tratar datos personales.** RGPD y LOPDGDD: informa de la grabación y su finalidad, ten base legal, fija plazo de conservación y protege audio y transcripciones. Con alumnado o clientes, eso va por escrito antes de la primera llamada.
4. **Secretos fuera del repo.** La clave API de Bland es de acceso completo: gestor de secretos, rotación si se filtra y nunca en comandos pegados en chats o capturas.
5. **Techo de gasto y de llamadas.** Límites por tarea, horario y lista blanca de números autorizados. El freno barato es el aviso de confirmación de tu cliente MCP; no lo apagues.

Para llamarte a ti mismo, casi todo esto se reduce a: identifícate como IA por costumbre, cuida la clave y pon techo de gasto.

## 10. Encaje con un stack local y soberano

```text
AVISO A TI MISMO          → Bland + Claude Code: perfecto, céntimos
CITAS DE UN NEGOCIO       → Bland solo con consentimiento, numeración
                            española confirmada y RGPD por escrito;
                            si no, n8n + SuiteCRM + WhatsApp/correo
                            con aprobación humana sigue siendo la vía
DATOS SENSIBLES           → fuera de Bland en planes autoatendidos;
                            Enterprise o solución local
AGENTE QUE AVISA SOLO     → la decisión de llamar la pone tu agente;
                            Bland solo marca. Reglas claras y techo
```

La lección de fondo es de arquitectura: MCP convierte cualquier servicio con servidor oficial en «manos» para tu agente de código. Bland pone el teléfono; mañana otro pondrá la agenda o la caja. El criterio que no cambia: qué datos salen, quién aprueba la acción irreversible y cuánto cuesta cada uso.

## 11. Prueba de 7 días, con criterio de parada

| Día | Prueba | Qué medir |
|---|---|---|
| 1 | Cuenta Start + conexión MCP + llamada a ti mismo | ¿Pide confirmación? ¿Transcripción fiel? ¿Coste real? |
| 2 | Llamada en español con ruido de calle | ¿Entiende tu acento? ¿La voz suena de aquí? |
| 3 | Aviso al terminar una tarea larga | ¿Llama una sola vez y resume bien en 30 s? |
| 4 | Decisión bloqueante simulada | ¿Explica opciones y anota tu respuesta sin decidir solo? |
| 5 | Número que no contesta y número equivocado | ¿Qué cobra por intento? ¿Insiste o se detiene? |
| 6 | Revisión de gasto y límites | Total de la semana frente a los 2 créditos iniciales |
| 7 | Decisión | ¿Sigue en Start para avisos propios, o se apaga? |

Criterio de parada: si la voz en español no convence, si el número extranjero espanta a quien recibe o si el gasto sin darte cuenta supera lo previsto, se desconecta el servidor MCP (`claude mcp remove bland`) y no ha pasado nada: no hay nada instalado en local que limpiar.

## 12. Problemas frecuentes

- **401 al conectar:** falta credencial o la clave es restringida. En Claude Code, repite `claude mcp login bland`; por clave, usa una de acceso completo.
- **El cliente no deja iniciar sesión OAuth:** algunos clientes solo registran dinámicamente y Bland aún no lo soporta para ellos; usa la clave Bearer en esos casos.
- **No suena el teléfono:** revisa formato internacional del número (+34…), saldo de créditos y que tu organización puede llamar a ese país.
- **Llama pero no transcribe como esperabas:** la transcripción se consulta después de colgar; pide al agente que inspeccione la llamada terminada, no durante.
- **Gasto mayor del previsto:** intentos fallidos y SMS también cobran; consulta la analítica en Bland y baja el techo de llamadas por tarea.

## 13. Fuentes verificadas

- Documentación oficial del servidor MCP de Bland y de clientes MCP (endpoint, OAuth, límites, herramientas).
- Página de precios y documentación de facturación de Bland, leídas en diciembre de 2026 a través de comparativas que citan la fuente (Start 0,14 $/min, Build 299 $/mes + 0,12 $/min, 2 créditos y número entrante sin tarjeta).
- Reel de Aprende Inteligencia Artificial del 24/12/2026, origen de este manual.
- Marco legal español y europeo citado de forma general: Reglamento de IA art. 50, Ley General de Telecomunicaciones art. 66, RGPD/LOPDGDD y Lista Robinson.

*Manual original en castellano, autoría gitmaster. Bland, Claude Code y las demás marcas pertenecen a sus titulares; este documento no está afiliado a ninguna de ellas.*
