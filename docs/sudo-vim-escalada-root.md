# Sudo + Vim: le diste un editor y le regalaste root

Guía en castellano de gitmaster. Vulnerabilidad de configuración en Linux: conceder `sudo` sobre un editor como Vim equivale a conceder una shell de root. Corrección con `sudoedit` sobre el archivo exacto.

> Alcance: guía defensiva y de laboratorio autorizado. La demostración solo debe hacerse en sistemas propios o con autorización expresa por escrito.

## Resumen en una frase

`sudo` no concede «la intención» de la regla, concede **todas las capacidades del programa** que ejecuta como root. Vim puede ejecutar comandos de shell desde dentro (`:!comando`, `:shell`), así que quien puede abrir Vim como root puede abrir una shell como root.

## Esquema mental

```text
Regla sudoers pensada:   "que edite este archivo"
                │
                ▼
sudo ejecuta Vim como root (uid 0)
                │
                ▼
Vim hereda root ──► :!bash ──► bash hereda root ──► control total
                │
                └──► :e /etc/shadow, :w /etc/sudoers.d/... (leer/escribir cualquier archivo)

Corrección:
sudoedit archivo-exacto
   copia temporal del usuario ──► editor como usuario ──► sudo copia de vuelta
   si abre una shell, es la del usuario, no la de root
```

## La configuración vulnerable

```sudoers
# /etc/sudoers.d/juan   ← MAL
juan ALL=(root) NOPASSWD: /usr/bin/vim
```

También es vulnerable aunque pida contraseña, y aunque se limite el archivo con comodín:

```sudoers
juan ALL=(root) /usr/bin/vim /etc/miapp/*
```

El comodín en argumentos de sudoers puede coincidir cruzando palabras y permitir archivos extra u opciones del editor. Y aunque el archivo fuera exacto, el editor seguiría corriendo como root con su escape a shell.

## Por qué funciona (demostración en laboratorio)

En una máquina de laboratorio propia, con la regla anterior:

```bash
sudo -l -U juan
# (root) NOPASSWD: /usr/bin/vim

sudo vim
# dentro de Vim:
:!bash
id
# uid=0(root) gid=0(root) grupos=0(root)
```

Equivalente en una línea, útil para verificar en una auditoría autorizada sin sesión interactiva:

```bash
sudo vim -c ':!id' -c ':q!'
```

No es un fallo de Vim ni de sudo: es una función legítima y documentada del editor (`:!`) combinada con una regla sudoers que eleva el proceso entero. El manual de sudo advierte expresamente de que los comandos con escapes a shell —«incluidos la mayoría de los editores»— dejan los comandos posteriores fuera de la política de sudo, y de que hay que verificar que un comando concedido no entregue de hecho una shell de root.

## Cómo detectarlo en tus sistemas

```bash
# Qué puede ejecutar cada usuario
sudo -l -U juan

# Buscar reglas sin contraseña y editores/paginadores/intérpretes en sudoers
sudo grep -RnE 'NOPASSWD|vim|vi|nano|less|more|man|awk|perl|python|find|tar|env' \
  /etc/sudoers /etc/sudoers.d/
```

Regla práctica: antes de conceder `sudo` sobre cualquier binario, búscalo en **GTFOBins**, el catálogo comunitario de binarios Unix legítimos que pueden romper restricciones locales. Si tiene sección «Sudo», esa regla probablemente entrega root, lectura/escritura de archivos arbitrarios o ambas cosas.

Familias típicas de riesgo, no solo Vim:

| Familia | Ejemplos | Por qué |
|---|---|---|
| Editores | `vim`, `vi`, `nano`, `emacs`, `ed` | Escape a shell y abrir/guardar cualquier archivo |
| Paginadores | `less`, `more`, `man`, `systemctl` con pager | `!comando` dentro del pager |
| Intérpretes | `python`, `perl`, `awk`, `ruby`, `php` | Ejecutan código arbitrario |
| Utilidades con hooks | `find -exec`, `tar --checkpoint-action`, `zip -TT`, `rsync -e`, `env` | Lanzan otro programa |
| Gestores y clientes | `apt`, `dpkg`, `git`, `mysql`, `ftp` | Pager, hooks o escape a shell |

## La corrección: `sudoedit` con el archivo exacto

Si la necesidad real es «que Juan edite este archivo de configuración», la herramienta diseñada para eso es `sudoedit` (equivalente a `sudo -e`):

```sudoers
# /etc/sudoers.d/juan   ← BIEN
juan ALL=(root) sudoedit /etc/miapp/config.conf
```

Juan lo usa así:

```bash
sudoedit /etc/miapp/config.conf
# o bien:
sudo -e /etc/miapp/config.conf
```

Qué hace sudo por dentro:

1. Hace una copia temporal del archivo, propiedad del usuario que invoca.
2. Ejecuta el editor **como ese usuario**, no como root, sobre la copia.
3. Si la copia cambió, la copia de vuelta a su sitio con privilegios.

Resultado: si dentro del editor abre una shell con `:!bash`, es la shell de Juan, con sus permisos. No puede leer `/etc/shadow` ni escribir en `/etc/sudoers.d/` desde ahí.

Editar siempre las reglas con `visudo`, que valida la sintaxis antes de guardar y evita dejar el sistema sin sudo por un error tipográfico:

```bash
sudo visudo -f /etc/sudoers.d/juan
sudo visudo -c        # comprobar sintaxis de todo sudoers
```

Los archivos de `/etc/sudoers.d/` deben ser propiedad de root y modo `0440`.

## Matices que el reel no cuenta

- **`NOEXEC` no basta para un editor.** La etiqueta `NOEXEC:` impide que el programa lance otros procesos, así que corta el `:!bash`. Pero Vim seguiría corriendo como root y podría abrir y sobrescribir cualquier archivo, por ejemplo crear una regla nueva en `/etc/sudoers.d/`. El manual de sudoers lo dice claro: restringir escapes no es una panacea y, para un editor, lo seguro es `sudoedit`.
- **Limitar el argumento no basta.** `sudo vim /etc/miapp/config.conf` sigue siendo Vim como root: escape a shell y `:e` a cualquier otro archivo.
- **`NOPASSWD` agrava, no crea, el problema.** Sin contraseña, una sesión robada o un proceso comprometido de ese usuario pasa a root sin fricción. Con contraseña, la escalada sigue existiendo para quien conoce la suya.
- **`sudoedit` sobre un archivo en un directorio escribible por el usuario es peligroso:** podría sustituir el archivo por un enlace simbólico a otro destino. Concede `sudoedit` solo sobre rutas en directorios controlados por root.
- **El editor se elige por entorno** (`SUDO_EDITOR`, `VISUAL`, `EDITOR`, en ese orden, o la opción `editor` de sudoers). Como corre como el usuario, eso no eleva privilegios, pero conviene fijar `Defaults editor=/usr/bin/vim` y `Defaults !env_editor` si se quiere un editor concreto y predecible.
- **Registro:** sudo registra el comando que lanza; los comandos dentro de una shell escapada no quedan en el registro tradicional de sudo. Con `sudoedit` el registro refleja la edición autorizada. Para sesiones privilegiadas sensibles, valorar registro de E/S (`log_input`/`log_output`) sabiendo que puede capturar secretos tecleados.

## Verificación tras corregir

```bash
sudo -l -U juan
# Debe salir solo: (root) sudoedit /etc/miapp/config.conf

# Como Juan, esto ya no debe funcionar:
sudo vim /etc/miapp/config.conf
# sudo: user juan is not allowed to execute '/usr/bin/vim ...' as root

# Y esto sí, editando solo ese archivo:
sudoedit /etc/miapp/config.conf
```

Prueba de laboratorio recomendada: dentro de `sudoedit`, ejecutar `:!id` y comprobar que el uid es el del usuario, no 0. Esa es la diferencia entre la regla vulnerable y la corregida, vista en un solo comando.

## Lista de comprobación de auditoría sudo

1. Inventariar reglas: `sudo -l -U <usuario>` por cuenta y revisión de `/etc/sudoers` y `/etc/sudoers.d/`.
2. Marcar toda regla con `NOPASSWD`, comodines en argumentos o binarios de las familias de riesgo.
3. Cruzar cada binario concedido con GTFOBins antes de aprobarlo.
4. Sustituir editores por `sudoedit` con archivo exacto, sin comodines.
5. Para automatización, cuenta dedicada y un único comando acotado, mejor un script propiedad de root, no escribible por el usuario, que valide sus argumentos.
6. Nunca conceder sudo sobre archivos escribibles por el usuario o en directorios escribibles por él: podría reemplazar el comando.
7. Editar con `visudo`, archivos `root:root 0440`, y revisar periódicamente quién conserva sudo y por qué.
8. Clasificación de referencia: MITRE ATT&CK T1548.003, «Sudo and Sudo Caching», escalada de privilegios en Linux y macOS.

## Lo verificado frente a lo afirmado

- El reel de El Técnico LITE (26/12/2026) afirma: diste sudo solo para Vim y regalaste root; dentro de Vim, `:!bash` y listo; revisar con `sudo -l -U juan`; cambiarlo por `sudoedit` con el archivo exacto. **Todo correcto** y verificado contra el manual de sudo y GTFOBins.
- Matiz de transcripción: donde el audio dice «BIM/RUT/Ruth» es Vim/root.
- Lo que el reel no desarrolla y esta guía añade: `NOEXEC` insuficiente, comodines en argumentos, riesgo de `sudoedit` en directorios escribibles, elección de editor por entorno, registro y la familia completa de binarios con escape, no solo Vim.
- No hay proyecto de GitHub que bifurcar en este reel: es una técnica de configuración, no un programa. Por eso la guía vive en el perfil, sin fork inventado.

## Referencias

- Manual de sudo y sudoedit: https://www.sudo.ws/docs/man/1.8.9/sudo.man/
- GTFOBins, entrada de Vim: http://gtfobins.github.io/gtfobins/vim/?ref=apjone.uk
- Reel original: https://facebook.com/reel/2441555456250272/

## Encaje docente

Ejemplo de laboratorio de primera para administración Linux y ciberseguridad: una sola línea de sudoers, causa raíz visible —el proceso hereda root y todo lo que lanza también—, demostración en un minuto y corrección con la herramienta que sudo ya trae para eso. La lección generalizable: **una regla sudo concede las capacidades completas del binario, no el uso que tenías en mente.**
