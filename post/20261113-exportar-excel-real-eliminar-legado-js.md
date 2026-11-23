---
title: "Eliminar exportTableToExcel"
tags:
  - frontend
  - excel
---

# Eliminar exportTableToExcel

## Resumen
Se elimina la función obsoleta `exportTableToExcel` de `functions_v2.js`.

## Descripción

### Contexto
Ya no queda ninguna vista que la use; todas exportan con `exportExcelServer`.

### Porqué
Evitar el `.xls` falso y código muerto.

### Descripción
Borrados la función, `window.exportTableToExcel` y su mención en la cabecera.

## Contenido del cambio
Breaking change solo para código externo que la llamara (no hay).

## Notas
Ver `docs/history/2026-11-13_exportar-excel-real-eliminar-legado-js--frontend.md`.
