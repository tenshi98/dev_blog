---
title: "Corrección de la revisión final del módulo cron"
tags:
  - cron
  - fix
---

# Corrección de la revisión final del módulo cron

## Resumen
El runner revalida cada job al reclamarlo (sin doble ejecución en ticks largos) y fija el timeout efectivo por ejecución.

## Descripción

### Contexto
La revisión final dejó dos advertencias sobre `cronRunner`.

### Porqué
Evitar la doble ejecución de un job y el solape por bajar `TimeoutSeg` con una ejecución en curso.

### Descripción
Detalle en `docs/history/2026-11-26_correccion-revision-final-gestion-cron--developer.md`.

## Contenido del cambio
- `reclamarJob` revalida con `FOR UPDATE`; `cron_ejecuciones.TimeoutSeg` guarda el timeout aplicado y `expirarAbandonadas` lo usa.
- `EjecutarAhora` comprueba filas afectadas.
- Nuevas pruebas, incluido el despacho CLI real de `admin/cron.php`.

## Notas
Cambio de DDL (columna nueva, `ADD COLUMN IF NOT EXISTS`): las instalaciones existentes deben pulsar "Actualizar módulo".
