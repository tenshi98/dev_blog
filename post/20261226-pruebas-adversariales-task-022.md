---
title: "Pruebas adversariales del portal ciudadano, primera entrega"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales del portal ciudadano, primera entrega

## Descripción

### Contexto

Faltaba probar con entradas hostiles las pantallas que administran las cuentas de ciudadanos, los formularios, sus campos y sus plantillas.

### Porqué

Encontrar los fallos antes que un tercero (proyecto de pruebas adversariales, TASK-022).

### Detalle

De 3432 casos, 40 fallan por defectos.

## Contenido del cambio

Los más relevantes: se pueden crear dos cuentas para una misma persona anteponiendo un cero al RUT, y al cambiar el correo de una cuenta verificada el nuevo queda como verificado. Los demás son de gravedad baja.

No se ha modificado el código de la aplicación.
