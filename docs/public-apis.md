# Public APIs: casi 3.000 APIs gratuitas en una lista

> Guía en castellano de gitmaster. Fork clasificado: [Teutades/public-apis](https://github.com/Teutades/public-apis) · Original: [public-apis/public-apis](https://github.com/public-apis/public-apis)

## Qué es

No es un programa ni un servicio: es una **lista colectiva y curada de APIs públicas gratuitas**, mantenida por la comunidad en un README enorme. Cada fila dice el nombre, una descripción breve, si pide autenticación (`apiKey`, OAuth o ninguna), si soporta CORS y si usa HTTPS.

## Lo verificado frente a lo afirmado en el reel

El reel afirmaba: más de 500.000 estrellas, casi 3.000 APIs, 52 categorías y más de 1.400 sin clave. Comprobado el 31/12/2026 en el repositorio original:

- **507.552 estrellas** y 58.125 forks: cierto, es de los repos más estrellados de GitHub.
- **2.996 APIs** listadas: «casi 3.000», cierto.
- **52 categorías**: cierto (clima, cripto, cine, deporte, comida, anime, finanzas, geolocalización, seguridad…).
- **1.789 sin autenticación**: el reel se quedaba corto con «más de 1.400».
- Licencia **MIT**, actividad reciente (último push el 27/12/2026) y 4.222 issues abiertos: mucha vida, pero también mucho ruido por revisar.

Matiz importante que el reel no cuenta: el README lleva **patrocinio de APILayer** en cabecera, y «gratis» significa que la API tiene nivel gratuito o es pública, no que sea ilimitada ni eterna. Cada API tiene sus límites, su registro y su política; algunas mueren o cambian sin avisar.

## Cómo usarla

1. Busca la categoría en el README y filtra por `Auth = No` si quieres empezar sin registro.
2. Comprueba HTTPS y CORS según la vayas a llamar desde servidor o desde navegador.
3. Prueba el endpoint con `curl` antes de integrarlo y lee los límites de la API concreta.
4. Con un agente de código, dale solo la fila elegida, no la lista entera: menos contexto, menos errores.

## Riesgos y límites

- **No es una API única**: no hay clave maestra ni garantía de disponibilidad; dependes de cada proveedor.
- Las claves nunca van en el código ni en GitHub: variables de entorno o gestor de secretos.
- Revisa la licencia y términos de cada API antes de usarla en producción o con datos de clientes.
- Para datos sensibles o de alumnos, mejor no enviar nada a APIs de terceros sin necesidad.

## Encaje con mi stack

- **n8n / automatizaciones**: fuente rápida de datos para flujos sin montar scraper.
- **IA local y agentes**: catálogo para elegir herramientas de datos; el agente propone, tú verificas la fila.
- **Formación**: material perfecto para prácticas de consumo de APIs sin registro y para enseñar a leer documentación y límites.
- **Sistemas127**: ideas de datos públicos para la web, siempre con caché y sin claves en el cliente.

## Veredicto

De los reels que sí cumplen lo que prometen, e incluso se queda corto en las cifras. Vale como mapa, no como contrato: la lista te ahorra buscar, pero la fiabilidad la pone cada API.
