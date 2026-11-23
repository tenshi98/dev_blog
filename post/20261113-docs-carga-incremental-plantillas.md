---
title: "Plantillas y guías con carga incremental"
tags:
  - documentacion
  - plantillas
---

# Plantillas y guías con carga incremental

## Resumen

Las plantillas, checklists, recetas SDD y skills de revisión ya generan y verifican listados con carga incremental; hay una guía única en `docs/architecture/patterns/incremental-load.md`.

## Descripción

### Contexto

La función existía solo en el ADR y en una receta suelta; las plantillas seguían con `limit N_MaxItems`.

### Porqué

Para que las listas nuevas nazcan paginadas y los revisores comprueben el patrón.

### Descripción

Guía única, ADR ampliado (modo GET y exclusiones), plantillas CRUD Normal/Resumen/Informe, checklists, sufijo `-UpdateListRows`, variable `MAX_EXPORT_ROWS` y regla de pruebas.

## Contenido del cambio

Solo documentación y skills.

## Notas

Sin breaking changes ni acción requerida.
