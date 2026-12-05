---
title: Caso de prueba del selector de motor de transcripción
tags: [asistenteIA, testing]
---

## Descripción

`vistaSesionTest` incluye ahora un caso que verifica que el selector de motor (Auto/Tiny/Base/Small) y su etiqueta se crean en `asistente.sesion.js` y que la vista PHP solo lleva el cargador. Además se actualizó una prueba obsoleta de carga reintentable de modelos tras la llegada de Silero VAD y la caché de Whisper por dispositivo. Detalle: `docs/history/2026-11-23_caso-selector-motor-vista-sesion--tester.md`.
