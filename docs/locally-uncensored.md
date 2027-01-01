# Locally Uncensored: estudio de IA local todo en uno

> Guía en castellano de gitmaster. Fork clasificado: [Teutades/locally-uncensored](https://github.com/Teutades/locally-uncensored) · Original: [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)

Locally Uncensored es una aplicación de escritorio que junta en una sola ventana chat con modelos locales, generación y edición de imagen, vídeo, voz, un agente de programación y un agente general con herramientas. La promesa es evitar montar por separado Ollama, ComfyUI y varias interfaces: la aplicación detecta motores existentes o instala lo que falta.

## Esquema mental

```text
Tu equipo
   │
   ├─ Chat ───────────── modelo local (motor propio, Ollama, LM Studio…)
   ├─ Create ─────────── ComfyUI local ──► imagen, vídeo, música, 3D
   ├─ Code ───────────── agente de programación con diff previo
   └─ Agent ──────────── archivos, shell, web, MCP y control del ordenador
                         (con permisos que decides tú)

Opcional, y ya no es local: LU Cloud o claves API de terceros
```

La idea clave: **«sin censura» describe los modelos que el catálogo ofrece, no una garantía de calidad ni de legalidad**. Un modelo abliterated tiene reducida o eliminada la conducta de rechazo entrenada; también puede inventar, fallar en seguridad y producir contenido que no debes publicar ni usar con terceros sin revisión.

## Lo que afirma el reel

- Aplicación de escritorio todo en uno para chat, imagen y vídeo con IA.
- Gratuita y de código abierto.
- Instalación sencilla para empezar sin la complicación habitual de las herramientas locales.

## Lo verificado en el repositorio original

Comprobado el 1 de enero de 2027 en `PurpleDoubleD/locally-uncensored`:

- **10.794 estrellas y 1.392 forks** en el momento de la comprobación, con actividad reciente el 31 de diciembre de 2026.
- Última versión publicada entonces: **v3.1.9**, del 23 de diciembre de 2026. El fork clasificado está idéntico al original en su rama `master` y con Actions apagado.
- Licencia de la aplicación: **AGPL-3.0**. Puedes usarla incluso comercialmente bajo sus términos; si la modificas y la ofreces a otros por red, debes ofrecer el código fuente modificado bajo AGPL-3.0.
- Plataformas de la v3.1.9: Windows 10/11, Linux x64 (AppImage, `.deb` y `.rpm`), macOS 14+ en Apple Silicon en beta y Android 7+ arm64 mediante APK fuera de Play Store. Intel Mac no está soportado.
- En modo local no exige cuenta. Detecta doce motores locales —Ollama, LM Studio, Jan, GPT4All, KoboldCpp, llama.cpp, vLLM, LocalAI, text-generation-webui, TabbyAPI, Aphrodite y SGLang— o instala su propio motor y ComfyUI.
- Funciones documentadas: chat con documentos e imágenes, memoria entre conversaciones, Create para imagen/vídeo/música/3D, agente de código con revisión del diff antes de aplicar, agente con archivos, shell, web y MCP, voz en beta y control del ordenador en beta, apagado hasta activarlo.
- Requisitos orientativos del proyecto: chat con un modelo 3B en 8 GB de RAM sin GPU; un 8B cómodo con 6 GB de VRAM; imagen desde 6–8 GB de VRAM y vídeo grande desde 12 GB o más. El gestor marca qué modelos encajan antes de descargarlos.
- Privacidad declarada en modo local: sin kit de analítica ni informes de fallos; la aplicación comprueba actualizaciones en GitHub y cuenta pulsaciones del interruptor Cloud sin identificador. Con LU Cloud o claves API de terceros, los datos ya salen a ese proveedor.

## Matices que el reel no cuenta

### Gratis y local, con una nube opcional dentro

La aplicación y el modo local son gratuitos. Dentro de la misma ventana hay LU Cloud de pago —paquete de créditos o suscripción— y la opción de usar claves de OpenAI, Anthropic, OpenRouter y otros. Eso no invalida el modo local, pero hay que mirar el interruptor: **local de verdad solo cuando el modelo elegido corre en tu máquina**. Con Cloud, ni la privacidad ni el coste son los del titular.

### La licencia de la aplicación no cubre los modelos

AGPL-3.0 cubre Locally Uncensored, no los pesos que descargues. El catálogo mezcla modelos con licencias distintas y el propio README marca algunos de imagen como licencia de investigación no comercial. Antes de usar una salida en trabajo para clientes, revisa la licencia del modelo exacto, no solo la de la aplicación.

### Sin rechazo no significa sin límites

«Uncensored» y «abliterated» significan que el modelo tiende a no negarse. No significa que acierte, que sea seguro para alumnado o clientes, ni que todo lo generado sea legal o publicable. Para docencia y trabajo profesional hacen falta cuentas separadas, modelos elegidos a propósito, permisos mínimos y revisión humana, igual que con cualquier agente.

### Instaladores y superficie de ataque

El proyecto advierte de que el instalador NSIS de Windows aún no lleva certificado de firma de código y SmartScreen puede avisar; dice que se construye en GitHub Actions desde el código público y que el canal de actualización está firmado. La vía prudente sigue siendo descargar solo de las releases oficiales y verificar lo que el proyecto publique para comprobarlo, sin desactivar el antivirus a ciegas.

El agente puede leer y escribir archivos, ejecutar shell y código, usar MCP y, en beta, controlar ratón y teclado en aplicaciones aprobadas. El proyecto documenta puertas de permiso y exclusiones —terminales, gestores de contraseñas y campos de contraseña—, pero es una superficie grande: pruébalo primero en VM o cuenta separada, en modo lectura o Plan, y no le des banca, compras, borrados ni credenciales reales.

El acceso remoto por LAN o túnel Cloudflare y la API local compatible con OpenAI también son puertas. Déjalos apagados si no los necesitas; si los activas, token, red local o VPN y nunca exposición directa a internet sin autenticación.

### Rendimiento real

En un servidor CPU sin GPU, el chat con modelos pequeños o medianos puede funcionar, pero imagen y sobre todo vídeo serán lentos o inviables según el modelo. La cifra que manda no es «todo en uno», sino RAM, VRAM y segundos por respuesta o por imagen medidos en tu máquina.

## Instalación segura

1. Descarga solo desde las [releases del repositorio original](https://github.com/PurpleDoubleD/locally-uncensored/releases/latest).
2. Empieza en modo local, sin cuenta Cloud y sin claves API.
3. Deja que detecte tu Ollama u otro motor existente antes de instalar otro; revisa qué descarga y cuánto ocupa.
4. Elige primero un modelo pequeño que encaje en tu RAM/VRAM y comprueba su licencia.
5. Agent y Code en modo lectura o Plan, en una carpeta de proyecto desechable y con Git inicializado.
6. Control del ordenador, acceso remoto y API en red apagados hasta necesitarlos y entender sus permisos.

## Riesgos

- **Agente con manos:** archivos, shell, web, MCP y control del ordenador. Permisos mínimos, confirmación antes de enviar, comprar, publicar o borrar, y ojo a instrucciones inyectadas en webs, documentos o correos que lea.
- **Modelos sin rechazo:** útiles para no pelear con negativas en trabajo legítimo, peligrosos si se ofrecen a alumnado o clientes sin filtro, cuentas y revisión.
- **Licencias de modelos:** el riesgo profesional principal junto a los permisos del agente.
- **Nube opcional:** LU Cloud y API de terceros rompen la promesa local si se activan sin darse cuenta.
- **Producto en evolución rápida:** voz y control del ordenador en beta, macOS en beta y cambios frecuentes. Fija la versión probada y actualiza con copia previa.

## Encaje con un stack local

Encaja como laboratorio de escritorio y escaparate de lo que hoy puede hacer la IA local en una sola aplicación: chat, imagen, vídeo y agente sin terminal. Para un servidor sin GPU y para alumnado, una arquitectura propia con Ollama, permisos por usuario y registro sigue siendo más controlable y auditable; Locally Uncensored brilla en el puesto del profesor o en un equipo con GPU para preparar material y comparar modelos.

Como ejemplo docente es muy bueno para separar tres ideas que el marketing mezcla: aplicación libre, modelo con su propia licencia y ejecución local frente a nube opcional.

## Veredicto

Proyecto grande, activo y con la idea correcta para quien quiere IA local sin montar el puzle a mano. El titular «gratis, abierto y sin censura» es cierto para la aplicación y su catálogo, con tres asteriscos: la nube de pago vive dentro, cada modelo manda su licencia y un agente sin rechazo necesita más correa, no menos. En local, con permisos mínimos y modelos revisados, es material de primera.
