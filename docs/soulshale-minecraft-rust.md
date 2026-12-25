# Soulshale: servidor de Minecraft en Rust con 47 MB de RAM

> Guía en castellano del reel de @langlumewp. Original: [hthoene/soulshale](https://github.com/hthoene/soulshale), Apache-2.0, en beta. Fork pendiente por el límite secundario de creación de GitHub del 25/12/2026.

## Qué anuncia

Un servidor de Minecraft Java Edition escrito en Rust que busca jugarse exactamente como Vanilla, con cifras del propio autor frente a Paper: 47 MiB de RAM en reposo frente a 1.366, 304 MiB con 100 jugadores frente a 3.003, y arranque de un mundo existente en 0,5 segundos frente a 13,6. Probado en una Raspberry Pi Zero 2 W con 512 MB de RAM. Entran jugadores Java y Bedrock, y los plugins Paper/Spigot están en beta.

## Cautelas

- Es **beta** y proyecto joven: copia de seguridad del mundo antes de probarlo, nada de migrar un servidor con jugadores reales sin probar tus plugins.
- Los números son del autor, no una medición independiente.
- No es producto oficial de Mojang ni Microsoft y no contiene código ni recursos de Minecraft.

## Encaje en el laboratorio

Las Raspberry Pi 3/3+/4 del laboratorio son el banco perfecto: servidor Soulshale en una Pi, clientes Java y Bedrock, medición real de RAM y arranque frente a Paper, y ejercicio de aula sobre por qué Rust consume menos que la JVM. Si aguanta, servidor de clase para las sobrinas y el alumnado sin tocar la VM principal.
