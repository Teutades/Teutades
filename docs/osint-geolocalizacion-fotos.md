# Tres herramientas OSINT para geolocalizar fotos

Guía en castellano del reel de @ohmyh4ck: tres herramientas públicas y
gratuitas que muestran cuánta información revela una foto sin metadatos.
Contenido educativo: aprende con ellas, no rastrees a nadie.

## 1. Revern — dónde se hizo la foto, por IA

Servicio web comercial (freemium, revern.io, sin repositorio público): subes
una foto y estima dónde fue tomada analizando solo los píxeles —arquitectura,
vegetación, señalización, marcas viales, ángulo del sol— sin GPS ni EXIF.
Devuelve coordenadas, radio de confianza y la evidencia visual. Plan gratuito
limitado a nivel ciudad; las búsquedas exactas y la API son de pago.

Sin fork posible: es código cerrado. Úsalo como primera pista, nunca como
prueba: el resultado es una estimación con margen de error.

## 2. Bellingcat OSM Search — pistas del entorno en el mapa

- Web: https://osm-search.bellingcat.com
- Original: https://github.com/bellingcat/osm-search (MIT)
- Fork: https://github.com/Teutades/osm-search

Busca en OpenStreetMap lugares donde dos elementos están cerca el uno del
otro: «una iglesia a menos de 100 m de una playa» y marca los sitios que
encajan. Es la herramienta clásica de geolocalización por proximidad:
identificas dos o tres elementos en la foto (iglesia, playa, vía de tren,
gasolinera) y reduces el mapa a unos pocos candidatos.

## 3. SunCalc — a qué hora se hizo, por las sombras

- Web: https://www.suncalc.org
- Biblioteca original: https://github.com/mourner/suncalc (BSD-2-Clause)
- Fork: https://github.com/Teutades/suncalc

Calcula posición y trayectoria del sol y la luna para un lugar, día y hora.
Cuadrando la dirección y longitud de las sombras de la foto con el cálculo,
se deduce la hora aproximada de la captura si se conoce el sitio y el día.
La biblioteca JavaScript permite integrarlo en herramientas propias.

## Flujo de trabajo combinado

1. **Pista inicial:** Revern o búsqueda inversa de imagen para acotar ciudad.
2. **Confirmación en mapa:** Bellingcat OSM Search con los elementos visibles
   y Street View/satélite para el encaje exacto.
3. **Datación:** SunCalc con las sombras para la hora; cruza con clima
   histórico y sombras de edificios.
4. **Registro:** anota consulta, fecha y evidencia; los resultados cambian.

## Defensa: qué revela tu foto

- Edificios, calles, monumentos, vegetación, matrículas, carteles y sombras
  bastan para ubicar y datar una imagen aunque borres el EXIF.
- Antes de publicar: revisa el fondo, recorta lo identificable, retrasa la
  publicación si estás en el sitio y separa cuentas personales y públicas.
- En el aula y el SOC sirve para concienciación y verificación de imágenes
  de incidentes, siempre con finalidad legítima y respeto a la privacidad.
