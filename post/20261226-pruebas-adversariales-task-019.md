---
title: "Pruebas adversariales del asistente de correos, quinta entrega"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales del asistente de correos, quinta entrega

## Descripción

### Contexto

La conexión de casillas, el panel de cada automatización y el editor de plantillas necesitaban pruebas con entradas hostiles.

### Porqué

Encontrar los fallos antes que un tercero (proyecto de pruebas adversariales, TASK-019).

### Detalle

De 3902 casos, 10 fallan, todos por defectos de gravedad baja. La conexión pública de casillas superó todas las pruebas.

## Contenido del cambio

Un carácter nulo permite que la vista previa de una plantilla muestre enlaces o imágenes que deberían rechazarse (al guardar sí se rechazan). Además, algunas pantallas ofrecen botones de edición ante un nivel de permiso fuera del catálogo.

No se ha modificado el código de la aplicación.
