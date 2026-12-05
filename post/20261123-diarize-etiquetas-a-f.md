---
title: "La diarización por lotes del Asistente IA solo usa etiquetas A a F"
tags:
  - asistenteIA
  - asistente_ia_v2
---

# La diarización por lotes del Asistente IA solo usa etiquetas A a F

## Descripción

### Contexto

La diarización por lotes etiquetaba a los hablantes como S1, S2, S3..., formato que el guardado de turnos rechaza (error 400 desde el tercer hablante).

### Porqué

Unificar con el resto del asistente, que usa A a F.

### Detalle

Ahora emite letras de la A a la F. Si hubiera más de seis grupos de voz, los sobrantes se fusionan con el más parecido. El número máximo de hablantes por defecto no cambia.

Ver `docs/history/2026-11-23_task-015-28-diarize-etiquetas-af--frontend.md`.
