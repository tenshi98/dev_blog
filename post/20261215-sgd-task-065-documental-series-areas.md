---
title: "Áreas de las series documentales"
tags:
  - sistema-gestion-documental
  - documental
  - series
---

# Áreas de las series documentales

## Resumen
En la ficha de cada serie documental, la pestaña Áreas ya permite ver, agregar y quitar las áreas de la organización que usan esa serie.

## Descripción

### Contexto
La ficha de la serie tenía la pestaña Áreas, pero no mostraba nada porque faltaba la lógica que la alimenta.

### Porqué
Cada serie del cuadro de clasificación se aplica en ciertas áreas de la institución, y hay que poder indicarlo.

### Descripción
La pestaña lista las áreas asociadas con su nombre y siglas. Con permiso de edición se puede agregar un área (solo aparecen áreas activas que la serie aún no tiene) o quitarla con confirmación. No se puede asociar dos veces la misma área a una serie.

## Contenido del cambio
Controlador `documentalSeriesAreas`, 2 vistas y la suite `documentalSeriesAreasTesting` (112 casos, 0 fallos, ejecutada por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-065-documental-series-areas--developer.md`. No verificado en navegador.
