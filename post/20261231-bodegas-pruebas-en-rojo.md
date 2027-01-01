---
title: "Bodegas: borrado de imágenes seguro y errores corregidos"
tags:
  - bodegas
  - seguridad
---

# Bodegas: borrado de imágenes seguro y errores corregidos

## Resumen

Al borrar la imagen de una bodega solo se elimina la suya. Además se corrigen rechazos, cantidades mal interpretadas e informes con más de 25 bodegas.

## Descripción

### Contexto

El módulo de bodegas tenía siete pruebas en rojo.

### Porqué

Una petición manipulada podía borrar del servidor una imagen ajena, y otras provocaban errores o movían stock que no correspondía.

### Descripción

- El borrado de imagen comprueba el nombre contra la base de datos.
- Los datos enviados como lista se rechazan en lugar de fallar o contar como 1.
- Las operaciones rechazadas cierran su transacción.
- Los informes de stock ignoran las bodegas sin columna de stock.

## Contenido del cambio

El módulo responde con un rechazo claro ante datos inválidos y los informes siguen funcionando aunque existan más de 25 bodegas.

## Notas

Sin cambios de base de datos. Las bodegas sin columna de stock no aparecen en la tabla del informe de productos.
