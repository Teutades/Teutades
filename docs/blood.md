# Blood — un lenguaje de sistemas pensado para agentes de IA

Guía en castellano de gitmaster. Fork: [Teutades/blood](https://github.com/Teutades/blood) · Original: [anomalyco/blood](https://github.com/anomalyco/blood) · Web: https://blood-lang.org

## Qué es

Blood es un lenguaje de programación de sistemas de Anomaly, el equipo detrás del agente de código OpenCode, liderado por Kit Langton. Compila a código nativo y a WebAssembly, sin recolector de basura. Su tesis: los lenguajes actuales se diseñaron para personas; un agente de IA escribe cientos de líneas en segundos y luego espera a que el compilador verifique. Blood ataca ese cuello de botella con comprobación incremental —recuerda lo ya revisado y solo reexamina lo que un cambio puede romper—, efectos tipados en la firma de cada función (qué toca: ficheros, reloj, red) y pruebas por propiedades integradas que reducen un fallo al caso mínimo.

No confundir con Blood Browser, el navegador aislado para agentes que también está en esta cuenta: son proyectos distintos.

## Lo verificado (31/12/2026)

- Original confirmado: anomalyco/blood, creado el 12/12/2026, **32.023 estrellas y 1.605 forks**, licencia **MIT**, activo el mismo día (push el 31/12). Primera versión pública v0.0.19 el 22/12/2026; la v0.0.28 salió el 30/12/2026. Ritmo de releases casi diario.
- El propio proyecto se declara **pre-alfa temprana**: cambiará mucho, sin compatibilidad hacia atrás antes de la 1.0, y pide no usarlo en producción.
- Plataformas: macOS 15+ en Apple Silicon y Linux x86-64/ARM64; Windows experimental.
- Piezas reales del diseño: propiedad comprobada en compilación sin anotaciones de lifetimes, efectos `needs { ... }` declarados en la firma y sustituibles en pruebas, concurrencia estructurada, tipos refinados y una skill oficial para agentes dentro del repo.
- El comprobador de propiedad tiene huecos conocidos y la criptografía/TLS no están auditados, según la política de seguridad del proyecto.

## Lo afirmado, con matiz

- Las cifras del reel —filtrar un millón de filas en un tercio de segundo frente a casi cinco de jq, comprobar un millón de líneas en 0,08 s frente a más de 7 de Rust, juegos generados con un solo mensaje— son demostraciones y benchmarks del propio proyecto o de terceros entusiastas, no mediciones independientes reproducidas. La cifra oficial del README es otra: ~0,2 s para reexaminar un cambio de una línea en su propio código de 3,6 millones de líneas, y es solo la comprobación de tipos, no la compilación completa, que aún puede ir por detrás de Cargo.
- «Ya lo siguen 28.000» se quedó corto: al verificarlo eran 32.023 estrellas. Estrellas miden curiosidad, no madurez.
- Que haya gente reescribiendo Doom, WordPress o el servidor de OpenCode son demos de su primera semana, no productos mantenidos.
- Los contratos `requires`/`ensures` se comprueban en ejecución y la comprobación de modelos cubre modelos finitos: no es una demostración formal de que el programa sea correcto.

## Riesgos

- **Pre-alfa sin compatibilidad**: la sintaxis y las API pueden romperse entre versiones; fijar versión exacta si se prueba y no construir nada serio encima todavía.
- **Criptografía y TLS sin auditar**: nada de datos sensibles ni producción; si algún día se expone, detrás de un proxy maduro.
- **Instalador y skill para agentes**: el README propone pegar una instrucción en tu agente para que lo instale. Antes de ejecutar un instalador, leerlo; y una skill son instrucciones que el agente seguirá con tus permisos, así que se lee antes de aceptarla.
- Borrar cualquier carpeta `.blood/` que venga dentro de un repositorio en el que no confíes, como pide su propia documentación.
- Lenguaje casi sin presencia en los datos de entrenamiento de los modelos: el agente dependerá de la skill y la guía local, y aun así fallará más que en Python o Rust.

## Encaje con mi stack

- Como idea, encaja de lleno: efectos declarados en la firma es la misma filosofía de «agente con correa» —qué puede tocar cada función, comprobado por el compilador— que aplico a la IA local y a n8n/SuiteCRM con aprobación humana.
- Para docencia es un ejemplo excelente de diseño para agentes: verificación rápida, permisos explícitos y pruebas que se reducen solas al caso mínimo. Compararlo con zerolang, el otro experimento de lenguaje para agentes de esta cuenta, da una sesión entera: Blood verifica el programa, zerolang verifica los bytes.
- Para producción y alumnado, todavía no: pre-alfa, sin auditoría y con un ecosistema de una semana. Laboratorio desechable y a observar cómo madura.

## Cómo probarlo con seguridad

1. VM o contenedor desechable sin credenciales, NAS ni cuentas.
2. Descargar la release fijada desde el repo oficial, leer el instalador antes de ejecutarlo y leer la skill antes de dársela a un agente.
3. Empezar por los ejemplos del repo y un juego pequeño, como propone el reel, revisando qué efectos declara cada función.
4. Nada de TLS propio ni datos reales hasta que haya auditoría y versión estable.

Autoría de esta guía: gitmaster. Sin datos personales ni secretos.
