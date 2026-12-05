---
title: "Asistente IA: motor NLLB en el Traductor, análisis de texto y verificaciones previas de OCR y voz"
tags:
  - asistenteIA
  - asistente_ia_v2
  - traductor
---

# Asistente IA: motor NLLB en el Traductor, análisis de texto y verificaciones previas de OCR y voz

## Resumen

El Traductor tiene un selector de motor (opus-mt o NLLB), el módulo cuenta con el código de análisis de texto largo y se dejaron verificados los datos de OCR y el estudio de la voz Kokoro.

## Descripción

### Contexto

La fase 3 añade herramientas nuevas (análisis, OCR, voz por modelo y un segundo motor de traducción) que se apoyan en modelos locales.

### Porqué

Preparar las piezas que no dependen de la base de datos ni del instalador para poder probarlas en cuanto se descarguen los modelos.

### Detalle

- Traductor: nuevo select «Motor de traducción» con aviso de tamaño (~917 MB) y licencia de uso no comercial de NLLB; la opción solo se habilita si el modelo está instalado y la elección se recuerda en el navegador.
- Análisis de texto: el código trocea textos largos y devuelve un resultado de sentimiento o entidades listo para guardar.
- Copiloto local: el servidor ya sabe armar los mensajes que el navegador enviará al modelo local.
- OCR: los datos de idioma de `lm-kit/tessdata-fast` son idénticos a los del repositorio original de Tesseract (tamaño, sha256 y blob git), así que pueden sembrarse.
- Voz: el estudio de Kokoro concluye de forma provisional que no se puede usar `kokoro-js` porque su fonemizador incluye eSpeak NG (GPL-3.0); queda una decisión pendiente del usuario.
