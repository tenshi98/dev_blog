---
title: "Subida de archivos: bloqueo de doble extensión"
tags:
  - seguridad
  - archivos
---

# Subida de archivos: bloqueo de doble extensión

## Resumen

Los nombres de archivo subidos ya no conservan puntos intermedios: `archivo.php.jpg` se guarda como `archivo_php.jpg`.

## Descripción

### Contexto

Solo se validaba la última extensión; el nombre base del cliente se conservaba.

### Porqué

Reducir riesgo de ejecución remota si un servidor interpreta una extensión intermedia.

### Descripción

`FileUploader::buildFileName()` reemplaza los puntos del nombre base por `_`.

## Contenido del cambio

Nombres como `informe.v2.pdf` quedan `informe_v2.pdf`.

## Notas

Sin breaking changes; los archivos existentes no se modifican.
