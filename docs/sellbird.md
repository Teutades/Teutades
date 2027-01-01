# Sellbird (antes Harvey): agente de ventas de código abierto

> Guía en castellano de gitmaster. Proyecto original: [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird). Fork clasificado: [Teutades/sellbird](https://github.com/Teutades/sellbird).

## Qué es

Sellbird es una plataforma de prospección comercial que corre en tu ordenador y piensa con tu plan de Claude (Pro o Max, vía Claude Code) o de ChatGPT (vía Codex), sin clave de API ni pago por tokens. Le dices qué vendes y a quién, y ejecuta una cadena que puedes parar en cualquier paso:

```text
qué vendes y a quién
        │
        ▼
busca empresas que encajan ──► lee sus webs y busca el motivo de compra
        │
        ▼
encuentra a quien decide ──► verifica su correo
        │
        ▼
redacta un correo personal ──► TÚ APRUEBAS ──► envía y prepara respuestas
```

Por defecto nada sale sin tu aprobación: prepara borradores y respuestas y tú decides qué se envía.

## Lo que afirma el reel frente a lo verificado

El reel (Blackdarketing, 29/12/2026) dice que Harvey ahora se llama Sellbird, que busca negocios, lee sus webs, encuentra al dueño, le escribe y deja preparada la respuesta, que nada sale sin aprobación y que es de código abierto usando tu plan de Claude o ChatGPT.

Verificado el 01/01/2027 en el repositorio original:

- Original [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird), creado el 12/03/2026, Python, **13.378 estrellas y 2.668 forks**, último push el 27/12/2026.
- Harvey se renombró Sellbird en la versión 0.4.0 (noviembre de 2026); los enlaces antiguos redirigen y la configuración se migra sola. No tiene relación con Harvey AI, la empresa de IA jurídica.
- Licencia **AGPL-3.0** desde la 0.4.0; las versiones Harvey hasta la 0.3.x eran MIT y ese código conserva su aviso en `NOTICE`.
- En la 0.5 vive dentro de Claude Code, Claude de escritorio y Codex, con panel propio.
- Hay una versión alojada en preparación en sellbird.ai; el programa autoalojado es el de código abierto.

Matices que el reel no cuenta: «gratis» es el programa; pagas tu plan de Claude o ChatGPT, el buzón de envío (idealmente un dominio de envío separado con SPF, DKIM y DMARC), su calentamiento y el verificador de correos. Sin verificador no envía a direcciones adivinadas. El programa está en inglés: si vendes en español, hay que decírselo al configurarlo y revisar bien los primeros borradores. Y la lectura de webs puede fallar: un motivo de compra en una página interna puede pasar desapercibido.

## Requisitos e instalación

- Python 3.11 o superior.
- Claude Pro o Max con Claude Code y sesión iniciada (`claude login`), o plan de ChatGPT con Codex.
- Un buzón para enviar, mejor en dominio separado, y un verificador de direcciones.

```bash
git clone https://github.com/ethanplusai/sellbird.git
cd sellbird
# abrir Claude Code en la carpeta y pedirle que lo configure,
# o instalación manual con entorno virtual y pip install -e .
sellbird train https://tu-web.com   # aprende qué vendes y a quién
sellbird discover                   # busca empresas que encajan
sellbird dashboard                  # panel de revisión y aprobación
sellbird run                        # ciclo completo, con tu aprobación
```

## Riesgos y marco legal en España

- **El remitente eres tú.** En España la LSSI (art. 21) prohíbe en general enviar comunicaciones comerciales por correo sin consentimiento previo, y el RGPD exige base legal para tratar los datos de contacto. Que el correo sea «personalizado» no lo convierte en lícito: antes de enviar, comprueba consentimiento o la excepción que te aplique, identifica al remitente y ofrece baja real.
- **Reputación del dominio:** enviar en frío desde tu dominio principal puede quemarlo. Dominio de envío separado, SPF/DKIM/DMARC, calentamiento y volumen bajo.
- **Datos de terceros:** nombres y correos de decisores son datos personales; minimiza, documenta la base legal y atiende derechos de supresión y oposición.
- **Aprobación humana:** mantén el modo de aprobación previa. Un agente que envía solo puede prometer lo que no vendes, escribir a quien no debes o seguir escribiendo a quien pidió baja.
- **Licencia AGPL-3.0:** si modificas Sellbird y lo ofreces como servicio a terceros, debes publicar el código fuente modificado.
- **Dependencia del plan:** funciona con tu suscripción de Claude o ChatGPT a través de su CLI; si el proveedor cambia condiciones o límites, el flujo se resiente. No es IA local: las webs y datos que lee viajan a ese proveedor.

## Encaje

Encaja como ejemplo docente de agente comercial con aprobación humana para el comercio de proximidad y la pyme: prospección, lectura de webs, redacción y gestión de respuestas en una sola cadena auditable paso a paso. Para un stack soberano, la alternativa es la arquitectura propia con n8n determinista, SuiteCRM y modelo local, donde el LLM solo redacta y una persona aprueba; Sellbird aporta el diseño de la cadena y la disciplina de no enviar sin aprobación, pero su cerebro es una suscripción en la nube y su caso de uso, el correo en frío, exige en España una base legal que la herramienta no te da.
