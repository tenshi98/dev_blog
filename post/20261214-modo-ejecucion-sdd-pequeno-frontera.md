---
title: "SDD con modo de ejecución: IA pequeña o de frontera"
tags:
  - sdd
  - architect
  - tasks
---

# SDD con modo de ejecución: IA pequeña o de frontera

## Resumen

Al planear un proyecto SDD se pregunta si las tasks las ejecutará una IA pequeña (2B-4B) o una de frontera como Claude. Con Claude, las tasks son por entregable en lugar de hojas atómicas.

## Descripción

### Contexto

Las tasks SDD se descomponían siempre hasta hojas atómicas (ADR-0006), pensadas para modelos pequeños.

### Porqué

Con Claude, tantas hojas aumentan el coste sin mejorar el resultado.

### Descripción

Nuevo ADR-0044 y campo `Modo de ejecución: pequeño | frontera` en cada proyecto. `frontera`: una task por controlador/instalador/widget/informe con `Archivos`, `Valores` y criterios enumerados. `pequeño`: sin cambios. La verificación y el registro siguen por entregable y la Revisión general al cierre.

## Contenido del cambio

Skill `sdd`, `projects/README.md`, `task-rules.md`, recetas, `verification.md` y agents architect/developer/triage actualizados.

## Notas

Sin breaking changes: los proyectos existentes quedan en modo `pequeño`.
