---
title: "Plan para cerrar el OCR de asistente_ia_v2: modo ocr, nombre de archivo y claves de modelos"
tags:
  - asistenteIA
  - asistente_ia_v2
---

# Plan para cerrar el OCR de asistente_ia_v2: modo ocr, nombre de archivo y claves de modelos

## Resumen

Se añaden 10 tareas atómicas al proyecto para completar el OCR (modo `ocr` en la pantalla de sesión y guardado del nombre de la imagen) y para que las pantallas vean instalados los modelos de Análisis y NLLB. Los recuentos del proyecto se recalculan: 461 hojas, 69 pendientes.

## Descripción

### Contexto

El OCR del servidor y su vista estaban hechos, pero la pantalla no tenía el modo `ocr` en `asistente.sesion.js` y el nombre del archivo nunca se guardaba. Además, tres modelos no figuraban en la lista que las pantallas consultan.

### Porqué

Decisiones del usuario del 2026-11-25 tras el informe del developer.

### Descripción

Tareas 036.11 a 036.15 (modo ocr y su prueba), 036.16 a 036.18 (`NombreArchivo` en servidor y prueba) y 038.8 a 038.9 (`SESION_CLAVES`). Se aprueban y registran en las specs las desviaciones de B5 y se marcan `hecha` las agrupadoras completas.

## Contenido del cambio

El OCR podrá reconocer una imagen en el navegador, mostrar el texto y guardarlo junto con el nombre real del fichero, sin subir nunca la imagen.

## Notas

Sin breaking changes ni acción requerida: cambios solo de documentación; el código se implementa en las hojas nuevas.
