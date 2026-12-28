---
title: "Pruebas adversariales del asistente de correos, segunda entrega"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales del asistente de correos, segunda entrega

## Descripción

### Contexto

Destinatarios, equivalencias, la página pública de dudas y tres informes no tenían pruebas con entradas hostiles.

### Porqué

Encontrar los fallos antes que un tercero (proyecto de pruebas adversariales, TASK-016).

### Detalle

Se atacaron formularios, identificadores, filtros, permisos, rutas sin sesión, el enlace firmado y la exportación a Excel. De 3476 casos, 10 fallan por cuatro defectos de severidad baja.

## Contenido del cambio

Los accesos sin sesión, los identificadores manipulados, los enlaces alterados y las fórmulas en Excel se rechazaron o neutralizaron. Quedan sin corregir un salto de línea admitido en el nombre del destinatario y errores internos al recibir una fecha con un byte nulo o un campo enviado como lista.

No se ha modificado el código de la aplicación.
