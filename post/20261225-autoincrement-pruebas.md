---
title: "Las pruebas ya no dejan inflados los autoincrementables"
tags:
  - pruebas
  - base-de-datos
---

# Las pruebas ya no dejan inflados los autoincrementables

## Resumen

Al terminar las pruebas, el sistema devuelve los contadores autoincrementables a su valor correcto.

## Descripción

### Contexto

Las pruebas insertan y borran filas en la base de datos. El motor no recupera los números consumidos, así que había tablas vacías con el contador por encima de 1000.

### Porqué

Los registros reales empezaban con identificadores muy altos y sin relación con los datos existentes.

### Descripción

El Sistema de Testeos revisa los contadores antes de las pruebas y los restablece al terminar, aunque el proceso se interrumpa por un error. Detalle en `docs/history/2026-12-25_autoincrement-pruebas--developer.md`.

## Contenido del cambio

- Una tabla vacía vuelve a 1.
- Una tabla con datos vuelve a su identificador máximo más uno.
- El resultado de las pruebas muestra cuántos contadores se restablecieron.
- La misma corrección se aplica a las pruebas ejecutadas por consola.

## Notas

- Sin breaking changes.
- Se revisan todas las tablas, no solo las del módulo probado.
- Los identificadores de registros ya borrados se pueden volver a usar.
