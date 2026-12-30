# Cinco complementos de Godot 4 para un mundo abierto

Guía de gitmaster a partir de un reel de Instagram de iavai.cinematica
(18/12/2026) que citaba cinco repositorios gratuitos para que un juego en
Godot parezca AAA. Verificado el 30/12/2026 en los repositorios originales.

## Los cinco forks

| Complemento | Original | Fork | Para qué sirve |
|---|---|---|---|
| Terrain3D | TokisanGames/Terrain3D | Teutades/Terrain3D | Terreno 3D editable de alto rendimiento |
| Sky3D | TokisanGames/Sky3D | Teutades/Sky3D | Ciclo día/noche atmosférico |
| Road Generator | TheDuckCow/godot-road-generator | Teutades/godot-road-generator | Carreteras 3D y tráfico por carriles |
| LimboAI | limbonaut/limboai | Teutades/limboai | Árboles de comportamiento y máquinas de estados |
| Cyclops Level Builder | blackears/cyclopsLevelBuilder | Teutades/cyclopsLevelBuilder | Niveles por bloques dentro del editor |

## Lo verificado

- **Terrain3D**: MIT, 5.773 estrellas, C++ como GDExtension, activo
  (push 28/12/2026), v1.1.0-stable. Su README confirma terrenos de
  64×64 m hasta 65,5×65,5 km en regiones no contiguas de tamaño variable,
  hasta 32 texturas y 10 niveles de detalle. El «mundo de 65 km» del reel
  es el máximo teórico del sistema, no un mundo ya hecho ni gratis en
  rendimiento: esculpir, texturizar y poblar esa superficie es trabajo y
  coste de GPU/CPU.
- **Sky3D**: MIT según su LICENSE.txt (GitHub lo marca NOASSERTION),
  1.021 estrellas, GDScript, Godot 4.3+, v2.1.0. Sol, luna con fases,
  estrellas, atmósfera, niebla y nubes dinámicas. Su propio README avisa:
  nubes y reflejos son lo que más cuesta en rendimiento.
- **Road Generator**: MIT, 1.322 estrellas, GDScript, v0.9.5, activo
  (push 25/12/2026). Carreteras 3D con carriles y agentes de tráfico que
  los siguen. Dibujar la curva es el principio: intersecciones, colisiones
  y tráfico creíble exigen ajuste.
- **LimboAI**: MIT, 3.255 estrellas, C++, v1.9.0 del 12/12/2026.
  Árboles de comportamiento y máquinas de estados jerárquicas para Godot 4.
  No hace enemigos que «te buscan» solo: da las piezas, la lógica de
  patrulla y persecución la programas tú.
- **Cyclops Level Builder**: MIT, 1.683 estrellas, GDScript, v1.5.4 del
  22/12/2026. Bloquear niveles dentro del editor, estilo editor de mapas
  clásico. Es para prototipar y bloquear, no sustituye modelado final.

Todos gratis y de código abierto para Godot 4: cierto, los cinco son MIT
y están activos en diciembre de 2026. «Parecer AAA» es titular del reel:
son piezas profesionales, el resultado depende del arte, la optimización
y el diseño.

## Riesgos y límites

- Complementos con código nativo (Terrain3D y LimboAI, C++/GDExtension):
  descargar releases solo del repositorio original y verificar versión
  compatible con tu Godot 4.x antes de meterlos en un proyecto.
- Rendimiento: terreno grande + Sky3D con nubes HQ + tráfico es la
  combinación que más exige; probar en el hardware destino, no solo en el
  editor.
- Licencias de terceros: Sky3D avisa de activos de terceros con licencias
  propias en `assets/thirdparty`; revisar antes de publicar un juego.
- Compatibilidad entre complementos no garantizada por nadie: probar la
  combinación en un proyecto desechable y fijar versiones.

## Encaje

Laboratorio y docencia: ejemplo redondo de software libre componible para
enseñar mundo abierto, IA de juego y diseño de niveles sin motor
propietario. Para Sistemas127 no es pieza de producción web; sí material
de curso y de laboratorio, en máquina de pruebas con GPU si se quiere
ver el terreno grande con soltura.

Autoría de esta guía: gitmaster.
