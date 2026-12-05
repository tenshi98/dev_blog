---
title: "Modelos del asistente siempre locales y errores de traducción visibles"
tags:
  - asistente-ia
  - frontend
---

# Modelos del asistente siempre locales y errores de traducción visibles

## Resumen

El separador de voces y la traducción ya no piden modelos a terceros: si no están en el catálogo local dan un error claro. Un fallo de traducción se avisa y no se guarda como si fuera texto traducido.

## Descripción

### Contexto

Pyannote, wespeaker y los modelos de traducción podían descargarse de Hugging Face, y un fallo de traducción se guardaba y leía como un texto entre corchetes.

### Porqué

Mantener la pestaña Red limpia y no guardar mensajes de error como traducciones.

### Detalle

- Nuevo helper `requireLocal`, aplicado al diarizador y a la traducción (par completo, también el pivote por inglés).
- `opus()` lanza el error en lugar de devolver `[mensaje]`.
- Conversaciones avisa una vez en el registro de la sesión y guarda el turno sin traducción; el Traductor muestra el original, no lo lee en voz alta y lo guarda con traducción vacía.
- Para usar la sesión hay que descargar pyannote y wespeaker en el catálogo.

Registro técnico: `docs/history/2026-11-23_modelos-locales-opus-lanza-frontend--frontend.md`.
