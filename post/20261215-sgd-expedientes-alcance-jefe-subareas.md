---
title: "Los jefes de área ven los expedientes de sus subáreas"
tags:
  - sistema-gestion-documental
  - documental
  - expedientes
---

# Los jefes de área ven los expedientes de sus subáreas

## Resumen
Un jefe de área ve ahora también los expedientes de todas las subáreas de su área.

## Descripción

### Contexto
Cada usuario veía solo los expedientes de las áreas a las que pertenece.

### Porqué
Decisión aprobada por el usuario.

### Descripción
Si el usuario tiene el rol de jefe de área en una de sus áreas activas, ve además los expedientes de sus subáreas, a cualquier nivel. No ve los de áreas superiores ni de áreas hermanas. El administrador del módulo sigue viéndolos todos. Detalle técnico en `docs/history/2026-12-15_sgd-expedientes-alcance-jefe-subareas--developer.md`.

## Contenido del cambio
La suite de expedientes pasa sin fallos (453 casos). No se probó en navegador.
