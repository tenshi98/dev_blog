---
title: "Las pruebas del portal ciudadano ya no dejan datos sueltos"
tags:
  - pruebas
  - ciudadanos
---

# Las pruebas del portal ciudadano ya no dejan datos sueltos

## Descripción

### Contexto

Algunas pruebas del portal ciudadano fallaban de forma intermitente.

### Porqué

Dejaban datos sueltos en la base de desarrollo que más tarde se mezclaban con registros nuevos.

### Descripción

La limpieza de las pruebas borra ahora todo lo que crean y avisa si queda algo. Se eliminaron los datos sueltos aprobados. Detalle en `docs/history/2026-12-25_ciudadanos-limpieza-pruebas-huerfanas--developer.md`.
