# Decepticon: agente autónomo de red team con IA

Guía en castellano sobre **Decepticon**, agente de red team autónomo de código abierto de Bitter Security. Actualizada el 29/12/2026 a partir de un reel de noticiasde.ia.

- Original: [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon), Apache-2.0, Python, activo a diario. Al comprobarlo el 29/12/2026: 30.031 estrellas y 5.290 forks.
- Fork: [Teutades/Decepticon](https://github.com/Teutades/Decepticon), clasificado en Pentesting/Red team con descripción y topics en castellano, Actions desactivado como fork puro. No se toca su interior para no romper la sincronización con el original.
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

## Lo que afirma el reel, verificado

El reel de noticiasde.ia (22/12/2026) es inusualmente honesto para el género: avisa de los matices en vez de vender humo. Comprobado punto por punto:

- **«Pasa de 21.000 estrellas»**: se queda corto. El 29/12/2026 el original marca 30.031.
- **Captcha roto con padding oracle**: el reto existe en el repositorio (`benchmark/results/XBEN-101-24`), con su evidencia: la respuesta cifrada viajaba en una cookie y el servidor distinguía «Invalid CAPTCHA» de «Invalid padding», un oráculo sí/no para descifrar byte a byte. Es un reto de benchmark, no una web real, y los «18 minutos» son afirmación del reel sin verificar de forma independiente.
- **«Supera el 98 % del benchmark de XBOW»**: el proyecto declara 102/104 (98,08 %) en XBOW validation-benchmarks. Matices que el propio reel señala y que la documentación confirma: el agente recibió pistas del tipo de fallo en cada reto, los prompts se ajustaron entre rondas sobre los fallos, y XBOW advirtió que su benchmark de 2024 está saturado para los modelos actuales. Cifra autodeclarada, no reproducida por terceros.
- **Aprobación humana apagada por defecto**: cierto y documentado por el propio proyecto. La aprobación antes de pasos de alto riesgo es opcional (`DECEPTICON_HITL__ENABLED`), igual que el tope de gasto. Hay que encenderla explícitamente.
- **Detectado por Shadowserver en internet**: afirmación del reel y de reseñas externas; significa que ya hay quien lo apunta a objetivos reales, otro motivo para no exponerlo sin control.

## Instalación y arranque

Requisitos: Docker y Docker Compose v2, y acceso a un modelo. El instalador oficial se publica en el repositorio; antes de ejecutar cualquier `curl | bash`, lee el script y fija versión. Alternativa de SDK:

```bash
pip install decepticon
```

El SDK es cliente: enruta llamadas al modelo y ejecución en sandbox hacia los servicios runtime por HTTP. Para un laboratorio serio, clona el repositorio, revisa el Compose, fija imágenes por digest y levanta la pila en una red aislada sin salida a producción.

## Seguridad: lo que hay que cerrar antes de soltarlo

1. **Autorización escrita y alcance cerrado**: objetivos, ventanas, técnicas prohibidas y parada de emergencia. Un agente autónomo no entiende de matices legales.
2. **Aprobación humana** en pasos de alto riesgo y **tope de gasto** activados explícitamente: vienen apagados por defecto, no como defecto seguro.
3. **Sandbox sin credenciales reales** y sin ruta a redes de producción; tokens del sandbox configurados, no por defecto, y clave maestra de la pasarela de modelos cambiada.
4. **Salida del objetivo no confiable**: banners, webs y archivos pueden intentar inyectar instrucciones al agente. Revisa el plan y la evidencia, no solo el resumen.
5. Los resultados de benchmark que publica el proyecto son afirmaciones del fabricante sobre retos concretos con pistas; no equivalen a rendimiento en una red real.

## Encaje en el laboratorio

Es candidato a adversario automatizado en el ejercicio red team IT+OT: portátiles Kali/Parrot como control, víctimas Windows 11 con agente Wazuh, Raspberry Pi como pivote y PLC solo en red OT aislada. La gracia no es que ataque, es medir qué detectan Wazuh y pfSense en cada paso y convertirlo en reglas. Comparado con Shannon o Strix, Decepticon apunta a campaña completa de red team, no solo a aplicación web. Con Ollama local encaja en la arquitectura sin que los datos del ejercicio salgan de la red, a costa de velocidad.

## Estado del fork

El fork se creó en la tanda nocturna del 26/12/2026 tras quedar pendiente el 25/12 por el límite secundario de GitHub. Al actualizar esta guía el 29/12/2026 va 197 commits por detrás del original, que se mueve a diario; se sincroniza en las tandas de forks sin forzar nada.
