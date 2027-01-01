# Dirt Town: el juego de maquinaria que pesa 500 MB y pide una RTX 4070 — manual completo

> Autoría: gitmaster. Manual original en castellano, escrito el 1 de enero de 2027 a partir de un reel de Modo Lore (31/12/2026) y verificado contra la ficha oficial de Steam y fuentes públicas citadas al final. Dirt Town es un juego comercial cerrado de Skyturns: no hay repositorio original en GitHub que bifurcar, así que este manual es la pieza que queda en GitHub. Los mods de la comunidad que sí viven en GitHub se citan aparte y no son el juego.

## 1. Qué es, en una frase

Dirt Town es un sandbox de maquinaria pesada donde el terreno no es un decorado: es una simulación viva de tierra, agua y máquinas, y todo lo que cavas, apilas o inundas queda guardado para siempre en tu partida.

## 2. Esquema mental

```text
   DEMO GRATIS (13/11/2026)          ACCESO ANTICIPADO (4/12/2026)
   mapa pequeño con misiones   →     mapa minero, economía, misiones
   1 jugador                          1 a 4 en cooperativo en línea
            │                                    │
            └──────────────┬─────────────────────┘
                           ▼
              LA SIMULACIÓN (el corazón)
   ┌────────────┬────────────┬────────────┬────────────┐
   │  SUELO     │  AGUA      │  MÁQUINAS  │  MEMORIA   │
   │  capas:    │  fluye,    │  peso y    │  nada se   │
   │  arena,    │  humedad,  │  tracción  │  borra: el │
   │  tierra,   │  drenaje,  │  reales    │  mapa      │
   │  grava     │  represas  │            │  recuerda  │
   └────────────┴────────────┴────────────┴────────────┘
                           │
                           ▼
        500 MB en disco · RTX 3060 mínimo · RTX 4070 recomendado
        (poco peso porque no hay texturas gigantes: hay cálculo)
```

La idea que hay que quedarse: **el tamaño en disco y la potencia que pide miden cosas distintas**. 500 MB es lo que ocupan el código y los modelos; la RTX es para calcular la simulación en cada fotograma. Un juego de decorados estáticos guarda el mundo en gigas de texturas; este lo guarda en fórmulas.

## 3. El reel frente a lo verificado

| Lo que dice el reel | Lo verificado el 1/1/2027 |
|---|---|
| «Solo 500 MB, pero pide gráfica de gama alta» | Cierto a medias: 500 MB de almacenamiento en todos los niveles. La RTX 4070 es el **recomendado**; el mínimo es una RTX 3060 o RX 6600 con DirectX 12 y Shader Model 6.2. |
| «Lo creó el diminuto estudio sueco en diciembre» | Desarrollado y publicado por Skyturns. La demo salió el 13/11/2026 y el acceso anticipado el 4/12/2026, para Windows y macOS (Apple Silicon). |
| «Superó 27.500 jugadores simultáneos y 7.000 reseñas, 95 % positivas» | El pico registrado que citan los registros de Steam es 27.545 (15/11/2026, en plena demo). Las reseñas rondan el 95-96 % positivas con varios miles; la cifra exacta se mueve cada día y depende de si se cuenta demo o juego completo. |
| «El mapa entero recuerda cada palada» | Confirmado por la ficha oficial: excavar, arar y apilar en cualquier punto, materiales en capas, humedad que afecta al agarre, agua que fluye, rocas y árboles que interactúan con tierra y vehículos, y todo permanece en la partida guardada. |
| «Cooperativo de hasta cuatro amigos» | Confirmado en el acceso anticipado: cooperativo en línea de hasta 4. La demo es de un jugador. Sin cooperativo local ni pantalla dividida en la ficha. |
| «Gente con casi 40 horas solo en la demo» | Afirmación del reel, plausible en un sandbox pero no verificable en la ficha. Tómalo como ambiente, no como dato. |
| No lo menciona | Precio: 24,49 € en la zona euro en acceso anticipado (comprobado en diciembre), con aviso de que subirá al madurar y sin coste extra para quien ya lo tenga. La demo es gratis. |
| No lo menciona | La ficha declara contenido generado con IA en algunos modelos 3D. Parte de las reseñas negativas van por ahí. |
| No lo menciona | Interfaz en español de España entre los 25 idiomas de la demo. Sin versión Linux, Android, iPhone ni consolas anunciada. |

## 4. Por qué medio giga exige tanta potencia

Cuatro físicas que se sabotean entre sí, y cada una cuesta cálculo continuo:

1. **El suelo tiene capas.** Arena, tierra y grava no se comportan igual. La tierra suelta sin compactar cede y hunde los camiones; pasar el rodillo compactador cambia el agarre del camino que acabas de construir. El terreno deformable se recalcula donde tocas, no es una malla pintada.
2. **El agua está viva.** La humedad cambia el agarre y el movimiento de la tierra. Cavar una zanja drena un pantano; tapar un arroyo levanta una represa que puede inundar tu propia obra. El flujo se simula, no se anima.
3. **Las máquinas pesan.** Peso y tracción reales: sobrecargas el bulldozer y las orugas patinan contra rocas y árboles. Cada vehículo empuja el suelo y el suelo le responde.
4. **Nada se borra.** Cada palada, pila y árbol caído persiste en la partida. Esa memoria es lo que convierte cinco minutos de mover arena en una carretera entera: el atasco pide el bulldozer, el agua inunda la zanja, cavas el drenaje y acabas levantando infraestructura.

La cuenta técnica: deformación de terreno en tiempo real, humedad y flujo de agua son carga constante de CPU vectorial (de ahí el AVX2 obligatorio) y de shaders de cálculo en GPU moderna. Por eso el disco es pequeño y el hardware no.

## 5. Requisitos, sin humo

| Nivel | Sistema | Procesador | Gráficos | Memoria y disco |
|---|---|---|---|---|
| Windows mínimo | Windows 10 64 bits 1809+ | 6 núcleos AVX2 a 3,5 GHz+ | RTX 3060 / RX 6600, DirectX 12, Shader Model 6.2 | 16 GB · 500 MB |
| Windows recomendado | Windows 10 64 bits 1809+ | 8 núcleos AVX2 a 4 GHz+ | RTX 4070 / RX 7800 XT o superior | 16 GB · 500 MB |
| macOS mínimo | macOS 14 Sonoma+ | Apple M2 Pro/Max/Ultra | GPU del M2 Pro o superior | 16 GB · 500 MB |
| macOS recomendado | macOS 14 Sonoma+ | Apple M4 Pro o posterior | GPU del M4 Pro o superior | 16 GB · 500 MB |

- Mac con Intel: no compatible. Linux: sin versión oficial.
- Mando opcional, con soporte amplio de gamepads, joysticks y volantes según la ficha.
- El propio estudio avisa de que hace falta un ordenador potente para mantener 60 fps o más siempre, y de que el rendimiento aún se está optimizando: es acceso anticipado.
- El juego en línea necesita conexión a internet.

## 6. Implantación paso a paso

```text
1. Comprueba tu equipo contra la tabla (AVX2 y Shader Model 6.2 son el corte real)
2. Instala la DEMO gratis en Steam y juega el mapa de misiones
3. Si rinde y engancha → acceso anticipado (24,49 € en diciembre; precio en subida)
4. Primera sesión en solitario: camino hasta la arena, compacta, transporta, prueba
5. Después, cooperativo en línea de hasta 4 con reparto de máquinas
```

1. **Antes de pagar, la demo.** Es gratuita, está en Steam desde el 13/11/2026 y trae mapa pequeño con misiones: construir un camino hasta la arena, transportar arena y comprobar si el camino aguanta, encontrar el vehículo oculto y saltar el río. Vehículos de la demo: bulldozer, pala cargadora, dúmper y uno secreto.
2. **Descarga solo de Steam.** Hay sitios y apps falsas que se hacen pasar por Dirt Town para móvil; la vía oficial es la ficha de Steam de Skyturns. Nada de APKs ni «versiones gratis» de terceros.
3. **Ajustes si vas justo de hardware.** Empieza en el nivel mínimo honesto: si tu GPU es una 3060, espera caídas en obras grandes con agua; el cooperativo y las cadenas de remolque son lo que más rendimiento se ha comido según las reseñas. Cierra lo demás: 16 GB de RAM son requisito, no adorno.
4. **Controles.** Teclado y ratón sirven; el mando es opcional y las reseñas piden ajustes al cambiar de vehículo con mando. Si tienes joystick o volante, pruébalo máquina a máquina antes de la sesión larga.

## 7. Método de trabajo en la obra

El bucle que el juego premia, y que el reel describe como trampa adictiva:

```text
OBSERVA el terreno → ABRE camino → COMPACTA → TRANSPORTA
      ↑                                            │
      └──── el agua y el barro te corrigen ←───────┘
```

- **Camino antes que carga.** Un camino sin compactar se hunde con el dúmper cargado. Rodillo primero, transporte después.
- **Drena antes de cavar hondo.** La zanja que drena el pantano hoy es la represa que inunda la mina mañana si tapas el arroyo sin pensar. El agua siempre cobra.
- **Reparto en cooperativo.** Uno abre con la motoniveladora, otro extrae con la excavadora, los demás cargan y transportan. El caos de rampas e inundaciones es la otra mitad del juego, pero la obra sale con roles.
- **Economía.** En el acceso anticipado ganas dinero con misiones y recursos, compras máquinas mejores y llegas más lejos en el mapa. La progresión es llegar más lejos, no desbloquear un final.

## 8. Lo que el reel no cuenta

- **Es acceso anticipado.** Contenido todavía corto según parte de las reseñas, riesgo de repetirse pronto, controles por pulir y caídas de rendimiento en cooperativo. El estudio no ha fijado cuánto durará esta fase: la ficha dice que no lo saben.
- **El precio subirá.** 24,49 € es precio de acceso anticipado; quien entra ahora conserva el juego sin coste adicional cuando suba. Comprar pronto es apostar por el estudio, no solo por el contenido de hoy.
- **IA en algunos modelos 3D**, declarado en la ficha. Si eso te importa, que sea con conocimiento.
- **Sin Linux ni consolas** anunciados. En Steam Deck o Linux sería vía compatibilidad no oficial, con el listón de hardware en contra.
- **Mods de la comunidad, con cabeza.** Existen cargadores de mods y hasta un mod de realidad virtual en GitHub hechos por terceros, no por Skyturns. Son código de terceros que se mete en la carpeta del juego (DLL junto al ejecutable): revisa el repo, haz copia de tu partida y no los mezcles con la sesión cooperativa de otros sin avisar. El juego también tiene mods propios y Workshop, que es la vía segura para empezar.
- **Datos abiertos en el mapa.** La ficha cita datos de swisstopo y OpenStreetMap (ODbL) en algunas obras: el terreno parte de geografía real, no de un decorado inventado.

## 9. Encaje con tu stack y tu aula

- **Como ejemplo docente es redondo**: «500 MB que piden una RTX 4070» enseña en un minuto la diferencia entre almacenar y calcular, entre decorado y simulación, y por qué AVX2 y los shaders de cálculo importan. Para el curso de IA y para ciberseguridad sirve igual como caso de requisitos honestos frente a marketing.
- **En tu laboratorio**: las estaciones Windows 11 con gráfica dedicada son candidatas si cumplen 3060+ y 16 GB; los portátiles sin GPU dedicada, no. La VM web de Sistemas127 no es sitio para esto: sin GPU y con la simulación en CPU compartida, sería sufrir.
- **Soberanía**: es un juego comercial cerrado en Steam, sin servidor propio oficial; el cooperativo depende de su infraestructura. Para jugar, perfecto; como pieza de tu stack, ninguna. Los mods comunitarios de GitHub sí son material de estudio de ingeniería inversa y cargadores, en laboratorio y con copia.

## 10. Prueba de 7 días con criterio de parada

```text
Día 1   Demo: camino hasta la arena. ¿Rinde a fps jugables en tu equipo?
Día 2   Demo: salta el río y encuentra el vehículo oculto.
Día 3   Si engancha, acceso anticipado: primera misión y primera máquina comprada.
Día 4   Obra con agua: drena una zona sin inundar tu propio camino.
Día 5   Cooperativo con alguien: reparto de máquinas durante una hora.
Día 6   Proyecto libre: carretera, rampa o mina a tu manera.
Día 7   Decide: ¿sigues entrando «cinco minutos»? Entonces el juego ya te ganó.
```

Criterio de parada: si la demo no rinde en tu equipo o el bucle de mover tierra no te dice nada en dos sesiones, no pagues el acceso anticipado esperando que el contenido futuro lo arregle. La demo es el examen, y es gratis.

## Fuentes

- Reel de Modo Lore en Facebook, 31/12/2026: https://www.facebook.com/reel/1720720682740086/
- Ficha oficial de la demo en Steam (requisitos, vehículos, objetivos, IA declarada): https://store.steampowered.com/app/5471710/Dirt_Town_Demo/?l=spanish
- Precio, fechas y cooperativo contrastados en prensa de diciembre de 2026 (Kuliz, Outsiders Gaming, Tecnología Geek) y registros de jugadores de Steam citados por OXOGames.
- Mods comunitarios citados solo como aviso: cargadores y mod VR de terceros en GitHub, no oficiales.

*Manual original de gitmaster. Dirt Town y Skyturns son marcas de sus propietarios; este texto no está afiliado al estudio.*
