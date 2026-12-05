---
title: "Revisión de Silero/Whisper y de la exportación de transcripciones del Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - revision
---

# Revisión de Silero/Whisper y de la exportación de transcripciones del Asistente IA

## Descripción

### Contexto
Se revisaron la elección de Whisper por dispositivo con VAD Silero y la exportación TXT/SRT/VTT con hablantes A..F.

### Porqué
Antes de dar por cerradas ambas funcionalidades hacía falta comprobar integración y seguridad.

### Detalle
- No se cierran las hojas de verificación: elegir manualmente un Whisper no instalado lo descargaría de Hugging Face, Silero probablemente no carga sin su configuración y no está conectado a la sesión, y los tiempos de una conversación reabierta producen subtítulos desordenados.
- Los hallazgos completos están en `projects/asistente_ia_v2/validation/validation.md`.
- Pendiente probar en navegador y con la base de datos.
