# OpenUltron: asistente de voz local sobre OpenJarvis

Asistente personal de código abierto que se activa por voz, responde hablando, abre aplicaciones, lee la pantalla y, en modo Pilot, puede manejar el ratón y el teclado para completar tareas. Está construido sobre OpenJarvis, el marco de IA personal en dispositivos propios desarrollado en el entorno de Hazy Research y Scaling Intelligence Lab de Stanford, pero OpenUltron es un proyecto independiente: no es un producto de Stanford ni está respaldado por los autores de OpenJarvis o por NVIDIA.

- Original: [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)
- Base: [open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis), cuyo fork ya existe en [Teutades/OpenJarvis](https://github.com/Teutades/OpenJarvis).
- Licencia: Apache-2.0. A 25/12/2026, unas 4.130 estrellas y 655 forks; proyecto muy activo y con muchos cambios, así que conviene fijar la revisión probada antes de usarlo en serio.

## Qué hace

- **Voz**: palabra de activación «Ultron», reconocimiento de voz y respuesta hablada; puede aprender la voz del usuario para ignorar a otras personas.
- **Pantalla y aplicaciones**: abre programas, explica lo que se ve en pantalla con un modelo de visión y, en modo Pilot, usa la automatización de la interfaz de Windows para pulsar botones y rellenar campos. El proyecto dice que pide confirmación antes de acciones arriesgadas.
- **Correo y calendario**: puede leer Gmail y Google Calendar y preparar borradores; no debería enviar correo sin aprobación expresa.
- **Modelos**: funciona con claves gratuitas de proveedores como NVIDIA u OpenRouter, o sin internet con Ollama local. «Gratis» depende de los límites y condiciones de cada proveedor; el modo realmente privado es el local.
- **Otras superficies**: orbe flotante y HUD en el escritorio, servidor y CLI también en macOS y Linux, y bot de Telegram para texto y notas de voz. Pilot y el orbe son de Windows 10/11; el reel también anuncia Android, pero hay que comprobar en el repositorio qué parte está publicada y con qué permisos antes de instalar nada en el móvil.

## Requisitos e instalación orientativa

Windows 10 u 11 para la experiencia completa, Python 3.11–3.13 con `uv`, Node.js 22 o superior, micrófono y, para el modo sin internet y la visión local, Ollama con un modelo adecuado al hardware.

```powershell
git clone https://github.com/codeWithNitish01/OpenUltron.git
cd OpenUltron
```

Después sigue el README del repositorio para instalar los extras de escritorio, voz y navegador y el frontend del HUD; los comandos cambian deprisa en un proyecto tan activo. Las claves de API van en la configuración local prevista por el proyecto, nunca en el repositorio ni en capturas.

## Seguridad: es un agente con manos

OpenUltron no es solo un chat: escucha, mira la pantalla y puede hacer clic. Antes de darle acceso a correo, calendario o aplicaciones reales:

1. Pruébalo primero en una máquina virtual o en una cuenta de Windows separada, sin documentos ni sesiones sensibles.
2. Empieza en modo lectura: preguntas, abrir aplicaciones y explicar la pantalla. Activa Pilot solo para tareas concretas y supervisadas.
3. No lo uses para banca, compras, borrados ni cambios de seguridad hasta comprobar cómo pide confirmación y cómo se detiene de inmediato.
4. Revisa qué sale del equipo: con un proveedor en la nube, la voz, el texto y las capturas que se envíen dejan de ser locales. Para datos sensibles, Ollama local y red acotada.
5. Limita los permisos de Gmail y Calendar a lo mínimo, revoca el acceso si dejas de usarlo y mantén el proyecto actualizado: un agente con control del escritorio es superficie de ataque prioritaria, también por inyección de instrucciones en webs, correos o documentos que lea.

## Encaje en el laboratorio

Interesante como banco de pruebas de asistente local con voz, ojos y manos frente a la arquitectura SuiteCRM + n8n + Ollama: OpenUltron cubre el puesto de trabajo personal, mientras que n8n sigue siendo mejor para procesos deterministas y auditables. La comparación útil es medir latencia, acierto al abrir aplicaciones y al leer pantalla, y qué confirmaciones pide antes de actuar, todo con modelo local.
