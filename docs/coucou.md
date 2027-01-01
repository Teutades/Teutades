# Coucou: vigilar y aprobar agentes de código desde la muesca

Guía en castellano a partir de un reel de AI Agent News del 8/10/2026 sobre proyectos de código abierto que conviene conocer. Autoría de la guía: gitmaster.

## Qué afirma el reel

El reel presenta Coucou como un compañero de escritorio de código abierto que vive en la muesca del Mac y vigila sesiones de agentes de código con IA, para no tener que volver al terminal cada vez que el agente pide permiso o termina una tarea.

## Lo verificado

- El proyecto original es [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou), creado el 27/9/2026, con código bajo licencia **MIT** y 7.801 estrellas y 1.284 forks al verificarlo el 1/1/2027.
- Al verificarlo, la versión de macOS era **v0.11.0**, del 29/12/2026, con actividad en el repositorio el 31/12/2026. También hay versiones para Windows, Linux, iPhone y Android, con numeración propia por plataforma.
- En macOS es una aplicación nativa Swift/SwiftUI para macOS 15 o posterior. En Windows y Linux usa Tauri 2 y se sitúa en el borde superior de la pantalla.
- Vigila sesiones de Claude Code, Cursor, Codex, Gemini CLI, Antigravity, Copilot CLI, OpenCode, Amp, Hermes y otros agentes compatibles. Muestra lecturas, ediciones y comandos paso a paso, con diferencias de ficheros, y presenta tarjetas para permitir o denegar permisos.
- La integración se hace con *hooks* del agente. En Claude Code, Coucou muestra la diferencia antes de modificar la configuración y, si la aplicación no está en marcha, el *hook* no debe bloquear al agente.
- Ha crecido mucho desde el reel: dictado por voz, grabación y transcripción de llamadas, memoria de sesiones de Claude, miniagentes programados y una opción de pago, Coucou Cloud, para que esos miniagentes sigan trabajando con el Mac cerrado. Todo lo local se declara gratuito; la nube es opcional y usa la clave de Anthropic del usuario.
- El chat integrado puede usar proveedores en la nube con clave propia o modelos locales mediante Ollama o LM Studio, según la plataforma. Eso no convierte en local al agente principal: cada agente sigue usando su propio proveedor o modelo.

## Instalación prudente

1. Descarga solo desde las [releases oficiales](https://github.com/Louis-CFM/coucou/releases) o sigue el método de instalación que el README oficial indique para tu sistema.
2. En macOS 15 o posterior instala la aplicación y ábrela una primera vez. Si tu Mac no tiene muesca, el compañero aparece en una barra en la parte superior.
3. Antes de instalar *hooks*, revisa la diferencia que Coucou propone en la configuración del agente y conserva la copia de seguridad.
4. Empieza con un proyecto desechable y un agente en modo de permisos normal. Comprueba que ves la sesión, que puedes denegar una acción y que al cerrar Coucou el agente no queda bloqueado.
5. No actives de entrada memoria, correo, grabación de llamadas ni miniagentes en la nube. Añade una capacidad cada vez y revisa qué datos lee y dónde quedan.

## Riesgos y límites que el reel no cuenta

- **Es una superficie de aprobación.** Un clic distraído en «Permitir» o «Siempre» puede autorizar comandos, ediciones o accesos que no querías. La comodidad no sustituye leer el comando y la diferencia.
- **Lee mucho contexto.** Sesiones, diferencias, correo, portapapeles, capturas, voz y memoria pueden contener código, datos de clientes o secretos. Revisa permisos del sistema y qué funciones están activadas.
- **No todo es local.** El dictado puede funcionar sin salir del Mac con el modelo opcional, pero Claude y otros agentes, el chat en la nube, el teléfono y Coucou Cloud introducen servicios y claves externas. «Aplicación abierta» no significa «flujo completo privado».
- **Proyecto muy joven y cambiante.** Nació a finales de septiembre de 2026 y en tres meses ha añadido voz, memoria, miniagentes y nube. Esa velocidad es buena señal de actividad y mala para dar por estable cualquier comportamiento.
- **Grabación de llamadas:** avisa a las personas participantes y comprueba la normativa aplicable antes de grabar, aunque no entre un bot en la reunión.
- **Licencia con matiz importante:** el código es MIT, pero el nombre Coucou, el personaje Mochi, el icono, los sonidos y las imágenes quedan reservados por su autor. Puedes estudiar y bifurcar el código y contribuir; si publicas tu propia aplicación derivada, necesitas nombre, personaje, icono y sonidos propios o permiso escrito.

## Encaje

Encaja como panel de guardia para quien trabaja con varios agentes de código y pierde tiempo saltando al terminal para aprobar pasos. También es un buen ejemplo docente de *hooks*, aprobación humana y diferencia entre interfaz, agente y modelo. Para un servidor Linux sin escritorio o para la IA local en CPU no aporta el motor: solo vigila y aprueba. En alumnado, mejor en equipo controlado, proyecto desechable y sin correo ni memoria activados hasta entender qué recoge.
