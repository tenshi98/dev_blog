---
title: "Reportes de documentos por tipo, estado y tiempo de atención"
tags:
  - sistema-gestion-documental
  - documental
  - reportes
---

# Reportes de documentos por tipo, estado y tiempo de atención

## Resumen
Quien tenga el permiso «Documental - Reportes» ya puede consultar los documentos por tipo, estado y tiempo de atención y descargarlos en Excel y PDF.

## Descripción

### Contexto
Faltaba una pantalla de reportes para medir cuánto tarda un documento desde que se crea hasta que se envía.

### Porqué
La dirección y los jefes de área necesitan ver y entregar el detalle por tipo, estado y tiempo de atención.

### Descripción
La pantalla Reportes filtra por tipo, estado, área de origen y rango de fechas de creación, y muestra una tabla con carga incremental (número, asunto, tipo, estado, área, fechas de creación y envío y días de atención). Cada usuario ve sus documentos; el jefe de un área ve además los documentos enviados y no confidenciales de su área y sus subáreas. Los botones Excel y PDF descargan lo filtrado.

## Contenido del cambio
Controlador `documentalReportes`, 3 vistas y la suite `documentalReportesTesting` (223 casos, 0 fallos, por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-071-documental-reportes--developer.md`. No verificado en navegador.
