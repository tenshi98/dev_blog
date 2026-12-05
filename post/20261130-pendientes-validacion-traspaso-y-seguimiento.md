---
title: "Validaciones, traspasos de bodega y seguimiento de la idempotencia"
tags:
  - bodegas
  - seguridad
  - facturacion
---

# Validaciones, traspasos de bodega y seguimiento de la idempotencia

## Resumen

Se cerraron varios defectos detectados por las pruebas y se completó el trabajo de idempotencia.

## Descripción

### Contexto

Las pruebas dejaron pendientes defectos reales y decisiones abiertas.

### Porqué

Evitar permisos mal asignados, stock en cero en traspasos y documentos o pagos duplicados.

### Descripción

- La asignación de permisos de usuario valida mejor los datos recibidos.
- Los traspasos entre bodegas descuentan del origen y suman al destino al agregar o editar productos de un movimiento.
- Pagos y movimientos de bodega exigen ahora la clave de operación; los documentos tienen una restricción de unicidad que se activará cuando se depure un duplicado existente.
- La segmentación de clientes devuelve siempre el mismo resultado con los mismos datos.
- Se añadieron pruebas para el módulo de IA, que ya muestran 22 puntos a mejorar.

## Contenido del cambio

Detalle técnico y pendientes en `docs/history/2026-11-30_pendientes-validacion-traspaso-idempotencia-seguimiento--developer.md`.
