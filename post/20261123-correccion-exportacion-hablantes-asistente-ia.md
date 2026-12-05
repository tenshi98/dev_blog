---
title: Exportación del asistente IA con tiempos monótonos, VTT escapado y tope explícito
tags: [asistente-ia, exportacion, fix]
---

## Descripción

Tras la revisión de integración, la exportación de transcripciones se corrige.

- Contexto: en conversaciones reabiertas o mixtas, el SRT/VTT salía con marcas de tiempo que retrocedían.
- Porqué: los turnos nuevos llevan milisegundos relativos a la pestaña y los antiguos son estimados.
- Detalle: ahora los tiempos de exportación son siempre crecientes y sin solapes; el VTT escapa `&`, `<`, `>` y `-->`; una conversación de más de 2500 turnos responde 413 en vez de exportarse truncada; el archivo se llama `conversacion-<fecha>` sin exponer el id. `GuardarTurno` rechaza con 400 `text`/`translation` que no sean cadena. Las pruebas obsoletas se actualizan y se añaden casos nuevos.

Registro técnico: `docs/history/2026-11-23_correccion-exportacion-hablantes-asistente-ia--developer.md`.
