---
title: "Pruebas del archivo cron de los informes predictivos"
tags:
  - gestion-cron
  - testing
  - informes
---

# Pruebas del archivo cron de los informes predictivos

## Resumen

Las suites de los 4 informes predictivos comprueban ahora el archivo cron y el método `RecalcularCron`.

## Descripción

### Contexto

El cálculo de cada informe se movió a `RecalcularCron` para que lo ejecute el runner de crons sin sesión. Faltaba una prueba que fije ese contrato.

### Detalle

- Cada suite (reposición, segmentación de clientes, riesgo de cancelación y uso anómalo) tiene el caso `recalcularCronTest`.
- Comprueba que el archivo cron define sus metadatos y llama a `RecalcularCron`, que este es público, no está enrutado, devuelve array y no usa respuesta HTTP ni sesión, y que `Recalcular` delega en él.
- La prueba lee el código fuente, así que no necesita base de datos.

### Estado

Las 4 hojas están hechas. Queda un fallo previo en la suite de uso anómalo (`UpdateList_ultima_ejecucion`), pendiente de corregir.
