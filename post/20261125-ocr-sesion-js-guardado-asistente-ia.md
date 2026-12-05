---
title: "OCR del asistente IA: guardar el texto reconocido"
tags:
  - asistenteIA
  - asistente_ia_v2
  - ocr
---

# OCR del asistente IA: guardar el texto reconocido

## Descripción

### Contexto
La pantalla de OCR reconocía el texto de una imagen en el navegador, pero no lo guardaba.

### Porqué
Para conservar el texto y el nombre de la imagen en el listado de OCR.

### Detalle
Ahora un botón guarda el texto con el nombre del archivo. Se muestran mensajes claros ante errores de permiso, tamaño, datos o exceso de peticiones; no se puede guardar dos veces el mismo resultado y tras guardar aparece un enlace al listado. La imagen nunca sale del navegador. Se añadieron pruebas automáticas del cliente.

Registro técnico: `docs/history/2026-11-25_ocr-sesion-js-guardado-y-casos--frontend.md`.
