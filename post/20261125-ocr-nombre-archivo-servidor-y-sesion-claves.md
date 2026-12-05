---
title: "Nombre de archivo del OCR y modelos visibles en las sesiones"
tags:
  - asistenteIA
  - asistente_ia_v2
  - ocr
---

# Nombre de archivo del OCR y modelos visibles en las sesiones

## Resumen

El OCR guarda el nombre real de la imagen y las pantallas de sesión reconocen los modelos de Análisis y Traductor como instalados.

## Descripción

### Contexto

El listado del OCR mostraba un guion como nombre de archivo, y las sesiones no veían los modelos de sentimiento, entidades y traducción aunque estuvieran descargados.

### Detalle

Al guardar, el servidor acepta el nombre de la imagen (opcional, hasta 255 bytes), le quita la ruta y los caracteres de control y lo guarda. Si no llega o queda vacío, se conserva el que ya había. Además, tres modelos más se consultan al preparar las pantallas de sesión. Los clientes antiguos que no envían el nombre siguen funcionando. Queda pendiente que el navegador envíe el nombre.

Registro técnico: `docs/history/2026-11-25_ocr-nombre-archivo-servidor-y-sesion-claves--developer.md`.
