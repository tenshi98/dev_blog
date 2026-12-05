---
title: "Corrección de hallazgos de revisión y auditoría del motor cron"
tags:
  - gestion-cron
  - cron
  - seguridad
---

# Corrección de hallazgos de revisión y auditoría del motor cron

## Descripción

Un `exit` dentro de un informe predictivo lanzado por el cron mataba el runner y dejaba la ejecución activa. Ahora los informes de riesgo de cancelación y segmentación lanzan excepciones que `RecalcularCron` traduce a los mismos mensajes y códigos HTTP de siempre, y todo retorno de error cierra la ejecución del informe.

El runner registra un único callback de cierre que también libera una ejecución propia que quede activa tras un `exit`, y reprograma los jobs expirados. El escáner de crons verifica que el archivo de cada clase esté realmente en `modules/<Modulo>/cron/` (sin symlinks hacia fuera) antes de ejecutar `ListDataCron()`.

Además, el informe de reposición ya no devuelve mensajes internos, los errores de BD del módulo `cron` no se envían al cliente (solo al log) y el nombre del job se escapa correctamente en el JS inline de la tabla.

Registro técnico: `docs/history/2026-11-26_correccion-hallazgos-gestion-cron--developer.md`.
