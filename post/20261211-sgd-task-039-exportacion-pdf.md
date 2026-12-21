---
title: "La exportación de datos ya genera PDF"
tags:
  - sistema-gestion-documental
  - pdf
  - exportacion
---

# La exportación de datos ya genera PDF

## Resumen
El helper de exportación del core ahora puede entregar los mismos listados en PDF, además de Excel.

## Descripción
`FunctionsExportData` suma la carga central de la librería PDF, la escritura de tablas con cabecera repetida en cada página, la construcción del PDF a partir de las mismas secciones que Excel y la descarga con cuota por usuario, auditoría (evento `export_pdf`) y el mismo tope de filas. El PDF se genera en memoria y no se guarda en disco. Se amplió la suite de pruebas del helper (135 casos en verde). Detalle técnico en `docs/history/2026-12-11_sgd-task-039-exportacion-pdf--developer.md`.
