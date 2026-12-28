---
title: "Edición de traspasos entre bodegas"
tags:
  - bodegas
---

# Edición de traspasos entre bodegas

## Resumen

Un traspaso ya no puede quedar descuadrado al editar solo uno de sus lados.

## Descripción

### Contexto

El sistema aceptaba cambiar la cantidad de un lado sin cambiar el otro.

### Porqué

Para que el stock de origen y destino sea siempre coherente.

### Descripción

- La edición parcial de un traspaso se rechaza con un aviso.

## Contenido del cambio

Una validación adicional en bodegas.

## Notas

No afecta a movimientos de ingreso o egreso.
