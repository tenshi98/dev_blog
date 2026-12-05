---
title: "Lista negra con caducidad configurable y conteos con límite"
tags:
  - seguridad
  - core
---

# Lista negra con caducidad configurable y conteos con límite

## Resumen

La lista negra del firewall ahora caduca según la política de bloqueo configurable, y los conteos del QueryBuilder respetan `limit`.

## Descripción

### Contexto

Las IP enviadas a la lista negra por exceso de intentos fallidos quedaban bloqueadas para siempre, sin relación con los tiempos configurables de seguridad. Además, el conteo de filas ignoraba el `limit` que se le pasaba.

### Porqué

Unificar el criterio de bloqueo y que el conteo se comporte como indica su consulta.

### Descripción

El bloqueo en la lista negra dura ahora `Seguridad_BloqueoMaxSeg` (2 horas si no está configurado) y se renueva si la IP reincide; el desbloqueo quita todas las reglas de la IP. El conteo de filas aplica el `limit` cuando se indica; el único uso que lo indicaba (control de fuerza bruta) mantiene su resultado. Incluye una suite de 22 pruebas en verde.

Detalle técnico: `docs/history/2026-12-03_lista-negra-politica-y-querynrows-limit--developer.md`.
