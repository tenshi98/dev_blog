---
title: "Pruebas de modelos locales y fallo de traducción del Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - testing
---

# Pruebas de modelos locales y fallo de traducción del Asistente IA

## Resumen

Cuatro pruebas nuevas vigilan que los modelos se carguen solo del catálogo local y que un fallo de traducción se avise en vez de guardarse como texto.

## Descripción

### Contexto

Las correcciones N-1, H-1 y H-8 no tenían pruebas que impidieran volver atrás.

### Porqué

Una regresión debe romper la suite y no pasar desapercibida.

### Detalle

Se añadieron a `asistenteIASesionTesting` los casos `core_diar_exige_local`, `core_opus_lanza_y_exige_local`, `sesion_trd_sin_regex_y_avisa` y `sesion_traductor_captura_translate`. Se comprobó que cada uno falla al eliminar la guarda que protege. Registro técnico: `docs/history/2026-11-23_casos-modelo-local-fallo-traduccion-asistente-ia--tester.md`.
