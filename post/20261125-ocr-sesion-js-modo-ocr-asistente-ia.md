---
title: "OCR del asistente IA: pantalla de sesión en el navegador"
tags:
  - asistenteIA
  - asistente_ia_v2
  - ocr
---

# OCR del asistente IA: pantalla de sesión en el navegador

## Resumen

La pantalla de sesión de OCR ya permite elegir una imagen, reconocer su texto con progreso y cancelación, y verlo en pantalla. Guardar el texto llega en una tarea posterior.

## Descripción

### Contexto

La pantalla de OCR existía pero su código de navegador no la reconocía.

### Porqué

Extraer texto de imágenes sin enviarlas al servidor.

### Descripción

Tras aceptar el aviso y con el modelo `ocr-motor` descargado, se elige una imagen PNG, JPG, WEBP o BMP de hasta 10 MB y se pulsa «Reconocer texto». El texto se muestra tal cual (sin interpretar HTML) y la imagen no sale del navegador.

## Validación

Comprobaciones de sintaxis y pruebas automáticas sin base de datos. Falta probarlo en navegador.

## Referencias

Registro: `docs/history/2026-11-25_ocr-sesion-js-modo-ocr--frontend.md`.
