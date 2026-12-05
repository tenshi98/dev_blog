---
title: "Modelos locales o error y traducción que no falla en silencio (Asistente IA v2)"
tags:
  - asistenteIA
  - asistente_ia_v2
  - sdd
---

# Modelos locales o error y traducción que no falla en silencio

## Resumen

Se planifican siete hojas nuevas de Fase 1 para que pyannote, wespeaker y opus-mt sigan la misma regla que Whisper y Silero (sin modelo local, error claro, nunca a Hugging Face) y para que un fallo de traducción avise al usuario y no se guarde.

## Descripción

### Contexto

La re-revisión de Fase 1 detectó que la sesión pedía pyannote/wespeaker/opus-mt a Hugging Face si no estaban instalados y que `opus()` devolvía `[mensaje]`, filtrado por una regex y sin aviso.

### Porqué

Mantener la pestaña Red limpia y evitar guardar mensajes de error como traducciones.

### Descripción

Hojas TASK-012.9..012.12 (core), TASK-013.7 y 013.8 (consumidores de Conversaciones y Traductor) y TASK-013.9 (casos). Además se actualizan las specs de exportación (413 y nombre `conversacion-<YYYYMMDD>`). Registro: `docs/history/2026-11-23_n1-h1-modelos-locales-opus-lanza--architect.md`.

## Contenido del cambio

Solo planificación y specs, sin código. Efecto previsto: la sesión no arranca hasta que el catálogo tenga pyannote y wespeaker. Reparto y mensajes: decisión propia del architect, pendiente de aprobación expresa.
