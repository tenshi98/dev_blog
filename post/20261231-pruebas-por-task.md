---
title: "Cada tarea prueba solo lo que construye"
tags:
  - pruebas
  - rendimiento
---

# Cada tarea prueba solo lo que construye

## Descripción

### Contexto

Cada tarea terminaba revisando el módulo entero.

### Porqué

Era lento y repetía comprobaciones sin relación con la tarea.

### Detalle

- Cada tarea revisa solo lo que creó o cambió.
- El módulo completo se revisa al cerrar cada etapa, o antes si el cambio afecta a partes compartidas.
