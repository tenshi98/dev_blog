---
title: "OCR del asistente IA: mantenedor y datos de idioma"
tags:
  - asistenteIA
  - asistente_ia_v2
  - ocr
---

# OCR del asistente IA: mantenedor y datos de idioma

## Resumen

El asistente IA tiene ya el mantenedor de OCR, el catálogo con los datos de idioma de tesseract y la base de la pantalla de sesión. Falta la parte del navegador que reconoce la imagen.

## Descripción

### Contexto

El bloque de OCR tenía la tabla y los permisos, pero no había pantallas ni datos de idioma para reconocer texto.

### Porqué

Permitir extraer texto de imágenes sin enviarlas al servidor: solo se guarda el texto reconocido, asociado al usuario.

### Descripción

Se añadió el listado de OCR con alta, edición, borrado y filtros (cada usuario ve solo los suyos; con nivel 4 se ven todos), el modelo `ocr-motor` en el catálogo de modelos (español e inglés, 6,4 MB, descargable desde el administrador de modelos) y la pantalla de sesión con su guardado del texto. También se preparó el reconocimiento en el navegador con tesseract local, que usa los datos del catálogo y no llama a servicios externos.

## Contenido del cambio

Tras «Actualizar Modulo» aparece «Asistente IA - OCR» con su listado y el modelo `ocr-motor` listo para descargar. La pantalla de sesión carga, pero todavía no reconoce ni guarda texto: falta la lógica del navegador de esa pantalla, que queda como trabajo siguiente junto con las pruebas manuales.
