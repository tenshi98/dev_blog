---
title: "Asistente IA: subtítulos sin cues de duración cero"
tags:
  - asistente-ia
  - exportar
---

# Asistente IA: subtítulos sin cues de duración cero

## Resumen

Al exportar SRT/VTT, un turno cuyo fin coincide con su inicio sale ahora con duración mínima de 1 ms.

## Descripción

### Contexto

Los turnos pueden guardarse con fin igual al inicio y el cue resultante (`t --> t`) no es válido en WebVTT.

### Porqué

Compatibilidad con reproductores de subtítulos.

### Descripción

`normalizeTimes` aplica un mínimo de 1 ms; la salida sigue siendo monótona y sin solapes y no se modifica lo guardado en BD.

## Contenido del cambio

- `InternalFunctionsAsistenteIA::normalizeTimes` y caso de prueba `normalizar_tiempos_duracion_cero`.
