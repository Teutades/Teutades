# Cinco herramientas para pasarle a tu app antes de que te la hackeen

Guía en castellano a partir de un reel de @arnau_dev que recomienda revisar una aplicación —también si se ha creado con un agente de código— con cinco herramientas complementarias. No hacen lo mismo: cada una mira una capa distinta.

```text
Código e historial ──► Gitleaks ──► secretos filtrados
Código fuente ────────► Semgrep ───► fallos de programación (SAST)
Dependencias e IaC ───► Trivy ─────► CVE, secretos y mala configuración
App en marcha ────────► Strix ─────► pentest autónomo con IA
App + código ─────────► Shannon ───► pentest con IA y exploits de prueba
```

## 1. Strix: pentester autónomo con IA

- Original: [usestrix/strix](https://github.com/usestrix/strix), Apache-2.0.
- Qué hace: agentes de IA que exploran una aplicación web, API, repositorio o directorio, ejecutan pruebas en un sandbox Docker y validan hallazgos con pruebas de concepto.
- Requisitos: Docker en marcha y clave de un proveedor de modelo compatible; también puede apuntar a un endpoint local compatible.
- Arranque orientativo:

```bash
curl -sSL https://strix.ai/install | bash
strix --target ./mi-app
# En CI o sin interfaz, con presupuesto máximo:
strix -n -t ./ --scan-mode quick --max-budget 10
```

Antes de ejecutar un instalador con `curl | bash`, conviene leer el script o usar la instalación por `pipx`. Solo debe probarse contra sistemas propios o con autorización escrita. Fija presupuesto y alcance: un agente ofensivo puede generar mucho tráfico y coste de modelo.

## 2. Gitleaks: secretos en el código y en el historial

- Original: [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks), MIT.
- Qué hace: busca claves, tokens, contraseñas y claves privadas en archivos y en commits antiguos. Borrar un secreto en el último commit no lo elimina del historial.
- Instalación: binario de GitHub Releases, Homebrew, Docker o `go install github.com/gitleaks/gitleaks/v8@latest`.
- Uso:

```bash
gitleaks git . --redact --report-format sarif --report-path gitleaks.sarif
gitleaks dir . --redact
```

Si aparece un secreto real, la corrección no es solo borrarlo: hay que **revocarlo y rotarlo**, revisar dónde se usó y después limpiar el historial si procede. Usa `--redact` para no volver a imprimir el valor en logs.

## 3. Semgrep: análisis estático del código

- Original: [semgrep/semgrep](https://github.com/semgrep/semgrep), LGPL-2.1 para el motor abierto.
- Qué hace: SAST multilenguaje con reglas que se parecen al código buscado; detecta inyecciones, XSS, criptografía débil, deserialización insegura y otros patrones.
- Instalación: `pipx install semgrep`, Homebrew o Docker.
- Uso:

```bash
semgrep scan --config auto .
semgrep scan --config p/owasp-top-ten --config p/secrets .
semgrep scan --config ./mis-reglas/ --metrics=off .
```

`--config auto` descarga reglas del registro según los lenguajes detectados. Para código privado o entornos sin salida, mejor reglas locales o paquetes explícitos con métricas desactivadas. Semgrep no ejecuta la app: complementa, no sustituye, a un pentest.

## 4. Trivy: dependencias, contenedores e infraestructura

- Original: [aquasecurity/trivy](https://github.com/aquasecurity/trivy), Apache-2.0.
- Qué hace: escanea vulnerabilidades conocidas en dependencias e imágenes, secretos, mala configuración de IaC/Docker/Kubernetes, licencias y SBOM.
- Instalación: Homebrew, repositorio apt oficial, binario de releases o Docker.
- Uso:

```bash
trivy fs --scanners vuln,secret,misconfig .
trivy fs --severity HIGH,CRITICAL --exit-code 1 .
trivy image mi-app:latest
trivy repo https://github.com/organizacion/repositorio
```

Prioriza por explotabilidad y exposición, no solo por CVSS: una CVE crítica en una librería no alcanzable no es igual que una en el borde público. Actualiza, sustituye o mitiga y vuelve a escanear.

## 5. Shannon: pentest con IA de caja blanca

- Original: [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon), AGPL-3.0.
- Fork ya existente: [Teutades/shannon](https://github.com/Teutades/shannon), clasificado en Pentesting.
- Guía propia: [Shannon, pentester con IA](shannon-pentester-ia.md).
- Qué aporta frente a Strix: otro enfoque de agente ofensivo que analiza código y ejecuta exploits reales para demostrar el fallo. No conviene lanzar dos agentes ofensivos a la vez sin control; elige uno por ejercicio, con alcance, ventana y presupuesto cerrados.

## Orden recomendado en laboratorio y en CI

1. **Gitleaks** en pre-commit y CI: barato y evita el error más caro.
2. **Semgrep** en cada pull request: fallos del código propio.
3. **Trivy** en cada build: dependencias, imagen e IaC.
4. **Strix o Shannon** contra una copia de staging aislada, con datos sintéticos y autorización.
5. Corregir, repetir el escaneo que encontró el fallo y guardar evidencia SARIF/JSON sin secretos.

## Encaje en el laboratorio y el aula

Es una cadena DevSecOps completa para enseñar por capas: secretos, SAST, SCA/IaC y pentest dinámico. En un SOC, los informes SARIF pueden alimentar el seguimiento de vulnerabilidades; en red team, Strix/Shannon sirven como adversario automatizado contra aplicaciones vulnerables de laboratorio, nunca contra producción sin autorización escrita.

## Estado de los forks

Shannon ya está en la cuenta. Strix, Gitleaks, Semgrep y Trivy quedaron pendientes el 25/12/2026 por el límite secundario de creación de GitHub, anotados para la reanudación nocturna en serie, clasificados en Ciberseguridad/Pentesting con descripción y topics en castellano.
