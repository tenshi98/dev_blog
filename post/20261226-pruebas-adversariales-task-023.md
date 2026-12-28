---
title: "Pruebas adversariales del portal ciudadano, segunda entrega"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales del portal ciudadano, segunda entrega

## Descripción

### Contexto

Faltaba probar con entradas hostiles la revisión de solicitudes, el envío desde el portal y la apertura de los datos protegidos.

### Porqué

Encontrar los fallos antes que un tercero (proyecto de pruebas adversariales, TASK-023).

### Detalle

De 1347 casos, 17 fallan por defectos. Con esta entrega se completa el portal ciudadano.

## Contenido del cambio

Todos los fallos son de gravedad baja: ciertas entradas mal formadas en el envío de un trámite provocan un error en lugar de un aviso, el motivo de un rechazo admite caracteres invisibles y no se puede guardar con emojis, y un nivel de permiso no previsto ve las acciones de revisión.

No se ha modificado el código de la aplicación.
