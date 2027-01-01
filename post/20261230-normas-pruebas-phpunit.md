---
title: "Nueva forma de probar la plataforma"
tags:
  - pruebas
  - documentacion
---

# Nueva forma de probar la plataforma

## Resumen

Las guías del proyecto adoptan el nuevo sistema de pruebas. A partir de ahora toda prueba nueva ejecuta la aplicación sobre una copia temporal de la base de datos.

## Descripción

### Contexto

El piloto con Bodegas demostró que las pruebas nuevas ocupan mucho menos y encuentran más errores.

### Porqué

Las guías seguían pidiendo el formato anterior, que obligaba a copiar código en cada archivo.

### Descripción

- Un solo documento explica cómo escribir y ejecutar una prueba.
- Las pruebas antiguas de Bodegas se retiraron, con copia de seguridad.
- El plan anterior de ampliar pruebas queda en pausa: lo que faltaba se hará directamente en el formato nuevo.

## Contenido del cambio

Para el uso diario de la plataforma no cambia nada. La pantalla interna de pruebas ya no muestra las de Bodegas, que se ejecutan con el comando nuevo.
