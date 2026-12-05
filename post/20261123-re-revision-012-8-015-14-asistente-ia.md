---
title: "Re-revisión del Asistente IA: Whisper sin terceros y exportación"
tags:
  - asistenteIA
  - asistente_ia_v2
---

# Re-revisión del Asistente IA: Whisper sin terceros y exportación

## Descripción

### Contexto

La revisión anterior dejó abiertas las hojas de verificación de Whisper/Silero (TASK-012.8) y de la exportación con hablantes A..F (TASK-015.14) por varios bloqueantes.

### Porqué

Comprobar si las correcciones resuelven esos bloqueantes y si las hojas pueden cerrarse.

### Detalle

Los bloqueantes de código están resueltos: un Whisper o Silero no instalado ya no se pide a Hugging Face, Silero se carga con la configuración correcta, los tiempos exportados son siempre crecientes y el VTT escapa el texto. La diarización por lotes ya solo emite A a F (hoja 015.28 confirmada).

Las dos hojas siguen abiertas porque sus criterios exigen navegador (pestaña Red sin peticiones a terceros) y reproductor de subtítulos con migración en base de datos. Quedan anotadas las pruebas que debe hacer el usuario y cuatro hallazgos menores, el principal: pyannote, wespeaker y opus-mt aún pueden descargarse de Hugging Face.
