---
title: "Pruebas adversariales del asistente de correos, tercera entrega"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales del asistente de correos, tercera entrega

## Descripción

### Contexto

Tres informes, el almacenamiento de la instalación y la conexión con el sistema del cliente necesitaban pruebas con entradas hostiles.

### Porqué

Encontrar los fallos antes que un tercero (proyecto de pruebas adversariales, TASK-017).

### Detalle

De 2410 casos, 20 fallan. El más relevante permite que una consulta a la base del cliente lea tablas que no debería.

## Contenido del cambio

El control de las consultas admite una forma de escritura que esquiva la lista de tablas permitidas. Además, algunos errores de la base del cliente muestran la consulta en el registro, y ciertas respuestas mal formadas o fechas con un byte nulo provocan errores internos.

Los accesos sin sesión, los identificadores manipulados y las fórmulas en Excel se rechazaron o neutralizaron. No se ha modificado el código de la aplicación.
