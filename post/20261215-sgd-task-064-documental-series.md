---
title: "Cuadro de clasificación de series documentales"
tags:
  - sistema-gestion-documental
  - documental
  - series
---

# Cuadro de clasificación de series documentales

## Resumen
El módulo documental ya tiene la pantalla del cuadro de clasificación: series jerárquicas con sus tiempos de retención y su disposición final.

## Descripción

### Contexto
Las tablas y los permisos del cuadro de clasificación existían desde el instalador, pero no había pantalla ni lógica para usarlos.

### Porqué
La institución necesita definir su cuadro de clasificación (series y subseries) con cuántos años se guarda cada serie en el archivo de gestión y en el central, y qué se hace al final: conservar, eliminar o seleccionar.

### Descripción
Se puede listar y filtrar las series, ver su detalle, crear una (queda abierta su ficha), editarla y borrarla. Cada serie tiene un código único, una serie padre opcional, retenciones de 0 a 100 años, disposición final y estado. No se permite que una serie quede bajo sí misma ni bajo una de sus subseries, y no se puede borrar una serie con subseries, expedientes o plantillas de expediente: hay que inactivarla. La asignación de áreas a cada serie (pestaña Áreas de la ficha) llegará con el siguiente cambio.

## Contenido del cambio
Controlador `documentalSeries`, 8 vistas y la suite `documentalSeriesTesting` (402 casos, 0 fallos, ejecutada por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-064-documental-series--developer.md`. No verificado en navegador.
