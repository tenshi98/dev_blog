---
title: "Los archivos ya no se pierden si un borrado se revierte"
tags:
  - plataforma
  - archivos
---

# Los archivos ya no se pierden si un borrado se revierte

## Resumen

Al borrar un registro, sus archivos se eliminan del disco solo cuando la base de datos ha confirmado el borrado.

## Descripción

### Contexto

Los borrados eliminaban los archivos antes de confirmar los cambios en la base de datos.

### Porqué

Si el borrado fallaba a mitad, los registros se recuperaban pero sus imágenes y documentos ya no existían.

### Descripción

Cada borrado reúne la lista de archivos y los elimina una sola vez, al final. También se corrige que solo se borrara el primer documento de un registro con varios, y que el borrado de usuarios terminara siempre en error.

## Contenido del cambio

Afecta a vehículos, máquinas, servicios, productos, entidades, reservas, solicitantes, bodegas, usuarios, configuración y modelos de IA. No requiere actualizar la base de datos.
