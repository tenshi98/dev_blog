---
title: "VAD Silero y Whisper elegido según el dispositivo en el Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-1
---

# VAD Silero y Whisper elegido según el dispositivo en el Asistente IA

## Resumen

El asistente puede detectar la voz con Silero y elegir Whisper tiny, base o small según el dispositivo, con selector manual.

## Descripción

### Contexto

Hasta ahora la detección de voz era por energía y el reconocimiento siempre usaba whisper-base.

### Porqué

Mejor detección de voz y un modelo adecuado a móviles y equipos potentes (A1-6).

### Detalle

- Silero se usa solo si el modelo está instalado en el catálogo local; si no carga o falla, vuelve al VAD por energía.
- Modo Auto: móvil o poca memoria usa Tiny; escritorio con WebGPU y 8 GB usa Small; el resto Base.
- Selector Auto/Tiny/Base/Small en la sesión, con la etiqueta del motor usado.
- Sin verificar en navegador (inferencia real, tiempos y render).
