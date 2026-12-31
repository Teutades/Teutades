# VoiceStudio: estudio de voz local con IA

> Guía en castellano de gitmaster. Fork clasificado: [Teutades/VoiceStudio](https://github.com/Teutades/VoiceStudio) · Original: [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)

VoiceStudio es una aplicación de voz con IA que se ejecuta en tu propio equipo: clonación y diseño de voz, doblaje de vídeo, dictado, transcripción, narración y audiolibros. Es la alternativa local que el reel presenta frente a servicios de voz en la nube como ElevenLabs.

## Esquema mental

```text
Grabación de referencia (con permiso)
        │
        ▼
VoiceStudio en tu equipo ──► modelo local elegido ──► audio generado
        │                              │
        ├─ transcripción local         └─ licencia propia de cada modelo
        ├─ doblaje de vídeo
        └─ API local / MCP para automatizar
```

La idea clave: **local no significa automáticamente libre para cualquier uso**. La aplicación es AGPL-3.0, pero los pesos de cada modelo conservan sus propias condiciones.

## Lo que afirma el reel

- Estudio de voz abierto y totalmente local.
- Clonar, diseñar, doblar, dictar, transcribir y narrar.
- Catálogo de 646 idiomas.

## Lo verificado en el repositorio original

Comprobado el 1 de enero de 2027 en `debpalash/VoiceStudio`:

- **138.838 estrellas y 15.579 forks** en el momento de la comprobación, con actividad reciente el 31 de diciembre de 2026.
- Última versión publicada entonces: **v0.6.4-beta.5**, del 30 de diciembre de 2026 y marcada como preversión. Hay que tratarlo como producto en evolución rápida, no como pieza cerrada.
- Licencia de la aplicación: **AGPL-3.0**. Permite uso comercial de la aplicación bajo sus términos; si modificas VoiceStudio y lo ofreces a otros por red, debes ofrecer también el código fuente modificado bajo AGPL-3.0.
- Funciones documentadas: clonación de voz, diseño de voz, doblaje de vídeo, dictado, transcripción, historias y audiolibros, trabajos por lotes, API local y servidor MCP.
- Plataformas documentadas: macOS 13.3+ en Apple Silicon, Windows 10/11 x64, Linux x64 y Docker; Android e iOS figuran como vista previa. Sin GPU funciona en CPU, pero más lento.
- La aplicación pregunta antes de descargar modelos y permite descargar solo los motores necesarios.

## Matices que el reel no cuenta

### 646 idiomas es un catálogo, no una garantía uniforme

La cifra describe el catálogo de idiomas del proyecto. La cobertura y la calidad reales dependen del motor elegido, del modelo descargado, de la voz de referencia y del idioma concreto. En español hay que probarlo con frases reales y escuchar el resultado: acento, prosodia, números, nombres propios y seseo o ceceo según el uso buscado.

### La licencia del modelo manda

El aviso legal del proyecto separa tres cosas:

1. **Aplicación VoiceStudio:** AGPL-3.0.
2. **Pesos y tokenizadores:** licencia propia de cada modelo.
3. **Voz clonada y grabación de referencia:** permiso de la persona titular.

El modelo por defecto, OmniVoice, tiene código Apache-2.0 pero pesos **CC-BY-NC**, es decir, no comerciales. Por tanto, «gratis y local» no autoriza sin más a usar el audio generado en trabajo para clientes. El propio inventario de licencias del proyecto registra 63 repositorios de modelos configurados y advierte de que ninguna selección de producción tiene todavía una autorización comercial completa y revisada de principio a fin. Antes de un uso comercial hay que revisar el modelo exacto en el gestor de modelos y guardar esa comprobación.

Existen además VoiceStudio Pro, compilación cerrada con cuenta, y VoiceStudio Cloud, servicio alojado en preparación. Son opcionales; el flujo local no necesita cuenta.

### Clonar una voz exige permiso

El proyecto lo dice expresamente: clona una voz solo con permiso de su titular. Para alumnado, clientes o voces de terceros, ese permiso debe ser claro y conservarse. Una grabación encontrada en internet no es un permiso.

### Rendimiento en CPU

Sin GPU es usable, pero la generación y sobre todo el doblaje largo pueden llevar mucho tiempo en CPU. En un servidor sin GPU conviene empezar por frases cortas, un solo trabajo en cola y modelos pequeños, midiendo segundos por frase antes de prometer plazos.

## Instalación segura

La vía prudente es usar las versiones publicadas en el repositorio original y no ejecutar instaladores de terceros. En Linux, el proyecto publica instalador y paquetes; en Docker publica imágenes en GHCR y Docker Hub.

Para una prueba en Docker, la documentación usa el puerto local 3900 y una clave de API generada por ti. No expongas ese puerto a internet: déjalo en `127.0.0.1`, detrás de tu VPN o de tu proxy con autenticación, y trata la clave como una contraseña.

Antes de instalar en producción:

1. Descarga solo desde el repositorio original o sus canales enlazados.
2. Revisa qué modelos va a descargar y cuánto ocupan.
3. Comprueba la licencia del modelo elegido para tu uso concreto.
4. Prueba primero con una voz propia y un texto corto.
5. Si lo conectas por API o MCP a un agente, limita qué puede generar y dónde puede guardar el audio.

## Riesgos

- **Suplantación y fraude:** una voz clonada convincente puede usarse para engañar. Permiso, registro de uso y revisión humana antes de publicar o enviar.
- **Licencias de modelos:** el riesgo principal para trabajo comercial, como se explica arriba.
- **Datos de voz:** las grabaciones de referencia son datos personales sensibles en la práctica. Local ayuda, pero hay que proteger la carpeta de datos y las copias.
- **Superficie de red:** API local, MCP y compartición en LAN son útiles y a la vez una puerta. Revisa los ajustes de compartición y acceso remoto; no lo publiques tal cual.
- **Producto en beta:** versiones frecuentes y cambios rápidos. Fija la versión que pruebes y no actualices en mitad de un proyecto sin copia previa.

## Encaje con un stack local

Encaja muy bien como laboratorio de voz privado: doblar vídeos de clase, narrar material, transcribir grabaciones y generar audiolibros sin enviar la voz a la nube. Junto a una IA local y un automatizador puede formar una cadena completa: transcribir, resumir, narrar y archivar, todo en casa.

Para alumnado, mejor en equipo controlado o servidor interno con cuentas y permisos, voces propias o sintéticas diseñadas, y revisión de licencias antes de cualquier uso comercial. Para la voz corporativa o de avatar, hay que comprobar de oído que el español suena como se quiere; que un modelo declare español no garantiza el acento buscado.

## Veredicto

Proyecto serio, enorme y muy activo, con la idea correcta: la voz en tu equipo y sin cuenta. El titular de 646 idiomas hay que leerlo como catálogo dependiente del motor, y el punto que decide su uso profesional no es la aplicación AGPL, sino la licencia de cada modelo y el permiso de cada voz. Probado en local y con esas dos comprobaciones, es material de primera.
