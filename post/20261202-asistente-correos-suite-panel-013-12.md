---
title: "Asistente de correos: pruebas del Panel de la automatización"
tags:
  - asistente-correos
  - panel
  - testing
---

# Asistente de correos: pruebas del Panel de la automatización

## Resumen

El Panel (tarjetas, listas, vista previa y reapertura de dudas vencidas) ya tiene su suite de pruebas.

## Descripción

### Contexto

El controlador y las vistas del Panel estaban terminados pero sin pruebas.

### Porqué

El Panel maneja un archivo del servidor dentro de un iframe, ids cifrados y una acción con bloqueos; hacía falta comprobarlos con el controlador real.

### Descripción

772 casos con datos de prueba que se borran al terminar: errores 400/404/405, conteos exactos, límite de 50 filas, ausencia de datos sensibles, rutas peligrosas de la vista previa, escapado de textos hostiles y la reapertura de dudas (también con otra conexión reteniendo el bloqueo). Se detectaron dos defectos del producto, que quedan en rojo y pasan a desarrollo: una redirección por meta refresh que evade el filtro y un byte nulo final en la ruta de la vista previa.

## Contenido del cambio

Solo archivos de pruebas y registro; el producto no cambia.
