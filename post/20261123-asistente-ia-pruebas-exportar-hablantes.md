---
title: "Pruebas de la exportación de transcripción y de los hablantes A..F del Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - testing
---

# Pruebas de la exportación de transcripción y de los hablantes A..F del Asistente IA

## Resumen

Nuevas pruebas automáticas cubren la exportación a TXT, SRT y VTT y la compatibilidad de hablantes A..F con los datos antiguos S1/S2.

## Descripción

### Contexto

La fase 1 añadió la descarga de transcripciones y cambió los hablantes de S1/S2 a A..F.

### Porqué

Detectar regresiones en formatos, tiempos, rutas, rechazos y migraciones sin tocar la base de datos.

### Detalle

- 14 casos nuevos: formatos exactos, estimación de tiempos, ruta de nivel 1 y orden de rechazos; alias S1 guarda A, C usa el idioma A, hablante inválido 400 y Copilot con A..F; Traductor con A/B y migraciones idempotentes.
- Dos aserciones antiguas se actualizaron al código nuevo de `GuardarTurno` y `saveOrdered`.
- Sin verificar por la interfaz del arnés ni por HTTP; los UPDATE no se ejecutaron contra BD.
