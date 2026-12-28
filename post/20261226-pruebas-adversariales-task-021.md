---
title: "Pruebas adversariales del asistente de correos, séptima y última entrega"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales del asistente de correos, séptima y última entrega

## Descripción

### Contexto

Faltaba probar con entradas hostiles las piezas internas que convierten fechas, aplican límites, validan plantillas y reglas, y guardan la política de seguridad.

### Porqué

Encontrar los fallos antes que un tercero (proyecto de pruebas adversariales, TASK-021).

### Detalle

De 422 casos, 23 fallan por defectos. Con esta entrega queda cubierto el módulo completo.

## Contenido del cambio

El más relevante: una plantilla de correo con muchas etiquetas anidadas se salta parte de las comprobaciones de seguridad y podría guardarse con enlaces o imágenes no permitidos. Los demás son de gravedad baja.

No se ha modificado el código de la aplicación.
