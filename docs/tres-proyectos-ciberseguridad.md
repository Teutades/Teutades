# Tres proyectos de ciberseguridad para rehacer en el laboratorio

Guía en castellano de los tres proyectos mostrados en el reel de @ohmyh4ck
(«3 proyectos de ciberseguridad que le darían valor a tu portfolio»).
Los tres viven en el mismo repositorio original,
[CarterPerez-dev/Cybersecurity-Projects](https://github.com/CarterPerez-dev/Cybersecurity-Projects)
(70 proyectos, licencia AGPL-3.0), y el fork de trabajo es
[Teutades/Cybersecurity-Projects](https://github.com/Teutades/Cybersecurity-Projects).
La documentación va aquí, en el repositorio del perfil, para no tocar el fork
y que siga sincronizándose con el original sin conflictos.

```text
Reel: 3 proyectos
├─ 01 Monitor the Situation → panel SOC de amenazas en tiempo real (Go)
├─ 02 HSM Emulator          → caja fuerte criptográfica por software (Zig, PKCS#11)
└─ 03 Canary Token Generator→ trampas digitales con alerta Telegram (Go)
```

Regla común: todo se prueba en laboratorio aislado o en la VM propia, nunca
contra sistemas de terceros sin autorización escrita.

---

## 01 · Monitor the Situation — panel de amenazas en tiempo real

Ruta en el fork: `PROJECTS/advanced/monitor-the-situation-dashboard`

### Qué es

Un panel de conciencia situacional tipo SOC que fusiona **11 fuentes vivas**
en una sola vista con globo 3D: escaneos masivos (DShield), caídas de
internet y secuestros BGP (Cloudflare Radar), CVE nuevos con puntuación EPSS
(NVD + FIRST), catálogo CISA KEV de vulnerabilidades explotadas, víctimas de
ransomware (ransomware.live), ticks BTC/ETH (Coinbase WebSocket), terremotos
(USGS), clima espacial (NOAA SWPC), eventos mundiales (Wikipedia ITN +
GDELT) y posición de la ISS. Alertas configurables por toast, banner,
sonido, Telegram o Discord.

### Arquitectura

```text
11 fuentes ─► recolectores (goroutines errgroup, un binario Go)
           ─► bus de eventos interno (sin intermediarios de mensajería)
           ─► WebSocket ─► navegadores (React 19 + MapLibre GL)
           └► PostgreSQL 16 (series temporales, índices BRIN) + Redis 7
```

- Backend: Go 1.25, chi v5, `coder/websocket`, pgx, migraciones goose,
  Argon2id y JWT con claves Ed25519 rotadas.
- Frontend: React 19, TypeScript, Vite, TanStack Query, Zustand, D3.
- Infra: Docker Compose, nginx como proxy inverso; en producción, túnel
  Cloudflare. Secretos de webhooks cifrados en reposo con AES-256.

La lección de ingeniería es el patrón recolector + bus + fan-out WebSocket
con cadencias de sub-segundo a diaria en un único binario.

### Requisitos e instalación

- Go 1.25+, Node 20+ con `pnpm`, Docker con Compose y `just`.
- Claves opcionales: `CF_RADAR_TOKEN` (Radar), `NVD_API_KEY` y
  `ABUSEIPDB_API_KEY` (opcionales). Sin ellas, el resto de fuentes funciona.

```bash
git clone https://github.com/Teutades/Cybersecurity-Projects.git
cd Cybersecurity-Projects/PROJECTS/advanced/monitor-the-situation-dashboard
cp .env.example .env   # rellenar solo las claves que se tengan
just dev-up
# http://localhost:8432
```

Producción según el proyecto: `just prod-redeploy` y `just migrate`.
Tests: `cd backend && go test -race ./...`.

### Cómo rehacerlo paso a paso (versión propia)

1. Un recolector por fuente con su cadencia y su contexto cancelable.
2. Normalizar todo a un evento común (tipo, hora, severidad, geo, payload).
3. Bus interno con canales; snapshot REST para arranque en frío y
   WebSocket para el flujo en vivo.
4. Persistencia append-only en PostgreSQL con índices BRIN por tiempo.
5. Panel con mapa y tarjetas por fuente; alertas por reglas simples
   (KEV nuevo, EPSS alto, secuestro BGP) a Telegram/webhook.
6. Autenticación JWT y modo lectura pública si se expone.

### Riesgos y encaje en el laboratorio

- Exponerlo a internet exige autenticación, límites de tasa y no filtrar
  claves de API en el frontend; los tokens van solo en `.env` del servidor.
- Las fuentes gratuitas tienen límites: respetar cadencias y caché.
- Encaje: pantalla de situación para el SOC Wazuh propio y material de
  clase sobre inteligencia de amenazas; se puede alimentar Wazuh con las
  alertas KEV/EPSS vía webhook.

---

## 02 · HSM Emulator — caja fuerte criptográfica por software

Ruta en el fork: `PROJECTS/advanced/hsm-emulator`

### Qué es

Un **módulo de seguridad hardware (HSM) emulado por software** escrito en
Zig que compila a una biblioteca compartida Cryptoki real (`.so`
PKCS#11 v2.40). Se carga con `pkcs11-tool`, OpenSSL o cualquier anfitrión
PKCS#11 igual que una tarjeta inteligente o un HSM físico: genera y guarda
claves, firma y cifra, y mantiene el material privado sellado en disco y
puesto a cero en RAM. No sustituye a un HSM certificado para producción,
pero sí sirve para aprender, desarrollar y probar sin hardware.

### Arquitectura

```text
Anfitrión PKCS#11 (pkcs11-tool / OpenSSL / p11-kit)
        │ ABI en C
        ▼
C_GetFunctionList ─► fachada ABI (src/ck.zig + src/api/*.zig)
                  ─► núcleo (sesiones, objetos, token, clave maestra)
                  ─► cripto (std.crypto de Zig + libcrypto para RSA)
```

- ABI v2.40 escrita a mano (68 funciones) y **verificada en compilación**
  contra las cabeceras oficiales OASIS: tamaños, desplazamientos y firmas.
- 21 mecanismos: SHA-2, HMAC, AES-CBC/CBC-PAD/GCM, ECDSA P-256/P-384,
  RSA 2048–4096 (PKCS#1 v1.5, PSS, OAEP), ECDH, envoltura de claves
  RFC 3394 y RNG del sistema operativo.
- PIN con Argon2id, bloqueo tras tres intentos, roles Security Officer y
  User, objetos privados invisibles antes de iniciar sesión.
- En reposo: valores sensibles sellados con AES-256-GCM bajo clave maestra
  envuelta por el PIN del usuario; al cerrar sesión la clave se borra de
  memoria de forma segura y un fallo de resellado cierra en falso seguro.

### Requisitos e instalación

- Zig 0.16, OpenSC (`pkcs11-tool`) y OpenSSL; opcional `just` y Docker.

```bash
cd Cybersecurity-Projects/PROJECTS/advanced/hsm-emulator
./install.sh        # comprueba dependencias, compila ReleaseSafe y prueba
zig build test      # cruce ABI contra OASIS + tests
zig build smoke     # carga la .so real y recorre el ciclo completo
just docker-demo    # alternativa sin Zig en el anfitrión
```

Uso básico con `pkcs11-tool` (PIN de ejemplo, cambiar siempre):

```bash
MOD=zig-out/lib/libhsm.so
pkcs11-tool --module $MOD -L
pkcs11-tool --module $MOD -M
pkcs11-tool --module $MOD --init-token --label laboratorio --so-pin CAMBIA_SO
pkcs11-tool --module $MOD --init-pin --so-pin CAMBIA_SO --pin CAMBIA_USER
pkcs11-tool --module $MOD -l --pin CAMBIA_USER \
  --keypairgen --key-type rsa:2048 --label firmante
```

Para pruebas, apuntar `ANGELAMOS_HSM_TOKEN` y `ANGELAMOS_HSM_OBJECTS` a una
carpeta temporal y no usar jamás claves reales de producción.

### Cómo rehacerlo paso a paso (versión propia)

1. Implementar la ABI PKCS#11 mínima: `C_GetFunctionList`, inicializar,
   slots y token.
2. Sesiones y login con PIN derivado con Argon2id y bloqueo por intentos.
3. Almacén de objetos por atributos con visibilidad según sesión.
4. Mecanismos por capas: digest/HMAC, AES, EC, RSA vía libcrypto.
5. Sellado en reposo con AES-GCM y borrado seguro de secretos en RAM.
6. Pruebas contra la herramienta real (`pkcs11-tool`) y cruce de ABI
   contra las cabeceras oficiales en cada compilación.

### Riesgos y encaje en el laboratorio

- Un emulador no da la garantía física de un HSM: quien controla la máquina
  puede atacar el proceso. Para claves de verdad, hardware o KMS.
- Ideal para clase de criptografía aplicada y para probar integraciones
  PKCS#11 (firma de documentos, certificados) sin comprar hardware.
- Encaje: laboratorio de ciberseguridad y cursos CP; comparar con SoftHSM2.

---

## 03 · Canary Token Generator — trampas digitales

Ruta en el fork: `PROJECTS/beginner/canary-token-generator`

### Qué es

Generador **autoalojado de honeytokens**: crea siete tipos de artefacto
señuelo y avisa por Telegram o webhook en cuanto alguien los toca, con IP,
hora, user-agent y enriquecimiento GeoIP. Es la misma idea de
canarytokens.org, pero en tu servidor y sin enviar datos a un tercero.

Tipos: `webbug` (píxel 1×1), `slowredirect` (enlace con huella de
navegador antes de redirigir), `pdf` y `docx` con trampa al abrir,
`envfile` (.env falso con una línea canaria entre secretos plausibles),
`kubeconfig` falso que registra el intento `kubectl` y `mysql` (cadena de
conexión con un oyente TCP que habla el protocolo MySQL v10 y deniega).

### Arquitectura

```text
Operador ─► API/web (Go + React) ─► genera artefacto con URL única
Artefacto plantado ─► toque ─► ruta pública /c/{token} o /k/{token}
                   ─► evento (PostgreSQL) ─► dedup Redis 15 min
                   ─► alerta Telegram / webhook firmado HMAC
```

- Backend Go 1.25 (chi, pgx, goose, OpenTelemetry), frontend React 19.
- PostgreSQL 18 y Redis 7; Docker Compose; túnel Cloudflare opcional para
  exponer sin abrir puertos. Turnstile y límites de tasa al crear tokens.
- URL de gestión por UUID para compartir disparos sin dar credenciales.

### Requisitos e instalación

- Docker con Compose y `just`; para alertas, bot de Telegram propio o un
  webhook HTTPS. Dominio público o túnel para que los artefactos lleguen.

```bash
cd Cybersecurity-Projects/PROJECTS/beginner/canary-token-generator
just init     # genera .env, puertos aleatorios y token de operador
just dev-up   # nginx + Vite + Go + Postgres + Redis + Jaeger
# abrir la URL que imprime just init (p. ej. http://localhost:22784)
```

Primera prueba segura: crear un `webbug`, abrir su URL desde otra pestaña
o el móvil y comprobar el evento y la alerta. Después, un `.env` señuelo
en una carpeta de laboratorio y tocar solo su línea canaria.

### Cómo rehacerlo paso a paso (versión propia)

1. Modelo token/evento con identificador imposible de adivinar.
2. Ruta pública de disparo que registra IP, hora y user-agent y responde
   con el artefacto esperado (píxel, redirección, error MySQL…).
3. Generadores por tipo con plantillas plausibles y una sola línea canaria.
4. Notificación asíncrona con deduplicación para no inundar Telegram.
5. Panel de gestión con autenticación y enlaces de solo lectura por token.
6. Endurecimiento: límites de tasa, validación, logs sin secretos y
   retención corta de eventos con datos personales (IP).

### Riesgos y encaje en el laboratorio

- Solo plantar señuelos en sistemas propios o con autorización; nada de
  rastrear a terceros. La IP es dato personal: minimización y retención.
- Los artefactos no deben contener secretos reales ni parecerse a
  credenciales válidas utilizables fuera del señuelo.
- Encaje: detección temprana en el SOC propio (señuelos en servidores y
  portátiles de aula) y ejercicio red team/blue team medible en Wazuh.

---

## Orden recomendado para rehacerlos

1. **Canary Token Generator** — impacto inmediato en el SOC y el aula.
2. **Monitor the Situation** — pantalla de situación y fuentes de intel.
3. **HSM Emulator** — el más profundo; criptografía y ABI de sistemas.

Licencia de los tres: AGPL-3.0. Si se publica una versión modificada como
servicio de red, hay que ofrecer su código fuente según la licencia.
