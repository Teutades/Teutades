# Decepticon: agente autónomo de red team con IA

Guía en castellano a partir de una publicación de @anastasis_king sobre **Decepticon**, un agente de red team autónomo de código abierto.

- Original: [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon), Apache-2.0.
- Lo instalable hoy es la CLI en Python con su pila Docker Compose; el runtime en Rust es una vista previa desde código y la aplicación de escritorio aún no está publicada.

## Qué hace

No es un escáner que lanza nmap y redacta un informe: pretende ejecutar cadenas de ataque completas —reconocimiento, explotación, escalada de privilegios, movimiento lateral y C2— adaptándose cuando una vía se cierra, con agentes especialistas por fase y un orquestador que reparte objetivos.

```text
Operador ──► alcance y reglas de enfrentamiento (RoE) aprobados
                │
                ▼
        Orquestador ──► agentes especialistas por fase
                │
                ▼
        Sandbox Kali aislado ──► objetivo autorizado
                │
                ▼
        Evidencia e informe
```

Puntos de arquitectura que importan:

- Los comandos se ejecutan en un sandbox Kali Linux en red operativa separada del plano de gestión.
- Cada ejercicio parte de un objetivo y unas reglas de enfrentamiento aprobados por el operador; el agente planificador no debería poder reescribir ese alcance confirmado.
- Sesiones de terminal persistentes para herramientas interactivas.
- Modelos mediante pasarela tipo LiteLLM: proveedores comerciales o Ollama local, según configuración. El software es gratuito; el coste es el modelo.

## Instalación y arranque

Requisitos: Docker y Docker Compose v2, y acceso a un modelo. El instalador oficial se publica en el repositorio; antes de ejecutar cualquier `curl | bash`, lee el script y fija versión. Alternativa de SDK:

```bash
pip install decepticon
```

El SDK es cliente: enruta llamadas al modelo y ejecución en sandbox hacia los servicios runtime por HTTP. Para un laboratorio serio, clona el repositorio, revisa el Compose, fija imágenes por digest y levanta la pila en una red aislada sin salida a producción.

## Seguridad: lo que hay que cerrar antes de soltarlo

1. **Autorización escrita y alcance cerrado**: objetivos, ventanas, técnicas prohibidas y parada de emergencia. Un agente autónomo no entiende de matices legales.
2. **Aprobación humana** en pasos de alto riesgo y **tope de gasto** activados explícitamente: en las revisiones públicas constan como opcionales, no como defecto seguro.
3. **Sandbox sin credenciales reales** y sin ruta a redes de producción; tokens del sandbox configurados, no por defecto.
4. **Salida del objetivo no confiable**: banners, webs y archivos pueden intentar inyectar instrucciones al agente. Revisa el plan y la evidencia, no solo el resumen.
5. Los resultados de benchmark que publica el proyecto son afirmaciones del fabricante sobre retos concretos; no equivalen a rendimiento en una red real.

## Encaje en el laboratorio

Es candidato a adversario automatizado en el ejercicio red team IT+OT: portátiles Kali/Parrot como control, víctimas Windows 11 con agente Wazuh, Raspberry Pi como pivote y PLC solo en red OT aislada. La gracia no es que ataque, es medir qué detectan Wazuh y pfSense en cada paso y convertirlo en reglas. Comparado con Shannon o Strix, Decepticon apunta a campaña completa de red team, no solo a aplicación web.

## Estado del fork

El fork de `BitterSecurity/Decepticon` quedó pendiente el 25/12/2026 por el límite secundario de creación de GitHub, anotado para la reanudación nocturna en serie, clasificado en Red team/Pentesting con descripción y topics en castellano.
