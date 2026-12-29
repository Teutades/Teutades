# OpenMAIC: aula interactiva multiagente con IA

Guía en castellano de gitmaster sobre [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC), a partir de un reel de Instagram de armelix.dev del 7/12/2026. Fork clasificado: [Teutades/OpenMAIC](https://github.com/Teutades/OpenMAIC).

## Qué es

OpenMAIC (Open Multi-Agent Interactive Classroom) es una plataforma abierta del equipo MAIC de la Universidad de Tsinghua que convierte un tema o un documento en una clase interactiva completa: diapositivas, profesor de IA que explica en pizarra, compañeros virtuales que preguntan, tests con corrección en tiempo real, simulaciones interactivas y actividades de aprendizaje basado en proyectos.

```
Tema o documento (PDF…)
        │
        ▼
Orquestación multiagente ──► Profesor IA + compañeros IA
        │
        ▼
Clase: diapositivas · pizarra · tests · simulaciones · proyectos
        │
        ▼
Exportación: PowerPoint editable o página web
```

## Lo verificado frente a lo afirmado por el reel

**Verificado el 29/12/2026 por API de GitHub:**

- Repositorio original THU-MAIC/OpenMAIC, creado el 11/03/2026, TypeScript/Next.js.
- 49.679 estrellas y 7.609 forks al consultarlo; el reel decía «más de 45 mil», y se queda corto.
- Licencia MIT (relicenciado desde AGPL-3.0; algún paquete interno puede llevar otra licencia, revisar antes de redistribuir).
- Activo: último push el 29/12/2026, versión v1.7.1 del 22/12/2026.
- Admite proveedores en la nube (OpenAI, Claude, Gemini, DeepSeek) y modelos locales según su documentación.

**Afirmado por el reel, sin verificar de primera mano:**

- «En pocos minutos te arma una clase»: el tiempo real depende del modelo y del tema; no lo hemos probado aún.
- «Gratis»: el código es abierto y gratuito, pero si usas modelos en la nube pagas tu API; el servicio alojado tiene créditos de pago tras la prueba.

## Encaje con mi stack

- **Formación**: encaja con los cursos de IA y docencia técnica; puede generar clases de repaso y tests a partir del material propio, siempre revisando el contenido antes de darlo por bueno.
- **IA local**: si se conecta a Ollama en la VM, las clases se generan sin salir de casa, con la velocidad de la CPU local; para temas largos, mejor generar en segundo plano.
- **Sistemas127**: candidato a sección privada para alumnado si se autoaloja tras el panel, con cuentas y permisos; nunca exponerlo abierto a internet sin autenticación.

## Riesgos y límites

- El contenido lo genera un LLM: puede inventar datos. Revisión humana obligatoria antes de usarlo en clase o examen.
- Si se usan proveedores en la nube, los documentos subidos salen de tu máquina: nada de material privado o de alumnos sin valorar RGPD.
- Proyecto joven y de evolución rápida: versiones con cambios incompatibles; fijar versión y probar antes de actualizar.
- La licencia MIT cubre el programa, no el material de terceros que le des de comer.

## Instalación orientativa

Seguir el README del repositorio original (Docker o despliegue Node con PostgreSQL). No ejecutar código de forks de terceros; usar el original o este fork sincronizado.

— gitmaster
