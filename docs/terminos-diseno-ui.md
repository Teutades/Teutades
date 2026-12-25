# Cinco términos de diseño UI para pedirle webs a una IA

Guía en castellano a partir de un reel de ArteMarketing: pedir «que se vea
moderno» no dice nada; nombrar la técnica sí. Estos cinco términos cambian el
resultado de un prompt de diseño web.

## Los cinco términos

### 1. Bento Grid

Rejilla de tarjetas de tamaños distintos, como una caja bento japonesa: cada
celda es un bloque de contenido con su propio peso visual. Ideal para portadas
con servicios, cifras y destacados sin que todo parezca una lista.

Prompt: «Portada en bento grid: tarjeta grande de servicios, dos medianas de
cifras y una ancha de contacto, huecos uniformes de 16 px».

### 2. Glassmorphism

Tarjetas translúcidas con desenfoque del fondo, borde fino claro y sombra
suave: efecto cristal esmerilado sobre un fondo con color o imagen.

CSS esencial: `background: rgba(255,255,255,.08); backdrop-filter: blur(14px);
border: 1px solid rgba(255,255,255,.18)`.

Cuidado: el texto sobre cristal puede perder contraste. Comprobar siempre la
legibilidad sobre el fondo real, no sobre el de la maqueta.

### 3. Neumorphism

Elementos que parecen extruidos de la propia superficie: mismo color de fondo
y doble sombra, clara arriba a la izquierda y oscura abajo a la derecha.

CSS esencial: `background:#e0e5ec; box-shadow: 8px 8px 16px #b8bec7,
-8px -8px 16px #ffffff; border-radius: 16px`.

Cuidado: funciona en claro y con poco contraste; en oscuro o con texto
pequeño se vuelve ilegible. Útil en controles puntuales, no en toda la web.

### 4. Gradient Mesh

Fondo de degradados suaves multicolor que se mezclan como una malla de luz,
sin bordes duros. Da profundidad sin imagen.

CSS esencial: varios `radial-gradient` superpuestos con colores de marca a
baja opacidad sobre un fondo oscuro.

Cuidado: que el degradado no compita con el texto; oscurecer la zona de
lectura o bajar la saturación.

### 5. Parallax

Capas que se mueven a distinta velocidad al desplazar o al mover el ratón,
creando sensación de profundidad.

Cuidado: respetar `prefers-reduced-motion` para apagarlo a quien le maree,
y no usarlo en contenido que haya que leer o pulsar con precisión.

## Cómo combinarlos en un prompt

```text
Diseña la portada en bento grid sobre fondo gradient mesh azul oscuro,
tarjetas glassmorphism con borde cian fino, parallax suave solo en el
fondo y desactivado con prefers-reduced-motion. Contraste AA en todo
el texto, sin solapes en móvil de 360 px.
```

## Encaje en Sistemas127

- **Bento grid:** servicios y destacados de la portada corporativa.
- **Glassmorphism:** tarjetas sobre el fondo azul noche, vigilando contraste.
- **Gradient mesh:** fondos de cabecera con los azules de marca.
- **Parallax:** solo decorativo y apagable; la placa anterior lo usaba y se
  retiró por sobrar en una web profesional.
- **Neumorphism:** descartado en oscuro; como mucho, controles claros
  puntuales.
