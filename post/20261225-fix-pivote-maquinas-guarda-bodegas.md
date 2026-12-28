---
title: "Borrado correcto de máquinas y bodegas"
tags:
  - maquinas
  - bodegas
---

# Borrado correcto de máquinas y bodegas

## Resumen

Una bodega solo se bloquea por su propio stock, y al borrar una máquina se eliminan también las tareas de sus componentes.

## Descripción

### Contexto

Dos defectos detectados al revisar los borrados con archivos.

### Porqué

El stock de una bodega impedía borrar otra, y algunas bodegas con stock propio podían borrarse sin aviso.

### Descripción

La comprobación de stock mira solo la bodega que se borra. El borrado de una máquina limpia las tareas asignadas a sus componentes.

## Contenido del cambio

No requiere actualizar la base de datos.
