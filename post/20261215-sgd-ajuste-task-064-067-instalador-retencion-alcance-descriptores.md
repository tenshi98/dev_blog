---
title: "Ajustes del cuadro de clasificación y los expedientes"
tags:
  - sistema-gestion-documental
  - documental
  - expedientes
---

# Ajustes del cuadro de clasificación y los expedientes

## Resumen
Los expedientes guardan cuándo vence su retención, cada usuario solo ve los expedientes de sus áreas y un descriptor con valores ya no puede cambiar de tipo.

## Descripción

### Contexto
Al cerrar un expediente el sistema calculaba los vencimientos pero no los guardaba, el listado mostraba expedientes de cualquier área y el instalador tenía rutas sin función.

### Porqué
Decisiones aprobadas por el usuario tras el informe de las tareas 064 a 067.

### Descripción
Al cerrar un expediente quedan guardadas las fechas de vencimiento del archivo de gestión y del archivo central. Un usuario ve y opera solo los expedientes de sus áreas (el administrador del módulo los ve todos). Un descriptor que ya tiene valores en documentos no permite cambiar su tipo documental ni su tipo de dato. Se quitaron del instalador cinco rutas sin función. Detalle técnico en `docs/history/2026-12-15_sgd-ajuste-task-064-067-instalador-retencion-alcance-descriptores--developer.md`.

## Contenido del cambio
Las cuatro suites afectadas pasan sin fallos (401, 112, 498 y 447 casos). Hay que ejecutar «Actualizar Módulo» de documental en las instalaciones existentes. No se probó en navegador.
