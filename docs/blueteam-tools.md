# BlueTeam-Tools: caja de herramientas del equipo azul

Guía en castellano a partir de una publicación de @githubprojects sobre **BlueTeam-Tools**, una colección curada de más de 70 herramientas y recursos para defensa y respuesta a incidentes.

- Original: [A-poc/BlueTeam-Tools](https://github.com/A-poc/BlueTeam-Tools).
- Es una lista comentada, no un programa: cada entrada enlaza a la herramienta o recurso original, con su instalación y uso en su propio proyecto. Revisa licencia y vigencia de cada una antes de adoptarla; una lista curada envejece.

## Cómo está organizada

```text
BlueTeam-Tools
├─ Consejos blue team
├─ Threat hunting
├─ Descubrimiento y mapeo de red
├─ Gestión de vulnerabilidades
├─ Monitorización de seguridad
├─ Herramientas y técnicas de amenaza
├─ Inteligencia de amenazas
├─ Planificación de respuesta a incidentes
├─ Detección y análisis de malware
├─ Forense digital
├─ Recuperación de datos
└─ Formación
```

Ejemplos por bloque: Sysmon, Kibana/Logstash y Velociraptor en monitorización; MISP en inteligencia de amenazas; OpenVAS y Lynis en vulnerabilidades; Ghidra, YARA y sandboxes en malware; Autopsy y The Sleuth Kit en forense; marco NIST y planes de respuesta y de ransomware en planificación.

## Cómo usarla sin ahogarse

1. Parte del problema, no de la lista: ¿detectar, cazar, responder o recuperar?
2. Elige una herramienta por bloque y pruébala en laboratorio con datos sintéticos.
3. Comprueba mantenimiento, licencia, firma de binarios y qué telemetría genera ella misma.
4. Integra solo lo que aporte una detección o una evidencia que hoy no tienes; cada agente nuevo es superficie y ruido.
5. Documenta el procedimiento: una herramienta sin runbook no es capacidad de respuesta.

## Encaje con Wazuh y el SOC

La colección complementa un SOC basado en Wazuh: Velociraptor para caza y forense en endpoint, MISP para indicadores, Sysmon para telemetría Windows de calidad y los planes NIST/ransomware como plantilla de procedimiento. En el aula sirve como mapa del territorio defensivo frente a las listas red team: misma red, mirada opuesta.

Aviso honesto: parte de las entradas son servicios comerciales o con prueba gratuita, y algunos enlaces pueden estar muertos. La lista vale como índice, no como recomendación automática de compra ni de instalación.

## Estado del fork

El fork de `A-poc/BlueTeam-Tools` quedó pendiente el 25/12/2026 por el límite secundario de creación de GitHub, anotado para la reanudación nocturna en serie, clasificado en Ciberseguridad con descripción y topics en castellano.
